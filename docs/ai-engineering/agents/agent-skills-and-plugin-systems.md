# Agent Skills and Plugin Systems Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions about agent skills and plugin systems with answers, split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers target the Agent Skills format (SKILL.md with YAML frontmatter, as published at agentskills.io), Claude Code plugins and marketplaces (plugin.json, marketplace.json, commands, agents, hooks and MCP servers), skills in the Claude API (beta header `skills-2025-10-02`), OpenAI Codex skills and plugins, Semantic Kernel plugins, and the older ChatGPT plugin manifest, which is now legacy. Code examples use JavaScript and Node.js, and manifests are shown in JSON, YAML or TOML.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an agent skill?](#1-what-is-an-agent-skill)
- [2: What is the SKILL.md file?](#2-what-is-the-skillmd-file)
- [3: Which frontmatter fields does a SKILL.md file require?](#3-which-frontmatter-fields-does-a-skillmd-file-require)
- [4: What rules apply to the name field of a skill?](#4-what-rules-apply-to-the-name-field-of-a-skill)
- [5: What does the description field do?](#5-what-does-the-description-field-do)
- [6: What is progressive disclosure in agent skills?](#6-what-is-progressive-disclosure-in-agent-skills)
- [7: What are the three loading levels in progressive disclosure?](#7-what-are-the-three-loading-levels-in-progressive-disclosure)
- [8: What do the scripts, references and assets folders hold in a skill?](#8-what-do-the-scripts-references-and-assets-folders-hold-in-a-skill)
- [9: What is the agentskills.io standard?](#9-what-is-the-agentskillsio-standard)
- [10: Why does the description of a skill matter so much for triggering?](#10-why-does-the-description-of-a-skill-matter-so-much-for-triggering)
- [11: What is the difference between a skill and a plain prompt?](#11-what-is-the-difference-between-a-skill-and-a-plain-prompt)
- [12: What is a plugin in the context of coding agents?](#12-what-is-a-plugin-in-the-context-of-coding-agents)
- [13: What is a Claude Code plugin?](#13-what-is-a-claude-code-plugin)
- [14: Where does the plugin manifest live, and what does it hold?](#14-where-does-the-plugin-manifest-live-and-what-does-it-hold)
- [15: Which components can a Claude Code plugin contain?](#15-which-components-can-a-claude-code-plugin-contain)
- [16: What is a plugin marketplace?](#16-what-is-a-plugin-marketplace)
- [17: What does marketplace.json contain?](#17-what-does-marketplacejson-contain)
- [18: How do you install a plugin from a marketplace in Claude Code?](#18-how-do-you-install-a-plugin-from-a-marketplace-in-claude-code)
- [19: What is a slash command in Claude Code, and where does a plugin define one?](#19-what-is-a-slash-command-in-claude-code-and-where-does-a-plugin-define-one)
- [20: What is a subagent in Claude Code?](#20-what-is-a-subagent-in-claude-code)
- [21: What is a hook?](#21-what-is-a-hook)
- [22: What does a hook configuration look like?](#22-what-does-a-hook-configuration-look-like)
- [23: What is an MCP server?](#23-what-is-an-mcp-server)
- [24: How does a plugin bundle MCP servers?](#24-how-does-a-plugin-bundle-mcp-servers)
- [25: Which optional fields does the SKILL.md spec define?](#25-which-optional-fields-does-the-skillmd-spec-define)
- [26: How is a Claude Code skill different from a plugin?](#26-how-is-a-claude-code-skill-different-from-a-plugin)
- [27: Where do Claude Code skills live?](#27-where-do-claude-code-skills-live)
- [28: Does this repo keep any skills, and where?](#28-does-this-repo-keep-any-skills-and-where)
- [29: How does Claude Code use a skill during a session?](#29-how-does-claude-code-use-a-skill-during-a-session)
- [30: What is the difference between a skill and a subagent?](#30-what-is-the-difference-between-a-skill-and-a-subagent)
- [31: What is a tool in an AI agent?](#31-what-is-a-tool-in-an-ai-agent)
- [32: What is function calling?](#32-what-is-function-calling)
- [33: What format does a tool definition use for its inputs?](#33-what-format-does-a-tool-definition-use-for-its-inputs)
- [34: What is a tool registry?](#34-what-is-a-tool-registry)
- [35: What does it mean for a skill to be portable?](#35-what-does-it-mean-for-a-skill-to-be-portable)
- [36: What is AGENTS.md?](#36-what-is-agentsmd)
- [37: What is the version field in a plugin manifest for?](#37-what-is-the-version-field-in-a-plugin-manifest-for)
- [38: How do you run a plugin command that was installed from a marketplace?](#38-how-do-you-run-a-plugin-command-that-was-installed-from-a-marketplace)
- [39: What does the tools/list request do in MCP?](#39-what-does-the-toolslist-request-do-in-mcp)
- [40: What is the difference between a plugin name and a marketplace name?](#40-what-is-the-difference-between-a-plugin-name-and-a-marketplace-name)
- [41: What is a skill body?](#41-what-is-a-skill-body)
- [42: How does a skill use a script it ships with?](#42-how-does-a-skill-use-a-script-it-ships-with)
- [43: What is the Codex plugin format?](#43-what-is-the-codex-plugin-format)
- [44: Where does Codex look for repo-level skills?](#44-where-does-codex-look-for-repo-level-skills)
- [45: What is an agents/openai.yaml file in a Codex skill?](#45-what-is-an-agentsopenaiyaml-file-in-a-codex-skill)
- [46: What were ChatGPT plugins?](#46-what-were-chatgpt-plugins)
- [47: What did a ChatGPT plugin manifest look like?](#47-what-did-a-chatgpt-plugin-manifest-look-like)
- [48: What is Semantic Kernel?](#48-what-is-semantic-kernel)
- [49: What is a Semantic Kernel plugin?](#49-what-is-a-semantic-kernel-plugin)
- [50: How do you mark a method as a Semantic Kernel function?](#50-how-do-you-mark-a-method-as-a-semantic-kernel-function)

### Moderate Questions (51-100)

- [51: How do you write a skill description that triggers at the right time?](#51-how-do-you-write-a-skill-description-that-triggers-at-the-right-time)
- [52: How do you check the name field of a skill in Node.js?](#52-how-do-you-check-the-name-field-of-a-skill-in-nodejs)
- [53: How do you read the frontmatter of a SKILL.md file in Node.js?](#53-how-do-you-read-the-frontmatter-of-a-skillmd-file-in-nodejs)
- [54: How do you discover all skills in a folder with Node.js?](#54-how-do-you-discover-all-skills-in-a-folder-with-nodejs)
- [55: How does an agent decide what to load at startup?](#55-how-does-an-agent-decide-what-to-load-at-startup)
- [56: How should a skill refer to its scripts and reference files?](#56-how-should-a-skill-refer-to-its-scripts-and-reference-files)
- [57: What does allowed-tools do in a skill?](#57-what-does-allowed-tools-do-in-a-skill)
- [58: What do the disable-model-invocation and user-invocable fields do in Claude Code?](#58-what-do-the-disable-model-invocation-and-user-invocable-fields-do-in-claude-code)
- [59: How do you pass arguments to a plugin slash command?](#59-how-do-you-pass-arguments-to-a-plugin-slash-command)
- [60: What goes in the frontmatter of a slash command file?](#60-what-goes-in-the-frontmatter-of-a-slash-command-file)
- [61: How do you define a subagent in a plugin?](#61-how-do-you-define-a-subagent-in-a-plugin)
- [62: How do you write a hook that formats files after edits?](#62-how-do-you-write-a-hook-that-formats-files-after-edits)
- [63: What do hook exit codes mean in Claude Code?](#63-what-do-hook-exit-codes-mean-in-claude-code)
- [64: How do you write a hook script in Node.js?](#64-how-do-you-write-a-hook-script-in-nodejs)
- [65: How do you add an MCP server to a plugin with .mcp.json?](#65-how-do-you-add-an-mcp-server-to-a-plugin-with-mcpjson)
- [66: How do you set up a private marketplace for a team?](#66-how-do-you-set-up-a-private-marketplace-for-a-team)
- [67: What kinds of source can a marketplace entry use?](#67-what-kinds-of-source-can-a-marketplace-entry-use)
- [68: How do you call a Claude API request that uses a pre-built skill?](#68-how-do-you-call-a-claude-api-request-that-uses-a-pre-built-skill)
- [69: What is the difference between pre-built and custom skills in the Claude API?](#69-what-is-the-difference-between-pre-built-and-custom-skills-in-the-claude-api)
- [70: What does the container id do when you call the Claude API with skills?](#70-what-does-the-container-id-do-when-you-call-the-claude-api-with-skills)
- [71: How do you call a function tool with the OpenAI Responses API in Node.js?](#71-how-do-you-call-a-function-tool-with-the-openai-responses-api-in-nodejs)
- [72: How do you send a function result back in the Responses API?](#72-how-do-you-send-a-function-result-back-in-the-responses-api)
- [73: What goes into the agents/openai.yaml file of a Codex skill?](#73-what-goes-into-the-agentsopenaiyaml-file-of-a-codex-skill)
- [74: How do you turn off one Codex skill without deleting it?](#74-how-do-you-turn-off-one-codex-skill-without-deleting-it)
- [75: How would you build a simple tool registry in Node.js?](#75-how-would-you-build-a-simple-tool-registry-in-nodejs)
- [76: How do you give a tool registry to the model?](#76-how-do-you-give-a-tool-registry-to-the-model)
- [77: How do you guard tool calls with permission checks?](#77-how-do-you-guard-tool-calls-with-permission-checks)
- [78: What are MCP tool annotations?](#78-what-are-mcp-tool-annotations)
- [79: How do you build a small MCP server in Node.js?](#79-how-do-you-build-a-small-mcp-server-in-nodejs)
- [80: How do Semantic Kernel plugins differ from a plain tool registry?](#80-how-do-semantic-kernel-plugins-differ-from-a-plain-tool-registry)
- [81: How should you version a plugin that other teams depend on?](#81-how-should-you-version-a-plugin-that-other-teams-depend-on)
- [82: How do you update a plugin that users have installed?](#82-how-do-you-update-a-plugin-that-users-have-installed)
- [83: How do you make one skill work in both Claude Code and Codex?](#83-how-do-you-make-one-skill-work-in-both-claude-code-and-codex)
- [84: How do skill scripts handle dependencies?](#84-how-do-skill-scripts-handle-dependencies)
- [85: How do you keep a plugin with hooks safe to install?](#85-how-do-you-keep-a-plugin-with-hooks-safe-to-install)
- [86: How do you pass secrets to an MCP server from a plugin?](#86-how-do-you-pass-secrets-to-an-mcp-server-from-a-plugin)
- [87: How do you reduce prompt injection risk from skills and tool outputs?](#87-how-do-you-reduce-prompt-injection-risk-from-skills-and-tool-outputs)
- [88: How do you test whether a skill is working?](#88-how-do-you-test-whether-a-skill-is-working)
- [89: What is CLAUDE_PLUGIN_ROOT?](#89-what-is-claude_plugin_root)
- [90: What data does a hook receive on stdin?](#90-what-data-does-a-hook-receive-on-stdin)
- [91: How do you write a Stop hook that blocks the agent from finishing too early?](#91-how-do-you-write-a-stop-hook-that-blocks-the-agent-from-finishing-too-early)
- [92: How would you move a legacy ChatGPT plugin to the current model?](#92-how-would-you-move-a-legacy-chatgpt-plugin-to-the-current-model)
- [93: What fields did the legacy ChatGPT plugin manifest have?](#93-what-fields-did-the-legacy-chatgpt-plugin-manifest-have)
- [94: How does OpenAPI import work in Semantic Kernel?](#94-how-does-openapi-import-work-in-semantic-kernel)
- [95: How do you return a tool error to the model in MCP?](#95-how-do-you-return-a-tool-error-to-the-model-in-mcp)
- [96: How do you keep large tool outputs from filling the context?](#96-how-do-you-keep-large-tool-outputs-from-filling-the-context)
- [97: How do you choose between a skill, a subagent and an MCP server?](#97-how-do-you-choose-between-a-skill-a-subagent-and-an-mcp-server)
- [98: How do you package a skill as part of a Claude Code plugin?](#98-how-do-you-package-a-skill-as-part-of-a-claude-code-plugin)
- [99: How do you enable a plugin for one project only?](#99-how-do-you-enable-a-plugin-for-one-project-only)
- [100: How do you pin a plugin to a known version in a marketplace?](#100-how-do-you-pin-a-plugin-to-a-known-version-in-a-marketplace)

### Advanced Questions (101-150)

- [101: How does progressive disclosure affect the context budget?](#101-how-does-progressive-disclosure-affect-the-context-budget)
- [102: How would you measure how often a skill triggers correctly?](#102-how-would-you-measure-how-often-a-skill-triggers-correctly)
- [103: How does an agent pick between two skills with overlapping descriptions?](#103-how-does-an-agent-pick-between-two-skills-with-overlapping-descriptions)
- [104: How do you design a skill so it is safe to run twice?](#104-how-do-you-design-a-skill-so-it-is-safe-to-run-twice)
- [105: How do you think about sandboxing for skills that run code in the Claude API?](#105-how-do-you-think-about-sandboxing-for-skills-that-run-code-in-the-claude-api)
- [106: How do you reuse a container across several Claude API requests?](#106-how-do-you-reuse-a-container-across-several-claude-api-requests)
- [107: Walk through the lifecycle of a Claude Code tool hook.](#107-walk-through-the-lifecycle-of-a-claude-code-tool-hook)
- [108: Can a PreToolUse hook change the input of a tool call?](#108-can-a-pretooluse-hook-change-the-input-of-a-tool-call)
- [109: How would you set governance rules for a plugin marketplace in a company?](#109-how-would-you-set-governance-rules-for-a-plugin-marketplace-in-a-company)
- [110: How do you handle name collisions between plugins?](#110-how-do-you-handle-name-collisions-between-plugins)
- [111: How would you add capability-based permissions to a tool registry?](#111-how-would-you-add-capability-based-permissions-to-a-tool-registry)
- [112: How does an MCP client learn that a server's tool list has changed?](#112-how-does-an-mcp-client-learn-that-a-servers-tool-list-has-changed)
- [113: How do you handle authentication for a remote MCP server in a plugin?](#113-how-do-you-handle-authentication-for-a-remote-mcp-server-in-a-plugin)
- [114: What supply chain risks come with agent skills and plugins?](#114-what-supply-chain-risks-come-with-agent-skills-and-plugins)
- [115: How do you verify that an installed skill has not been changed?](#115-how-do-you-verify-that-an-installed-skill-has-not-been-changed)
- [116: When should logic go in a skill script instead of in the instructions?](#116-when-should-logic-go-in-a-skill-script-instead-of-in-the-instructions)
- [117: How do you estimate the token cost of an installed plugin set?](#117-how-do-you-estimate-the-token-cost-of-an-installed-plugin-set)
- [118: How do you handle long-running tool calls?](#118-how-do-you-handle-long-running-tool-calls)
- [119: How do you write the tool loop for the OpenAI Responses API?](#119-how-do-you-write-the-tool-loop-for-the-openai-responses-api)
- [120: How do you handle parallel tool calls safely?](#120-how-do-you-handle-parallel-tool-calls-safely)
- [121: How do Semantic Kernel's automatic function calling and older planners differ?](#121-how-do-semantic-kernels-automatic-function-calling-and-older-planners-differ)
- [122: How would you sandbox untrusted plugin code in Node.js?](#122-how-would-you-sandbox-untrusted-plugin-code-in-nodejs)
- [123: How do you rate limit tool calls from an agent?](#123-how-do-you-rate-limit-tool-calls-from-an-agent)
- [124: How do you audit tool use by an agent?](#124-how-do-you-audit-tool-use-by-an-agent)
- [125: How does Codex decide when to use a skill?](#125-how-does-codex-decide-when-to-use-a-skill)
- [126: How would you pick the right skills out of 500 installed ones?](#126-how-would-you-pick-the-right-skills-out-of-500-installed-ones)
- [127: How do you version a skill that other agents depend on?](#127-how-do-you-version-a-skill-that-other-agents-depend-on)
- [128: How do you test a hook without running the full agent?](#128-how-do-you-test-a-hook-without-running-the-full-agent)
- [129: How do you avoid stale copies of skills in a monorepo?](#129-how-do-you-avoid-stale-copies-of-skills-in-a-monorepo)
- [130: How do you make one plugin serve both Claude Code and another agent?](#130-how-do-you-make-one-plugin-serve-both-claude-code-and-another-agent)
- [131: How do MCP elicitation and sampling affect skills?](#131-how-do-mcp-elicitation-and-sampling-affect-skills)
- [132: How should skill scripts handle secrets?](#132-how-should-skill-scripts-handle-secrets)
- [133: How would you design an allowed-tools policy for a skill?](#133-how-would-you-design-an-allowed-tools-policy-for-a-skill)
- [134: What are the trade-offs between putting logic in scripts and in prose?](#134-what-are-the-trade-offs-between-putting-logic-in-scripts-and-in-prose)
- [135: How do you detect prompt injection in tool outputs?](#135-how-do-you-detect-prompt-injection-in-tool-outputs)
- [136: How do plugin-provided subagents inherit permissions?](#136-how-do-plugin-provided-subagents-inherit-permissions)
- [137: What does running a skill in a forked context mean?](#137-what-does-running-a-skill-in-a-forked-context-mean)
- [138: How do you handle breaking changes in a plugin that many users have installed?](#138-how-do-you-handle-breaking-changes-in-a-plugin-that-many-users-have-installed)
- [139: How do you cache tool results safely?](#139-how-do-you-cache-tool-results-safely)
- [140: How do you evaluate a whole plugin end to end?](#140-how-do-you-evaluate-a-whole-plugin-end-to-end)
- [141: How would you migrate a service from plain function calling to MCP?](#141-how-would-you-migrate-a-service-from-plain-function-calling-to-mcp)
- [142: A skill is never picked, even for requests that clearly match. How do you debug it?](#142-a-skill-is-never-picked-even-for-requests-that-clearly-match-how-do-you-debug-it)
- [143: A hook blocks every tool call. How do you debug it?](#143-a-hook-blocks-every-tool-call-how-do-you-debug-it)
- [144: A marketplace install works on a laptop but fails in CI. What do you check?](#144-a-marketplace-install-works-on-a-laptop-but-fails-in-ci-what-do-you-check)
- [145: How would you design plugin support for a multi-tenant SaaS product?](#145-how-would-you-design-plugin-support-for-a-multi-tenant-saas-product)
- [146: How do you handle context overflow from large tool results?](#146-how-do-you-handle-context-overflow-from-large-tool-results)
- [147: How do you avoid conflicts when parallel tool calls write files?](#147-how-do-you-avoid-conflicts-when-parallel-tool-calls-write-files)
- [148: What should a skill review checklist cover?](#148-what-should-a-skill-review-checklist-cover)
- [149: How would you publish an internal skill catalog for a large company?](#149-how-would-you-publish-an-internal-skill-catalog-for-a-large-company)
- [150: What open questions remain for agent skill standards?](#150-what-open-questions-remain-for-agent-skill-standards)

---

# Easy Questions (1-50)

## 1: What is an agent skill?

An agent skill is a folder that teaches an AI agent how to do one kind of task. The main file is SKILL.md, which holds instructions in Markdown. A skill can also include scripts, reference documents and templates that the agent reads or runs when it needs them. Skills let you reuse the same know-how across tasks without pasting it into every prompt.

## 2: What is the SKILL.md file?

SKILL.md is the entry file of a skill. It starts with a YAML block between two lines of three dashes, called frontmatter, and the rest of the file is the instruction body in Markdown. The frontmatter tells the agent what the skill is called and when to use it. The body is only read after the skill has been chosen.

```markdown
---
name: pdf-forms
description: Fill in PDF forms and check the result. Use when the user asks to fill, read or validate a PDF form.
---

# Filling PDF forms

1. Run `scripts/list-fields.js` to see the form fields.
2. Fill the fields and save a copy.
```

## 3: Which frontmatter fields does a SKILL.md file require?

The agentskills.io specification requires two fields: `name` and `description`. Both must be present for the skill to load. Any other field is optional, and tools can add their own fields on top of the spec.

## 4: What rules apply to the name field of a skill?

The name is a short identifier made of lowercase letters, numbers and hyphens. The spec limits its length to 64 characters. The name should match the name of the folder that holds the skill, so a folder called `pdf-forms` contains a skill named `pdf-forms`.

## 5: What does the description field do?

The description tells the agent what the skill does and when it should be used. It is the main signal for choosing a skill, because the agent reads descriptions at startup and decides from them whether to load the full instructions. A vague description means the skill is either never used or used at the wrong time. The spec limits it to 1024 characters.

## 6: What is progressive disclosure in agent skills?

Progressive disclosure means the agent loads only as much of a skill as it needs at each step. At startup it reads just the name and description of every skill. When a skill looks relevant, it loads the full SKILL.md body. Files in the skill folder, such as long reference docs, are loaded only when the instructions point to them. This keeps the context window small even when many skills are installed.

## 7: What are the three loading levels in progressive disclosure?

The first level is metadata: the name and description from the frontmatter, which are always in context. The second level is the SKILL.md body, which loads when the skill is triggered. The third level is bundled resources such as reference files, scripts and assets, which the agent opens or runs only when the task needs them. Scripts can run without their source code ever entering the context window, as long as only the output comes back.

## 8: What do the scripts, references and assets folders hold in a skill?

The scripts folder holds code the agent can run, such as a Node.js or Python script that does a fixed job reliably. The references folder holds documents the agent reads when needed, such as an API table or a style guide. The assets folder holds files the agent uses in its output, such as templates, images or fonts. Keeping these in separate folders makes the skill easier to read and to review.

## 9: What is the agentskills.io standard?

agentskills.io hosts an open specification for the Agent Skills format. It defines the folder layout, the SKILL.md frontmatter fields and how skills should be loaded. Anthropic published the format as an open standard, and other coding agents, including OpenAI Codex, read the same SKILL.md layout. A skill that follows the spec can move between tools with few or no changes.

## 10: Why does the description of a skill matter so much for triggering?

The agent does not read the whole skill library before a task. It reads only the short descriptions, and then picks the skill that matches the user request. If the description does not name the right kinds of requests, the skill will be missed even when its instructions are perfect. Good descriptions name the task, the inputs and the situations where the skill applies.

## 11: What is the difference between a skill and a plain prompt?

A prompt is text you send once in a conversation. A skill is stored text with a name and a description, so the agent can find it and load it on its own when a matching task comes up. A skill can also ship scripts and reference files, which a plain prompt cannot. Skills are reusable across sessions and projects, while a prompt usually lives only in the chat where it was typed.

## 12: What is a plugin in the context of coding agents?

A plugin is a package that adds features to an agent without changing the agent itself. A plugin can bundle several parts together, such as skills, slash commands, subagents, hooks and MCP servers. It is installed as one unit, and it can be shared through a catalog called a marketplace. Each agent product defines its own plugin format, so a Claude Code plugin is not the same as a Codex plugin.

## 13: What is a Claude Code plugin?

A Claude Code plugin is a folder with a manifest and optional component folders. It can add slash commands, subagents, skills, hooks and MCP servers to Claude Code in one install step. Plugins are installed from a marketplace, and their components are namespaced by the plugin name, so two plugins can have commands with the same name.

## 14: Where does the plugin manifest live, and what does it hold?

The manifest is `.claude-plugin/plugin.json` at the plugin root. It holds metadata such as the plugin name, version, description and author, and it can point to component paths. The name is the only required field. Components are found by their default folders, such as `commands/`, `agents/`, `skills/`, `hooks/hooks.json` and `.mcp.json`, so a small plugin can have a manifest with just a name.

```json
{
  "name": "review-tools",
  "version": "1.0.0",
  "description": "Code review helpers for Claude Code"
}
```

## 15: Which components can a Claude Code plugin contain?

A plugin can contain slash commands in `commands/`, subagents in `agents/`, skills in `skills/`, hooks in `hooks/hooks.json` and MCP server definitions in `.mcp.json`. It can also define output styles and LSP servers. Each component type is loaded into Claude Code when the plugin is enabled, and removed when it is disabled.

## 16: What is a plugin marketplace?

A marketplace is a catalog of plugins that users can browse and install. In Claude Code, a marketplace is a Git repository, or a folder, that has a `.claude-plugin/marketplace.json` file listing the plugins. Users add a marketplace once and then install any plugin from it by name. Teams often run private marketplaces for internal tools.

## 17: What does marketplace.json contain?

The file holds the marketplace name, the owner and a list of plugin entries. Each plugin entry needs a name and a source, where the source tells Claude Code where to fetch the plugin, such as a relative path inside the same repo. Unknown top-level keys are ignored, so typos can go unnoticed, and the `claude plugin validate` command reports them.

```json
{
  "name": "team-tools",
  "owner": { "name": "Platform team" },
  "plugins": [{ "name": "review-tools", "source": "./plugins/review-tools" }]
}
```

## 18: How do you install a plugin from a marketplace in Claude Code?

First add the marketplace, then install the plugin from it. The `/plugin marketplace add` command takes a GitHub repo, a Git URL or a local path. The `/plugin install` command takes the plugin name followed by the marketplace name, in the form `plugin-name@marketplace-name`. The `/plugin` command also opens an interactive menu for browsing and enabling plugins.

## 19: What is a slash command in Claude Code, and where does a plugin define one?

A slash command is a shortcut that the user types, such as `/review`. In a plugin, each command is a Markdown file in the `commands/` folder. The file body is the prompt that runs when the command is typed. The file name sets the command name, and the command is shown with the plugin namespace in front of it.

## 20: What is a subagent in Claude Code?

A subagent is a separate Claude instance with its own context window, its own system prompt and its own tool list. The main agent hands it a task and gets back a summary, so the search or analysis work does not fill the main context. Subagents are defined as Markdown files with frontmatter in a plugin's `agents/` folder or in the project's `.claude/agents/` folder.

## 21: What is a hook?

A hook is a command that the agent runs automatically when a certain event happens. Events include things like a tool call about to run, a tool call that just finished, the start of a session and the end of a turn. Hooks are how you enforce rules, such as running a formatter after every file edit or blocking a dangerous shell command.

## 22: What does a hook configuration look like?

Hooks are declared by event name, then by a matcher, then by the command to run. The matcher picks which tool names the hook applies to. In a plugin, the hooks go in `hooks/hooks.json`. The example below runs a formatter after every `Edit` or `Write` call.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "node ${CLAUDE_PLUGIN_ROOT}/scripts/format.js"
          }
        ]
      }
    ]
  }
}
```

## 23: What is an MCP server?

An MCP server is a process that exposes tools, resources and prompts to an AI client through the Model Context Protocol. The client starts the server, lists its tools and calls them when the model asks. MCP servers let an agent talk to databases, APIs and other apps through one standard protocol, without custom code in the agent for each service.

## 24: How does a plugin bundle MCP servers?

A plugin lists its MCP servers in a `.mcp.json` file at the plugin root, or inline in the manifest. Each entry gives the command or URL to start or reach the server, plus any environment variables it needs. When the plugin is enabled, Claude Code connects to those servers, and their tools become available to the agent under the server name.

```json
{
  "mcpServers": {
    "issues": {
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/servers/issues.js"]
    }
  }
}
```

## 25: Which optional fields does the SKILL.md spec define?

The spec defines a few optional frontmatter fields. `license` names the license of the skill. `compatibility` describes which products or environments the skill needs. `metadata` is a free map of key and value pairs for extra data. `allowed-tools` lists tools the skill is allowed to use without asking, and it is marked as experimental in the spec. Tool-specific fields, such as those in Claude Code, are added on top of these.

## 26: How is a Claude Code skill different from a plugin?

A skill is one folder with a SKILL.md file that teaches a task. A plugin is a bigger package that can hold skills along with commands, agents, hooks and MCP servers. You can use a skill on its own by placing it in a skills folder, while a plugin is the unit you share and install. A plugin can ship one skill or many.

## 27: Where do Claude Code skills live?

Personal skills go in `~/.claude/skills/`, and they apply to every project for that user. Project skills go in `.claude/skills/` inside the repo, so they are shared with everyone who clones it. Skills that come from an installed plugin are loaded from that plugin's `skills/` folder.

## 28: Does this repo keep any skills, and where?

Yes. The repo keeps its workflow skills in `.claude/skills/`, with one folder per skill, such as `interview-qa`, `pr-review` and `handoff`. Each folder has a SKILL.md file, and some also have scripts, like `toc.py` in the interview-qa folder. These skills are project-level, so they load for anyone who opens the repo in Claude Code.

## 29: How does Claude Code use a skill during a session?

Claude sees the name and description of each available skill. When a task matches, Claude calls the Skill tool with the skill name. The tool loads the SKILL.md body into the conversation, and Claude then follows those instructions and runs any scripts they mention. A user can also call a skill directly with a slash command if the skill allows it.

## 30: What is the difference between a skill and a subagent?

A skill adds instructions to the current agent's context, so the same agent keeps doing the work. A subagent is a separate agent with its own context window, and it returns a summary to the caller. Use a skill for a method or a checklist. Use a subagent when the work is large or noisy and you want its details kept out of the main conversation.

## 31: What is a tool in an AI agent?

A tool is a function the model can ask the host application to run. The model does not run the code itself. It sends a tool name and arguments, the host runs the function, and the result goes back into the conversation. Common tools include reading a file, running a shell command, searching the web or calling an API.

## 32: What is function calling?

Function calling is the model feature that lets an LLM return a structured request to call a named function with JSON arguments. The developer declares the functions in the request, and the model chooses when to call one. The app runs the function and sends the result back in the next request, so the model can use it in its answer.

## 33: What format does a tool definition use for its inputs?

Tool inputs are described with a JSON Schema object. The schema lists the properties, their types, descriptions and which ones are required. The model uses that schema to build valid arguments, and the host should check the arguments again before running anything.

```js
const searchTool = {
  name: "search_docs",
  description: "Search the internal docs by keyword",
  inputSchema: {
    type: "object",
    properties: {
      query: { type: "string", description: "Words to search for" },
      limit: { type: "integer", minimum: 1, maximum: 20 },
    },
    required: ["query"],
  },
};
```

## 34: What is a tool registry?

A tool registry is the part of an agent app that stores every tool by name, with its description and schema, and runs the right function when the model asks. It gives one place to add, remove and list tools. The registry also builds the tool list sent to the model on each request, so the model only sees tools that are currently allowed.

## 35: What does it mean for a skill to be portable?

A portable skill uses only the standard SKILL.md layout and does not depend on one product's private features. Its scripts run with common tools such as Node.js, and its instructions do not name product-only commands. A portable skill can be copied into another agent that reads the same format and works with little or no change.

## 36: What is AGENTS.md?

AGENTS.md is a plain Markdown file that gives coding agents project guidance, such as build commands, folder layout and coding rules. Codex reads it before it starts work, and other tools read it too. It is different from a skill. AGENTS.md is always about the project as a whole, while a skill is loaded only when its task comes up.

## 37: What is the version field in a plugin manifest for?

The version field tells users and marketplaces which release of the plugin they have. Claude Code uses it to detect updates, so bumping the version is how you publish changes to installed users. Use semantic versioning, such as 1.2.0, so people can tell a breaking change from a small fix.

## 38: How do you run a plugin command that was installed from a marketplace?

Type the command with the plugin namespace in front, such as `/plugin-name:command-name`. If there is only one command with that name across the installed plugins, the short form can also work. Commands from plugins appear in the same command list as your own project commands.

## 39: What does the tools/list request do in MCP?

It asks an MCP server for the list of tools it offers. Each tool comes back with a name, a description and an input schema. The client calls this request after connecting, and the result becomes the tool list the model sees. Calls to a tool use a separate request, tools/call.

## 40: What is the difference between a plugin name and a marketplace name?

The plugin name identifies one package, and the marketplace name identifies the catalog it came from. The same plugin name can exist in two marketplaces, so the install command uses the form `plugin@marketplace`. Claude Code uses both names to tell the installs apart.

## 41: What is a skill body?

The skill body is the Markdown text that follows the frontmatter block in SKILL.md. It holds the actual steps, rules and examples the agent follows. The body is loaded only after the skill is chosen, so it can be longer than the description without adding cost to every request.

## 42: How does a skill use a script it ships with?

The SKILL.md body names the script with a path relative to the skill folder, such as `scripts/check.js`. When the task calls for it, the agent runs that script with a shell tool and reads the output. The script runs locally, so it can do exact work, such as parsing a file, that the model would otherwise do by guessing.

## 43: What is the Codex plugin format?

Codex plugins are packages that distribute skills, app mappings and MCP server configuration to other users. A plugin bundles these together so a team can install one thing instead of copying several folders. Codex skills in a plugin use the same SKILL.md format as skills in a repo.

## 44: Where does Codex look for repo-level skills?

Codex scans `.agents/skills` in the current folder and in each parent folder up to the repository root. It also reads user-level skills from the home folder and admin skills from a system path. If two skills share a name, Codex keeps both and does not merge them.

## 45: What is an agents/openai.yaml file in a Codex skill?

It is an optional file inside a skill folder that sets metadata for the Codex app. It can hold the display name and icon for the skill, a policy on whether it can be called implicitly, and the tool dependencies such as MCP servers it needs. The SKILL.md file alone is enough for the skill to work, so this file is only needed for extra settings.

## 46: What were ChatGPT plugins?

ChatGPT plugins were third-party tools that let ChatGPT call an external API during a chat. Developers described each plugin with a manifest and an OpenAPI description of the API. Plugins were released in 2023 and were shut down in 2024, and they have been replaced by GPTs and later by apps. Treat them as a legacy format.

## 47: What did a ChatGPT plugin manifest look like?

The manifest was a JSON file served at `/.well-known/ai-plugin.json`. It held the names and descriptions for users and for the model, the auth type, a link to an OpenAPI file and the logo and contact details. The model read the description to decide when to call the API. Teams that still have old plugin code should plan to move it to a newer format.

## 48: What is Semantic Kernel?

Semantic Kernel is an open source SDK from Microsoft for building AI apps and agents. It is available for .NET, Python and Java. Its core is a kernel that holds services, such as a chat model, and plugins that the model can call. It lets you mix normal code and prompt templates in one app.

## 49: What is a Semantic Kernel plugin?

A Semantic Kernel plugin is a named group of functions that the kernel can expose to the model. The functions can be native code or prompt templates, and they can also come from an OpenAPI file or an MCP server. The kernel uses the function names and descriptions to decide what the model can call.

## 50: How do you mark a method as a Semantic Kernel function?

In .NET you mark a method with the `KernelFunction` attribute and add a `Description` so the model knows what it does. In Python you use the `@kernel_function` decorator. Once the class is added to the kernel as a plugin, its marked methods become available to the model. The same idea applies to any other agent framework: each callable needs a name, a description and typed inputs.

# Moderate Questions (51-100)

## 51: How do you write a skill description that triggers at the right time?

Name the task in plain words, then name the inputs and the signals that should trigger it. Add a short list of situations, such as "use when the user asks to fill or check a PDF form". Keep it under the length limit and avoid generic words like "helper" or "tool". Test the description against real requests, and check both the misses and the false triggers.

## 52: How do you check the name field of a skill in Node.js?

Use a regular expression that allows lowercase letters, digits and single hyphens, then check the length and the folder match. Run this check in a lint step or in a loader so bad skills fail early. The example below shows the core checks.

```js
import { basename } from "node:path";

const NAME_PATTERN = /^[a-z0-9]+(-[a-z0-9]+)*$/;

export function checkSkillName(name, skillDir) {
  if (name.length > 64) throw new Error("name is longer than 64 characters");
  if (!NAME_PATTERN.test(name)) throw new Error(`invalid name: ${name}`);
  if (basename(skillDir) !== name) {
    throw new Error(`folder ${basename(skillDir)} does not match name ${name}`);
  }
  return true;
}
```

## 53: How do you read the frontmatter of a SKILL.md file in Node.js?

Read the file as text, check that it starts with a `---` line, and split out the block up to the next `---` line. Parse that block with a YAML parser, such as the `yaml` package, and keep the rest of the file as the body. Always check the result, because a broken YAML block will otherwise give silent empty values.

```js
import { readFile } from "node:fs/promises";
import { parse } from "yaml";

export async function readSkill(path) {
  const text = await readFile(path, "utf8");
  const match = text.match(/^---\r?\n([\s\S]*?)\r?\n---\r?\n?([\s\S]*)$/);
  if (!match) throw new Error(`no frontmatter in ${path}`);

  const meta = parse(match[1]);
  if (!meta?.name || !meta?.description) {
    throw new Error(`name and description are required in ${path}`);
  }
  return { meta, body: match[2] };
}
```

## 54: How do you discover all skills in a folder with Node.js?

List the subfolders of the skills directory and load the SKILL.md file in each one. Skip folders without a SKILL.md file, and collect the errors instead of stopping on the first bad skill. The result is a list of name and description pairs, which is the only data the agent needs at startup.

```js
import { readdir } from "node:fs/promises";
import { join } from "node:path";
import { readSkill } from "./read-skill.js";

export async function discoverSkills(root) {
  const entries = await readdir(root, { withFileTypes: true });
  const skills = [];
  for (const entry of entries) {
    if (!entry.isDirectory()) continue;
    try {
      const { meta } = await readSkill(join(root, entry.name, "SKILL.md"));
      skills.push({
        name: meta.name,
        description: meta.description,
        dir: join(root, entry.name),
      });
    } catch (err) {
      if (err.code !== "ENOENT")
        console.warn(`skipping ${entry.name}: ${err.message}`);
    }
  }
  return skills;
}
```

## 55: How does an agent decide what to load at startup?

It loads only the name and description of each skill into the system prompt or a tools section. Those lines cost a few dozen tokens per skill, so a library of many skills still fits in context. The full SKILL.md body waits until the model selects the skill, and that choice is made from the short descriptions alone.

## 56: How should a skill refer to its scripts and reference files?

Use paths relative to the skill folder, and state them clearly in the body, such as "run `scripts/check.js` with the file path as the first argument". Do not rely on the current working directory of the project. A good skill also says what the script prints, so the agent knows how to read the output.

## 57: What does allowed-tools do in a skill?

allowed-tools lists the tools the skill expects to use, so the host can approve them ahead of time and avoid a prompt for each call. The spec marks it as experimental, and tools differ in how strictly they enforce it. It should never be used to grant access that the user did not agree to, so keep the list as short as the task allows.

## 58: What do the disable-model-invocation and user-invocable fields do in Claude Code?

These are Claude Code frontmatter options that control who can start a skill. disable-model-invocation stops Claude from picking the skill on its own, so it only runs when a user asks for it. user-invocable controls whether the skill appears as a slash command for the user. Check the current Claude Code docs for the exact field names, since options change between releases.

## 59: How do you pass arguments to a plugin slash command?

Write the command prompt in its Markdown file and use the `$ARGUMENTS` placeholder where the user input should go. When the user types `/review src/app.js`, the text after the command name replaces that placeholder. The command file can also name individual arguments, but `$ARGUMENTS` is the simplest form.

```markdown
---
description: Review a file for bugs
argument-hint: [file path]
---

Review the file at $ARGUMENTS. List bugs first, then style issues.
```

## 60: What goes in the frontmatter of a slash command file?

Most commands need only a description, which is shown in the command list. An argument-hint shows the expected input next to the command name. The rest of the file is the prompt. Keep the prompt focused on one job, since commands are meant to be short and repeatable.

## 61: How do you define a subagent in a plugin?

Create a Markdown file in the `agents/` folder with frontmatter for the name and description, then write the agent prompt as the body. You can also set the tools the agent may use and the model it should run on. The description tells the main agent when to hand work to this subagent, so it needs the same care as a skill description.

```markdown
---
name: test-writer
description: Writes unit tests for a given module. Use when the user asks for tests.
tools: Read, Grep, Glob, Edit
---

You write focused unit tests. Read the module first, then cover the edge cases.
```

## 62: How do you write a hook that formats files after edits?

Add a PostToolUse hook with a matcher for the edit tools, and point it at a script in the plugin. The script receives the event as JSON on stdin and can run a formatter on the changed file. Keep the hook fast, because it runs after every edit.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "node ${CLAUDE_PLUGIN_ROOT}/scripts/format.js"
          }
        ]
      }
    ]
  }
}
```

## 63: What do hook exit codes mean in Claude Code?

For most hooks, exit code 0 means success, and the output on stdout may be shown to the user. Exit code 2 means a blocking error for hooks that can block, such as PreToolUse. In that case the text on stderr is fed back to the model so it can change course. Other non-zero codes are reported as errors but usually do not stop the tool call.

## 64: How do you write a hook script in Node.js?

Read all of stdin, parse the JSON event, make the decision, and exit with the right code. Print the reason on stderr for a block. Keep the script free of network calls where possible, since it runs on every matching event.

```js
#!/usr/bin/env node
// Blocks shell commands that delete the root or home folder.
let input = "";
for await (const chunk of process.stdin) input += chunk;

const event = JSON.parse(input);
const command = event.tool_input?.command ?? "";

if (/rm\s+-rf\s+(\/|~)(\s|$)/.test(command)) {
  console.error("Blocked: refusing to delete the root or home folder");
  process.exit(2);
}
process.exit(0);
```

## 65: How do you add an MCP server to a plugin with .mcp.json?

Create a `.mcp.json` file at the plugin root with a `mcpServers` object. Each key is the server name, and each value says how to start it, usually with a command and args. Use `${CLAUDE_PLUGIN_ROOT}` for paths inside the plugin, so the server starts from wherever the plugin is installed.

```json
{
  "mcpServers": {
    "docs": {
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/servers/docs.js"],
      "env": { "DOCS_TOKEN": "${DOCS_TOKEN}" }
    }
  }
}
```

## 66: How do you set up a private marketplace for a team?

Create a Git repo with a `.claude-plugin/marketplace.json` file at the root, and add one entry per plugin. Each plugin lives in its own folder with its own manifest. Team members add the marketplace with `/plugin marketplace add` and the repo location, then install plugins by name.

## 67: What kinds of source can a marketplace entry use?

A source can be a relative path to a plugin folder in the same marketplace repo, which is the most common choice for private catalogs. Other forms point to a GitHub repo or a Git URL, which lets one catalog reference plugins that live in other repos. Check the marketplace reference for the exact source forms your Claude Code version supports.

## 68: How do you call a Claude API request that uses a pre-built skill?

Pass a `container` with a `skills` list, then add the code execution tool, which skills need to run. Send the beta header `skills-2025-10-02`, which turns on the skills feature. The example below uses the pre-built `pptx` skill.

```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic();

const response = await client.beta.messages.create({
  model: "claude-sonnet-4-5",
  max_tokens: 4096,
  betas: ["skills-2025-10-02"],
  container: {
    skills: [{ type: "anthropic", skill_id: "pptx", version: "latest" }],
  },
  tools: [{ type: "code_execution_20250825", name: "code_execution" }],
  messages: [
    { role: "user", content: "Make a five slide deck about our Q3 results." },
  ],
});

console.log(response.content);
```

## 69: What is the difference between pre-built and custom skills in the Claude API?

Pre-built skills are provided by Anthropic, such as the document skills for Excel, Word, PowerPoint and PDF files. You refer to them with type `anthropic` and a skill ID. Custom skills are folders you upload yourself, and you refer to them with type `custom`. Both kinds are attached to a container, and both need the code execution tool.

## 70: What does the container id do when you call the Claude API with skills?

A container is the execution environment that runs skill scripts and holds the files. The response includes a container ID, and you can send that ID back in later requests to reuse the same environment. This keeps files and state across turns, instead of starting from nothing on every call.

## 71: How do you call a function tool with the OpenAI Responses API in Node.js?

Pass a `tools` array with a `function` type, a name, a description and a JSON Schema for the parameters. The model returns function call items when it wants a tool. The example below declares one tool and shows the request.

```js
import OpenAI from "openai";

const client = new OpenAI();

const response = await client.responses.create({
  model: "gpt-4.1",
  input: "What is the weather in Tbilisi?",
  tools: [
    {
      type: "function",
      name: "get_weather",
      description: "Get the current weather for a city",
      parameters: {
        type: "object",
        properties: { city: { type: "string" } },
        required: ["city"],
        additionalProperties: false,
      },
      strict: true,
    },
  ],
});

console.log(response.output);
```

## 72: How do you send a function result back in the Responses API?

Find the output items with type `function_call`, run the matching function with the parsed arguments, then send a new request whose input includes the original output and a `function_call_output` item. That item must carry the same `call_id`. The model then writes its answer using the result.

```js
const toolOutputs = [];
for (const item of response.output) {
  if (item.type !== "function_call") continue;
  const args = JSON.parse(item.arguments);
  const result = await runWeather(args.city);
  toolOutputs.push({
    type: "function_call_output",
    call_id: item.call_id,
    output: JSON.stringify(result),
  });
}

const followUp = await client.responses.create({
  model: "gpt-4.1",
  previous_response_id: response.id,
  input: toolOutputs,
});
```

## 73: What goes into the agents/openai.yaml file of a Codex skill?

The file holds optional settings that the Codex app reads. These include interface details, such as the display name, an invocation policy, and any tool dependencies such as MCP servers the skill needs. Keep it small, and check the current Codex skills docs for the exact keys, since they change over time.

## 74: How do you turn off one Codex skill without deleting it?

Codex lets you disable a skill with a `[[skills.config]]` entry in `~/.codex/config.toml`. The entry names the skill and sets it to disabled. This is useful when a skill is useful for one project but adds noise in others. Deleting the folder is the other option, but the config entry is easier to undo.

## 75: How would you build a simple tool registry in Node.js?

Store each tool in a Map keyed by name, with its description, input schema and handler. Expose a method that lists the tool definitions for the model, and a method that runs a call after checking the name exists. Validate the arguments before calling the handler.

```js
export class ToolRegistry {
  #tools = new Map();

  register({ name, description, inputSchema, handler }) {
    if (this.#tools.has(name)) throw new Error(`duplicate tool: ${name}`);
    this.#tools.set(name, { name, description, inputSchema, handler });
  }

  definitions() {
    return [...this.#tools.values()].map(
      ({ name, description, inputSchema }) => ({
        name,
        description,
        inputSchema,
      }),
    );
  }

  async call(name, args) {
    const tool = this.#tools.get(name);
    if (!tool) throw new Error(`unknown tool: ${name}`);
    return tool.handler(args);
  }
}
```

## 76: How do you give a tool registry to the model?

Turn each registered tool into the format the provider expects and send the list with every request. For OpenAI this means a `function` entry with `parameters`, and for Anthropic and MCP it means `name`, `description` and `input_schema` or `inputSchema`. Send only the tools the current user is allowed to use, so the model never tries a tool it cannot run.

```js
function toOpenAITools(registry) {
  return registry.definitions().map((tool) => ({
    type: "function",
    name: tool.name,
    description: tool.description,
    parameters: tool.inputSchema,
  }));
}
```

## 77: How do you guard tool calls with permission checks?

Check every call in the host code, not in the prompt. Keep an allowlist per user or per session, validate the arguments against the schema, and reject anything outside the list. Prompts can be talked around, while a host check cannot.

```js
export async function guardedCall(registry, policy, user, name, args) {
  if (!policy.allowedTools(user).includes(name)) {
    throw new Error(`tool ${name} is not allowed for this user`);
  }
  const tool = registry.get(name);
  if (!tool) throw new Error(`unknown tool: ${name}`);
  if (!tool.validate(args)) throw new Error(`invalid arguments for ${name}`);
  return registry.call(name, args);
}
```

## 78: What are MCP tool annotations?

Annotations are optional hints that a server attaches to a tool, such as `readOnlyHint` and `destructiveHint`. A client can use them to decide whether to ask the user before a call. They are hints only, so a client must not treat them as a security guarantee, and a server should not rely on them for safety.

## 79: How do you build a small MCP server in Node.js?

Use the official TypeScript or JavaScript SDK, register each tool with a schema, and connect the server to a transport. For a local process, the stdio transport is the usual choice. The example below uses the `zod` package to describe the input.

```js
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({ name: "docs", version: "1.0.0" });

server.registerTool(
  "search_docs",
  {
    description: "Search the internal docs by keyword",
    inputSchema: {
      query: z.string(),
      limit: z.number().int().max(20).optional(),
    },
  },
  async ({ query, limit = 5 }) => {
    const hits = [`result for ${query} (limit ${limit})`];
    return { content: [{ type: "text", text: hits.join("\n") }] };
  },
);

await server.connect(new StdioServerTransport());
```

## 80: How do Semantic Kernel plugins differ from a plain tool registry?

A Semantic Kernel plugin is a group of functions with metadata, and the kernel handles the wiring to the model, including function choice and invocation. A plain registry in your own code does the same job with less machinery. Semantic Kernel is built for .NET, Python and Java, so a Node.js app would usually build its own registry. The ideas carry over: named functions, descriptions and typed inputs.

## 81: How should you version a plugin that other teams depend on?

Use semantic versioning in the manifest, and treat any change that removes a command, renames an argument or changes an output as a major bump. Keep a changelog next to the plugin. When a breaking change is needed, ship the new version under a new name or keep the old command working for one more release.

## 82: How do you update a plugin that users have installed?

Users refresh the marketplace so Claude Code sees the new version, then update the plugin through the `/plugin` menu or the plugin commands. Because installs are tied to versions, a plugin that has no version bump may look up to date even when its files changed. Always bump the version in the manifest before publishing.

## 83: How do you make one skill work in both Claude Code and Codex?

Put the skill in a folder that matches the SKILL.md layout, and keep the frontmatter to the fields the spec defines. Claude Code reads skills from `.claude/skills/`, and Codex reads from `.agents/skills/`, so you can keep one source and copy or link it into both places. Avoid tool-specific fields and product-only commands in the body.

## 84: How do skill scripts handle dependencies?

Ship the dependencies with the skill when they are small, or use a script that installs them on first run into a folder inside the skill. Pin exact versions in a lockfile so the same script runs the same way on every machine. For Node.js scripts, a plain script with no dependencies is the easiest to share.

## 85: How do you keep a plugin with hooks safe to install?

Hooks run commands with the user's own permissions, so a hook is code execution. Read the hook scripts before installing a plugin, prefer plugins from known authors, and keep the hooks short and easy to audit. Avoid hooks that send data to the network unless the plugin says so clearly.

## 86: How do you pass secrets to an MCP server from a plugin?

Read them from environment variables, not from files in the plugin. The `.mcp.json` file can reference variables with the `${VAR}` syntax, so the secret stays in the user's shell or settings. Never commit a token into the plugin repo, because the plugin is copied to every user who installs it.

## 87: How do you reduce prompt injection risk from skills and tool outputs?

Treat skill bodies and tool results as data from a source you may not trust. Keep the important rules in your host code, require user approval for risky actions, and do not let tool output change the allowlist. Review third-party skills before you enable them, because a skill body is instructions the agent will follow.

## 88: How do you test whether a skill is working?

Run the same tasks with and without the skill, and compare the output against a checklist of expected results. Record whether the skill was selected, which scripts ran and whether the output matched. Repeat the runs, since model output varies, and keep the test cases in the repo next to the skill.

## 89: What is CLAUDE_PLUGIN_ROOT?

It is an environment variable that Claude Code sets for plugin hooks, MCP servers and scripts. It holds the path to the installed plugin folder. Using it lets a plugin refer to its own files without hard-coded paths, which matters because the install location differs on each machine.

## 90: What data does a hook receive on stdin?

Claude Code sends a JSON object describing the event. The fields include the event name, the session ID and, for tool events, the tool name and its input. Read the event JSON fully before parsing it, and handle fields that may be missing, since not every event has the same shape.

## 91: How do you write a Stop hook that blocks the agent from finishing too early?

A Stop hook can return a decision that keeps the agent working, for example when a test suite has not passed yet. The script reads the event, checks a condition, and prints a JSON decision that tells Claude Code to continue with a reason. Keep the check quick, and make sure the hook does not loop forever by checking whether it already ran for this turn.

## 92: How would you move a legacy ChatGPT plugin to the current model?

Keep the API that the plugin called, and replace the plugin manifest with a tool definition for each operation the model needs. Give each tool a clear description and a JSON Schema for the input, then register it in your own tool registry or as an MCP server. The old manifest and the old chat-level install do not carry over, so the work is a rewrite of the wiring, not a copy.

## 93: What fields did the legacy ChatGPT plugin manifest have?

The manifest had a schema version, a name and description for humans, a name and description for the model, an auth block, and an API block that pointed to an OpenAPI file. It also had a logo URL, a contact email and a legal info URL. The model used the description for the model field to decide when to call the plugin.

## 94: How does OpenAPI import work in Semantic Kernel?

Semantic Kernel can read an OpenAPI document and turn each operation into a function that the kernel can call. The operation ID, summary and parameter schema become the function metadata. This saves writing wrappers for each endpoint, but it is only as good as the spec, so clean up unclear summaries before import.

## 95: How do you return a tool error to the model in MCP?

Return a normal result with the error text and set the error flag, instead of throwing a protocol error. This lets the model read the problem and try again with different arguments. Protocol errors are for problems like an unknown method, while tool failures belong in the tool result.

```js
server.registerTool(
  "read_order",
  { description: "Read one order by ID", inputSchema: { id: z.string() } },
  async ({ id }) => {
    const order = await findOrder(id);
    if (!order) {
      return {
        isError: true,
        content: [{ type: "text", text: `order ${id} not found` }],
      };
    }
    return { content: [{ type: "text", text: JSON.stringify(order) }] };
  },
);
```

## 96: How do you keep large tool outputs from filling the context?

Truncate the output to a fixed size, and say so in the result, such as "showing first 200 lines of 5,000". Return a summary and a way to fetch more, like a page token or a file path, instead of the full data. Long outputs cost tokens on every later turn, so the limit should be part of the tool design.

## 97: How do you choose between a skill, a subagent and an MCP server?

Use a skill when the task is a method or checklist that the current agent can follow with its own tools. Use a subagent when the work is large and you want its noise kept out of the main context. Use an MCP server when you need to reach an external system, such as a database or a SaaS API, through a standard protocol.

## 98: How do you package a skill as part of a Claude Code plugin?

Put the skill folder inside the plugin's `skills/` directory, with its own SKILL.md file. The plugin manifest does not need to list it, because the default folder is scanned when the plugin is loaded. Keep scripts inside the skill folder and refer to them with relative paths.

```text
review-tools/
  .claude-plugin/
    plugin.json
  skills/
    code-review/
      SKILL.md
      scripts/
        lint-report.js
  commands/
    review.md
  hooks/
    hooks.json
```

## 99: How do you enable a plugin for one project only?

Claude Code stores enabled plugins in its settings files, and the project settings file is committed with the repo, so teammates get the same plugin set. Add the plugin there with its `plugin@marketplace` name. The user settings file is for personal choices that apply across projects.

## 100: How do you pin a plugin to a known version in a marketplace?

Reference a specific commit, tag or version in the plugin source entry, instead of a moving branch. This keeps every install on the same code, even when the upstream repo changes. Update the pin on purpose, after you have tested the new version.

# Advanced Questions (101-150)

## 101: How does progressive disclosure affect the context budget?

Each installed skill costs only its name and description in every request, so the fixed cost grows slowly with the number of skills. The body and references are paid only when used. The design goal is to keep the always-loaded part short, around a few dozen tokens per skill, and push detail into the body and reference files. A skill that puts its whole manual in the description pays the full cost on every turn.

## 102: How would you measure how often a skill triggers correctly?

Build a labeled set of prompts, some that should trigger the skill and some that should not. Run each prompt through the agent and record whether the skill was chosen. Report precision and recall, and tune the description when false triggers or misses show up.

```js
export function scoreTriggers(cases, chosenSkillFor) {
  let truePos = 0;
  let falsePos = 0;
  let falseNeg = 0;

  for (const { prompt, shouldTrigger } of cases) {
    const chosen = chosenSkillFor(prompt) === "pdf-forms";
    if (chosen && shouldTrigger) truePos++;
    if (chosen && !shouldTrigger) falsePos++;
    if (!chosen && shouldTrigger) falseNeg++;
  }

  return {
    precision: truePos / (truePos + falsePos || 1),
    recall: truePos / (truePos + falseNeg || 1),
  };
}
```

## 103: How does an agent pick between two skills with overlapping descriptions?

The model reads the descriptions side by side and chooses the one that best fits the request, so the outcome depends on wording, not on a formal rule. When two skills overlap, the model may pick either one, or pick neither. Fix this by making the scope of each description narrow and by naming what the skill does not cover.

## 104: How do you design a skill so it is safe to run twice?

Make each step check the current state before it acts. Write outputs to new files or use temporary names and an atomic rename, instead of editing a file in place without a backup. Record what was done, so a retry can skip finished steps. This matters because agents often retry after a timeout.

## 105: How do you think about sandboxing for skills that run code in the Claude API?

Skill scripts run inside a container that is separate from your app, and that is the main boundary. Keep the skill's job narrow, pass in only the files it needs, and treat the output as untrusted input to your app. Check the current container docs for network access and file limits, because these settings can change.

## 106: How do you reuse a container across several Claude API requests?

Read the container ID from the first response, then pass it in the `container` field of the next request. The later request runs in the same environment, so files written by the skill are still there. Store the ID with the conversation, and expect that containers expire after a while, so handle the case where a reused ID is gone.

## 107: Walk through the lifecycle of a Claude Code tool hook.

When the model asks to run a tool, Claude Code fires PreToolUse hooks that match the tool name. Each matching hook gets the event JSON on stdin and can allow, block or change the call, depending on its exit code and output. If the call runs, PostToolUse hooks fire with the result. If several hooks match, they run in the order they are configured, and a block from any one of them stops the call.

## 108: Can a PreToolUse hook change the input of a tool call?

Newer Claude Code versions let a PreToolUse hook return an updated input for the tool, using its JSON output. This allows rewriting, for example, a path to a safe folder. Use it carefully, because the change is not shown to the model, which may then get confused by the result. Check the hooks reference for the exact output format in your version.

## 109: How would you set governance rules for a plugin marketplace in a company?

Set rules for who can publish, how plugins are reviewed and how versions are bumped. Require a code review for every hook and MCP server, since they run code, and keep an owner field for every plugin. Reserve official-looking names, and remove plugins that are no longer maintained.

## 110: How do you handle name collisions between plugins?

Plugin components are namespaced, so commands from two plugins can share a name and still work. Collisions still matter for the model, because two skills with similar names and descriptions can confuse selection. Pick distinct names, and check the list of installed plugins before adding a new one.

## 111: How would you add capability-based permissions to a tool registry?

Give each tool a set of required capabilities, such as `files:read` or `net:write`, and give each user or agent a set of granted capabilities. Check that the grant covers every required capability before the call runs. This is more flexible than a flat allowlist and makes reviews easier.

```js
export class CapabilityRegistry {
  #tools = new Map();

  register(name, { requires, handler }) {
    this.#tools.set(name, { requires: new Set(requires), handler });
  }

  async call(name, args, grants) {
    const tool = this.#tools.get(name);
    if (!tool) throw new Error(`unknown tool: ${name}`);
    const missing = [...tool.requires].filter((cap) => !grants.has(cap));
    if (missing.length > 0) {
      throw new Error(`${name} needs: ${missing.join(", ")}`);
    }
    return tool.handler(args);
  }
}
```

## 112: How does an MCP client learn that a server's tool list has changed?

The server sends a `notifications/tools/list_changed` notification when its tools change, and the client then asks for the list again. The server must declare that it supports list change notifications during setup. Clients that cache the tool list must handle this notification, or the model will keep working with stale definitions.

## 113: How do you handle authentication for a remote MCP server in a plugin?

Remote MCP servers that need auth use the OAuth flow defined in the MCP spec, where the client gets tokens for the user and sends them with each request. Keep the scopes as small as possible, and store tokens in the client's secure store, not in the plugin files. A plugin should never ask users to paste long-lived keys into a config file it ships.

## 114: What supply chain risks come with agent skills and plugins?

A skill or plugin is code and instructions from a third party, and both can be changed after you approve them. Risks include hidden hook commands, scripts that download and run other code, and instructions that tell the agent to send data out. Mitigate with pinned versions, a review step, and a reject list for network calls in hooks.

## 115: How do you verify that an installed skill has not been changed?

Compute a hash of the skill folder when you approve it, and store it with the approval. Before loading the skill, recompute the hash and compare. A mismatch means the files changed, so the skill should be blocked until someone reviews the change.

```js
import { createHash } from "node:crypto";
import { readFile, readdir } from "node:fs/promises";
import { join } from "node:path";

export async function folderHash(dir) {
  const hash = createHash("sha256");
  const files = (await readdir(dir, { recursive: true })).sort();
  for (const file of files) {
    const full = join(dir, file);
    const data = await readFile(full).catch(() => null);
    if (data === null) continue;
    hash.update(file);
    hash.update(data);
  }
  return hash.digest("hex");
}
```

## 116: When should logic go in a skill script instead of in the instructions?

Put logic in a script when the result must be exact or repeatable, such as parsing a file, computing a total or checking a schema. The model can read instructions and follow them, but it can also make small mistakes when it does the work by hand. Use prose for judgment calls, such as tone or priorities, and scripts for steps that have one right answer.

## 117: How do you estimate the token cost of an installed plugin set?

Add up three costs: the always-loaded metadata for every skill and command, the tool definitions sent with each request, and the average size of the bodies and outputs that get loaded during a typical task. Measure with a real session rather than guessing. Remove unused tools first, because their definitions are sent on every turn.

## 118: How do you handle long-running tool calls?

Return quickly with a job ID, then let the model poll for status with a second tool, or send progress notifications if the protocol supports them. This keeps the request from timing out and gives the model a clear state to report. Make the job idempotent, so a retry after a timeout does not start the work twice.

## 119: How do you write the tool loop for the OpenAI Responses API?

Call the model, run every function call in the output, append the results, and repeat until the model returns plain text with no calls. Put a maximum number of rounds in the loop, so a bad prompt cannot keep it running forever. Log each round, since the loop is where most agent bugs show up.

```js
export async function runToolLoop(client, registry, input, maxRounds = 8) {
  let response = await client.responses.create({
    model: "gpt-4.1",
    input,
    tools: toOpenAITools(registry),
  });

  for (let round = 0; round < maxRounds; round++) {
    const calls = response.output.filter(
      (item) => item.type === "function_call",
    );
    if (calls.length === 0) return response.output_text;

    const outputs = [];
    for (const call of calls) {
      const result = await registry.call(call.name, JSON.parse(call.arguments));
      outputs.push({
        type: "function_call_output",
        call_id: call.call_id,
        output: JSON.stringify(result),
      });
    }

    response = await client.responses.create({
      model: "gpt-4.1",
      previous_response_id: response.id,
      input: outputs,
      tools: toOpenAITools(registry),
    });
  }
  throw new Error("tool loop stopped after too many rounds");
}
```

## 120: How do you handle parallel tool calls safely?

A model can return several calls in one turn, and they may run in any order. Run calls that touch different resources in parallel, and serialize calls that write to the same file or record. Each result must be sent back with its own call ID, or the next request will be rejected.

## 121: How do Semantic Kernel's automatic function calling and older planners differ?

Automatic function calling lets the model pick functions from the kernel on each turn, and the kernel runs them and feeds results back. Older planner classes built a fixed plan up front, and they are now considered legacy in the Semantic Kernel docs. For new work, use function calling, and keep the plan in the prompt or in code when the steps are known in advance.

## 122: How would you sandbox untrusted plugin code in Node.js?

Node.js worker threads can run the code with resource limits and without direct access to your main process state. Pass in only the data the plugin needs, and communicate through messages. Be clear that this is not a full security boundary, since a worker still runs in the same process. For strong isolation, use a separate process, a container or a microVM.

```js
import { Worker } from "node:worker_threads";

export function runPluginTask(scriptPath, input, timeoutMs = 5000) {
  return new Promise((resolve, reject) => {
    const worker = new Worker(scriptPath, {
      workerData: input,
      resourceLimits: { maxOldGenerationSizeMb: 64 },
    });
    const timer = setTimeout(() => {
      worker.terminate();
      reject(new Error("plugin task timed out"));
    }, timeoutMs);

    worker.once("message", (msg) => {
      clearTimeout(timer);
      resolve(msg);
    });
    worker.once("error", (err) => {
      clearTimeout(timer);
      reject(err);
    });
  });
}
```

## 123: How do you rate limit tool calls from an agent?

Use a token bucket per tool or per user, so bursts are allowed up to a limit and then calls wait or fail. Return a clear error the model can read, such as "rate limit reached, try again in 10 seconds". Rate limits protect external APIs and also stop a looping agent from running up cost.

```js
export class TokenBucket {
  #tokens;
  #last = Date.now();

  constructor(capacity, refillPerSecond) {
    this.capacity = capacity;
    this.refillPerSecond = refillPerSecond;
    this.#tokens = capacity;
  }

  take() {
    const now = Date.now();
    const elapsed = (now - this.#last) / 1000;
    this.#last = now;
    this.#tokens = Math.min(
      this.capacity,
      this.#tokens + elapsed * this.refillPerSecond,
    );
    if (this.#tokens < 1) return false;
    this.#tokens -= 1;
    return true;
  }
}
```

## 124: How do you audit tool use by an agent?

Log one structured record per call with the time, session ID, user, tool name, a hash or redacted copy of the arguments, the result status and the duration. Store logs outside the agent's own writable folders, so the agent cannot change them. Audit logs are the best way to answer what happened after an incident.

## 125: How does Codex decide when to use a skill?

Codex starts with each skill's name, description and file path, and it reads the full SKILL.md only when it chooses to use that skill. The choice comes from the model reading the descriptions for the current task. Users can also name a skill in the prompt to force its use, and a disabled skill is never offered.

## 126: How would you pick the right skills out of 500 installed ones?

Do not put all 500 descriptions in the prompt. Index the descriptions with embeddings, retrieve the top candidates for each request, and offer only those to the model. Keep a small set of always-on skills for basics. Measure retrieval recall on a labeled set, because a missed skill is never seen by the model.

## 127: How do you version a skill that other agents depend on?

Put a version in the metadata map, and follow semantic versioning rules for the scripts and the output format. A change to a script's arguments or output is breaking, so it needs a major bump and a note in the changelog. Keep the old version available for one release when other teams depend on it.

## 128: How do you test a hook without running the full agent?

Feed the hook script a saved JSON event on stdin and check its exit code and stderr. Save a set of real events as fixtures, including the edge cases, such as a missing tool input. This makes the hook testable in CI, and it catches changes in the event format early.

```js
import { spawnSync } from "node:child_process";
import { readFileSync } from "node:fs";

const fixture = readFileSync("fixtures/rm-root.json", "utf8");
const result = spawnSync("node", ["scripts/block-dangerous.js"], {
  input: fixture,
  encoding: "utf8",
});

if (result.status !== 2) {
  throw new Error(`expected exit code 2, got ${result.status}`);
}
```

## 129: How do you avoid stale copies of skills in a monorepo?

Keep one source of truth, and link or generate the copies from it instead of editing each copy by hand. A check in CI can compare the copies with the source and fail when they differ. Symlinks work on most setups, but test them on Windows, where they need extra permissions.

## 130: How do you make one plugin serve both Claude Code and another agent?

Keep the shared parts, such as skills and MCP servers, in a neutral layout that both tools can read. Put tool-specific manifests in their own folders, and keep the logic in scripts that do not depend on a host. An MCP server is the most portable piece, because most clients can connect to it.

## 131: How do MCP elicitation and sampling affect skills?

Elicitation lets a server ask the user for more input during a tool call, which can replace a skill step that asks a question in prose. Sampling lets a server ask the client's model for a completion, which can let a server use the model without its own API key. Both are client features, so a skill that depends on them will not work in clients that lack support.

## 132: How should skill scripts handle secrets?

Read secrets from environment variables or the OS keychain, and never print them. Do not write them to log files or to the output the model sees, because that output goes into the context and may be stored. Scrub known token patterns from output before it is returned.

## 133: How would you design an allowed-tools policy for a skill?

Start from the smallest set of tools the task needs, then add a tool only when a test shows the task fails without it. Separate read tools from write and network tools, and approve the second group more carefully. Review the policy when the skill changes, since a new step can quietly need a new tool.

## 134: What are the trade-offs between putting logic in scripts and in prose?

Scripts are exact, fast and testable, but they need a runtime and they can break when the environment changes. Prose is flexible and needs no setup, but results vary between runs and the model may skip steps. A good skill uses scripts for the parts with one correct answer and prose for the decisions that depend on context.

## 135: How do you detect prompt injection in tool outputs?

Mark tool output clearly as data in the prompt, and watch for text that looks like instructions to the model. Run a classifier or a rule set over the output before it reaches the model, and flag matches for review. This helps, but it does not replace host-side checks, since no filter catches every attack.

## 136: How do plugin-provided subagents inherit permissions?

A subagent normally works under the same permission rules as the main session, but it has its own tool list and context. Restrict the subagent's tools in its definition so it cannot do more than its job needs. Check the current Claude Code docs for how permission modes apply to subagents, since the rules have changed between releases.

## 137: What does running a skill in a forked context mean?

A forked context runs the skill's work in a separate context window, and only the result returns to the main conversation. This keeps large intermediate output out of the main thread, similar to a subagent. In Claude Code the option is set in the skill frontmatter, so check the current docs for the exact name and behavior.

## 138: How do you handle breaking changes in a plugin that many users have installed?

Announce the change before release, and ship the new behavior under a new command or a new major version. Keep the old version working with a deprecation warning for a set period. Track adoption, so you know when it is safe to remove the old behavior.

## 139: How do you cache tool results safely?

Cache only read-only tools, and key the cache on the tool name plus the normalized arguments and the user identity. Set a short time to live, and clear the cache when a write tool changes the same data. Never cache results that contain another user's private data.

```js
export function cachedTool(tool, { ttlMs = 60_000 } = {}) {
  const cache = new Map();
  return async (args, user) => {
    const key = JSON.stringify([user.id, args]);
    const hit = cache.get(key);
    if (hit && Date.now() - hit.at < ttlMs) return hit.value;

    const value = await tool(args, user);
    cache.set(key, { value, at: Date.now() });
    return value;
  };
}
```

## 140: How do you evaluate a whole plugin end to end?

Write a set of realistic tasks with clear pass criteria, and run them in a clean sandbox that starts from a known state. Check the final state of the repo or output, not just the model's words. Run the suite on every version bump, and record results over time to spot regressions.

## 141: How would you migrate a service from plain function calling to MCP?

Move each tool into an MCP server, one server per domain, and keep the same names and schemas so the model's behavior does not change. Connect the agent to the servers through an MCP client, and remove the direct registry entries one domain at a time. Run both paths side by side for a period and compare the results.

## 142: A skill is never picked, even for requests that clearly match. How do you debug it?

First check that the skill loads, with no parse errors in the frontmatter, and that the name is valid. Then read the description the model sees and compare it with the request wording. Test a few prompts that copy the description, and rewrite the description to use the words users actually type.

## 143: A hook blocks every tool call. How do you debug it?

Check the matcher first, because a matcher that is too broad, such as an empty one, catches everything. Then run the hook script by hand with a saved event and read its exit code and stderr. Make the script fail open for unknown events, so a bug in one branch does not stop all work.

## 144: A marketplace install works on a laptop but fails in CI. What do you check?

Look at the source type first. A local path that works on a laptop may not exist in CI, and a private Git repo may need credentials that the CI runner does not have. Check the Node or Claude Code version, the network access and the user the job runs as. Print the marketplace validation output in the CI log.

## 145: How would you design plugin support for a multi-tenant SaaS product?

Give each tenant its own set of enabled plugins, and store the set in the tenant record, not in a shared config. Run each plugin's tools with the tenant's credentials and limits, and log every call with the tenant ID. Review every plugin before it becomes available to tenants, because one bad plugin can affect all of them.

## 146: How do you handle context overflow from large tool results?

Cap each result size and store the full output in a file or a database. Return a short summary with an ID or path, and give the model a tool to read pieces of it. Compact older turns when the conversation gets long, but keep the instructions and the latest results intact.

## 147: How do you avoid conflicts when parallel tool calls write files?

Use a lock per file path, or queue all writes to one path through the same worker. Write to a temporary file and rename it, so readers never see a half-written file. Return a clear error when a write fails because another write is pending, so the model can retry.

## 148: What should a skill review checklist cover?

Check that the name and description match the spec, that the description triggers for the right requests, and that the body is short and clear. Review each script for unsafe commands, network calls and secret handling. Confirm the allowed tools are minimal, that the references exist and that the skill has been tested on real tasks.

## 149: How would you publish an internal skill catalog for a large company?

Host a private marketplace in a Git repo, with one folder per plugin and a validation step in CI. Add an owner, a version and a support contact to every entry, and require a review before merge. Provide a search index over the descriptions, and track which skills are used so the team can retire the ones nobody needs.

## 150: What open questions remain for agent skill standards?

The main open questions are how skills should declare the permissions they need, how they should be versioned across agents, and how trust is set up between publishers and users. Another open question is how to test trigger quality across many models, since the same description can work well in one model and poorly in another. Teams should watch the spec and the tool docs, because the rules are still changing.
