# TanStack Syntax Highlighting Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 questions: 40 easy, 40 moderate and 40 advanced. It covers TanStack Highlight, which is published on npm as `@tanstack/highlight`. The answers target the 1.x line, with 1.2.12 as the latest release on npm as of December 2026. Code examples use TypeScript and the core entry, with the React helper where a component is needed.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Highlight?](#1-what-is-tanstack-highlight)
- [2: How do you install it?](#2-how-do-you-install-it)
- [3: What runtime does the package need?](#3-what-runtime-does-the-package-need)
- [4: Is TanStack Highlight tied to React?](#4-is-tanstack-highlight-tied-to-react)
- [5: What problem does it solve?](#5-what-problem-does-it-solve)
- [6: What does synchronous mean in this library?](#6-what-does-synchronous-mean-in-this-library)
- [7: What does class-based output mean?](#7-what-does-class-based-output-mean)
- [8: How do you create a highlighter?](#8-how-do-you-create-a-highlighter)
- [9: Why do you import languages one at a time?](#9-why-do-you-import-languages-one-at-a-time)
- [10: What is the difference between the root entry and the core entry?](#10-what-is-the-difference-between-the-root-entry-and-the-core-entry)
- [11: What does highlight() return?](#11-what-does-highlight-return)
- [12: How would you highlight a TSX component?](#12-how-would-you-highlight-a-tsx-component)
- [13: What is the default fallback language?](#13-what-is-the-default-fallback-language)
- [14: Does the library detect the language for you?](#14-does-the-library-detect-the-language-for-you)
- [15: What is a language alias?](#15-what-is-a-language-alias)
- [16: What does listLanguages return?](#16-what-does-listlanguages-return)
- [17: What HTML does a highlighted block produce?](#17-what-html-does-a-highlighted-block-produce)
- [18: Which token classes does the output use?](#18-which-token-classes-does-the-output-use)
- [19: How do you add colors to the output?](#19-how-do-you-add-colors-to-the-output)
- [20: Which themes ship with the package?](#20-which-themes-ship-with-the-package)
- [21: How does light and dark mode work?](#21-how-does-light-and-dark-mode-work)
- [22: Does the highlighter escape the source code?](#22-does-the-highlighter-escape-the-source-code)
- [23: What is escapeHtml for?](#23-what-is-escapehtml-for)
- [24: When would you use the plaintext language on purpose?](#24-when-would-you-use-the-plaintext-language-on-purpose)
- [25: What is the difference between highlight, highlightToHtml and tokenize?](#25-what-is-the-difference-between-highlight-highlighttohtml-and-tokenize)
- [26: What does the lineNumbers option do?](#26-what-does-the-linenumbers-option-do)
- [27: What is a decoration?](#27-what-is-a-decoration)
- [28: How do line decorations count lines?](#28-how-do-line-decorations-count-lines)
- [29: How do you highlight one word in a code sample?](#29-how-do-you-highlight-one-word-in-a-code-sample)
- [30: What happens to data on a decoration?](#30-what-happens-to-data-on-a-decoration)
- [31: How do you mark lines in a Markdown code fence?](#31-how-do-you-mark-lines-in-a-markdown-code-fence)
- [32: Which fence annotation names are supported?](#32-which-fence-annotation-names-are-supported)
- [33: What does the React helper return?](#33-what-does-the-react-helper-return)
- [34: Why is the output the same on the server and in the browser?](#34-why-is-the-output-the-same-on-the-server-and-in-the-browser)
- [35: Where should you create the highlighter?](#35-where-should-you-create-the-highlighter)
- [36: Which entry points does the package expose?](#36-which-entry-points-does-the-package-expose)
- [37: Which languages are included?](#37-which-languages-are-included)
- [38: Where can you find the docs and the source?](#38-where-can-you-find-the-docs-and-the-source)
- [39: How does it fit with other TanStack libraries?](#39-how-does-it-fit-with-other-tanstack-libraries)
- [40: What are the basic steps to set up a docs page?](#40-what-are-the-basic-steps-to-set-up-a-docs-page)

### Moderate Questions (41-80)

- [41: How do you register several languages for one docs site?](#41-how-do-you-register-several-languages-for-one-docs-site)
- [42: How do you choose a fallback language other than plaintext?](#42-how-do-you-choose-a-fallback-language-other-than-plaintext)
- [43: Why does importing the root entry make the bundle bigger?](#43-why-does-importing-the-root-entry-make-the-bundle-bigger)
- [44: How do you keep server and browser output identical?](#44-how-do-you-keep-server-and-browser-output-identical)
- [45: What should you check when you upgrade the package?](#45-what-should-you-check-when-you-upgrade-the-package)
- [46: How do you set up dark mode with a toggle?](#46-how-do-you-set-up-dark-mode-with-a-toggle)
- [47: When should you generate theme CSS?](#47-when-should-you-generate-theme-css)
- [48: How do you use only the color variables and write your own selectors?](#48-how-do-you-use-only-the-color-variables-and-write-your-own-selectors)
- [49: How do you offer several named themes?](#49-how-do-you-offer-several-named-themes)
- [50: Can you mix the light and dark options with the themes option?](#50-can-you-mix-the-light-and-dark-options-with-the-themes-option)
- [51: How do you write your own theme?](#51-how-do-you-write-your-own-theme)
- [52: Why does a custom theme need every token color?](#52-why-does-a-custom-theme-need-every-token-color)
- [53: How do you highlight script and style blocks inside HTML?](#53-how-do-you-highlight-script-and-style-blocks-inside-html)
- [54: How do you highlight code fences in a Markdown pipeline with remark?](#54-how-do-you-highlight-code-fences-in-a-markdown-pipeline-with-remark)
- [55: How is the rehype adapter different from the remark adapter?](#55-how-is-the-rehype-adapter-different-from-the-remark-adapter)
- [56: What is createTanStackMarkdownHighlighter for?](#56-what-is-createtanstackmarkdownhighlighter-for)
- [57: How do you highlight a whole line in code you build in JavaScript?](#57-how-do-you-highlight-a-whole-line-in-code-you-build-in-javascript)
- [58: How do you attach extra data to a highlighted line?](#58-how-do-you-attach-extra-data-to-a-highlighted-line)
- [59: What does renderCodeBlockData return?](#59-what-does-rendercodeblockdata-return)
- [60: Why does renderCodeBlockData trim trailing whitespace?](#60-why-does-rendercodeblockdata-trim-trailing-whitespace)
- [61: How do you build a copy button?](#61-how-do-you-build-a-copy-button)
- [62: How do you use the React helper in a component?](#62-how-do-you-use-the-react-helper-in-a-component)
- [63: Why does the React helper avoid importing React?](#63-why-does-the-react-helper-avoid-importing-react)
- [64: How do you write a custom language?](#64-how-do-you-write-a-custom-language)
- [65: What do the start and end offsets in a token range mean?](#65-what-do-the-start-and-end-offsets-in-a-token-range-mean)
- [66: What is TokenizerContext for?](#66-what-is-tokenizercontext-for)
- [67: Why should tokenizers avoid storing request state?](#67-why-should-tokenizers-avoid-storing-request-state)
- [68: How do you keep highlighting from blocking the page on very large input?](#68-how-do-you-keep-highlighting-from-blocking-the-page-on-very-large-input)
- [69: How do you reduce bundle size on a large docs site?](#69-how-do-you-reduce-bundle-size-on-a-large-docs-site)
- [70: What is the Octane integration?](#70-what-is-the-octane-integration)
- [71: How do you add a title and line numbers to a Markdown fence?](#71-how-do-you-add-a-title-and-line-numbers-to-a-markdown-fence)
- [72: How do you highlight lines from a Markdown fence?](#72-how-do-you-highlight-lines-from-a-markdown-fence)
- [73: What is the difference between the highlight and error annotations?](#73-what-is-the-difference-between-the-highlight-and-error-annotations)
- [74: How do you move from Prism to TanStack Highlight?](#74-how-do-you-move-from-prism-to-tanstack-highlight)
- [75: How do you move from highlight.js to TanStack Highlight?](#75-how-do-you-move-from-highlightjs-to-tanstack-highlight)
- [76: How do you move from version 0.x to version 1.x?](#76-how-do-you-move-from-version-0x-to-version-1x)
- [77: Why can colors change after you move to 1.x?](#77-why-can-colors-change-after-you-move-to-1x)
- [78: What does the 1.x compatibility policy promise?](#78-what-does-the-1x-compatibility-policy-promise)
- [79: What is the difference between a token class and a color?](#79-what-is-the-difference-between-a-token-class-and-a-color)
- [80: How do you test highlighter output in your own project?](#80-how-do-you-test-highlighter-output-in-your-own-project)

### Advanced Questions (81-120)

- [81: Why is the highlighter synchronous, and what does that cost?](#81-why-is-the-highlighter-synchronous-and-what-does-that-cost)
- [82: Why does the project avoid TextMate grammars?](#82-why-does-the-project-avoid-textmate-grammars)
- [83: What are the trade-offs of a priority-pattern tokenizer?](#83-what-are-the-trade-offs-of-a-priority-pattern-tokenizer)
- [84: How does the library handle overlapping token ranges?](#84-how-does-the-library-handle-overlapping-token-ranges)
- [85: How does embedded language delegation work, and what limits it?](#85-how-does-embedded-language-delegation-work-and-what-limits-it)
- [86: Why are JSX and template literals harder than plain tokens?](#86-why-are-jsx-and-template-literals-harder-than-plain-tokens)
- [87: How does the render tree work?](#87-how-does-the-render-tree-work)
- [88: Why does the renderer avoid inline styles?](#88-why-does-the-renderer-avoid-inline-styles)
- [89: How does a strict Content Security Policy affect the output?](#89-how-does-a-strict-content-security-policy-affect-the-output)
- [90: Can a decoration data key cause trouble?](#90-can-a-decoration-data-key-cause-trouble)
- [91: What does the CSS-variable design cost?](#91-what-does-the-css-variable-design-cost)
- [92: How do you use the library inside a Markdown renderer that owns the code container?](#92-how-do-you-use-the-library-inside-a-markdown-renderer-that-owns-the-code-container)
- [93: How do you measure the size of a selective build?](#93-how-do-you-measure-the-size-of-a-selective-build)
- [94: How do you compare Highlight with Shiki on your own content?](#94-how-do-you-compare-highlight-with-shiki-on-your-own-content)
- [95: How do you read the Sugar High benchmark in the docs?](#95-how-do-you-read-the-sugar-high-benchmark-in-the-docs)
- [96: When would you choose Shiki over TanStack Highlight?](#96-when-would-you-choose-shiki-over-tanstack-highlight)
- [97: When would you choose Prism or highlight.js instead?](#97-when-would-you-choose-prism-or-highlightjs-instead)
- [98: How do you handle user-generated code without language detection?](#98-how-do-you-handle-user-generated-code-without-language-detection)
- [99: How would you set up a docs site with 300 pages that mix several languages?](#99-how-would-you-set-up-a-docs-site-with-300-pages-that-mix-several-languages)
- [100: How do you debug a hydration mismatch in highlighted code?](#100-how-do-you-debug-a-hydration-mismatch-in-highlighted-code)
- [101: Colors changed after an upgrade to 1.x. What do you check?](#101-colors-changed-after-an-upgrade-to-1x-what-do-you-check)
- [102: A reader pastes a 5 MB file into a docs preview. How do you protect the page?](#102-a-reader-pastes-a-5-mb-file-into-a-docs-preview-how-do-you-protect-the-page)
- [103: What is the difference between the copy text and the highlighted HTML?](#103-what-is-the-difference-between-the-copy-text-and-the-highlighted-html)
- [104: Can you use Highlight in an email newsletter?](#104-can-you-use-highlight-in-an-email-newsletter)
- [105: Why do decoration offsets break with emoji?](#105-why-do-decoration-offsets-break-with-emoji)
- [106: A language you need is not in the list. What do you do?](#106-a-language-you-need-is-not-in-the-list-what-do-you-do)
- [107: A patch release changed token boundaries. Did it break anything?](#107-a-patch-release-changed-token-boundaries-did-it-break-anything)
- [108: What counts as a breaking change under the 1.x policy?](#108-what-counts-as-a-breaking-change-under-the-1x-policy)
- [109: Why is the token class list a closed union?](#109-why-is-the-token-class-list-a-closed-union)
- [110: What does a custom theme not check for you?](#110-what-does-a-custom-theme-not-check-for-you)
- [111: Why are theme selectors and custom language definitions trusted?](#111-why-are-theme-selectors-and-custom-language-definitions-trusted)
- [112: How do you insert the highlighted HTML safely in React?](#112-how-do-you-insert-the-highlighted-html-safely-in-react)
- [113: How do you keep a shared highlighter package in a monorepo?](#113-how-do-you-keep-a-shared-highlighter-package-in-a-monorepo)
- [114: Why does zero runtime dependencies matter for security?](#114-why-does-zero-runtime-dependencies-matter-for-security)
- [115: How do the public types help a team?](#115-how-do-the-public-types-help-a-team)
- [116: What would you check before you adopt TanStack Highlight in a new project?](#116-what-would-you-check-before-you-adopt-tanstack-highlight-in-a-new-project)
- [117: How do you add a fix for a parser problem to the project?](#117-how-do-you-add-a-fix-for-a-parser-problem-to-the-project)
- [118: What does the project's verify step cover?](#118-what-does-the-projects-verify-step-cover)
- [119: How does the project protect the output contract?](#119-how-does-the-project-protect-the-output-contract)
- [120: What is outside the scope of the project as of December 2026?](#120-what-is-outside-the-scope-of-the-project-as-of-december-2026)

---

# Easy Questions (1-40)

## 1: What is TanStack Highlight?

TanStack Highlight is a small syntax highlighter for blogs and documentation. It is published on npm as `@tanstack/highlight`. It works in one pass, without async setup, and it returns one class-based HTML tree for each code block. The same code runs on the server and in the browser. It is not an editor parser or a TextMate engine. The project describes itself as tiny, synchronous syntax highlighting for blogs and documentation.

## 2: How do you install it?

Add the package with your package manager. The project's docs show pnpm, npm, yarn and bun.

```sh
pnpm add @tanstack/highlight
```

## 3: What runtime does the package need?

The package is ESM-only. It needs Node.js 18 or newer for server-side rendering and build tooling. It has no runtime dependencies and no framework peer dependency. The TypeScript declarations ship with every public entry, so you do not install a separate `@types` package.

## 4: Is TanStack Highlight tied to React?

No. The core highlighter is framework-agnostic. It returns a string of HTML, so you can use it in plain pages, Node scripts, or any framework. The React entry only prepares data for a component. It does not import React.

## 5: What problem does it solve?

Documentation sites usually know which languages they show. They use TypeScript, shell commands, JSON and some markup. TanStack Highlight lets you register only those languages. That keeps the bundle small. It also gives the same result on the server and after hydration. The trade-off is that it uses focused tokenizers, not full grammars.

## 6: What does synchronous mean in this library?

Calling `highlight()` returns the result right away. There is no promise to await and no grammar that loads in the background. You create one highlighter at module scope and reuse it. This is the reason the server and browser output match.

## 7: What does class-based output mean?

Each token gets a semantic class, such as `th-keyword` or `th-string`. The output has no inline colors. Your CSS decides the colors. When you switch themes, you change CSS variables and the markup stays the same.

## 8: How do you create a highlighter?

Import `createHighlighter` from the core entry. Pass the language definitions you need. Then call `highlight` on the object it returns.

```ts
import { createHighlighter } from "@tanstack/highlight/core";
import { ts } from "@tanstack/highlight/languages/ts";
import { tsx } from "@tanstack/highlight/languages/tsx";

export const highlighter = createHighlighter({
  languages: [ts, tsx],
});

const result = highlighter.highlight("const count = 1", { lang: "ts" });
```

## 9: Why do you import languages one at a time?

Each language lives in its own module, such as `@tanstack/highlight/languages/tsx`. A language you do not import does not reach your bundle. The core entry has no languages at all. You add only the languages your pages use.

## 10: What is the difference between the root entry and the core entry?

The root entry, `@tanstack/highlight`, comes with every bundled language. It also exports ready-made helpers such as `highlight()`. The core entry, `@tanstack/highlight/core`, has the highlighter factory and renderers but no languages. The docs say the all-language build is about 28 KB gzip. For browser code, use the core entry with the languages you need.

## 11: What does highlight() return?

It returns an object with four fields. `code` is the source text you passed in. `lang` is the language name that was used after normalization. `tokens` is the list of semantic token ranges. `html` is one escaped `<pre><code>` string.

```ts
import { highlight } from "@tanstack/highlight";

const result = highlight("const answer = 42", { lang: "ts" });

result.code;
result.lang;
result.tokens;
result.html;
```

## 12: How would you highlight a TSX component?

Register the `tsx` language, then pass the source with `lang: 'tsx'`. Put the returned HTML into your page. Only insert the HTML that the highlighter produced.

```ts
import { createHighlighter } from "@tanstack/highlight/core";
import { tsx } from "@tanstack/highlight/languages/tsx";

const highlighter = createHighlighter({ languages: [tsx] });

const { html } = highlighter.highlight('<Button variant="primary" />', {
  lang: "tsx",
});
```

## 13: What is the default fallback language?

The default fallback name is `plaintext`. When a language name is not registered, the highlighter uses the fallback. Plain text still gets escaped, so angle brackets show as text and do not run as markup. You can pick another registered fallback with the `fallbackLanguage` option.

## 14: Does the library detect the language for you?

No. Automatic language detection is listed as a non-goal. Pass the `lang` option yourself. If you leave it out, the highlighter uses the fallback language.

## 15: What is a language alias?

An alias is another name for a language, such as `bash` for `shell`. Aliases belong to the language definition. So `bash` only works when the `shell` definition is registered.

## 16: What does listLanguages return?

It returns the canonical names of the registered languages, not the aliases. The `normalizeLanguage` method maps any name to a canonical registered name. If the name is not registered, it returns the fallback name.

## 17: What HTML does a highlighted block produce?

The root element is a `pre` with the `th-code` class. It also gets a language class and a `data-language` attribute. Inside it sits a `code` element. Each token is a `span` with a `th-*` class.

```html
<pre class="th-code th-code--ts" data-language="ts">
  <code>...</code>
</pre>
```

## 18: Which token classes does the output use?

The output uses a fixed set of semantic classes. The list includes `keyword`, `string`, `comment`, `number`, `function`, `type`, `property`, `tag`, `attr`, `operator`, `variable`, `literal`, `command`, `heading`, `link`, `inserted`, `deleted`, `meta`, `selector` and `code-inline`. Because the list is a closed union, your CSS can rely on these names.

## 19: How do you add colors to the output?

Use `createThemeCss` from the theme entry. Pass a theme object and the selector that should apply it. Generate the CSS during your build or at app start, then add it to the page once.

```ts
import { createThemeCss } from "@tanstack/highlight/theme";
import { githubLightTheme } from "@tanstack/highlight/themes/github-light";

export const highlightCss = createThemeCss({
  light: githubLightTheme,
});
```

## 20: Which themes ship with the package?

The package ships 11 themes: Aurora X, Dracula, GitHub Dark, GitHub Light, Gruvbox Dark, Gruvbox Light, Monokai, Nord, One Dark Pro, Solarized Dark and Solarized Light. Each theme has its own entry, such as `@tanstack/highlight/themes/dracula`. You import only the themes you use.

## 21: How does light and dark mode work?

You pass a light theme and a dark theme to `createThemeCss`. The light colors go on the root selector by default. The dark colors go on the `.dark` selector by default. You can change both selectors. The highlighted markup is the same in both modes, so you do not render the code twice.

## 22: Does the highlighter escape the source code?

Yes. The renderer escapes the code text and the values of decoration attributes. The library does not inject scripts or inline color styles. You still need to be careful with HTML you add around the output.

## 23: What is escapeHtml for?

`escapeHtml` escapes `&`, `<`, `>`, double quotes and single quotes. Use it when you build your own HTML around plain text and the text comes from users or content files.

## 24: When would you use the plaintext language on purpose?

Use `plaintext` when a block should show text without colors. It is also the fallback. Registering `plaintext` yourself makes that choice clear to other readers of your code.

## 25: What is the difference between highlight, highlightToHtml and tokenize?

`highlight` returns the full result object with `code`, `lang`, `tokens` and `html`. `highlightToHtml` returns only the HTML string. `tokenize` returns the code, the language and the tokens, without the HTML. Use `tokenize` when you want to inspect or transform tokens yourself.

## 26: What does the lineNumbers option do?

When you set `lineNumbers: true`, the renderer wraps each line and adds line-number hooks. The theme helper targets `.th-code--line-numbers` by default, so your CSS can draw the numbers. The highlighting itself does not change.

## 27: What is a decoration?

A decoration adds a class or data attributes to a line or a character range. You pass decorations in the options of `highlight`. Lines and ranges do not change the source text. They only change the markup around it.

## 28: How do line decorations count lines?

Line numbers start at 1. A line decoration can target one line with a number, or a range of lines with a pair such as `[2, 4]`. Both ends of the pair are included.

```ts
highlighter.highlight(code, {
  lang: "ts",
  decorations: [
    { lines: 2, className: "is-focused" },
    { lines: [4, 6], className: "is-added" },
  ],
});
```

## 29: How do you highlight one word in a code sample?

Use a range decoration. Find the start offset with `indexOf`, then add the length of the word to get the end. The end offset is exclusive.

```ts
const code = `const first = 1\nconst second = 2`;
const start = code.indexOf("second");

highlighter.highlight(code, {
  lang: "ts",
  decorations: [{ range: [start, start + 6], className: "is-error" }],
});
```

## 30: What happens to data on a decoration?

The `data` object on a decoration becomes `data-*` attributes on the rendered span. The values are escaped. A key like `kind` becomes `data-kind`. This is a simple way to tag lines for your own CSS or scripts.

## 31: How do you mark lines in a Markdown code fence?

Put the annotations after the language name in the fence line. The docs show a title, line ranges, and named annotations. Line numbers are turned on with a bare `lineNumbers` flag.

````md
```tsx title="App.tsx" {2,4-6} ins={8} del={9} error={11} lineNumbers

```
````

## 32: Which fence annotation names are supported?

The supported names are `highlight`, `ins`, `del`, `focus`, `error` and `warning`. A bare `{...}` list marks lines to highlight. A named form such as `ins={8}` marks lines with that annotation.

## 33: What does the React helper return?

The helper is `createHighlightedCodeBlockProps` from `@tanstack/highlight/react`. It returns an object with `className`, `copyText`, `htmlMarkup`, `lang`, `title` and `tokens`. The `htmlMarkup` value is already escaped. You place it in your component with `dangerouslySetInnerHTML`.

## 34: Why is the output the same on the server and in the browser?

The highlighter is deterministic. It has no WebAssembly, no workers and no asynchronous setup. If the server and the browser use the same language registrations and the same options, the HTML matches. That is why hydration does not need to re-highlight the block.

## 35: Where should you create the highlighter?

Create it once, in a module that both the server and the client can import. Import that module from every render path. This keeps the language set in one place. If you create highlighters in many places, the server and client output can drift apart.

## 36: Which entry points does the package expose?

The main entries are the root, `core`, `languages/<name>`, `theme`, `themes/<name>`, `markdown`, `remark`, `rehype`, `react` and `octane`. The `core` entry registers no languages and no themes. The adapter entries do not register languages either. You pass the highlighter you want into them.

## 37: Which languages are included?

The README lists 79 language definitions. Examples are `ts`, `tsx`, `js`, `jsx`, `json`, `css`, `html`, `shell`, `sql`, `python`, `go`, `rust`, `yaml`, `graphql` and `dockerfile`. Each one is importable from `@tanstack/highlight/languages/<name>`. The root entry includes all of them.

## 38: Where can you find the docs and the source?

The docs site is at tanstack.com/highlight/latest. The source is on GitHub at TanStack/highlight. The package is on npm as `@tanstack/highlight`. The site lists it in the TanStack libraries page with the description "Web-first syntax highlighting with compact, themeable HTML."

## 39: How does it fit with other TanStack libraries?

It is one of the libraries on the TanStack site. It does not depend on TanStack Query, Router or other libraries. It has a Markdown adapter for TanStack Markdown. That adapter takes a highlighter and returns escaped inner markup for the code element that TanStack Markdown owns.

## 40: What are the basic steps to set up a docs page?

Create one highlighter with the languages you need. Generate the theme CSS and add it to the page once. Highlight each code block and insert the returned HTML. Use the same highlighter module on the server and in the browser.

```ts
// src/highlight.ts
import { createHighlighter } from "@tanstack/highlight/core";
import { css } from "@tanstack/highlight/languages/css";
import { ts } from "@tanstack/highlight/languages/ts";
import { tsx } from "@tanstack/highlight/languages/tsx";
import { createThemeCss } from "@tanstack/highlight/theme";
import { githubLightTheme } from "@tanstack/highlight/themes/github-light";

export const highlighter = createHighlighter({
  languages: [css, ts, tsx],
});

export const highlightCss = createThemeCss({ light: githubLightTheme });
```

# Moderate Questions (41-80)

## 41: How do you register several languages for one docs site?

Import each language from its own subpath, then pass them all to `createHighlighter`. Keep this list in one shared module. Every page then uses the same registrations. A site with TypeScript, shell and JSON pages might look like this.

```ts
import { createHighlighter } from "@tanstack/highlight/core";
import { json } from "@tanstack/highlight/languages/json";
import { shell } from "@tanstack/highlight/languages/shell";
import { tsx } from "@tanstack/highlight/languages/tsx";

export const highlighter = createHighlighter({
  languages: [json, shell, tsx],
});
```

## 42: How do you choose a fallback language other than plaintext?

Pass `fallbackLanguage` to `createHighlighter`. The name must match a registered language or alias. Unknown names then use that language's tokenizer. This is useful when most unlabeled blocks on a site are JSON.

```ts
const highlighter = createHighlighter({
  fallbackLanguage: "json",
  languages: [json],
});
```

## 43: Why does importing the root entry make the bundle bigger?

The root entry builds a highlighter with every bundled language. The bound helpers it exports, such as `highlight`, keep that registry alive. A bundler can only drop the registry when your code imports only core helpers from the root. For browser code, import from `@tanstack/highlight/core` and the language subpaths you need.

## 44: How do you keep server and browser output identical?

Use the same module for both. Register the same languages and pass the same options. The docs say the output matches when those inputs match. Also pin the same package version on the server and in the browser, since a version mismatch can change the output.

## 45: What should you check when you upgrade the package?

Make sure the lockfile moves to the new version. Check code blocks, copy text, line annotations and your theme selectors. The 1.x policy allows parser fixes in patch releases. A token can change its class or split into two spans. Source text and escaping stay the same.

## 46: How do you set up dark mode with a toggle?

Create the theme CSS with a light theme and a dark theme. Keep the default `.dark` selector for dark colors. Your toggle adds or removes the `dark` class on a parent element. The code blocks change color with no new highlighting pass.

```ts
const css = createThemeCss({
  light: githubLightTheme,
  dark: githubDarkTheme,
  darkSelector: ".dark",
});
```

## 47: When should you generate theme CSS?

Generate it at build time or once at startup. The result is a plain CSS string. Add it to your stylesheet or a single `style` element. Theme changes do not require you to highlight the code again.

## 48: How do you use only the color variables and write your own selectors?

Set `includeBaseStyles` to `false`. The helper then returns only the CSS variables. You can also call `createThemeRule` for one selector and `createThemeBaseCss` for the base styles. This is useful when your app already has token selectors.

```ts
const variables = createThemeCss({
  light: githubLightTheme,
  includeBaseStyles: false,
});
```

## 49: How do you offer several named themes?

Use the `themes` option. Give each theme its own selector, such as an attribute on a wrapper element. A select box can change that attribute. The markup does not change, only the CSS variables.

```ts
const css = createThemeCss({
  themes: [
    { selector: '[data-code-theme="github"]', theme: githubLightTheme },
    { selector: '[data-code-theme="dracula"]', theme: draculaTheme },
  ],
});
```

## 50: Can you mix the light and dark options with the themes option?

No. The `themes` mode cannot be combined with `light` and `dark`. Pick one mode for each call to `createThemeCss`.

## 51: How do you write your own theme?

Create an object that matches the `HighlightTheme` type. Give it a name, a type of `light` or `dark`, a background, a foreground and a color for each token class. Use `satisfies HighlightTheme` so TypeScript checks the shape.

```ts
import type { HighlightTheme } from "@tanstack/highlight/theme";

export const docsTheme = {
  name: "Docs Light",
  type: "light",
  background: "#ffffff",
  foreground: "#24292f",
  tokens: {
    token: "#24292f",
    keyword: "#cf222e",
    string: "#0a3069",
    comment: "#6e7781",
    // every other token class needs a color too
  },
} satisfies HighlightTheme;
```

## 52: Why does a custom theme need every token color?

The token record is complete on purpose. A missing color is a type error, not a silent fallback. This stops a theme from looking half finished when a new token class appears in a later release.

## 53: How do you highlight script and style blocks inside HTML?

Register `html` along with `js` and `css`. The HTML tokenizer hands the body of `<script>` and `<style>` tags to the matching language. If you do not register `js` or `css`, those bodies are not delegated. The HTML module itself stays small.

## 54: How do you highlight code fences in a Markdown pipeline with remark?

Create a highlighter and pass it to `remarkHighlightCodeBlocks`. The plugin takes the highlighter as an explicit option. Import the highlighter from your own module so the all-language build never loads.

```ts
import { remarkHighlightCodeBlocks } from "@tanstack/highlight/remark";
import { highlighter } from "./highlight";

const plugin = remarkHighlightCodeBlocks({ highlighter });
```

## 55: How is the rehype adapter different from the remark adapter?

The remark adapter works on the Markdown tree and emits standard HAST data, not raw HTML. The rehype adapter works on HTML nodes. It replaces `pre` and `code` nodes that have a `language-*` class. The docs say it is idempotent, so running it twice gives the same result.

```ts
import { rehypeHighlightCodeBlocks } from "@tanstack/highlight/rehype";
import { highlighter } from "./highlight";

const plugin = rehypeHighlightCodeBlocks({ highlighter });
```

## 56: What is createTanStackMarkdownHighlighter for?

TanStack Markdown creates its own `pre` and `code` containers. This adapter returns only the escaped inner token markup. TanStack Markdown keeps the container, and Highlight fills it. Use this adapter instead of the rehype plugin when you use TanStack Markdown.

## 57: How do you highlight a whole line in code you build in JavaScript?

Pass a line decoration with a `lines` number and a `className`. Give the class a style in your CSS. The line keeps its tokens, and the decoration adds a wrapper for the class.

```ts
const result = highlighter.highlight(source, {
  lang: "ts",
  decorations: [{ lines: 3, className: "is-added" }],
});
```

## 58: How do you attach extra data to a highlighted line?

Add a `data` object to the decoration. Each key becomes a `data-*` attribute with an escaped value. This is a clean way to tag lines for a script that reads the DOM.

```ts
const result = highlighter.highlight(source, {
  lang: "ts",
  decorations: [{ lines: 2, className: "is-focused", data: { kind: "focus" } }],
});
```

## 59: What does renderCodeBlockData return?

It returns `copyText`, `htmlMarkup`, `lang`, `tokens` and the optional `title`. It trims trailing whitespace from the code first. Use it when a component needs the copy text and the markup at the same time.

## 60: Why does renderCodeBlockData trim trailing whitespace?

Code blocks in documents often end with a newline. A copy button should not copy that empty line. The `highlight` function keeps the input unchanged. The view helpers trim so the rendered block and the copy text match. Choose the helper based on whether you need the raw input or the display output.

## 61: How do you build a copy button?

Call `renderCodeBlockData` and keep the `copyText` value. Put the copy text in the button handler. Render the `htmlMarkup` in the code block. The copy text has no HTML, so it is safe to write to the clipboard as plain text.

```ts
const block = highlighter.renderCodeBlockData({
  code: source,
  lang: "ts",
});

navigator.clipboard.writeText(block.copyText);
```

## 62: How do you use the React helper in a component?

Call `createHighlightedCodeBlockProps` with your code and your highlighter. Use the returned `className`, `title` and `htmlMarkup` in your JSX. The helper does not render anything. Your component decides the markup around the code.

```tsx
import { createHighlightedCodeBlockProps } from "@tanstack/highlight/react";
import { highlighter } from "./highlight";

function CodeBlock({ code, lang }: { code: string; lang: string }) {
  const block = createHighlightedCodeBlockProps({ code, lang, highlighter });

  return (
    <figure className={block.className}>
      {block.title ? <figcaption>{block.title}</figcaption> : null}
      <div dangerouslySetInnerHTML={{ __html: block.htmlMarkup }} />
    </figure>
  );
}
```

## 63: Why does the React helper avoid importing React?

The helper returns plain data. That keeps it usable from any framework and from server code. The package has no React dependency. You render the data in your own component, so the package does not decide how your markup looks.

## 64: How do you write a custom language?

Use `defineLanguage` to create the definition. Give it a name, optional aliases and a `tokenize` function. The function receives the source code and returns a list of token ranges. Each range has a class name and start and end offsets.

```ts
import { createHighlighter, defineLanguage } from "@tanstack/highlight/core";
import type { TokenRange } from "@tanstack/highlight/core";

const dotenv = defineLanguage({
  name: "dotenv",
  aliases: ["envfile"],
  tokenize(code) {
    const ranges: Array<TokenRange> = [];
    let offset = 0;

    for (const line of code.split("\n")) {
      const equals = line.indexOf("=");
      if (equals > 0) {
        ranges.push({
          className: "property",
          start: offset,
          end: offset + equals,
        });
      }
      offset += line.length + 1;
    }

    return ranges;
  },
});

export const highlighter = createHighlighter({ languages: [dotenv] });
```

## 65: What do the start and end offsets in a token range mean?

They are zero-based offsets in the source string, counted in UTF-16 code units. `start` is included. `end` is not included. The highlighter clamps the numbers to the source length, sorts the ranges and skips overlaps. Offsets that are not whole numbers are ignored.

## 66: What is TokenizerContext for?

The tokenizer receives a context object as its second argument. It has `hasLanguage` and `tokenize`. A language can use them to delegate part of the code to another language, such as JavaScript inside HTML. The docs cap nested calls at a depth of 24.

## 67: Why should tokenizers avoid storing request state?

A language definition is kept by reference in the registry. Every call to `highlight` uses the same tokenizer. If it stores data between calls, one request can affect another. Keep tokenizers pure: the same input gives the same ranges.

## 68: How do you keep highlighting from blocking the page on very large input?

The highlighter runs synchronously. The docs say it is meant for documentation-sized blocks. Put a size limit on user input before you call it. For large or untrusted content, run the work in a worker or on the server, away from the UI thread.

## 69: How do you reduce bundle size on a large docs site?

Import only the languages you use from their subpaths. Use `@tanstack/highlight/core` for the highlighter. Import only the themes you show. Check the result with the project's size script. The README lists size profiles for core, language sets and adapters.

## 70: What is the Octane integration?

The `@tanstack/highlight/octane` entry works with `@octanejs/mdx`. You pass `createOctaneMdxHighlight` with your highlighter as a rehype plugin. The plugin is synchronous, so it works with both `compileMdx` and `compileMdxSync`. Direct Octane components can use `createHighlightedCodeBlockProps` from the same entry.

```ts
import { octaneMdx } from "@octanejs/mdx/vite";
import { createOctaneMdxHighlight } from "@tanstack/highlight/octane";
import { highlighter } from "./highlight";

octaneMdx({
  rehypePlugins: [createOctaneMdxHighlight({ highlighter })],
});
```

## 71: How do you add a title and line numbers to a Markdown fence?

Put a `title` attribute and the `lineNumbers` flag after the language name in the fence line. The Markdown pipeline reads that metadata and passes it to the renderer.

````md
```tsx title="App.tsx" lineNumbers
export function App() {
  return <main />;
}
```
````

## 72: How do you highlight lines from a Markdown fence?

Use a brace list after the language, such as `{2,4-6}`. A range such as `4-6` marks lines 4, 5 and 6. You can mix single numbers and ranges in one list.

## 73: What is the difference between the highlight and error annotations?

They are two named annotations in the fence syntax. Each name is one of the supported annotations. Use them for the meaning your site needs. For example, `error` can mark a line that fails and `ins` can mark added lines. Your CSS decides how each annotation looks.

## 74: How do you move from Prism to TanStack Highlight?

Start with one page. Register only the languages on that page. Replace the Prism markup with the output of `highlight`. Generate the theme CSS and compare the result by eye. Remove the Prism grammar files and plugins after the pages look right.

## 75: How do you move from highlight.js to TanStack Highlight?

Highlight.js can detect languages. TanStack Highlight cannot. Before you switch, add a `lang` value to every code block that has none. Then register the languages you use. Test the pages that used detection, since they now use the fallback.

## 76: How do you move from version 0.x to version 1.x?

Install the package at `^1.0.0` in your package file. A range such as `0.x` does not move to 1.x on its own. Update the lockfile. Use the same version and the same language registrations on the server and in the browser. The docs say the 1.0 release kept the public entry points and synchronous APIs.

## 77: Why can colors change after you move to 1.x?

The docs say JavaScript and TypeScript property names that are also keywords now get property styling. This can change the token class of those names. The source text stays the same. Check your theme and any snapshot tests after you upgrade.

## 78: What does the 1.x compatibility policy promise?

Within 1.x, the public entry points and the documented shapes of arguments and results stay the same. The meaning of existing `th-*` classes stays the same too. Parser fixes can land in patch releases. Token class boundaries and full HTML snapshots are not frozen. A removed or changed public API needs a major release.

## 79: What is the difference between a token class and a color?

A token class is a name in the output, such as `th-keyword`. It describes what the code means. A color is a value in a theme, such as `#cf222e`. The library only writes the class. Your theme maps the class to a color. This is why you can change the theme without touching the code.

## 80: How do you test highlighter output in your own project?

Do not snapshot the exact HTML. Token boundaries can change in a patch release. Instead, check that the token values join back to the original source. The `tokens` list from `highlight` must rebuild the input text exactly. Also check that the output is escaped and that your decorations appear on the right lines.

```ts
const result = highlighter.highlight(source, { lang: "ts" });
const rebuilt = result.tokens.map((token) => token.value).join("");

if (rebuilt !== source) {
  throw new Error("Tokens do not match the source text");
}
```

# Advanced Questions (81-120)

## 81: Why is the highlighter synchronous, and what does that cost?

A synchronous API means the page can render the HTML at once. There is no engine to start and no grammar to fetch. The cost is that every tokenizer is written by hand and kept small. Shiki works differently. It loads a grammar engine and language grammars before it highlights. The project's own benchmark, in its docs, reports Shiki at 22 ms to initialize and 47 ms to load languages, with about 182 ms of warmed highlighting for its 334 docs fixtures. TanStack Highlight reported about 4.6 ms for the same fixtures. The docs add that this is not equivalent work, since Shiki's grammars are far deeper.

## 82: Why does the project avoid TextMate grammars?

TextMate grammars are large, and they need a runtime that applies regular expressions with scope rules. That is the right tool for editor-grade accuracy and VS Code theme compatibility. This project targets documentation samples that use a few known languages. A focused scanner per language gives a small bundle and a predictable output. The trade-off is that edge cases in complex grammars may tokenize less precisely.

## 83: What are the trade-offs of a priority-pattern tokenizer?

A priority-pattern tokenizer checks a list of patterns in order at each position. It is simple and fast. It does not know the full syntax tree of the code. Most languages use this approach in Highlight. Context-heavy cases, such as template literals, JSX and shell heredocs, use a stateful scanner instead. The docs say the library has no general grammar interpreter.

## 84: How does the library handle overlapping token ranges?

The highlighter clamps the ranges to the source. It sorts them by position. It then skips any range that overlaps one already kept. This means a tokenizer can return ranges in any order, and each character still ends up in at most one token range. Decorations work differently. Overlapping range decorations are split into nested spans, in the order you declare them.

## 85: How does embedded language delegation work, and what limits it?

A tokenizer can ask the context whether a language is registered and then tokenize a region with it. If the language is missing, the region is not delegated. The depth of nested calls is capped at 24, so a loop of delegations ends with no tokens for the inner call. This keeps a bad input from running away.

## 86: Why are JSX and template literals harder than plain tokens?

In JSX, the meaning of a character depends on whether it sits in text, in an attribute or in a JavaScript expression. In a template literal, the meaning changes at each `${` and `}`. A single regular expression cannot track that state. The library uses small stateful scanners for these cases. The rest of the language uses the simpler pattern style.

## 87: How does the render tree work?

The `renderTokens` function turns the flat token list into a tree of render nodes. Each node is either text or an element with class names and optional data. The tree adds `th-*` spans, decoration spans and line wrappers when needed. `renderNodesToHtml` then writes the tree as escaped HTML. Adapters that do not want strings can use the tree directly.

## 88: Why does the renderer avoid inline styles?

Inline styles would tie the output to one color set. They would also need a style attribute on each span. The library writes classes only. That keeps one markup tree for every theme. It also helps with strict Content Security Policies, because the colors come from a stylesheet, not from attributes on each token.

## 89: How does a strict Content Security Policy affect the output?

The renderer does not inject scripts. It does not write inline color styles. You generate the theme CSS at build time and place it in a normal stylesheet. Your policy only needs to allow that stylesheet. The code text and decoration values are escaped by the renderer, so the HTML is safe to place in the page as long as you do not add unescaped text around it.

## 90: Can a decoration data key cause trouble?

Both keys and values are escaped by the renderer. Keys become `data-*` attribute names. The escaping keeps the markup valid, but your own code still decides which keys to use. Use fixed, known keys such as `kind` or `group`. Do not build keys from user input.

## 91: What does the CSS-variable design cost?

The markup stays the same across themes, so you do not render each block twice. Each theme is a set of CSS variables. The cost is that you must ship the theme CSS and keep its selectors correct. A wrong selector means the theme never applies. Test each theme in the browser after a change.

## 92: How do you use the library inside a Markdown renderer that owns the code container?

Set the `codeBlockSelector` and `lineNumbersSelector` options in `createThemeCss`. Point them at the classes your renderer uses for the block and for line numbers. The docs give TanStack Markdown as an example, where the block is `pre.tm-code` and the line numbers use `.tm-code--line-numbers`. The token classes stay `th-*`.

## 93: How do you measure the size of a selective build?

Use the size script in the repository, `pnpm run size`. It reports minified, gzip and Brotli sizes for profiles such as core, selected language sets, adapters and the all-language entry. Run it on your own language set, because the numbers depend on what you import. Check the output against the budgets the project sets.

## 94: How do you compare Highlight with Shiki on your own content?

The repository includes `pnpm run compare:shiki` and `pnpm run compare:sugar-high`. Run them against your own content, not only the project's fixtures. Read the results with care. The docs say Shiki gives deeper grammar accuracy and broader theme compatibility, so the numbers show the cost of each tool, not the same result.

## 95: How do you read the Sugar High benchmark in the docs?

The docs record a comparison with Sugar High 1.2.1 over 5,040 blocks made from JavaScript, TypeScript, JSX and TSX fixtures. TanStack Highlight had a gzip bundle of 4.11 KB, 78 ms of runtime and 6.7 MiB of HTML. Sugar High had 3.28 KB, 377 ms and 44.8 MiB. The docs say these numbers were recorded before a 1.0 correction, so you should rerun them before you rely on them.

## 96: When would you choose Shiki over TanStack Highlight?

Choose Shiki when you need editor-grade accuracy, TextMate grammars or themes from the VS Code world. It also fits sites with many languages that you cannot list in advance. The cost is the grammar engine and setup. The docs list these cases as the reasons to pick another tool.

## 97: When would you choose Prism or highlight.js instead?

Prism is a good fit when you need its grammar ecosystem and its plugins. Highlight.js is a good fit when you need broad language coverage and automatic detection. Both are mature and well known. TanStack Highlight does not detect languages, and it has fewer languages. Pick it when your site knows its languages ahead of time and you want SSR parity with a small bundle.

## 98: How do you handle user-generated code without language detection?

Always pass a `lang` value. Use a fixed list of allowed names for user choices. If a name is not registered, the highlighter uses the fallback and returns escaped plaintext. The input text is always escaped, so unknown content cannot inject markup. Set a size limit on the input too.

## 99: How would you set up a docs site with 300 pages that mix several languages?

Create one shared highlighter module. Register the union of languages that your pages use, importing each from its subpath. Set a fallback that matches your most common unlabeled block. Generate the theme CSS once. If your framework splits code by route, keep the highlighter in the shared module so each route pulls only what it needs. Then run the size script on the result.

## 100: How do you debug a hydration mismatch in highlighted code?

Compare the server HTML and the browser HTML for the same block. Check that both sides use the same package version and the same language registrations. Check that the options match, such as `lineNumbers` and decorations. Check that the input string is the same on both sides, including trailing whitespace. Values that depend on time or on the environment can cause a mismatch too.

## 101: Colors changed after an upgrade to 1.x. What do you check?

First check whether the change is a token class change. In 1.x, property names that are also keywords can get the property class. Next check your theme selectors and the theme CSS you generate. Then check your snapshot tests. Snapshot tests of full HTML are fragile, so update them to test the source text and the important classes.

## 102: A reader pastes a 5 MB file into a docs preview. How do you protect the page?

Set a size limit before you call the highlighter. The docs say the library targets documentation-sized blocks, so a large input can block the main thread. Show a plain message for input over the limit. For large work that you must support, run the highlighter in a worker or on the server.

## 103: What is the difference between the copy text and the highlighted HTML?

The `highlight` function keeps the input exactly as you pass it. The view helper `renderCodeBlockData` trims trailing whitespace before it builds the copy text and the markup. Use `renderCodeBlockData` for copy buttons and code block components, and use `highlight` when you need the input unchanged.

## 104: Can you use Highlight in an email newsletter?

The output has no inline styles. The colors come from a theme stylesheet. Email clients often ignore or strip stylesheets, so you would need your own build step to inline the theme CSS into each element. That is extra work. Consider a tool that writes inline colors if your main output is email.

## 105: Why do decoration offsets break with emoji?

The offsets count UTF-16 code units. An emoji such as a face is two code units, so one visible character can count as two. Use `indexOf` on the same string you highlight, and add the length of the target string. Do not count characters with a loop over visible glyphs. This keeps the range aligned with the source.

```ts
const code = `const label = '😀 ok'`;
const start = code.indexOf("ok");

highlighter.highlight(code, {
  lang: "ts",
  decorations: [{ range: [start, start + 2], className: "is-focused" }],
});
```

## 106: A language you need is not in the list. What do you do?

You have three options. You can use the fallback, which shows escaped plain text. You can define a custom language with `defineLanguage` and a small tokenizer. You can also contribute a new language to the project. The README lists hundreds of languages as a non-goal, so a custom definition often fits better for one site.

## 107: A patch release changed token boundaries. Did it break anything?

The 1.x policy allows token boundaries and classes to change in patch releases. It also says that full HTML snapshots are not frozen. Source preservation and escaping are still required. If your tests fail, update them to check the rebuilt text and the classes you depend on. Pin the version if you need the output to stay the same for a while.

## 108: What counts as a breaking change under the 1.x policy?

Removing or changing a public entry point is breaking. So is changing the documented shape of an argument or a result. Changing the meaning of an existing `th-*` class is breaking too. The policy also says that adding or removing a token class needs a major release. Parser corrections and new languages come in patch or minor releases.

## 109: Why is the token class list a closed union?

A closed union lets TypeScript check every place that handles a token class. A `switch` on the class can be checked for missing cases. If the library added a class in a minor release, those checks would break for users. That is why the policy treats a change to the list as breaking.

## 110: What does a custom theme not check for you?

The theme helpers do not check contrast. They do not handle font weight, italics or other typography. They also do not sanitize CSS that you pass in. Check the contrast of your colors yourself. Treat theme objects and selectors as trusted application configuration, not as user input.

## 111: Why are theme selectors and custom language definitions trusted?

They are code and CSS that your application writes, so the library trusts them. The renderer escapes code text and decoration values. It does not clean up arbitrary CSS. A selector that comes from a request or from a database could change styles across your page. Keep selectors and theme values in your own source files.

## 112: How do you insert the highlighted HTML safely in React?

Use `createHighlightedCodeBlockProps` and place its `htmlMarkup` with `dangerouslySetInnerHTML`. The markup is already escaped by the library. Do not join it with unescaped strings from users. Keep the source code in one variable and let the helper escape it.

## 113: How do you keep a shared highlighter package in a monorepo?

Put the registrations in one package or module that every app imports. Keep the version in the lockfile so every app uses the same release. Each app can still choose its own themes. The registry itself should stay the same for all apps that must match in output.

## 114: Why does zero runtime dependencies matter for security?

Each runtime dependency adds code that your users run. A package with no runtime dependencies has a smaller set of packages to audit and update. This does not remove the need for review. Build tools and tests still add packages to your project, so check them too.

## 115: How do the public types help a team?

The declarations ship with every public entry, so no `@types` package is needed. `defineLanguage` keeps the literal name of a language in its type. Theme objects can use `satisfies HighlightTheme`. Together these catch mistakes such as a missing token color or a wrong entry name before the code runs.

## 116: What would you check before you adopt TanStack Highlight in a new project?

Check that your pages use a known set of languages. Check that you can render on the server and in the browser with one module. Check that you do not need automatic detection, TextMate themes or editor parsing. Check that the Node.js version and the ESM-only package fit your build. Then run the size script and a visual check on your real pages.

## 117: How do you add a fix for a parser problem to the project?

Add a focused regression fixture that shows the bad input and the expected token classes. Keep the change small, so the fix does not turn into a grammar rewrite. Run the project's verify script. It checks types, exports, the package format, the docs fixtures, the regression tests, the bundle budgets and a throughput budget.

## 118: What does the project's verify step cover?

The README says `pnpm run verify` checks types, package exports, publint, 334 real docs fixtures and focused parser regressions. It also checks bundle budgets and a throughput budget of about 10,000 blocks. A contributor who changes a tokenizer should run it before a pull request. It is the closest thing to a full test of the package.

## 119: How does the project protect the output contract?

The output contract says each block is one `pre` and `code` tree. It has no inline styles and uses stable `th-*` classes. Source text is kept exactly, and attributes are escaped. Light and dark modes switch with CSS only. The project treats these rules as part of its public contract, so a change that breaks them is a bug.

## 120: What is outside the scope of the project as of December 2026?

The docs list automatic language detection, editor or incremental parsing, semantic language-service tokens, TextMate or VS Code theme compatibility, hundreds of languages and exact parity with compilers or IDEs. The project aims at common, valid code in blogs and docs. If your product needs one of these, choose a tool built for it, such as Shiki for TextMate themes or an editor's own parser for live editing.
