# CSS-in-JS (styled-components, Emotion) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about CSS-in-JS with styled-components and Emotion: 50 easy, 50 moderate and 50 advanced. The answers target styled-components v6 and Emotion 11 (`@emotion/react` and `@emotion/styled`), and they use JavaScript and JSX for all code. Since styled-components is in maintenance mode, the advanced section also covers zero-runtime alternatives.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is CSS-in-JS?](#1-what-is-css-in-js)
- [2: What are styled-components and Emotion?](#2-what-are-styled-components-and-emotion)
- [3: What problems does CSS-in-JS solve?](#3-what-problems-does-css-in-js-solve)
- [4: How do you create a styled button with styled-components?](#4-how-do-you-create-a-styled-button-with-styled-components)
- [5: How do you create a styled button with the Emotion styled API?](#5-how-do-you-create-a-styled-button-with-the-emotion-styled-api)
- [6: What is the css prop in Emotion?](#6-what-is-the-css-prop-in-emotion)
- [7: How do you turn on the css prop?](#7-how-do-you-turn-on-the-css-prop)
- [8: What does a styled component render in the DOM?](#8-what-does-a-styled-component-render-in-the-dom)
- [9: How do you change styles based on props?](#9-how-do-you-change-styles-based-on-props)
- [10: What is the as prop?](#10-what-is-the-as-prop)
- [11: What does the attrs method do?](#11-what-does-the-attrs-method-do)
- [12: How do you extend an existing styled component?](#12-how-do-you-extend-an-existing-styled-component)
- [13: What is a ThemeProvider and how do you use it?](#13-what-is-a-themeprovider-and-how-do-you-use-it)
- [14: How do you read theme values inside a styled component?](#14-how-do-you-read-theme-values-inside-a-styled-component)
- [15: What does createGlobalStyle do?](#15-what-does-createglobalstyle-do)
- [16: How do you define keyframes animations?](#16-how-do-you-define-keyframes-animations)
- [17: What does the css helper do in styled-components?](#17-what-does-the-css-helper-do-in-styled-components)
- [18: How do you nest selectors with the ampersand?](#18-how-do-you-nest-selectors-with-the-ampersand)
- [19: How do you write media queries in CSS-in-JS?](#19-how-do-you-write-media-queries-in-css-in-js)
- [20: How is CSS-in-JS different from CSS Modules?](#20-how-is-css-in-js-different-from-css-modules)
- [21: Why do styled components get names like sc-abc123?](#21-why-do-styled-components-get-names-like-sc-abc123)
- [22: What is the Global component in Emotion?](#22-what-is-the-global-component-in-emotion)
- [23: How does the css function in Emotion differ from the css prop?](#23-how-does-the-css-function-in-emotion-differ-from-the-css-prop)
- [24: Do styled components need a build step?](#24-do-styled-components-need-a-build-step)
- [25: What is a transient prop?](#25-what-is-a-transient-prop)
- [26: What happens to unknown props on a styled DOM element?](#26-what-happens-to-unknown-props-on-a-styled-dom-element)
- [27: How do you pass a class name from outside into a styled component?](#27-how-do-you-pass-a-class-name-from-outside-into-a-styled-component)
- [28: Does a styled component forward refs?](#28-does-a-styled-component-forward-refs)
- [29: Can you style any HTML tag or React component with a styled API?](#29-can-you-style-any-html-tag-or-react-component-with-a-styled-api)
- [30: How do you use CSS variables with CSS-in-JS?](#30-how-do-you-use-css-variables-with-css-in-js)
- [31: Is styled-components still maintained?](#31-is-styled-components-still-maintained)
- [32: How do you install styled-components and Emotion?](#32-how-do-you-install-styled-components-and-emotion)
- [33: What does the styled-components Babel plugin do?](#33-what-does-the-styled-components-babel-plugin-do)
- [34: What is the displayName of a styled component?](#34-what-is-the-displayname-of-a-styled-component)
- [35: How do you set default props on a styled component?](#35-how-do-you-set-default-props-on-a-styled-component)
- [36: How do you write hover and focus styles?](#36-how-do-you-write-hover-and-focus-styles)
- [37: How do you style a child element from a parent component?](#37-how-do-you-style-a-child-element-from-a-parent-component)
- [38: What is a global style, and when should you use one?](#38-what-is-a-global-style-and-when-should-you-use-one)
- [39: How do you add a theme to Emotion?](#39-how-do-you-add-a-theme-to-emotion)
- [40: How do you read the theme in a component body?](#40-how-do-you-read-the-theme-in-a-component-body)
- [41: What is styled-components/native?](#41-what-is-styled-componentsnative)
- [42: What is the @emotion/css package?](#42-what-is-the-emotioncss-package)
- [43: What does the cx helper do?](#43-what-does-the-cx-helper-do)
- [44: How do you write conditional styles with a css block?](#44-how-do-you-write-conditional-styles-with-a-css-block)
- [45: What does the css prop accept?](#45-what-does-the-css-prop-accept)
- [46: What is the difference between a styled component and a css block?](#46-what-is-the-difference-between-a-styled-component-and-a-css-block)
- [47: What is the difference between @emotion/react and @emotion/styled?](#47-what-is-the-difference-between-emotionreact-and-emotionstyled)
- [48: Why do design tokens matter in CSS-in-JS?](#48-why-do-design-tokens-matter-in-css-in-js)
- [49: What is a theme object?](#49-what-is-a-theme-object)
- [50: Why would you pick CSS-in-JS over plain CSS files?](#50-why-would-you-pick-css-in-js-over-plain-css-files)

### Moderate Questions (51-100)

- [51: Why were transient props added to styled-components?](#51-why-were-transient-props-added-to-styled-components)
- [52: Why should you define styled components outside of render functions?](#52-why-should-you-define-styled-components-outside-of-render-functions)
- [53: How do you avoid re-renders caused by dynamic styles?](#53-how-do-you-avoid-re-renders-caused-by-dynamic-styles)
- [54: How do you use shouldForwardProp in styled-components?](#54-how-do-you-use-shouldforwardprop-in-styled-components)
- [55: How does shouldForwardProp work in Emotion?](#55-how-does-shouldforwardprop-work-in-emotion)
- [56: How do you build a variant system with CSS-in-JS?](#56-how-do-you-build-a-variant-system-with-css-in-js)
- [57: How do you share a set of styles across components?](#57-how-do-you-share-a-set-of-styles-across-components)
- [58: How do you add dark mode with a theme?](#58-how-do-you-add-dark-mode-with-a-theme)
- [59: How do you connect a theme to CSS custom properties?](#59-how-do-you-connect-a-theme-to-css-custom-properties)
- [60: How do you style a third-party component?](#60-how-do-you-style-a-third-party-component)
- [61: How do you target a component from another component?](#61-how-do-you-target-a-component-from-another-component)
- [62: How do you use ServerStyleSheet for server rendering?](#62-how-do-you-use-serverstylesheet-for-server-rendering)
- [63: How do you set a nonce for Emotion?](#63-how-do-you-set-a-nonce-for-emotion)
- [64: How do you use Emotion with the Next.js App Router?](#64-how-do-you-use-emotion-with-the-nextjs-app-router)
- [65: What is the Emotion cache?](#65-what-is-the-emotion-cache)
- [66: How do you render styled-components into an iframe?](#66-how-do-you-render-styled-components-into-an-iframe)
- [67: How do you test styled-components styles in Jest?](#67-how-do-you-test-styled-components-styles-in-jest)
- [68: How do you test Emotion styles in Jest?](#68-how-do-you-test-emotion-styles-in-jest)
- [69: Can jsdom test the layout of a styled component?](#69-can-jsdom-test-the-layout-of-a-styled-component)
- [70: How do you keep snapshot tests stable with generated class names?](#70-how-do-you-keep-snapshot-tests-stable-with-generated-class-names)
- [71: What is the difference between the bundle size of styled-components and Emotion?](#71-what-is-the-difference-between-the-bundle-size-of-styled-components-and-emotion)
- [72: How do you pass the theme into the css prop?](#72-how-do-you-pass-the-theme-into-the-css-prop)
- [73: How do you change the theme at runtime?](#73-how-do-you-change-the-theme-at-runtime)
- [74: How do you style SVG icons with CSS-in-JS?](#74-how-do-you-style-svg-icons-with-css-in-js)
- [75: Why do styles from a styled component sometimes override other styles?](#75-why-do-styles-from-a-styled-component-sometimes-override-other-styles)
- [76: How do you write responsive type with CSS-in-JS?](#76-how-do-you-write-responsive-type-with-css-in-js)
- [77: How do you build a breakpoints helper?](#77-how-do-you-build-a-breakpoints-helper)
- [78: How do you use container queries in CSS-in-JS?](#78-how-do-you-use-container-queries-in-css-in-js)
- [79: How do you style pseudo elements?](#79-how-do-you-style-pseudo-elements)
- [80: How do you load a font with createGlobalStyle?](#80-how-do-you-load-a-font-with-createglobalstyle)
- [81: How do you reset browser styles with CSS-in-JS?](#81-how-do-you-reset-browser-styles-with-css-in-js)
- [82: How do keyframes avoid name collisions?](#82-how-do-keyframes-avoid-name-collisions)
- [83: How do you use CSS grid with props?](#83-how-do-you-use-css-grid-with-props)
- [84: How do you merge class names from two styled components?](#84-how-do-you-merge-class-names-from-two-styled-components)
- [85: What is the difference between as and forwardedAs?](#85-what-is-the-difference-between-as-and-forwardedas)
- [86: How do you wrap a styled component so it works with forwardRef?](#86-how-do-you-wrap-a-styled-component-so-it-works-with-forwardref)
- [87: How does lazy loading interact with CSS-in-JS?](#87-how-does-lazy-loading-interact-with-css-in-js)
- [88: How does code splitting affect styled component styles?](#88-how-does-code-splitting-affect-styled-component-styles)
- [89: What should you check when you upgrade styled-components from v5 to v6?](#89-what-should-you-check-when-you-upgrade-styled-components-from-v5-to-v6)
- [90: How do you animate a component when it mounts?](#90-how-do-you-animate-a-component-when-it-mounts)
- [91: How do you avoid mixing the style prop with CSS-in-JS?](#91-how-do-you-avoid-mixing-the-style-prop-with-css-in-js)
- [92: How do you use the theme in createGlobalStyle?](#92-how-do-you-use-the-theme-in-createglobalstyle)
- [93: Why does styled-components warn about unknown props?](#93-why-does-styled-components-warn-about-unknown-props)
- [94: How do you build a button with sizes and a shared base?](#94-how-do-you-build-a-button-with-sizes-and-a-shared-base)
- [95: What causes a hydration mismatch with CSS-in-JS?](#95-what-causes-a-hydration-mismatch-with-css-in-js)
- [96: How do you read computed styles in a test?](#96-how-do-you-read-computed-styles-in-a-test)
- [97: How do you avoid a flash of unstyled content with server rendering?](#97-how-do-you-avoid-a-flash-of-unstyled-content-with-server-rendering)
- [98: How do you use Emotion in Next.js server components?](#98-how-do-you-use-emotion-in-nextjs-server-components)
- [99: What is stylis?](#99-what-is-stylis)
- [100: How do you debug generated CSS?](#100-how-do-you-debug-generated-css)

### Advanced Questions (101-150)

- [101: How does styled-components generate and insert CSS?](#101-how-does-styled-components-generate-and-insert-css)
- [102: How does the Emotion cache decide whether to insert styles?](#102-how-does-the-emotion-cache-decide-whether-to-insert-styles)
- [103: What is serialization in Emotion?](#103-what-is-serialization-in-emotion)
- [104: Why is the runtime cost of CSS-in-JS a concern?](#104-why-is-the-runtime-cost-of-css-in-js-a-concern)
- [105: How do you reduce the runtime cost of CSS-in-JS?](#105-how-do-you-reduce-the-runtime-cost-of-css-in-js)
- [106: What is the difference between runtime and zero-runtime CSS-in-JS?](#106-what-is-the-difference-between-runtime-and-zero-runtime-css-in-js)
- [107: What is vanilla-extract?](#107-what-is-vanilla-extract)
- [108: What is Linaria?](#108-what-is-linaria)
- [109: What is Panda CSS?](#109-what-is-panda-css)
- [110: What is StyleX?](#110-what-is-stylex)
- [111: Does Emotion have a zero-runtime option?](#111-does-emotion-have-a-zero-runtime-option)
- [112: How does styled-components work with React Server Components?](#112-how-does-styled-components-work-with-react-server-components)
- [113: Why can't a server component read a ThemeProvider?](#113-why-cant-a-server-component-read-a-themeprovider)
- [114: How does React 18 concurrent rendering affect CSS-in-JS?](#114-how-does-react-18-concurrent-rendering-affect-css-in-js)
- [115: What is useInsertionEffect and why does CSS-in-JS use it?](#115-what-is-useinsertioneffect-and-why-does-css-in-js-use-it)
- [116: How do cascade layers help with CSS-in-JS?](#116-how-do-cascade-layers-help-with-css-in-js)
- [117: How do you put styled components in a cascade layer?](#117-how-do-you-put-styled-components-in-a-cascade-layer)
- [118: What is the cost of many styled components in one list?](#118-what-is-the-cost-of-many-styled-components-in-one-list)
- [119: How do you measure the cost of CSS-in-JS in an app?](#119-how-do-you-measure-the-cost-of-css-in-js-in-an-app)
- [120: How do you use CSS-in-JS with a strict Content Security Policy?](#120-how-do-you-use-css-in-js-with-a-strict-content-security-policy)
- [121: How do you SSR Emotion with streaming in React 18?](#121-how-do-you-ssr-emotion-with-streaming-in-react-18)
- [122: What does extractCritical do?](#122-what-does-extractcritical-do)
- [123: Why must styled-components server sheets be created per request?](#123-why-must-styled-components-server-sheets-be-created-per-request)
- [124: How do you prevent global state from leaking across server requests?](#124-how-do-you-prevent-global-state-from-leaking-across-server-requests)
- [125: How does CSS-in-JS affect CSS size in production?](#125-how-does-css-in-js-affect-css-size-in-production)
- [126: How does tree shaking work with CSS-in-JS?](#126-how-does-tree-shaking-work-with-css-in-js)
- [127: How would you migrate from styled-components to a zero-runtime library?](#127-how-would-you-migrate-from-styled-components-to-a-zero-runtime-library)
- [128: What is the status of styled-components, and what would you choose for a new project in 2026?](#128-what-is-the-status-of-styled-components-and-what-would-you-choose-for-a-new-project-in-2026)
- [129: What is the status of Emotion 11?](#129-what-is-the-status-of-emotion-11)
- [130: How would you design a theme that works with static extraction and runtime switching?](#130-how-would-you-design-a-theme-that-works-with-static-extraction-and-runtime-switching)
- [131: What are design tokens, and how do CSS variables help?](#131-what-are-design-tokens-and-how-do-css-variables-help)
- [132: How do you avoid specificity problems in a large CSS-in-JS app?](#132-how-do-you-avoid-specificity-problems-in-a-large-css-in-js-app)
- [133: How do you switch themes without re-rendering the whole tree?](#133-how-do-you-switch-themes-without-re-rendering-the-whole-tree)
- [134: How do you handle a third-party stylesheet that conflicts with CSS-in-JS?](#134-how-do-you-handle-a-third-party-stylesheet-that-conflicts-with-css-in-js)
- [135: How do you structure a component library built with styled-components?](#135-how-do-you-structure-a-component-library-built-with-styled-components)
- [136: What are the trade-offs of publishing a component library with a runtime CSS-in-JS library?](#136-what-are-the-trade-offs-of-publishing-a-component-library-with-a-runtime-css-in-js-library)
- [137: Why do duplicate styled-components versions cause problems?](#137-why-do-duplicate-styled-components-versions-cause-problems)
- [138: What goes wrong with two Emotion instances on one page?](#138-what-goes-wrong-with-two-emotion-instances-on-one-page)
- [139: How do you avoid flicker in development mode?](#139-how-do-you-avoid-flicker-in-development-mode)
- [140: How do you debug a style that is not applied?](#140-how-do-you-debug-a-style-that-is-not-applied)
- [141: What happens when styles are inserted after the first paint?](#141-what-happens-when-styles-are-inserted-after-the-first-paint)
- [142: How do you use styled-components in a micro frontend setup?](#142-how-do-you-use-styled-components-in-a-micro-frontend-setup)
- [143: How does CSS-in-JS affect Core Web Vitals?](#143-how-does-css-in-js-affect-core-web-vitals)
- [144: How do you test visual changes to styled components?](#144-how-do-you-test-visual-changes-to-styled-components)
- [145: How do you design a theme API for a product with several brands?](#145-how-do-you-design-a-theme-api-for-a-product-with-several-brands)
- [146: A page with 5,000 table cells is slow because each cell has props-based styles. How do you fix it?](#146-a-page-with-5000-table-cells-is-slow-because-each-cell-has-props-based-styles-how-do-you-fix-it)
- [147: After upgrading to v6, a library's styles stopped working. How do you investigate?](#147-after-upgrading-to-v6-a-librarys-styles-stopped-working-how-do-you-investigate)
- [148: A security review requires a strict CSP with no unsafe-inline. What do you do?](#148-a-security-review-requires-a-strict-csp-with-no-unsafe-inline-what-do-you-do)
- [149: How would you choose a CSS-in-JS approach for a new React app with heavy SSR and server components?](#149-how-would-you-choose-a-css-in-js-approach-for-a-new-react-app-with-heavy-ssr-and-server-components)
- [150: You inherit a large styled-components codebase. What is your plan?](#150-you-inherit-a-large-styled-components-codebase-what-is-your-plan)

---

# Easy Questions (1-50)

## 1: What is CSS-in-JS?

CSS-in-JS is a way to write CSS inside JavaScript, so the styles live next to the component that uses them. The library turns those styles into class names and adds them to the page while the app runs. Some newer tools do the same job at build time instead.

## 2: What are styled-components and Emotion?

Both are popular CSS-in-JS libraries for React. styled-components lets you create components that carry their own styles, written with tagged template literals. Emotion offers the same styled API through `@emotion/styled`, plus a `css` prop and a lower-level `css` function.

## 3: What problems does CSS-in-JS solve?

It avoids class name collisions, because each generated class name is unique. It also makes it easier to delete styles, since a style goes away with the component that uses it. Styles can read values from JavaScript, such as props, theme tokens or state, without extra wiring.

## 4: How do you create a styled button with styled-components?

Import `styled` and call it with an HTML tag name, then write the CSS in a template literal.

```jsx
import styled from "styled-components";

const Button = styled.button`
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  background: #2563eb;
  color: white;
`;

export function SaveButton() {
  return <Button type="button">Save</Button>;
}
```

## 5: How do you create a styled button with the Emotion styled API?

The shape is almost the same. Import `styled` from `@emotion/styled` instead.

```jsx
import styled from "@emotion/styled";

const Button = styled.button`
  padding: 8px 16px;
  border: none;
  border-radius: 4px;
  background: #2563eb;
  color: white;
`;

export function SaveButton() {
  return <Button type="button">Save</Button>;
}
```

## 6: What is the css prop in Emotion?

The `css` prop lets you put styles directly on any JSX element. You pass an object or a template string, and Emotion turns it into a class name. It is useful for small, one-off styles that do not need a named component.

## 7: How do you turn on the css prop?

The simplest way is a JSX pragma at the top of the file. This tells the JSX transform to read the `css` prop from Emotion. You can also set it up once in your Babel or SWC config.

```jsx
/** @jsxImportSource @emotion/react */

export function Card() {
  return <div css={{ padding: 16, borderRadius: 8 }}>Hello</div>;
}
```

## 8: What does a styled component render in the DOM?

A styled component is a React component. When it renders, it outputs the HTML element you named, such as a `button`, with a generated class name added. Props that are valid HTML attributes are passed to that element.

## 9: How do you change styles based on props?

Put a function in the template literal. The function receives the props and returns a CSS value. Use a transient prop, which starts with `$`, so the value is not sent to the DOM.

```jsx
const Button = styled.button`
  background: ${(props) => (props.$primary ? "#2563eb" : "#e5e7eb")};
  color: ${(props) => (props.$primary ? "white" : "#111827")};
`;

<Button $primary>Save</Button>;
```

## 10: What is the as prop?

The `as` prop changes the element that a styled component renders, but keeps its styles. For example, you can render a styled button as a link. This is useful when a design calls for a link that looks like a button.

```jsx
<Button as="a" href="/home">
  Go home
</Button>
```

## 11: What does the attrs method do?

`attrs` sets default attributes on the element, and it can compute them from props. It is a clean way to set things like `type="text"` on an input without repeating the attribute in every place you use it.

```jsx
const TextInput = styled.input.attrs({ type: "text" })`
  border: 1px solid #d1d5db;
  padding: 6px 8px;
`;
```

## 12: How do you extend an existing styled component?

Wrap the existing component with `styled()`. The new component gets all of the original styles, and you add or override only what you need.

```jsx
const Button = styled.button`
  padding: 8px 16px;
  border-radius: 4px;
`;

const WideButton = styled(Button)`
  width: 100%;
`;
```

## 13: What is a ThemeProvider and how do you use it?

`ThemeProvider` passes a theme object down the component tree through React context. Every styled component below it can read the theme. Wrap your app once, near the root.

```jsx
import { ThemeProvider } from "styled-components";

const theme = { colors: { primary: "#2563eb" } };

export function App({ children }) {
  return <ThemeProvider theme={theme}>{children}</ThemeProvider>;
}
```

## 14: How do you read theme values inside a styled component?

The template function receives the `theme` prop, so you can read tokens from it. This keeps colors and spacing in one place.

```jsx
const Button = styled.button`
  background: ${({ theme }) => theme.colors.primary};
`;
```

## 15: What does createGlobalStyle do?

`createGlobalStyle` makes a component that injects CSS for the whole page when it renders. Use it for resets, body styles and base fonts. Put it once near the root of the app.

```jsx
import { createGlobalStyle } from "styled-components";

const GlobalStyle = createGlobalStyle`
  body {
    margin: 0;
    font-family: system-ui, sans-serif;
  }
`;
```

## 16: How do you define keyframes animations?

Use the `keyframes` helper, then use the result in an `animation` property. The helper returns a unique animation name, so names do not clash.

```jsx
import styled, { keyframes } from "styled-components";

const fadeIn = keyframes`
  from { opacity: 0; }
  to { opacity: 1; }
`;

const Panel = styled.div`
  animation: ${fadeIn} 200ms ease-in;
`;
```

## 17: What does the css helper do in styled-components?

The `css` helper lets you build a piece of CSS that you can reuse. It keeps interpolations, such as props functions, working inside the block. Use it when a style needs to change with props and you want to share it.

```jsx
import styled, { css } from "styled-components";

const focusRing = css`
  outline: 2px solid #2563eb;
  outline-offset: 2px;
`;

const Input = styled.input`
  ${({ $focused }) => $focused && focusRing}
`;
```

## 18: How do you nest selectors with the ampersand?

Inside a styled block, the `&` stands for the component's own class. You can use it to write hover states, child selectors and pseudo elements without leaving the template.

```jsx
const Link = styled.a`
  color: #2563eb;

  &:hover {
    text-decoration: underline;
  }

  & > svg {
    margin-right: 4px;
  }
`;
```

## 19: How do you write media queries in CSS-in-JS?

Nest an `@media` block inside the component's styles. The rules apply only when the condition is true. Many teams keep breakpoints in the theme so the values are not repeated.

```jsx
const Grid = styled.div`
  display: grid;
  grid-template-columns: 1fr;

  @media (min-width: 768px) {
    grid-template-columns: 1fr 1fr;
  }
`;
```

## 20: How is CSS-in-JS different from CSS Modules?

CSS Modules are normal CSS files. The build tool gives each class name a unique suffix, so styles stay scoped to the file that imports them. CSS-in-JS keeps the styles in JavaScript and can use values from props and state directly.

## 21: Why do styled components get names like sc-abc123?

styled-components gives each component an internal ID so it can find and order its styles in the page. The generated class name is also hashed from the styles. This is why the DOM can show names that look random. The babel plugin can add readable names for debugging.

## 22: What is the Global component in Emotion?

The `Global` component from `@emotion/react` injects global styles, the same job that `createGlobalStyle` does in styled-components. It takes a `styles` prop with an object or a string.

```jsx
import { Global } from "@emotion/react";

export function GlobalStyles() {
  return (
    <Global
      styles={{
        body: { margin: 0, fontFamily: "system-ui, sans-serif" },
      }}
    />
  );
}
```

## 23: How does the css function in Emotion differ from the css prop?

The `css` function returns serialized styles, which you can pass to the `css` prop or combine with other styles. The `css` prop is the attribute that accepts those styles on a JSX element. You often use the function to build reusable styles and the prop to apply them.

## 24: Do styled components need a build step?

No. styled-components and Emotion work with plain JavaScript and run in the browser. A build step helps in a few ways. A Babel or SWC plugin gives readable names, better debugging and smaller output. Zero-runtime tools do need a build step, because they generate CSS files ahead of time.

## 25: What is a transient prop?

A transient prop is a prop whose name starts with `$`. styled-components uses it to pass a value to the styles without forwarding it to the DOM. This avoids React warnings about unknown attributes. It was added in styled-components v5.1 and still works in v6.

## 26: What happens to unknown props on a styled DOM element?

styled-components checks each prop against a list of valid HTML attributes. Props that are not valid are not passed to the DOM element, so you do not get warnings about unknown attributes. Emotion does a similar check. You can change this behavior with a `shouldForwardProp` option.

## 27: How do you pass a class name from outside into a styled component?

Pass a `className` prop as you would with any React component. styled-components merges it with its own generated class, so both sets of styles apply. This lets a parent add a margin or a width to a child without editing the child.

```jsx
<Button className="mt-4">Save</Button>
```

## 28: Does a styled component forward refs?

Yes. A styled component forwards its `ref` to the DOM element it renders. This means you can call `focus()` or read the size of the element, the same as you would with a plain `button`.

```jsx
import { useRef } from "react";
import styled from "styled-components";

const Input = styled.input`
  border: 1px solid #d1d5db;
`;

export function SearchBox() {
  const ref = useRef(null);

  function focusInput() {
    ref.current.focus();
  }

  return (
    <>
      <Input ref={ref} />
      <button type="button" onClick={focusInput}>
        Focus
      </button>
    </>
  );
}
```

## 29: Can you style any HTML tag or React component with a styled API?

Yes. Call `styled` with a tag name, such as `styled.section`, or with a React component, such as `styled(Card)`. The component you wrap must accept a `className` prop so the styles can apply.

## 30: How do you use CSS variables with CSS-in-JS?

Write `var(--name)` in your styles, and set the variable on a parent element with the `style` prop or in a global style. This lets you change a value at runtime without generating new class names.

```jsx
const Box = styled.div`
  color: var(--brand-color);
`;

<div style={{ "--brand-color": "#2563eb" }}>
  <Box>Hello</Box>
</div>;
```

## 31: Is styled-components still maintained?

styled-components is in maintenance mode. The maintainers announced this in early 2025. Bug fixes, security fixes and pull request reviews continue, but the project is not adding major new features. Releases are still being published, and a v7 alpha has been in progress. For a new project, check the current status and compare it with zero-runtime options before you choose.

## 32: How do you install styled-components and Emotion?

Install the package with npm. Each library has a separate package for its styled API and its core.

```bash
npm install styled-components
npm install @emotion/react @emotion/styled
```

## 33: What does the styled-components Babel plugin do?

The Babel plugin adds a readable display name to each component, which helps when you read the React DevTools tree. It also adds a component ID that makes server rendering and hydration more predictable. It is optional, but most projects use it during development.

## 34: What is the displayName of a styled component?

The `displayName` is the name React DevTools shows for a component. With the Babel plugin, styled-components sets it from the variable name, so `const Button = styled.button` shows as `Button` in the tree. Without the plugin, you can set it yourself.

## 35: How do you set default props on a styled component?

Use `attrs` for default attributes. Avoid relying on `defaultProps` for function components, because React 19 removed that support. Setting defaults in the function body or in the styled template is clear and works in all versions.

## 36: How do you write hover and focus styles?

Nest `&:hover` and `&:focus-visible` inside the template. Use `:focus-visible` for keyboard focus, because it only shows the focus ring when the user navigates with a keyboard.

```jsx
const Button = styled.button`
  &:hover {
    background: #1d4ed8;
  }

  &:focus-visible {
    outline: 2px solid #1d4ed8;
  }
`;
```

## 37: How do you style a child element from a parent component?

In styled-components you can reference another styled component inside the template, and this is called a component selector. It lets the parent target the child's class. Emotion can do the same with a nested selector on a class name or with a `css` prop on the child.

```jsx
const Icon = styled.svg`
  width: 16px;
`;

const Button = styled.button`
  ${Icon} {
    margin-right: 4px;
  }
`;
```

## 38: What is a global style, and when should you use one?

A global style applies to the whole page, such as a reset, a font face or a body background. Use it sparingly, because global selectors can override styles in unexpected places. Keep component styles scoped to their own components.

## 39: How do you add a theme to Emotion?

Import `ThemeProvider` from `@emotion/react`. Components that read the theme can use the `theme` prop in styles, or the `useTheme` hook. The API is the same idea as styled-components.

```jsx
import { ThemeProvider } from "@emotion/react";

const theme = { colors: { primary: "#2563eb" } };

export function App({ children }) {
  return <ThemeProvider theme={theme}>{children}</ThemeProvider>;
}
```

## 40: How do you read the theme in a component body?

Use the `useTheme` hook. It returns the nearest theme object from context. Use it when you need a token in JavaScript, such as a color for a chart, not just in CSS.

```jsx
import { useTheme } from "styled-components";

export function Legend() {
  const theme = useTheme();
  return <span style={{ color: theme.colors.primary }}>Sales</span>;
}
```

## 41: What is styled-components/native?

It is the version of styled-components for React Native. It uses the same tagged template idea, but the styles are converted into React Native style objects, and the components render native views. It does not render HTML elements.

## 42: What is the @emotion/css package?

`@emotion/css` gives you the `css` function that returns a class name string. It does not need React, so you can use it in plain JavaScript or with other frameworks. You inject the class name yourself.

```jsx
import { css } from "@emotion/css";

const className = css`
  color: #2563eb;
`;

export const Label = ({ text }) => <span className={className}>{text}</span>;
```

## 43: What does the cx helper do?

`cx` comes from `@emotion/css`. It joins several class names together and merges any Emotion styles it finds, so later styles win when they conflict. It is handy when a component receives a `className` from a parent and also has its own styles.

## 44: How do you write conditional styles with a css block?

Return a `css` block from a function interpolation. If the condition is false, return `false` or `null`, and styled-components ignores that value. This keeps the template readable.

```jsx
import styled, { css } from "styled-components";

const Tag = styled.span`
  ${({ $warning }) =>
    $warning &&
    css`
      color: #b45309;
      font-weight: 600;
    `}
`;
```

## 45: What does the css prop accept?

The `css` prop accepts a plain object, a template string with CSS, or an array of those. An array lets you combine a base style with an override. Object styles are written in camelCase, like `fontSize`.

## 46: What is the difference between a styled component and a css block?

A styled component is a React component with its own class name. A `css` block is only a set of styles, which you can attach to a component or reuse inside another one. Use a styled component for a reusable piece of UI and a `css` block for a shared style.

## 47: What is the difference between @emotion/react and @emotion/styled?

`@emotion/react` provides the `css` prop, the `Global` component, the theme context and the core engine. `@emotion/styled` provides the `styled` API, and it depends on `@emotion/react`. You need `@emotion/react` for the `css` prop, and you need `@emotion/styled` if you want styled components.

## 48: Why do design tokens matter in CSS-in-JS?

Design tokens are named values, such as a brand color or a spacing step. Putting them in a theme keeps every component consistent, and a change in one place updates the whole app. This is one of the main reasons teams use a theme with CSS-in-JS.

## 49: What is a theme object?

A theme object is a plain JavaScript object that holds design tokens, such as colors, fonts, spacing and breakpoints. The styled components read it through the `theme` prop. It can be as simple as a nested object.

```jsx
export const theme = {
  colors: { primary: "#2563eb", text: "#111827" },
  space: [0, 4, 8, 16, 32],
  breakpoints: { md: "768px" },
};
```

## 50: Why would you pick CSS-in-JS over plain CSS files?

It is a good fit when styles depend on props or theme values, or when you want styles to live and die with their components. It also avoids global class name clashes. Plain CSS files may be a better choice for simple sites, since they add no runtime cost and most developers already know them.

# Moderate Questions (51-100)

## 51: Why were transient props added to styled-components?

Before transient props, every prop was passed to the DOM element unless the library knew it was invalid. A prop such as `variant` could end up on a `div` and trigger a warning. Transient props solve this. A prop with a `$` prefix is used only for styling, and the library never forwards it.

## 52: Why should you define styled components outside of render functions?

Each call to `styled` creates a new component type. If you create one inside a component's render, React sees a different type on every render, so it unmounts and remounts the element. That loses focus, state and DOM work. Define styled components at the top level of the module.

```jsx
// Good: defined once at module level
const Box = styled.div`
  padding: 8px;
`;

export function Panel() {
  return <Box>Content</Box>;
}
```

## 53: How do you avoid re-renders caused by dynamic styles?

Styles that change on every render force the library to generate and insert new CSS. Keep the number of distinct style values small, and use CSS variables for values that change often, such as a drag position. Set the variable on one element, and the styles update without a new class name.

## 54: How do you use shouldForwardProp in styled-components?

Use `withConfig` on the styled call. The `shouldForwardProp` function receives the prop name and a default check. Return `true` for props that should reach the DOM. This is useful for wrapped components that need custom props.

```jsx
const Link = styled("a").withConfig({
  shouldForwardProp: (prop, defaultValidatorFn) =>
    prop !== "isActive" && defaultValidatorFn(prop),
})`
  color: ${({ isActive }) => (isActive ? "#2563eb" : "#374151")};
`;
```

## 55: How does shouldForwardProp work in Emotion?

Pass it as the second argument to `styled` in `@emotion/styled`. It is a function that receives the prop name and returns `true` if the prop should go to the DOM. Emotion uses its own default check when you do not provide one.

```jsx
import styled from "@emotion/styled";
import isPropValid from "@emotion/is-prop-valid";

const Link = styled("a", {
  shouldForwardProp: (prop) => prop !== "isActive" && isPropValid(prop),
})`
  color: ${({ isActive }) => (isActive ? "#2563eb" : "#374151")};
`;
```

## 56: How do you build a variant system with CSS-in-JS?

Create a map from variant names to style values, then look up the variant in the template. Keep a base style for shared rules. This pattern keeps the variants easy to read and easy to extend.

```jsx
const variants = {
  primary: { background: "#2563eb", color: "white" },
  danger: { background: "#dc2626", color: "white" },
  ghost: { background: "transparent", color: "#2563eb" },
};

const Button = styled.button`
  padding: 8px 16px;
  border: none;
  ${({ $variant = "primary" }) => {
    const v = variants[$variant];
    return `background: ${v.background}; color: ${v.color};`;
  }}
`;
```

## 57: How do you share a set of styles across components?

Put the shared styles in a `css` block and export it. Any component can then include it in its own template. This works in both styled-components and Emotion, and it keeps focus rings, truncation rules and similar patterns consistent.

```jsx
import { css } from "styled-components";

export const truncate = css`
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
`;
```

## 58: How do you add dark mode with a theme?

Create a second theme object with the same keys and different values. Keep the choice in React state, store it in local storage, and pass the selected theme to `ThemeProvider`. Alternatively, read the operating system setting with `prefers-color-scheme` for the default.

```jsx
const themes = {
  light: { colors: { bg: "#ffffff", text: "#111827" } },
  dark: { colors: { bg: "#111827", text: "#f9fafb" } },
};

export function App({ mode, children }) {
  return <ThemeProvider theme={themes[mode]}>{children}</ThemeProvider>;
}
```

## 59: How do you connect a theme to CSS custom properties?

Write the theme values to CSS variables on `:root` in a global style. Then components can use `var(--color-text)`. This makes it easy to switch themes with a data attribute on the root element, and it lets plain CSS use the same tokens.

```jsx
const ThemeVars = createGlobalStyle`
  :root {
    --color-bg: ${({ theme }) => theme.colors.bg};
    --color-text: ${({ theme }) => theme.colors.text};
  }
`;
```

## 60: How do you style a third-party component?

Pass a `className` through the component if it accepts one, or wrap it with `styled()`. The wrapper must forward the `className` prop, or the styles will not apply. If the library has no `className` prop, wrap it in a `div` and style the child with a selector.

```jsx
import styled from "styled-components";
import { DatePicker } from "some-date-library";

const StyledDatePicker = styled(DatePicker)`
  border-radius: 6px;
`;
```

## 61: How do you target a component from another component?

Use a component selector. Put the styled component in the template of another component, and use `&` to refer to the parent. The selector only works with styled-components' own components, not with plain elements.

```jsx
const Icon = styled.svg`
  transition: transform 150ms;
`;

const Link = styled.a`
  &:hover ${Icon} {
    transform: translateX(2px);
  }
`;
```

## 62: How do you use ServerStyleSheet for server rendering?

Create a `ServerStyleSheet`, collect the styles while rendering the app, and then add the style tags to the HTML. The sheet must be created for each request, so one user's styles do not leak into another's response.

```jsx
import { renderToString } from "react-dom/server";
import { ServerStyleSheet } from "styled-components";

export function renderPage(App) {
  const sheet = new ServerStyleSheet();
  try {
    const html = renderToString(sheet.collectStyles(<App />));
    const styleTags = sheet.getStyleTags();
    return { html, styleTags };
  } finally {
    sheet.seal();
  }
}
```

## 63: How do you set a nonce for Emotion?

Create a cache with `createCache` and pass the `nonce` option. The nonce goes on every style tag that Emotion creates, so a strict Content Security Policy allows them. The cache must be provided with `CacheProvider`.

```jsx
import createCache from "@emotion/cache";
import { CacheProvider } from "@emotion/react";

const cache = createCache({ key: "app", nonce: window.__CSP_NONCE__ });

export function Root({ children }) {
  return <CacheProvider value={cache}>{children}</CacheProvider>;
}
```

## 64: How do you use Emotion with the Next.js App Router?

Create a cache for each request on the server, then insert the collected styles into the HTML with `useServerInsertedHTML` from `next/navigation`. This is the usual pattern for Emotion in the App Router. The cache is also a client component, so it must be marked with `'use client'`.

## 65: What is the Emotion cache?

The cache is an object that tracks which styles have been inserted into the page. It holds the style tags, the class names and the `key` used in the class prefix. `CacheProvider` lets you give a subtree its own cache, for example inside an iframe.

## 66: How do you render styled-components into an iframe?

Use `StyleSheetManager` with a `target` prop that points to the iframe's `head` element. The styles are then inserted inside the iframe instead of the main document. This is needed for tools that preview user-authored components.

```jsx
import { StyleSheetManager } from "styled-components";

export function Preview({ target, children }) {
  return <StyleSheetManager target={target}>{children}</StyleSheetManager>;
}
```

## 67: How do you test styled-components styles in Jest?

Use the `jest-styled-components` package. It adds a `toHaveStyleRule` matcher that checks a rule on a component's generated class. This is more precise than checking the rendered output, because it verifies the CSS itself.

```jsx
import { render } from "@testing-library/react";
import "jest-styled-components";
import { Button } from "./Button";

test("primary button has the blue background", () => {
  const { container } = render(<Button $primary>Save</Button>);
  expect(container.firstChild).toHaveStyleRule("background", "#2563eb");
});
```

## 68: How do you test Emotion styles in Jest?

The `@emotion/jest` package provides a serializer and a `toHaveStyleRule` matcher. Add the serializer in your Jest config, and the snapshots show the real CSS instead of random class names.

## 69: Can jsdom test the layout of a styled component?

No. jsdom does not run layout, so it cannot tell you the size or position of an element. It can check computed style values that you set, using `toHaveStyle` from `@testing-library/jest-dom`. For real layout and visual checks, use a browser test runner or a visual regression tool.

## 70: How do you keep snapshot tests stable with generated class names?

Use a serializer that replaces generated class names with readable ones. The Jest serializer from `jest-styled-components` does this and shows the CSS rules next to the markup. Without it, snapshots change every time a style changes.

## 71: What is the difference between the bundle size of styled-components and Emotion?

Both libraries add runtime code, and the exact size depends on the version and which parts you import. Check the size with a bundler analyzer on your own app, because published numbers change between releases. Choosing one based on size alone is rarely the right call.

## 72: How do you pass the theme into the css prop?

Use a function in the `css` prop. Emotion calls the function with the theme from context, so you can read tokens from it. This is the same idea as the `theme` prop in styled-components.

```jsx
/** @jsxImportSource @emotion/react */

export function Panel() {
  return (
    <div
      css={(theme) => ({
        background: theme.colors.surface,
        padding: 16,
      })}
    >
      Content
    </div>
  );
}
```

## 73: How do you change the theme at runtime?

Keep the theme in React state, and pass the new value to `ThemeProvider`. Every styled component below it reads the new theme and updates its styles. For a large app, prefer CSS variables for values that change often, because that avoids regenerating every class.

## 74: How do you style SVG icons with CSS-in-JS?

Use `currentColor` for the fill or stroke, so the icon follows the text color. Then set the color on the wrapper or the icon's styled component. This keeps icons consistent with the theme without a separate file for each color.

```jsx
const Icon = styled.svg`
  width: 16px;
  height: 16px;
  fill: currentColor;
`;

const Badge = styled.span`
  color: #2563eb;
`;
```

## 75: Why do styles from a styled component sometimes override other styles?

Each styled component has a single class, so its specificity is the same as a plain class selector. When two rules have equal specificity, the one that comes later in the stylesheet wins. The order depends on when the components were first rendered, so overrides can behave differently between pages. Cascade layers help here.

## 76: How do you write responsive type with CSS-in-JS?

Use `clamp()` for font sizes that scale between a minimum and a maximum. This avoids a media query for every size step. Keep the values in the theme so headings across the app stay in step.

```jsx
const Title = styled.h1`
  font-size: clamp(1.5rem, 1rem + 2vw, 2.5rem);
`;
```

## 77: How do you build a breakpoints helper?

Write a small function that returns a media query string for a named breakpoint. Components then call the helper instead of repeating the pixel values. This also makes it simple to change a breakpoint in one place.

```jsx
const breakpoints = { md: 768, lg: 1024 };

export const media = {
  md: (styles) => `
    @media (min-width: ${breakpoints.md}px) {
      ${styles}
    }
  `,
};

const Grid = styled.div`
  display: grid;
  ${media.md("grid-template-columns: 1fr 1fr;")}
`;
```

## 78: How do you use container queries in CSS-in-JS?

Set `container-type` on the parent, then nest an `@container` block in the child's styles. The child responds to the width of its container, not the window. This works well for reusable cards that appear in different layouts.

```jsx
const Wrapper = styled.div`
  container-type: inline-size;
`;

const Card = styled.article`
  display: block;

  @container (min-width: 480px) {
    display: flex;
  }
`;
```

## 79: How do you style pseudo elements?

Nest the pseudo element with `&::before` or `&::after`. Set `content` when you use the pseudo element for decoration. Pseudo elements are a common way to add icons or separators without extra markup.

```jsx
const Item = styled.li`
  &::before {
    content: "";
    display: inline-block;
    width: 6px;
    height: 6px;
    margin-right: 8px;
    background: #2563eb;
  }
`;
```

## 80: How do you load a font with createGlobalStyle?

Put an `@font-face` rule inside the global style. Point it at the font file, and set `font-display` so the text shows while the font loads. Load the global style once at the root of the app.

```jsx
const FontStyles = createGlobalStyle`
  @font-face {
    font-family: 'Inter';
    src: url('/fonts/inter.woff2') format('woff2');
    font-weight: 400 700;
    font-display: swap;
  }
`;
```

## 81: How do you reset browser styles with CSS-in-JS?

Write a reset in a global style component, and render it once near the root. Keep it small, covering box sizing, margins and image display. Do not reset every element, because that can break native form controls and lists.

## 82: How do keyframes avoid name collisions?

The `keyframes` helper hashes the animation's content and returns a name based on that hash. Two identical animations share one name, and two different animations get different names. You never have to pick a unique name yourself.

## 83: How do you use CSS grid with props?

Pass the number of columns as a prop, and build the `grid-template-columns` value in the template. This works well for layouts that change with data, such as a gallery with a set number of columns.

```jsx
const Gallery = styled.div`
  display: grid;
  grid-template-columns: repeat(${({ $columns = 3 }) => $columns}, 1fr);
  gap: 16px;
`;

<Gallery $columns={4}>{children}</Gallery>;
```

## 84: How do you merge class names from two styled components?

Pass the outer component's `className` to the inner one, or wrap the inner component with `styled()`. When you use `styled(Inner)`, the styles from `Inner` come first, and the new styles are added after them.

## 85: What is the difference between as and forwardedAs?

`as` changes the element the component renders. `forwardedAs` passes an `as` prop down to a component that is wrapped by the styled component. Use `forwardedAs` when the inner component itself accepts an `as` prop, such as a router link.

## 86: How do you wrap a styled component so it works with forwardRef?

A styled component already forwards refs, so you usually do not need extra code. If you wrap a styled component in your own component, use `forwardRef` in your wrapper and pass the ref down. Otherwise the ref ends up as `null` in the parent.

```jsx
import { forwardRef } from "react";
import styled from "styled-components";

const Input = styled.input`
  border: 1px solid #d1d5db;
`;

export const TextField = forwardRef(function TextField(props, ref) {
  return <Input ref={ref} {...props} />;
});
```

## 87: How does lazy loading interact with CSS-in-JS?

A styled component is created when its module loads, so its styles are added to the page when the component first renders. Lazy loading a route or a heavy component also delays its styles. This keeps the first load small, but it can cause a small layout shift if the styles arrive late.

## 88: How does code splitting affect styled component styles?

Each code chunk brings its own styled component definitions. The styles are inserted when the chunk loads and the component renders. This means unused components do not add CSS to the page, which is a benefit of the runtime approach.

## 89: What should you check when you upgrade styled-components from v5 to v6?

Read the v6 migration guide and check the breaking changes. Look at how the library is imported in tests and server code, and at any custom style sheet setup, because the options changed. Run the test suite and check the pages that use global styles, since style order can change.

## 90: How do you animate a component when it mounts?

Use a `keyframes` animation on the component's `animation` property. The animation runs once when the element appears in the DOM. For enter and exit effects that depend on state, a transition library or a state machine works better than a single keyframe.

## 91: How do you avoid mixing the style prop with CSS-in-JS?

Use the styled component's props for values that change, and avoid setting the same property in both places. Inline styles have higher priority than class-based styles, so a conflicting `style` prop can hide your theme changes. Keep one source of truth for each property.

## 92: How do you use the theme in createGlobalStyle?

Use a function in the template, the same as in a styled component. The global style receives the theme as a prop when the component is inside `ThemeProvider`. Read the tokens in the function body, and the global styles update when the theme changes.

## 93: Why does styled-components warn about unknown props?

A warning appears when a prop that is not a valid HTML attribute reaches a DOM element. The fix is to use a transient prop with a `$` prefix for styling values. If the prop belongs to a wrapped React component, the warning does not happen, because the component receives it.

## 94: How do you build a button with sizes and a shared base?

Put the shared rules in a base `css` block, and use a size map for the differences. The base keeps the button's core styles in one place, and the size map changes only what differs. This is a pattern you can reuse for inputs and cards.

```jsx
import styled, { css } from "styled-components";

const base = css`
  border: none;
  border-radius: 6px;
  font-weight: 600;
`;

const sizes = {
  sm: css`
    padding: 4px 10px;
    font-size: 14px;
  `,
  md: css`
    padding: 8px 16px;
    font-size: 16px;
  `,
};

export const Button = styled.button`
  ${base}
  ${({ $size = "md" }) => sizes[$size]}
`;
```

## 95: What causes a hydration mismatch with CSS-in-JS?

The server and the client must generate the same class names and the same style order. If the server output and the client output differ, React reports a mismatch. Common causes are random values in styles, and missing SSR setup that gives each side a different style sheet.

## 96: How do you read computed styles in a test?

Use `getComputedStyle` on the element, or `toHaveStyle` from jest-dom. jsdom computes the values from the inserted CSS, so you can check a property like `color`. It is still a limited check, because jsdom does not handle layout or some media queries.

## 97: How do you avoid a flash of unstyled content with server rendering?

Collect the styles on the server and put them in the HTML head before the body. The browser then has the styles before it paints the content. Without this step, the page shows unstyled markup first and then jumps when the client adds the styles.

## 98: How do you use Emotion in Next.js server components?

Server components cannot use context or hooks, and the `css` prop and `styled` components rely on both. Put the Emotion code in client components marked with `'use client'`. Keep the data fetching in server components and pass the data down as props.

## 99: What is stylis?

Stylis is a small CSS preprocessor that both styled-components and Emotion use. It parses the tagged template, adds vendor prefixes, handles nesting, and outputs flat CSS rules. This is why nested selectors and `&` work in both libraries.

## 100: How do you debug generated CSS?

Open the browser DevTools and inspect the element. The Styles panel shows the generated class and its rules. Use the Babel plugin for readable class names, and use the Jest serializer to see the CSS in test output.

# Advanced Questions (101-150)

## 101: How does styled-components generate and insert CSS?

When a styled component renders, the library builds a string of CSS from its template, with props applied. It runs the string through stylis, hashes the result, and uses the hash as the class name. If the class is new, the rules are written into a style sheet. The sheet groups rules by component, so the order matches the order the components were defined.

## 102: How does the Emotion cache decide whether to insert styles?

Emotion serializes the styles into a string and hashes it. The cache keeps a registry of hashes it already inserted. If the hash is in the registry, Emotion reuses the class name and does not insert anything. If not, it compiles the styles and inserts a new rule.

## 103: What is serialization in Emotion?

Serialization turns the styles, which can be objects, functions, arrays and template strings, into one flat string. The serializer also resolves interpolations using the current props and theme. The result is what gets hashed, so two components with the same final styles share one class.

## 104: Why is the runtime cost of CSS-in-JS a concern?

Each render with new style values can require serializing, hashing and inserting CSS on the main thread. This adds work on top of React's rendering. In a large list or a heavy interaction, that cost can show up as slow frames and poor input response.

## 105: How do you reduce the runtime cost of CSS-in-JS?

Keep styles static where you can, so they are computed once and reused. Move values that change often into CSS variables, which update without new class names. Limit the number of variants, and avoid creating styled components inside render. Measure the result, since the gain depends on the app.

## 106: What is the difference between runtime and zero-runtime CSS-in-JS?

Runtime libraries like styled-components and Emotion generate and insert CSS in the browser, while the app runs. Zero-runtime tools run the same kind of code at build time and write plain CSS files. The browser then loads static styles, and the JavaScript only has to apply class names.

## 107: What is vanilla-extract?

vanilla-extract is a zero-runtime library that writes styles in TypeScript files with a `.css.ts` extension. The build step turns them into static CSS and typed class names. It supports themes through `createTheme` and uses CSS variables for values that change at runtime. It is a good fit for component libraries and apps that care about static output.

## 108: What is Linaria?

Linaria is a zero-runtime library with an API close to styled-components. You write a styled template, and the build step extracts the CSS into a file. Styles that depend on props are turned into CSS variables, so the output stays static. It is a common choice for teams that want to move off a runtime library with a small change in code.

## 109: What is Panda CSS?

Panda CSS is a build-time styling system. You write styles with a `css` function or with style recipes, and Panda generates atomic CSS during the build. It has a typed set of tokens and conditions, such as breakpoints and hover states. The output is static CSS with no runtime engine.

## 110: What is StyleX?

StyleX is a styling library from Meta. You define styles with `stylex.create`, and you apply them with `stylex.props`. The build step turns each property into an atomic class, so the output is small and the runtime work is tiny. It is used in large apps, and it is designed to keep styles predictable with overrides.

## 111: Does Emotion have a zero-runtime option?

Emotion is a runtime library, and its Babel plugin mainly adds labels and minifies the code. It does not extract styles into static CSS files in the same way as zero-runtime tools. If you need zero runtime, use a library designed for it, or move to CSS files and CSS variables for the dynamic parts.

## 112: How does styled-components work with React Server Components?

Server components cannot use hooks or React context. styled-components relies on context for the theme and on client-side insertion for styles. You put styled components in client components marked with `'use client'`, and the server components pass them props. Check the current library docs for the exact setup, because the support changes between versions.

## 113: Why can't a server component read a ThemeProvider?

`ThemeProvider` uses React context, and context is a client-side feature. A server component renders once on the server, and it has no tree of providers that it can read from. The theme must be read in a client component, or passed as a prop from a parent client component.

## 114: How does React 18 concurrent rendering affect CSS-in-JS?

Concurrent rendering can start and stop a render, so a style inserted during render might not match the final committed UI. Libraries handle this by inserting styles in an effect that runs at commit time. The approach keeps styles in step with the DOM, and it avoids inserting rules for renders that never commit.

## 115: What is useInsertionEffect and why does CSS-in-JS use it?

`useInsertionEffect` is a React hook that runs before layout effects, and it is meant for libraries that insert styles. It runs after the DOM is updated but before any layout effect reads sizes. Using it lets the library add styles at the right time, without causing extra layout work in components.

## 116: How do cascade layers help with CSS-in-JS?

Cascade layers, written with `@layer`, let you put a group of styles in a named layer. Layers are ranked by order, and a rule in a later layer wins over an earlier one, no matter the specificity. You can place a reset or a library in a low layer, and component styles in a higher layer.

## 117: How do you put styled components in a cascade layer?

Wrap a global style in an `@layer` block, and declare the layer order once. Component styles can then sit in a higher layer. styled-components lets you write the `@layer` block inside a template, so the component styles and the global styles can be ordered together.

```jsx
import styled, { createGlobalStyle } from "styled-components";

const Layers = createGlobalStyle`
  @layer reset, base, components;
`;

const Button = styled.button`
  @layer components {
    & {
      padding: 8px 16px;
    }
  }
`;
```

## 118: What is the cost of many styled components in one list?

Each unique style combination creates its own class and its own rule. A list with thousands of items, where each item has different props, can create thousands of rules. Use a shared class for the common style, and only change the parts that differ.

## 119: How do you measure the cost of CSS-in-JS in an app?

Use the React DevTools Profiler to find slow renders. Use the Performance panel in the browser to see time spent in style recalculation and script. Compare a build with and without a heavy styled section to see the real cost.

## 120: How do you use CSS-in-JS with a strict Content Security Policy?

A strict policy blocks inline style tags without a nonce. Emotion accepts a nonce in `createCache`, and styled-components provides a way to pass the nonce through its style sheet setup. Check the current docs for the exact option. Avoid `unsafe-inline` for `style-src` if you can.

## 121: How do you SSR Emotion with streaming in React 18?

Streaming sends parts of the HTML before the whole tree has rendered, so the styles for later parts must be sent with their chunks. Use an extractor that collects the styles for each chunk, such as `useServerInsertedHTML` in Next.js. Without it, styles can arrive late and cause a flash.

## 122: What does extractCritical do?

`extractCritical` from `@emotion/server` runs the rendered HTML through Emotion's cache and returns the CSS it used and the class names. You put the CSS in a style tag in the head. On the client, Emotion reads the class names it finds in the markup and reuses the inserted styles.

## 123: Why must styled-components server sheets be created per request?

A sheet holds the styles collected during one render. If you reuse a sheet across requests, styles from one user's page can end up in another user's response. Creating a new sheet for each request keeps the output clean and avoids memory growth.

## 124: How do you prevent global state from leaking across server requests?

Create the cache or sheet inside the request handler, not at module level. Pass it down through a provider so each render gets its own instance. The same rule applies to any global state, such as a theme that is mutated on the server.

## 125: How does CSS-in-JS affect CSS size in production?

Each unique style creates a rule, and rules for components that a page never renders can still be in the bundle if the module is imported. Runtime libraries add the rules only when components render, which keeps the output lean for most pages. Zero-runtime tools output one static file, so unused rules are removed at build time.

## 126: How does tree shaking work with CSS-in-JS?

Tree shaking removes unused JavaScript exports, so an unused styled component can drop out of the bundle. The CSS it would have produced goes with it. The limit is side effects, such as a global style component that is imported but never removed from the tree. Mark side-effect-free modules in `package.json` to help the bundler.

## 127: How would you migrate from styled-components to a zero-runtime library?

Start with one leaf component, not the whole app. Choose a library whose API is close to what the team already uses, such as Linaria for a styled-components look, or StyleX for atomic output. Move components one by one, check the visual output with screenshots, and remove the runtime library once no file imports it.

## 128: What is the status of styled-components, and what would you choose for a new project in 2026?

styled-components has been in maintenance mode since early 2025. Bug fixes and security fixes still ship, but it is not getting major new features. For a new project, consider a zero-runtime option such as vanilla-extract, StyleX or Panda CSS, especially if you use server components or need low runtime cost. If the team already knows styled-components well, keeping v6 is a reasonable choice for a small app, as long as the team tracks security updates.

## 129: What is the status of Emotion 11?

Emotion 11 has been the stable major version for several years. It is a runtime library that still works well with React and server rendering. Updates are less frequent than in the early years, so check the release history before you commit to it for a long-lived product. Most projects can keep using it without problems.

## 130: How would you design a theme that works with static extraction and runtime switching?

Put the design tokens in CSS variables, set on `:root` or a theme class. Components use `var()` for colors and spacing, so the static CSS stays fixed. Switching the theme only changes the variables or a class on the root element. This works well with zero-runtime tools, because the values are not known until the browser runs.

## 131: What are design tokens, and how do CSS variables help?

Design tokens are named values for color, spacing, type and motion, shared across the product. CSS variables store those values in the browser, so any stylesheet or inline style can read them. A change to one variable updates every element that uses it, which is faster than regenerating CSS.

## 132: How do you avoid specificity problems in a large CSS-in-JS app?

Keep every component's style to a single class where possible, and avoid deep nested selectors. Use cascade layers to order the global, library and component styles. Keep the number of overrides small, and treat an override as a sign that a prop or a variant is missing.

## 133: How do you switch themes without re-rendering the whole tree?

Put the theme on the root element as a class or data attribute, and define the tokens as CSS variables under each theme selector. The browser updates the styles, and React does not need to re-render. This is much cheaper than passing a new theme object through context on every change.

```jsx
const Themes = createGlobalStyle`
  :root {
    --bg: #ffffff;
  }

  [data-theme='dark'] {
    --bg: #111827;
  }
`;
```

## 134: How do you handle a third-party stylesheet that conflicts with CSS-in-JS?

Put the third-party styles in a lower cascade layer, so your component layer wins. If the library is loaded as a global file, you can also scope it with a wrapper class. Avoid `!important` as a first fix, because it makes later overrides harder.

## 135: How do you structure a component library built with styled-components?

Export each component from a package, and list styled-components as a peer dependency. Define the theme contract, the token names and their types, in one place. Keep styles inside the components, and avoid global styles inside the library, so consuming apps can set their own theme.

## 136: What are the trade-offs of publishing a component library with a runtime CSS-in-JS library?

Consuming apps must install the same library version, or you get duplicate style sheets and cache conflicts. Peer dependencies help, but mismatched majors still cause trouble. Zero-runtime output is simpler for consumers, because the library ships static CSS files that any build can use.

## 137: Why do duplicate styled-components versions cause problems?

Each copy has its own style sheet and its own component ID counter. Two copies can insert rules in different orders, so styles from one copy can override the other unexpectedly. The fix is to deduplicate the package in the lockfile, and to check that only one version is installed.

## 138: What goes wrong with two Emotion instances on one page?

Each instance has its own cache, and the keys can collide if they share the same `key` option. The second instance may not see the styles that the first one inserted, which leads to duplicate or missing rules. Give each cache a unique key, or deduplicate the packages so there is one instance.

## 139: How do you avoid flicker in development mode?

Development mode adds extra work, such as readable names and warnings, and styles may arrive a moment later. Check that hot module replacement keeps the style sheet in place. If the flicker stays, compare with a production build, because a real flicker is usually a timing problem in server rendering.

## 140: How do you debug a style that is not applied?

Inspect the element in DevTools and check the rule list. Look for a rule that is struck through, which means a later rule won. Check whether the class name is the one you expect, and whether two copies of the library are loaded. Then check the order of cascade layers and the specificity of the selector.

## 141: What happens when styles are inserted after the first paint?

The browser paints the page without the styles, and then the styles apply and the layout changes. This is a flash of unstyled content. Server rendering with the styles in the HTML head, or a zero-runtime tool with static CSS, avoids this.

## 142: How do you use styled-components in a micro frontend setup?

Each micro frontend may load its own copy of the library, which creates separate style sheets. Share one version through module federation or a shared dependency. Use `StyleSheetManager` to control where the styles go if a micro frontend renders into an iframe or a shadow root.

## 143: How does CSS-in-JS affect Core Web Vitals?

Runtime style insertion can add main thread work, which can delay interaction and slow the response to input. If styles arrive late, they can also cause layout shifts. Server rendering and zero-runtime output reduce both risks. Measure the real pages, since the effect depends on how many styles the page creates.

## 144: How do you test visual changes to styled components?

Use Storybook to show each component in its states, and run visual regression tests on the stories. Tools such as Chromatic or Playwright screenshots catch changes that unit tests miss. Unit tests check the logic and the CSS rules, while visual tests check how the page looks.

## 145: How do you design a theme API for a product with several brands?

Keep one set of token names, and make each brand supply its own values. Put the brand values in separate theme objects or CSS variable sets. Components read only the token names, so they work for every brand without changes.

## 146: A page with 5,000 table cells is slow because each cell has props-based styles. How do you fix it?

First, measure the render to confirm that style work is the cost. Then remove the per-cell styles, and move the varying values into a few classes or CSS variables on the row. Make the cell component a plain element with a shared class, and apply the state through data attributes if needed.

## 147: After upgrading to v6, a library's styles stopped working. How do you investigate?

Check whether two copies of styled-components are installed, since that is a common cause. Look at the order of the style sheets in the DOM, and check whether the library's styles are in a layer or a global stylesheet. Read the migration guide for changes to the style sheet setup, and test a minimal example to narrow the problem.

## 148: A security review requires a strict CSP with no unsafe-inline. What do you do?

Generate a random nonce per request on the server, and send it in the CSP header. Pass the same nonce to the CSS-in-JS library, so every style tag gets it. Emotion has a `nonce` option on `createCache`. Test the page in the browser, because the console shows blocked styles.

## 149: How would you choose a CSS-in-JS approach for a new React app with heavy SSR and server components?

I would avoid a runtime library that depends on context in server components. A zero-runtime option such as vanilla-extract, StyleX or Panda CSS gives static CSS that works in server components without a provider. Use CSS variables for values that change at runtime. If the team needs a styled API, Linaria is a closer fit to styled-components.

## 150: You inherit a large styled-components codebase. What is your plan?

First, check the version and the dependency tree, and make sure only one copy is installed. Keep the library updated for security fixes, and avoid adding new styled-components code in new features if a zero-runtime option is planned. Migrate in small steps, one feature at a time, and compare screenshots before and after each change.
