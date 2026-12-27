# CSS Modules Interview Questions and Answers

_Last updated: December 9, 2026_

There are 150 questions here: 50 easy, 50 moderate and 50 advanced. The answers assume a modern build setup with css-loader 7, Vite 6 or later, and Next.js 15 or later. Where a feature depends on the browser or on a tool version, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What are CSS Modules?](#1-what-are-css-modules)
- [2: How do CSS Modules differ from plain CSS?](#2-how-do-css-modules-differ-from-plain-css)
- [3: What problem do CSS Modules solve?](#3-what-problem-do-css-modules-solve)
- [4: What file name do CSS Modules use?](#4-what-file-name-do-css-modules-use)
- [5: How do you import a CSS Module into JavaScript?](#5-how-do-you-import-a-css-module-into-javascript)
- [6: What does the imported object contain?](#6-what-does-the-imported-object-contain)
- [7: How do you use a class from a CSS Module in JSX?](#7-how-do-you-use-a-class-from-a-css-module-in-jsx)
- [8: What is local scoping in CSS Modules?](#8-what-is-local-scoping-in-css-modules)
- [9: What does class name hashing mean?](#9-what-does-class-name-hashing-mean)
- [10: Do class names stay the same in production builds?](#10-do-class-names-stay-the-same-in-production-builds)
- [11: Do CSS Modules need a special runtime library?](#11-do-css-modules-need-a-special-runtime-library)
- [12: Which tools support CSS Modules without extra setup?](#12-which-tools-support-css-modules-without-extra-setup)
- [13: Can you use kebab-case class names?](#13-can-you-use-kebab-case-class-names)
- [14: How do you use a class name with a dash in JavaScript?](#14-how-do-you-use-a-class-name-with-a-dash-in-javascript)
- [15: What is the composes keyword?](#15-what-is-the-composes-keyword)
- [16: Can CSS Modules style plain HTML elements?](#16-can-css-modules-style-plain-html-elements)
- [17: What happens if you read a class that does not exist?](#17-what-happens-if-you-read-a-class-that-does-not-exist)
- [18: Are CSS Modules global?](#18-are-css-modules-global)
- [19: How do you apply two classes to one element?](#19-how-do-you-apply-two-classes-to-one-element)
- [20: What does the clsx package do with CSS Modules?](#20-what-does-the-clsx-package-do-with-css-modules)
- [21: Can you use CSS Modules with TypeScript?](#21-can-you-use-css-modules-with-typescript)
- [22: What is the :global selector?](#22-what-is-the-global-selector)
- [23: What is the :local selector?](#23-what-is-the-local-selector)
- [24: Do CSS Modules support media queries?](#24-do-css-modules-support-media-queries)
- [25: Can a CSS Module use CSS custom properties?](#25-can-a-css-module-use-css-custom-properties)
- [26: What is a class name collision?](#26-what-is-a-class-name-collision)
- [27: Can you use IDs in CSS Modules?](#27-can-you-use-ids-in-css-modules)
- [28: Can you use the same CSS Module in two components?](#28-can-you-use-the-same-css-module-in-two-components)
- [29: What is the difference between a default import and a named import?](#29-what-is-the-difference-between-a-default-import-and-a-named-import)
- [30: Does importing a CSS Module twice add its CSS twice?](#30-does-importing-a-css-module-twice-add-its-css-twice)
- [31: Do CSS Modules work without a framework?](#31-do-css-modules-work-without-a-framework)
- [32: Can you combine a module class with a global class?](#32-can-you-combine-a-module-class-with-a-global-class)
- [33: Why does the class name look different in DevTools?](#33-why-does-the-class-name-look-different-in-devtools)
- [34: Can you use attribute selectors in a module?](#34-can-you-use-attribute-selectors-in-a-module)
- [35: Can you use pseudo classes such as :hover in a module?](#35-can-you-use-pseudo-classes-such-as-hover-in-a-module)
- [36: Can you use pseudo elements such as ::before in a module?](#36-can-you-use-pseudo-elements-such-as-before-in-a-module)
- [37: Does CSS Modules change how you write CSS syntax?](#37-does-css-modules-change-how-you-write-css-syntax)
- [38: What is the difference between a CSS Module and a plain CSS import?](#38-what-is-the-difference-between-a-css-module-and-a-plain-css-import)
- [39: Can you use @import inside a CSS Module?](#39-can-you-use-import-inside-a-css-module)
- [40: Do CSS Modules increase bundle size when a file is unused?](#40-do-css-modules-increase-bundle-size-when-a-file-is-unused)
- [41: Can you use @font-face in a CSS Module?](#41-can-you-use-font-face-in-a-css-module)
- [42: Are CSS Module class names valid JavaScript property names?](#42-are-css-module-class-names-valid-javascript-property-names)
- [43: Should every CSS file be a CSS Module?](#43-should-every-css-file-be-a-css-module)
- [44: Can you use CSS nesting in a module file?](#44-can-you-use-css-nesting-in-a-module-file)
- [45: Can you use @supports in a module?](#45-can-you-use-supports-in-a-module)
- [46: What role does the bundler play in CSS Modules?](#46-what-role-does-the-bundler-play-in-css-modules)
- [47: Do two modules with the same class name get the same hashed name?](#47-do-two-modules-with-the-same-class-name-get-the-same-hashed-name)
- [48: How do you style a child component from a parent?](#48-how-do-you-style-a-child-component-from-a-parent)
- [49: Can you use CSS Modules in a Node.js script without a bundler?](#49-can-you-use-css-modules-in-a-nodejs-script-without-a-bundler)
- [50: What is a good first step when a team adopts CSS Modules?](#50-what-is-a-good-first-step-when-a-team-adopts-css-modules)

### Moderate Questions (51-100)

- [51: How do you enable CSS Modules in webpack?](#51-how-do-you-enable-css-modules-in-webpack)
- [52: How does Vite handle CSS Modules?](#52-how-does-vite-handle-css-modules)
- [53: What is the difference between generateScopedName and localIdentName?](#53-what-is-the-difference-between-generatescopedname-and-localidentname)
- [54: What does exportLocalsConvention do?](#54-what-does-exportlocalsconvention-do)
- [55: What is namedExport in css-loader 7?](#55-what-is-namedexport-in-css-loader-7)
- [56: How do you use composes across files?](#56-how-do-you-use-composes-across-files)
- [57: What is the difference between composes and @apply?](#57-what-is-the-difference-between-composes-and-apply)
- [58: How do you use :global inside a nested selector?](#58-how-do-you-use-global-inside-a-nested-selector)
- [59: How do you write a :global block?](#59-how-do-you-write-a-global-block)
- [60: How do you use CSS variables for theming?](#60-how-do-you-use-css-variables-for-theming)
- [61: How do you switch themes with a data attribute?](#61-how-do-you-switch-themes-with-a-data-attribute)
- [62: How do you type CSS Modules in TypeScript?](#62-how-do-you-type-css-modules-in-typescript)
- [63: What does vite/client declare for module files?](#63-what-does-viteclient-declare-for-module-files)
- [64: What is a CSS module type generator?](#64-what-is-a-css-module-type-generator)
- [65: How do Next.js CSS Modules work?](#65-how-do-nextjs-css-modules-work)
- [66: Can you import global CSS in Next.js components?](#66-can-you-import-global-css-in-nextjs-components)
- [67: How do you use Sass with CSS Modules?](#67-how-do-you-use-sass-with-css-modules)
- [68: How do you share Sass variables between module files?](#68-how-do-you-share-sass-variables-between-module-files)
- [69: How do you use CSS Modules in Vue?](#69-how-do-you-use-css-modules-in-vue)
- [70: What is the difference between CSS Modules and Svelte scoped styles?](#70-what-is-the-difference-between-css-modules-and-svelte-scoped-styles)
- [71: How does CSS Modules compare with BEM?](#71-how-does-css-modules-compare-with-bem)
- [72: What naming convention works well with CSS Modules?](#72-what-naming-convention-works-well-with-css-modules)
- [73: How do you pass a class name as a prop?](#73-how-do-you-pass-a-class-name-as-a-prop)
- [74: How do you test components that import CSS Modules?](#74-how-do-you-test-components-that-import-css-modules)
- [75: Do CSS Modules work with Tailwind CSS?](#75-do-css-modules-work-with-tailwind-css)
- [76: How do you use CSS Modules with Storybook?](#76-how-do-you-use-css-modules-with-storybook)
- [77: How do you lazy load a CSS module?](#77-how-do-you-lazy-load-a-css-module)
- [78: How do you style a component library such as MUI or Radix?](#78-how-do-you-style-a-component-library-such-as-mui-or-radix)
- [79: How do you use CSS Modules with React portals?](#79-how-do-you-use-css-modules-with-react-portals)
- [80: How do you handle a class that a third-party library adds at runtime?](#80-how-do-you-handle-a-class-that-a-third-party-library-adds-at-runtime)
- [81: How do you migrate global CSS to modules one file at a time?](#81-how-do-you-migrate-global-css-to-modules-one-file-at-a-time)
- [82: How do you handle variants with a lookup object?](#82-how-do-you-handle-variants-with-a-lookup-object)
- [83: How do you use data attributes for state styles?](#83-how-do-you-use-data-attributes-for-state-styles)
- [84: How do you keep focus styles accessible in a module?](#84-how-do-you-keep-focus-styles-accessible-in-a-module)
- [85: How do you respect reduced motion in a module?](#85-how-do-you-respect-reduced-motion-in-a-module)
- [86: How do you use :is and :where in a module?](#86-how-do-you-use-is-and-where-in-a-module)
- [87: How do you keep class names short and readable?](#87-how-do-you-keep-class-names-short-and-readable)
- [88: How do you lint CSS Modules?](#88-how-do-you-lint-css-modules)
- [89: How do you test that a class is applied?](#89-how-do-you-test-that-a-class-is-applied)
- [90: How do you apply a global reset to a module-based app?](#90-how-do-you-apply-a-global-reset-to-a-module-based-app)
- [91: How do you handle error classes from a form library?](#91-how-do-you-handle-error-classes-from-a-form-library)
- [92: How do you handle responsive layouts with modules?](#92-how-do-you-handle-responsive-layouts-with-modules)
- [93: How do you keep a module small?](#93-how-do-you-keep-a-module-small)
- [94: How do you use CSS Modules in a monorepo?](#94-how-do-you-use-css-modules-in-a-monorepo)
- [95: How do you use composes with a shared tokens file?](#95-how-do-you-use-composes-with-a-shared-tokens-file)
- [96: How do you use nested CSS in a module?](#96-how-do-you-use-nested-css-in-a-module)
- [97: How do you debug styles in a module with source maps?](#97-how-do-you-debug-styles-in-a-module-with-source-maps)
- [98: How do you use CSS Modules with a shared design system package?](#98-how-do-you-use-css-modules-with-a-shared-design-system-package)
- [99: How do you avoid repeating breakpoints in modules?](#99-how-do-you-avoid-repeating-breakpoints-in-modules)
- [100: How do you migrate a whole project to CSS Modules?](#100-how-do-you-migrate-a-whole-project-to-css-modules)

### Advanced Questions (101-150)

- [101: How are the hashes produced?](#101-how-are-the-hashes-produced)
- [102: Why are hashes stable across builds?](#102-why-are-hashes-stable-across-builds)
- [103: How do hashes affect caching?](#103-how-do-hashes-affect-caching)
- [104: How does the build tool handle composes?](#104-how-does-the-build-tool-handle-composes)
- [105: Does composes change the cascade order?](#105-does-composes-change-the-cascade-order)
- [106: How does specificity work when you compose classes?](#106-how-does-specificity-work-when-you-compose-classes)
- [107: How do CSS Modules interact with code splitting?](#107-how-do-css-modules-interact-with-code-splitting)
- [108: How do CSS Modules affect critical CSS?](#108-how-do-css-modules-affect-critical-css)
- [109: What does the exports object from css-loader contain?](#109-what-does-the-exports-object-from-css-loader-contain)
- [110: How does postcss-modules work under the hood?](#110-how-does-postcss-modules-work-under-the-hood)
- [111: What is ICSS?](#111-what-is-icss)
- [112: What are CSS Module values?](#112-what-are-css-module-values)
- [113: How do CSS Modules compare with CSS-in-JS for runtime cost?](#113-how-do-css-modules-compare-with-css-in-js-for-runtime-cost)
- [114: Why are CSS Modules not always zero runtime?](#114-why-are-css-modules-not-always-zero-runtime)
- [115: How do CSS Modules work with React Server Components?](#115-how-do-css-modules-work-with-react-server-components)
- [116: How do you avoid hydration mismatches with class names?](#116-how-do-you-avoid-hydration-mismatches-with-class-names)
- [117: How do CSS Modules work with streaming SSR?](#117-how-do-css-modules-work-with-streaming-ssr)
- [118: How do you design theming with CSS Modules and custom properties?](#118-how-do-you-design-theming-with-css-modules-and-custom-properties)
- [119: How do you use @scope with CSS Modules?](#119-how-do-you-use-scope-with-css-modules)
- [120: How does native @scope compare with CSS Modules?](#120-how-does-native-scope-compare-with-css-modules)
- [121: What are CSS Module Scripts?](#121-what-are-css-module-scripts)
- [122: How do CSS Module Scripts differ from CSS Modules?](#122-how-do-css-module-scripts-differ-from-css-modules)
- [123: How do you ship a component library with CSS Modules?](#123-how-do-you-ship-a-component-library-with-css-modules)
- [124: How do you handle class name collisions between two libraries?](#124-how-do-you-handle-class-name-collisions-between-two-libraries)
- [125: How do CSS Modules help reduce CSS size?](#125-how-do-css-modules-help-reduce-css-size)
- [126: How do you keep CSS Modules consistent in a team?](#126-how-do-you-keep-css-modules-consistent-in-a-team)
- [127: How does hash length affect collisions?](#127-how-does-hash-length-affect-collisions)
- [128: Why do styles break after a deploy with a cached stylesheet?](#128-why-do-styles-break-after-a-deploy-with-a-cached-stylesheet)
- [129: A class works in development but not in production. Why?](#129-a-class-works-in-development-but-not-in-production-why)
- [130: What happens when composes points to a file that is not in the bundle?](#130-what-happens-when-composes-points-to-a-file-that-is-not-in-the-bundle)
- [131: How do you handle a page where global and module CSS are mixed?](#131-how-do-you-handle-a-page-where-global-and-module-css-are-mixed)
- [132: How do you debug a global leak from a global selector?](#132-how-do-you-debug-a-global-leak-from-a-global-selector)
- [133: How do CSS Modules work with Web Components?](#133-how-do-css-modules-work-with-web-components)
- [134: How do CSS Modules interact with cascade layers?](#134-how-do-css-modules-interact-with-cascade-layers)
- [135: How do CSS Modules work with container queries?](#135-how-do-css-modules-work-with-container-queries)
- [136: How would you handle dark mode with prefers-color-scheme?](#136-how-would-you-handle-dark-mode-with-prefers-color-scheme)
- [137: How do CSS Modules fit with micro-frontends?](#137-how-do-css-modules-fit-with-micro-frontends)
- [138: What are the trade-offs of CSS Modules compared with Tailwind for large teams?](#138-what-are-the-trade-offs-of-css-modules-compared-with-tailwind-for-large-teams)
- [139: How do CSS Modules handle keyframes?](#139-how-do-css-modules-handle-keyframes)
- [140: What happens if two modules define the same keyframes?](#140-what-happens-if-two-modules-define-the-same-keyframes)
- [141: How do you pick a naming pattern for production?](#141-how-do-you-pick-a-naming-pattern-for-production)
- [142: How do you share JavaScript values with CSS Modules?](#142-how-do-you-share-javascript-values-with-css-modules)
- [143: How do CSS Modules work with a design token pipeline?](#143-how-do-css-modules-work-with-a-design-token-pipeline)
- [144: How would you decide between CSS Modules and CSS-in-JS for a new project?](#144-how-would-you-decide-between-css-modules-and-css-in-js-for-a-new-project)
- [145: How do you measure whether CSS Modules solved a specificity problem?](#145-how-do-you-measure-whether-css-modules-solved-a-specificity-problem)
- [146: How would you structure styles for a large app with CSS Modules?](#146-how-would-you-structure-styles-for-a-large-app-with-css-modules)
- [147: How do you debug a composes rule that loses its styles?](#147-how-do-you-debug-a-composes-rule-that-loses-its-styles)
- [148: What is the risk of overriding third-party styles with high specificity?](#148-what-is-the-risk-of-overriding-third-party-styles-with-high-specificity)
- [149: How would you plan a migration from styled-components to CSS Modules?](#149-how-would-you-plan-a-migration-from-styled-components-to-css-modules)
- [150: How does a .module.css file become styles in the browser?](#150-how-does-a-modulecss-file-become-styles-in-the-browser)

---

# Easy Questions (1-50)

## 1: What are CSS Modules?

CSS Modules is a way to write normal CSS where class names are local to the file they are written in. A build tool rewrites each class name into a unique value, so two files can both have a `.button` class without clashing. You import the file into JavaScript and use the class names as values.

CSS Modules is not a new language. The CSS is still plain CSS, and the change happens at build time.

## 2: How do CSS Modules differ from plain CSS?

With plain CSS, every rule is global. A `.title` class in one file applies to every element with that class in the whole app. With CSS Modules, the class names in a module file are scoped to that file by default.

The file itself looks the same. The difference is in how the build tool handles class names and how you reference them in JavaScript.

## 3: What problem do CSS Modules solve?

Large apps often break because styles leak from one part of the app into another. Two developers pick the same class name, or a change to one component changes the look of a different page. CSS Modules remove most of these clashes without asking you to adopt a new styling library.

## 4: What file name do CSS Modules use?

Files that use CSS Modules end with `.module.css`. For example, `Button.module.css` is treated as a CSS Module. Sass users write `Button.module.scss` and Less users write `Button.module.less`.

The build tool only applies module behavior to files that match the pattern. Other `.css` files stay global.

## 5: How do you import a CSS Module into JavaScript?

You import it like any other module and give the import a name:

```jsx
import styles from "./Button.module.css";

export function Button() {
  return <button className={styles.primary}>Save</button>;
}
```

The import returns an object. Each key is a class name from the file, and each value is the hashed name the build tool made for it.

## 6: What does the imported object contain?

The object has one property for each class name in the CSS file. If the file has `.primary` and `.danger`, the object has `primary` and `danger` as keys. The values are strings such as `Button_primary__3xK9a`, and the exact format depends on your build settings.

Only classes appear in the object. Element selectors such as `button` do not create keys.

## 7: How do you use a class from a CSS Module in JSX?

Read the class from the imported object and pass it to `className`:

```jsx
import styles from "./Card.module.css";

export function Card({ title }) {
  return (
    <section className={styles.card}>
      <h2 className={styles.title}>{title}</h2>
    </section>
  );
}
```

Do not write the class as a plain string such as `className="card"`. That string is not the hashed name, so the rule will not apply.

## 8: What is local scoping in CSS Modules?

Local scoping means class names belong to the file where they are written. The build tool makes each name unique to that file, so `.title` in `Card.module.css` and `.title` in `Modal.module.css` become two different strings.

Because of this, you can use short, simple names without worrying about other parts of the app.

## 9: What does class name hashing mean?

Hashing means the build tool changes each class name into a longer, unique string. The string usually includes the file name, the original class name and a short hash. For example, `.card` might become `Card_card__a1b2c`.

The purpose is to keep names unique in the final CSS. You rarely need to know the exact output, because you read names from the imported object.

## 10: Do class names stay the same in production builds?

They can change between builds, but the change is controlled by your settings. Most setups use a short hash in production and a more readable pattern in development. Your code does not change, because it reads the names from the imported object.

Do not hard-code the hashed names in your code or in tests. Always read them from the import.

## 11: Do CSS Modules need a special runtime library?

No. The work happens at build time. The build tool reads the CSS, rewrites the class names and gives your code an object that maps the original names to the new ones. The browser receives normal CSS with the final class names.

This means CSS Modules add almost no cost at runtime.

## 12: Which tools support CSS Modules without extra setup?

Vite supports CSS Modules out of the box for files that end with `.module.css`, `.module.scss` and similar extensions. Next.js also supports them without extra configuration. Webpack needs css-loader, and you turn on modules in its options. Parcel and esbuild based setups can also handle them with the right options.

## 13: Can you use kebab-case class names?

Yes. A class such as `.card-title` is valid in CSS. Because a dash is not allowed in a JavaScript property name without quotes, you must read the value with bracket syntax:

```jsx
<h2 className={styles["card-title"]}>Title</h2>
```

Some build tools can convert names to camel case for you. That setting is covered later in this file.

## 14: How do you use a class name with a dash in JavaScript?

Use bracket notation. `styles.cardTitle` only works if the build converts the name to camel case. Without that setting, `styles['card-title']` is the correct way to read it.

Bracket notation works in every setup, so it is the safe choice when you are not sure which settings the project uses.

## 15: What is the composes keyword?

`composes` lets one class reuse the styles of another class. It is a CSS Modules feature, so it does not exist in plain CSS.

```css
.base {
  padding: 8px 16px;
  border-radius: 4px;
}

.primary {
  composes: base;
  background: navy;
  color: white;
}
```

In JavaScript, the object gets both `base` and `primary`. The `primary` value holds both class names, so you only need to apply `primary`.

## 16: Can CSS Modules style plain HTML elements?

Yes, but the selector must be part of a class rule. You can write `.card h2` or `.card button` in a module, because `.card` is local and the element part is just a plain selector. A bare element selector such as `h2 { ... }` still works and is not hashed, but it is global in effect because it does not belong to a class in the module.

Most teams avoid bare element selectors in modules, because they can leak across the app.

## 17: What happens if you read a class that does not exist?

You get `undefined`. In React, `className={undefined}` adds no class, so the element is unstyled and no error is thrown. This is a common source of bugs, because the code runs without any warning.

Check that the class name in JavaScript matches the one in the CSS file. Editor plugins and typed setups can catch these mistakes early.

## 18: Are CSS Modules global?

No. Only the class names are scoped. Element selectors, the `:root` pseudo class and anything wrapped in `:global` still behave like normal global CSS. If you write `body { margin: 0 }` in a module, it changes the body for the whole page.

## 19: How do you apply two classes to one element?

Pass a string with both names. You can use a template string or an array joined by a space:

```jsx
<button className={`${styles.button} ${styles.primary}`}>Save</button>
```

Many teams use the `clsx` package for this. It handles conditions and skips empty values.

## 20: What does the clsx package do with CSS Modules?

`clsx` builds a class string from a mix of strings, objects and arrays. It does not know about CSS Modules, but it works well with them because the values you pass are already the hashed names.

```jsx
import clsx from "clsx";
import styles from "./Button.module.css";

export function Button({ primary, disabled }) {
  return (
    <button
      className={clsx(styles.button, {
        [styles.primary]: primary,
        [styles.disabled]: disabled,
      })}
    >
      Save
    </button>
  );
}
```

## 21: Can you use CSS Modules with TypeScript?

Yes. TypeScript does not know what is inside a CSS file, so the import needs a type. Vite provides a type declaration for module files through `vite/client`, which makes the import compile. Without that declaration, you get an error that the module cannot be found.

Typed setups are covered later in this file. They give you autocomplete and catch wrong class names.

## 22: What is the :global selector?

`:global` tells the build tool to leave a selector unchanged. Any class written inside `:global` keeps its original name and is not hashed.

```css
:global(.toast-message) {
  font-size: 14px;
}
```

Use it when a third-party library adds class names to the page and you need to style them.

## 23: What is the :local selector?

`:local` does the opposite of `:global`. It marks a selector as scoped, so its class names are hashed. In CSS Modules, class names are local by default, so you rarely write `:local` yourself. You will see it most often in the `:local(.name)` form when you want to make one class local inside a block of global rules.

## 24: Do CSS Modules support media queries?

Yes. You can write `@media` inside a module file, and the class names inside the query are still hashed:

```css
.card {
  padding: 16px;
}

@media (min-width: 768px) {
  .card {
    padding: 32px;
  }
}
```

Both rules refer to the same hashed class, so the media query works as expected.

## 25: Can a CSS Module use CSS custom properties?

Yes. A module can read variables such as `var(--brand-color)`, and it can define variables on a class. Variables are not hashed, because they are not class names. This is a good way to let a theme change colors across many modules.

```css
.button {
  background: var(--brand-color, navy);
  color: white;
}
```

The variables themselves are set in a global stylesheet, often on `:root`.

## 26: What is a class name collision?

A collision happens when two rules share the same class name and one of them applies to elements that were meant for the other. In plain CSS, two files that both define `.title` will fight over the same elements. CSS Modules avoid this because each file's class names are rewritten to unique values.

## 27: Can you use IDs in CSS Modules?

Yes, but ID selectors are rarely a good idea. CSS Modules only rewrite class names, so an ID such as `#main` stays global and can clash with other parts of the page. Prefer classes in modules, and keep IDs for places where a link or a script needs a fixed target.

## 28: Can you use the same CSS Module in two components?

Yes. You can import the same file from two components and both get the same hashed names. The file is bundled once, so you do not pay for the CSS twice. This is a common way to share a small set of styles, although a shared file used in many places should usually be a `composes` target or a shared component.

## 29: What is the difference between a default import and a named import?

A default import gives you the whole object:

```js
import styles from "./Card.module.css";
```

A named import, which is available with newer css-loader settings, gives you each class as its own binding:

```js
import * as styles from "./Card.module.css";
```

Both forms read the same class names. The default import is the most common choice.

## 30: Does importing a CSS Module twice add its CSS twice?

No. The bundler resolves the file once and reuses the same module. Two imports of `Card.module.css` give you the same object, and the output has one copy of the rules. This is why it is safe to import a module in several places.

## 31: Do CSS Modules work without a framework?

Yes. A CSS Module is a build feature, not a React feature. You can import one in plain JavaScript with a bundler that supports modules, and then use the names to set `element.className`:

```js
import styles from "./panel.module.css";

const panel = document.createElement("div");
panel.className = styles.panel;
document.body.append(panel);
```

Frameworks only add a nicer way to read the names.

## 32: Can you combine a module class with a global class?

Yes. Some classes come from a library and are plain global names, while others come from a module. Put both in the `className` string:

```jsx
<div className={`toast ${styles.toast}`}>Saved</div>
```

The global class applies its rules as usual, and the module class adds your scoped rules.

## 33: Why does the class name look different in DevTools?

DevTools shows the final, hashed class name, such as `Card_title__a1b2c`. That is the name in the browser, so the CSS rule you see in the inspector matches it. To find the source, look at the file name in the rule's source link or check the module's generated name pattern.

## 34: Can you use attribute selectors in a module?

Yes. An attribute selector applies to the element, and the class before it is still hashed:

```css
.input[type="email"] {
  border-color: #888;
}
```

Attribute selectors are a good way to style state, such as `[aria-invalid='true']`, without adding an extra class.

## 35: Can you use pseudo classes such as :hover in a module?

Yes. Pseudo classes such as `:hover`, `:focus-visible` and `:disabled` work the same way as in plain CSS. They attach to the hashed class:

```css
.button:hover {
  background: #1a46b8;
}

.button:focus-visible {
  outline: 2px solid #1b4fd8;
}
```

Use `:focus-visible` for keyboard focus, so mouse users do not see an outline they do not need.

## 36: Can you use pseudo elements such as ::before in a module?

Yes. A pseudo element like `::before` is attached to a class and adds generated content. It works the same way inside a module:

```css
.required::after {
  content: " *";
  color: crimson;
}
```

Pseudo elements do not get their own class name, because they are not elements in the DOM.

## 37: Does CSS Modules change how you write CSS syntax?

No. The syntax is standard CSS. You can use selectors, custom properties, media queries and nesting the same way you do in a normal file. The only new things are the names you read in JavaScript and a few extra keywords such as `composes`, `:global` and `:export`.

## 38: What is the difference between a CSS Module and a plain CSS import?

A plain CSS import, such as `import './global.css';`, does not return an object. It only adds the styles to the page. A CSS Module import returns an object of class names, and the names are scoped to the file.

If you need only side effects, a plain import is fine. If you need the class names, use a module.

## 39: Can you use @import inside a CSS Module?

Yes, but the import is handled by the bundler, so the imported file's rules are included in the module. Avoid `@import` for large files, because it can slow the build and make the output harder to read. Many teams use `composes` or a shared global file instead.

## 40: Do CSS Modules increase bundle size when a file is unused?

No, when nothing imports the module, the bundler does not include its CSS. Unused modules are dropped from the output. This is one of the benefits of keeping styles next to components.

## 41: Can you use @font-face in a CSS Module?

You can, but font faces are global by nature. The font family name is not a class, so it is not hashed. Put `@font-face` rules in a global file, so the font is defined once for the whole app.

## 42: Are CSS Module class names valid JavaScript property names?

Most are. A name such as `button` or `cardTitle` works with dot notation. A name with a dash, such as `card-title`, needs bracket notation. Names that are reserved words in JavaScript, such as `default`, can cause problems with named exports, which the next questions explain.

## 43: Should every CSS file be a CSS Module?

No. Use modules for component styles, and keep global files for resets, fonts, tokens and base typography. Global files are useful when you want a rule to apply across the whole app. A mix of both is normal in most projects.

## 44: Can you use CSS nesting in a module file?

Yes. Native CSS nesting works in modern browsers, and most build tools pass it through. Nested rules still get scoped class names:

```css
.card {
  padding: 16px;

  & .title {
    font-weight: 600;
  }
}
```

Older build setups may need a PostCSS plugin to handle nesting, so check your tool's version.

## 45: Can you use @supports in a module?

Yes. `@supports` is a normal CSS rule, and it can wrap rules inside a module. This lets you add a feature only when the browser supports it:

```css
@supports (container-type: inline-size) {
  .wrapper {
    container-type: inline-size;
  }
}
```

## 46: What role does the bundler play in CSS Modules?

The bundler is the part that finds the module files, rewrites the class names and builds the object you import. It also outputs the final CSS and adds it to the page or to a separate file. Without a bundler, the names would not be rewritten, so the feature depends on your build tool.

## 47: Do two modules with the same class name get the same hashed name?

No. The hash includes the file path, so `.title` in `Card.module.css` and `.title` in `Modal.module.css` get different names. This is the main reason the feature works. The same class name in the same file always gets the same name in one build.

## 48: How do you style a child component from a parent?

Pass a class name down as a prop and apply it to the element in the child. Do not reach into the child's module from the parent. The child owns its markup, so it should decide where styles go:

```jsx
<Card className={styles.highlight} />
```

If you need to style many parts of the child, expose a few named class props or use CSS variables.

## 49: Can you use CSS Modules in a Node.js script without a bundler?

Not directly. Node does not know about `.module.css` imports, so the file would be loaded as text or fail to load. Run tests through a tool that handles CSS, such as Jest with a mock or Vitest. For server rendering, use a framework that handles CSS Modules for you.

## 50: What is a good first step when a team adopts CSS Modules?

Start with one small area of the app, such as a set of buttons or a card component. Move its styles into a `.module.css` file, update the imports and check the page. Once the pattern works, move the next area. This keeps the risk low and gives the team a reference for the rest of the migration.

---

# Moderate Questions (51-100)

## 51: How do you enable CSS Modules in webpack?

Install css-loader and add it to the rule for CSS. The `modules` option turns on the behavior for files that match your pattern:

```js
// webpack.config.js
module.exports = {
  module: {
    rules: [
      {
        test: /\.css$/,
        exclude: /\.module\.css$/,
        use: ["style-loader", "css-loader"],
      },
      {
        test: /\.module\.css$/,
        use: [
          "style-loader",
          {
            loader: "css-loader",
            options: {
              modules: {
                localIdentName: "[name]__[local]--[hash:base64:5]",
              },
            },
          },
        ],
      },
    ],
  },
};
```

This setup keeps normal global CSS separate from modules. In a real project you may replace `style-loader` with `MiniCssExtractPlugin.loader` for production builds.

## 52: How does Vite handle CSS Modules?

Vite detects files that end with `.module.css` and other module extensions. It applies the hashing automatically, so you do not need a plugin. You can change the naming and the key style through the `css.modules` option in `vite.config.js`:

```js
// vite.config.js
import { defineConfig } from "vite";

export default defineConfig({
  css: {
    modules: {
      localsConvention: "camelCaseOnly",
      generateScopedName: "[name]__[local]__[hash:5]",
    },
  },
});
```

The `localsConvention` option controls how class names become object keys. The `generateScopedName` option controls the final class name. Check the Vite docs for your version, because the option names have stayed stable but the defaults may change.

## 53: What is the difference between generateScopedName and localIdentName?

They do the same job in different tools. `localIdentName` is the css-loader option for webpack. `generateScopedName` is the Vite option for `css.modules`. Both accept a pattern with placeholders such as `[name]`, `[local]` and `[hash]`, and both control the final class name.

Use the option that matches your build tool. Mixing the two in one project does nothing, because each tool reads only its own setting.

## 54: What does exportLocalsConvention do?

It changes how the class names appear as keys in the imported object. For example, you can turn `.card-title` into `cardTitle`, so you can write `styles.cardTitle` in code.

```js
// webpack.config.js, css-loader options
modules: {
  exportLocalsConvention: 'camelCase',
},
```

With `camelCase`, the original name is still available. This lets you use `styles['card-title']` and `styles.cardTitle` in the same project.

## 55: What is namedExport in css-loader 7?

With css-loader 7, named exports are on by default when the `esModule` option is on. That means you can write a named import instead of a default import:

```js
import * as styles from "./Button.module.css";
```

If your code uses a default import, you can set `namedExport: false` in the css-loader options to get the older behavior. Check the css-loader changelog when you upgrade, because this change has caused broken imports in some projects.

## 56: How do you use composes across files?

`composes` can take a class from another file. You name the class and the file in the rule:

```css
/* Button.module.css */
.button {
  composes: base from "./shared.module.css";
  border: 0;
}
```

The build tool includes the other file in the output. Make sure the file is reachable from the import path. A wrong path usually causes a build error, but some setups fail silently, as covered in the advanced questions.

## 57: What is the difference between composes and @apply?

`composes` works at the class level in CSS Modules. It makes the object contain both class names, so the element gets both styles in the DOM.

`@apply` is a Tailwind feature. It copies utility rules into your own CSS rule at build time. The element still gets only one class name, and the rules are merged into it. Use `composes` when you want to share a class across modules. Use `@apply` when you already use Tailwind.

## 58: How do you use :global inside a nested selector?

Wrap only the part of the selector that should stay global:

```css
.card :global(.toast) {
  color: red;
}
```

The `.card` class is hashed, and `.toast` keeps its name. This rule applies to any `.toast` inside a `.card`, even when the toast comes from a library.

## 59: How do you write a :global block?

Some builds support a block form. You wrap a group of rules in `:global { ... }`:

```css
:global {
  .legacy-table {
    border-collapse: collapse;
  }
}
```

The block form is supported by some tools, not all. If your setup does not accept it, use `:global(.name)` for each selector. Check the documentation for your bundler.

## 60: How do you use CSS variables for theming?

Define the variables on a parent element, usually `:root` or a `[data-theme]` attribute. Then read them in your modules:

```css
/* theme.css, a normal global file */
:root {
  --color-text: #1b1b1f;
  --color-surface: #ffffff;
}

[data-theme="dark"] {
  --color-text: #f2f2f2;
  --color-surface: #121212;
}
```

```css
/* Card.module.css */
.card {
  color: var(--color-text);
  background: var(--color-surface);
}
```

Modules do not need to know about the theme. They read the variables, and the variables change when the theme changes.

## 61: How do you switch themes with a data attribute?

Set the attribute on the `html` element, and the matching variables apply to all modules below it:

```js
document.documentElement.dataset.theme = "dark";
```

Because the switch happens in CSS variables, you do not need to re-render components. This keeps theme changes fast and avoids putting theme logic in every component.

## 62: How do you type CSS Modules in TypeScript?

Vite's `vite/client` types give you a loose type, so any key is allowed. For stricter checks, generate a declaration file for each module. A common approach is a small `.d.ts` file next to each CSS module:

```ts
// Button.module.css.d.ts
declare const styles: {
  readonly button: string;
  readonly primary: string;
};

export default styles;
```

Generators such as `typed-css-modules` or `typescript-plugin-css-modules` can write these files for you. Once the types are in place, a typo such as `styles.primay` shows an error.

## 63: What does vite/client declare for module files?

The file `vite/client.d.ts` declares that every `*.module.css`, `*.module.scss` and similar import has the type `CSSModuleClasses`. That type is a read-only record of strings. It accepts any key, so TypeScript will not catch a wrong class name.

To get that check, you need a generator or a plugin that writes exact types for each module file.

## 64: What is a CSS module type generator?

A generator reads each module file, finds the class names, and writes a matching declaration file. It runs during development or as a separate step before the build. Because the generated types match the CSS file, the editor shows a list of class names and flags missing ones.

Keep the generator in your build pipeline, so the types stay in sync when someone adds or removes a class.

## 65: How do Next.js CSS Modules work?

Next.js supports `*.module.css` and `*.module.scss` files with no configuration. You import the file and read its classes, the same as in other setups:

```jsx
import styles from "./page.module.css";

export default function Page() {
  return <main className={styles.main}>Hello</main>;
}
```

Next.js also supports `composes` and `:global`. Sass modules need the `sass` package installed.

## 66: Can you import global CSS in Next.js components?

Global CSS files, such as a `globals.css` file, can only be imported in the root layout of the App Router. In the Pages Router, they can only be imported in `pages/_app`. This rule exists so the styles load in one place, which keeps the page order predictable.

Components should import `*.module.css` files instead, so their styles stay scoped.

## 67: How do you use Sass with CSS Modules?

Name the file `*.module.scss` and install the `sass` package. Inside the file you write Sass as usual, and the class names are still scoped:

```scss
// Card.module.scss
$radius: 8px;

.card {
  border-radius: $radius;

  &:hover {
    box-shadow: 0 2px 8px rgb(0 0 0 / 0.15);
  }
}
```

Use `@use` for shared variables, not `@import`, because `@import` is deprecated in Sass.

## 68: How do you share Sass variables between module files?

Put the shared values in a partial, such as `_tokens.scss`, and load it with `@use`:

```scss
// Card.module.scss
@use "tokens" as t;

.card {
  padding: t.$space-md;
}
```

The partial is not compiled by itself. Only the module file is compiled, and it pulls in the values it needs.

## 69: How do you use CSS Modules in Vue?

Vue single-file components support a `module` attribute on the `<style>` block. Vue then hashes the class names and gives your template a `$style` object:

```vue
<template>
  <button :class="$style.button">Save</button>
</template>

<style module>
.button {
  padding: 8px 12px;
}
</style>
```

You can also name the module, such as `<style module="classes">`, and read `classes` instead of `$style`.

## 70: What is the difference between CSS Modules and Svelte scoped styles?

Svelte scopes styles automatically. It adds a generated attribute to elements in the component and to the selectors that match them. You do not need a `.module.css` file or an import.

CSS Modules scope by class name and give you an object you read in JavaScript. Svelte scoping works without any imports, but it is tied to the component. CSS Modules work with any framework that can read an object.

## 71: How does CSS Modules compare with BEM?

BEM is a naming pattern. You write names such as `.card__title--active` by hand, so the names are unique by convention. CSS Modules solve the same clash problem with the build tool, so you can write short names like `.title` and `.active`.

BEM still works in plain global CSS, and it is useful when you need readable names across tools. CSS Modules are useful when you want the tool to guarantee uniqueness.

## 72: What naming convention works well with CSS Modules?

Use short, descriptive names in camel case or kebab case. Name classes after their role in the component, such as `.header`, `.title` and `.primary`. Avoid putting the component name in the class, because the file name already does that.

Be consistent across the project. If you mix `card-title` and `cardTitle`, the object keys get harder to predict.

## 73: How do you pass a class name as a prop?

Accept a `className` prop and join it with the module class:

```jsx
import clsx from "clsx";
import styles from "./Button.module.css";

export function Button({ className, children }) {
  return <button className={clsx(styles.button, className)}>{children}</button>;
}
```

The caller can then add its own class. The caller's class is a normal string, so it is global unless the caller also uses modules.

## 74: How do you test components that import CSS Modules?

Jest needs a mock for CSS files. A common choice is `identity-obj-proxy`, which returns the key name as the class value, so `styles.button` becomes the string `button`. This makes tests easy to read.

Vitest handles CSS through its own `css` option. By default it does not process styles, and the imports still work. Check the Vitest configuration for your version if you need the real class names in a test.

## 75: Do CSS Modules work with Tailwind CSS?

Yes. You can use Tailwind utilities in a module with `@apply`, and the module's class names are still hashed. This lets you keep Tailwind's design tokens and still scope your own classes.

```css
/* Button.module.css */
.button {
  @apply rounded px-4 py-2 font-medium;
}
```

Keep in mind that Tailwind utility class names in JSX are plain global classes. They are not hashed, so you only use `@apply` when you want scoped rules.

## 76: How do you use CSS Modules with Storybook?

Storybook uses the same bundler as your app, so module files work once the stories are built. If you use Storybook with Vite, the config reads the Vite settings and CSS Modules work with no extra steps. With webpack-based setups, make sure the stories use the same css-loader rule as the app.

## 77: How do you lazy load a CSS module?

Load a component with a dynamic import, and its module loads with it. The CSS is added to the page when the component loads:

```jsx
import { lazy } from "react";

const Chart = lazy(() => import("./Chart.jsx"));
```

`Chart.jsx` imports `Chart.module.css`, so the styles are split into a separate chunk along with the code.

## 78: How do you style a component library such as MUI or Radix?

Most libraries use their own class names or a styling API. Pass a `className` prop when the library allows it, and write your module rule as a plain class. If the library's class must be targeted, use `:global`:

```css
.panel :global(.MuiButton-root) {
  border-radius: 999px;
}
```

Use the library's theme or props for changes it supports, and keep `:global` for the rest.

## 79: How do you use CSS Modules with React portals?

A portal moves an element to another place in the DOM, such as `document.body`. A module class still works, because the class name is on the element and the stylesheet is global. The stylesheet is loaded by the bundler, so the portal does not need extra setup.

```jsx
import { createPortal } from "react-dom";
import styles from "./Modal.module.css";

export function Modal({ children }) {
  return createPortal(
    <div className={styles.overlay}>{children}</div>,
    document.body,
  );
}
```

## 80: How do you handle a class that a third-party library adds at runtime?

Libraries sometimes add class names to the DOM after your code runs, such as a toast or a tooltip. These names are not in your module, so you style them with `:global` in the module that owns the area:

```css
.notifications :global(.toast-enter) {
  opacity: 0;
}
```

Keep the global part as small as you can, so the rule does not reach too far.

## 81: How do you migrate global CSS to modules one file at a time?

Pick one component, rename its CSS file to `.module.css`, and change the classes in the component to read from the import. Fix any element selectors by adding a class to the markup. Test the page, then move on. Global styles that the component still needs can stay in the global file.

## 82: How do you handle variants with a lookup object?

Map each variant name to a module class, and pick the class from the lookup:

```jsx
import clsx from "clsx";
import styles from "./Badge.module.css";

const variants = {
  info: styles.info,
  success: styles.success,
  danger: styles.danger,
};

export function Badge({ tone = "info", children }) {
  return <span className={clsx(styles.badge, variants[tone])}>{children}</span>;
}
```

The lookup makes it clear which names exist, and a typo in the key shows up quickly.

## 83: How do you use data attributes for state styles?

Put the state on a data attribute, and write the rule against it in the module:

```jsx
<button data-state={isOpen ? "open" : "closed"} className={styles.trigger}>
  Menu
</button>
```

```css
.trigger[data-state="open"] {
  background: #e7edff;
}
```

This keeps state in the markup and avoids creating a new class for every state.

## 84: How do you keep focus styles accessible in a module?

Do not remove the focus outline unless you add a visible replacement. Use `:focus-visible` in the module, so keyboard users see the focus ring and mouse users do not:

```css
.link:focus-visible {
  outline: 3px solid #1b4fd8;
  outline-offset: 2px;
}
```

Test with a keyboard, because focus problems are easy to miss in a mouse-only check.

## 85: How do you respect reduced motion in a module?

Wrap motion in a media query for `prefers-reduced-motion`:

```css
.card {
  transition: transform 200ms ease;
}

@media (prefers-reduced-motion: reduce) {
  .card {
    transition: none;
  }
}
```

The query stays inside the module, so the rule only changes the matching class.

## 86: How do you use :is and :where in a module?

`:is()` and `:where()` group selectors. `:where()` has zero specificity, which makes it useful for base styles that should be easy to override:

```css
.list :where(li, p) {
  margin: 0;
}
```

The `.list` class is hashed, and the element names inside `:where` are plain selectors. Use this for small base rules and avoid it for component-specific ones.

## 87: How do you keep class names short and readable?

Use a naming pattern that includes the file name and the class name, such as `[name]__[local]` in development. Keep the names in the CSS short, because the file already gives them context. Avoid repeating the component name in every class, and let the module do that work.

## 88: How do you lint CSS Modules?

Use `stylelint` for the CSS and `eslint` for the JavaScript. Add a rule that flags bare element selectors in module files and `:global` without a comment. Run both in CI, so new code follows the same rules as the rest of the project.

## 89: How do you test that a class is applied?

Render the component and check the class on the element. With React Testing Library, you can use the name from the import, because the test reads the same object the component reads:

```jsx
import { render, screen } from "@testing-library/react";
import styles from "./Button.module.css";
import { Button } from "./Button.jsx";

test("applies the primary class", () => {
  render(<Button primary>Save</Button>);
  expect(screen.getByRole("button")).toHaveClass(styles.primary);
});
```

Do not test the hashed string itself, because it changes with the build settings.

## 90: How do you apply a global reset to a module-based app?

Write the reset in a global file, such as `reset.css`, and import it once in the root of the app. Keep resets out of modules, because a reset in a module would only apply when that module loads. A global reset sets the base for everything else.

## 91: How do you handle error classes from a form library?

Form libraries often add a class or a `data-` attribute to invalid fields. Read the error state in your component and pass the module class, or style the attribute in the module:

```jsx
<input className={errors.email ? styles.invalid : styles.input} />
```

Using a prop or an attribute keeps the error style in the module, and the form library does not need to know about the CSS.

## 92: How do you handle responsive layouts with modules?

Write media queries in the module next to the rules they change. Keep the breakpoints in one place, such as a comment or a shared file, so the whole team uses the same values. Custom media queries work in some tools, but the plain query is the safest choice.

## 93: How do you keep a module small?

Remove rules that no component uses, and move shared values into tokens. Use `composes` for common blocks, so you do not repeat the same declarations. Check the output size after each change to see if a new module adds much weight.

## 94: How do you use CSS Modules in a monorepo?

Each package can keep its own modules, and shared packages can export compiled CSS or tokens. The app that consumes the package should import the module through the package entry point, so the bundler handles it. Keep a single version of the build tool across the repo, so the naming pattern is the same everywhere.

## 95: How do you use composes with a shared tokens file?

Put shared base classes in a module, then compose them in component modules. The composed class carries its declarations into the component:

```css
/* shared/text.module.css */
.heading {
  font-weight: 600;
  line-height: 1.2;
}
```

```css
/* Card.module.css */
.title {
  composes: heading from "../shared/text.module.css";
  margin: 0 0 8px;
}
```

## 96: How do you use nested CSS in a module?

Native nesting works in modern browsers, so you can write child rules inside a parent. Nested rules are scoped the same way as normal rules. Keep the nesting shallow, because deep nesting makes the output hard to read and can raise specificity.

## 97: How do you debug styles in a module with source maps?

Enable source maps in the build, so DevTools shows the original file and line. In Vite, the CSS source map setting is on in development. Check the source map setting in your bundler if the rule points to a generated file instead of your module.

## 98: How do you use CSS Modules with a shared design system package?

The design system package can publish its components with their own module CSS, already compiled. Apps import the components and do not touch the internal class names. For theming, expose CSS variables in the package, and let apps set them in their own global files.

## 99: How do you avoid repeating breakpoints in modules?

Define the breakpoint values in one place, such as a Sass partial or a comment with the agreed values. Custom media queries are not supported in every browser, so a Sass variable is often a safer way to share the value. Use the same values across the project, so the layout changes at the same width everywhere.

## 100: How do you migrate a whole project to CSS Modules?

Work in steps: set up the build, move one area at a time, and keep the global files for tokens and base rules. Add a lint rule to block new global selectors in components. Track how many global rules remain, and remove them as the migration goes. Plan for a longer period, because the team needs to learn the new rules too.

---

# Advanced Questions (101-150)

## 101: How are the hashes produced?

The hash depends on the build tool and its settings. Most tools combine the file path, the original class name and a hash value, then cut the result to a set length. The exact algorithm is not part of the public contract, so do not depend on the specific output.

Because the final name depends on the file path, moving a file can change the hashed name even when the CSS does not change.

## 102: Why are hashes stable across builds?

The hash is stable when the file path and class name stay the same, and the build settings do not change. That is why you can cache the output and why deploys do not change every class name.

If you change the naming pattern or the hash length, every class name changes. Cached CSS from an older build will then no longer match the new JavaScript.

## 103: How do hashes affect caching?

Hashed class names give each file a predictable output, which helps caching. The CSS file name usually includes a content hash, so a changed file gets a new URL. The class names inside it are tied to the same build, so the CSS and the JavaScript must be deployed together.

A stale browser cache with new JavaScript and old CSS is a common source of broken styles after a deploy.

## 104: How does the build tool handle composes?

The tool reads the `composes` rules during the module transform. It turns each composed class into a list of class names in the exports object, and it copies the composed rule into the output. The browser gets the rules, and your code gets a string with both names.

The composed class must be declared in a file the build can see, so the tool can resolve the name.

## 105: Does composes change the cascade order?

It can. The rules from the composed class are placed where the tool outputs them, which is usually before the rules of the composing class in the same file. If a rule in another file targets the same element, the order of the imported files decides which rule wins.

When two modules set the same property on one element, the later file in the bundle usually wins. Keep shared styles in one place to avoid surprises.

## 106: How does specificity work when you compose classes?

`composes` does not raise specificity. The composed class is still a single class selector. The element gets two class names, and each rule has the same specificity it had before.

If you need a stronger rule, use a more specific selector, such as `.card.primary`, and not `composes`.

## 107: How do CSS Modules interact with code splitting?

Each dynamic import that pulls in a module brings its CSS with it. The build tool emits a separate CSS file for that chunk, and the browser loads it when the chunk loads. This keeps the first page smaller.

The trade-off is that the same styles can appear in more than one chunk if several routes import the same module. Check the bundle report to see whether shared modules are duplicated.

## 108: How do CSS Modules affect critical CSS?

Critical CSS is the subset of styles needed for the first render. With modules, you can often pick the classes used by the first screen, because each class is tied to a file. Tools can inline those rules and load the rest later.

The hashed names make this easier to track, but the extraction still depends on your tool. Test the first paint on a slow network to confirm the result.

## 109: What does the exports object from css-loader contain?

The exports object maps each original class name to its final string. Extra keys can appear for `composes` and for values exported with `:export`. The object is what your code reads in `import styles from`.

With `namedExport` on, the same values are also available as named exports. You can see the full shape by logging the import in a small test.

## 110: How does postcss-modules work under the hood?

Most CSS Modules support comes from a set of PostCSS plugins. Each plugin handles one job:

- `postcss-modules-local-by-default` makes class names local unless they are global.
- `postcss-modules-scope` rewrites the names and builds the export map.
- `postcss-modules-values` handles the `@value` rule.
- `postcss-modules-extract-imports` handles `composes` from other files.

Knowing this helps you debug a problem, because you can see which step changed the output.

## 111: What is ICSS?

ICSS stands for Interoperable CSS. It is a small set of rules that the module plugins use to talk to each other. ICSS defines how imports and exports are written inside the CSS so that different tools can read the same format.

Most developers never write ICSS directly. It matters when you build a custom tool or debug the output of the plugin chain.

## 112: What are CSS Module values?

The `@value` rule lets you define a constant in one file and reuse it in another. It is an older feature from the CSS Modules spec:

```css
/* tokens.module.css */
@value brand: #1b4fd8;
@value gap: 16px;
```

```css
/* Card.module.css */
@value brand, gap from './tokens.module.css';

.card {
  border: 2px solid brand;
  padding: gap;
}
```

The values are replaced at build time. Since modern tools support custom properties, many teams use CSS variables instead.

## 113: How do CSS Modules compare with CSS-in-JS for runtime cost?

CSS Modules add almost no runtime cost. The styles are plain CSS files, and the browser parses them once. CSS-in-JS libraries often generate styles in JavaScript at runtime, which adds work on every render, although some libraries have moved that work to build time.

The difference matters most on slower devices and in large lists. For a small app the cost is usually small, so the choice depends on the team's needs.

## 114: Why are CSS Modules not always zero runtime?

They are zero runtime for the styles themselves. They still add a small amount of code in the bundle: the import object and any helper for class joining. Server rendering also needs the right class names on the server, which is a build-time concern and not a runtime one.

If you use a helper like `clsx` in a hot path, the cost is still tiny, but it is not zero.

## 115: How do CSS Modules work with React Server Components?

Server Components can import CSS Modules. The class names are resolved on the server and sent with the HTML, so the client gets the same names. The styles are loaded through the framework's CSS handling, and the stylesheet is added to the page.

Next.js handles this for you. In a custom setup, you need to make sure the server and client builds use the same naming options.

## 116: How do you avoid hydration mismatches with class names?

A mismatch happens when the server and the client generate different class names. To avoid it, use the same build config for both sides, and avoid random values in the naming pattern. Do not generate class names with `Math.random()` or with the current time.

If a class depends on client state, such as a dark theme, add it after the first render or use a CSS variable so the markup stays the same.

## 117: How do CSS Modules work with streaming SSR?

With streaming, the page sends the HTML before every component has rendered. The CSS needed by those components must also arrive early, or the page flashes unstyled content. Frameworks such as Next.js track which stylesheets each part of the tree needs, and they add those links early.

If you build your own streaming setup, check that the stylesheets for each route are included in the first response.

## 118: How do you design theming with CSS Modules and custom properties?

Put the design tokens in global CSS variables. Set them on `:root` for the default theme and on attribute selectors for other themes. Modules only read the variables, so they stay theme-agnostic.

```css
/* tokens.css */
:root {
  --space-md: 16px;
  --color-accent: #1b4fd8;
}

[data-theme="contrast"] {
  --color-accent: #000000;
}
```

This approach keeps the module files simple and makes a new theme a single file change.

## 119: How do you use @scope with CSS Modules?

`@scope` is a native CSS rule. It limits selectors to a part of the tree, such as the descendants of a root. You can use it inside a module to write rules that apply only below a specific class:

```css
@scope (.card) to (.card-footer) {
  p {
    margin: 0;
  }
}
```

The `.card` class is still hashed, so the scope root is the hashed name. `@scope` and CSS Modules solve different problems. Modules rename classes, while `@scope` limits where selectors can reach.

## 120: How does native @scope compare with CSS Modules?

CSS Modules protect against name clashes. `@scope` protects against selectors reaching too far. A CSS Module gives each class a unique name, but an element selector like `p` still applies across the whole file. `@scope` limits that element selector to a section of the page.

Use CSS Modules for naming and `@scope` for the reach of selectors. Check browser support before using `@scope` in production, since it is newer than modules.

## 121: What are CSS Module Scripts?

CSS Module Scripts are a browser feature. You import a stylesheet as a JavaScript module and get a `CSSStyleSheet` object back. The import needs an import attribute:

```js
import sheet from "./theme.css" with { type: "css" };

document.adoptedStyleSheets = [sheet];
```

This is a different thing from CSS Modules. The browser does not hash class names, and the file is not scoped. CSS Module Scripts only change how a stylesheet gets into the page.

## 122: How do CSS Module Scripts differ from CSS Modules?

CSS Modules are a build-time convention that rewrites class names and gives you an object of names. CSS Module Scripts are a browser feature that loads a stylesheet as a `CSSStyleSheet` object. They solve different problems and can be used together, but one does not replace the other.

Check the support status for CSS Module Scripts on MDN before you depend on them, because browser support has changed over time.

## 123: How do you ship a component library with CSS Modules?

Build the library with its own CSS Module setup, so the hashed names are fixed in the output. Publish the compiled CSS with the components, and do not expect the app to rebuild your styles. Use a prefix in the naming pattern so the names are unlikely to clash with the app's names.

Document any `:global` classes or CSS variables you expose, because those are the parts apps are allowed to rely on.

## 124: How do you handle class name collisions between two libraries?

Give each library a different naming pattern, such as a short prefix. The hash should include the library name, so two libraries never produce the same final name. This is usually enough, because the hash covers the file path too.

If a library uses `:global` classes, those can still collide. Prefix every global class in the library.

## 125: How do CSS Modules help reduce CSS size?

Only the module files that are imported get into the bundle. If a component is removed, its module is removed too, unless another file imports it. Modules also make it easy to see which classes are used, which helps you delete unused rules.

Tools such as PurgeCSS or a bundle analyzer can help you find styles that nothing uses. Be careful with dynamic class names, because a purge tool may remove classes that are built at runtime.

## 126: How do you keep CSS Modules consistent in a team?

Set up a linter that flags global selectors in module files and blocks new `:global` use without a comment. Use the typed setup so wrong class names fail the build. Put the naming rules in the team guide, so reviewers can check them.

Automated checks catch most issues, but a short code review still matters for naming and layout.

## 127: How does hash length affect collisions?

A shorter hash makes names shorter, but it raises the chance that two names match. Most builds use a hash of four to six characters, and the file path and class name are part of the input, which keeps collisions rare. For very large projects, a longer hash is safer.

The trade-off is between CSS size and collision risk. Test the output after changing the length.

## 128: Why do styles break after a deploy with a cached stylesheet?

The browser may keep the old CSS file and load the new JavaScript. The new code reads class names from the new build, but the old CSS uses the old names, so the rules do not match. The page looks unstyled.

Use content hashes in file names, and make sure the HTML and the assets are updated together. A short cache time for the HTML helps too.

## 129: A class works in development but not in production. Why?

The most common cause is a name that depends on the build mode. In development the pattern is readable, and in production it is hashed. If your code builds a class name from a string, such as `styles['card-' + size]`, the key may exist in one mode and not the other.

Another cause is a `:global` rule that is removed by a minifier. Check the production CSS for the class name before changing the code.

## 130: What happens when composes points to a file that is not in the bundle?

The build should fail with a clear error, because the file cannot be resolved. Some setups do not fail on a missing `composes` target, and the class is then missing from the output. The element gets no styles from it, and the code does not throw.

Add a check in the build or in tests, so a missing target is caught before release.

## 131: How do you handle a page where global and module CSS are mixed?

Mixed setups are common during a migration. Keep the global styles in a few known files, and move one component at a time to modules. Check the cascade, because a global rule can still override a module rule when both target the same element.

Write down which files are global and which are modules, so new code uses the right one.

## 132: How do you debug a global leak from a global selector?

Look for a selector that is not a class, such as a bare element or a `:global` rule, that affects other pages. Search the project for `:global`, and check the rule in the browser. The rule's source in DevTools shows the file it came from.

Move the rule into a module, or scope it with a class from the component.

## 133: How do CSS Modules work with Web Components?

A Shadow DOM keeps its styles inside the shadow root, so global CSS does not reach in. A CSS Module can style elements inside a shadow root if the stylesheet is added to that root. You can do this with a `<style>` element inside the shadow root or with `adoptedStyleSheets`.

The hashed class names work the same way, but the element that holds the stylesheet must be the one that receives it.

## 134: How do CSS Modules interact with cascade layers?

Cascade layers let you order groups of rules with `@layer`. A module can place its rules in a layer, which lowers their priority compared with unlayered rules. This helps when a library ships styles that you want to override.

```css
@layer components {
  .card {
    padding: 16px;
  }
}
```

The layer name is a normal name and is not hashed. Put the same layer order in one global file, so every module sees the same order.

## 135: How do CSS Modules work with container queries?

Container queries work inside modules because they are plain CSS. The `@container` rule can target a container class from the same module, and the class name is hashed like any other. Make sure the container element also has the container type set.

```css
.wrapper {
  container-type: inline-size;
}

@container (min-width: 480px) {
  .card {
    display: grid;
  }
}
```

## 136: How would you handle dark mode with prefers-color-scheme?

You can use `@media (prefers-color-scheme: dark)` inside a module, or put the color variables in a global file and let the media query change them. The second option keeps all colors in one place and works well with a theme switch.

If a user picks a theme in the app, the attribute should win over the system setting. Use a data attribute with a fallback in the media query.

## 137: How do CSS Modules fit with micro-frontends?

Each micro-frontend bundles its own CSS, so the hashed names are unique per build. Give each team a naming prefix to avoid clashes with the shell app. Shared tokens should come from one global source that all teams load.

Be careful with global selectors in each micro-frontend, because they apply to the whole page once the pieces are combined.

## 138: What are the trade-offs of CSS Modules compared with Tailwind for large teams?

CSS Modules keep styles in normal CSS files that are easy to read and review, and they work with any design system. Tailwind keeps styles next to the markup and gives a shared set of utilities, which makes the look consistent.

Large teams often choose based on how they review code and how much they want to share a design language. Either works well if the team agrees on the rules.

## 139: How do CSS Modules handle keyframes?

Keyframe names are scoped too. The `@keyframes` rule in a module gets a hashed name, and the `animation-name` in the same module refers to the same hashed name. This prevents two modules from clashing when both define a `fade` animation.

```css
.card {
  animation: fade 300ms ease-out;
}

@keyframes fade {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}
```

If you need a global animation, write it in a global file and refer to it by its plain name.

## 140: What happens if two modules define the same keyframes?

Because the names are hashed per file, the two definitions do not clash. Each module keeps its own animation. This is one of the benefits of scoping, and it is easy to miss when you read the output.

If you need a shared animation, put it in one global file and use `:global` in the modules that need it.

## 141: How do you pick a naming pattern for production?

Use a short, stable pattern that is still easy to debug. A common choice is a pattern with the file name and the class name, plus a short hash, such as `[name]__[local]__[hash:5]`. Use the longer, readable form in development and the shorter form in production.

Keep the pattern the same across the whole project and across all build targets, so the server and client agree.

## 142: How do you share JavaScript values with CSS Modules?

Use the `:export` rule inside a module file. It exposes a CSS value to JavaScript:

```css
/* theme.module.css */
:export {
  brandColor: #1b4fd8;
  gap: 16px;
}
```

```jsx
import theme from "./theme.module.css";

console.log(theme.brandColor); // "#1b4fd8"
```

This is useful for passing a color to a chart library. Keep the value in one place, so CSS and JavaScript stay in sync.

## 143: How do CSS Modules work with a design token pipeline?

A token pipeline reads design tokens from a source, such as JSON, and writes CSS variables or a Sass partial. The modules then read the variables. The pipeline runs before the build, so the output is always in sync with the design file.

The modules themselves do not change. This is a clean way to keep design values in one place.

## 144: How would you decide between CSS Modules and CSS-in-JS for a new project?

Start with the team's needs. CSS Modules fit teams that prefer normal CSS, need zero runtime cost and work with any framework. CSS-in-JS fits teams that want styles tied to props and state in one file, and that accept the runtime cost.

Test a small slice of the real app with both approaches before you commit. The choice affects every component, so it is hard to change later.

## 145: How do you measure whether CSS Modules solved a specificity problem?

Look at the number of `!important` declarations and selectors with high specificity in the codebase. Count them before and after the change. Also check how often a developer has to override a style with a more specific rule to make it apply.

If the numbers go down and the team writes fewer overrides, the change worked.

## 146: How would you structure styles for a large app with CSS Modules?

Keep global files for tokens, resets and base typography. Put each component's styles in a module next to the component. Use `composes` for shared button or text styles, and use `:global` only for classes from libraries.

Add a linter rule for `:global` and a naming guide. Review the structure every few months, because a large app drifts over time.

## 147: How do you debug a composes rule that loses its styles?

Check that the composed name exists in the target file, and that the file path is correct. Look at the exports object in the browser console to see whether the composed name appears. If the name is missing, the build did not resolve it, and the fix is in the import path or the class name.

## 148: What is the risk of overriding third-party styles with high specificity?

High specificity makes later overrides harder. A module rule written as `.panel :global(.lib-card)` may beat a library's own rule, but the next version of the library can add a stronger rule and break your page. Keep overrides small and documented, and prefer the library's own theming API when it exists.

## 149: How would you plan a migration from styled-components to CSS Modules?

Start with a list of components and their styles, and sort them by how much logic they have. Move simple static styles first, because they map directly to a module file. Keep props-driven styles on the component side, and convert them to class names or data attributes. Run both systems side by side during the move, and remove the old library once no component uses it.

## 150: How does a .module.css file become styles in the browser?

The bundler reads the file and runs it through a plugin chain. The plugins rewrite class names, resolve `composes` and `@value` imports, and build an exports object. The bundler then writes the final CSS and adds the object to the JavaScript bundle. When the code runs, the import returns the object, and the browser gets the CSS through a link or a style tag. The class names in the markup and the CSS match because they came from the same build step.
