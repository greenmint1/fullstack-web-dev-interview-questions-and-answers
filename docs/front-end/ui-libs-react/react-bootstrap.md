# React Bootstrap Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 interview questions and answers about React Bootstrap: 50 easy, 50 moderate and 50 advanced. The answers target react-bootstrap 2.10.x, which renders Bootstrap 5.3 markup and CSS classes, so you should load the Bootstrap 5.3 stylesheet alongside it. Code examples are in TypeScript and use the current component API.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is React Bootstrap?](#1-what-is-react-bootstrap)
- [2: How do you install React Bootstrap and Bootstrap?](#2-how-do-you-install-react-bootstrap-and-bootstrap)
- [3: How do you import the Bootstrap CSS into a React app?](#3-how-do-you-import-the-bootstrap-css-into-a-react-app)
- [4: What are the two ways to import a React Bootstrap component?](#4-what-are-the-two-ways-to-import-a-react-bootstrap-component)
- [5: What does the variant prop do on Button?](#5-what-does-the-variant-prop-do-on-button)
- [6: What are the size options on Button?](#6-what-are-the-size-options-on-button)
- [7: How do you make a Button act like a link?](#7-how-do-you-make-a-button-act-like-a-link)
- [8: What is the Container component for?](#8-what-is-the-container-component-for)
- [9: How does the grid work with Row and Col?](#9-how-does-the-grid-work-with-row-and-col)
- [10: How do you set grid columns for several breakpoints at once?](#10-how-do-you-set-grid-columns-for-several-breakpoints-at-once)
- [11: What is the Card component?](#11-what-is-the-card-component)
- [12: How do you build a navigation bar with Navbar?](#12-how-do-you-build-a-navigation-bar-with-navbar)
- [13: What is the difference between Nav and Navbar?](#13-what-is-the-difference-between-nav-and-navbar)
- [14: How do you make a Form with React Bootstrap?](#14-how-do-you-make-a-form-with-react-bootstrap)
- [15: What does Form.Control render?](#15-what-does-formcontrol-render)
- [16: How do you show validation feedback in a form?](#16-how-do-you-show-validation-feedback-in-a-form)
- [17: How do checkboxes and switches work in React Bootstrap?](#17-how-do-checkboxes-and-switches-work-in-react-bootstrap)
- [18: How do you add a Modal dialog?](#18-how-do-you-add-a-modal-dialog)
- [19: What does the closeButton prop do on Modal.Header?](#19-what-does-the-closebutton-prop-do-on-modalheader)
- [20: What is the Offcanvas component?](#20-what-is-the-offcanvas-component)
- [21: How do you show a Tooltip or Popover?](#21-how-do-you-show-a-tooltip-or-popover)
- [22: What is the ListGroup component used for?](#22-what-is-the-listgroup-component-used-for)
- [23: How do you show alerts with the Alert component?](#23-how-do-you-show-alerts-with-the-alert-component)
- [24: What is Badge used for?](#24-what-is-badge-used-for)
- [25: What does the Spinner component do?](#25-what-does-the-spinner-component-do)
- [26: How do you build an Accordion?](#26-how-do-you-build-an-accordion)
- [27: How do you let several Accordion items stay open at once?](#27-how-do-you-let-several-accordion-items-stay-open-at-once)
- [28: How do you build tabs with Tabs and Tab?](#28-how-do-you-build-tabs-with-tabs-and-tab)
- [29: How do you control which tab is active?](#29-how-do-you-control-which-tab-is-active)
- [30: What is the Carousel component?](#30-what-is-the-carousel-component)
- [31: How do you turn off the Carousel's auto-advance?](#31-how-do-you-turn-off-the-carousels-auto-advance)
- [32: How does the Dropdown component work?](#32-how-does-the-dropdown-component-work)
- [33: What is DropdownButton for?](#33-what-is-dropdownbutton-for)
- [34: How do you make a Toast notification?](#34-how-do-you-make-a-toast-notification)
- [35: Which values does the ToastContainer position prop accept?](#35-which-values-does-the-toastcontainer-position-prop-accept)
- [36: How do you style a table with Table?](#36-how-do-you-style-a-table-with-table)
- [37: How do you make a Table scroll horizontally on small screens?](#37-how-do-you-make-a-table-scroll-horizontally-on-small-screens)
- [38: What does the Image component add?](#38-what-does-the-image-component-add)
- [39: What is the Stack component?](#39-what-is-the-stack-component)
- [40: How do you keep a fixed aspect ratio with Ratio?](#40-how-do-you-keep-a-fixed-aspect-ratio-with-ratio)
- [41: How do you show a ProgressBar?](#41-how-do-you-show-a-progressbar)
- [42: How do you show a loading skeleton with Placeholder?](#42-how-do-you-show-a-loading-skeleton-with-placeholder)
- [43: How do you add pagination?](#43-how-do-you-add-pagination)
- [44: How do you build a Breadcrumb trail?](#44-how-do-you-build-a-breadcrumb-trail)
- [45: How do you group buttons together?](#45-how-do-you-group-buttons-together)
- [46: How do you make a group of toggle buttons?](#46-how-do-you-make-a-group-of-toggle-buttons)
- [47: How do you attach text or buttons to an input with InputGroup?](#47-how-do-you-attach-text-or-buttons-to-an-input-with-inputgroup)
- [48: How do you use a floating label on a form field?](#48-how-do-you-use-a-floating-label-on-a-form-field)
- [49: How do you create a select and a range slider in React Bootstrap?](#49-how-do-you-create-a-select-and-a-range-slider-in-react-bootstrap)
- [50: What does a Figure component look like in use?](#50-what-does-a-figure-component-look-like-in-use)

### Moderate Questions (51-100)

- [51: How do you use Bootstrap's data-bs-theme color modes with React Bootstrap?](#51-how-do-you-use-bootstraps-data-bs-theme-color-modes-with-react-bootstrap)
- [52: How do you set data-bs-theme for the whole app?](#52-how-do-you-set-data-bs-theme-for-the-whole-app)
- [53: What does ThemeProvider do?](#53-what-does-themeprovider-do)
- [54: When would you change the breakpoints in ThemeProvider?](#54-when-would-you-change-the-breakpoints-in-themeprovider)
- [55: How do you rename the class prefix of a component?](#55-how-do-you-rename-the-class-prefix-of-a-component)
- [56: How do you add a custom variant to a React Bootstrap component?](#56-how-do-you-add-a-custom-variant-to-a-react-bootstrap-component)
- [57: How do you customize Bootstrap with Sass for React Bootstrap?](#57-how-do-you-customize-bootstrap-with-sass-for-react-bootstrap)
- [58: Why should you import the Sass functions and variables before Bootstrap?](#58-why-should-you-import-the-sass-functions-and-variables-before-bootstrap)
- [59: How do you use Sass with Next.js and React Bootstrap?](#59-how-do-you-use-sass-with-nextjs-and-react-bootstrap)
- [60: How do you use React Bootstrap in a Next.js App Router project?](#60-how-do-you-use-react-bootstrap-in-a-nextjs-app-router-project)
- [61: How do you use the Next.js Link component with React Bootstrap?](#61-how-do-you-use-the-nextjs-link-component-with-react-bootstrap)
- [62: How do you handle the Modal in server-rendered pages?](#62-how-do-you-handle-the-modal-in-server-rendered-pages)
- [63: What does the Modal size and fullscreen props do?](#63-what-does-the-modal-size-and-fullscreen-props-do)
- [64: How do you put a form inside a Modal and submit it?](#64-how-do-you-put-a-form-inside-a-modal-and-submit-it)
- [65: How do you stop a Modal from closing when the user clicks the backdrop?](#65-how-do-you-stop-a-modal-from-closing-when-the-user-clicks-the-backdrop)
- [66: How do you build a responsive navigation drawer with Navbar.Offcanvas?](#66-how-do-you-build-a-responsive-navigation-drawer-with-navbaroffcanvas)
- [67: How do you use Offcanvas responsively without a navbar?](#67-how-do-you-use-offcanvas-responsively-without-a-navbar)
- [68: How do you control when a Dropdown closes?](#68-how-do-you-control-when-a-dropdown-closes)
- [69: How do you control a Dropdown's open state?](#69-how-do-you-control-a-dropdowns-open-state)
- [70: How do you change the placement of an Overlay or Tooltip?](#70-how-do-you-change-the-placement-of-an-overlay-or-tooltip)
- [71: How do you show a Popover on click instead of hover?](#71-how-do-you-show-a-popover-on-click-instead-of-hover)
- [72: Why does a Tooltip on a disabled button not appear?](#72-why-does-a-tooltip-on-a-disabled-button-not-appear)
- [73: How do you control a Carousel from outside?](#73-how-do-you-control-a-carousel-from-outside)
- [74: What does mountOnEnter and unmountOnExit do on Tabs?](#74-what-does-mountonenter-and-unmountonexit-do-on-tabs)
- [75: How do you pass a custom className and keep the Bootstrap classes?](#75-how-do-you-pass-a-custom-classname-and-keep-the-bootstrap-classes)
- [76: How do you validate a React Bootstrap form with react-hook-form?](#76-how-do-you-validate-a-react-bootstrap-form-with-react-hook-form)
- [77: What does noValidate do on a React Bootstrap Form?](#77-what-does-novalidate-do-on-a-react-bootstrap-form)
- [78: What is the validated prop on Form?](#78-what-is-the-validated-prop-on-form)
- [79: How do you show a feedback message for a checkbox?](#79-how-do-you-show-a-feedback-message-for-a-checkbox)
- [80: How do you build a floating label form with Form.Floating?](#80-how-do-you-build-a-floating-label-form-with-formfloating)
- [81: How do you handle an async submit with a spinner on the Button?](#81-how-do-you-handle-an-async-submit-with-a-spinner-on-the-button)
- [82: How do you sync Tabs with the URL?](#82-how-do-you-sync-tabs-with-the-url)
- [83: How do you show a list of toasts from application state?](#83-how-do-you-show-a-list-of-toasts-from-application-state)
- [84: How do you test a Modal with React Testing Library?](#84-how-do-you-test-a-modal-with-react-testing-library)
- [85: How do you test that a Toast closes?](#85-how-do-you-test-that-a-toast-closes)
- [86: How do you test an OverlayTrigger tooltip?](#86-how-do-you-test-an-overlaytrigger-tooltip)
- [87: What is the main bundle-size advice for React Bootstrap?](#87-what-is-the-main-bundle-size-advice-for-react-bootstrap)
- [88: How can you reduce the Bootstrap CSS you ship?](#88-how-can-you-reduce-the-bootstrap-css-you-ship)
- [89: How do you make the Navbar keep an accessible name for the toggle?](#89-how-do-you-make-the-navbar-keep-an-accessible-name-for-the-toggle)
- [90: How do you label form controls for screen readers?](#90-how-do-you-label-form-controls-for-screen-readers)
- [91: How do you make a Card into a clickable link?](#91-how-do-you-make-a-card-into-a-clickable-link)
- [92: How do you use a Stack in a responsive layout?](#92-how-do-you-use-a-stack-in-a-responsive-layout)
- [93: How do you pick between Row and Stack?](#93-how-do-you-pick-between-row-and-stack)
- [94: How do you add a Spinner-based full page loading state?](#94-how-do-you-add-a-spinner-based-full-page-loading-state)
- [95: How do you build a search results pagination that reads from state?](#95-how-do-you-build-a-search-results-pagination-that-reads-from-state)
- [96: How do you change the Button's rendered element?](#96-how-do-you-change-the-buttons-rendered-element)
- [97: What is the best way to show a list of items with ListGroup actions?](#97-what-is-the-best-way-to-show-a-list-of-items-with-listgroup-actions)
- [98: How do you add a Badge with a count to a Nav.Link?](#98-how-do-you-add-a-badge-with-a-count-to-a-navlink)
- [99: How do you lay out a Breadcrumb in a Next.js app?](#99-how-do-you-lay-out-a-breadcrumb-in-a-nextjs-app)
- [100: Why should you prefer the Container and grid over fixed pixel widths?](#100-why-should-you-prefer-the-container-and-grid-over-fixed-pixel-widths)

### Advanced Questions (101-150)

- [101: What does React Bootstrap build on under the hood?](#101-what-does-react-bootstrap-build-on-under-the-hood)
- [102: Why does react-bootstrap depend on @restart/ui?](#102-why-does-react-bootstrap-depend-on-restartui)
- [103: What did the migration to @restart/ui change for Modal and Tabs?](#103-what-did-the-migration-to-restartui-change-for-modal-and-tabs)
- [104: What is SSRProvider and when do you need it?](#104-what-is-ssrprovider-and-when-do-you-need-it)
- [105: Do you still need SSRProvider in React 18 and later?](#105-do-you-still-need-ssrprovider-in-react-18-and-later)
- [106: How does the Modal manage body scroll and stacked dialogs?](#106-how-does-the-modal-manage-body-scroll-and-stacked-dialogs)
- [107: Why can two Modals fight over scroll and focus?](#107-why-can-two-modals-fight-over-scroll-and-focus)
- [108: How do you test React Bootstrap components without waiting for transitions?](#108-how-do-you-test-react-bootstrap-components-without-waiting-for-transitions)
- [109: What is the cost of rendering many Dropdowns on one page?](#109-what-is-the-cost-of-rendering-many-dropdowns-on-one-page)
- [110: How do Tabs and Accordion affect rendering cost?](#110-how-do-tabs-and-accordion-affect-rendering-cost)
- [111: How do you reduce the JavaScript that React Bootstrap adds to a page?](#111-how-do-you-reduce-the-javascript-that-react-bootstrap-adds-to-a-page)
- [112: What is the difference between the Bootstrap CSS and the React Bootstrap JavaScript?](#112-what-is-the-difference-between-the-bootstrap-css-and-the-react-bootstrap-javascript)
- [113: Why should you not load the Bootstrap JavaScript bundle alongside React Bootstrap?](#113-why-should-you-not-load-the-bootstrap-javascript-bundle-alongside-react-bootstrap)
- [114: How do you avoid class name collisions with Tailwind or another CSS framework?](#114-how-do-you-avoid-class-name-collisions-with-tailwind-or-another-css-framework)
- [115: How do you lint for a missing Bootstrap stylesheet in a large app?](#115-how-do-you-lint-for-a-missing-bootstrap-stylesheet-in-a-large-app)
- [116: How do you make a custom component that uses the same bsPrefix convention?](#116-how-do-you-make-a-custom-component-that-uses-the-same-bsprefix-convention)
- [117: How do you move a Bootstrap-classed component from a bsPrefix to a design system?](#117-how-do-you-move-a-bootstrap-classed-component-from-a-bsprefix-to-a-design-system)
- [118: What changed for CardColumns in v2?](#118-what-changed-for-cardcolumns-in-v2)
- [119: What changed for the Col span default in v2?](#119-what-changed-for-the-col-span-default-in-v2)
- [120: How do you migrate Dropdown alignment from v1 to v2?](#120-how-do-you-migrate-dropdown-alignment-from-v1-to-v2)
- [121: What changed for SafeAnchor in v2?](#121-what-changed-for-safeanchor-in-v2)
- [122: What changed for onSelect on NavItem and DropdownItem?](#122-what-changed-for-onselect-on-navitem-and-dropdownitem)
- [123: What changed for keyboard navigation in Nav in v2?](#123-what-changed-for-keyboard-navigation-in-nav-in-v2)
- [124: What changed for FormCheck validation props in v2?](#124-what-changed-for-formcheck-validation-props-in-v2)
- [125: What is the difference between React Bootstrap v1 and v2 for Bootstrap versions?](#125-what-is-the-difference-between-react-bootstrap-v1-and-v2-for-bootstrap-versions)
- [126: How do you support right-to-left layouts with React Bootstrap?](#126-how-do-you-support-right-to-left-layouts-with-react-bootstrap)
- [127: How does the Bootstrap RTL stylesheet differ from the LTR one?](#127-how-does-the-bootstrap-rtl-stylesheet-differ-from-the-ltr-one)
- [128: How do you set up the Carousel for accessibility?](#128-how-do-you-set-up-the-carousel-for-accessibility)
- [129: When should you pick Modal over Offcanvas?](#129-when-should-you-pick-modal-over-offcanvas)
- [130: When is a Popover a better choice than a Modal?](#130-when-is-a-popover-a-better-choice-than-a-modal)
- [131: How do you avoid z-index conflicts between a fixed Navbar and overlays?](#131-how-do-you-avoid-z-index-conflicts-between-a-fixed-navbar-and-overlays)
- [132: Why might a Tooltip be clipped inside a scrolling container?](#132-why-might-a-tooltip-be-clipped-inside-a-scrolling-container)
- [133: How do you set focus when a Modal opens?](#133-how-do-you-set-focus-when-a-modal-opens)
- [134: How do you keep an Alert accessible when it appears dynamically?](#134-how-do-you-keep-an-alert-accessible-when-it-appears-dynamically)
- [135: What are the security risks with the href prop on Button, Nav.Link and Dropdown.Item?](#135-what-are-the-security-risks-with-the-href-prop-on-button-navlink-and-dropdownitem)
- [136: How do you handle Form submissions securely with React Bootstrap?](#136-how-do-you-handle-form-submissions-securely-with-react-bootstrap)
- [137: How do you test that a form error message is shown?](#137-how-do-you-test-that-a-form-error-message-is-shown)
- [138: What are the performance risks of rendering many Form.Control elements?](#138-what-are-the-performance-risks-of-rendering-many-formcontrol-elements)
- [139: Why can a large Table with many Dropdowns be slow?](#139-why-can-a-large-table-with-many-dropdowns-be-slow)
- [140: How do you use React.memo with React Bootstrap components?](#140-how-do-you-use-reactmemo-with-react-bootstrap-components)
- [141: How do you migrate a Bootstrap 4 project's class names to Bootstrap 5?](#141-how-do-you-migrate-a-bootstrap-4-projects-class-names-to-bootstrap-5)
- [142: What changed for the Badge color API between Bootstrap 4 and 5?](#142-what-changed-for-the-badge-color-api-between-bootstrap-4-and-5)
- [143: How do you decide between a Dropdown and a Nav with tabs?](#143-how-do-you-decide-between-a-dropdown-and-a-nav-with-tabs)
- [144: When should you not use React Bootstrap?](#144-when-should-you-not-use-react-bootstrap)
- [145: What trade-offs come with using a styled library instead of headless components?](#145-what-trade-offs-come-with-using-a-styled-library-instead-of-headless-components)
- [146: How do you handle a Modal that must open from a route change?](#146-how-do-you-handle-a-modal-that-must-open-from-a-route-change)
- [147: What is the risk of putting a Navbar with Offcanvas inside a conditional render?](#147-what-is-the-risk-of-putting-a-navbar-with-offcanvas-inside-a-conditional-render)
- [148: How do you handle a multi-step form using Tabs or Carousel?](#148-how-do-you-handle-a-multi-step-form-using-tabs-or-carousel)
- [149: How do you debug a styling difference between a dev build and a production build?](#149-how-do-you-debug-a-styling-difference-between-a-dev-build-and-a-production-build)
- [150: What is the best way to upgrade react-bootstrap safely in a large app?](#150-what-is-the-best-way-to-upgrade-react-bootstrap-safely-in-a-large-app)

---

# Easy Questions (1-50)

## 1: What is React Bootstrap?

React Bootstrap is a set of React components that render the markup and CSS classes of Bootstrap 5. Each component, such as `Button`, `Modal` or `Form.Control`, is a React component with props, so you do not write `data-bs-*` attributes or call jQuery plugins by hand. It does not ship the CSS itself, so you still import the Bootstrap stylesheet in your app.

## 2: How do you install React Bootstrap and Bootstrap?

Install both packages. React Bootstrap provides the components and Bootstrap provides the CSS they depend on.

```bash
npm install react-bootstrap@2.10.10 bootstrap@5.3
```

## 3: How do you import the Bootstrap CSS into a React app?

Import the compiled stylesheet once, usually in your entry file or root layout. Without it the components render with no styling.

```tsx
// src/main.tsx
import "bootstrap/dist/css/bootstrap.min.css";
import { createRoot } from "react-dom/client";
import App from "./App";

createRoot(document.getElementById("root")!).render(<App />);
```

## 4: What are the two ways to import a React Bootstrap component?

You can import from the package root, which is convenient but can pull in more code, or from the per-component path, which keeps bundles small. Both forms refer to the same component.

```tsx
import { Button, Card } from "react-bootstrap";
// or
import Button from "react-bootstrap/Button";
import Card from "react-bootstrap/Card";
```

## 5: What does the variant prop do on Button?

The `variant` prop sets the Bootstrap color style of a component. On `Button`, `variant="primary"` adds the `btn-primary` class, and other standard names such as `secondary`, `success`, `danger` and `outline-primary` work the same way.

```tsx
import Button from "react-bootstrap/Button";

export function SaveButtons() {
  return (
    <>
      <Button variant="primary">Save</Button>{" "}
      <Button variant="outline-danger">Delete</Button>
    </>
  );
}
```

## 6: What are the size options on Button?

`Button` accepts `size="sm"` or `size="lg"`, which add `btn-sm` or `btn-lg`. Leave `size` out for the default size.

```tsx
<Button size="lg" variant="success">
  Continue
</Button>
```

## 7: How do you make a Button act like a link?

Pass `href` to `Button` and it renders an anchor styled as a button. You can also use the `as` prop to render a different element, such as a router link.

```tsx
import Button from "react-bootstrap/Button";

<Button href="/docs" variant="link">
  Read the docs
</Button>;
```

## 8: What is the Container component for?

`Container` sets the page's horizontal width and padding. It is the wrapper that the grid `Row` and `Col` components expect. Pass `fluid` to make it span the full width of the viewport at every breakpoint.

```tsx
import Container from "react-bootstrap/Container";

<Container>
  <p>Constrained to the Bootstrap breakpoint width.</p>
</Container>;

<Container fluid>
  <p>Spans the full viewport width.</p>
</Container>;
```

## 9: How does the grid work with Row and Col?

`Row` creates a flex row and `Col` creates a column inside it. Columns split the 12-unit grid, and a bare `Col` shares the remaining space equally with its siblings. Set breakpoint props such as `md` to control widths at larger screen sizes.

```tsx
import Container from "react-bootstrap/Container";
import Row from "react-bootstrap/Row";
import Col from "react-bootstrap/Col";

export function Layout() {
  return (
    <Container>
      <Row>
        <Col xs={12} md={8}>
          Main content
        </Col>
        <Col xs={12} md={4}>
          Sidebar
        </Col>
      </Row>
    </Container>
  );
}
```

## 10: How do you set grid columns for several breakpoints at once?

Each breakpoint prop on `Col`, such as `xs`, `sm`, `md`, `lg`, `xl` and `xxl`, takes a number from 1 to 12, `'auto'`, or an object with a `span` and an `offset`. Mixing these lets you change the column layout as the screen grows.

```tsx
<Col xs={12} md={{ span: 6, offset: 3 }} lg={4}>
  Centered on medium screens
</Col>
```

## 11: What is the Card component?

`Card` is a container with a border, background and optional header, body and footer. Its subcomponents are `Card.Img`, `Card.Header`, `Card.Body`, `Card.Title`, `Card.Text` and `Card.Footer`. Use them instead of writing the Bootstrap classes yourself.

```tsx
import Card from "react-bootstrap/Card";
import Button from "react-bootstrap/Button";

export function ProductCard() {
  return (
    <Card style={{ width: "18rem" }}>
      <Card.Img variant="top" src="/shoe.jpg" />
      <Card.Body>
        <Card.Title>Running shoe</Card.Title>
        <Card.Text>Lightweight and breathable.</Card.Text>
        <Button variant="primary">Buy</Button>
      </Card.Body>
    </Card>
  );
}
```

## 12: How do you build a navigation bar with Navbar?

`Navbar` is the outer bar, `Navbar.Brand` is the logo or title, `Navbar.Toggle` opens the collapsed menu, and `Navbar.Collapse` holds the links. The `expand` prop sets the breakpoint below which the links collapse behind the toggle.

```tsx
import Navbar from "react-bootstrap/Navbar";
import Nav from "react-bootstrap/Nav";
import Container from "react-bootstrap/Container";

export function AppNav() {
  return (
    <Navbar bg="dark" data-bs-theme="dark" expand="lg">
      <Container>
        <Navbar.Brand href="/">Shop</Navbar.Brand>
        <Navbar.Toggle aria-controls="main-nav" />
        <Navbar.Collapse id="main-nav">
          <Nav className="me-auto">
            <Nav.Link href="/products">Products</Nav.Link>
            <Nav.Link href="/cart">Cart</Nav.Link>
          </Nav>
        </Navbar.Collapse>
      </Container>
    </Navbar>
  );
}
```

## 13: What is the difference between Nav and Navbar?

`Nav` is a list of links that can be styled as tabs, pills or an underline, and it can live anywhere on a page. `Navbar` is the top-level bar that holds the brand, the toggle and the collapsible area, and it often contains a `Nav`. Use `Nav` alone for in-page navigation and `Navbar` for the site header.

## 14: How do you make a Form with React Bootstrap?

`Form` wraps the fields. `Form.Group` wraps one field with its label, `Form.Label` gives the text and `Form.Control` renders the input. Connect the label and input with `controlId` on the group so the label is associated with the field.

```tsx
import Form from "react-bootstrap/Form";
import Button from "react-bootstrap/Button";

export function LoginForm() {
  return (
    <Form>
      <Form.Group className="mb-3" controlId="email">
        <Form.Label>Email address</Form.Label>
        <Form.Control type="email" placeholder="name@example.com" />
      </Form.Group>
      <Button type="submit">Sign in</Button>
    </Form>
  );
}
```

## 15: What does Form.Control render?

`Form.Control` renders an `<input>` by default and adds the Bootstrap `form-control` class. Pass `as="textarea"` for a multi-line field or `as="select"` for a select element. You can also pass `size="sm"` or `size="lg"` to change the field size.

```tsx
<Form.Control as="textarea" rows={4} placeholder="Message" />
<Form.Control size="lg" type="text" />
```

## 16: How do you show validation feedback in a form?

Set `isInvalid` or `isValid` on `Form.Control`, then render a `Form.Control.Feedback` after it. Use `type="invalid"` or `type="valid"` on the feedback so it shows only in the matching state.

```tsx
import { useState } from "react";
import Form from "react-bootstrap/Form";

export function NameField() {
  const [name, setName] = useState("");
  const invalid = name.length > 0 && name.length < 3;

  return (
    <Form.Group controlId="name">
      <Form.Label>Name</Form.Label>
      <Form.Control
        value={name}
        onChange={(e) => setName(e.target.value)}
        isInvalid={invalid}
      />
      <Form.Control.Feedback type="invalid">
        Use at least 3 characters.
      </Form.Control.Feedback>
    </Form.Group>
  );
}
```

## 17: How do checkboxes and switches work in React Bootstrap?

Use `Form.Check` for a checkbox or radio, and pass `type="switch"` to get a toggle style. The `label` prop sets the text, and `id` links the label to the input. A `Form.Switch` export also exists, but `Form.Check` with `type="switch"` is the form this file uses.

```tsx
import Form from "react-bootstrap/Form";

<Form.Check
  type="switch"
  id="notifications"
  label="Email notifications"
  defaultChecked
/>;
```

## 18: How do you add a Modal dialog?

A `Modal` is shown when `show` is true and it calls `onHide` when the user closes it. Put the content in `Modal.Header`, `Modal.Body` and `Modal.Footer`, with `Modal.Title` inside the header. The modal stays closed unless you control `show` with state.

```tsx
import { useState } from "react";
import Modal from "react-bootstrap/Modal";
import Button from "react-bootstrap/Button";

export function ConfirmDialog() {
  const [show, setShow] = useState(false);

  return (
    <>
      <Button onClick={() => setShow(true)}>Open</Button>
      <Modal show={show} onHide={() => setShow(false)}>
        <Modal.Header closeButton>
          <Modal.Title>Are you sure?</Modal.Title>
        </Modal.Header>
        <Modal.Body>This action cannot be undone.</Modal.Body>
        <Modal.Footer>
          <Button variant="secondary" onClick={() => setShow(false)}>
            Cancel
          </Button>
          <Button variant="danger">Delete</Button>
        </Modal.Footer>
      </Modal>
    </>
  );
}
```

## 19: What does the closeButton prop do on Modal.Header?

Setting `closeButton` on `Modal.Header` renders the standard X button. The button calls the modal's `onHide`, so the parent state updates without extra wiring. Omit it if you want the user to leave through a footer button only.

## 20: What is the Offcanvas component?

`Offcanvas` is a side panel that slides in from an edge of the screen. The `placement` prop sets the edge to `start`, `end`, `top` or `bottom`. Like `Modal`, it is open when `show` is true and calls `onHide` when it should close.

```tsx
import { useState } from "react";
import Offcanvas from "react-bootstrap/Offcanvas";

export function MenuPanel() {
  const [show, setShow] = useState(false);

  return (
    <Offcanvas show={show} onHide={() => setShow(false)} placement="start">
      <Offcanvas.Header closeButton>
        <Offcanvas.Title>Menu</Offcanvas.Title>
      </Offcanvas.Header>
      <Offcanvas.Body>Navigation goes here.</Offcanvas.Body>
    </Offcanvas>
  );
}
```

## 21: How do you show a Tooltip or Popover?

Wrap the element in `OverlayTrigger`, pass the bubble as the `overlay` prop, and set `placement`. `Tooltip` and `Popover` each need an `id` so that the trigger can link to them for screen readers.

```tsx
import OverlayTrigger from "react-bootstrap/OverlayTrigger";
import Tooltip from "react-bootstrap/Tooltip";
import Button from "react-bootstrap/Button";

const tip = <Tooltip id="save-tip">Saves your draft</Tooltip>;

export function SaveWithTip() {
  return (
    <OverlayTrigger placement="top" overlay={tip}>
      <Button>Save</Button>
    </OverlayTrigger>
  );
}
```

## 22: What is the ListGroup component used for?

`ListGroup` renders a vertical list of items with Bootstrap styling. Use `ListGroup.Item` for each row, and pass `action` or `as="button"` when the row should respond to clicks. It suits menus, settings lists and simple tables of options.

```tsx
import ListGroup from "react-bootstrap/ListGroup";

<ListGroup>
  <ListGroup.Item action href="#inbox">
    Inbox
  </ListGroup.Item>
  <ListGroup.Item action href="#sent">
    Sent
  </ListGroup.Item>
  <ListGroup.Item action href="#drafts">
    Drafts
  </ListGroup.Item>
</ListGroup>;
```

## 23: How do you show alerts with the Alert component?

`Alert` shows a message box with a color set by `variant`. Pass `dismissible` to add a close button, and listen to `onClose` to hide it. Use `Alert.Heading` and `Alert.Link` for richer messages.

```tsx
import { useState } from "react";
import Alert from "react-bootstrap/Alert";

export function Notice() {
  const [show, setShow] = useState(true);
  if (!show) return null;

  return (
    <Alert variant="warning" dismissible onClose={() => setShow(false)}>
      <Alert.Heading>Heads up</Alert.Heading>
      Your trial ends in three days.
    </Alert>
  );
}
```

## 24: What is Badge used for?

`Badge` is a small label that shows a count or a status next to other text. Set `bg` to choose the color, such as `bg="danger"`, and add `pill` for rounded ends. Badges are inline elements, so they fit inside headings and buttons.

```tsx
import Badge from "react-bootstrap/Badge";
import Button from "react-bootstrap/Button";

<Button variant="primary">
  Messages{" "}
  <Badge bg="light" text="dark">
    4
  </Badge>
</Button>;
```

## 25: What does the Spinner component do?

`Spinner` shows a loading indicator. It supports `animation="border"` (the default) or `animation="grow"`, and a `size="sm"` option for use inside buttons. Add visually hidden text so screen reader users know that something is loading.

```tsx
import Spinner from "react-bootstrap/Spinner";

<Spinner animation="border" role="status">
  <span className="visually-hidden">Loading...</span>
</Spinner>;
```

## 26: How do you build an Accordion?

`Accordion` holds `Accordion.Item` entries. Each item has an `eventKey`, and its `Accordion.Header` contains an `Accordion.Button` that toggles the matching `Accordion.Body`. By default only one item opens at a time.

```tsx
import Accordion from "react-bootstrap/Accordion";

export function Faq() {
  return (
    <Accordion defaultActiveKey="0">
      <Accordion.Item eventKey="0">
        <Accordion.Header>What is the return window?</Accordion.Header>
        <Accordion.Body>You can return items within 30 days.</Accordion.Body>
      </Accordion.Item>
      <Accordion.Item eventKey="1">
        <Accordion.Header>Do you ship abroad?</Accordion.Header>
        <Accordion.Body>Yes, to most countries.</Accordion.Body>
      </Accordion.Item>
    </Accordion>
  );
}
```

## 27: How do you let several Accordion items stay open at once?

Set `alwaysOpen` on the `Accordion`. The `activeKey` then becomes an array of open item keys, which you can control with state if you need to.

```tsx
<Accordion alwaysOpen defaultActiveKey={["0", "1"]}>
  {/* Accordion.Item children */}
</Accordion>
```

## 28: How do you build tabs with Tabs and Tab?

`Tabs` takes a `defaultActiveKey` and renders one `Tab` for each child. Each `Tab` has an `eventKey` and a `title`, and its children are the panel content. The panels switch when the user clicks a tab title.

```tsx
import Tabs from "react-bootstrap/Tabs";
import Tab from "react-bootstrap/Tab";

export function ProfileTabs() {
  return (
    <Tabs defaultActiveKey="profile" id="profile-tabs" className="mb-3">
      <Tab eventKey="profile" title="Profile">
        Name, email and avatar.
      </Tab>
      <Tab eventKey="billing" title="Billing">
        Plan and invoices.
      </Tab>
    </Tabs>
  );
}
```

## 29: How do you control which tab is active?

Pass `activeKey` and `onSelect` to `Tabs` to make it controlled. The `onSelect` callback receives the new key, so you can update state or the URL.

```tsx
import { useState } from "react";
import Tabs from "react-bootstrap/Tabs";
import Tab from "react-bootstrap/Tab";

export function ControlledTabs() {
  const [key, setKey] = useState("profile");

  return (
    <Tabs
      id="controlled"
      activeKey={key}
      onSelect={(k) => setKey(k ?? "profile")}
    >
      <Tab eventKey="profile" title="Profile">
        Profile panel
      </Tab>
      <Tab eventKey="billing" title="Billing">
        Billing panel
      </Tab>
    </Tabs>
  );
}
```

## 30: What is the Carousel component?

`Carousel` cycles through slides. Each slide is a `Carousel.Item` that can contain an image and a `Carousel.Caption`. By default it shows previous and next controls and indicators, and it can auto advance when you set the `interval` prop.

```tsx
import Carousel from "react-bootstrap/Carousel";

export function Hero() {
  return (
    <Carousel interval={5000}>
      <Carousel.Item>
        <img className="d-block w-100" src="/slide1.jpg" alt="Spring sale" />
        <Carousel.Caption>
          <h3>Spring sale</h3>
        </Carousel.Caption>
      </Carousel.Item>
      <Carousel.Item>
        <img className="d-block w-100" src="/slide2.jpg" alt="New arrivals" />
      </Carousel.Item>
    </Carousel>
  );
}
```

## 31: How do you turn off the Carousel's auto-advance?

Set `interval={null}` to stop automatic sliding while keeping the controls. Setting `interval` to a number of milliseconds starts the timer.

## 32: How does the Dropdown component work?

`Dropdown` wraps a `Dropdown.Toggle`, which is the button, and a `Dropdown.Menu` that contains `Dropdown.Item` rows. Clicking the toggle opens the menu, and choosing an item closes it. Use `Dropdown.Divider` and `Dropdown.Header` to group items.

```tsx
import Dropdown from "react-bootstrap/Dropdown";

export function AccountMenu() {
  return (
    <Dropdown>
      <Dropdown.Toggle variant="secondary" id="account-menu">
        Account
      </Dropdown.Toggle>
      <Dropdown.Menu>
        <Dropdown.Item href="/profile">Profile</Dropdown.Item>
        <Dropdown.Item href="/settings">Settings</Dropdown.Item>
        <Dropdown.Divider />
        <Dropdown.Item href="/logout">Sign out</Dropdown.Item>
      </Dropdown.Menu>
    </Dropdown>
  );
}
```

## 33: What is DropdownButton for?

`DropdownButton` is a shortcut that combines the toggle and the menu. You pass the label in the `title` prop and the items as children. It is quicker to write, but `Dropdown` with explicit parts gives you more control over the toggle.

```tsx
import DropdownButton from "react-bootstrap/DropdownButton";
import Dropdown from "react-bootstrap/Dropdown";

<DropdownButton id="sort" title="Sort by" variant="light">
  <Dropdown.Item href="?sort=new">Newest</Dropdown.Item>
  <Dropdown.Item href="?sort=price">Price</Dropdown.Item>
</DropdownButton>;
```

## 34: How do you make a Toast notification?

`Toast` shows a short message. Give it a `show` flag and an `onClose` callback, and put the header and body in `Toast.Header` and `Toast.Body`. Wrap toasts in a `ToastContainer` so they stack in a fixed corner.

```tsx
import { useState } from "react";
import Toast from "react-bootstrap/Toast";
import ToastContainer from "react-bootstrap/ToastContainer";

export function SavedToast() {
  const [show, setShow] = useState(true);

  return (
    <ToastContainer position="top-end" className="p-3">
      <Toast show={show} onClose={() => setShow(false)} delay={3000} autohide>
        <Toast.Header>
          <strong className="me-auto">Saved</strong>
        </Toast.Header>
        <Toast.Body>Your changes were saved.</Toast.Body>
      </Toast>
    </ToastContainer>
  );
}
```

## 35: Which values does the ToastContainer position prop accept?

`position` accepts a combined value such as `top-start`, `top-center`, `top-end`, `middle-start`, `middle-center`, `middle-end`, `bottom-start`, `bottom-center` or `bottom-end`. These map to the corner and edge placement of the container on the page.

## 36: How do you style a table with Table?

`Table` renders a `<table>` with Bootstrap styling. Props such as `striped`, `bordered`, `hover` and `size="sm"` add the matching classes. Use the standard `thead` and `tbody` elements inside it.

```tsx
import Table from "react-bootstrap/Table";

export function UsersTable() {
  return (
    <Table striped hover>
      <thead>
        <tr>
          <th>Name</th>
          <th>Role</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Ana</td>
          <td>Admin</td>
        </tr>
      </tbody>
    </Table>
  );
}
```

## 37: How do you make a Table scroll horizontally on small screens?

Set `responsive` on the `Table`. It wraps the table in a container that scrolls sideways. You can pass a breakpoint string, such as `responsive="md"`, to scroll only below that breakpoint.

## 38: What does the Image component add?

`Image` renders an `<img>` with Bootstrap helper classes. The `fluid` prop makes it scale to its container, `rounded` adds rounded corners, `roundedCircle` makes it a circle and `thumbnail` adds a border and padding.

```tsx
import Image from "react-bootstrap/Image";

<Image
  src="/avatar.jpg"
  roundedCircle
  width={96}
  height={96}
  alt="Profile photo"
/>;
```

## 39: What is the Stack component?

`Stack` lays out children in a row or column with an even gap between them, without writing flex classes. Set `direction="horizontal"` for a row. The `gap` prop takes a number from the Bootstrap spacing scale.

```tsx
import Stack from "react-bootstrap/Stack";
import Button from "react-bootstrap/Button";

<Stack direction="horizontal" gap={2}>
  <Button>Save</Button>
  <Button variant="outline-secondary">Cancel</Button>
</Stack>;
```

## 40: How do you keep a fixed aspect ratio with Ratio?

`Ratio` wraps one child, such as an `<iframe>` or `<img>`, and keeps it at a set shape. The `aspectRatio` prop accepts values such as `"16x9"`, `"4x3"`, `"1x1"` or `"21x9"`, and the child fills the box.

```tsx
import Ratio from "react-bootstrap/Ratio";

<Ratio aspectRatio="16x9">
  <iframe src="https://www.youtube.com/embed/VIDEO_ID" title="Intro video" />
</Ratio>;
```

## 41: How do you show a ProgressBar?

`ProgressBar` displays a value between `min` and `max`, set with `now`. Use `variant` for color, `striped` and `animated` for the stripe effect, and `label` for text inside the bar.

```tsx
import ProgressBar from "react-bootstrap/ProgressBar";

<ProgressBar now={60} label="60%" variant="success" />;
```

## 42: How do you show a loading skeleton with Placeholder?

`Placeholder` draws a grey block that stands in for content while data loads. Set `animation` to `"glow"` or `"wave"`, and choose the element with `as` and the width with `xs`. Use `Placeholder.Button` for placeholder buttons.

```tsx
import Placeholder from "react-bootstrap/Placeholder";

<Placeholder as="p" animation="glow">
  <Placeholder xs={7} /> <Placeholder xs={4} /> <Placeholder xs={6} />
</Placeholder>;
```

## 43: How do you add pagination?

`Pagination` renders a list of `Pagination.Item` entries. Each item has an `active` flag and an `onClick` handler. `Pagination.Prev`, `Pagination.Next`, `Pagination.First` and `Pagination.Last` are available for the ends of the range.

```tsx
import Pagination from "react-bootstrap/Pagination";

<Pagination>
  <Pagination.Prev />
  <Pagination.Item active>1</Pagination.Item>
  <Pagination.Item>2</Pagination.Item>
  <Pagination.Next />
</Pagination>;
```

## 44: How do you build a Breadcrumb trail?

`Breadcrumb` is an ordered list of links that shows where the page sits in the site. Each `Breadcrumb.Item` takes an `href`, and the item marked `active` is the current page without a link.

```tsx
import Breadcrumb from "react-bootstrap/Breadcrumb";

<Breadcrumb>
  <Breadcrumb.Item href="/">Home</Breadcrumb.Item>
  <Breadcrumb.Item href="/products">Products</Breadcrumb.Item>
  <Breadcrumb.Item active>Running shoes</Breadcrumb.Item>
</Breadcrumb>;
```

## 45: How do you group buttons together?

`ButtonGroup` joins buttons into one visual unit, and `vertical` stacks them. `ButtonToolbar` holds several groups side by side. Keep each `Button` inside a group rather than styling them one by one.

```tsx
import Button from "react-bootstrap/Button";
import ButtonGroup from "react-bootstrap/ButtonGroup";

<ButtonGroup aria-label="Text alignment">
  <Button variant="secondary">Left</Button>
  <Button variant="secondary">Center</Button>
  <Button variant="secondary">Right</Button>
</ButtonGroup>;
```

## 46: How do you make a group of toggle buttons?

`ToggleButtonGroup` manages a set of `ToggleButton` items. Set `type="radio"` for one choice, which needs a `name`, or `type="checkbox"` for many. Each `ToggleButton` needs an `id` and a `value`.

```tsx
import { useState } from "react";
import ToggleButton from "react-bootstrap/ToggleButton";
import ToggleButtonGroup from "react-bootstrap/ToggleButtonGroup";

export function Units() {
  const [unit, setUnit] = useState("kg");

  return (
    <ToggleButtonGroup type="radio" name="unit" value={unit} onChange={setUnit}>
      <ToggleButton id="unit-kg" value="kg" variant="outline-primary">
        kg
      </ToggleButton>
      <ToggleButton id="unit-lb" value="lb" variant="outline-primary">
        lb
      </ToggleButton>
    </ToggleButtonGroup>
  );
}
```

## 47: How do you attach text or buttons to an input with InputGroup?

`InputGroup` puts an `InputGroup.Text` or a `Button` beside a `Form.Control`. It is useful for currency signs, units and search buttons. The group takes a `size` prop that applies to all its parts.

```tsx
import InputGroup from "react-bootstrap/InputGroup";
import Form from "react-bootstrap/Form";
import Button from "react-bootstrap/Button";

<InputGroup>
  <InputGroup.Text>$</InputGroup.Text>
  <Form.Control aria-label="Amount" placeholder="0.00" />
  <Button variant="outline-secondary">Apply</Button>
</InputGroup>;
```

## 48: How do you use a floating label on a form field?

Wrap the field in `FloatingLabel`, set the `label` text and `controlId`, and place the `Form.Control` inside. The label moves above the field when it has focus or a value.

```tsx
import FloatingLabel from "react-bootstrap/FloatingLabel";
import Form from "react-bootstrap/Form";

<FloatingLabel controlId="city" label="City" className="mb-3">
  <Form.Control placeholder="City" />
</FloatingLabel>;
```

## 49: How do you create a select and a range slider in React Bootstrap?

`Form.Select` renders a `<select>` with Bootstrap styling, and you put `<option>` elements inside it. `Form.Range` renders a slider, and its `min`, `max` and `step` props work like the native input. Both accept `onChange` like any form control.

```tsx
import Form from "react-bootstrap/Form";

<>
  <Form.Select aria-label="Country" defaultValue="us">
    <option value="us">United States</option>
    <option value="de">Germany</option>
  </Form.Select>
  <Form.Range min={0} max={10} step={1} defaultValue={5} />
</>;
```

## 50: What does a Figure component look like in use?

`Figure` wraps an image and a caption as a semantic `<figure>`. Use `Figure.Image` for the picture and `Figure.Caption` for the text. Use it for content that benefits from a caption, such as article photos.

```tsx
import Figure from "react-bootstrap/Figure";

<Figure>
  <Figure.Image width={171} height={180} alt="Mountain lake" src="/lake.jpg" />
  <Figure.Caption>Lake Bled at dawn.</Figure.Caption>
</Figure>;
```

# Moderate Questions (51-100)

## 51: How do you use Bootstrap's data-bs-theme color modes with React Bootstrap?

Bootstrap 5.3 switches light and dark styles through a `data-bs-theme` attribute on any element. React Bootstrap components read that attribute from their ancestors, so you can set it on `<html>`, on a `Navbar`, or on a single `Card` to get a different scheme in one region. Modal also handles the attribute, so a dialog inside a dark region matches its surroundings.

```tsx
import Card from "react-bootstrap/Card";

<Card data-bs-theme="dark">
  <Card.Body>Dark card inside a light page.</Card.Body>
</Card>;
```

## 52: How do you set data-bs-theme for the whole app?

Set the attribute on the `<html>` element, usually from a small effect or a script that reads the user's saved choice. Components follow the value without needing props. Keep the attribute change in one place, such as a toggle in your settings component.

```tsx
import { useEffect, useState } from "react";
import Button from "react-bootstrap/Button";

export function ThemeToggle() {
  const [theme, setTheme] = useState<"light" | "dark">("light");

  useEffect(() => {
    document.documentElement.setAttribute("data-bs-theme", theme);
  }, [theme]);

  return (
    <Button
      variant="outline-secondary"
      onClick={() => setTheme(theme === "light" ? "dark" : "light")}
    >
      Switch to {theme === "light" ? "dark" : "light"}
    </Button>
  );
}
```

## 53: What does ThemeProvider do?

`ThemeProvider` passes configuration down to the components. Its `prefixes` prop maps internal names such as `btn` or `modal` to the class prefixes you use, `breakpoints` lists the breakpoint names in order, and `minBreakpoint` sets the smallest one. Wrap the app once near the root if you use a custom setup.

```tsx
import ThemeProvider from "react-bootstrap/ThemeProvider";

<ThemeProvider
  breakpoints={["xxxl", "xxl", "xl", "lg", "md", "sm", "xs"]}
  minBreakpoint="xs"
>
  <App />
</ThemeProvider>;
```

## 54: When would you change the breakpoints in ThemeProvider?

You change them when your Sass build uses different breakpoint names or values than the Bootstrap defaults, such as an extra `xxxl` tier. The `breakpoints` list must match the names your stylesheet generates, or the grid props like `md` on `Col` will not map to any class. Check the grid CSS output before you rely on a custom list.

## 55: How do you rename the class prefix of a component?

Every component accepts `bsPrefix`, which replaces the base class. For example, `bsPrefix="my-btn"` on a `Button` renders `my-btn` where `btn` would go, and the variant classes follow the new base name. Use this when you have a project CSS naming scheme, and then write the matching styles yourself.

```tsx
import Button from "react-bootstrap/Button";

<Button bsPrefix="app-button" variant="primary">
  Save
</Button>;
// renders class "app-button app-button-primary"
```

## 56: How do you add a custom variant to a React Bootstrap component?

Add a Sass color to the theme and build the CSS, then pass its name to `variant`. The `variant` prop only sets a class name, so a new value needs matching CSS such as `.btn-brand` generated by Sass. Add the color to `$theme-colors` after the variables file and before the main Bootstrap import, the same order as question 57. A simpler route for a single component is to pass `bsPrefix` and style the class directly.

```scss
// src/styles/app.scss
@import "bootstrap/scss/functions";
@import "bootstrap/scss/variables";
$brand: #6f42c1;
$theme-colors: map-merge(
  $theme-colors,
  (
    "brand": $brand,
  )
);
@import "bootstrap/scss/bootstrap";
```

```tsx
import Button from "react-bootstrap/Button";

<Button variant="brand">Upgrade</Button>;
```

## 57: How do you customize Bootstrap with Sass for React Bootstrap?

Build your own Bootstrap CSS from the Sass source, override variables before importing it, and then import the result in place of the stock CSS. The component classes stay the same, so the React code does not change. Keep the variable overrides in one file so the theme is easy to find.

```scss
// src/styles/app.scss
@import "bootstrap/scss/functions";
$primary: #0d6efd;
$border-radius: 0.5rem;
$font-family-sans-serif: "Inter", system-ui, sans-serif;
@import "bootstrap/scss/variables";
@import "bootstrap/scss/bootstrap";
```

```tsx
// src/main.tsx
import "./styles/app.scss";
```

## 58: Why should you import the Sass functions and variables before Bootstrap?

Bootstrap reads its variables when the file loads, so a value set after the import has no effect on the output. The order is functions, then your overrides, then variables, then the rest of the framework. Importing the full bootstrap file first and overriding afterward is a common mistake that looks like the theme is ignored.

## 59: How do you use Sass with Next.js and React Bootstrap?

Install `sass`, put your overrides in a global stylesheet, and import it from the root layout in the App Router. Next.js requires global CSS to be imported from a layout or the `_app` file, not from a regular component. The Bootstrap package path works the same way it does in a Vite app.

```tsx
// app/layout.tsx
import "bootstrap/dist/css/bootstrap.min.css";
import "./globals.scss";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

## 60: How do you use React Bootstrap in a Next.js App Router project?

Components that use state, effects or event handlers must run on the client. Add `'use client'` to the top of the file that imports them, or put them in a small client wrapper, and keep data fetching in server components. Importing a component from a server component without that directive causes a build error for hooks.

```tsx
// components/SearchBar.tsx
"use client";

import { useState } from "react";
import Form from "react-bootstrap/Form";
import InputGroup from "react-bootstrap/InputGroup";
import Button from "react-bootstrap/Button";

export function SearchBar() {
  const [q, setQ] = useState("");

  return (
    <InputGroup>
      <Form.Control value={q} onChange={(e) => setQ(e.target.value)} />
      <Button>Search</Button>
    </InputGroup>
  );
}
```

## 61: How do you use the Next.js Link component with React Bootstrap?

Pass the router link as the `as` prop and keep `href` on the component. This gives you client-side navigation and the Bootstrap classes at the same time. It works for `Nav.Link`, `Navbar.Brand`, `Dropdown.Item` and `Button`.

```tsx
"use client";

import Link from "next/link";
import Nav from "react-bootstrap/Nav";

<Nav>
  <Nav.Link as={Link} href="/products">
    Products
  </Nav.Link>
  <Nav.Link as={Link} href="/about">
    About
  </Nav.Link>
</Nav>;
```

## 62: How do you handle the Modal in server-rendered pages?

`Modal` uses a portal to attach to `document.body`, so it renders nothing on the server. Mount it only after the client has loaded, or keep `show` false on the first render, so the server and client output match. Do not read `document` or `window` during render to decide what to show.

```tsx
"use client";

import { useEffect, useState } from "react";
import Modal from "react-bootstrap/Modal";

export function ClientOnlyModal({
  show,
  onHide,
}: {
  show: boolean;
  onHide: () => void;
}) {
  const [mounted, setMounted] = useState(false);
  useEffect(() => setMounted(true), []);

  if (!mounted) return null;
  return (
    <Modal show={show} onHide={onHide}>
      <Modal.Body>Hello</Modal.Body>
    </Modal>
  );
}
```

## 63: What does the Modal size and fullscreen props do?

`size` accepts `sm`, `lg` or `xl` to change the dialog width. `fullscreen` makes the dialog cover the screen, and it accepts `true` for every size or a breakpoint string such as `"md-down"` to go full screen only below that width. Pick one or the other, based on whether the content needs the whole viewport on small screens.

```tsx
<Modal show={show} onHide={onHide} size="lg" fullscreen="md-down" centered>
  <Modal.Body>Wide on desktop, full screen on phones.</Modal.Body>
</Modal>
```

## 64: How do you put a form inside a Modal and submit it?

Wrap the fields in a `Form` and place the submit button in `Modal.Footer`, using `form` to link it when the button is outside the form. Use a single `onSubmit` handler that calls `preventDefault` and then closes the modal after the save finishes. Reset the state when the modal reopens so old values do not linger.

```tsx
import Form from "react-bootstrap/Form";
import Modal from "react-bootstrap/Modal";
import Button from "react-bootstrap/Button";

export function RenameModal({
  show,
  onHide,
  onSave,
}: {
  show: boolean;
  onHide: () => void;
  onSave: (name: string) => void;
}) {
  function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault();
    const name = new FormData(e.currentTarget).get("name") as string;
    onSave(name);
    onHide();
  }

  return (
    <Modal show={show} onHide={onHide}>
      <Form id="rename" onSubmit={handleSubmit}>
        <Modal.Body>
          <Form.Group controlId="name">
            <Form.Label>New name</Form.Label>
            <Form.Control name="name" required />
          </Form.Group>
        </Modal.Body>
      </Form>
      <Modal.Footer>
        <Button variant="secondary" onClick={onHide}>
          Cancel
        </Button>
        <Button type="submit" form="rename">
          Save
        </Button>
      </Modal.Footer>
    </Modal>
  );
}
```

## 65: How do you stop a Modal from closing when the user clicks the backdrop?

Set `backdrop="static"` on the `Modal`. Clicking outside the dialog then does nothing, and the user must use a button or the Escape key. Combine it with `keyboard={false}` to block the Escape key too, for forms that would lose data.

```tsx
<Modal show={show} onHide={onHide} backdrop="static" keyboard={false}>
  <Modal.Body>Finish the form before you leave.</Modal.Body>
</Modal>
```

## 66: How do you build a responsive navigation drawer with Navbar.Offcanvas?

`Navbar.Offcanvas` turns the navbar links into a side panel below a breakpoint. Give the navbar an `expand` breakpoint, then place the `Navbar.Offcanvas` next to the toggle. Pass `placement="end"` to slide it in from the right.

```tsx
import Navbar from "react-bootstrap/Navbar";
import Nav from "react-bootstrap/Nav";
import Container from "react-bootstrap/Container";
import Offcanvas from "react-bootstrap/Offcanvas";

export function ResponsiveNav() {
  return (
    <Navbar expand="lg" bg="light">
      <Container fluid>
        <Navbar.Brand href="/">Shop</Navbar.Brand>
        <Navbar.Toggle aria-controls="offcanvas-nav" />
        <Navbar.Offcanvas id="offcanvas-nav" placement="end">
          <Offcanvas.Header closeButton>
            <Offcanvas.Title>Menu</Offcanvas.Title>
          </Offcanvas.Header>
          <Offcanvas.Body>
            <Nav className="justify-content-end flex-grow-1 pe-3">
              <Nav.Link href="/products">Products</Nav.Link>
            </Nav>
          </Offcanvas.Body>
        </Navbar.Offcanvas>
      </Container>
    </Navbar>
  );
}
```

## 67: How do you use Offcanvas responsively without a navbar?

Set `responsive` on `Offcanvas`. Below that breakpoint the panel behaves like a side drawer, and above it the panel is shown as a normal part of the page. This is useful for a sidebar that becomes a drawer on phones.

```tsx
<Offcanvas show={show} onHide={onHide} responsive="lg" placement="start">
  <Offcanvas.Body>Sidebar links</Offcanvas.Body>
</Offcanvas>
```

## 68: How do you control when a Dropdown closes?

Set `autoClose` on the `Dropdown`. The value `true` closes the menu on any click, `'outside'` closes only when the user clicks elsewhere, and `'inside'` closes only when an item is chosen. Use `'outside'` for a menu that holds form controls the user must keep working with.

```tsx
<Dropdown autoClose="outside">
  <Dropdown.Toggle id="filters">Filters</Dropdown.Toggle>
  <Dropdown.Menu>
    <Form.Check label="In stock" />
    <Form.Check label="On sale" />
  </Dropdown.Menu>
</Dropdown>
```

## 69: How do you control a Dropdown's open state?

Use `show` with `onToggle` on `Dropdown`. The `onToggle` callback receives the next state and a source, so you can keep the menu open or close it from your own logic.

```tsx
import { useState } from "react";
import Dropdown from "react-bootstrap/Dropdown";

export function ControlledMenu() {
  const [open, setOpen] = useState(false);

  return (
    <Dropdown show={open} onToggle={(next) => setOpen(next)}>
      <Dropdown.Toggle id="menu">Menu</Dropdown.Toggle>
      <Dropdown.Menu>
        <Dropdown.Item onClick={() => setOpen(false)}>Done</Dropdown.Item>
      </Dropdown.Menu>
    </Dropdown>
  );
}
```

## 70: How do you change the placement of an Overlay or Tooltip?

Set `placement` on `OverlayTrigger` to one of the values such as `top`, `bottom`, `start` or `end`, optionally with `-start` or `-end` variants. Set `flip` to let the overlay move to the other side when it would leave the viewport. For a fixed position, set `flip={false}`.

```tsx
<OverlayTrigger
  placement="bottom"
  flip
  overlay={<Tooltip id="help">Help text</Tooltip>}
>
  <Button variant="link">Need help?</Button>
</OverlayTrigger>
```

## 71: How do you show a Popover on click instead of hover?

Set `trigger="click"` on `OverlayTrigger`. The default trigger is hover and focus, which suits tooltips, but a popover with a button or form usually needs a click. Pass a `Popover` with a header and body as the `overlay`.

```tsx
import OverlayTrigger from "react-bootstrap/OverlayTrigger";
import Popover from "react-bootstrap/Popover";
import Button from "react-bootstrap/Button";

const info = (
  <Popover id="shipping-info">
    <Popover.Header as="h3">Shipping</Popover.Header>
    <Popover.Body>Free over $50.</Popover.Body>
  </Popover>
);

<OverlayTrigger trigger="click" placement="right" overlay={info}>
  <Button variant="outline-info">Shipping info</Button>
</OverlayTrigger>;
```

## 72: Why does a Tooltip on a disabled button not appear?

Disabled buttons do not fire mouse or focus events, so the trigger never opens the overlay. The usual fix is to wrap the button in a `<span>` and attach the `OverlayTrigger` to the span, which keeps receiving the events. The `span` should be styled as inline so the layout does not change.

```tsx
<OverlayTrigger
  placement="top"
  overlay={<Tooltip id="disabled-tip">Sign in first</Tooltip>}
>
  <span className="d-inline-block">
    <Button disabled style={{ pointerEvents: "none" }}>
      Checkout
    </Button>
  </span>
</OverlayTrigger>
```

## 73: How do you control a Carousel from outside?

Pass `activeIndex` with `onSelect` to make the Carousel controlled. The `onSelect` callback receives the next index, so you can store it in state, sync it with a thumbnail list, or reset it when data changes.

```tsx
import { useState } from "react";
import Carousel from "react-bootstrap/Carousel";

export function Gallery({ images }: { images: string[] }) {
  const [index, setIndex] = useState(0);

  return (
    <Carousel activeIndex={index} onSelect={(i) => setIndex(i)} interval={null}>
      {images.map((src) => (
        <Carousel.Item key={src}>
          <img className="d-block w-100" src={src} alt="" />
        </Carousel.Item>
      ))}
    </Carousel>
  );
}
```

## 74: What does mountOnEnter and unmountOnExit do on Tabs?

Both options control whether tab panels exist in the DOM. `mountOnEnter` delays rendering a panel until the user first opens it, and `unmountOnExit` removes the panel from the DOM when the user leaves it. They help when panels contain expensive widgets or fetch data, at the cost of losing local state when a panel unmounts.

```tsx
<Tabs defaultActiveKey="reports" id="reports" mountOnEnter unmountOnExit>
  <Tab eventKey="reports" title="Reports">
    Heavy chart here
  </Tab>
  <Tab eventKey="logs" title="Logs">
    Log list here
  </Tab>
</Tabs>
```

## 75: How do you pass a custom className and keep the Bootstrap classes?

Pass `className` to any component. React Bootstrap merges it with the classes it generates, so `className="mb-3"` adds to `btn` rather than replacing it. Avoid building the class string by hand, because that loses the classes the component depends on.

```tsx
import Button from "react-bootstrap/Button";

<Button className="w-100 mt-2" variant="success">
  Place order
</Button>;
// the DOM gets the btn and btn-success classes, plus w-100 and mt-2
```

## 76: How do you validate a React Bootstrap form with react-hook-form?

Register the inputs with react-hook-form and bind the Bootstrap validation props to its `formState.errors`. Set `isInvalid` on `Form.Control` from the error, and show the message in `Form.Control.Feedback type="invalid"`. This keeps the Bootstrap styling and lets the library handle the rules.

```tsx
import { useForm } from "react-hook-form";
import Form from "react-bootstrap/Form";
import Button from "react-bootstrap/Button";

type Values = { email: string };

export function SignupForm({ onSubmit }: { onSubmit: (v: Values) => void }) {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<Values>();

  return (
    <Form noValidate onSubmit={handleSubmit(onSubmit)}>
      <Form.Group controlId="email" className="mb-3">
        <Form.Label>Email</Form.Label>
        <Form.Control
          type="email"
          isInvalid={!!errors.email}
          {...register("email", { required: "Email is required" })}
        />
        <Form.Control.Feedback type="invalid">
          {errors.email?.message}
        </Form.Control.Feedback>
      </Form.Group>
      <Button type="submit">Sign up</Button>
    </Form>
  );
}
```

## 77: What does noValidate do on a React Bootstrap Form?

`noValidate` turns off the browser's built-in validation bubbles, so your own feedback is the only message the user sees. Bootstrap styles the fields with the `was-validated` class in the same way, so you can use either approach. Use `noValidate` when you show messages through `Form.Control.Feedback` and `isInvalid`.

## 78: What is the validated prop on Form?

`Form` accepts `validated`, which adds the `was-validated` class and turns on Bootstrap's built-in validation styles for every field inside. It works with native constraints such as `required` and `type="email"`. Use it when you rely on the browser to check the inputs and want Bootstrap's green and red states.

```tsx
import { useState } from "react";
import Form from "react-bootstrap/Form";
import Button from "react-bootstrap/Button";

export function ContactForm() {
  const [validated, setValidated] = useState(false);

  function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
    const form = e.currentTarget;
    e.preventDefault();
    setValidated(true);
    if (form.checkValidity()) {
      // send the data here
    }
  }

  return (
    <Form noValidate validated={validated} onSubmit={handleSubmit}>
      <Form.Group controlId="name">
        <Form.Label>Name</Form.Label>
        <Form.Control required />
        <Form.Control.Feedback type="invalid">
          Name is required.
        </Form.Control.Feedback>
      </Form.Group>
      <Button type="submit">Send</Button>
    </Form>
  );
}
```

## 79: How do you show a feedback message for a checkbox?

`Form.Check` takes `feedback` and `feedbackType` props, so the message appears under the checkbox without a separate `Form.Control.Feedback` element. Set `isInvalid` to switch the checkbox to its invalid state. Pass `feedbackType="valid"` with `isValid` for the matching success message.

```tsx
import Form from "react-bootstrap/Form";

<Form.Check
  id="terms"
  label="I accept the terms"
  isInvalid={!accepted}
  feedback="You must accept the terms."
  feedbackType="invalid"
/>;
```

## 80: How do you build a floating label form with Form.Floating?

`Form.Floating` wraps a field and the `Form.Label` that floats over it. The label goes after the control in the markup, and `htmlFor` ties it to the control's `id`. `FloatingLabel` (question 48) does the same thing with a `label` prop, and it is the simpler choice when you need a single field.

```tsx
import Form from "react-bootstrap/Form";

<Form.Floating className="mb-3">
  <Form.Control id="email" type="email" placeholder="name@example.com" />
  <Form.Label htmlFor="email">Email</Form.Label>
</Form.Floating>;
```

## 81: How do you handle an async submit with a spinner on the Button?

Store a `submitting` flag in state, disable the button while it is true, and show a `Spinner` inside it. Reset the flag in a `finally` block so a failed request does not leave the button stuck. This pattern gives the user feedback and stops double submissions.

```tsx
import { useState } from "react";
import Button from "react-bootstrap/Button";
import Spinner from "react-bootstrap/Spinner";

export function SaveButton({ onSave }: { onSave: () => Promise<void> }) {
  const [busy, setBusy] = useState(false);

  async function handleClick() {
    setBusy(true);
    try {
      await onSave();
    } finally {
      setBusy(false);
    }
  }

  return (
    <Button onClick={handleClick} disabled={busy}>
      {busy && (
        <Spinner
          as="span"
          size="sm"
          animation="border"
          role="status"
          aria-hidden="true"
        />
      )}{" "}
      {busy ? "Saving..." : "Save"}
    </Button>
  );
}
```

## 82: How do you sync Tabs with the URL?

Keep the active tab in the URL, read it on render, and write it back in `onSelect`. This keeps the tabs shareable and makes the back button work. With the Next.js router, call `router.replace` with the new query value.

```tsx
"use client";

import { useRouter, useSearchParams } from "next/navigation";
import Tabs from "react-bootstrap/Tabs";
import Tab from "react-bootstrap/Tab";

export function SettingsTabs() {
  const router = useRouter();
  const params = useSearchParams();
  const active = params.get("tab") ?? "account";

  return (
    <Tabs
      id="settings"
      activeKey={active}
      onSelect={(key) => router.replace(`?tab=${key ?? "account"}`)}
    >
      <Tab eventKey="account" title="Account">
        Account settings
      </Tab>
      <Tab eventKey="security" title="Security">
        Security settings
      </Tab>
    </Tabs>
  );
}
```

## 83: How do you show a list of toasts from application state?

Keep a list of messages in a context or store, render one `Toast` per message inside a single `ToastContainer`, and remove a message in `onClose`. Give each toast a stable key. The container handles the stacking, so each toast only needs its own content.

```tsx
import Toast from "react-bootstrap/Toast";
import ToastContainer from "react-bootstrap/ToastContainer";

type Message = { id: string; text: string };

export function Toasts({
  messages,
  dismiss,
}: {
  messages: Message[];
  dismiss: (id: string) => void;
}) {
  return (
    <ToastContainer position="bottom-end" className="p-3">
      {messages.map((m) => (
        <Toast key={m.id} onClose={() => dismiss(m.id)} delay={4000} autohide>
          <Toast.Body>{m.text}</Toast.Body>
        </Toast>
      ))}
    </ToastContainer>
  );
}
```

## 84: How do you test a Modal with React Testing Library?

Render the component with `show` set to true and query the dialog by role, because `Modal` renders `role="dialog"`. Assert the title and buttons with `getByRole`, and check the close action by clicking the button and asserting the `onHide` mock. Wait for the exit transition with `waitForElementToBeRemoved` when you need to assert it has closed.

```tsx
import { render, screen, fireEvent } from "@testing-library/react";
import { vi } from "vitest";
import Modal from "react-bootstrap/Modal";
import Button from "react-bootstrap/Button";

test("calls onHide when Cancel is clicked", () => {
  const onHide = vi.fn();
  render(
    <Modal show onHide={onHide}>
      <Modal.Body>Are you sure?</Modal.Body>
      <Modal.Footer>
        <Button onClick={onHide}>Cancel</Button>
      </Modal.Footer>
    </Modal>,
  );

  expect(screen.getByRole("dialog")).toBeInTheDocument();
  fireEvent.click(screen.getByRole("button", { name: "Cancel" }));
  expect(onHide).toHaveBeenCalledTimes(1);
});
```

## 85: How do you test that a Toast closes?

Render the `Toast` with `show` and an `onClose` mock, with a `Toast.Header` that has the `closeButton` prop. Click the button found by role and assert that `onClose` ran once. For `autohide`, use fake timers, because the `delay` is a real timer.

## 86: How do you test an OverlayTrigger tooltip?

Hover the trigger in the test and wait for the tooltip text to appear, because the overlay mounts after a short effect. `userEvent.hover` triggers the same events a user would. Test the text rather than the class names so the test survives style changes.

## 87: What is the main bundle-size advice for React Bootstrap?

Import components by their own path, such as `react-bootstrap/Button`, so bundlers can drop the components you do not use. The package declares `sideEffects: false`, so tree-shaking works when you import from the root as well. Import the Bootstrap CSS once, because the CSS file is usually the larger cost.

## 88: How can you reduce the Bootstrap CSS you ship?

Build a custom Bootstrap bundle from Sass and remove the parts you do not use, such as unused components or utilities. Set the `$enable-*` and `$utilities` maps in your variables file to switch off groups. This is a build-time change, and the React code remains the same.

```scss
// src/styles/app.scss
@import "bootstrap/scss/functions";
$enable-shadows: false;
$enable-gradients: false;
@import "bootstrap/scss/variables";
@import "bootstrap/scss/bootstrap";
```

## 89: How do you make the Navbar keep an accessible name for the toggle?

`Navbar.Toggle` renders a button, so it needs an accessible name and a link to the controlled region. Pass `aria-controls` with the `id` of the `Navbar.Collapse`, and add an `aria-label` such as `"Toggle navigation"` when the button has only an icon. The toggle itself announces whether the menu is expanded.

```tsx
<Navbar.Toggle aria-controls="site-nav" aria-label="Toggle navigation" />
<Navbar.Collapse id="site-nav">{/* links */}</Navbar.Collapse>;
```

## 90: How do you label form controls for screen readers?

Use `controlId` on `Form.Group` so that `Form.Label` and `Form.Control` share an `id` and `htmlFor` link. For a field without a visible label, add `aria-label` to the control. Avoid using `placeholder` as the only label, because screen readers and some users lose it when the user types.

```tsx
<Form.Group controlId="search">
  <Form.Label visuallyHidden>Search products</Form.Label>
  <Form.Control type="search" placeholder="Search products" />
</Form.Group>
```

## 91: How do you make a Card into a clickable link?

The safest pattern is to put a `Card.Link` or a router link inside the card, rather than making the whole card a link. `Card` props are typed as plain HTML attributes, so an `href` on the card itself is not part of its public API. Do not nest a button inside an anchor either. Use the stretched-link CSS class `stretched-link` on the card's anchor to make the whole card clickable.

```tsx
import Card from "react-bootstrap/Card";

<Card>
  <Card.Body>
    <Card.Title>Trail runner</Card.Title>
    <Card.Text>Grippy sole, light upper.</Card.Text>
    <Card.Link href="/products/42" className="stretched-link">
      View product
    </Card.Link>
  </Card.Body>
</Card>;
```

## 92: How do you use a Stack in a responsive layout?

`Stack` takes a single direction, so for a layout that changes with the screen you switch between two `Stack` elements with responsive utility classes. Show the vertical one on small screens with `d-md-none`, and the horizontal one above that with `d-none d-md-flex`. This keeps the layout in plain Bootstrap classes that you can reason about.

```tsx
import Stack from "react-bootstrap/Stack";

<>
  <Stack gap={2} className="d-md-none">
    {/* vertical on phones */}
  </Stack>
  <Stack direction="horizontal" gap={3} className="d-none d-md-flex">
    {/* row on desktop */}
  </Stack>
</>;
```

## 93: How do you pick between Row and Stack?

`Row` and `Col` form a 12-column grid with gutters and are the right tool for page structure. `Stack` is a flex container with a gap between children and is better for spacing a set of related items, such as buttons or form actions. Using `Stack` for page columns gives you no column widths, so it cannot replace the grid.

## 94: How do you add a Spinner-based full page loading state?

Render a centered `Spinner` in a container that fills the viewport while the data loads, and replace it with the content when the request finishes. Use `Placeholder` instead when the layout should keep its shape during the load. The spinner keeps role status so screen readers announce the state.

```tsx
import Spinner from "react-bootstrap/Spinner";
import Container from "react-bootstrap/Container";

export function PageLoader() {
  return (
    <Container className="d-flex justify-content-center py-5">
      <Spinner animation="border" role="status">
        <span className="visually-hidden">Loading...</span>
      </Spinner>
    </Container>
  );
}
```

## 95: How do you build a search results pagination that reads from state?

Keep the current page in state, compute the list of page items from the total count, and call `setPage` from each `Pagination.Item`. Use `Pagination.Prev` and `Pagination.Next` with disabled checks on the first and last page. Keeping the rendering as a simple loop avoids duplicated logic.

```tsx
import { useState } from "react";
import Pagination from "react-bootstrap/Pagination";

export function Pager({ pages }: { pages: number }) {
  const [page, setPage] = useState(1);

  return (
    <Pagination>
      <Pagination.Prev
        disabled={page === 1}
        onClick={() => setPage(page - 1)}
      />
      {Array.from({ length: pages }, (_, i) => i + 1).map((n) => (
        <Pagination.Item key={n} active={n === page} onClick={() => setPage(n)}>
          {n}
        </Pagination.Item>
      ))}
      <Pagination.Next
        disabled={page === pages}
        onClick={() => setPage(page + 1)}
      />
    </Pagination>
  );
}
```

## 96: How do you change the Button's rendered element?

Use the `as` prop to render a different element while keeping the button classes, such as a router link. Passing `href` to `Button` also renders an anchor. Avoid nesting a `button` inside a link, because it is invalid HTML and confuses assistive technology.

```tsx
import Button from "react-bootstrap/Button";

<Button as="a" href="/checkout" variant="primary">
  Checkout
</Button>;
```

## 97: What is the best way to show a list of items with ListGroup actions?

Use `ListGroup` with `ListGroup.Item` and set `action` on items that respond to clicks. Use `as="button"` on each item when you need keyboard and button semantics, and set `active` for the selected row. This gives a consistent selected state without custom styling.

```tsx
import { useState } from "react";
import ListGroup from "react-bootstrap/ListGroup";

export function FolderList({ folders }: { folders: string[] }) {
  const [selected, setSelected] = useState(folders[0]);

  return (
    <ListGroup>
      {folders.map((f) => (
        <ListGroup.Item
          key={f}
          action
          active={f === selected}
          onClick={() => setSelected(f)}
        >
          {f}
        </ListGroup.Item>
      ))}
    </ListGroup>
  );
}
```

## 98: How do you add a Badge with a count to a Nav.Link?

Place a `Badge` inside the link text, and set `bg` and `pill` to match the design. The badge is inline, so it sits next to the label without extra layout. Keep the count in state or from your data layer, and hide the badge when the count is zero.

```tsx
import Nav from "react-bootstrap/Nav";
import Badge from "react-bootstrap/Badge";

<Nav.Link href="/inbox">
  Inbox{" "}
  <Badge bg="danger" pill>
    {unread}
  </Badge>
</Nav.Link>;
```

## 99: How do you lay out a Breadcrumb in a Next.js app?

Build the items from the route, and render links with `as={Link}` so that moves stay client side. Mark the last item `active` and omit its `href`, because it is the current page. Keeping the trail in one component avoids repeating the same markup on each page.

```tsx
"use client";

import Link from "next/link";
import Breadcrumb from "react-bootstrap/Breadcrumb";

export function Trail({ items }: { items: { label: string; href: string }[] }) {
  return (
    <Breadcrumb>
      {items.map((item, i) =>
        i === items.length - 1 ? (
          <Breadcrumb.Item key={item.href} active>
            {item.label}
          </Breadcrumb.Item>
        ) : (
          <Breadcrumb.Item key={item.href} linkAs={Link} href={item.href}>
            {item.label}
          </Breadcrumb.Item>
        ),
      )}
    </Breadcrumb>
  );
}
```

## 100: Why should you prefer the Container and grid over fixed pixel widths?

`Container` and the breakpoint props on `Col` adapt the layout to the viewport, and that matches how Bootstrap is designed to work. Fixed widths break on small phones and wide monitors alike, and they also fight the breakpoint classes. Use the `xs`, `md` and `lg` props first, and add a custom `style` only for values the grid cannot express.

# Advanced Questions (101-150)

## 101: What does React Bootstrap build on under the hood?

Many React Bootstrap components are a styling layer over `@restart/ui`, a package of unstyled behavior components, and the package lists it as a runtime dependency. Behavior such as open and close state, keyboard handling and portals comes from `@restart/ui`, while react-bootstrap adds the Bootstrap class names and prop names. This split is why a component like `Modal` or `Tabs` behaves the same way across versions while its look follows Bootstrap.

## 102: Why does react-bootstrap depend on @restart/ui?

Sharing behavior with `@restart/ui` lets the same logic back several styled libraries, so bug fixes for focus or dismissal reach every consumer. The dependency also means the base behavior of a component is defined outside the Bootstrap layer. When you debug a surprising interaction, check whether the cause sits in the Bootstrap markup or in the behavior layer.

## 103: What did the migration to @restart/ui change for Modal and Tabs?

Modal and Tabs were moved onto `@restart/ui` in the 2.0 beta series. The changelog does not mark the move as a breaking change, but it is a good reason to re-run your tests after an upgrade from an early 2.0 prerelease.

## 104: What is SSRProvider and when do you need it?

`SSRProvider` is a provider that gives components stable generated ids during server rendering. Without it, ids such as the ones used by `Accordion` or `Tabs` can differ between the server and the client, which causes hydration warnings. Wrap the app at the root when you render on the server and see mismatch warnings.

```tsx
// pages/_app.tsx (Pages Router)
import type { AppProps } from "next/app";
import { SSRProvider } from "react-bootstrap";

export default function App({ Component, pageProps }: AppProps) {
  return (
    <SSRProvider>
      <Component {...pageProps} />
    </SSRProvider>
  );
}
```

## 105: Do you still need SSRProvider in React 18 and later?

The provider is still exported from the package, so it is available when you need it. Add it when you see hydration warnings about component ids, and remove it only after a test run shows that no warnings remain. Check the current docs for your React version before you decide, because id handling depends on the React release you use.

## 106: How does the Modal manage body scroll and stacked dialogs?

The Modal uses a `BootstrapModalManager` to track the open dialogs and the backdrop. It adds the `modal-open` class to the body, sets the padding that offsets the scrollbar, and removes both when the last dialog closes. Stacked modals share this manager, so the body stays locked until every dialog has closed.

## 107: Why can two Modals fight over scroll and focus?

Two independently managed dialogs can each try to restore focus or unlock the body when they close, which leaves the page in the wrong state. Keep one modal open at a time when you can. If you must stack them, render the second one only after the first has closed, or use a single modal with changing content.

## 108: How do you test React Bootstrap components without waiting for transitions?

Set `animation={false}` on `Modal` or `Toast`, and `transition={false}` on `Alert` or `Tabs`, so that the component renders its final state at once. Without this, tests wait for CSS transition events that jsdom never fires. Use these props in tests only, or add a test wrapper that sets them.

```tsx
import Modal from "react-bootstrap/Modal";

// In a test file: no fade animation, so the dialog is in the DOM at once
render(
  <Modal show animation={false} onHide={() => {}}>
    <Modal.Body>Ready</Modal.Body>
  </Modal>,
);
```

## 109: What is the cost of rendering many Dropdowns on one page?

A `Dropdown` menu is not always created on page load. The `renderMenuOnMount` prop controls whether the menu exists before the first open, so set it only for menus that must be in the DOM early, and leave it off for the rest. For a long table with a dropdown in every row, render a shared menu and track the row in state.

## 110: How do Tabs and Accordion affect rendering cost?

`Tabs` can render panels that are not visible, which costs memory and time when panels hold charts or large lists. The `mountOnEnter` and `unmountOnExit` props on `Tabs` control when each panel is created and removed, so the heavy panels only run while they are open.

## 111: How do you reduce the JavaScript that React Bootstrap adds to a page?

Import components from their own paths so unused ones drop out, and avoid importing the whole package in shared layouts. Keep modals, offcanvas and popovers in code-split chunks with `React.lazy` when they are not on the first screen. Measure the result with your bundler's analyzer, because the biggest saving is usually from not loading an unused overlay.

```tsx
import { lazy, Suspense, useState } from "react";
import Button from "react-bootstrap/Button";

const SettingsModal = lazy(() => import("./SettingsModal"));

export function Page() {
  const [open, setOpen] = useState(false);
  return (
    <>
      <Button onClick={() => setOpen(true)}>Settings</Button>
      {open && (
        <Suspense fallback={null}>
          <SettingsModal show onHide={() => setOpen(false)} />
        </Suspense>
      )}
    </>
  );
}
```

## 112: What is the difference between the Bootstrap CSS and the React Bootstrap JavaScript?

Bootstrap CSS provides the classes and the visual design, and React Bootstrap provides the components that apply those classes and handle behavior. You can use the CSS on its own, with the `btn` and `modal` classes, and skip react-bootstrap entirely. React Bootstrap does not require the Bootstrap JavaScript bundle, because the behavior is in React.

## 113: Why should you not load the Bootstrap JavaScript bundle alongside React Bootstrap?

The Bootstrap JavaScript bundle attaches its own listeners to `data-bs-*` attributes and manipulates the DOM directly. Two systems controlling the same modal or dropdown can open and close it at the wrong time. Import only the CSS for React Bootstrap, and let React own the state.

## 114: How do you avoid class name collisions with Tailwind or another CSS framework?

Bootstrap and Tailwind both reset base styles, and some class names such as `container` appear in both. Pick one framework for the layout, scope the other with a prefix such as Tailwind's `prefix` option, or use `bsPrefix` on the components that need unique classes. Test in the browser, because the order of the two stylesheets decides which rule wins.

## 115: How do you lint for a missing Bootstrap stylesheet in a large app?

Add a check in a test or a build script that fails if the root layout does not import the Bootstrap CSS. Visual regressions from a missing stylesheet are hard to spot in code review, but a single test that renders a `Button` and checks for the `btn` class catches them early. Keep the check close to the entry file so it is easy to update.

```tsx
import { render } from "@testing-library/react";
import Button from "react-bootstrap/Button";

test("Button renders the btn class", () => {
  const { container } = render(<Button>Go</Button>);
  expect(container.firstChild).toHaveClass("btn");
});
```

## 116: How do you make a custom component that uses the same bsPrefix convention?

Use `createWithBsPrefix` from the package, which builds a component that accepts `bsPrefix` and a `className`. This is how the library creates its own components, so your component behaves like the built-in ones. Use it for wrappers around Bootstrap pieces, such as a branded card, so the prefix stays consistent.

```tsx
import createWithBsPrefix from "react-bootstrap/createWithBsPrefix";

export const Panel = createWithBsPrefix("panel", { displayName: "Panel" });
```

## 117: How do you move a Bootstrap-classed component from a bsPrefix to a design system?

Start with `bsPrefix` on each component, so its class names change without changing the props. Then move the styling into a shared stylesheet for those names, and remove the Bootstrap classes one component at a time. This keeps the React tree stable during the change, which makes review easier.

## 118: What changed for CardColumns in v2?

`CardColumns` was removed in the 2.0 release candidates. Its layout came from a Bootstrap 4 class that Bootstrap 5 does not provide. Replace it with a `CardGroup`, or with a `Row` and `Col` grid that places each card in a column.

```tsx
import Row from "react-bootstrap/Row";
import Col from "react-bootstrap/Col";
import Card from "react-bootstrap/Card";

<Row xs={1} md={3} className="g-4">
  <Col>
    <Card>
      <Card.Body>Item one</Card.Body>
    </Card>
  </Col>
  <Col>
    <Card>
      <Card.Body>Item two</Card.Body>
    </Card>
  </Col>
</Row>;
```

## 119: What changed for the Col span default in v2?

In the 2.0 release candidates, `span` stopped defaulting to `true` in breakpoint objects. A breakpoint given as an object now needs a `span` value to set the width. Check your breakpoint objects in the migration, because a value without `span` no longer produces the width you expect.

```tsx
// v1 style, relied on the implicit span
// <Col md={{ offset: 2 }}>...</Col>

// v2: give the span explicitly
<Col md={{ span: 8, offset: 2 }}>Content</Col>
```

## 120: How do you migrate Dropdown alignment from v1 to v2?

The `alignRight` and `menuAlign` props were removed in favor of `align`. Replace `alignRight` with `align="end"`, and set `align` to a breakpoint object when the menu should change side at a given width. Search the codebase for both names, because they are easy to miss in older menus.

```tsx
// v1
<Dropdown.Menu alignRight>...</Dropdown.Menu>

// v2
<Dropdown align="end">
  <Dropdown.Toggle id="menu">Menu</Dropdown.Toggle>
  <Dropdown.Menu>...</Dropdown.Menu>
</Dropdown>;
```

## 121: What changed for SafeAnchor in v2?

`SafeAnchor` was renamed to `Anchor` in the 2.0 beta series. Update the import path and the component name in code that uses it directly. The new name keeps the same purpose: an anchor that acts as a button when it has no real href.

```tsx
// v1
import { SafeAnchor } from "react-bootstrap";

// v2
import Anchor from "react-bootstrap/Anchor";
```

## 122: What changed for onSelect on NavItem and DropdownItem?

The `onSelect` prop was removed from `NavItem` and `DropdownItem` in a 2.0 beta. Put the handler on the parent instead, such as `Nav` or `Dropdown`, which receives the selected key. Read the key in one place rather than in each item.

```tsx
<Nav onSelect={(key) => setTab(key ?? "home")}>
  <Nav.Link eventKey="home">Home</Nav.Link>
  <Nav.Link eventKey="about">About</Nav.Link>
</Nav>
```

## 123: What changed for keyboard navigation in Nav in v2?

Keyboard navigation inside `Nav` was removed in the 2.0 beta series. If your app relied on arrow keys to move between links in a `Nav`, add that behavior yourself. Test the tab order with the keyboard after you upgrade.

## 124: What changed for FormCheck validation props in v2?

`FormCheck` now uses a `feedbackType` prop to decide whether feedback is for a valid or invalid state. Keep `isValid` and `isInvalid` for the styling, and add `feedbackType` next to the `feedback` text. Update checkbox code that used the old pattern so that the message shows in the right state.

```tsx
<Form.Check
  label="I agree"
  isInvalid={!agreed}
  feedback="Required"
  feedbackType="invalid"
/>
```

## 125: What is the difference between React Bootstrap v1 and v2 for Bootstrap versions?

Version 1 was built for Bootstrap 4 and its class names, while version 2 targets Bootstrap 5 and its classes such as `ms-*` and `me-*` in place of `ml-*` and `mr-*`. A v2 app needs the Bootstrap 5 stylesheet, so upgrading the package without changing the CSS produces broken layouts. Upgrade the two together, and check the class names in your own markup as well as in the components.

## 126: How do you support right-to-left layouts with React Bootstrap?

Set `dir="rtl"` on `ThemeProvider` and load the RTL build of the Bootstrap CSS, which flips the spacing and float classes. The `dir` prop tells react-bootstrap components which direction to use for their own positioning, such as the placement of a dropdown menu. Set the `dir` attribute on `<html>` as well, so the text direction and the CSS agree.

```tsx
import ThemeProvider from "react-bootstrap/ThemeProvider";

<ThemeProvider dir="rtl">
  <App />
</ThemeProvider>;
```

## 127: How does the Bootstrap RTL stylesheet differ from the LTR one?

The RTL build swaps the left and right values in spacing, float and text alignment classes, such as `ms-*` and `me-*`, so the same class names work for both directions. You load a separate file, such as `bootstrap.rtl.min.css`, instead of the standard one. Mixing the two files produces double flipping, so load only one.

## 128: How do you set up the Carousel for accessibility?

Give each slide an `alt` on its image and set `indicatorLabels` to describe each indicator button. Use `prevLabel` and `nextLabel` for the text of the controls, and keep `keyboard` on so that arrow keys work. Pause the automatic advance on hover, and stop it entirely for users who prefer reduced motion, which you can read from a `prefers-reduced-motion` media query in your own code.

```tsx
import Carousel from "react-bootstrap/Carousel";

// reduceMotion: a boolean from your own matchMedia('(prefers-reduced-motion: reduce)') check
<Carousel
  interval={reduceMotion ? null : 6000}
  indicatorLabels={["Summer collection", "Winter collection"]}
  pause="hover"
  keyboard
>
  <Carousel.Item>
    <img
      className="d-block w-100"
      src="/summer.jpg"
      alt="Models in summer clothes"
    />
  </Carousel.Item>
  <Carousel.Item>
    <img
      className="d-block w-100"
      src="/winter.jpg"
      alt="Models in winter coats"
    />
  </Carousel.Item>
</Carousel>;
```

## 129: When should you pick Modal over Offcanvas?

Pick `Modal` when the user must finish or cancel a task before continuing, such as a confirmation or a short form. Pick `Offcanvas` for secondary content the user can keep in view, such as filters or a navigation menu on a phone. Both trap focus, so the choice is about how blocking the interaction should be.

## 130: When is a Popover a better choice than a Modal?

A `Popover` attaches to a trigger and stays small, so it suits contextual help, a short set of options, or a preview. A `Modal` takes over the page, which is too heavy for a single hint. Use the popover for information about one element, and the modal for a decision that spans the page.

## 131: How do you avoid z-index conflicts between a fixed Navbar and overlays?

Set `fixed="top"` on the `Navbar` and rely on the Bootstrap z-index scale for overlays. The modal and offcanvas layers sit above fixed bars by default, but custom elements with their own `z-index` can cover them. Set the `z-index` of your own layers from the Bootstrap scale rather than an arbitrary number, and test with a dialog open on a long page.

```tsx
import Navbar from "react-bootstrap/Navbar";

<Navbar fixed="top" bg="dark" data-bs-theme="dark">
  {/* brand and links */}
</Navbar>;
```

## 132: Why might a Tooltip be clipped inside a scrolling container?

The overlay is positioned relative to its trigger, so a container with `overflow: hidden` can cut it off. Popper's flip and boundary logic helps, but the cleanest fix is to render the overlay into a container outside the scrolling area, or use a Modal for longer content. Test the tooltip near the container edge, not only in the middle of the page.

## 133: How do you set focus when a Modal opens?

`Modal` moves focus into the dialog on open and returns it to the trigger on close, which covers the common case. Use `autoFocus` on the first field inside the body when the form is the first thing the user should edit. Avoid calling `focus()` yourself in an effect, because it can race with the modal's own focus handling.

```tsx
<Modal show={show} onHide={onHide}>
  <Modal.Body>
    <Form.Control autoFocus placeholder="Project name" />
  </Modal.Body>
</Modal>
```

## 134: How do you keep an Alert accessible when it appears dynamically?

Render the `Alert` inside a container with `role="alert"` or `aria-live` so that screen readers announce the change. For a message that appears after an action, the `role="alert"` on the alert itself is the simplest choice. Use `role="status"` for less urgent messages, such as a saved state.

```tsx
<div role="status" aria-live="polite">
  {saved && <Alert variant="success">Changes saved.</Alert>}
</div>
```

## 135: What are the security risks with the href prop on Button, Nav.Link and Dropdown.Item?

When `href` comes from user data, an attacker can supply a `javascript:` URL, which runs script when the user clicks it. React warns about some of these cases, but you should validate the scheme yourself. Allow only relative paths or `https:` URLs, and reject anything else before you pass it to `href`.

```tsx
function safeHref(input: string): string {
  try {
    const url = new URL(input, "https://example.com");
    return url.protocol === "https:" || url.protocol === "http:" ? input : "#";
  } catch {
    return "#";
  }
}

<Nav.Link href={safeHref(userLink)}>Website</Nav.Link>;
```

## 136: How do you handle Form submissions securely with React Bootstrap?

React Bootstrap does not validate input or protect against forgery, so the server must validate every field and check the session. Use `noValidate` with your own validation for consistent messages, and keep secrets out of the rendered markup. Send requests over HTTPS and treat client-side `required` or `type="email"` checks as usability features, not security controls.

## 137: How do you test that a form error message is shown?

Submit the form with invalid data in the test, then assert that the feedback text is in the document. The feedback text is in the DOM once validation runs. Bootstrap decides whether to show it with CSS, and jsdom does not apply that CSS, so assert the text and the invalid state rather than the visibility. Use `getByLabelText` to find the input through its `controlId` label.

```tsx
import { render, screen, fireEvent } from "@testing-library/react";
import { SignupForm } from "./SignupForm";

test("shows the required message", async () => {
  render(<SignupForm onSubmit={() => {}} />);
  fireEvent.click(screen.getByRole("button", { name: "Sign up" }));
  expect(await screen.findByText("Email is required")).toBeInTheDocument();
});
```

## 138: What are the performance risks of rendering many Form.Control elements?

Each controlled input re-renders on every keystroke, so a form with dozens of fields can lag if the parent holds all the values in one state object. Split large forms into sections with their own state, or use a library such as react-hook-form that keeps uncontrolled inputs. Measure with the React Profiler before you change the structure.

## 139: Why can a large Table with many Dropdowns be slow?

Each `Dropdown` brings its own state and popper logic, so hundreds of them in rows re-render together when the parent changes. Move the menu out of each row and share one menu that knows which row is active. Use `React.memo` on the row component so that unrelated updates do not reach every dropdown.

## 140: How do you use React.memo with React Bootstrap components?

Wrap a row or card component that receives stable props in `React.memo` to skip re-renders when the parent updates for other reasons. The Bootstrap components themselves do not memoize their children, so a memoized wrapper around them is where the saving comes from. Pass stable callbacks with `useCallback`, or the memo is wasted.

```tsx
import { memo } from "react";
import Card from "react-bootstrap/Card";

export const ProductCard = memo(function ProductCard({
  name,
  price,
}: {
  name: string;
  price: number;
}) {
  return (
    <Card>
      <Card.Body>
        <Card.Title>{name}</Card.Title>
        <Card.Text>${price}</Card.Text>
      </Card.Body>
    </Card>
  );
});
```

## 141: How do you migrate a Bootstrap 4 project's class names to Bootstrap 5?

Several classes changed: `ml-*` and `mr-*` became `ms-*` and `me-*`, `custom-select` became `form-select`, `custom-control` became the `form-check` family, and `badge-*` color classes became the `bg` pattern. Search the codebase for these names, and update the React Bootstrap props, such as `Badge bg`, at the same time. Test each page, because a missed class usually fails silently.

## 142: What changed for the Badge color API between Bootstrap 4 and 5?

In Bootstrap 4 a badge color came from a class such as `badge-success`. In React Bootstrap the color is set with the `bg` prop, which adds the matching Bootstrap 5 background class, and `text` sets the text color. Replace `variant` on `Badge` with `bg` in code that came from an older guide.

```tsx
// Bootstrap 4 style
// <span className="badge badge-success">New</span>

// React Bootstrap with Bootstrap 5
<Badge bg="success">New</Badge>
```

## 143: How do you decide between a Dropdown and a Nav with tabs?

Use a `Dropdown` when the user picks one action or one value from a short list, such as a sort order or an account menu. Use `Nav` with tabs or `Tabs` when the choices switch visible content, because the user expects the content to change in place. Choosing the wrong one confuses users, even when both work technically.

## 144: When should you not use React Bootstrap?

Skip it when the app needs a custom design system with its own tokens and components, because you would then fight the Bootstrap classes everywhere. It also makes sense to avoid it for a small widget that only needs a few styles, where the CSS and component set add weight. Use `@restart/ui` directly or a headless library in those cases, and keep Bootstrap for the pages that already use it.

## 145: What trade-offs come with using a styled library instead of headless components?

Styled components such as React Bootstrap give a consistent look fast, with accessible patterns already in place. In exchange, you accept the Bootstrap design, its class names and its CSS size, and changing the look means overriding Sass or classes. Headless components give full control of markup and style, but you build the styling yourself.

## 146: How do you handle a Modal that must open from a route change?

Derive `show` from the URL, such as a query parameter, so the modal opens on a direct visit and closes when the user navigates back. Update the URL in `onHide` with the router, not local state, so that the browser back button also closes the dialog. This keeps the dialog shareable and avoids a stale open state after a refresh.

```tsx
"use client";

import { useRouter, useSearchParams } from "next/navigation";
import Modal from "react-bootstrap/Modal";

export function EditModal() {
  const router = useRouter();
  const params = useSearchParams();
  const show = params.get("edit") === "1";

  return (
    <Modal show={show} onHide={() => router.back()}>
      <Modal.Body>Edit form</Modal.Body>
    </Modal>
  );
}
```

## 147: What is the risk of putting a Navbar with Offcanvas inside a conditional render?

If the Navbar unmounts and remounts on each route change, its open state and the Offcanvas transition reset, which looks like a flicker. Keep the navigation in a layout component that stays mounted across pages. Also check that the toggle and the collapse share the same `id`, because a mismatch breaks the `aria-controls` link.

## 148: How do you handle a multi-step form using Tabs or Carousel?

Store the current step in state and render only that step's content, instead of using a visible tab bar that users can jump around. Use `Tabs` with `activeKey` when the steps must stay visible, and `Carousel` only for visual slides, not for forms. Validate each step before you move on, and keep the data from earlier steps in one place.

## 149: How do you debug a styling difference between a dev build and a production build?

Check that the Bootstrap stylesheet loads in both, and that the import order with your own CSS is the same, because CSS order decides which rule wins. Compare the computed styles in the browser devtools for one element on both builds. A missing `bootstrap.min.css` in production is a common cause, so confirm the link tag exists in the production HTML.

## 150: What is the best way to upgrade react-bootstrap safely in a large app?

Upgrade the package and the Bootstrap CSS in the same change, read the migration notes for every major version you skip, and run the test suite. Search the codebase for the removed props and components listed in the changelog, such as `alignRight`, `SafeAnchor`, `CardColumns` and `onSelect` on `NavItem`. Then check the main pages in a browser, because visual changes are often missed by tests.
