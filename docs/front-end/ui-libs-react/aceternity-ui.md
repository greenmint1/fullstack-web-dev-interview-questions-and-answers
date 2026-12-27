# Aceternity UI Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 interview questions and answers about Aceternity UI: 50 easy, 50 moderate and 50 advanced. Aceternity UI is not an npm package. Its components are copied into your project through the shadcn CLI registry, so the answers describe the setup as of December 2026. They cover installation, motion (motion/react), Tailwind CSS v4 keyframes, performance, reduced motion, accessibility, Server Components, licensing and Pro, and debugging animated components.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Aceternity UI?](#1-what-is-aceternity-ui)
- [2: How is Aceternity UI different from a library like MUI?](#2-how-is-aceternity-ui-different-from-a-library-like-mui)
- [3: What does "copy into your codebase" mean for Aceternity components?](#3-what-does-copy-into-your-codebase-mean-for-aceternity-components)
- [4: What do you need before you add Aceternity components?](#4-what-do-you-need-before-you-add-aceternity-components)
- [5: How do you install a free Aceternity component?](#5-how-do-you-install-a-free-aceternity-component)
- [6: What does the @aceternity prefix mean in the install command?](#6-what-does-the-aceternity-prefix-mean-in-the-install-command)
- [7: What is components.json and why does the CLI need it?](#7-what-is-componentsjson-and-why-does-the-cli-need-it)
- [8: What is the cn helper, and why do Aceternity components use it?](#8-what-is-the-cn-helper-and-why-do-aceternity-components-use-it)
- [9: Which motion package do Aceternity components depend on?](#9-which-motion-package-do-aceternity-components-depend-on)
- [10: How do you import from motion in a React component?](#10-how-do-you-import-from-motion-in-a-react-component)
- [11: What does Tailwind CSS v4 need in globals.css?](#11-what-does-tailwind-css-v4-need-in-globalscss)
- [12: What is the @theme inline block used for?](#12-what-is-the-theme-inline-block-used-for)
- [13: What does "use client" mean in an Aceternity component file?](#13-what-does-use-client-mean-in-an-aceternity-component-file)
- [14: Why do many Aceternity effects need to be client components?](#14-why-do-many-aceternity-effects-need-to-be-client-components)
- [15: What does the 3D Card Effect export?](#15-what-does-the-3d-card-effect-export)
- [16: What is the role of CardContainer in the 3D card?](#16-what-is-the-role-of-cardcontainer-in-the-3d-card)
- [17: What is the role of CardBody and CardItem?](#17-what-is-the-role-of-cardbody-and-carditem)
- [18: What does the as prop do on CardItem?](#18-what-does-the-as-prop-do-on-carditem)
- [19: What do translateZ and rotate props do on CardItem?](#19-what-do-translatez-and-rotate-props-do-on-carditem)
- [20: What is the Text Generate Effect?](#20-what-is-the-text-generate-effect)
- [21: What does the words prop accept in Text Generate Effect?](#21-what-does-the-words-prop-accept-in-text-generate-effect)
- [22: What does the duration prop control on Text Generate Effect?](#22-what-does-the-duration-prop-control-on-text-generate-effect)
- [23: What is Infinite Moving Cards?](#23-what-is-infinite-moving-cards)
- [24: What does pauseOnHover do in Infinite Moving Cards?](#24-what-does-pauseonhover-do-in-infinite-moving-cards)
- [25: What does the direction prop control?](#25-what-does-the-direction-prop-control)
- [26: What is Bento Grid, and what does it contain?](#26-what-is-bento-grid-and-what-does-it-contain)
- [27: How is the items array used in Bento Grid?](#27-how-is-the-items-array-used-in-bento-grid)
- [28: What is Moving Border used for?](#28-what-is-moving-border-used-for)
- [29: What does borderRadius do on Moving Border?](#29-what-does-borderradius-do-on-moving-border)
- [30: What is the default duration of Moving Border?](#30-what-is-the-default-duration-of-moving-border)
- [31: What does the as prop do on Moving Border?](#31-what-does-the-as-prop-do-on-moving-border)
- [32: What is Spotlight New?](#32-what-is-spotlight-new)
- [33: What do the width and height props do on Spotlight New?](#33-what-do-the-width-and-height-props-do-on-spotlight-new)
- [34: What does duration do on Spotlight New?](#34-what-does-duration-do-on-spotlight-new)
- [35: What are the gradient props on Spotlight New?](#35-what-are-the-gradient-props-on-spotlight-new)
- [36: What is the Aceternity UI registry URL pattern?](#36-what-is-the-aceternity-ui-registry-url-pattern)
- [37: What is the difference between free components and Pro blocks?](#37-what-is-the-difference-between-free-components-and-pro-blocks)
- [38: How many components are in the free library?](#38-how-many-components-are-in-the-free-library)
- [39: What is Animated Tooltip?](#39-what-is-animated-tooltip)
- [40: What is Floating Dock?](#40-what-is-floating-dock)
- [41: What is Sparkles?](#41-what-is-sparkles)
- [42: What is Aurora Background?](#42-what-is-aurora-background)
- [43: What is Background Beams?](#43-what-is-background-beams)
- [44: What is Wavy Background?](#44-what-is-wavy-background)
- [45: What is Meteor Effect?](#45-what-is-meteor-effect)
- [46: What is Floating Navbar?](#46-what-is-floating-navbar)
- [47: What is Animated Modal?](#47-what-is-animated-modal)
- [48: What is Card Stack?](#48-what-is-card-stack)
- [49: What is Typewriter Effect?](#49-what-is-typewriter-effect)
- [50: What is Animated Tabs?](#50-what-is-animated-tabs)

### Moderate Questions (51-100)

- [51: How do you install motion and confirm the version?](#51-how-do-you-install-motion-and-confirm-the-version)
- [52: Where does the CLI put a component file, and how do you change it?](#52-where-does-the-cli-put-a-component-file-and-how-do-you-change-it)
- [53: How do you add the @aceternity registry to components.json?](#53-how-do-you-add-the-aceternity-registry-to-componentsjson)
- [54: How do you connect the Aceternity MCP server to Claude Code?](#54-how-do-you-connect-the-aceternity-mcp-server-to-claude-code)
- [55: How do you add a full landing page with one command?](#55-how-do-you-add-a-full-landing-page-with-one-command)
- [56: How do you set the speed of Infinite Moving Cards with CSS?](#56-how-do-you-set-the-speed-of-infinite-moving-cards-with-css)
- [57: How do you render Infinite Moving Cards with a testimonial array?](#57-how-do-you-render-infinite-moving-cards-with-a-testimonial-array)
- [58: How do you use Text Generate Effect in a hero heading?](#58-how-do-you-use-text-generate-effect-in-a-hero-heading)
- [59: How do you change the Spotlight New colors to match a brand?](#59-how-do-you-change-the-spotlight-new-colors-to-match-a-brand)
- [60: How do you use CardContainer and CardItem to build a product card?](#60-how-do-you-use-cardcontainer-and-carditem-to-build-a-product-card)
- [61: How do you make a 3D card responsive on small screens?](#61-how-do-you-make-a-3d-card-responsive-on-small-screens)
- [62: How do you build a Bento Grid from data loaded on the server?](#62-how-do-you-build-a-bento-grid-from-data-loaded-on-the-server)
- [63: How do you set the shape and speed of Moving Border?](#63-how-do-you-set-the-shape-and-speed-of-moving-border)
- [64: How do you use Moving Border as a form submit button?](#64-how-do-you-use-moving-border-as-a-form-submit-button)
- [65: How do you define brand colors with @theme inline?](#65-how-do-you-define-brand-colors-with-theme-inline)
- [66: How do you enable dark mode with Tailwind v4 for Aceternity components?](#66-how-do-you-enable-dark-mode-with-tailwind-v4-for-aceternity-components)
- [67: How do you use a client effect inside a Server Component page?](#67-how-do-you-use-a-client-effect-inside-a-server-component-page)
- [68: How do you pass server data into a client effect?](#68-how-do-you-pass-server-data-into-a-client-effect)
- [69: How do you lazy-load a heavy background effect in Next.js?](#69-how-do-you-lazy-load-a-heavy-background-effect-in-nextjs)
- [70: How do you guard effects that read window or matchMedia?](#70-how-do-you-guard-effects-that-read-window-or-matchmedia)
- [71: How do you use Tailwind motion-safe and motion-reduce variants?](#71-how-do-you-use-tailwind-motion-safe-and-motion-reduce-variants)
- [72: How do you respect reduced motion for all Motion components at once?](#72-how-do-you-respect-reduced-motion-for-all-motion-components-at-once)
- [73: How do you test a component that uses motion with Vitest?](#73-how-do-you-test-a-component-that-uses-motion-with-vitest)
- [74: Why does an Aceternity animation not run at all?](#74-why-does-an-aceternity-animation-not-run-at-all)
- [75: How do you confirm a Tailwind class from a copied component exists in the CSS?](#75-how-do-you-confirm-a-tailwind-class-from-a-copied-component-exists-in-the-css)
- [76: How do you add Aceternity components to a Vite React app?](#76-how-do-you-add-aceternity-components-to-a-vite-react-app)
- [77: How do you add keyframes to a Tailwind v3 project?](#77-how-do-you-add-keyframes-to-a-tailwind-v3-project)
- [78: How do you override a component's default class?](#78-how-do-you-override-a-components-default-class)
- [79: What class conflicts does cn solve?](#79-what-class-conflicts-does-cn-solve)
- [80: How do you upgrade a copied component to a newer version?](#80-how-do-you-upgrade-a-copied-component-to-a-newer-version)
- [81: How do you keep track of which Aceternity components you copied?](#81-how-do-you-keep-track-of-which-aceternity-components-you-copied)
- [82: How do you build a Floating Navbar that changes on scroll?](#82-how-do-you-build-a-floating-navbar-that-changes-on-scroll)
- [83: How do you close an Animated Modal with the Escape key?](#83-how-do-you-close-an-animated-modal-with-the-escape-key)
- [84: How do you choose between Floating Dock and a normal navbar?](#84-how-do-you-choose-between-floating-dock-and-a-normal-navbar)
- [85: How do you show a Multi Step Loader during an async task?](#85-how-do-you-show-a-multi-step-loader-during-an-async-task)
- [86: How do you add a pause control to an infinite scroll?](#86-how-do-you-add-a-pause-control-to-an-infinite-scroll)
- [87: How do you cycle Typewriter Effect through a list of phrases?](#87-how-do-you-cycle-typewriter-effect-through-a-list-of-phrases)
- [88: How do you use Card Spotlight in a grid?](#88-how-do-you-use-card-spotlight-in-a-grid)
- [89: How do you add the Sidebar to a Next.js dashboard layout?](#89-how-do-you-add-the-sidebar-to-a-nextjs-dashboard-layout)
- [90: How do you choose between an Aceternity effect and a plain CSS transition?](#90-how-do-you-choose-between-an-aceternity-effect-and-a-plain-css-transition)
- [91: How do you make an Animated Tooltip work with keyboard focus?](#91-how-do-you-make-an-animated-tooltip-work-with-keyboard-focus)
- [92: How do you build an accessible Compare slider?](#92-how-do-you-build-an-accessible-compare-slider)
- [93: How do you use Tracing Beam along a long article?](#93-how-do-you-use-tracing-beam-along-a-long-article)
- [94: How do you use Sticky Scroll Reveal for a feature explainer?](#94-how-do-you-use-sticky-scroll-reveal-for-a-feature-explainer)
- [95: How do you handle Hero Parallax on small screens?](#95-how-do-you-handle-hero-parallax-on-small-screens)
- [96: How do you stop a background effect from blocking clicks?](#96-how-do-you-stop-a-background-effect-from-blocking-clicks)
- [97: Is the Code Block component safe for user-supplied code?](#97-is-the-code-block-component-safe-for-user-supplied-code)
- [98: How do you put a shadcn Button and a moving border together?](#98-how-do-you-put-a-shadcn-button-and-a-moving-border-together)
- [99: How do you keep the h1 semantic when you use a text effect?](#99-how-do-you-keep-the-h1-semantic-when-you-use-a-text-effect)
- [100: How do you combine several hero effects without slowing the page?](#100-how-do-you-combine-several-hero-effects-without-slowing-the-page)

### Advanced Questions (101-150)

- [101: Why do some Aceternity effects run smoothly while others stutter?](#101-why-do-some-aceternity-effects-run-smoothly-while-others-stutter)
- [102: What makes a large blurred spotlight expensive?](#102-what-makes-a-large-blurred-spotlight-expensive)
- [103: How does motion schedule its frames?](#103-how-does-motion-schedule-its-frames)
- [104: How do you use useReducedMotion in a custom effect wrapper?](#104-how-do-you-use-usereducedmotion-in-a-custom-effect-wrapper)
- [105: How does MotionConfig differ from the CSS prefers-reduced-motion query?](#105-how-does-motionconfig-differ-from-the-css-prefers-reduced-motion-query)
- [106: Why does an infinite CSS animation cost more on low-end devices?](#106-why-does-an-infinite-css-animation-cost-more-on-low-end-devices)
- [107: How do you measure the cost of an effect?](#107-how-do-you-measure-the-cost-of-an-effect)
- [108: How do you keep the bundle small when you use many effects?](#108-how-do-you-keep-the-bundle-small-when-you-use-many-effects)
- [109: How do you avoid hydration mismatches in random background effects?](#109-how-do-you-avoid-hydration-mismatches-in-random-background-effects)
- [110: How do you size and clean up a canvas-based effect?](#110-how-do-you-size-and-clean-up-a-canvas-based-effect)
- [111: How do you build a mouse-tilt effect with motion values?](#111-how-do-you-build-a-mouse-tilt-effect-with-motion-values)
- [112: How does translateZ create depth, and what breaks it?](#112-how-does-translatez-create-depth-and-what-breaks-it)
- [113: Why does a 3D card break inside a z-indexed parent?](#113-why-does-a-3d-card-break-inside-a-z-indexed-parent)
- [114: How do "use client" boundaries spread in a Next.js app?](#114-how-do-use-client-boundaries-spread-in-a-nextjs-app)
- [115: Why can't a Server Component pass a function to a client effect?](#115-why-cant-a-server-component-pass-a-function-to-a-client-effect)
- [116: Can a Server Component pass JSX such as icons into Bento Grid items?](#116-can-a-server-component-pass-jsx-such-as-icons-into-bento-grid-items)
- [117: How do you guard browser-only APIs such as IntersectionObserver?](#117-how-do-you-guard-browser-only-apis-such-as-intersectionobserver)
- [118: How do you prevent layout shift when a text effect changes words?](#118-how-do-you-prevent-layout-shift-when-a-text-effect-changes-words)
- [119: How do Text Generate and Typewriter effects affect screen readers?](#119-how-do-text-generate-and-typewriter-effects-affect-screen-readers)
- [120: How do you keep focus visible on a Moving Border button?](#120-how-do-you-keep-focus-visible-on-a-moving-border-button)
- [121: How do you check text contrast over an animated background?](#121-how-do-you-check-text-contrast-over-an-animated-background)
- [122: What does WCAG 2.2.2 require for moving content?](#122-what-does-wcag-222-require-for-moving-content)
- [123: What does WCAG 2.3.1 mean for sparkles and meteors?](#123-what-does-wcag-231-mean-for-sparkles-and-meteors)
- [124: How do hover-only effects affect WCAG 1.4.13?](#124-how-do-hover-only-effects-affect-wcag-1413)
- [125: How do gradient backgrounds behave in forced-colors mode?](#125-how-do-gradient-backgrounds-behave-in-forced-colors-mode)
- [126: What can you do with the free Aceternity components?](#126-what-can-you-do-with-the-free-aceternity-components)
- [127: Can you build a client site with Aceternity components?](#127-can-you-build-a-client-site-with-aceternity-components)
- [128: Can you sell a template that includes Aceternity source code?](#128-can-you-sell-a-template-that-includes-aceternity-source-code)
- [129: What is the difference between a component, a block, a template and a page?](#129-what-is-the-difference-between-a-component-a-block-a-template-and-a-page)
- [130: How do you give the CLI access to paid registry items?](#130-how-do-you-give-the-cli-access-to-paid-registry-items)
- [131: How do you review a copied component before you commit it?](#131-how-do-you-review-a-copied-component-before-you-commit-it)
- [132: How do you avoid XSS when you use Aceternity components with user content?](#132-how-do-you-avoid-xss-when-you-use-aceternity-components-with-user-content)
- [133: What changes when you move from framer-motion to motion?](#133-what-changes-when-you-move-from-framer-motion-to-motion)
- [134: What changes when you move from Tailwind v3 to v4?](#134-what-changes-when-you-move-from-tailwind-v3-to-v4)
- [135: How do you update copied components when the upstream changes?](#135-how-do-you-update-copied-components-when-the-upstream-changes)
- [136: Does React 19 change how you write Aceternity components?](#136-does-react-19-change-how-you-write-aceternity-components)
- [137: When do you choose Aceternity UI over shadcn/ui primitives?](#137-when-do-you-choose-aceternity-ui-over-shadcnui-primitives)
- [138: How do you diagnose a landing page that scores badly in Lighthouse?](#138-how-do-you-diagnose-a-landing-page-that-scores-badly-in-lighthouse)
- [139: How do you theme many effects from one place?](#139-how-do-you-theme-many-effects-from-one-place)
- [140: How do you remove unused Aceternity components safely?](#140-how-do-you-remove-unused-aceternity-components-safely)
- [141: How do you review a component an AI agent installed through MCP?](#141-how-do-you-review-a-component-an-ai-agent-installed-through-mcp)
- [142: Why does a background component cause a hydration error?](#142-why-does-a-background-component-cause-a-hydration-error)
- [143: Why does a hero overlay block the hero's button?](#143-why-does-a-hero-overlay-block-the-heros-button)
- [144: Why does a blurred effect stutter on Safari?](#144-why-does-a-blurred-effect-stutter-on-safari)
- [145: Why does the layout jump when a font loads?](#145-why-does-the-layout-jump-when-a-font-loads)
- [146: Why are some Aceternity classes missing in production?](#146-why-are-some-aceternity-classes-missing-in-production)
- [147: Why does Infinite Moving Cards scroll at the wrong speed?](#147-why-does-infinite-moving-cards-scroll-at-the-wrong-speed)
- [148: Why do you get "Element type is invalid" after copying a component?](#148-why-do-you-get-element-type-is-invalid-after-copying-a-component)
- [149: Why does an effect work in development but not in the production build?](#149-why-does-an-effect-work-in-development-but-not-in-the-production-build)
- [150: How do you move a template's design into your own brand?](#150-how-do-you-move-a-templates-design-into-your-own-brand)

---

# Easy Questions (1-50)

## 1: What is Aceternity UI?

Aceternity UI is a collection of animated React components, built with Tailwind CSS and Motion (formerly Framer Motion), for landing pages and marketing sites. Its effects include spotlights, animated backgrounds, 3D cards, text effects and bento layouts. Unlike a traditional library, you do not add a package with the components inside it. You copy the component source into your project, and then you can change it.

## 2: How is Aceternity UI different from a library like MUI?

MUI ships its components as an npm package that you import and style through a theme. Aceternity UI delivers each component as a source file through the shadcn CLI, so the code lives in your repository. That makes the effects easy to read and edit, but it also means you own updates and fixes yourself.

## 3: What does "copy into your codebase" mean for Aceternity components?

The shadcn CLI writes the component file into your project, usually under `components/ui`. After that, the file is yours, and the project no longer depends on a version number for it. Changes you make to the file stay until you deliberately re-add the component.

## 4: What do you need before you add Aceternity components?

You need a React project with Tailwind CSS, which the docs show with Next.js. The official Next.js setup uses `create-next-app` with TypeScript, Tailwind CSS and the App Router. You also need the shadcn project configuration, which the CLI creates with `init`.

```bash
npx create-next-app@latest my-app
cd my-app
npm run dev
```

## 5: How do you install a free Aceternity component?

Run the shadcn `add` command with the `@aceternity` namespace and the component slug. The slug is the part of the component URL after `/components/`. For example, the 3D Card Effect uses `3d-card`.

```bash
npx shadcn@latest add @aceternity/3d-card
```

## 6: What does the @aceternity prefix mean in the install command?

It tells the shadcn CLI which registry to use. The `@aceternity` name is set in `components.json`, and it maps to the Aceternity registry URL. Without that mapping, the CLI does not know where to find the component.

## 7: What is components.json and why does the CLI need it?

`components.json` is the shadcn configuration file at the project root. It records the style, the Tailwind CSS file, the path aliases and the registries. The CLI reads it to decide where to write files and how to resolve imports such as `@/components`.

## 8: What is the cn helper, and why do Aceternity components use it?

`cn` is a small helper that joins class names with `clsx` and merges Tailwind classes with `tailwind-merge`. Components use it so that a class you pass in can override a default class without both ending up in the output. Most shadcn projects create it in `lib/utils.ts`.

```ts
import { clsx, type ClassValue } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

## 9: Which motion package do Aceternity components depend on?

Aceternity components are built with Motion, the package formerly named Framer Motion. You install it with `npm install motion`. Older components and examples may still import from `framer-motion`, but new code should use the `motion` package.

```bash
npm install motion
```

## 10: How do you import from motion in a React component?

Import from the `motion/react` entry point. It exports the `motion` components, hooks such as `useMotionValue`, and `AnimatePresence`. The `motion/react` path is the current form for React projects.

```tsx
import { motion, AnimatePresence } from "motion/react";

export function FadeIn({ children }: { children: React.ReactNode }) {
  return (
    <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }}>
      {children}
    </motion.div>
  );
}
```

## 11: What does Tailwind CSS v4 need in globals.css?

In Tailwind v4 you do not use the three `@tailwind` directives. You add a single import, `@import "tailwindcss";`, to your global stylesheet. Theme values and custom animations are added in CSS with `@theme`, not in a JavaScript config file.

```css
@import "tailwindcss";
```

## 12: What is the @theme inline block used for?

`@theme inline` defines design tokens and custom animations in CSS. Aceternity components that need a custom keyframe use this block to register it. For example, the Infinite Moving Cards component adds an animation utility named `--animate-scroll`, which Tailwind turns into a class.

```css
@import "tailwindcss";

@theme inline {
  --animate-scroll: scroll var(--animation-duration, 40s)
    var(--animation-direction, forwards) linear infinite;

  @keyframes scroll {
    to {
      transform: translate(calc(-50% - 0.5rem));
    }
  }
}
```

## 13: What does "use client" mean in an Aceternity component file?

`"use client"` is a directive that marks a file and everything it imports as a Client Component in the Next.js App Router. Effects that use hooks, refs, pointer events or Motion need the browser, so they must run on the client. You put the directive at the very top of the file, before any imports.

```tsx
"use client";

import { motion } from "motion/react";
```

## 14: Why do many Aceternity effects need to be client components?

Most effects read the mouse position, run timers or use state to drive animation, and those features only exist in the browser. A Server Component cannot use `useState` or event handlers. You therefore keep the effect in a client file and render it from a server page as a child.

## 15: What does the 3D Card Effect export?

The 3D Card Effect is installed with `npx shadcn@latest add @aceternity/3d-card`. Its documented building blocks are `CardContainer`, `CardBody` and `CardItem`. You nest them: the container sets up the perspective, the body is the card surface, and each item is a layer that moves in 3D.

## 16: What is the role of CardContainer in the 3D card?

`CardContainer` is the outer wrapper that creates the 3D perspective and tracks the pointer. It accepts `children`, a `className` for its own element and a `containerClassName` for the outer wrapper. Everything that should tilt goes inside it.

## 17: What is the role of CardBody and CardItem?

`CardBody` is the visible card surface, and it takes `children` and `className`. `CardItem` is a layer inside the body, and it is where the 3D movement happens. You place a title, image or button in its own `CardItem` so each layer moves at a different depth.

## 18: What does the as prop do on CardItem?

The `as` prop sets the HTML element or component that `CardItem` renders, and its default is `"div"`. You can use `as="a"` for a link or `as="h2"` for a heading, which keeps the markup semantic. Pick the element for meaning first, then style it with `className`.

```tsx
<CardItem as="a" href="/docs" translateZ={40} className="text-xl font-bold">
  Read the docs
</CardItem>
```

## 19: What do translateZ and rotate props do on CardItem?

`translateX`, `translateY` and `translateZ` move a layer on each axis, and `rotateX`, `rotateY` and `rotateZ` rotate it. The docs list these as numbers or strings. A larger `translateZ` makes a layer appear closer to the viewer, so the element looks lifted off the card.

## 20: What is the Text Generate Effect?

Text Generate Effect reveals a sentence word by word, so the text appears to be generated in front of the reader. It is used for hero headings and intro copy. The main props are `words`, `duration`, `filter` and `className`.

## 21: What does the words prop accept in Text Generate Effect?

The `words` prop takes the string you want to animate. The component splits it into words and animates them in order. Keep the text short for a hero, because each word adds time to the animation. The docs page does not show the export name, so check the copied file before you import it.

```tsx
<TextGenerateEffect words="Build interfaces that feel alive." />
```

## 22: What does the duration prop control on Text Generate Effect?

`duration` sets how long the animation takes, as a number. A higher value makes the reveal slower. It is only a timing setting, so it does not change the words or the final text.

## 23: What is Infinite Moving Cards?

Infinite Moving Cards is a horizontal strip that scrolls endlessly, and it is often used for testimonials or logo rows. It is installed with `npx shadcn@latest add @aceternity/infinite-moving-cards`. It takes an `items` array of objects with `quote`, `name` and `title`.

## 24: What does pauseOnHover do in Infinite Moving Cards?

`pauseOnHover` pauses the scroll while the pointer is over the strip. The docs state its default is `true`. This helps users read a quote without it moving away.

## 25: What does the direction prop control?

The `direction` prop sets the scroll direction to `"left"` or `"right"`, and the default is `"left"`. The `speed` prop accepts `"fast"`, `"normal"` or `"slow"`, and the default is `"fast"`. Both affect only the motion, not the content.

## 26: What is Bento Grid, and what does it contain?

Bento Grid is a layout of cards of different sizes, similar to a Japanese bento box, and it is used for feature sections. It is installed with `npx shadcn@latest add @aceternity/bento-grid`. Its documented props are `className` and `items`, where each item has a `title`, `description`, `header` and `icon`.

## 27: How is the items array used in Bento Grid?

Each entry in `items` describes one card. The `header` and `icon` fields are React nodes, so you can pass JSX such as an image or an icon element. The grid maps over the array and renders a `BentoGridItem` for each entry.

```tsx
const items = [
  {
    title: "Fast builds",
    description: "Ship pages in minutes.",
    header: <div className="h-24 rounded-xl bg-neutral-200" />,
    icon: <span aria-hidden="true">*</span>,
  },
];
```

## 28: What is Moving Border used for?

Moving Border is a button with a light that travels around its edge. It is used as a call to action on landing pages. It is installed with `npx shadcn@latest add @aceternity/moving-border`.

## 29: What does borderRadius do on Moving Border?

`borderRadius` sets the corner radius of the button, and the docs give its default as `"1.75rem"`. You change it to match your design, for example to `"9999px"` for a pill shape. The prop is a string, so include the unit.

## 30: What is the default duration of Moving Border?

The `duration` prop sets how long one lap of the border takes, in milliseconds. The docs give its default as `2000`, which is two seconds. A higher number makes the light move more slowly.

## 31: What does the as prop do on Moving Border?

The `as` prop changes the element the component renders, and the default is `"button"`. You can pass `"a"` for a link styled as a call to action. Choose the element by its job, so a navigation link should stay a link.

## 32: What is Spotlight New?

Spotlight New is a large, soft light beam that sweeps across a hero section. It is installed with `npx shadcn@latest add @aceternity/spotlight-new`. It takes gradient props, plus numeric props for size, timing and offset.

## 33: What do the width and height props do on Spotlight New?

`width` sets the width of the main light in pixels, with a default of `560`. `height` sets the height of the light elements, with a default of `1380`. `smallWidth` controls the width of the smaller side lights, with a default of `240`.

## 34: What does duration do on Spotlight New?

`duration` sets the length of the sweep animation, in seconds, and the default is `7`. `xOffset` sets how far the light moves horizontally, in pixels, with a default of `100`. Both change motion only, so they do not affect the layout.

## 35: What are the gradient props on Spotlight New?

The component takes `gradientFirst`, `gradientSecond` and `gradientThird` as CSS gradient strings. Each one sets the color of one light layer. You can match them to your brand by passing your own `radial-gradient` values.

## 36: What is the Aceternity UI registry URL pattern?

The registry is served at `https://ui.aceternity.com/registry/{name}.json`, and the `{name}` placeholder is the component name. You register it in `components.json` under the `@aceternity` key. After that, the CLI can resolve the namespace in every `add` command.

## 37: What is the difference between free components and Pro blocks?

Free components can be copied and used with no payment, and the site describes more than 100 of them. Pro content includes blocks, templates and pages that are sold as All-Access. The docs say paid content needs an authenticated registry configuration from your dashboard.

## 38: How many components are in the free library?

The docs describe the free library as more than 100 components. The site's component API lists about 115 entries, and the number changes as components are added. Quote the docs' wording ("100+") in an interview rather than an exact count.

## 39: What is Animated Tooltip?

Animated Tooltip shows a small popup with a moving, animated style when the pointer hovers over an element. It is often used on avatar stacks to show a person's name. Like other hover effects, it needs a pointer, so provide the same information another way for touch and keyboard users.

## 40: What is Floating Dock?

Floating Dock is a macOS-style dock of icons that enlarge as the pointer moves over them. It is used for navigation or quick actions on a page. Its items are regular links or buttons, so they must keep accessible names.

## 41: What is Sparkles?

Sparkles is a background effect of small glowing particles. It is used to add texture behind a heading or hero. It is decorative, so mark it as presentational and keep the text it sits behind readable.

## 42: What is Aurora Background?

Aurora Background is a soft, slowly moving gradient behind content. It is used for hero sections where you want a gentle colored glow. The content goes inside its children, so the effect sits behind the text.

## 43: What is Background Beams?

Background Beams is a set of thin animated lines that cross the background of a section. It creates a sense of motion without drawing attention away from the content. It is a background layer, so give the content a higher stacking order.

## 44: What is Wavy Background?

Wavy Background is an animated, wave-like gradient that fills a section. It is often used behind a heading on a landing page. Because it moves continuously, pair it with a reduced-motion check.

## 45: What is Meteor Effect?

Meteor Effect is a set of diagonal streaks that fall across a section, like shooting stars. It is decorative and used for hero backgrounds. The docs list it as "Meteor Effect", and the install slug is `meteors`.

## 46: What is Floating Navbar?

Floating Navbar is a navigation bar that stays fixed at the top of the page and changes its look as the user scrolls. It is used on marketing sites. Its links should be normal anchors, so keyboard and screen reader users can reach them.

## 47: What is Animated Modal?

Animated Modal is a dialog that opens with an animated transition. It is used for forms or product details that appear on top of the page. A modal must still trap focus, close with the Escape key and return focus to the button that opened it.

## 48: What is Card Stack?

Card Stack shows a set of cards stacked on top of each other, and the user cycles through them. It is often used for a short list of features or testimonials. Each card needs a clear heading so that a screen reader can announce it.

## 49: What is Typewriter Effect?

Typewriter Effect types words one character at a time, then clears them and types the next. It is used to show a list of product benefits in a hero. Because the text changes continuously, consider how it reads for assistive technology.

## 50: What is Animated Tabs?

Animated Tabs is a tab set where a highlight slides between the active tabs. The install slug is `tabs`, and the docs list it under the name "Animated Tabs". It is a visual upgrade for a tab interface, so keep the semantics of tabs, such as the active state and the panel relationship.

# Moderate Questions (51-100)

## 51: How do you install motion and confirm the version?

Install the package with npm, then check what is installed. Aceternity components expect the `motion` package, so do not install `framer-motion` alongside it for new code. Run `npm ls motion` to see the version in the tree.

```bash
npm install motion
npm ls motion
```

## 52: Where does the CLI put a component file, and how do you change it?

The shadcn CLI writes files to the folders named in `components.json`, which usually include `components/ui`. The `aliases` section maps `@/components` and `@/lib` to your folders. If your project uses a different layout, change the aliases before you run `add`, so the imports in the copied file resolve.

## 53: How do you add the @aceternity registry to components.json?

Add a `registries` key with the `@aceternity` namespace and the registry URL pattern. Keep any registries and aliases you already have, because the file is shared with other shadcn components. The `{name}` placeholder is replaced with the component slug at install time.

```json
{
  "registries": {
    "@aceternity": "https://ui.aceternity.com/registry/{name}.json"
  }
}
```

## 54: How do you connect the Aceternity MCP server to Claude Code?

The docs add the same registry to `components.json`, then run the shadcn MCP setup for Claude Code. After you restart Claude Code, you check the connection with `/mcp`. The docs say the free components need no API key.

```bash
npx shadcn@latest mcp init --client claude
```

## 55: How do you add a full landing page with one command?

The docs list landing page slugs, such as `product-landing-page` and `saas-landing-page`. You install one with the same `add` command, using the `@aceternity` namespace. The result is a set of files for the page, which you then edit like any other source.

```bash
npx shadcn@latest add @aceternity/product-landing-page
```

## 56: How do you set the speed of Infinite Moving Cards with CSS?

The scroll keyframe reads two CSS variables, `--animation-duration` and `--animation-direction`, with defaults of `40s` and `forwards`. You can set the first one on a wrapper with an inline style, so one instance is faster than another. A lower duration means a faster scroll.

```tsx
<div style={{ "--animation-duration": "20s" } as React.CSSProperties}>
  {/* the scrolling strip goes here */}
</div>
```

## 57: How do you render Infinite Moving Cards with a testimonial array?

Pass an `items` array where each entry has `quote`, `name` and `title`. The component is installed with `@aceternity/infinite-moving-cards`. Check the export name in the file the CLI copied, because the docs page does not show the import line.

```tsx
import { InfiniteMovingCards } from "@/components/ui/infinite-moving-cards";

const testimonials = [
  { quote: "Shipped our page in a day.", name: "Ana", title: "Founder" },
  { quote: "Clear, fast and easy to edit.", name: "Ben", title: "Designer" },
];

export function Testimonials() {
  return (
    <InfiniteMovingCards
      items={testimonials}
      direction="right"
      speed="slow"
      pauseOnHover
    />
  );
}
```

## 58: How do you use Text Generate Effect in a hero heading?

Give the component a `words` string and a `className` that sets the typography. Keep the text short and make the heading level match the page outline, so the `h1` stays in the document structure. The reveal is decorative, so the same words should be present in the page for crawlers and assistive tools.

```tsx
<h1 className="text-4xl font-bold">
  <TextGenerateEffect
    words="Build interfaces that feel alive."
    className="text-4xl"
  />
</h1>
```

## 59: How do you change the Spotlight New colors to match a brand?

Pass your own gradient strings to `gradientFirst`, `gradientSecond` and `gradientThird`. Use `hsla` or `oklch` values from your palette, with a low alpha so the light stays soft. Keep the text colors checked for contrast after you change the light. The docs page does not show the export name, so use the name in the file the CLI copied.

```tsx
<SpotlightNew
  gradientFirst="radial-gradient(68% 68% at 55% 31%, oklch(0.7 0.2 260 / 0.25), transparent 80%)"
  gradientSecond="radial-gradient(50% 50% at 50% 50%, oklch(0.8 0.15 220 / 0.08), transparent 80%)"
  gradientThird="radial-gradient(50% 50% at 50% 50%, oklch(0.8 0.15 220 / 0.05), transparent 80%)"
/>
```

## 60: How do you use CardContainer and CardItem to build a product card?

Put the card image in a `CardItem` with a positive `translateZ`, and the title in another with a smaller one. The `CardBody` holds the surface, and the `CardContainer` sets the perspective. Each layer moves a different amount, so the text looks to float above the image.

```tsx
<CardContainer>
  <CardBody className="w-80 rounded-xl border p-6">
    <CardItem translateZ={60}>
      <img src="/shoe.jpg" alt="Running shoe" className="rounded-lg" />
    </CardItem>
    <CardItem translateZ={30} as="h3" className="mt-4 text-lg font-semibold">
      Trail runner
    </CardItem>
  </CardBody>
</CardContainer>
```

## 61: How do you make a 3D card responsive on small screens?

Set the widths with responsive Tailwind classes on `CardBody` and `containerClassName`, such as `w-full sm:w-80`. Mouse tilt needs a fine pointer, so on touch screens the card may not react. The content must still read correctly without the tilt.

## 62: How do you build a Bento Grid from data loaded on the server?

Fetch the data in a Server Component, map it to the `items` array, and pass it to the Bento Grid. The `header` and `icon` values are JSX, which is serializable, so a Server Component can render them. Do not pass functions in `items`, because a function cannot cross into a client component.

## 63: How do you set the shape and speed of Moving Border?

Pass `borderRadius` as a CSS length string, such as `"9999px"` for a pill. Set `duration` as a number of milliseconds, where the default is `2000`. Use `borderClassName` for the moving light and `containerClassName` for the outer wrapper.

## 64: How do you use Moving Border as a form submit button?

Because the default element is `"button"`, you can set `type="submit"` and it will submit the form. If you change `as` to a link, a link does not submit forms, so keep the default element for form actions. Always give the button visible text, because the border effect adds no label.

## 65: How do you define brand colors with @theme inline?

Declare the color tokens in `@theme inline` as CSS variables, such as `--color-brand-500`. Tailwind then generates utilities like `bg-brand-500`, and any component that uses them follows your palette. Keep the token names stable so you can change the values in one place.

```css
@import "tailwindcss";

@theme inline {
  --color-brand-500: oklch(0.62 0.19 260);
}
```

## 66: How do you enable dark mode with Tailwind v4 for Aceternity components?

Tailwind v4 uses CSS for variants, so you declare the dark variant with `@variant dark`. Any `dark:` class in a copied component then follows the `.dark` class on an ancestor. Set the class on `<html>` from your theme toggle.

```css
@import "tailwindcss";

@variant dark (&:where(.dark, .dark *));
```

## 67: How do you use a client effect inside a Server Component page?

Render the effect from a page with no directive, because the page stays on the server. The effect file has `"use client"` at the top, and the page imports it as a normal component. Props you pass must be serializable, such as strings, numbers and plain objects.

```tsx
// app/page.tsx (Server Component)
import { Testimonials } from "@/components/testimonials";

export default async function Page() {
  const items = await fetchTestimonials();
  return <Testimonials items={items} />;
}
```

## 68: How do you pass server data into a client effect?

Load the data in the Server Component and pass it as plain props. Do not pass a callback such as `onSelect` from the server, because a function prop cannot be serialized. If you need an action, put the handler inside the client component.

## 69: How do you lazy-load a heavy background effect in Next.js?

Wrap the effect in a client component and load it with `next/dynamic` and `ssr: false`. The effect then loads after the server HTML, so the first paint is smaller. Use a fallback with the same size, so the page does not shift when the effect appears.

```tsx
"use client";

import dynamic from "next/dynamic";

// A small wrapper file re-exports the copied effect as the default export.
const Aurora = dynamic(() => import("@/components/hero-background"), {
  ssr: false,
  loading: () => <div className="h-screen" />,
});
```

## 70: How do you guard effects that read window or matchMedia?

Do not read `window` or `matchMedia` during render, because the server has no window. Read them in `useEffect`, or use a state value that starts with a safe default. This avoids a hydration mismatch between the server HTML and the first client render.

## 71: How do you use Tailwind motion-safe and motion-reduce variants?

Tailwind provides `motion-safe:` and `motion-reduce:` variants that follow the `prefers-reduced-motion` setting. You can add `motion-reduce:animate-none` to a class that uses an Aceternity animation utility. This is a simple way to stop a CSS animation for users who asked for less motion.

```tsx
<div className="animate-scroll motion-reduce:animate-none" />
```

## 72: How do you respect reduced motion for all Motion components at once?

Wrap the part of your app with `MotionConfig` and set `reducedMotion="user"`. Motion then reads the system setting and turns off transform and layout animations for users who asked for less motion. Use it at the layout level so you do not repeat the setting in every effect.

```tsx
"use client";

import { MotionConfig } from "motion/react";

export function Providers({ children }: { children: React.ReactNode }) {
  return <MotionConfig reducedMotion="user">{children}</MotionConfig>;
}
```

## 73: How do you test a component that uses motion with Vitest?

Use jsdom and mock the browser APIs that motion or your effect uses, such as `window.matchMedia`. Render the component with React Testing Library, then assert on the text and the roles, not on animation frames. Mocking the motion internals is usually not needed.

```ts
// vitest.setup.ts
import { vi } from "vitest";

Object.defineProperty(window, "matchMedia", {
  writable: true,
  value: vi.fn().mockImplementation((query: string) => ({
    matches: false,
    media: query,
    addEventListener: vi.fn(),
    removeEventListener: vi.fn(),
  })),
});
```

## 74: Why does an Aceternity animation not run at all?

Check three things first: the file has `"use client"` where it needs it, `motion` is installed, and the CSS keyframe from the component is in your global stylesheet. A missing `@theme inline` block means the animation utility class is never generated. Open the browser's computed style to see whether the animation name is applied.

## 75: How do you confirm a Tailwind class from a copied component exists in the CSS?

Search the built CSS or inspect the element in DevTools and look for the class in the Styles panel. Tailwind v4 only generates classes it finds in source files, so the component file must be inside the project scan. Avoid building class names from parts, such as `bg-${color}-500`, because Tailwind cannot see the full class.

## 76: How do you add Aceternity components to a Vite React app?

The CLI works the same way in Vite, because it only needs `components.json` and the registry. You use the Tailwind v4 Vite plugin instead of PostCSS, then import the global stylesheet in `main.tsx`. Next.js-specific features, such as the App Router and Server Components, do not apply.

```bash
npm install tailwindcss @tailwindcss/vite
```

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

## 77: How do you add keyframes to a Tailwind v3 project?

Tailwind v3 uses the JavaScript config, so the keyframe and animation go under `theme.extend` in `tailwind.config.ts`. The docs present the v4 CSS block as the current setup, so use the v3 form only when you cannot upgrade. Add the `content` paths for your component folders, or the classes will not be generated.

```ts
// tailwind.config.ts
import type { Config } from "tailwindcss";

export default {
  content: ["./app/**/*.{ts,tsx}", "./components/**/*.{ts,tsx}"],
  theme: {
    extend: {
      keyframes: {
        scroll: { to: { transform: "translate(calc(-50% - 0.5rem))" } },
      },
      animation: {
        scroll:
          "scroll var(--animation-duration, 40s) var(--animation-direction, forwards) linear infinite",
      },
    },
  },
} satisfies Config;
```

## 78: How do you override a component's default class?

Pass a `className` prop, and the component's `cn` call merges it with the defaults. Because `tailwind-merge` removes conflicting utilities, a `p-8` you pass wins over a default `p-4`. You do not need to edit the copied source for a one-off change.

```tsx
<CardBody className="w-96 p-8">{/* content */}</CardBody>
```

## 79: What class conflicts does cn solve?

Tailwind utilities such as `p-4` and `p-8` both set padding, and the last one in a stylesheet wins, not the last one in the string. `twMerge` keeps only the later class when two utilities target the same property. The `cn` helper is what makes a caller's class reliably replace the default.

## 80: How do you upgrade a copied component to a newer version?

Re-run the same `add` command with the `--overwrite` flag, but first commit your project so you can review the diff. Then compare the new file with your edits and keep your changes. The docs do not publish a changelog per component, so you decide when to update.

```bash
git add -A && git commit -m "chore: snapshot before updating effects"
npx shadcn@latest add @aceternity/3d-card --overwrite
git diff
```

## 81: How do you keep track of which Aceternity components you copied?

The copied files and `components.json` show what is installed, and git history shows when each was added. A short note in the project README or a commit message that names the slug helps the next developer. This matters because the code belongs to your repo, so nothing in `package.json` lists it.

## 82: How do you build a Floating Navbar that changes on scroll?

Mark the navbar file as a client component, and read the scroll position in a small hook. Motion's `useScroll` from `motion/react` is another option when you already animate with Motion values. Use the value to switch the background or shrink the height after a threshold. Keep the links as real anchors, so they work without JavaScript.

```tsx
"use client";

import { useState, useEffect } from "react";

export function useScrolled(threshold = 16) {
  const [scrolled, setScrolled] = useState(false);
  useEffect(() => {
    const onScroll = () => setScrolled(window.scrollY > threshold);
    onScroll();
    window.addEventListener("scroll", onScroll, { passive: true });
    return () => window.removeEventListener("scroll", onScroll);
  }, [threshold]);
  return scrolled;
}
```

## 83: How do you close an Animated Modal with the Escape key?

Listen for `keydown` on the document while the modal is open, and close it when the key is `Escape`. Remove the listener when the modal closes, so it does not stay attached. Return focus to the button that opened the modal, because screen reader users lose their place otherwise.

## 84: How do you choose between Floating Dock and a normal navbar?

A Floating Dock suits a small set of actions, such as a few icons for a tool or a demo app. A navbar suits site navigation with labels, search and a mobile menu. Use labeled links in the navbar, and give each dock icon an accessible name with `aria-label`.

## 85: How do you show a Multi Step Loader during an async task?

Keep a step index in state, advance it as each part of the task finishes, and pass the current step to the loader. The loader is for progress feedback, so the real work still has to run in your code. Show a final state when the task completes or fails, so the loader does not run forever.

## 86: How do you add a pause control to an infinite scroll?

`pauseOnHover` only helps mouse users, so add a visible button that toggles a state, and pass the result to the component's animation control. Keyboard and touch users need that button. This helps meet WCAG 2.2.2, which requires a way to pause moving content that lasts more than five seconds.

## 87: How do you cycle Typewriter Effect through a list of phrases?

Store the phrases in an array, keep an index in state, and advance the index on a timer. Each phrase is passed to the component as its text. Use `useEffect` with cleanup so the timer stops when the component unmounts.

## 88: How do you use Card Spotlight in a grid?

Put each card in a grid with Tailwind's `grid` classes, and give each card the same padding and height. The spotlight follows the pointer on that card, so the effect is per card, not per grid. Make sure text on the highlight keeps enough contrast.

## 89: How do you add the Sidebar to a Next.js dashboard layout?

Keep the page shell in a Server Component layout, and put the interactive sidebar in its own `"use client"` file. Pass the navigation items as serializable data, such as an array of `{ label, href }` objects. This keeps the layout's data fetching on the server.

## 90: How do you choose between an Aceternity effect and a plain CSS transition?

Use a CSS transition for a hover color or a simple fade, because it needs no JavaScript and no extra dependency. Use an Aceternity effect when the design needs a specific visual, such as a moving border or a spotlight. The cost is extra code and motion work, so use the effect only where it adds meaning.

## 91: How do you make an Animated Tooltip work with keyboard focus?

Show the tooltip on focus as well as on hover, so a keyboard user sees the same information. Put the trigger in a focusable element, such as a button or an anchor with a visible focus ring. Hover-only content fails WCAG 1.4.13 unless it can be dismissed, hovered and focused.

## 92: How do you build an accessible Compare slider?

Give each image a real `alt` text that describes what it shows, and label the slider with `aria-label`. The drag handle must also work with arrow keys, because a pointer-only control excludes keyboard users. If the slider only shows a comparison, add the same information as text on the page.

## 93: How do you use Tracing Beam along a long article?

Place the beam around the article body, and let it track the reader's scroll position. Keep the article text in normal semantic elements, so headings and paragraphs are still announced by screen readers. The beam is decorative, so mark it with `aria-hidden="true"` when it has no meaning.

## 94: How do you use Sticky Scroll Reveal for a feature explainer?

Give it an array of steps, where each step has a title and a description. The text stays in the page so a search engine and a screen reader can read every step. Check the layout on mobile, because a sticky two-column design often needs a single column below a breakpoint.

## 95: How do you handle Hero Parallax on small screens?

Parallax moves many layers at different speeds, and that costs more on phones. Reduce the number of rows or images on small screens, or switch to a static grid with the `md:` breakpoint. Also respect reduced motion, since parallax is a common trigger for motion sickness.

## 96: How do you stop a background effect from blocking clicks?

Background layers sit above or near content and can catch pointer events. Add `pointer-events-none` to the decorative layer, and keep the content above it with `relative z-10`. Test by clicking every button in the hero after you add the effect.

```tsx
<section className="relative overflow-hidden">
  <div className="pointer-events-none absolute inset-0">
    {/* background effect */}
  </div>
  <div className="relative z-10">
    <button type="button">Start</button>
  </div>
</section>
```

## 97: Is the Code Block component safe for user-supplied code?

The component renders code text for display. Do not pass HTML strings to it, and do not use `dangerouslySetInnerHTML` with content from users. Treat code as text, so a script tag in a snippet is shown as text, not run.

## 98: How do you put a shadcn Button and a moving border together?

Use the moving border as the outer wrapper and keep the shadcn Button as the inner control, or use the border's own button element with your variant classes. Keep one interactive element, so you do not nest a button inside another button. Pass `type="button"` or `type="submit"` as the form needs.

## 99: How do you keep the h1 semantic when you use a text effect?

Put the `h1` element around the effect, not inside a component that renders a different tag. Choose the tag yourself, because the effect's default output may be a `div`. One `h1` per page is the rule, so the hero keeps the page outline clear.

## 100: How do you combine several hero effects without slowing the page?

Limit each hero to one large animated layer, and avoid stacking a canvas, a blurred spotlight and a parallax layer at the same time. Use `next/dynamic` to load heavy effects after the first paint, and cap the number of animated elements. Measure with the browser's Performance panel before and after you add each effect.

# Advanced Questions (101-150)

## 101: Why do some Aceternity effects run smoothly while others stutter?

Browsers can animate `transform` and `opacity` on the compositor without relayout or repaint. Effects that animate `width`, `height`, `top`, `left` or `box-shadow` every frame force layout or paint work on the main thread. A good review of an effect asks which properties it animates before it asks how it looks.

## 102: What makes a large blurred spotlight expensive?

Blur and gradients are painted work, and a large blur radius over a big area costs GPU time on each frame. Animating the blur itself is worse than moving a blurred layer with `transform`. Reduce the blur radius, shrink the element, or render the glow once as a static image when the motion is small.

## 103: How does motion schedule its frames?

Motion updates values inside the browser's animation frame loop, so each change lands in the same frame as the paint. Animations on `transform` and `opacity` can run on the compositor when the browser supports it, which keeps them off the main thread. Long JavaScript work in a render or effect still delays those frames, so keep the per-frame callback small.

## 104: How do you use useReducedMotion in a custom effect wrapper?

`useReducedMotion` from `motion/react` returns `true` when the user has asked for less motion. You use it to pick a static value or a shorter duration. Do this in the wrapper, not in every effect, so one rule covers the whole component tree.

```tsx
"use client";

import { motion, useReducedMotion } from "motion/react";

export function RevealOnLoad({ children }: { children: React.ReactNode }) {
  const reduce = useReducedMotion();
  return (
    <motion.div
      initial={reduce ? false : { opacity: 0, y: 16 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: reduce ? 0 : 0.5 }}
    >
      {children}
    </motion.div>
  );
}
```

## 105: How does MotionConfig differ from the CSS prefers-reduced-motion query?

`prefers-reduced-motion` is a media query, and CSS uses it to turn off CSS animations and transitions. `MotionConfig` with `reducedMotion="user"` applies the same user setting to Motion's JavaScript animations. Aceternity effects use both kinds, so a complete fix covers CSS keyframes and Motion values.

## 106: Why does an infinite CSS animation cost more on low-end devices?

An animation that never ends keeps the compositor and sometimes the main thread busy, even when nothing on screen changes. Scrolling strips that run offscreen still use battery and frame time. Pause the animation when the element leaves the viewport, using `IntersectionObserver`, and keep `pauseOnHover` for mouse users.

## 107: How do you measure the cost of an effect?

Open Chrome DevTools, record in the Performance panel, and look for long tasks and layout or paint events during the animation. The Rendering panel's paint flashing and layer borders show which layers repaint. Measure on a throttled CPU profile, because a fast laptop hides most of the cost.

## 108: How do you keep the bundle small when you use many effects?

Copy only the components you use, since shadcn installs the files you ask for. Load heavy effects with `next/dynamic` in a client wrapper, so they are split into their own chunk. Check the output of the build to see which chunks grow after each new effect.

## 109: How do you avoid hydration mismatches in random background effects?

Calling `Math.random()` or `Date.now()` during render gives the server and the client different values, which causes a hydration error. Generate the random values inside `useEffect`, or pass a fixed seed from the server. A simpler fix is to render the effect only on the client after mount.

```tsx
"use client";

import { useEffect, useState } from "react";

export function useMounted() {
  const [mounted, setMounted] = useState(false);
  useEffect(() => setMounted(true), []);
  return mounted;
}
```

## 110: How do you size and clean up a canvas-based effect?

Set the canvas size from `clientWidth` multiplied by `devicePixelRatio`, and set the CSS size separately so the image stays sharp on high-density screens. Use `ResizeObserver` to redraw on resize, and call `cancelAnimationFrame` plus remove listeners on unmount. Without cleanup, each mount adds another loop that keeps running.

## 111: How do you build a mouse-tilt effect with motion values?

Use `useMotionValue` for the pointer position, `useSpring` to smooth it, and `useTransform` to map it to a rotation. The values update without React re-rendering, which keeps the effect cheap. This is the same pattern a 3D card uses, shown here with the motion API.

```tsx
"use client";

import { motion, useMotionValue, useSpring, useTransform } from "motion/react";

export function Tilt({ children }: { children: React.ReactNode }) {
  const x = useMotionValue(0.5);
  const y = useMotionValue(0.5);
  const rotateX = useSpring(useTransform(y, [0, 1], [8, -8]), {
    stiffness: 200,
    damping: 20,
  });
  const rotateY = useSpring(useTransform(x, [0, 1], [-8, 8]), {
    stiffness: 200,
    damping: 20,
  });

  return (
    <motion.div
      style={{ rotateX, rotateY, transformPerspective: 800 }}
      onPointerMove={(e) => {
        const r = e.currentTarget.getBoundingClientRect();
        x.set((e.clientX - r.left) / r.width);
        y.set((e.clientY - r.top) / r.height);
      }}
      onPointerLeave={() => {
        x.set(0.5);
        y.set(0.5);
      }}
    >
      {children}
    </motion.div>
  );
}
```

## 112: How does translateZ create depth, and what breaks it?

Each `CardItem` moves along the Z axis inside a 3D context, and the browser projects it with the perspective from the container. The 3D look needs `transform-style: preserve-3d` on the parents that hold the layers. An ancestor with `overflow: hidden` or a `filter` flattens the children, so the depth disappears.

## 113: Why does a 3D card break inside a z-indexed parent?

A `z-index` with `position` creates a stacking context, and a stacking context can flatten 3D children onto one plane. The fix is to move the z-index to a wrapper outside the card, or to avoid `filter` and `opacity` on the ancestors. Check the computed `transform-style` of each parent when the depth goes missing.

## 114: How do "use client" boundaries spread in a Next.js app?

A `"use client"` file and every module it imports become part of the client bundle. If a layout imports an effect file, the whole layout tree below it can become client code. Keep the directive as low in the tree as you can, and pass server-rendered children into the client wrapper.

## 115: Why can't a Server Component pass a function to a client effect?

Props that cross from a Server Component to a Client Component must be serializable, and a plain function is not. React raises an error at render time when a function reaches a client component this way. Pass data instead, or move the handler into the client component. Server Actions are the exception, because they are designed to be called from the client.

## 116: Can a Server Component pass JSX such as icons into Bento Grid items?

Yes, React can serialize JSX elements from a Server Component to a Client Component, as long as the element's own props are serializable. An icon element with a class name and an SVG path is fine. An element with an event handler function is not, because the handler cannot cross the boundary.

## 117: How do you guard browser-only APIs such as IntersectionObserver?

Create the observer inside `useEffect`, never at module scope or in the render body. Check that the API exists before you call it, because older browsers and test environments may not provide it. Clean up the observer in the effect's return function.

```tsx
"use client";

import { useEffect, useRef, useState } from "react";

export function useInView<T extends Element>() {
  const ref = useRef<T | null>(null);
  const [inView, setInView] = useState(false);
  useEffect(() => {
    if (!ref.current || typeof IntersectionObserver === "undefined") return;
    const obs = new IntersectionObserver(([entry]) =>
      setInView(entry.isIntersecting),
    );
    obs.observe(ref.current);
    return () => obs.disconnect();
  }, []);
  return { ref, inView };
}
```

## 118: How do you prevent layout shift when a text effect changes words?

Reserve the space for the longest word or the full line with a `min-height` and, if the width changes, a `min-width` in `ch` units. Set the font with `next/font` so the metrics are known before the text paints. Without the reserved space, the content below the heading moves each time the text changes.

## 119: How do Text Generate and Typewriter effects affect screen readers?

Effects that split text into many spans can make a screen reader read each fragment, or read nothing at all. Keep the full sentence in the DOM as text, and use `aria-label` on the wrapper if the visual split needs one. Do not put a changing effect in an `aria-live` region, because it announces every frame of the change.

## 120: How do you keep focus visible on a Moving Border button?

The moving light is decorative, so the focus ring must come from your own classes. Use `focus-visible:outline-2 focus-visible:outline-offset-2` or a ring utility on the button. Test in forced-colors mode too, because the light and gradients may disappear there.

## 121: How do you check text contrast over an animated background?

Measure contrast against the worst frame, not the average. WCAG 1.4.3 asks for a 4.5:1 ratio for normal text and 3:1 for large text. A spotlight that passes over the heading can drop the contrast for a moment, so keep the text color far from the light's color.

## 122: What does WCAG 2.2.2 require for moving content?

Success criterion 2.2.2 (Pause, Stop, Hide) asks that any moving, blinking or scrolling content that starts automatically and lasts more than five seconds can be paused, stopped or hidden. An infinite scrolling strip or a looping background needs a visible control. Hovering to pause does not meet the criterion alone.

## 123: What does WCAG 2.3.1 mean for sparkles and meteors?

Success criterion 2.3.1 (Three Flashes or Below Threshold) forbids content that flashes more than three times per second, unless the flash is small enough. Bright, high-contrast particles that blink can cross that line. Keep the particles slow and low in contrast, and avoid strobing.

## 124: How do hover-only effects affect WCAG 1.4.13?

Success criterion 1.4.13 (Content on Hover or Focus) requires that additional content that appears on hover or focus can be dismissed, hovered over, and stays until the user moves on. An Animated Tooltip that disappears when the pointer moves within the trigger fails this rule. Make the content persistent and dismissible, and show it on focus too.

## 125: How do gradient backgrounds behave in forced-colors mode?

Forced-colors mode replaces many background colors and images with system colors, and it can remove the gradient entirely. Text that relied on the gradient may lose its contrast. Make sure the content has a solid fallback color, and test with the forced-colors emulation in DevTools.

## 126: What can you do with the free Aceternity components?

The docs say free components can be used in personal and commercial projects, including client websites. You copy them into your codebase and then edit them. You cannot redistribute the component source files on their own, so do not republish them as a library or a template.

## 127: Can you build a client site with Aceternity components?

Yes, the free terms explicitly mention client websites. The rule that matters is the redistribution limit: the site can use the components, but the component source should not be sold or shared as a product. For paid components, read the licence terms before you hand the project over, because the docs point there for handoff rules.

## 128: Can you sell a template that includes Aceternity source code?

No, not as a product in its own right. The docs prohibit redistributing the component source files, and a template that ships the same code would redistribute it. Build your own template from your own components, or check the paid licence terms before you consider any resale.

## 129: What is the difference between a component, a block, a template and a page?

A component is one effect, such as a spotlight or a 3D card, and it is installed with one `add` command. A block is a larger section, such as a pricing table or hero, and blocks are grouped into categories in the Pro catalog. A template or page is a full layout, and the docs list them as separate entries.

## 130: How do you give the CLI access to paid registry items?

The docs say premium blocks, pages and interactions need an authenticated registry configuration from your All-Access dashboard. Store the token in an environment variable, or in your CI secret store, and follow the dashboard's instructions for referencing it. Keep the value out of `components.json` and out of the repository, and make sure your local env file is in `.gitignore`. The docs do not publish the exact config syntax in the pages reviewed, so copy it from the dashboard rather than from memory.

## 131: How do you review a copied component before you commit it?

Read the file as you would read any third-party code, because it now lives in your repository. Look for `dangerouslySetInnerHTML`, network calls, `eval` and any injected scripts. Commit the copy as its own commit, so the review and any later change are easy to find.

## 132: How do you avoid XSS when you use Aceternity components with user content?

React escapes text children by default, so render user strings as text, not HTML. Do not pass user input to `dangerouslySetInnerHTML`, and do not build `className` from raw input without a whitelist. The same rule applies to the `items` arrays in Bento Grid and Infinite Moving Cards.

## 133: What changes when you move from framer-motion to motion?

The package and the import path change. Replace `framer-motion` with `motion` in `package.json`, then change the imports from `"framer-motion"` to `"motion/react"`. Most usage code needs only the import change, but check the component props against the current Motion docs after the switch.

```tsx
// before
import { motion } from "framer-motion";

// after
import { motion } from "motion/react";
```

## 134: What changes when you move from Tailwind v3 to v4?

In v4 the `@tailwind base`, `components` and `utilities` directives become one `@import "tailwindcss";`. Content detection is automatic, so you can remove most of the `content` globs. Theme values move from `tailwind.config` into `@theme`, and the PostCSS plugin is `@tailwindcss/postcss`.

## 135: How do you update copied components when the upstream changes?

Treat each copy as a fork. Compare the new upstream file with your copy using `git diff`, then merge the changes you want and keep your edits. Re-running `add --overwrite` without a commit loses your local changes, so always commit first.

## 136: Does React 19 change how you write Aceternity components?

React 19 passes `ref` as a normal prop to function components, so `forwardRef` is no longer required. Copied components written for React 18 may still use `forwardRef`, and that still works. Use the React version your framework expects, and update old wrappers only when you touch them.

## 137: When do you choose Aceternity UI over shadcn/ui primitives?

Choose Aceternity for marketing pages where the visual effect is part of the message, such as a hero or a feature showcase. Choose shadcn/ui primitives, such as Dialog, Select and Table, for application screens where clarity and speed matter more than motion. Many projects use both, with the effects limited to landing pages.

## 138: How do you diagnose a landing page that scores badly in Lighthouse?

Start with the Performance audit and look at the total blocking time, the largest contentful paint and the layout shift. Heavy effects often show up as long tasks during the first load. Lazy-load the effects below the fold, reduce the number of animated layers, and check the result against the same test on a throttled device.

## 139: How do you theme many effects from one place?

Put the brand colors in CSS variables under `@theme inline`, and reference the tokens in component classes and gradient strings. When a brand color changes, the components follow without edits to each file. Keep the gradients referencing the same tokens, so the light and the text stay consistent in light and dark modes.

## 140: How do you remove unused Aceternity components safely?

Search the project for imports of each file, then delete the files that no page uses. Run the build and the test suite, because a dynamic import can hide a use from a simple search. Commit the removal as its own change, so it can be reverted if a page breaks.

```bash
grep -rl "components/ui/3d-card" src app components 2>/dev/null
```

## 141: How do you review a component an AI agent installed through MCP?

Read the diff the agent produced, not just the summary. Check the imports, the `"use client"` directive, any new dependencies in `package.json`, and any change to `components.json`. Run the build and the page in a browser before you merge.

## 142: Why does a background component cause a hydration error?

A background that reads a random value or the current time during render produces different markup on the server and the client. React then reports a hydration mismatch. Move the random or time-based value into an effect, or render the component only after mount.

## 143: Why does a hero overlay block the hero's button?

An absolutely positioned effect layer sits above the button in the stacking order, and it catches the pointer events. The fix is `pointer-events-none` on the layer and a `relative z-10` wrapper around the content. Check that clicks reach the button in the browser, because a visual test does not show it.

## 144: Why does a blurred effect stutter on Safari?

Safari has a higher cost for `backdrop-filter` and large blur radii, especially on older iPhones and iPads. A backdrop blur forces the browser to read and blend what is behind it every frame. Reduce the blur, remove the backdrop filter on mobile, or use a static gradient on Safari.

## 145: Why does the layout jump when a font loads?

The text first renders in a fallback font, then the web font arrives and changes the line breaks. Load the font with `next/font`, which sets the fallback metrics for you. Reserve the heading's height so the content below does not move.

## 146: Why are some Aceternity classes missing in production?

Tailwind v4 generates only the classes it finds in source files, so a class built from a string at runtime is missing. Also check that the component folder is inside the scanned source, and that a `.gitignore` rule did not exclude it. Use full class names in the source, such as `animate-scroll`, not a string built from parts.

## 147: Why does Infinite Moving Cards scroll at the wrong speed?

The keyframe reads `--animation-duration` from the element, so a variable set on the wrong element has no effect. Check the value in DevTools' computed styles on the element that scrolls. A missing `@theme inline` block also removes the animation, so the strip stays still.

## 148: Why do you get "Element type is invalid" after copying a component?

That error usually means the import uses the wrong form, such as a default import for a named export. It can also happen when the file path in the import does not match the file the CLI wrote. Open the copied file, check its export, and match the import to it.

## 149: Why does an effect work in development but not in the production build?

The common causes are a missing class that the production CSS scan did not include, a dynamic import that changed its path, or an environment value that exists only in development. Run `next build` and `next start` locally to reproduce it. Then compare the generated CSS for the missing class.

## 150: How do you move a template's design into your own brand?

Start by listing the files the template uses and what each one contributes. Replace the colors and typography with your tokens, and rewrite the copy and images. Check the licence before you hand the project over, keep only the components you use, and remove the rest so the codebase reflects your design.
