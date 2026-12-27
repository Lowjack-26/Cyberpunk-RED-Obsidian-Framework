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

const { vault, workspace } = tp.app;
const duplicateSelections = [];
const modalForm = tp.app.plugins.plugins.modalforms?.api;
const dv = tp.app.plugins.plugins.dataview?.api;
const asText = value => String(value ?? "").trim();
if (!modalForm?.getFormByName || !dv?.pages) { new Notice("Enable Modal Forms and Dataview."); return; }
const savedForm = modalForm.getFormByName("new-ncart-location");
if (!savedForm?.fields) { new Notice("Modal Form new-ncart-location was not found."); return; }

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

const locationsRoot = `${world.path}/Locations`;


// Turn the Module + locationType into a filepath
const worldSource = JSON.stringify("Worlds");
const sources = {
  SelectLocationContainer: JSON.stringify("Worlds") + " and (#Location or #Category/Location)",
  SelectLocationOwnerGroup: worldSource + " and #Organization",
  SelectLocationOwner: worldSource + " and #Character and !#Generic",
  SelectSecurity: worldSource + " and #Organization",
  ncartConnections: worldSource + " and (#Location or #Category/Location)",
};

const template = vault.getFileByPath("z_Templates/World Objects/Locations/Template-NCART.md");

if (!template) {
  new Notice("The location body template could not be found.");
  return;
}

const form = savedForm;

const result = await modalForm.openForm(form);
if (result?.status !== "ok") return;

const data = result.getData();
const name = asText(data.PlaceName);
const selectedTypes = [...new Set([data.selectLocationType].flat().map(asText).filter(Boolean))];
if (selectedTypes.length !== 1) {
  new Notice("Select exactly one location type for this station's destination folder.");
  return;
}
const locationType = selectedTypes[0];
if (!locationType || /[\\/:*?"<>|\[\]\x00-\x1f]/.test(locationType)
    || /[. ]$/.test(locationType) || locationType === "." || locationType === "..") {
  new Notice("Select a valid location type in the NCART modal form.");
  return;
}
const destination = `${locationsRoot}/${locationType}`;
if (!name || /[\\/:*?"<>|\[\]\x00-\x1f]/.test(name) || name === "." || name === "..") {
  new Notice("Enter a valid location filename.");
  return;
}

const path = destination + "/" + name + ".md";
if (vault.getAbstractFileByPath(path)) {
  new Notice("A file already exists at " + path);
  return;
}

function toWikilink(fieldName, label) {
  return toWikilinkValue(asText(data[fieldName]), fieldName, label);
}

function toWikilinkValue(value, fieldName, label) {
  if (!value) return null;
  if (["SelectLocationOwnerGroup", "SelectLocationOwner"].includes(fieldName)
      && /^(Unknown|None)$/i.test(value)) {
    return /^unknown$/i.test(value) ? "Unknown" : "None";
  }

  if (/^\[\[[^\[\]\r\n]+\]\]$/.test(value)) return value;

  let pages = dv.pages(sources[fieldName]);
  if (fieldName === "ncartConnections") {
    pages = pages.where(page => [page.locationUse].flat().includes("Transportation/NCART") ||
      page.file.tags.some(tag => ["#Location/NCART", "#Category/Location/NCART", "#Transportation/NCART", "#Function/Transportation/NCART"].includes(tag)));
  }
  const matches = pages.file.array()
    .filter(file => file.name.toLowerCase() === value.toLowerCase());

  if (matches.length > 1) {
    duplicateSelections.push(label + ': ' + value);
    return "Duplicate Selection";
  }

  const file = matches[0];
  if (!file) return "[[" + value + "]]";
  return "[[" + file.path.replace(/\.md$/i, "") + "|" + file.name + "]]";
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
  frontmatter.tags = buildTags(frontmatter.tags, "Location/" + locationType);
  const lines = [data.ncartLine].flat().map(asText).filter(Boolean);
  if (lines.length) frontmatter.ncartLine = [...new Set(lines)];
  const connections = [data.ncartConnections].flat().map(asText).filter(Boolean);
  frontmatter.locationConnections = [...new Set(connections.map(value => {
    const link = toWikilinkValue(value, "ncartConnections", "Station connection");
    if (value.toLowerCase() === name.toLowerCase()) throw new Error("A station cannot connect to itself.");
    return link;
  }))];

  const parent = toWikilink("SelectLocationContainer", "Parent location");
  if (parent) frontmatter.locatedIn = parent;

  const owners = [
    toWikilink("SelectLocationOwnerGroup", "Owner organization"),
    toWikilink("SelectLocationOwner", "Owner character")
  ].filter(Boolean);
  if (owners.length) frontmatter.locationOwner = [...new Set([...[frontmatter.locationOwner].flat().filter(Boolean), ...owners])];

  const provider = toWikilink("SelectSecurity", "Security provider");
  if (provider) frontmatter.SecurityProvider = [provider, asText(data.SecurityIntensity) || null];
  for (const key of ["SecurityCode", "UtilityCode"]) {
    if (asText(data[key])) {
      const value = Number(data[key]);
      if (!Number.isFinite(value) || value < 0) throw new Error(key + " must be a nonnegative number.");
      frontmatter[key] = value;
    }
  }
  const source = asText(data.Source);
  if (source) frontmatter.Source = [source];

  const properties = stringifyYaml(frontmatter).trimEnd();
  const body = templateText.slice(info.contentStart)
    .trimStart()
    .replace(/\{\{description\}\}|Insert description here/, () => asText(data.EnterDescription));

  if (!vault.getFolderByPath(destination)) await vault.createFolder(destination);
  if (vault.getAbstractFileByPath(path)) throw new Error("A file already exists at " + path);
  const note = await vault.create(path, "---\n" + properties + "\n---\n\n" + body);
  if (duplicateSelections.length) new Notice(
    'Note created with "Duplicate Selection" in ambiguous relationship fields. Please correct manually: '
      + duplicateSelections.join('; '), 15000);
  await workspace.getLeaf(false).openFile(note);
} catch (error) {
  new Notice(error.message);
}
%>
