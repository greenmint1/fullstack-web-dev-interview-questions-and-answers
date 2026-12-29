---
name: interview-qa
description: Create a markdown file of 150 interview questions and answers (50 easy, 50 moderate, 50 advanced) for a specific technology, framework, language, or tool. Use whenever the user asks to add, create, or generate interview questions and answers for a technology, e.g. "add interview questions and answers for DynamoDB". Also use for cross-technology topics: "translate X into Y and Z", "compare X" or "X to natural language".
---

# Interview Questions and Answers Generator

Create one markdown file containing 150 interview questions and answers for the requested technology: 50 easy, 50 moderate, 50 advanced.

If the user asks for a different count (for example "150 easy, 150 medium and 150 advanced"), use N per section instead of 50 everywhere below: sections become `(1-N)`, `(N+1-2N)`, `(2N+1-3N)` and the total is 3N. `toc.py` reads N from the `# Easy Questions (1-N)` header, so no flag or copy of the script is needed.

## Step 1: Pick the file location and name

- Place the file in the folder that best matches the technology's category. All category folders live inside `docs/`. Category folders: `docs/front-end/`, `docs/back-end/`, `docs/cloud/`, `docs/devops/`, `docs/ai-engineering/`, `docs/optimization/`, `docs/system-design/`, `docs/mix/`. Use `docs/mix/` only if nothing else fits. Create a new category folder only if the user asks, and always inside `docs/`.
- The folder structure must mirror the `README.md` categorization. Every `####` subcategory in the README has a matching kebab-case subfolder under its `###` category folder, for example `#### AWS` under `### Cloud` maps to `docs/cloud/aws/`, and `#### Libs` under `### Front End` maps to `docs/front-end/libs/`. Current subfolders:
  - `docs/back-end/`: `db/`, `languages/`, `frameworks/`, `libs/`, `other/`
  - `docs/cloud/`: `aws/`, `other/`
  - `docs/front-end/`: `languages/`, `frameworks/`, `chart-libs-angular/`, `chart-libs-js/`, `chart-libs-react/`, `libs/`, `libs-angular/`, `libs-react/`, `libs-tanstack/`, `ui-libs-angular/`, `ui-libs-react/`, `other/`
  - `docs/ai-engineering/`: `apis/`, `agents/`, `frameworks/`, `rag/`, `tools/`, `other/`
  - `docs/system-design/`: `back-end/`, `data-and-infrastructure/`, `front-end/`
- If a category has subcategories, put the file in the matching subfolder, never directly in the category folder. Use `other/` only if no other subcategory fits.
- If the README gets a new subcategory (or a category gets subcategories for the first time), create the matching subfolder, move the files listed under it there, and update their README links so the folders and the README stay in sync.
- Name the file in lowercase kebab-case: `dynamodb.md`, `react-unit-testing.md`, `redux-toolkit.md`.
- Before writing, check whether the file already exists with `wc -c <file>`. Empty (0-byte) or title-only files are placeholders created for TODO items: fill them without asking. If the file already has questions, ask the user whether to overwrite it or stop.
- Always write in clear, natural language and avoid fancy wording or phrasing that makes the content sound AI-generated, even if the user doesn't ask. Avoid words like delve, crucial, leverage, seamless, comprehensive, furthermore, moreover, and em dashes. `toc.py` (Step 6) flags these, so don't write your own grep for them.
- Steps 3-4 fully define the file format, so don't read whole files to learn it. To match tone, read only the first questions of one existing file (for example `grep -n -A12 '^## 1:' docs/front-end/frameworks/angular.md | head -40`). To find where the README entry goes, `grep` the README for the target `###`/`####` section instead of reading the whole file.

## Step 2: Verify the current state of the technology

Do not rely on memory alone.

