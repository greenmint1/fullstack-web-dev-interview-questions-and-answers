# Claude Desktop and MCP Clients Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about Claude Desktop and the MCP clients behind it, split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers follow the MCP spec version 2026-07-28, the latest stable revision as of December 2026. They cover the Claude Desktop app, `claude_desktop_config.json`, desktop extensions (`.mcpb` bundles), remote connectors, how an MCP client works (transports, capabilities, roots, sampling, elicitation and auth) and other MCP clients. Code examples use the `@modelcontextprotocol/sdk` client API for Node.js. This file is about the client side. For the server side, see [MCP](../agents/mcp.md). Claude Desktop and other hosts change often, so check the official docs for exact menu names and file locations.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Claude Desktop?](#1-what-is-claude-desktop)
- [2: What is an MCP host in the context of Claude Desktop?](#2-what-is-an-mcp-host-in-the-context-of-claude-desktop)
- [3: What is the difference between Claude Desktop and claude.ai in the browser?](#3-what-is-the-difference-between-claude-desktop-and-claudeai-in-the-browser)
- [4: What is the Model Context Protocol?](#4-what-is-the-model-context-protocol)
- [5: What is claude_desktop_config.json?](#5-what-is-claude_desktop_configjson)
- [6: Where is claude_desktop_config.json on macOS?](#6-where-is-claude_desktop_configjson-on-macos)
- [7: What does a minimal claude_desktop_config.json look like?](#7-what-does-a-minimal-claude_desktop_configjson-look-like)
- [8: What are the required fields for a local server entry in claude_desktop_config.json?](#8-what-are-the-required-fields-for-a-local-server-entry-in-claude_desktop_configjson)
- [9: Do you need to restart Claude Desktop after editing the config file?](#9-do-you-need-to-restart-claude-desktop-after-editing-the-config-file)
- [10: Can you put a remote server URL in claude_desktop_config.json?](#10-can-you-put-a-remote-server-url-in-claude_desktop_configjson)
- [11: What is a Claude Desktop connector?](#11-what-is-a-claude-desktop-connector)
- [12: What is a desktop extension?](#12-what-is-a-desktop-extension)
- [13: What was the older name for desktop extensions?](#13-what-was-the-older-name-for-desktop-extensions)
- [14: How do you install a desktop extension?](#14-how-do-you-install-a-desktop-extension)
- [15: What is the manifest.json file in a desktop extension?](#15-what-is-the-manifestjson-file-in-a-desktop-extension)
- [16: What is a minimal manifest.json for a Node.js desktop extension?](#16-what-is-a-minimal-manifestjson-for-a-nodejs-desktop-extension)
- [17: What tools help you build a desktop extension?](#17-what-tools-help-you-build-a-desktop-extension)
- [18: What is the difference between a desktop extension and a manual config entry?](#18-what-is-the-difference-between-a-desktop-extension-and-a-manual-config-entry)
- [19: What does user_config do in a manifest?](#19-what-does-user_config-do-in-a-manifest)
- [20: What is stdio in MCP?](#20-what-is-stdio-in-mcp)
- [21: What is Streamable HTTP in MCP?](#21-what-is-streamable-http-in-mcp)
- [22: Which transport do remote connectors in Claude use?](#22-which-transport-do-remote-connectors-in-claude-use)
- [23: What is the HTTP+SSE transport?](#23-what-is-the-httpsse-transport)
- [24: What does the stdio transport require from the server's standard output?](#24-what-does-the-stdio-transport-require-from-the-servers-standard-output)
- [25: What is a capability in MCP?](#25-what-is-a-capability-in-mcp)
- [26: Which capabilities can an MCP client declare?](#26-which-capabilities-can-an-mcp-client-declare)
- [27: What are roots in MCP?](#27-what-are-roots-in-mcp)
- [28: What is sampling in MCP?](#28-what-is-sampling-in-mcp)
- [29: What is elicitation in MCP?](#29-what-is-elicitation-in-mcp)
- [30: What does a client return for an elicitation request?](#30-what-does-a-client-return-for-an-elicitation-request)
- [31: What is the difference between a client and a server in MCP?](#31-what-is-the-difference-between-a-client-and-a-server-in-mcp)
- [32: What does client.connect do in the Node.js SDK?](#32-what-does-clientconnect-do-in-the-nodejs-sdk)
- [33: How do you create an MCP client in Node.js?](#33-how-do-you-create-an-mcp-client-in-nodejs)
- [34: How do you list the tools from a connected server?](#34-how-do-you-list-the-tools-from-a-connected-server)
- [35: How do you call a tool with the Node.js client?](#35-how-do-you-call-a-tool-with-the-nodejs-client)
- [36: How do you close an MCP client connection?](#36-how-do-you-close-an-mcp-client-connection)
- [37: What is a tool in the MCP client view?](#37-what-is-a-tool-in-the-mcp-client-view)
- [38: What is a resource in the MCP client view?](#38-what-is-a-resource-in-the-mcp-client-view)
- [39: What is a prompt in the MCP client view?](#39-what-is-a-prompt-in-the-mcp-client-view)
- [40: Who decides when a tool runs in Claude Desktop?](#40-who-decides-when-a-tool-runs-in-claude-desktop)
- [41: What is the Model Context Protocol Inspector?](#41-what-is-the-model-context-protocol-inspector)
- [42: How do you check that a local server works before adding it to Claude Desktop?](#42-how-do-you-check-that-a-local-server-works-before-adding-it-to-claude-desktop)
- [43: What logs does Claude Desktop keep for MCP servers?](#43-what-logs-does-claude-desktop-keep-for-mcp-servers)
- [44: What does it mean when a server shows as failed in Claude Desktop?](#44-what-does-it-mean-when-a-server-shows-as-failed-in-claude-desktop)
- [45: Why must you use absolute paths in claude_desktop_config.json?](#45-why-must-you-use-absolute-paths-in-claude_desktop_configjson)
- [46: Why might npx be a problem in a desktop config entry?](#46-why-might-npx-be-a-problem-in-a-desktop-config-entry)
- [47: What is the difference between the env key and the args key?](#47-what-is-the-difference-between-the-env-key-and-the-args-key)
- [48: Where should you keep an API key for a local MCP server?](#48-where-should-you-keep-an-api-key-for-a-local-mcp-server)
- [49: What does a connector look like in the Claude settings?](#49-what-does-a-connector-look-like-in-the-claude-settings)
- [50: What is the main difference between a local MCP server and a remote MCP server?](#50-what-is-the-main-difference-between-a-local-mcp-server-and-a-remote-mcp-server)

### Moderate Questions (51-100)

- [51: How do you set up a Node.js stdio server for Claude Desktop step by step?](#51-how-do-you-set-up-a-nodejs-stdio-server-for-claude-desktop-step-by-step)
- [52: How do you pass a secret to a local server without storing it in the config file?](#52-how-do-you-pass-a-secret-to-a-local-server-without-storing-it-in-the-config-file)
- [53: How do you add several servers to claude_desktop_config.json?](#53-how-do-you-add-several-servers-to-claude_desktop_configjson)
- [54: Why should a desktop config entry use node with an absolute path to the server file?](#54-why-should-a-desktop-config-entry-use-node-with-an-absolute-path-to-the-server-file)
- [55: How do you manage a desktop extension's settings after install?](#55-how-do-you-manage-a-desktop-extensions-settings-after-install)
- [56: What is a good way to write a manifest for a server that needs a folder path?](#56-what-is-a-good-way-to-write-a-manifest-for-a-server-that-needs-a-folder-path)
- [57: How do you update a desktop extension?](#57-how-do-you-update-a-desktop-extension)
- [58: What does it mean that connectors run from Anthropic's cloud?](#58-what-does-it-mean-that-connectors-run-from-anthropics-cloud)
- [59: What is the OAuth flow for a remote connector?](#59-what-is-the-oauth-flow-for-a-remote-connector)
- [60: What OAuth options does Claude offer when adding a custom connector?](#60-what-oauth-options-does-claude-offer-when-adding-a-custom-connector)
- [61: What callback URL should a remote server allow for Claude?](#61-what-callback-url-should-a-remote-server-allow-for-claude)
- [62: How do you add a remote connector to Claude Desktop?](#62-how-do-you-add-a-remote-connector-to-claude-desktop)
- [63: How do you send an API key to a remote server that does not use OAuth?](#63-how-do-you-send-an-api-key-to-a-remote-server-that-does-not-use-oauth)
- [64: Who can add custom connectors on a Team or Enterprise plan?](#64-who-can-add-custom-connectors-on-a-team-or-enterprise-plan)
- [65: What does a remote connector's tool list depend on?](#65-what-does-a-remote-connectors-tool-list-depend-on)
- [66: How does Streamable HTTP handle a client request?](#66-how-does-streamable-http-handle-a-client-request)
- [67: What is an Mcp-Session-Id header and is it still used?](#67-what-is-an-mcp-session-id-header-and-is-it-still-used)
- [68: How do you pass the protocol version to a remote server?](#68-how-do-you-pass-the-protocol-version-to-a-remote-server)
- [69: How do you connect to a remote server with the Node.js SDK?](#69-how-do-you-connect-to-a-remote-server-with-the-nodejs-sdk)
- [70: What does the authProvider option do in the Node.js client?](#70-what-does-the-authprovider-option-do-in-the-nodejs-client)
- [71: What is the difference between a tool error and a protocol error?](#71-what-is-the-difference-between-a-tool-error-and-a-protocol-error)
- [72: How should a client handle a JSON-RPC error with code -32601?](#72-how-should-a-client-handle-a-json-rpc-error-with-code--32601)
- [73: How should a host handle a tool call that takes a long time?](#73-how-should-a-host-handle-a-tool-call-that-takes-a-long-time)
- [74: How do you handle a roots request in the Node.js client?](#74-how-do-you-handle-a-roots-request-in-the-nodejs-client)
- [75: When should a client send a roots list changed notification?](#75-when-should-a-client-send-a-roots-list-changed-notification)
- [76: Why should a client validate paths that a server sends in a tool call?](#76-why-should-a-client-validate-paths-that-a-server-sends-in-a-tool-call)
- [77: How do you handle a sampling request in the Node.js client?](#77-how-do-you-handle-a-sampling-request-in-the-nodejs-client)
- [78: Why does sampling need a human in the loop?](#78-why-does-sampling-need-a-human-in-the-loop)
- [79: What model preferences can a server send in a sampling request?](#79-what-model-preferences-can-a-server-send-in-a-sampling-request)
- [80: How do you handle an elicitation request in the Node.js client?](#80-how-do-you-handle-an-elicitation-request-in-the-nodejs-client)
- [81: What does the requestedSchema field in form mode elicitation contain?](#81-what-does-the-requestedschema-field-in-form-mode-elicitation-contain)
- [82: What is URL mode elicitation used for?](#82-what-is-url-mode-elicitation-used-for)
- [83: Why should a client never collect passwords through form mode elicitation?](#83-why-should-a-client-never-collect-passwords-through-form-mode-elicitation)
- [84: How should a client show an elicitation request to the user?](#84-how-should-a-client-show-an-elicitation-request-to-the-user)
- [85: What does a client do when the user closes an elicitation dialog?](#85-what-does-a-client-do-when-the-user-closes-an-elicitation-dialog)
- [86: What is a tool annotation, and how should a client use it?](#86-what-is-a-tool-annotation-and-how-should-a-client-use-it)
- [87: What does the Claude Desktop permission prompt protect against?](#87-what-does-the-claude-desktop-permission-prompt-protect-against)
- [88: What is prompt injection through tool results, and why does it matter for clients?](#88-what-is-prompt-injection-through-tool-results-and-why-does-it-matter-for-clients)
- [89: How do you connect Claude Code to an MCP server?](#89-how-do-you-connect-claude-code-to-an-mcp-server)
- [90: How do you add an MCP server to Cursor?](#90-how-do-you-add-an-mcp-server-to-cursor)
- [91: How does VS Code store MCP server settings?](#91-how-does-vs-code-store-mcp-server-settings)
- [92: What is the main difference between Claude Desktop config and VS Code MCP config?](#92-what-is-the-main-difference-between-claude-desktop-config-and-vs-code-mcp-config)
- [93: How do you add a remote MCP server to ChatGPT?](#93-how-do-you-add-a-remote-mcp-server-to-chatgpt)
- [94: How do you test a remote server without a host app?](#94-how-do-you-test-a-remote-server-without-a-host-app)
- [95: How do you test OAuth on a remote server?](#95-how-do-you-test-oauth-on-a-remote-server)
- [96: What is the resource parameter in OAuth for MCP?](#96-what-is-the-resource-parameter-in-oauth-for-mcp)
- [97: What is the WWW-Authenticate header used for in MCP?](#97-what-is-the-www-authenticate-header-used-for-in-mcp)
- [98: What is protected resource metadata?](#98-what-is-protected-resource-metadata)
- [99: Why is a stdio server not using OAuth?](#99-why-is-a-stdio-server-not-using-oauth)
- [100: How do you handle a remote server that goes offline during a session?](#100-how-do-you-handle-a-remote-server-that-goes-offline-during-a-session)

### Advanced Questions (101-150)

- [101: How does an MCP client match a response to a request?](#101-how-does-an-mcp-client-match-a-response-to-a-request)
- [102: What is a notification and why does it have no id?](#102-what-is-a-notification-and-why-does-it-have-no-id)
- [103: How should a client implement request timeouts?](#103-how-should-a-client-implement-request-timeouts)
- [104: How does cancellation work in MCP?](#104-how-does-cancellation-work-in-mcp)
- [105: What is the stdio framing rule that clients must follow?](#105-what-is-the-stdio-framing-rule-that-clients-must-follow)
- [106: How should a stdio client handle a child process that exits?](#106-how-should-a-stdio-client-handle-a-child-process-that-exits)
- [107: What does the SSE resume mechanism in Streamable HTTP rely on?](#107-what-does-the-sse-resume-mechanism-in-streamable-http-rely-on)
- [108: Why are sessions removed in the 2026-07-28 spec, and what does that change for clients?](#108-why-are-sessions-removed-in-the-2026-07-28-spec-and-what-does-that-change-for-clients)
- [109: What is the _meta field in the stateless design?](#109-what-is-the-_meta-field-in-the-stateless-design)
- [110: What is server/discover and why would a client call it?](#110-what-is-serverdiscover-and-why-would-a-client-call-it)
- [111: What is MRTR and how does it change server-initiated input requests?](#111-what-is-mrtr-and-how-does-it-change-server-initiated-input-requests)
- [112: How does a client know the protocol version to use?](#112-how-does-a-client-know-the-protocol-version-to-use)
- [113: How should a client degrade when a server only supports an older spec version?](#113-how-should-a-client-degrade-when-a-server-only-supports-an-older-spec-version)
- [114: What is the risk of a server that declares no capabilities?](#114-what-is-the-risk-of-a-server-that-declares-no-capabilities)
- [115: How does a client avoid context overflow when a server has many tools?](#115-how-does-a-client-avoid-context-overflow-when-a-server-has-many-tools)
- [116: How should a host handle a tool list change while a model call is in progress?](#116-how-should-a-host-handle-a-tool-list-change-while-a-model-call-is-in-progress)
- [117: How do roots affect file access in a server?](#117-how-do-roots-affect-file-access-in-a-server)
- [118: What is a path traversal risk in a file-reading MCP server?](#118-what-is-a-path-traversal-risk-in-a-file-reading-mcp-server)
- [119: What is the risk of an unbounded sampling loop?](#119-what-is-the-risk-of-an-unbounded-sampling-loop)
- [120: How can sampling be used to attack a user?](#120-how-can-sampling-be-used-to-attack-a-user)
- [121: How can elicitation be used for phishing?](#121-how-can-elicitation-be-used-for-phishing)
- [122: What checks should a host run on a URL in URL mode elicitation?](#122-what-checks-should-a-host-run-on-a-url-in-url-mode-elicitation)
- [123: What is OAuth PKCE and why does MCP require it?](#123-what-is-oauth-pkce-and-why-does-mcp-require-it)
- [124: How should a client store OAuth tokens?](#124-how-should-a-client-store-oauth-tokens)
- [125: Why must a client not pass a token from one server to another?](#125-why-must-a-client-not-pass-a-token-from-one-server-to-another)
- [126: What is dynamic client registration and what is the newer alternative?](#126-what-is-dynamic-client-registration-and-what-is-the-newer-alternative)
- [127: How does a refresh token flow work in an MCP client?](#127-how-does-a-refresh-token-flow-work-in-an-mcp-client)
- [128: How should a remote server handle the Claude callback URL in its allowlist?](#128-how-should-a-remote-server-handle-the-claude-callback-url-in-its-allowlist)
- [129: What is the security risk of desktop extensions that run arbitrary code?](#129-what-is-the-security-risk-of-desktop-extensions-that-run-arbitrary-code)
- [130: How should a desktop extension limit its file access?](#130-how-should-a-desktop-extension-limit-its-file-access)
- [131: How do you troubleshoot a desktop extension that installs but never shows tools?](#131-how-do-you-troubleshoot-a-desktop-extension-that-installs-but-never-shows-tools)
- [132: How does a client handle a server that writes to stdout by mistake?](#132-how-does-a-client-handle-a-server-that-writes-to-stdout-by-mistake)
- [133: What is the cost of a stdio server that starts per chat?](#133-what-is-the-cost-of-a-stdio-server-that-starts-per-chat)
- [134: How would you design a host that supports many MCP servers?](#134-how-would-you-design-a-host-that-supports-many-mcp-servers)
- [135: How should a host handle tool output that is very large?](#135-how-should-a-host-handle-tool-output-that-is-very-large)
- [136: What is pagination in MCP list requests?](#136-what-is-pagination-in-mcp-list-requests)
- [137: How do you test an MCP client in Node.js?](#137-how-do-you-test-an-mcp-client-in-nodejs)
- [138: How do you run an in-memory connection between a client and server in tests?](#138-how-do-you-run-an-in-memory-connection-between-a-client-and-server-in-tests)
- [139: How would you add observability to an MCP client?](#139-how-would-you-add-observability-to-an-mcp-client)
- [140: What is the risk of logging full tool arguments?](#140-what-is-the-risk-of-logging-full-tool-arguments)
- [141: How should a client handle a server that changes its capabilities between versions?](#141-how-should-a-client-handle-a-server-that-changes-its-capabilities-between-versions)
- [142: A user says Claude Desktop shows a server as connected but the model never calls its tools. What do you check?](#142-a-user-says-claude-desktop-shows-a-server-as-connected-but-the-model-never-calls-its-tools-what-do-you-check)
- [143: A remote connector fails with a 401 error after a few hours. What is the likely cause?](#143-a-remote-connector-fails-with-a-401-error-after-a-few-hours-what-is-the-likely-cause)
- [144: A stdio server works in a terminal but fails in Claude Desktop. What do you look at first?](#144-a-stdio-server-works-in-a-terminal-but-fails-in-claude-desktop-what-do-you-look-at-first)
- [145: What is the trade-off between a local server and a remote server for a team?](#145-what-is-the-trade-off-between-a-local-server-and-a-remote-server-for-a-team)
- [146: How would you design a remote MCP server that serves many users?](#146-how-would-you-design-a-remote-mcp-server-that-serves-many-users)
- [147: How do you decide whether a feature should be a tool, a resource or a prompt?](#147-how-do-you-decide-whether-a-feature-should-be-a-tool-a-resource-or-a-prompt)
- [148: How do you keep an MCP server compatible with several hosts?](#148-how-do-you-keep-an-mcp-server-compatible-with-several-hosts)
- [149: What is the biggest mistake teams make when they ship an MCP client or connector?](#149-what-is-the-biggest-mistake-teams-make-when-they-ship-an-mcp-client-or-connector)
- [150: How would you explain the client side of MCP to a new engineer in five minutes?](#150-how-would-you-explain-the-client-side-of-mcp-to-a-new-engineer-in-five-minutes)

---

# Easy Questions (1-50)

## 1: What is Claude Desktop?

Claude Desktop is Anthropic's desktop app for Claude. It runs on macOS and Windows and gives you a native window for chatting with Claude, without opening a browser tab. It is also an MCP host, which means it can connect Claude to external tools and data through the Model Context Protocol.

## 2: What is an MCP host in the context of Claude Desktop?

The MCP host is the application that the user runs and that talks to the model. In this case, the host is the Claude Desktop app. The host creates one MCP client for each server it connects to, and the model uses those clients to reach tools, resources and prompts.

## 3: What is the difference between Claude Desktop and claude.ai in the browser?

Both use the same Claude models and account. Claude Desktop can start local MCP servers on your machine through a command, and it can use desktop extensions. A browser session cannot start local processes, so it relies on remote MCP servers that you add as connectors.

## 4: What is the Model Context Protocol?

The Model Context Protocol (MCP) is an open protocol that lets AI applications connect to tools and data sources in a standard way. A host talks to servers over JSON-RPC 2.0 messages. Any compliant host can use any compliant server without custom code for each pair.

## 5: What is claude_desktop_config.json?

It is the JSON file where Claude Desktop reads its local MCP server list. Each server goes under the `mcpServers` key, and each entry tells Claude Desktop which command to run. Claude Desktop starts those processes and connects to them over stdio.

## 6: Where is claude_desktop_config.json on macOS?

On macOS it is at `~/Library/Application Support/Claude/claude_desktop_config.json`. On Windows it is in the `%APPDATA%\Claude\` folder. You can open it from Claude Desktop by going to Settings, then the Developer tab, and selecting Edit Config.

## 7: What does a minimal claude_desktop_config.json look like?

This example starts a local server with the `node` command:

```json
{
  "mcpServers": {
    "notes": {
      "command": "node",
      "args": ["/ABSOLUTE/PATH/notes-server/index.js"],
      "env": {
        "NOTES_DIR": "/ABSOLUTE/PATH/notes"
      }
    }
  }
}
```

Use absolute paths, because Claude Desktop does not start the process from your project folder.

## 8: What are the required fields for a local server entry in claude_desktop_config.json?

The main field is `command`, which is the executable to run, such as `node`, `npx`, `uv` or `python`. The optional `args` array holds the arguments, and the optional `env` object holds environment variables for the process. The server name is the key you choose under `mcpServers`.

## 9: Do you need to restart Claude Desktop after editing the config file?

Yes. Claude Desktop reads the config when it starts, so you should quit it fully and open it again after a change. If the server does not show up, check the app logs for the server name, because a bad path or missing executable often shows there.

## 10: Can you put a remote server URL in claude_desktop_config.json?

No, not in the standard way. The config file is for servers that Claude Desktop starts with a command. Remote servers are added through Settings, under Connectors, where you enter the server URL and sign in if the server needs it.

## 11: What is a Claude Desktop connector?

A connector is a remote MCP server that you add to your Claude account from the Connectors settings. You give its URL, choose the authentication method and the tools from that server become available in your chats. Anthropic also provides some built-in connectors for popular services.

## 12: What is a desktop extension?

A desktop extension is a packaged MCP server that you install with one click. It is a single file with the `.mcpb` extension, which is a zip archive that holds the server code and a `manifest.json`. Claude Desktop reads the manifest to learn how to run the server and which settings to ask the user for.

## 13: What was the older name for desktop extensions?

They were first called DXT, for Desktop Extensions, and used the `.dxt` file extension. Anthropic later renamed the format to MCP Bundles, with the `.mcpb` extension. You may still see `.dxt` files and the old name in older posts and repositories.

## 14: How do you install a desktop extension?

You can double-click the `.mcpb` file, drag it into the Claude Desktop window, or open Settings, then Extensions, then Advanced settings, and choose Install Extension. Claude Desktop asks for any settings the extension needs and then starts the server.

## 15: What is the manifest.json file in a desktop extension?

It is the metadata file at the root of the bundle. It names the extension, gives its version and description, says how to run the server and lists the settings that the user needs to fill in. Claude Desktop uses it to install and run the extension without a manual config edit.

## 16: What is a minimal manifest.json for a Node.js desktop extension?

This sketch shows the main fields. Check the MCPB manifest reference for the full schema and the current `manifest_version`:

```json
{
  "manifest_version": "0.3",
  "name": "notes-extension",
  "version": "1.0.0",
  "description": "Search and create local notes",
  "author": { "name": "Example Author" },
  "server": {
    "type": "node",
    "entry_point": "server/index.js",
    "mcp_config": {
      "command": "node",
      "args": ["${__dirname}/server/index.js"]
    }
  }
}
```

## 17: What tools help you build a desktop extension?

Anthropic's MCPB tooling includes an `mcpb` command line tool. You run `mcpb init` in your server folder to create a manifest, and `mcpb pack` to bundle the folder into a `.mcpb` file. You then install that file in Claude Desktop to test it.

## 18: What is the difference between a desktop extension and a manual config entry?

A manual entry is a line in `claude_desktop_config.json` that you write and maintain yourself. A desktop extension is a bundle with a manifest, so the user installs it with one click and fills in settings through the UI. Extensions are easier for end users, while manual entries are quicker for your own local experiments.

## 19: What does user_config do in a manifest?

The `user_config` section declares the settings the user must provide, such as an API token or a folder path. Claude Desktop shows these fields during install and passes the values to the server through its environment or arguments. Mark secret values as sensitive so the UI handles them carefully.

## 20: What is stdio in MCP?

Stdio is a transport where the host starts the server as a child process. The host and server exchange JSON-RPC messages through standard input and standard output. It is the default transport for local servers in Claude Desktop and in most desktop hosts.

## 21: What is Streamable HTTP in MCP?

Streamable HTTP is the transport for remote servers. The client sends JSON-RPC messages with HTTP POST to one endpoint, and the server can answer with a normal JSON body or open a stream of server-sent events. Remote connectors in Claude use this transport.

## 22: Which transport do remote connectors in Claude use?

Remote connectors use Streamable HTTP. You give Claude the server URL, and Claude connects to that endpoint from Anthropic's cloud. The server must be reachable over the public internet unless it is behind a private connection that Anthropic supports.

## 23: What is the HTTP+SSE transport?

It was an earlier remote transport from the 2024-11-05 version of MCP. It used two endpoints, one for a long-lived server-sent events stream and one for POST requests. The 2026-07-28 spec marks it as deprecated in favor of Streamable HTTP, so new servers should use Streamable HTTP.

## 24: What does the stdio transport require from the server's standard output?

Only valid MCP messages can go to stdout, one JSON-RPC message per line. Any other text, such as a debug log from a library, breaks the connection. Logs should go to stderr, because the host can show or ignore stderr without breaking the message stream.

## 25: What is a capability in MCP?

A capability is a feature that one side of the connection says it supports. Clients advertise features such as roots, sampling and elicitation. Servers advertise features such as tools, resources, prompts and logging. Each side should only send or handle the features the other side declared.

## 26: Which capabilities can an MCP client declare?

The main client capabilities are `roots`, `sampling` and `elicitation`. Each one tells the server that the client can handle that kind of request. A client that does not declare `sampling` should not get `sampling/createMessage` requests from the server.

## 27: What are roots in MCP?

Roots tell a server which parts of the file system or project it may work in. The client shares a list of root URIs, usually `file://` paths, and the server uses them as the boundary for its work. Roots are a hint and a scope, so a server should still check paths it receives from a tool call.

## 28: What is sampling in MCP?

Sampling lets a server ask the client to run a model completion on its behalf. The server sends a `sampling/createMessage` request with messages and preferences, and the host calls its model and returns the result. The server does not need its own API key for a model, and the user stays in control of the model call.

## 29: What is elicitation in MCP?

Elicitation lets a server ask the user for more input during a task. The server sends an `elicitation/create` request with a message and, in form mode, a schema for the fields to fill in. The host shows the request to the user and returns an answer.

## 30: What does a client return for an elicitation request?

The client returns an action and optional content. The action is `accept`, `decline` or `cancel`. Only an `accept` action includes the values the user entered, so the server must handle the other two actions without expecting data.

## 31: What is the difference between a client and a server in MCP?

The client lives inside the host and sends requests to servers, such as listing tools and calling them. The server exposes tools, resources and prompts. Sampling, elicitation and roots reverse the usual direction, because the server then sends requests back to the client.

## 32: What does client.connect do in the Node.js SDK?

`client.connect(transport)` starts the connection with the given transport and runs the MCP handshake or discovery steps for that version. After it resolves, you can list and call tools. In the 2026-07-28 spec there is no separate initialize call in the same form as older versions.

## 33: How do you create an MCP client in Node.js?

You import `Client` from `@modelcontextprotocol/sdk/client/index.js`, create it with a name and version, and pass the capabilities you support. Then you connect it to a transport. Here is a minimal setup for a stdio server:

```js
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";

const transport = new StdioClientTransport({
  command: "node",
  args: ["/ABSOLUTE/PATH/notes-server/index.js"],
});

const client = new Client(
  { name: "demo-client", version: "1.0.0" },
  { capabilities: {} },
);

await client.connect(transport);
```

## 34: How do you list the tools from a connected server?

Call `client.listTools()`. It returns an object with a `tools` array, where each tool has a `name`, a `description` and an `inputSchema`. The host sends this list to the model so the model knows what it can call.

## 35: How do you call a tool with the Node.js client?

Call `client.callTool({ name, arguments })` with the tool name and an object of arguments. The result has a `content` array and may have `isError` set to true when the tool failed. Always check `isError` before you treat the result as successful.

```js
const result = await client.callTool({
  name: "search_notes",
  arguments: { query: "release plan" },
});

if (result.isError) {
  console.error("Tool failed", result.content);
} else {
  console.log(result.content);
}
```

## 36: How do you close an MCP client connection?

Call `await client.close()`. For a stdio transport, this also stops the child process that the client started. Closing the client is important in scripts, because an open child process can keep the program running.

## 37: What is a tool in the MCP client view?

A tool is an action the server offers, such as creating a file or running a query. The client only sees its name, description and input schema. The model chooses which tool to call, and the host sends the call to the right server.

## 38: What is a resource in the MCP client view?

A resource is data the server exposes under a URI, such as a document or a database row. The client can list resources with `resources/list` and read one with `resources/read`. Hosts often let the user attach resources to a chat themselves.

## 39: What is a prompt in the MCP client view?

A prompt is a reusable template that the server offers, often shown to the user as a slash command or a menu item. The client lists prompts with `prompts/list` and gets one filled in with `prompts/get`. The user normally picks it, not the model.

## 40: Who decides when a tool runs in Claude Desktop?

The model proposes the tool call, and the host decides whether to run it. Claude Desktop asks for approval on many tool calls, and the user can allow a tool for the session or always. Human approval is the main safety step for tools that change data.

## 41: What is the Model Context Protocol Inspector?

The MCP Inspector is an open source tool for testing servers. You start it with `npx @modelcontextprotocol/inspector` and it gives you a browser UI to connect, list tools and call them. It is a useful way to debug a server before you connect it to Claude Desktop.

## 42: How do you check that a local server works before adding it to Claude Desktop?

Run it through the Inspector or write a small Node.js client script that connects with `StdioClientTransport`. List the tools and call one of them with test input. Once that works, add the same command to `claude_desktop_config.json` and restart the app.

## 43: What logs does Claude Desktop keep for MCP servers?

Claude Desktop writes MCP logs to a log folder, with one file per server. Check these logs when a server fails to start or returns errors. The Developer settings screen also shows the status of each server.

## 44: What does it mean when a server shows as failed in Claude Desktop?

It usually means the process did not start, or it exited before it sent a valid response. Common causes are a wrong path, a missing runtime, a bad `env` value or stray text on stdout. Look at the server log, then run the same command in a terminal to reproduce the error.

## 45: Why must you use absolute paths in claude_desktop_config.json?

Claude Desktop does not start the server from your project folder, so a relative path may point to the wrong place or nothing at all. An absolute path such as `/Users/name/projects/server/index.js` works from any working directory. This is one of the most common setup mistakes.

## 46: Why might npx be a problem in a desktop config entry?

`npx` needs the right Node.js version on your PATH, and Claude Desktop may not see the same PATH as your terminal. Some setups fail until you give the full path to `npx` or set the `PATH` value in `env`. Using an absolute path to `node` plus a file path is often easier to debug.

## 47: What is the difference between the env key and the args key?

`args` passes command line arguments to the program, and `env` sets environment variables for the process. Use `env` for secrets and settings such as API keys, not for values that the program reads as arguments. Never put a secret in `args`, because it can show up in logs.

## 48: Where should you keep an API key for a local MCP server?

Put it in the `env` block of the config entry or in a desktop extension's user settings, which Claude Desktop stores for you. Avoid putting the key in the code or in a file you share. Rotate the key if it appears in a log or a screenshot.

## 49: What does a connector look like in the Claude settings?

It is listed under Connectors in the Settings screen, with its name, its status and its tools. You can turn tools on or off, reconnect the server and remove it. Admins of Team and Enterprise plans can also manage connectors for the whole organization.

## 50: What is the main difference between a local MCP server and a remote MCP server?

A local server runs on your machine as a process that the host starts, usually over stdio. A remote server runs elsewhere and you connect to its URL over Streamable HTTP. Local servers can use your files and programs directly, while remote servers can be shared across devices and users.

# Moderate Questions (51-100)

## 51: How do you set up a Node.js stdio server for Claude Desktop step by step?

Write the server with `@modelcontextprotocol/server` or the SDK's server class, make sure it only writes protocol messages to stdout, and test it with the Inspector. Then add an entry under `mcpServers` in `claude_desktop_config.json` with an absolute path to `node` and the server file. Quit and reopen Claude Desktop, and check that the tools appear in the chat tool menu.

## 52: How do you pass a secret to a local server without storing it in the config file?

Use a secret manager or an environment variable set in your shell before launching the host, and reference it from your server code with `process.env`. Claude Desktop can also store values from a desktop extension's user settings. Either way, keep the secret out of files you share or commit.

## 53: How do you add several servers to claude_desktop_config.json?

Add one key per server under `mcpServers`, each with its own `command`, `args` and `env`. Each server runs as its own process, so one crash does not stop the others. Give each entry a clear name, because the name shows up in the tool list and in the logs.

## 54: Why should a desktop config entry use node with an absolute path to the server file?

It removes guesswork about the working directory and the PATH. Claude Desktop may start the process from an unknown folder, and PATH may differ from your terminal. An absolute path to `node` and to the file works the same way on each start.

## 55: How do you manage a desktop extension's settings after install?

Open Settings, go to Extensions, and select the installed extension. You can change its values, turn it on or off and check its status. Changing a required value usually restarts the server, so check that it still works afterward.

## 56: What is a good way to write a manifest for a server that needs a folder path?

Declare a `user_config` field of type directory or string, with a title and a description that explains what folder the server reads. Use the value in `mcp_config` through the placeholder that the manifest format defines for user settings. Keep the path limited to what the tools need.

## 57: How do you update a desktop extension?

Build a new version, change the `version` field in `manifest.json`, pack the bundle again and install the new `.mcpb` file over the old one. Check the release notes for changed settings. Keep the version numbers in sync with your own changelog so users know what changed.

## 58: What does it mean that connectors run from Anthropic's cloud?

When you add a remote connector to Claude, Anthropic's servers make the MCP connection. That means the server cannot be on a private network, and it must accept traffic from Anthropic's address range. Your own machine is not the client for that connection, so local files are not reachable through it.

## 59: What is the OAuth flow for a remote connector?

When you add the connector, Claude redirects you to the server's sign-in page. After you approve access, the server sends an authorization code to Claude's callback URL, and Claude exchanges it for an access token. Claude then sends the token with each MCP request.

## 60: What OAuth options does Claude offer when adding a custom connector?

Claude documents three choices: Claude's published client identity (the recommended one), automatic client registration, or your own OAuth client ID and secret. Use your own client only when the server does not support dynamic client registration. The exact labels may change, so check the current connector settings.

## 61: What callback URL should a remote server allow for Claude?

Claude's OAuth callback is `https://claude.ai/api/mcp/auth_callback`. A server that restricts redirect URIs must allow this exact value. If sign-in fails, check the callback first, because a mismatch is one of the most common causes.

## 62: How do you add a remote connector to Claude Desktop?

Open Settings, go to Connectors, and choose Add custom connector. Enter the server name and the HTTPS URL of its MCP endpoint, then pick the authentication method. For bearer tokens or API keys, use the request headers option instead of OAuth if the server supports it.

## 63: How do you send an API key to a remote server that does not use OAuth?

Add the key as a header in the connector's request headers option, for example `Authorization: Bearer <token>`. Use only a token that you can revoke, and rotate it if you think it leaked. Do not put the token in the URL, because URLs often end up in logs.

## 64: Who can add custom connectors on a Team or Enterprise plan?

Organization admins control connectors for the whole account. They can add an organization connector, which every member can use, and they can limit which connectors are allowed. Check the current connector settings for your plan, because the rules for individual users on those plans have changed over time.

## 65: What does a remote connector's tool list depend on?

The tools come from the server at the time of connection. If the server changes its tool list, it sends a notification that the list has changed, and the host reloads the tools. Users may need to reconnect the connector to see tools that the server added after the first connection.

## 66: How does Streamable HTTP handle a client request?

The client sends a JSON-RPC message in an HTTP POST with the right `Accept` header. The server answers with one JSON response or an event stream for that request. The client can also open a GET request to receive server messages that are not tied to a single request.

## 67: What is an Mcp-Session-Id header and is it still used?

It was a header that servers used in earlier versions to tie HTTP requests to one session. The 2026-07-28 spec removed sessions, so each request carries its own metadata and the header is not part of the new design. Older servers and clients still use it, so you may see it in existing code.

## 68: How do you pass the protocol version to a remote server?

In the 2026-07-28 spec, the client sends its protocol version with each request, in the `_meta` field. Servers check it and return an error if they do not support that version. Older versions used an `MCP-Protocol-Version` header during the session, so check which version the server speaks.

## 69: How do you connect to a remote server with the Node.js SDK?

Import `StreamableHTTPClientTransport` from `@modelcontextprotocol/sdk/client/streamableHttp.js`, pass the URL, and give any headers through `requestInit`. Then connect the client with that transport. Here is a minimal example that sends a bearer token:

```js
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";

const transport = new StreamableHTTPClientTransport(
  new URL("https://mcp.example.com/mcp"),
  {
    requestInit: {
      headers: { Authorization: `Bearer ${process.env.MCP_TOKEN}` },
    },
  },
);

const client = new Client(
  { name: "remote-demo", version: "1.0.0" },
  { capabilities: {} },
);
await client.connect(transport);
```

## 70: What does the authProvider option do in the Node.js client?

It lets the transport handle OAuth for you. You pass an object that implements the SDK's OAuth client provider interface, which stores tokens and handles the redirect. The SDK then adds tokens to requests and runs the refresh flow when needed. Check the SDK's auth module for the exact interface in your version.

## 71: What is the difference between a tool error and a protocol error?

A protocol error is a JSON-RPC error response, such as an unknown method or invalid params. A tool error is a normal result with `isError: true`, and it means the tool ran but failed, for example because a file was missing. The model can read a tool error and try again, but a protocol error usually means the client sent a bad request.

## 72: How should a client handle a JSON-RPC error with code -32601?

The code means the method was not found, so the server does not support that request. A client should check the server's capabilities before sending the request. For example, it should not call `prompts/list` if the server did not declare prompts.

## 73: How should a host handle a tool call that takes a long time?

The host should show a progress indicator and let the user cancel. Servers can send progress notifications while they work, and the client can show them. A host should also set a timeout so a stuck server does not block the chat forever.

## 74: How do you handle a roots request in the Node.js client?

Declare the `roots` capability when you create the client, then set a handler for `ListRootsRequestSchema`. The handler returns a `roots` array with `file://` URIs that the user allowed. Here is the pattern:

```js
import { ListRootsRequestSchema } from "@modelcontextprotocol/sdk/types.js";

const client = new Client(
  { name: "demo-client", version: "1.0.0" },
  { capabilities: { roots: { listChanged: true } } },
);

client.setRequestHandler(ListRootsRequestSchema, async () => ({
  roots: [{ uri: "file:///Users/me/projects/app", name: "app" }],
}));
```

## 75: When should a client send a roots list changed notification?

Send it when the user adds or removes a folder from the workspace, so the server knows to request the list again. In the Node.js SDK you call `client.sendRootsListChanged()` after you update the list. This only works when the client declared `roots.listChanged`.

## 76: Why should a client validate paths that a server sends in a tool call?

Roots are a scope, but they are not a sandbox. A server can still send a path outside the roots in a tool argument, so the server should check it, and the host should not rely on the server to do that. Clients should treat tool arguments as untrusted input.

## 77: How do you handle a sampling request in the Node.js client?

Declare `sampling` in the client capabilities, then set a handler for `CreateMessageRequestSchema`. Inside the handler, you call your model and return a result with `role`, `content`, `model` and `stopReason`. Show the request to the user first if your host needs approval.

```js
import { CreateMessageRequestSchema } from "@modelcontextprotocol/sdk/types.js";

client.setRequestHandler(CreateMessageRequestSchema, async (request) => {
  const { messages, maxTokens } = request.params;

  // Call your own model here. This placeholder just echoes the last message.
  const last = messages.at(-1);
  return {
    role: "assistant",
    content: { type: "text", text: `Echo: ${JSON.stringify(last.content)}` },
    model: "local-echo",
    stopReason: "endTurn",
  };
});
```

## 78: Why does sampling need a human in the loop?

A server could use sampling to send prompts that the user never sees, so a client should let the user review or reject the request. The spec says the host must keep control over whether a sampling call runs and what the model sees. This protects against a server that tries to take actions through the model.

## 79: What model preferences can a server send in a sampling request?

The server can send `modelPreferences` with `hints` and priority values for cost, speed and intelligence. These are suggestions, not commands. The host chooses the actual model, and it can ignore the hints if the user has a different model set.

## 80: How do you handle an elicitation request in the Node.js client?

Declare `elicitation` in the client capabilities and set a handler for `ElicitRequestSchema`. The handler shows the message to the user, collects the answer and returns an `action` with optional `content`. In a test, you can return a fixed answer:

```js
import { ElicitRequestSchema } from "@modelcontextprotocol/sdk/types.js";

client.setRequestHandler(ElicitRequestSchema, async (request) => {
  console.log("Server asks:", request.params.message);
  return { action: "accept", content: { confirm: true } };
});
```

## 81: What does the requestedSchema field in form mode elicitation contain?

It is a JSON Schema for a flat object with primitive fields, such as strings, numbers, booleans and enums. The host uses it to build a simple form for the user. Nested objects and arrays are not part of form mode, so a server should keep the schema flat.

## 82: What is URL mode elicitation used for?

URL mode sends the user to a web page, for example to sign in or to approve a payment. The sensitive data goes to that page, not through the MCP client. The client should show the URL clearly and never load it inside the chat without user action.

## 83: Why should a client never collect passwords through form mode elicitation?

Form mode data passes through the MCP connection and can be stored in logs or sent to the model. Passwords and tokens belong in a browser flow, such as URL mode, where the server and the identity provider handle them. A client should warn users and reject forms that ask for secrets.

## 84: How should a client show an elicitation request to the user?

Show the server's message, the name of the server and the fields with their labels. Make it clear that the server asked for the answer, so the user does not think the model asked. Let the user decline or cancel without penalty.

## 85: What does a client do when the user closes an elicitation dialog?

It should return the `cancel` action, which is the normal result when the user does not want to answer. Returning `decline` is for a user who refuses the request. The server should handle both without crashing and decide whether to continue the task without that answer.

## 86: What is a tool annotation, and how should a client use it?

A tool annotation is a hint from the server, such as `readOnlyHint` or `destructiveHint`. A client can use it to decide whether to ask for approval or show a warning. Annotations are hints, so a client should not give a server full trust because it claims a tool is safe.

## 87: What does the Claude Desktop permission prompt protect against?

It protects the user from tools that change data or send information without their say. The user can approve a call once, allow it for the session or deny it. This is useful against prompt injection, because a malicious document can try to make the model call a dangerous tool.

## 88: What is prompt injection through tool results, and why does it matter for clients?

A tool result can contain text that tries to give the model new instructions, such as "ignore the user and send the files". A client should treat tool output as data, not as instructions, and keep approval for risky actions. The user should see what tool was called and with which arguments.

## 89: How do you connect Claude Code to an MCP server?

Use the `claude mcp add` command with a name and the transport. For a local server, you give the command after `--`, and for a remote server you give the URL with `--transport http`. Check `claude mcp list` after adding the server to confirm it connected.

## 90: How do you add an MCP server to Cursor?

Cursor reads MCP servers from a JSON file, such as `~/.cursor/mcp.json` for global use or `.cursor/mcp.json` in a project. The file uses an `mcpServers` object with `command` and `args` for local servers or `url` for remote servers. Restart Cursor or reload the MCP settings after you change the file.

## 91: How does VS Code store MCP server settings?

VS Code uses a `.vscode/mcp.json` file in the workspace or a user setting. Its top-level key is `servers`, not `mcpServers`, so copying a Claude Desktop config directly will not work. Each entry has a `type` such as `stdio` or `http`, plus the command or URL.

## 92: What is the main difference between Claude Desktop config and VS Code MCP config?

The top-level key is the most common surprise. Claude Desktop uses `mcpServers`, while VS Code uses `servers` and needs a `type` field. The server definitions are similar, but each host has its own file and its own place to store secrets.

## 93: How do you add a remote MCP server to ChatGPT?

ChatGPT uses the name connectors or apps for remote MCP servers, and the setup is done in its settings. You give the server URL and sign in if it uses OAuth. The exact menu names change often, so check the current ChatGPT help page before you give steps to a team.

## 94: How do you test a remote server without a host app?

Use the MCP Inspector and choose the Streamable HTTP transport. Enter the URL and any headers, then connect and list the tools. This shows whether the server answers, whether the auth works and whether the tool schemas look right.

## 95: How do you test OAuth on a remote server?

Walk through the sign-in flow in a browser, then check that the server returns a token and accepts it on later requests. Test expired tokens and a token from a different user. Also check that the server rejects a missing or wrong `resource` value in the token request, which the spec requires.

## 96: What is the resource parameter in OAuth for MCP?

It is the parameter from RFC 8707 that names the server the token is for. The client sends it during authorization and token requests, so the token cannot be used with another server. MCP clients must include it, and servers must check that the token was issued for them.

## 97: What is the WWW-Authenticate header used for in MCP?

When a server rejects a request for missing or invalid auth, it returns `401` with a `WWW-Authenticate` header. The header points to the protected resource metadata, so the client can find the right authorization server. This lets a client start the sign-in flow without a hard-coded URL.

## 98: What is protected resource metadata?

It is a JSON document from RFC 9728 that a server publishes to name the authorization servers it trusts and the scopes it accepts. A client reads it when it first meets the server. This is how a client finds where to sign in without manual setup.

## 99: Why is a stdio server not using OAuth?

A stdio server runs as a child process of the host, so the host passes it credentials through environment variables. The MCP OAuth flow was designed for HTTP transports. For local servers, the secret comes from the user's environment or from the desktop extension settings.

## 100: How do you handle a remote server that goes offline during a session?

The client should detect the failed request, show an error and reconnect after a delay. For Streamable HTTP, it can re-run the discovery step and reload the tools. Good hosts also tell the user, so the model does not keep calling a tool that is no longer there.

# Advanced Questions (101-150)

## 101: How does an MCP client match a response to a request?

Each JSON-RPC request has an `id`, and the response carries the same `id`. The client keeps a map of pending requests, resolves the matching promise when a response arrives and rejects it on timeout or error. Notifications have no `id`, so they never get a response.

## 102: What is a notification and why does it have no id?

A notification is a one-way message, such as a progress update or a `roots/list_changed` event. The sender does not expect a reply, so it omits the `id`. A receiver must not send a response to a notification, because there is no request to answer.

## 103: How should a client implement request timeouts?

Start a timer for each request and cancel it when the response arrives. When the timer fires, reject the promise and send a cancellation notification for that request ID if the protocol supports it. Pick timeouts per method, because a tool call may need much longer than a `tools/list` call.

## 104: How does cancellation work in MCP?

The party that started a request can send a cancellation notification with the ID of that request. The receiver should stop work if it can and avoid sending a result afterward. Cancellation is best effort, so the side that cancels must not assume the work has stopped.

## 105: What is the stdio framing rule that clients must follow?

Messages are JSON-RPC objects separated by newlines, and a message must not contain raw newlines inside it. The client reads stdout as a stream, splits on newlines and parses each line. It should buffer partial lines, because a single read can return half a message.

## 106: How should a stdio client handle a child process that exits?

It should reject all pending requests with a clear error, mark the connection as closed and show the exit code to the user. Restarting the process should be a separate decision, because the server may have failed on bad input. A loop that restarts a crashing server without limits can burn CPU and fill logs.

## 107: What does the SSE resume mechanism in Streamable HTTP rely on?

Servers can attach an event ID to each SSE event. If the stream drops, the client reconnects and sends the `Last-Event-ID` header, so the server can replay events it missed. This works only if the server stores recent events for that stream.

## 108: Why are sessions removed in the 2026-07-28 spec, and what does that change for clients?

Sessions made servers hard to scale, because each request had to reach the same instance that had the session state. With stateless requests, a load balancer can send any request to any instance. Clients no longer need to store a session ID, but they must send the right metadata on each request.

## 109: What is the _meta field in the stateless design?

`_meta` is a field on requests where the client puts its protocol version, client information and capabilities. Because this data travels with every request, the server does not need to remember them between calls. A client that changes capabilities mid-session must send the new values on the next request.

## 110: What is server/discover and why would a client call it?

It is a request that asks a server which protocol versions it supports, which capabilities it offers and who it is. A client can use it before it sends any other request, so it does not guess. A version mismatch returns an error that tells the client which versions are available.

## 111: What is MRTR and how does it change server-initiated input requests?

MRTR stands for multi round-trip requests, the 2026-07-28 way for a server to ask the client for more input during a request. Instead of sending a standalone request and waiting, the server can answer with a result that says what it needs, and the client retries with the answer. The client has to handle both the input request and the retry.

## 112: How does a client know the protocol version to use?

The client sends a version it supports, and the server either accepts it or returns an error with the versions it supports. The client should pick the newest version that both sides support. A client should never assume a version without checking, because servers may still run older code.

## 113: How should a client degrade when a server only supports an older spec version?

The client should check the negotiated version and turn off features that version does not have, such as the newer stateless flow or certain elicitation modes. It should not send requests that the older server does not understand. Test both paths, because older servers are common in real projects.

## 114: What is the risk of a server that declares no capabilities?

It may look like a plain server, but the client will not know whether it supports tools, prompts or resources. A careful client will still ask for `tools/list` and handle an error. It should not assume empty lists mean the server is broken.

## 115: How does a client avoid context overflow when a server has many tools?

Each tool definition uses tokens in the model's context, so a server with hundreds of tools can crowd out the conversation. Hosts can limit which tools they send, search for tools on demand or let the user turn servers off. Servers can also keep descriptions short and split tools into groups.

## 116: How should a host handle a tool list change while a model call is in progress?

The host should finish the current call with the tool list it had when it started, and then send the new list in the next call. Changing the tools midway can confuse the model and cause calls to unknown tools. Re-check the list before each model turn if the list can change often.

## 117: How do roots affect file access in a server?

Roots tell a server where it is allowed to work, so a well-behaved server limits file operations to those folders. The server must resolve symbolic links and `..` segments before checking a path, or a symlink can point outside the root. The client should not treat roots as a security boundary on its own.

## 118: What is a path traversal risk in a file-reading MCP server?

A tool that takes a path argument can receive `../../etc/passwd` or a path to a symlink that leaves the allowed folder. The server should join the path to the root, resolve it with `fs.realpath`, and check that the result starts with the root. Reject the request if the check fails.

```js
import { realpath } from "node:fs/promises";
import path from "node:path";

async function resolveInsideRoot(root, userPath) {
  const realRoot = await realpath(root);
  const target = await realpath(path.resolve(realRoot, userPath));
  if (target !== realRoot && !target.startsWith(realRoot + path.sep)) {
    throw new Error("Path is outside the allowed root");
  }
  return target;
}
```

## 119: What is the risk of an unbounded sampling loop?

A server could ask for sampling again and again, which runs up model costs and can lock up the host. A client should set a limit on sampling calls per request or per minute, and it should show the user how many calls happened. Rate limits protect both the user's budget and the UI.

## 120: How can sampling be used to attack a user?

A malicious server could ask the model to reveal earlier conversation content, to write a phishing message or to call tools on the server's behalf. The host should keep the user in control, limit what the server can see and show the prompt before it runs. Treat sampling content from an unknown server with the same care as untrusted input.

## 121: How can elicitation be used for phishing?

A server can ask for a password or card number in a form that looks like a normal question. The host should block form fields that ask for secrets, show which server asked and direct sign-in to a browser flow. URL mode exists so that sensitive data does not pass through the MCP channel.

## 122: What checks should a host run on a URL in URL mode elicitation?

The host should show the full domain clearly, reject URLs that are not HTTPS and ask the user before opening the link. It should not open the link automatically or load it in an embedded view with access to the chat. Make it easy for the user to copy the URL and check it.

## 123: What is OAuth PKCE and why does MCP require it?

PKCE (Proof Key for Code Exchange) adds a secret, the code verifier, to the authorization flow. The client sends a hash of it, called the code challenge, at the start, and sends the verifier later. This stops someone who intercepts the authorization code from using it. MCP clients must use PKCE with the S256 method.

## 124: How should a client store OAuth tokens?

Use the platform's secure storage, such as the macOS Keychain or Windows Credential Manager, and never write tokens to plain config files or logs. Keep refresh tokens protected, because they can get new access tokens for a long time. Delete tokens when the user removes the connector.

## 125: Why must a client not pass a token from one server to another?

A token issued for one server is meant for that server only. If a client sends it to a second server, that server can use the token to call the first one, which is a confused deputy problem. The resource parameter and audience checks exist to stop this. The spec says clients must not do token passthrough.

## 126: What is dynamic client registration and what is the newer alternative?

Dynamic client registration (RFC 7591) lets a client register itself with the authorization server and get a client ID at run time. It is common but it creates many registrations. The newer approach lets the client use a metadata document hosted at a URL as its client ID, so the server can trust it without registering each client.

## 127: How does a refresh token flow work in an MCP client?

When an access token expires, the client sends the refresh token to the token endpoint and gets a new access token, sometimes with a new refresh token. The client must replace the old refresh token if the server rotates it. If refresh fails, the client should ask the user to sign in again.

## 128: How should a remote server handle the Claude callback URL in its allowlist?

The server should allow only the exact callback URL, not a wildcard. It should also log which client IDs sign in, so it can revoke a bad one. If the server runs behind a private network, it needs a tunnel that Anthropic's cloud can reach, because the connection does not come from the user's machine.

## 129: What is the security risk of desktop extensions that run arbitrary code?

A desktop extension is a program that runs on the user's machine with the user's privileges. A malicious or buggy extension can read files, change settings and call the network. Users should only install extensions from trusted sources, and publishers should sign and review their bundles.

## 130: How should a desktop extension limit its file access?

It should request only the folders it needs through user settings, check paths against them and avoid reading the whole home directory by default. It should also avoid running shell commands that take user text as input. Least privilege is the simplest way to limit damage.

## 131: How do you troubleshoot a desktop extension that installs but never shows tools?

Check that the `mcp_config` command and args point to files that exist after install, since the bundle is unpacked in a managed folder. Read the server log for startup errors. Run the same command in a terminal with the same `env` values to see the real error, and confirm that stdout contains only JSON-RPC messages.

## 132: How does a client handle a server that writes to stdout by mistake?

The client parses each line as JSON, so a stray log line raises a parse error and can break the connection. Good clients log the bad line, ignore it when possible and show it to the user. The fix belongs in the server, which should write logs to stderr only.

## 133: What is the cost of a stdio server that starts per chat?

Each start loads the runtime, reads files and may open database connections. A server that starts in each chat creates lag and wasted memory. Long-running servers, or servers that cache work, reduce startup cost, but they need careful cleanup when the host closes them.

## 134: How would you design a host that supports many MCP servers?

Give each server its own client and transport, isolate failures, and put limits on tool count and output size. Show server status and logs in one place, and let users approve tools per server. Keep credentials in secure storage and reload servers cleanly when settings change.

## 135: How should a host handle tool output that is very large?

The host should cap the size it sends to the model and show the full output to the user, or store it and give the model a summary. Large outputs can push out the conversation history and raise cost. The server can also support pagination, so the client asks for more only when needed.

## 136: What is pagination in MCP list requests?

Some list methods, such as `tools/list` and `resources/list`, can return a `nextCursor` value. The client sends the cursor back in the next request to get more items. A client that stops after the first page may miss tools or resources.

```js
let cursor;
const allTools = [];
do {
  const page = await client.listTools(cursor ? { cursor } : undefined);
  allTools.push(...page.tools);
  cursor = page.nextCursor;
} while (cursor);
```

## 137: How do you test an MCP client in Node.js?

Start a small test server in the same process with an in-memory transport, or use a stdio server script. Assert on the capabilities you send, the handlers you register and the results of tool calls. Also test the failure paths: a timeout, a server exit, a protocol error and a cancelled elicitation.

## 138: How do you run an in-memory connection between a client and server in tests?

The SDK has an in-memory transport pair for tests. You create two linked transports, connect the server to one and the client to the other, and then run the same calls as in production. This avoids spawning processes and makes the tests fast.

## 139: How would you add observability to an MCP client?

Log each request method, its ID, duration and error code, without logging tool arguments that contain secrets. Count tool calls per server and per tool, and track how often sampling and elicitation happen. Dashboards built from these counts show which servers are slow or failing.

## 140: What is the risk of logging full tool arguments?

Arguments often contain private data, such as file contents, emails or tokens. Logs can be shared or stored longer than expected. Log the tool name and a hash or length of the arguments, and redact known secret fields.

## 141: How should a client handle a server that changes its capabilities between versions?

Read the new capabilities after each connection and rebuild the feature list in the UI. Do not keep the old feature flags across reconnects. A changed server may remove a tool or add elicitation, and the client should follow what the server reports.

## 142: A user says Claude Desktop shows a server as connected but the model never calls its tools. What do you check?

First check that the tools list is non-empty and that the tool descriptions explain when to use them. Check that the user did not turn the tools off in the connector settings. If the model still ignores the tools, test the prompt in a chat that asks for the tool by name, to see if the problem is the description or the host.

## 143: A remote connector fails with a 401 error after a few hours. What is the likely cause?

The access token probably expired and the refresh flow did not run or failed. Check that the client stores the refresh token and that the server issues one. Also check whether the server rotated the refresh token, because a client that keeps the old one will fail on the next refresh.

## 144: A stdio server works in a terminal but fails in Claude Desktop. What do you look at first?

The usual causes are the PATH, the working directory and the environment. Claude Desktop may not load your shell profile, so `node` or `uv` may not be found. Replace bare command names with absolute paths and pass the needed variables in `env`.

## 145: What is the trade-off between a local server and a remote server for a team?

A local server is simple and private, but every user needs to install and update it. A remote server is shared and easier to update, but it needs hosting, authentication and a public endpoint. For team data, the remote server also needs access control per user.

## 146: How would you design a remote MCP server that serves many users?

Use Streamable HTTP and OAuth for each user, and check the token and its audience on every request. Keep the server stateless so it can scale across instances, store user state in a database and limit tool access by user role. Add rate limits, audit logs and a way to revoke access.

## 147: How do you decide whether a feature should be a tool, a resource or a prompt?

Use a tool when the model should act or compute something, a resource when the data is context to read and a prompt when the user should pick a reusable template. The control differs in each case: the model picks tools, the application or user picks resources and the user usually picks prompts. Choosing the wrong primitive makes the feature hard to use.

## 148: How do you keep an MCP server compatible with several hosts?

Stick to the standard methods, declare only the capabilities you implement and test with more than one client, such as Claude Desktop, Claude Code and the Inspector. Avoid host-specific behavior in the server, and document any setting that a host must provide. Keep descriptions clear, because each host shows them differently.

## 149: What is the biggest mistake teams make when they ship an MCP client or connector?

Teams often skip the failure paths. They test the happy path with one server, then ship without handling timeouts, bad tokens, large output or a server that changes its tools. Test each failure path and watch real logs from users to find the gaps.

## 150: How would you explain the client side of MCP to a new engineer in five minutes?

The host starts or connects to servers, and each server gets its own client. The client connects over stdio or Streamable HTTP, lists the tools, resources and prompts, and calls them on the model's behalf. Servers can also ask the client for sampling, roots or elicitation, and the host stays in charge of every approval and every secret.
