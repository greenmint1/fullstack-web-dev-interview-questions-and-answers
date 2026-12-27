# Zed AI Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about the AI features of the Zed editor: the agent panel, edit predictions, external agents over the Agent Client Protocol (ACP), Model Context Protocol (MCP) servers, and rules files. There are 50 easy, 50 moderate and 50 advanced questions. The answers follow Zed's documentation on zed.dev as checked in December 2026, including the tool permission settings that replaced the older `always_allow_tool_actions` boolean in Zed v0.224.0.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Zed?](#1-what-is-zed)
- [2: What is the agent panel in Zed?](#2-what-is-the-agent-panel-in-zed)
- [3: How do you give the agent context from your project?](#3-how-do-you-give-the-agent-context-from-your-project)
- [4: What is an edit prediction?](#4-what-is-an-edit-prediction)
- [5: How is an edit prediction different from a completion from the language server?](#5-how-is-an-edit-prediction-different-from-a-completion-from-the-language-server)
- [6: What is Zeta?](#6-what-is-zeta)
- [7: What do the eager and subtle edit prediction modes do?](#7-what-do-the-eager-and-subtle-edit-prediction-modes-do)
- [8: How do you accept an edit prediction?](#8-how-do-you-accept-an-edit-prediction)
- [9: How do you accept only part of an edit prediction?](#9-how-do-you-accept-only-part-of-an-edit-prediction)
- [10: What is the Agent Client Protocol (ACP)?](#10-what-is-the-agent-client-protocol-acp)
- [11: What is the Model Context Protocol (MCP) in the context of Zed?](#11-what-is-the-model-context-protocol-mcp-in-the-context-of-zed)
- [12: What is an external agent in Zed?](#12-what-is-an-external-agent-in-zed)
- [13: Which external agents does Zed list in its docs?](#13-which-external-agents-does-zed-list-in-its-docs)
- [14: Does Zed's built-in agent and an external agent share API keys?](#14-does-zeds-built-in-agent-and-an-external-agent-share-api-keys)
- [15: What is a thread in the agent panel?](#15-what-is-a-thread-in-the-agent-panel)
- [16: How do you review the changes an agent made to your files?](#16-how-do-you-review-the-changes-an-agent-made-to-your-files)
- [17: What is an agent profile?](#17-what-is-an-agent-profile)
- [18: Where is the Zed settings file?](#18-where-is-the-zed-settings-file)
- [19: What format does the Zed settings file use?](#19-what-format-does-the-zed-settings-file-use)
- [20: Which model providers can Zed's agent use?](#20-which-model-providers-can-zeds-agent-use)
- [21: How does Zed use Ollama?](#21-how-does-zed-use-ollama)
- [22: What does the edit_predictions.provider setting do?](#22-what-does-the-edit_predictionsprovider-setting-do)
- [23: Can you use GitHub Copilot for edit predictions in Zed?](#23-can-you-use-github-copilot-for-edit-predictions-in-zed)
- [24: What does the show_edit_predictions setting do?](#24-what-does-the-show_edit_predictions-setting-do)
- [25: How do you turn off edit predictions for certain files?](#25-how-do-you-turn-off-edit-predictions-for-certain-files)
- [26: What is the prediction_debounce setting?](#26-what-is-the-prediction_debounce-setting)
- [27: What does the Rules Library do?](#27-what-does-the-rules-library-do)
- [28: What is a .rules file?](#28-what-is-a-rules-file)
- [29: Does Zed read AGENTS.md?](#29-does-zed-read-agentsmd)
- [30: What does the agent do when it wants to run a terminal command?](#30-what-does-the-agent-do-when-it-wants-to-run-a-terminal-command)
- [31: What does the agent.tool_permissions.default setting accept?](#31-what-does-the-agenttool_permissionsdefault-setting-accept)
- [32: How do you add an MCP server from the Zed interface?](#32-how-do-you-add-an-mcp-server-from-the-zed-interface)
- [33: Where do MCP servers live in the settings file?](#33-where-do-mcp-servers-live-in-the-settings-file)
- [34: What fields does a local MCP server entry use?](#34-what-fields-does-a-local-mcp-server-entry-use)
- [35: What fields does a remote MCP server entry use?](#35-what-fields-does-a-remote-mcp-server-entry-use)
- [36: What is the key format for permissions on an MCP tool?](#36-what-is-the-key-format-for-permissions-on-an-mcp-tool)
- [37: Can an MCP server be installed from an extension?](#37-can-an-mcp-server-be-installed-from-an-extension)
- [38: Why might a Zed agent not see a tool from an MCP server?](#38-why-might-a-zed-agent-not-see-a-tool-from-an-mcp-server)
- [39: Can the agent run in a project without any API key?](#39-can-the-agent-run-in-a-project-without-any-api-key)
- [40: What is the difference between a plan that includes Zeta and one that does not?](#40-what-is-the-difference-between-a-plan-that-includes-zeta-and-one-that-does-not)
- [41: What does the agent do with a file you mention with @?](#41-what-does-the-agent-do-with-a-file-you-mention-with-)
- [42: Can you send a text selection to the agent?](#42-can-you-send-a-text-selection-to-the-agent)
- [43: What does the command palette do in Zed?](#43-what-does-the-command-palette-do-in-zed)
- [44: How do you see or change key bindings for AI actions?](#44-how-do-you-see-or-change-key-bindings-for-ai-actions)
- [45: What does the edit prediction keymap context mean?](#45-what-does-the-edit-prediction-keymap-context-mean)
- [46: Can the agent edit a file you have open without asking?](#46-can-the-agent-edit-a-file-you-have-open-without-asking)
- [47: What does it mean that an external agent owns its billing?](#47-what-does-it-mean-that-an-external-agent-owns-its-billing)
- [48: How do you start a new agent thread for a fresh task?](#48-how-do-you-start-a-new-agent-thread-for-a-fresh-task)
- [49: Does Zed show which model the agent is using?](#49-does-zed-show-which-model-the-agent-is-using)
- [50: What is one common mistake people make when first using Zed AI?](#50-what-is-one-common-mistake-people-make-when-first-using-zed-ai)

### Moderate Questions (51-100)

- [51: How do you bind your own key to accept an edit prediction?](#51-how-do-you-bind-your-own-key-to-accept-an-edit-prediction)
- [52: What modifier does subtle mode use by default?](#52-what-modifier-does-subtle-mode-use-by-default)
- [53: How do you ask for an edit prediction on demand?](#53-how-do-you-ask-for-an-edit-prediction-on-demand)
- [54: What happens to the debounce when you request a prediction manually?](#54-what-happens-to-the-debounce-when-you-request-a-prediction-manually)
- [55: What is the difference between setting the provider to none and setting show_edit_predictions to false?](#55-what-is-the-difference-between-setting-the-provider-to-none-and-setting-show_edit_predictions-to-false)
- [56: How do you set up Ollama for edit predictions?](#56-how-do-you-set-up-ollama-for-edit-predictions)
- [57: What does prompt_format do in the Ollama block?](#57-what-does-prompt_format-do-in-the-ollama-block)
- [58: What does max_output_tokens limit?](#58-what-does-max_output_tokens-limit)
- [59: Why does a self-hosted server need the /v1/completions endpoint?](#59-why-does-a-self-hosted-server-need-the-v1completions-endpoint)
- [60: How do you point Zed at an OpenAI-compatible server for edit predictions?](#60-how-do-you-point-zed-at-an-openai-compatible-server-for-edit-predictions)
- [61: How do you send Copilot requests to a GitHub Enterprise endpoint?](#61-how-do-you-send-copilot-requests-to-a-github-enterprise-endpoint)
- [62: How do you turn off edit predictions for one language only?](#62-how-do-you-turn-off-edit-predictions-for-one-language-only)
- [63: How do you add a custom external agent?](#63-how-do-you-add-a-custom-external-agent)
- [64: How do you install an external agent from the ACP registry?](#64-how-do-you-install-an-external-agent-from-the-acp-registry)
- [65: How do you sign in to Claude Agent inside a Zed thread?](#65-how-do-you-sign-in-to-claude-agent-inside-a-zed-thread)
- [66: Why might Gemini CLI use a key you did not expect?](#66-why-might-gemini-cli-use-a-key-you-did-not-expect)
- [67: What is the Poolside login flow in Zed?](#67-what-is-the-poolside-login-flow-in-zed)
- [68: How do you create a custom agent profile?](#68-how-do-you-create-a-custom-agent-profile)
- [69: What does enable_all_context_servers do in a profile?](#69-what-does-enable_all_context_servers-do-in-a-profile)
- [70: How do you make a profile that uses only one MCP server?](#70-how-do-you-make-a-profile-that-uses-only-one-mcp-server)
- [71: How do you let one MCP tool run without a prompt?](#71-how-do-you-let-one-mcp-tool-run-without-a-prompt)
- [72: What did agent.always_allow_tool_actions do?](#72-what-did-agentalways_allow_tool_actions-do)
- [73: How do remote MCP servers sign in?](#73-how-do-remote-mcp-servers-sign-in)
- [74: Why should you keep API keys out of a committed project settings file?](#74-why-should-you-keep-api-keys-out-of-a-committed-project-settings-file)
- [75: Why does a local MCP server work in the terminal but fail in Zed?](#75-why-does-a-local-mcp-server-work-in-the-terminal-but-fail-in-zed)
- [76: What is the difference between .rules and AGENTS.md when both exist?](#76-what-is-the-difference-between-rules-and-agentsmd-when-both-exist)
- [77: What should a good rules file contain?](#77-what-should-a-good-rules-file-contain)
- [78: What is a bad thing to put in a rules file?](#78-what-is-a-bad-thing-to-put-in-a-rules-file)
- [79: How do you keep rules files from growing too large?](#79-how-do-you-keep-rules-files-from-growing-too-large)
- [80: Why should a rules file defer to the linter instead of repeating its rules?](#80-why-should-a-rules-file-defer-to-the-linter-instead-of-repeating-its-rules)
- [81: How do you share the same rules across a team?](#81-how-do-you-share-the-same-rules-across-a-team)
- [82: How do you handle a repo with several packages that each need different rules?](#82-how-do-you-handle-a-repo-with-several-packages-that-each-need-different-rules)
- [83: How do you reduce the cost of a long agent thread?](#83-how-do-you-reduce-the-cost-of-a-long-agent-thread)
- [84: Can you come back to an old agent thread later?](#84-can-you-come-back-to-an-old-agent-thread-later)
- [85: What should you do when the agent keeps repeating the same wrong fix?](#85-what-should-you-do-when-the-agent-keeps-repeating-the-same-wrong-fix)
- [86: How do you test an MCP server outside Zed?](#86-how-do-you-test-an-mcp-server-outside-zed)
- [87: What do you check first when Zed does not show your settings change?](#87-what-do-you-check-first-when-zed-does-not-show-your-settings-change)
- [88: How do project settings relate to user settings?](#88-how-do-project-settings-relate-to-user-settings)
- [89: Why would a team set a project's edit prediction provider?](#89-why-would-a-team-set-a-projects-edit-prediction-provider)
- [90: How do you switch models for a task in the agent panel?](#90-how-do-you-switch-models-for-a-task-in-the-agent-panel)
- [91: What happens to a thread's context when you switch models?](#91-what-happens-to-a-threads-context-when-you-switch-models)
- [92: Why does an edit prediction sometimes appear late?](#92-why-does-an-edit-prediction-sometimes-appear-late)
- [93: When would you choose subtle mode over eager mode?](#93-when-would-you-choose-subtle-mode-over-eager-mode)
- [94: How do edit predictions and language server completions interact?](#94-how-do-edit-predictions-and-language-server-completions-interact)
- [95: Why does Tab sometimes insert whitespace instead of accepting a prediction?](#95-why-does-tab-sometimes-insert-whitespace-instead-of-accepting-a-prediction)
- [96: What are the trade-offs between Zeta and Copilot for edit predictions?](#96-what-are-the-trade-offs-between-zeta-and-copilot-for-edit-predictions)
- [97: What does a local provider like Ollama change for privacy?](#97-what-does-a-local-provider-like-ollama-change-for-privacy)
- [98: How do you exclude a folder with secrets from predictions?](#98-how-do-you-exclude-a-folder-with-secrets-from-predictions)
- [99: How do you check which profile an agent thread used?](#99-how-do-you-check-which-profile-an-agent-thread-used)
- [100: How do you troubleshoot slow edit predictions?](#100-how-do-you-troubleshoot-slow-edit-predictions)

### Advanced Questions (101-150)

- [101: How is the work split between Zed and an external agent over ACP?](#101-how-is-the-work-split-between-zed-and-an-external-agent-over-acp)
- [102: How does ACP move messages between the editor and the agent?](#102-how-does-acp-move-messages-between-the-editor-and-the-agent)
- [103: How does Zed pass its MCP servers to an external agent?](#103-how-does-zed-pass-its-mcp-servers-to-an-external-agent)
- [104: What are the main security risks of giving an agent MCP tools?](#104-what-are-the-main-security-risks-of-giving-an-agent-mcp-tools)
- [105: How would you reduce the impact of prompt injection from fetched content?](#105-how-would-you-reduce-the-impact-of-prompt-injection-from-fetched-content)
- [106: Why is allow-all risky on a shared machine?](#106-why-is-allow-all-risky-on-a-shared-machine)
- [107: How would you design a read-only review profile?](#107-how-would-you-design-a-read-only-review-profile)
- [108: How do you handle MCP credentials for a team repo?](#108-how-do-you-handle-mcp-credentials-for-a-team-repo)
- [109: Why might an edit prediction look stale by the time it appears?](#109-why-might-an-edit-prediction-look-stale-by-the-time-it-appears)
- [110: What context does an edit prediction request use?](#110-what-context-does-an-edit-prediction-request-use)
- [111: What is the main latency trade-off for local edit predictions?](#111-what-is-the-main-latency-trade-off-for-local-edit-predictions)
- [112: How would you evaluate whether AI edit predictions help a team?](#112-how-would-you-evaluate-whether-ai-edit-predictions-help-a-team)
- [113: How would you standardize agent behavior across a team that uses both Zed Agent and external agents?](#113-how-would-you-standardize-agent-behavior-across-a-team-that-uses-both-zed-agent-and-external-agents)
- [114: An external agent ignores the project rules file. What do you do?](#114-an-external-agent-ignores-the-project-rules-file-what-do-you-do)
- [115: An MCP server works in the terminal but not in Zed. Which causes would you check?](#115-an-mcp-server-works-in-the-terminal-but-not-in-zed-which-causes-would-you-check)
- [116: The agent panel freezes during a long run. How do you investigate?](#116-the-agent-panel-freezes-during-a-long-run-how-do-you-investigate)
- [117: How does context size affect an agent thread over time?](#117-how-does-context-size-affect-an-agent-thread-over-time)
- [118: What can you do when a thread is close to the context limit?](#118-what-can-you-do-when-a-thread-is-close-to-the-context-limit)
- [119: What is context compaction and why does it matter?](#119-what-is-context-compaction-and-why-does-it-matter)
- [120: How would you handle an MCP server that needs OAuth and stores tokens?](#120-how-would-you-handle-an-mcp-server-that-needs-oauth-and-stores-tokens)
- [121: How does the keymap decide when a binding applies?](#121-how-does-the-keymap-decide-when-a-binding-applies)
- [122: Why can Tab be a poor key for accepting edit predictions?](#122-why-can-tab-be-a-poor-key-for-accepting-edit-predictions)
- [123: How do you plan a settings change that old config files depend on?](#123-how-do-you-plan-a-settings-change-that-old-config-files-depend-on)
- [124: Why should a team pin the version of an external agent?](#124-why-should-a-team-pin-the-version-of-an-external-agent)
- [125: How would you onboard a new developer to Zed AI?](#125-how-would-you-onboard-a-new-developer-to-zed-ai)
- [126: How would you audit what an agent did in a team project?](#126-how-would-you-audit-what-an-agent-did-in-a-team-project)
- [127: How do you limit what a filesystem MCP server can reach?](#127-how-do-you-limit-what-a-filesystem-mcp-server-can-reach)
- [128: What does least privilege mean for an MCP tool allowlist?](#128-what-does-least-privilege-mean-for-an-mcp-tool-allowlist)
- [129: An agent needs to query a database through MCP. How do you set it up?](#129-an-agent-needs-to-query-a-database-through-mcp-how-do-you-set-it-up)
- [130: How do you weigh a hosted edit prediction provider against a self-hosted model for private code?](#130-how-do-you-weigh-a-hosted-edit-prediction-provider-against-a-self-hosted-model-for-private-code)
- [131: What happens when a rules file conflicts with a linter or formatter?](#131-what-happens-when-a-rules-file-conflicts-with-a-linter-or-formatter)
- [132: How do rules files work in a multi-root workspace?](#132-how-do-rules-files-work-in-a-multi-root-workspace)
- [133: How would you handle a monorepo where each package has its own test command?](#133-how-would-you-handle-a-monorepo-where-each-package-has-its-own-test-command)
- [134: What is the trade-off between debounce 0 and a debounce of 75 milliseconds?](#134-what-is-the-trade-off-between-debounce-0-and-a-debounce-of-75-milliseconds)
- [135: How do you estimate the cost of agent use for a team?](#135-how-do-you-estimate-the-cost-of-agent-use-for-a-team)
- [136: What changes when you switch models in the middle of a thread?](#136-what-changes-when-you-switch-models-in-the-middle-of-a-thread)
- [137: An external agent update breaks a workflow. How do you respond?](#137-an-external-agent-update-breaks-a-workflow-how-do-you-respond)
- [138: How does ACP reduce lock-in to one agent?](#138-how-does-acp-reduce-lock-in-to-one-agent)
- [139: When would you build an ACP agent instead of an MCP server?](#139-when-would-you-build-an-acp-agent-instead-of-an-mcp-server)
- [140: Explain how MCP and ACP fit into one architecture.](#140-explain-how-mcp-and-acp-fit-into-one-architecture)
- [141: Why would a team run an agent in CI instead of in the editor?](#141-why-would-a-team-run-an-agent-in-ci-instead-of-in-the-editor)
- [142: How would you test an MCP server you wrote?](#142-how-would-you-test-an-mcp-server-you-wrote)
- [143: Why do tool descriptions matter so much for an MCP server?](#143-why-do-tool-descriptions-matter-so-much-for-an-mcp-server)
- [144: How should an MCP server handle a long-running tool call?](#144-how-should-an-mcp-server-handle-a-long-running-tool-call)
- [145: What should you ask an AI vendor before you allow its model to read company code?](#145-what-should-you-ask-an-ai-vendor-before-you-allow-its-model-to-read-company-code)
- [146: How do you find out why an edit prediction is wrong?](#146-how-do-you-find-out-why-an-edit-prediction-is-wrong)
- [147: How would you keep a rules file short and still useful?](#147-how-would-you-keep-a-rules-file-short-and-still-useful)
- [148: What permission defaults would you set for a junior team?](#148-what-permission-defaults-would-you-set-for-a-junior-team)
- [149: How would you roll out Zed AI across a company?](#149-how-would-you-roll-out-zed-ai-across-a-company)
- [150: What do you measure to decide whether Zed AI is worth the cost?](#150-what-do-you-measure-to-decide-whether-zed-ai-is-worth-the-cost)

---

# Easy Questions (1-50)

## 1: What is Zed?

Zed is a code editor written in Rust that focuses on speed. It has a built-in collaboration model and a set of AI features, including an agent panel, edit predictions, and support for external coding agents.

## 2: What is the agent panel in Zed?

The agent panel is a side panel where you chat with an AI agent about your project. The agent can read files, search the code, edit files and run terminal commands, depending on the tools that are enabled for the current profile.

## 3: How do you give the agent context from your project?

You can type `@` in the prompt box to mention files, symbols, threads, rules or the current selection. The mentioned items are added to the message so the agent sees them without you pasting the code.

## 4: What is an edit prediction?

An edit prediction is an inline suggestion for the next edit you are likely to make. Zed shows it as ghost text in the editor, and you accept it with a key press. It is separate from the agent panel and does not need a chat prompt.

## 5: How is an edit prediction different from a completion from the language server?

A language server completion comes from the language tooling and usually offers a symbol or a snippet at the cursor. An edit prediction is generated by an AI model and can suggest a change across several lines based on your recent edits. Both can appear at the same time, so Zed has rules for which one wins.

## 6: What is Zeta?

Zeta is the model Zed built for edit predictions. It is the default edit prediction provider, and it is served by Zed, so you need to sign in to use it.

## 7: What do the eager and subtle edit prediction modes do?

In eager mode, which is the default, predictions appear inline as soon as the model has one. In subtle mode, predictions appear only while you hold a modifier key, which is `alt` by default. Subtle mode suits people who find constant suggestions distracting.

## 8: How do you accept an edit prediction?

In eager mode, pressing Tab accepts the prediction, unless the completion menu is open. The `alt-tab` key also accepts it on all platforms. If you want to type a real tab character in the leading whitespace, press Escape twice first to dismiss the prediction.

## 9: How do you accept only part of an edit prediction?

Zed has partial accept keys. The default `alt-k` accepts the next word, and `alt-j` accepts the next line. Partial accept helps when the model gets the first part right but the rest of the suggestion is not what you want.

## 10: What is the Agent Client Protocol (ACP)?

ACP is a protocol that lets an editor talk to a coding agent. The editor shows the conversation and the agent runs in its own process. Zed uses ACP to host external agents such as Claude, Codex and Gemini CLI inside its agent panel.

## 11: What is the Model Context Protocol (MCP) in the context of Zed?

MCP is an open protocol for giving AI agents access to tools and data, such as a database, an issue tracker or a documentation site. Zed can connect to MCP servers, and the built-in agent can call the tools those servers expose.

## 12: What is an external agent in Zed?

An external agent is a coding agent that runs outside Zed and connects through ACP. Zed shows its conversation in the agent panel, but the external agent keeps its own model choice, billing and login. Zed's built-in agent is called the Zed Agent.

## 13: Which external agents does Zed list in its docs?

The docs list Claude, Codex, OpenCode, GitHub Copilot, Cursor and Pi Coding Agent as common agents. They also have setup pages for Gemini CLI and Poolside. The docs say the list is curated and not complete, so check the registry for the current set.

## 14: Does Zed's built-in agent and an external agent share API keys?

No. An API key you add for Zed's built-in agent does not set up an external agent. Each external agent handles its own authentication, so you log in or configure its key in the agent itself.

## 15: What is a thread in the agent panel?

A thread is one conversation with the agent. It keeps the messages, the files it has read and the edits it has made. You can start a new thread for a new task and go back to older threads later.

## 16: How do you review the changes an agent made to your files?

After the agent edits files, Zed shows the changes as a diff that you can review. You can accept or reject each change. Reviewing the diff before you keep the edits is the main safety step when you let an agent write code.

## 17: What is an agent profile?

A profile is a named set of settings for the agent. It controls which built-in tools are on and which MCP servers the agent can use. For example, you can have one profile for writing code and another for read-only review.

## 18: Where is the Zed settings file?

Zed stores user settings in a JSON file called `settings.json`. On macOS and Linux it is `~/.config/zed/settings.json`. You can open it from the command palette, and Zed also reads a `.zed/settings.json` file in a project to override settings for that project.

## 19: What format does the Zed settings file use?

It uses JSON with comments. Zed supports line comments in the file, so you can note why a setting is there. Zed validates the file against a schema, which gives you autocomplete when you edit it.

## 20: Which model providers can Zed's agent use?

Zed can use hosted providers such as Anthropic, OpenAI and Google. It can also use local models through Ollama, and any server that speaks an OpenAI-compatible API. You choose the model from the model selector in the agent panel.

## 21: How does Zed use Ollama?

Ollama is a tool that runs models on your own machine. Zed can use it for the agent and for edit predictions, so the requests stay on your computer. You set the model name and API URL in the Zed settings.

## 22: What does the edit_predictions.provider setting do?

It picks the model that produces edit predictions. Values include `"zed"` for Zeta, `"copilot"` for GitHub Copilot, `"mercury"`, `"codestral"`, `"ollama"`, `"open_ai_compatible_api"`, and `"none"` to turn predictions off.

## 23: Can you use GitHub Copilot for edit predictions in Zed?

Yes. Set `edit_predictions.provider` to `"copilot"`. Copilot predictions use your Copilot subscription, so you do not need a Zed plan that includes Zeta.

## 24: What does the show_edit_predictions setting do?

When it is `false`, Zed hides the inline prediction indicators. You can set it for all languages or per language. Manual requests for a prediction still work when this setting is off.

## 25: How do you turn off edit predictions for certain files?

Use `edit_predictions.disabled_globs`. It takes a list of glob patterns, and Zed does not show predictions for files that match them. This is useful for secrets files, generated code or large data files.

## 26: What is the prediction_debounce setting?

It sets how long Zed waits after your last keystroke before it asks the model for a prediction. It is given in milliseconds and lives inside each provider's block. A higher value means fewer requests, and a lower value means suggestions appear sooner.

## 27: What does the Rules Library do?

The Rules Library is a place in the agent settings where you save reusable instructions for the agent. You can attach a saved rule to a thread when a task needs it. It keeps common guidance, such as a testing convention, in one place.

## 28: What is a .rules file?

A `.rules` file is a plain text file at the root of a project that holds instructions for the built-in Zed Agent. The agent reads it so it follows project conventions without you repeating them in every prompt.

## 29: Does Zed read AGENTS.md?

Yes. Zed's built-in agent reads an `AGENTS.md` file as project instructions, and it also looks at a few other instruction file names from other tools. If a `.rules` file exists, Zed uses it in preference to `AGENTS.md`.

## 30: What does the agent do when it wants to run a terminal command?

By default the agent asks you to confirm before it runs the tool. The global setting `agent.tool_permissions.default` has the value `"confirm"` by default. You can change it to `"allow"` or `"deny"` if you trust or want to block a tool class.

## 31: What does the agent.tool_permissions.default setting accept?

It accepts `"confirm"`, `"allow"` or `"deny"`. `"confirm"` asks each time, `"allow"` runs without asking, and `"deny"` blocks the tool. This setting is available in Zed v0.224.0 and later.

## 32: How do you add an MCP server from the Zed interface?

Open Settings, go to AI, then MCP Servers. Click Add Server and choose Add Local Server or Add Remote Server. Zed writes the matching entry to your settings file for you.

## 33: Where do MCP servers live in the settings file?

They live under the `context_servers` key. Each server gets a name you choose, and the fields depend on whether the server is local or remote.

## 34: What fields does a local MCP server entry use?

A local server uses `command`, `args` and `env`. `command` is the program to start, `args` is a list of arguments, and `env` holds environment variables such as an API token the server needs.

## 35: What fields does a remote MCP server entry use?

A remote server uses `url` and can also take `headers`. If you do not set an `Authorization` header, Zed can sign in with the standard MCP OAuth flow.

## 36: What is the key format for permissions on an MCP tool?

It is `mcp:<server>:<tool>`, for example `mcp:github:create_issue`. You use this key inside the tool permissions settings to set a rule for one tool from one server.

## 37: Can an MCP server be installed from an extension?

Yes. In the MCP Servers settings there is an Install from Extensions option. Some servers come as Zed extensions, and this option installs them without you writing the entry by hand.

## 38: Why might a Zed agent not see a tool from an MCP server?

The server may not be running, the profile may have that server turned off, or the tool permission may block it. Check the server status in the MCP Servers page first, then the profile settings.

## 39: Can the agent run in a project without any API key?

Not with a hosted model. The built-in agent needs a model, so you either add a provider key, sign in to a Zed plan that includes hosted models, or use a local model through Ollama. External agents need their own login or key.

## 40: What is the difference between a plan that includes Zeta and one that does not?

Zeta is the default edit prediction model, and it needs a Zed sign-in. The Free plan does not include Zeta, so people on Free use another provider such as Copilot or a local model. Check zed.dev/pricing for current limits, since plans change.

## 41: What does the agent do with a file you mention with @?

It reads the file as context for the request. The agent can also read other files on its own if it needs them, depending on the profile.

## 42: Can you send a text selection to the agent?

Yes. Select code in the editor and use the add to agent action, or mention the selection in the prompt. The selected lines go into the message with their file path, so the agent knows where they came from.

## 43: What does the command palette do in Zed?

The command palette lists actions you can run by name, such as opening settings or the agent panel. It is the quickest way to find AI actions when you do not remember the key binding.

## 44: How do you see or change key bindings for AI actions?

Open the keymap editor from the command palette. Key bindings are stored in `keymap.json`, and each binding can have a context that limits where it applies. For example, edit prediction bindings apply in the editor context.

## 45: What does the edit prediction keymap context mean?

It is a condition that makes a binding active only in an editor where an edit prediction is available. You use it to bind a custom key to accept or dismiss predictions without changing the default keys.

## 46: Can the agent edit a file you have open without asking?

It depends on your settings and the tool permission. With the default confirm setting, the agent asks before it writes a change. You can review the proposed edit before you accept it.

## 47: What does it mean that an external agent owns its billing?

The model usage is charged to the external agent's account, not to Zed. If you use Claude Agent or Codex in Zed, the costs go to the account you signed in with in that agent.

## 48: How do you start a new agent thread for a fresh task?

Start a new thread in the agent panel instead of continuing an old one. A new thread has a clean context, which keeps the model focused and avoids paying for old messages on every turn.

## 49: Does Zed show which model the agent is using?

Yes. The model selector in the agent panel shows the model for the current thread. You can switch models, and the change applies to the next message.

## 50: What is one common mistake people make when first using Zed AI?

They accept large agent edits without reading the diff. Review each change, run the tests and check the result before you keep the edits. Edit predictions need the same care, because a wrong suggestion can look right at a glance.

# Moderate Questions (51-100)

## 51: How do you bind your own key to accept an edit prediction?

Add an entry to `keymap.json` that uses the `Editor && edit_prediction` context, then bind your key to the accept action. Open the keymap editor and search for the accept action to find its exact name in your Zed version, since names can change between releases. The default accept keys are `alt-tab` and, on Linux and Windows, `alt-l`.

## 52: What modifier does subtle mode use by default?

Subtle mode shows predictions while you hold `alt` by default. You can change the modifier in the settings, but the default is what most people see first.

## 53: How do you ask for an edit prediction on demand?

Run the `editor: show edit prediction` action, or press the manual request key, which is `alt-\` by default. A manual request skips the debounce delay and works even when `show_edit_predictions` is `false`.

## 54: What happens to the debounce when you request a prediction manually?

The manual request skips the debounce, so the prediction starts right away. Automatic requests still wait for the configured `prediction_debounce` after your last keystroke.

## 55: What is the difference between setting the provider to none and setting show_edit_predictions to false?

Setting the provider to `"none"` turns the feature off for the model, so no requests go out. Setting `show_edit_predictions` to `false` hides the indicators but keeps the provider active. A manual request still works in the second case.

## 56: How do you set up Ollama for edit predictions?

Set the provider to `"ollama"` and fill in the `ollama` block with `api_url`, `model`, `prompt_format` and `max_output_tokens`. The model must already be pulled into Ollama on your machine. A small code model usually gives a quicker response than a large one.

## 57: What does prompt_format do in the Ollama block?

It sets the prompt template the model expects. The default is `"infer"`, which lets Zed pick a format for known models. Change it only when the model you run expects a different format.

## 58: What does max_output_tokens limit?

It caps how many tokens the model can return for one prediction. A low value keeps responses short and fast, and a high value allows longer edits but can slow each request.

## 59: Why does a self-hosted server need the /v1/completions endpoint?

Zed sends edit predictions as a text completion request, not as a chat message. A server used with the `open_ai_compatible_api` provider must implement the OpenAI `/v1/completions` endpoint, or the predictions will fail.

## 60: How do you point Zed at an OpenAI-compatible server for edit predictions?

Set the provider to `"open_ai_compatible_api"` and fill in the matching block with `api_url`, `model`, `prompt_format` and `max_output_tokens`. Test the endpoint with a plain HTTP request first, so you know the server responds before you blame Zed.

## 61: How do you send Copilot requests to a GitHub Enterprise endpoint?

Set `copilot.enterprise_uri` in your settings to the URL your organization gave you. Zed then sends Copilot requests to that endpoint instead of the public one.

## 62: How do you turn off edit predictions for one language only?

Use the `languages` block in the settings and set `show_edit_predictions` to `false` for that language name. Other languages keep the normal behavior, so you can keep predictions for TypeScript while hiding them for Markdown.

## 63: How do you add a custom external agent?

In the external agents settings, choose Add Custom Agent. Zed opens your settings file with an `agent_servers` entry. You give it a name, set `"type": "custom"`, and fill in `command`, `args` and `env`.

## 64: How do you install an external agent from the ACP registry?

Open Agent Settings, go to the External Agents page, click Add Agent, and choose Install from Registry. The registry installs the agent and adds an entry under `agent_servers`, which you can then configure.

## 65: How do you sign in to Claude Agent inside a Zed thread?

Run `/login` in the thread. The external agent handles the sign-in, and Zed does not store your Claude credentials as its own.

## 66: Why might Gemini CLI use a key you did not expect?

Gemini CLI reads `GEMINI_API_KEY` or `GOOGLE_AI_API_KEY` from the environment of the agent process. If neither is set, Zed passes the key from its Google AI provider as `GEMINI_API_KEY`. Check which key is active when you see unexpected usage.

## 67: What is the Poolside login flow in Zed?

The thread offers a Log in to Poolside action, which runs `pool login`. You can also set up the agent with `pool acp setup --editor zed`, which writes the entry to the Zed settings file.

## 68: How do you create a custom agent profile?

Add an entry under `agent` and `profiles` in the settings. Inside it you list the built-in `tools` you want on or off and the MCP servers to enable. Pick the profile from the agent panel when you start a thread that needs it.

## 69: What does enable_all_context_servers do in a profile?

It turns on every MCP server for that profile when set to `true`. Use it when the profile should see all configured servers. If you only want some servers, leave it off and turn on each one in the profile's `context_servers` block.

## 70: How do you make a profile that uses only one MCP server?

Turn off the built-in tools in the profile, then turn on the one server you want under `context_servers`. The agent then sees only the tools from that server, which keeps the tool list short and the permissions narrow.

## 71: How do you let one MCP tool run without a prompt?

Add a rule in `agent.tool_permissions.tools` with the key `mcp:<server>:<tool>` and set its `default` to `"allow"`. Other tools keep the global `confirm` default. Only allow tools that can do no harm if the model misuses them.

```json
{
  "agent": {
    "tool_permissions": {
      "default": "confirm",
      "tools": {
        "mcp:github:list_issues": {
          "default": "allow"
        }
      }
    }
  }
}
```

## 72: What did agent.always_allow_tool_actions do?

It was a boolean that allowed all agent tool actions without asking. It was replaced by the `tool_permissions` settings in Zed v0.224.0. If you see it in an old config, move the rule to the newer setting.

## 73: How do remote MCP servers sign in?

If the remote server entry has no `Authorization` header, Zed uses the standard MCP OAuth flow. The browser opens for you to sign in, and Zed stores the token. If you set an `Authorization` header yourself, Zed sends that header instead.

## 74: Why should you keep API keys out of a committed project settings file?

A project settings file is shared with the team and stored in git. A key placed in an MCP `env` block would leak to everyone with repo access. Use your shell environment or a secret manager, and keep the project file free of tokens.

## 75: Why does a local MCP server work in the terminal but fail in Zed?

Zed starts the server with the `env` you set in its entry, and it may not inherit the same shell variables or `PATH`. Set the full path to the command, add the variables the server needs to `env`, and check the Zed log for the start error.

## 76: What is the difference between .rules and AGENTS.md when both exist?

Zed uses `.rules` in preference to `AGENTS.md`, so the `AGENTS.md` file is ignored in that project. If your team uses `AGENTS.md` for other tools, do not add a `.rules` file by accident, or the agent will read a different set of instructions.

## 77: What should a good rules file contain?

It should hold conventions the agent cannot guess from the code: the test command, the lint command, the folder layout, naming rules and any files it must not edit. Short, concrete lines work better than long essays.

## 78: What is a bad thing to put in a rules file?

Secrets, tokens and personal notes. The rules file is sent to the model with each request, and it is often committed to git. Keep it to project facts that everyone on the team may read.

## 79: How do you keep rules files from growing too large?

Remove rules the agent already follows from the code or the linter. Move long, task-only guidance into a saved rule that you attach when needed. A small rules file costs fewer tokens on each turn.

## 80: Why should a rules file defer to the linter instead of repeating its rules?

The linter is checked on every save and in CI, while a rule in prose is only a hint to the model. If the rules repeat lint settings, they can drift out of date. Point to the lint command and let the tool enforce the style.

## 81: How do you share the same rules across a team?

Commit a `.rules` or `AGENTS.md` file to the repository so everyone gets the same instructions. Review changes to these files like code, because they change how the agent works for the whole team.

## 82: How do you handle a repo with several packages that each need different rules?

Put a short root rules file with shared conventions, then add package-specific notes in the files for each package if the agent supports them. Check the behavior by asking the agent what rules it sees, since support for nested files depends on the agent.

## 83: How do you reduce the cost of a long agent thread?

Start a new thread for a new task so old messages are not sent again. Mention only the files you need instead of the whole folder. Long threads hold more context, and each turn sends more tokens.

## 84: Can you come back to an old agent thread later?

Yes. Threads are kept in the thread history, so you can open an older one and continue. The old context comes back with it, so check that the earlier instructions still match what you want.

## 85: What should you do when the agent keeps repeating the same wrong fix?

Stop the run, add the missing fact to the rules or the prompt, and start a new thread with a clearer task. Repeating the same prompt rarely changes the result. Give it the error message, the file and the expected output.

## 86: How do you test an MCP server outside Zed?

Run its `command` with its `args` in a terminal, with the same `env` values, and send a test request over stdio. This shows whether the server starts and lists its tools, which separates server bugs from Zed configuration problems.

## 87: What do you check first when Zed does not show your settings change?

Look for a JSON error in `settings.json`. A syntax error can stop Zed from loading the file, and the error notice tells you the line. Fix the error, then reload the settings and check again.

## 88: How do project settings relate to user settings?

Zed reads the user settings file first and then applies the project file, so the project file wins for the keys it sets. Use this to set a model or a provider that only one repo needs, without changing your global setup.

## 89: Why would a team set a project's edit prediction provider?

It keeps everyone on the same provider for that repo. For example, a team with a required Copilot license can set the provider in the project settings, so the setting follows the code.

## 90: How do you switch models for a task in the agent panel?

Use the model selector on the thread. Pick a fast model for quick edits and a stronger one for a hard refactor. The new model applies to the next message in that thread.

## 91: What happens to a thread's context when you switch models?

The messages and files in the thread stay the same, and the new model reads them. Behavior can change because each model reads the same context differently, so test the result after a switch.

## 92: Why does an edit prediction sometimes appear late?

The debounce waits for a pause in typing, then the request goes to the provider. Network latency, a large model or a busy server can add more delay. Lower the debounce or pick a faster provider if the lag bothers you.

## 93: When would you choose subtle mode over eager mode?

Choose subtle mode when you write fast and do not want suggestions appearing as you type. Eager mode suits people who read predictions as they type and accept the good ones quickly.

## 94: How do edit predictions and language server completions interact?

When both are available, Zed decides which to show. In eager mode it shows the prediction unless the completion menu is open. This is why Tab sometimes opens a completion list instead of accepting the prediction.

## 95: Why does Tab sometimes insert whitespace instead of accepting a prediction?

When your cursor is in leading whitespace, Zed treats Tab as an indent instead of accepting the prediction. Press Escape twice to dismiss the prediction first, then Tab inserts the whitespace you wanted.

## 96: What are the trade-offs between Zeta and Copilot for edit predictions?

Zeta is built for Zed and needs a Zed sign-in, with the Free plan leaving it out. Copilot uses a Copilot subscription and may suit teams that already pay for it. Test both on your own code, since the results depend on the language and the style of your code.

## 97: What does a local provider like Ollama change for privacy?

Requests go to a server you run, so your code does not leave your machine for predictions. Zeta and other hosted providers send the context to their servers. Check the terms of each provider before you use it with private code.

## 98: How do you exclude a folder with secrets from predictions?

Add its path pattern to `edit_predictions.disabled_globs`. Predictions stay off for files that match, so the model does not see their contents while you edit them.

## 99: How do you check which profile an agent thread used?

Open the agent panel's profile selector to see which profile is active. Pick the profile you need before you send the first message, so the tools and servers you expect are the ones the agent uses from the start.

## 100: How do you troubleshoot slow edit predictions?

Check the provider status and your network first. Then try a smaller local model, lower `max_output_tokens`, or set a different debounce. Compare the speed with a manual request, which skips the debounce, to see whether the delay is in the model or in the trigger.

# Advanced Questions (101-150)

## 101: How is the work split between Zed and an external agent over ACP?

Zed owns the user interface, the thread view, the diff review and the permission prompts. The external agent runs as a separate process and owns its model, its tools and its login. ACP carries the messages between the two, so each side can change without the other needing to know its internals.

## 102: How does ACP move messages between the editor and the agent?

ACP is built on JSON-RPC, and the editor usually starts the agent as a child process and talks to it over standard input and output. Requests from the agent, such as a permission request or a file read, come back to the editor, which decides what to show you.

## 103: How does Zed pass its MCP servers to an external agent?

Zed can forward the MCP servers it has configured to the external agent over ACP. The agent then sees those tools. The agent may also read its own MCP config, so a tool can appear in one place and not the other. Check both when a tool is missing.

## 104: What are the main security risks of giving an agent MCP tools?

The biggest risk is prompt injection. Text in a web page, an issue or a file can tell the model to call a tool with bad arguments, such as sending data to an outside host. A tool that writes or sends data can cause real harm, so the permission for each tool should match the damage it can do.

## 105: How would you reduce the impact of prompt injection from fetched content?

Keep the default confirm setting for tools that write or send data. Give each profile only the tools it needs, and use read-only credentials for any data source. Treat content from the web as untrusted, and review any action that follows from it.

## 106: Why is allow-all risky on a shared machine?

With `agent.tool_permissions.default` set to `"allow"`, the agent can run commands and edit files without asking. On a shared or production-adjacent machine, one bad instruction could affect other people's work. Confirm mode keeps a person in the loop for each risky action.

## 107: How would you design a read-only review profile?

Turn off the built-in tools that write files or run commands, and keep only the read and search tools. Add a read-only MCP server for issue or docs lookup if the review needs it. Use this profile for code review so the agent can comment on code without changing it.

## 108: How do you handle MCP credentials for a team repo?

Keep tokens out of the committed settings file. Each developer sets the variables in their shell or in a local settings file that git ignores, and the committed file refers only to the server command. Rotate any token that was committed by mistake, since git keeps old history.

## 109: Why might an edit prediction look stale by the time it appears?

The model is given the file as it was when the request started. If you keep typing during the model's response, the prediction no longer matches the new text. Zed can cancel or discard a stale suggestion, and a shorter debounce or a faster model reduces how often this happens.

## 110: What context does an edit prediction request use?

It uses code near the cursor and recent edits you made, along with the file contents Zed has open. The exact context depends on the provider and on Zed's own rules for trimming it. Keep this in mind when you think about what a hosted provider can see.

## 111: What is the main latency trade-off for local edit predictions?

A larger model gives better suggestions but takes longer to answer on your hardware. A smaller model is faster and uses less memory but may suggest weaker edits. The right size depends on the machine, so measure the response time on your own computer.

## 112: How would you evaluate whether AI edit predictions help a team?

Pick a few representative tasks and measure how many suggestions are accepted and how many are rolled back. Track the time for the task and the number of review comments on the result. Compare these numbers with a period without predictions, so you judge the effect on the work and not just the feeling of speed.

## 113: How would you standardize agent behavior across a team that uses both Zed Agent and external agents?

Keep the shared instructions in one `AGENTS.md` or `.rules` file in the repo, and point each external agent at the same facts in its own instruction file. Commit the project MCP setup without secrets, and document the profile each role should use. Review the rules file like code so it stays accurate.

## 114: An external agent ignores the project rules file. What do you do?

External agents read their own configuration and may not read the Zed `.rules` file. Check the agent's documentation for its instruction file, then copy the shared facts there or link to them. Test with a small task that depends on one rule, so you can see which instructions the agent follows.

## 115: An MCP server works in the terminal but not in Zed. Which causes would you check?

Look at the `PATH` the editor gives the process, missing values in `env`, and the working directory the server expects. Use the full path to the command, pass every variable the server reads, and check the server's stderr in the Zed log. Test with the same `env` in the terminal to find the difference.

## 116: The agent panel freezes during a long run. How do you investigate?

First check whether the agent is waiting for a permission prompt, because a hidden prompt looks like a freeze. Next check the size of the thread and any large files it attached. Then look at the MCP server, since a slow tool call can hold the whole turn. Cancel the run and retry with a smaller task if needed.

## 117: How does context size affect an agent thread over time?

Each new turn sends the earlier messages and tool results again, so the input grows with the thread. The model reads more text, responses can slow down, and the cost per turn rises. A new thread for each task keeps the input small.

## 118: What can you do when a thread is close to the context limit?

Ask the agent to summarize the decisions and open items, then start a new thread with that summary and the files it needs. Some agents also compact old messages on their own. Either way, check that the summary keeps the constraints that matter, such as the test command and what must not change.

## 119: What is context compaction and why does it matter?

Compaction replaces older messages with a shorter summary so the thread fits in the model's window. It saves room, but the summary can drop detail. If the agent starts to ignore an early instruction, the compaction may be the cause, so restate the rule in the next message.

## 120: How would you handle an MCP server that needs OAuth and stores tokens?

Use the OAuth flow Zed offers for remote servers instead of a long-lived token in a file. Ask for the smallest scope the tools need, so a leaked token gives little access. Check that the server revokes tokens when a developer leaves the project.

## 121: How does the keymap decide when a binding applies?

Each binding has a context expression, such as `Editor && edit_prediction`. Zed checks the expression against the current focus and state, so a binding only fires when its context matches. Use the keymap editor to check which bindings are active before you add a new one, so you can spot a clash.

## 122: Why can Tab be a poor key for accepting edit predictions?

Tab is also used for indenting, moving through a snippet and choosing a completion item. Tab also has a role in the leading whitespace of a line and in the completion menu, so it can accept a prediction when you wanted to indent or pick a menu item. A separate key such as `alt-tab` avoids the conflict, and it is the default for accept on all platforms.

## 123: How do you plan a settings change that old config files depend on?

Read the release notes for the setting that moved, such as the change from `always_allow_tool_actions` to `tool_permissions`. Keep a note of the version each config was written for, then update one machine at a time. Test that the permission behavior still matches what you expect after the upgrade.

## 124: Why should a team pin the version of an external agent?

An agent update can change its tool names, its permission prompts or its model defaults. A pinned version keeps the behavior stable during a sprint. Where the registry does not pin, use a custom agent entry with a fixed command, so you control when the version changes.

## 125: How would you onboard a new developer to Zed AI?

Give them the shared rules file, the project profile and the list of allowed tools. Have them set their own keys in the shell, not in the repo, and run one small agent task in a throwaway branch. Show them how to review diffs and reject a bad change, since that is the step new users skip most.

## 126: How would you audit what an agent did in a team project?

Review the thread history, the diffs the agent produced and the tool calls it made. Commit changes in small steps so each agent edit has its own review point. For a stronger record, keep agent work on a branch and require a pull request before merge.

## 127: How do you limit what a filesystem MCP server can reach?

Give the server a root directory argument that covers only the project folder, not your home directory. Run it with a user account that has no access to secrets. The server's own config is the main control, since the editor does not sandbox what a tool does once it runs.

## 128: What does least privilege mean for an MCP tool allowlist?

Turn on only the tools a task needs, and set each to `confirm` unless it is read-only and safe. A profile with 3 read tools is easier to reason about than one with 40 tools. Revisit the list after a few weeks and remove tools nobody uses.

## 129: An agent needs to query a database through MCP. How do you set it up?

Use a read-only database role and a server that exposes only the queries you approve. Set the connection string in the server's `env`, outside the committed settings. Start with a staging copy, and keep write access out of the agent's profile.

## 130: How do you weigh a hosted edit prediction provider against a self-hosted model for private code?

Compare the data retention terms, where the requests go and who can see the logs. A self-hosted model keeps code on your network but needs hardware and upkeep. Pick the option that meets your policy, then test whether the suggestion quality is good enough for daily work.

## 131: What happens when a rules file conflicts with a linter or formatter?

The model may follow the rules file and produce code the linter rejects, or it may follow the linter and ignore the rule. Remove the conflict from the rules file, and let the tool that runs on save or in CI decide the style. The rules file should describe intent, such as the architecture, not formatting.

## 132: How do rules files work in a multi-root workspace?

Each root may have its own project files, so the agent may see instructions from more than one place. Check which files the agent loaded before you assume its behavior. Keep the rules for each root short and free of conflicts with the others.

## 133: How would you handle a monorepo where each package has its own test command?

Put the general conventions in the root rules file and the commands for each package in that package's own instruction file, if the agent supports nested files. Otherwise list the commands by package in the root file. Test one package task with the agent to confirm it runs the right command.

## 134: What is the trade-off between debounce 0 and a debounce of 75 milliseconds?

A debounce of 0 sends a request on every pause, so suggestions appear faster but more requests go out and more partial text is sent. A longer debounce sends fewer requests and wastes less model work, but suggestions appear later. Choose by how much you value speed against request volume.

## 135: How do you estimate the cost of agent use for a team?

Count the threads per developer per day, then multiply by the average input tokens per turn and the number of turns. Long threads grow the input on every turn, so the average matters more than the first message. Use the provider's usage page to check the estimate after a month.

## 136: What changes when you switch models in the middle of a thread?

The new model reads the same messages, but it may use tools differently and write in another style. Earlier model decisions stay in the context, which can bias the new model. For a clean comparison, start a new thread with each model.

## 137: An external agent update breaks a workflow. How do you respond?

Roll back to the last working version if the agent or registry allows it. Check the release notes for the changed tool names or permission behavior. Update your profile and rules to match, and keep a short note of the version each team member uses.

## 138: How does ACP reduce lock-in to one agent?

Because the editor talks to any agent that speaks ACP, you can switch from one agent to another without changing the editor. The conversation view and the diff review stay the same. The agent's own model, login and billing still differ, so switching has a cost even when the editor does not change.

## 139: When would you build an ACP agent instead of an MCP server?

Build an ACP agent when you want a new coding agent that runs inside the editor and handles the whole conversation. Build an MCP server when you want to give existing agents access to one tool or data source. In short, ACP connects an editor to an agent, and MCP connects an agent to its tools.

## 140: Explain how MCP and ACP fit into one architecture.

The user talks to the editor, the editor talks to the agent over ACP, and the agent calls tools on MCP servers. Each layer has its own permission and config. A bug can sit in any of the three, so test each link separately when something breaks.

## 141: Why would a team run an agent in CI instead of in the editor?

CI gives a repeatable environment, a fixed set of tools and a log of every run. An editor session depends on one person's machine and settings. Use CI for tasks like batch fixes or checks, and keep the editor for interactive work where a person reviews each step.

## 142: How would you test an MCP server you wrote?

Test each tool with valid and invalid inputs and check the error messages. Run the server over stdio in a test script and confirm it lists its tools and returns the expected results. Add a short check that the tool descriptions are accurate, since the model relies on them.

## 143: Why do tool descriptions matter so much for an MCP server?

The model chooses tools by reading their names and descriptions. A vague description leads to the wrong tool or no tool call at all. Write each description to say what the tool does, what it needs and what it returns, and keep the names short and specific.

## 144: How should an MCP server handle a long-running tool call?

Report progress when the protocol allows it, set a timeout so a stuck call ends, and return a clear error when the work fails. A tool that hangs makes the whole agent turn hang. Keep each call small, and split big jobs into several calls.

## 145: What should you ask an AI vendor before you allow its model to read company code?

Ask how long prompts and outputs are kept, whether they are used for training, who can see the logs and which regions process the data. Ask whether a zero retention option exists for your plan. Write the answers into your security review, since the vendor's marketing page may change.

## 146: How do you find out why an edit prediction is wrong?

Look at the file and the code near the cursor, then check whether the model had the context it needed. Try the same request with a manual trigger to see whether the debounce or the model is the problem. If one provider is consistently wrong for your language, switch to another and compare.

## 147: How would you keep a rules file short and still useful?

Keep only facts the agent cannot read from the code: the commands, the layout, the rules that are easy to break. Remove anything the linter already checks. Review the file every few months, and delete any rule that the current code no longer needs.

## 148: What permission defaults would you set for a junior team?

Keep the default confirm for every tool that writes files or runs commands, and allow only read tools by default. Set up a review step, so each agent change goes through a pull request. Loosen the rules later for people who have shown good judgment on the review.

## 149: How would you roll out Zed AI across a company?

Start with a pilot team on a clear set of tasks, and write shared rules and a profile for them. Measure the review time, the rollback rate and the number of security exceptions. Expand in stages, with a named owner for the rules file and the MCP config.

## 150: What do you measure to decide whether Zed AI is worth the cost?

Measure the time to finish typical tasks, the share of agent edits that pass review without changes, the number of defects found after merge and the monthly spend per developer. Compare these with the same work done without AI features. Review the numbers each quarter, because the models and prices change quickly.
