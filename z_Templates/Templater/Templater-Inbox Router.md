<%*
const target = tp.config.target_file;
if (!target || target.parent?.path !== "_Inbox") return;
if ((await tp.app.vault.read(target)).trim()) {
  new Notice("Inbox Router only processes blank notes.");
  return;
}
const types = ["Character", "Location", "Organization", "Other"];
const type = await tp.system.suggester(types, types, false, `What kind of note is ${target.basename}?`);
if (!type || type === "Other") return;
const template = tp.app.vault.getFileByPath(`z_Templates/Templater/Templater-Create ${type}.md`);
if (!template) throw new Error("Creation template not found: " + type);
tR += await tp.file.include(template);
%>
