# PostCSS Interview Questions and Answers

_Last updated: December 9, 2026_

150 PostCSS interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target PostCSS 8 (the 8.5 release line) and its current plugin API. Code examples use Node.js for the build side and plain CSS for the input and output.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is PostCSS?](#1-what-is-postcss)
- [2: Is PostCSS a CSS preprocessor like Sass?](#2-is-postcss-a-css-preprocessor-like-sass)
- [3: How do you install PostCSS in a Node.js project?](#3-how-do-you-install-postcss-in-a-nodejs-project)
- [4: How do you run PostCSS on a CSS string from Node.js?](#4-how-do-you-run-postcss-on-a-css-string-from-nodejs)
- [5: What is a PostCSS plugin?](#5-what-is-a-postcss-plugin)
- [6: What is the postcss.config.js file?](#6-what-is-the-postcssconfigjs-file)
- [7: What is the difference between the object form and the array form of the plugins setting?](#7-what-is-the-difference-between-the-object-form-and-the-array-form-of-the-plugins-setting)
- [8: What does Autoprefixer do?](#8-what-does-autoprefixer-do)
- [9: How do you add Autoprefixer to a project?](#9-how-do-you-add-autoprefixer-to-a-project)
- [10: What does cssnano do?](#10-what-does-cssnano-do)
- [11: What is postcss-preset-env?](#11-what-is-postcss-preset-env)
- [12: What is postcss-import used for?](#12-what-is-postcss-import-used-for)
- [13: What is postcss-nesting?](#13-what-is-postcss-nesting)
- [14: What is the browserslist setting and why does PostCSS need it?](#14-what-is-the-browserslist-setting-and-why-does-postcss-need-it)
- [15: What is an AST in PostCSS?](#15-what-is-an-ast-in-postcss)
- [16: What is the Root node?](#16-what-is-the-root-node)
- [17: What is a Rule node?](#17-what-is-a-rule-node)
- [18: What is a Declaration node?](#18-what-is-a-declaration-node)
- [19: What is an AtRule node?](#19-what-is-an-atrule-node)
- [20: What is a Comment node?](#20-what-is-a-comment-node)
- [21: What does the from option do in process?](#21-what-does-the-from-option-do-in-process)
- [22: What does the to option do in process?](#22-what-does-the-to-option-do-in-process)
- [23: What does the map option do?](#23-what-does-the-map-option-do)
- [24: What is result.css?](#24-what-is-resultcss)
- [25: What is result.root?](#25-what-is-resultroot)
- [26: What is result.map?](#26-what-is-resultmap)
- [27: What is result.warnings?](#27-what-is-resultwarnings)
- [28: How do you run PostCSS from the command line?](#28-how-do-you-run-postcss-from-the-command-line)
- [29: Does PostCSS work with CSS that is not standard, such as SCSS?](#29-does-postcss-work-with-css-that-is-not-standard-such-as-scss)
- [30: What is postcss-scss?](#30-what-is-postcss-scss)
- [31: What happens if the CSS has a syntax error?](#31-what-happens-if-the-css-has-a-syntax-error)
- [32: What is CssSyntaxError?](#32-what-is-csssyntaxerror)
- [33: How do you loop over every declaration in a stylesheet?](#33-how-do-you-loop-over-every-declaration-in-a-stylesheet)
- [34: What is the difference between walk and each?](#34-what-is-the-difference-between-walk-and-each)
- [35: How do you remove a declaration?](#35-how-do-you-remove-a-declaration)
- [36: How do you change the value of a declaration?](#36-how-do-you-change-the-value-of-a-declaration)
- [37: What is a plugin hook?](#37-what-is-a-plugin-hook)
- [38: What is the Once hook?](#38-what-is-the-once-hook)
- [39: How do you write a plugin that changes every declaration?](#39-how-do-you-write-a-plugin-that-changes-every-declaration)
- [40: Why does a plugin need the postcssPlugin name?](#40-why-does-a-plugin-need-the-postcssplugin-name)
- [41: Why does the plugin file set postcss to true?](#41-why-does-the-plugin-file-set-postcss-to-true)
- [42: Does Vite need extra setup to use PostCSS?](#42-does-vite-need-extra-setup-to-use-postcss)
- [43: Does webpack need extra setup to use PostCSS?](#43-does-webpack-need-extra-setup-to-use-postcss)
- [44: How does Tailwind CSS use PostCSS?](#44-how-does-tailwind-css-use-postcss)
- [45: What are vendor prefixes?](#45-what-are-vendor-prefixes)
- [46: What is Lightning CSS?](#46-what-is-lightning-css)
- [47: What is stylelint and how is it different from PostCSS?](#47-what-is-stylelint-and-how-is-it-different-from-postcss)
- [48: What is the stage option in postcss-preset-env?](#48-what-is-the-stage-option-in-postcss-preset-env)
- [49: What does the features option do in postcss-preset-env?](#49-what-does-the-features-option-do-in-postcss-preset-env)
- [50: What is the difference between PostCSS and a bundler?](#50-what-is-the-difference-between-postcss-and-a-bundler)

### Moderate Questions (51-100)

- [51: How do you set up a postcss.config.js file with several plugins?](#51-how-do-you-set-up-a-postcssconfigjs-file-with-several-plugins)
- [52: Why does the order of plugins matter?](#52-why-does-the-order-of-plugins-matter)
- [53: Where should postcss-import go in the plugin list?](#53-where-should-postcss-import-go-in-the-plugin-list)
- [54: Why should cssnano be the last plugin?](#54-why-should-cssnano-be-the-last-plugin)
- [55: How do you pass options to Autoprefixer?](#55-how-do-you-pass-options-to-autoprefixer)
- [56: What does the grid option in Autoprefixer do?](#56-what-does-the-grid-option-in-autoprefixer-do)
- [57: How do you turn off one feature in postcss-preset-env?](#57-how-do-you-turn-off-one-feature-in-postcss-preset-env)
- [58: How do you check which browsers a browserslist query covers?](#58-how-do-you-check-which-browsers-a-browserslist-query-covers)
- [59: Why would you use postcss-preset-env and autoprefixer together?](#59-why-would-you-use-postcss-preset-env-and-autoprefixer-together)
- [60: How do you configure the cssnano preset?](#60-how-do-you-configure-the-cssnano-preset)
- [61: How do you set PostCSS plugins inside vite.config.js instead of a separate file?](#61-how-do-you-set-postcss-plugins-inside-viteconfigjs-instead-of-a-separate-file)
- [62: How do you use Lightning CSS in Vite instead of PostCSS?](#62-how-do-you-use-lightning-css-in-vite-instead-of-postcss)
- [63: How do you use Tailwind v4 in a Vite project without PostCSS?](#63-how-do-you-use-tailwind-v4-in-a-vite-project-without-postcss)
- [64: How do you run PostCSS on many files from a Node.js script?](#64-how-do-you-run-postcss-on-many-files-from-a-nodejs-script)
- [65: How do you add a new rule with a plugin?](#65-how-do-you-add-a-new-rule-with-a-plugin)
- [66: How do you add a declaration to every rule?](#66-how-do-you-add-a-declaration-to-every-rule)
- [67: How do you use a source line number in a plugin error?](#67-how-do-you-use-a-source-line-number-in-a-plugin-error)
- [68: How do you emit a warning from a plugin without stopping the build?](#68-how-do-you-emit-a-warning-from-a-plugin-without-stopping-the-build)
- [69: How do you test a PostCSS plugin?](#69-how-do-you-test-a-postcss-plugin)
- [70: How do you create a new declaration node?](#70-how-do-you-create-a-new-declaration-node)
- [71: How do you insert a node before another node?](#71-how-do-you-insert-a-node-before-another-node)
- [72: What is the difference between replaceWith and remove?](#72-what-is-the-difference-between-replacewith-and-remove)
- [73: How do you clone a node before changing it?](#73-how-do-you-clone-a-node-before-changing-it)
- [74: How do you give a plugin default options?](#74-how-do-you-give-a-plugin-default-options)
- [75: How do you use Sass and PostCSS in the same build?](#75-how-do-you-use-sass-and-postcss-in-the-same-build)
- [76: What does the sourceMap option do in postcss-loader?](#76-what-does-the-sourcemap-option-do-in-postcss-loader)
- [77: Should you use postcss-nesting and postcss-preset-env together?](#77-should-you-use-postcss-nesting-and-postcss-preset-env-together)
- [78: How do you run a plugin only in production?](#78-how-do-you-run-a-plugin-only-in-production)
- [79: How can the PostCSS config read environment variables?](#79-how-can-the-postcss-config-read-environment-variables)
- [80: How do you remove unused CSS with PostCSS?](#80-how-do-you-remove-unused-css-with-postcss)
- [81: How do you pass a custom path resolver to postcss-import?](#81-how-do-you-pass-a-custom-path-resolver-to-postcss-import)
- [82: How do you use CSS Modules with PostCSS?](#82-how-do-you-use-css-modules-with-postcss)
- [83: What is a fallback for a custom property, and why add one?](#83-what-is-a-fallback-for-a-custom-property-and-why-add-one)
- [84: What does postcss-custom-media do?](#84-what-does-postcss-custom-media-do)
- [85: What does postcss-flexbugs-fixes do?](#85-what-does-postcss-flexbugs-fixes-do)
- [86: What does the Autoprefixer remove option do?](#86-what-does-the-autoprefixer-remove-option-do)
- [87: How do you use PostCSS with Next.js?](#87-how-do-you-use-postcss-with-nextjs)
- [88: How do you run PostCSS in an npm script?](#88-how-do-you-run-postcss-in-an-npm-script)
- [89: How do you make a build fail when a plugin reports a warning?](#89-how-do-you-make-a-build-fail-when-a-plugin-reports-a-warning)
- [90: How do you see which plugins run and in what order?](#90-how-do-you-see-which-plugins-run-and-in-what-order)
- [91: Why does PostCSS not find my config file?](#91-why-does-postcss-not-find-my-config-file)
- [92: Can you share one PostCSS config between several projects?](#92-can-you-share-one-postcss-config-between-several-projects)
- [93: What is the difference between postcss-cli and postcss-loader?](#93-what-is-the-difference-between-postcss-cli-and-postcss-loader)
- [94: How do you turn on source maps in Vite?](#94-how-do-you-turn-on-source-maps-in-vite)
- [95: Can PostCSS run in the browser?](#95-can-postcss-run-in-the-browser)
- [96: What does postcss-url do?](#96-what-does-postcss-url-do)
- [97: How do you share a PostCSS plugin you wrote with others?](#97-how-do-you-share-a-postcss-plugin-you-wrote-with-others)
- [98: How do you check the output of a plugin without a build?](#98-how-do-you-check-the-output-of-a-plugin-without-a-build)
- [99: When would you use the Autoprefixer grid option in a new project?](#99-when-would-you-use-the-autoprefixer-grid-option-in-a-new-project)
- [100: What is the most common cause of missing vendor prefixes?](#100-what-is-the-most-common-cause-of-missing-vendor-prefixes)

### Advanced Questions (101-150)

- [101: How does PostCSS turn text into a tree?](#101-how-does-postcss-turn-text-into-a-tree)
- [102: What does process return, and when does the work run?](#102-what-does-process-return-and-when-does-the-work-run)
- [103: How do async plugin hooks work in PostCSS 8?](#103-how-do-async-plugin-hooks-work-in-postcss-8)
- [104: What is a visitor object in PostCSS?](#104-what-is-a-visitor-object-in-postcss)
- [105: What are the Exit hooks, and when do you use them?](#105-what-are-the-exit-hooks-and-when-do-you-use-them)
- [106: What is the difference between Once and OnceExit?](#106-what-is-the-difference-between-once-and-onceexit)
- [107: How do you avoid an infinite loop when a plugin adds nodes?](#107-how-do-you-avoid-an-infinite-loop-when-a-plugin-adds-nodes)
- [108: What are raws, and why do they matter?](#108-what-are-raws-and-why-do-they-matter)
- [109: Why do formatting diffs appear after a plugin runs?](#109-why-do-formatting-diffs-appear-after-a-plugin-runs)
- [110: How does PostCSS create a source map?](#110-how-does-postcss-create-a-source-map)
- [111: Why do source maps break when a plugin creates new nodes?](#111-why-do-source-maps-break-when-a-plugin-creates-new-nodes)
- [112: What does the parser option do in process?](#112-what-does-the-parser-option-do-in-process)
- [113: What is the difference between the syntax, parser and stringifier options?](#113-what-is-the-difference-between-the-syntax-parser-and-stringifier-options)
- [114: How does postcss-import resolve a path in an import?](#114-how-does-postcss-import-resolve-a-path-in-an-import)
- [115: What is the risk of processing a large number of files in one step?](#115-what-is-the-risk-of-processing-a-large-number-of-files-in-one-step)
- [116: How do you cache PostCSS results in a custom build?](#116-how-do-you-cache-postcss-results-in-a-custom-build)
- [117: How do you find which plugin makes a build slow?](#117-how-do-you-find-which-plugin-makes-a-build-slow)
- [118: Why do Tailwind v4 projects often need fewer PostCSS plugins?](#118-why-do-tailwind-v4-projects-often-need-fewer-postcss-plugins)
- [119: When is Lightning CSS a better choice than PostCSS?](#119-when-is-lightning-css-a-better-choice-than-postcss)
- [120: When is PostCSS a better choice than Lightning CSS?](#120-when-is-postcss-a-better-choice-than-lightning-css)
- [121: What is the difference between Lightning CSS bundling and postcss-import?](#121-what-is-the-difference-between-lightning-css-bundling-and-postcss-import)
- [122: How does Sass compare with PostCSS for writing styles?](#122-how-does-sass-compare-with-postcss-for-writing-styles)
- [123: What is the difference between Sass and Lightning CSS?](#123-what-is-the-difference-between-sass-and-lightning-css)
- [124: How do you migrate a PostCSS 7 plugin to the PostCSS 8 plugin format?](#124-how-do-you-migrate-a-postcss-7-plugin-to-the-postcss-8-plugin-format)
- [125: Why do two copies of postcss in one project cause problems?](#125-why-do-two-copies-of-postcss-in-one-project-cause-problems)
- [126: Can PostCSS compile Sass?](#126-can-postcss-compile-sass)
- [127: What does PostCSS do that a Sass build step cannot?](#127-what-does-postcss-do-that-a-sass-build-step-cannot)
- [128: How do you handle a plugin that fails on one file in a batch build?](#128-how-do-you-handle-a-plugin-that-fails-on-one-file-in-a-batch-build)
- [129: How do you check that a plugin keeps the source map accurate?](#129-how-do-you-check-that-a-plugin-keeps-the-source-map-accurate)
- [130: What is a scenario where a minifier changes the meaning of the CSS?](#130-what-is-a-scenario-where-a-minifier-changes-the-meaning-of-the-css)
- [131: Why can merging media queries change the output?](#131-why-can-merging-media-queries-change-the-output)
- [132: How do you handle @layer rules in a PostCSS pipeline?](#132-how-do-you-handle-layer-rules-in-a-postcss-pipeline)
- [133: A build adds vendor prefixes, but the production CSS has none. What do you check?](#133-a-build-adds-vendor-prefixes-but-the-production-css-has-none-what-do-you-check)
- [134: Nested rules work in dev but not in an old browser in production. Why?](#134-nested-rules-work-in-dev-but-not-in-an-old-browser-in-production-why)
- [135: Tailwind classes are missing in the production build. What do you check?](#135-tailwind-classes-are-missing-in-the-production-build-what-do-you-check)
- [136: Can a PostCSS plugin run arbitrary code?](#136-can-a-postcss-plugin-run-arbitrary-code)
- [137: Why should you treat CSS from users as untrusted input?](#137-why-should-you-treat-css-from-users-as-untrusted-input)
- [138: How do you keep PostCSS security updates under control?](#138-how-do-you-keep-postcss-security-updates-under-control)
- [139: How would you write a plugin that turns design tokens into custom properties?](#139-how-would-you-write-a-plugin-that-turns-design-tokens-into-custom-properties)
- [140: A build time doubles after you add one plugin. How do you find the cause?](#140-a-build-time-doubles-after-you-add-one-plugin-how-do-you-find-the-cause)
- [141: Why should a plugin avoid replacing the whole tree?](#141-why-should-a-plugin-avoid-replacing-the-whole-tree)
- [142: How do you get the file path inside a plugin?](#142-how-do-you-get-the-file-path-inside-a-plugin)
- [143: How do you process a CSS string that has no file on disk?](#143-how-do-you-process-a-css-string-that-has-no-file-on-disk)
- [144: What is the difference between CSS Modules hashed names in dev and production?](#144-what-is-the-difference-between-css-modules-hashed-names-in-dev-and-production)
- [145: Can one plugin work in both Vite and webpack?](#145-can-one-plugin-work-in-both-vite-and-webpack)
- [146: When should you choose Once instead of Declaration hooks for performance?](#146-when-should-you-choose-once-instead-of-declaration-hooks-for-performance)
- [147: How do you test that a plugin keeps other CSS unchanged?](#147-how-do-you-test-that-a-plugin-keeps-other-css-unchanged)
- [148: How would you set up a PostCSS pipeline for a design system with several themes?](#148-how-would-you-set-up-a-postcss-pipeline-for-a-design-system-with-several-themes)
- [149: What are the trade-offs of putting all CSS through one large PostCSS pipeline?](#149-what-are-the-trade-offs-of-putting-all-css-through-one-large-postcss-pipeline)
- [150: How would you explain the PostCSS model to a new team member?](#150-how-would-you-explain-the-postcss-model-to-a-new-team-member)

---

# Easy Questions (1-50)

## 1: What is PostCSS?

PostCSS is a tool that reads CSS, turns it into a tree of nodes, runs your JavaScript plugins over that tree, and writes CSS back out. It does not add features on its own. The features come from plugins such as Autoprefixer, cssnano or postcss-preset-env.

## 2: Is PostCSS a CSS preprocessor like Sass?

Not in the usual sense. Sass has its own language with variables, mixins and nesting, and it compiles that language into CSS. PostCSS takes normal CSS as input and changes it with plugins. Many projects use both: Sass compiles first, then PostCSS adds prefixes and minifies the result.

## 3: How do you install PostCSS in a Node.js project?

Install the `postcss` package as a dev dependency with npm.

```bash
npm install --save-dev postcss
```

If you want the command line tool as well, install `postcss-cli` too.

## 4: How do you run PostCSS on a CSS string from Node.js?

Import `postcss`, pass it an array of plugins, then call `process` with the CSS. The call returns a promise that resolves to a result object.

```js
import postcss from "postcss";
import autoprefixer from "autoprefixer";

const css = "a { display: flex; }";

const result = await postcss([autoprefixer]).process(css, {
  from: "src/app.css",
  to: "dist/app.css",
});

console.log(result.css);
```

## 5: What is a PostCSS plugin?

A plugin is a function that returns an object with a name and a set of hook functions. PostCSS calls those hooks while it walks the tree. A plugin can read, add, change or remove nodes. Most plugins are published on npm and used by listing them in a config file.

## 6: What is the postcss.config.js file?

It is a config file that tells tools such as Vite, webpack and postcss-cli which plugins to run and with what options. The file exports an object with a `plugins` key.

```js
// postcss.config.js
export default {
  plugins: {
    autoprefixer: {},
    cssnano: {},
  },
};
```

## 7: What is the difference between the object form and the array form of the plugins setting?

The object form uses plugin names as keys and options as values. The array form takes plugin functions directly. The object form is easier to read in a config file and works with string names, which is why most projects use it. The array form is useful when you want to pass a plugin that you created in code.

```js
// Object form
export default {
  plugins: {
    'postcss-import': {},
    autoprefixer: { grid: true },
  },
};

// Array form
import autoprefixer from 'autoprefixer';

export default {
  plugins: [autoprefixer({ grid: true })],
};
```

## 8: What does Autoprefixer do?

Autoprefixer adds vendor prefixes such as `-webkit-` and `-moz-` to CSS properties, and it removes prefixes that are no longer needed. It reads your browser support list to decide which prefixes to add. You write standard CSS, and Autoprefixer handles the older browser details.

## 9: How do you add Autoprefixer to a project?

Install it and add it to the PostCSS plugin list.

```bash
npm install --save-dev autoprefixer
```

```js
// postcss.config.js
export default {
  plugins: {
    autoprefixer: {},
  },
};
```

## 10: What does cssnano do?

cssnano is a plugin that minifies CSS. It removes comments and whitespace, shortens values such as colors and zero units, and merges rules where it is safe. It is usually the last plugin in the list, so it works on the final CSS.

## 11: What is postcss-preset-env?

It is a plugin that turns modern CSS into CSS that older browsers can read. It bundles Autoprefixer and a set of feature plugins, such as nesting and custom media queries. You choose which features to use with the `stage` and `features` options.

## 12: What is postcss-import used for?

postcss-import inlines the files referenced by `@import` rules into one CSS output. This is useful when you split your styles into many small files. It should run first in the plugin list so the other plugins see the full CSS.

## 13: What is postcss-nesting?

postcss-nesting turns nested CSS rules into flat selectors. This lets you write nested rules in your source and ship CSS that browsers without native nesting support can read.

```css
/* Input */
.card {
  padding: 1rem;

  & .title {
    font-weight: 700;
  }
}

/* Output after postcss-nesting */
.card {
  padding: 1rem;
}

.card .title {
  font-weight: 700;
}
```

## 14: What is the browserslist setting and why does PostCSS need it?

Browserslist is a shared list of target browsers, written as a query such as `last 2 versions` or `defaults`. Autoprefixer, postcss-preset-env and other tools read it to decide which fixes to apply. You can put it in `package.json` or in a `.browserslistrc` file.

```json
{
  "browserslist": ["defaults", "not dead"]
}
```

## 15: What is an AST in PostCSS?

AST stands for abstract syntax tree. PostCSS parses CSS into a tree of objects, and each object is a node. Plugins walk this tree, read the nodes and change them. Working with the tree is safer than working with raw text, because you do not have to match strings or worry about where a rule ends.

## 16: What is the Root node?

The Root node is the top of the tree. It holds every other node in the file. Its children are usually rules, at-rules and comments. Most plugins start by looking at the Root node.

## 17: What is a Rule node?

A Rule node is a block with a selector and a list of declarations, such as `.button { color: red; }`. Its `selector` property holds the text before the braces. Its `nodes` property holds the declarations and any nested nodes inside the block.

## 18: What is a Declaration node?

A Declaration node is a single property and value pair, such as `color: red`. It has a `prop` property for the name and a `value` property for the value. Plugins often change the `value` of a declaration to rewrite a CSS feature.

## 19: What is an AtRule node?

An AtRule node is a statement that starts with `@`, such as `@media`, `@import` or `@font-face`. Its `name` property holds the word after the `@`, and its `params` property holds the text after the name. If it has a block, its children are in `nodes`.

## 20: What is a Comment node?

A Comment node is a CSS comment. Plugins can keep it, change it or remove it. cssnano removes most comments when it runs, while a source map plugin may need them to stay in place.

## 21: What does the from option do in process?

The `from` option tells PostCSS which file the CSS came from. It is used in error messages and in source maps. PostCSS 8 warns when you leave it out, so you should always pass it when you work with files.

## 22: What does the to option do in process?

The `to` option tells PostCSS where the output file will be written. PostCSS uses it to build correct links in the source map. If you do not need a source map, the option is still useful for clear messages.

## 23: What does the map option do?

The `map` option controls source maps. A source map links each line of the output CSS to the line in the source file it came from. Set `map: { inline: false }` to write a separate `.map` file, or `map: { inline: true }` to embed the map inside the CSS.

## 24: What is result.css?

It is the string of CSS that PostCSS produced after all plugins ran. You write this string to a file or pass it to the next tool in the build chain.

```js
import { writeFile } from "node:fs/promises";

await writeFile("dist/app.css", result.css);
```

## 25: What is result.root?

It is the root node of the tree after the plugins ran. You can read it if you need to inspect the result, but most code only needs `result.css`.

## 26: What is result.map?

It is the source map object created during processing. It is only set when source maps are turned on with the `map` option. You can write it to a file or convert it to a string.

## 27: What is result.warnings?

It is a method that returns the list of warnings that plugins added during processing. Plugins use warnings to report things such as unsupported syntax, without stopping the build.

```js
for (const warning of result.warnings()) {
  console.warn(warning.toString());
}
```

## 28: How do you run PostCSS from the command line?

Install `postcss-cli` and pass it the input file, the output file and the config location. The CLI reads `postcss.config.js` for the plugin list.

```bash
npx postcss src/app.css -o dist/app.css
```

## 29: Does PostCSS work with CSS that is not standard, such as SCSS?

Yes, but you need a different parser or syntax. PostCSS includes a standard CSS parser by default. Packages such as `postcss-scss` and `postcss-less` add parsers for SCSS and Less, and you pass them with the `syntax` option.

## 30: What is postcss-scss?

postcss-scss is a parser that understands SCSS syntax, including nested rules, variables and `//` comments. It lets PostCSS plugins work on SCSS files without compiling them first. It does not compile SCSS to CSS, so you still need Sass for that job.

## 31: What happens if the CSS has a syntax error?

PostCSS throws a `CssSyntaxError`. The error includes the file name, the line and the column of the problem. The build stops unless your tool catches the error and shows it.

## 32: What is CssSyntaxError?

It is the error class PostCSS throws when the input is not valid CSS. It has fields such as `line`, `column` and `file`, so you can point to the exact spot in the source.

## 33: How do you loop over every declaration in a stylesheet?

Use `root.walkDecls()`. It calls your function for each declaration in the tree, at any depth. You can pass a property name to limit the calls to one property.

```js
root.walkDecls("color", (decl) => {
  console.log(decl.value);
});
```

## 34: What is the difference between walk and each?

`each` only visits the direct children of a node. `walk` visits all nodes below it, including nested ones. Most plugins use `walk` or one of its helpers, such as `walkRules` or `walkDecls`, so they do not miss nested nodes.

## 35: How do you remove a declaration?

Call `remove()` on the declaration node. PostCSS takes it out of the tree, and it is not printed in the output.

```js
root.walkDecls("-webkit-appearance", (decl) => {
  decl.remove();
});
```

## 36: How do you change the value of a declaration?

Set the `value` property. PostCSS writes the new value when it prints the CSS.

```js
root.walkDecls("color", (decl) => {
  if (decl.value === "red") {
    decl.value = "crimson";
  }
});
```

## 37: What is a plugin hook?

A hook is a function named after a type of node or a stage of processing. PostCSS calls it when it reaches that node. Common hook names include `Once`, `Root`, `Rule`, `AtRule` and `Declaration`.

## 38: What is the Once hook?

`Once` runs one time for the whole file, after parsing and before the tree is printed. It receives the root node and the result object. Plugins that need the full tree at once, such as one that reads every rule before changing it, usually use `Once`.

## 39: How do you write a plugin that changes every declaration?

Return an object with a `postcssPlugin` name and a `Declaration` hook. The hook runs once for each declaration in the file.

```js
// plugins/no-important.js
module.exports = () => ({
  postcssPlugin: "no-important",
  Declaration(decl) {
    if (decl.important) {
      decl.important = false;
    }
  },
});

module.exports.postcss = true;
```

## 40: Why does a plugin need the postcssPlugin name?

PostCSS uses the name in warning messages, so it tells you which plugin reported a problem. It must be a string. Pick a name that matches the plugin, and keep it unique so warnings are easy to trace.

## 41: Why does the plugin file set postcss to true?

Setting `module.exports.postcss = true` tells PostCSS that the export is a plugin creator, not a plain function. PostCSS 8 checks for this flag, so you should set it on every plugin you write.

## 42: Does Vite need extra setup to use PostCSS?

No. Vite reads `postcss.config.js` automatically when it finds the file in the project root. You can also set the plugins inline in the `css.postcss` option of `vite.config.js`.

## 43: Does webpack need extra setup to use PostCSS?

Yes. You add `postcss-loader` to the loader chain for CSS, placed after `css-loader` and before any Sass loader.

```js
// webpack.config.js (rule for CSS)
module.exports = {
  module: {
    rules: [
      {
        test: /\.css$/,
        use: ["style-loader", "css-loader", "postcss-loader"],
      },
    ],
  },
};
```

## 44: How does Tailwind CSS use PostCSS?

Tailwind v4 provides its own PostCSS plugin in the `@tailwindcss/postcss` package. You add it to the plugin list and then import Tailwind in your CSS with `@import "tailwindcss";`. For Vite projects, Tailwind also offers a Vite plugin that you can use instead.

```js
// postcss.config.js
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

## 45: What are vendor prefixes?

Vendor prefixes are names such as `-webkit-`, `-moz-` and `-ms-` added in front of a CSS property or value. Browsers used them for features that were not yet standard. Autoprefixer adds the ones your browser targets still need.

## 46: What is Lightning CSS?

Lightning CSS is a CSS parser, transformer and minifier written in Rust, with a JavaScript package. It can prefix, minify, bundle `@import` files and lower modern syntax for older browsers. Unlike PostCSS, it does not use a plugin system, so you choose from its built-in transforms.

## 47: What is stylelint and how is it different from PostCSS?

stylelint checks CSS for problems and style rules, such as unknown properties or a wrong order of declarations. It reports problems but does not change the output. PostCSS changes the CSS. Many projects use both, and stylelint is often built on PostCSS.

## 48: What is the stage option in postcss-preset-env?

The stage option sets how far along a CSS feature must be before postcss-preset-env turns it on. The stages run from 0 (experimental) to 4 (stable). The default is 2, which includes features that are close to standard. You can also turn single features on or off with the `features` option.

## 49: What does the features option do in postcss-preset-env?

The `features` option lets you turn on or off specific features by name, with a value of `true` or `false`. It takes priority over the stage setting for those features. Use it when you want one newer feature without enabling a whole stage.

```js
export default {
  plugins: {
    "postcss-preset-env": {
      stage: 3,
      features: {
        "nesting-rules": true,
      },
    },
  },
};
```

## 50: What is the difference between PostCSS and a bundler?

A bundler such as webpack or Vite reads your modules, follows imports and writes output files. PostCSS works on the CSS text inside those files. A bundler often calls PostCSS as one of its steps.

# Moderate Questions (51-100)

## 51: How do you set up a postcss.config.js file with several plugins?

List each plugin as a key under `plugins`, and give each one an options object, even if it is empty. The keys are run in the order you list them.

```js
// postcss.config.js
export default {
  plugins: {
    "postcss-import": {},
    "postcss-nesting": {},
    autoprefixer: {},
    cssnano: {},
  },
};
```

## 52: Why does the order of plugins matter?

Each plugin changes the tree that the next plugin receives. If a plugin that inlines imports runs after a minifier, the minifier has already run on the partial file. Put plugins that add or merge input first, prefixing and feature plugins next, and minifiers last.

## 53: Where should postcss-import go in the plugin list?

It should come first. Other plugins need to see the full CSS, including the files pulled in by `@import`. If it runs later, rules from the imported files may skip the transforms.

## 54: Why should cssnano be the last plugin?

cssnano shortens and merges the CSS. If a plugin runs after it, that plugin may see values that have already been changed or merged, and the output can be hard to read or wrong. Last in the list means it sees the final CSS.

## 55: How do you pass options to Autoprefixer?

Give the options object a value in the config. Autoprefixer accepts options such as `grid` and `remove`.

```js
export default {
  plugins: {
    autoprefixer: {
      grid: "autoplace",
    },
  },
};
```

## 56: What does the grid option in Autoprefixer do?

It controls whether Autoprefixer adds prefixes for the old `-ms-` grid properties. Setting `grid: 'autoplace'` turns on the prefixes and also handles the automatic placement case. Leave it off if you do not need IE-era grid support.

## 57: How do you turn off one feature in postcss-preset-env?

Set that feature to `false` in the `features` option. The rest of the stage keeps working.

```js
export default {
  plugins: {
    "postcss-preset-env": {
      stage: 2,
      features: {
        "nesting-rules": false,
      },
    },
  },
};
```

## 58: How do you check which browsers a browserslist query covers?

Run the `browserslist` command with the query. It prints the list of browser versions that match, which helps you check the result before you build.

```bash
npx browserslist "last 2 versions, not dead"
```

## 59: Why would you use postcss-preset-env and autoprefixer together?

You usually should not. postcss-preset-env already includes Autoprefixer and reads the same browserslist setting. If you need custom Autoprefixer options, pass them through the `autoprefixer` key of postcss-preset-env instead of listing Autoprefixer as a separate plugin.

```js
export default {
  plugins: {
    "postcss-preset-env": {
      autoprefixer: { grid: true },
    },
  },
};
```

## 60: How do you configure the cssnano preset?

Pass the preset name in the options of the `cssnano` plugin. The default preset is safe for most projects. Advanced presets remove more code, but they may change output in ways you need to test.

```js
export default {
  plugins: {
    cssnano: {
      preset: "default",
    },
  },
};
```

## 61: How do you set PostCSS plugins inside vite.config.js instead of a separate file?

Put the plugins in the `css.postcss` option. Vite uses this object in place of the config file.

```js
// vite.config.js
import { defineConfig } from "vite";
import autoprefixer from "autoprefixer";

export default defineConfig({
  css: {
    postcss: {
      plugins: [autoprefixer()],
    },
  },
});
```

## 62: How do you use Lightning CSS in Vite instead of PostCSS?

Set `css.transformer` to `'lightningcss'`. Vite then uses Lightning CSS to process CSS. You can also pass Lightning CSS options through `css.lightningcss`. Note that PostCSS plugins do not run in this mode.

```js
// vite.config.js
import { defineConfig } from "vite";

export default defineConfig({
  css: {
    transformer: "lightningcss",
  },
});
```

## 63: How do you use Tailwind v4 in a Vite project without PostCSS?

Install `@tailwindcss/vite` and add it to the Vite plugins list. Tailwind then runs inside Vite and you do not need a PostCSS config for it. Import Tailwind in your CSS with `@import "tailwindcss";`.

```js
// vite.config.js
import { defineConfig } from "vite";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [tailwindcss()],
});
```

## 64: How do you run PostCSS on many files from a Node.js script?

Find the files with a glob or a directory walk, read each one, run `process` on its text, and write the output. Use `Promise.all` in small batches, so you do not open too many files at once.

```js
import { readFile, writeFile, mkdir } from "node:fs/promises";
import { dirname, join } from "node:path";
import postcss from "postcss";
import autoprefixer from "autoprefixer";

async function build(file, outDir) {
  const css = await readFile(file, "utf8");
  const target = join(outDir, file.split("/").pop());
  const result = await postcss([autoprefixer]).process(css, {
    from: file,
    to: target,
  });
  await mkdir(dirname(target), { recursive: true });
  await writeFile(target, result.css);
}
```

## 65: How do you add a new rule with a plugin?

Create a rule node with `postcss.rule()` and add it with `append()` to the root or to another node. Pass the selector and set the declarations inside the rule. Use `postcss.decl()` for each declaration.

```js
import postcss from "postcss";

export default () => ({
  postcssPlugin: "add-focus-rule",
  Once(root) {
    const rule = postcss.rule({ selector: ":focus-visible" });
    rule.append(postcss.decl({ prop: "outline", value: "2px solid" }));
    root.append(rule);
  },
});
```

## 66: How do you add a declaration to every rule?

Use a `Rule` hook and call `append()` on the rule. Check first that the declaration is not already there, so you do not add it twice.

```js
export default () => ({
  postcssPlugin: "add-box-sizing",
  Rule(rule) {
    const has = rule.some(
      (node) => node.type === "decl" && node.prop === "box-sizing",
    );
    if (!has) {
      rule.append({ prop: "box-sizing", value: "border-box" });
    }
  },
});
```

## 67: How do you use a source line number in a plugin error?

Each node has a `source` property with the start position. Calling `decl.error()` builds an error that already includes the file, line and column of that node, so the user can find the problem in the original file. You can also read `node.source.start.line` yourself if you need the number in a custom message.

```js
Declaration(decl) {
  if (decl.prop === 'float') {
    throw decl.error('Use flexbox or grid instead of float', { word: 'float' });
  }
}
```

## 68: How do you emit a warning from a plugin without stopping the build?

Call `decl.warn()` or `rule.warn()` with the result object and a message. The warning is added to `result.messages`, and the build keeps going.

```js
export default () => ({
  postcssPlugin: "warn-float",
  Declaration(decl, { result }) {
    if (decl.prop === "float") {
      decl.warn(result, "float is hard to maintain, consider flex or grid");
    }
  },
});
```

## 69: How do you test a PostCSS plugin?

Run the plugin on a small CSS string and compare the output with the expected string. Test plugins with a Node.js test runner, such as `node:test`, so you do not need extra packages.

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import postcss from "postcss";
import removeImportant from "./plugins/no-important.js";

test("removes !important", async () => {
  const result = await postcss([removeImportant]).process(
    "a { color: red !important; }",
    {
      from: undefined,
    },
  );
  assert.equal(result.css, "a { color: red; }");
});
```

## 70: How do you create a new declaration node?

Call `postcss.decl()` with an object that has `prop` and `value`. You can then add it to a rule with `append()` or insert it with `before()` or `after()`.

```js
const decl = postcss.decl({ prop: "color", value: "black" });
rule.append(decl);
```

## 71: How do you insert a node before another node?

Use `before()` on the node you want to place next to. It inserts the new node just before it in the same parent.

```js
root.walkDecls("display", (decl) => {
  decl.before({ prop: "display", value: "block" });
});
```

## 72: What is the difference between replaceWith and remove?

`remove()` takes the node out of the tree and leaves nothing in its place. `replaceWith()` puts one or more new nodes in the same spot. Use `replaceWith()` when the new node should take the old node's place in the output.

## 73: How do you clone a node before changing it?

Call `clone()` on the node. It returns a copy that you can change without touching the original. Use `cloneBefore()` to put the copy directly above the original.

```js
root.walkRules(".card", (rule) => {
  const copy = rule.cloneBefore({ selector: ".card-compact" });
  copy.walkDecls("padding", (decl) => {
    decl.value = "0.5rem";
  });
});
```

## 74: How do you give a plugin default options?

Use default parameters in the plugin function. Merge the user's options with the defaults so the plugin works with no config.

```js
const replaceValue = (opts = {}) => {
  const prop = opts.prop ?? "color";
  return {
    postcssPlugin: "replace-value",
    Declaration(decl) {
      if (decl.prop === prop && decl.value === "red") {
        decl.value = "crimson";
      }
    },
  };
};
replaceValue.postcss = true;

export default replaceValue;
```

## 75: How do you use Sass and PostCSS in the same build?

Compile the Sass files to CSS first, then pass the result to PostCSS. In webpack, put `sass-loader` after `postcss-loader` in the loader chain, so Sass runs first and PostCSS runs on its output. Vite does the same order by default.

## 76: What does the sourceMap option do in postcss-loader?

It turns on source maps for the CSS that postcss-loader outputs. Set it to `true` in webpack and make sure `css-loader` also has source maps on. Without both, the browser dev tools cannot point back to your original files.

```js
{
  loader: 'postcss-loader',
  options: { sourceMap: true },
}
```

## 77: Should you use postcss-nesting and postcss-preset-env together?

No. postcss-preset-env already includes the nesting feature, so listing postcss-nesting too can apply the same transform twice. Turn nesting on through the `features` option of postcss-preset-env, or use postcss-nesting on its own without the preset.

## 78: How do you run a plugin only in production?

Read the environment inside the config file and build the plugin list from it. Set `NODE_ENV` in your build script, or check what your bundler exposes to the config file, since tools do not all handle it the same way.

```js
const isProd = process.env.NODE_ENV === "production";

export default {
  plugins: {
    autoprefixer: {},
    ...(isProd ? { cssnano: {} } : {}),
  },
};
```

## 79: How can the PostCSS config read environment variables?

The config file is normal JavaScript, so it can read `process.env` and any value you set with a tool such as `dotenv`. Keep secret values out of CSS output, since anything a plugin writes can end up in a public file.

## 80: How do you remove unused CSS with PostCSS?

Use a PurgeCSS plugin for PostCSS. It reads your HTML or JavaScript files, collects the class names you use, and removes the CSS rules that do not match. Tailwind v4 already removes unused utilities by scanning your source files, so you do not need PurgeCSS for it.

## 81: How do you pass a custom path resolver to postcss-import?

Use the `resolve` option. It is a function that receives the import path and the file that contains it, and returns the real path on disk. This is how you support aliases such as `~` or `@styles`.

```js
export default {
  plugins: {
    "postcss-import": {
      resolve(id, basedir) {
        if (id.startsWith("@styles/")) {
          return id.replace("@styles/", "src/styles/");
        }
        return id;
      },
    },
  },
};
```

## 82: How do you use CSS Modules with PostCSS?

CSS Modules are handled by the bundler. Vite supports them by file name, such as `*.module.css`, with no extra plugin. In webpack, use `css-loader` with the `modules` option. The `postcss-modules` plugin does the same job inside PostCSS, but most projects do not need it.

## 83: What is a fallback for a custom property, and why add one?

A fallback is a plain value placed before a `var()` declaration. Browsers that do not support custom properties skip the second line and use the first one. postcss-preset-env can add these fallbacks for you when the `custom-properties` feature is on.

```css
.button {
  color: #1d4ed8;
  color: var(--brand-color, #1d4ed8);
}
```

## 84: What does postcss-custom-media do?

It lets you define named media queries with `@custom-media` and use them in other rules. Browsers do not support named media queries everywhere, so the plugin replaces each name with the normal `@media` condition when it builds the CSS.

```css
@custom-media --phone (max-width: 640px);

@media (--phone) {
  .nav {
    display: none;
  }
}
```

## 85: What does postcss-flexbugs-fixes do?

It adds small CSS changes that fix known flexbox bugs in older browsers. It is a small plugin that is often placed near Autoprefixer. Check whether your browser list still needs these fixes before you add it.

## 86: What does the Autoprefixer remove option do?

By default Autoprefixer removes outdated prefixes it finds in your CSS. Setting `remove: false` keeps them in place and only adds new ones. Use it when you have old prefixes that you want to keep for a specific reason.

```js
export default {
  plugins: {
    autoprefixer: { remove: false },
  },
};
```

## 87: How do you use PostCSS with Next.js?

Next.js reads `postcss.config.js` or `postcss.config.mjs` from the project root, and it runs the plugins you list. For Tailwind v4, the file usually has the `@tailwindcss/postcss` entry. Next.js also has its own CSS support, so check its docs before you add extra plugins.

## 88: How do you run PostCSS in an npm script?

Add the CLI call to the `scripts` section of `package.json`. The npm script can read the config file, so the build and the lint step use the same rules.

```json
{
  "scripts": {
    "css:build": "postcss src/app.css -o dist/app.css"
  }
}
```

## 89: How do you make a build fail when a plugin reports a warning?

Check `result.messages` after processing. If the list contains a warning you care about, throw an error to stop the build. This is a choice you make in your own build script, since PostCSS does not stop on warnings by default.

```js
const warnings = result.warnings();
if (warnings.length > 0) {
  throw new Error(warnings.map(String).join("\n"));
}
```

## 90: How do you see which plugins run and in what order?

Print the plugin names as they run. Each plugin object has a `postcssPlugin` name, so you can log it from a `Once` hook or read the list you passed to `postcss()`. Logging is the fastest check when a plugin seems to be skipped.

## 91: Why does PostCSS not find my config file?

PostCSS-aware tools look for the config in the project root or the folder you run the command from. A config file in a subfolder is not found. Also check the file name, since the tool expects `postcss.config.js`, `.mjs` or `.cjs` depending on the tool and module type.

## 92: Can you share one PostCSS config between several projects?

Yes. Put the config in a package and export the plugin object from it. Each project then imports it in its own `postcss.config.js`. Keep the plugin versions in that package, so all projects update together.

```js
// postcss.config.js in a project
import sharedConfig from "@acme/postcss-config";

export default sharedConfig;
```

## 93: What is the difference between postcss-cli and postcss-loader?

postcss-cli runs PostCSS from the command line on files you name, and it writes files to disk. postcss-loader runs PostCSS inside webpack, on CSS that webpack has already found through imports. Both read the same config file, so your plugin list stays the same.

## 94: How do you turn on source maps in Vite?

Vite creates CSS source maps during development when `css.devSourcemap` is true. For production builds, set `build.sourcemap` in `vite.config.js`. PostCSS plugins must keep the source positions of the nodes, or the map will point at the wrong lines.

```js
// vite.config.js
export default {
  css: {
    devSourcemap: true,
  },
};
```

## 95: Can PostCSS run in the browser?

Yes, the core `postcss` package can run in a browser through a bundler. This is useful for live previews or editors. Plugins that read the file system, such as postcss-import, do not work in the browser unless you give them a custom resolver.

## 96: What does postcss-url do?

It rewrites `url()` values in CSS. Common uses are copying assets to a new folder, adding a base path or inlining small files as data URLs. Check the plugin's options, since each mode works differently and the default behavior may not match your build.

## 97: How do you share a PostCSS plugin you wrote with others?

Publish it as a package with a main entry that exports the plugin creator. Set the `postcss` flag on the creator, and list `postcss` as a peer dependency with a version range. Include a test file and a short README that shows the config.

## 98: How do you check the output of a plugin without a build?

Write a short Node.js script that reads a sample CSS file, runs the plugin and prints the result. This is faster than a full build, and you can see the output in the terminal.

```js
import { readFile } from "node:fs/promises";
import postcss from "postcss";
import myPlugin from "./plugins/my-plugin.js";

const css = await readFile("samples/input.css", "utf8");
const result = await postcss([myPlugin()]).process(css, {
  from: "samples/input.css",
});
console.log(result.css);
```

## 99: When would you use the Autoprefixer grid option in a new project?

Rarely. Modern browsers support standard grid without old `-ms-` prefixes, so most projects do not need the grid option. Turn it on only if your browser list still includes browsers that need the old grid syntax.

## 100: What is the most common cause of missing vendor prefixes?

Usually the browser list is too narrow, so Autoprefixer decides that the prefix is not needed. Other causes are a plugin order problem, a config file that is never loaded, or a tool that runs a different PostCSS config than you expect. Check the browserslist output first.

# Advanced Questions (101-150)

## 101: How does PostCSS turn text into a tree?

PostCSS first runs a tokenizer that splits the CSS into tokens such as words, strings, brackets and semicolons. The parser then reads those tokens and builds nodes: `Root`, `Rule`, `AtRule`, `Declaration` and `Comment`. Each node keeps the source position, so later steps can point back to the original text.

## 102: What does process return, and when does the work run?

`process` returns a `LazyResult`, which is a promise-like object. The plugins run when you `await` it, call `then` on it, or read `.css` or `.root` from it. Synchronous plugins can finish during the read, but async plugins need you to await the result, so always use `await` in new code.

## 103: How do async plugin hooks work in PostCSS 8?

A hook can return a promise, and PostCSS waits for it before it moves on. This is most useful in `Once` or `OnceExit`, where a plugin may read a file or call a network service. Avoid async work inside `Declaration` hooks, since it runs many times and slows the build.

```js
export default () => ({
  postcssPlugin: "async-example",
  async Once(root) {
    const extra = await Promise.resolve("a { color: red; }");
    root.append(extra);
  },
});
```

## 104: What is a visitor object in PostCSS?

A visitor object is the plugin's list of hook functions, keyed by node type. PostCSS calls each hook while it walks the tree. This pattern lets many plugins share one walk, instead of each plugin walking the tree on its own.

## 105: What are the Exit hooks, and when do you use them?

Exit hooks such as `RuleExit` and `DeclarationExit` run after PostCSS has finished the children of a node. Use them when a plugin must see the final state of a node's children, for example to count declarations after other plugins have changed them.

## 106: What is the difference between Once and OnceExit?

`Once` runs before the tree is walked, and `OnceExit` runs after every other hook has finished. Use `Once` to set things up, and `OnceExit` to check or change the final tree. A plugin that adds a rule in `Once` lets other plugins see it, but one in `OnceExit` may not be seen by them.

## 107: How do you avoid an infinite loop when a plugin adds nodes?

Mark the nodes you create, or store a flag on the plugin, and skip nodes that already have the mark. If a `Rule` hook appends a rule and that rule matches the same hook again, you can end up adding nodes forever.

```js
import postcss from "postcss";

const marked = new WeakSet();

export default () => ({
  postcssPlugin: "safe-add",
  Rule(rule) {
    if (marked.has(rule)) return;
    marked.add(rule);
    rule.after(postcss.rule({ selector: ".extra" }));
  },
});
```

## 108: What are raws, and why do they matter?

`raws` stores the formatting around a node, such as spaces, line breaks and semicolons. PostCSS uses it to print the CSS the same way it was written. When a plugin changes a node and the output looks different from the source, the raws are often the cause.

## 109: Why do formatting diffs appear after a plugin runs?

PostCSS keeps raws, but a plugin can change them or create new nodes without them. New nodes use default formatting, so the output can differ from the rest of the file. Copy the raws from a nearby node, or run a formatter after the build if the style of the output matters.

## 110: How does PostCSS create a source map?

Each node has a `source` property with the start and end positions in the input file. When PostCSS prints the output, it records which output line matches which input position. The mapping is written with the `source-map-js` package and returned as `result.map`.

## 111: Why do source maps break when a plugin creates new nodes?

A new node has no `source` value, so PostCSS cannot map it to the original file. Clone an existing node instead of creating a new one when the output should point back to the same place. Clones keep the source position of the node they came from.

## 112: What does the parser option do in process?

It replaces the default CSS parser. Use it when your input is not plain CSS, such as SCSS with `postcss-scss`. The parser turns the input text into the tree, so the plugins can read it in the same way.

## 113: What is the difference between the syntax, parser and stringifier options?

`syntax` is a single option that gives a parser and a stringifier together. `parser` replaces only the function that reads text into the tree. `stringifier` replaces only the function that prints the tree back to text. Most projects use `syntax` and do not set the other two.

## 114: How does postcss-import resolve a path in an import?

It takes the path in `@import`, combines it with the folder of the current file, and reads the file from disk. It can also look for packages in `node_modules`. The `resolve` option lets you change this, for example to use aliases or a virtual file system.

## 115: What is the risk of processing a large number of files in one step?

Each file is read into memory and turned into a full tree, so memory use grows with the size of the input. The problem is worse when you keep every result in an array. Process files in small groups, and write each result to disk before you start the next group.

## 116: How do you cache PostCSS results in a custom build?

Create a key from the file's content and the plugin options, such as a hash of both. If the key already exists in the cache, reuse the saved CSS. If you change the config or the plugin version, the key must change too, or the cache will return old output.

```js
import { createHash } from "node:crypto";

export function cacheKey(css, configText) {
  return createHash("sha256").update(css).update(configText).digest("hex");
}
```

## 117: How do you find which plugin makes a build slow?

Time each plugin separately. Wrap every plugin in a function that records the start and end time, and print the totals. A plugin that reads all rules in `Once` is often the slow one, since it walks the whole tree.

## 118: Why do Tailwind v4 projects often need fewer PostCSS plugins?

Tailwind v4 generates the utilities it needs from your source files, so you do not need a separate step for them. It also handles `@import` and vendor prefixes itself, so postcss-import and Autoprefixer are often not needed. Add those plugins only if the other CSS in your project still needs them.

## 119: When is Lightning CSS a better choice than PostCSS?

Lightning CSS is faster and has fewer moving parts. It is a good choice when the built-in transforms cover what you need, such as prefixing, minifying, bundling `@import` files and lowering modern syntax. It is also a good fit for projects that want one tool with no plugin setup.

## 120: When is PostCSS a better choice than Lightning CSS?

PostCSS is better when you need a custom transform or a plugin that does not exist in Lightning CSS. Its plugin system is open, so you can write your own rules and use the many community plugins. PostCSS also lets you control the order of each step in detail.

## 121: What is the difference between Lightning CSS bundling and postcss-import?

Both inline `@import` files. Lightning CSS does this as part of its own parse step, and you call its `bundle` function. postcss-import is a plugin, so it works with the other plugins in the chain and can use a custom resolver. Choose Lightning CSS for simple bundling and postcss-import when you need the plugin chain.

## 122: How does Sass compare with PostCSS for writing styles?

Sass is a language with its own syntax. It has variables, mixins, functions and a module system, and it compiles that code into CSS. PostCSS does not have a language of its own. It works on CSS that already exists, and it changes that CSS with plugins. Many projects use Sass for authoring and PostCSS for the output steps.

## 123: What is the difference between Sass and Lightning CSS?

Sass compiles its own language into CSS. Lightning CSS reads plain CSS and transforms it, but it does not compile Sass. If the project already uses Sass syntax, Lightning CSS can only run after Sass has compiled the files.

## 124: How do you migrate a PostCSS 7 plugin to the PostCSS 8 plugin format?

Replace the old `postcss.plugin(name, fn)` call with a function that returns an object. Put the name in `postcssPlugin`, move each visitor into the object, and set the `postcss` flag on the creator. Remove any code that used the old `Root` argument style, and test the plugin with the new `process` API.

```js
// PostCSS 7 style
const oldPlugin = postcss.plugin("old", () => (root) => {
  root.walkDecls(/* ... */);
});

// PostCSS 8 style
const newPlugin = () => ({
  postcssPlugin: "new",
  Once(root) {
    root.walkDecls(/* ... */);
  },
});
newPlugin.postcss = true;
```

## 125: Why do two copies of postcss in one project cause problems?

Each copy has its own classes for nodes and results. Code that checks a node with `instanceof` can fail when the node came from the other copy. Some plugins also refuse to run on a different version. Check with `npm ls postcss`, and fix the duplicates with a version range that matches all plugins.

## 126: Can PostCSS compile Sass?

No. PostCSS does not understand Sass variables, mixins or functions as code. It needs a compiler such as the `sass` package first. You can run `postcss-scss` as a parser to read the file, but that only helps plugins read the syntax; it does not compile it.

## 127: What does PostCSS do that a Sass build step cannot?

PostCSS runs plugins that change the final CSS, such as adding prefixes, removing unused rules or minifying. A Sass compiler produces the CSS, but it does not add prefixes based on browser support or change the output with your own rules. Using both gives you Sass for writing and PostCSS for the output.

## 128: How do you handle a plugin that fails on one file in a batch build?

Catch the error for each file, log the file name and the message, and keep going with the rest. Decide at the end whether one failure should fail the whole build. Silent failures are harder to find, so always print the file name with the error.

```js
for (const file of files) {
  try {
    await build(file);
  } catch (error) {
    console.error(`Failed: ${file}`, error.message);
    failed.push(file);
  }
}
```

## 129: How do you check that a plugin keeps the source map accurate?

Build a source map from a sample file, then look up a known position in the map with a library such as `source-map-js`. Check that the original line and column match what you expect. A test like this catches plugins that drop the node positions.

## 130: What is a scenario where a minifier changes the meaning of the CSS?

The cascade depends on the order of rules. If a minifier merges two rules or moves one across another, a rule with the same specificity can win or lose in a different way. Good minifiers avoid unsafe merges, but you should test pages that depend on exact override order.

## 131: Why can merging media queries change the output?

Two rules inside different media queries may look the same, but they apply in different conditions. If a tool merges them without care, the rule may apply in the wrong case. Plugins that sort or merge media queries should keep the original order for rules that override each other.

## 132: How do you handle @layer rules in a PostCSS pipeline?

Keep the `@layer` order in the output, since the order decides which layer wins. Most prefixing plugins leave `@layer` alone. Check the output after a minifier, because some tools may reorder blocks in a way that changes the layer order.

## 133: A build adds vendor prefixes, but the production CSS has none. What do you check?

Check that the production build loads the same config file as the dev build. Then check the browserslist setting used in production, because the production env can set a different target. Finally, look at the plugin order, since a minifier that runs before Autoprefixer can remove or merge values that the prefixer needed.

## 134: Nested rules work in dev but not in an old browser in production. Why?

The nesting plugin is probably not in the production plugin list, or a condition in the config leaves it out. Check that postcss-nesting or postcss-preset-env with nesting on runs in every build. Browsers that do not support native nesting need the flat output.

## 135: Tailwind classes are missing in the production build. What do you check?

With Tailwind v4, check that the source files that use the classes are in the scanned folders. If the classes come from a package or folder outside the project, add a `@source` directive in your CSS to include it. Also check that the CSS file with `@import "tailwindcss";` is loaded by the build.

## 136: Can a PostCSS plugin run arbitrary code?

Yes. A plugin is a JavaScript function, and the config file is also JavaScript. Any package in the plugin list runs with the same rights as your build script. Review new plugins before you add them, and keep their versions pinned in the lockfile.

## 137: Why should you treat CSS from users as untrusted input?

CSS can load URLs and use `@import` to pull in other files. If you process user-supplied CSS on a server, plugins such as postcss-import can read files from disk. Limit the input size, disable file imports, and run the processing in a sandbox if the CSS comes from outside.

## 138: How do you keep PostCSS security updates under control?

Pin the versions in the lockfile and run an audit command such as `npm audit` on each build. Read the release notes for PostCSS 8 patch releases, since some of them fix security issues in the parser. Update on a schedule, so the fixes reach the project without long delays.

## 139: How would you write a plugin that turns design tokens into custom properties?

Read the token file in `Once`, then append a `:root` rule with one custom property for each token. Keep the token names stable so other code can use them. Use `Once` and not `Declaration` hooks, since the rule is added only one time.

```js
import { readFile } from "node:fs/promises";
import postcss from "postcss";

export default (opts = {}) => ({
  postcssPlugin: "design-tokens",
  async Once(root) {
    const tokens = JSON.parse(await readFile(opts.file, "utf8"));
    const decls = Object.entries(tokens).map(([name, value]) =>
      postcss.decl({ prop: `--${name}`, value }),
    );
    const rule = postcss.rule({ selector: ":root" });
    rule.append(...decls);
    root.prepend(rule);
  },
});
```

## 140: A build time doubles after you add one plugin. How do you find the cause?

Time each plugin with and without the new one, to confirm where the change happens. If the new plugin walks the whole tree in `Once` and does heavy work, move the work into a single pass or limit it to the nodes that need changes. Check that no other plugin now runs twice on the same nodes.

## 141: Why should a plugin avoid replacing the whole tree?

Other plugins may hold references to nodes they expect to see. If a plugin replaces the root or many nodes, those references stop matching the tree, and the output can lose changes or throw errors. Change nodes in place when you can, and use `replaceWith` for single nodes.

## 142: How do you get the file path inside a plugin?

Read it from the result options. `result.opts.from` holds the `from` value you passed to `process`. Use it to resolve relative imports or to name a file in a warning.

```js
Once(root, { result }) {
  const file = result.opts.from;
  console.log('Processing', file);
}
```

## 143: How do you process a CSS string that has no file on disk?

Pass a name in `from`, even if the file does not exist. PostCSS uses the name for messages and source maps, and it does not read the file. If you leave `from` out, PostCSS warns that the source map may be wrong.

```js
const result = await postcss([autoprefixer]).process(cssText, {
  from: "virtual/inline.css",
  map: { inline: false },
});
```

## 144: What is the difference between CSS Modules hashed names in dev and production?

The bundler chooses the class name format for each mode. Dev builds often use readable names, while production builds use short hashed names. A plugin that reads class names must work with both formats, and any code that looks up a class name by text must read the name from the build output, not from the source file.

## 145: Can one plugin work in both Vite and webpack?

Yes, if it only uses the PostCSS API. The plugin receives CSS text and returns CSS text, so both bundlers can run it. Do not use bundler-specific APIs inside the plugin. Put any bundler code in a separate wrapper.

## 146: When should you choose Once instead of Declaration hooks for performance?

Use `Once` when the plugin needs the whole file or only needs to add one block, such as a set of tokens. Use `Declaration` when each declaration needs its own check. Declaration hooks run for every matching node, so a plugin that does heavy work there can be slow in a large file.

## 147: How do you test that a plugin keeps other CSS unchanged?

Run the plugin on a sample file that has many cases you do not want to change, and compare the output with the input. Keep that sample in your test suite. A plugin that changes only the target declarations passes, and a plugin that touches other rules fails.

## 148: How would you set up a PostCSS pipeline for a design system with several themes?

Keep one base file with the shared rules, and create a theme file for each theme that defines only the custom properties. Use a plugin to generate one `:root` block per theme, or a `[data-theme]` selector for each. Run the same pipeline for all themes, so prefixes, minification and nesting stay the same.

## 149: What are the trade-offs of putting all CSS through one large PostCSS pipeline?

One pipeline is simple to maintain and gives the same output everywhere. The cost is that every change runs the full chain, which can slow large projects. Split the pipeline when parts of the CSS never need some plugins, such as a third-party file that is already minified.

## 150: How would you explain the PostCSS model to a new team member?

PostCSS reads CSS into a tree, passes the tree through a list of plugins in order, and prints the result. Plugins change nodes through hooks such as `Declaration` or `Once`, and the config file lists them. Bundlers call PostCSS as one step, so the same config works in Vite, webpack and the CLI.
