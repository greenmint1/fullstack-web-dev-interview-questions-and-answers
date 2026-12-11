# dnd kit Interview Questions and Answers

_Last updated: December 11, 2026_

This file has 150 dnd kit interview questions with answers: 50 easy, 50 moderate and 50 advanced. The answers target @dnd-kit/core 6.3.x, the main API, with React function components and hooks. Where the newer @dnd-kit/react (0.5.x) API differs, the answer says so and labels the code as using that API.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is dnd kit?](#1-what-is-dnd-kit)
- [2: What packages make up dnd kit?](#2-what-packages-make-up-dnd-kit)
- [3: How do you install dnd kit for a React project?](#3-how-do-you-install-dnd-kit-for-a-react-project)
- [4: What is DndContext?](#4-what-is-dndcontext)
- [5: How do you make an element draggable?](#5-how-do-you-make-an-element-draggable)
- [6: What do the listeners and attributes returned by useDraggable do?](#6-what-do-the-listeners-and-attributes-returned-by-usedraggable-do)
- [7: What does the transform value from useDraggable contain?](#7-what-does-the-transform-value-from-usedraggable-contain)
- [8: How do you create a drop target?](#8-how-do-you-create-a-drop-target)
- [9: How do you know when a draggable is hovering over a droppable?](#9-how-do-you-know-when-a-draggable-is-hovering-over-a-droppable)
- [10: How do you read the result of a drop?](#10-how-do-you-read-the-result-of-a-drop)
- [11: What is inside the onDragEnd event object?](#11-what-is-inside-the-ondragend-event-object)
- [12: Why must draggable and droppable ids be unique?](#12-why-must-draggable-and-droppable-ids-be-unique)
- [13: What is the data prop on useDraggable and useDroppable for?](#13-what-is-the-data-prop-on-usedraggable-and-usedroppable-for)
- [14: What happens when a drag is cancelled with the Escape key?](#14-what-happens-when-a-drag-is-cancelled-with-the-escape-key)
- [15: What is DragOverlay used for?](#15-what-is-dragoverlay-used-for)
- [16: Why does DragOverlay show a copy of the item instead of moving the original?](#16-why-does-dragoverlay-show-a-copy-of-the-item-instead-of-moving-the-original)
- [17: What is the difference between onDragStart and onDragMove?](#17-what-is-the-difference-between-ondragstart-and-ondragmove)
- [18: What does onDragOver do?](#18-what-does-ondragover-do)
- [19: What does the disabled option do on useDraggable and useDroppable?](#19-what-does-the-disabled-option-do-on-usedraggable-and-usedroppable)
- [20: What does isDragging mean?](#20-what-does-isdragging-mean)
- [21: What is a drag handle, and how do you build one?](#21-what-is-a-drag-handle-and-how-do-you-build-one)
- [22: Why do touch devices need touch-action set on a draggable?](#22-why-do-touch-devices-need-touch-action-set-on-a-draggable)
- [23: What are sensors in dnd kit?](#23-what-are-sensors-in-dnd-kit)
- [24: What is PointerSensor and why is it the usual choice?](#24-what-is-pointersensor-and-why-is-it-the-usual-choice)
- [25: When would you use MouseSensor or TouchSensor instead of PointerSensor?](#25-when-would-you-use-mousesensor-or-touchsensor-instead-of-pointersensor)
- [26: What is KeyboardSensor?](#26-what-is-keyboardsensor)
- [27: How do you register sensors?](#27-how-do-you-register-sensors)
- [28: What is an activation constraint?](#28-what-is-an-activation-constraint)
- [29: What does the distance activation constraint do?](#29-what-does-the-distance-activation-constraint-do)
- [30: What does the delay activation constraint do?](#30-what-does-the-delay-activation-constraint-do)
- [31: What collision detection does DndContext use by default?](#31-what-collision-detection-does-dndcontext-use-by-default)
- [32: What does closestCenter do?](#32-what-does-closestcenter-do)
- [33: What is a modifier?](#33-what-is-a-modifier)
- [34: What does restrictToVerticalAxis do?](#34-what-does-restricttoverticalaxis-do)
- [35: What is SortableContext?](#35-what-is-sortablecontext)
- [36: What is useSortable?](#36-what-is-usesortable)
- [37: What is arrayMove?](#37-what-is-arraymove)
- [38: What is verticalListSortingStrategy?](#38-what-is-verticallistsortingstrategy)
- [39: Why must the items prop of SortableContext match the rendered order?](#39-why-must-the-items-prop-of-sortablecontext-match-the-rendered-order)
- [40: What is dropAnimation on DragOverlay?](#40-what-is-dropanimation-on-dragoverlay)
- [41: What does the active object contain?](#41-what-does-the-active-object-contain)
- [42: How do useDraggable and useSortable differ?](#42-how-do-usedraggable-and-usesortable-differ)
- [43: What is the transition value returned by useSortable?](#43-what-is-the-transition-value-returned-by-usesortable)
- [44: What does screenReaderInstructions do?](#44-what-does-screenreaderinstructions-do)
- [45: What is the index value returned by useSortable?](#45-what-is-the-index-value-returned-by-usesortable)
- [46: What does autoScroll do by default?](#46-what-does-autoscroll-do-by-default)
- [47: What is the over object when nothing is under the pointer?](#47-what-is-the-over-object-when-nothing-is-under-the-pointer)
- [48: What is the id prop of DndContext used for?](#48-what-is-the-id-prop-of-dndcontext-used-for)
- [49: How do you update React state after a sortable drop?](#49-how-do-you-update-react-state-after-a-sortable-drop)
- [50: What does event.canceled mean in the newer @dnd-kit/react API?](#50-what-does-eventcanceled-mean-in-the-newer-dnd-kitreact-api)

### Moderate Questions (51-100)

- [51: How do you build a kanban board with several columns?](#51-how-do-you-build-a-kanban-board-with-several-columns)
- [52: How do you find which column a card belongs to?](#52-how-do-you-find-which-column-a-card-belongs-to)
- [53: What is onDragOver used for in a multi-container board?](#53-what-is-ondragover-used-for-in-a-multi-container-board)
- [54: How should onDragEnd differ from onDragOver in a kanban board?](#54-how-should-ondragend-differ-from-ondragover-in-a-kanban-board)
- [55: How do you move an item between two SortableContext groups?](#55-how-do-you-move-an-item-between-two-sortablecontext-groups)
- [56: What does rectSortingStrategy do?](#56-what-does-rectsortingstrategy-do)
- [57: What is rectSwappingStrategy?](#57-what-is-rectswappingstrategy)
- [58: What is horizontalListSortingStrategy?](#58-what-is-horizontallistsortingstrategy)
- [59: What does the pointerWithin collision algorithm do?](#59-what-does-the-pointerwithin-collision-algorithm-do)
- [60: When do you use closestCorners?](#60-when-do-you-use-closestcorners)
- [61: What is rectIntersection?](#61-what-is-rectintersection)
- [62: What is getFirstCollision?](#62-what-is-getfirstcollision)
- [63: How do you write a custom collision detection algorithm?](#63-how-do-you-write-a-custom-collision-detection-algorithm)
- [64: What does restrictToParentElement do?](#64-what-does-restricttoparentelement-do)
- [65: What does restrictToWindowEdges do?](#65-what-does-restricttowindowedges-do)
- [66: What does snapCenterToCursor do?](#66-what-does-snapcentertocursor-do)
- [67: What is createSnapModifier?](#67-what-is-createsnapmodifier)
- [68: How do you combine several modifiers?](#68-how-do-you-combine-several-modifiers)
- [69: What arguments does a modifier receive?](#69-what-arguments-does-a-modifier-receive)
- [70: How do you write a custom modifier?](#70-how-do-you-write-a-custom-modifier)
- [71: What does restrictToFirstScrollableAncestor do?](#71-what-does-restricttofirstscrollableancestor-do)
- [72: How do you disable dragging for one sortable item?](#72-how-do-you-disable-dragging-for-one-sortable-item)
- [73: How do you pass extra data to a sortable item?](#73-how-do-you-pass-extra-data-to-a-sortable-item)
- [74: What does animateLayoutChanges do on useSortable?](#74-what-does-animatelayoutchanges-do-on-usesortable)
- [75: How do you handle a drop into an empty column?](#75-how-do-you-handle-a-drop-into-an-empty-column)
- [76: How do you render a DragOverlay for a sortable list?](#76-how-do-you-render-a-dragoverlay-for-a-sortable-list)
- [77: How do you stop a drag from starting on an input or button inside a card?](#77-how-do-you-stop-a-drag-from-starting-on-an-input-or-button-inside-a-card)
- [78: How do you write a custom sensor?](#78-how-do-you-write-a-custom-sensor)
- [79: What should you watch for when using TouchSensor on iOS Safari?](#79-what-should-you-watch-for-when-using-touchsensor-on-ios-safari)
- [80: How do you change how the KeyboardSensor moves an item?](#80-how-do-you-change-how-the-keyboardsensor-moves-an-item)
- [81: How do you add custom announcements for screen readers?](#81-how-do-you-add-custom-announcements-for-screen-readers)
- [82: How do you translate announcements and screen reader instructions?](#82-how-do-you-translate-announcements-and-screen-reader-instructions)
- [83: What does restoreFocus do in the accessibility options?](#83-what-does-restorefocus-do-in-the-accessibility-options)
- [84: What does the accessibility container option control?](#84-what-does-the-accessibility-container-option-control)
- [85: How do you show a visual drop indicator for keyboard users?](#85-how-do-you-show-a-visual-drop-indicator-for-keyboard-users)
- [86: What is useDndMonitor?](#86-what-is-usedndmonitor)
- [87: What does useDndContext return?](#87-what-does-usedndcontext-return)
- [88: How do you throttle onDragMove?](#88-how-do-you-throttle-ondragmove)
- [89: How do you change the role or description that assistive tech reads for a draggable?](#89-how-do-you-change-the-role-or-description-that-assistive-tech-reads-for-a-draggable)
- [90: How do you reject a drop from a particular item?](#90-how-do-you-reject-a-drop-from-a-particular-item)
- [91: How do you prevent items from moving between two containers?](#91-how-do-you-prevent-items-from-moving-between-two-containers)
- [92: How do you use a sortable list inside a scrollable panel?](#92-how-do-you-use-a-sortable-list-inside-a-scrollable-panel)
- [93: Can you have more than one DndContext on the same page?](#93-can-you-have-more-than-one-dndcontext-on-the-same-page)
- [94: How do you render DragOverlay inside a portal?](#94-how-do-you-render-dragoverlay-inside-a-portal)
- [95: Can you drag an item from one DndContext into another?](#95-can-you-drag-an-item-from-one-dndcontext-into-another)
- [96: How do you build nested sortable lists?](#96-how-do-you-build-nested-sortable-lists)
- [97: How do you handle files dragged from the operating system?](#97-how-do-you-handle-files-dragged-from-the-operating-system)
- [98: Can you put a form control inside a draggable element?](#98-can-you-put-a-form-control-inside-a-draggable-element)
- [99: How do you use sortable strategies in a responsive grid?](#99-how-do-you-use-sortable-strategies-in-a-responsive-grid)
- [100: How do you keep the sortable items array in sync with the server data?](#100-how-do-you-keep-the-sortable-items-array-in-sync-with-the-server-data)

### Advanced Questions (101-150)

- [101: How does dnd kit keep track of draggables and droppables internally?](#101-how-does-dnd-kit-keep-track-of-draggables-and-droppables-internally)
- [102: What does the measuring prop control?](#102-what-does-the-measuring-prop-control)
- [103: What is the difference between MeasuringStrategy.Always, WhileDragging and BeforeDragging?](#103-what-is-the-difference-between-measuringstrategyalways-whiledragging-and-beforedragging)
- [104: What does MeasuringFrequency control?](#104-what-does-measuringfrequency-control)
- [105: What is layoutShiftCompensation in autoScroll?](#105-what-is-layoutshiftcompensation-in-autoscroll)
- [106: How do you tune autoScroll?](#106-how-do-you-tune-autoscroll)
- [107: How does autoScroll work with a virtualized list?](#107-how-does-autoscroll-work-with-a-virtualized-list)
- [108: How do you keep a long drag from re-rendering the whole list?](#108-how-do-you-keep-a-long-drag-from-re-rendering-the-whole-list)
- [109: Why wrap a sortable item in React.memo, and what breaks memoization?](#109-why-wrap-a-sortable-item-in-reactmemo-and-what-breaks-memoization)
- [110: Why should the sensors array be stable across renders?](#110-why-should-the-sensors-array-be-stable-across-renders)
- [111: How do you find the source of a slow drag?](#111-how-do-you-find-the-source-of-a-slow-drag)
- [112: How do you virtualize a sortable list?](#112-how-do-you-virtualize-a-sortable-list)
- [113: How do you apply virtualization to a kanban board?](#113-how-do-you-apply-virtualization-to-a-kanban-board)
- [114: How do you unit test a keyboard reorder in React Testing Library?](#114-how-do-you-unit-test-a-keyboard-reorder-in-react-testing-library)
- [115: Why is it hard to test pointer drags in jsdom?](#115-why-is-it-hard-to-test-pointer-drags-in-jsdom)
- [116: How do you test drag and drop end to end?](#116-how-do-you-test-drag-and-drop-end-to-end)
- [117: How do you use dnd kit in a Next.js App Router project?](#117-how-do-you-use-dnd-kit-in-a-nextjs-app-router-project)
- [118: How do you avoid hydration mismatches with dnd kit?](#118-how-do-you-avoid-hydration-mismatches-with-dnd-kit)
- [119: Should you load a drag and drop board with ssr set to false?](#119-should-you-load-a-drag-and-drop-board-with-ssr-set-to-false)
- [120: How does dnd kit compare with react-beautiful-dnd?](#120-how-does-dnd-kit-compare-with-react-beautiful-dnd)
- [121: How does dnd kit compare with pragmatic-drag-and-drop?](#121-how-does-dnd-kit-compare-with-pragmatic-drag-and-drop)
- [122: Why is react-beautiful-dnd a poor choice for a new project?](#122-why-is-react-beautiful-dnd-a-poor-choice-for-a-new-project)
- [123: What is the status of @dnd-kit/react, and how do you check the version?](#123-what-is-the-status-of-dnd-kitreact-and-how-do-you-check-the-version)
- [124: What is DragDropProvider in @dnd-kit/react?](#124-what-is-dragdropprovider-in-dnd-kitreact)
- [125: How do you import the sortable hook in @dnd-kit/react?](#125-how-do-you-import-the-sortable-hook-in-dnd-kitreact)
- [126: What is @dnd-kit/dom, and how does it relate to @dnd-kit/react?](#126-what-is-dnd-kitdom-and-how-does-it-relate-to-dnd-kitreact)
- [127: How do you migrate from @dnd-kit/core to @dnd-kit/react?](#127-how-do-you-migrate-from-dnd-kitcore-to-dnd-kitreact)
- [128: How do you keep focus sensible after a keyboard drop?](#128-how-do-you-keep-focus-sensible-after-a-keyboard-drop)
- [129: How does dnd kit keep a drag going when the pointer leaves the element?](#129-how-does-dnd-kit-keep-a-drag-going-when-the-pointer-leaves-the-element)
- [130: How do you handle drag inside a zoomed or scaled container?](#130-how-do-you-handle-drag-inside-a-zoomed-or-scaled-container)
- [131: Can you drag across an iframe boundary?](#131-can-you-drag-across-an-iframe-boundary)
- [132: What happens if a component unmounts in the middle of a drag?](#132-what-happens-if-a-component-unmounts-in-the-middle-of-a-drag)
- [133: Why can onDragEnd see stale state, and how do you avoid it?](#133-why-can-ondragend-see-stale-state-and-how-do-you-avoid-it)
- [134: How do you implement undo for a drop?](#134-how-do-you-implement-undo-for-a-drop)
- [135: How do you handle optimistic updates for a sortable list?](#135-how-do-you-handle-optimistic-updates-for-a-sortable-list)
- [136: How do you handle another user changing the list while a drag is in progress?](#136-how-do-you-handle-another-user-changing-the-list-while-a-drag-is-in-progress)
- [137: How do you build a drop to delete zone?](#137-how-do-you-build-a-drop-to-delete-zone)
- [138: How do you handle items with different sizes in a sortable grid?](#138-how-do-you-handle-items-with-different-sizes-in-a-sortable-grid)
- [139: How do you debug a drop that lands in the wrong place?](#139-how-do-you-debug-a-drop-that-lands-in-the-wrong-place)
- [140: Why does a DragOverlay appear in the wrong place inside a transformed parent?](#140-why-does-a-dragoverlay-appear-in-the-wrong-place-inside-a-transformed-parent)
- [141: How do you build a tree where dragging to the right nests an item?](#141-how-do-you-build-a-tree-where-dragging-to-the-right-nests-an-item)
- [142: How do you keep a large sortable list usable for keyboard users?](#142-how-do-you-keep-a-large-sortable-list-usable-for-keyboard-users)
- [143: A sortable list jitters while dragging. How do you diagnose it?](#143-a-sortable-list-jitters-while-dragging-how-do-you-diagnose-it)
- [144: Items snap back after a drop. What do you check?](#144-items-snap-back-after-a-drop-what-do-you-check)
- [145: Outline the design for a Trello-style board with dnd kit.](#145-outline-the-design-for-a-trello-style-board-with-dnd-kit)
- [146: A tall-card board drops onto the wrong card. How do you fix it?](#146-a-tall-card-board-drops-onto-the-wrong-card-how-do-you-fix-it)
- [147: A drag works on desktop but not on mobile Safari. What do you look at?](#147-a-drag-works-on-desktop-but-not-on-mobile-safari-what-do-you-look-at)
- [148: How would you start a sortable list with the @dnd-kit/react API?](#148-how-would-you-start-a-sortable-list-with-the-dnd-kitreact-api)
- [149: How do you choose between @dnd-kit/core and @dnd-kit/react for a new project?](#149-how-do-you-choose-between-dnd-kitcore-and-dnd-kitreact-for-a-new-project)
- [150: What should you check before shipping a drag and drop feature?](#150-what-should-you-check-before-shipping-a-drag-and-drop-feature)

---

# Easy Questions (1-50)

## 1: What is dnd kit?

dnd kit is a lightweight, modular drag and drop toolkit for React and other JavaScript frameworks. It gives you primitives such as a context, draggable and droppable hooks, sensors and collision detection, and leaves the look of your UI to you. Because it is built on pointer and keyboard events instead of native HTML5 drag and drop, it works on touch devices and supports keyboard users out of the box.

## 2: What packages make up dnd kit?

The main API lives in @dnd-kit/core, which provides DndContext, useDraggable, useDroppable, DragOverlay, the sensors and the collision detection functions. @dnd-kit/sortable adds SortableContext, useSortable, sorting strategies and arrayMove. @dnd-kit/modifiers provides ready-made modifiers such as restrictToVerticalAxis, and @dnd-kit/utilities provides helpers such as the CSS transform formatter.

## 3: How do you install dnd kit for a React project?

Install the packages you need with npm. For the core API, the usual set is the following.

```bash
npm install @dnd-kit/core @dnd-kit/sortable @dnd-kit/utilities @dnd-kit/modifiers
```

You only need @dnd-kit/sortable if you want sortable lists, and @dnd-kit/modifiers if you want constrained movement.

## 4: What is DndContext?

DndContext is the provider that tracks every drag operation inside it. Any draggable or droppable that lives inside the context takes part in the same drag session, and the context fires the lifecycle callbacks such as onDragStart and onDragEnd. A drag and drop area without a DndContext above it will not work.

```jsx
import { DndContext } from "@dnd-kit/core";

export function Board({ children }) {
  function handleDragEnd(event) {
    const { active, over } = event;
    console.log(`Dropped ${active.id} on ${over?.id ?? "nothing"}`);
  }

  return <DndContext onDragEnd={handleDragEnd}>{children}</DndContext>;
}
```

## 5: How do you make an element draggable?

Call useDraggable inside a component, then attach the ref, listeners and attributes it returns to the element. The id must be unique among the draggables in the same DndContext.

```jsx
import { useDraggable } from "@dnd-kit/core";

export function DraggableCard({ id, children }) {
  const { attributes, listeners, setNodeRef } = useDraggable({ id });

  return (
    <div ref={setNodeRef} {...attributes} {...listeners}>
      {children}
    </div>
  );
}
```

## 6: What do the listeners and attributes returned by useDraggable do?

listeners holds the pointer and keyboard event handlers that start a drag, such as onPointerDown and onKeyDown. attributes holds accessibility props like role, tabIndex and aria-describedby, which let screen reader and keyboard users find and operate the draggable. Spread both onto the element that should start the drag.

## 7: What does the transform value from useDraggable contain?

transform is an object with x, y, scaleX and scaleY values describing how far the item has moved from its original position while it is being dragged. It is null when the item is not moving. You turn it into a CSS transform string with CSS.Translate.toString from @dnd-kit/utilities, and apply it to the element's style.

```jsx
import { useDraggable } from "@dnd-kit/core";
import { CSS } from "@dnd-kit/utilities";

export function MovingCard({ id, children }) {
  const { attributes, listeners, setNodeRef, transform, isDragging } =
    useDraggable({ id });
  const style = {
    transform: CSS.Translate.toString(transform),
    opacity: isDragging ? 0.5 : 1,
  };

  return (
    <div ref={setNodeRef} style={style} {...attributes} {...listeners}>
      {children}
    </div>
  );
}
```

## 8: How do you create a drop target?

Call useDroppable with a unique id and attach the returned setNodeRef to the element that should accept drops. Any draggable released over that element is reported as the over target in the drag events.

```jsx
import { useDroppable } from "@dnd-kit/core";

export function Column({ id, children }) {
  const { setNodeRef } = useDroppable({ id });

  return <section ref={setNodeRef}>{children}</section>;
}
```

## 9: How do you know when a draggable is hovering over a droppable?

useDroppable returns an isOver boolean that becomes true while a draggable is over that droppable, and false again when it leaves. Use it to highlight the drop zone, for example by changing its background color. isOver is computed from the collision detection result, not from the pointer position directly.

## 10: How do you read the result of a drop?

Pass a handler to the onDragEnd prop of DndContext. The handler receives an event with active (the draggable) and over (the droppable, or null when nothing was hit). Use active.id and over.id to update your state, and check for null before using over.

```jsx
function handleDragEnd(event) {
  const { active, over } = event;
  if (!over) return;

  moveTask(active.id, over.id);
}
```

## 11: What is inside the onDragEnd event object?

The event contains active and over, both of which carry an id and a data object with the value you passed to useDraggable or useDroppable. It also has a delta with x and y distances moved from the start point, and an activatorEvent with the original browser event. Use the data object to pass extra context, such as the column a card belongs to.

## 12: Why must draggable and droppable ids be unique?

dnd kit uses the id to tell items apart in its internal registry and to report which item is active and which is over. Two draggables with the same id confuse collision detection and the event payload. Ids can be strings or numbers, and you usually take them from your data, such as a database key.

## 13: What is the data prop on useDraggable and useDroppable for?

data is an optional object you attach to a draggable or droppable so the event handlers can read extra information without a lookup. For example, a card can store its column id in its data object, and onDragEnd can read active.data.current to know where the card came from. The value is available as data.current on the active and over objects.

```jsx
const { setNodeRef } = useDraggable({
  id: task.id,
  data: { columnId: task.columnId },
});
```

## 14: What happens when a drag is cancelled with the Escape key?

Pressing Escape during a drag cancels it. dnd kit fires onDragCancel instead of onDragEnd, and the draggable animates back to where it started. If you do not pass onDragCancel, nothing changes in your state, which is usually what you want.

## 15: What is DragOverlay used for?

DragOverlay renders a separate element that follows the pointer while a drag is in progress. The original item usually stays in place as a faded placeholder, and the overlay gives the user a clear preview of what is moving. It is rendered outside the normal flow of the list, so it does not disturb the layout of the items around it.

```jsx
import { DndContext, DragOverlay } from "@dnd-kit/core";

export function Board({ items, activeId }) {
  const activeItem = items.find((item) => item.id === activeId);

  return (
    <DndContext>
      {/* draggable items go here */}
      <DragOverlay>
        {activeItem ? <Card item={activeItem} /> : null}
      </DragOverlay>
    </DndContext>
  );
}
```

## 16: Why does DragOverlay show a copy of the item instead of moving the original?

The original element stays in the DOM where it was, so the layout of the list does not shift while the user drags. Moving the original element with a transform would leave an empty gap or fight with the layout. The overlay is a separate element that the library positions with a transform on every pointer move.

## 17: What is the difference between onDragStart and onDragMove?

onDragStart fires once, when the activation constraint is met and the drag actually begins. onDragMove fires every time the pointer moves while dragging, which can be many times per second. Use onDragStart to record the active item, and avoid heavy state updates in onDragMove because it runs so often.

## 18: What does onDragOver do?

onDragOver fires when the active draggable moves over a different droppable or sortable item. It is the right place to react to a hover, for example to move a card into a new column while the user is still dragging. It does not mean the drop has happened yet, so the change should be safe to undo.

## 19: What does the disabled option do on useDraggable and useDroppable?

Setting disabled to true stops the element from starting a drag or from accepting a drop. The element still renders, and its listeners and attributes still exist, so you can switch it on and off as your state changes. Use it for locked items, read only lists or items that are still saving.

## 20: What does isDragging mean?

isDragging is true for the draggable that is currently being dragged, and false for every other item. Use it to style the original item while the overlay is shown, such as lowering its opacity or hiding it entirely. It only describes the draggable, not the drop targets.

## 21: What is a drag handle, and how do you build one?

A drag handle is a small part of an item, such as a grip icon, that starts the drag while the rest of the item stays clickable. You attach the listeners to the handle, and call setActivatorNodeRef on that handle element, while setNodeRef stays on the whole item. This lets the whole item move while only the handle starts the drag.

```jsx
const { attributes, listeners, setNodeRef, setActivatorNodeRef } = useDraggable(
  { id },
);

return (
  <div ref={setNodeRef} {...attributes}>
    <button
      type="button"
      ref={setActivatorNodeRef}
      {...listeners}
      aria-label="Drag"
    >
      ::
    </button>
    {children}
  </div>
);
```

## 22: Why do touch devices need touch-action set on a draggable?

On touch screens the browser wants to scroll when the user drags a finger. Without any change, the browser may take over the gesture and cancel the drag, especially for the pointer sensor. Setting touch-action to none on the drag handle tells the browser to leave the gesture to dnd kit, so dragging works on phones and tablets.

```css
.drag-handle {
  touch-action: none;
}
```

## 23: What are sensors in dnd kit?

Sensors are the input layers that listen for user intent and tell DndContext when a drag starts, moves and ends. dnd kit ships four: PointerSensor, MouseSensor, TouchSensor and KeyboardSensor. You choose which ones to use, and each one turns a set of browser events into the same drag lifecycle.

## 24: What is PointerSensor and why is it the usual choice?

PointerSensor uses the Pointer Events API, which covers mouse, pen and touch input through one code path. It is the recommended sensor for most apps because a single sensor handles every input type. Pair it with KeyboardSensor so keyboard users can also drag.

```jsx
import {
  DndContext,
  PointerSensor,
  useSensor,
  useSensors,
} from "@dnd-kit/core";

export function Board({ children }) {
  const sensors = useSensors(useSensor(PointerSensor));

  return <DndContext sensors={sensors}>{children}</DndContext>;
}
```

## 25: When would you use MouseSensor or TouchSensor instead of PointerSensor?

MouseSensor and TouchSensor listen to the older mouse and touch events. You would use them when you need to support a browser that lacks Pointer Events, or when you must separate mouse and touch behavior, for example to use a different activation constraint on touch. For most new code, PointerSensor covers both cases and is simpler to reason about.

## 26: What is KeyboardSensor?

KeyboardSensor lets a user start, move and drop an item with the keyboard. The user focuses a draggable, presses Space or Enter to pick it up, moves it with the arrow keys, and presses Space or Enter again to drop it, or Escape to cancel. Without it, keyboard users cannot reorder or move anything.

## 27: How do you register sensors?

Pass sensors to DndContext through useSensors, which combines any number of sensors into one array. Each sensor is created with useSensor, which accepts the sensor class and an optional options object. Create the sensors array once, in the component that renders DndContext.

```jsx
import {
  DndContext,
  KeyboardSensor,
  PointerSensor,
  useSensor,
  useSensors,
} from "@dnd-kit/core";
import { sortableKeyboardCoordinates } from "@dnd-kit/sortable";

const sensors = useSensors(
  useSensor(PointerSensor, { activationConstraint: { distance: 8 } }),
  useSensor(KeyboardSensor, { coordinateGetter: sortableKeyboardCoordinates }),
);

// used as <DndContext sensors={sensors}>...</DndContext>
```

## 28: What is an activation constraint?

An activation constraint is a rule that decides when a press becomes a drag. Without one, a simple click on a draggable would start a drag and block the click handler. You pass the rule as activationConstraint in a sensor's options, and dnd kit waits until the rule is met before it fires onDragStart.

## 29: What does the distance activation constraint do?

The distance constraint starts the drag only after the pointer has moved a set number of pixels from the press point. A value of 5 to 8 pixels is common, because it lets a plain click go through while a real drag still starts quickly. It is the simplest way to keep buttons inside a draggable card clickable.

```jsx
useSensor(PointerSensor, {
  activationConstraint: { distance: 8 },
});
```

## 30: What does the delay activation constraint do?

The delay constraint starts the drag only after the pointer has been held down for a number of milliseconds, and the tolerance value sets how far the pointer may wander during that wait. Touch screens often use it so that a swipe to scroll is not mistaken for a drag. A typical setting for touch is a delay of 250 milliseconds with a tolerance of 5 pixels.

```jsx
useSensor(TouchSensor, {
  activationConstraint: { delay: 250, tolerance: 5 },
});
```

## 31: What collision detection does DndContext use by default?

If you do not pass a collisionDetection prop, DndContext uses rectIntersection. It checks which droppable rectangle overlaps the dragged item's rectangle the most. For sortable lists and grids, many teams switch to closestCenter or closestCorners, which usually feel more natural.

## 32: What does closestCenter do?

closestCenter measures the distance between the center of the dragged item and the center of each droppable, then reports the closest one as the over target. It is the algorithm used in most sortable list examples because it gives predictable results when items have different sizes. You pass it through the collisionDetection prop of DndContext.

```jsx
import { DndContext, closestCenter } from "@dnd-kit/core";

<DndContext collisionDetection={closestCenter}>{children}</DndContext>;
```

## 33: What is a modifier?

A modifier is a function that changes the transform of the dragged item before it is shown. It receives information about the drag, such as the current transform and the container rectangle, and returns a new transform. Modifiers are how you constrain movement to one axis, keep an item inside a box, or snap it to a grid.

## 34: What does restrictToVerticalAxis do?

restrictToVerticalAxis is a modifier from @dnd-kit/modifiers that locks the x movement of the dragged item to zero, so it only moves up and down. It is common in vertical lists where horizontal movement would be confusing. Pass it in the modifiers prop of DndContext or DragOverlay.

```jsx
import { DndContext } from "@dnd-kit/core";
import { restrictToVerticalAxis } from "@dnd-kit/modifiers";

<DndContext modifiers={[restrictToVerticalAxis]}>{children}</DndContext>;
```

## 35: What is SortableContext?

SortableContext is a provider from @dnd-kit/sortable that tells dnd kit the order of a group of sortable items. You pass it the ids of the items in their current order through the items prop, and the strategy that decides how items move. It must sit inside a DndContext.

## 36: What is useSortable?

useSortable is a hook from @dnd-kit/sortable that makes an element both draggable and droppable inside a SortableContext. It returns the same listeners, attributes and setNodeRef as useDraggable, plus transform and transition values that animate the other items out of the way. It needs the item's id, and it reads its position from the items array.

## 37: What is arrayMove?

arrayMove is a helper from @dnd-kit/sortable that returns a new array with one item moved from one index to another. It does not change the original array, which fits React state updates. Use it inside onDragEnd to reorder your list after the drop.

```jsx
import { arrayMove } from "@dnd-kit/sortable";

const next = arrayMove(["a", "b", "c"], 0, 2);
// ['b', 'c', 'a']
```

## 38: What is verticalListSortingStrategy?

verticalListSortingStrategy is a sorting strategy from @dnd-kit/sortable for items stacked in one column. It works out where each item should move when the dragged item passes over it. Other built-in strategies cover horizontal lists, grids and swapping, and you pass the one you want to SortableContext through its strategy prop.

## 39: Why must the items prop of SortableContext match the rendered order?

The items array is the source of truth for the order dnd kit uses to compute the new position. If the array and the rendered list disagree, the items will jump to unexpected places or snap back after a drop. Always derive both the array and the rendered list from the same state.

## 40: What is dropAnimation on DragOverlay?

dropAnimation controls the motion that plays when the user releases the overlay. By default it animates the overlay from the pointer position into its final spot. You can pass a custom configuration, or set it to null to remove the animation, which is useful when the drop should feel instant.

```jsx
<DragOverlay dropAnimation={null}>{activeItem}</DragOverlay>
```

## 41: What does the active object contain?

The active object describes the draggable that started the drag. It has an id, a data object with the value you passed to useDraggable or useSortable, and a rect with the item's measured position. You read it in event handlers as event.active, and it is available in the context hook useDndContext.

## 42: How do useDraggable and useSortable differ?

useDraggable makes an item draggable only, so you handle where it goes yourself. useSortable makes an item draggable and droppable within a SortableContext, and it moves the other items around to make room, so the order updates as the user drags. Use useDraggable for free movement such as moving cards between columns, and useSortable for reordering within a list.

## 43: What is the transition value returned by useSortable?

transition is a CSS transition string that dnd kit sets to animate items as they shift to make space. It is null while the item itself is being dragged, so the dragged item follows the pointer without lag. Apply it to the style of the sortable element together with the transform value.

## 44: What does screenReaderInstructions do?

screenReaderInstructions is a prop on DndContext that sets the text a screen reader reads to explain how to drag an item. It defaults to English instructions about pressing Space to pick up an item and using the arrow keys. Change it when your app uses another language or a different interaction.

```jsx
<DndContext
  accessibility={{
    screenReaderInstructions: {
      draggable:
        "To pick up this card, press Space. Use the arrow keys to move it, then press Space to drop.",
    },
  }}
>
  {children}
</DndContext>
```

## 45: What is the index value returned by useSortable?

index is the item's current position in the items array of its SortableContext. It is useful for labels such as "Item 3 of 10" or for styling the first item differently. It does not change while a drag is in progress, so use newIndex or overIndex if you need the position the item is heading to.

## 46: What does autoScroll do by default?

By default, DndContext scrolls any scrollable ancestor of the dragged item when the pointer gets close to its edge. This lets the user drag an item past the visible part of a long list. Turn it off with autoScroll set to false when the scroll container should not move, such as when you manage the scroll yourself.

## 47: What is the over object when nothing is under the pointer?

When the dragged item is not over any droppable, the over value in the event is null. Your onDragEnd handler should return early in that case, because there is no target to read an id from. A drop with a null over is usually treated as a cancelled move that leaves the state unchanged.

```jsx
function handleDragEnd({ active, over }) {
  if (!over) return;
  // safe to read over.id here
}
```

## 48: What is the id prop of DndContext used for?

The id prop gives the context a stable identifier that dnd kit uses to build accessibility attributes such as aria-describedby ids. Passing your own id is important for server rendering, because the auto-generated ids can differ between the server and the browser and cause hydration warnings. Use a value such as a page or board id that stays the same on both sides.

## 49: How do you update React state after a sortable drop?

Inside onDragEnd, find the old and new index of the dropped item and use arrayMove to build the new array, then store it with the state setter. Use the functional form of the setter so you read the latest state. Keep the state in the same shape as the items array of SortableContext.

```jsx
function handleDragEnd({ active, over }) {
  if (!over || active.id === over.id) return;

  setItems((items) => {
    const oldIndex = items.indexOf(active.id);
    const newIndex = items.indexOf(over.id);
    return arrayMove(items, oldIndex, newIndex);
  });
}
```

## 50: What does event.canceled mean in the newer @dnd-kit/react API?

This question covers the @dnd-kit/react (0.5.x) API, which is different from @dnd-kit/core. In @dnd-kit/react, the onDragEnd event carries a canceled flag that is true when the drag was cancelled, for example with Escape, so the handler must check it before it commits a change. The core API does not use this flag. Core reports a cancel through the separate onDragCancel callback.

```jsx
// @dnd-kit/react API
import { DragDropProvider } from "@dnd-kit/react";

<DragDropProvider
  onDragEnd={(event) => {
    if (event.canceled) return;
    // commit the move here
  }}
>
  {children}
</DragDropProvider>;
```

# Moderate Questions (51-100)

## 51: How do you build a kanban board with several columns?

Store the board as an object that maps each column id to an array of card ids, then render one droppable column per key with a SortableContext for its cards. Use onDragOver to move a card into another column while the drag is still in progress, and onDragEnd to reorder cards inside the same column. Keeping the column arrays as the single source of truth makes the rendering simple.

```jsx
const [columns, setColumns] = useState({
  todo: ["task-1", "task-2"],
  doing: ["task-3"],
});
```

## 52: How do you find which column a card belongs to?

Write a small helper that checks whether the id is a column key first, and otherwise searches the column arrays for the card id. dnd kit only knows about the ids you give it, so this lookup is how you map a card to its container. Use the helper in both onDragOver and onDragEnd.

```jsx
function findContainer(id, columns) {
  if (id in columns) return id;
  return Object.keys(columns).find((key) => columns[key].includes(id));
}
```

## 53: What is onDragOver used for in a multi-container board?

onDragOver runs whenever the dragged card moves over a different column or card. This is where you move the card from its source array to the target array, so the target column shows the card at the hovered position before the user releases it. Only update state when the container actually changes, to avoid a loop of renders.

## 54: How should onDragEnd differ from onDragOver in a kanban board?

onDragOver handles moves across columns, while onDragEnd finishes the move inside one column by calling arrayMove. onDragEnd is also the only point where the drop is final, so it is where you should persist changes to a server. Reading the state in onDragEnd gives you the result of onDragOver already applied.

## 55: How do you move an item between two SortableContext groups?

Give each group its own SortableContext with its own items array, and make sure every sortable item uses an id that is unique across all of them. In the drag handlers, detect the container of the active and over items, then update both arrays in your state. dnd kit does not move items between contexts on its own, so the move is always your state update.

## 56: What does rectSortingStrategy do?

rectSortingStrategy is the sorting strategy for grids and other layouts where items have different widths and heights. It compares the full rectangle of each item, not just its position along one axis, so items reflow correctly in a grid. Pass it to SortableContext with the strategy prop.

```jsx
import { SortableContext, rectSortingStrategy } from "@dnd-kit/sortable";

<SortableContext items={ids} strategy={rectSortingStrategy}>
  {children}
</SortableContext>;
```

## 57: What is rectSwappingStrategy?

rectSwappingStrategy is a grid strategy that swaps two items when the dragged item moves over another, instead of shifting every item in between. It suits photo galleries or dashboard tiles where each tile has a fixed place and a swap makes more sense than a reflow. It is passed to SortableContext like the other strategies.

## 58: What is horizontalListSortingStrategy?

horizontalListSortingStrategy handles items laid out in a single row. It shifts items along the x axis only, so it matches a horizontal toolbar or a tab strip. Use it in place of verticalListSortingStrategy when the list runs left to right.

## 59: What does the pointerWithin collision algorithm do?

pointerWithin reports the droppable that contains the pointer, rather than the one that overlaps the dragged item's rectangle. It is a good choice when the user aims with the pointer, such as dropping a card onto a column, because the pointer location is what they see. If the pointer is outside every droppable, no collision is reported.

## 60: When do you use closestCorners?

closestCorners compares the corners of the dragged item to the corners of each droppable and picks the closest one. It works well for grids of cards with different sizes, where closestCenter can feel slow to react at the edges. Use it when closestCenter produces jumpy swaps.

## 61: What is rectIntersection?

rectIntersection is the default collision detection algorithm. It calculates the area where the dragged item's rectangle overlaps each droppable and reports the one with the largest overlap. It is a sensible default for free movement, but it can feel uneven in tightly packed sortable lists.

## 62: What is getFirstCollision?

getFirstCollision is a helper from @dnd-kit/core that returns the first item in a collisions array, or the first one that matches an id. Custom collision algorithms return a sorted array of collisions, and getFirstCollision lets you pick the top one. Use it when you wrap an existing algorithm and want to adjust the result.

## 63: How do you write a custom collision detection algorithm?

A collision detection function receives the arguments dnd kit passes in, such as the active draggable and the droppable containers, and returns an array of objects with id and data fields sorted by how good the match is. You can wrap an existing algorithm, for example closestCenter, and filter or re-rank its output. Pass the function through the collisionDetection prop.

```jsx
import { DndContext, closestCenter } from "@dnd-kit/core";

const collisionDetection = (args) => {
  const collisions = closestCenter(args);
  // drop targets marked as locked are removed from the results
  return collisions.filter(
    (c) => !c.data?.droppableContainer?.data?.current?.locked,
  );
};

<DndContext collisionDetection={collisionDetection}>{children}</DndContext>;
```

## 64: What does restrictToParentElement do?

restrictToParentElement is a modifier from @dnd-kit/modifiers that keeps the dragged item inside the bounds of its parent element. It stops the item from being dragged off the edge of a card or panel. The modifier needs the parent's rectangle, which dnd kit measures when the drag starts.

## 65: What does restrictToWindowEdges do?

restrictToWindowEdges keeps the dragged item fully inside the visible browser window. It is useful for floating items or drag overlays that should never disappear off screen. It is different from restrictToParentElement, which uses the parent element as the boundary.

## 66: What does snapCenterToCursor do?

snapCenterToCursor is a modifier that moves the dragged item so that its center sits under the pointer. Without it, the item keeps its offset from where the user first grabbed it. Use it for drag previews that should always look centered on the cursor.

## 67: What is createSnapModifier?

createSnapModifier is a factory from @dnd-kit/modifiers that returns a modifier snapping the dragged item to a grid of a given size. You call it with the grid size in pixels and pass the returned function to the modifiers array. It is handy for layouts such as a whiteboard or a calendar where items align to a grid.

```jsx
import { createSnapModifier } from "@dnd-kit/modifiers";

const snapTo20 = createSnapModifier(20);

<DndContext modifiers={[snapTo20]}>{children}</DndContext>;
```

## 68: How do you combine several modifiers?

Pass an array to the modifiers prop, and dnd kit applies them in order. Each modifier receives the transform produced by the previous one, so the order matters. For example, apply the axis lock before the grid snap so the snapped position stays on the locked axis.

```jsx
<DndContext modifiers={[restrictToVerticalAxis, createSnapModifier(16)]}>
  {children}
</DndContext>
```

## 69: What arguments does a modifier receive?

A modifier is a function that receives one argument object. That object has the transform so far, plus rectangles for the active item, the draggable node, the container and the window, along with the current over target. The modifier returns the adjusted transform, and it should not mutate the input object.

## 70: How do you write a custom modifier?

Write a function that takes the args object and returns a new transform with x and y changed. Keep it pure so the same input gives the same output, and never mutate the transform. Then add it to the modifiers array like any built-in modifier.

```jsx
const lockToCanvasLeft = ({ transform }) => ({
  ...transform,
  x: Math.max(transform.x, 0),
});
```

## 71: What does restrictToFirstScrollableAncestor do?

restrictToFirstScrollableAncestor limits the dragged item to the visible area of the first scrollable element above it. It keeps the item from leaving a scroll container that clips content. It pairs well with autoScroll, which moves that container while the user drags.

## 72: How do you disable dragging for one sortable item?

Pass disabled: true to useSortable for that item. The item stays in the list and still takes up its place, but it will not start a drag and will not move when others move. Other items still shift around it, so consider whether a locked item should sit at a fixed index.

## 73: How do you pass extra data to a sortable item?

Pass a data object to useSortable, the same way you would with useDraggable. dnd kit exposes it as data.current on the active and over objects in the event handlers. Use it to store the item's column, its type or any value you need without an extra lookup.

```jsx
const { setNodeRef } = useSortable({
  id: card.id,
  data: { type: "card", columnId: card.columnId },
});
```

## 74: What does animateLayoutChanges do on useSortable?

animateLayoutChanges is a function that decides whether an item should animate after the layout changes, such as after a drop or when the list resizes. The default only animates after a drag or a reorder, so the first render does not stutter. Override it when an item should animate in cases the default ignores.

## 75: How do you handle a drop into an empty column?

An empty column has no sortable items, so dnd kit only sees it as a droppable. Give the column a useDroppable so it can receive a card, and render a placeholder for the empty state. In onDragEnd or onDragOver, treat a drop on the column id as moving the card to the end of that column's array.

```jsx
function Column({ id, cards, children }) {
  const { setNodeRef, isOver } = useDroppable({ id });

  return (
    <section ref={setNodeRef} className={isOver ? "column is-over" : "column"}>
      {cards.length === 0 ? <p>Drop cards here</p> : null}
      {children}
    </section>
  );
}
```

## 76: How do you render a DragOverlay for a sortable list?

Track the active id in state, set it in onDragStart and clear it in onDragEnd and onDragCancel. Then render DragOverlay with a copy of the matching item, and give the original sortable item a faded style while it is active. Keeping the active id in state is simpler than reading it from the event on every render.

```jsx
const [activeId, setActiveId] = useState(null);

<DndContext
  onDragStart={({ active }) => setActiveId(active.id)}
  onDragEnd={(e) => {
    setActiveId(null);
    handleDragEnd(e);
  }}
  onDragCancel={() => setActiveId(null)}
>
  {/* sortable items */}
  <DragOverlay>
    {activeId ? <Card item={findItem(activeId)} /> : null}
  </DragOverlay>
</DndContext>;
```

## 77: How do you stop a drag from starting on an input or button inside a card?

Attach the listeners to a drag handle instead of the whole card, so the rest of the card keeps its normal behavior. If the whole card must be draggable, use a distance activation constraint, so a click on a button still fires before a drag begins. You can also stop the pointer event from reaching the listener on the interactive child, using onPointerDown with stopPropagation.

```jsx
<button
  type="button"
  onPointerDown={(e) => e.stopPropagation()}
  onClick={onEdit}
>
  Edit
</button>
```

## 78: How do you write a custom sensor?

A sensor is a class that declares static activators, which are objects naming a browser event and a handler. The handler reads the event and decides whether to start a drag, and dnd kit then calls the lifecycle callbacks. Write one only when none of the four built-in sensors fits, such as a sensor for a pen with a special gesture.

## 79: What should you watch for when using TouchSensor on iOS Safari?

Safari has historically been strict about touch events and scrolling, so the draggable needs touch-action set to none on the handle, and the sensor needs a delay constraint so that scroll gestures still work. Test on a real device, because the emulated touch events in desktop browsers do not reproduce every quirk. Some teams keep TouchSensor alongside PointerSensor for this reason.

## 80: How do you change how the KeyboardSensor moves an item?

Pass a coordinateGetter option to the KeyboardSensor. It is a function that receives the key event and the current coordinates, and returns the new coordinates for the arrow key pressed, or undefined to ignore the key. dnd kit exports sortableKeyboardCoordinates for sortable lists, which moves to the next item in the direction of the key.

```jsx
useSensor(KeyboardSensor, {
  coordinateGetter: sortableKeyboardCoordinates,
});
```

## 81: How do you add custom announcements for screen readers?

Pass an announcements object to the accessibility prop of DndContext. Each key, onDragStart, onDragMove, onDragOver, onDragEnd and onDragCancel, is a function that receives the active and over items and returns the text to announce. dnd kit reads these strings out through a live region as the drag changes.

```jsx
const announcements = {
  onDragStart({ active }) {
    return `Picked up ${active.id}.`;
  },
  onDragOver({ active, over }) {
    return over
      ? `${active.id} is over ${over.id}.`
      : `${active.id} is over nothing.`;
  },
  onDragEnd({ active, over }) {
    return over
      ? `${active.id} was dropped on ${over.id}.`
      : `${active.id} was dropped.`;
  },
  onDragCancel({ active }) {
    return `Dragging ${active.id} was cancelled.`;
  },
};

<DndContext accessibility={{ announcements }}>{children}</DndContext>;
```

## 82: How do you translate announcements and screen reader instructions?

Both are plain strings or functions you control, so you can load them from your i18n library. Build the announcements object inside a component that reads the current locale, and pass the translated screenReaderInstructions text. Keep the translations in step with the interaction, since the instructions describe the keys that the sensor really uses.

## 83: What does restoreFocus do in the accessibility options?

restoreFocus controls whether dnd kit returns keyboard focus to the draggable element when a drag ends or is cancelled. It is on by default, which is what keyboard users expect so they can continue from where they were. Turn it off only when your app moves focus to a different element after a drop.

## 84: What does the accessibility container option control?

container sets the element where dnd kit inserts its live region and hidden instruction elements. By default it uses the document body. Change it when the app renders inside a shadow root or an iframe, so the screen reader can find the announcements in the right document.

## 85: How do you show a visual drop indicator for keyboard users?

Use the isOver flag from useDroppable, or the over value from useDndContext, to style the target while a keyboard drag is hovering over it. Keyboard users do not see a pointer, so the highlight is their only visual cue. Make the highlight visible with an outline or border, not only with a color change.

## 86: What is useDndMonitor?

useDndMonitor is a hook from @dnd-kit/core that subscribes to the drag lifecycle from anywhere below DndContext, without passing callbacks down through props. It accepts onDragStart, onDragMove, onDragOver, onDragEnd and onDragCancel, and it is handy for analytics or for a status bar in a sibling component. It must be called inside a component rendered within DndContext.

```jsx
import { useDndMonitor } from "@dnd-kit/core";

export function DragStatus() {
  useDndMonitor({
    onDragEnd({ active, over }) {
      console.log("dropped", active.id, "on", over?.id ?? "nothing");
    },
  });

  return null;
}
```

## 87: What does useDndContext return?

useDndContext returns the current state of the surrounding DndContext, including the active item, the over target, the collision list and the drag coordinates. It is useful in a child component that needs to react to the drag without owning the handlers. It updates on each render where the state changes, so keep the work done during rendering small.

## 88: How do you throttle onDragMove?

onDragMove fires on every pointer move, which can be many times per frame. Keep the handler cheap, for example by storing the latest delta in a ref and applying it inside requestAnimationFrame. Avoid setState on every move, because each update re-renders the context subtree.

## 89: How do you change the role or description that assistive tech reads for a draggable?

useDraggable and useSortable accept an attributes option whose roleDescription string is announced in place of the default "draggable". Use it to describe the item more accurately, such as "sortable card" or "task". Keep the role and the instructions consistent so the user hears one clear description.

```jsx
const { attributes, listeners, setNodeRef } = useDraggable({
  id,
  attributes: { roleDescription: "task card" },
});
```

## 90: How do you reject a drop from a particular item?

Check the active item's data in onDragEnd and do nothing if the move is not allowed. You can also mark the droppable as disabled while the rule applies, by reading the active data through useDndContext. Rejecting in onDragEnd is simpler, but disabling the target gives the user visual feedback during the drag.

## 91: How do you prevent items from moving between two containers?

Check the container of the active item and the container of the over item in onDragOver, and skip the state update when they differ. Items that should stay in place can also use a custom collision detection that filters out the other container's droppables. The check lives in your code, because dnd kit has no built-in container rule.

## 92: How do you use a sortable list inside a scrollable panel?

Keep the scroll container as the parent of the list and let autoScroll move it near the edges. If the panel has a fixed height, make sure the items are inside it so the measured rectangles match what the user sees. Use restrictToFirstScrollableAncestor when the item should not leave the panel.

```jsx
<div style={{ height: 400, overflowY: "auto" }}>
  <DndContext modifiers={[restrictToFirstScrollableAncestor]}>
    {/* SortableContext and items */}
  </DndContext>
</div>
```

## 93: Can you have more than one DndContext on the same page?

Yes, each DndContext is an independent drag session, so a list and a separate board can each have their own. Items in one context cannot be dragged into another context, because each context only knows its own draggables and droppables. Use one context when items must move between areas, and separate contexts when they never should.

## 94: How do you render DragOverlay inside a portal?

Wrap DragOverlay's content in a portal when the overlay must escape an element with overflow hidden or a transform that breaks fixed positioning. DragOverlay itself renders into the place you put it, so you can use createPortal from react-dom around its children. Test the result with a scrolled container, because the overlay position is calculated from the pointer.

```jsx
import { createPortal } from "react-dom";

<DragOverlay>
  {activeItem ? createPortal(<Card item={activeItem} />, document.body) : null}
</DragOverlay>;
```

## 95: Can you drag an item from one DndContext into another?

No. A draggable only exists inside the context it was created in, so a drag cannot cross into a different DndContext. If two areas must share items, put both inside one context and make the areas separate droppables. Otherwise, copy the data into the other area on drop, using a shared state store.

## 96: How do you build nested sortable lists?

Use one DndContext for the whole tree, and a SortableContext for each level of children. Give every item a unique id across all levels, and store the tree in state. Moves that cross levels need custom logic in onDragOver and onDragEnd, because arrayMove only reorders within one array.

## 97: How do you handle files dragged from the operating system?

dnd kit only handles drags that start inside the page, through pointer and keyboard events. For files coming from the desktop, use the native HTML5 drop events, such as onDragOver and onDrop on the target element, with event.preventDefault() to allow the drop. Keep the two systems separate in your code, since they do not share events.

## 98: Can you put a form control inside a draggable element?

Yes, but make sure the control still works. Inputs, selects and textareas inside a draggable can be blocked by the listeners on the parent, so stop the pointer event from reaching them, or move the listeners to a handle. Test typing and selecting text inside the draggable, since focus and text selection can behave differently during a drag.

## 99: How do you use sortable strategies in a responsive grid?

Choose a strategy that matches the layout at the current breakpoint, and pass it to SortableContext as a prop. Because the strategy is a plain function value, you can switch it with a media query hook such as one built on window.matchMedia. Remeasure the items after a resize, so their positions match the new layout.

```jsx
const isWide = useMediaQuery("(min-width: 768px)");
const strategy = isWide ? rectSortingStrategy : verticalListSortingStrategy;

<SortableContext items={ids} strategy={strategy}>
  {children}
</SortableContext>;
```

## 100: How do you keep the sortable items array in sync with the server data?

Derive the items array from your server state, and update both the state and the server in onDragEnd. Refresh from the server after a failed save, so the list does not stay in an order that was never stored. Using the same array for the context and the rendered list keeps them consistent.

# Advanced Questions (101-150)

## 101: How does dnd kit keep track of draggables and droppables internally?

Each useDraggable, useDroppable and useSortable call registers a node and an id with the surrounding DndContext, which stores them in a registry. During a drag, the context reads the stored rectangles for the active item and each droppable, runs the collision algorithm, and publishes the result through context and events. Because the registry is the source of truth, a node that is never registered cannot be a drop target.

## 102: What does the measuring prop control?

The measuring prop on DndContext controls when dnd kit reads the size and position of the draggable and droppable elements. Reading layout is the expensive part of a drag, so the setting decides how often that work happens. Use it to trade accuracy for speed, especially on pages where items move during a drag.

```jsx
import {
  DndContext,
  MeasuringStrategy,
  MeasuringFrequency,
} from "@dnd-kit/core";

<DndContext
  measuring={{
    droppable: {
      strategy: MeasuringStrategy.Always,
      frequency: MeasuringFrequency.Optimized,
    },
  }}
>
  {children}
</DndContext>;
```

## 103: What is the difference between MeasuringStrategy.Always, WhileDragging and BeforeDragging?

BeforeDragging measures the droppables once, when the drag starts, which is the cheapest option and fine for static layouts. WhileDragging measures again during the drag, which handles lists that shift as items move. Always measures continuously, even outside a drag, which is the most accurate and the most expensive, so use it only when the layout changes without user input.

## 104: What does MeasuringFrequency control?

MeasuringFrequency sets how often the measurements run while the strategy is active. A numeric value means a fixed interval in milliseconds, and the Optimized value throttles measurement so it runs at a sensible rate without a fixed timer. Raise the interval when measurement shows up in a profile, and lower it only when the layout shifts quickly.

## 105: What is layoutShiftCompensation in autoScroll?

layoutShiftCompensation is an autoScroll option that corrects for the case where scrolling the container also moves the items under the pointer. Without it, the drop target can appear to jump as the list scrolls. Check the current autoScroll documentation for its default value, and turn it off explicitly when you measure the layout yourself.

## 106: How do you tune autoScroll?

autoScroll accepts an object with options such as threshold, acceleration and interval. threshold sets how close to the edge the pointer must be, as a fraction of the container size, before scrolling starts. acceleration controls how fast the scroll speeds up, and interval controls how often the scroll step runs, so you can make the feel smoother or more gentle.

```jsx
<DndContext
  autoScroll={{
    threshold: { x: 0.2, y: 0.2 },
    acceleration: 10,
  }}
>
  {children}
</DndContext>
```

## 107: How does autoScroll work with a virtualized list?

autoScroll moves the real scroll container, so it still works when a virtualizer controls the rendered rows. The problem is that off-screen rows are not mounted, so they are not droppables and cannot be the over target. Plan for the drop target to be a visible row, and make the virtualizer scroll to the target row when the pointer reaches the edge, if you need cross-list drops.

## 108: How do you keep a long drag from re-rendering the whole list?

Each pointer move updates the drag state in DndContext, and any component that reads that state re-renders. Keep the state reads narrow by using useDraggable and useSortable in leaf components, and memoize the rest of the list with React.memo. Move the heavy rendering of each item into its own memoized component, so only the items whose transform changed do real work.

## 109: Why wrap a sortable item in React.memo, and what breaks memoization?

React.memo skips a re-render when its props are equal to the last render, which helps when the parent list re-renders during a drag. It breaks when you pass a new object or a new function on every render, such as an inline style object or an inline handler. Hoist those values or wrap them in useCallback and useMemo so the memo check works.

## 110: Why should the sensors array be stable across renders?

useSensors builds a new array each time the component renders unless you memoize it, and DndContext may treat the new array as a change to its sensors. The safe pattern is to create the sensors once at module scope or inside useMemo with the same options. A stable reference avoids reattaching the sensor listeners on each render.

## 111: How do you find the source of a slow drag?

Start with the React DevTools Profiler, then record a drag in the browser performance panel to see whether the time goes to layout, to paint or to React rendering. Measure how many components render per pointer move, and check whether measurement or the collision algorithm dominates. Fix the largest cost first, and measure again after each change.

## 112: How do you virtualize a sortable list?

The sortable items array must contain every id, because the order of the whole list matters, but only the visible rows should be mounted. Use a virtualizer such as TanStack Virtual, render only the visible sortable items inside SortableContext, and make sure the items array still lists all ids in order. Expect some limits, such as dropping onto off-screen rows, and test the feel on large lists before committing to this approach.

## 113: How do you apply virtualization to a kanban board?

Virtualize each column's card list separately, and keep the column arrays as the full data set. The cards inside the visible part of each column are the only ones that can be drop targets, so cross-column moves to off-screen cards need the scroll position to change first. Many boards avoid the problem by making columns short enough to render fully, and virtualizing only very long columns.

## 114: How do you unit test a keyboard reorder in React Testing Library?

Use the keyboard sensor, because it does not depend on layout. Focus the drag handle, press Space to start, press the arrow key, and press Space again to drop. Then check that the order in the rendered list changed, and assert on the announcement text if you check accessibility.

```jsx
import { render, screen, fireEvent } from "@testing-library/react";

test("moves an item down with the keyboard", async () => {
  render(<SortableList initialItems={["a", "b", "c"]} />);

  const handle = screen.getByRole("button", { name: /drag a/i });
  handle.focus();
  fireEvent.keyDown(handle, { key: " ", code: "Space" });
  fireEvent.keyDown(handle, { key: "ArrowDown", code: "ArrowDown" });
  fireEvent.keyDown(handle, { key: " ", code: "Space" });

  // assert the new order here
});
```

Keyboard events in jsdom do not always trigger the same activation path, so check the result against a real browser test as well.

## 115: Why is it hard to test pointer drags in jsdom?

jsdom has no layout engine, so getBoundingClientRect returns zeros, and dnd kit cannot compute real collisions. Pointer events are also simulated, so the activation constraints and the timing differ from a browser. Mock the rectangles if you need a unit test of your reorder logic, and push the real pointer behavior into end-to-end tests.

## 116: How do you test drag and drop end to end?

Use Playwright or Cypress against a real browser, where layout and pointer events are real. Playwright's mouse.down, mouse.move with steps, and mouse.up reproduce a drag, and the test can check the DOM order afterwards. Give the handles stable test ids or accessible names, so the selectors do not depend on styling.

## 117: How do you use dnd kit in a Next.js App Router project?

The hooks and components of dnd kit need the browser, so any file that renders DndContext or calls its hooks must start with the 'use client' directive. Server components can render the page, and pass the data to a client component that owns the drag and drop. Keep the client boundary as small as the board itself.

```jsx
"use client";

import { DndContext } from "@dnd-kit/core";

export default function Board({ columns }) {
  return <DndContext>{/* columns and cards */}</DndContext>;
}
```

## 118: How do you avoid hydration mismatches with dnd kit?

dnd kit generates ids for accessibility attributes, and automatically generated ids can differ between the server render and the client render. Pass a stable id prop to DndContext, such as the board id, so the attributes match on both sides. Also make sure the item list renders the same data on the server and the client, since a different order will cause a mismatch.

## 119: Should you load a drag and drop board with ssr set to false?

Sometimes it helps. Next.js dynamic imports with ssr set to false skip the server render for the board, which removes any hydration risk, at the cost of a blank area until the client loads. Use it when the board cannot render a stable server version, and prefer a stable id first, since it keeps the board visible on the server.

```jsx
import dynamic from "next/dynamic";

const Board = dynamic(() => import("./Board"), { ssr: false });
```

## 120: How does dnd kit compare with react-beautiful-dnd?

react-beautiful-dnd was built for reorderable lists with a strong animation model, and it required a fixed structure of droppables and draggables. dnd kit is lower level, so it does not impose a list model, and it works for free movement, grids and multiple containers. react-beautiful-dnd is no longer maintained by Atlassian, so new projects usually choose dnd kit or another actively maintained library.

## 121: How does dnd kit compare with pragmatic-drag-and-drop?

Both are maintained and framework aware, but they take different approaches. pragmatic-drag-and-drop from Atlassian is a small, framework agnostic core that works through an event based model and optional adapters, and it is designed for performance on large documents. dnd kit ships React hooks and components and a larger set of ready-made sorting and modifier helpers, which often makes a React app faster to build.

## 122: Why is react-beautiful-dnd a poor choice for a new project?

Atlassian stopped actively developing it and archived the repository, and it relied on findDOMNode, which React StrictMode flags. Teams that use it today often move to a maintained fork such as @hello-pangea/dnd or to another library. For a new React project, pick a library that is actively maintained and has a current React adapter.

## 123: What is the status of @dnd-kit/react, and how do you check the version?

@dnd-kit/react is the newer React adapter built on @dnd-kit/dom and @dnd-kit/abstract. At the time of writing, its npm version is 0.5.x and its README labels it stable, while @dnd-kit/core is at 6.3.x. Check npm view @dnd-kit/react version and the changelog before you choose, because the newer packages are still changing quickly.

```bash
npm view @dnd-kit/react version
npm view @dnd-kit/core version
```

## 124: What is DragDropProvider in @dnd-kit/react?

This answer uses the @dnd-kit/react API. DragDropProvider replaces DndContext in the newer library, and it wraps the drag and drop area and manages its sensors, plugins and events. Its onDragEnd receives an event object with a canceled flag and an operation object that holds the source and target.

```jsx
// @dnd-kit/react API
import { DragDropProvider } from "@dnd-kit/react";

<DragDropProvider
  onDragEnd={(event) => {
    if (event.canceled) return;
    // event.operation.source and event.operation.target describe the move
  }}
>
  {children}
</DragDropProvider>;
```

## 125: How do you import the sortable hook in @dnd-kit/react?

This answer uses the @dnd-kit/react API. The useSortable hook is exported from the subpath @dnd-kit/react/sortable, not from the main entry point, and it is used inside a DragDropProvider in the same way. Check the package readme for the current exports, because subpath names can change in pre-1.0 releases.

```jsx
// @dnd-kit/react API: only the import path is shown here
import { useSortable } from "@dnd-kit/react/sortable";
```

## 126: What is @dnd-kit/dom, and how does it relate to @dnd-kit/react?

@dnd-kit/dom is the framework agnostic DOM layer that the newer library is built on, and @dnd-kit/react is a thin adapter over it for React. The README recommends using a framework adapter in most cases rather than @dnd-kit/dom directly. This is part of the newer @dnd-kit/react API, not the core API that most codebases use today.

## 127: How do you migrate from @dnd-kit/core to @dnd-kit/react?

There is no drop in migration. The provider, hook names, events and the sortable import path differ, so you move one feature at a time and keep a test for each drag behavior. Check the current documentation for the event payload shape before you rewrite your handlers, because the newer API is still pre-1.0.

## 128: How do you keep focus sensible after a keyboard drop?

After a keyboard drop, focus should stay on the moved item's handle, so the user can keep reordering or move on in a predictable way. The restoreFocus option handles the common case, and you can also call focus on the handle in a useEffect when the item's index changes. Test with a screen reader, because focus loss is the most common complaint about custom keyboard drag.

## 129: How does dnd kit keep a drag going when the pointer leaves the element?

The pointer sensor listens for move and up events on the document, not only on the draggable element. That is why a drag keeps tracking when the pointer moves outside the card or the list. If you write a custom sensor, keep the same approach, or the drag stops as soon as the pointer leaves the element.

## 130: How do you handle drag inside a zoomed or scaled container?

A CSS transform with scale on an ancestor changes the size of the screen pixels relative to the layout pixels. Pointer deltas are in screen pixels, so the dragged item moves faster or slower than the pointer. Write a custom modifier that divides the delta by the scale factor, or use the scale values dnd kit provides, and test at several zoom levels.

## 131: Can you drag across an iframe boundary?

No. Pointer events do not leave an iframe into the parent document, so a drag that starts inside an iframe cannot be tracked by a DndContext outside it, and the reverse is also true. Keep the drag area inside one document, and use the native HTML5 drag and drop API if you must move items between frames.

## 132: What happens if a component unmounts in the middle of a drag?

The drag context is removed with its children, and the registered listeners are cleaned up, so the drag ends without a callback. If your onDragEnd would update state for an unmounted component, the update is dropped and may hide a bug. Guard long running updates in onDragEnd, and avoid starting a drag on an element that may disappear, such as a card that is being deleted.

## 133: Why can onDragEnd see stale state, and how do you avoid it?

If onDragEnd is created during an earlier render, it captures the values of that render, so it may read an old array. Use the functional form of the state setter, such as setItems((prev) => ...), or read from a ref that always holds the latest value. This avoids reordering against an outdated copy of the list.

```jsx
function handleDragEnd({ active, over }) {
  if (!over) return;
  setItems((prev) =>
    arrayMove(prev, prev.indexOf(active.id), prev.indexOf(over.id)),
  );
}
```

## 134: How do you implement undo for a drop?

Keep a history stack of previous states in your own store. Before each drop, push the current array, and on undo, pop it and set it as the current state. Store only the ids and the order, not the rendered output, so the history stays small.

## 135: How do you handle optimistic updates for a sortable list?

Update the local state in onDragEnd right away, send the change to the server, and keep the previous order so you can restore it if the save fails. Show a small error message on rollback, so the user knows why the card jumped back. This keeps the drag feeling instant while still protecting the stored order.

## 136: How do you handle another user changing the list while a drag is in progress?

Avoid changing the items array in the middle of a drag, because the new ids can make the over target point to a stale item. Queue the incoming update, or apply it after onDragEnd, and reconcile the result by id rather than by index. Show a notice if the item you were moving was deleted in the meantime.

## 137: How do you build a drop to delete zone?

Create a droppable with a fixed id such as trash, and render it as a visible target, often with a trash icon that appears while a drag is active. In onDragEnd, if over.id is trash, remove the item from state and send a delete request. Make the delete reversible if the data is important.

```jsx
function handleDragEnd({ active, over }) {
  if (over?.id === "trash") {
    setItems((prev) => prev.filter((item) => item.id !== active.id));
  }
}
```

## 138: How do you handle items with different sizes in a sortable grid?

Use rectSortingStrategy, and keep measuring responsive to layout changes with a measuring strategy such as WhileDragging. Tall items can otherwise make the nearest-center calculation pick the wrong slot. Test the grid with real content sizes, since placeholder cards usually hide the problem.

## 139: How do you debug a drop that lands in the wrong place?

Log event.over and the collision results from useDndContext while you drag, to see which droppable dnd kit chose. Check the rectangles in the browser DevTools, because a parent with overflow hidden or a transform can hide part of an item. Then compare collision algorithms, and switch to pointerWithin, closestCenter or closestCorners to see which one fits the layout.

## 140: Why does a DragOverlay appear in the wrong place inside a transformed parent?

A parent with a transform, filter or perspective creates a new containing block for position fixed. The overlay is positioned relative to that parent instead of the viewport, so it looks offset. Render the overlay through a portal to document.body, as shown in the portal question, or remove the transform from the ancestor.

## 141: How do you build a tree where dragging to the right nests an item?

Use the horizontal drag offset, which is the transform x value of the active item, to compute the depth change. Map the depth to a new parent in onDragEnd or onDragMove, and update the flat list of nodes with their depth and parent id. Keep the tree flat in state, since arrayMove works on flat arrays.

## 142: How do you keep a large sortable list usable for keyboard users?

Each keyboard step moves one item by one slot, so moving far takes many key presses. Add a shortcut for moving to the top or bottom, or provide a move menu with explicit position choices. Keep the announcements short, so the screen reader does not repeat a long list on every step.

## 143: A sortable list jitters while dragging. How do you diagnose it?

Check whether the items change size or position during the drag, for example from a hover effect, a font that loads late or a layout animation. Remove the transition on the dragged item and make sure the items use the transform values from useSortable instead of their own margins. Then try MeasuringStrategy.WhileDragging if the layout shifts while the drag is active.

## 144: Items snap back after a drop. What do you check?

The most common cause is that onDragEnd does not update state, or updates it to the old order. Log the active and over ids, and confirm the arrayMove indexes are correct and that the array passed to SortableContext is the one you updated. Also check for an early return when active.id equals over.id, and for a server refresh that overwrote the new order.

## 145: Outline the design for a Trello-style board with dnd kit.

Model the board as columns with ordered card id arrays, plus a card map keyed by id. Render one droppable column per list, with a SortableContext for its cards, and use onDragOver to move cards across columns and onDragEnd to reorder within a column. Persist each move with an optimistic update, keep a history for undo, and add a DragOverlay for the preview.

## 146: A tall-card board drops onto the wrong card. How do you fix it?

closestCenter compares centers, which feels wrong when cards differ a lot in height. Try closestCorners, which compares the corners of the dragged item, or pointerWithin, which uses the pointer location. Make sure the card sizes are measured correctly, because the collision result depends on those rectangles.

## 147: A drag works on desktop but not on mobile Safari. What do you look at?

Look first at touch-action, which must be none on the handle, and then at the sensor. A TouchSensor or PointerSensor with a delay constraint often fixes the conflict with scrolling. Test on a real iPhone, because the desktop emulator does not match Safari's touch behavior.

## 148: How would you start a sortable list with the @dnd-kit/react API?

This answer uses the @dnd-kit/react API. Wrap the list in a DragDropProvider, render the items with the sortable hook from @dnd-kit/react/sortable, and handle the move in onDragEnd using the event payload. Check the package readme for the current hook return values, because the newer API is still pre-1.0 and the details are changing.

```jsx
// @dnd-kit/react API: outline only
import { DragDropProvider } from "@dnd-kit/react";
import { useSortable } from "@dnd-kit/react/sortable";
```

## 149: How do you choose between @dnd-kit/core and @dnd-kit/react for a new project?

For a production app today, @dnd-kit/core has the larger body of examples, answers and third party guides, and it is the version most projects use. @dnd-kit/react is newer and its npm package is still at 0.x, so its API may change, but it is the direction the project has been developing. Choose based on how much you need to rely on stable APIs, and check the current status on npm and in the docs before you start.

## 150: What should you check before shipping a drag and drop feature?

Test pointer, touch and keyboard drags in real browsers, including a screen reader pass for the announcements and focus. Confirm that onDragEnd updates state and the server correctly, including cancel, null over and failed saves. Check performance with a long list, look at the layout on small screens and zoomed pages, and confirm that the feature works after a server render in Next.js.
