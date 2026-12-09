# Drag and Drop Interview Questions and Answers

_Last updated: December 9, 2026_

150 drag and drop interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers cover the HTML Drag and Drop API, the DataTransfer object, file drops, pointer event based drag and drop, touch support, keyboard and accessibility, sortable lists and libraries such as dnd-kit and Pragmatic drag and drop. Code examples target modern browsers and the current `@dnd-kit/react` and `@atlaskit/pragmatic-drag-and-drop` packages.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is drag and drop in a web application?](#1-what-is-drag-and-drop-in-a-web-application)
- [2: What is the HTML Drag and Drop API?](#2-what-is-the-html-drag-and-drop-api)
- [3: Which attribute makes an element draggable in HTML?](#3-which-attribute-makes-an-element-draggable-in-html)
- [4: Which events fire on the element being dragged?](#4-which-events-fire-on-the-element-being-dragged)
- [5: Which events fire on a drop target?](#5-which-events-fire-on-a-drop-target)
- [6: Why do you call preventDefault in a dragover handler?](#6-why-do-you-call-preventdefault-in-a-dragover-handler)
- [7: What is the DataTransfer object?](#7-what-is-the-datatransfer-object)
- [8: How do you store and read data with setData and getData?](#8-how-do-you-store-and-read-data-with-setdata-and-getdata)
- [9: What is the difference between dropEffect and effectAllowed?](#9-what-is-the-difference-between-dropeffect-and-effectallowed)
- [10: Which values can effectAllowed take?](#10-which-values-can-effectallowed-take)
- [11: Why does dragleave fire when the pointer moves over a child element?](#11-why-does-dragleave-fire-when-the-pointer-moves-over-a-child-element)
- [12: What does dataTransfer.types contain?](#12-what-does-datatransfertypes-contain)
- [13: How do you accept files dragged from the desktop?](#13-how-do-you-accept-files-dragged-from-the-desktop)
- [14: How do you change the image that follows the cursor during a drag?](#14-how-do-you-change-the-image-that-follows-the-cursor-during-a-drag)
- [15: How do you stop an element from being dragged?](#15-how-do-you-stop-an-element-from-being-dragged)
- [16: What is the main problem with the HTML Drag and Drop API on touch screens?](#16-what-is-the-main-problem-with-the-html-drag-and-drop-api-on-touch-screens)
- [17: What is pointer event based drag and drop?](#17-what-is-pointer-event-based-drag-and-drop)
- [18: What are the basic steps to build a drag and drop list with the HTML API?](#18-what-are-the-basic-steps-to-build-a-drag-and-drop-list-with-the-html-api)
- [19: What do event.clientX and event.clientY give you in drag events?](#19-what-do-eventclientx-and-eventclienty-give-you-in-drag-events)
- [20: What does event.target mean in a drop handler?](#20-what-does-eventtarget-mean-in-a-drop-handler)
- [21: What is a drop zone?](#21-what-is-a-drop-zone)
- [22: Why should a drop handler check the dropped data before using it?](#22-why-should-a-drop-handler-check-the-dropped-data-before-using-it)
- [23: How do mouse events differ from drag events?](#23-how-do-mouse-events-differ-from-drag-events)
- [24: What is the purpose of the dragend event?](#24-what-is-the-purpose-of-the-dragend-event)
- [25: What is the dropEffect value when the item is released outside any drop zone?](#25-what-is-the-dropeffect-value-when-the-item-is-released-outside-any-drop-zone)
- [26: What is a sortable list?](#26-what-is-a-sortable-list)
- [27: How do you update an array after a drop in a sortable list?](#27-how-do-you-update-an-array-after-a-drop-in-a-sortable-list)
- [28: What should happen when an item is dropped onto itself?](#28-what-should-happen-when-an-item-is-dropped-onto-itself)
- [29: What does draggable="true" do to text selection?](#29-what-does-draggabletrue-do-to-text-selection)
- [30: What is the accessibility problem with mouse-only drag and drop?](#30-what-is-the-accessibility-problem-with-mouse-only-drag-and-drop)
- [31: What does WCAG 2.2 say about dragging?](#31-what-does-wcag-22-say-about-dragging)
- [32: How do you make a drag and drop list usable from the keyboard?](#32-how-do-you-make-a-drag-and-drop-list-usable-from-the-keyboard)
- [33: What ARIA attributes were used for drag and drop in the past?](#33-what-aria-attributes-were-used-for-drag-and-drop-in-the-past)
- [34: What is a drag handle?](#34-what-is-a-drag-handle)
- [35: Does the accept attribute on a file input limit files dropped onto a drop zone?](#35-does-the-accept-attribute-on-a-file-input-limit-files-dropped-onto-a-drop-zone)
- [36: How do you read the contents of a dropped file?](#36-how-do-you-read-the-contents-of-a-dropped-file)
- [37: Why must you add a dragover handler at the window level for file drops?](#37-why-must-you-add-a-dragover-handler-at-the-window-level-for-file-drops)
- [38: What does dataTransfer.items give you?](#38-what-does-datatransferitems-give-you)
- [39: How often does the dragover event fire?](#39-how-often-does-the-dragover-event-fire)
- [40: How do you show a different cursor during a drag?](#40-how-do-you-show-a-different-cursor-during-a-drag)
- [41: How do you add a visual class to the dragged item without breaking the drag preview?](#41-how-do-you-add-a-visual-class-to-the-dragged-item-without-breaking-the-drag-preview)
- [42: What is Sortable.js?](#42-what-is-sortablejs)
- [43: When should you use a library instead of writing drag and drop yourself?](#43-when-should-you-use-a-library-instead-of-writing-drag-and-drop-yourself)
- [44: What is dnd-kit?](#44-what-is-dnd-kit)
- [45: What is Pragmatic drag and drop?](#45-what-is-pragmatic-drag-and-drop)
- [46: What is the main difference between dnd-kit and Pragmatic drag and drop?](#46-what-is-the-main-difference-between-dnd-kit-and-pragmatic-drag-and-drop)
- [47: How do you cancel a drag on purpose?](#47-how-do-you-cancel-a-drag-on-purpose)
- [48: What happens when you drag text onto a text input?](#48-what-happens-when-you-drag-text-onto-a-text-input)
- [49: What is a drop placeholder?](#49-what-is-a-drop-placeholder)
- [50: Why does getData sometimes return an empty string in a drop handler?](#50-why-does-getdata-sometimes-return-an-empty-string-in-a-drop-handler)

### Moderate Questions (51-100)

- [51: How do you build drag and drop with pointer events?](#51-how-do-you-build-drag-and-drop-with-pointer-events)
- [52: What does setPointerCapture do?](#52-what-does-setpointercapture-do)
- [53: Why do you set touch-action to none on a drag handle?](#53-why-do-you-set-touch-action-to-none-on-a-drag-handle)
- [54: How do pointer events handle mouse, pen and touch?](#54-how-do-pointer-events-handle-mouse-pen-and-touch)
- [55: How do you avoid conflicts between dragging and scrolling on touch screens?](#55-how-do-you-avoid-conflicts-between-dragging-and-scrolling-on-touch-screens)
- [56: What is an activation constraint?](#56-what-is-an-activation-constraint)
- [57: How do you auto-scroll a container while dragging near its edge?](#57-how-do-you-auto-scroll-a-container-while-dragging-near-its-edge)
- [58: How do you decide whether a drop goes before or after an item?](#58-how-do-you-decide-whether-a-drop-goes-before-or-after-an-item)
- [59: How do you move an item between two separate lists?](#59-how-do-you-move-an-item-between-two-separate-lists)
- [60: How do you use a custom MIME type with DataTransfer?](#60-how-do-you-use-a-custom-mime-type-with-datatransfer)
- [61: Why is text/plain a poor choice for structured data?](#61-why-is-textplain-a-poor-choice-for-structured-data)
- [62: Why can you not read getData during dragover?](#62-why-can-you-not-read-getdata-during-dragover)
- [63: Why is dataTransfer.files empty during dragover?](#63-why-is-datatransferfiles-empty-during-dragover)
- [64: How do you handle a drag from another browser tab or the desktop?](#64-how-do-you-handle-a-drag-from-another-browser-tab-or-the-desktop)
- [65: What happens when effectAllowed and dropEffect do not match?](#65-what-happens-when-effectallowed-and-dropeffect-do-not-match)
- [66: How do you let the user switch between copy and move with a modifier key?](#66-how-do-you-let-the-user-switch-between-copy-and-move-with-a-modifier-key)
- [67: How do you show a placeholder in a sortable list?](#67-how-do-you-show-a-placeholder-in-a-sortable-list)
- [68: How do you set a drag image that is centered on the pointer?](#68-how-do-you-set-a-drag-image-that-is-centered-on-the-pointer)
- [69: Why should you not remove the dragged element from the DOM in dragstart?](#69-why-should-you-not-remove-the-dragged-element-from-the-dom-in-dragstart)
- [70: What problem do React re-renders cause in native drag and drop?](#70-what-problem-do-react-re-renders-cause-in-native-drag-and-drop)
- [71: How do you wire HTML drag and drop in React?](#71-how-do-you-wire-html-drag-and-drop-in-react)
- [72: What is dnd-kit in a React app?](#72-what-is-dnd-kit-in-a-react-app)
- [73: What are sensors in dnd-kit?](#73-what-are-sensors-in-dnd-kit)
- [74: What is collision detection in drag and drop?](#74-what-is-collision-detection-in-drag-and-drop)
- [75: What is the Pragmatic drag and drop core package?](#75-what-is-the-pragmatic-drag-and-drop-core-package)
- [76: How do you make an element draggable with Pragmatic drag and drop?](#76-how-do-you-make-an-element-draggable-with-pragmatic-drag-and-drop)
- [77: How do you define a drop target with Pragmatic drag and drop?](#77-how-do-you-define-a-drop-target-with-pragmatic-drag-and-drop)
- [78: What does monitorForElements do?](#78-what-does-monitorforelements-do)
- [79: How do you use the closest edge helper in Pragmatic drag and drop?](#79-how-do-you-use-the-closest-edge-helper-in-pragmatic-drag-and-drop)
- [80: What does the reorder helper do in Pragmatic drag and drop?](#80-what-does-the-reorder-helper-do-in-pragmatic-drag-and-drop)
- [81: How does Pragmatic drag and drop cancel a drop?](#81-how-does-pragmatic-drag-and-drop-cancel-a-drop)
- [82: What is the difference between SortableJS and dnd-kit?](#82-what-is-the-difference-between-sortablejs-and-dnd-kit)
- [83: How do you build a Kanban board with drag and drop?](#83-how-do-you-build-a-kanban-board-with-drag-and-drop)
- [84: How do you save the new order after a drop?](#84-how-do-you-save-the-new-order-after-a-drop)
- [85: What is optimistic UI in drag and drop?](#85-what-is-optimistic-ui-in-drag-and-drop)
- [86: What is fractional indexing and why does it help with sorting?](#86-what-is-fractional-indexing-and-why-does-it-help-with-sorting)
- [87: How do you test drag and drop with Playwright?](#87-how-do-you-test-drag-and-drop-with-playwright)
- [88: How do you test pointer based drag with Playwright?](#88-how-do-you-test-pointer-based-drag-with-playwright)
- [89: How do you test keyboard drag and drop?](#89-how-do-you-test-keyboard-drag-and-drop)
- [90: How do you announce drag state to screen reader users?](#90-how-do-you-announce-drag-state-to-screen-reader-users)
- [91: What is aria-roledescription and when do you use it in a sortable list?](#91-what-is-aria-roledescription-and-when-do-you-use-it-in-a-sortable-list)
- [92: What is the WCAG target size requirement for drag handles?](#92-what-is-the-wcag-target-size-requirement-for-drag-handles)
- [93: Why can a link or image inside a draggable item open when the user drags it?](#93-why-can-a-link-or-image-inside-a-draggable-item-open-when-the-user-drags-it)
- [94: How do you handle drag and drop on nested drop zones?](#94-how-do-you-handle-drag-and-drop-on-nested-drop-zones)
- [95: How do you select several items and drag them together?](#95-how-do-you-select-several-items-and-drag-them-together)
- [96: How do you upload files dropped on a page with a progress bar?](#96-how-do-you-upload-files-dropped-on-a-page-with-a-progress-bar)
- [97: How do you keep dragover handling fast on long lists?](#97-how-do-you-keep-dragover-handling-fast-on-long-lists)
- [98: How do CSS transforms on a parent affect drop positions?](#98-how-do-css-transforms-on-a-parent-affect-drop-positions)
- [99: How do you stop text from being selected while dragging with a pointer?](#99-how-do-you-stop-text-from-being-selected-while-dragging-with-a-pointer)
- [100: What is a common memory leak in drag and drop code?](#100-what-is-a-common-memory-leak-in-drag-and-drop-code)

### Advanced Questions (101-150)

- [101: How does the HTML drag data store work in terms of protected mode?](#101-how-does-the-html-drag-data-store-work-in-terms-of-protected-mode)
- [102: How does a native drag session interact with the operating system?](#102-how-does-a-native-drag-session-interact-with-the-operating-system)
- [103: How would you design a headless drag and drop engine?](#103-how-would-you-design-a-headless-drag-and-drop-engine)
- [104: How do you keep hit testing fast during a drag?](#104-how-do-you-keep-hit-testing-fast-during-a-drag)
- [105: What are the trade-offs between rectangle checks and elementFromPoint?](#105-what-are-the-trade-offs-between-rectangle-checks-and-elementfrompoint)
- [106: Why should drag animations use transform instead of top and left?](#106-why-should-drag-animations-use-transform-instead-of-top-and-left)
- [107: How does the FLIP technique help with reordering animations?](#107-how-does-the-flip-technique-help-with-reordering-animations)
- [108: How does the View Transitions API compare with FLIP for reordering?](#108-how-does-the-view-transitions-api-compare-with-flip-for-reordering)
- [109: How would you design a sortable list that several users edit at the same time?](#109-how-would-you-design-a-sortable-list-that-several-users-edit-at-the-same-time)
- [110: How do you reconcile an optimistic drop with a server update that arrives later?](#110-how-do-you-reconcile-an-optimistic-drop-with-a-server-update-that-arrives-later)
- [111: How do you handle a failed drop in a multi-step update?](#111-how-do-you-handle-a-failed-drop-in-a-multi-step-update)
- [112: How would you implement undo for drag and drop?](#112-how-would-you-implement-undo-for-drag-and-drop)
- [113: How does dnd-kit's sensor architecture separate input from behavior?](#113-how-does-dnd-kits-sensor-architecture-separate-input-from-behavior)
- [114: What are modifiers in drag and drop libraries?](#114-what-are-modifiers-in-drag-and-drop-libraries)
- [115: How would you implement keyboard drag and drop that matches the WAI-ARIA pattern?](#115-how-would-you-implement-keyboard-drag-and-drop-that-matches-the-wai-aria-pattern)
- [116: How do you support mouse and keyboard in the same drag state machine?](#116-how-do-you-support-mouse-and-keyboard-in-the-same-drag-state-machine)
- [117: How do you automate accessibility checks for drag and drop?](#117-how-do-you-automate-accessibility-checks-for-drag-and-drop)
- [118: How do you handle drag and drop in right-to-left layouts?](#118-how-do-you-handle-drag-and-drop-in-right-to-left-layouts)
- [119: A Kanban board with 10,000 cards is slow to drag. How do you find and fix the cause?](#119-a-kanban-board-with-10000-cards-is-slow-to-drag-how-do-you-find-and-fix-the-cause)
- [120: A drop works in Chrome but not in Firefox. What do you check?](#120-a-drop-works-in-chrome-but-not-in-firefox-what-do-you-check)
- [121: Files can be dropped on desktop but a mobile user cannot upload them. What do you suggest?](#121-files-can-be-dropped-on-desktop-but-a-mobile-user-cannot-upload-them-what-do-you-suggest)
- [122: What security risks come with drop handlers?](#122-what-security-risks-come-with-drop-handlers)
- [123: Why should you sanitize dropped HTML before showing it?](#123-why-should-you-sanitize-dropped-html-before-showing-it)
- [124: What does the text/uri-list type contain?](#124-what-does-the-texturi-list-type-contain)
- [125: How do you measure drag performance in production?](#125-how-do-you-measure-drag-performance-in-production)
- [126: How do you handle drag and drop inside a shadow DOM?](#126-how-do-you-handle-drag-and-drop-inside-a-shadow-dom)
- [127: How do you design drag and drop for a tree with nested levels?](#127-how-do-you-design-drag-and-drop-for-a-tree-with-nested-levels)
- [128: How do you decide whether a drop goes before, after or inside an item in a generic list?](#128-how-do-you-decide-whether-a-drop-goes-before-after-or-inside-an-item-in-a-generic-list)
- [129: What does setCustomNativeDragPreview do in Pragmatic drag and drop?](#129-what-does-setcustomnativedragpreview-do-in-pragmatic-drag-and-drop)
- [130: How do you keep drag and drop working inside a virtualized list?](#130-how-do-you-keep-drag-and-drop-working-inside-a-virtualized-list)
- [131: How do you handle a drop into a collapsed group that is not rendered yet?](#131-how-do-you-handle-a-drop-into-a-collapsed-group-that-is-not-rendered-yet)
- [132: How do you compare native HTML drag and drop, pointer based drag and drop, and a library?](#132-how-do-you-compare-native-html-drag-and-drop-pointer-based-drag-and-drop-and-a-library)
- [133: Why does the drag preview look different in each browser?](#133-why-does-the-drag-preview-look-different-in-each-browser)
- [134: How do you handle a drag between iframes?](#134-how-do-you-handle-a-drag-between-iframes)
- [135: How do you use React 18 concurrent updates during a drag?](#135-how-do-you-use-react-18-concurrent-updates-during-a-drag)
- [136: Where should keyboard focus go after a keyboard drop?](#136-where-should-keyboard-focus-go-after-a-keyboard-drop)
- [137: How would you build drag and drop for a grid or a table with two dimensions?](#137-how-would-you-build-drag-and-drop-for-a-grid-or-a-table-with-two-dimensions)
- [138: How do you test drag and drop that uses the Pragmatic monitor pattern?](#138-how-do-you-test-drag-and-drop-that-uses-the-pragmatic-monitor-pattern)
- [139: How do you validate drop payloads received from a different tab or another app?](#139-how-do-you-validate-drop-payloads-received-from-a-different-tab-or-another-app)
- [140: What is a drop indicator, and how do you design a good one?](#140-what-is-a-drop-indicator-and-how-do-you-design-a-good-one)
- [141: How do you handle drag and drop inside a page that is zoomed or scaled?](#141-how-do-you-handle-drag-and-drop-inside-a-page-that-is-zoomed-or-scaled)
- [142: How do you handle pointer events on iOS Safari?](#142-how-do-you-handle-pointer-events-on-ios-safari)
- [143: How would you build a sortable grid where the item order follows the cell the pointer is over?](#143-how-would-you-build-a-sortable-grid-where-the-item-order-follows-the-cell-the-pointer-is-over)
- [144: How do you prevent layout shift when the dragged item leaves the list?](#144-how-do-you-prevent-layout-shift-when-the-dragged-item-leaves-the-list)
- [145: How do you add a drop target that only accepts certain items?](#145-how-do-you-add-a-drop-target-that-only-accepts-certain-items)
- [146: How do you auto-expand a region during a drag when the pointer is near its edge in a long page?](#146-how-do-you-auto-expand-a-region-during-a-drag-when-the-pointer-is-near-its-edge-in-a-long-page)
- [147: How do you design drag and drop so a non-drag alternative is always available?](#147-how-do-you-design-drag-and-drop-so-a-non-drag-alternative-is-always-available)
- [148: How do you separate drag and drop logic from rendering in a React component tree?](#148-how-do-you-separate-drag-and-drop-logic-from-rendering-in-a-react-component-tree)
- [149: Walk through what happens from pointer release to the UI update in a monitor based drag and drop.](#149-walk-through-what-happens-from-pointer-release-to-the-ui-update-in-a-monitor-based-drag-and-drop)
- [150: How would you build a robust file uploader with drag and drop, progress, cancel and retry?](#150-how-would-you-build-a-robust-file-uploader-with-drag-and-drop-progress-cancel-and-retry)

---

# Easy Questions (1-50)

## 1: What is drag and drop in a web application?

Drag and drop is a way for a user to pick up an element or piece of data with a pointer and move it to another place on the page, where it is dropped. Common uses are reordering a list, moving a card between columns, and uploading files by dragging them from the desktop. In the browser you can build it with the HTML Drag and Drop API or with pointer events.

## 2: What is the HTML Drag and Drop API?

It is a set of built-in DOM events and a `DataTransfer` object that the browser gives you for native drag operations. The browser shows the drag preview and the cursor for you. You listen to events such as `dragstart`, `dragover` and `drop` on the elements involved and decide what happens. It works with mouse input on desktop browsers and does not work on most touch devices.

## 3: Which attribute makes an element draggable in HTML?

Add `draggable="true"` to the element. Images and links (`<a href>`) are draggable by default, and text selections are draggable too. Setting `draggable="false"` turns off dragging for an element.

```html
<li draggable="true" data-id="42">Write the report</li>
```

## 4: Which events fire on the element being dragged?

The source element gets `dragstart` when the drag begins, `drag` repeatedly while it moves, and `dragend` when the operation finishes, whether the item was dropped or the drag was cancelled. The `dragend` event is the place to clean up classes and state.

## 5: Which events fire on a drop target?

The drop target gets `dragenter` when the pointer first enters it, `dragover` continuously while the pointer is over it, `dragleave` when it leaves, and `drop` when the user releases the item on it. Only `dragover` needs special handling, because the browser refuses to drop unless that event is cancelled.

## 6: Why do you call preventDefault in a dragover handler?

By default, a drop target does not accept drops. Calling `event.preventDefault()` in `dragover` tells the browser that this element accepts the drop, so the `drop` event will fire. Without it, `drop` never fires and the drop is ignored.

```js
dropZone.addEventListener("dragover", (event) => {
  event.preventDefault();
  event.dataTransfer.dropEffect = "move";
});

dropZone.addEventListener("drop", (event) => {
  event.preventDefault();
  console.log("Dropped");
});
```

## 7: What is the DataTransfer object?

`DataTransfer` is the object attached to drag events as `event.dataTransfer`. It carries the data being dragged, the list of types it holds, the files (if any), and the `dropEffect` and `effectAllowed` settings that control the cursor and the allowed operation. It is how the source and the target pass information to each other.

## 8: How do you store and read data with setData and getData?

In `dragstart`, call `event.dataTransfer.setData(type, value)` with a MIME type and a string. In `drop`, call `event.dataTransfer.getData(type)` with the same type. Use `text/plain` for simple text, or a custom type when you need structured data.

```js
item.addEventListener("dragstart", (event) => {
  event.dataTransfer.setData("text/plain", item.dataset.id);
});

list.addEventListener("drop", (event) => {
  const id = event.dataTransfer.getData("text/plain");
  console.log("Dropped item", id);
});
```

## 9: What is the difference between dropEffect and effectAllowed?

`effectAllowed` is set on the source during `dragstart` and lists the operations the source permits, such as `copy` or `move`. `dropEffect` is set on the target during `dragover` and picks one operation from the allowed list. The browser uses `dropEffect` to choose the cursor, and if the two do not match, the drop is rejected.

## 10: Which values can effectAllowed take?

The values are `none`, `copy`, `copyLink`, `copyMove`, `link`, `linkMove`, `move`, `all` and `uninitialized`. The default is `uninitialized`, which means all operations are allowed. Setting `effectAllowed = 'move'` in `dragstart` means a target that sets `dropEffect = 'copy'` will not accept the drop.

## 11: Why does dragleave fire when the pointer moves over a child element?

The drag events bubble, so when the pointer moves from a parent drop zone onto one of its children, the parent gets `dragleave` and then the child gets `dragenter`. If you toggle a highlight class on `dragenter` and remove it on `dragleave`, the highlight flickers. A common fix is to count nested enter and leave events, or to check whether the element the pointer moved to is still inside the zone with `zone.contains(event.target)`.

## 12: What does dataTransfer.types contain?

It is a read-only list of the MIME types that were set on the source, for example `text/plain` or a custom type such as `application/x-task-id`. It is also the only information you can read during `dragover`, because the data itself is hidden until `drop`.

## 13: How do you accept files dragged from the desktop?

Listen for `drop` on the drop zone, call `preventDefault`, and read `event.dataTransfer.files`. That property is a `FileList`, so you can loop over it with `for...of`. Also handle `dragover` with `preventDefault` so the drop is allowed.

```js
zone.addEventListener("drop", (event) => {
  event.preventDefault();
  for (const file of event.dataTransfer.files) {
    console.log(file.name, file.size, file.type);
  }
});
```

## 14: How do you change the image that follows the cursor during a drag?

Call `event.dataTransfer.setDragImage(element, offsetX, offsetY)` in `dragstart`. The element can be an `<img>` or any element in the document, and the offsets set the point of the element that sits under the pointer. The browser may not render an element that is hidden with `display: none`, so keep it visible or use an off-screen element.

```js
card.addEventListener("dragstart", (event) => {
  event.dataTransfer.setDragImage(card, 20, 20);
});
```

## 15: How do you stop an element from being dragged?

Either set `draggable="false"` on it, or call `event.preventDefault()` inside its `dragstart` handler. Calling `preventDefault` in `dragstart` cancels the drag before it starts. This is useful for a button inside a draggable card, because you usually do not want a click on the button to start a drag.

## 16: What is the main problem with the HTML Drag and Drop API on touch screens?

Most mobile browsers do not fire the HTML drag events for touch input, so a native drag started with a finger does nothing. Some newer mobile browsers support it, but the behavior varies. For touch support, teams usually use pointer events or a library that handles touch.

## 17: What is pointer event based drag and drop?

It is a custom drag and drop built on `pointerdown`, `pointermove` and `pointerup`. You track the pointer yourself, move the element with CSS, and find the drop target with hit testing. It works for mouse, pen and touch with one code path, and you control the visuals completely. The cost is that you write more code than with the native API.

## 18: What are the basic steps to build a drag and drop list with the HTML API?

Mark each item with `draggable="true"` and store its id in `dragstart`. On each list item, handle `dragover` with `preventDefault` to allow drops. In `drop`, read the id, find the dragged item and the target position, and move the DOM node or update your array. Clean up any visual classes in `dragend`.

## 19: What do event.clientX and event.clientY give you in drag events?

They give the pointer position in viewport coordinates, in pixels. Drag events have these properties just like mouse events. You can compare them with `getBoundingClientRect()` of a list item to decide whether the drop should go before or after that item.

## 20: What does event.target mean in a drop handler?

It is the element under the pointer at the moment of the drop, which can be a child of the drop zone. To find the drop zone itself, use `event.currentTarget` in a listener attached to the zone, or call `closest()` on the target, for example `event.target.closest('[data-drop-zone]')`.

## 21: What is a drop zone?

A drop zone is any element that accepts dropped items. It handles `dragover` to allow the drop and `drop` to apply the result. A list, a column in a Kanban board, a file upload box and a trash icon can all be drop zones.

## 22: Why should a drop handler check the dropped data before using it?

Drops can carry anything: text from another app, a link, HTML copied from a web page, or a file. Your code cannot assume the type or the content. Check the MIME types in `dataTransfer.types` and validate the value, for example that a dropped ID exists in your list, before you change any state.

## 23: How do mouse events differ from drag events?

Mouse events such as `mousedown`, `mousemove` and `mouseup` fire for every pointer movement, while drag events only fire during a native drag operation. Drag events carry a `dataTransfer` object, and the browser draws the drag preview. You cannot use `mousemove` to detect a native drag, because it does not fire while the drag operation is active.

## 24: What is the purpose of the dragend event?

`dragend` fires on the source element when the drag ends, whether the drop succeeded or was cancelled. Use it to remove dragging classes, reset state and hide placeholders. The `dropEffect` property on the event's `dataTransfer` tells you which operation was performed, or `none` if it was not accepted.

## 25: What is the dropEffect value when the item is released outside any drop zone?

The `dropEffect` is `none`, and no `drop` event fires on any drop target. The `dragend` event still fires on the source. This is how you detect a drag that was cancelled or dropped in an invalid place.

## 26: What is a sortable list?

A sortable list is a list whose items the user can reorder by dragging. The new order is usually saved to state or to a server. Examples are a to-do list, a playlist and the cards in a column of a Kanban board.

## 27: How do you update an array after a drop in a sortable list?

Find the index of the dragged item and the index of the target item, remove the dragged item with `splice`, and insert it at the new index. Then store the new array. Be careful with the index math: after removing an item that comes before the target, the target index shifts by one.

```js
function moveItem(items, fromIndex, toIndex) {
  const next = [...items];
  const [moved] = next.splice(fromIndex, 1);
  next.splice(toIndex, 0, moved);
  return next;
}
```

## 28: What should happen when an item is dropped onto itself?

Nothing should change. A common bug is that the code removes the item and inserts it at the same index, which is harmless, but if the code also triggers a save or an animation, the user sees a pointless update. Check `fromIndex !== toIndex` before you save.

## 29: What does draggable="true" do to text selection?

Setting `draggable="true"` makes the element draggable, which can conflict with selecting text inside it. When a user tries to select text in a draggable element, the browser may start a drag instead. Some teams place a drag handle on a small icon so the rest of the item stays selectable.

## 30: What is the accessibility problem with mouse-only drag and drop?

People who use a keyboard, a screen reader or switch devices cannot pick up and move items with a pointer. If the only way to reorder a list is to drag it, those users cannot reorder it at all. Every drag action needs a keyboard alternative.

## 31: What does WCAG 2.2 say about dragging?

Success criterion 2.5.7 Dragging Movements (level AA) requires that any functionality which uses dragging can also be done with a single pointer action that does not need dragging, such as a click on a button. There is an exception for cases where dragging is essential. Move up and move down buttons are a common way to meet it.

## 32: How do you make a drag and drop list usable from the keyboard?

Make each item focusable with `tabindex="0"`. Pressing Space or Enter picks up the focused item, the arrow keys move it, Space or Enter drops it, and Escape cancels. Announce each move with an `aria-live` region so screen reader users know the new position. The WAI-ARIA Authoring Practices guide describes this pattern.

## 33: What ARIA attributes were used for drag and drop in the past?

The attributes `aria-grabbed` and `aria-dropeffect` were part of ARIA 1.0 for drag and drop. They were removed in ARIA 1.1 because they were confusing and not well supported. Use keyboard interactions, live region announcements and clear labels instead.

## 34: What is a drag handle?

A drag handle is a small element, often an icon with a grip symbol, that starts the drag. Only the handle is draggable, so the rest of the item can still be clicked, selected or used for form input. Drag handles also make it easier to set a clear touch target.

## 35: Does the accept attribute on a file input limit files dropped onto a drop zone?

No. The `accept` attribute only applies to the file picker dialog. Dropped files are not filtered by it, so you need to check `file.type` or the file name extension in your drop handler and reject anything that is not allowed.

```js
const ALLOWED = ["image/png", "image/jpeg"];

function isAllowed(file) {
  return ALLOWED.includes(file.type);
}
```

## 36: How do you read the contents of a dropped file?

Use the `File` methods. `await file.text()` returns a string, `await file.arrayBuffer()` returns binary data, and `file.stream()` returns a readable stream. The older `FileReader` API still works, but the promise based methods are simpler in modern code.

```js
zone.addEventListener("drop", async (event) => {
  event.preventDefault();
  const [file] = event.dataTransfer.files;
  if (file) {
    const text = await file.text();
    console.log(text.length);
  }
});
```

## 37: Why must you add a dragover handler at the window level for file drops?

If a user drops a file outside your drop zone, the browser will open the file and leave your page. To prevent this, call `preventDefault` in `dragover` and `drop` on `window` or `document`. Then only the drop zone handles the drop, and stray drops do nothing.

## 38: What does dataTransfer.items give you?

It is a `DataTransferItemList`. Each item has a `kind` (`string` or `file`) and a `type` (the MIME type). For files, `item.getAsFile()` returns the `File` object. The list is useful when you need to know the type of an item before you read it.

## 39: How often does the dragover event fire?

The browser fires it repeatedly while the pointer is over the element, even when the pointer is not moving. Do not run expensive work on every `dragover`. Update the state only when it changes, for example when the highlighted drop position moves to a different item.

## 40: How do you show a different cursor during a drag?

Set `event.dataTransfer.dropEffect` in `dragover`. The values `copy`, `move` and `link` show different cursors, and `none` shows the "not allowed" cursor. The cursor shown is also tied to `effectAllowed` set on the source.

## 41: How do you add a visual class to the dragged item without breaking the drag preview?

In `dragstart`, you can add a class with a short `setTimeout`, so the browser has already captured the drag preview before the class changes it. Remove the class in `dragend`. Changing the layout of the source inside `dragstart` immediately can make the preview look broken in some browsers.

```js
item.addEventListener("dragstart", (event) => {
  event.dataTransfer.setData("text/plain", item.dataset.id);
  setTimeout(() => item.classList.add("is-dragging"), 0);
});

item.addEventListener("dragend", () => {
  item.classList.remove("is-dragging");
});
```

## 42: What is Sortable.js?

Sortable.js is a small, framework-independent library for sortable lists and grids. It uses the HTML Drag and Drop API on desktop and falls back to touch handling on mobile. You create it with `new Sortable(element, options)`, and options such as `animation` and the `onEnd` callback handle the rest.

```js
import Sortable from "sortablejs";

new Sortable(document.querySelector("#todo"), {
  animation: 150,
  onEnd(event) {
    console.log(event.oldIndex, event.newIndex);
  },
});
```

## 43: When should you use a library instead of writing drag and drop yourself?

Use a library when you need sortable lists across many containers, touch support, keyboard support, auto-scroll and collision detection. Writing all of that yourself is slow and easy to get wrong. For a single drop zone that accepts files, the native API is usually enough.

## 44: What is dnd-kit?

dnd-kit is a toolkit for drag and drop in JavaScript and React. The current React package is `@dnd-kit/react`, which sits on top of `@dnd-kit/dom` and `@dnd-kit/abstract`. It provides a `DragDropProvider` component, the `useDraggable` and `useDroppable` hooks, and sensors for pointer and keyboard input.

## 45: What is Pragmatic drag and drop?

Pragmatic drag and drop is a small, framework-agnostic library from Atlassian, distributed as `@atlaskit/pragmatic-drag-and-drop`. It is built on the native drag events and adds the behavior that the browser API lacks, such as a global monitor, custom drag previews and drop position helpers. Its core functions include `draggable`, `dropTargetForElements` and `monitorForElements`.

## 46: What is the main difference between dnd-kit and Pragmatic drag and drop?

dnd-kit is built around sensors for pointer and keyboard input, and it moves the dragged element with CSS transforms. It ships with sortable and collision helpers and keyboard support. Pragmatic drag and drop builds on the native drag and drop events, so the browser draws the drag preview, and it leaves the visuals and keyboard behavior to your code. It is smaller, but you build more yourself.

## 47: How do you cancel a drag on purpose?

With the native API, the user can press Escape, and the browser fires `dragend` with `dropEffect` set to `none`. In a custom pointer based implementation, you listen for `keydown` with the Escape key, reset the state and remove the drag preview. Either way, the item should go back to its original position.

## 48: What happens when you drag text onto a text input?

The browser inserts the dragged text at the drop position in the input, without any code from you. This is why a text input can accept drops out of the box. If you want to control the value, handle `drop` on the input and call `preventDefault` so the browser does not insert the text.

## 49: What is a drop placeholder?

A drop placeholder is a visual marker that shows where the dragged item will land, such as a gap in the list or a line between two items. Sortable lists usually show a placeholder while the drag is in progress, so the user can see the new position before dropping.

## 50: Why does getData sometimes return an empty string in a drop handler?

Because `getData` only returns data for the types that were set during `dragstart`. If you read a type that was never set, you get an empty string. Use the same type string on both sides, and prefer a custom type such as `application/x-task-id` for structured IDs.

# Moderate Questions (51-100)

## 51: How do you build drag and drop with pointer events?

Listen for `pointerdown` on the handle, call `setPointerCapture` so the element keeps receiving pointer events even when the pointer leaves it, then move the element on each `pointermove` and finish on `pointerup`. Use a `transform` for the movement. Hit testing against the drop targets happens on each move, and the drop runs on `pointerup`.

```js
handle.addEventListener("pointerdown", (event) => {
  handle.setPointerCapture(event.pointerId);
  dragging = { startX: event.clientX, startY: event.clientY };
});

handle.addEventListener("pointermove", (event) => {
  if (!dragging) return;
  const dx = event.clientX - dragging.startX;
  const dy = event.clientY - dragging.startY;
  card.style.transform = `translate(${dx}px, ${dy}px)`;
});

handle.addEventListener("pointerup", (event) => {
  handle.releasePointerCapture(event.pointerId);
  dragging = null;
  // find the drop target and update the state here
});
```

## 52: What does setPointerCapture do?

It sends all later pointer events for that `pointerId` to the element that captured it, even if the pointer moves outside the element. This is what keeps a drag working when a user moves the finger or mouse quickly and leaves the handle. The capture is released automatically on `pointerup` or `pointercancel`, and you can call `releasePointerCapture` yourself.

## 53: Why do you set touch-action to none on a drag handle?

On touch screens, the browser uses a touch movement to scroll the page. If the handle does not stop that, the page scrolls and the browser sends `pointercancel`, so the drag never starts. Setting `touch-action: none` on the handle tells the browser that the element handles its own touch gestures. The cost is that the user cannot scroll the page by swiping on that handle.

```css
.drag-handle {
  touch-action: none;
  cursor: grab;
}
```

## 54: How do pointer events handle mouse, pen and touch?

Pointer events give one event model for all input types. The `pointerType` property tells you whether the input is `mouse`, `pen` or `touch`. You write one set of handlers and it works for all of them, which is the main reason to choose pointer events over the HTML drag API for touch-friendly UIs.

## 55: How do you avoid conflicts between dragging and scrolling on touch screens?

You can require a small movement or a short press before the drag starts. Ignore `pointermove` until the pointer has moved a few pixels, or use a long press on a handle. Until the drag starts, do not call `preventDefault` or set `touch-action: none`, so the page can still scroll.

## 56: What is an activation constraint?

It is a rule that decides when a drag starts. Common constraints are a distance threshold (the pointer must move a set number of pixels), a delay (the pointer must be held for a set time) or both. dnd-kit calls these activation constraints on its sensors, and you can write the same logic by hand for pointer based drag.

## 57: How do you auto-scroll a container while dragging near its edge?

Check the pointer position against the container's edges on each `pointermove`. If the pointer is close to the top or bottom edge, scroll the container by a small amount. Use `requestAnimationFrame` to run the scroll loop, and stop it when the drag ends. Many libraries provide auto-scroll as a built-in feature.

## 58: How do you decide whether a drop goes before or after an item?

Compare the pointer position to the middle of the item's bounding box. Use `element.getBoundingClientRect()` and check whether the pointer is above or below the midpoint for a vertical list, or left or right for a horizontal list. The result tells you whether to insert the dragged item before or after that item.

```js
function getDropPosition(element, clientY) {
  const rect = element.getBoundingClientRect();
  return clientY < rect.top + rect.height / 2 ? "before" : "after";
}
```

## 59: How do you move an item between two separate lists?

Keep the lists in one shared state, for example an object that maps list names to arrays of items. On drop, remove the item from the source list and insert it into the target list at the drop index. With the HTML drag API, store the item ID and the source list name in `dataTransfer`, so the drop handler knows where the item came from.

## 60: How do you use a custom MIME type with DataTransfer?

Pass a type string that you define, such as `application/x-task`. Store a JSON string with `setData` and parse it in `drop`. Custom types keep your data separate from plain text, so a user who drops text from a page does not trigger your logic by accident.

```js
card.addEventListener("dragstart", (event) => {
  event.dataTransfer.setData(
    "application/x-task",
    JSON.stringify({ id: card.dataset.id }),
  );
});
```

## 61: Why is text/plain a poor choice for structured data?

Any application can put text into the drag data, and the browser always adds `text/plain` when you drag selected text. A plain text ID can also be confused with a real string that a user drops. A custom MIME type makes it clear what your app expects, and you can check `types` before you read the data.

## 62: Why can you not read getData during dragover?

The browser puts the drag data store in protected mode during `dragover`. In that mode, you can read `types`, but `getData` returns an empty string and the files list is empty. You can read the data in `drop`. If you need to know the data during `dragover`, check `types` to decide whether to accept the drop.

## 63: Why is dataTransfer.files empty during dragover?

Files are hidden during `dragover` for the same protected mode reason as `getData`. The `types` list includes `Files` when files are being dragged, so you can tell that a file drag is happening and show a highlight. Read the files themselves in `drop`.

## 64: How do you handle a drag from another browser tab or the desktop?

Treat it as an external drop. Handle `dragenter` and `dragover` to show a highlight and call `preventDefault` to allow the drop. In `drop`, read `dataTransfer.files` for files, or `getData('text/uri-list')` and `getData('text/plain')` for links and text. Do not assume the data is from your own app.

## 65: What happens when effectAllowed and dropEffect do not match?

The browser refuses the drop and does not fire `drop`. For example, if the source sets `effectAllowed = 'copy'` and the target sets `dropEffect = 'move'`, nothing happens. The fix is to set both values to compatible operations, or to pick a `dropEffect` that the target knows is allowed.

## 66: How do you let the user switch between copy and move with a modifier key?

In `dragover`, check `event.ctrlKey` or `event.altKey` and set `dropEffect` to `copy` for that case, or `move` otherwise. The source must set `effectAllowed` to a value that allows both, such as `copyMove`. Show the same result in the cursor, so the user sees which action will run.

```js
zone.addEventListener("dragover", (event) => {
  event.preventDefault();
  event.dataTransfer.dropEffect = event.ctrlKey ? "copy" : "move";
});
```

## 67: How do you show a placeholder in a sortable list?

Keep a state value for the current drop index. In `dragover`, compute the index from the pointer position and update the state only when the index changes. Render a gap or line at that index, and keep the original item in the list but hidden or faded. On drop, apply the move and clear the placeholder.

## 68: How do you set a drag image that is centered on the pointer?

Use the offsets in `setDragImage`. If the drag image is 200 pixels wide and 80 pixels tall, `setDragImage(element, 100, 40)` puts the middle of the image under the pointer. You can compute the offsets from the pointer position in `dragstart` minus the element's `getBoundingClientRect()` position.

## 69: Why should you not remove the dragged element from the DOM in dragstart?

In some browsers, removing or moving the source element during `dragstart` ends the drag early or stops `dragend` from firing. Instead, hide it with a class, or move it in `drop` after the drag has finished. If you need to re-render a list during a drag, keep the source node in the DOM until `dragend`.

## 70: What problem do React re-renders cause in native drag and drop?

If React replaces the source DOM node during a drag, the browser loses the source element, and `dragend` may not fire on the old node. The fix is to keep the source element stable, using a stable `key` for each item, and to avoid replacing the whole list while a drag is in progress.

## 71: How do you wire HTML drag and drop in React?

Use the React props `onDragStart`, `onDragOver` and `onDrop`, plus `draggable` on the element. Keep the dragged ID in a `ref` or state, call `event.preventDefault()` in `onDragOver`, and update the array in `onDrop`. Read `event.dataTransfer` inside the handler, since React's synthetic event does not keep the object after the handler returns.

```jsx
function Item({ id, onMove }) {
  return (
    <li
      draggable
      onDragStart={(event) => event.dataTransfer.setData("text/plain", id)}
      onDragOver={(event) => event.preventDefault()}
      onDrop={(event) => {
        event.preventDefault();
        onMove(event.dataTransfer.getData("text/plain"), id);
      }}
    >
      {id}
    </li>
  );
}
```

## 72: What is dnd-kit in a React app?

dnd-kit is a library for drag and drop in React and other frameworks. In the current `@dnd-kit/react` package, you wrap the app or the part that needs drag and drop in a `DragDropProvider`, then use `useDraggable` on the items and `useDroppable` on the zones. The hooks return a `ref` that you attach to the element.

```jsx
import { DragDropProvider, useDraggable, useDroppable } from "@dnd-kit/react";

function Card({ id }) {
  const { ref, isDragging } = useDraggable({ id });
  return (
    <div ref={ref} style={{ opacity: isDragging ? 0.5 : 1 }}>
      {id}
    </div>
  );
}

function Column({ id, children }) {
  const { ref, isDropTarget } = useDroppable({ id });
  return (
    <section ref={ref} data-over={isDropTarget}>
      {children}
    </section>
  );
}

export function Board() {
  return (
    <DragDropProvider>
      <Column id="todo">
        <Card id="task-1" />
      </Column>
    </DragDropProvider>
  );
}
```

## 73: What are sensors in dnd-kit?

Sensors turn raw input into drag events. dnd-kit has a pointer sensor for mouse, pen and touch, and a keyboard sensor for focus based dragging. The provider sets up the default sensors for you, and you can replace them when you need custom activation rules, such as a delay before a touch drag starts.

## 74: What is collision detection in drag and drop?

Collision detection decides which drop target the dragged item is over. Strategies compare the dragged item's rectangle or the pointer position with each target's rectangle. Common strategies in dnd-kit's older `@dnd-kit/core` package were `closestCenter`, `closestCorners` and `pointerWithin`. Pick a strategy that matches the shape of your list or grid.

## 75: What is the Pragmatic drag and drop core package?

It is the framework-agnostic part of `@atlaskit/pragmatic-drag-and-drop`. Its adapter exports `draggable`, `dropTargetForElements` and `monitorForElements`, which you call on DOM elements and which return cleanup functions. The library builds on the native drag events, so it works with the browser drag preview and needs no custom sensors.

## 76: How do you make an element draggable with Pragmatic drag and drop?

Import `draggable` from the adapter and call it with the element. It returns a cleanup function, which you call when the element unmounts. Add `getInitialData` to attach data that the drop target can read.

```js
import { draggable } from "@atlaskit/pragmatic-drag-and-drop/element/adapter";

const cleanup = draggable({
  element: cardEl,
  getInitialData: () => ({ type: "card", id: card.id }),
});

// later, when the card is removed
cleanup();
```

## 77: How do you define a drop target with Pragmatic drag and drop?

Call `dropTargetForElements` with the element and an `onDrop` callback. The callback receives `source` with the data from the dragged item, and `location` with the current drop targets. The function also returns a cleanup function. Use `canDrop` to reject items that the target should not accept.

```js
import { dropTargetForElements } from "@atlaskit/pragmatic-drag-and-drop/element/adapter";

const cleanup = dropTargetForElements({
  element: columnEl,
  canDrop: ({ source }) => source.data.type === "card",
  onDrop: ({ source }) => {
    moveCard(source.data.id, column.id);
  },
});
```

## 78: What does monitorForElements do?

It listens to drag operations across the whole page, not just one element. Use it to handle a drop in one place, for example a reorder that touches several components, or to show a global state while a drag is in progress. Like the other adapter functions, it returns a cleanup function.

```js
import { monitorForElements } from "@atlaskit/pragmatic-drag-and-drop/element/adapter";

const cleanup = monitorForElements({
  onDrop({ source, location }) {
    const target = location.current.dropTargets[0];
    if (!target) return;
    console.log("Dropped", source.data.id, "on", target.data.id);
  },
});
```

## 79: How do you use the closest edge helper in Pragmatic drag and drop?

Attach edge data to the drop target with `attachClosestEdge` from `@atlaskit/pragmatic-drag-and-drop-hitbox/closest-edge`, then read it back with `extractClosestEdge`. The helper reports whether the pointer is closest to the top, bottom, left or right edge of the target, which is what a sortable list needs to decide between inserting before and after an item.

## 80: What does the reorder helper do in Pragmatic drag and drop?

`reorder` from `@atlaskit/pragmatic-drag-and-drop/reorder` takes a list, a start index and a finish index, and returns a new array with the item moved. It is a small helper for the common case of moving an item within one list. Use it in your drop handler after you compute the indexes from the edge data.

## 81: How does Pragmatic drag and drop cancel a drop?

Return `false` from `canDrop` on the drop target. The target then does not highlight and does not run `onDrop` for that item. You can also check the data in `onDrop` and skip the update, but `canDrop` keeps the visual feedback correct as well.

## 82: What is the difference between SortableJS and dnd-kit?

Sortable.js is a drop-in library for sortable lists and grids, configured with options like `group` and `onEnd`, and it works without a framework. dnd-kit is a set of building blocks for React and other frameworks, where you compose providers, hooks and sensors. Sortable.js is quicker to add to an existing page, while dnd-kit gives more control over custom layouts.

## 83: How do you build a Kanban board with drag and drop?

Treat each column as a drop target and each card as a draggable item. Keep the board as data, for example an object that maps column IDs to arrays of card IDs. On drop, remove the card ID from the source column and insert it into the target column at the drop index. Update the state once, then save the change.

## 84: How do you save the new order after a drop?

Send only the change to the server, such as the card ID, the new column and the new position, not the whole list. Update the local state first so the UI feels fast, then send the request. If the request fails, roll back to the previous state and show an error message.

## 85: What is optimistic UI in drag and drop?

It means the UI shows the new order as soon as the drop happens, before the server confirms it. If the server rejects the change, the UI goes back to the old order. This keeps drag and drop responsive, but you must handle the rollback path, or the screen will show an order that was never saved.

## 86: What is fractional indexing and why does it help with sorting?

Fractional indexing gives each item a sort key between two neighbors, such as `"a0"` and `"a1"` with a value in between. Moving an item only changes that item's key, not the keys of all other items. This avoids updating many rows when one item moves, which matters for lists stored in a database.

## 87: How do you test drag and drop with Playwright?

Use `locator.dragTo(target)` for the simple case, which works with the native HTML drag events. For pointer based drag, use `page.mouse` with `down`, `move` and `up`. Move in several steps, because a single jump may not pass the activation distance that your code needs.

```js
const source = page.getByTestId("card-1");
const target = page.getByTestId("column-done");

await source.dragTo(target);
```

## 88: How do you test pointer based drag with Playwright?

Get the bounding box of the source and the target, then press the mouse on the source, move in steps to the target, and release. Steps give your pointer handlers the intermediate `pointermove` events they need. Check the result with an assertion on the list order, not on the visual position.

```js
const from = await source.boundingBox();
const to = await target.boundingBox();

await page.mouse.move(from.x + from.width / 2, from.y + from.height / 2);
await page.mouse.down();
await page.mouse.move(to.x + to.width / 2, to.y + to.height / 2, { steps: 10 });
await page.mouse.up();
```

## 89: How do you test keyboard drag and drop?

Focus the item, press Space to pick it up, press the arrow keys to move it, then press Space or Enter to drop. Assert the final order and check that the live region announces each move. Also test Escape, which should cancel the drag and return the item to its original position.

## 90: How do you announce drag state to screen reader users?

Use an element with `aria-live="assertive"` or `aria-live="polite"` and write a short message on each change, such as "Moved task 2 to position 3 of 5." Keep the messages short and clear. Do not announce every `dragover`, only the moves that change the position.

## 91: What is aria-roledescription and when do you use it in a sortable list?

`aria-roledescription` lets you give an element a custom name that screen readers read after its role, such as "sortable item". It helps users understand what an element does without changing its semantics. Use it as an addition to the correct role and label, not as a replacement.

## 92: What is the WCAG target size requirement for drag handles?

WCAG 2.2 success criterion 2.5.8 Target Size (Minimum) asks for a target of at least 24 by 24 CSS pixels, with some exceptions. A drag handle is a target, so a tiny grip icon with no padding can fail. Add padding around the icon so the clickable area is large enough.

## 93: Why can a link or image inside a draggable item open when the user drags it?

A link or image has its own default behavior. A drag from a link starts a native drag of the link, and a click on the link navigates. If the user presses and moves a little, the browser may treat it as a drag, but if they release without moving, it is a click. Remove the link's default drag behavior with `draggable="false"` or `preventDefault` in `dragstart` when the link is part of a draggable card.

## 94: How do you handle drag and drop on nested drop zones?

Drop events bubble from the innermost element to its parents. Check the innermost target in `drop` with `event.target.closest(...)` and call `event.stopPropagation()` if a parent should not also handle the drop. In Pragmatic drag and drop, the `location.current.dropTargets` list is ordered from the innermost target outward, so you can pick the first one that fits.

## 95: How do you select several items and drag them together?

Keep a set of selected IDs in state. When the user starts dragging a selected item, send all selected IDs with the drag data, and when the user starts dragging an unselected item, clear the selection and drag only that item. On drop, move all of the IDs in the order they appear in the list.

## 96: How do you upload files dropped on a page with a progress bar?

The `fetch` API does not report upload progress. Use `XMLHttpRequest` and listen to `xhr.upload.onprogress`, or use a library that wraps it. Send a `FormData` object with each file, and use an `AbortController` to let the user cancel. Update the progress UI from the event, not from the drop handler.

## 97: How do you keep dragover handling fast on long lists?

Do the minimum work in `dragover`. Measure the rectangles of the items once at `dragstart`, cache them, and compare the pointer position with the cached values. Update state only when the drop index changes, and throttle expensive visual updates with `requestAnimationFrame`.

## 98: How do CSS transforms on a parent affect drop positions?

A `transform` on an ancestor changes the coordinates that `getBoundingClientRect` returns, and it can also change the coordinate space for pointer events. If you compute offsets from a scaled or rotated container, the calculated position may be wrong. Read positions relative to the same container and divide by the scale factor when the container is zoomed.

## 99: How do you stop text from being selected while dragging with a pointer?

Set `user-select: none` on the draggable element during the drag, or call `preventDefault` on `pointerdown` for the handle only. Do not call `preventDefault` on the whole item, because that stops clicks and focus. Remove the style when the drag ends.

## 100: What is a common memory leak in drag and drop code?

Listeners are added in `dragstart` or on each render and never removed. Over time the page keeps old handlers, and they run for elements that no longer exist. Remove listeners in `dragend`, or use the cleanup functions from libraries like Pragmatic drag and drop, and prefer event delegation on a parent element for lists with many items.

# Advanced Questions (101-150)

## 101: How does the HTML drag data store work in terms of protected mode?

The browser gives the drag data store one of three modes. In read-write mode, which is used in `dragstart`, you can set and read data. In read-only mode, used in `drop` and `dragend`, you can read data but not change it. In protected mode, used in `dragenter` and `dragover`, you can only see the list of types and the drop effect settings. This design stops a page from reading the data of a drag that started somewhere else while the user is still moving the pointer.

## 102: How does a native drag session interact with the operating system?

When a native drag starts, the browser hands the data to the operating system's drag system, which keeps the drag going even if the pointer leaves the window. The OS shows the drag image and reports where the pointer is. Drops from other apps, such as files from the desktop or text from a document, arrive through the same path. This is why native drag can carry data between applications, while pointer based drag only works inside the page.

## 103: How would you design a headless drag and drop engine?

Split the code into three parts: input sensors that turn pointer or keyboard input into intents, a state machine that tracks idle, dragging, over a target and dropping, and a registry of draggable items and drop targets with their rectangles. The rendering layer reads state and draws the result. This split makes it possible to test the logic without a browser and to support both pointer and keyboard input with the same rules.

## 104: How do you keep hit testing fast during a drag?

Measure all the drop target rectangles at the start of the drag and store them. Compare the pointer position with the stored rectangles on each move. Use `document.elementFromPoint` only when the pointer is over an element that is not in the registry, because it forces the browser to do hit testing and can cause layout work. Re-measure only when the list changes or scrolls.

## 105: What are the trade-offs between rectangle checks and elementFromPoint?

Rectangle checks are cheap, predictable and work with your own data model, but they need you to keep the rectangles up to date. `elementFromPoint` is always accurate for what is under the pointer, but it is more expensive, it can return overlay elements that should be ignored, and it does not work for elements that are clipped or hidden by `pointer-events: none`. Most production code uses rectangles for lists and grids and falls back to hit testing for complex layouts.

## 106: Why should drag animations use transform instead of top and left?

Changing `top` and `left` triggers layout for the element and the elements around it. Changing `transform` only triggers compositing, and browsers can run it on the GPU. Smooth drag and drop depends on this, so the dragged item moves with `transform: translate()` and the list shifts with transforms too.

## 107: How does the FLIP technique help with reordering animations?

FLIP stands for First, Last, Invert, Play. You record each item's position before the DOM change, make the change, measure the new position, then apply a transform that moves the item back to its old position and animate that transform to zero. The result is a smooth movement from the old place to the new one, without animating layout properties.

## 108: How does the View Transitions API compare with FLIP for reordering?

The View Transitions API can animate DOM changes with `document.startViewTransition()`, and elements with matching `view-transition-name` values animate between their old and new positions. It needs less manual code than FLIP, but you must give each item a unique name and it is a newer browser feature. FLIP works in any browser and gives you direct control over timing.

## 109: How would you design a sortable list that several users edit at the same time?

Use stable IDs and fractional ordering keys, so each move changes one item's key and not every item's index. Send the move as an operation to the server, and let the server decide the final order when two users move items at the same time. The client shows an optimistic order, then reconciles it with the server's state when updates arrive. For strong consistency, use a CRDT or an operation log, although that adds real complexity.

## 110: How do you reconcile an optimistic drop with a server update that arrives later?

Keep the pending operations in a queue with IDs. When the server confirms an operation, remove it from the queue. When a server update arrives for another user's change, apply it to the base state, then replay the pending operations on top. This keeps the local drag result stable while other changes come in.

## 111: How do you handle a failed drop in a multi-step update?

Store the state before the drag, the operation that was applied and the inverse operation. If the request fails, apply the inverse operation or restore the saved state, then show an error. For a drop that changes several records, use a single server endpoint that applies all changes in one transaction, so the server never stores half of a move.

## 112: How would you implement undo for drag and drop?

Record each drop as a command with the item ID, the old position and the new position. Undo applies the reverse command, and redo applies the forward command again. Keep the history in a stack with a limit, and clear the redo stack when a new drop happens. Send the undo as a normal update to the server, not as a special case.

## 113: How does dnd-kit's sensor architecture separate input from behavior?

Sensors listen for raw input such as pointer and key events, and they decide when a drag has started by applying activation constraints. Once started, the drag manager tracks the position, runs collision detection and dispatches events to the provider. Your components only respond to these events and to hook state, so the input method can change without changing the item code.

## 114: What are modifiers in drag and drop libraries?

A modifier is a function that changes the drag position before it is applied, for example to lock movement to one axis, snap to a grid or keep the item inside a container. Modifiers take the current coordinates and return new ones. Keeping them as pure functions makes them easy to test and combine.

## 115: How would you implement keyboard drag and drop that matches the WAI-ARIA pattern?

Make each item focusable. Space or Enter picks up the focused item and marks it as grabbed. Arrow keys move it one position, with a message in a live region after each move. Space or Enter drops the item at its new position, and Escape restores the original order. Move focus to the moved item after the drop, so the user knows where it is.

## 116: How do you support mouse and keyboard in the same drag state machine?

Use one set of actions, such as `start`, `move`, `drop` and `cancel`, and let each input method send those actions. The pointer handler converts pointer positions into a target index, and the keyboard handler converts arrow key presses into the same index changes. The state machine and the rendering code stay the same for both.

## 117: How do you automate accessibility checks for drag and drop?

Run an automated checker such as axe on the list in its resting state, which catches missing labels and roles. Then write keyboard tests that pick up, move and drop items, and check the final order and the live region text. Automated tools cannot judge whether a drag interaction is understandable, so add manual testing with a screen reader for the main flows.

## 118: How do you handle drag and drop in right-to-left layouts?

Use logical directions in your code. In an RTL horizontal list, the first item is on the right, so the left and right arrow keys should map to the opposite of what they do in LTR. Use `getBoundingClientRect` for positions, which already accounts for direction, and check the `dir` attribute on the container before you map keys to index changes.

## 119: A Kanban board with 10,000 cards is slow to drag. How do you find and fix the cause?

Start with the browser Performance panel to see whether the time goes to scripting, style recalculation, layout or painting. Common causes are re-rendering every card on each `dragover`, reading layout properties in a loop and repainting the whole board. Fix it by virtualizing the list, caching rectangles at drag start, moving only the dragged element with `transform` and isolating the column layout with CSS `contain`.

## 120: A drop works in Chrome but not in Firefox. What do you check?

First check that `dragover` calls `preventDefault` and that `dragstart` calls `setData`, since Firefox does not start a native drag without some data set. Check that `effectAllowed` and `dropEffect` are compatible. Look for code that removes the source element in `dragstart`, and check for any code that uses `getData` during `dragover`, which returns an empty string in both browsers.

## 121: Files can be dropped on desktop but a mobile user cannot upload them. What do you suggest?

Touch devices generally do not let users drag files from the file manager onto a web page, so a drop zone is not reliable there. Keep the drop zone for desktop, and add a visible file input button that opens the system picker, which works on phones. Use the `accept` attribute on the input, and validate files on the client and the server.

## 122: What security risks come with drop handlers?

A drop can carry HTML, text, a URL or files from any source, so the handler must not trust it. Do not insert dropped HTML with `innerHTML`, because it can run script. Validate file types and sizes, since a file's `type` comes from the browser and can be wrong. Check that dropped IDs match records the user can access on the server, not just in the client.

## 123: Why should you sanitize dropped HTML before showing it?

The `text/html` data from a drop can include scripts, event handler attributes and unsafe links. Insert it only after sanitizing it with a library such as DOMPurify, or insert it as text with `textContent`. A safer default is to use the `text/plain` value and skip HTML entirely unless you have a clear need for formatting.

## 124: What does the text/uri-list type contain?

`text/uri-list` holds one or more URLs, one per line, and browsers use it when a user drags a link or a URL from the address bar. Lines that start with `#` are comments. Validate the URL scheme with `new URL()` before you load or store it, because a dropped `javascript:` URL should never run in your page.

## 125: How do you measure drag performance in production?

Use the Long Animation Frames API, which you can observe with `PerformanceObserver` and the entry type `long-animation-frame` in Chromium browsers. Measure the time between `dragstart` and the first visual update, and record the frame time during `dragover`. Send these numbers to your analytics, and check them by device class, since low-end phones behave very differently from desktops.

## 126: How do you handle drag and drop inside a shadow DOM?

Event targets are retargeted to the shadow host when a listener is outside the shadow tree, so `event.target` may point to the host instead of the element you need. Use `event.composedPath()` inside the listener to find the real element inside the shadow tree. This lets you attach one listener on the host instead of one on every element inside it.

## 127: How do you design drag and drop for a tree with nested levels?

Each drop needs three outcomes: before the target, after the target, or inside the target as a child. Use the pointer position inside the target row to choose between the top third, middle third and bottom third. Calculate the new depth from the target, store the parent ID and the position, and block drops where the item would become its own descendant.

## 128: How do you decide whether a drop goes before, after or inside an item in a generic list?

Divide the item's rectangle into zones and use the pointer position to choose one. For a list, the top and bottom halves give before and after. For a tree or board, a middle zone can mean "inside". Store the choice as an edge or a position value, and show the matching indicator while the pointer is over the item.

## 129: What does setCustomNativeDragPreview do in Pragmatic drag and drop?

It is a helper from `@atlaskit/pragmatic-drag-and-drop/element/set-custom-native-drag-preview` that lets you use your own element as the native drag preview. You call it in `onGenerateDragPreview`, which is a callback of `draggable`. The helper also gives you control over the offset, so the preview lines up with the pointer.

## 130: How do you keep drag and drop working inside a virtualized list?

Virtualization renders only the visible items, so the drop target for an item out of view does not exist in the DOM. Use the index from the virtualizer to compute target positions, and scroll the list when the pointer gets close to its edge. Give each item a stable key that comes from your data, not from its position, so the item keeps its identity when it scrolls out and back in.

## 131: How do you handle a drop into a collapsed group that is not rendered yet?

Expand the group when the pointer hovers over its header for a short time, such as 500 milliseconds. Cancel the timer when the pointer leaves the header. Once the group is open, its items become drop targets and the drop works as normal.

## 132: How do you compare native HTML drag and drop, pointer based drag and drop, and a library?

Native drag and drop is simple, cheap to build for desktop files and text, and gives the browser preview for free, but it is weak on touch and gives you little control over the visuals. Pointer based code works on all input types and gives full control, but you build the hit testing, scrolling and accessibility yourself. A library like dnd-kit or Pragmatic drag and drop gives you the common parts with tested edge cases, and you pay with an extra dependency and a learning curve.

## 133: Why does the drag preview look different in each browser?

The native preview is drawn by the browser and the operating system, so its size, shadow and opacity depend on the platform. A custom preview element may be rendered at a different scale on high-density screens. Test the preview on each target browser, and use `setDragImage` or the library's preview helper to control what appears.

## 134: How do you handle a drag between iframes?

Native drag and drop generally works across frames, since the browser handles the drag session and the drop goes to whichever element is under the pointer. Pointer based code does not: pointer events stop at the iframe boundary, so the outer page does not see the pointer move inside the frame. If you need pointer based drag across iframes, use a message channel and forward pointer coordinates through `postMessage`.

## 135: How do you use React 18 concurrent updates during a drag?

Updates from `dragover` can be batched or deferred, which can make the placeholder lag behind the pointer. Use `useTransition` or `startTransition` for non-urgent updates, such as a list reorder preview, and keep the drag indicator in a direct update. For the drop itself, apply the final state in one update, so the list does not show two orders in a row.

## 136: Where should keyboard focus go after a keyboard drop?

Focus should stay on the moved item in its new position. If the item is re-rendered with a new DOM node, the focus is lost, so restore it by ID after the update. Announce the new position in a live region, so the user knows the move worked.

## 137: How would you build drag and drop for a grid or a table with two dimensions?

Compute the target from both the row and the column, using the pointer position inside a cell grid. For a table, a row move and a column move are separate operations, and the drop handler needs both indexes. Cache the cell rectangles when the drag starts, and show the target cell with an outline, not only a line.

## 138: How do you test drag and drop that uses the Pragmatic monitor pattern?

Use an end-to-end test for the full flow with the mouse steps shown in Playwright. For unit tests, call the `onDrop` callback with a fake `source` and `location` object that has the same shape, and check that your state update runs. This tests your logic without depending on the browser's drag events.

## 139: How do you validate drop payloads received from a different tab or another app?

Parse the payload with a schema validator, such as Zod, in the drop handler. Reject payloads that do not match the expected shape, and check that the referenced IDs exist and that the user has permission to move them. Treat the data as untrusted input, the same way you would treat a request body.

## 140: What is a drop indicator, and how do you design a good one?

A drop indicator shows where the item will land. A line between items works for lists, a highlighted outline works for a container, and a dashed outline works for a placeholder slot. Make the indicator high contrast and visible to people with low vision, and do not rely on color alone, since the line position also tells the user where the drop goes.

## 141: How do you handle drag and drop inside a page that is zoomed or scaled?

The pointer deltas are in screen pixels, but the element moves in CSS pixels inside the scaled container. Divide the delta by the scale factor before you apply the transform. For a page zoom, the browser handles most of the math, but a custom `transform: scale()` on a parent needs explicit correction.

## 142: How do you handle pointer events on iOS Safari?

Pointer events are supported in current iOS versions, but you must set `touch-action` on the handle, or Safari will scroll the page. Also check that `pointercancel` is handled, since Safari may send it when it decides to scroll. Test on a real device, because simulators do not show all touch behavior.

## 143: How would you build a sortable grid where the item order follows the cell the pointer is over?

Calculate the column and row from the pointer position relative to the grid's top left corner, using the cell width and height. Convert the cell into a flat index, and clamp it to the number of items. Move the item to that index on each change, and keep the placeholder in the grid so the layout does not jump.

## 144: How do you prevent layout shift when the dragged item leaves the list?

Keep the space for the dragged item in the list by leaving a placeholder with the same size. Hiding the item with `display: none` removes its space and shifts the list under the pointer. Use `visibility: hidden` or a placeholder element instead.

## 145: How do you add a drop target that only accepts certain items?

Check the item's type or data in the drop target's acceptance function, such as `canDrop` in Pragmatic drag and drop. Show the target as disabled when the item is not accepted, and do not highlight it. Also check the type again in the drop handler, since the state may have changed since the drag began.

## 146: How do you auto-expand a region during a drag when the pointer is near its edge in a long page?

Combine auto-scroll with a hover timer. When the pointer is in the edge zone of a scroll container, scroll on each frame using `requestAnimationFrame`. Stop the scroll when the pointer leaves the zone or the drag ends. Keep the scroll speed proportional to the distance from the edge, so it feels smooth.

## 147: How do you design drag and drop so a non-drag alternative is always available?

Provide buttons or menu actions for move up, move down, move to another column and move to a position, and connect them to the same state update as the drop. Pick the keyboard flow and the button flow as the main alternatives, and test them with the same test suite as the drag flow. This meets the WCAG 2.5.7 requirement and also helps users who have trouble with precise drags.

## 148: How do you separate drag and drop logic from rendering in a React component tree?

Put the list state and the drop rules in a hook or a store, and keep the draggable and droppable components as thin wrappers. Expose functions like `moveItem(id, toIndex)` and `canDrop(item, target)`. This keeps the rules testable, and it lets you swap the input method later without changing the business logic.

## 149: Walk through what happens from pointer release to the UI update in a monitor based drag and drop.

When the user releases the item, the browser fires the native drop event on the element under the pointer. The library checks `canDrop` for that target, then calls `onDrop` on the drop target and on each monitor, with the source data and the location. Your handler computes the new order and calls the state update. React then re-renders the list, the cleanup functions run for elements that were removed, and the placeholder is cleared.

## 150: How would you build a robust file uploader with drag and drop, progress, cancel and retry?

Handle `dragenter`, `dragover` and `drop` on the zone and on `window` to avoid stray drops. Validate type and size on the client, then add each file to a list with its own state. Upload each file with `XMLHttpRequest` for progress, and keep an `AbortController` or the XHR object so the user can cancel. Retry failed uploads with a limit and a delay, and keep the file in the list until the server confirms it, so the user can see what happened.
