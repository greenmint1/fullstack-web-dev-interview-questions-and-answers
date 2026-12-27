# Semantic UI React Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target `semantic-ui-react` 2.1.5, the current `latest` npm release, with notes on the `3.0.0-beta.2` pre-release where it changes things. The package declares React 16.8 to 18 as its peer range, and its last stable release dates from December 2023, so the advanced section covers its maintenance status and React 19 support in detail.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Semantic UI React, and how is it different from Semantic UI?](#1-what-is-semantic-ui-react-and-how-is-it-different-from-semantic-ui)
- [2: How do you install and set up Semantic UI React?](#2-how-do-you-install-and-set-up-semantic-ui-react)
- [3: Why do the components look unstyled until you add the CSS?](#3-why-do-the-components-look-unstyled-until-you-add-the-css)
- [4: What does the semantic-ui-css package provide?](#4-what-does-the-semantic-ui-css-package-provide)
- [5: How do you render a basic Button?](#5-how-do-you-render-a-basic-button)
- [6: What is a shorthand prop?](#6-what-is-a-shorthand-prop)
- [7: How do you use the icon and content shorthand props on a Button?](#7-how-do-you-use-the-icon-and-content-shorthand-props-on-a-button)
- [8: What does the as prop do?](#8-what-does-the-as-prop-do)
- [9: How do color props work on Button and similar components?](#9-how-do-color-props-work-on-button-and-similar-components)
- [10: How do size props work?](#10-how-do-size-props-work)
- [11: What is Container for?](#11-what-is-container-for)
- [12: How do Grid, Grid.Row and Grid.Column work together?](#12-how-do-grid-gridrow-and-gridcolumn-work-together)
- [13: What is a Segment?](#13-what-is-a-segment)
- [14: How do you show a success or error message?](#14-how-do-you-show-a-success-or-error-message)
- [15: How do you add an icon to an Input?](#15-how-do-you-add-an-icon-to-an-input)
- [16: How does Icon work?](#16-how-does-icon-work)
- [17: What is Label used for?](#17-what-is-label-used-for)
- [18: What does Image provide?](#18-what-does-image-provide)
- [19: How do you build a navigation bar with Menu and Menu.Item?](#19-how-do-you-build-a-navigation-bar-with-menu-and-menuitem)
- [20: How do you build a basic form?](#20-how-do-you-build-a-basic-form)
- [21: How do onSubmit and onChange work on Form?](#21-how-do-onsubmit-and-onchange-work-on-form)
- [22: How do you use Checkbox?](#22-how-do-you-use-checkbox)
- [23: How do you configure a Dropdown?](#23-how-do-you-configure-a-dropdown)
- [24: What are the parts of a Card?](#24-what-are-the-parts-of-a-card)
- [25: How do you build a table with Table?](#25-how-do-you-build-a-table-with-table)
- [26: How does Modal open and close?](#26-how-does-modal-open-and-close)
- [27: What are Modal.Header, Modal.Content and Modal.Actions for?](#27-what-are-modalheader-modalcontent-and-modalactions-for)
- [28: How does Message let a user dismiss it?](#28-how-does-message-let-a-user-dismiss-it)
- [29: How do you show a Popup on hover?](#29-how-do-you-show-a-popup-on-hover)
- [30: What does Statistic render?](#30-what-does-statistic-render)
- [31: What is Progress for?](#31-what-is-progress-for)
- [32: What is Rating?](#32-what-is-rating)
- [33: How does Accordion take its sections?](#33-how-does-accordion-take-its-sections)
- [34: How does Tab work?](#34-how-does-tab-work)
- [35: How do you build a sidebar layout with Sidebar?](#35-how-do-you-build-a-sidebar-layout-with-sidebar)
- [36: How does Header handle its text and icon?](#36-how-does-header-handle-its-text-and-icon)
- [37: What does Divider do?](#37-what-does-divider-do)
- [38: How do you build breadcrumbs?](#38-how-do-you-build-breadcrumbs)
- [39: What are Step and Step.Group?](#39-what-are-step-and-stepgroup)
- [40: What is Pagination in Semantic UI React?](#40-what-is-pagination-in-semantic-ui-react)
- [41: What is the Search component?](#41-what-is-the-search-component)
- [42: What is Placeholder for?](#42-what-is-placeholder-for)
- [43: How do you use Radio buttons?](#43-how-do-you-use-radio-buttons)
- [44: What is the Confirm addon?](#44-what-is-the-confirm-addon)
- [45: What is the Portal addon?](#45-what-is-the-portal-addon)
- [46: How are Semantic UI React types exported for TypeScript?](#46-how-are-semantic-ui-react-types-exported-for-typescript)
- [47: How do you add your own class name to a Semantic UI component?](#47-how-do-you-add-your-own-class-name-to-a-semantic-ui-component)
- [48: What is Button.Or and Button.Group used for?](#48-what-is-buttonor-and-buttongroup-used-for)
- [49: What does the fluid prop do?](#49-what-does-the-fluid-prop-do)
- [50: How do disabled and loading work on Button?](#50-how-do-disabled-and-loading-work-on-button)

### Moderate Questions (51-100)

- [51: What is the difference between controlled and uncontrolled components here?](#51-what-is-the-difference-between-controlled-and-uncontrolled-components-here)
- [52: How does auto-controlled state work?](#52-how-does-auto-controlled-state-work)
- [53: What is the mistake when mixing value and defaultValue?](#53-what-is-the-mistake-when-mixing-value-and-defaultvalue)
- [54: How do you handle onChange for a Dropdown with multiple?](#54-how-do-you-handle-onchange-for-a-dropdown-with-multiple)
- [55: How do you let users add their own options to a Dropdown?](#55-how-do-you-let-users-add-their-own-options-to-a-dropdown)
- [56: How do you build a validated form with Form?](#56-how-do-you-build-a-validated-form-with-form)
- [57: How do you connect react-hook-form to Semantic UI React fields?](#57-how-do-you-connect-react-hook-form-to-semantic-ui-react-fields)
- [58: What does Form.Field do?](#58-what-does-formfield-do)
- [59: How do you lay out a form as a row of fields?](#59-how-do-you-lay-out-a-form-as-a-row-of-fields)
- [60: How do you add a checkbox to a Form?](#60-how-do-you-add-a-checkbox-to-a-form)
- [61: How do you make a Table sortable?](#61-how-do-you-make-a-table-sortable)
- [62: How do you control the open state of a Modal from another component?](#62-how-do-you-control-the-open-state-of-a-modal-from-another-component)
- [63: How do you open a Modal with a form inside it?](#63-how-do-you-open-a-modal-with-a-form-inside-it)
- [64: How do you show a popup that you open from code, not from hover?](#64-how-do-you-show-a-popup-that-you-open-from-code-not-from-hover)
- [65: How do you keep Tab content mounted or unmounted?](#65-how-do-you-keep-tab-content-mounted-or-unmounted)
- [66: How do you keep several Accordion panels open at once?](#66-how-do-you-keep-several-accordion-panels-open-at-once)
- [67: How do you add a loading state to a Dropdown with remote options?](#67-how-do-you-add-a-loading-state-to-a-dropdown-with-remote-options)
- [68: How do you use Search with a remote API?](#68-how-do-you-use-search-with-a-remote-api)
- [69: What does Input with action do?](#69-what-does-input-with-action-do)
- [70: How do you use Checkbox inside a list of selectable items?](#70-how-do-you-use-checkbox-inside-a-list-of-selectable-items)
- [71: How do you render a Grid that stacks on phones?](#71-how-do-you-render-a-grid-that-stacks-on-phones)
- [72: How do you make a Menu responsive with a mobile toggle?](#72-how-do-you-make-a-menu-responsive-with-a-mobile-toggle)
- [73: How do you show a list of errors with Message?](#73-how-do-you-show-a-list-of-errors-with-message)
- [74: How do you use Transition with Semantic UI React?](#74-how-do-you-use-transition-with-semantic-ui-react)
- [75: How do you use Portal to escape a clipped parent?](#75-how-do-you-use-portal-to-escape-a-clipped-parent)
- [76: How do you use Semantic UI React with Next.js App Router?](#76-how-do-you-use-semantic-ui-react-with-nextjs-app-router)
- [77: What is the Pages Router setup for the stylesheet?](#77-what-is-the-pages-router-setup-for-the-stylesheet)
- [78: Does Semantic UI React render on the server?](#78-does-semantic-ui-react-render-on-the-server)
- [79: How do you avoid hydration errors with Portal or Modal?](#79-how-do-you-avoid-hydration-errors-with-portal-or-modal)
- [80: How does tree shaking work for semantic-ui-react?](#80-how-does-tree-shaking-work-for-semantic-ui-react)
- [81: How big is the dependency footprint?](#81-how-big-is-the-dependency-footprint)
- [82: Why do you need semantic-ui-css if you use this library?](#82-why-do-you-need-semantic-ui-css-if-you-use-this-library)
- [83: How do you load a custom Semantic UI theme?](#83-how-do-you-load-a-custom-semantic-ui-theme)
- [84: What is theme.config used for?](#84-what-is-themeconfig-used-for)
- [85: How do you override a Semantic UI style without rebuilding the theme?](#85-how-do-you-override-a-semantic-ui-style-without-rebuilding-the-theme)
- [86: Why do you sometimes see style conflicts with Tailwind or other reset CSS?](#86-why-do-you-sometimes-see-style-conflicts-with-tailwind-or-other-reset-css)
- [87: How do you write a unit test for a Form submit handler?](#87-how-do-you-write-a-unit-test-for-a-form-submit-handler)
- [88: How do you test a component that uses Modal in Jest?](#88-how-do-you-test-a-component-that-uses-modal-in-jest)
- [89: How do you test a Dropdown selection?](#89-how-do-you-test-a-dropdown-selection)
- [90: How do you mock Popper-based components in tests?](#90-how-do-you-mock-popper-based-components-in-tests)
- [91: How do you keep Semantic UI markup accessible?](#91-how-do-you-keep-semantic-ui-markup-accessible)
- [92: Is the Dropdown keyboard accessible?](#92-is-the-dropdown-keyboard-accessible)
- [93: How do you handle focus when a Modal opens?](#93-how-do-you-handle-focus-when-a-modal-opens)
- [94: How do you reduce re-renders on a large Dropdown or Table?](#94-how-do-you-reduce-re-renders-on-a-large-dropdown-or-table)
- [95: How do you use Sticky in a page?](#95-how-do-you-use-sticky-in-a-page)
- [96: What is the Ref component and when do you need it?](#96-what-is-the-ref-component-and-when-do-you-need-it)
- [97: How do you pass a router link as the as value for a Menu.Item?](#97-how-do-you-pass-a-router-link-as-the-as-value-for-a-menuitem)
- [98: How do you handle the event object types in TypeScript handlers?](#98-how-do-you-handle-the-event-object-types-in-typescript-handlers)
- [99: Does Semantic UI React include a date picker or data grid?](#99-does-semantic-ui-react-include-a-date-picker-or-data-grid)
- [100: How do you keep the Semantic UI version consistent across packages?](#100-how-do-you-keep-the-semantic-ui-version-consistent-across-packages)

### Advanced Questions (101-150)

- [101: How does Semantic UI React decide between a controlled and an uncontrolled value?](#101-how-does-semantic-ui-react-decide-between-a-controlled-and-an-uncontrolled-value)
- [102: Why do Semantic UI React components use class inheritance instead of higher-order components?](#102-why-do-semantic-ui-react-components-use-class-inheritance-instead-of-higher-order-components)
- [103: How does getElementType pick the rendered element?](#103-how-does-getelementtype-pick-the-rendered-element)
- [104: What does createShorthand do?](#104-what-does-createshorthand-do)
- [105: How do getUnhandledProps and htmlProps affect what reaches the DOM?](#105-how-do-getunhandledprops-and-htmlprops-affect-what-reaches-the-dom)
- [106: What is @semantic-ui-react/event-stack used for?](#106-what-is-semantic-ui-reactevent-stack-used-for)
- [107: How do Popup and Portal position their content?](#107-how-do-popup-and-portal-position-their-content)
- [108: Does Semantic UI React 2.1.5 use findDOMNode?](#108-does-semantic-ui-react-215-use-finddomnode)
- [109: How does React 19 compatibility look today?](#109-how-does-react-19-compatibility-look-today)
- [110: What are the defaultProps warnings with React 19?](#110-what-are-the-defaultprops-warnings-with-react-19)
- [111: What does the v3 beta change about refs?](#111-what-does-the-v3-beta-change-about-refs)
- [112: What else does the v3 beta remove or move?](#112-what-else-does-the-v3-beta-remove-or-move)
- [113: Is 3.0.0-beta.2 a safe upgrade?](#113-is-300-beta2-a-safe-upgrade)
- [114: What does the Ref removal mean for existing code?](#114-what-does-the-ref-removal-mean-for-existing-code)
- [115: What is the difference between Semantic UI and Fomantic UI?](#115-what-is-the-difference-between-semantic-ui-and-fomantic-ui)
- [116: How do you use Fomantic UI CSS with Semantic UI React?](#116-how-do-you-use-fomantic-ui-css-with-semantic-ui-react)
- [117: How do you theme Semantic UI with LESS variables?](#117-how-do-you-theme-semantic-ui-with-less-variables)
- [118: Does Semantic UI React support dark mode?](#118-does-semantic-ui-react-support-dark-mode)
- [119: How do you handle the content shorthand safely with user input?](#119-how-do-you-handle-the-content-shorthand-safely-with-user-input)
- [120: Can as create an XSS risk?](#120-can-as-create-an-xss-risk)
- [121: How does Table handle large data sets?](#121-how-does-table-handle-large-data-sets)
- [122: What does Dropdown lazyLoad change?](#122-what-does-dropdown-lazyload-change)
- [123: How do minCharacters, searchQuery and noResultsMessage interact in Dropdown?](#123-how-do-mincharacters-searchquery-and-noresultsmessage-interact-in-dropdown)
- [124: How do you customize how Search results look?](#124-how-do-you-customize-how-search-results-look)
- [125: How do Transition props control mounting?](#125-how-do-transition-props-control-mounting)
- [126: What do closeOnChange, closeOnBlur and selectOnBlur control on Dropdown?](#126-what-do-closeonchange-closeonblur-and-selectonblur-control-on-dropdown)
- [127: How do you customize the chips shown in a multiple Dropdown?](#127-how-do-you-customize-the-chips-shown-in-a-multiple-dropdown)
- [128: How do you put interactive content inside a Popup?](#128-how-do-you-put-interactive-content-inside-a-popup)
- [129: What does hideOnScroll do?](#129-what-does-hideonscroll-do)
- [130: How do you offset a Popup from its trigger?](#130-how-do-you-offset-a-popup-from-its-trigger)
- [131: What does the target prop on Sidebar do?](#131-what-does-the-target-prop-on-sidebar-do)
- [132: How do width and direction change a Sidebar?](#132-how-do-width-and-direction-change-a-sidebar)
- [133: What are the toggle, slider and radio variants of Checkbox?](#133-what-are-the-toggle-slider-and-radio-variants-of-checkbox)
- [134: How do you build a select-all checkbox with indeterminate?](#134-how-do-you-build-a-select-all-checkbox-with-indeterminate)
- [135: How do label and labelPosition work on Input?](#135-how-do-label-and-labelposition-work-on-input)
- [136: What does the focus prop on Input do?](#136-what-does-the-focus-prop-on-input-do)
- [137: How do you show a validation state on a whole Form?](#137-how-do-you-show-a-validation-state-on-a-whole-form)
- [138: What does Step with ordered change?](#138-what-does-step-with-ordered-change)
- [139: What are horizontal and inverted on Statistic?](#139-what-are-horizontal-and-inverted-on-statistic)
- [140: What do total, precision and autoSuccess do on Progress?](#140-what-do-total-precision-and-autosuccess-do-on-progress)
- [141: How do you use Rating as a form input?](#141-how-do-you-use-rating-as-a-form-input)
- [142: What do closeOnDimmerClick and dimmer do on Modal?](#142-what-do-closeondimmerclick-and-dimmer-do-on-modal)
- [143: How do you use Menu with tabular and widths?](#143-how-do-you-use-menu-with-tabular-and-widths)
- [144: How do selectable, headerRows and footerRow change a Table?](#144-how-do-selectable-headerrows-and-footerrow-change-a-table)
- [145: How does Card decide whether it is a link?](#145-how-does-card-decide-whether-it-is-a-link)
- [146: What are attached, hidden and visible on Message?](#146-what-are-attached-hidden-and-visible-on-message)
- [147: Why do Semantic UI React tests break after a CSS update?](#147-why-do-semantic-ui-react-tests-break-after-a-css-update)
- [148: How do you migrate a large app away from Semantic UI React?](#148-how-do-you-migrate-a-large-app-away-from-semantic-ui-react)
- [149: How do you map common Semantic UI React components to maintained alternatives?](#149-how-do-you-map-common-semantic-ui-react-components-to-maintained-alternatives)
- [150: When is it still reasonable to use Semantic UI React?](#150-when-is-it-still-reasonable-to-use-semantic-ui-react)

---

# Easy Questions (1-50)

## 1: What is Semantic UI React, and how is it different from Semantic UI?

Semantic UI React is a set of React components that render the HTML structure and class names expected by Semantic UI. Semantic UI is the CSS framework, and the React package gives you components such as `Button`, `Form` and `Modal` that produce its markup. It does not ship CSS itself. You load the styles separately, usually through the `semantic-ui-css` package.

## 2: How do you install and set up Semantic UI React?

Install the React package and the CSS package, then import the stylesheet once in your app entry point. The components work without the stylesheet, but they will be unstyled.

```bash
npm install semantic-ui-react semantic-ui-css
```

```tsx
import "semantic-ui-css/semantic.min.css";
import { Button } from "semantic-ui-react";

export default function App() {
  return <Button primary>Save</Button>;
}
```

## 3: Why do the components look unstyled until you add the CSS?

Semantic UI React only renders elements with Semantic UI class names, such as `ui button primary`. The visual rules live in the CSS, so without a stylesheet the browser shows plain elements. The README says this directly: no CSS is included, which lets you load any Semantic UI theme on top.

## 4: What does the semantic-ui-css package provide?

It is the compiled Semantic UI 2.x stylesheet and its assets, published as an npm package. You import `semantic-ui-css/semantic.min.css` or the unminified `semantic.css`. It is a separate dependency from `semantic-ui-react`, so you can update or swap it on its own.

## 5: How do you render a basic Button?

Import `Button` from the package root and pass the text as children. Boolean props such as `primary` or `basic` add Semantic UI modifier classes.

```tsx
import { Button } from "semantic-ui-react";

export function Save() {
  return <Button primary>Save</Button>;
}
```

## 6: What is a shorthand prop?

A shorthand prop lets you pass a string, number or object to a sub-part of a component and have the library create the element for you. For example, `icon="search"` on `Button` creates an `Icon` with that name. Shorthand keeps simple markup short, and you can always fall back to passing a full element.

## 7: How do you use the icon and content shorthand props on a Button?

Pass a string to `icon` to get an icon, and `content` to set the label text. The `content` prop is handy when you want the text as a prop, not as children.

```tsx
import { Button } from "semantic-ui-react";

export function Search() {
  return <Button icon="search" content="Search" primary />;
}
```

## 8: What does the as prop do?

`as` changes the element or component that a Semantic UI component renders. `<Button as="a" href="/docs">` renders an anchor with button styling. You can pass a custom component too, which is how you combine Semantic UI styling with a router link.

## 9: How do color props work on Button and similar components?

Most components accept a `color` prop with names such as `red`, `teal` or `blue`. Some colors also have shortcut boolean props, like `primary`, `secondary`, `positive` and `negative`. These props only add class names, so the actual colors come from the CSS theme you load.

## 10: How do size props work?

Components accept a `size` prop with values such as `mini`, `tiny`, `small`, `large`, `big`, `huge` and `massive`. The value maps to a Semantic UI class like `ui large button`. Modal uses the same names but has a narrower set, including `fullscreen`.

## 11: What is Container for?

`Container` centers page content and limits its width to a Semantic UI breakpoint. Wrap your page content in it so headings, grids and forms share the same width.

```tsx
import { Container, Header } from "semantic-ui-react";

export function Page() {
  return (
    <Container>
      <Header as="h1">Dashboard</Header>
    </Container>
  );
}
```

## 12: How do Grid, Grid.Row and Grid.Column work together?

`Grid` is the layout wrapper, `Grid.Row` holds a horizontal line and `Grid.Column` holds one cell. Use `columns` on `Grid` to set the number of equal columns, and `width` on `Grid.Column` to set how many of the twelve grid units a column spans.

```tsx
import { Grid } from "semantic-ui-react";

export function TwoColumns() {
  return (
    <Grid columns={2}>
      <Grid.Column width={10}>Main</Grid.Column>
      <Grid.Column width={6}>Sidebar</Grid.Column>
    </Grid>
  );
}
```

## 13: What is a Segment?

`Segment` is a box that groups related content with a border and padding. It is the basic building block for cards of content on a page. Modifiers such as `raised`, `stacked` and `padded` change how it looks.

## 14: How do you show a success or error message?

Use `Message`. Set `positive` for success, `negative` for an error, or `info` and `warning` for other states. Add `header` and `content` shorthand props, or pass children.

```tsx
import { Message } from "semantic-ui-react";

export function Saved() {
  return <Message positive header="Saved" content="Your changes are stored." />;
}
```

## 15: How do you add an icon to an Input?

Use the `icon` prop on `Input` with an icon name, and add `iconPosition="left"` if you want the icon on the left. The icon is rendered inside the input with the correct Semantic UI classes.

```tsx
import { Input } from "semantic-ui-react";

export function SearchBox() {
  return <Input icon="search" iconPosition="left" placeholder="Search" />;
}
```

## 16: How does Icon work?

`Icon` renders an `<i>` element with a Semantic UI icon class. Pass the icon name as the `name` prop, for example `<Icon name="user" />`. The glyphs come from the Semantic UI CSS, so the same stylesheet import covers icons.

## 17: What is Label used for?

`Label` is a small tag for status, counts or tags. It accepts `color`, `size`, `basic` and `circular`. Pass a `Label` as a child of another component, such as a `Button`, to show a count badge.

## 18: What does Image provide?

`Image` renders an `<img>` with Semantic UI sizing and shape classes. Use `size`, `rounded`, `circular` and `avatar` to change how it looks. Pass `src` as a normal prop, since the image is a plain `<img>` with the Semantic UI classes added.

## 19: How do you build a navigation bar with Menu and Menu.Item?

`Menu` is the container, and `Menu.Item` is each link. Use `active` to mark the current item and `onClick` to handle selection. Add `pointing` or `secondary` for a different look.

```tsx
import { useState } from "react";
import { Menu } from "semantic-ui-react";

export function NavBar() {
  const [active, setActive] = useState("home");
  return (
    <Menu pointing secondary>
      <Menu.Item
        name="home"
        active={active === "home"}
        onClick={() => setActive("home")}
      />
      <Menu.Item
        name="docs"
        active={active === "docs"}
        onClick={() => setActive("docs")}
      />
    </Menu>
  );
}
```

## 20: How do you build a basic form?

Wrap fields in `Form`, then use `Form.Input` and `Form.Button`. `Form.Input` renders a labeled input, and `Form.Button` renders a submit button styled to match.

```tsx
import { Form } from "semantic-ui-react";

export function Login() {
  return (
    <Form>
      <Form.Input label="Email" placeholder="you@example.com" />
      <Form.Button primary>Sign in</Form.Button>
    </Form>
  );
}
```

## 21: How do onSubmit and onChange work on Form?

`Form` calls `onSubmit(event, data)` when the form is submitted, and `data` holds the current field values. Field components call `onChange(event, data)`, where `data.value` is the new value. The `data` argument holds the values, so you can read them without querying the DOM.

## 22: How do you use Checkbox?

`Checkbox` takes a `label` and either `checked` with `onChange` for control, or `defaultChecked` for an uncontrolled start value. The `onChange` handler receives `(event, data)` where `data.checked` is the new state.

```tsx
import { useState } from "react";
import { Checkbox } from "semantic-ui-react";

export function Terms() {
  const [accepted, setAccepted] = useState(false);
  return (
    <Checkbox
      label="I accept the terms"
      checked={accepted}
      onChange={(_e, data) => setAccepted(Boolean(data.checked))}
    />
  );
}
```

## 23: How do you configure a Dropdown?

Pass an `options` array of objects with `key`, `text` and `value`, and set `selection` so the component renders as a select box. Use `placeholder` for the empty state and `onChange(event, data)` to read `data.value`.

```tsx
import { useState } from "react";
import { Dropdown, DropdownProps } from "semantic-ui-react";

const options = [
  { key: "free", text: "Free", value: "free" },
  { key: "pro", text: "Pro", value: "pro" },
];

export function PlanPicker() {
  const [plan, setPlan] = useState<
    string | number | boolean | (string | number | boolean)[] | undefined
  >();
  return (
    <Dropdown
      selection
      options={options}
      placeholder="Choose a plan"
      value={plan}
      onChange={(_e, data: DropdownProps) => setPlan(data.value)}
    />
  );
}
```

## 24: What are the parts of a Card?

A `Card` is a container with optional sub-components. `Card.Content` holds the main body, `Card.Header` is the title, `Card.Meta` is smaller secondary text, `Card.Description` is the body copy and `Card.Group` lays out several cards in a row. You can also use the `header`, `meta`, `description` and `extra` shorthand props.

## 25: How do you build a table with Table?

`Table` takes `Table.Header`, `Table.Body` and `Table.Row` children, with `Table.HeaderCell` and `Table.Cell` inside the rows. The `celled`, `striped` and `compact` props add borders, zebra rows and tighter spacing.

```tsx
import { Table } from "semantic-ui-react";

export function Users() {
  return (
    <Table celled striped>
      <Table.Header>
        <Table.Row>
          <Table.HeaderCell>Name</Table.HeaderCell>
          <Table.HeaderCell>Role</Table.HeaderCell>
        </Table.Row>
      </Table.Header>
      <Table.Body>
        <Table.Row>
          <Table.Cell>Ada</Table.Cell>
          <Table.Cell>Admin</Table.Cell>
        </Table.Row>
      </Table.Body>
    </Table>
  );
}
```

## 26: How does Modal open and close?

`Modal` can be opened in two ways. Pass a `trigger` element and the modal opens when the trigger is clicked, or control it yourself with `open` and `onClose`. The `onClose` callback is the place to update your state when the user dismisses the modal, such as from the close control or a dimmer click.

```tsx
import { useState } from "react";
import { Button, Modal } from "semantic-ui-react";

export function DeleteDialog() {
  const [open, setOpen] = useState(false);
  return (
    <Modal
      open={open}
      onClose={() => setOpen(false)}
      trigger={<Button onClick={() => setOpen(true)}>Delete</Button>}
    >
      <Modal.Header>Delete item?</Modal.Header>
      <Modal.Content>This cannot be undone.</Modal.Content>
    </Modal>
  );
}
```

## 27: What are Modal.Header, Modal.Content and Modal.Actions for?

They split a modal into its standard regions. `Modal.Header` is the title bar, `Modal.Content` is the scrollable body and `Modal.Actions` holds the buttons at the bottom. Using them keeps spacing and alignment consistent with the Semantic UI design.

## 28: How does Message let a user dismiss it?

Pass `onDismiss` to `Message`, which renders a close icon. The handler gives you the event and data, and you decide whether to hide the message by updating your own state. Treat the handler as your signal to update state, and do not assume the component removes its own markup.

## 29: How do you show a Popup on hover?

Give `Popup` a `trigger` element and `content`. By default it opens on hover, and the `on` prop changes that to `click`, `focus`, or an array of them. `position` sets the side, such as `top left`.

```tsx
import { Button, Popup } from "semantic-ui-react";

export function Hint() {
  return (
    <Popup
      trigger={<Button icon="info" />}
      content="Shown on hover"
      position="top center"
    />
  );
}
```

## 30: What does Statistic render?

`Statistic` shows a large number with a label, for example a count on a dashboard. Use `Statistic.Value` and `Statistic.Label` for the parts, or the `value` and `label` shorthand props. Add `horizontal` or `color` to change the layout.

## 31: What is Progress for?

`Progress` shows how far a task has come. Pass `percent` for the fill amount, and `progress` for a text label on the bar. Add `indicating` to animate the bar when a value is changing.

## 32: What is Rating?

`Rating` shows a row of stars or icons for a score. Use `rating` for the current value and `maxRating` for the total, and `onRate` for user input. It is a display and input control, so you handle the stored value yourself.

## 33: How does Accordion take its sections?

Pass a `panels` array to `Accordion`. Each entry has a `key`, a `title` and a `content`, and the component handles the open and closed state. Use the `exclusive` prop when only one section should stay open.

```tsx
import { Accordion, AccordionPanelProps } from "semantic-ui-react";

const panels: AccordionPanelProps[] = [
  { key: "a", title: "What is it?", content: "A set of React components." },
  {
    key: "b",
    title: "Does it need CSS?",
    content: "Yes, load the Semantic UI stylesheet.",
  },
];

export function Faq() {
  return <Accordion panels={panels} styled />;
}
```

## 34: How does Tab work?

`Tab` takes a `panes` array. Each pane has a `menuItem` for the tab label and a `render` function that returns its content. The component tracks the active tab, and you can pass `activeIndex` with `onTabChange` to control it.

## 35: How do you build a sidebar layout with Sidebar?

Use `Sidebar.Pushable` as the wrapper, then `Sidebar` for the panel and `Sidebar.Pusher` for the page content. The `visible` prop on `Sidebar` opens it, and `animation` picks the effect, such as `push` or `overlay`.

```tsx
import { useState } from "react";
import { Button, Menu, Sidebar } from "semantic-ui-react";

export function Shell() {
  const [visible, setVisible] = useState(false);
  return (
    <Sidebar.Pushable>
      <Sidebar as={Menu} animation="push" visible={visible} vertical inverted>
        <Menu.Item>Home</Menu.Item>
        <Menu.Item>Settings</Menu.Item>
      </Sidebar>
      <Sidebar.Pusher>
        <Button onClick={() => setVisible(!visible)}>Toggle</Button>
      </Sidebar.Pusher>
    </Sidebar.Pushable>
  );
}
```

## 36: How does Header handle its text and icon?

`Header` renders a Semantic UI heading. Use `as` to pick the HTML tag, such as `h2`, and pass the text with `content` or children. The `subheader` prop adds secondary text, and `icon` adds a large icon above the heading.

## 37: What does Divider do?

`Divider` draws a horizontal line that separates sections. Add `horizontal` to place a text label in the middle of the line, or `vertical` for a column divider inside a row.

## 38: How do you build breadcrumbs?

Use `Breadcrumb` with `Breadcrumb.Section` for each step and `Breadcrumb.Divider` between them. Mark the current page with `active` on its section, and use `link` when a section should look clickable.

## 39: What are Step and Step.Group?

`Step.Group` lays out a sequence of steps for a wizard or checkout flow. Each `Step` takes a `title`, a `description` and `active` or `completed` flags. The component only shows the progress, so you control which step is active in your own state.

## 40: What is Pagination in Semantic UI React?

`Pagination` is an addon that renders page links. Set `activePage`, `totalPages` and `onPageChange(event, data)`. You read `data.activePage` in the handler, then fetch or filter the matching records.

## 41: What is the Search component?

`Search` is a text box with a result list, usually for autocomplete. Pass `results`, which is an array of objects with `title`, and `onResultSelect` for the chosen item. The `onSearchChange` handler gives you the typed text, so you can fetch matching results.

## 42: What is Placeholder for?

`Placeholder` shows grey boxes where content will appear, which is a loading skeleton. Build it with `Placeholder.Header`, `Placeholder.Paragraph` and `Placeholder.Line`. Show it while data is loading, then swap in the real content.

## 43: How do you use Radio buttons?

`Radio` is a single option. Give each one the same `name`, the `value` it stands for and a `label`. Set `checked={value === current}` for a controlled group, and handle `onChange(event, data)` to update the state.

## 44: What is the Confirm addon?

`Confirm` shows a yes or no dialog before an action. Set `open`, `content`, `onCancel` and `onConfirm`. It is a small wrapper around `Modal`, so use it when a plain confirmation is enough and build a custom `Modal` when you need more.

## 45: What is the Portal addon?

`Portal` renders its children into a different part of the DOM, usually `document.body`, while React keeps them in the component tree. Use it to escape stacking or overflow issues. Pair it with `open`, `onOpen`, `onClose` and `trigger` for control.

## 46: How are Semantic UI React types exported for TypeScript?

Each component ships a matching props type, such as `ButtonProps`, `ModalProps` and `DropdownProps`. Import them alongside the component to type your own handlers and wrappers. Most props types also have an index signature, so extra attributes pass the type check.

```tsx
import { ButtonProps, Button } from "semantic-ui-react";

export function AuditedButton(props: ButtonProps) {
  return <Button {...props} />;
}
```

## 47: How do you add your own class name to a Semantic UI component?

Pass `className` as you would for any React element. The library merges it with its own classes, so the component keeps its Semantic UI styling. This is how you add a utility class to an `Icon` or `Button`.

## 48: What is Button.Or and Button.Group used for?

`Button.Group` joins several buttons into one visual row. `Button.Or` is a small "or" label placed between two buttons in a group, which is common in choice prompts. Both are only layout helpers and do not add behavior.

## 49: What does the fluid prop do?

`fluid` makes a component stretch to fill the width of its parent. It works on `Button`, `Input`, `Form` fields and similar components. Use it inside narrow layouts, such as mobile forms.

## 50: How do disabled and loading work on Button?

Setting `disabled` removes the button's click target and shows the disabled style. `loading` shows a spinner and also blocks clicks in the same way. Use `loading` during a request and reset it when the request ends.

```tsx
import { useState } from "react";
import { Button } from "semantic-ui-react";

export function SaveButton() {
  const [saving, setSaving] = useState(false);
  return (
    <Button
      primary
      loading={saving}
      disabled={saving}
      onClick={() => setSaving(true)}
    >
      Save
    </Button>
  );
}
```

# Moderate Questions (51-100)

## 51: What is the difference between controlled and uncontrolled components here?

A controlled component gets its value from a prop, such as `value` or `checked`, and reports changes through `onChange`. An uncontrolled component keeps its own value and starts from a `default*` prop, such as `defaultValue` or `defaultChecked`. Choose controlled when other parts of your app need the value, and uncontrolled for simple one-off inputs.

## 52: How does auto-controlled state work?

Many Semantic UI React components are "auto-controlled". If you pass `activeIndex`, `value` or `open`, the component uses it and stays controlled. If you pass only the `default` version, the component keeps its own state and still calls your handler. Internally this is handled by `ModernAutoControlledComponent`, which applies the same rule to every auto-controlled prop.

```tsx
import { Accordion } from "semantic-ui-react";

// Uncontrolled: the accordion tracks its own open panel
export const Uncontrolled = () => (
  <Accordion defaultActiveIndex={0} panels={[]} />
);

// Controlled: your state decides which panel is open
export const Controlled = ({ index }: { index: number }) => (
  <Accordion activeIndex={index} panels={[]} />
);
```

## 53: What is the mistake when mixing value and defaultValue?

React warns when a component has both. The auto-controlled logic also favors the controlled `value` prop, so `defaultValue` is ignored once `value` is set. Pick one per component, and do not switch between controlled and uncontrolled over the life of the component.

## 54: How do you handle onChange for a Dropdown with multiple?

Set `multiple` and `selection`, and make the `value` an array. The `onChange` handler receives `(event, data)` and `data.value` is the new array of selected values, so store that array in state.

```tsx
import { useState } from "react";
import { Dropdown } from "semantic-ui-react";

const options = ["React", "Vue", "Svelte"].map((name) => ({
  key: name,
  text: name,
  value: name,
}));

export function Skills() {
  const [skills, setSkills] = useState<string[]>([]);
  return (
    <Dropdown
      multiple
      selection
      search
      options={options}
      value={skills}
      onChange={(_e, data) => setSkills(data.value as string[])}
    />
  );
}
```

## 55: How do you let users add their own options to a Dropdown?

Set `allowAdditions` with `search` and `selection`. Add an `onAddItem(event, data)` handler that receives the new text in `data.value`, and append it to your options array. Without updating the options, the new item looks selected but does not persist.

## 56: How do you build a validated form with Form?

Put error state on each field with the `error` prop, and set `error` on the `Form` itself when any field is invalid. Validate in your submit handler, because `Form` does not run validation for you. Show the messages with `Message` inside the form.

```tsx
import { useState } from "react";
import { Form, Message } from "semantic-ui-react";

export function SignUp() {
  const [email, setEmail] = useState("");
  const [error, setError] = useState(false);

  const submit = () => {
    const valid = /\S+@\S+\.\S+/.test(email);
    setError(!valid);
  };

  return (
    <Form error={error} onSubmit={submit}>
      <Form.Input
        label="Email"
        value={email}
        error={error}
        onChange={(_e, { value }) => setEmail(value)}
      />
      <Message error header="Invalid email" content="Enter a valid address." />
      <Form.Button primary>Sign up</Form.Button>
    </Form>
  );
}
```

## 57: How do you connect react-hook-form to Semantic UI React fields?

Use a `Controller` from `react-hook-form` and render the Semantic field inside it. Pass `field.value` to `value`, and call `field.onChange` with the value from the `data` argument. Errors from `fieldState.error` go to the field's `error` prop.

## 58: What does Form.Field do?

`Form.Field` wraps any control, such as a `Dropdown` or a `Checkbox`, with the label and spacing that `Form` expects. Use `control` to pick the component and pass its props alongside. It is the right choice for controls that `Form.Input` and friends do not cover.

```tsx
import { Dropdown, Form } from "semantic-ui-react";

const plans = [
  { key: "free", text: "Free", value: "free" },
  { key: "pro", text: "Pro", value: "pro" },
];

export function PlanField() {
  return (
    <Form.Field
      control={Dropdown}
      label="Plan"
      selection
      options={plans}
      placeholder="Choose"
    />
  );
}
```

## 59: How do you lay out a form as a row of fields?

Use `Form.Group` with `widths` to put several fields on one line. `widths="equal"` splits the row evenly, and a number such as `widths={8}` sets sixteen-column units. `Form.Group` also takes `inline`, which lays out its fields in a row without the stacked label spacing.

## 60: How do you add a checkbox to a Form?

Use `Form.Checkbox`, which wraps `Checkbox` in the same field spacing as the other `Form` controls. It accepts the same `label`, `checked` and `onChange` props, so it fits a controlled form.

```tsx
import { useState } from "react";
import { Form } from "semantic-ui-react";

export function Newsletter() {
  const [subscribed, setSubscribed] = useState(false);
  return (
    <Form>
      <Form.Checkbox
        label="Send me news"
        checked={subscribed}
        onChange={(_e, data) => setSubscribed(Boolean(data.checked))}
      />
    </Form>
  );
}
```

## 61: How do you make a Table sortable?

Set `sortable` on the `Table` and use `sorted` on the header cell that is ordered. Handle `onClick` on the header cell to sort your data, because the table only shows the arrow and does not sort rows itself.

```tsx
import { useState } from "react";
import { Table } from "semantic-ui-react";

export function SortableUsers({ users }: { users: { name: string }[] }) {
  const [direction, setDirection] = useState<"ascending" | "descending">(
    "ascending",
  );
  const sorted = [...users].sort((a, b) =>
    direction === "ascending"
      ? a.name.localeCompare(b.name)
      : b.name.localeCompare(a.name),
  );
  return (
    <Table sortable>
      <Table.Header>
        <Table.Row>
          <Table.HeaderCell
            sorted={direction}
            onClick={() =>
              setDirection(
                direction === "ascending" ? "descending" : "ascending",
              )
            }
          >
            Name
          </Table.HeaderCell>
        </Table.Row>
      </Table.Header>
      <Table.Body>
        {sorted.map((u) => (
          <Table.Row key={u.name}>
            <Table.Cell>{u.name}</Table.Cell>
          </Table.Row>
        ))}
      </Table.Body>
    </Table>
  );
}
```

## 62: How do you control the open state of a Modal from another component?

Keep `open` in a parent state and pass the setter down, or lift the state into a small context. Give the modal `open` and `onClose` as a pair, so the dimmer click, the close button and the Escape key all update the same state. Do not also drive `open` from a second state, or the two can disagree.

## 63: How do you open a Modal with a form inside it?

Put the form in `Modal.Content` and the submit control in `Modal.Actions`, then keep the form's `onSubmit` in the same component so it can read the modal's state. Close the modal from `onSubmit` after a successful save.

## 64: How do you show a popup that you open from code, not from hover?

The `Popup` typings in 2.1.5 have no `open` prop. It manages its own visibility through `on`, `onOpen` and `onClose`. For a popover you control from state, use `Portal` instead, which accepts `open`, `onOpen`, `onClose` and `trigger`. Pass the same `open` state you read elsewhere to keep the popover in sync.

## 65: How do you keep Tab content mounted or unmounted?

`Tab` renders only the active pane by default. Set `renderActiveOnly={false}` to keep every pane mounted, which keeps form state and scroll position when the user switches tabs. This costs memory and initial render time when panes are heavy.

## 66: How do you keep several Accordion panels open at once?

Set `exclusive={false}`. In that mode `activeIndex` is an array of panel indexes, so `activeIndex` is typed as `number | number[]`. Track the open indexes in state and update them from `onTitleClick`, which receives the clicked panel's `index`.

## 67: How do you add a loading state to a Dropdown with remote options?

Set `loading` and `disabled` while the request runs, and use `search` with `onSearchChange`. Update `options` once the fetch returns, and keep `value` in state so the chosen option stays selected after the list changes.

## 68: How do you use Search with a remote API?

Use `onSearchChange(event, data)` to read `data.value` and call your API, debounced if the calls are frequent. Store the mapped results in state and pass them to `results`. Use `onResultSelect` to act on the chosen item, and reset `results` when the query is empty.

## 69: What does Input with action do?

`Input` accepts an `action` prop, which is a `Button` or a string shorthand that sits at the end of the field. It is a visual join, so the click handler belongs on the button itself. Use `labelPosition` to place a `Label` before or after the input.

## 70: How do you use Checkbox inside a list of selectable items?

Keep an array of selected IDs in state, and use each item's ID as the checkbox key and the basis of `checked`. Update the array in `onChange` by adding or removing the ID. This keeps the selection in one place and makes "select all" easy to add.

## 71: How do you render a Grid that stacks on phones?

Add `stackable` to the `Grid`, which stacks the columns on narrow screens. Use `doubling` for two columns on tablets and one column on phones. These are CSS behavior, so check them in real viewports.

## 72: How do you make a Menu responsive with a mobile toggle?

Keep a `Menu` with `pointing` and `secondary` for desktop, and use a `Sidebar` for mobile. Toggle the visibility with state, and use the `Icon` shorthand inside a `Button` for the menu button. Switch layouts with CSS media queries, since the library does not detect screen size.

## 73: How do you show a list of errors with Message?

Pass `list` to `Message` with an array of strings. Each string becomes a list item, which is good for server-side validation errors. Set `negative` for the error color and `header` for a summary.

```tsx
import { Message } from "semantic-ui-react";

export function Errors({ errors }: { errors: string[] }) {
  if (errors.length === 0) return null;
  return <Message negative header="Please fix the following" list={errors} />;
}
```

## 74: How do you use Transition with Semantic UI React?

Wrap the element in `Transition` and set `animation`, such as `fade` or `scale`, plus `duration` in milliseconds. Use `visible` to show or hide it. It works on any child element, so you can animate a `Message` when it appears.

## 75: How do you use Portal to escape a clipped parent?

Wrap the popover content in `Portal` with `open`, `onOpen` and `onClose`, and provide a `trigger`. Portal renders into `document.body`, so `overflow: hidden` on a parent no longer clips it. Check focus and keyboard behavior, since the content is no longer inside the parent's DOM tree.

## 76: How do you use Semantic UI React with Next.js App Router?

Import the Semantic UI stylesheet once in the root layout, since global CSS may only be imported there. Semantic UI React components use React state and event handlers, so they must render in a Client Component. The 2.1.5 package does not include a `"use client"` directive, so put one at the top of your own wrapper file.

```tsx
// app/providers.tsx
"use client";

export { Button, Form, Modal } from "semantic-ui-react";
```

```tsx
// app/layout.tsx
import "semantic-ui-css/semantic.min.css";
import type { ReactNode } from "react";

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

## 77: What is the Pages Router setup for the stylesheet?

In the Pages Router, import the stylesheet in `pages/_app.tsx`. Global CSS imports are only allowed there, not in individual page or component files. The components can then be used in any page.

```tsx
// pages/_app.tsx
import "semantic-ui-css/semantic.min.css";
import type { AppProps } from "next/app";

export default function App({ Component, pageProps }: AppProps) {
  return <Component {...pageProps} />;
}
```

## 78: Does Semantic UI React render on the server?

Yes. Most components render static markup during server rendering, so the HTML arrives styled and readable. Components that depend on the browser, such as `Portal`, `Popup` positioning and `Sticky`, only attach after hydration. Keep the server and client markup identical, or React reports a hydration mismatch.

## 79: How do you avoid hydration errors with Portal or Modal?

Render the portal only after mount, since `document` does not exist on the server. Set a `mounted` flag in a `useEffect`, and return `null` until it is true. This keeps the server HTML and the first client render identical.

```tsx
"use client";

import { useEffect, useState } from "react";
import { Modal } from "semantic-ui-react";

export function SafeModal({ children }: { children: React.ReactNode }) {
  const [mounted, setMounted] = useState(false);
  useEffect(() => setMounted(true), []);
  if (!mounted) return null;
  return <Modal open>{children}</Modal>;
}

// Usage: <SafeModal><Modal.Header>Hi</Modal.Header></SafeModal>
```

## 80: How does tree shaking work for semantic-ui-react?

The package sets `"sideEffects": false` and ships an ES module build through its `module` field, so bundlers can drop components you never import. Import named exports from the package root, such as `import { Button } from 'semantic-ui-react'`. Check the result with your bundle analyzer, because the flag only tells the bundler it may drop unused modules.

## 81: How big is the dependency footprint?

The React package depends on `@popperjs/core`, `react-popper`, `lodash`, `lodash-es`, `@fluentui/react-component-ref`, `@semantic-ui-react/event-stack` and `clsx`, among others. The CSS is a separate download, `semantic-ui-css`, and it adds its own weight on top of the JavaScript. Measure both before deciding the stack is acceptable, and load the stylesheet once in the app shell rather than per page.

## 82: Why do you need semantic-ui-css if you use this library?

The components only write class names. The visual rules, the grid and the icon font live in the Semantic UI stylesheet, so without it the page is unstyled. The README confirms that no CSS is included, which lets you swap in a custom build.

## 83: How do you load a custom Semantic UI theme?

Build a theme with the Semantic UI build tooling, which reads a `theme.config` file, and import the compiled CSS in place of `semantic-ui-css`. Build the theme from the same Semantic UI 2.x line that the components were written against. Check each component in the browser after switching the file, since a mismatched theme can change class names and layout.

## 84: What is theme.config used for?

The Semantic UI build tool reads `theme.config` to choose which components to include and which theme folder to use. It is the entry point for Semantic UI LESS theming. Edit it only when you build your own CSS, since the prebuilt `semantic-ui-css` file does not read it.

## 85: How do you override a Semantic UI style without rebuilding the theme?

Add a CSS rule after the Semantic UI import and target the class, or pass a `className` to the component. The later rule wins when the specificity is equal, but use a more specific selector if the built-in rule is more specific. This is faster than a rebuild, and it is enough for most brand colors.

```css
/* app/globals.css, loaded after the Semantic UI stylesheet */
.ui.primary.button {
  background-color: #0f766e;
}
```

## 86: Why do you sometimes see style conflicts with Tailwind or other reset CSS?

Semantic UI's stylesheet sets its own base styles for headings, forms, lists and buttons. Tailwind's preflight and other resets set overlapping base styles, so the cascade decides which wins. Load the Semantic UI stylesheet first, then your resets, or scope one of the two systems to a container.

## 87: How do you write a unit test for a Form submit handler?

Render the form with React Testing Library, fill the fields and click the submit button. Check that your `onSubmit` mock is called with the expected values. Give each field an `id` so its `label` is linked to the input, which lets you query it by label text.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { Form } from "semantic-ui-react";

test("submits the email", async () => {
  const onSubmit = jest.fn();
  render(
    <Form onSubmit={onSubmit}>
      <Form.Input id="email" label="Email" />
      <Form.Button>Send</Form.Button>
    </Form>,
  );
  await userEvent.type(screen.getByLabelText("Email"), "a@b.co");
  await userEvent.click(screen.getByRole("button", { name: "Send" }));
  expect(onSubmit).toHaveBeenCalled();
});
```

## 88: How do you test a component that uses Modal in Jest?

Render the modal with `open` set to true, then query for its content with `screen`. Modals render into a portal, so use `screen` rather than the container returned by `render`. Close it through the close control or your own handler, and assert that the state changed.

## 89: How do you test a Dropdown selection?

Open the dropdown by clicking it, then click one of the rendered options. Query options by their visible text, and assert that your `onChange` mock received the `value`. Avoid testing the internal class names, since they are an implementation detail.

## 90: How do you mock Popper-based components in tests?

Popper measures layout, and jsdom does not lay out elements, so positioned components can produce warnings or odd sizes in tests. Keep those assertions on content and visibility, and check the actual placement in a real browser with Playwright or Cypress.

## 91: How do you keep Semantic UI markup accessible?

The components render semantic HTML, such as `button`, `label` and `table`, so screen readers get the right roles for most cases. Icon-only buttons still need an accessible name, so pass `aria-label` to the `Button`. Unhandled props such as `aria-label` reach the DOM element.

```tsx
import { Button } from "semantic-ui-react";

export function CloseButton({ onClose }: { onClose: () => void }) {
  return <Button icon="close" aria-label="Close" onClick={onClose} />;
}
```

## 92: Is the Dropdown keyboard accessible?

The `Dropdown` supports keyboard navigation for the menu, including arrow keys and Enter, and it handles focus within the component. Check its behavior with a keyboard in your own tests, since custom `renderLabel` or `trigger` overrides can change the focus path. Give the field a visible label with `Form.Field` so the control has a name.

## 93: How do you handle focus when a Modal opens?

Modal manages focus for its content, but the order it lands on depends on the markup you put inside. Make sure the first focusable element is useful, usually the first field or the primary action. Test the focus order with the keyboard after each change, and check that focus returns to a sensible element when the dialog closes.

## 94: How do you reduce re-renders on a large Dropdown or Table?

Memoize the `options` array and the row data, because a new array on every render makes the component recompute its menu. Wrap row components in `React.memo`, and keep handlers stable with `useCallback`. Paging or filtering the data is usually better than rendering thousands of rows.

```tsx
import { useMemo } from "react";
import { Dropdown } from "semantic-ui-react";

export function CountryPicker({ countries }: { countries: string[] }) {
  const options = useMemo(
    () => countries.map((c) => ({ key: c, text: c, value: c })),
    [countries],
  );
  return <Dropdown selection search options={options} />;
}
```

## 95: How do you use Sticky in a page?

`Sticky` keeps an element pinned to the top of the viewport while the user scrolls. Wrap the element in `Sticky` and set `context` to the scroll container's ref when the scrolling happens inside a nested element. Test it on mobile, since the position calculation depends on the layout.

## 96: What is the Ref component and when do you need it?

`Ref` is re-exported from `@fluentui/react-component-ref` in 2.1.5. You use it to get at the DOM node of a child that is a Semantic UI component, which is useful for focus or measurement. Its typings come from that Fluent package, so check the exact prop name there before you write the callback, because this answer does not quote it. The v3 beta removes `Ref`, so avoid building new code on it.

## 97: How do you pass a router link as the as value for a Menu.Item?

Pass the link component to `as` and pass its props, such as `to`, alongside. The `Menu.Item` keeps its Semantic UI styling and the router handles navigation. This is the usual way to combine the library with React Router or Next.js `Link`.

```tsx
import Link from "next/link";
import { Menu } from "semantic-ui-react";

export function Nav() {
  return (
    <Menu>
      <Menu.Item as={Link} href="/docs">
        Docs
      </Menu.Item>
      <Menu.Item as={Link} href="/blog">
        Blog
      </Menu.Item>
    </Menu>
  );
}
```

## 98: How do you handle the event object types in TypeScript handlers?

The `onChange` and `onClick` handlers receive a typed event and a `data` object, such as `DropdownProps` or `CheckboxProps`. Use the props type for `data` when you extract the value. Avoid `any` for the event, because the library passes React synthetic events.

## 99: Does Semantic UI React include a date picker or data grid?

No. The 2.1.5 component set covers layout, forms, navigation, tables and feedback, but it has no date picker or data grid with virtualization. Pair it with a dedicated library for those features, and keep the Semantic UI components for the surrounding UI.

## 100: How do you keep the Semantic UI version consistent across packages?

Pin `semantic-ui-react` and `semantic-ui-css` to versions that match, and check the release notes before updating either. Class names and default sizes can change, which breaks the layout without a runtime error. Run a visual check of the main screens after any update.

# Advanced Questions (101-150)

## 101: How does Semantic UI React decide between a controlled and an uncontrolled value?

The logic lives in `ModernAutoControlledComponent`. For each auto-controlled prop, such as `value`, it checks in this order: the regular prop, then the `default` prop (for example `defaultValue`), then the initial state. If nothing is set, `checked` falls back to `false`, and `value` falls back to `''`, or `[]` when `multiple` is set. The check is `props[propName] !== undefined`, so a defined prop makes the component controlled. A value that switches between `undefined` and a string moves the component between the two modes, which is why it is best to keep one mode for the life of a component.

## 102: Why do Semantic UI React components use class inheritance instead of higher-order components?

The source comment gives the reasons. A base class keeps `setState` in one render, so tests and consumers do not wait for two renders. It also keeps statics such as `Button.Group` and `Form.Field` accessible, since a HOC wraps the instance and hides them. Some instance methods are reachable through refs, and a HOC would drop those too unless it hoisted them.

## 103: How does getElementType pick the rendered element?

It checks, in order: a user-provided `as` (unless it equals the component's default `as`), then a computed default the component supplies, then `a` when `href` is set, and finally the component's own default tag. The check for the default `as` prevents a component's internal default from counting as a user override. This is why `<Button href="/x">` renders an anchor without you writing `as="a"`.

## 104: What does createShorthand do?

It is the factory that turns a shorthand value into an element. In `factories.js`, `null`, `undefined` and booleans return `null`, so `icon={false}` renders nothing. Strings, numbers and arrays go through a `mapValueToProps` function, plain objects are used as props, and React elements and functions are handled as their own cases. Components such as `Button` build their `icon` and `label` shorthands this way, so the rules match across the library.

## 105: How do getUnhandledProps and htmlProps affect what reaches the DOM?

Each component removes the props it handles, then passes the rest to the element. `getUnhandledProps` is the helper that does this removal, so unknown props such as `aria-label`, `data-testid` or `onMouseEnter` end up on the DOM node. This is why most attributes work without a dedicated prop, and why a misspelled prop does not raise an error by itself.

## 106: What is @semantic-ui-react/event-stack used for?

Overlays such as `Modal`, `Popup` and `Portal` need document-level listeners, for example for the Escape key and outside clicks. The package name points to a shared listener registry, which keeps those handlers from conflicting across components. I did not read its source in this pass, so check stacked overlays, such as a modal that opens a popup, in your own app.

## 107: How do Popup and Portal position their content?

Both rely on Popper, which the dependency list shows as `@popperjs/core` and `react-popper`. `Popup` exposes `position`, `positionFixed`, `popperModifiers` and `popperDependencies` to tune placement, and `context` for the positioning reference. `Portal` takes `mountNode` to choose where its content is attached in the DOM. Use these props before writing your own positioning.

## 108: Does Semantic UI React 2.1.5 use findDOMNode?

I searched the package's own `src` and found no call to `findDOMNode`, and no `ReactDOM` import. The `Ref` component is a dependency, `@fluentui/react-component-ref`, which I could not inspect because its built files sit in a folder my tools block. Before you assume the library is free of `findDOMNode`, check that dependency's source. React 18 warns when `findDOMNode` runs in StrictMode, and React 19 removes it, so any remaining call matters for an upgrade.

## 109: How does React 19 compatibility look today?

The 2.1.5 peer range is `react` and `react-dom` at `^16.8.0 || ^17.0.0 || ^18.0.0`, so React 19 is outside the declared support. GitHub issue #4510 asks the question, and users report conflicting results. One user saw `defaultProps` warnings and a `ref` warning in `Modal` on React 19, and another reported no problems on `3.0.0-beta.2`. No maintainer reply settles it. Treat React 19 as unsupported unless your own tests pass.

## 110: What are the defaultProps warnings with React 19?

React 19 removes `defaultProps` support for function components and warns about it. The v2 code reads `Component.defaultProps` in `getElementType` and in shorthand helpers, and a user on React 19 reported `defaultProps` warnings, plus a `ref` warning in `Modal`. The exact trigger depends on the component, so test each one you use. Upgrading to React 19 therefore needs a patch or a fork, so plan for that work before you adopt it.

## 111: What does the v3 beta change about refs?

The v3 migration guide says components support native ref forwarding, so `ref` returns the DOM element, not a component instance. For `Button`, `Input` and `TextArea`, you call `focus()` or `blur()` on the DOM element. The guide lists the `Ref` component as removed, because native refs make it unnecessary.

```tsx
import { useRef } from "react";
import { Button } from "semantic-ui-react";

export function Focusable() {
  const ref = useRef<HTMLButtonElement>(null);
  return (
    <>
      <Button ref={ref}>Go</Button>
      <button type="button" onClick={() => ref.current?.focus()}>
        Focus Go
      </button>
    </>
  );
}
```

## 112: What else does the v3 beta remove or move?

The migration guide names the `Visibility` component as removed from the main package. It moved to `@semantic-ui-react/component-visibility`, which the guide describes as deprecated and unmaintained. It also says some static properties on `Transition` were removed, without naming them. The guide recommends the Intersection Observer API for visibility checks.

## 113: Is 3.0.0-beta.2 a safe upgrade?

It is a pre-release, and the npm `beta` tag points to it. The package is not `latest`, its peer range still lists React 16.8 to 18, and its own devDependencies use React 17. Test it in a branch, and expect breaking changes in refs and visibility code. Do not adopt it in a production app without that testing.

## 114: What does the Ref removal mean for existing code?

Any code that wraps a component in `Ref` to read its DOM node must change in v3. Replace the wrapper with a `ref` on the component, and expect the value to be the DOM element. If the component has no DOM node of its own, the ref may not point where you expected.

## 115: What is the difference between Semantic UI and Fomantic UI?

Semantic UI is the original CSS framework, and its 2.x line is the one `semantic-ui-css` ships. Fomantic UI is a community fork that continued the 2.x line after the original project slowed down, with extra fixes and components. Both use similar class names, but they are separate projects, so check that a theme or stylesheet you pick matches the class names your components use. I did not verify the current Fomantic packages in this pass.

## 116: How do you use Fomantic UI CSS with Semantic UI React?

Load the Fomantic stylesheet in place of `semantic-ui-css`, and test every component. The React package does not check which CSS build is loaded, so a mismatch shows up as layout or icon problems rather than errors. Keep one stylesheet per app, since two CSS builds fight over the same classes.

## 117: How do you theme Semantic UI with LESS variables?

The Semantic UI build reads a `theme.config` file and LESS variable files, such as `site.variables`, from a theme folder. Changing the variables, such as the primary color, and rebuilding gives you a custom CSS file. Import that file in place of the prebuilt one, and keep the theme's Semantic UI version matched to the React package.

## 118: Does Semantic UI React support dark mode?

It has no built-in dark theme. Several components accept an `inverted` prop, which gives a dark variant for that element. The 2.1.5 typings show it on `Menu`, `Header`, `Grid` and `Accordion`, among others. For a full dark mode, build a custom theme or override colors with CSS, because `inverted` only applies to one component at a time.

```tsx
import { Menu } from "semantic-ui-react";

export function DarkNav() {
  return (
    <Menu inverted secondary>
      <Menu.Item>Home</Menu.Item>
    </Menu>
  );
}
```

## 119: How do you handle the content shorthand safely with user input?

The `content` prop renders React nodes, and React escapes strings, so plain text from users is safe. The risk comes from `dangerouslySetInnerHTML` passed as an unhandled prop, or from building HTML strings yourself. Keep user text as text, sanitize any HTML you must render, and avoid `as` values that come from user data.

## 120: Can as create an XSS risk?

Yes, if the `as` value or the `href` comes from user input. A value like `javascript:` in `href` runs code when clicked, and React does not block it for you. Validate URLs against an allow-list before you pass them to `href` or `as`.

## 121: How does Table handle large data sets?

`Table` accepts a `tableData` shorthand and a `renderBodyRow` function, so you can map rows in one place. Rendering thousands of rows is slow, so paginate the data or use a list virtualization library with the table's cell markup. Keep row keys stable, and memoize the row renderer.

```tsx
import { Table } from "semantic-ui-react";

type Row = { id: number; name: string };

export function Rows({ rows }: { rows: Row[] }) {
  return (
    <Table celled>
      <Table.Body>
        {rows.map((r) => (
          <Table.Row key={r.id}>
            <Table.Cell>{r.name}</Table.Cell>
          </Table.Row>
        ))}
      </Table.Body>
    </Table>
  );
}
```

## 122: What does Dropdown lazyLoad change?

`lazyLoad` is a prop on `Dropdown` in 2.1.5. It delays rendering the menu items until the dropdown needs them, which reduces the work for a page with many dropdowns. Combine it with a memoized `options` array, and test that keyboard navigation still reaches the first item.

## 123: How do minCharacters, searchQuery and noResultsMessage interact in Dropdown?

`minCharacters` sets how many characters the user types before search runs. `searchQuery` and `defaultSearchQuery` control the text in the search box, with the same controlled and uncontrolled split as other values. `noResultsMessage` shows the message when no option matches, which is useful when `allowAdditions` is off.

## 124: How do you customize how Search results look?

Pass `resultRenderer` to change the content of each result, and `categoryRenderer` or `categoryLayoutRenderer` for grouped results. `results` takes an array of objects with a `title` and optional `description`, and `onSelectionChange` reports the selected item. This is the path to a custom autocomplete without a separate library.

## 125: How do Transition props control mounting?

`Transition` has `visible`, `mountOnShow`, `unmountOnHide` and `transitionOnMount`, so you choose when the child is in the DOM and whether it animates on first render. Set `unmountOnHide` to remove the child after hiding, which saves memory for large content.

## 126: What do closeOnChange, closeOnBlur and selectOnBlur control on Dropdown?

These props decide what happens when the menu closes. `closeOnChange` closes the menu after a selection, `closeOnBlur` closes it when focus leaves, and `selectOnBlur` commits the highlighted option when focus leaves. Turn `selectOnBlur` off in forms where a stray tab should not change the value.

## 127: How do you customize the chips shown in a multiple Dropdown?

Pass `renderLabel` to change how each selected value is drawn. The function receives the option and returns the props for a `Label`, so you can add an icon or a remove button. Keep the labels short, since long values wrap in the field.

## 128: How do you put interactive content inside a Popup?

Set `hoverable` so the popup stays open while the pointer moves onto it, and use `on="click"` when the content has buttons or inputs. Hover-only popups close before a user can reach a control inside them. Test the keyboard path too, because hover does not help keyboard users.

## 129: What does hideOnScroll do?

`Popup` closes when the page scrolls, which avoids a floating popup drifting away from its trigger. Use it for tooltips on long pages, and keep it off for popups with forms.

## 130: How do you offset a Popup from its trigger?

Use the `offset` prop for a simple distance, or `popperModifiers` for full control over Popper's modifiers. `eventsEnabled` controls whether Popper listens for scroll and resize, which you can turn off for popups that never move. The props are the supported hooks, so avoid editing the Popper instance directly.

## 131: What does the target prop on Sidebar do?

`target` sets the element the sidebar is rendered into, which lets the sidebar sit inside a region of the page instead of the whole viewport. Use it when the layout has a fixed header or a nested panel.

## 132: How do width and direction change a Sidebar?

`direction` sets which edge the sidebar slides from, such as `left` or `right`. `width` sets its size, with the same named values as other Semantic UI sizes, such as `thin` or `very wide`. Keep the pusher's layout in mind, because a wide sidebar can cover content on small screens.

## 133: What are the toggle, slider and radio variants of Checkbox?

They change how the control looks, not how it behaves. `toggle` draws a switch, `slider` draws a sliding track, and `radio` draws a round option. Each still uses `checked` and `onChange`, so you can swap the variant without rewriting the handler.

```tsx
import { useState } from "react";
import { Checkbox } from "semantic-ui-react";

export function Notifications() {
  const [on, setOn] = useState(true);
  return (
    <Checkbox
      toggle
      label="Email alerts"
      checked={on}
      onChange={(_e, d) => setOn(Boolean(d.checked))}
    />
  );
}
```

## 134: How do you build a select-all checkbox with indeterminate?

Use `indeterminate` when some but not all children are selected. Compute the parent's state from the child selections, and set `checked` only when every child is selected. Clicking the parent should select all or clear all, which you handle in `onChange`.

## 135: How do label and labelPosition work on Input?

`label` adds a tag before or after the field, and `labelPosition` chooses the side, such as `left` or `right`. Use `labelPosition="right"` with `action` for a field with a button attached. Keep the label short so the input keeps enough width.

## 136: What does the focus prop on Input do?

It adds the focused style to the field without moving the browser focus, which helps when a parent element shows a focused look for its own reasons. It is a visual switch only, so call `focus()` on the DOM element if you need the cursor in the field.

## 137: How do you show a validation state on a whole Form?

Set `error`, `success` or `warning` on the `Form` to change its styling, and pair it with `Message` blocks that carry the text. Field-level `error` props mark the individual inputs. Set the form-level state from your validation result, since `Form` does not compute it.

## 138: What does Step with ordered change?

`ordered` numbers the steps for a checkout or wizard flow. Pair it with `active` and `completed` on each step, and keep the order of the steps in the array the same as the order the user follows. Disable a step with `disabled` when the user cannot reach it yet.

## 139: What are horizontal and inverted on Statistic?

`horizontal` places the value and label side by side, which suits a compact stat row. `inverted` gives the dark variant for a dark background. Use `value` and `label` for the text, or the `Statistic.Value` and `Statistic.Label` children.

## 140: What do total, precision and autoSuccess do on Progress?

`total` sets the maximum for `value`, so a count of 3 out of 8 works without converting to a percent. `precision` sets the decimal places in the label. `autoSuccess` switches the bar to the success color when it reaches `total`. These options keep the math in your data, not in the display.

## 141: How do you use Rating as a form input?

Use `onRate(event, data)` to read `data.rating`, store it, and pass it back as `rating`. Set `maxRating` for the number of stars, and `clearable` to let the user reset it. The component draws the stars, but the stored value belongs to your code.

## 142: What do closeOnDimmerClick and dimmer do on Modal?

`closeOnDimmerClick` controls whether a click on the dimmer calls `onClose`. Set it to false for a dialog that must be answered, such as a required confirmation. `dimmer` changes the backdrop, with values such as `blurring` or `inverted`.

## 143: How do you use Menu with tabular and widths?

`tabular` gives the menu the look of folder tabs, and `widths` makes the items share the row evenly. Use them together on a section switcher inside a page. Check the mobile layout, because the equal widths can squeeze long labels.

## 144: How do selectable, headerRows and footerRow change a Table?

`selectable` adds a hover highlight to rows, which signals that each row can be clicked. `headerRows` and `footerRow` set the header and footer rows. Pair `selectable` with an `onClick` on each `Table.Row`, since the table only styles the row.

## 145: How does Card decide whether it is a link?

Set `href` or `link` on `Card` to make it a link, and set `onClick` for a button-like card. The card uses the element type from `getElementType`, so an `href` value renders an anchor without an `as` prop. Put the actions inside `Card.Content` so the whole card is not the only click target.

## 146: What are attached, hidden and visible on Message?

`attached` joins the message to the element above or below it, which suits a form error summary. `hidden` and `visible` control whether the message shows, so you can keep it mounted and toggle its state. Use `visible` in a controlled way and remove the message from the page when the user dismisses it.

## 147: Why do Semantic UI React tests break after a CSS update?

Some tests query by class name or depend on layout measurements, and a new stylesheet changes both. Use Testing Library queries by role, label or text, which do not depend on the class names. Keep one visual regression test for the critical screens, so layout changes show up in review.

## 148: How do you migrate a large app away from Semantic UI React?

Migrate by screen or feature, not all at once. Put the new component library next to Semantic UI, keep the old and new stylesheets scoped so they do not fight, and move one route at a time. Start with the shared shell, such as navigation and modals, then move forms and tables, which carry the most behavior.

## 149: How do you map common Semantic UI React components to maintained alternatives?

Forms can move to `react-hook-form` with the target library's field components, and modals can move to a dialog primitive such as Radix Dialog, which Radix UI maintains. Dropdowns and comboboxes map to a Select or Combobox primitive, and data tables can use TanStack Table with your own markup. Confirm each target's API and maintenance status before you commit, since this answer describes shapes, not exact props.

## 150: When is it still reasonable to use Semantic UI React?

It is reasonable for an existing app that runs on React 18 and needs no new features, where the cost of a rewrite is higher than the benefit. It is a poor choice for a new project, since 2.1.5 (published December 2023) is the latest stable release, the v3 beta is a pre-release, React 19 is outside the declared peer range, and the project shows little recent release activity. For new work, pick a library with active releases and React 19 support, and keep Semantic UI React only where it already works.
