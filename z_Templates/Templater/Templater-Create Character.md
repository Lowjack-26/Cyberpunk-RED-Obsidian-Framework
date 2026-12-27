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

const generic = false;
// Run with "Templater: Insert template". Creates a separate character note.
  const { vault, workspace } = tp.app;
const inboxNote = tp.config.template_file?.path === "z_Templates/Templater/Templater-Inbox Router.md" ? tp.config.target_file : null;
if (inboxNote && (inboxNote.parent?.path !== "_Inbox" || (await vault.read(inboxNote)).trim())) {
  new Notice("Inbox routing requires a blank note directly in _Inbox.");
  return;
}

const duplicateSelections = [];
  const asText = value => String(value ?? "").trim();
  const asList = value => [...new Set([value].flat().map(asText).filter(Boolean))];
  const enabled = value => value === true || value === "true";

  try {
    const modalForm = tp.app.plugins.plugins.modalforms?.api;
    const dv = tp.app.plugins.plugins.dataview?.api;
    if (!modalForm?.getFormByName || !modalForm?.openForm) {
      throw new Error("Enable Modal Forms before creating a character.");
    }
    if (!dv?.pages) throw new Error("Enable Dataview before creating a character.");
    const savedForm = modalForm.getFormByName(generic ? "new-mook" : "new-character");
    if (!savedForm?.fields) throw new Error('Modal Form "new-character" could not be found.');

    const worlds = vault.getAllFolders()
      .filter(folder => folder.parent?.path === "Worlds")
      .filter(folder => vault.getFolderByPath(`${folder.path}/Characters`))
      .sort((a, b) => a.name.localeCompare(b.name));
    if (!worlds.length) throw new Error("No world module has a Characters folder.");
    const world = await tp.system.suggester(
      folder => folder.name, worlds, false, "What module is this character in?"
    );
    if (!world) return;
    let layout = generic ? "Simple" : "Full";

    const templatePath = generic
      ? "z_Templates/World Objects/Characters/Template - Mook.md"
      : "z_Templates/World Objects/Characters/Template - Character.md";
    const template = vault.getFileByPath(templatePath);
    if (!template) throw new Error("The character body template could not be found.");

    const worldSource = JSON.stringify("Worlds");
    const sources = {
      LocatedIn: worldSource + " and #Location and !#Generic",
      AssociatedGroups: worldSource + " and #Organization and !#Generic",
    };
    
    // Full-path wikilinks distinguish notes with the same name.
    const form = { ...savedForm, fields: savedForm.fields.map(field => ({ ...field, input: { ...field.input } })) };
    if (!generic) {
      if (!form.fields.some(field => field.name === "selectLayout")) form.fields.unshift({ name: "selectLayout", label: "Statblock layout", isRequired: true,
        input: { type: "select", source: "fixed", options: [
          { value: "Full", label: "Full" }, { value: "Simple", label: "Simple" }
        ] } });
    }
    const result = await modalForm.openForm(form, inboxNote ? { values: { Name: inboxNote.basename } } : undefined);
    if (result?.status !== "ok") return;
    const data = result.getData();
    if (!generic && enabled(data.boolStatblock)) { const selected = asText(data.selectLayout).toLowerCase() || "full"; layout = ({ full: "Full", simple: "Simple" })[selected]; }
    if (!["Full", "Simple"].includes(layout)) throw new Error("Choose Full or Simple statblock.");
    const name = asText(data.Name);
    if (!name || /[\\/:*?"<>|\[\]\x00-\x1f]/.test(name)
        || /[. ]$/.test(name)
        || /^(?:CON|PRN|AUX|NUL|COM[1-9]|LPT[1-9])(?:\.|$)/i.test(name)) {
      throw new Error("Enter a valid character filename (without path separators or brackets).");
    }
    const destination = `${world.path}/Characters${generic ? "/Generic" : asText(data.CharType) === "PC" ? "/Players" : ""}`;
    const path = `${destination}/${name}.md`;
    if (vault.getAbstractFileByPath(path) && vault.getAbstractFileByPath(path) !== inboxNote) throw new Error("A file already exists at " + path);

    function linksFor(fieldName) {
      const files = dv.pages(sources[fieldName]).file.array();
      return asList(data[fieldName]).map(value => {
        const link = /^\[\[([^\[\]\r\n]+)\]\]$/.exec(value);
        const target = link ? link[1].split("|")[0].replace(/\.md$/i, "") : value;
        const matches = files.filter(file => (link
          ? file.path.replace(/\.md$/i, "") : file.name).toLowerCase() === target.toLowerCase());
        if (matches.length > 1) {
          duplicateSelections.push(fieldName + ': ' + value);
          return "Duplicate Selection";
        }
        if (matches.length === 0) {
          // Preserve intentional links to notes that have not been created yet.
          return link ? value : "[[" + value + "]]";
        }
        const file = matches[0];
        return "[[" + file.path.replace(/\.md$/i, "") + "|" + file.name + "]]";
      });
    }

    function numberFor(key) {
      const value = data[key];
      if (value === null || value === undefined || asText(value) === "") return null;
      if (!["number", "string"].includes(typeof value)) throw new Error(`${key} must be a number.`);
      const number = Number(value);
      if (!Number.isFinite(number) || number < 0) throw new Error(`${key} must be a nonnegative number.`);
      return number;
    }

    const { getFrontMatterInfo, parseYaml, stringifyYaml } = tp.obsidian;
    const templateText = await vault.cachedRead(template);
    const info = getFrontMatterInfo(templateText);
    if (!info.exists) throw new Error("Missing YAML frontmatter in " + templatePath);
    const frontmatter = parseYaml(info.frontmatter);
    if (!frontmatter || typeof frontmatter !== "object" || Array.isArray(frontmatter)) {
      throw new Error("Expected YAML properties in " + templatePath);
    }
    const isPC = !generic && data.CharType === "PC";
    const oldTier = asText(data.CharType).replace(/^Hardened /, "");
    const tier = asText(data.CharDifficulty) || oldTier;
    const mechanical = [];
    if (generic) mechanical.push("Generic");
    if (!isPC && ["Everyday", "Mook", "LT", "Miniboss", "Boss"].includes(tier)) {
      mechanical.push(tier);
    }
    if (enabled(data.toggleHardened) || /^Hardened /.test(data.CharType)) mechanical.push("Hardened");
    frontmatter.tags = buildTags(frontmatter.tags,
      isPC ? "Character/PC" : "Character/NPC", data.CharTags, mechanical);
    for (const [field, property] of Object.entries({
      Aliases: "aliases", CharRole: "charRole", Gender: "Gender", Source: "Source",
    })) {
      const values = asList(data[field]);
      if (values.length) frontmatter[property] = values;
    }
    const age = numberFor("Age");
    if (age !== null) frontmatter.Age = age;
    for (const [field, property] of Object.entries({
      LocatedIn: "locatedIn", AssociatedGroups: "associatedGroup",
    })) {
      if (asList(data[field]).length) frontmatter[property] = linksFor(field);
    }

    let body = templateText.slice(info.contentStart).trimStart();
    body = body.replace(/(^## Summary\r?\n)(?:Lorem Ipsum|\{\{description\}\})/m,
      (_, heading) => heading + asText(data.EnterDescription));
    const statblockPattern = /^```statblock[^\r\n]*\r?\n[\s\S]*?^```[ \t]*\r?$/m;
    if (generic || enabled(data.boolStatblock)) {
      const block = { layout: "Cyberpunk RED " + layout, note: path, name };
      for (const [property, fields] of Object.entries({
        StatsLine1: ["statINT", "statREF", "statDEX", "statTECH", "statCOOL"],
        StatsLine2: ["statWILL", "statLUCK", "statMOVE", "statBOD", "statEMP"],
      })) {
        const values = layout === "Full" ? fields.map(numberFor) : [];
        if (layout === "Full" && values.some(value => value !== null)) block[property] = values;
      }
      if (layout === "Simple") {
        block.MookStatsLine = [numberFor("combatNumber"), numberFor("statInitiative"),
          numberFor("statCOOL"), numberFor(generic ? "statMOV" : "statMOVE")];
        delete frontmatter.StatsLine1;
        delete frontmatter.StatsLine2;
      }
      for (const [field, property] of Object.entries({
        combatNumber: "CombatNumber", HP: "HitPoints", Wounded: "SeriouslyWounded",
        DeathSave: "DeathSave", Reputation: "charReputation",
      })) {
        const value = numberFor(field);
        if (value !== null) block[property] = value;
      }
      for (const [field, property, label] of [
        ["charSkills", "skills", "Important Skill Bases"],
        ["charGear", "gear", "Gear"], ["charCyberware", "cyberware", "Cyberware"],
      ]) {
        const text = field === "charSkills" || generic || enabled(data.boolGear) ? asText(data[field]) : "";
        block[property] = text ? [{ name: label, desc: text }] : [];
      }
      if (asText(data.EnterNotes)) block.notes = asText(data.EnterNotes);
      if (generic || enabled(data.boolGear)) {
        for (let i = 1; i <= 3; i++) {
          const weapon = asText(data[`weapon${i}`]);
          if (!weapon) continue;
          block[`Weapon${i}`] = weapon;
          const damage = asText(data[`weapon${i}DMG`]);
          if (damage) block[`Weapon${i}Dmg`] = damage;
        }
        for (const part of ["Body", "Head"]) {
          const armor = asText(data[`armor${part}`]);
          if (armor) {
            block[`Armor${part}`] = armor;
          }
          const sp = numberFor(`armor${part}SP`);
          if (sp !== null) {
            block[`Armor${part}SP`] = sp;
          }
        }
      }
      const renderedBlock = "```statblock\n" + stringifyYaml(block).trimEnd() + "\n```";
      if (statblockPattern.test(body)) {
        body = body.replace(statblockPattern, () => renderedBlock);
      } else {
        body = body.trimEnd() + "\n\n## Statblock\n" + renderedBlock + "\n";
      }
    } else {
      // Remove only the template's statblock section, preserving later sections.
      body = body.replace(/^## Statblock[^\r\n]*\r?\n[\s\S]*?(?=^#{1,2} |$(?![\s\S]))/m, "");
    }

    // Recheck after form interaction; never overwrite an existing note.
    if (vault.getAbstractFileByPath(path) && vault.getAbstractFileByPath(path) !== inboxNote) throw new Error("A file already exists at " + path);
    if (!vault.getFolderByPath(destination)) await vault.createFolder(destination);
    const markdown = "---\n" + stringifyYaml(frontmatter).trimEnd() + "\n---\n\n" + body;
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
    console.error("Create Character:", error);
    new Notice(error.message ?? String(error));
  }
%>