- Use web search or the official documentation to find the latest stable version and its current APIs, features, and best practices.
- If this takes more than a few searches or page fetches, delegate it to a `general-purpose` subagent and have it return a compact fact sheet (current version, SDK/package names, current APIs with exact names, what is deprecated or removed, source URLs) instead of fetching dozens of pages into the main conversation. When a docs site redirects to another domain, fetch the target domain directly from then on.
- Note what is deprecated or removed. Teach the modern approach first. Mention legacy approaches only where candidates will still meet them in real projects, and label them as legacy.
- Do not invent APIs, flags, or method names. If unsure that something exists, check it or leave it out.

## Step 3: File structure

The file must follow this exact structure:

1. `# <Technology> Interview Questions and Answers` as the H1 title, then a blank line and `_Last updated: <Month> <Day>, <Year>_` with the current date.
2. A short intro paragraph (2-4 sentences) stating the question count, the difficulty split, and which version of the technology the answers target.
3. `## Table of Contents` that lists every question, not just the sections:
   - First, links to the three sections:
     - `- [Easy Questions (1-50)](#easy-questions-1-50)`
     - `- [Moderate Questions (51-100)](#moderate-questions-51-100)`
     - `- [Advanced Questions (101-150)](#advanced-questions-101-150)`
   - Then a `###` subheading per section (`### Easy Questions (1-50)` and so on), each followed by a bullet list linking to every question in that section, for example `- [1: What is Angular?](#1-what-is-angular)`. The link text is the question heading exactly as written.
   - Then a `---` line to separate the table of contents from the questions.
4. Three main sections, in this order, each with a `#` header:
   - `# Easy Questions (1-50)`
   - `# Moderate Questions (51-100)`
   - `# Advanced Questions (101-150)`

`docs/front-end/frameworks/angular.md` is the reference for this layout.

Translate topics ("translate X into Y and Z") use the same layout, plus:

- File name `translate-<source>-into-<target-a>-<target-b>.md`, in the source technology's folder.
- Early questions map terms between the technologies in a markdown table (source first, then each target).
- Later answers give one bold label line per technology (`**MongoDB**`, `**SQL**`, ...), each followed by its own code block, in the same order every time.
- References: `docs/back-end/db/translate-mongodb-into-sql-bigquery-redis-snowflake-dynamodb-firebase-elasticsearch.md` and `docs/front-end/frameworks/translate-angular-into-react-nextjs-vuejs.md`. Grep one or two answers; don't read large ranges.

## Step 4: Question format

Number questions continuously from 1 to 150 across the whole file. Do not restart numbering per section. Each question is a `##` heading, so it gets an anchor the table of contents can link to:

```
## 1: What is <concept>?

Answer text.

## 2: How do you <task>?

Answer text, with a code example if useful.
```

Table of contents anchors follow GitHub's heading slug rules: lowercase, drop every character that isn't a letter, number, underscore, hyphen or space, then turn each space into a hyphen. For example, `## 12: How does Object.groupBy work?` becomes `#12-how-does-objectgroupby-work`. Keep question headings free of backticks and markdown formatting so the link text and anchors stay clean. Avoid names wrapped in double underscores too: Prettier rewrites `__proto__` as `**proto**`, so write "the proto key" instead (a one-sided prefix like `__Host-` is fine). The same goes for `*` and `**`: write "args and kwargs", not `*args and **kwargs`. Square brackets (`[hidden]`, `[]`) are fine.

## Step 5: Content rules

- **Easy (1-50):** fundamentals, core concepts, terminology, basic syntax, and common everyday usage.
- **Moderate (51-100):** practical usage, common patterns, configuration, integration with other tools, debugging, and trade-offs.
- **Advanced (101-150):** internals, architecture, performance tuning, scalability, security, edge cases, design decisions, and scenario-based questions.
- Add a code example wherever it helps the answer, in fenced code blocks with the correct language tag. Code must be correct, runnable, and use current APIs.
- When the programming language for code examples has to be chosen (for example, for Redis, Docker, AWS SDKs, databases or algorithms), use JavaScript and Node.js, unless the topic itself is a specific language (for example, Python or Go).
- Write those JavaScript snippets in TypeScript, unless the topic is plain JavaScript itself (for example, JavaScript language or vanilla DOM topics). For example, React, Node.js, Express or Redis Q&A use TypeScript.
- Keep answers concise but complete: 2-6 sentences for conceptual answers, plus code where needed.
- No duplicate or near-duplicate questions. Each question must cover a distinct topic.
- Cover the technology broadly: every major feature area should appear at least once.
- Phrase questions the way real interviewers ask them.

