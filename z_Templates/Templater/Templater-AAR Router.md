<%*
const { vault } = tp.app;
const target = tp.config.target_file;
const templates = {
  "AARs/Judebug": "z_Templates/AARs/Template - AAR Jude.md",
  "AARs/Mako": "z_Templates/AARs/Template - AAR Mako.md",
  "AARs/Peregrine": "z_Templates/AARs/Template - AAR Peregrine.md",
};
try {
  // Ignore attachments/subfolders and protect notes that already contain text.
  const folder = target?.parent?.path;
  const templatePath = templates[folder];
  if (!templatePath) return;
  if ((await vault.read(target)).trim()) {
    new Notice("AAR Router only processes blank notes.");
    return;
  }
  const template = vault.getFileByPath(templatePath);
  if (!template) throw new Error("Missing AAR template: " + templatePath);
  const today = tp.date.now("YYYY-MM-DD");
  const templateText = await vault.cachedRead(template);
  const info = tp.obsidian.getFrontMatterInfo(templateText);
  if (!info.exists) throw new Error("AAR template requires frontmatter.");
  if (!/^Date:[^\r\n]*$/m.test(info.frontmatter)) throw new Error("AAR template requires a Date field.");
  const frontmatter = info.frontmatter.replace(/^Date:[^\r\n]*$/m, "Date: " + today);
  const candidates = await Promise.all(vault.getMarkdownFiles()
    .filter(file => file.path !== target.path && file.parent?.path === folder)
    .map(async file => {
      const content = await vault.cachedRead(file);
      const meta = tp.obsidian.getFrontMatterInfo(content);
      const date = meta.exists && /^Date:[ \t]*["']?(\d{4}-\d{2}-\d{2})(?:["']?[ \t]*(?:#.*)?)$/m.exec(meta.frontmatter)?.[1];
      return date && date <= today ? { file, date } : null;
    }));
  const previous = candidates.filter(Boolean).sort((a, b) =>
    b.date.localeCompare(a.date) || b.file.basename.localeCompare(a.file.basename, undefined, { numeric: true })
  )[0]?.file;
  // Escape the alias separator because the link is inside a Markdown table.
  const link = previous ? "[[" + previous.path.replace(/\.md$/i, "") + "\\|" + previous.basename + "]]" : "";
  let body = templateText.slice(info.contentStart).trimStart();
  const table = /(^\|[ \t]*Previous[^\r\n]*\r?\n\|[^\r\n]*\r?\n)\|[^\r\n]*/m;
  if (!table.test(body)) throw new Error("AAR template requires a Previous/Next table.");
  body = body.replace(table, (_, header) => header + "| " + link + " |   |");
  if (!/^\*[ \t]*IRL Date:[^\r\n]*$/m.test(body)) throw new Error("AAR template requires an IRL Date line.");
  body = body.replace(/^(\*[ \t]*IRL Date:)[^\r\n]*$/m, (_, label) => label + " " + today);
  if ((await vault.read(target)).trim()) throw new Error("Note is no longer blank; AAR creation canceled.");
  tR += "---\n" + frontmatter.trimEnd() + "\n---\n\n" + body;
} catch (error) {
  console.error("AAR Router:", error);
  new Notice(error.message ?? String(error));
}
%>
