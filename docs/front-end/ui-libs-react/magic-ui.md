# Magic UI Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions about Magic UI: 50 easy, 50 moderate and 50 advanced. Magic UI is not an npm package with a runtime version. You copy its animated React components into your project with the shadcn CLI, so the answers describe the registry as of December 2026, with React, Next.js, Tailwind CSS v4 and the `motion` package as the stack. Code samples are TypeScript and assume the shadcn project setup.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Magic UI?](#1-what-is-magic-ui)
- [2: How is Magic UI different from shadcn/ui?](#2-how-is-magic-ui-different-from-shadcnui)
- [3: Is Magic UI an npm package I import from node_modules?](#3-is-magic-ui-an-npm-package-i-import-from-node_modules)
- [4: What do you run before adding any Magic UI component?](#4-what-do-you-run-before-adding-any-magic-ui-component)
- [5: How do you add a Magic UI component to a project?](#5-how-do-you-add-a-magic-ui-component-to-a-project)
- [6: Where does the CLI put the component file?](#6-where-does-the-cli-put-the-component-file)
- [7: How do you import a Magic UI component after you add it?](#7-how-do-you-import-a-magic-ui-component-after-you-add-it)
- [8: Why does the parent element need relative for Border Beam?](#8-why-does-the-parent-element-need-relative-for-border-beam)
- [9: What does motion mean in Magic UI, and how is it imported?](#9-what-does-motion-mean-in-magic-ui-and-how-is-it-imported)
- [10: Which styling system does Magic UI use?](#10-which-styling-system-does-magic-ui-use)
- [11: Are Magic UI components client components?](#11-are-magic-ui-components-client-components)
- [12: What is the cn helper that Magic UI files import?](#12-what-is-the-cn-helper-that-magic-ui-files-import)
- [13: What does Number Ticker do?](#13-what-does-number-ticker-do)
- [14: What is Text Animate used for?](#14-what-is-text-animate-used-for)
- [15: What is Typing Animation?](#15-what-is-typing-animation)
- [16: What is Word Rotate?](#16-what-is-word-rotate)
- [17: What does Shimmer Button do?](#17-what-does-shimmer-button-do)
- [18: What does Animated Shiny Text do?](#18-what-does-animated-shiny-text-do)
- [19: What does Border Beam do?](#19-what-does-border-beam-do)
- [20: What does Magic Card do?](#20-what-does-magic-card-do)
- [21: What does Marquee do?](#21-what-does-marquee-do)
- [22: What does Dock do?](#22-what-does-dock-do)
- [23: What does Animated List do?](#23-what-does-animated-list-do)
- [24: What does Blur Fade do?](#24-what-does-blur-fade-do)
- [25: What does Aurora Text do?](#25-what-does-aurora-text-do)
- [26: What does Sparkles Text do?](#26-what-does-sparkles-text-do)
- [27: What does Particles do?](#27-what-does-particles-do)
- [28: What does Meteors do?](#28-what-does-meteors-do)
- [29: What does Confetti do?](#29-what-does-confetti-do)
- [30: What does Globe do?](#30-what-does-globe-do)
- [31: What does Dot Pattern do?](#31-what-does-dot-pattern-do)
- [32: What does Grid Pattern do?](#32-what-does-grid-pattern-do)
- [33: What does Animated Beam do?](#33-what-does-animated-beam-do)
- [34: Why does Animated Beam need refs instead of selectors?](#34-why-does-animated-beam-need-refs-instead-of-selectors)
- [35: What is the Magic UI MCP server?](#35-what-is-the-magic-ui-mcp-server)
- [36: Which tools does the Magic UI MCP server expose?](#36-which-tools-does-the-magic-ui-mcp-server-expose)
- [37: How do you install the Magic UI MCP server into Cursor?](#37-how-do-you-install-the-magic-ui-mcp-server-into-cursor)
- [38: Which AI clients does the Magic UI MCP server support?](#38-which-ai-clients-does-the-magic-ui-mcp-server-support)
- [39: What Node.js version does the Magic UI MCP server need?](#39-what-nodejs-version-does-the-magic-ui-mcp-server-need)
- [40: What is the difference between the Magic UI MCP server and the shadcn MCP server?](#40-what-is-the-difference-between-the-magic-ui-mcp-server-and-the-shadcn-mcp-server)
- [41: What is the Magic UI Pro offer?](#41-what-is-the-magic-ui-pro-offer)
- [42: Under which license is the Magic UI repository published?](#42-under-which-license-is-the-magic-ui-repository-published)
- [43: Do you need to pay to use Magic UI components?](#43-do-you-need-to-pay-to-use-magic-ui-components)
- [44: What does components.json do in a Magic UI project?](#44-what-does-componentsjson-do-in-a-magic-ui-project)
- [45: What happens if you run the add command for a component you already changed?](#45-what-happens-if-you-run-the-add-command-for-a-component-you-already-changed)
- [46: Where can you see a live example of a Magic UI component?](#46-where-can-you-see-a-live-example-of-a-magic-ui-component)
- [47: What does the by prop of Text Animate accept?](#47-what-does-the-by-prop-of-text-animate-accept)
- [48: Which animation variants does Text Animate include?](#48-which-animation-variants-does-text-animate-include)
- [49: What values does the cursorStyle prop of Typing Animation accept?](#49-what-values-does-the-cursorstyle-prop-of-typing-animation-accept)
- [50: What is the difference between Border Beam and Animated Beam?](#50-what-is-the-difference-between-border-beam-and-animated-beam)

### Moderate Questions (51-100)

- [51: How do you add Magic UI to a Next.js App Router project from scratch?](#51-how-do-you-add-magic-ui-to-a-nextjs-app-router-project-from-scratch)
- [52: Can you use a Magic UI component directly inside a Server Component?](#52-can-you-use-a-magic-ui-component-directly-inside-a-server-component)
- [53: What can you not pass from a Server Component to a Magic UI component?](#53-what-can-you-not-pass-from-a-server-component-to-a-magic-ui-component)
- [54: Why might a Magic UI component fail with a hydration mismatch?](#54-why-might-a-magic-ui-component-fail-with-a-hydration-mismatch)
- [55: How do you load a canvas or WebGL-style component only in the browser in Next.js?](#55-how-do-you-load-a-canvas-or-webgl-style-component-only-in-the-browser-in-nextjs)
- [56: Why does Magic UI use Tailwind v4 syntax, and what breaks on v3?](#56-why-does-magic-ui-use-tailwind-v4-syntax-and-what-breaks-on-v3)
- [57: How do you define a keyframe animation for a Tailwind v4 project?](#57-how-do-you-define-a-keyframe-animation-for-a-tailwind-v4-project)
- [58: How do you check whether a Magic UI animation is missing its CSS?](#58-how-do-you-check-whether-a-magic-ui-animation-is-missing-its-css)
- [59: How do Magic UI components respect reduced motion?](#59-how-do-magic-ui-components-respect-reduced-motion)
- [60: Which components do not check prefers-reduced-motion on their own?](#60-which-components-do-not-check-prefers-reduced-motion-on-their-own)
- [61: How do you respect reduced motion across all motion components in a tree?](#61-how-do-you-respect-reduced-motion-across-all-motion-components-in-a-tree)
- [62: How do you read the reduced motion preference inside your own component?](#62-how-do-you-read-the-reduced-motion-preference-inside-your-own-component)
- [63: Why should you set once or startOnView on Text Animate and Typing Animation?](#63-why-should-you-set-once-or-startonview-on-text-animate-and-typing-animation)
- [64: How do you make Typing Animation loop through several phrases?](#64-how-do-you-make-typing-animation-loop-through-several-phrases)
- [65: What is the difference between children and words on Typing Animation?](#65-what-is-the-difference-between-children-and-words-on-typing-animation)
- [66: How do you make Blur Fade play only when an element scrolls into view?](#66-how-do-you-make-blur-fade-play-only-when-an-element-scrolls-into-view)
- [67: How do you stagger a list of items with Blur Fade?](#67-how-do-you-stagger-a-list-of-items-with-blur-fade)
- [68: How do you pause a Marquee when the user hovers over it?](#68-how-do-you-pause-a-marquee-when-the-user-hovers-over-it)
- [69: How do you build a vertical Marquee?](#69-how-do-you-build-a-vertical-marquee)
- [70: How do you control how many copies a Marquee renders?](#70-how-do-you-control-how-many-copies-a-marquee-renders)
- [71: How do you style Border Beam with your own colours?](#71-how-do-you-style-border-beam-with-your-own-colours)
- [72: How do you make Magic Card match the dark mode of your app?](#72-how-do-you-make-magic-card-match-the-dark-mode-of-your-app)
- [73: What does the mode prop of Magic Card change?](#73-what-does-the-mode-prop-of-magic-card-change)
- [74: How do you add a Dock to a fixed navigation bar?](#74-how-do-you-add-a-dock-to-a-fixed-navigation-bar)
- [75: How do you reduce the cost of the Dock magnification effect?](#75-how-do-you-reduce-the-cost-of-the-dock-magnification-effect)
- [76: How do you fire Confetti after a successful form submit?](#76-how-do-you-fire-confetti-after-a-successful-form-submit)
- [77: How do you show a Shimmer Button as a form submit button?](#77-how-do-you-show-a-shimmer-button-as-a-form-submit-button)
- [78: How do you run Playwright tests with reduced motion turned on?](#78-how-do-you-run-playwright-tests-with-reduced-motion-turned-on)
- [79: How do you unit test a Magic UI component that uses useInView?](#79-how-do-you-unit-test-a-magic-ui-component-that-uses-useinview)
- [80: How do you test Number Ticker's final value?](#80-how-do-you-test-number-tickers-final-value)
- [81: How do you show a currency with Number Ticker?](#81-how-do-you-show-a-currency-with-number-ticker)
- [82: How do you make Number Ticker count down?](#82-how-do-you-make-number-ticker-count-down)
- [83: How do you write your own variants for Text Animate?](#83-how-do-you-write-your-own-variants-for-text-animate)
- [84: What does segmentClassName do in Text Animate?](#84-what-does-segmentclassname-do-in-text-animate)
- [85: How do you keep screen readers from reading Text Animate segments one by one?](#85-how-do-you-keep-screen-readers-from-reading-text-animate-segments-one-by-one)
- [86: How do you use Sparkles Text in a heading without breaking the outline?](#86-how-do-you-use-sparkles-text-in-a-heading-without-breaking-the-outline)
- [87: How do you pick colours for Aurora Text that keep the text readable?](#87-how-do-you-pick-colours-for-aurora-text-that-keep-the-text-readable)
- [88: How do you add an Aurora Text speed control for users who prefer less movement?](#88-how-do-you-add-an-aurora-text-speed-control-for-users-who-prefer-less-movement)
- [89: How do you reduce the cost of many Meteors on a page?](#89-how-do-you-reduce-the-cost-of-many-meteors-on-a-page)
- [90: Why do Meteors need a container with overflow hidden?](#90-why-do-meteors-need-a-container-with-overflow-hidden)
- [91: How do you use Dot Pattern as a masked background?](#91-how-do-you-use-dot-pattern-as-a-masked-background)
- [92: Why does Animated Beam sometimes draw its path in the wrong place?](#92-why-does-animated-beam-sometimes-draw-its-path-in-the-wrong-place)
- [93: How do you add an Animated Beam to a responsive layout?](#93-how-do-you-add-an-animated-beam-to-a-responsive-layout)
- [94: How do you make a Dock item navigate with Next.js?](#94-how-do-you-make-a-dock-item-navigate-with-nextjs)
- [95: How do you clip Border Beam to a rounded button?](#95-how-do-you-clip-border-beam-to-a-rounded-button)
- [96: How do you add Magic UI to a Vite React app?](#96-how-do-you-add-magic-ui-to-a-vite-react-app)
- [97: How do you check the bundle cost of the Magic UI components you added?](#97-how-do-you-check-the-bundle-cost-of-the-magic-ui-components-you-added)
- [98: Why should you render Magic UI components only after mount when they use random values?](#98-why-should-you-render-magic-ui-components-only-after-mount-when-they-use-random-values)
- [99: Why does a Magic UI component render nothing even though the import works?](#99-why-does-a-magic-ui-component-render-nothing-even-though-the-import-works)
- [100: How do you debug an animation that stutters on a slow device?](#100-how-do-you-debug-an-animation-that-stutters-on-a-slow-device)

### Advanced Questions (101-150)

- [101: How do you keep up with changes to Magic UI components when there is no version to upgrade?](#101-how-do-you-keep-up-with-changes-to-magic-ui-components-when-there-is-no-version-to-upgrade)
- [102: How does Border Beam animate internally?](#102-how-does-border-beam-animate-internally)
- [103: How does Border Beam show only the border and not the fill?](#103-how-does-border-beam-show-only-the-border-and-not-the-fill)
- [104: What is the performance cost of animating offsetDistance on every frame?](#104-what-is-the-performance-cost-of-animating-offsetdistance-on-every-frame)
- [105: Why are Magic UI components written against motion/react instead of framer-motion?](#105-why-are-magic-ui-components-written-against-motionreact-instead-of-framer-motion)
- [106: What does LazyMotion do, and can you apply it to Magic UI components?](#106-what-does-lazymotion-do-and-can-you-apply-it-to-magic-ui-components)
- [107: How do you reduce the bundle cost of several Magic UI components on one page?](#107-how-do-you-reduce-the-bundle-cost-of-several-magic-ui-components-on-one-page)
- [108: Where should the "use client" boundary sit in a page that uses many Magic UI components?](#108-where-should-the-use-client-boundary-sit-in-a-page-that-uses-many-magic-ui-components)
- [109: What does an accessibility audit of a Magic UI page usually find?](#109-what-does-an-accessibility-audit-of-a-magic-ui-page-usually-find)
- [110: How does the three-flashes rule apply to Magic UI effects?](#110-how-does-the-three-flashes-rule-apply-to-magic-ui-effects)
- [111: Does WCAG require you to pause a Marquee that moves for a long time?](#111-does-wcag-require-you-to-pause-a-marquee-that-moves-for-a-long-time)
- [112: What do screen readers do with the copies that Marquee renders?](#112-what-do-screen-readers-do-with-the-copies-that-marquee-renders)
- [113: How do you turn off Magic UI motion globally for a user who opts out?](#113-how-do-you-turn-off-magic-ui-motion-globally-for-a-user-who-opts-out)
- [114: How do you let users control Magic UI motion with an in-app setting?](#114-how-do-you-let-users-control-magic-ui-motion-with-an-in-app-setting)
- [115: How do Magic UI components use CSS variables for theming?](#115-how-do-magic-ui-components-use-css-variables-for-theming)
- [116: How do you keep Magic UI decorative layers out of the accessibility tree?](#116-how-do-you-keep-magic-ui-decorative-layers-out-of-the-accessibility-tree)
- [117: Does Text Animate change what search engines index?](#117-does-text-animate-change-what-search-engines-index)
- [118: How does the Typing Animation cursor behave in a server-rendered page?](#118-how-does-the-typing-animation-cursor-behave-in-a-server-rendered-page)
- [119: How do you handle layout shift with Number Ticker in a stat row?](#119-how-do-you-handle-layout-shift-with-number-ticker-in-a-stat-row)
- [120: What is the effect of Globe loading on Core Web Vitals?](#120-what-is-the-effect-of-globe-loading-on-core-web-vitals)
- [121: Why does an Animated Beam inside a scroll container need extra care?](#121-why-does-an-animated-beam-inside-a-scroll-container-need-extra-care)
- [122: How does React Strict Mode affect Magic UI components?](#122-how-does-react-strict-mode-affect-magic-ui-components)
- [123: How do you snapshot-test a Magic UI page without flaky animation frames?](#123-how-do-you-snapshot-test-a-magic-ui-page-without-flaky-animation-frames)
- [124: When should you replace a copied Magic UI component with your own implementation?](#124-when-should-you-replace-a-copied-magic-ui-component-with-your-own-implementation)
- [125: How do you decide whether a motion effect belongs in an enterprise dashboard?](#125-how-do-you-decide-whether-a-motion-effect-belongs-in-an-enterprise-dashboard)
- [126: How do you migrate a page from a custom CSS animation to a Magic UI component?](#126-how-do-you-migrate-a-page-from-a-custom-css-animation-to-a-magic-ui-component)
- [127: How do you migrate from framer-motion imports in copied Magic UI files?](#127-how-do-you-migrate-from-framer-motion-imports-in-copied-magic-ui-files)
- [128: How do you migrate from Tailwind v3 to v4 for Magic UI?](#128-how-do-you-migrate-from-tailwind-v3-to-v4-for-magic-ui)
- [129: How do you migrate a page that uses Pages Router to the App Router with Magic UI?](#129-how-do-you-migrate-a-page-that-uses-pages-router-to-the-app-router-with-magic-ui)
- [130: What changes when you move a Magic UI component to a shared design system package?](#130-what-changes-when-you-move-a-magic-ui-component-to-a-shared-design-system-package)
- [131: How do you handle a Magic UI component that fails under React 19 or a new Next.js release?](#131-how-do-you-handle-a-magic-ui-component-that-fails-under-react-19-or-a-new-nextjs-release)
- [132: What is the risk of using many decorative components on one page?](#132-what-is-the-risk-of-using-many-decorative-components-on-one-page)
- [133: How do you design a token layer so Magic UI colours follow your brand?](#133-how-do-you-design-a-token-layer-so-magic-ui-colours-follow-your-brand)
- [134: What trade-offs come with copying components instead of importing them from a package?](#134-what-trade-offs-come-with-copying-components-instead-of-importing-them-from-a-package)
- [135: How do you test that a Magic UI component respects prefers-reduced-motion in unit tests?](#135-how-do-you-test-that-a-magic-ui-component-respects-prefers-reduced-motion-in-unit-tests)
- [136: How do you reason about the timing of Typing Animation when the text changes at runtime?](#136-how-do-you-reason-about-the-timing-of-typing-animation-when-the-text-changes-at-runtime)
- [137: How do you handle a Magic UI component that receives a changing words array?](#137-how-do-you-handle-a-magic-ui-component-that-receives-a-changing-words-array)
- [138: Why might useInView in Blur Fade fire too late on a long page?](#138-why-might-useinview-in-blur-fade-fire-too-late-on-a-long-page)
- [139: How do you make sure an Animated List does not leak memory when items are removed?](#139-how-do-you-make-sure-an-animated-list-does-not-leak-memory-when-items-are-removed)
- [140: How do you choose between Shimmer Button and a plain Button for a primary action?](#140-how-do-you-choose-between-shimmer-button-and-a-plain-button-for-a-primary-action)
- [141: How do you make sure a Magic UI button keeps a visible focus ring?](#141-how-do-you-make-sure-a-magic-ui-button-keeps-a-visible-focus-ring)
- [142: How do you implement a Dock with keyboard navigation?](#142-how-do-you-implement-a-dock-with-keyboard-navigation)
- [143: What is a good strategy for Globe data that changes often?](#143-what-is-a-good-strategy-for-globe-data-that-changes-often)
- [144: How do you avoid expensive re-renders when a Magic UI component sits inside a context provider?](#144-how-do-you-avoid-expensive-re-renders-when-a-magic-ui-component-sits-inside-a-context-provider)
- [145: How do you combine Magic Card with a form input inside it?](#145-how-do-you-combine-magic-card-with-a-form-input-inside-it)
- [146: How do you choose the right Magic UI component for a product page hero?](#146-how-do-you-choose-the-right-magic-ui-component-for-a-product-page-hero)
- [147: How do you review a pull request that adds several Magic UI components?](#147-how-do-you-review-a-pull-request-that-adds-several-magic-ui-components)
- [148: What is the difference between the MCP server and the Magic UI CLI?](#148-what-is-the-difference-between-the-mcp-server-and-the-magic-ui-cli)
- [149: How do you debug a Magic UI animation that works in development but not in production?](#149-how-do-you-debug-a-magic-ui-animation-that-works-in-development-but-not-in-production)
- [150: What would you check first when a Magic UI component looks correct on desktop but breaks on a phone?](#150-what-would-you-check-first-when-a-magic-ui-component-looks-correct-on-desktop-but-breaks-on-a-phone)

---

# Easy Questions (1-50)

## 1: What is Magic UI?

Magic UI is a collection of animated React components and visual effects, such as text animations, backgrounds, buttons, cards and a globe, built on Tailwind CSS and the `motion` animation library. It is distributed as a shadcn-compatible registry, so you copy the component source into your project instead of installing a runtime package. The project is open source under the MIT license, and Magic UI Pro is a separate paid offer of templates and premium components.

## 2: How is Magic UI different from shadcn/ui?

shadcn/ui provides the base building blocks such as buttons, dialogs and forms. Magic UI provides decorative and motion-heavy components that you place next to or inside those blocks, such as a shimmer button or a border beam. Magic UI uses the same installation model as shadcn/ui, so the files land in your `components/ui` folder and you own the code.

## 3: Is Magic UI an npm package I import from node_modules?

No. Magic UI does not have a runtime npm version that you install and upgrade in the usual way. The shadcn CLI copies each component's source file into your project, and you then edit that file directly. Updating a component means re-running the add command or copying the newer source yourself.

## 4: What do you run before adding any Magic UI component?

You need a shadcn project first, so run the shadcn initialiser once in the project root. Magic UI's installation guide uses the same flow as shadcn/ui.

```bash
pnpm dlx shadcn@latest init
```

## 5: How do you add a Magic UI component to a project?

You run the shadcn `add` command with the `@magicui` namespace and the component slug. The CLI copies the file into your components folder and installs any dependencies, such as `motion`.

```bash
pnpm dlx shadcn@latest add @magicui/globe
```

The same slug works with `npx shadcn@latest add @magicui/globe` if your project uses npm.

## 6: Where does the CLI put the component file?

By default, shadcn writes the file to the `components/ui` folder, using the alias configured in `components.json`. For a component such as Border Beam, the import path is `@/components/ui/border-beam`. You can change the target folder in `components.json`, and then your import paths change to match.

## 7: How do you import a Magic UI component after you add it?

You import it by name from the file the CLI created, using the `@/` path alias that shadcn sets up. Each component is a named export, so you do not use a default import.

```tsx
import { BorderBeam } from "@/components/ui/border-beam";

export function PricingCard() {
  return (
    <div className="relative rounded-xl border p-6">
      <BorderBeam />
      <h2 className="text-lg font-semibold">Pro plan</h2>
    </div>
  );
}
```

## 8: Why does the parent element need relative for Border Beam?

Border Beam renders an absolutely positioned layer with `absolute inset-0`, so it covers the nearest positioned ancestor. If the parent has no `position` class, the beam can cover the wrong area of the page. Give the wrapper `relative` and let the beam inherit its border radius from it.

## 9: What does motion mean in Magic UI, and how is it imported?

`motion` is the animation library that Magic UI components use for their movement and timing. Current components import from `motion/react`, not from `framer-motion`. The shadcn registry lists `motion` as a dependency, so the CLI installs it for you when you add a component that needs it.

```tsx
import { motion } from "motion/react";

export function FadeBox() {
  return <motion.div animate={{ opacity: 1 }} initial={{ opacity: 0 }} />;
}
```

## 10: Which styling system does Magic UI use?

Magic UI uses Tailwind CSS utility classes and CSS variables, and its source is written for Tailwind v4 syntax. Examples include classes such as `bg-linear-to-l` and arbitrary values like `border-(length:--border-beam-width)`. A project still on Tailwind v3 can get missing or broken styles, so check your Tailwind version before you copy components.

## 11: Are Magic UI components client components?

Yes. The component files that use hooks or motion start with the `"use client"` directive. Border Beam, Text Animate and Typing Animation all begin with that line in the registry source. You can still render them from a Server Component page, as the next question explains.

## 12: What is the cn helper that Magic UI files import?

Most Magic UI files import `cn` from `@/lib/utils`. This is the helper that shadcn/ui creates when you run `init`, and it merges Tailwind class names while removing conflicts. If the file is missing, the component fails at import time, so run `init` before you add components.

```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

## 13: What does Number Ticker do?

Number Ticker animates a number from a start value to a target value when it comes into view. The required prop is `value`, and the optional props are `startValue`, `direction`, `delay`, `decimalPlaces` and `className`. It is useful for stat blocks and counters on landing pages.

```tsx
import { NumberTicker } from "@/components/ui/number-ticker";

export function Stat() {
  return <NumberTicker value={12840} className="text-4xl font-bold" />;
}
```

## 14: What is Text Animate used for?

Text Animate splits a string into words, characters, lines or the whole text and animates each segment with a preset effect. You choose the effect with the `animation` prop, which defaults to `fadeIn`. It is a common choice for hero headings.

```tsx
import { TextAnimate } from "@/components/ui/text-animate";

export function Hero() {
  return (
    <TextAnimate
      as="h1"
      by="word"
      animation="blurInUp"
      className="text-5xl font-bold"
    >
      Build interfaces that move
    </TextAnimate>
  );
}
```

## 15: What is Typing Animation?

Typing Animation types out text one character at a time and can cycle through a list of words. You pass a single string as `children` or pass an array to `words`. It also shows a blinking cursor by default, which you can turn off with `showCursor={false}`.

## 16: What is Word Rotate?

Word Rotate shows one word at a time from a list and swaps it for the next one after a set duration. The required prop is `words`, an array of strings. You can also pass `duration` and `motionProps` to change the timing and the enter and exit motion.

```tsx
import { WordRotate } from "@/components/ui/word-rotate";

export function Tagline() {
  return (
    <WordRotate
      words={["Fast", "Animated", "Accessible"]}
      className="text-3xl"
    />
  );
}
```

## 17: What does Shimmer Button do?

Shimmer Button is a button with a light sweep that moves across its surface. You can change its colour, the shimmer size, the corner radius and the sweep speed with the `shimmerColor`, `shimmerSize`, `borderRadius` and `shimmerDuration` props. It accepts the normal button children and forwards its ref to the underlying `button` element.

```tsx
import { ShimmerButton } from "@/components/ui/shimmer-button";

export function GetStarted() {
  return <ShimmerButton shimmerColor="#ffffff">Get started</ShimmerButton>;
}
```

## 18: What does Animated Shiny Text do?

Animated Shiny Text wraps a piece of text and moves a shine across it, which works well for badges and announcement pills. Its `shimmerWidth` prop controls the width of the highlight and defaults to 100. Use it for short labels rather than long paragraphs.

```tsx
import { AnimatedShinyText } from "@/components/ui/animated-shiny-text";

export function NewBadge() {
  return (
    <AnimatedShinyText shimmerWidth={120}>Introducing v2</AnimatedShinyText>
  );
}
```

## 19: What does Border Beam do?

Border Beam draws a glowing light that travels around the border of its parent. You control it with props such as `size`, `duration`, `colorFrom`, `colorTo`, `borderWidth` and `reverse`. The default colours are an orange and a purple.

## 20: What does Magic Card do?

Magic Card is a card wrapper with a spotlight that follows the pointer and an optional glow around the edge. Its `mode` prop accepts `gradient` (the default) or `orb`. It forwards its ref to a `div` and passes pointer event handlers through, so you can combine it with your own logic.

```tsx
import { MagicCard } from "@/components/ui/magic-card";

export function FeatureCard() {
  return (
    <MagicCard className="p-6" gradientFrom="#9E7AFF" gradientTo="#FE8BBB">
      <h3 className="font-semibold">Fast builds</h3>
    </MagicCard>
  );
}
```

## 21: What does Marquee do?

Marquee repeats its children in a continuous scrolling strip. Set `reverse` to change the direction, `vertical` for a vertical strip and `pauseOnHover` to stop it when the pointer is over it. The `repeat` prop controls how many copies are rendered and defaults to 4.

## 22: What does Dock do?

Dock is a macOS-style toolbar where icons grow as the pointer moves over them. The `iconSize`, `iconMagnification` and `iconDistance` props control the size and the reach of the effect. Set `disableMagnification` to turn the effect off, and use `direction` to place the dock at the top, middle or bottom.

## 23: What does Animated List do?

Animated List reveals its children one after another with a delay between each item. The `delay` prop sets the gap in milliseconds and defaults to 1000. It suits feed-style demos, where items appear in sequence.

## 24: What does Blur Fade do?

Blur Fade fades and blurs its children into view while moving them slightly. You control the direction with `direction`, the distance with `offset`, the timing with `duration` and `delay`, and the blur amount with `blur`. Set `inView` to play the animation only when the element scrolls into view.

## 25: What does Aurora Text do?

Aurora Text gives its text a slowly moving gradient fill. The `colors` prop takes an array of colours, and `speed` adjusts how fast the gradient moves. It is a decorative effect, so keep the text short and check its contrast against the background.

## 26: What does Sparkles Text do?

Sparkles Text puts small animated sparkles around a word or phrase. The `sparklesCount` prop sets how many sparkles are shown, and it defaults to 10. The `colors` prop takes an object with `first` and `second` colour values.

```tsx
import { SparklesText } from "@/components/ui/sparkles-text";

export function Launch() {
  return (
    <SparklesText
      sparklesCount={6}
      colors={{ first: "#9E7AFF", second: "#FE8BBB" }}
    >
      Launch day
    </SparklesText>
  );
}
```

## 27: What does Particles do?

Particles renders a field of moving dots behind your content, often as a background for a hero section. Its props include `quantity` (default 100), `color` (default white), `size`, `staticity`, `ease`, and `vx` and `vy` for drift. Place it behind your content with an absolutely positioned wrapper and a lower stacking order.

## 28: What does Meteors do?

Meteors draws streaks that fall at an angle across a container, which is a common decoration for dark hero backgrounds. The `number` prop sets how many meteors appear, and `angle` sets their direction, defaulting to 215 degrees. The timing props `minDelay`, `maxDelay`, `minDuration` and `maxDuration` control the variation between streaks.

## 29: What does Confetti do?

Confetti fires a burst of coloured pieces, usually after a successful action such as a form submit or a purchase. It accepts `options` for the burst itself and `globalOptions` for behaviour such as resizing. If you set `manualstart`, the burst does not fire on mount, and you trigger it yourself by calling `fire` on the ref.

## 30: What does Globe do?

Globe draws an interactive 3D globe. Its `config` prop takes COBE options and defaults to a shared `GLOBE_CONFIG` object from the component file. Override only the fields you need, and pass a `className` to size the container.

```tsx
import { Globe } from "@/components/ui/globe";

export function Coverage() {
  return <Globe className="mx-auto max-w-md" />;
}
```

## 31: What does Dot Pattern do?

Dot Pattern draws a repeating grid of dots as an SVG background. Its `width` and `height` props set the spacing between dots and default to 16. The `cx`, `cy` and `cr` props control the dot centre and radius, and `glow` adds a glow effect.

## 32: What does Grid Pattern do?

Grid Pattern draws a repeating line grid as an SVG, and it can highlight selected squares. The `width` and `height` props set the cell size, which defaults to 40. The `squares` prop takes an array of `[x, y]` pairs that mark the cells to fill.

```tsx
import { GridPattern } from "@/components/ui/grid-pattern";

export function Backdrop() {
  return (
    <div className="relative h-64 overflow-hidden">
      <GridPattern
        squares={[
          [2, 1],
          [4, 3],
        ]}
        className="absolute inset-0"
      />
    </div>
  );
}
```

## 33: What does Animated Beam do?

Animated Beam draws an animated path that travels between two elements, such as an icon on the left and a hub on the right. You pass three refs: `containerRef` for the element that holds the path, and `fromRef` and `toRef` for the start and end elements. Styling props such as `pathColor`, `pathWidth`, `gradientStartColor` and `gradientStopColor` control the look.

## 34: Why does Animated Beam need refs instead of selectors?

The component measures the real DOM positions of the three elements it connects, and React refs give it direct access to those nodes. A CSS selector would not tell React which node to measure, and it would break when the layout changes. You create each ref with `useRef` and attach it to the matching element.

```tsx
"use client";

import { useRef } from "react";
import { AnimatedBeam } from "@/components/ui/animated-beam";

export function Flow() {
  const containerRef = useRef<HTMLDivElement>(null);
  const fromRef = useRef<HTMLDivElement>(null);
  const toRef = useRef<HTMLDivElement>(null);

  return (
    <div ref={containerRef} className="relative flex justify-between p-10">
      <div ref={fromRef} className="size-12 rounded-full border" />
      <div ref={toRef} className="size-12 rounded-full border" />
      <AnimatedBeam
        containerRef={containerRef}
        fromRef={fromRef}
        toRef={toRef}
      />
    </div>
  );
}
```

## 35: What is the Magic UI MCP server?

The Magic UI MCP server is a Model Context Protocol server, published as `@magicuidesign/mcp`, that lets an AI coding tool browse the Magic UI registry. It is read-only, so it can look up components and their install commands but cannot change your project files. It helps an assistant pick the right component before you run the add command yourself.

## 36: Which tools does the Magic UI MCP server expose?

The server exposes two tools. `listRegistryItems` lists components and accepts optional `kind`, `limit` and `offset` arguments. `getRegistryItem` returns a named item's install command and dependencies, with optional flags for the source, examples and related items.

## 37: How do you install the Magic UI MCP server into Cursor?

The Magic UI CLI has an `install` command that writes the MCP configuration for a given client. For Cursor, you run it with `pnpm dlx`. Use the same pattern with a different client name for other tools.

```bash
pnpm dlx @magicuidesign/cli@latest install cursor
```

## 38: Which AI clients does the Magic UI MCP server support?

The documentation lists Cursor, Claude Code, Codex, Gemini CLI, VS Code, Windsurf, Claude Desktop, Cline, Roo-Cline and Antigravity. The exact setup differs for each client, so follow the MCP page for the one you use. If the list changes, the docs page is the source of truth.

## 39: What Node.js version does the Magic UI MCP server need?

Version 3 of `@magicuidesign/mcp` requires Node.js 22 or later. An older Node version in the environment that launches the server can make it fail to start. Check the Node version that your editor or MCP client uses, because it may differ from your terminal.

## 40: What is the difference between the Magic UI MCP server and the shadcn MCP server?

The Magic UI server knows about Magic UI components and their dependencies. The shadcn MCP server, started with `npx shadcn@latest mcp`, works with any registry listed in `components.json`. The Magic UI docs suggest adding the `@magicui` registry to `components.json` so that the shadcn server can also find Magic UI items.

## 41: What is the Magic UI Pro offer?

Magic UI Pro is a separate paid product, sold as a one-time purchase at $199 on the Magic UI site when this file was written. It is advertised as 8 templates and 50+ premium components for landing pages. The free components on magicui.design do not depend on it, and you should check the current price and terms on the site before buying.

## 42: Under which license is the Magic UI repository published?

The open-source Magic UI repository on GitHub is published under the MIT license. That license lets you use and modify the source code in your projects, with the copyright notice kept. Read the repository's LICENSE file for the exact terms, because the Pro product has its own terms.

## 43: Do you need to pay to use Magic UI components?

The free components are available from the open-source registry without a paid plan. Magic UI Pro adds templates and premium components that you buy separately. Mixing free and Pro components in one project is a normal setup, but keep the Pro licence terms in mind if you share the source.

## 44: What does components.json do in a Magic UI project?

The `components.json` file is created by shadcn `init`, and it tells the CLI where to write components, which aliases to use and which registries it can read from. A Magic UI project keeps the default registry, so `@magicui/...` items resolve. If you add a custom registry, list it there so the CLI can find it.

## 45: What happens if you run the add command for a component you already changed?

The CLI overwrites the local file with the registry version, so your edits can be lost. Before you re-add a component, compare the file with the registry source and copy your changes back afterwards. Treat the copied file as your own code from that point on.

## 46: Where can you see a live example of a Magic UI component?

Each component page on the Magic UI site shows a live preview, the install command and the props table. The docs also include example files, which are the same demos that show how props combine in real layouts. Start from the example that is closest to your design, then adjust the props.

## 47: What does the by prop of Text Animate accept?

The `by` prop controls how the text is split into segments. It accepts `"text"` for the whole string as one segment, `"word"` for words, `"character"` for single characters and `"line"` for lines separated by newlines. The default is `"word"`.

## 48: Which animation variants does Text Animate include?

The `animation` prop accepts `fadeIn`, `blurIn`, `blurInUp`, `blurInDown`, `slideUp`, `slideDown`, `slideLeft`, `slideRight`, `scaleUp` and `scaleDown`. The default is `fadeIn`. You can also pass your own `variants` object to replace the preset.

## 49: What values does the cursorStyle prop of Typing Animation accept?

The `cursorStyle` prop accepts `"line"`, `"block"` and `"underscore"`. The default is `"line"`. You can hide the cursor completely with `showCursor={false}`, and stop the blink with `blinkCursor={false}`.

## 50: What is the difference between Border Beam and Animated Beam?

Border Beam runs a light around the edge of one element, so it needs only a relative parent. Animated Beam draws a path between two separate elements and needs three refs, one for the container and one each for the start and end. Choose Border Beam for card edges and Animated Beam for diagrams that show a flow between nodes.

# Moderate Questions (51-100)

## 51: How do you add Magic UI to a Next.js App Router project from scratch?

Create the Next.js app with Tailwind v4, run the shadcn `init` command, then add the components you need. The CLI sets up the `@/` alias, the `cn` helper and the CSS variables. After that, each `add` command copies the file and installs `motion` when the component needs it.

```bash
pnpm dlx shadcn@latest init
pnpm dlx shadcn@latest add @magicui/border-beam @magicui/number-ticker
```

## 52: Can you use a Magic UI component directly inside a Server Component?

Yes, as long as you import it from a file that is a client component. The Magic UI files start with `"use client"`, so the component itself runs in the browser. A Server Component page can import and render it, and it can pass serializable props such as strings, numbers and arrays.

```tsx
// app/page.tsx (Server Component, no directive)
import { NumberTicker } from "@/components/ui/number-ticker";

export default async function Page() {
  const users = await fetch("https://example.com/api/users").then((r) =>
    r.json(),
  );
  return <NumberTicker value={users.total} />;
}
```

## 53: What can you not pass from a Server Component to a Magic UI component?

You cannot pass functions, such as an `onClick` handler defined on the server, because functions cannot cross the server-client boundary. You also cannot pass class instances or other non-serializable values. Use a small client component of your own for interactive handlers, and pass plain data from the server.

## 54: Why might a Magic UI component fail with a hydration mismatch?

A hydration mismatch happens when the HTML from the server differs from the first client render. Components that compute random or time-based values during render, such as particle positions, can produce different markup on each side. Move that computation into an effect, or render the component only after mount.

## 55: How do you load a canvas or WebGL-style component only in the browser in Next.js?

Use `next/dynamic` with `ssr: false` from inside a client component. In the App Router, `ssr: false` is not allowed in a Server Component, so the wrapper must start with `"use client"`. The placeholder you render while the chunk loads keeps the layout stable.

```tsx
"use client";

import dynamic from "next/dynamic";

const Globe = dynamic(
  () => import("@/components/ui/globe").then((m) => m.Globe),
  {
    ssr: false,
    loading: () => <div className="h-96" />,
  },
);

export function CoverageMap() {
  return <Globe />;
}
```

## 56: Why does Magic UI use Tailwind v4 syntax, and what breaks on v3?

Components use v4 utilities such as `bg-linear-to-l` and parenthesised CSS variable forms like `border-(length:--border-beam-width)`. Tailwind v3 does not generate these classes, so the element keeps its structure but loses the styling. Upgrade the project to Tailwind v4 before you copy components, or the animations look flat.

## 57: How do you define a keyframe animation for a Tailwind v4 project?

In Tailwind v4 you define keyframes inside an `@theme` block in your CSS file, and you expose the animation as a `--animate-*` variable. Tailwind then generates a utility class such as `animate-blink-cursor`. Components that reference a class must have the matching definition in the project CSS, or the animation silently does nothing.

```css
/* app/globals.css */
@import "tailwindcss";

@theme inline {
  --animate-blink-cursor: blink-cursor 1s steps(2, start) infinite;

  @keyframes blink-cursor {
    to {
      visibility: hidden;
    }
  }
}
```

## 58: How do you check whether a Magic UI animation is missing its CSS?

Look for an animation class in the component source, such as the cursor blink in Typing Animation, and confirm that the browser computes an `animation-name` for that element. If the class has no matching `--animate-*` variable, nothing runs and no error is shown. Inspect the element in DevTools to see whether the computed animation is `none`.

## 59: How do Magic UI components respect reduced motion?

Some components use Tailwind's `motion-reduce:` variant to hide or stop effects for users who prefer reduced motion. Border Beam, for example, includes `motion-reduce:hidden` on its beam element. Other components do not check the preference, so you must handle it yourself.

## 60: Which components do not check prefers-reduced-motion on their own?

Typing Animation and Text Animate do not read `prefers-reduced-motion` or call `useReducedMotion`. Text Animate's `accessible` prop only affects screen reader output, not the movement. For these components, wrap the animated parts in a check that renders static text when the user prefers reduced motion.

## 61: How do you respect reduced motion across all motion components in a tree?

Wrap the tree in `MotionConfig` from `motion/react` and set `reducedMotion="user"`. With that setting, motion components turn off transform and layout animations when the operating system asks for reduced motion. This covers the `motion` parts of Magic UI components, but it does not cover CSS-only animations.

```tsx
"use client";

import { MotionConfig } from "motion/react";

export function Providers({ children }: { children: React.ReactNode }) {
  return <MotionConfig reducedMotion="user">{children}</MotionConfig>;
}
```

## 62: How do you read the reduced motion preference inside your own component?

Call `useReducedMotion` from `motion/react`, which returns `true` when the user has asked for less motion. Use the value to choose a static render or a shorter animation. It only works in client components.

```tsx
"use client";

import { useReducedMotion } from "motion/react";
import { TypingAnimation } from "@/components/ui/typing-animation";

export function Intro({ text }: { text: string }) {
  const reduce = useReducedMotion();
  if (reduce) return <p>{text}</p>;
  return <TypingAnimation>{text}</TypingAnimation>;
}
```

## 63: Why should you set once or startOnView on Text Animate and Typing Animation?

Both components start only when they enter the viewport by default, which avoids running animations off-screen. Setting `once` makes Text Animate play a single time instead of replaying when the element re-enters. Keep `startOnView` on for content below the fold, and turn it off for hero text that must animate immediately.

## 64: How do you make Typing Animation loop through several phrases?

Pass an array to `words` and set `loop`. The component types each word, pauses for `pauseDelay`, deletes it and moves to the next one. Use `typeSpeed` and `deleteSpeed` to control the pace separately.

```tsx
import { TypingAnimation } from "@/components/ui/typing-animation";

export function Roles() {
  return (
    <TypingAnimation
      words={["Designers", "Engineers", "Founders"]}
      loop
      pauseDelay={1500}
      className="text-3xl font-bold"
    />
  );
}
```

## 65: What is the difference between children and words on Typing Animation?

`children` takes one string, which the component types once. `words` takes an array of strings, which the component types in sequence, and it is the right choice when you also set `loop`. Do not pass both, because the words array is the one that drives the sequence.

## 66: How do you make Blur Fade play only when an element scrolls into view?

Set `inView` on the component, and optionally set `inViewMargin` to change when the trigger fires. The default margin is `-50px`, which means the element must be 50px inside the viewport before the animation starts. Use it for sections in a long landing page.

```tsx
import { BlurFade } from "@/components/ui/blur-fade";

export function Feature() {
  return (
    <BlurFade inView direction="up" delay={0.2}>
      <h2 className="text-2xl font-semibold">Ship faster</h2>
    </BlurFade>
  );
}
```

## 67: How do you stagger a list of items with Blur Fade?

Give each item a `delay` that grows with its index, such as `index * 0.1`. Combining that with `inView` makes each item enter in order as the user scrolls. Keep the list short, because each item runs its own motion animation.

```tsx
import { BlurFade } from "@/components/ui/blur-fade";

const items = ["Fast", "Typed", "Accessible"];

export function Benefits() {
  return (
    <ul>
      {items.map((item, i) => (
        <BlurFade key={item} inView delay={i * 0.1}>
          <li>{item}</li>
        </BlurFade>
      ))}
    </ul>
  );
}
```

## 68: How do you pause a Marquee when the user hovers over it?

Set `pauseOnHover` on the Marquee. The strip stops moving while the pointer is over it, so the user can read the content. This is a good default for logos or testimonials that contain links.

## 69: How do you build a vertical Marquee?

Set `vertical` on the component and give the parent a fixed height, because the strip needs a bounded area to scroll inside. Use `reverse` if you want the items to move in the other direction. Each child should have a consistent height so the loop looks even.

## 70: How do you control how many copies a Marquee renders?

Use the `repeat` prop, which defaults to 4. More copies give a longer smooth loop when the content is short, and fewer copies reduce the DOM size. Test with your widest viewport, because the number of copies needed depends on the content width.

## 71: How do you style Border Beam with your own colours?

Pass `colorFrom` and `colorTo` for the beam gradient, and use `size` and `borderWidth` for its length and thickness. You can also pass `className` to position it or change its corner radius. If your design uses theme tokens, pass the resolved colour value, because the prop expects a colour string, not a Tailwind class.

```tsx
import { BorderBeam } from "@/components/ui/border-beam";

export function Plan() {
  return (
    <div className="relative rounded-2xl border p-6">
      <BorderBeam
        colorFrom="#22c55e"
        colorTo="#3b82f6"
        size={80}
        borderWidth={2}
      />
      <p>Team plan</p>
    </div>
  );
}
```

## 72: How do you make Magic Card match the dark mode of your app?

Pass `gradientColor` and `gradientFrom` and `gradientTo` values that work on both backgrounds, or read the theme in a client component and pass the value that matches. The card's `gradientColor` default is a dark grey, which suits dark mode better than light mode. Check the glow colours too, because a bright glow can look harsh on a light background.

## 73: What does the mode prop of Magic Card change?

The `mode` prop switches between `gradient`, the default spotlight that follows the pointer, and `orb`, a different glow treatment. Choose the mode that matches the design, then tune the matching props such as `gradientSize` or `glowSize`. Both modes forward pointer handlers, so you can add your own logic on top.

## 74: How do you add a Dock to a fixed navigation bar?

Place the Dock in a `fixed` wrapper with a bottom offset, and set `direction` to `bottom` or `middle` as your layout needs. Each child should be a link or button with a visible label for screen readers. Add `aria-label` to icon-only links, because the magnification does not change the accessible name.

```tsx
import { Dock } from "@/components/ui/dock";
import { Home, Settings } from "lucide-react";

export function AppDock() {
  return (
    <div className="fixed inset-x-0 bottom-4 flex justify-center">
      <Dock direction="middle">
        <a href="/" aria-label="Home">
          <Home />
        </a>
        <a href="/settings" aria-label="Settings">
          <Settings />
        </a>
      </Dock>
    </div>
  );
}
```

## 75: How do you reduce the cost of the Dock magnification effect?

Set `disableMagnification` on low-powered devices, or fewer children, because each icon reacts to pointer movement. The `iconDistance` prop controls the reach of the effect, so tune it down if only nearby icons need to react. Measure with the browser performance panel before and after the change.

## 76: How do you fire Confetti after a successful form submit?

Put the form and the Confetti in a client component, and mount the Confetti only after your submit handler confirms success. Because the component fires when it mounts, rendering it conditionally keeps a failed request from celebrating. If you need to fire the burst on demand instead, set `manualstart` and call `fire` on the ref.

```tsx
"use client";

import { useState } from "react";
import { Confetti } from "@/components/ui/confetti";

export function SignupForm() {
  const [done, setDone] = useState(false);

  async function onSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault();
    const ok = await fetch("/api/signup", { method: "POST" }).then((r) => r.ok);
    if (ok) setDone(true);
  }

  return (
    <form onSubmit={onSubmit}>
      {done ? <p>Welcome aboard</p> : <button type="submit">Sign up</button>}
      {done && <Confetti />}
    </form>
  );
}
```

## 77: How do you show a Shimmer Button as a form submit button?

Pass `type="submit"` to the Shimmer Button, because it forwards its props to a native `button` element. Set `disabled` while the request runs, and keep the visible text meaningful for screen readers. The shimmer is decorative, so it does not change the button's accessible name.

```tsx
import { ShimmerButton } from "@/components/ui/shimmer-button";

export function Subscribe({ pending }: { pending: boolean }) {
  return (
    <ShimmerButton type="submit" disabled={pending}>
      {pending ? "Saving..." : "Subscribe"}
    </ShimmerButton>
  );
}
```

## 78: How do you run Playwright tests with reduced motion turned on?

Call `page.emulateMedia` with `reducedMotion: "reduce"` before you navigate. Components that check the media query, or use `MotionConfig`, then render their static state, so screenshots are stable. Run a second pass with the default setting if you also want to test the animated version.

```ts
import { test, expect } from "@playwright/test";

test("hero is stable with reduced motion", async ({ page }) => {
  await page.emulateMedia({ reducedMotion: "reduce" });
  await page.goto("/");
  await expect(page.getByRole("heading", { level: 1 })).toBeVisible();
});
```

## 79: How do you unit test a Magic UI component that uses useInView?

jsdom does not implement `IntersectionObserver`, so tests that render Blur Fade with `inView` or Typing Animation with `startOnView` can throw or never start. Stub the observer in the test setup so it reports the element as visible. Then assert on the final text, not on the animation frames.

```ts
// vitest.setup.ts
class IO {
  constructor(private cb: IntersectionObserverCallback) {}
  observe(el: Element) {
    this.cb(
      [
        {
          isIntersecting: true,
          intersectionRatio: 1,
          target: el,
        } as IntersectionObserverEntry,
      ],
      this as unknown as IntersectionObserver,
    );
  }
  unobserve() {}
  disconnect() {}
  takeRecords() {
    return [];
  }
}
globalThis.IntersectionObserver = IO as unknown as typeof IntersectionObserver;
```

## 80: How do you test Number Ticker's final value?

Animate-to-value tests are timing dependent, so assert on the final rendered text after the animation completes, or wait with a helper that polls until the text matches. In Playwright, `expect(locator).toHaveText` retries until the value settles. Keep the test tolerant of formatting such as thousands separators.

## 81: How do you show a currency with Number Ticker?

Set `decimalPlaces` to the number of decimals you need, and pass a numeric `value`. Add the currency symbol as text next to the ticker, since the component renders only the number. Format large values with a locale-aware formatter in your own code if you need separators in the final string.

```tsx
import { NumberTicker } from "@/components/ui/number-ticker";

export function Revenue() {
  return (
    <p className="text-3xl font-bold">
      $<NumberTicker value={48210.5} decimalPlaces={2} />
    </p>
  );
}
```

## 82: How do you make Number Ticker count down?

Set `startValue` to the higher number and `direction` to `"down"`. The component animates from the start value to the target value, so the count goes down when the start is higher. Use it for countdowns of quotas or stock levels that fall over time.

## 83: How do you write your own variants for Text Animate?

Pass a `variants` object that follows the Motion variants shape, with `hidden` and `visible` states. When you pass `variants`, your object replaces the preset chosen by `animation`. Keep the transitions short, so long sentences do not take several seconds to finish.

```tsx
import { TextAnimate } from "@/components/ui/text-animate";

const rise = {
  hidden: { opacity: 0, y: 20 },
  visible: { opacity: 1, y: 0 },
};

export function Tagline() {
  return (
    <TextAnimate by="character" variants={rise} duration={0.2}>
      Motion with restraint
    </TextAnimate>
  );
}
```

## 84: What does segmentClassName do in Text Animate?

The `segmentClassName` prop adds classes to each animated segment, such as each word or character, rather than to the whole element. Use it for per-segment colour or spacing that the container class cannot reach. Put layout and typography classes on `className` instead.

## 85: How do you keep screen readers from reading Text Animate segments one by one?

Leave the `accessible` prop at its default of `true`. The component then adds a screen reader only span with the full text and marks the animated segments as hidden from assistive technology. Turning it off makes the segments readable one at a time, which is usually worse.

## 86: How do you use Sparkles Text in a heading without breaking the outline?

Render the Sparkles Text inside a real heading element, such as an `h2`, and keep the text content short. The sparkles are decorative, so they should not add extra text for screen readers. Check the heading order on the page with a tool such as the browser accessibility tree.

```tsx
import { SparklesText } from "@/components/ui/sparkles-text";

export function Section() {
  return (
    <h2 className="text-3xl font-bold">
      <SparklesText>What's new</SparklesText>
    </h2>
  );
}
```

## 87: How do you pick colours for Aurora Text that keep the text readable?

Pass a `colors` array that stays within your brand palette, and test each colour against the background with a contrast checker. Gradient text can fall below the 4.5:1 ratio for normal text at some points, so choose lighter or darker tones that stay legible across the whole sweep. Use the component for headings, where the text is large enough to tolerate lower contrast.

## 88: How do you add an Aurora Text speed control for users who prefer less movement?

Read the reduced motion preference with `useReducedMotion` in a client wrapper, and pass a lower `speed` or render a plain `span` when the user prefers reduced motion. Aurora Text runs a continuous animation, so a static fallback is safer than only slowing it down. Keep the fallback's text and colour identical to the animated version.

## 89: How do you reduce the cost of many Meteors on a page?

Lower the `number` prop and widen the `minDelay` and `maxDelay` range, so the streaks are spread out in time. Place the component in a single section rather than on every card. Remove it from off-screen sections, because it still animates while mounted.

## 90: Why do Meteors need a container with overflow hidden?

Meteors draw streaks that travel past the edge of their box, so without clipping they can overlap other content and extend the page's scroll area. Add `overflow-hidden` and a `relative` position to the container. This keeps the effect inside the section.

## 91: How do you use Dot Pattern as a masked background?

Place it in an absolutely positioned wrapper behind the content, and add a Tailwind arbitrary `mask-image` class so the dots fade out toward the edges. The SVG takes `className`, so you can pass the mask class directly. Keep the content above it with `relative` and `z-10`.

```tsx
import { DotPattern } from "@/components/ui/dot-pattern";

export function Hero() {
  return (
    <section className="relative overflow-hidden py-24">
      <DotPattern
        width={20}
        height={20}
        className="absolute inset-0 mask-[radial-gradient(ellipse_at_center,white,transparent)]"
      />
      <h1 className="relative z-10 text-5xl font-bold">Build with dots</h1>
    </section>
  );
}
```

## 92: Why does Animated Beam sometimes draw its path in the wrong place?

Animated Beam measures the positions of its three elements, so the path is wrong if the layout changes after the measurement, such as when web fonts or images load. Give the elements fixed sizes or reserve their space in the layout, so the measurement matches the final layout. Re-check the path after a resize in your own tests.

## 93: How do you add an Animated Beam to a responsive layout?

Keep the three refs on elements that stay in the same parent, and use a flex or grid layout whose children keep stable sizes. Switch to a vertical layout only with a matching container, because the path follows the element positions. Test each breakpoint, since the beam joins the points as they are drawn.

## 94: How do you make a Dock item navigate with Next.js?

Wrap each icon in the Next.js `Link` component, and give the link an `aria-label`. The Dock only handles the magnification, so the navigation is the same as any other link. Prefetching works as usual because the links are normal anchors.

```tsx
import Link from "next/link";
import { Dock } from "@/components/ui/dock";
import { Home } from "lucide-react";

export function NavDock() {
  return (
    <Dock>
      <Link href="/" aria-label="Home">
        <Home />
      </Link>
    </Dock>
  );
}
```

## 95: How do you clip Border Beam to a rounded button?

Add `overflow-hidden` to the button wrapper and set the same border radius on it, because Border Beam uses the parent's radius with `rounded-[inherit]`. If the radius differs, the beam shows at the corners. Check the corners at the size you use most.

## 96: How do you add Magic UI to a Vite React app?

Magic UI works in any React project that has Tailwind v4 and the shadcn setup. Add the `@/` alias to `tsconfig` and to `vite.config`, because the copied files import through that alias. Then run `shadcn init` and `add` as you would in Next.js.

```ts
// vite.config.ts
import { fileURLToPath, URL } from "node:url";
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
  resolve: {
    alias: { "@": fileURLToPath(new URL("./src", import.meta.url)) },
  },
});
```

## 97: How do you check the bundle cost of the Magic UI components you added?

Each component you add is copied into your source, so only the files you import reach the bundle. The shared cost is the `motion` package, which many components use, and it loads once. Run your bundler's analyser after adding components, and compare the size before and after.

## 98: Why should you render Magic UI components only after mount when they use random values?

Random values produce different markup on the server and the client, which causes a hydration warning. A mount flag in a client component lets you render the random version only in the browser. The first server render then matches the static fallback.

```tsx
"use client";

import { useEffect, useState } from "react";
import { Particles } from "@/components/ui/particles";

export function Backdrop() {
  const [mounted, setMounted] = useState(false);
  useEffect(() => setMounted(true), []);
  return mounted ? (
    <Particles quantity={60} className="absolute inset-0" />
  ) : null;
}
```

## 99: Why does a Magic UI component render nothing even though the import works?

The most common causes are a zero-height parent, `overflow: hidden` on an ancestor that clips the effect, a `z-index` that places the layer behind a background, and an absolutely positioned layer with no positioned parent. Inspect the element in DevTools to check its box size and stacking. Fix the layout first, because the component itself rarely fails.

## 100: How do you debug an animation that stutters on a slow device?

Open the browser performance panel and record the page while the animation runs. Look for long tasks and layout work, then reduce the number of animated items, lower the `quantity` or `number` props, or stop off-screen components with `inView` or `startOnView`. Retest on a low-end device profile after each change, and keep the change that removes the most work.

# Advanced Questions (101-150)

## 101: How do you keep up with changes to Magic UI components when there is no version to upgrade?

Because the code lives in your project, there is no `npm update` to run. Track the Magic UI changelog or the repository's commits, and compare the registry source for each component you use. Record the date you copied each file, so you can tell whether your copy is behind.

## 102: How does Border Beam animate internally?

Border Beam renders a `motion.div` that Motion animates through the `offsetDistance` value, with `repeat: Infinity` and a linear ease. The element follows a rectangular `offsetPath` that matches the parent's box. The beam's own colours and width come from CSS variables such as `--color-from`, `--color-to` and `--border-beam-width`.

## 103: How does Border Beam show only the border and not the fill?

The beam uses a Tailwind mask with `mask-intersect` and `mask-clip` set to `padding-box` and `border-box`. The two clip regions intersect, so only the ring formed by the border area is visible. The inner fill of the parent stays untouched, which is why the effect works on any background.

## 104: What is the performance cost of animating offsetDistance on every frame?

Animating `offset-distance` does not run on the compositor in most browsers, so each frame usually requires style, layout and paint work. Compare this with animating `transform` or `opacity`, which the compositor can handle without repainting. Keep the beam on a small element, run few instances at once, and measure with the performance panel.

## 105: Why are Magic UI components written against motion/react instead of framer-motion?

The `motion` package is the current name of the library that was published as `framer-motion`, and its React entry point is `motion/react`. The API is largely the same, so the change is mostly the import path. Existing projects on `framer-motion` can still run, but new copies from the registry import from `motion/react`, so keep the two packages in step.

## 106: What does LazyMotion do, and can you apply it to Magic UI components?

`LazyMotion` loads only the animation features you use, so it reduces the bundle cost of `motion`. Components use the full `motion.div` element, and you would need to change them to the lighter `m` component to benefit fully. Weigh that edit against the size saving, because the copied source is yours to change.

## 107: How do you reduce the bundle cost of several Magic UI components on one page?

Each copied component imports `motion/react`, and the bundler shares that module across all of them. The real cost is the number of client components and their props, so keep the animated pieces in a few islands instead of on every row. Use dynamic import for heavy components, such as the globe, that are below the fold.

## 108: Where should the "use client" boundary sit in a page that uses many Magic UI components?

Put the boundary at the smallest component that needs state, effects or motion, and keep data fetching and static markup in Server Components. For a landing page, the hero might be one client component while the feature list stays on the server. Passing server-rendered children into a client wrapper keeps the static content out of the client bundle.

## 109: What does an accessibility audit of a Magic UI page usually find?

The common findings are animations that ignore reduced motion, decorative layers that are read by screen readers, and moving content that cannot be paused. Check each component's motion against WCAG 2.3.1 for flashing content, and check moving content against WCAG 2.2.2 for pause, stop or hide. Fix these in your wrapper components, because the copied code is yours to change.

## 110: How does the three-flashes rule apply to Magic UI effects?

WCAG 2.3.1 limits content that flashes more than three times in one second, unless the flashes stay below its general and red flash thresholds. Effects such as shimmering sweeps and rapid pulses can be close to these limits when they are fast or large. Keep the speeds slow, avoid saturated red flashing, and test any fast effect against the thresholds.

## 111: Does WCAG require you to pause a Marquee that moves for a long time?

WCAG 2.2.2 requires a way to pause, stop or hide moving content that starts automatically and lasts more than five seconds. The `pauseOnHover` prop helps mouse users, but it does not help keyboard or touch users who never hover. Add a visible pause button that controls the strip, or let users stop the motion with a setting.

## 112: What do screen readers do with the copies that Marquee renders?

Marquee renders repeated copies of its children to make the loop smooth. If the children include links or buttons, keyboard users can reach the duplicates, and screen readers may announce the same text more than once. Keep marquee items static text where possible, and test with a screen reader before you ship.

## 113: How do you turn off Magic UI motion globally for a user who opts out?

Combine `MotionConfig` with `reducedMotion="user"` at the root, and add a CSS rule that disables animations for the `motion-reduce` state. Components that use CSS animations, such as the typing cursor, still need their own check. Test both the operating system setting and an in-app toggle, because they can disagree.

```css
@media (prefers-reduced-motion: reduce) {
  .animate-blink-cursor {
    animation: none;
  }
}
```

## 114: How do you let users control Magic UI motion with an in-app setting?

Store a `motion` preference in a cookie or local storage and read it in a client provider. Pass the value to `MotionConfig` as `reducedMotion="always"` when the user opts out, and as `"user"` otherwise. Render the preference on the server from a cookie so the first paint already matches the choice.

## 115: How do Magic UI components use CSS variables for theming?

Border Beam and similar components read colours from CSS custom properties, such as `--color-from` and `--color-to`, which the component sets inline or through its classes. You can override those variables on a parent element to restyle every instance in a section without changing props. This approach keeps dark and light themes in one place, in your global CSS.

```css
.hero-theme {
  --color-from: #22c55e;
  --color-to: #3b82f6;
}
```

## 116: How do you keep Magic UI decorative layers out of the accessibility tree?

Add `aria-hidden="true"` to the wrapper of purely decorative effects, such as Dot Pattern, Grid Pattern and Particles. Screen readers then skip the SVG or canvas content, while the text content stays available. Do not hide content that carries meaning, such as a chart's labels.

```tsx
import { DotPattern } from "@/components/ui/dot-pattern";

export function Banner() {
  return (
    <section className="relative">
      <div aria-hidden="true" className="absolute inset-0">
        <DotPattern className="h-full w-full" />
      </div>
      <p className="relative">Launch week is here</p>
    </section>
  );
}
```

## 117: Does Text Animate change what search engines index?

Text Animate splits the text into spans, but it keeps the full string available, so the page text remains in the HTML. Check the rendered HTML in a Server Component or a test render, since a client-only render may delay the text. For headings that matter to search, make sure the text is present in the first server response.

## 118: How does the Typing Animation cursor behave in a server-rendered page?

The component starts typing only after mount and when it enters the viewport, so the server HTML shows the content in its initial state. Decide what that initial state should be, for example the full text or an empty span, and make sure it reads correctly without JavaScript. Test the page with JavaScript disabled to see the fallback.

## 119: How do you handle layout shift with Number Ticker in a stat row?

Reserve the width and height of the number before the animation runs, because the digits change width as they count. Use a fixed-width container or a monospace font with tabular numerals, and give the element a minimum width. This avoids shifting the rest of the row, which affects the Cumulative Layout Shift score.

## 120: What is the effect of Globe loading on Core Web Vitals?

The Globe's JavaScript and drawing setup add work to the main thread, so it can hurt Interaction to Next Paint if it loads on the critical path. Load it with dynamic import below the fold, and reserve its container size to avoid layout shift. Measure with real user data, not only a local run.

## 121: Why does an Animated Beam inside a scroll container need extra care?

The beam measures element positions at a point in time, so scrolling the container can move the endpoints while the path stays in the old place. Keep the three refs inside the same scroll container, and recalculate or reposition after scroll events if the layout depends on them. Test with the container scrolled to the bottom, not only at the top.

## 122: How does React Strict Mode affect Magic UI components?

In development, Strict Mode runs effects twice to find cleanup bugs. A component that starts an animation or a timer must clean it up correctly, or you see duplicate effects in development only. Confirm that your own effects around Magic UI components clean up their listeners and timers.

## 123: How do you snapshot-test a Magic UI page without flaky animation frames?

Turn on reduced motion in the test browser, wait for the layout to settle, and mask the regions that show live values such as clocks or numbers. Playwright's `toHaveScreenshot` accepts a `mask` option, which covers the dynamic areas with a solid colour. Keep the snapshot tests separate from the unit tests so failures are easy to read.

```ts
import { test, expect } from "@playwright/test";

test("pricing card matches snapshot", async ({ page }) => {
  await page.emulateMedia({ reducedMotion: "reduce" });
  await page.goto("/pricing");
  await expect(page.getByTestId("pro-card")).toHaveScreenshot({
    mask: [page.getByTestId("live-count")],
  });
});
```

## 124: When should you replace a copied Magic UI component with your own implementation?

Replace it when the component's API or motion no longer fits your product, such as when you need a custom motion curve or a different accessibility behaviour. Keep the original file untouched if you still need updates, and create a new file with your own name. Document the change, so the next person knows the copy is no longer the registry version.

## 125: How do you decide whether a motion effect belongs in an enterprise dashboard?

Dashboards are used for long periods to read numbers, so constant decorative motion can distract and slow users down. Limit the effects to empty states, onboarding and first-run moments, and keep data areas static. Measure task completion time and gather feedback before expanding the use of motion.

## 126: How do you migrate a page from a custom CSS animation to a Magic UI component?

List the existing keyframes, map each one to a component with the same effect, and keep the timing and easing values. Replace the animation in one section at a time, and compare the result with screenshots or a side-by-side check. Remove the old keyframes only after the new component passes your tests.

## 127: How do you migrate from framer-motion imports in copied Magic UI files?

Change each `framer-motion` import to `motion/react`, and install `motion` in the project. Check that the component API still matches, because props such as `motionProps` and `variants` follow the same shape. Run the tests and a visual check after the change, since the imports are the only edit you expect.

## 128: How do you migrate from Tailwind v3 to v4 for Magic UI?

Upgrade Tailwind and its Vite or PostCSS plugin, then replace the `@tailwind` directives with `@import "tailwindcss"`. Move the theme tokens into an `@theme` block and update renamed utilities, such as the new `bg-linear-*` gradient names. Check the copied Magic UI files for arbitrary values, because the v4 syntax differs from v3.

## 129: How do you migrate a page that uses Pages Router to the App Router with Magic UI?

Move client-only components into files that start with `"use client"`, and keep the page data fetching in Server Components. Components that depend on `window` need a client wrapper and, if needed, `next/dynamic` with `ssr: false`. Test each route, since the Pages Router code may render the components differently.

## 130: What changes when you move a Magic UI component to a shared design system package?

The copied file must import the shared `cn` helper and any tokens from the package, and it must keep its `"use client"` directive. Export the component from the package index, and update the import paths in every app. Version the package, so apps can upgrade the component on their own schedule.

## 131: How do you handle a Magic UI component that fails under React 19 or a new Next.js release?

Check the component's peer requirements and the release notes of React and Next.js, then reproduce the error in a minimal page. Update the copied source only where the error comes from the component, and keep the change small. Report the bug upstream with the reproduction, so the registry can fix it for everyone.

## 132: What is the risk of using many decorative components on one page?

Each animated component adds work to the main thread and the GPU, and the costs add up when they run together. Long pages can also trigger many off-screen animations that never become visible. Limit the number of active effects per viewport, and check the performance budget after each new component.

## 133: How do you design a token layer so Magic UI colours follow your brand?

Define the brand colours as CSS variables in your global CSS, then pass them to components through the `--color-*` variables or the color props. Keep the raw hex values out of your components, so a rebrand changes one file. Check contrast for each token in both themes.

## 134: What trade-offs come with copying components instead of importing them from a package?

Copying gives you full control over the code, and you can change the motion or the markup without waiting for a release. The cost is that you own the bug fixes and the updates, and each copy can drift from the registry. Keep a short list of the files you changed, so the next upgrade is easier.

## 135: How do you test that a Magic UI component respects prefers-reduced-motion in unit tests?

Mock `window.matchMedia` in the test setup to return `matches: true` for the reduced motion query, then render the component and assert on the static output. If the component uses `useReducedMotion`, the mock drives that hook too. Keep one test per component to catch regressions when the copied file changes.

```ts
// test setup
Object.defineProperty(window, "matchMedia", {
  writable: true,
  value: (query: string) => ({
    matches: query === "(prefers-reduced-motion: reduce)",
    media: query,
    onchange: null,
    addListener() {},
    removeListener() {},
    addEventListener() {},
    removeEventListener() {},
    dispatchEvent() {
      return false;
    },
  }),
});
```

## 136: How do you reason about the timing of Typing Animation when the text changes at runtime?

The component reads its text when it starts, so changing `children` or `words` after mount may not restart the typing from the beginning. Give the element a `key` that changes with the content, which forces a fresh mount and a new run. Test the update path, because it is easy to miss in a static demo.

```tsx
import { TypingAnimation } from "@/components/ui/typing-animation";

export function Status({ message }: { message: string }) {
  return <TypingAnimation key={message}>{message}</TypingAnimation>;
}
```

## 137: How do you handle a Magic UI component that receives a changing words array?

A new array with the same words should not restart the loop, so memoise the array in the parent with `useMemo`. If the words really change, pair the change with a `key` so the component resets. This prevents the animation from restarting on every parent render.

## 138: Why might useInView in Blur Fade fire too late on a long page?

The `inViewMargin` value controls when the element counts as visible, and a large negative margin delays the trigger. The default of `-50px` is small, so a very tall element can enter the viewport before its middle is visible. Adjust the margin for your layout and check the trigger on mobile, where the viewport is shorter.

## 139: How do you make sure an Animated List does not leak memory when items are removed?

Animated List adds its children on a timer, so removing items while the timer is pending can leave stale work behind. Keep the list in state with stable `key` values, and clear the items when the component unmounts. Test the unmount path with a quick navigation away from the page.

## 140: How do you choose between Shimmer Button and a plain Button for a primary action?

Use the plain button for forms and critical flows, because the shimmer adds motion to a control that people press many times. Reserve the Shimmer Button for a single landing page call to action where the effect draws attention. Check the focus ring and the disabled state, since the sweep can hide them.

## 141: How do you make sure a Magic UI button keeps a visible focus ring?

Keep the focus style on the element itself, not only on the shimmer layer, and do not remove the outline with `outline-none` unless you replace it. Test with the keyboard, because tabbing onto the button should show a clear ring. Check the colour contrast of the ring against the button and the page background.

## 142: How do you implement a Dock with keyboard navigation?

Each child is a focusable link or button, so Tab moves through the Dock in DOM order. The magnification is visual only, so keyboard focus still works, but you should check that the focused item is visible at the magnified size. Add a skip link when the Dock is the only navigation in a section.

## 143: What is a good strategy for Globe data that changes often?

Keep the globe's markers in a stable array, and update only the data that changed, rather than replacing the whole configuration on each render. Recreating the config object on every render can restart the drawing setup and waste frames. Memoise the config with `useMemo` in the parent.

## 144: How do you avoid expensive re-renders when a Magic UI component sits inside a context provider?

Any change to a context value re-renders every consumer, including the Magic UI component, so split the context into stable and frequent values. Pass the animation props as primitives where you can, and wrap the component in `memo` when its props rarely change. Profile with React DevTools to confirm the change helped.

## 145: How do you combine Magic Card with a form input inside it?

Magic Card forwards pointer event handlers, so the spotlight follows the pointer over the whole card, including inputs. Keep the input's own hover and focus styles visible, and make sure the spotlight does not hide the label. Test keyboard focus on the input, since the spotlight has no effect on focus order.

## 146: How do you choose the right Magic UI component for a product page hero?

Start with the message, then pick one focal effect, such as Text Animate for the heading and Shimmer Button for the call to action, and keep the rest static. Check that the page still reads well with reduced motion and without JavaScript. Use the MCP server or the component docs to compare the options before you copy the code.

## 147: How do you review a pull request that adds several Magic UI components?

Check that each new file has the `"use client"` directive where needed, imports from `motion/react`, and uses the `@/` alias. Confirm the Tailwind classes are valid for v4 and that each component has a reduced motion path. Ask for a screenshot or a short recording, because the visual result is the main thing the review must confirm.

## 148: What is the difference between the MCP server and the Magic UI CLI?

The CLI copies component source into your project and installs dependencies, which changes your files. The MCP server is read-only and lets an AI tool look up components and their install commands. Use the MCP server to choose and plan, and the CLI to apply the change.

## 149: How do you debug a Magic UI animation that works in development but not in production?

Check that the production build includes the CSS for the animation classes, because a purged or missing `@theme` block removes the keyframes. Confirm that environment variables and the `"use client"` boundary are the same in the production build. Compare the built HTML and the computed styles in the production URL, not only in `pnpm dev`.

## 150: What would you check first when a Magic UI component looks correct on desktop but breaks on a phone?

Check the parent container's width and height, since most components assume a fixed box for their layer. Look for overflow that clips the effect, and for text that wraps differently at small sizes. Test the breakpoint with the device emulator and with real hardware, because touch input and smaller viewports change the layout.
