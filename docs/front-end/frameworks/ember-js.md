# Ember.js Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about Ember.js: 50 easy, 50 moderate and 50 advanced. The answers target Ember 6.x and 7.x (7.3 was the newest release I could confirm), using the Octane programming model: Glimmer components, tracked properties, template-tag components (`.gjs` and `.gts`), and Vite with Embroider for builds. Legacy patterns such as classic components, computed properties and Ember CLI with Broccoli are marked as legacy where they still appear in real projects.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Ember.js?](#1-what-is-emberjs)
- [2: Who maintains Ember.js?](#2-who-maintains-emberjs)
- [3: What does the Octane edition mean?](#3-what-does-the-octane-edition-mean)
- [4: What is the Polaris edition?](#4-what-is-the-polaris-edition)
- [5: What is the difference between an Ember app and an Ember addon?](#5-what-is-the-difference-between-an-ember-app-and-an-ember-addon)
- [6: How do you create a new Ember app?](#6-how-do-you-create-a-new-ember-app)
- [7: What is Ember CLI?](#7-what-is-ember-cli)
- [8: What is the folder structure of an Ember app?](#8-what-is-the-folder-structure-of-an-ember-app)
- [9: What is a route in Ember?](#9-what-is-a-route-in-ember)
- [10: How do you define routes?](#10-how-do-you-define-routes)
- [11: What is a template in Ember?](#11-what-is-a-template-in-ember)
- [12: What is Handlebars?](#12-what-is-handlebars)
- [13: What is a component in Ember?](#13-what-is-a-component-in-ember)
- [14: How do you write a simple Glimmer component?](#14-how-do-you-write-a-simple-glimmer-component)
- [15: What is the args object in a Glimmer component?](#15-what-is-the-args-object-in-a-glimmer-component)
- [16: What is the difference between @ and plain attributes in component invocation?](#16-what-is-the-difference-between--and-plain-attributes-in-component-invocation)
- [17: What is the this keyword in an Ember template?](#17-what-is-the-this-keyword-in-an-ember-template)
- [18: What is tracked state in Ember?](#18-what-is-tracked-state-in-ember)
- [19: What is autotracking?](#19-what-is-autotracking)
- [20: What is the @action decorator?](#20-what-is-the-action-decorator)
- [21: How do you handle a click event in a template?](#21-how-do-you-handle-a-click-event-in-a-template)
- [22: What is the fn helper?](#22-what-is-the-fn-helper)
- [23: What is the each helper and how do you use it?](#23-what-is-the-each-helper-and-how-do-you-use-it)
- [24: What is the if block?](#24-what-is-the-if-block)
- [25: What is the LinkTo component?](#25-what-is-the-linkto-component)
- [26: What is a service in Ember?](#26-what-is-a-service-in-ember)
- [27: How do you inject a service into a route or component?](#27-how-do-you-inject-a-service-into-a-route-or-component)
- [28: What is a controller in Ember?](#28-what-is-a-controller-in-ember)
- [29: What is the difference between a route and a controller?](#29-what-is-the-difference-between-a-route-and-a-controller)
- [30: What is the model hook?](#30-what-is-the-model-hook)
- [31: What is a dynamic segment?](#31-what-is-a-dynamic-segment)
- [32: What are query params?](#32-what-are-query-params)
- [33: What is the loading substate?](#33-what-is-the-loading-substate)
- [34: How do you navigate to another route in code?](#34-how-do-you-navigate-to-another-route-in-code)
- [35: What is the Ember Inspector?](#35-what-is-the-ember-inspector)
- [36: What is an Ember helper?](#36-what-is-an-ember-helper)
- [37: What is a modifier?](#37-what-is-a-modifier)
- [38: What is the did-insert modifier?](#38-what-is-the-did-insert-modifier)
- [39: How do you show a list of data from an API in Ember?](#39-how-do-you-show-a-list-of-data-from-an-api-in-ember)
- [40: What is WarpDrive?](#40-what-is-warpdrive)
- [41: How do you define a model in Ember Data or WarpDrive?](#41-how-do-you-define-a-model-in-ember-data-or-warpdrive)
- [42: How do you save a record with the store?](#42-how-do-you-save-a-record-with-the-store)
- [43: What is an adapter?](#43-what-is-an-adapter)
- [44: What is a serializer?](#44-what-is-a-serializer)
- [45: How do you run tests in an Ember project?](#45-how-do-you-run-tests-in-an-ember-project)
- [46: What is the render helper in tests?](#46-what-is-the-render-helper-in-tests)
- [47: What is the difference between a unit test and an integration test in Ember?](#47-what-is-the-difference-between-a-unit-test-and-an-integration-test-in-ember)
- [48: What is the settled helper?](#48-what-is-the-settled-helper)
- [49: What is the Ember version policy?](#49-what-is-the-ember-version-policy)
- [50: What does the ember-source package do?](#50-what-does-the-ember-source-package-do)

### Moderate Questions (51-100)

- [51: How do you pass data from a parent to a child component?](#51-how-do-you-pass-data-from-a-parent-to-a-child-component)
- [52: How do you send an event from a child component to its parent?](#52-how-do-you-send-an-event-from-a-child-component-to-its-parent)
- [53: What is named block yielding?](#53-what-is-named-block-yielding)
- [54: What is the difference between a getter and a method in a Glimmer component?](#54-what-is-the-difference-between-a-getter-and-a-method-in-a-glimmer-component)
- [55: What is the @cached decorator?](#55-what-is-the-cached-decorator)
- [56: What is the difference between tracked and cached?](#56-what-is-the-difference-between-tracked-and-cached)
- [57: How do you use a constructor in a Glimmer component?](#57-how-do-you-use-a-constructor-in-a-glimmer-component)
- [58: What is the difference between a Glimmer component and a classic component?](#58-what-is-the-difference-between-a-glimmer-component-and-a-classic-component)
- [59: How do you handle form input in Octane?](#59-how-do-you-handle-form-input-in-octane)
- [60: How do you handle keyboard events in Ember?](#60-how-do-you-handle-keyboard-events-in-ember)
- [61: How do you use async data in a component?](#61-how-do-you-use-async-data-in-a-component)
- [62: What are ember-concurrency tasks?](#62-what-are-ember-concurrency-tasks)
- [63: What is the difference between the run loop and async/await?](#63-what-is-the-difference-between-the-run-loop-and-asyncawait)
- [64: How do you schedule work with the run loop?](#64-how-do-you-schedule-work-with-the-run-loop)
- [65: What is the ember-data findRecord method?](#65-what-is-the-ember-data-findrecord-method)
- [66: How do you filter or sort lists in Ember?](#66-how-do-you-filter-or-sort-lists-in-ember)
- [67: What are relationships in Ember Data?](#67-what-are-relationships-in-ember-data)
- [68: What does the async true option do on a relationship?](#68-what-does-the-async-true-option-do-on-a-relationship)
- [69: How do you update a record and handle errors?](#69-how-do-you-update-a-record-and-handle-errors)
- [70: What is the difference between the application adapter and a model adapter?](#70-what-is-the-difference-between-the-application-adapter-and-a-model-adapter)
- [71: How do you handle authentication headers for API calls?](#71-how-do-you-handle-authentication-headers-for-api-calls)
- [72: What is the difference between the router service and the router object?](#72-what-is-the-difference-between-the-router-service-and-the-router-object)
- [73: How do you guard a route so a user must log in?](#73-how-do-you-guard-a-route-so-a-user-must-log-in)
- [74: What is the setupController hook?](#74-what-is-the-setupcontroller-hook)
- [75: How do you add a CSS file to an Ember app?](#75-how-do-you-add-a-css-file-to-an-ember-app)
- [76: What is the difference between Ember and React?](#76-what-is-the-difference-between-ember-and-react)
- [77: How do you write a component that uses a modifier from an addon?](#77-how-do-you-write-a-component-that-uses-a-modifier-from-an-addon)
- [78: What is a function-based helper?](#78-what-is-a-function-based-helper)
- [79: How do you format dates in templates?](#79-how-do-you-format-dates-in-templates)
- [80: How do you use the ember-data store in a component instead of a route?](#80-how-do-you-use-the-ember-data-store-in-a-component-instead-of-a-route)
- [81: What is the difference between the transitionTo and replaceWith methods?](#81-what-is-the-difference-between-the-transitionto-and-replacewith-methods)
- [82: How do you pass a model to a route without loading it again?](#82-how-do-you-pass-a-model-to-a-route-without-loading-it-again)
- [83: What is the difference between refreshModel and reload?](#83-what-is-the-difference-between-refreshmodel-and-reload)
- [84: How do you handle an error when loading a route?](#84-how-do-you-handle-an-error-when-loading-a-route)
- [85: What is the difference between the application template and a route template?](#85-what-is-the-difference-between-the-application-template-and-a-route-template)
- [86: What is an outlet?](#86-what-is-an-outlet)
- [87: How do you add a dependency on an external library in Ember?](#87-how-do-you-add-a-dependency-on-an-external-library-in-ember)
- [88: What is an Ember addon's index file?](#88-what-is-an-ember-addons-index-file)
- [89: How do you use TypeScript in Ember?](#89-how-do-you-use-typescript-in-ember)
- [90: What is Glint?](#90-what-is-glint)
- [91: How do you lint Ember templates?](#91-how-do-you-lint-ember-templates)
- [92: What is the difference between ember-template-lint and ESLint?](#92-what-is-the-difference-between-ember-template-lint-and-eslint)
- [93: How do you measure the performance of an Ember app?](#93-how-do-you-measure-the-performance-of-an-ember-app)
- [94: How do you split code in Ember?](#94-how-do-you-split-code-in-ember)
- [95: What is the difference between a component and a route template?](#95-what-is-the-difference-between-a-component-and-a-route-template)
- [96: How do you test a service?](#96-how-do-you-test-a-service)
- [97: How do you mock an API response in tests?](#97-how-do-you-mock-an-api-response-in-tests)
- [98: What is the owner object?](#98-what-is-the-owner-object)
- [99: What are the Ember CLI blueprints?](#99-what-are-the-ember-cli-blueprints)
- [100: How do you upgrade Ember to a new major version?](#100-how-do-you-upgrade-ember-to-a-new-major-version)

### Advanced Questions (101-150)

- [101: How does Glimmer render a template?](#101-how-does-glimmer-render-a-template)
- [102: What is the difference between the compile time and run time of templates?](#102-what-is-the-difference-between-the-compile-time-and-run-time-of-templates)
- [103: How does autotracking work internally?](#103-how-does-autotracking-work-internally)
- [104: What happens if you leave off the tracked decorator on a field?](#104-what-happens-if-you-leave-off-the-tracked-decorator-on-a-field)
- [105: What are the pitfalls of mutating a tracked value during render?](#105-what-are-the-pitfalls-of-mutating-a-tracked-value-during-render)
- [106: What is the difference between a component's args and its tracked properties for a value passed in?](#106-what-is-the-difference-between-a-components-args-and-its-tracked-properties-for-a-value-passed-in)
- [107: How does the router resolve a URL to routes?](#107-how-does-the-router-resolve-a-url-to-routes)
- [108: What happens when a transition is aborted?](#108-what-happens-when-a-transition-is-aborted)
- [109: How do you prevent a transition from leaving a page with unsaved changes?](#109-how-do-you-prevent-a-transition-from-leaving-a-page-with-unsaved-changes)
- [110: What is the difference between a route action and a component action?](#110-what-is-the-difference-between-a-route-action-and-a-component-action)
- [111: How does Ember Data handle the identity map?](#111-how-does-ember-data-handle-the-identity-map)
- [112: How do the store cache and background reload work?](#112-how-do-the-store-cache-and-background-reload-work)
- [113: What are request handlers in WarpDrive?](#113-what-are-request-handlers-in-warpdrive)
- [114: How do you handle optimistic updates in WarpDrive?](#114-how-do-you-handle-optimistic-updates-in-warpdrive)
- [115: How do you handle pagination with Ember Data?](#115-how-do-you-handle-pagination-with-ember-data)
- [116: What are the security risks in an Ember app?](#116-what-are-the-security-risks-in-an-ember-app)
- [117: How does Ember escape HTML in templates?](#117-how-does-ember-escape-html-in-templates)
- [118: How do you add a Content Security Policy to an Ember app?](#118-how-do-you-add-a-content-security-policy-to-an-ember-app)
- [119: How do you design a large Ember app?](#119-how-do-you-design-a-large-ember-app)
- [120: What are Ember engines?](#120-what-are-ember-engines)
- [121: How does Embroider differ from the classic Ember CLI build?](#121-how-does-embroider-differ-from-the-classic-ember-cli-build)
- [122: What is the module unification layout?](#122-what-is-the-module-unification-layout)
- [123: How do you debug a slow render in Ember?](#123-how-do-you-debug-a-slow-render-in-ember)
- [124: How do you prevent memory leaks in an Ember app?](#124-how-do-you-prevent-memory-leaks-in-an-ember-app)
- [125: What does the willDestroy hook do?](#125-what-does-the-willdestroy-hook-do)
- [126: How do you share state between sibling components without a service?](#126-how-do-you-share-state-between-sibling-components-without-a-service)
- [127: How do you build a reusable component library as an addon?](#127-how-do-you-build-a-reusable-component-library-as-an-addon)
- [128: What is the difference between a helper and a component for formatting?](#128-what-is-the-difference-between-a-helper-and-a-component-for-formatting)
- [129: How do you handle i18n in Ember?](#129-how-do-you-handle-i18n-in-ember)
- [130: How do you handle accessibility in Ember templates?](#130-how-do-you-handle-accessibility-in-ember-templates)
- [131: How do you write a modifier that cleans up on destroy?](#131-how-do-you-write-a-modifier-that-cleans-up-on-destroy)
- [132: How do you test a route's loading state?](#132-how-do-you-test-a-routes-loading-state)
- [133: How do you handle errors from the server globally?](#133-how-do-you-handle-errors-from-the-server-globally)
- [134: What is the difference between the Ember error handler and window.onerror?](#134-what-is-the-difference-between-the-ember-error-handler-and-windowonerror)
- [135: How do you make a component work in server side rendering?](#135-how-do-you-make-a-component-work-in-server-side-rendering)
- [136: What is FastBoot?](#136-what-is-fastboot)
- [137: What are the common causes of memory growth in long running Ember apps?](#137-what-are-the-common-causes-of-memory-growth-in-long-running-ember-apps)
- [138: How do you upgrade from classic components to Glimmer components?](#138-how-do-you-upgrade-from-classic-components-to-glimmer-components)
- [139: What is the migration path for computed properties?](#139-what-is-the-migration-path-for-computed-properties)
- [140: How do you write a custom template-tag component with a generic type in TypeScript?](#140-how-do-you-write-a-custom-template-tag-component-with-a-generic-type-in-typescript)
- [141: How do you run Ember tests in CI?](#141-how-do-you-run-ember-tests-in-ci)
- [142: How do you structure a multi tenant Ember app?](#142-how-do-you-structure-a-multi-tenant-ember-app)
- [143: What are the trade-offs between Ember Data and a plain fetch approach?](#143-what-are-the-trade-offs-between-ember-data-and-a-plain-fetch-approach)
- [144: How do you handle long lists in Ember?](#144-how-do-you-handle-long-lists-in-ember)
- [145: What does the key option in each do for performance?](#145-what-does-the-key-option-in-each-do-for-performance)
- [146: How do you debug a template that does not update?](#146-how-do-you-debug-a-template-that-does-not-update)
- [147: What is the tracked-built-ins package?](#147-what-is-the-tracked-built-ins-package)
- [148: How do you design a plugin system in Ember?](#148-how-do-you-design-a-plugin-system-in-ember)
- [149: How do you decide between Ember and another framework for a new project?](#149-how-do-you-decide-between-ember-and-another-framework-for-a-new-project)
- [150: How do you keep an Ember app maintainable over many years?](#150-how-do-you-keep-an-ember-app-maintainable-over-many-years)

---

# Easy Questions (1-50)

## 1: What is Ember.js?

Ember.js is an open source JavaScript framework for building single page web apps. It ships with a router, a rendering engine (Glimmer), a data layer (WarpDrive, previously Ember Data), a build pipeline, and a testing setup. Ember focuses on convention over configuration, so most apps follow the same folder layout and naming rules.

## 2: Who maintains Ember.js?

Ember is maintained by the Ember core team and a community of contributors. The project is governed through public RFCs and a Major Version Policy, and the source lives in the emberjs/ember.js repository on GitHub.

## 3: What does the Octane edition mean?

Octane is the name for the programming model that shipped in Ember 3.15 and became the default for new apps. It moved apps to Glimmer components, tracked properties, angle bracket invocation, and the `this` keyword in templates. New projects should use Octane patterns, and older class-based and computed property code is considered legacy.

## 4: What is the Polaris edition?

Polaris is the next edition of Ember that the core team has been building in the open. It makes template-tag components (single file `.gjs` and `.gts` files that hold JavaScript and templates together) the normal way to write components. Template-tag format became the default component format in Ember 6.8, so you will see it in new projects today.

## 5: What is the difference between an Ember app and an Ember addon?

An app is a deployable project that has a router, routes, and templates. An addon is a reusable package that other Ember apps or addons depend on. Addons can ship components, helpers, modifiers, services, and build-time code. Both are created with the Ember CLI or with the `ember-addon` setup.

## 6: How do you create a new Ember app?

You run the `npm create ember-app` command and pass a project name. The generated project includes a `package.json`, an `app/` folder, a `config/` folder, and a test setup. You then start the dev server with `npm start` and open the URL the terminal prints.

```bash
npm create ember-app my-app
cd my-app
npm start
```

## 7: What is Ember CLI?

Ember CLI is the command line tool that creates, builds, tests, and serves Ember projects. It also generates files such as components, routes, and services with commands like `ember generate component user-card`. Ember CLI uses Broccoli by default, and Embroider is the newer build layer that can work with Vite.

## 8: What is the folder structure of an Ember app?

The main folders are `app/` for code (routes, components, services, templates, styles), `config/` for environment and router settings, `public/` for static assets, `tests/` for test files, and `package.json` for dependencies. Files in `app/` map to the module names used in imports, for example `app/services/session.js` is imported as `my-app/services/session`.

## 9: What is a route in Ember?

A route is a URL path that maps to a route class and a template. The route class loads data for the page through its `model()` hook and passes that data to the template. Routes can be nested, so a parent route renders a shell and child routes fill in parts of it.

## 10: How do you define routes?

You define routes in `app/router.js` with a `Router.map` call. Each `this.route` call adds a path, and nested calls create child routes.

```js
// app/router.js
import EmberRouter from "@ember/routing/router";
import config from "my-app/config/environment";

export default class Router extends EmberRouter {
  location = config.locationType;
  rootURL = config.rootURL;
}

Router.map(function () {
  this.route("about");
  this.route("posts", function () {
    this.route("show", { path: "/:post_id" });
  });
});
```

## 11: What is a template in Ember?

A template describes the HTML for a route or component. Ember templates use Handlebars syntax, so you write `{{this.title}}` to print a value and `{{#if}}` to render content conditionally. In template-tag components, the template lives inside the same `.gjs` file as the class.

## 12: What is Handlebars?

Handlebars is the templating language used by Ember. It adds curly brace expressions like `{{this.name}}`, block helpers like `{{#each}}`, and control flow such as `{{#if}}` and `{{else}}`. Ember also supports angle bracket syntax for invoking components, such as `<UserCard @user={{this.user}} />`.

## 13: What is a component in Ember?

A component is a reusable piece of UI with its own template and, optionally, its own JavaScript class for state and actions. Components are invoked by name in templates. Modern Ember components are Glimmer components, which are classes that extend `@glimmer/component`.

## 14: How do you write a simple Glimmer component?

You create a class that extends the Glimmer `Component` and put the template in a `.gjs` file so the class and template live together.

```gjs
// app/components/greeting.gjs
import Component from '@glimmer/component';

export default class Greeting extends Component {
  get message() {
    return `Hello, ${this.args.name}!`;
  }

  <template>
    <p>{{this.message}}</p>
  </template>
}
```

## 15: What is the args object in a Glimmer component?

`this.args` holds the values passed into the component from outside. If a parent writes `<Greeting @name="Ada" />`, then `this.args.name` is `"Ada"`. Args are read only inside the component, so the component should not change them. A component that needs its own state should copy the arg into a tracked property.

## 16: What is the difference between @ and plain attributes in component invocation?

Arguments that start with `@` are passed to the component's `args`, and they are the way data flows into a component. Plain HTML attributes such as `class` or `id` are added to the component's root element through the `...attributes` syntax. For example, `<Greeting @name="Ada" class="intro" />` passes `name` as an arg and puts the `class` on the outer element.

## 17: What is the this keyword in an Ember template?

In templates, `this` refers to the component or controller that owns the template. For a Glimmer component, `{{this.message}}` reads the `message` getter on the class. Since Octane, Ember no longer uses implicit property lookups in templates, so you write `this.` for every class property.

## 18: What is tracked state in Ember?

Tracked state is a value that Ember watches for changes. When a tracked property changes, the templates and getters that read it update automatically. You mark a class field with the `@tracked` decorator from `@glimmer/tracking`.

```js
import Component from "@glimmer/component";
import { tracked } from "@glimmer/tracking";
import { action } from "@ember/object";

export default class Counter extends Component {
  @tracked count = 0;

  @action
  increment() {
    this.count++;
  }
}
```

## 19: What is autotracking?

Autotracking is the system that records which tracked properties a piece of code reads during a render or a getter call. When any of those properties change, Ember knows which parts of the UI must update. You do not subscribe or unsubscribe manually. This replaced the older `Ember.set` and `Ember.notifyPropertyChange` approach.

## 20: What is the @action decorator?

The `@action` decorator from `@ember/object` binds a method to the class instance, so `this` stays correct when the method is passed as a callback. This is needed when you pass a method to a template event handler or to a child component. Without it, `this` can be `undefined` in the callback.

## 21: How do you handle a click event in a template?

You use the `on` modifier from `@ember/modifier`. It takes the event name and a function. In a `.gjs` file you import `on` and call it in the template.

```gjs
import Component from '@glimmer/component';
import { on } from '@ember/modifier';
import { tracked } from '@glimmer/tracking';

export default class Counter extends Component {
  @tracked count = 0;

  increment = () => {
    this.count++;
  };

  <template>
    <button type="button" {{on "click" this.increment}}>
      Clicked {{this.count}} times
    </button>
  </template>
}
```

## 22: What is the fn helper?

The `fn` helper from `@ember/helper` partially applies arguments to a function. It is useful when a click handler needs a value from the loop or the template. For example, `{{on "click" (fn this.select item.id)}}` calls `select` with the item id as the first argument.

## 23: What is the each helper and how do you use it?

The `each` block repeats a template for every item in a list. Pass a key with `key="id"` so Ember can track each item across updates.

```hbs
<ul>
  {{#each this.items key="id" as |item|}}
    <li>{{item.name}}</li>
  {{/each}}
</ul>
```

## 24: What is the if block?

The `if` block renders its content only when the condition is truthy. You can add an `else` branch with `{{else}}`, and you can use `{{else if}}` for more branches.

```hbs
{{#if this.isLoading}}
  <p>Loading...</p>
{{else}}
  <p>Done</p>
{{/if}}
```

## 25: What is the LinkTo component?

`LinkTo` is the built in component that creates an anchor tag linked to a route. In angle bracket form, you write `<LinkTo @route="about">About</LinkTo>`. For a dynamic segment, pass the model with `@model`, for example `<LinkTo @route="posts.show" @model={{post}}>`.

## 26: What is a service in Ember?

A service is a singleton object that holds state or logic shared across the app, such as the current user session or a shopping cart. Services are created once per app instance. Components and routes get a service with the `@service` decorator.

```js
import Component from "@glimmer/component";
import { service } from "@ember/service";

export default class Header extends Component {
  @service session;
}
```

## 27: How do you inject a service into a route or component?

You import the `service` decorator from `@ember/service` and put it on a class field. The field name is the service name by default. You can pass a name to the decorator if you want a different property name, for example `@service('current-user') user;`.

## 28: What is a controller in Ember?

A controller holds state for a route's template and is a singleton per route. In Octane apps, controllers are used less often because route templates and components can hold the same state. Controllers still matter for query params, which are declared on the controller with a `queryParams` array.

## 29: What is the difference between a route and a controller?

A route loads data, sets up the page, and runs hooks such as `model()`, `setupController()`, and `beforeModel()`. A controller stores the state for the template and handles user actions. In modern code, routes usually keep the data loading logic and components handle the UI state.

## 30: What is the model hook?

The `model()` hook on a route returns the data the route's template needs. Ember waits for the returned value, which can be a promise, before it renders the template. The result is available in the template as `@model` for the route's template or through `this.model` in the controller.

```js
// app/routes/posts/show.js
import Route from "@ember/routing/route";
import { service } from "@ember/service";

export default class PostsShowRoute extends Route {
  @service store;

  model(params) {
    return this.store.findRecord("post", params.post_id);
  }
}
```

## 31: What is a dynamic segment?

A dynamic segment is a part of a route path that changes, such as the `:post_id` in `/posts/:post_id`. Ember passes the matched value to the route's `model()` hook as a param, so the route can load the right record.

## 32: What are query params?

Query params are values in the URL after the question mark, such as `?page=2`. In a controller you declare them with a `queryParams` array, and Ember keeps the controller property in sync with the URL. This lets users bookmark and share the state of a list page.

## 33: What is the loading substate?

A loading substate is a route named `loading` that Ember renders while a slow `model()` hook is still resolving. For example, `app/templates/posts/loading.hbs` shows a spinner while `posts` loads. Ember also supports an `error` substate that renders when a model promise rejects.

## 34: How do you navigate to another route in code?

You inject the `router` service and call `transitionTo`. In newer code you usually call `this.router.transitionTo('posts.show', post.id)`. For links in templates, use `LinkTo` instead, because it renders a real anchor tag with a correct `href`.

```js
import Component from "@glimmer/component";
import { service } from "@ember/service";
import { action } from "@ember/object";

export default class SaveButton extends Component {
  @service router;

  @action
  async save() {
    await this.args.onSave();
    this.router.transitionTo("posts");
  }
}
```

## 35: What is the Ember Inspector?

Ember Inspector is a browser extension for Chrome and Firefox. It lets you inspect the component tree, see route state, view the Ember Data store, and check the version of Ember running in the page. It is the first tool to open when a template does not show the data you expect.

## 36: What is an Ember helper?

A helper is a function that you call from a template to compute a value. Built in helpers include `get`, `concat`, `hash`, `array`, and `fn`. You can write your own helper as a function in `app/helpers/` and call it with its name in curly braces.

## 37: What is a modifier?

A modifier attaches behavior to a DOM element, such as an event listener or a third party library setup. The `on` modifier is a built in example. You use modifiers in templates with a curly brace syntax like `{{on "click" this.save}}`, and they run when the element is inserted and clean up when it is removed.

## 38: What is the did-insert modifier?

`did-insert` is a modifier from `@ember/render-modifiers` that runs a function after its element is added to the DOM. It is useful for setting up a chart library or focusing an input. The matching `will-destroy` modifier runs cleanup code when the element is removed.

## 39: How do you show a list of data from an API in Ember?

You load the data in a route's `model()` hook, return it, and loop over it in the template with `{{#each}}`. For a REST endpoint, you can call `fetch` inside the hook and return the parsed JSON. With WarpDrive, you call `store.findAll` or `store.query` instead.

## 40: What is WarpDrive?

WarpDrive is the data library for Ember and other frameworks. It is the newer name for Ember Data, and it is built on the JSON:API spec. It provides a store, records, relationships, caching, and adapters that talk to the server. Ember Data model classes still exist in WarpDrive for Ember apps.

## 41: How do you define a model in Ember Data or WarpDrive?

You create a class that extends `Model` from `@ember-data/model` and declare fields with `attr`, `belongsTo`, and `hasMany`. The model file lives in `app/models/`, and the file name is the model type used by the store.

```js
// app/models/post.js
import Model, { attr, belongsTo, hasMany } from "@ember-data/model";

export default class PostModel extends Model {
  @attr("string") title;
  @attr("date") publishedAt;
  @belongsTo("user", { async: true, inverse: "posts" }) author;
  @hasMany("comment", { async: true, inverse: "post" }) comments;
}
```

## 42: How do you save a record with the store?

You create or change a record and call `save()` on it. The store sends the change to the adapter, which calls the API, and it updates the record when the response arrives. If the server rejects the change, the promise from `save()` rejects, and you can show an error message.

## 43: What is an adapter?

An adapter tells the store how to talk to the API. It sets the URL pattern, the request method, and the headers. The default adapter for JSON:API is `JSONAPIAdapter`, and you can subclass it in `app/adapters/application.js` to change the base URL for the whole app.

## 44: What is a serializer?

A serializer converts data between the JSON that the server sends and the format the store uses. It renames fields and handles relationships. The default JSON:API serializer works when the backend follows the JSON:API spec, and you write custom serializers only when the server uses another shape.

## 45: How do you run tests in an Ember project?

You run `npm test` in a generated project. The test runner is QUnit and it uses the test helpers from `@ember/test-helpers`. Tests live in the `tests/` folder, and the test script runs them in a headless browser.

## 46: What is the render helper in tests?

`render` from `@ember/test-helpers` renders a template or component into a test container, so you can check its output. You pass the template as a string or a `.gjs` template, then use `await click(...)`, `await fillIn(...)`, and `assert.dom(...)` to check the result.

```js
import { module, test } from "qunit";
import { setupRenderingTest } from "ember-qunit";
import { render, click } from "@ember/test-helpers";
import { hbs } from "ember-cli-htmlbars";

module("Integration | Component | counter", function (hooks) {
  setupRenderingTest(hooks);

  test("it increments", async function (assert) {
    await render(hbs`<Counter />`);
    await click("button");
    assert.dom("button").hasText("Clicked 1 times");
  });
});
```

## 47: What is the difference between a unit test and an integration test in Ember?

A unit test checks one class, such as a service or a helper, with no rendering. An integration or rendering test renders a component and checks what appears on the screen. Ember also has application tests that visit real URLs with `visit` and check the whole app.

## 48: What is the settled helper?

`settled` from `@ember/test-helpers` waits until all pending render work, timers, run loops, and network requests (that Ember knows about) finish. Most helpers like `click` and `visit` already await `settled`, so you rarely call it yourself.

## 49: What is the Ember version policy?

Ember releases a new minor version about every six weeks. Each major version is supported for a set period, and every few majors one line is marked LTS, which gets security fixes for longer. The project publishes its schedule on the Ember builds page. Deprecations appear in minor releases before they are removed in a major version.

## 50: What does the ember-source package do?

`ember-source` is the npm package that contains the Ember framework code: the rendering engine, router, and core APIs. Your app depends on it in `package.json`, and upgrading Ember means changing the version of this package. Most upgrades use the `ember-cli-update` tool to apply the matching file changes.

# Moderate Questions (51-100)

## 51: How do you pass data from a parent to a child component?

The parent passes data with `@name` attributes in angle bracket invocation, and the child reads it through `this.args`. Data flows one way from parent to child. If the child needs to tell the parent something, the parent passes a function as an argument and the child calls it.

```gjs
// parent template
<UserCard @user={{this.user}} @onFollow={{this.follow}} />
```

## 52: How do you send an event from a child component to its parent?

You pass a function as an argument. The child calls the function when something happens, and the parent handles it in its own class. The older `sendAction` method and the `{{action}}` modifier are legacy, so new code should pass functions instead.

## 53: What is named block yielding?

Named blocks let a component define several slots in its template. The component uses `{{yield to="header"}}` and `{{yield to="body"}}`, and the caller fills each slot with `<:header>` and `<:body>` blocks. This pattern works well for cards, modals, and tables.

```gjs
// app/components/card.gjs
<template>
  <section class="card">
    <header>{{yield to="header"}}</header>
    <div>{{yield}}</div>
  </section>
</template>
```

## 54: What is the difference between a getter and a method in a Glimmer component?

A getter is a property defined with `get name()`. It runs when the template reads it, and Ember tracks the tracked properties it reads. A method is a function you call with parentheses. Use a getter for values that depend on state, and use a method for actions that change state.

## 55: What is the @cached decorator?

`@cached` is a decorator from `@glimmer/tracking` that caches the result of a getter. The getter runs again only when a tracked value it read has changed. This is useful for expensive computations, such as filtering a long list.

```js
import Component from "@glimmer/component";
import { tracked, cached } from "@glimmer/tracking";

export default class Search extends Component {
  @tracked query = "";

  @cached
  get results() {
    return this.args.items.filter((item) => item.name.includes(this.query));
  }
}
```

## 56: What is the difference between tracked and cached?

`@tracked` marks a class field as state that other code can watch. `@cached` marks a getter whose return value is stored until its inputs change. A tracked field stores a value you set, while a cached getter computes a value from other state.

## 57: How do you use a constructor in a Glimmer component?

You define a `constructor(owner, args)` method, call `super(...arguments)`, and then set up any state. Do not read arguments that may not be set yet. For setup that needs the DOM, use a modifier like `did-insert` instead of the constructor, because the DOM does not exist yet when the constructor runs.

## 58: What is the difference between a Glimmer component and a classic component?

A classic component is the older Ember component model that extends `Component` from `@ember/component`. It uses two way bindings, a wrapper element, and `this.set` for state. Glimmer components have only one way data flow, do not create a wrapper element, and use tracked fields. Classic components are legacy and should not appear in new code.

## 59: How do you handle form input in Octane?

You bind an input to a tracked field with the `value` attribute and an `input` event through the `on` modifier. Ember does not have two way binding in templates, so the handler reads `event.target.value` and sets the tracked field.

```gjs
import Component from '@glimmer/component';
import { tracked } from '@glimmer/tracking';
import { on } from '@ember/modifier';
import { action } from '@ember/object';

export default class NameField extends Component {
  @tracked name = '';

  @action
  update(event) {
    this.name = event.target.value;
  }

  <template>
    <input value={{this.name}} {{on "input" this.update}} />
  </template>
}
```

## 60: How do you handle keyboard events in Ember?

You attach a `keydown` or `keyup` listener with `{{on "keydown" this.handleKey}}`. The handler gets the event object, and you check `event.key` to find the key pressed. Ember's `on` modifier removes the listener when the element leaves the DOM.

## 61: How do you use async data in a component?

Start the request inside a method that runs from the constructor, a modifier, or a user action. Store the result in a tracked property, and show a loading state while the request runs. In newer apps, `ember-resources` or WarpDrive's request system manages the state for you.

## 62: What are ember-concurrency tasks?

`ember-concurrency` is an addon that models async work as tasks. A task can be cancelled, restarted, or limited to one running copy, which avoids race conditions when a user types quickly. You declare a task with `task` and call it from the template with `perform`.

## 63: What is the difference between the run loop and async/await?

The run loop is Ember's internal scheduler that batches render updates and runs callbacks in order. Native `async/await` runs on the JavaScript event loop, and Ember waits for it through the test helpers. In app code, use `async/await` for promises and avoid calling run loop functions unless you need to schedule work at a specific point.

## 64: How do you schedule work with the run loop?

You import `schedule`, `next`, or `later` from `@ember/runloop`. `next` runs a function on the next turn of the run loop, and `later` waits a number of milliseconds. Most apps only need these in old code or with third party libraries that rely on timing.

## 65: What is the ember-data findRecord method?

`store.findRecord(modelName, id)` returns a promise for one record of the given model. If the record is already in the store, it returns it from the cache and refreshes it in the background. Use `store.peekRecord` when you only want a record that is already loaded.

## 66: How do you filter or sort lists in Ember?

For a list you already have, use a getter with `filter` or `sort` on the array and loop over the getter in the template. For data from the server, pass query parameters to `store.query` or the API, so the server does the work. Use `@cached` on the getter when the list is large.

## 67: What are relationships in Ember Data?

Relationships connect models. `belongsTo` is a one to one link, and `hasMany` is a one to many link. Each side of a relationship should declare the matching `inverse`, so the store can keep both sides in sync. Relationships can be loaded lazily with `async: true`.

## 68: What does the async true option do on a relationship?

With `async: true`, the relationship returns a promise, and the value loads when you read it. With `async: false`, the store expects the related records to be loaded with the parent. Most apps use async relationships so they do not load large graphs by accident.

## 69: How do you update a record and handle errors?

You set the new value on the model, then call `save()`. Wrap it in a try and catch, and if the server returns a validation error, the store puts the record in an invalid state. You can call `rollbackAttributes()` to restore the saved values when the user cancels.

## 70: What is the difference between the application adapter and a model adapter?

The application adapter is the default for every model in the app, and it lives in `app/adapters/application.js`. A model adapter lives in `app/adapters/<model-name>.js` and only applies to that model. Use a model adapter when one endpoint uses a different URL pattern or auth header.

## 71: How do you handle authentication headers for API calls?

You add the headers in the adapter's `headers` getter, which reads the token from a session service. Every request from the store sends the headers. For plain `fetch` calls outside the store, add the same token by hand in a shared helper function.

```js
// app/adapters/application.js
import JSONAPIAdapter from "@ember-data/adapter/json-api";
import { service } from "@ember/service";

export default class ApplicationAdapter extends JSONAPIAdapter {
  @service session;
  host = "https://api.example.com";
  namespace = "api/v1";

  get headers() {
    return { Authorization: `Bearer ${this.session.token}` };
  }
}
```

## 72: What is the difference between the router service and the router object?

The `router` service is an injectable object that gives you the current route, the current URL, and the methods to transition. You access it with `@service router` in a component or route. The old way was to use the router object directly, which is no longer used in app code.

## 73: How do you guard a route so a user must log in?

You check the session in the route's `beforeModel()` hook. If the user is not logged in, call `this.router.transitionTo('login')`. Because the check runs before the model loads, the user never sees the protected page for a moment.

```js
import Route from "@ember/routing/route";
import { service } from "@ember/service";

export default class DashboardRoute extends Route {
  @service session;
  @service router;

  beforeModel(transition) {
    if (!this.session.isLoggedIn) {
      this.session.redirectAfterLogin = transition.to.name;
      this.router.transitionTo("login");
    }
  }
}
```

## 74: What is the setupController hook?

`setupController(controller, model)` runs after the model resolves and before the template renders. It is where you copy the model into the controller or set up other values for the template. In Octane apps that use components, you rarely need it.

## 75: How do you add a CSS file to an Ember app?

Ember apps use `app/styles/app.css` (or `app.scss` with the matching preprocessor addon). The build adds the file to the page automatically. Component specific styles can use CSS modules or co-located styles, depending on the build setup you choose.

## 76: What is the difference between Ember and React?

Ember ships with a router, data store, build tools, and testing conventions in one package, so the team does not pick each piece. React is a UI library, and teams add routing, state, and data tools themselves. Ember uses templates and tracked properties, while React uses JSX and hooks. Both can build large apps, and the choice depends on whether you want a full framework or a library.

## 77: How do you write a component that uses a modifier from an addon?

You install the addon, then import its modifier in the component. The `ember-modifier` addon provides the `modifier` function, which lets you write your own modifier as a plain function. You call the modifier in the template by its name, and the function receives the element and its arguments.

```gjs
import { modifier } from 'ember-modifier';

const focusOnInsert = modifier((element) => {
  element.focus();
});

<template>
  <input {{focusOnInsert}} />
</template>
```

## 78: What is a function-based helper?

A function-based helper is created with `helper` from `@ember/component/helper`. It wraps a plain function, and the function receives the positional and named arguments from the template. It is useful for formatting values such as dates or currency.

```js
// app/helpers/money.js
import { helper } from "@ember/component/helper";

export function money([amount]) {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: "USD",
  }).format(amount);
}

export default helper(money);
```

## 79: How do you format dates in templates?

You can write a helper that uses `Intl.DateTimeFormat` or a library such as `date-fns`. Keep the formatting in a helper or in the component class, not in the template, so the same format is used everywhere.

## 80: How do you use the ember-data store in a component instead of a route?

You inject the `store` service into the component and call it from an action or a getter. This works for data that is only needed on one screen. For data that the page needs before it renders, load it in the route instead, so the user sees a loading state from the router.

## 81: What is the difference between the transitionTo and replaceWith methods?

`transitionTo` adds a new entry to the browser history, so the Back button returns to the old page. `replaceWith` replaces the current history entry, so the old page is not reachable by Back. Use `replaceWith` after a redirect, such as after a login.

## 82: How do you pass a model to a route without loading it again?

You pass the model object through `LinkTo` with `@model`, or pass it as the second argument to `transitionTo`. The `model()` hook is skipped when you pass a full object, so the page reads the data you already have. The URL still contains the id, so a refresh loads the record again.

## 83: What is the difference between refreshModel and reload?

`refresh` is the route method that reruns the `model()` hook of the current route, and it is a way to fetch fresh data. `reload` is not a route method in Ember. For a model that changed on the server, call `record.reload()` on the record or `store.findRecord` with `reload: true`.

## 84: How do you handle an error when loading a route?

If the `model()` hook throws or returns a rejected promise, Ember moves to an `error` substate. You create `app/templates/<route>/error.hbs` or a `error` route to show a message. The error object is passed to the template, so you can show the message from the server.

## 85: What is the difference between the application template and a route template?

The application template wraps every page in the app. It usually holds the header, footer, and the outlet where child routes render. A route template renders only in its own outlet. Put shared layout in the application template and page content in route templates.

## 86: What is an outlet?

An outlet is the place where a child route's template renders. The application template has a default outlet, and a parent route template has an outlet for its child routes. Without an outlet, the child route has nowhere to render.

## 87: How do you add a dependency on an external library in Ember?

You can install it with npm and import it in your modules, or use an addon that wraps the library for Ember. Addons are preferred when the library needs a build step or runtime setup. Make sure the library works in the browser without server code, or use a shim.

## 88: What is an Ember addon's index file?

An addon has an `index.js` file in its root that exports the addon config. It defines hooks such as `included` to add files to the host app. The addon's `addon/` folder holds the code that the host app imports, and `app/` holds files that are merged into the host app's namespace.

## 89: How do you use TypeScript in Ember?

You create the app with the TypeScript blueprint, which sets up `tsconfig.json` and Glint for template type checking. Components use `.gts` files, which hold TypeScript and templates together. Glint checks the types in templates, which catches wrong argument names before the app runs.

## 90: What is Glint?

Glint is the type checker for Ember templates. It reads `.gts` and `.hbs` files and checks the arguments passed to components, the types of yielded blocks, and the use of `this` in templates. It runs alongside the TypeScript compiler in a project.

## 91: How do you lint Ember templates?

You use `ember-template-lint`, which checks the Handlebars and gjs templates for common mistakes, such as missing `alt` text on images or unsafe bindings. The rules can be turned on or off in `.template-lintrc.js`. The project's lint script runs it along with the JavaScript linter.

## 92: What is the difference between ember-template-lint and ESLint?

ESLint checks JavaScript and TypeScript code, and `ember-template-lint` checks template markup and Ember specific template rules. Both should run in CI. The Ember setup uses the ESLint plugin for Ember (`eslint-plugin-ember`) for rules in the JavaScript files.

## 93: How do you measure the performance of an Ember app?

You use the browser's performance tools, Ember Inspector's render timing, and the Lighthouse report for page load. For large apps, check the bundle size with the build output and look for large vendor files. Route level code splitting with lazy loading helps keep the first load small.

## 94: How do you split code in Ember?

Ember apps split code by route through the build, so a route's code can load when the user first visits it. Embroider produces the separate bundles, and the browser loads each one on demand. Check the build output after a change to see whether a large addon ended up in the main bundle.

## 95: What is the difference between a component and a route template?

A route template is tied to a URL and is rendered in an outlet. A component can be used anywhere in the app, and it has no URL. Put page level content in a route template and reusable parts in components.

## 96: How do you test a service?

You create a unit test that gets the service from the owner with `this.owner.lookup('service:name')`, or uses `setupTest`, then call its methods and check the results. Services that call the store or other services can use mocks or stubs so the test does not hit the network.

## 97: How do you mock an API response in tests?

You use `pretender` or `msw` to intercept requests and return fixed responses. This lets you test loading and error states without a backend. The test sets up the mock before rendering and removes it after the test ends.

## 98: What is the owner object?

The owner is the object that holds the app's container and lets you look up services, routes, and other objects by name. In Octane code you usually inject services with decorators, and the owner is used only in tests and advanced setup. It is passed to the constructor of Glimmer components as the first argument.

## 99: What are the Ember CLI blueprints?

Blueprints are templates that `ember generate` uses to create files. Running `ember generate route posts` creates the route, template, and test files with the right names. Addons can add their own blueprints, and you can override a blueprint in your app by creating a file with the same name under `blueprints/`.

## 100: How do you upgrade Ember to a new major version?

You use `ember-cli-update`, which runs the changes that the Ember team publishes for each version. It updates `package.json` and the config files. After the update, run the tests and fix any deprecation warnings, because the deprecations are removed in the next major version.

# Advanced Questions (101-150)

## 101: How does Glimmer render a template?

Glimmer compiles a template into a compact set of opcodes and a VM executes them. The VM builds a tree of render nodes that map to DOM nodes. When a tracked value changes, only the nodes that read it are updated, so the VM does not re-render the whole component.

## 102: What is the difference between the compile time and run time of templates?

At build time, Ember compiles Handlebars and gjs templates into a wire format that is smaller and faster to load. At run time, the Glimmer VM reads that format and renders it. The compiled format also lets the build remove unused helpers and components from the bundle.

## 103: How does autotracking work internally?

Each tracked property has a tag with a revision number. When code reads a tracked property during a computation, Glimmer records the tag in a tracking frame. When a tracked property is set, its tag is updated, and Ember checks the recorded tags to find out which cached values and render nodes are stale. This check happens lazily, when the value is next read.

## 104: What happens if you leave off the tracked decorator on a field?

A field decorated with `@tracked` gets a getter and setter that record reads and writes. A plain field has no tag, so changes to it are not seen by the render system. A field that is only read once in the constructor does not need tracking.

## 105: What are the pitfalls of mutating a tracked value during render?

If a template reads a tracked value and then changes it in the same render, Ember throws an assertion error about a backtracking re-render. The fix is to compute the value in a getter or to set it in an event handler, not in the render pass. Use `@cached` getters for derived values so they do not need writes during render.

## 106: What is the difference between a component's args and its tracked properties for a value passed in?

An arg is read only and updates when the parent changes it. A tracked property copies the arg at a point in time and can be changed by the component. If you copy an arg into a tracked field, the field does not update when the parent changes the arg, unless you add a setter or a `did-update` style modifier.

## 107: How does the router resolve a URL to routes?

The router matches the URL against the route map from `Router.map`. It builds a list of route handlers for the nested path, then runs their hooks in order: `beforeModel`, `model`, `afterModel`, and `setupController`. Each hook can be async, and the transition waits until all of them finish before rendering.

## 108: What happens when a transition is aborted?

If the user navigates again before the transition finishes, Ember aborts the pending transition and runs its cleanup. The `model()` promise from the old transition is ignored when it resolves. Code that starts work in a route hook should check `transition.isAborted` before it writes state.

## 109: How do you prevent a transition from leaving a page with unsaved changes?

You call `transition.abort()` in the `willTransition` action on the route, after asking the user to confirm. If the user confirms, you call `transition.retry()` after clearing the flag. Some apps use a service that tracks dirty state and checks it in one place.

## 110: What is the difference between a route action and a component action?

A route action is a method in the route's `actions` (or a method with the `@action` decorator) that handles events for the whole route. A component action is a method that lives in the component's class. Component actions are preferred because they keep state close to the UI, and route actions are used for transitions and route-wide events.

## 111: How does Ember Data handle the identity map?

The store keeps one record instance for each model type and id. When a second request returns the same id, the store updates the existing record instead of creating a new one. This keeps every screen in sync with the same data, which is why changes from one place show up in another.

## 112: How do the store cache and background reload work?

When you call `findRecord`, the store returns the cached record right away if it exists, and then it fetches the latest data in the background. The `backgroundReload` option controls this behavior. Long lived pages therefore show cached data first and update when the server responds.

## 113: What are request handlers in WarpDrive?

WarpDrive sends requests through a pipeline of handlers, so cross cutting work like adding auth headers or logging can live in one place instead of in every adapter. Check the current WarpDrive docs for the exact handler interface, because the request API changed across recent releases. The last step in the pipeline is the network call.

## 114: How do you handle optimistic updates in WarpDrive?

You update the record in the store first, so the UI changes right away, and then you call `save()`. If the server returns an error, you call `rollbackAttributes()` to restore the old values. This gives users fast feedback and still keeps the server as the source of truth.

## 115: How do you handle pagination with Ember Data?

You request a page with `store.query` and pass the page number or cursor as a param. The store keeps each page in a separate query result, so the list can show the current page and the total count from the response meta. For infinite scroll, append the new page to the list in a tracked property.

## 116: What are the security risks in an Ember app?

The main risks are cross site scripting (XSS), CSRF on forms, and leaking tokens. Ember escapes values in templates by default, so XSS needs an explicit unsafe value such as `htmlSafe` or a raw HTML helper. Store tokens in memory or in HTTP only cookies, and check that the API enforces permissions, because the client code can be changed by any user.

## 117: How does Ember escape HTML in templates?

When you print `{{this.value}}`, Ember converts text to safe DOM text nodes, so HTML inside a string is shown as text, not as markup. Only values wrapped with `htmlSafe` from `@ember/template` are inserted as raw HTML. Avoid `htmlSafe` for user input.

## 118: How do you add a Content Security Policy to an Ember app?

You set the CSP header on the server or in the `index.html` meta tag, and you list the script and style sources the app uses. Ember's build may need inline script hashes for the boot code, so check the build output after you change the policy. Test the policy in report only mode first.

## 119: How do you design a large Ember app?

Split the app into domain folders or engines, keep shared UI in an addon or a component library, and keep data access in services or the store. Use route based code splitting for large sections. Set rules for dependencies between domains with lint rules so the structure stays clear as the team grows.

## 120: What are Ember engines?

An engine is a mini Ember app that runs inside another app, with its own routes, components, and services. Engines use their own namespace and can be mounted at a path in the host app. They help teams work on separate parts of a large app without changing each other's code.

## 121: How does Embroider differ from the classic Ember CLI build?

The classic build uses Broccoli and produces one bundle per app with an AMD module system. Embroider uses the Vite or Webpack ecosystem, produces ES module output, and makes it possible to tree shake and code split. It also lets addons ship their code in a form that other tools can read.

## 122: What is the module unification layout?

Module unification puts a route's template, controller, and route class in one folder, such as `app/posts/show/route.js` and `app/posts/show/template.hbs`. Ember can read this layout in older builds, and it is a good way to keep related files together. Most new apps prefer co-located `.gjs` files instead.

## 123: How do you debug a slow render in Ember?

Use the Ember Inspector's render timing panel and the browser's performance profiler. Look for components that re-render often, and check whether a getter is doing heavy work each time. Adding `@cached` to the getter or moving work out of the template usually fixes it.

## 124: How do you prevent memory leaks in an Ember app?

Clean up listeners, timers, and subscriptions when the component is removed. Use the `will-destroy` modifier or the `willDestroy` method on the Glimmer component. Do not keep references to removed components in services, because the references stop the garbage collector from freeing them.

## 125: What does the willDestroy hook do?

`willDestroy` is a method on a Glimmer component that Ember calls right before the component is removed from the DOM. It is the place to stop timers, close sockets, and remove global event listeners. The component's tracked state is still readable during this call.

## 126: How do you share state between sibling components without a service?

You lift the state to the nearest common parent and pass it down with args, and pass functions for changes. For deeply nested trees, a service or a shared tracked object is simpler than passing args through many levels. Prefer the parent approach for small trees.

## 127: How do you build a reusable component library as an addon?

You create an addon, put the components in its `addon/components/` folder, and export them. Consumers import them through the addon name in their templates. Keep styles scoped, document the args, and test each component with rendering tests in the addon's own `tests/` folder.

## 128: What is the difference between a helper and a component for formatting?

A helper returns a value and is used inside an attribute or a mustache, such as `{{format-date this.date}}`. A component renders its own markup and can hold state. Use a helper for a pure transform and a component when the output includes elements and behavior.

## 129: How do you handle i18n in Ember?

Use `ember-intl`, which reads translation files and provides a `t` helper for templates. Keep the keys in one folder, and load the locale files based on the user's language. Pluralization and number formatting come from the library, so each locale gets the right rules.

## 130: How do you handle accessibility in Ember templates?

Use semantic HTML, add labels to inputs, and check focus order when a modal opens. Ember does not add accessibility features for you, so the template lint rules and a manual check with a screen reader are needed. Keep focus management in modifiers, so it runs whenever the element appears.

## 131: How do you write a modifier that cleans up on destroy?

You write a modifier with `ember-modifier` and return a cleanup function from the setup. The cleanup runs when the element is removed or when the arguments change. This keeps listeners and third party instances from leaking.

```gjs
import { modifier } from 'ember-modifier';

const listen = modifier((element, [eventName, handler]) => {
  element.addEventListener(eventName, handler);
  return () => element.removeEventListener(eventName, handler);
});
```

## 132: How do you test a route's loading state?

You make the `model()` hook return a promise that you resolve later in the test. Then you check the loading template before you resolve it and the real template after. The test controls timing, so the check is stable.

## 133: How do you handle errors from the server globally?

You can catch errors in the adapter with `handleResponse` or in the route's `error` action. A global error route renders the message for network errors. For unexpected JavaScript errors inside Ember, set `Ember.onerror` to send the error to a logging service.

## 134: What is the difference between the Ember error handler and window.onerror?

Ember's error handler catches errors that happen inside Ember's run loop and rendering, while `window.onerror` catches errors outside of Ember. In most apps, you set both to report errors to the same place. This keeps the logs complete.

## 135: How do you make a component work in server side rendering?

FastBoot is the older Ember server rendering option, and it is in maintenance mode, so new projects should pick a current server rendering approach. Whatever you choose, keep browser APIs such as `window` and `localStorage` out of the constructor and the render path, and check them in a modifier that only runs on the client. Test the page with the server build output.

## 136: What is FastBoot?

FastBoot was the Ember server rendering runtime. It ran the app on Node.js to render HTML for the first page load. It is legacy, so new apps should check the current Ember guides for server rendering options before choosing one.

## 137: What are the common causes of memory growth in long running Ember apps?

The usual causes are timers that never stop, event listeners that are never removed, and data kept in the store that is never unloaded. Use `store.unloadRecord` for records that are no longer needed. Check the heap in the browser's memory tab after you navigate between pages several times.

## 138: How do you upgrade from classic components to Glimmer components?

You change the class to extend `Component` from `@glimmer/component`, replace `this.set` with tracked fields, and replace `attributeBindings` with the `...attributes` syntax. You also change `this.get` to direct property reads, and move `didInsertElement` logic into a modifier. The `ember-template-lint` rules and the codemods help with the change.

## 139: What is the migration path for computed properties?

Computed properties are replaced by getters, and `@cached` covers the caching that computed properties gave. Dependent key lists are replaced by reading tracked values inside the getter. Observers are replaced by functions in modifiers or in actions, because observers are legacy.

## 140: How do you write a custom template-tag component with a generic type in TypeScript?

You write a `.gts` file with a class, and you describe its args and blocks in a `Signature` interface that the class implements. Glint reads the signature and checks each use in templates. This gives typed args, typed blocks, and typed element output.

## 141: How do you run Ember tests in CI?

You run the test script in a headless browser in the CI job, and you cache `node_modules` between runs. Split the tests into shards if the suite is large. Keep the build and the test steps separate so the failing step is easy to see.

## 142: How do you structure a multi tenant Ember app?

Store the tenant id in a service, add it to the URL or the subdomain, and send it in an API header. The adapter reads the tenant from the service, so every request is scoped. Keep the tenant check on the server too, because the client alone cannot enforce access.

## 143: What are the trade-offs between Ember Data and a plain fetch approach?

Ember Data gives you a shared cache, relationships, and identity, but it adds a learning curve and more code to maintain. Plain fetch with a service is simpler and easier to debug for small apps or apps with few shared records. Choose Ember Data when the app has many related records shown in many places.

## 144: How do you handle long lists in Ember?

Render only the rows on the screen with a virtual list addon, or paginate on the server. Use `key` in `{{#each}}` so the DOM is reused. Avoid expensive work inside the row template, and move it into `@cached` getters on the parent.

## 145: What does the key option in each do for performance?

The key tells Ember how to match old and new items, so the DOM nodes for items that did not change are kept. Without a key, Ember uses the item identity, and changes to a list with new objects can recreate many nodes. A stable key such as an id gives the best result.

## 146: How do you debug a template that does not update?

Check that the value is tracked, that it is read in the template through `this`, and that the value is set through the tracked setter. Objects and arrays need to be replaced or mutated through tracked collections for changes to show. The Ember Inspector helps you see the current values.

## 147: What is the tracked-built-ins package?

`tracked-built-ins` provides tracked versions of arrays, objects, Maps, and Sets. Their methods are tracked, so updating an item in the array triggers a re-render without replacing the whole array. Use it when a list is changed in place.

## 148: How do you design a plugin system in Ember?

You can use an addon hook, a service that registers components by name, or a registry in the owner. The plugin registers its components and services in the app's container at boot time. Keep the public API small, so plugin authors can rely on it.

## 149: How do you decide between Ember and another framework for a new project?

Ember fits teams that want strong conventions, a built in router and data layer, and a long support window. Other frameworks may fit better when the team needs a large ecosystem of libraries or a smaller learning curve for new developers. Check the team's experience, the hiring pool, and the features the product needs before deciding.

## 150: How do you keep an Ember app maintainable over many years?

Stay close to the current Ember release, fix deprecation warnings as they appear, and run `ember-cli-update` each cycle. Use TypeScript with Glint, keep tests for key flows, and document the domain structure. Remove legacy patterns as you find them, so the app keeps the same style the framework expects.
