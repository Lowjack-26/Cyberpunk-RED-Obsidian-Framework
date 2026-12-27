<%*

// Local tag handling; no Function/Activity classification or external script.
function buildTags(defaults, identity, selections, mechanical = []) {
  function values(input) {
    if (typeof input === "string" && input.trim().startsWith("[")) input = JSON.parse(input);
    return [input].flat().map(value => String(value ?? "").trim()
      .replace(/^#+/, "").replace(/^(Function|Activity)\//i, "")
      .replace(/\s*\/\s*/g, "/").replace(/\s+/g, "-")).filter(Boolean);
  }
  const tags = new Map();
  function add(tag) {
    if (!/^[\p{L}\p{M}\p{N}_-]+(?:\/[\p{L}\p{M}\p{N}_-]+)*$/u.test(tag)) throw new Error("Invalid tag: " + tag);
    if (!tags.has(tag.toLowerCase())) tags.set(tag.toLowerCase(), tag);
  }
  add(identity);
  for (const tag of values(mechanical)) add(tag);
  for (const tag of values(defaults)) {
    if (/^(Character|Location|Organization)(\/|$)/i.test(tag)) continue;
    if (identity.startsWith("Character/") && /^(Everyday|Mook|LT|Miniboss|Boss|Hardened|Generic)$/i.test(tag)) continue;
    add(tag);
  }
  for (const tag of values(selections)) add(tag);
  return [...tags.values()];
}

// Run with "Templater: Insert template". Creates a location note
const { vault, workspace } = tp.app;
const inboxNote = tp.config.template_file?.path === "z_Templates/Templater/Templater-Inbox Router.md" ? tp.config.target_file : null;
if (inboxNote && (inboxNote.parent?.path !== "_Inbox" || (await vault.read(inboxNote)).trim())) {
  new Notice("Inbox routing requires a blank note directly in _Inbox.");
  return;
}

const duplicateSelections = [];
const modalForm = tp.app.plugins.plugins.modalforms?.api;
const dv = tp.app.plugins.plugins.dataview?.api;
const asText = value => String(value ?? "").trim();

const savedForm = modalForm?.getFormByName?.("new-location");
if (!savedForm?.fields || !dv?.pages) {
  new Notice("Check the new-location form and enable Dataview.");
  return;
}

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
  new Notice("Note will be placed in the Worlds/Module/Locations parent folder. Make sure to set a Location/<Type> tag and manually sort into a subfolder of your choice.");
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

const result = await modalForm.openForm(form, inboxNote ? { values: { PlaceName: inboxNote.basename } } : undefined);
if (result?.status !== "ok") return;

const data = result.getData();
const name = asText(data.PlaceName);
if (!name || /[\\/:*?"<>|]/.test(name) || name === "." || name === "..") {
  new Notice("Enter a valid location filename.");
  return;
}

const path = destination + "/" + name + ".md";
if (vault.getAbstractFileByPath(path) && vault.getAbstractFileByPath(path) !== inboxNote) {
  new Notice("A file already exists at " + path);
  return;
}

function toWikilink(fieldName, label) {
  const value = asText(data[fieldName]);
  if (!value) return null;
  if (["SelectLocationOwnerGroup", "SelectLocationOwner"].includes(fieldName)
      && /^(Unknown|None)$/i.test(value)) {
    return /^unknown$/i.test(value) ? "Unknown" : "None";
  }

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

// Match the deepest recognized location use. Equal depths keep selection order.
function locationToken(type, uses) {
  const typeIcons = {
    country: "flying-flag", region: "mesh-network", city: "modern-city",
    district: "modern-city", area: "path-distance", building: "family-house",
    place: "position-marker",
  };
  const icons = new Map(Object.entries({
    shops: "shop", "shops/armor": "armor-blueprint", "shops/bodegas": "shop",
    "shops/clothing": "clothes", "shops/drugs": "medicines",
    "shops/cyberware": "robot-leg", "shops/technology": "processor",
    "shops/weapons": "machine-gun-magazine", medical: "hospital",
    "medical/clinic": "hospital", "medical/ripperdoc": "scalpel",
    "recreation/bar-club": "beer-stein", "recreation/brothel": "high-heel",
    "recreation/strip-club": "high-heel", "recreation/casino": "slot-machine",
    "recreation/braindance": "vr-headset", "recreation/racing": "checkered-flag",
    industrial: "factory", transportation: "subway-train",
    "communication/radio-station": "radio-tower", "radio-station": "radio-tower",
    "bars-clubs": "beer-stein", "transportation/ncart": "subway-train",
  }));
  let icon = typeIcons[String(type).toLowerCase()] || "position-marker";
  let depth = 0;
  for (const use of uses) {
    const parts = use.toLowerCase().replace(/\s+/g, "-").split("/");
    while (parts.length > depth) {
      const match = icons.get(parts.join("/"));
      if (match) {
        icon = match;
        depth = parts.length;
        break;
      }
      parts.pop();
    }
  }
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
  const identity = locationType ? "Location/" + locationType.replace(/\s+/g, "-") : "Location";
  frontmatter.tags = buildTags(frontmatter.tags, identity);
  const uses = [data.SelectLocationUse].flat().map(asText)
    .map(value => value.replace(/^#?(Function|Activity)\//i, "")).filter(Boolean);
  if (uses.length) frontmatter.locationUse = [...new Set(uses)];
  frontmatter.imageToken = locationToken(locationType, [frontmatter.locationUse].flat().filter(Boolean));

  const parent = toWikilink("SelectLocationContainer", "Parent location");
  if (parent) frontmatter.locatedIn = parent;

  const owners = [
    toWikilink("SelectLocationOwnerGroup", "Owner organization"),
    toWikilink("SelectLocationOwner", "Owner character")
  ].filter(Boolean);
  frontmatter.locationOwner = !owners.length ? "None"
    : owners.length === 1 && ["Unknown", "None"].includes(owners[0]) ? owners[0] : owners;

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

  const markdown = "---\n" + properties + "\n---\n\n" + body;
  let note;
  if (inboxNote) {
    if ((await vault.read(inboxNote)).trim()) throw new Error("Inbox note is no longer blank; creation canceled to preserve its contents.");
    if (inboxNote.path !== path) await tp.app.fileManager.renameFile(inboxNote, path);
    tR += markdown;
    note = inboxNote;
  } else {
    note = await vault.create(path, markdown);
  }
  if (duplicateSelections.length) new Notice(
    'Note created with "Duplicate Selection" in ambiguous relationship fields. Please correct manually: '
      + duplicateSelections.join('; '), 15000);
  if (!inboxNote) await workspace.getLeaf(false).openFile(note);
} catch (error) {
  new Notice(error.message);
}
%>
