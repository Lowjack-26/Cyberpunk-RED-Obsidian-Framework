<%*
const { vault, workspace } = tp.app;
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
  const result = await api.openForm(form);
  if (result?.status !== "ok") return;
  const data = result.getData();
  const name = text(data.OrgName);
  if (!name || /[\\/:*?"<>|\[\]\x00-\x1f]/.test(name) || /[. ]$/.test(name)
      || /^(CON|PRN|AUX|NUL|COM[1-9]|LPT[1-9])(?:\.|$)/i.test(name)) {
    throw new Error("Enter a valid organization filename.");
  }
  const path = `${world.path}/Organizations/${name}.md`;
  if (vault.getAbstractFileByPath(path)) throw new Error("A file already exists at " + path);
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
  fm.tags = [...new Set([...list(fm.tags).map(tag => tag.replace(/^#/, "")), "Organization"])];
  for (const [field, property] of Object.entries({ Aliases: "aliases", SelectOrgType: "orgType",
    SelectOrgActivities: "orgActivities", Source: "Source" })) {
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
  if (vault.getAbstractFileByPath(path)) throw new Error("A file already exists at " + path);
  const note = await vault.create(path, "---\n" + stringifyYaml(fm).trimEnd() + "\n---\n\n" + body);
  if (duplicateSelections.length) new Notice(
    'Note created with "Duplicate Selection" in ambiguous relationship fields. Please correct manually: '
      + duplicateSelections.join('; '), 15000);
  await workspace.getLeaf(false).openFile(note);
} catch (error) {
  console.error("Create Organization:", error);
  new Notice(error.message ?? String(error));
}
%>
