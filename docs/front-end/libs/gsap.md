# GSAP Interview Questions and Answers

_Last updated: December 9, 2026_

150 GSAP interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target GSAP 3.13, the first release where the core library and all bonus plugins, such as ScrollTrigger, SplitText and Flip, are free to use. React examples use `useGSAP` from `@gsap/react` 2.x, and code samples use JavaScript and JSX.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is GSAP?](#1-what-is-gsap)
- [2: How do you install GSAP with npm?](#2-how-do-you-install-gsap-with-npm)
- [3: How do you load GSAP from a CDN?](#3-how-do-you-load-gsap-from-a-cdn)
- [4: How do you import GSAP in an ES module?](#4-how-do-you-import-gsap-in-an-es-module)
- [5: What is the difference between gsap.to, gsap.from and gsap.fromTo?](#5-what-is-the-difference-between-gsapto-gsapfrom-and-gsapfromto)
- [6: What does gsap.set do?](#6-what-does-gsapset-do)
- [7: What is a tween?](#7-what-is-a-tween)
- [8: Which properties can GSAP animate?](#8-which-properties-can-gsap-animate)
- [9: What is the default duration of a GSAP tween?](#9-what-is-the-default-duration-of-a-gsap-tween)
- [10: How do you change the easing of a tween?](#10-how-do-you-change-the-easing-of-a-tween)
- [11: Which easing names are built into GSAP?](#11-which-easing-names-are-built-into-gsap)
- [12: What does the delay property do?](#12-what-does-the-delay-property-do)
- [13: What does the stagger property do?](#13-what-does-the-stagger-property-do)
- [14: How do you control where a stagger starts?](#14-how-do-you-control-where-a-stagger-starts)
- [15: How do you repeat a tween forever?](#15-how-do-you-repeat-a-tween-forever)
- [16: What does yoyo do?](#16-what-does-yoyo-do)
- [17: What is the difference between animating x and animating left?](#17-what-is-the-difference-between-animating-x-and-animating-left)
- [18: What is autoAlpha and why would you use it instead of opacity?](#18-what-is-autoalpha-and-why-would-you-use-it-instead-of-opacity)
- [19: What does the force3D property do?](#19-what-does-the-force3d-property-do)
- [20: What is a timeline in GSAP?](#20-what-is-a-timeline-in-gsap)
- [21: How does the position parameter work in a timeline?](#21-how-does-the-position-parameter-work-in-a-timeline)
- [22: What does the "<" position value mean?](#22-what-does-the--position-value-mean)
- [23: How do you add labels to a timeline?](#23-how-do-you-add-labels-to-a-timeline)
- [24: How do you control playback of a tween or timeline?](#24-how-do-you-control-playback-of-a-tween-or-timeline)
- [25: Which callbacks can you use on a tween?](#25-which-callbacks-can-you-use-on-a-tween)
- [26: How do you pass arguments to a callback?](#26-how-do-you-pass-arguments-to-a-callback)
- [27: What are timeline defaults?](#27-what-are-timeline-defaults)
- [28: How do you stop and remove a tween?](#28-how-do-you-stop-and-remove-a-tween)
- [29: What does gsap.killTweensOf do?](#29-what-does-gsapkilltweensof-do)
- [30: What does gsap.utils.toArray do?](#30-what-does-gsaputilstoarray-do)
- [31: Can you pass a CSS selector string as the target?](#31-can-you-pass-a-css-selector-string-as-the-target)
- [32: How do you run one animation after another without a timeline?](#32-how-do-you-run-one-animation-after-another-without-a-timeline)
- [33: What does gsap.from do to the starting values?](#33-what-does-gsapfrom-do-to-the-starting-values)
- [34: What is the purpose of gsap.delayedCall?](#34-what-is-the-purpose-of-gsapdelayedcall)
- [35: What is timeScale and how is it used?](#35-what-is-timescale-and-how-is-it-used)
- [36: How do you make an element start paused?](#36-how-do-you-make-an-element-start-paused)
- [37: What does gsap.getProperty do?](#37-what-does-gsapgetproperty-do)
- [38: How do you check whether an element is animating?](#38-how-do-you-check-whether-an-element-is-animating)
- [39: What is the GSAP ticker?](#39-what-is-the-gsap-ticker)
- [40: What does gsap.config do?](#40-what-does-gsapconfig-do)
- [41: What is the difference between power2.in, power2.out and power2.inOut?](#41-what-is-the-difference-between-power2in-power2out-and-power2inout)
- [42: What does the paused state of a tween affect?](#42-what-does-the-paused-state-of-a-tween-affect)
- [43: Can GSAP animate CSS custom properties?](#43-can-gsap-animate-css-custom-properties)
- [44: How do you animate an SVG attribute?](#44-how-do-you-animate-an-svg-attribute)
- [45: What is the difference between a timeline and gsap.to with a delay for multiple tweens?](#45-what-is-the-difference-between-a-timeline-and-gsapto-with-a-delay-for-multiple-tweens)
- [46: How do you reverse a finished animation back to the start?](#46-how-do-you-reverse-a-finished-animation-back-to-the-start)
- [47: What is the difference between progress and time?](#47-what-is-the-difference-between-progress-and-time)
- [48: What is the difference between tween.kill and gsap.killTweensOf?](#48-what-is-the-difference-between-tweenkill-and-gsapkilltweensof)
- [49: Why should you prefer transform properties for animation?](#49-why-should-you-prefer-transform-properties-for-animation)
- [50: What does the immediateRender option do?](#50-what-does-the-immediaterender-option-do)

### Moderate Questions (51-100)

- [51: What is ScrollTrigger and how do you register it?](#51-what-is-scrolltrigger-and-how-do-you-register-it)
- [52: How do you create a basic ScrollTrigger animation?](#52-how-do-you-create-a-basic-scrolltrigger-animation)
- [53: What do start and end values such as "top 80%" mean?](#53-what-do-start-and-end-values-such-as-top-80-mean)
- [54: What does scrub do?](#54-what-does-scrub-do)
- [55: What does toggleActions do?](#55-what-does-toggleactions-do)
- [56: How do you see where ScrollTrigger starts and ends while you develop?](#56-how-do-you-see-where-scrolltrigger-starts-and-ends-while-you-develop)
- [57: How do you pin an element with ScrollTrigger?](#57-how-do-you-pin-an-element-with-scrolltrigger)
- [58: How do you control a timeline with ScrollTrigger?](#58-how-do-you-control-a-timeline-with-scrolltrigger)
- [59: When do you need ScrollTrigger.refresh?](#59-when-do-you-need-scrolltriggerrefresh)
- [60: How do you run your own code when a ScrollTrigger changes state?](#60-how-do-you-run-your-own-code-when-a-scrolltrigger-changes-state)
- [61: What is ScrollTrigger.batch used for?](#61-what-is-scrolltriggerbatch-used-for)
- [62: What is snap in ScrollTrigger?](#62-what-is-snap-in-scrolltrigger)
- [63: How do you remove a ScrollTrigger?](#63-how-do-you-remove-a-scrolltrigger)
- [64: What does gsap.matchMedia do?](#64-what-does-gsapmatchmedia-do)
- [65: How do you respect the user's reduced motion setting?](#65-how-do-you-respect-the-users-reduced-motion-setting)
- [66: What does gsap.context do?](#66-what-does-gsapcontext-do)
- [67: How do you use GSAP in a React component?](#67-how-do-you-use-gsap-in-a-react-component)
- [68: Why do you register useGSAP as a plugin?](#68-why-do-you-register-usegsap-as-a-plugin)
- [69: What does the scope option do in useGSAP?](#69-what-does-the-scope-option-do-in-usegsap)
- [70: What do dependencies and revertOnUpdate do in useGSAP?](#70-what-do-dependencies-and-revertonupdate-do-in-usegsap)
- [71: What does contextSafe do in useGSAP?](#71-what-does-contextsafe-do-in-usegsap)
- [72: How do you animate a click in React without leaking animations?](#72-how-do-you-animate-a-click-in-react-without-leaking-animations)
- [73: Why keep a GSAP timeline in a ref in React?](#73-why-keep-a-gsap-timeline-in-a-ref-in-react)
- [74: How does useGSAP behave under React StrictMode?](#74-how-does-usegsap-behave-under-react-strictmode)
- [75: How do you use GSAP with Next.js?](#75-how-do-you-use-gsap-with-nextjs)
- [76: What is SplitText and how do you use SplitText.create?](#76-what-is-splittext-and-how-do-you-use-splittextcreate)
- [77: How do you undo a SplitText split?](#77-how-do-you-undo-a-splittext-split)
- [78: How do you make a line-by-line text reveal with SplitText?](#78-how-do-you-make-a-line-by-line-text-reveal-with-splittext)
- [79: What does gsap.quickTo do?](#79-what-does-gsapquickto-do)
- [80: How does quickTo differ from calling gsap.to on each event?](#80-how-does-quickto-differ-from-calling-gsapto-on-each-event)
- [81: What are keyframes in GSAP?](#81-what-are-keyframes-in-gsap)
- [82: How do ease settings work inside keyframes?](#82-how-do-ease-settings-work-inside-keyframes)
- [83: How do you create a custom ease with CustomEase?](#83-how-do-you-create-a-custom-ease-with-customease)
- [84: How do you use the grid option of stagger?](#84-how-do-you-use-the-grid-option-of-stagger)
- [85: What does gsap.utils.mapRange do?](#85-what-does-gsaputilsmaprange-do)
- [86: What does gsap.utils.clamp do?](#86-what-does-gsaputilsclamp-do)
- [87: How do you scroll to an element with ScrollToPlugin?](#87-how-do-you-scroll-to-an-element-with-scrolltoplugin)
- [88: What is the Flip plugin used for?](#88-what-is-the-flip-plugin-used-for)
- [89: How do you make an element draggable with Draggable?](#89-how-do-you-make-an-element-draggable-with-draggable)
- [90: How do you move an element along an SVG path?](#90-how-do-you-move-an-element-along-an-svg-path)
- [91: How does DrawSVG work?](#91-how-does-drawsvg-work)
- [92: What is the Observer plugin?](#92-what-is-the-observer-plugin)
- [93: How do you create a text reveal that uses SplitText and a timeline?](#93-how-do-you-create-a-text-reveal-that-uses-splittext-and-a-timeline)
- [94: What does the overwrite property do?](#94-what-does-the-overwrite-property-do)
- [95: What does tl.call do?](#95-what-does-tlcall-do)
- [96: How do you nest one timeline inside another?](#96-how-do-you-nest-one-timeline-inside-another)
- [97: What does tl.add do with a tween that is already created?](#97-what-does-tladd-do-with-a-tween-that-is-already-created)
- [98: How do you animate a number that counts up on the page?](#98-how-do-you-animate-a-number-that-counts-up-on-the-page)
- [99: How do you animate a sprite sheet frame by frame?](#99-how-do-you-animate-a-sprite-sheet-frame-by-frame)
- [100: How do you debug a timeline that does not behave as expected?](#100-how-do-you-debug-a-timeline-that-does-not-behave-as-expected)

### Advanced Questions (101-150)

- [101: How does the GSAP ticker drive animations?](#101-how-does-the-gsap-ticker-drive-animations)
- [102: What is lag smoothing and why does GSAP use it?](#102-what-is-lag-smoothing-and-why-does-gsap-use-it)
- [103: Why are GSAP animations time-based and not frame-based?](#103-why-are-gsap-animations-time-based-and-not-frame-based)
- [104: What is the global timeline?](#104-what-is-the-global-timeline)
- [105: How does GSAP decide the render order of overlapping tweens?](#105-how-does-gsap-decide-the-render-order-of-overlapping-tweens)
- [106: How do modifiers work?](#106-how-do-modifiers-work)
- [107: What does gsap.utils.unitize do?](#107-what-does-gsaputilsunitize-do)
- [108: How do function-based values work?](#108-how-do-function-based-values-work)
- [109: What does repeatRefresh do?](#109-what-does-repeatrefresh-do)
- [110: What does clearProps do and when do you need it?](#110-what-does-clearprops-do-and-when-do-you-need-it)
- [111: What happens when GSAP and a CSS transition target the same property?](#111-what-happens-when-gsap-and-a-css-transition-target-the-same-property)
- [112: How do you write a custom GSAP plugin?](#112-how-do-you-write-a-custom-gsap-plugin)
- [113: What does gsap.registerEffect do?](#113-what-does-gsapregistereffect-do)
- [114: What does gsap.parseEase do?](#114-what-does-gsapparseease-do)
- [115: How do you keep many simultaneous animations cheap?](#115-how-do-you-keep-many-simultaneous-animations-cheap)
- [116: How does ScrollTrigger measure positions, and what does that cost?](#116-how-does-scrolltrigger-measure-positions-and-what-does-that-cost)
- [117: What does ScrollTrigger.normalizeScroll do?](#117-what-does-scrolltriggernormalizescroll-do)
- [118: How do you use ScrollTrigger with a custom scroll container?](#118-how-do-you-use-scrolltrigger-with-a-custom-scroll-container)
- [119: What does ScrollSmoother need, and how does it work?](#119-what-does-scrollsmoother-need-and-how-does-it-work)
- [120: Why does pinning break when an ancestor has a transform?](#120-why-does-pinning-break-when-an-ancestor-has-a-transform)
- [121: What does pinReparent do?](#121-what-does-pinreparent-do)
- [122: How do you build a horizontal scroll section?](#122-how-do-you-build-a-horizontal-scroll-section)
- [123: What is pinSpacing and when do you turn it off?](#123-what-is-pinspacing-and-when-do-you-turn-it-off)
- [124: What causes memory leaks with GSAP?](#124-what-causes-memory-leaks-with-gsap)
- [125: How do you clean up GSAP in a single page app that changes routes?](#125-how-do-you-clean-up-gsap-in-a-single-page-app-that-changes-routes)
- [126: How do you avoid GSAP errors during server-side rendering?](#126-how-do-you-avoid-gsap-errors-during-server-side-rendering)
- [127: Why can animations in React cause hydration problems?](#127-why-can-animations-in-react-cause-hydration-problems)
- [128: How do you use Flip with React state updates?](#128-how-do-you-use-flip-with-react-state-updates)
- [129: How do you run a SplitText split after fonts finish loading?](#129-how-do-you-run-a-splittext-split-after-fonts-finish-loading)
- [130: How do you wait for a GSAP animation to finish with async and await?](#130-how-do-you-wait-for-a-gsap-animation-to-finish-with-async-and-await)
- [131: How do you structure a page transition across routes?](#131-how-do-you-structure-a-page-transition-across-routes)
- [132: How do you prevent a user's scroll from starting an animation during a page transition?](#132-how-do-you-prevent-a-users-scroll-from-starting-an-animation-during-a-page-transition)
- [133: How do you animate a value from a CSS custom property on the root element?](#133-how-do-you-animate-a-value-from-a-css-custom-property-on-the-root-element)
- [134: When does will-change help, and when does it hurt?](#134-when-does-will-change-help-and-when-does-it-hurt)
- [135: How do you link a timeline to a video?](#135-how-do-you-link-a-timeline-to-a-video)
- [136: What is the difference between timeline.progress and timeline.time?](#136-what-is-the-difference-between-timelineprogress-and-timelinetime)
- [137: How do you test GSAP animations in unit tests?](#137-how-do-you-test-gsap-animations-in-unit-tests)
- [138: How do you make an animation respect a pause button for accessibility?](#138-how-do-you-make-an-animation-respect-a-pause-button-for-accessibility)
- [139: Is it safe to pass user-provided HTML to SplitText?](#139-is-it-safe-to-pass-user-provided-html-to-splittext)
- [140: When should you choose GSAP over CSS animations or the Web Animations API?](#140-when-should-you-choose-gsap-over-css-animations-or-the-web-animations-api)
- [141: How does gsap.matchMedia clean up ScrollTrigger instances?](#141-how-does-gsapmatchmedia-clean-up-scrolltrigger-instances)
- [142: How do you give ScrollTrigger instances an id and find them later?](#142-how-do-you-give-scrolltrigger-instances-an-id-and-find-them-later)
- [143: How do you design a responsive hero that pins on desktop and stacks on mobile?](#143-how-do-you-design-a-responsive-hero-that-pins-on-desktop-and-stacks-on-mobile)
- [144: How would you build a sortable list with Draggable and Flip?](#144-how-would-you-build-a-sortable-list-with-draggable-and-flip)
- [145: How would you build a scroll-driven section with a pinned panel and a snapped progress indicator?](#145-how-would-you-build-a-scroll-driven-section-with-a-pinned-panel-and-a-snapped-progress-indicator)
- [146: What does the Flip plugin's nested option do?](#146-what-does-the-flip-plugins-nested-option-do)
- [147: How do you choose between animating a container and animating each child?](#147-how-do-you-choose-between-animating-a-container-and-animating-each-child)
- [148: How do you prevent a stagger from running with stale targets after a list changes?](#148-how-do-you-prevent-a-stagger-from-running-with-stale-targets-after-a-list-changes)
- [149: Is gsap.fromTo cheaper than gsap.from on the first frame?](#149-is-gsapfromto-cheaper-than-gsapfrom-on-the-first-frame)
- [150: How would you review a GSAP codebase for problems before a release?](#150-how-would-you-review-a-gsap-codebase-for-problems-before-a-release)

---

# Easy Questions (1-50)

## 1: What is GSAP?

GSAP (GreenSock Animation Platform) is a JavaScript animation library. It animates CSS properties, SVG attributes, canvas values and plain JavaScript objects. It is known for smooth performance across browsers, precise timing control, and a timeline system for sequencing many animations. Since GSAP 3.13, the core library and all bonus plugins are free to use, including for commercial work.

## 2: How do you install GSAP with npm?

Run `npm install gsap` in your project. After that, import it in any module that needs it. Plugins such as ScrollTrigger come in the same package, so you do not install them separately.

```bash
npm install gsap
```

## 3: How do you load GSAP from a CDN?

Add a script tag before your own scripts. The browser then exposes a global `gsap` object. Most CDN setups also load the plugins you need as extra script tags.

```html
<script src="https://cdn.jsdelivr.net/npm/gsap@3.13/dist/gsap.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/gsap@3.13/dist/ScrollTrigger.min.js"></script>
<script>
  gsap.registerPlugin(ScrollTrigger);
</script>
```

## 4: How do you import GSAP in an ES module?

Use a named import for the core object. Plugins are imported from their own paths, and you register them once with `gsap.registerPlugin()` before using them.

```javascript
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);
```

## 5: What is the difference between gsap.to, gsap.from and gsap.fromTo?

`gsap.to()` animates from the current value to the values you give. `gsap.from()` animates from the values you give to the current value, which is useful for entrance animations. `gsap.fromTo()` takes both a start and an end object, so you control both sides.

```javascript
gsap.to(".box", { x: 200, duration: 1 });
gsap.from(".box", { opacity: 0, duration: 1 });
gsap.fromTo(".box", { x: 0 }, { x: 200, duration: 1 });
```

## 6: What does gsap.set do?

`gsap.set()` applies property values immediately with no animation. It is a zero-duration tween. Developers often use it to set up starting positions before an animation runs.

```javascript
gsap.set(".card", { y: 40, opacity: 0 });
```

## 7: What is a tween?

A tween is a single animation of one or more properties on one or more targets over a duration. Each call to `gsap.to()`, `gsap.from()`, `gsap.fromTo()` or `gsap.set()` returns a tween object. You can store that object and call methods such as `pause()`, `reverse()` or `kill()` on it later.

## 8: Which properties can GSAP animate?

GSAP animates numeric CSS values such as `opacity`, `width` and `fontSize`, and transform shortcuts such as `x`, `y`, `scale`, `rotation` and `skewX`. It also animates colors such as `backgroundColor`, CSS custom properties such as `"--size"`, and SVG attributes through the `attr` object. Plain JavaScript objects work too, through an `onUpdate` callback.

```javascript
gsap.to(".hero", {
  x: 120,
  scale: 1.2,
  backgroundColor: "#ff6600",
  "--accent-size": 24,
  attr: { cx: 100 },
});
```

## 9: What is the default duration of a GSAP tween?

The default duration is 0.5 seconds. GSAP time values are always in seconds, not milliseconds, so `duration: 1.5` means one and a half seconds.

## 10: How do you change the easing of a tween?

Pass the `ease` property with a string. The most common form is an ease family followed by a direction, such as `"power2.out"`.

```javascript
gsap.to(".box", { x: 300, duration: 1, ease: "power2.out" });
```

## 11: Which easing names are built into GSAP?

The core eases include `none` (linear), `power1` to `power4` (`power1` is the gentlest), `back`, `elastic`, `bounce`, `circ`, `expo`, `sine` and `steps`. Each one accepts the suffixes `.in`, `.out` and `.inOut`. Some accept parameters, such as `"back.out(1.7)"` or `"elastic.out(1, 0.3)"`.

## 12: What does the delay property do?

`delay` waits the given number of seconds before the tween starts. The element keeps its starting state during that wait, so pair it with `from` or `fromTo` when you want a hidden start.

```javascript
gsap.from(".badge", { scale: 0, delay: 0.5 });
```

## 13: What does the stagger property do?

`stagger` starts the same tween on several targets with a time offset between each one. Pass a number for a fixed gap in seconds, or an object for more control. The object form supports `each`, `from`, `grid`, `amount` and `ease`.

```javascript
gsap.from(".item", {
  y: 30,
  opacity: 0,
  duration: 0.6,
  stagger: 0.1,
});
```

## 14: How do you control where a stagger starts?

Use the `from` option inside a stagger object. The value can be `"start"`, `"center"`, `"edges"`, `"end"`, `"random"` or an index number.

```javascript
gsap.from(".tile", {
  scale: 0,
  stagger: { each: 0.05, from: "center" },
});
```

## 15: How do you repeat a tween forever?

Set `repeat` to `-1`. GSAP then runs the tween again each time it finishes, with no limit. Use a positive number to repeat a fixed number of times, so `repeat: 2` plays three times in total.

```javascript
gsap.to(".spinner", { rotation: 360, duration: 1, ease: "none", repeat: -1 });
```

## 16: What does yoyo do?

When `yoyo` is `true` together with `repeat`, each repeat plays in reverse. The tween goes from start to end, then end back to start, and so on. It makes a smooth back and forth motion without extra code.

```javascript
gsap.to(".pulse", { scale: 1.1, repeat: -1, yoyo: true, duration: 0.6 });
```

## 17: What is the difference between animating x and animating left?

`x` is a transform shortcut that writes to the CSS `transform` property. It does not change the layout, so the browser can animate it on the compositor without repainting nearby elements. `left` changes the element's position in the layout, which triggers layout work on every frame. For movement, `x` and `y` are the better choice.

## 18: What is autoAlpha and why would you use it instead of opacity?

`autoAlpha` animates `opacity` and also sets `visibility` to `hidden` when the value reaches 0. This means a fully faded element no longer takes clicks or appears to screen readers. Use `opacity` only when you want the element to stay in the accessibility tree.

```javascript
gsap.to(".modal", { autoAlpha: 0, duration: 0.3 });
```

## 19: What does the force3D property do?

`force3D` tells GSAP whether to use 3D transforms (`translate3d` and similar) for an animated element. The default is `"auto"`, which switches to 3D only while the tween is running. Setting it to `true` forces 3D mode all the time, which can help with smoothness but uses more GPU memory.

## 20: What is a timeline in GSAP?

A timeline is a container that holds many tweens and runs them in order, with overlaps where you want them. You create one with `gsap.timeline()`. The timeline acts like one big animation, so you can pause, reverse or seek the whole sequence at once.

```javascript
const tl = gsap.timeline();

tl.to(".logo", { opacity: 1, duration: 0.5 })
  .to(".title", { y: 0, duration: 0.6 })
  .to(".subtitle", { opacity: 1, duration: 0.4 });
```

## 21: How does the position parameter work in a timeline?

The second argument of `tl.to()`, `tl.from()` and `tl.add()` sets where the tween starts on the timeline. A number is an absolute time in seconds. A string can be relative, such as `"+=0.5"` (half a second after the end of the last tween) or `"-=0.2"`. A label name is also allowed.

```javascript
tl.to(".a", { x: 100, duration: 1 })
  .to(".b", { x: 100, duration: 1 }, "+=0.5")
  .to(".c", { x: 100, duration: 1 }, 2);
```

## 22: What does the "<" position value mean?

`"<"` means the new tween starts at the same time as the start of the previous tween. `"<0.2"` starts it 0.2 seconds after that start time. Use it to make two animations begin together without counting seconds.

```javascript
tl.to(".icon", { rotation: 360, duration: 1 }).to(
  ".label",
  { opacity: 1, duration: 1 },
  "<0.2",
);
```

## 23: How do you add labels to a timeline?

Call `addLabel()` with a name and a time, or place a label as a position string. Labels make a long timeline easier to read and let you jump to named points with `seek()`.

```javascript
const tl = gsap.timeline();

tl.addLabel("intro")
  .to(".hero", { opacity: 1, duration: 1 })
  .addLabel("content", "+=0.3")
  .to(".body", { y: 0, duration: 0.8 }, "content");

tl.seek("content");
```

## 24: How do you control playback of a tween or timeline?

Both tweens and timelines have the same playback methods: `play()`, `pause()`, `reverse()`, `restart()`, `resume()`, `seek()`, `progress()` and `kill()`. `seek()` jumps to a time or label, and `progress()` sets a value from 0 to 1. These methods work the same way on either kind of object.

```javascript
const tween = gsap.to(".box", { x: 200, duration: 2 });

tween.pause();
tween.play();
tween.reverse();
```

## 25: Which callbacks can you use on a tween?

The common callbacks are `onStart`, `onUpdate`, `onComplete`, `onRepeat`, `onReverseComplete` and `onInterrupt`. `onUpdate` runs on every frame while the tween runs, so use it sparingly. The others run once at the matching moment.

```javascript
gsap.to(".panel", {
  x: 300,
  duration: 1,
  onStart: () => console.log("started"),
  onComplete: () => console.log("finished"),
});
```

## 26: How do you pass arguments to a callback?

Use the matching `...Params` property, such as `onCompleteParams`. Pass an array, and GSAP calls the function with those values in order.

```javascript
gsap.to(".panel", {
  x: 300,
  onComplete: (name) => console.log(name, "is done"),
  onCompleteParams: ["panel"],
});
```

## 27: What are timeline defaults?

The `defaults` option sets properties that every child tween inherits unless the tween overrides them. This saves repeating the same `duration` and `ease` on every line.

```javascript
const tl = gsap.timeline({
  defaults: { duration: 0.6, ease: "power2.out" },
});

tl.from(".a", { y: 20, opacity: 0 }).from(".b", { y: 20, opacity: 0 }, "<0.1");
```

## 28: How do you stop and remove a tween?

Call `kill()` on the tween or timeline. The animation stops, its callbacks no longer fire, and GSAP releases its internal references. A killed tween cannot be restarted, so create a new one if you need the animation again.

```javascript
const anim = gsap.to(".spinner", { rotation: 360, repeat: -1 });

anim.kill();
```

## 29: What does gsap.killTweensOf do?

It kills every tween that targets a given element or selector, no matter where the tween came from. This is useful when you need to stop any animation on an element before starting a new one.

```javascript
gsap.killTweensOf(".panel");
```

## 30: What does gsap.utils.toArray do?

It takes a selector string, an element, or a list of elements and returns a real JavaScript array. Use it when you need to loop over matched elements or pass them to a function that expects an array.

```javascript
const cards = gsap.utils.toArray(".card");

cards.forEach((card, i) => {
  gsap.from(card, { opacity: 0, y: 20, delay: i * 0.1 });
});
```

## 31: Can you pass a CSS selector string as the target?

Yes. A string target runs a query on the document and animates every matching element. Scope the query to a container when the page has many matches, or pass an element directly if you already have a reference.

```javascript
gsap.to(".box", { x: 100 });
gsap.to(document.querySelector("#hero .title"), { opacity: 1 });
```

## 32: How do you run one animation after another without a timeline?

You can set a `delay` on the second tween, but this is hard to maintain. A timeline is the better tool. Each tween in the timeline starts after the previous one finishes by default, so the order stays clear when you add or change steps.

## 33: What does gsap.from do to the starting values?

`gsap.from()` reads the element's current value and uses it as the end value, then animates from the values you passed in. Because the hidden start state is applied when the tween is created, an element can flash in its final state for a moment if the tween starts later. Set the start state in CSS or with `gsap.set()` to avoid that flash.

## 34: What is the purpose of gsap.delayedCall?

`gsap.delayedCall()` runs a function after a delay. It returns a tween-like object, so you can pause or kill it the same way. Use it instead of `setTimeout` when the timing should stay in sync with GSAP's pause and time scale controls.

```javascript
const call = gsap.delayedCall(2, () => console.log("two seconds passed"));

call.kill();
```

## 35: What is timeScale and how is it used?

`timeScale` changes the speed of a tween or timeline. A value of 2 runs it twice as fast, and 0.5 runs it at half speed. You can set it when you create the animation or change it while it runs.

```javascript
const tl = gsap.timeline({ paused: true });

tl.to(".box", { x: 200, duration: 2 });
tl.timeScale(2).play();
```

## 36: How do you make an element start paused?

Pass `paused: true` in the vars object. The tween is created but does not run until you call `play()`. This works for both tweens and timelines.

```javascript
const tl = gsap.timeline({ paused: true });

tl.to(".box", { x: 100 });

document.querySelector("#start").addEventListener("click", () => tl.play());
```

## 37: What does gsap.getProperty do?

`gsap.getProperty()` returns the current value of a property on a target. It reads GSAP's internal values, which is useful for transforms. It can be faster and more consistent than reading the computed style yourself.

```javascript
const x = gsap.getProperty(".box", "x");
```

## 38: How do you check whether an element is animating?

Call `gsap.isTweening()` with the target. It returns `true` while at least one tween on that element is active. Use it to avoid starting a second animation on the same element while the first is still running.

```javascript
if (!gsap.isTweening(".menu")) {
  gsap.to(".menu", { x: 0 });
}
```

## 39: What is the GSAP ticker?

The ticker is GSAP's internal animation loop. It uses `requestAnimationFrame` and drives every tween and timeline. You rarely need it, but you can add your own function to run on each tick with `gsap.ticker.add()`. Remove it with `gsap.ticker.remove()` when you no longer need it.

```javascript
function onTick(time, deltaTime) {
  // runs on every frame
}

gsap.ticker.add(onTick);
```

## 40: What does gsap.config do?

`gsap.config()` sets global options for the whole library. Common options include `force3D` and `nullTargetWarn` (which controls the warning for missing targets). Call it once at app startup, before you create animations.

```javascript
gsap.config({ nullTargetWarn: false });
```

## 41: What is the difference between power2.in, power2.out and power2.inOut?

`in` starts slowly and speeds up at the end. `out` starts fast and slows down at the end, which feels natural for elements arriving on screen. `inOut` starts and ends slowly with a faster middle. Choose `out` for entrances and `in` for exits.

## 42: What does the paused state of a tween affect?

A paused tween keeps its values and does not move on its own. You can still call `progress()` or `seek()` on it to move it by hand, which is handy for scroll-driven or drag-driven animations.

## 43: Can GSAP animate CSS custom properties?

Yes. Use the variable name with its two dashes in quotes, such as `"--progress"`. GSAP writes the value to the inline style of the element. This makes it easy to drive CSS that reads the variable.

```javascript
gsap.to(".bar", { "--progress": 100, duration: 1 });
```

```css
.bar {
  width: calc(var(--progress) * 1%);
}
```

## 44: How do you animate an SVG attribute?

Use the `attr` object. GSAP sets the attribute on the element each frame. This works for numeric SVG attributes such as `cx`, `cy`, `r`, `x1` and `y2`. To morph one SVG path into another, use the MorphSVG plugin instead.

```javascript
gsap.to("circle", { attr: { r: 40 }, duration: 0.8 });
```

## 45: What is the difference between a timeline and gsap.to with a delay for multiple tweens?

A delay is fixed in place, so changing the timing of an earlier tween means editing every later delay by hand. A timeline keeps each tween's start time relative to the others. Changing the duration of one step shifts the rest automatically.

## 46: How do you reverse a finished animation back to the start?

Call `reverse()` on the tween or timeline. GSAP plays the animation backward from its current position. You can also pass a time to `reverse(from)` to start the reverse from a specific point.

```javascript
const tl = gsap.timeline();

tl.to(".drawer", { x: 300, duration: 0.6 });

tl.reverse();
```

## 47: What is the difference between progress and time?

`time()` returns the position in seconds. `progress()` returns a number from 0 to 1, where 0 is the start and 1 is the end. Use `progress()` when you want to scale a tween to a fraction of its length, and `time()` when you need the real elapsed time.

## 48: What is the difference between tween.kill and gsap.killTweensOf?

`tween.kill()` stops one specific tween. `gsap.killTweensOf()` stops all tweens that target an element, including ones created in other places. Use the method on the tween when you hold a reference, and the global function when you do not.

## 49: Why should you prefer transform properties for animation?

Transform and opacity changes can be handled by the compositor, so the browser avoids recalculating the layout and repainting the page. Properties like `width`, `top` and `margin` force layout work on each frame, which can drop frames. GSAP's shortcuts such as `x`, `y`, `scale` and `rotation` use transforms for you.

## 50: What does the immediateRender option do?

`immediateRender` controls whether a `from` or `fromTo` tween applies its start values as soon as it is created, instead of waiting until it starts. For `from` tweens it defaults to `true`, which is why the element jumps to its hidden state right away. Set it to `false` when the element is used before the animation begins and should keep its CSS state until then.

```javascript
gsap.from(".card", { opacity: 0, immediateRender: false, delay: 1 });
```

# Moderate Questions (51-100)

## 51: What is ScrollTrigger and how do you register it?

ScrollTrigger is a GSAP plugin that links animations to scroll position. It can play a tween when an element enters the viewport, scrub a timeline with the scrollbar, or pin an element while the page scrolls. Import it from `gsap/ScrollTrigger` and register it once with `gsap.registerPlugin(ScrollTrigger)` before you use it.

```javascript
import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";

gsap.registerPlugin(ScrollTrigger);
```

## 52: How do you create a basic ScrollTrigger animation?

Pass a `scrollTrigger` object in the tween's vars. The `trigger` is the element that is watched, and `start` sets the point where the animation begins. Without `toggleActions` or `scrub`, the tween plays once when the start point is reached.

```javascript
gsap.from(".card", {
  y: 60,
  opacity: 0,
  duration: 0.8,
  scrollTrigger: {
    trigger: ".card",
    start: "top 80%",
  },
});
```

## 53: What do start and end values such as "top 80%" mean?

The format is `"triggerPosition scrollerPosition"`. The first part is a point on the trigger element, and the second part is a point on the viewport. `"top 80%"` means the top of the trigger reaches 80 percent of the way down the viewport. The `end` value uses the same format, and when it is left out, the end is set to the bottom of the trigger.

## 54: What does scrub do?

`scrub` links the animation's progress directly to the scroll position. The tween moves forward as the user scrolls down and backward as they scroll up. Set it to `true` for an exact match, or to a number such as `1` to add a smoothing delay in seconds.

```javascript
gsap.to(".hero-image", {
  scale: 1.3,
  scrollTrigger: {
    trigger: ".hero",
    start: "top top",
    end: "bottom top",
    scrub: 1,
  },
});
```

## 55: What does toggleActions do?

`toggleActions` sets what happens at four moments: entering from above, leaving downward, re-entering from below and leaving upward. The default is `"play none none none"`. Each slot takes an action such as `play`, `pause`, `resume`, `reset`, `restart`, `reverse`, `complete` or `none`.

```javascript
scrollTrigger: {
  trigger: ".section",
  start: "top 75%",
  toggleActions: "play reverse play reverse",
}
```

## 56: How do you see where ScrollTrigger starts and ends while you develop?

Set `markers: true` in the config. GSAP draws colored lines for the start and end positions and labels them. Remove it or turn it off before shipping, because the markers appear in production too if you leave them on.

```javascript
scrollTrigger: {
  trigger: ".panel",
  start: "top center",
  end: "bottom center",
  markers: true,
}
```

## 57: How do you pin an element with ScrollTrigger?

Set `pin: true` on the trigger. The element sticks in place while the scroll position moves through the `start` and `end` range. Pinning adds a spacer element around the pinned element so the page height stays correct.

```javascript
ScrollTrigger.create({
  trigger: ".sticky-panel",
  start: "top top",
  end: "+=1000",
  pin: true,
});
```

## 58: How do you control a timeline with ScrollTrigger?

Attach the `scrollTrigger` config to the timeline, not to each child tween. The whole timeline then plays, reverses or scrubs as one unit. This keeps multi-step scroll sequences in one place.

```javascript
const tl = gsap.timeline({
  scrollTrigger: {
    trigger: ".story",
    start: "top top",
    end: "+=2000",
    scrub: true,
    pin: true,
  },
});

tl.to(".step-1", { opacity: 0 }).to(".step-2", { opacity: 1 });
```

## 59: When do you need ScrollTrigger.refresh?

ScrollTrigger measures positions when it is created and when the window resizes. If the page layout changes later, such as after an image loads, a font loads, or content is added with JavaScript, the saved positions may be wrong. Call `ScrollTrigger.refresh()` after such a change. Setting `invalidateOnRefresh: true` on a trigger makes it re-read values such as `end` each time it refreshes.

## 60: How do you run your own code when a ScrollTrigger changes state?

Use the callbacks `onEnter`, `onLeave`, `onEnterBack`, `onLeaveBack` and `onToggle`. `onUpdate` runs on every scroll change and gives you a `self` object with `progress`, `direction` and `isActive`. Use `onUpdate` only when you need a per-frame value, because it runs often.

```javascript
ScrollTrigger.create({
  trigger: ".chapter",
  start: "top center",
  onEnter: () => document.body.classList.add("dark"),
  onLeaveBack: () => document.body.classList.remove("dark"),
});
```

## 61: What is ScrollTrigger.batch used for?

`ScrollTrigger.batch()` watches many elements at once and calls your function with the group of elements that have just entered. It reduces the number of separate triggers on long lists, which keeps scroll handling cheap. The batch function receives the matched elements, so you animate them together with one tween.

```javascript
ScrollTrigger.batch(".item", {
  start: "top 85%",
  onEnter: (batch) => gsap.to(batch, { opacity: 1, y: 0, stagger: 0.1 }),
});
```

## 62: What is snap in ScrollTrigger?

`snap` moves the scroll position to the nearest value after the user stops scrolling. It accepts a number, such as `1 / 4` for quarter steps of the scroll range, or an object with `snapTo`. Using `snapTo: "labels"` with a timeline snaps to the labels you created.

```javascript
const tl = gsap.timeline({
  scrollTrigger: {
    trigger: ".slides",
    start: "top top",
    end: "+=3000",
    pin: true,
    snap: {
      snapTo: "labels",
      duration: { min: 0.2, max: 0.6 },
      ease: "power1.inOut",
    },
  },
});
```

## 63: How do you remove a ScrollTrigger?

Call `kill()` on the instance you got from `ScrollTrigger.create()`, or on the tween or timeline that owns it. Killing a trigger that pins an element also removes the pin and its spacer. To remove every trigger on the page, loop over `ScrollTrigger.getAll()` and call `kill()` on each.

```javascript
const st = ScrollTrigger.create({ trigger: ".box", start: "top center" });

st.kill();
```

## 64: What does gsap.matchMedia do?

`gsap.matchMedia()` runs setup code only when a media query matches, and it reverts that code automatically when the query stops matching. This makes responsive animations simpler than writing your own resize listeners. The setup function can return a cleanup function, but in most cases the revert happens for you.

```javascript
const mm = gsap.matchMedia();

mm.add("(min-width: 900px)", () => {
  gsap.to(".sidebar", { x: 0, duration: 0.5 });

  return () => {
    console.log("left desktop layout");
  };
});
```

## 65: How do you respect the user's reduced motion setting?

Wrap motion code in `gsap.matchMedia()` with the query `(prefers-reduced-motion: no-preference)`. Animations then run only for users who have not asked for less motion. For users who prefer reduced motion, you can set the final state with `gsap.set()` or do a simple fade.

```javascript
const mm = gsap.matchMedia();

mm.add("(prefers-reduced-motion: no-preference)", () => {
  gsap.from(".hero", { y: 40, opacity: 0, duration: 0.8 });
});

mm.add("(prefers-reduced-motion: reduce)", () => {
  gsap.set(".hero", { opacity: 1, y: 0 });
});
```

## 66: What does gsap.context do?

`gsap.context()` groups every animation and ScrollTrigger created inside a function. You can revert all of them at once with `ctx.revert()`, which resets the styles they changed and kills them. It is the main tool for cleaning up animations when a page section or component is removed.

```javascript
const ctx = gsap.context(() => {
  gsap.to(".box", { x: 100 });
  gsap.to(".dot", { y: 50 });
});

ctx.revert();
```

## 67: How do you use GSAP in a React component?

Install `gsap` and `@gsap/react`, then call `useGSAP()` inside the component. The hook runs your animation code after the DOM is mounted and cleans it up on unmount. It replaces `useEffect` for GSAP code, so you do not need your own cleanup function.

```jsx
import { useRef } from "react";
import { gsap } from "gsap";
import { useGSAP } from "@gsap/react";

export default function Hero() {
  const container = useRef(null);

  useGSAP(
    () => {
      gsap.from(".title", { y: 40, opacity: 0, duration: 0.8 });
    },
    { scope: container },
  );

  return (
    <div ref={container}>
      <h1 className="title">Hello</h1>
    </div>
  );
}
```

## 68: Why do you register useGSAP as a plugin?

`useGSAP` is registered with `gsap.registerPlugin(useGSAP)` so GSAP knows about the hook and can share its context and cleanup behavior. The package documentation recommends this registration step. Register it once in the module where you set up GSAP, not in every component.

```javascript
import { gsap } from "gsap";
import { useGSAP } from "@gsap/react";

gsap.registerPlugin(useGSAP);
```

## 69: What does the scope option do in useGSAP?

`scope` takes a ref to a container element. Selector strings used inside the hook, such as `".title"`, are then limited to the descendants of that container. This prevents one component from animating elements in another component that share the same class name.

## 70: What do dependencies and revertOnUpdate do in useGSAP?

`dependencies` is an array like the one in `useEffect`. When a value in it changes, the hook runs again. By default, the old animations are only reverted when the component unmounts. Set `revertOnUpdate: true` to revert the old animations each time the dependencies change, before the new ones run.

```jsx
useGSAP(
  () => {
    gsap.to(".bar", { width: `${percent}%`, duration: 0.6 });
  },
  { scope: container, dependencies: [percent], revertOnUpdate: true },
);
```

## 71: What does contextSafe do in useGSAP?

`useGSAP()` returns `contextSafe`, a wrapper for functions that create animations outside the initial setup, such as click handlers. Functions wrapped with it do not run after the component unmounts, so you avoid animating removed elements.

```jsx
const { contextSafe } = useGSAP({ scope: container });

const onClick = contextSafe(() => {
  gsap.to(".panel", { x: 200, duration: 0.5 });
});
```

## 72: How do you animate a click in React without leaking animations?

Create the tween inside a function wrapped by `contextSafe`, and attach that function to the event handler. The animation then belongs to the hook's context, so it is reverted on unmount with the rest of the component's animations.

```jsx
import { useGSAP } from "@gsap/react";
import { gsap } from "gsap";
import { useRef } from "react";

export default function Menu() {
  const container = useRef(null);
  const { contextSafe } = useGSAP({ scope: container });

  const open = contextSafe(() => {
    gsap.to(".menu", { autoAlpha: 1, y: 0, duration: 0.4 });
  });

  return (
    <div ref={container}>
      <button onClick={open}>Open</button>
      <nav className="menu">Links</nav>
    </div>
  );
}
```

## 73: Why keep a GSAP timeline in a ref in React?

A timeline created on every render would be a new object each time, and you could lose the reference you need for later calls such as `play()` or `reverse()`. Store the timeline in a `useRef` so it stays the same object across renders. Create it inside `useGSAP` so the hook also cleans it up.

```jsx
const tl = useRef(null);

useGSAP(
  () => {
    tl.current = gsap.timeline({ paused: true });
    tl.current.to(".drawer", { x: 0, duration: 0.5 });
  },
  { scope: container },
);
```

## 74: How does useGSAP behave under React StrictMode?

React StrictMode mounts, unmounts and mounts the component again in development. The `useGSAP` hook reverts its context during the unmount step, so the second mount starts clean. Animations you create inside the hook do not stack up, which is why the hook is safer than a plain `useEffect`.

## 75: How do you use GSAP with Next.js?

Mark the component with `"use client"` at the top of the file, because GSAP needs the DOM. Register plugins in that client module. `useGSAP` handles the server side for you, since it uses a layout effect in the browser and falls back when `window` is missing.

```jsx
"use client";

import { gsap } from "gsap";
import { ScrollTrigger } from "gsap/ScrollTrigger";
import { useGSAP } from "@gsap/react";

gsap.registerPlugin(ScrollTrigger, useGSAP);
```

## 76: What is SplitText and how do you use SplitText.create?

SplitText breaks text into lines, words and characters, each wrapped in its own element. That lets you animate the pieces separately. In GSAP 3.13 and later, you create a split with `SplitText.create()` and pass a `type` string such as `"words, chars"`. The returned object gives you the arrays, such as `chars` and `words`.

```javascript
import { SplitText } from "gsap/SplitText";

gsap.registerPlugin(SplitText);

const split = SplitText.create(".headline", { type: "words, chars" });

gsap.from(split.chars, { y: 40, opacity: 0, stagger: 0.02 });
```

## 77: How do you undo a SplitText split?

Call `revert()` on the SplitText instance. GSAP removes the wrapper elements it added and puts the original text back. This matters for responsive layouts where you split again after a resize, and in React where the DOM must match what the framework renders.

```javascript
const split = SplitText.create(".headline", { type: "lines" });

split.revert();
```

## 78: How do you make a line-by-line text reveal with SplitText?

Split by `lines` and use the `mask` option. The mask wraps each line in an element with `overflow: hidden`, so you can slide the line up from behind the mask without the text showing outside its box.

```javascript
const split = SplitText.create(".title", {
  type: "lines",
  mask: "lines",
});

gsap.from(split.lines, {
  yPercent: 100,
  duration: 0.8,
  stagger: 0.1,
  ease: "power3.out",
});
```

## 79: What does gsap.quickTo do?

`gsap.quickTo()` returns a function that starts a tween to a new value each time you call it. It reuses one tween internally, so it is cheaper than calling `gsap.to()` on every mouse move. It is designed for values that change many times a second, such as cursor followers.

```javascript
const setX = gsap.quickTo(".cursor", "x", { duration: 0.4, ease: "power3" });
const setY = gsap.quickTo(".cursor", "y", { duration: 0.4, ease: "power3" });

window.addEventListener("pointermove", (e) => {
  setX(e.clientX);
  setY(e.clientY);
});
```

## 80: How does quickTo differ from calling gsap.to on each event?

`gsap.to()` creates a new tween each time, and every tween has to be stored, killed and cleaned up. `quickTo()` keeps one tween and changes its end value, so the motion stays smooth as the target keeps moving. For many fast updates, this is both simpler and faster.

## 81: What are keyframes in GSAP?

Keyframes let one tween pass through several values in sequence. You pass a `keyframes` array, and each item can have its own `duration`, `ease` and properties. Use them when a single property needs more than a start and an end, such as a shake or a bounce path.

```javascript
gsap.to(".alert", {
  keyframes: [
    { x: -10, duration: 0.08 },
    { x: 10, duration: 0.08 },
    { x: -6, duration: 0.08 },
    { x: 0, duration: 0.08 },
  ],
});
```

## 82: How do ease settings work inside keyframes?

Each keyframe can have its own `ease`, and it applies only to that keyframe's segment. The tween-level `ease` is used when a keyframe does not set one. This makes it possible to ease into one pose and linger in another without splitting the work into separate tweens.

## 83: How do you create a custom ease with CustomEase?

Import `CustomEase`, register it, and create a named ease from an SVG path string. The path runs from `M0,0` to `1,1`, and the curve shapes the motion. Use the name as a normal `ease` string after it is created.

```javascript
import { CustomEase } from "gsap/CustomEase";

gsap.registerPlugin(CustomEase);

CustomEase.create("snappy", "M0,0 C0.7,0 0.2,1 1,1");

gsap.to(".panel", { x: 300, ease: "snappy", duration: 0.6 });
```

## 84: How do you use the grid option of stagger?

The `grid` option staggers targets in rows and columns, so the wave starts from one point across a 2D layout. Use `grid: "auto"` to let GSAP work out the layout, or pass `[rows, columns]`. Combine it with `from` to pick the starting cell.

```javascript
gsap.from(".tile", {
  scale: 0,
  duration: 0.4,
  stagger: {
    grid: "auto",
    from: "center",
    amount: 0.8,
  },
});
```

## 85: What does gsap.utils.mapRange do?

`mapRange()` converts a value from one range to another. For example, it can turn a scroll progress from 0 to 1000 pixels into a rotation from 0 to 360 degrees. Pass the input and output ranges, then the value to convert.

```javascript
const angle = gsap.utils.mapRange(0, 1000, 0, 360, scrollY);
```

## 86: What does gsap.utils.clamp do?

`clamp()` keeps a value between a minimum and a maximum. It is useful for limiting a drag position, a slider value or a computed size. If the value is outside the range, the function returns the nearest edge.

```javascript
const safeX = gsap.utils.clamp(0, 300, 420);
// 300
```

## 87: How do you scroll to an element with ScrollToPlugin?

Import `ScrollToPlugin`, register it, and tween the `scrollTo` property of `window`. You can pass a selector or element, and an `offsetY` to leave space above it. This gives smooth, animated anchor links.

```javascript
import { ScrollToPlugin } from "gsap/ScrollToPlugin";

gsap.registerPlugin(ScrollToPlugin);

gsap.to(window, {
  duration: 1,
  scrollTo: { y: "#pricing", offsetY: 80 },
  ease: "power2.inOut",
});
```

## 88: What is the Flip plugin used for?

Flip animates an element from its old position to its new position after a layout change. You record the state with `Flip.getState()`, change the DOM or classes, then call `Flip.from()` to play the move. It is useful for reordering lists, expanding cards and moving items between containers.

```javascript
import { Flip } from "gsap/Flip";

gsap.registerPlugin(Flip);

const state = Flip.getState(".card");

container.classList.toggle("expanded");

Flip.from(state, { duration: 0.6, ease: "power1.inOut", absolute: true });
```

## 89: How do you make an element draggable with Draggable?

Import `Draggable` from `gsap/Draggable` and call `Draggable.create()` with the target and its options. `type` sets the axes, and `bounds` limits movement to a container. Add `inertia: true` for a throw effect, which also needs `InertiaPlugin` registered.

```javascript
import { Draggable } from "gsap/Draggable";
import { InertiaPlugin } from "gsap/InertiaPlugin";

gsap.registerPlugin(Draggable, InertiaPlugin);

Draggable.create(".puck", {
  type: "x,y",
  bounds: ".table",
  inertia: true,
});
```

## 90: How do you move an element along an SVG path?

Use the `motionPath` property from `MotionPathPlugin`. Pass the path as a selector or path string, and set `autoRotate` to turn the element to follow the curve. The `align` option lines the element up with a path, which is needed when the path is visible on the page.

```javascript
import { MotionPathPlugin } from "gsap/MotionPathPlugin";

gsap.registerPlugin(MotionPathPlugin);

gsap.to(".plane", {
  duration: 4,
  ease: "power1.inOut",
  motionPath: {
    path: "#route",
    align: "#route",
    autoRotate: true,
  },
});
```

## 91: How does DrawSVG work?

DrawSVG controls how much of an SVG stroke is visible, using the `drawSVG` property. A value of `"0%"` hides the stroke, and `"0% 100%"` shows all of it. Animating from `"0%"` produces the common line-drawing effect.

```javascript
import { DrawSVGPlugin } from "gsap/DrawSVGPlugin";

gsap.registerPlugin(DrawSVGPlugin);

gsap.from(".logo path", { drawSVG: "0%", duration: 1.5, ease: "power2.inOut" });
```

## 92: What is the Observer plugin?

Observer listens to wheel, touch and pointer input in one place and calls your callbacks for each direction. It is the GSAP way to build full-page sliders that react to a swipe or scroll gesture without relying on native scroll. Set `tolerance` to ignore tiny movements.

```javascript
import { Observer } from "gsap/Observer";

gsap.registerPlugin(Observer);

Observer.create({
  type: "wheel,touch,pointer",
  tolerance: 10,
  onUp: () => goToNextSlide(),
  onDown: () => goToPrevSlide(),
});
```

## 93: How do you create a text reveal that uses SplitText and a timeline?

Split the text, then add the split pieces to a timeline with a stagger. Keeping the parts in one timeline lets you play, pause or reverse the reveal as a single action, for example when the user hovers or when the section enters the viewport.

```javascript
const split = SplitText.create(".quote", { type: "lines, words" });

const tl = gsap.timeline({ paused: true });

tl.from(split.words, {
  y: 20,
  opacity: 0,
  duration: 0.5,
  stagger: 0.03,
});
```

## 94: What does the overwrite property do?

`overwrite` controls what happens to other active tweens on the same target when a new tween starts. `overwrite: true` kills all other tweens on the target. `overwrite: "auto"` kills only the properties that overlap. Use `"auto"` when two tweens on the same element touch different properties.

```javascript
gsap.to(".box", { x: 100, duration: 1 });
gsap.to(".box", { x: 200, duration: 1, overwrite: "auto" });
```

## 95: What does tl.call do?

`tl.call()` runs a function at a point on the timeline, using the same position syntax as tweens. It is the right way to run logic in sequence, such as loading the next item or enabling a button, without making a separate delay.

```javascript
const tl = gsap.timeline();

tl.to(".loader", { autoAlpha: 0, duration: 0.4 }).call(
  () => enableForm(),
  null,
  "+=0.1",
);
```

## 96: How do you nest one timeline inside another?

Create the child timeline, add its tweens, then add the child to the parent with `add()`. The child keeps its own timing, and the parent controls where it starts. This keeps large animations organized into small pieces you can test on their own.

```javascript
const intro = gsap.timeline();
intro.from(".logo", { opacity: 0, duration: 0.5 });

const master = gsap.timeline();
master.add(intro).from(".nav", { y: -20, opacity: 0, duration: 0.4 }, "<");
```

## 97: What does tl.add do with a tween that is already created?

`tl.add()` takes a tween, a timeline or a label and places it at a position on the timeline. A tween created with `gsap.to()` is not part of a timeline until you add it. You can use this to build a sequence from tweens you created earlier, which is handy when the tweens are created in different functions.

```javascript
const fade = gsap.to(".caption", { opacity: 1, duration: 0.5, paused: true });

const tl = gsap.timeline();
tl.add(fade, "+=0.3");
```

## 98: How do you animate a number that counts up on the page?

Tween a plain JavaScript object, then write its value into the element with `onUpdate`. The tween handles the easing and timing, and the callback updates the text each frame. Round the value so the text shows whole numbers.

```javascript
const counter = { value: 0 };
const label = document.querySelector("#count");

gsap.to(counter, {
  value: 1200,
  duration: 2,
  ease: "power1.out",
  onUpdate: () => {
    label.textContent = Math.round(counter.value).toLocaleString();
  },
});
```

## 99: How do you animate a sprite sheet frame by frame?

Use an `ease` of `steps()` with a count that matches the number of frames. The tween moves a background position in discrete jumps, so the frames change without blending. Set `repeat: -1` for a loop.

```javascript
gsap.to(".sprite", {
  backgroundPosition: "-1200px 0",
  duration: 0.8,
  ease: "steps(12)",
  repeat: -1,
});
```

## 100: How do you debug a timeline that does not behave as expected?

Check the timeline's total length and where each child starts. Methods such as `duration()`, `totalDuration()`, `getChildren()` and `time()` return those values. A missing label or an unexpected `"<"` is the usual cause, so logging the children and their start times often shows the issue quickly.

```javascript
console.log("total:", tl.totalDuration());

tl.getChildren().forEach((child) => {
  console.log(child.targets(), child.startTime());
});
```

# Advanced Questions (101-150)

## 101: How does the GSAP ticker drive animations?

GSAP runs one shared loop, the ticker, which calls `requestAnimationFrame` on each frame. On every tick it updates the global timeline, and that updates each tween and timeline underneath it. Animations are therefore synchronized and cheap, because a page with 200 tweens still has one loop. You can hook into the loop with `gsap.ticker.add()`.

## 102: What is lag smoothing and why does GSAP use it?

When the browser stalls, for example on a heavy task or a tab switch, the time since the last frame can jump by seconds. Without a guard, a tween would jump to its end. `gsap.ticker.lagSmoothing(threshold, adjustedLag)` says that if a frame takes longer than `threshold` milliseconds, GSAP treats it as only `adjustedLag` milliseconds. Calling `gsap.ticker.lagSmoothing(0)` turns the guard off, which is useful for exact timing in tests or video export.

## 103: Why are GSAP animations time-based and not frame-based?

A frame-based animation adds a fixed step on each frame, so it runs slower on a 30 fps device than on a 120 fps one. GSAP instead computes the elapsed time and calculates the progress from that. The animation finishes at the same moment on any device, which matters for timelines that must match audio or other events.

## 104: What is the global timeline?

`gsap.globalTimeline` is the root timeline that every tween and timeline belongs to by default. Its methods affect all animations on the page. For example, `gsap.globalTimeline.timeScale(0.5)` slows every animation by half, and `gsap.globalTimeline.pause()` pauses everything. Use this carefully, because it changes animations you may not own, such as those in a third-party widget.

## 105: How does GSAP decide the render order of overlapping tweens?

Tweens render in the order they were created within the same parent timeline, and later tweens override earlier ones for the same property at the same time. When a parent timeline holds children, the children are rendered in their time order inside the parent. Understanding this order matters when two tweens change the same property, which is why the `overwrite` option exists.

## 106: How do modifiers work?

The `modifiers` property takes an object of functions keyed by property name. Each function receives the value GSAP computed and returns the value to apply. Use it to round values, snap them or add units without changing the tween's start and end.

```javascript
gsap.to(".box", {
  x: 300,
  duration: 1,
  modifiers: {
    x: gsap.utils.unitize((value) => Math.round(value / 10) * 10, "px"),
  },
});
```

## 107: What does gsap.utils.unitize do?

`unitize()` wraps a function so that its output gets a unit, such as `px` or `%`. It is useful with modifiers and function-based values, where the function returns a plain number and GSAP needs a string with a unit.

## 108: How do function-based values work?

Instead of a fixed value, a property can be a function. GSAP calls it once per target with the target index, the target element and the full list of targets. You can use this to give each element its own value without a stagger.

```javascript
gsap.to(".dot", {
  x: (index, target, targets) => index * 40,
  duration: 0.6,
});
```

## 109: What does repeatRefresh do?

`repeatRefresh: true` makes GSAP read function-based values again at the start of every repeat. Without it, the function is called once and the same start and end values are reused. Use it when a value depends on the current layout or state, such as a target position that moves between cycles.

## 110: What does clearProps do and when do you need it?

`clearProps` removes inline styles that GSAP wrote during the tween. You can pass `"all"` or a list such as `"transform"`. This matters when a CSS class should take over again after an animation. Without it, GSAP's inline transform keeps winning over the class.

```javascript
gsap.to(".card", {
  x: 200,
  duration: 0.5,
  clearProps: "transform",
});
```

## 111: What happens when GSAP and a CSS transition target the same property?

GSAP writes inline styles on each frame, and inline styles beat stylesheet rules. A CSS `transition` on the same property then starts easing those frequent writes, so the motion gets a second, unexpected easing layer and lags behind the target. Remove the CSS transition from any property GSAP animates.

## 112: How do you write a custom GSAP plugin?

A custom plugin is an object with a `name`, passed to `gsap.registerPlugin()`. GSAP calls its `init` function when a tween starts on a property the plugin handles, and the plugin writes the value on each frame. The exact object shape, including what `init` receives and what `render` gets, is documented in the GSAP plugin API docs. Check those docs before writing one, because small mistakes in that shape fail quietly.

## 113: What does gsap.registerEffect do?

`gsap.registerEffect()` creates a named, reusable animation that you call with `gsap.effects.name(targets, config)`. It returns a tween or timeline, so you can chain it like a normal animation. Effects are a good way to share a standard motion, such as a fade and slide, across a design system.

```javascript
gsap.registerEffect({
  name: "slideFade",
  effect(targets, config) {
    return gsap.from(targets, {
      y: config.distance,
      opacity: 0,
      duration: config.duration,
    });
  },
  defaults: { distance: 30, duration: 0.6 },
});

gsap.effects.slideFade(".card", { distance: 50 });
```

## 114: What does gsap.parseEase do?

`gsap.parseEase()` turns an ease string into a function that takes a progress value from 0 to 1 and returns the eased value. You can use it to calculate an eased number outside a tween, such as a canvas drawing step or a custom physics loop.

```javascript
const easeOut = gsap.parseEase("power2.out");

const eased = easeOut(0.5);
```

## 115: How do you keep many simultaneous animations cheap?

Use transform and opacity only, so the browser can skip layout work. Use `gsap.quickTo()` for values that change constantly, and `ScrollTrigger.batch()` for long lists. Avoid reading layout properties such as `offsetHeight` inside `onUpdate`, because each read after a write forces a layout. Reuse one timeline instead of creating thousands of tweens.

## 116: How does ScrollTrigger measure positions, and what does that cost?

ScrollTrigger reads element positions with `getBoundingClientRect()` during `refresh()` and caches the results. The scroll handler then compares the scroll position with the cached numbers, so normal scrolling does little DOM work. Each refresh costs a full layout read, so calling `refresh()` in a loop or on every frame slows the page down.

## 117: What does ScrollTrigger.normalizeScroll do?

`ScrollTrigger.normalizeScroll(true)` makes touch scrolling behave the same across mobile browsers. Mobile browsers resize the address bar during scroll, which can move the page and throw off the trigger positions. Normalizing takes over the scroll on touch devices so the positions stay stable. Use it only when you see jumping, because it changes how the native scroll feels.

## 118: How do you use ScrollTrigger with a custom scroll container?

Pass the container as `scroller` in the config. If the page uses a library that replaces native scrolling, such as a custom virtual scroller, use `ScrollTrigger.scrollerProxy()`. It tells ScrollTrigger how to read and set the scroll position and the element's bounding box.

```javascript
ScrollTrigger.scrollerProxy(document.body, {
  scrollTop(value) {
    if (arguments.length) {
      customScroll.scrollTo(value);
    }
    return customScroll.current;
  },
  getBoundingClientRect() {
    return {
      top: 0,
      left: 0,
      width: window.innerWidth,
      height: window.innerHeight,
    };
  },
});
```

## 119: What does ScrollSmoother need, and how does it work?

ScrollSmoother needs ScrollTrigger and a two-part markup: a fixed wrapper that holds the content, and the content element that moves. It replaces native scroll with a smoothed transform on the content. Pass `effects: true` and add `data-speed` or `data-lag` attributes to elements that should move at a different rate.

```html
<div id="smooth-wrapper">
  <div id="smooth-content">
    <img data-speed="0.8" src="photo.jpg" alt="" />
  </div>
</div>
```

```javascript
import { ScrollSmoother } from "gsap/ScrollSmoother";

gsap.registerPlugin(ScrollTrigger, ScrollSmoother);

ScrollSmoother.create({
  wrapper: "#smooth-wrapper",
  content: "#smooth-content",
  smooth: 1.2,
  effects: true,
});
```

## 120: Why does pinning break when an ancestor has a transform?

A `position: fixed` element is positioned relative to a transformed ancestor, not the viewport, so the pin can jump or fail. ScrollTrigger handles this with a pin wrapper, but a parent with `transform`, `filter` or `perspective` still causes trouble. Remove the transform from the ancestors of a pinned element, or move the pinned element out of them.

## 121: What does pinReparent do?

`pinReparent: true` moves the pinned element to a new position in the DOM while it is pinned, usually to the body. This escapes parents that break `position: fixed`. The trade-off is that CSS rules that depend on the parent, such as descendant selectors, stop matching while the element is pinned.

## 122: How do you build a horizontal scroll section?

Pin the section, then scrub a tween that moves the track sideways. The `end` value sets how far the user scrolls while the section stays pinned. Calculate the distance from the track's width so the last panel stops at the right edge.

```javascript
const track = document.querySelector(".track");
const distance = () => track.scrollWidth - window.innerWidth;

gsap.to(track, {
  x: () => -distance(),
  ease: "none",
  scrollTrigger: {
    trigger: ".horizontal",
    pin: true,
    scrub: 1,
    end: () => `+=${distance()}`,
    invalidateOnRefresh: true,
  },
});
```

## 123: What is pinSpacing and when do you turn it off?

`pinSpacing` controls whether ScrollTrigger adds a spacer element so the page height stays the same while the element is pinned. Set `pinSpacing: false` when the pinned element is an overlay that should sit over content that is already in the layout, such as a sticky header. Without a spacer, the content under it does not move.

## 124: What causes memory leaks with GSAP?

The usual cause is a tween or ScrollTrigger that still points to a removed element. The tween keeps the element in memory, and its callbacks keep running. Other causes are closures in `onUpdate` that capture large objects, and timelines created in a loop without a kill. Revert or kill all of them when the component or route goes away.

## 125: How do you clean up GSAP in a single page app that changes routes?

Create animations for each view inside `gsap.context()` and call `ctx.revert()` when the view unmounts. For ScrollTrigger instances that were created outside a context, loop over `ScrollTrigger.getAll()` and call `kill()` on the ones you own. Then call `ScrollTrigger.refresh()` so the next page measures from a clean state.

## 126: How do you avoid GSAP errors during server-side rendering?

Do not run GSAP code at module scope on the server, because `window` and `document` do not exist there. Put animation calls inside `useGSAP` or inside `useEffect`, which run only in the browser. Plugin registration is safe to keep at module scope in a client-only file, as long as the import itself does not read the DOM.

## 127: Why can animations in React cause hydration problems?

If the server renders markup that the client changes before hydration, React reports a mismatch. GSAP changes inline styles at setup, so an animation that runs during the first render can produce markup the server did not send. Start animations after hydration, inside an effect, and set the starting state with CSS so the server output already matches.

## 128: How do you use Flip with React state updates?

React batches state updates and applies them later, so the DOM may not match the new state when `Flip.from()` runs. Call `flushSync()` from `react-dom` around the state update to force React to commit the DOM first. Then record the final state with `Flip.getState()` and play the change.

```jsx
import { flushSync } from "react-dom";

const state = Flip.getState(".item");

flushSync(() => setExpanded(true));

Flip.from(state, { duration: 0.5, absolute: true });
```

## 129: How do you run a SplitText split after fonts finish loading?

Split text measures its lines using the current font. If the font loads later, the line breaks change and the split is wrong. Wait for `document.fonts.ready`, then split. Revert the split and split again if the container width changes.

```javascript
document.fonts.ready.then(() => {
  const split = SplitText.create(".headline", { type: "lines" });
  gsap.from(split.lines, { yPercent: 100, stagger: 0.08 });
});
```

## 130: How do you wait for a GSAP animation to finish with async and await?

Wrap the animation in a promise and resolve it in `onComplete`. Also handle `onInterrupt`, which runs when the tween is killed before it finishes. Without it, the promise would never settle and any code that waits on it would hang.

```javascript
function animateAsync(target, vars) {
  return new Promise((resolve, reject) => {
    gsap.to(target, {
      ...vars,
      onComplete: resolve,
      onInterrupt: () => reject(new Error("interrupted")),
    });
  });
}

await animateAsync(".panel", { x: 200, duration: 0.5 });
```

## 131: How do you structure a page transition across routes?

Use one master timeline for the exit of the old view and the enter of the new one. Resolve a promise from the timeline's `onComplete`, then swap the route. Keep the timeline in a shared module so a second navigation can kill the first one before starting a new transition.

## 132: How do you prevent a user's scroll from starting an animation during a page transition?

Set a flag while the transition runs, and check it in the ScrollTrigger callbacks, or kill the triggers before the transition and create them again after. Killing and recreating is cleaner, because it avoids state that can drift out of sync with the layout.

## 133: How do you animate a value from a CSS custom property on the root element?

Setting a custom property on `:root` makes the browser recalculate styles for the whole document on every frame. Set the variable on the smallest element that needs it instead. This keeps style recalculation limited to that subtree.

## 134: When does will-change help, and when does it hurt?

`will-change: transform` tells the browser to create a layer ahead of the animation, which avoids a delay at the start. Setting it on many elements, or leaving it on after the animation ends, uses GPU memory and can cause blurry text. Add it just before an animation and remove it when the animation completes.

```javascript
const hero = document.querySelector(".hero");

gsap.to(hero, {
  x: 200,
  duration: 1,
  onStart: () => {
    hero.style.willChange = "transform";
  },
  onComplete: () => {
    hero.style.willChange = "auto";
  },
});
```

## 135: How do you link a timeline to a video?

Scrub a timeline with ScrollTrigger and update `video.currentTime` in `onUpdate`. Seeking a video is slow, so keep the `scrub` smoothing on and avoid seeking on every frame when the video is large. Preload the video and make sure its keyframes are dense, because seeks to distant times take longer.

## 136: What is the difference between timeline.progress and timeline.time?

`progress()` is a fraction from 0 to 1 of the timeline's total duration. `time()` is the current position in seconds. A timeline with a repeat or repeatDelay has a total duration that includes those repeats, so the two values diverge. Use `progress()` for scroll mapping and `time()` for logic that depends on real seconds.

## 137: How do you test GSAP animations in unit tests?

Animations run on real timers, and jsdom has no layout, so `getBoundingClientRect()` returns zeros. Test the final state with `tl.progress(1)` or `tl.seek("end")` after creating the timeline paused. Mock `ScrollTrigger` methods that read layout, or skip those parts in tests. Assert on styles or on callbacks, not on frame timing.

## 138: How do you make an animation respect a pause button for accessibility?

Keep a reference to the timeline and tie a button to `pause()` and `play()`. The WCAG 2.2 success criterion 2.2.2 asks that moving content that runs for more than five seconds can be paused, stopped or hidden. A pause control on carousels and looping backgrounds meets that requirement.

```javascript
const loop = gsap.to(".banner", {
  x: -500,
  repeat: -1,
  duration: 10,
  ease: "none",
});

pauseButton.addEventListener("click", () => {
  if (loop.paused()) {
    loop.play();
  } else {
    loop.pause();
  }
});
```

## 139: Is it safe to pass user-provided HTML to SplitText?

SplitText works on the DOM, and it rebuilds the text nodes it wraps. It does not sanitize markup, so user-supplied HTML inserted with `innerHTML` can still run scripts or break the layout. Insert user content as text with `textContent`, or sanitize it first with a library such as DOMPurify.

## 140: When should you choose GSAP over CSS animations or the Web Animations API?

CSS animations fit simple hover and state changes, and they stay in the stylesheet. The Web Animations API is built into the browser and works well for one-off animations with no library. GSAP is the better choice for sequencing many steps, scroll-linked motion, dynamic values, and fine control such as timelines, callbacks, and cross-browser behavior.

## 141: How does gsap.matchMedia clean up ScrollTrigger instances?

Triggers created inside a `matchMedia` callback belong to that condition's context. When the query stops matching, GSAP reverts the context, which kills those triggers and resets the pinned elements. You do not need to track them by hand, which is why the pattern is preferred over resize listeners.

## 142: How do you give ScrollTrigger instances an id and find them later?

Set an `id` in the config, then call `ScrollTrigger.getById()` to get the instance. This helps when one part of the code creates a trigger and another part needs to refresh it, kill it, or read its progress.

```javascript
ScrollTrigger.create({
  id: "pricing-pin",
  trigger: ".pricing",
  start: "top top",
  end: "+=800",
  pin: true,
});

ScrollTrigger.getById("pricing-pin").kill();
```

## 143: How do you design a responsive hero that pins on desktop and stacks on mobile?

Use `gsap.matchMedia()` to set up the pinned scroll sequence only for desktop widths. On mobile, use a simple entrance animation without pinning. Both branches live in one file, and GSAP reverts the desktop branch on resize, so the layout stays correct at every width.

```javascript
const mm = gsap.matchMedia();

mm.add("(min-width: 900px)", () => {
  const tl = gsap.timeline({
    scrollTrigger: {
      trigger: ".hero",
      start: "top top",
      end: "+=1200",
      pin: true,
      scrub: true,
    },
  });
  tl.to(".hero-image", { scale: 1.2 }).to(".hero-text", { yPercent: -30 }, 0);
});

mm.add("(max-width: 899px)", () => {
  gsap.from(".hero-text", { y: 30, opacity: 0, duration: 0.6 });
});
```

## 144: How would you build a sortable list with Draggable and Flip?

Make each item draggable with `Draggable`, and when a drop lands on a new position, reorder the DOM. Record the state with `Flip.getState()` before the reorder, then call `Flip.from()` so the other items slide into place. This keeps the reorder animated without writing the position math yourself.

## 145: How would you build a scroll-driven section with a pinned panel and a snapped progress indicator?

Pin a container for a fixed scroll distance, scrub a timeline with a label for each step, and update a progress bar in `onUpdate`. Snap to labels so the user lands on each step. Keep the progress math in one function so the bar and the steps stay in sync when the window resizes.

## 146: What does the Flip plugin's nested option do?

`nested: true` makes Flip handle elements inside a flipped container, such as a card that expands and contains children that also change. Without it, the inner elements jump to their final position. Use it when the children must move in step with the parent.

## 147: How do you choose between animating a container and animating each child?

Animate the container when all children move together, since one tween is cheap and easy to stop. Animate the children with a stagger when the motion needs to ripple through them. Avoid animating a large number of nodes with separate tweens, because each tween adds overhead on every frame.

## 148: How do you prevent a stagger from running with stale targets after a list changes?

Store the stagger result in a timeline or keep the tween reference, then kill it when the list changes and create a new one from the current elements. If you use `gsap.utils.toArray()` at creation time, the array is a snapshot and misses new nodes. Re-query the targets inside the handler that changes the list.

## 149: Is gsap.fromTo cheaper than gsap.from on the first frame?

`gsap.from()` has to read the current computed value of each property so it can use it as the end value. That read can force the browser to calculate styles and layout. `gsap.fromTo()` takes both values as arguments, so it does not need that read. For a long list of elements set up at once, explicit values can reduce the cost of the first frame.

## 150: How would you review a GSAP codebase for problems before a release?

Check that every ScrollTrigger and timeline lives inside a `gsap.context()` or `useGSAP` scope, and that the scope reverts on unmount. Search for layout reads inside `onUpdate`, transitions on animated properties, and plugins used without `registerPlugin`. Confirm that `markers` is off, that motion respects `prefers-reduced-motion`, and that the bundle includes only the plugins the code imports.