## Step 6: Writing process

150 Q&As is too large for a single write. Work in batches, and use subagents to split the work and run it in parallel wherever possible:

1. Create the file with the title, intro, and the section links of the table of contents.
2. Before writing answers, draft the full list of 150 question headings yourself, so there are no duplicates and every major feature area is covered.
3. Split the list into batches of about 25 and give each batch to its own `general-purpose` subagent, all launched in the same message so they run in parallel. Give each one: its exact question numbers and headings, the Step 2 fact sheet, the target version, the Step 4-5 rules, and the language rule from Step 1. Each subagent writes only its own part file in the scratchpad and returns just the path, not the content. Write a batch yourself only if it is small. Then join the parts in numerical order with `cat` so the numbering stays continuous. Write each batch with the Write tool to a part file in the scratchpad (`part1.md`, `part2.md`, ...) and join them with `cat`. Don't put large content in `cat <<'EOF'` heredocs: this machine's bash 3.2 refuses or breaks on big heredocs containing backticks.
4. Once all questions are written, run `python3 .claude/skills/interview-qa/toc.py <file>` (it works for any per-section count; `--per-section N` forces one). It rebuilds the full table of contents (section links, per-section question links, `---`) and then verifies the file. Don't write your own TOC script.
5. The same run verifies the file: `_Last updated_` line, exactly 150 questions numbered 1-150 with no gaps or duplicates, each in the right section, 150 question links in the TOC, every link pointing to an existing heading anchor, no backticks in headings, and all code blocks closed. Fix anything it reports and re-run until it prints `OK`. Use `--check` to verify without rebuilding.
6. Report the file path and a one-line summary when done.

## Step 7: Register the technology in README.md

`README.md` lists every technology covered by this repo. After the Q&A file is complete, add the new technology to that list.

- Follow the existing format exactly: same bullet or table style, same link style, same capitalization pattern, same grouping.
- If the README groups technologies by category (front-end, back-end, and so on) and subcategory (Cloud, Languages, Frameworks, Libs, Other), add the entry under the category and subcategory that match the folder and subfolder the file was placed in. If a matching group doesn't exist, create one in the same style as the others and create the matching subfolder.
- Keep the existing ordering convention. If the list is alphabetical, insert the entry alphabetically. If it is not sorted, append it at the end of its group.
- The link must point to the new file's relative path, for example `docs/back-end/other/dynamodb.md`.
- Do not add a duplicate. If the technology is already listed, update that entry's link instead of adding a second one.
- Do not change any other part of the README, except the `_Last updated_` line: set it to the current date by pattern, not by its expected old value, because other sessions may have changed it already: `sed -i '' "s/^_Last updated: .*_$/_Last updated: $(date '+%B %-d, %Y')_/" README.md`.

## Step 8: Check off TODO.md

If `TODO.md` lists the topic, change its `- [ ]` to `- [x]` (for example `sed -i '' 's/^- \[ \] Caching strategies$/- [x] Caching strategies/' TODO.md`). Leave everything else in `TODO.md` alone. If the topic isn't listed, skip this step.

## Step 9: Final check and report

- Confirm the README entry exists, appears exactly once, and its link path matches the actual file path.
- Report back with the Q&A file path, the README line that was added or changed, and a one-line summary.
- Other sessions may be writing Q&A files at the same time. Ignore uncommitted `docs/` files you didn't create: don't touch, commit or report them.
