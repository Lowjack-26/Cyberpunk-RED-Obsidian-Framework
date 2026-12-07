```<%*
const dv = app.plugins.plugins["dataview"].api;
const openPublishPanel = app.commands.commands["publish:view-changes"].callback;

// Add as many filenames and queries as you'd like!
const fileAndQuery = new Map([
  [
    "Mayor's Desk List",
    `TABLE WITHOUT ID link(file.path, default(alises, file.name)) AS "Name", date AS "Date", choice(typeof(summary) = "array", join(summary, "<br>"), summary) AS "Notes" FROM "FAQs/Mayor's Desk" AND #AMA/DESK SORT choice(date = "Ongoing", date("9999-12-31"), date) DESC`,
  ],
  [
    "Discord AMA List",
    'TABLE WITHOUT ID link(file.path, join(aliases, ", ")) AS "Name", date AS "Date", summary AS "Notes" FROM "FAQs/Discord" AND #AMA/Discord SORT choice(date = "Ongoing", date("9999-12-31"), date) DESC',
  ],
    [
    "Mayor's Desk Blog List",
    `TABLE WITHOUT ID link(file.path, default(alises, file.name)) AS "Name", date AS "Date", choice(typeof(summary) = "array", join(summary, "<br>"), summary) AS "Notes" FROM "FAQs/Mayor's Desk (Blog)" AND #AMA/DESKBLOG SORT choice(date = "Ongoing", date("9999-12-31"), date) DESC`,
  ],
  [
    "Night City Council List",
    `TABLE WITHOUT ID link(file.path, default(alises, file.name)) AS "Name", date AS "Date", choice(typeof(summary) = "array", join(summary, "<br>"), summary) AS "Notes" FROM "FAQs/Night City Council" AND #AMA/COUNCIL SORT choice(date = "Ongoing", date("9999-12-31"), date) DESC`,
  ],
  [
    "Other Sources List",
    `TABLE WITHOUT ID link(file.path, default(alises, file.name)) AS "Name", date AS "Date", choice(typeof(summary) = "array", join(summary, "<br>"), summary) AS "Notes" FROM "FAQs/Other Sources" AND #AMA/OTHER SORT choice(date = "Ongoing", date("9999-12-31"), date) DESC`,
  ],
]);

await fileAndQuery.forEach(async (query, filename) => {
  if (!tp.file.find_tfile(filename)) {
    await tp.file.create_new("", filename);
    new Notice(`Created ${filename}.`);
  }
  const tFile = tp.file.find_tfile(filename);
  const queryOutput = await dv.queryMarkdown(query);
  const fileContent = `---\npublish: true\n---\n${queryOutput.value}`;
  try {
    await app.vault.modify(tFile, fileContent);
    new Notice(`Updated ${tFile.basename}.`);
  } catch (error) {
    new Notice("⚠️ ERROR updating! Check console. Skipped file: " + filename , 0);
  }
});
openPublishPanel();
%>```