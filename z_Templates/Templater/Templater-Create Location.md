<%*
const { vault, workspace } = tp.app;
const modalForm = tp.app.plugins.plugins.modalforms?.api;
const dv = tp.app.plugins.plugins.dataview?.api;
const asText = value => String(value ?? "").trim();
const savedForm = modalForm.getFormByName?.("new-location");

// Get the World Module the location goes into
const folders = vault.getAllFolders();
const worlds = folders
  .filter(folder => folder.parent?.path === "Worlds")
  .filter(folder => vault.getFolderByPath(`${folder.path}/Locations`))
  .sort((a, b) => a.name.localeCompare(b.name));

const world = await tp.system.suggester(
  folder => folder.name, worlds, false, "What module is this in?"
);
if (!world) return;

// Build out what kind of locationTypes there are from the Folder names
const locationsRoot = `${world.path}/Locations`;
const locationFolders = vault.getAllFolders()
  .filter(folder => folder.parent?.path === locationsRoot)
  .filter(folder => folder.name !== "Generic Place")
  .sort((a, b) => a.name.localeCompare(b.name));

const unsorted = {
  name: "Skip location type (unsorted)",
  path: locationsRoot,
};

const selectedFolder = await tp.system.suggester(
  folder => folder.name,
  [unsorted, ...locationFolders],
  false,
  "What kind of location is this?"
);
if (!selectedFolder) return;

const locationType = selectedFolder === unsorted ? null : selectedFolder.name;
const destination = selectedFolder.path;

if (!locationType) {
  new Notice("Note will be placed in the Worlds/Module/Locations parent folder. Make sure to manually add the locationType to the YAML frontmatter and manually sort into a subfolder of your choice.");
}

// Turn the Module + locationType into a filepath
const worldSource = JSON.stringify(world.path);
const sources = {
  SelectLocationContainer: JSON.stringify(locationsRoot) + " and #Location",
  SelectLocationOwnerGroup: worldSource + " and #Organization",
  SelectLocationOwner: worldSource + " and #Character and !#Generic",
  SelectSecurity: worldSource + " and #Organization",
};

// locationType-specific template hooks
const defaultTemplate = "z_Templates/World Objects/Locations/Template-Location.md";
const placeTemplate = "z_Templates/World Objects/Locations/Template-Location.md";

const templateByType = new Map([
  ["Place", placeTemplate],
  // Add entries here when a type gets its own template
]);
const template = vault.getFileByPath(templateByType.get(locationType) ?? defaultTemplate);

if (!template) {
  new Notice("The location body template could not be found.");
  return;
}

const form = {
  ...savedForm,
  fields: savedForm.fields.map(field => {
    const source = sources[field.name];
    if (field.input.type !== "dataview" || typeof source !== "string") return field;

    return {
      ...field,
      input: {
        ...field.input,
        query: "dv.pages(" + JSON.stringify(source) + ").file.name.distinct().array().sort()"
      }
    };
  })
};

const result = await modalForm.openForm(form);
if (result?.status !== "ok") return;

const data = result.getData();
const name = asText(data.PlaceName);
if (!name || /[\\/:*?"<>|]/.test(name) || name === "." || name === "..") {
  new Notice("Enter a valid location filename.");
  return;
}

const path = destination + "/" + name + ".md";
if (vault.getAbstractFileByPath(path)) {
  new Notice("A file already exists at " + path);
  return;
}

function toWikilink(fieldName, label) {
  const value = asText(data[fieldName]);
  if (!value) return null;
  if (/^\[\[[^\[\]\r\n]+\]\]$/.test(value)) return value;

  const matches = dv.pages(sources[fieldName]).file.array()
    .filter(file => file.name.toLowerCase() === value.toLowerCase());

  if (matches.length > 1) {
    throw new Error(label + ': More than one note is named "' + value + '". Use a full wikilink.');
  }

  const file = matches[0];
  if (!file) return "[[" + value + "]]";
  return "[[" + file.path.replace(/\.md$/i, "") + "|" + file.name + "]]";
}

try {
  const provider = toWikilink("SelectSecurity", "Security provider");
  const uses = data.SelectLocationUse;
  const source = asText(data.Source);

  const frontmatter = {
    aliases: [],
    tags: locationType === "Generic Place"
      ? ["Location/Place", "Generic"]
      : ["Location/" + locationType.replace(/\s+/g, "-")],
    locatedIn: toWikilink("SelectLocationContainer", "Parent location"),
    locationType,
    locationUse: (Array.isArray(uses) ? uses : [uses]).map(asText).filter(Boolean),
    locationOwner: [
      toWikilink("SelectLocationOwnerGroup", "Owner organization"),
      toWikilink("SelectLocationOwner", "Owner character")
    ].filter(Boolean),
    SecurityProvider: provider ? [provider, asText(data.SecurityIntensity) || null] : [],
    SecurityCode: Number(data.SecurityCode ?? 0),
    UtilityCode: Number(data.UtilityCode ?? 0),
    imageToken: "z_Assets/Icons/modern-city.svg",
    Source: source ? [source] : []
  };

  const properties = Object.entries(frontmatter)
    .map(([key, value]) => key + ": " + JSON.stringify(value))
    .join("\n");
  const body = (await vault.cachedRead(template))
    .trimStart()
    .replace("{{description}}", () => asText(data.EnterDescription));

  const note = await vault.create(path, "---\n" + properties + "\n---\n\n" + body);
  await workspace.getLeaf(false).openFile(note);
} catch (error) {
  new Notice(error.message);
}
%>