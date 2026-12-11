# Lucide React Interview Questions and Answers

_Last updated: December 11, 2026_

This file has 150 questions and answers about lucide-react, the React package of the Lucide icon set: 50 easy, 50 moderate and 50 advanced. The answers target lucide-react 1.90.0, the latest release on npm, and call out what changed from the 0.x line, such as the removal of brand icons and the move from absoluteStrokeWidth to nonScalingStroke. Code examples use TypeScript, TSX, React and Next.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is lucide-react?](#1-what-is-lucide-react)
- [2: How do you install lucide-react?](#2-how-do-you-install-lucide-react)
- [3: How do you import an icon from lucide-react?](#3-how-do-you-import-an-icon-from-lucide-react)
- [4: What does the size prop control?](#4-what-does-the-size-prop-control)
- [5: How does the color prop work and what is its default?](#5-how-does-the-color-prop-work-and-what-is-its-default)
- [6: What is the default stroke width, and how do you change it?](#6-what-is-the-default-stroke-width-and-how-do-you-change-it)
- [7: What does the absoluteStrokeWidth prop do?](#7-what-does-the-absolutestrokewidth-prop-do)
- [8: What replaced absoluteStrokeWidth in lucide-react 1.x?](#8-what-replaced-absolutestrokewidth-in-lucide-react-1x)
- [9: How do you style a Lucide icon with Tailwind CSS?](#9-how-do-you-style-a-lucide-icon-with-tailwind-css)
- [10: Why does a Lucide icon render with aria-hidden set to true?](#10-why-does-a-lucide-icon-render-with-aria-hidden-set-to-true)
- [11: How do you make an icon accessible to screen readers?](#11-how-do-you-make-an-icon-accessible-to-screen-readers)
- [12: How do you attach a click handler to an icon?](#12-how-do-you-attach-a-click-handler-to-an-icon)
- [13: What element does a Lucide icon render?](#13-what-element-does-a-lucide-icon-render)
- [14: How do you attach a ref to a Lucide icon?](#14-how-do-you-attach-a-ref-to-a-lucide-icon)
- [15: How do you put an icon and a label inside a button?](#15-how-do-you-put-an-icon-and-a-label-inside-a-button)
- [16: What is the difference between the size prop and a CSS width?](#16-what-is-the-difference-between-the-size-prop-and-a-css-width)
- [17: How do you make an icon match the color of surrounding text?](#17-how-do-you-make-an-icon-match-the-color-of-surrounding-text)
- [18: How do you rotate or flip an icon?](#18-how-do-you-rotate-or-flip-an-icon)
- [19: What does the LucideIcon type describe?](#19-what-does-the-lucideicon-type-describe)
- [20: What does the LucideProps type describe?](#20-what-does-the-lucideprops-type-describe)
- [21: Where do you find the name of an icon?](#21-where-do-you-find-the-name-of-an-icon)
- [22: How do you render an icon chosen at runtime?](#22-how-do-you-render-an-icon-chosen-at-runtime)
- [23: What is the difference between a default and a named import?](#23-what-is-the-difference-between-a-default-and-a-named-import)
- [24: Does importing from lucide-react add every icon to the bundle?](#24-does-importing-from-lucide-react-add-every-icon-to-the-bundle)
- [25: What class names does an icon's SVG receive?](#25-what-class-names-does-an-icons-svg-receive)
- [26: How do you render an icon conditionally?](#26-how-do-you-render-an-icon-conditionally)
- [27: How do you size icons responsively?](#27-how-do-you-size-icons-responsively)
- [28: What is the difference between nonScalingStroke and absoluteStrokeWidth?](#28-what-is-the-difference-between-nonscalingstroke-and-absolutestrokewidth)
- [29: How do you place an icon in a list item with text?](#29-how-do-you-place-an-icon-in-a-list-item-with-text)
- [30: What React versions does lucide-react support?](#30-what-react-versions-does-lucide-react-support)
- [31: How do you use lucide-react in a Vite and React project?](#31-how-do-you-use-lucide-react-in-a-vite-and-react-project)
- [32: How do you use lucide-react in a Next.js App Router page?](#32-how-do-you-use-lucide-react-in-a-nextjs-app-router-page)
- [33: Does a Lucide icon need the use client directive?](#33-does-a-lucide-icon-need-the-use-client-directive)
- [34: What is the license of lucide-react?](#34-what-is-the-license-of-lucide-react)
- [35: What is the default icon size?](#35-what-is-the-default-icon-size)
- [36: How do you pass an SVG attribute that is not a named prop?](#36-how-do-you-pass-an-svg-attribute-that-is-not-a-named-prop)
- [37: How do you give an icon a title?](#37-how-do-you-give-an-icon-a-title)
- [38: What happens if you import an icon name that does not exist?](#38-what-happens-if-you-import-an-icon-name-that-does-not-exist)
- [39: How is lucide-react different from the lucide package?](#39-how-is-lucide-react-different-from-the-lucide-package)
- [40: How do you explicitly hide an icon from assistive technology?](#40-how-do-you-explicitly-hide-an-icon-from-assistive-technology)
- [41: How do you change an icon color on hover with Tailwind?](#41-how-do-you-change-an-icon-color-on-hover-with-tailwind)
- [42: How do you animate an icon with a CSS transition?](#42-how-do-you-animate-an-icon-with-a-css-transition)
- [43: What does lucide-react export besides icon components?](#43-what-does-lucide-react-export-besides-icon-components)
- [44: How do you use an icon as a link?](#44-how-do-you-use-an-icon-as-a-link)
- [45: How do you list all available icon names?](#45-how-do-you-list-all-available-icon-names)
- [46: What naming convention does lucide-react use?](#46-what-naming-convention-does-lucide-react-use)
- [47: Why do icons have a lucide-name class in the DOM?](#47-why-do-icons-have-a-lucide-name-class-in-the-dom)
- [48: How do you make an icon fill with color?](#48-how-do-you-make-an-icon-fill-with-color)
- [49: What is the difference between rendering an icon component and storing a React element?](#49-what-is-the-difference-between-rendering-an-icon-component-and-storing-a-react-element)
- [50: Can you change an icon's stroke line cap and join?](#50-can-you-change-an-icons-stroke-line-cap-and-join)

### Moderate Questions (51-100)

- [51: How do you set shared icon defaults with LucideProvider?](#51-how-do-you-set-shared-icon-defaults-with-lucideprovider)
- [52: How do provider defaults and per-icon props combine?](#52-how-do-provider-defaults-and-per-icon-props-combine)
- [53: What does useLucideContext return?](#53-what-does-uselucidecontext-return)
- [54: How do you build a reusable icon wrapper with a fixed style?](#54-how-do-you-build-a-reusable-icon-wrapper-with-a-fixed-style)
- [55: What is the Icon component for?](#55-what-is-the-icon-component-for)
- [56: How do you create a custom icon component with createLucideIcon?](#56-how-do-you-create-a-custom-icon-component-with-createlucideicon)
- [57: What is the older createLucideIcon signature?](#57-what-is-the-older-createlucideicon-signature)
- [58: What do aliases do in createLucideIcon?](#58-what-do-aliases-do-in-createlucideicon)
- [59: What is @lucide/lab and how do you use it?](#59-what-is-lucidelab-and-how-do-you-use-it)
- [60: How do you add a custom SVG that looks like a Lucide icon?](#60-how-do-you-add-a-custom-svg-that-looks-like-a-lucide-icon)
- [61: How do you use DynamicIcon?](#61-how-do-you-use-dynamicicon)
- [62: How does the fallback prop of DynamicIcon work?](#62-how-does-the-fallback-prop-of-dynamicicon-work)
- [63: What are the trade-offs of DynamicIcon?](#63-what-are-the-trade-offs-of-dynamicicon)
- [64: How does dynamicIconImports work?](#64-how-does-dynamiciconimports-work)
- [65: When do you choose DynamicIcon over static imports?](#65-when-do-you-choose-dynamicicon-over-static-imports)
- [66: How much does importing the whole barrel cost?](#66-how-much-does-importing-the-whole-barrel-cost)
- [67: Why can a barrel import slow development down?](#67-why-can-a-barrel-import-slow-development-down)
- [68: How does Next.js optimizePackageImports help with lucide-react?](#68-how-does-nextjs-optimizepackageimports-help-with-lucide-react)
- [69: How do you configure optimizePackageImports?](#69-how-do-you-configure-optimizepackageimports)
- [70: How does tree shaking apply to lucide-react?](#70-how-does-tree-shaking-apply-to-lucide-react)
- [71: How do you measure how many icons you ship?](#71-how-do-you-measure-how-many-icons-you-ship)
- [72: Why does the sideEffects flag matter for icon libraries?](#72-why-does-the-sideeffects-flag-matter-for-icon-libraries)
- [73: How do you use lucide-react in React Server Components?](#73-how-do-you-use-lucide-react-in-react-server-components)
- [74: How does DynamicIcon behave during server rendering?](#74-how-does-dynamicicon-behave-during-server-rendering)
- [75: How do you test a component that renders a Lucide icon with React Testing Library?](#75-how-do-you-test-a-component-that-renders-a-lucide-icon-with-react-testing-library)
- [76: How do you query an icon by its class name in a test?](#76-how-do-you-query-an-icon-by-its-class-name-in-a-test)
- [77: How do you query an icon by its accessible role in a test?](#77-how-do-you-query-an-icon-by-its-accessible-role-in-a-test)
- [78: Are snapshot tests a good fit for icon output?](#78-are-snapshot-tests-a-good-fit-for-icon-output)
- [79: How do you mock lucide-react in Vitest or Jest?](#79-how-do-you-mock-lucide-react-in-vitest-or-jest)
- [80: How do you replace a brand icon that lucide-react removed?](#80-how-do-you-replace-a-brand-icon-that-lucide-react-removed)
- [81: What is the current name for the Home icon?](#81-what-is-the-current-name-for-the-home-icon)
- [82: How do you find the current name of a renamed icon?](#82-how-do-you-find-the-current-name-of-a-renamed-icon)
- [83: How do old aliased names behave in lucide-react 1.x?](#83-how-do-old-aliased-names-behave-in-lucide-react-1x)
- [84: How do you migrate from lucide-react 0.x to 1.x?](#84-how-do-you-migrate-from-lucide-react-0x-to-1x)
- [85: How do you build an icon picker from an API response?](#85-how-do-you-build-an-icon-picker-from-an-api-response)
- [86: How do you type a prop that accepts any Lucide icon?](#86-how-do-you-type-a-prop-that-accepts-any-lucide-icon)
- [87: How do you type a prop that accepts a fixed list of icon names?](#87-how-do-you-type-a-prop-that-accepts-a-fixed-list-of-icon-names)
- [88: How do you build an icon registry for a design system?](#88-how-do-you-build-an-icon-registry-for-a-design-system)
- [89: How do you forward a ref through a custom icon wrapper?](#89-how-do-you-forward-a-ref-through-a-custom-icon-wrapper)
- [90: How do Lucide icons fit with shadcn UI buttons?](#90-how-do-lucide-icons-fit-with-shadcn-ui-buttons)
- [91: How do you keep icons in step with dark mode?](#91-how-do-you-keep-icons-in-step-with-dark-mode)
- [92: How do you combine the size prop with Tailwind size classes?](#92-how-do-you-combine-the-size-prop-with-tailwind-size-classes)
- [93: How do you animate a loading spinner with lucide-react?](#93-how-do-you-animate-a-loading-spinner-with-lucide-react)
- [94: How do you layer two icons into one visual?](#94-how-do-you-layer-two-icons-into-one-visual)
- [95: How do you create a filled version of an outline icon?](#95-how-do-you-create-a-filled-version-of-an-outline-icon)
- [96: When should you pass the title prop to an icon?](#96-when-should-you-pass-the-title-prop-to-an-icon)
- [97: How do you document icons in Storybook?](#97-how-do-you-document-icons-in-storybook)
- [98: How do you avoid layout shift when DynamicIcon loads?](#98-how-do-you-avoid-layout-shift-when-dynamicicon-loads)
- [99: How do you check whether icons slow a page down?](#99-how-do-you-check-whether-icons-slow-a-page-down)
- [100: How do you choose an icon size for touch targets?](#100-how-do-you-choose-an-icon-size-for-touch-targets)

### Advanced Questions (101-150)

- [101: How does lucide-react turn icon data into a React element?](#101-how-does-lucide-react-turn-icon-data-into-a-react-element)
- [102: What does the Icon component do with provider defaults?](#102-what-does-the-icon-component-do-with-provider-defaults)
- [103: Why do icons use forwardRef, and what does the ref point to?](#103-why-do-icons-use-forwardref-and-what-does-the-ref-point-to)
- [104: How does the library decide whether to add aria-hidden?](#104-how-does-the-library-decide-whether-to-add-aria-hidden)
- [105: What are the risks of the aria-hidden default on icon-only buttons?](#105-what-are-the-risks-of-the-aria-hidden-default-on-icon-only-buttons)
- [106: How does the class list get built?](#106-how-does-the-class-list-get-built)
- [107: How are provider and per-icon class names merged?](#107-how-are-provider-and-per-icon-class-names-merged)
- [108: How does absoluteStrokeWidth compute the stroke?](#108-how-does-absolutestrokewidth-compute-the-stroke)
- [109: How does nonScalingStroke work, and what are its limits?](#109-how-does-nonscalingstroke-work-and-what-are-its-limits)
- [110: Why does a 16 pixel icon look heavy at the default stroke width?](#110-why-does-a-16-pixel-icon-look-heavy-at-the-default-stroke-width)
- [111: How do you design an icon layer that you can swap later?](#111-how-do-you-design-an-icon-layer-that-you-can-swap-later)
- [112: How do you build a typed icon registry for a large product?](#112-how-do-you-build-a-typed-icon-registry-for-a-large-product)
- [113: What is the cost of rendering hundreds of icons on one page?](#113-what-is-the-cost-of-rendering-hundreds-of-icons-on-one-page)
- [114: When is a sprite sheet better than inline SVG components?](#114-when-is-a-sprite-sheet-better-than-inline-svg-components)
- [115: How would you generate a sprite from Lucide icon data?](#115-how-would-you-generate-a-sprite-from-lucide-icon-data)
- [116: How do you stop icon-heavy components from re-rendering?](#116-how-do-you-stop-icon-heavy-components-from-re-rendering)
- [117: How does DynamicIcon handle a name change?](#117-how-does-dynamicicon-handle-a-name-change)
- [118: How would you preload a dynamic icon before it is shown?](#118-how-would-you-preload-a-dynamic-icon-before-it-is-shown)
- [119: How do bundlers split dynamic icon imports?](#119-how-do-bundlers-split-dynamic-icon-imports)
- [120: How does the removal of brand icons affect a long-lived product?](#120-how-does-the-removal-of-brand-icons-affect-a-long-lived-product)
- [121: How do you audit an app for removed brand icons?](#121-how-do-you-audit-an-app-for-removed-brand-icons)
- [122: How are alias class names emitted?](#122-how-are-alias-class-names-emitted)
- [123: How do you avoid naming collisions with your own components?](#123-how-do-you-avoid-naming-collisions-with-your-own-components)
- [124: How do you test for hydration mismatches caused by icons?](#124-how-do-you-test-for-hydration-mismatches-caused-by-icons)
- [125: How do you avoid a hydration mismatch when an icon depends on client state?](#125-how-do-you-avoid-a-hydration-mismatch-when-an-icon-depends-on-client-state)
- [126: How do you handle the "Name in Lucide DynamicIcon not found" error?](#126-how-do-you-handle-the-name-in-lucide-dynamicicon-not-found-error)
- [127: How does DynamicIcon interact with React Suspense?](#127-how-does-dynamicicon-interact-with-react-suspense)
- [128: How would you build an icon picker with hundreds of icons?](#128-how-would-you-build-an-icon-picker-with-hundreds-of-icons)
- [129: How do you handle directional icons in right-to-left layouts?](#129-how-do-you-handle-directional-icons-in-right-to-left-layouts)
- [130: How do you compare lucide-react with react-icons for a large app?](#130-how-do-you-compare-lucide-react-with-react-icons-for-a-large-app)
- [131: How do Heroicons, Phosphor and Lucide compare?](#131-how-do-heroicons-phosphor-and-lucide-compare)
- [132: How does lucide-react compare with icon fonts such as Font Awesome?](#132-how-does-lucide-react-compare-with-icon-fonts-such-as-font-awesome)
- [133: How do you evaluate an icon library before adopting it?](#133-how-do-you-evaluate-an-icon-library-before-adopting-it)
- [134: How do you handle an icon rename across a large codebase?](#134-how-do-you-handle-an-icon-rename-across-a-large-codebase)
- [135: How does the React peer range matter when you use React 19?](#135-how-does-the-react-peer-range-matter-when-you-use-react-19)
- [136: Why does a duplicate React copy break icons in a micro frontend?](#136-why-does-a-duplicate-react-copy-break-icons-in-a-micro-frontend)
- [137: How do you drive icon size and stroke from CSS variables?](#137-how-do-you-drive-icon-size-and-stroke-from-css-variables)
- [138: What are the trade-offs between CSS sizing and the size prop?](#138-what-are-the-trade-offs-between-css-sizing-and-the-size-prop)
- [139: How do you keep icon colors correct across themes without repeating props?](#139-how-do-you-keep-icon-colors-correct-across-themes-without-repeating-props)
- [140: How do you add an icon that is missing from Lucide?](#140-how-do-you-add-an-icon-that-is-missing-from-lucide)
- [141: How would you load icons across micro apps with caching?](#141-how-would-you-load-icons-across-micro-apps-with-caching)
- [142: How do you measure the real bundle contribution of lucide-react in a Next.js build?](#142-how-do-you-measure-the-real-bundle-contribution-of-lucide-react-in-a-nextjs-build)
- [143: How do you use icons in React Native?](#143-how-do-you-use-icons-in-react-native)
- [144: How do you use lucide-react in a static export site?](#144-how-do-you-use-lucide-react-in-a-static-export-site)
- [145: How do you migrate from react-feather to lucide-react?](#145-how-do-you-migrate-from-react-feather-to-lucide-react)
- [146: What security risks come from spreading props onto an icon?](#146-what-security-risks-come-from-spreading-props-onto-an-icon)
- [147: How do you keep icon choices consistent across teams?](#147-how-do-you-keep-icon-choices-consistent-across-teams)
- [148: What does the ISC license mean for commercial use?](#148-what-does-the-isc-license-mean-for-commercial-use)
- [149: Scenario: an axe scan flags an icon-only navigation bar. What do you do?](#149-scenario-an-axe-scan-flags-an-icon-only-navigation-bar-what-do-you-do)
- [150: Scenario: the JavaScript bundle grew after adding icons. How do you diagnose it?](#150-scenario-the-javascript-bundle-grew-after-adding-icons-how-do-you-diagnose-it)

---

# Easy Questions (1-50)

## 1: What is lucide-react?

lucide-react is the React component package for Lucide, an open source icon set that is a maintained fork of Feather. Each icon is exported as a React component that renders an inline SVG. The package is ISC licensed, supports React 16.5 and later through its peer dependency range, and is tree shakable, so you only ship the icons you import.

## 2: How do you install lucide-react?

Install it with your package manager of choice. Lucide does not require any global setup or CSS file.

```bash
npm install lucide-react
# or
pnpm add lucide-react
```

## 3: How do you import an icon from lucide-react?

Import the icon by its PascalCase name as a named import. Each icon is a function component, so you render it like any other JSX element.

```tsx
import { House, Search } from "lucide-react";

export function Toolbar() {
  return (
    <nav>
      <House />
      <Search />
    </nav>
  );
}
```

## 4: What does the size prop control?

The size prop sets both the width and the height attribute of the rendered SVG to the same value. The default is 24, and it accepts a number or a string such as "1.5rem". Because it writes width and height attributes, a CSS width or height rule on the element can still override it.

```tsx
<House size={32} />
<House size="1.5rem" />
```

## 5: How does the color prop work and what is its default?

The color prop sets the stroke color of the icon. When you do not pass it, the default is currentColor, so the icon takes the text color of its parent. That makes icons follow the surrounding text color automatically, including in dark mode.

```tsx
<p className="text-slate-700">
  <House color="teal" /> Home
  <Search /> {/* uses currentColor, which is slate-700 */}
</p>
```

## 6: What is the default stroke width, and how do you change it?

The default stroke width is 2. Pass the strokeWidth prop to make the lines thicker or thinner. Thinner strokes suit small icons and heavier strokes suit large ones or bold UIs.

```tsx
<Search strokeWidth={1.5} />
<Search strokeWidth={3} size={48} />
```

## 7: What does the absoluteStrokeWidth prop do?

absoluteStrokeWidth keeps the visible stroke thickness constant as the icon size changes. Without it, the stroke scales with the SVG viewBox, so a large icon gets thick lines. The prop is deprecated in lucide-react 1.x, so prefer nonScalingStroke for new code.

## 8: What replaced absoluteStrokeWidth in lucide-react 1.x?

The nonScalingStroke prop replaces absoluteStrokeWidth. Lucide marks absoluteStrokeWidth as deprecated in the type declarations, and nonScalingStroke applies the SVG vector-effect attribute with the value non-scaling-stroke to the child shapes. Both props still work in 1.90.0, but new code should use nonScalingStroke.

```tsx
<Search size={48} strokeWidth={2} nonScalingStroke />
```

## 9: How do you style a Lucide icon with Tailwind CSS?

Pass a className prop, and Tailwind utilities apply to the SVG element. Because icons use currentColor, a text color utility such as text-rose-600 colors the stroke. Size utilities such as h-5 w-5 also work, and they override the width and height attributes set by the size prop.

```tsx
<Search className="h-5 w-5 text-rose-600" />
```

## 10: Why does a Lucide icon render with aria-hidden set to true?

lucide-react checks the props you pass for an accessible name, which means any aria-* attribute, a role, or a title. If none is present, it adds aria-hidden="true" to the SVG so screen readers skip decorative icons. This is a sensible default, because most icons sit beside text that already says what they mean.

## 11: How do you make an icon accessible to screen readers?

Give the icon an accessible name when it carries meaning on its own. Use aria-label on the icon, or add role="img" with an aria-label, so the icon is no longer hidden. If the icon sits next to visible text, leave the default alone.

```tsx
<Search aria-label="Search" role="img" />
```

## 12: How do you attach a click handler to an icon?

Icons forward unknown props to the underlying SVG, so onClick works like it does on any SVG element. For a clickable icon, wrap it in a button, because a raw SVG is not keyboard focusable and has no button role. Put the accessible name on the button rather than the icon.

```tsx
<button type="button" onClick={openMenu} aria-label="Open menu">
  <Menu />
</button>
```

## 13: What element does a Lucide icon render?

Each icon renders an svg element. Lucide builds the element from its icon data, so the output has a viewBox, a stroke-width attribute, a class list that starts with lucide, and child path, line, circle or rect elements. You can inspect the rendered DOM to see these attributes.

## 14: How do you attach a ref to a Lucide icon?

Icons are forwardRef components, so a ref points to the underlying SVGSVGElement. This is useful for measuring the icon or reading its bounding box. Use the ref prop the same way you would with any React component.

```tsx
import { useRef, useEffect } from "react";
import { Loader } from "lucide-react";

export function Spinner() {
  const ref = useRef<SVGSVGElement>(null);
  useEffect(() => {
    console.log(ref.current?.getBoundingClientRect().width);
  }, []);
  return <Loader ref={ref} />;
}
```

## 15: How do you put an icon and a label inside a button?

Place the icon before the text inside the button, and give the icon a small size and a gap utility. Since the text names the button, the icon stays decorative and keeps its default aria-hidden. The button itself needs no extra aria-label.

```tsx
<button className="inline-flex items-center gap-2">
  <Save size={16} />
  Save changes
</button>
```

## 16: What is the difference between the size prop and a CSS width?

The size prop writes width and height attributes on the SVG, which set the intrinsic size. A CSS width or height rule takes precedence over those attributes, so it can resize the icon in responsive layouts. Use size for a fixed default and CSS for breakpoints or design tokens.

## 17: How do you make an icon match the color of surrounding text?

Do nothing special, because the default color is currentColor. The icon inherits the color property of its parent element. Avoid passing a hard-coded color when you want theme support, since a hard-coded value will not change with the theme.

## 18: How do you rotate or flip an icon?

Use a CSS transform utility on the className. For a rotation, add rotate-90 or a custom transform. For a horizontal flip, use scale-x-[-1] in Tailwind, which is useful for mirrored arrows in right-to-left layouts.

```tsx
<ChevronRight className="rotate-90 transition-transform" />
<ArrowRight className="scale-x-[-1]" />
```

## 19: What does the LucideIcon type describe?

LucideIcon is the type of an icon component exported by lucide-react. It is a forwardRef component that accepts the icon props and an SVG ref. Use it to type props that receive an icon component, such as a menu item that takes an icon.

```tsx
import type { LucideIcon } from "lucide-react";

type MenuItemProps = { label: string; icon: LucideIcon };

export function MenuItem({ label, icon: Icon }: MenuItemProps) {
  return (
    <li>
      <Icon size={16} /> {label}
    </li>
  );
}
```

## 20: What does the LucideProps type describe?

LucideProps is the props type for Lucide icon components. It extends the SVG attributes and a ref, and it adds size, the deprecated absoluteStrokeWidth, and nonScalingStroke. Use it when you wrap an icon and want to accept the same props.

```tsx
import type { LucideProps } from "lucide-react";
import { Search } from "lucide-react";

export function SearchIcon(props: LucideProps) {
  return <Search {...props} />;
}
```

## 21: Where do you find the name of an icon?

Search the catalog at lucide.dev, which shows each icon with its React export name. The PascalCase name is the export, and the kebab-case name is the class suffix in the rendered SVG, for example Search is lucide-search. Check the site when you are unsure, because some names have changed across major versions.

## 22: How do you render an icon chosen at runtime?

Store the component in a variable or pass it as a prop, then render it with JSX. Always use a capitalized variable name, because lowercase JSX tags are treated as DOM elements. This works for a fixed list of icons you import yourself.

```tsx
import { Home, Settings } from "lucide-react";

const icons = { home: Home, settings: Settings };

export function Icon({ name }: { name: keyof typeof icons }) {
  const Icon = icons[name];
  return <Icon size={18} />;
}
```

## 23: What is the difference between a default and a named import?

The normal pattern is a named import such as import { House } from 'lucide-react'. Named imports let bundlers see exactly which icons you use and drop the rest. Avoid importing the whole namespace as a single object in application code, because that makes it harder for the bundler to keep the output small.

## 24: Does importing from lucide-react add every icon to the bundle?

No. The package is marked as having no side effects, and each icon lives in its own module, so bundlers that tree shake only include the icons you reference. Importing a few icons from the root entry adds only those icons to the output in a modern bundler.

## 25: What class names does an icon's SVG receive?

Each SVG gets the class lucide plus a class named after the icon, such as lucide-house, and aliases add their own classes too. Any className you pass is merged after these. Use these classes for tests and CSS selectors, but avoid styling icons by relying on their generated class names in production.

```css
.lucide-house {
  opacity: 0.9;
}
```

## 26: How do you render an icon conditionally?

Use a normal JSX conditional, such as a ternary or the && operator, to choose whether the icon appears. Icons are plain components, so there is no special API for hiding them. When the icon is decorative and the condition changes the text too, keep the two in sync so screen readers get the same meaning.

```tsx
{
  isSaving ? <Loader className="animate-spin" /> : <Save />;
}
```

## 27: How do you size icons responsively?

Use Tailwind or CSS classes with breakpoints, such as h-4 w-4 md:h-6 md:w-6, on the className. CSS width and height rules override the width and height attributes that the size prop writes. This keeps the markup simple and lets the layout decide the size.

```tsx
<Menu className="h-4 w-4 md:h-6 md:w-6" />
```

## 28: What is the difference between nonScalingStroke and absoluteStrokeWidth?

Both aim to keep stroke thickness steady at different sizes, but they work differently. absoluteStrokeWidth recalculates the stroke-width attribute from the icon size, and nonScalingStroke sets vector-effect on the shapes so the browser keeps the stroke width in screen pixels. nonScalingStroke is the current prop, and absoluteStrokeWidth is deprecated.

## 29: How do you place an icon in a list item with text?

Use a flex row with an icon and a text node, and give the icon a fixed size and flex-shrink-0 so it does not squash when the text wraps. Align items to the center or the start, depending on whether the text is one line or several.

```tsx
<li className="flex items-start gap-2">
  <Check className="mt-1 h-4 w-4 shrink-0 text-emerald-600" />
  <span>Supports dark mode</span>
</li>
```

## 30: What React versions does lucide-react support?

The peer dependency range covers React 16.5.1 through 19 in the 1.90.0 package metadata. Install it as a normal dependency and let your React version satisfy the peer range. Check the package metadata when you upgrade React, since older major ranges may be dropped in later releases.

## 31: How do you use lucide-react in a Vite and React project?

Install the package and import the icons in any component. No Vite plugin or configuration is required, because the package ships ESM and CJS builds that Vite handles directly. Icons work the same in development and in production builds.

```tsx
import { Sun, Moon } from "lucide-react";

export function ThemeIcon({ dark }: { dark: boolean }) {
  return dark ? <Moon /> : <Sun />;
}
```

## 32: How do you use lucide-react in a Next.js App Router page?

Import the icon in a client component, or in a server component if you do not need hooks or event handlers. Icons are safe to render on the server, since they produce static SVG markup. Keep the icon import in the same component that uses it, so the bundler can keep the output small.

```tsx
import { Bell } from "lucide-react";

export default function Header() {
  return <Bell aria-label="Notifications" role="img" />;
}
```

## 33: Does a Lucide icon need the use client directive?

No, a plain icon with static props works in a server component. Lucide marks its module with the use client directive, so it renders as a client boundary, and you can use it from a server component without extra setup. Props you pass from a server component must be serializable, so pass a string name or a boolean rather than a function.

## 34: What is the license of lucide-react?

lucide-react is licensed under ISC, which is a short permissive license similar to MIT. You can use it in commercial projects and keep the license notice with your distribution. Check the license file in the package for the exact text before you redistribute it.

## 35: What is the default icon size?

The default size is 24 pixels, which is the value the component uses when you pass no size prop and no CSS overrides it. This matches the 24 by 24 viewBox that the icons are drawn on. Use a smaller size for dense UI, such as 16 for inline text and 20 for buttons.

## 36: How do you pass an SVG attribute that is not a named prop?

Any SVG attribute you pass, such as fill, opacity, or a data attribute, is forwarded to the svg element. Use the React spelling for the attribute name, so strokeLinecap becomes a camelCase prop. Data attributes keep their hyphenated names inside a data prefix.

```tsx
<Star fill="gold" data-testid="rating-star" strokeLinecap="round" />
```

## 37: How do you give an icon a title?

Pass the title prop with a string. lucide-react treats a title prop as an accessible name, so the default aria-hidden is not added. For a visible hint on hover, wrap the icon in an element with a tooltip component from your UI library, because a title attribute on an SVG is not a reliable tooltip across browsers.

```tsx
<Info title="More information" />
```

## 38: What happens if you import an icon name that does not exist?

Your bundler or TypeScript reports an error, because the named export is missing from the package. TypeScript shows an error at the import line when the name is not in the type declarations. Check the name on lucide.dev, and check the package changelog if the name existed in an older version.

## 39: How is lucide-react different from the lucide package?

lucide is the framework agnostic package that exports the SVG icon data and helper functions. lucide-react wraps the same icon data in React components. Use lucide-react inside React apps, and use the core package in plain JavaScript or other frameworks.

## 40: How do you explicitly hide an icon from assistive technology?

Leave the default in place, or pass aria-hidden="true" yourself. The explicit attribute is useful when a parent element already has a label and you want to be clear about it in code review. The default already covers most decorative icons.

```tsx
<Star aria-hidden="true" />
```

## 41: How do you change an icon color on hover with Tailwind?

Put the icon in a group element, then add a group-hover utility to the icon. The icon uses currentColor, so a text color utility on the hover state changes the stroke color. The group pattern keeps the hover trigger on the parent, which is often a link or a card.

```tsx
<a className="group flex items-center gap-2 text-slate-600 hover:text-slate-900">
  <ExternalLink className="h-4 w-4 group-hover:text-indigo-600" />
  Source
</a>
```

## 42: How do you animate an icon with a CSS transition?

Add a transition utility to the icon and change a property such as rotation or color in a state class. Lucide icons are plain SVG elements, so standard CSS transitions and keyframes apply. Use transform properties for the smoothest result.

```tsx
<ChevronDown
  className={`transition-transform duration-200 ${open ? "rotate-180" : ""}`}
/>
```

## 43: What does lucide-react export besides icon components?

Besides the icon components, the package exports the Icon component for custom icon data, createLucideIcon for building icon components from data, a LucideProvider for shared defaults, and TypeScript types such as LucideIcon and LucideProps. Some exports are for advanced use, so check the package entry points before you rely on a specific one.

## 44: How do you use an icon as a link?

Wrap the icon in an anchor element, and put the accessible name on the anchor when the icon is the only content. The anchor is focusable and has the link role, so the icon itself stays decorative. This keeps keyboard and screen reader behavior correct.

```tsx
<a href="https://example.com/project" aria-label="Open project site">
  <ExternalLink className="h-5 w-5" />
</a>
```

## 45: How do you list all available icon names?

The dynamic entry point exposes dynamicIconImports, an object whose keys are the kebab-case icon names. Use Object.keys on it to build a list, for example for an icon picker. Importing this object pulls in the loaders for every icon, so use it only for tooling or admin screens.

```tsx
import dynamicIconImports from "lucide-react/dynamicIconImports";

const names = Object.keys(dynamicIconImports);
```

## 46: What naming convention does lucide-react use?

Exports use PascalCase, such as ArrowUpRight, and the rendered class names use kebab-case, such as lucide-arrow-up-right. The dynamic entry points use kebab-case strings, such as arrow-up-right. Keep these three forms in mind when you map an API value to an icon.

## 47: Why do icons have a lucide-name class in the DOM?

The class lets you target a specific icon from CSS or tests without relying on the component name. Because every icon gets a class with its name, you can write selectors that match the icon in any component. This is especially useful for end-to-end tests that cannot see React component names.

## 48: How do you make an icon fill with color?

Set the fill attribute on the SVG to the color, or to currentColor. Most Lucide icons are outlines with fill none, so a fill makes solid shapes for elements such as stars or hearts. Keep the stroke color in mind too, because fill alone does not change the outline.

```tsx
<Heart fill="currentColor" className="text-rose-500" />
```

## 49: What is the difference between rendering an icon component and storing a React element?

A component is a function that React calls with props, while a stored element is a value that already includes its props. Store the component type when you want the caller to pass different props at render time, and store an element when the props are fixed. Storing the component is more flexible, which is why most icon maps use component references.

```tsx
const icons = { home: House };
const Icon = icons.home;
return <Icon size={20} />;
```

## 50: Can you change an icon's stroke line cap and join?

Yes. The SVG accepts the stroke-linecap and stroke-linejoin attributes, which you can pass as strokeLinecap and strokeLinejoin in JSX. Lucide sets round defaults for both, so only change them when a design needs square or miter corners.

```tsx
<Shield strokeLinecap="butt" strokeLinejoin="miter" />
```

# Moderate Questions (51-100)

## 51: How do you set shared icon defaults with LucideProvider?

Wrap a part of the tree in LucideProvider and pass the defaults you want, such as size, color, strokeWidth, nonScalingStroke and className. Every icon inside the provider picks up those values unless it sets its own prop. This is a good way to apply one icon style to a whole section without repeating props.

```tsx
import { LucideProvider, House, Search } from "lucide-react";

export function Sidebar() {
  return (
    <LucideProvider size={18} strokeWidth={1.75} className="text-slate-500">
      <House />
      <Search />
    </LucideProvider>
  );
}
```

## 52: How do provider defaults and per-icon props combine?

An icon's own props win over the provider. The icon reads the provider values through context and uses them as fallbacks, so a size on the icon replaces the provider size for that icon only. className values from the provider and the icon are merged rather than replaced.

## 53: What does useLucideContext return?

useLucideContext returns the defaults that the nearest LucideProvider supplies, as a props object. Use it when a custom component needs the same defaults as the icons, for example to size a wrapper or to read the current stroke width. Outside a provider, it returns the empty default context, so it is safe to call anywhere.

## 54: How do you build a reusable icon wrapper with a fixed style?

Create a small component that accepts the icon as a prop and applies the house style. Use LucideIcon for the prop type so callers can pass any Lucide icon. This keeps the style in one place and makes a later change a one line edit.

```tsx
import type { LucideIcon } from "lucide-react";

type AppIconProps = { icon: LucideIcon; label?: string };

export function AppIcon({ icon: Icon, label }: AppIconProps) {
  return (
    <Icon
      size={18}
      strokeWidth={2}
      aria-label={label}
      role={label ? "img" : undefined}
    />
  );
}
```

## 55: What is the Icon component for?

The Icon component renders an icon from raw icon data instead of a named export. You pass the data as the iconNode or icon prop, along with the usual size, color and stroke props. Use it for icons that live outside the package, such as data loaded from a CMS or an icon set you control.

```tsx
import { Icon } from "lucide-react";

const dot = {
  node: [["circle", { cx: "12", cy: "12", r: "3", key: "dot" }]],
  size: 24,
};

export function Dot() {
  return <Icon icon={dot} />;
}
```

## 56: How do you create a custom icon component with createLucideIcon?

Call createLucideIcon with an icon data object that has a name, a node array and a size. The function returns a component that behaves like a built in Lucide icon, so it accepts the same props, refs and provider defaults. This is the cleanest way to add a brand specific icon that matches the set.

```tsx
import { createLucideIcon } from "lucide-react";

export const Sparkle = createLucideIcon({
  name: "sparkle",
  node: [
    ["path", { d: "M12 3v4", key: "a" }],
    ["path", { d: "M12 17v4", key: "b" }],
    ["path", { d: "M3 12h4", key: "c" }],
    ["path", { d: "M17 12h4", key: "d" }],
  ],
  size: 24,
});
```

## 57: What is the older createLucideIcon signature?

The older form takes a name string, an array of icon nodes and an optional list of aliases, such as createLucideIcon('sparkle', nodes, ['sparkles']). The package still supports it in 1.90.0 for compatibility. New code should pass the icon data object, which keeps the name and size in one place.

## 58: What do aliases do in createLucideIcon?

Aliases add extra names to the icon, and the rendered SVG gets a class for each alias as well as the main name. The aliases do not create new exports, and they are only a class and naming aid. Use them when the same icon is known by more than one name in your product.

## 59: What is @lucide/lab and how do you use it?

@lucide/lab is a separate package that ships extra icons beyond the core Lucide set, in the same style. Its icons are published as icon data, so you render them with createLucideIcon or the Icon component. Install it as an extra dependency and check its README for the exact export shape, because it is not part of the core lucide-react package.

```bash
npm install @lucide/lab
```

## 60: How do you add a custom SVG that looks like a Lucide icon?

Copy the Lucide grid, keep the 24 by 24 viewBox, use a 2 pixel stroke, round caps and joins, and fill none. Build the component with the same props as Lucide icons so it can sit next to them. This keeps stroke weight and corner style consistent across the product.

```tsx
export function Logo(props: React.SVGProps<SVGSVGElement>) {
  return (
    <svg
      viewBox="0 0 24 24"
      width={24}
      height={24}
      fill="none"
      stroke="currentColor"
      strokeWidth={2}
      strokeLinecap="round"
      strokeLinejoin="round"
      {...props}
    >
      <path d="M4 12h16" />
    </svg>
  );
}
```

## 61: How do you use DynamicIcon?

DynamicIcon comes from the lucide-react/dynamic entry point. Pass the kebab-case icon name as the name prop, and the component loads that icon at runtime and renders it. Other props are passed through to the icon, so size and className still work.

```tsx
import { DynamicIcon } from "lucide-react/dynamic";

export function StatusIcon({ name }: { name: string }) {
  return <DynamicIcon name={name} size={20} />;
}
```

## 62: How does the fallback prop of DynamicIcon work?

fallback is an element or component that DynamicIcon renders while the icon module is loading. Without it, DynamicIcon renders nothing until the icon arrives. Use a fallback with the same size, so the layout does not jump when the real icon appears.

```tsx
import { Circle } from "lucide-react";
import { DynamicIcon } from "lucide-react/dynamic";

export function Rocket() {
  return (
    <DynamicIcon
      name="rocket"
      size={20}
      fallback={() => <Circle size={20} />}
    />
  );
}
```

## 63: What are the trade-offs of DynamicIcon?

DynamicIcon keeps the initial bundle small, because each icon loads only when it is rendered. The cost is an extra network request per icon, a blank or fallback state at first paint, and a load that only happens on the client. Use it for large or data driven icon sets, and use static imports for icons that appear on every page.

## 64: How does dynamicIconImports work?

dynamicIconImports is a map from kebab-case icon names to functions that import each icon module. DynamicIcon uses it to look up the loader for a name, then awaits the import. You can use the map yourself to preload icons or to build a picker, but importing the whole map pulls in a loader for every icon.

## 65: When do you choose DynamicIcon over static imports?

Choose static imports when the icon set is known at build time and the icons are visible on most pages. Choose DynamicIcon when the name comes from a database, a CMS or a user setting, and the set is large. Measure the bundle before you decide, because a few static icons are cheap.

## 66: How much does importing the whole barrel cost?

Importing every icon from the root entry can add a large amount of code, because the barrel exposes all names. Tree shaking removes the unused ones in production builds, but a development build or a test runner may load much more. Import only the icons you use, and check the bundle output for surprises.

## 67: Why can a barrel import slow development down?

Some dev servers and test runners load the entry module as a whole, so every icon module is parsed when the file loads. Tree shaking only happens in a production build, so the cost shows up as a slow first load or slow test startup. Direct imports or Next.js optimizePackageImports reduce this.

## 68: How does Next.js optimizePackageImports help with lucide-react?

optimizePackageImports tells Next.js to rewrite barrel imports into direct imports of the modules you use, so the dev server and build load only the icons in use. This speeds up compile time and cuts unused code from the bundle. Check your Next.js version to see whether lucide-react is already in its default list, since that list changes between releases.

## 69: How do you configure optimizePackageImports?

Add the package name to the experimental optimizePackageImports list in next.config. On the Next.js versions where this option sits under experimental, the entry looks like the example. Confirm the current key in the Next.js docs for your version, because the option has moved between releases.

```js
// next.config.mjs
const nextConfig = {
  experimental: {
    optimizePackageImports: ["lucide-react"],
  },
};

export default nextConfig;
```

## 70: How does tree shaking apply to lucide-react?

Each icon is a separate module, and the package declares no side effects, so a bundler can remove every icon you do not reference. This works with both named imports and modern ES module builds. Confirm it by checking the bundle output, because a wrapper that re-exports everything can defeat the optimization.

## 71: How do you measure how many icons you ship?

Run your production build with a bundle analyzer, such as the one for webpack, Rollup or Vite, and search the output for the lucide-react chunk. Count the icon modules and check their size, since a large number usually points to a barrel import. Compare the figure before and after each change to see the real impact.

## 72: Why does the sideEffects flag matter for icon libraries?

The sideEffects flag tells bundlers that a module can be dropped when none of its exports are used. lucide-react sets sideEffects to false, which lets bundlers prune unused icon modules. If a project adds a wrapper that imports for side effects, the flag does not protect it, and the wrapper keeps its dependencies.

## 73: How do you use lucide-react in React Server Components?

Import the icons directly in a server component and render them. Icons are static SVG output, so they work without a client bundle when no event handlers are involved. Pass only serializable props across a client boundary, such as a string name, a number or a boolean.

## 74: How does DynamicIcon behave during server rendering?

DynamicIcon loads its icon inside an effect, and effects do not run on the server. The first server render shows the fallback, or nothing when no fallback is given, and the icon appears after hydration on the client. Use a fallback with the correct size, so the server HTML and the first client paint match.

## 75: How do you test a component that renders a Lucide icon with React Testing Library?

Render the component, then assert on the text or role around the icon, since the icon itself is hidden from the accessibility tree by default. To check the icon, query its lucide class name with container.querySelector. This keeps the test focused on behavior rather than on generated markup.

```tsx
import { render, screen } from "@testing-library/react";
import { SaveButton } from "./SaveButton";

test("shows the save icon", () => {
  const { container } = render(<SaveButton />);
  expect(screen.getByRole("button", { name: /save/i })).toBeInTheDocument();
  expect(container.querySelector(".lucide-save")).not.toBeNull();
});
```

## 76: How do you query an icon by its class name in a test?

Use the lucide-kebab-name class on the rendered SVG, for example container.querySelector('.lucide-trash') for the Trash icon. This is precise and does not depend on the icon's visual shape. Aliases add their own classes, so an old name like Trash2 also matches this selector through its alias class. Prefer it over snapshot tests when a test only needs to confirm which icon appears.

```tsx
const { container } = render(<DeleteButton />);
expect(container.querySelector(".lucide-trash")).toBeTruthy();
```

## 77: How do you query an icon by its accessible role in a test?

Give the icon role="img" and an aria-label, then query with getByRole('img', { name }). The default aria-hidden would remove the icon from this query, so the accessible name is what makes it visible to the test. Use this for icons that carry meaning on their own.

```tsx
render(<Status />);
expect(screen.getByRole("img", { name: "Success" })).toBeInTheDocument();
```

## 78: Are snapshot tests a good fit for icon output?

Snapshots of icon markup are noisy, because a package upgrade can change path data and fail many tests at once. A snapshot also says little about behavior. Keep snapshots for a small number of components, and assert on roles, names and class names elsewhere.

## 79: How do you mock lucide-react in Vitest or Jest?

Mock the module with a factory that returns a simple component for each name you need. This keeps tests fast and removes the SVG output from the assertion. Use the mocked name as a data attribute, so the test can still tell icons apart.

```tsx
import { vi } from "vitest";

vi.mock("lucide-react", () => ({
  Save: (props: object) => <svg data-testid="icon-save" {...props} />,
}));
```

## 80: How do you replace a brand icon that lucide-react removed?

lucide-react 1.0 removed brand icons such as Github, Facebook, Figma, Slack and LinkedIn. Lucide suggests replacing them with the brand's official SVG or with an icon from Simple Icons. Keep the replacement in your own icon module, so the rest of the app does not change.

```tsx
// src/icons/GitHubMark.tsx
import type { SVGProps } from "react";

export function GitHubMark(props: SVGProps<SVGSVGElement>) {
  return (
    <svg
      viewBox="0 0 24 24"
      fill="currentColor"
      aria-hidden="true"
      {...props}
    />
  );
}
```

## 81: What is the current name for the Home icon?

The current name is House. In 1.90.0 the old name Home is still exported as an alias, but new code should use House, since aliases can be removed in a later major release. Update imports when you touch a file, so the codebase moves to the current names gradually.

## 82: How do you find the current name of a renamed icon?

Check the icon page on lucide.dev, which lists the current name and the aliases. You can also search the package type declarations, which list every export. When an import fails after an upgrade, the error usually names the missing export, and the new name is one search away.

## 83: How do old aliased names behave in lucide-react 1.x?

Many old names still work as aliases in 1.90.0, such as Trash2, Loader2 and AlertCircle, each mapped to the current icon. They render the same SVG as the new name, so visual output does not change. Treat them as a migration aid and move to the current names before the aliases are dropped.

## 84: How do you migrate from lucide-react 0.x to 1.x?

Upgrade the package, then fix the breaking changes in this order: replace removed brand icons, update renamed imports, and replace absoluteStrokeWidth with nonScalingStroke where you need it. Run the type checker and tests after each step, because missing exports fail at build time. Read the official migration guide for the full list before you start.

## 85: How do you build an icon picker from an API response?

Store the icon names as kebab-case strings in the data, then render each one with DynamicIcon. Validate the names against the keys of dynamicIconImports on the server or the client, so an unknown name never reaches the component. Show a fallback for unknown names instead of a blank cell.

```tsx
import { DynamicIcon } from "lucide-react/dynamic";

export function IconCell({ name }: { name: string }) {
  return <DynamicIcon name={name} size={18} fallback={() => <span>?</span>} />;
}
```

## 86: How do you type a prop that accepts any Lucide icon?

Type the prop as LucideIcon, which covers every icon component the package exports. Use it when the caller passes the component itself, not a string name. For a string name, type the prop as a union or as keyof typeof a map you own.

```tsx
import type { LucideIcon } from "lucide-react";

export function Badge({ icon: Icon }: { icon: LucideIcon }) {
  return <Icon size={14} />;
}
```

## 87: How do you type a prop that accepts a fixed list of icon names?

Build a map from names to components, then type the key with keyof typeof. This gives autocomplete and rejects unknown names at compile time. Keep the map in one module so the list stays in sync with the design.

```tsx
import { Home, Settings, User } from "lucide-react";

const icons = { home: Home, settings: Settings, user: User } as const;
export type IconName = keyof typeof icons;

export function NavIcon({ name }: { name: IconName }) {
  const Icon = icons[name];
  return <Icon size={18} />;
}
```

## 88: How do you build an icon registry for a design system?

Create one module that exports a typed map of semantic names to Lucide components, for example success, warning and info. Components import from the registry, not from lucide-react directly. This lets the team change an icon in one place and keeps the naming consistent.

## 89: How do you forward a ref through a custom icon wrapper?

Wrap the icon in forwardRef and pass the ref down to the icon. The icon is itself a forwardRef component, so the ref reaches the SVG element. In React 19 you can pass ref as a normal prop, but forwardRef still works.

```tsx
import { forwardRef } from "react";
import { Search, type LucideProps } from "lucide-react";

export const SearchIcon = forwardRef<SVGSVGElement, LucideProps>(
  (props, ref) => <Search ref={ref} {...props} />,
);
```

## 90: How do Lucide icons fit with shadcn UI buttons?

shadcn UI uses lucide-react for the icons in its component examples, and its button styles size child SVGs with utility classes. Pass the icon as a child, and let the button's size classes control the icon size. Avoid overriding the button's icon size with a size prop, so it stays consistent across variants.

```tsx
import { Plus } from "lucide-react";
import { Button } from "@/components/ui/button";

<Button>
  <Plus />
  New item
</Button>;
```

## 91: How do you keep icons in step with dark mode?

Rely on currentColor, so the icon follows the text color of its parent, which already changes with the theme. Avoid hard-coded colors on icons that should adapt. Only set an explicit color for status icons where the meaning is fixed, such as an error red.

## 92: How do you combine the size prop with Tailwind size classes?

The size prop writes width and height attributes, and Tailwind classes set CSS width and height. The CSS rule wins over the attribute, so a class like h-5 w-5 overrides the size prop. Pick one approach per component so the result is predictable.

## 93: How do you animate a loading spinner with lucide-react?

Use the LoaderCircle icon and add Tailwind's animate-spin class. The icon rotates continuously around its center, which is the standard pattern for a loading indicator. Pair it with an aria-live region or a visible label so screen reader users know the page is busy.

```tsx
import { LoaderCircle } from "lucide-react";

export function Loading() {
  return (
    <p role="status" className="flex items-center gap-2">
      <LoaderCircle className="h-4 w-4 animate-spin" aria-hidden="true" />
      Loading results
    </p>
  );
}
```

## 94: How do you layer two icons into one visual?

Position one icon over another with a relative container and an absolute child. Use a small size for the badge icon and a neutral color, so it reads as a badge rather than a second icon. Keep the group decorative and give the container a single accessible name, if the combined meaning matters.

```tsx
<span className="relative inline-block">
  <Bell className="h-5 w-5" />
  <Circle className="absolute -right-1 -top-1 h-2 w-2 fill-red-500 text-red-500" />
</span>
```

## 95: How do you create a filled version of an outline icon?

Set fill to currentColor on the icon, so the shapes fill with the text color. This works for closed shapes, such as stars, hearts and circles, but open paths stay empty. Keep the stroke so the outline remains crisp.

```tsx
<Star fill="currentColor" className="text-amber-400" />
```

## 96: When should you pass the title prop to an icon?

Pass title when the icon is the only content and conveys meaning, and it is not inside a control that already has a label. The title makes the icon non-hidden, so screen readers announce it. Avoid adding title and aria-label together, since the name then comes from whichever one the browser picks.

## 97: How do you document icons in Storybook?

Create a story for each shared icon wrapper, and show the size, color and stroke variants in one grid. Use the controls panel to expose the size and color props, so designers can check contrast and weight. Keep the story list in sync with the registry from question 88.

## 98: How do you avoid layout shift when DynamicIcon loads?

Give the fallback the same size and box as the real icon, such as the same width, height and margin. Reserve space in the parent with a fixed min-width or a placeholder. This keeps the layout stable when the module arrives.

```tsx
<DynamicIcon
  name={name}
  size={20}
  fallback={() => <span className="inline-block h-5 w-5" />}
/>
```

## 99: How do you check whether icons slow a page down?

Use Lighthouse or the browser performance panel to see script evaluation and layout time, then compare a page with and without the icons. In most apps the icon cost comes from the number of icon modules and the total JavaScript, not from rendering. Fix the largest cost first, usually a barrel import or an unused dynamic map.

## 100: How do you choose an icon size for touch targets?

Keep the icon itself at a readable size, such as 16 to 24 pixels. WCAG 2.2 sets a 24 by 24 pixel minimum target size at level AA, and many platform style guides recommend 44 by 44 pixels. Add padding to the button rather than enlarging the icon. This keeps the visual weight balanced and the tap area reliable.

# Advanced Questions (101-150)

## 101: How does lucide-react turn icon data into a React element?

Each icon is stored as data: a name, a list of child nodes such as path or circle entries with their attributes, and a size. A shared builder turns that data into the attributes of an svg element, adds the class list and stroke props, and returns a tag name with its props. The Icon component then passes that result to React's createElement, which keeps the output a plain SVG tree.

## 102: What does the Icon component do with provider defaults?

Icon reads the nearest LucideProvider through useLucideContext and falls back to built in defaults of size 24, strokeWidth 2, color currentColor and an empty class. Each explicit prop takes priority over the context value. The merged values then go to the builder, so the rules are the same for every icon.

## 103: Why do icons use forwardRef, and what does the ref point to?

forwardRef lets a parent receive a reference to the element the icon renders. Here that element is the svg, so the ref is typed as SVGSVGElement. Use the ref to measure or focus the element, and avoid reading React state from it.

## 104: How does the library decide whether to add aria-hidden?

A helper checks the props for any attribute beginning with aria-, for a role, or for a title, and only counts a value that is not null. If one is found, the icon is treated as labeled and aria-hidden is not added. Otherwise the builder adds aria-hidden set to true to the svg.

## 105: What are the risks of the aria-hidden default on icon-only buttons?

If a button contains only an icon, it has no accessible name, because the icon is hidden. Screen readers then announce the button with no label, which fails WCAG name, role and value criteria. Always put an aria-label on the button in that case, and treat the icon as decorative.

## 106: How does the class list get built?

The builder collects a base lucide class, a lucide-name class for the icon and one for each alias, and then any class from the provider and the icon props. It joins them with a small merge helper that skips empty values. Class order is not a contract, so write CSS against single classes rather than against the order.

## 107: How are provider and per-icon class names merged?

The Icon component merges the provider className with the icon className before passing it to the builder. Both values are kept, so a provider class like text-slate-500 and an icon class like h-4 both apply. A conflicting utility, such as two text color classes, resolves by Tailwind's stylesheet order, not by prop priority.

## 108: How does absoluteStrokeWidth compute the stroke?

When absoluteStrokeWidth is on, the builder multiplies the stroke width by the icon's native size, then divides by the requested size. The result is written as the stroke-width attribute and stays constant in pixels. If the result is not a finite number, the builder keeps the original stroke width.

## 109: How does nonScalingStroke work, and what are its limits?

nonScalingStroke adds vector-effect set to non-scaling-stroke to each child shape. The browser then draws the stroke in screen pixels, so the line width does not change with the SVG scale. The limit is that the effect applies to shapes, not to the svg element, and some transforms inside a group can still affect how the shape renders.

## 110: Why does a 16 pixel icon look heavy at the default stroke width?

The default stroke width of 2 applies in the 24 by 24 coordinate space, so a 16 pixel icon scales the stroke down to about 1.33 pixels. That is still visible, but the icon may look dense next to small text. Lower the stroke width to around 1.5 or use nonScalingStroke when the scale change matters.

## 111: How do you design an icon layer that you can swap later?

Build a wrapper component with semantic names and a single prop surface, then implement it with Lucide. Call sites depend on the wrapper's names and props, not on lucide-react exports. A later switch to another library only touches the wrapper and its mapping.

## 112: How do you build a typed icon registry for a large product?

Export a const object from one module, with semantic keys and Lucide components as values, and derive the key type with keyof typeof. Add a lint rule or a code review check that bans direct imports of lucide-react outside the registry. This keeps naming consistent across teams and makes it easy to audit icon usage.

## 113: What is the cost of rendering hundreds of icons on one page?

Each icon is a React component that renders an SVG tree, so hundreds of icons add DOM nodes, attribute work and reconciliation time. For long lists, memoize rows that contain icons, and virtualize the list when the count is large. Measure with the React profiler before changing the code.

## 114: When is a sprite sheet better than inline SVG components?

A sprite lets the browser fetch the path data once and reference each symbol by id, which suits pages with many repeated icons and a cache friendly asset. Inline components are simpler and keep props, refs and the provider behavior, which suits most apps. Choose a sprite when the icon count and repetition justify a build step.

## 115: How would you generate a sprite from Lucide icon data?

Render each icon's path data into a symbol element inside one hidden svg, give each symbol an id, and reference it with a use element that points to that id. Build the sprite at build time from the icon data, not at runtime. Test the result in each target browser, since older versions handle external sprites differently.

```tsx
import type { ReactNode } from "react";

export function SpriteSymbol({
  id,
  children,
}: {
  id: string;
  children: ReactNode;
}) {
  return (
    <symbol id={id} viewBox="0 0 24 24">
      {children}
    </symbol>
  );
}

export function SpriteIcon({ id }: { id: string }) {
  return (
    <svg width="24" height="24" aria-hidden="true">
      <use href={`#${id}`} />
    </svg>
  );
}
```

## 116: How do you stop icon-heavy components from re-rendering?

Wrap pure presentational components in React.memo, and pass primitive props, such as a string name, rather than new objects on each render. Stable props let memo skip work when the parent updates for unrelated reasons. Check the profiler to confirm the change helps, because memo has its own cost.

## 117: How does DynamicIcon handle a name change?

DynamicIcon stores the loaded data in state and runs an effect keyed on the name. When the name changes, the effect starts a new load and sets an ignore flag in its cleanup, so a slow earlier load cannot overwrite the newer result. The old icon stays visible until the new data arrives, unless the state is reset.

## 118: How would you preload a dynamic icon before it is shown?

Call the loader from dynamicIconImports for the name in advance, for example on hover or when a list is rendered. Keep a reference to the resolved module if you need it later, and let the browser cache the chunk. This removes the loading delay when the user opens the view.

```tsx
import dynamicIconImports from "lucide-react/dynamicIconImports";

export function preloadIcon(name: keyof typeof dynamicIconImports) {
  return dynamicIconImports[name]();
}
```

## 119: How do bundlers split dynamic icon imports?

Each entry in dynamicIconImports is an import call, so the bundler creates a separate chunk for each icon. The chunk loads when the entry is first called, and the browser caches it for later use. This is why the dynamic approach keeps the initial bundle small, but it also means one request per icon on first use.

## 120: How does the removal of brand icons affect a long-lived product?

Any brand icon in the product must be replaced, or the upgrade breaks at the import. The replacements also need a review, because brand marks have trademark rules that differ from the Lucide license. Plan the change with design and legal review before you upgrade, and keep the replacements in one module.

## 121: How do you audit an app for removed brand icons?

Search the source for imports from lucide-react, and compare the names with the removed list in the migration guide. Let the TypeScript compiler find the rest, since a removed export fails at type check. Record the replacements in one place, so the change is easy to review.

```bash
grep -rniE "github|facebook|figma|slack|linkedin" src --include=*.tsx | grep -i lucide
```

## 122: How are alias class names emitted?

Aliases are part of the icon data, and the builder adds a lucide-<alias> class to the svg for each alias. These classes sit next to the main lucide-<name> class. Use these classes to find icons by an old name in a codebase that is mid migration.

## 123: How do you avoid naming collisions with your own components?

Import the Lucide icon under an alias that describes its use, such as import { Settings as SettingsIcon } from 'lucide-react'. This keeps the name of your own Settings page component free. Make the alias consistent across the codebase, so the convention is easy to learn.

## 124: How do you test for hydration mismatches caused by icons?

Render the page on the server, hydrate it in a test environment, and check the console for hydration warnings. Icons are static, so mismatches usually come from the props you pass, such as a size that depends on window width. Compute such values on the client after mount, or use CSS breakpoints instead.

## 125: How do you avoid a hydration mismatch when an icon depends on client state?

Render the same icon on the server and the first client render, then update the icon in an effect after mount. For a theme or a locale choice, store the value in a cookie or a server prop, so the initial HTML is correct. This keeps the markup identical until hydration completes.

## 126: How do you handle the "Name in Lucide DynamicIcon not found" error?

DynamicIcon throws an internal error that the effect catches and logs with console.error when the name is not in dynamicIconImports. The component then keeps rendering the fallback, so the page does not crash. Validate names before they reach the component, and log unknown names on the server so you can fix the data source.

## 127: How does DynamicIcon interact with React Suspense?

DynamicIcon does not suspend. It loads in an effect and stores the result in state, so a Suspense boundary above it does not show its fallback while the icon loads. Use the fallback prop for the loading state, and wrap the icon in your own Suspense only if you build a suspense based loader around it.

## 128: How would you build an icon picker with hundreds of icons?

Render only the visible cells with a virtualized grid, and load icons with DynamicIcon as the cells appear. Filter the names on the client with a simple search, using the keys of dynamicIconImports. Keep the selected name in state, and store the chosen name rather than the component.

## 129: How do you handle directional icons in right-to-left layouts?

Icons that point in a direction, such as arrows and chevrons, need to mirror in RTL layouts. Apply a horizontal flip with a CSS transform on the icon when the document direction is rtl, or use logical class names that the layout already handles. Icons with no direction, such as a search glass, should not flip.

```tsx
<ArrowRight className="rtl:scale-x-[-1]" />
```

## 130: How do you compare lucide-react with react-icons for a large app?

react-icons bundles many icon sets behind one API, so it covers more brands and styles but adds more choice to review. lucide-react offers one consistent set with a small, focused catalog and per-icon modules. For a product that wants one style and a predictable bundle, lucide-react is usually the simpler choice.

## 131: How do Heroicons, Phosphor and Lucide compare?

All three are open source React icon sets with a consistent style. Heroicons is made by the Tailwind team and is a smaller, opinionated set. Phosphor offers many weights per icon, and Lucide focuses on one stroke style with a large catalog and a strong set of utilities. Compare the licenses, the catalog gaps for your domain and the bundle impact before choosing.

## 132: How does lucide-react compare with icon fonts such as Font Awesome?

Icon fonts load one font file and render glyphs through text, which can be simple but is harder to style, to make accessible and to tree shake. lucide-react renders each icon as inline SVG, so you get per-icon bundling, props, refs and accessible markup. The SVG approach costs more JavaScript, but it removes the font request and the glyph fallback problems.

## 133: How do you evaluate an icon library before adopting it?

Check the license, the tree shaking behavior in a real build, the accessibility defaults, the catalog against your domain, and the release history. Build a small test app, measure the bundle with your real icons, and check how the library handles renamed or removed icons. A short trial catches most problems before they spread.

## 134: How do you handle an icon rename across a large codebase?

Run a codemod or a search and replace on the import names, then let the type checker catch the rest. Keep the old name as an alias for one release if the library provides it, so the upgrade does not block every team at once. Review the diff for visual changes, because a rename can hide a different icon.

## 135: How does the React peer range matter when you use React 19?

The peer range allows React 19, so a standard install works without overrides. Check that your other libraries also support React 19, since a mismatch there can cause duplicate React copies or warnings. Run the test suite after the upgrade, because forwardRef behavior and types changed in React 19 for some patterns.

## 136: Why does a duplicate React copy break icons in a micro frontend?

Each React copy has its own context, so a LucideProvider in one copy does not reach icons rendered by another copy. Hooks also fail when two copies are mixed. Share one React instance through the module federation shared config, and check that every bundle resolves to the same React package.

## 137: How do you drive icon size and stroke from CSS variables?

Set a CSS variable on a parent, and read it in a utility class or a rule on the icon, such as width: var(--icon-size). A CSS width overrides the size attribute, so this works without props. Pair the variable with a stroke width rule for a single token that controls the whole icon style.

```css
:root {
  --icon-size: 20px;
}

.app-icon {
  width: var(--icon-size);
  height: var(--icon-size);
}
```

## 138: What are the trade-offs between CSS sizing and the size prop?

The size prop is explicit in the component API and works without a stylesheet, which helps tests and static export. CSS sizing lets breakpoints and design tokens control the icon, which suits responsive designs. Use the prop for fixed icons and CSS for layout driven sizes, and document which one a component uses.

## 139: How do you keep icon colors correct across themes without repeating props?

Set the color on a container with a theme class, and let the icons inherit it through currentColor. Avoid passing color props on each icon, because they stop the theme from applying. Reserve explicit colors for status icons where the meaning is fixed and must not change.

## 140: How do you add an icon that is missing from Lucide?

Create it with createLucideIcon from icon data that matches the Lucide grid and stroke style. Keep the name and the aliases consistent with the set, so it looks native in the UI. Store it in your registry and document it, so the team can find it.

## 141: How would you load icons across micro apps with caching?

Share one icon registry module through the shared dependencies, and load heavy dynamic icons on demand. Use the browser cache for the icon chunks, and keep the names stable so the cache hits across deploys. Monitor the requests to confirm the icons are cached, since a changing chunk hash can cause repeated downloads.

## 142: How do you measure the real bundle contribution of lucide-react in a Next.js build?

Run next build with the bundle analyzer enabled, then find the lucide-react chunks in the route output. Compare the total with optimizePackageImports on and off to confirm the setting works for your routes. Keep the numbers in a note, so a future change can be checked against them.

## 143: How do you use icons in React Native?

lucide-react renders DOM SVG elements, so it does not run in React Native. Use lucide-react-native, a separate package from the same family, which exposes the same icon names for the native renderer. Keep the icon names in a shared module so web and native stay in step.

## 144: How do you use lucide-react in a static export site?

Render the icons during the build, since they produce plain SVG markup. Avoid DynamicIcon for content that must appear in the static HTML, because its icons load after hydration. Use static imports for any icon that the exported HTML should include.

## 145: How do you migrate from react-feather to lucide-react?

Lucide is a fork of Feather, so most icon names and the stroke style carry over. Replace the import path and check each name, because a few icons were renamed or changed. Compare the visual output of key screens after the change, since small differences in shapes can affect layout.

## 146: What security risks come from spreading props onto an icon?

Icons forward unknown props to the svg element, so a value from user input can set attributes you did not intend. Never spread untrusted objects onto an icon, and never pass dangerouslySetInnerHTML through it. Keep the props typed and limited to the attributes you need.

## 147: How do you keep icon choices consistent across teams?

Publish the registry module with semantic names, and add a lint rule or a review check that bans direct lucide-react imports outside the registry. Document the rules for size, stroke and accessibility, and add a Storybook page for the shared icons. Review new icons in the same way as new components.

## 148: What does the ISC license mean for commercial use?

ISC is a permissive license that allows commercial use, modification and redistribution with the copyright and license notice kept. You do not need to open source your product, but you should keep the notice with your distribution. Check the license text in the package and confirm the terms with your legal team, since brand marks are a separate issue.

## 149: Scenario: an axe scan flags an icon-only navigation bar. What do you do?

Find each icon-only control and add an accessible name to the interactive element, such as a button or link, using aria-label or visible text. Keep the icon decorative with its default aria-hidden. Re-run axe, and add a test that checks each control has a name, so the regression is caught later.

```tsx
<nav>
  <button type="button" aria-label="Home">
    <House />
  </button>
  <button type="button" aria-label="Search">
    <Search />
  </button>
</nav>
```

## 150: Scenario: the JavaScript bundle grew after adding icons. How do you diagnose it?

Compare the bundle report before and after the change, and look for the lucide-react chunk to see whether the icon count or the size grew. If the count is large, search for a barrel import, a wide namespace import or a dynamic map that pulls every icon. Fix the import pattern, enable optimizePackageImports where it helps, and confirm the new size in the report.
