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
const inboxNote = tp.config.template_file?.path === "z_Templates/Templater/Templater-Inbox Router.md" ? tp.config.target_file : null;
if (inboxNote && (inboxNote.parent?.path !== "_Inbox" || (await vault.read(inboxNote)).trim())) {
  new Notice("Inbox routing requires a blank note directly in _Inbox.");
  return;
}

const duplicateSelections = [];
const text = value => String(value ?? "").trim();
const list = value => [...new Set([value].flat().map(text).filter(Boolean))];
try {
  const api = tp.app.plugins.plugins.modalforms?.api;
  const dv = tp.app.plugins.plugins.dataview?.api;
  if (!api?.getFormByName || !api?.openForm || !dv?.pages) {
    throw new Error("Enable Modal Forms and Dataview.");
  }
  const saved = api.getFormByName("new-organization");
  if (!saved?.fields) throw new Error('Modal Form "new-organization" was not found.');
  const worlds = vault.getAllFolders()
    .filter(folder => folder.parent?.path === "Worlds")
    .filter(folder => vault.getFolderByPath(`${folder.path}/Organizations`))
    .sort((a, b) => a.name.localeCompare(b.name));
  if (!worlds.length) throw new Error("No world module has an Organizations folder.");
  const world = await tp.system.suggester(folder => folder.name, worlds, false, "What module is this organization in?");
  if (!world) return;
  const templatePath = "z_Templates/World Objects/Organizations/Template-Organization.md";
  const template = vault.getFileByPath(templatePath);
  if (!template) throw new Error("Organization template was not found.");
  const source = JSON.stringify("Worlds");
  const sources = {
    SelectOrgLeader: source + " and #Character and !#Generic",
    SelectOrgPartOf: source + " and #Organization",
    SelectHQLocation: source + " and (#Location or #Category/Location)",
    SelectOperatingArea: source + " and (#Location or #Category/Location)",
  };
  const form = saved;
  const result = await api.openForm(form, inboxNote ? { values: { OrgName: inboxNote.basename } } : undefined);
  if (result?.status !== "ok") return;
  const data = result.getData();
  const name = text(data.OrgName);
  if (!name || /[\\/:*?"<>|\[\]\x00-\x1f]/.test(name) || /[. ]$/.test(name)
      || /^(CON|PRN|AUX|NUL|COM[1-9]|LPT[1-9])(?:\.|$)/i.test(name)) {
    throw new Error("Enter a valid organization filename.");
  }
  const type = data.SelectOrgType === "CrimeGroup" ? "Criminal" : text(data.SelectOrgType);
  const organizationsRoot = `${world.path}/Organizations`;
  function organizationFolder(type) {
    if (!type) return organizationsRoot;
    if (["Group", "Other Group"].includes(type)) return `${organizationsRoot}/Group`;
    if (/[\\/:*?"<>|\[\]\x00-\x1f]/.test(type) || /[. ]$/.test(type)) {
      throw new Error("Invalid organization type for a folder name.");
    }
    return `${organizationsRoot}/${type}`;
  }
  const destination = organizationFolder(type);
  const path = `${destination}/${name}.md`;
  if (vault.getAbstractFileByPath(path) && vault.getAbstractFileByPath(path) !== inboxNote) throw new Error("A file already exists at " + path);
  function link(value, field) {
    if (/^(unknown|none)\.?$/i.test(value)) {
      return value.toLowerCase().startsWith("unknown") ? "Unknown" : "None";
    }
    const explicit = /^\[\[([^\[\]\r\n]+)\]\]$/.exec(value);
    const target = explicit ? explicit[1].split("|")[0].replace(/\.md$/i, "") : value;
    const files = dv.pages(sources[field]).file.array();
    const matches = files.filter(file => (explicit ? file.path.replace(/\.md$/i, "") : file.name)
      .toLowerCase() === target.toLowerCase());
    if (matches.length > 1) {
      duplicateSelections.push(field + ': ' + value);
      return "Duplicate Selection";
    }
    if (matches.length === 1) {
      const file = matches[0];
      if (file.path === path && field === "SelectOrgPartOf") throw new Error("An organization cannot be its own parent.");
      return "[[" + file.path.replace(/\.md$/i, "") + "|" + file.name + "]]";
    }
    if (field === "SelectOrgPartOf" && target.toLowerCase() === name.toLowerCase()) {
      throw new Error("An organization cannot be its own parent.");
    }
    return explicit ? value : "[[" + value + "]]";
  }
  const { getFrontMatterInfo, parseYaml, stringifyYaml } = tp.obsidian;
  const original = await vault.cachedRead(template);
  const info = getFrontMatterInfo(original);
  if (!info.exists) throw new Error("Organization template has no frontmatter.");
  const fm = parseYaml(info.frontmatter);
  if (!fm || typeof fm !== "object" || Array.isArray(fm)) throw new Error("Invalid template frontmatter.");
  if (type) fm.orgType = [type];
  fm.tags = buildTags(fm.tags, type ? "Organization/" + type : "Organization");
  const activities = list(data.SelectOrgActivities)
    .map(value => value.replace(/^#?(Function|Activity)\//i, "")).filter(Boolean);
  if (activities.length) fm.orgActivities = [...new Set(activities)];
  for (const [field, property] of Object.entries({ Aliases: "aliases", Source: "Source" })) {
    const values = list(data[field]);
    if (values.length) fm[property] = values;
  }
  for (const [field, property] of Object.entries({ SelectOrgLeader: "orgLeader", SelectOrgPartOf: "orgPartOf",
    SelectHQLocation: "orgHQ", SelectOperatingArea: "locatedIn" })) {
    const values = list(data[field]).map(value => link(value, field));
    if (values.length) fm[property] = ["orgLeader", "locatedIn"].includes(property) ? values : values[0];
  }
  const body = original.slice(info.contentStart).trimStart()
    .replace(/^# Overview[ \t]*\r?\n/m, () => "# Overview\n\n" + text(data.EnterDescription) + "\n");
  if (vault.getAbstractFileByPath(path) && vault.getAbstractFileByPath(path) !== inboxNote) throw new Error("A file already exists at " + path);
  const markdown = "---\n" + stringifyYaml(fm).trimEnd() + "\n---\n\n" + body;
  if (!vault.getFolderByPath(destination)) await vault.createFolder(destination);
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
  console.error("Create Organization:", error);
  new Notice(error.message ?? String(error));
}
%>
