<%*
const modalForm = app.plugins.plugins.modalforms.api;
const result = await modalForm.openForm("FAQ-answer");
if (!result || result.status !== "ok") return;

// The active file is assumed to be the parent AMA note.
const parentFile = app.workspace.getActiveFile();

if (!parentFile) {
  new Notice("No active parent file found.");
  return;
}

const folderPath = `${parentFile.parent.path}/Raw Questions/${parentFile.basename}`;

const asker = result.get("faqQuestioner") ?? "Unknown";
const question = result.get("faqQuestion") ?? "";
const extra = result.get("faqQuestionExtra") ?? "";
const source = result.get("faqSource") ?? "";
const answer = result.get("faqAnswer") ?? "";
const faqTagsRaw = result.get("faqTags") ?? [];
const parentCache = app.metadataCache.getFileCache(parentFile);
const parentDate = parentCache?.frontmatter?.date ?? "";
const answerLabel = result.get("answererLabel") ?? "";

function sanitizeFileName(name) {
  return String(name)
    .replace(/[\\/:*?"<>|#^[\]]/g, "")
    .replace(/\s+/g, " ")
    .trim();
}

function normalizeTags(tags) {
  if (!tags) return [];

  // Modal Forms may return tag fields as a JSON-stringified array:
  // "[\"Question/Environment\"]"
  if (typeof tags === "string") {
    const trimmed = tags.trim();

    if (trimmed.startsWith("[") && trimmed.endsWith("]")) {
      try {
        tags = JSON.parse(trimmed);
      } catch (e) {
        return [trimmed];
      }
    } else {
      return [trimmed].filter(Boolean);
    }
  }

  if (Array.isArray(tags)) {
    return tags
      .map(tag => String(tag).trim())
      .filter(Boolean);
  }

  return [String(tags).trim()].filter(Boolean);
}

function formatInlineTags(tags) {
  return tags
    .map(tag => {
      const cleanTag = String(tag).trim().replace(/^#/, "");
      return `#${cleanTag}`;
    })
    .join(" ");
}

const tags = normalizeTags(faqTagsRaw);
const inlineTags = formatInlineTags(tags);

const baseName = sanitizeFileName(asker) || "Unknown Questioner";

async function getAvailablePath(folderPath, baseName) {
  let candidateName = baseName;
  let candidatePath = `${folderPath}/${candidateName}.md`;
  let counter = 1;

  while (await tp.file.exists(candidatePath)) {
    candidateName = `${baseName} ${counter}`;
    candidatePath = `${folderPath}/${candidateName}.md`;
    counter++;
  }

  return { candidateName, candidatePath };
}

let extraShell;
if (extra) {
	extraShell = `>[!tip | co-block subt n-th] Extra Question
	> ${extra}`;
}

let answerShell = answer;
if (answerLabel) {
	answerShell = `**${answerLabel}:** ${answer}`;
}

const { candidateName, candidatePath } = await getAvailablePath(folderPath, baseName);

let childBody;
if (extra) {
	childBody = `---
amaQuestion: ${question}
amaQuestioner: ${asker}
amaResponse: ${answer}
---
> [!recite | subt embed co-o wm-tl center] ${question} *${asker} ([Source](${source}))*
> ${inlineTags}

---

${extraShell}

${answerShell}`;
} else {
childBody = `---
amaQuestion: ${question}
amaQuestioner: ${asker}
amaResponse: ${answer}
amaDate: ${parentDate}
---
> [!recite | subt embed co-o wm-tl center] ${question} *${asker} ([Source](${source}), ${parentDate})*
> ${inlineTags}

${answerShell}`
}

await app.vault.create(candidatePath, childBody);

const parentBody = await app.vault.read(parentFile);
const embedText = `\n![[${candidateName} | no-title clean lk-hvr]]\n
---
`;

await app.vault.modify(parentFile, parentBody + embedText);

new Notice(`Created FAQ note: ${candidateName}`);
-%>