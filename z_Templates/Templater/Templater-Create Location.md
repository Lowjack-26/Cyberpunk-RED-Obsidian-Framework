<%*
// Run with "Templater: Insert template". Creates a location note
const { vault, workspace } = tp.app;
const duplicateSelections = [];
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
const worldSource = JSON.stringify("Worlds");
const sources = {
  SelectLocationContainer: JSON.stringify("Worlds") + " and #Location",
  SelectLocationOwnerGroup: worldSource + " and #Organization",
  SelectLocationOwner: worldSource + " and #Character and !#Generic",
  SelectSecurity: worldSource + " and #Organization",
};

// locationType-specific template hooks
const defaultTemplate = "z_Templates/World Objects/Locations/Template-Location.md";
const placeTemplate = "z_Templates/World Objects/Locations/Template-Location.md";

const templateByType = new Map([
  ["Place", placeTemplate],
  // Add entries here if a type gets its own template
]);
const template = vault.getFileByPath(templateByType.get(locationType) ?? defaultTemplate);

if (!template) {
  new Notice("The location body template could not be found.");
  return;
}

const form = savedForm;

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
    duplicateSelections.push(label + ': ' + value);
    return "Duplicate Selection";
  }

  const file = matches[0];
  if (!file) return "[[" + value + "]]";
  return "[[" + file.path.replace(/\.md$/i, "") + "|" + file.name + "]]";
}

// Assign specific icons to certain locationUse values.
function locationToken(type, uses) {
  const normalize = value => String(value).trim().toLowerCase().replace(/\s+/g, " ");
  const typeIcons = {
    country: "flying-flag", region: "mesh-network", city: "modern-city",
    district: "modern-city", area: "path-distance", building: "family-house",
    place: "position-marker",
  };
  const specificIcons = {
    "shop/armor": "armor-blueprint", "shop/bodega": "shop",
    "shop/clothing": "clothes", "shop/drugs": "medicines",
    "shop/cyberware": "robot-leg", "shop/technology": "processor",
    "shop/weapons": "machine-gun-magazine", clinic: "hospital", ripperdoc: "scalpel",
    "medical/clinic": "hospital", "medical/ripperdoc": "scalpel",
    "bar-club": "beer-stein", "bars-clubs": "beer-stein",
    "brothel-strip club": "high-heel", "brothels-strip clubs": "high-heel",
    casino: "slot-machine", casinos: "slot-machine", braindance: "vr-headset",
    racing: "checkered-flag",
  };
  const broadIcons = { shop: "shop", medical: "hospital", industrial: "factory", transportation: "subway-train", "radio station": "radio-tower" };
  const keys = uses.map(normalize);
  const specific = keys.map(key => specificIcons[key] ||
    (key.startsWith("recreation/") ? specificIcons[key.slice(11)] : undefined)).find(Boolean);
  const broad = keys.map(key => broadIcons[key]).find(Boolean);
  const icon = specific || broad || typeIcons[normalize(type ?? "")] || "position-marker";
  return "z_Assets/Icons/" + icon + ".svg";
}

try {
  const { getFrontMatterInfo, parseYaml, stringifyYaml } = tp.obsidian;
  const templateText = await vault.cachedRead(template);
  const info = getFrontMatterInfo(templateText);
  if (!info.exists) {
    throw new Error("Missing YAML frontmatter in " + template.path);
  }
  const frontmatter = parseYaml(info.frontmatter);
  if (!frontmatter || typeof frontmatter !== "object" || Array.isArray(frontmatter)) {
    throw new Error("Expected YAML properties in " + template.path);
  }

  // Keep the template's defaults wherever the form supplies no value.
  const aliases = [...new Set([data.Aliases].flat().map(asText).filter(Boolean))];
  if (aliases.length) frontmatter.aliases = aliases;
  if (locationType) {
    frontmatter.locationType = locationType;
    const tags = [frontmatter.tags].flat().filter(tag => tag && tag !== "Location");
    tags.push("Location/" + locationType.replace(/\s+/g, "-"));
    frontmatter.tags = [...new Set(tags)];
  }

  const parent = toWikilink("SelectLocationContainer", "Parent location");
  if (parent) frontmatter.locatedIn = parent;

  const uses = [data.SelectLocationUse].flat().map(asText).filter(Boolean);
  if (uses.length) frontmatter.locationUse = uses;
  frontmatter.imageToken = locationToken(locationType, uses);

  const owners = [
    toWikilink("SelectLocationOwnerGroup", "Owner organization"),
    toWikilink("SelectLocationOwner", "Owner character")
  ].filter(Boolean);
  if (owners.length) frontmatter.locationOwner = owners;

  const provider = toWikilink("SelectSecurity", "Security provider");
  if (provider) frontmatter.SecurityProvider = [provider, asText(data.SecurityIntensity) || null];
  for (const key of ["SecurityCode", "UtilityCode"]) {
    if (asText(data[key])) frontmatter[key] = Number(data[key]);
  }
  const source = asText(data.Source);
  if (source) frontmatter.Source = [source];

  const properties = stringifyYaml(frontmatter).trimEnd();
  const body = templateText.slice(info.contentStart)
    .trimStart()
    .replace("{{description}}", () => asText(data.EnterDescription));

  const note = await vault.create(path, "---\n" + properties + "\n---\n\n" + body);
  if (duplicateSelections.length) new Notice(
    'Note created with "Duplicate Selection" in ambiguous relationship fields. Please correct manually: '
      + duplicateSelections.join('; '), 15000);
  await workspace.getLeaf(false).openFile(note);
} catch (error) {
  new Notice(error.message);
}
%>
