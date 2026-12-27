# TanStack Intent Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 questions and answers about TanStack Intent: 40 easy, 40 moderate and 40 advanced. The answers target `@tanstack/intent` 0.5.7, the latest npm release when this file was written. The package is still on 0.x, so command names and options can change between minor releases. Check the docs at tanstack.com/intent before you rely on an exact flag.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Intent?](#1-what-is-tanstack-intent)
- [2: What problem does TanStack Intent solve?](#2-what-problem-does-tanstack-intent-solve)
- [3: What is an Agent Skill?](#3-what-is-an-agent-skill)
- [4: What are the npm package name and the command name?](#4-what-are-the-npm-package-name-and-the-command-name)
- [5: Which Node.js version does the package need?](#5-which-nodejs-version-does-the-package-need)
- [6: Who uses the CLI, and how do the two groups differ?](#6-who-uses-the-cli-and-how-do-the-two-groups-differ)
- [7: Where do skills live inside a library package?](#7-where-do-skills-live-inside-a-library-package)
- [8: What fields does a SKILL.md frontmatter need?](#8-what-fields-does-a-skillmd-frontmatter-need)
- [9: How long can a skill description be?](#9-how-long-can-a-skill-description-be)
- [10: What is the length limit for a SKILL.md file?](#10-what-is-the-length-limit-for-a-skillmd-file)
- [11: What does intent list print?](#11-what-does-intent-list-print)
- [12: What does intent load do?](#12-what-does-intent-load-do)
- [13: What does the package and skill form look like?](#13-what-does-the-package-and-skill-form-look-like)
- [14: What does the --path flag do on intent load?](#14-what-does-the---path-flag-do-on-intent-load)
- [15: What does intent install write to your project?](#15-what-does-intent-install-write-to-your-project)
- [16: What is the intent-skills block?](#16-what-is-the-intent-skills-block)
- [17: Why does a package need the tanstack-intent keyword?](#17-why-does-a-package-need-the-tanstack-intent-keyword)
- [18: What does intent edit-package-json change?](#18-what-does-intent-edit-package-json-change)
- [19: What does intent setup copy into the repository?](#19-what-does-intent-setup-copy-into-the-repository)
- [20: What do the hooks from intent hooks install do?](#20-what-do-the-hooks-from-intent-hooks-install-do)
- [21: Is @tanstack/intent a runtime dependency of my app?](#21-is-tanstackintent-a-runtime-dependency-of-my-app)
- [22: Does installing a library with skills make its skills usable right away?](#22-does-installing-a-library-with-skills-make-its-skills-usable-right-away)
- [23: What is the intent.skills key in package.json?](#23-what-is-the-intentskills-key-in-packagejson)
- [24: What is the difference between intent.skills and intent.exclude?](#24-what-is-the-difference-between-intentskills-and-intentexclude)
- [25: What does a wildcard entry in intent.skills do?](#25-what-does-a-wildcard-entry-in-intentskills-do)
- [26: What does an exact skill entry allow?](#26-what-does-an-exact-skill-entry-allow)
- [27: What does the workspace: prefix mean in intent.skills?](#27-what-does-the-workspace-prefix-mean-in-intentskills)
- [28: How do you manage exclusions from the command line?](#28-how-do-you-manage-exclusions-from-the-command-line)
- [29: What do --global and --global-only do?](#29-what-do---global-and---global-only-do)
- [30: How do you hide Intent notices?](#30-how-do-you-hide-intent-notices)
- [31: What does intent maintainer validate check?](#31-what-does-intent-maintainer-validate-check)
- [32: What commands does the maintainer group contain?](#32-what-commands-does-the-maintainer-group-contain)
- [33: What is the default section order for a usage skill?](#33-what-is-the-default-section-order-for-a-usage-skill)
- [34: What does --json do on the Intent commands?](#34-what-does---json-do-on-the-intent-commands)
- [35: Does intent install ask questions?](#35-does-intent-install-ask-questions)
- [36: What does a minimal SKILL.md look like?](#36-what-does-a-minimal-skillmd-look-like)
- [37: What does intent help print?](#37-what-does-intent-help-print)
- [38: Is TanStack Intent only for TanStack libraries?](#38-is-tanstack-intent-only-for-tanstack-libraries)
- [39: Where can you read the official docs and source?](#39-where-can-you-read-the-official-docs-and-source)
- [40: What metadata fields does a skill use?](#40-what-metadata-fields-does-a-skill-use)

### Moderate Questions (41-80)

- [41: How does Intent find the skills in my project?](#41-how-does-intent-find-the-skills-in-my-project)
- [42: Does Intent scan globally installed packages by default?](#42-does-intent-scan-globally-installed-packages-by-default)
- [43: What happens if intent install runs without an intent.skills policy in a CI job?](#43-what-happens-if-intent-install-runs-without-an-intentskills-policy-in-a-ci-job)
- [44: What do the first-run choices save?](#44-what-do-the-first-run-choices-save)
- [45: Why does unchecking one skill under a broad rule save an exclusion?](#45-why-does-unchecking-one-skill-under-a-broad-rule-save-an-exclusion)
- [46: What does intent install do when permissions already exist?](#46-what-does-intent-install-do-when-permissions-already-exist)
- [47: What does intent install --review do?](#47-what-does-intent-install---review-do)
- [48: What does intent install --map add?](#48-what-does-intent-install---map-add)
- [49: What does intent install --dry-run do?](#49-what-does-intent-install---dry-run-do)
- [50: What is the difference between intent install and intent install --maintainer?](#50-what-is-the-difference-between-intent-install-and-intent-install---maintainer)
- [51: How does intent.skills work in a monorepo?](#51-how-does-intentskills-work-in-a-monorepo)
- [52: What happens when one entry in intent.skills is malformed?](#52-what-happens-when-one-entry-in-intentskills-is-malformed)
- [53: What does the deprecation notice about a missing intent.skills key mean?](#53-what-does-the-deprecation-notice-about-a-missing-intentskills-key-mean)
- [54: How does intent load resolve a short skill name?](#54-how-does-intent-load-resolve-a-short-skill-name)
- [55: When does intent load refuse to print a skill?](#55-when-does-intent-load-refuse-to-print-a-skill)
- [56: What error does a bad skill identity produce?](#56-what-error-does-a-bad-skill-identity-produce)
- [57: How does the session catalog from hooks stay within its limit?](#57-how-does-the-session-catalog-from-hooks-stay-within-its-limit)
- [58: How does the Claude Code edit gate decide that the agent checked for skills?](#58-how-does-the-claude-code-edit-gate-decide-that-the-agent-checked-for-skills)
- [59: What can the hook gate not verify?](#59-what-can-the-hook-gate-not-verify)
- [60: What is the difference between user scope and project scope for hooks?](#60-what-is-the-difference-between-user-scope-and-project-scope-for-hooks)
- [61: Why does hooks install skip Copilot in project scope?](#61-why-does-hooks-install-skip-copilot-in-project-scope)
- [62: What happens when Intent cannot build the session catalog?](#62-what-happens-when-intent-cannot-build-the-session-catalog)
- [63: How should I write a skill description so agents pick it?](#63-how-should-i-write-a-skill-description-so-agents-pick-it)
- [64: What is metadata.purpose for?](#64-what-is-metadatapurpose-for)
- [65: What are the skill type values, and when do you use framework?](#65-what-are-the-skill-type-values-and-when-do-you-use-framework)
- [66: What do the sources entries in SKILL.md look like?](#66-what-do-the-sources-entries-in-skillmd-look-like)
- [67: What does intent maintainer validate --fix change?](#67-what-does-intent-maintainer-validate---fix-change)
- [68: What does --patch on validate do?](#68-what-does---patch-on-validate-do)
- [69: How does --set-version fit into a release?](#69-how-does---set-version-fit-into-a-release)
- [70: What does intent maintainer setup create in a repository?](#70-what-does-intent-maintainer-setup-create-in-a-repository)
- [71: What does intent maintainer add create?](#71-what-does-intent-maintainer-add-create)
- [72: What does intent maintainer status report?](#72-what-does-intent-maintainer-status-report)
- [73: What does intent maintainer sync change?](#73-what-does-intent-maintainer-sync-change)
- [74: What does intent maintainer stale look for?](#74-what-does-intent-maintainer-stale-look-for)
- [75: What is the difference between maintainer stale and maintainer review?](#75-what-is-the-difference-between-maintainer-stale-and-maintainer-review)
- [76: How do you record the result of a review?](#76-how-do-you-record-the-result-of-a-review)
- [77: What does intent maintainer check combine?](#77-what-does-intent-maintainer-check-combine)
- [78: What is repository distribution in the maintainer workflow?](#78-what-is-repository-distribution-in-the-maintainer-workflow)
- [79: What does maintainer sync do for repository exports?](#79-what-does-maintainer-sync-do-for-repository-exports)
- [80: Why do you use maintainer setup before you write skills?](#80-why-do-you-use-maintainer-setup-before-you-write-skills)

### Advanced Questions (81-120)

- [81: How does the skills registry find packages?](#81-how-does-the-skills-registry-find-packages)
- [82: Why does Intent read package files instead of importing them?](#82-why-does-intent-read-package-files-instead-of-importing-them)
- [83: What are the six lifecycle stages that Intent describes?](#83-what-are-the-six-lifecycle-stages-that-intent-describes)
- [84: Why does a successful intent load not prove the agent used the skill?](#84-why-does-a-successful-intent-load-not-prove-the-agent-used-the-skill)
- [85: Does trust in one package extend to its dependencies?](#85-does-trust-in-one-package-extend-to-its-dependencies)
- [86: What risk remains when you allow an exact skill?](#86-what-risk-remains-when-you-allow-an-exact-skill)
- [87: How does Intent handle an invalid package.json in a parent directory?](#87-how-does-intent-handle-an-invalid-packagejson-in-a-parent-directory)
- [88: Why is the Yarn PnP exception needed?](#88-why-is-the-yarn-pnp-exception-needed)
- [89: Why is the git: source kind rejected?](#89-why-is-the-git-source-kind-rejected)
- [90: How does Intent find the workspace root?](#90-how-does-intent-find-the-workspace-root)
- [91: Why do skills ship inside the npm package and not on a separate website?](#91-why-do-skills-ship-inside-the-npm-package-and-not-on-a-separate-website)
- [92: How does Intent keep skill guidance and the installed library in step?](#92-how-does-intent-keep-skill-guidance-and-the-installed-library-in-step)
- [93: What does intent maintainer validate check in code examples?](#93-what-does-intent-maintainer-validate-check-in-code-examples)
- [94: How do you show a before and an after example without failing the check?](#94-how-do-you-show-a-before-and-an-after-example-without-failing-the-check)
- [95: When does a completed skill review become stale again?](#95-when-does-a-completed-skill-review-become-stale-again)
- [96: What do the generated GitHub workflows do?](#96-what-do-the-generated-github-workflows-do)
- [97: Why does the generated workflow split read and write jobs?](#97-why-does-the-generated-workflow-split-read-and-write-jobs)
- [98: How should a CI job treat the output of a review or skill?](#98-how-should-a-ci-job-treat-the-output-of-a-review-or-skill)
- [99: Can an agent get around the hook edit gate?](#99-can-an-agent-get-around-the-hook-edit-gate)
- [100: How do you call Intent from your own Node.js code?](#100-how-do-you-call-intent-from-your-own-nodejs-code)
- [101: How do you handle a policy refusal in code?](#101-how-do-you-handle-a-policy-refusal-in-code)
- [102: How do monorepo maintainers organize planning records?](#102-how-do-monorepo-maintainers-organize-planning-records)
- [103: What does each planning record own?](#103-what-does-each-planning-record-own)
- [104: What happened to the old top-level commands?](#104-what-happened-to-the-old-top-level-commands)
- [105: Is there a scaffold command?](#105-is-there-a-scaffold-command)
- [106: What replaced setup-github-actions?](#106-what-replaced-setup-github-actions)
- [107: How do repair and validate --fix differ?](#107-how-do-repair-and-validate---fix-differ)
- [108: What happens when two installed copies of one package have different versions?](#108-what-happens-when-two-installed-copies-of-one-package-have-different-versions)
- [109: What is the trade-off of scanning global packages?](#109-what-is-the-trade-off-of-scanning-global-packages)
- [110: How do you check that a skill is picked by the agent for the right task?](#110-how-do-you-check-that-a-skill-is-picked-by-the-agent-for-the-right-task)
- [111: A monorepo has three skill packages. How do you allow only one?](#111-a-monorepo-has-three-skill-packages-how-do-you-allow-only-one)
- [112: A consumer gets "is not listed in intent.skills". What do you tell them?](#112-a-consumer-gets-is-not-listed-in-intentskills-what-do-you-tell-them)
- [113: CI fails maintainer check after a source change. What is the fix?](#113-ci-fails-maintainer-check-after-a-source-change-what-is-the-fix)
- [114: When should a fact live in a skill and when should it live in the docs?](#114-when-should-a-fact-live-in-a-skill-and-when-should-it-live-in-the-docs)
- [115: What is the design trade-off of an explicit allowlist?](#115-what-is-the-design-trade-off-of-an-explicit-allowlist)
- [116: What does TanStack Intent not do as of version 0.5.7?](#116-what-does-tanstack-intent-not-do-as-of-version-057)
- [117: How do you measure whether skills help an agent?](#117-how-do-you-measure-whether-skills-help-an-agent)
- [118: How does a dependency update change what an agent reads?](#118-how-does-a-dependency-update-change-what-an-agent-reads)
- [119: How do you keep a release pipeline honest about skill versions?](#119-how-do-you-keep-a-release-pipeline-honest-about-skill-versions)
- [120: What should never go into a skill for a public package?](#120-what-should-never-go-into-a-skill-for-a-public-package)

---

# Easy Questions (1-40)

## 1: What is TanStack Intent?

It is a CLI published as `@tanstack/intent`. Library maintainers use it to generate, validate and ship Agent Skills inside their npm packages. Consumers use it to find those skills in their installed dependencies and load them into an AI coding agent. The package is MIT licensed.

## 2: What problem does TanStack Intent solve?

AI coding agents often guess how a library works, and their training data can be older than the version you installed. A skill is a short guide written by the library team. Intent ships that guide in the same npm package as the code, so the guide and the installed version stay in step.

## 3: What is an Agent Skill?

An Agent Skill is a folder that holds a `SKILL.md` file. The file starts with YAML frontmatter that has a `name` and a `description`, followed by a markdown body with the instructions. Intent follows the open Agent Skills format and reads a few extra fields on top of it, such as `metadata`, `sources` and `requires`.

## 4: What are the npm package name and the command name?

The package is `@tanstack/intent` and the binary is `intent`. Run it through your package manager, for example `npx intent list`. The guidance that Intent writes into your repository uses the package manager it detects in the project.

## 5: Which Node.js version does the package need?

The `engines` field in the package says `>=20.12.0`. Older Node versions will refuse to install or run it.

## 6: Who uses the CLI, and how do the two groups differ?

Consumers are developers who use a library and want its skills. They run `list`, `load`, `install`, `hooks` and `exclude`. Maintainers own the library and write its skills. They run the `maintainer` group, which covers setup, authoring, validation, review and release checks.

## 7: Where do skills live inside a library package?

Skills live in a `skills/` directory in the package. A typical layout is `skills/<task-name>/SKILL.md`, where the folder name is the skill name. If the package has a `files` allowlist, that list must include the skills folder, or npm will leave the skills out of the published tarball. `intent edit-package-json` adds those entries for you.

## 8: What fields does a SKILL.md frontmatter need?

The required fields are `name` and `description`. The `name` may use only lowercase letters, numbers and hyphens. It can be at most 64 characters long, and it must match the name of the folder that holds the file.

## 9: How long can a skill description be?

The `description` can be at most 1024 characters. Intent's guidance suggests starting it with "Use when" and then naming the concrete developer tasks it covers. Agents read this field to decide whether a skill fits the task at hand.

## 10: What is the length limit for a SKILL.md file?

`intent maintainer validate` rejects a `SKILL.md` longer than 500 lines. Long material belongs in reference files under a `references/` folder. The main file should link to them with a relative Markdown link.

## 11: What does intent list print?

It prints the packages that ship skills and the skills the current policy allows. For each skill it shows the name, the description and a ready-to-run `load` command. Use `--json` when a script needs the same data.

## 12: What does intent load do?

It takes a skill identity in the form `<package>#<skill>`, finds the matching skill in the installed package, and prints its `SKILL.md` content. The content matches the version of the package that is installed in your project.

```bash
npx intent load @acme/widgets#caching
```

## 13: What does the package and skill form look like?

The part before `#` is the npm package name, with its scope if it has one. The part after `#` is the skill name. Sub-skills use a slash, so `@acme/widgets#core/fetching` loads the `fetching` skill inside the `core` group.

## 14: What does the --path flag do on intent load?

It prints the resolved file path to the skill instead of the file content. Use it when you want to debug which file Intent found.

## 15: What does intent install write to your project?

It creates or updates a managed `intent-skills` block in an agent config file. The block tells the agent to run `intent list`, load the most specific skill and apply it before editing. If a file that already has an `intent-skills` block exists, Intent updates it in place. Otherwise it uses `AGENTS.md` as the default target.

## 16: What is the intent-skills block?

It is a section that Intent manages inside a file such as `AGENTS.md` or `CLAUDE.md`. Intent replaces only its own block when it runs again, so text you wrote around it stays put. Keep your own instructions outside the block.

## 17: Why does a package need the tanstack-intent keyword?

The Agent Skills registry looks for npm packages with that keyword. It then reads the `skills/**/SKILL.md` files in each tarball and indexes them. `intent edit-package-json` and `intent maintainer sync` add the keyword for you.

## 18: What does intent edit-package-json change?

It needs a valid `package.json` in the current directory. It makes sure `keywords` contains `tanstack-intent` and that `files` contains the entries needed to publish skills. It keeps the existing indentation.

## 19: What does intent setup copy into the repository?

It copies the `check-skills.yml` GitHub Actions workflow into `.github/workflows/`. It skips any file that already exists at the destination. The copied workflow pins the full commit SHA of the Intent release, not a mutable tag.

## 20: What do the hooks from intent hooks install do?

They start a session with a short catalog of the skills that are available. They also block edit tools until the agent runs a recognized `intent list` or `intent load` command. Hooks exist for Claude Code, Codex and GitHub Copilot CLI. Each agent has its own install location.

## 21: Is @tanstack/intent a runtime dependency of my app?

No. The quick start for consumers says to add it as a development dependency. It is a tool for you and your agent, not code that your app ships.

## 22: Does installing a library with skills make its skills usable right away?

Not always. Intent first finds the skills in your installed packages. Then it checks the `intent.skills` allowlist in your `package.json`. A skill that is not on the allowlist does not show up in `list` and cannot be loaded. If you have no `intent.skills` key at all, discovery shows everything and prints a deprecation notice.

## 23: What is the intent.skills key in package.json?

It is an allowlist of packages and skills that the agent may use. It lives under the `intent` key in `package.json`. Each entry names a package, a package pattern, or one exact skill.

```json
{
  "intent": {
    "skills": ["@acme/widgets", "@tanstack/*", "@acme/tools#caching"]
  }
}
```

## 24: What is the difference between intent.skills and intent.exclude?

`intent.skills` decides what is allowed in the first place. `intent.exclude` runs after that and removes packages or skills, even when `intent.skills` allows them. Use `exclude` to block one noisy skill inside a package you trust.

## 25: What does a wildcard entry in intent.skills do?

It permits every discovered package from every scope and source kind. Intent prints a notice that unvetted skills may reach your agent. Most projects should use a narrower list.

## 26: What does an exact skill entry allow?

It allows only the `caching` skill in that package. A package entry like `@acme/widgets` allows every skill in the package, including skills added later. Exact entries stay narrow, but the skill text can still change when the dependency updates.

## 27: What does the workspace: prefix mean in intent.skills?

It names a package in the current workspace instead of one from npm. For example, `workspace:@scope/internal` allows the skills of that workspace package. Bare names only match npm sources, so the two kinds stay separate.

## 28: How do you manage exclusions from the command line?

Use `intent exclude` with an action. `intent exclude list` shows the patterns, `intent exclude add <pattern>` adds one, and `intent exclude remove <pattern>` removes it. Add `--json` to `list` when a script needs the output.

```bash
npx intent exclude add "@acme/widgets#experimental-*"
npx intent exclude list --json
```

## 29: What do --global and --global-only do?

By default Intent only scans project packages. `--global` adds packages installed globally after the project packages. `--global-only` scans only the global packages. Global scanning is opt-in.

## 30: How do you hide Intent notices?

Pass `--no-notices` to a single command. For CI or wrapper scripts, set the environment variable `INTENT_NO_NOTICES=1`. Discovery and resolution warnings still show, and the notice about `"skills": ["*"]` also stays visible.

## 31: What does intent maintainer validate check?

It checks each `SKILL.md` for structure. It looks at the frontmatter, the required fields, the name rules, the metadata shape and the length limits. It also checks relative links and the TypeScript or JavaScript code blocks against the library's exports. It does not run the examples.

## 32: What commands does the maintainer group contain?

The group includes `setup`, `add`, `meta`, `validate`, `remove`, `status`, `sync`, `review`, `check` and `stale`. Each one covers a step in the maintainer workflow. Run `npx intent maintainer --help` to see what each step writes.

## 33: What is the default section order for a usage skill?

The order is Setup, then Core Patterns, then Common Mistakes. A complete skill also ends with a Completion section that says how to check the task worked, and it may have a References section. Only include a section when it has content that the library supports.

## 34: What does --json do on the Intent commands?

It prints the result as structured JSON instead of text. The `list` and `load` commands support it, and so do several maintainer commands such as `review` and `stale`. Scripts and CI jobs should use it rather than parsing the text output.

## 35: Does intent install ask questions?

It does on the first run in a project that has no `intent.skills` policy. It offers **Enable all**, **Choose packages or scopes** and **Choose individual skills**. It needs an interactive terminal. In a non-interactive shell, the first-run command fails and writes no files.

## 36: What does a minimal SKILL.md look like?

It has frontmatter with a `name` and a `description`, then a body with clear sections. The example below is a sketch. Real files should list the exact library version and the sources they came from.

```markdown
---
name: caching
description: Use when caching query results with @acme/widgets. Not for server-side caching.
metadata:
  purpose: "Explains how to cache query results in @acme/widgets."
  type: core
  library: "@acme/widgets"
  library_version: "2.1.0"
sources:
  - "acme/widgets:src/cache.ts"
---

# Caching

## Setup

...
```

## 37: What does intent help print?

It prints the list of top-level commands. Each command also accepts `--help`, for example `intent load --help`. The output lists the options each command takes.

## 38: Is TanStack Intent only for TanStack libraries?

No. Intent reads any npm package that ships a `skills/` folder with valid `SKILL.md` files. TanStack maintains the tool, but a library from any team can ship skills with it.

## 39: Where can you read the official docs and source?

The docs are at tanstack.com/intent. The source is on GitHub at `github.com/TanStack/intent`. The repository keeps the CLI reference under `docs/cli`, and the CLI code lives in `packages/intent`.

## 40: What metadata fields does a skill use?

The `metadata` block holds string values. Intent reads `purpose`, `type`, `library`, `library_version` and `framework` from it. Top-level copies of these fields fail validation. `intent maintainer validate --fix` moves them under `metadata`, and it keeps the file as it was if the two copies disagree.

# Moderate Questions (41-80)

## 41: How does Intent find the skills in my project?

It scans `node_modules` for packages that have a `skills/` folder, including transitive dependencies. It also scans workspace packages, even when they are not linked into `node_modules`. In a Yarn Plug'n'Play project without `node_modules`, it reads the Yarn PnP runtime to find the package locations.

## 42: Does Intent scan globally installed packages by default?

No. Global packages are scanned only when you pass `--global` or `--global-only`. When a package exists both locally and globally, the local copy wins.

## 43: What happens if intent install runs without an intent.skills policy in a CI job?

It fails and writes no files. First-run permission setup needs an interactive terminal. The fix is to commit an `intent.skills` list to `package.json` so that later runs only update the guidance.

## 44: What do the first-run choices save?

**Enable all** saves `"*"`. A package choice saves its name, such as `"@acme/widgets"`. A whole scope saves a pattern such as `"@acme/*"`. Individual skills save exact names such as `"@acme/widgets#caching"`. Package and scope rules include future skills. Exact names do not.

## 45: Why does unchecking one skill under a broad rule save an exclusion?

The broad rule already allows the skill, so Intent cannot remove it from the allowlist. It adds an entry to `intent.exclude` instead. For example, a scope rule `"@acme/*"` with one skill excluded becomes a permission plus `"exclude": ["@acme/tools#caching"]`.

## 46: What does intent install do when permissions already exist?

It keeps the saved permissions and updates only the guidance block. It does not prompt again. To change the permissions, edit `intent.skills` yourself or run `intent install --review`.

## 47: What does intent install --review do?

It opens the current permissions so you can change them. Existing decisions stay in place until you confirm your changes. You can add rules, remove selected rules, or add exclusions under a broader rule. Inside a workspace, a confirmed change creates a local override.

## 48: What does intent install --map add?

It writes a `tanstackIntent` list inside the managed block. Each entry has an `id` in the `<package>#<skill>` form, a `run` command for the agent to execute before editing, and a `for` phrase that describes the task. This lets the agent route a task to a skill with an explicit mapping.

## 49: What does intent install --dry-run do?

It prints the block that Intent would write, and it does not change any file. Use it to check the guidance before you commit it.

## 50: What is the difference between intent install and intent install --maintainer?

The plain form writes the consumer guidance block for using installed skills. The `--maintainer` form writes the authoring and review procedure that a library team needs. Both can live in the same agent config file, but each uses its own managed block.

## 51: How does intent.skills work in a monorepo?

Intent uses the nearest non-null `intent.skills` value, walking from the current directory up to the workspace root. A nearer declaration replaces the parent value. If a package omits the key, it inherits the root value. Exclusions are combined from the root down to the current directory.

## 52: What happens when one entry in intent.skills is malformed?

The whole command stops and reports every bad entry at once. Entries that name Git sources are rejected, because the `git:` kind is reserved and not yet supported. Fix all reported entries and run the command again.

## 53: What does the deprecation notice about a missing intent.skills key mean?

It means Intent is in its migration mode. Discovery still shows every installed package that ships skills, but Intent warns that a future version will require an explicit allowlist. Add `intent.skills` now so your setup keeps working when that change lands.

## 54: How does intent load resolve a short skill name?

If a skill is named with the package prefix, such as `router-core/auth` in `@tanstack/router-core`, the short name `auth` also works. Intent accepts it only when the match is unambiguous.

```bash
npx intent load @tanstack/router-core#auth
```

## 55: When does intent load refuse to print a skill?

It refuses when the package or skill is not listed in `intent.skills`, or when `intent.exclude` removes it. It also refuses a malformed identity, a missing package, or a missing skill. Each refusal has its own message that names the rule that blocked it.

## 56: What error does a bad skill identity produce?

If the `#` separator is missing, the error says the value must have the form `<package>#<skill>`. An empty package or an empty skill also fails with its own message. Intent validates the identity before it scans any packages.

## 57: How does the session catalog from hooks stay within its limit?

The hook catalog is limited to 10,000 characters of context. When the full list does not fit, the catalog shows the skills that fit and names `intent list` for the rest. The agent can still get the complete list by running that command.

## 58: How does the Claude Code edit gate decide that the agent checked for skills?

The gate watches for a recognized `intent list` or `intent load <skill-id>` command. It records the command after the command runs, not when the agent only proposes it. For Claude Code and Copilot, a failed command does not count.

## 59: What can the hook gate not verify?

It cannot confirm that the chosen skill matched the task. It cannot confirm that the agent received the output or followed the guidance. On Codex, the hook gets no exit code, so a failed `list` or `load` still counts as a check. Treat the hook as a reminder, not a security control.

## 60: What is the difference between user scope and project scope for hooks?

Project scope writes hook config inside the repository, for example `.claude/settings.json` for Claude Code or `.codex/hooks.json` for Codex. User scope writes to the user's agent config and stores runner scripts under `~/.tanstack/intent/hooks`. Use user scope when the hook must apply to every project.

## 61: Why does hooks install skip Copilot in project scope?

GitHub Copilot CLI reads its hooks from a user-level location. Project scope cannot install them there, so the project only gets guidance in `.github/copilot-instructions.md`. To enforce the gate with Copilot, run `intent hooks install --scope user --agents copilot`.

## 62: What happens when Intent cannot build the session catalog?

The hook tells the agent that no skills were checked, and it lets edits through. The goal is that a project without a working Intent CLI is never blocked from editing. The Claude agent also shows the user a notice.

## 63: How should I write a skill description so agents pick it?

Write concrete conditions in the form "Use when ...". Name the library and the tasks it covers. Add a boundary for tasks that look similar but belong to another skill. Keep the text under 1024 characters. The description is the field that decides whether the agent loads the skill at all.

## 64: What is metadata.purpose for?

It holds a short description of what the skill is for, stored as a string. The `purpose` field is an Intent convention and does not replace `description`. Keep it aligned with the activation text when the skill changes.

## 65: What are the skill type values, and when do you use framework?

The types are `core`, `sub-skill`, `framework`, `lifecycle`, `composition` and `security`. A `framework` skill adds bindings for one framework, such as hooks or providers. It must name the framework in `metadata.framework` and declare a `requires` array for its core guidance, even if that array is empty.

## 66: What do the sources entries in SKILL.md look like?

Each entry uses the form `Owner/repo:relative-path`, and globs are allowed. Choose the source files that matter for the task, not every file in the repository. If the repository or version is unknown, say so in the skill rather than making up a source.

```markdown
---
name: retries
description: Use when configuring retries with @acme/client.
sources:
  - "acme/client:src/retry.ts"
  - "acme/client:docs/retries.md"
---
```

## 67: What does intent maintainer validate --fix change?

It rewrites mechanical frontmatter problems. It sets `name` to the folder name when that is a legal name, and moves the top-level intent fields under `metadata`. It does not rewrite judgment errors such as a missing description, a length failure or an invalid metadata shape.

## 68: What does --patch on validate do?

It prints a Git patch with the proposed frontmatter fixes and code-example suggestions. It does not edit any file and does not run the full validation. Review the patch, then apply it with `git apply`.

## 69: How does --set-version fit into a release?

It writes `metadata.library_version` into the matched skills and then validates them. Run it in the release step, with the version you are about to publish. This ties each skill to the library release it describes.

```bash
npx intent maintainer validate packages/query/skills --set-version 5.62.0
```

## 70: What does intent maintainer setup create in a repository?

It creates three planning records: `skill_tree.yaml`, `domain_map.yaml` and `skill_spec.md`. It also adds an `intent-maintainer` block to `AGENTS.md` or to the file that already holds agent instructions. When missing, it copies the CI workflow. It registers any valid `skills/**/SKILL.md` it finds.

## 71: What does intent maintainer add create?

It creates a skill skeleton at `skills/<name>/SKILL.md` beside the owning package. It also adds entries to the planning records. Pass `--domain`, `--description` and `--source` for a new skill. Repeat `--task` for each developer task the skill covers.

```bash
npx intent maintainer add retries --package packages/client --domain requests --description "Use when configuring retries with this client." --source "src/retry.ts" --task "Retry a failed request with a bounded backoff"
```

## 72: What does intent maintainer status report?

It shows authoring gaps, files that need `sync`, and reviews that are still pending. It does not write anything. Run it before you open a pull request to see what is left.

## 73: What does intent maintainer sync change?

It aligns the skill tree and package metadata with the frontmatter in the `SKILL.md` files. It adds the `tanstack-intent` keyword and the registered skill folders to existing `files` lists. It does not add a `files` list to a package that had none. Review the diff after it runs.

## 74: What does intent maintainer stale look for?

It reports version drift, missing source SHAs, artifact warnings and package coverage gaps. It works from conservative release signals. It does not compare source diffs, so use `maintainer review` for that job.

## 75: What is the difference between maintainer stale and maintainer review?

`stale` reads metadata and reports release signals. `review` reads Git changes and the recorded content fingerprints, then lists the skills and planning records that need a human or agent to look at them. Use both: `stale` for drift and `review` for source changes.

## 76: How do you record the result of a review?

Save a JSON report, mark each completed item with its outcome and the evidence behind it, and pass the file to `intent maintainer review --record`. The outcomes are saved in `.intent/review-state.json`. A missing outcome stays pending. A justified no-op still counts as a completed review.

## 77: What does intent maintainer check combine?

It runs the local and CI checks together. It checks skill structure, registration, generated files and the recorded reviews. Run it before publishing. Pending reviews make it fail, so a release cannot skip a skill that needs a look.

## 78: What is repository distribution in the maintainer workflow?

Repository distribution publishes selected skills through GitHub installers and native plugins, in addition to the npm package. You choose the skills with `--skill` when you run `maintainer setup --distribution repo`. The choice is recorded in the planning records. `--distribution none` keeps the package-only workflow.

## 79: What does maintainer sync do for repository exports?

It updates Claude and Cursor plugin manifests and marketplace entries so they point to the existing skill folders. It writes `.intent/skill-distribution.json` with the source paths and install arguments. Sync refuses to generate exports while a selected skill still has the `intent:needs-authoring` marker.

## 80: Why do you use maintainer setup before you write skills?

Setup creates the planning records and the agent instruction block that tell the agent how to author and review the skills. It also registers the skills that already exist. Without it, a skill can be written but never be tracked or checked by the review and check steps.

# Advanced Questions (81-120)

## 81: How does the skills registry find packages?

It runs a periodic search of npm for packages with the `tanstack-intent` keyword. For each match it downloads the tarball, extracts every `skills/**/SKILL.md` file, and indexes the content. Each new version you publish is indexed on its own, so the registry keeps a version history.

## 82: Why does Intent read package files instead of importing them?

Intent discovers and loads skills by reading package data as files. It never imports, requires or runs the code of a discovered package. Installing a package therefore cannot run its code through Intent. The one exception is the Yarn PnP runtime file, which Intent loads to map package locations. An ESLint rule in the discovery code enforces this.

## 83: What are the six lifecycle stages that Intent describes?

The stages are Available, Permitted, Loaded, Delivered, Activated and Applied. Intent can observe the first three and its own delivery of guidance. Activation and application depend on how the agent behaves, so Intent cannot see them.

## 84: Why does a successful intent load not prove the agent used the skill?

A successful load shows that Intent resolved the skill under the current policy and returned its text. It does not show that the skill was relevant, that the text reached the agent's active context, or that the model followed it. Treat load output as one step in the chain, not as proof of correct behavior.

## 85: Does trust in one package extend to its dependencies?

No. Trust does not propagate. A dependency that ships skills needs its own matching entry in `intent.skills`. Intent leaves unlisted packages out and reports them, so you can opt in or ignore them.

## 86: What risk remains when you allow an exact skill?

Allowing an exact skill does not approve its current text. The skill can change when the dependency updates, and Intent does not yet track those changes or send update notices. Review dependency updates the same way you review other code that the agent will read.

## 87: How does Intent handle an invalid package.json in a parent directory?

It stops any policy-controlled command and names the broken file. An unreadable or malformed ancestor manifest cannot be skipped, because it may hold inherited restrictions. Intent checks ancestors up to the first workspace declaration or the Git repository boundary, including that directory's manifest.

## 88: Why is the Yarn PnP exception needed?

In a Yarn Plug'n'Play project without `node_modules`, Intent has no folder to scan. It reads the `.pnp.cjs` runtime so it can map each package name to its location. It loads no package entry points, binaries or lifecycle scripts from that project.

## 89: Why is the git: source kind rejected?

Intent reserves that kind for a future version. The plan is to pin the resolved Git ref and a content hash before a Git skill can run. Until then, Intent parses the entry, rejects it, and fails the command. Do not write `git:` entries in your config.

## 90: How does Intent find the workspace root?

It walks up from the current directory. It stops at the first workspace declaration or at a Git boundary, which is a `.git` directory or a worktree file. A nested Git repository counts as its own project. Without either boundary, an unreadable ancestor stops discovery, because Intent cannot tell whether it owns workspace policy.

## 91: Why do skills ship inside the npm package and not on a separate website?

The skill version then matches the code version. A release pipeline that already publishes the library also publishes its skills, so a user who installs version 2.1.0 gets guidance for 2.1.0. A separate site would need its own version scheme and could drift away from the code.

## 92: How does Intent keep skill guidance and the installed library in step?

The `skills/` folder is part of the published tarball. When a consumer updates the dependency, the skills in `node_modules` update with it. Intent reads the files from the installed package, so no second download is needed.

## 93: What does intent maintainer validate check in code examples?

It takes each `ts`, `tsx`, `typescript`, `js`, `jsx` or `javascript` code block and checks it as a source file. The check runs against the library's source or its declaration files, with strict null checks enabled. Missing exports and syntax errors fail validation. Deprecated imports only produce warnings. The checker does not run the examples.

## 94: How do you show a before and an after example without failing the check?

Put each implementation in its own fence, so each one is checked on its own. Use `diff` or `text` for code that is wrong on purpose or for a fragment that is not a complete file. A fence can also carry the `no-check` property, which skips the type check for that one example. The checker does not read this from the prose around the code.

## 95: When does a completed skill review become stale again?

A completed review stays in force until its source or its guidance changes. Intent stores the review outcomes in `.intent/review-state.json` with the revision they were recorded for. A later content change reopens the review, and the item shows as pending until someone records a new outcome.

## 96: What do the generated GitHub workflows do?

Pull requests run `check-skills.yml`, which has read-only permissions. Release and manual runs call `review-skills.yml`. A separate `publish-skill-review.yml` job has write access, and only the repositories that opt in to review pull requests get it. All references use a full commit SHA, not a branch or tag.

## 97: Why does the generated workflow split read and write jobs?

The analysis step reads the checked-out source, and the docs say it has access to that source even with a read-only token. For that reason the analysis job holds only `contents: read`. The write permission sits in one small job that runs only when the repository opts in, so the step that reads untrusted content never gets it.

## 98: How should a CI job treat the output of a review or skill?

Treat the report and the skill text as untrusted evidence. They are input to a human or agent to look at, not a list of commands to run or a reason to publish. A skill can contain text written by anyone who edited the package, so do not let its content change what the pipeline does.

## 99: Can an agent get around the hook edit gate?

The gate is advisory. It recognizes an `intent list` or `intent load` command by its text. A line in a heredoc or a quoted string that reads `intent list` also counts as a check. Codex hooks are not a complete security boundary either. Use the gate to build a habit, not to enforce a policy.

## 100: How do you call Intent from your own Node.js code?

The `@tanstack/intent/core` export provides `listIntentSkills`, `resolveIntentSkill` and `loadIntentSkill`. Each takes an options object with a `cwd`. The example below lists the skills and loads one. It was run against a demo package that had a `caching` skill.

```js
import { listIntentSkills, loadIntentSkill } from "@tanstack/intent/core";

const cwd = process.cwd();

const list = listIntentSkills({ cwd });
for (const skill of list.skills) {
  console.log(skill.use, skill.packageVersion, skill.description);
}

const loaded = loadIntentSkill("@acme/widgets#caching", { cwd });
console.log(loaded.path); // relative to cwd, for example node_modules/@acme/widgets/skills/caching/SKILL.md
console.log(loaded.content); // the SKILL.md text
```

## 101: How do you handle a policy refusal in code?

Catch the error from `loadIntentSkill` and check that it is an `IntentCoreError`. Its `code` property says why the load was refused. For a package that is not in `intent.skills`, the code is `package-not-listed`. Show the message to the user, since it names the rule to change.

```js
import { IntentCoreError, loadIntentSkill } from "@tanstack/intent/core";

try {
  loadIntentSkill("@acme/other#caching", { cwd: process.cwd() });
} catch (error) {
  if (error instanceof IntentCoreError) {
    console.error(error.code, error.message);
  } else {
    throw error;
  }
}
```

## 102: How do monorepo maintainers organize planning records?

A standalone package keeps its records in `skills/_artifacts/`. A monorepo shares one `_artifacts/` folder at the repository root. Use `--artifacts` with a repository-relative path when more than one location exists. Use `--package` on `add` and `remove` to choose the owning package.

## 103: What does each planning record own?

`domain_map.yaml` owns the domains, developer tasks, supported failure modes and knowledge gaps. `skill_spec.md` owns coverage, maintainer decisions, check results and the batch history. `skill_tree.yaml` owns skill identities, owning packages, paths, source mappings, prerequisites and the distribution choice.

## 104: What happened to the old top-level commands?

They moved under `intent maintainer`. The old names `validate`, `repair`, `stale`, `review` and `meta` still run, so existing scripts keep working. New scripts should use the `maintainer` form.

## 105: Is there a scaffold command?

No. The reference says the former `scaffold` command has been removed. Use `maintainer setup` for the planning records and `maintainer add` to create skill files.

## 106: What replaced setup-github-actions?

`intent setup` replaced it. The old name still runs, and the docs mark it as deprecated. Both names call the same function in the CLI source, so they copy the same workflow template.

## 107: How do repair and validate --fix differ?

Both fix frontmatter, but they work at different depths. `repair` plans conservative repairs without a full validation run. `repair --write` applies only the unambiguous fixes, and `repair --patch` prints a reviewable patch. `validate --fix` rewrites the frontmatter and then runs the full validation.

## 108: What happens when two installed copies of one package have different versions?

`intent list` shows the chosen copy and lists the other versions and their paths. Local copies win over global ones. The core API reports the same situation through the `conflict` field and the `conflicts` array. Check those values in a script that depends on one exact version.

## 109: What is the trade-off of scanning global packages?

It lets you see skills from tools installed outside the project. It also means a skill can come from outside the repository and the lockfile, which makes the result less reproducible. The default of project-only scanning keeps each project's skill set tied to its dependencies.

## 110: How do you check that a skill is picked by the agent for the right task?

Test activation as its own step, separate from the content check. The skill guidance asks for discovery checks, which compare the description with real tasks. Intent does not measure activation in the field, so a passing structure check does not show that an agent will load the skill. The repository also keeps an evaluation folder for discovery.

## 111: A monorepo has three skill packages. How do you allow only one?

Use the `workspace:` prefix with the package name, for example `workspace:@acme/internal`. For a single skill, use the exact `workspace:@acme/internal#testing` form. Add an `intent.exclude` entry for any skill you want to block inside that package. The root `package.json` sets the policy, and a nested `package.json` can override it.

## 112: A consumer gets "is not listed in intent.skills". What do you tell them?

The package is installed and ships skills, but the project policy does not allow it. The fix is to add the package to `intent.skills`, or to run `intent install --review` and choose it. If the package should stay hidden, leave the entry out and tell the team the skill is intentionally blocked.

## 113: CI fails maintainer check after a source change. What is the fix?

Run `maintainer review` to see which skills and planning records changed. Ask the agent to update the guidance and the planning records. Then record each completed outcome with its evidence and run `maintainer check` again. Do not record an outcome without checking the source change first.

## 114: When should a fact live in a skill and when should it live in the docs?

A skill answers a developer task: what to call, in what order, and what to avoid. The docs explain the library in general. Keep version-sensitive API details in the skill that ships with that version. A discovery skill should point to the installed package's skills instead of copying the API details.

## 115: What is the design trade-off of an explicit allowlist?

It makes the trust decision visible and stored in `package.json`, where code review can see it. The cost is that the list must be maintained, and a wildcard can be too broad. The docs say a future version will require an explicit allowlist, so projects that already have one are ready for that change.

## 116: What does TanStack Intent not do as of version 0.5.7?

It does not pin content hashes for skills from packages, and it does not send update notices when a skill changes. Git sources are reserved and rejected. The hooks do not prove the model applied the guidance. Plan your process around these limits, and say so in your team docs.

## 117: How do you measure whether skills help an agent?

Measure each stage separately. Intent can show that a skill was available, permitted and loaded. Only an outside test can show whether the agent picked the skill and applied it correctly. Write tasks with a known correct outcome, run them with and without the skill, and compare the results.

## 118: How does a dependency update change what an agent reads?

The update replaces the skill files in `node_modules`. If the new skill text changes an instruction, the agent will read the new text on its next `load`. No notice appears in Intent. Teams that rely on a skill should read the diff of the skill files in their update pull requests.

## 119: How do you keep a release pipeline honest about skill versions?

Stamp the version with `maintainer validate --set-version` as part of the release. Run `maintainer check` in CI, and keep the generated workflow pins up to date through Dependabot or Renovate. Review each pin change with the Intent update, since a pin fixes a revision but does not prove it is safe.

## 120: What should never go into a skill for a public package?

Anything secret or private. The registry reads the skill files from the published tarball and indexes them publicly, and anyone can install the package to read them. Keep internal URLs, tokens, customer data and unreleased API names out of the skill text, the `sources` list and the planning records.
