# Zod Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about Zod: 50 easy, 50 moderate and 50 advanced. The answers target Zod 4 (the 4.x line, which is the current major version), and they mention where Zod 3 code differs. Examples use JavaScript and Node.js, with TypeScript only where the types matter.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Zod?](#1-what-is-zod)
- [2: Why would you use Zod in a Node.js project?](#2-why-would-you-use-zod-in-a-nodejs-project)
- [3: How do you install Zod and import it?](#3-how-do-you-install-zod-and-import-it)
- [4: What is a schema in Zod?](#4-what-is-a-schema-in-zod)
- [5: How do you define an object schema?](#5-how-do-you-define-an-object-schema)
- [6: How do you check a value against a schema?](#6-how-do-you-check-a-value-against-a-schema)
- [7: What is the difference between parse and safeParse?](#7-what-is-the-difference-between-parse-and-safeparse)
- [8: What does a ZodError contain?](#8-what-does-a-zoderror-contain)
- [9: How do you get a TypeScript type from a schema?](#9-how-do-you-get-a-typescript-type-from-a-schema)
- [10: Which primitive schemas does Zod have?](#10-which-primitive-schemas-does-zod-have)
- [11: How do you make a field optional?](#11-how-do-you-make-a-field-optional)
- [12: How do you allow a value to be null?](#12-how-do-you-allow-a-value-to-be-null)
- [13: What does z.nullish mean?](#13-what-does-znullish-mean)
- [14: How do you define an array schema?](#14-how-do-you-define-an-array-schema)
- [15: How do you limit the length of a string or the size of an array?](#15-how-do-you-limit-the-length-of-a-string-or-the-size-of-an-array)
- [16: How do you validate an email address in Zod 4?](#16-how-do-you-validate-an-email-address-in-zod-4)
- [17: How do you validate a URL?](#17-how-do-you-validate-a-url)
- [18: How do you validate a UUID?](#18-how-do-you-validate-a-uuid)
- [19: How do you define a fixed set of allowed strings?](#19-how-do-you-define-a-fixed-set-of-allowed-strings)
- [20: What is z.literal used for?](#20-what-is-zliteral-used-for)
- [21: How do you set a default value for a field?](#21-how-do-you-set-a-default-value-for-a-field)
- [22: How do you accept only whole numbers?](#22-how-do-you-accept-only-whole-numbers)
- [23: How do you accept a value that can be one of several types?](#23-how-do-you-accept-a-value-that-can-be-one-of-several-types)
- [24: What does z.record do?](#24-what-does-zrecord-do)
- [25: What does z.tuple do?](#25-what-does-ztuple-do)
- [26: How do you accept a Date object?](#26-how-do-you-accept-a-date-object)
- [27: What is the difference between z.any and z.unknown?](#27-what-is-the-difference-between-zany-and-zunknown)
- [28: How do you set a custom error message?](#28-how-do-you-set-a-custom-error-message)
- [29: What happens to extra keys in an object?](#29-what-happens-to-extra-keys-in-an-object)
- [30: What is z.strictObject?](#30-what-is-zstrictobject)
- [31: What is z.looseObject?](#31-what-is-zlooseobject)
- [32: What do the fields of a safeParse result hold?](#32-what-do-the-fields-of-a-safeparse-result-hold)
- [33: What does z.infer give for an optional field?](#33-what-does-zinfer-give-for-an-optional-field)
- [34: How do you add fields to an existing object schema?](#34-how-do-you-add-fields-to-an-existing-object-schema)
- [35: How do you pick or omit fields from an object schema?](#35-how-do-you-pick-or-omit-fields-from-an-object-schema)
- [36: How do you make every field optional?](#36-how-do-you-make-every-field-optional)
- [37: What is the difference between the input and output type of a schema?](#37-what-is-the-difference-between-the-input-and-output-type-of-a-schema)
- [38: What does .trim() do on a string schema?](#38-what-does-trim-do-on-a-string-schema)
- [39: How do you check that a number is positive?](#39-how-do-you-check-that-a-number-is-positive)
- [40: How is z.object different from z.record?](#40-how-is-zobject-different-from-zrecord)
- [41: Can Zod run in the browser?](#41-can-zod-run-in-the-browser)
- [42: How does z.coerce work?](#42-how-does-zcoerce-work)
- [43: What does parse throw when the value is invalid?](#43-what-does-parse-throw-when-the-value-is-invalid)
- [44: How do you validate a request body in Express?](#44-how-do-you-validate-a-request-body-in-express)
- [45: What is the difference between a schema check and a check on the output?](#45-what-is-the-difference-between-a-schema-check-and-a-check-on-the-output)
- [46: What does z.boolean accept?](#46-what-does-zboolean-accept)
- [47: How do you validate an ISO 8601 date-time string?](#47-how-do-you-validate-an-iso-8601-date-time-string)
- [48: How do you reuse a schema in several files?](#48-how-do-you-reuse-a-schema-in-several-files)
- [49: What does z.never mean?](#49-what-does-znever-mean)
- [50: What is the basic workflow when you add Zod to a feature?](#50-what-is-the-basic-workflow-when-you-add-zod-to-a-feature)

### Moderate Questions (51-100)

- [51: How do you add a custom rule with refine?](#51-how-do-you-add-a-custom-rule-with-refine)
- [52: How do you add several issues from one check?](#52-how-do-you-add-several-issues-from-one-check)
- [53: What is the difference between refine and transform?](#53-what-is-the-difference-between-refine-and-transform)
- [54: How do you normalize a string during parsing?](#54-how-do-you-normalize-a-string-during-parsing)
- [55: What does .pipe do?](#55-what-does-pipe-do)
- [56: What is z.preprocess used for?](#56-what-is-zpreprocess-used-for)
- [57: What is a discriminated union?](#57-what-is-a-discriminated-union)
- [58: Why use a discriminated union instead of a plain union?](#58-why-use-a-discriminated-union-instead-of-a-plain-union)
- [59: How do you write a password with several rules?](#59-how-do-you-write-a-password-with-several-rules)
- [60: How do you run an async check, such as a database lookup?](#60-how-do-you-run-an-async-check-such-as-a-database-lookup)
- [61: How do you validate environment variables in Node.js?](#61-how-do-you-validate-environment-variables-in-nodejs)
- [62: How do you validate query string parameters?](#62-how-do-you-validate-query-string-parameters)
- [63: What is the difference between optional and default?](#63-what-is-the-difference-between-optional-and-default)
- [64: What does .prefault do?](#64-what-does-prefault-do)
- [65: What does z.catch do?](#65-what-does-zcatch-do)
- [66: How do you turn errors into a simple object for a form?](#66-how-do-you-turn-errors-into-a-simple-object-for-a-form)
- [67: How do you format errors for nested data?](#67-how-do-you-format-errors-for-nested-data)
- [68: How do you print readable errors to the console?](#68-how-do-you-print-readable-errors-to-the-console)
- [69: How do you return validation errors from an API?](#69-how-do-you-return-validation-errors-from-an-api)
- [70: How do you change the default messages for the whole app?](#70-how-do-you-change-the-default-messages-for-the-whole-app)
- [71: How do you use the built-in translations?](#71-how-do-you-use-the-built-in-translations)
- [72: How do you share a schema between create and update endpoints?](#72-how-do-you-share-a-schema-between-create-and-update-endpoints)
- [73: How do you validate an array of objects?](#73-how-do-you-validate-an-array-of-objects)
- [74: How do you check a file upload?](#74-how-do-you-check-a-file-upload)
- [75: How do you check that two fields match, such as password and confirm?](#75-how-do-you-check-that-two-fields-match-such-as-password-and-confirm)
- [76: How do you make one field required only when another field has a certain value?](#76-how-do-you-make-one-field-required-only-when-another-field-has-a-certain-value)
- [77: How do you use the when option in refine?](#77-how-do-you-use-the-when-option-in-refine)
- [78: How do you stop a check after the first failure?](#78-how-do-you-stop-a-check-after-the-first-failure)
- [79: How do you validate a JSON string?](#79-how-do-you-validate-a-json-string)
- [80: What is a branded type and how do you create one in Zod?](#80-what-is-a-branded-type-and-how-do-you-create-one-in-zod)
- [81: How do you use z.stringbool for flags?](#81-how-do-you-use-zstringbool-for-flags)
- [82: How do you combine two object schemas?](#82-how-do-you-combine-two-object-schemas)
- [83: How do you write a recursive schema, such as a tree of categories?](#83-how-do-you-write-a-recursive-schema-such-as-a-tree-of-categories)
- [84: How do you point an error at a nested field?](#84-how-do-you-point-an-error-at-a-nested-field)
- [85: How do you use a function for the error message?](#85-how-do-you-use-a-function-for-the-error-message)
- [86: How do you mark a value as read-only in the output type?](#86-how-do-you-mark-a-value-as-read-only-in-the-output-type)
- [87: How do you use a template literal schema?](#87-how-do-you-use-a-template-literal-schema)
- [88: How do you guard the arguments of a function with Zod?](#88-how-do-you-guard-the-arguments-of-a-function-with-zod)
- [89: How do you check that a date range is valid?](#89-how-do-you-check-that-a-date-range-is-valid)
- [90: How do you turn a Zod schema into JSON Schema?](#90-how-do-you-turn-a-zod-schema-into-json-schema)
- [91: How do you add a description that shows up in the JSON Schema?](#91-how-do-you-add-a-description-that-shows-up-in-the-json-schema)
- [92: How do you handle a query parameter that can repeat?](#92-how-do-you-handle-a-query-parameter-that-can-repeat)
- [93: How do you use Zod with React Hook Form?](#93-how-do-you-use-zod-with-react-hook-form)
- [94: How do you write tests for a schema?](#94-how-do-you-write-tests-for-a-schema)
- [95: Should you use the output of parse or the original object?](#95-should-you-use-the-output-of-parse-or-the-original-object)
- [96: How do you handle unexpected keys in a request body?](#96-how-do-you-handle-unexpected-keys-in-a-request-body)
- [97: How do you treat empty strings from a form as missing values?](#97-how-do-you-treat-empty-strings-from-a-form-as-missing-values)
- [98: How do you accept either one item or a list of items?](#98-how-do-you-accept-either-one-item-or-a-list-of-items)
- [99: How do you accept a number or a numeric string?](#99-how-do-you-accept-a-number-or-a-numeric-string)
- [100: How do you handle a value that can be a string or a Date?](#100-how-do-you-handle-a-value-that-can-be-a-string-or-a-date)

### Advanced Questions (101-150)

- [101: What changed in the internals of Zod 4 compared with Zod 3?](#101-what-changed-in-the-internals-of-zod-4-compared-with-zod-3)
- [102: What is zod/mini and when would you pick it?](#102-what-is-zodmini-and-when-would-you-pick-it)
- [103: How does the .check() method work in Zod 4?](#103-how-does-the-check-method-work-in-zod-4)
- [104: In what order does Zod pick an error message?](#104-in-what-order-does-zod-pick-an-error-message)
- [105: How does abort change the way checks run?](#105-how-does-abort-change-the-way-checks-run)
- [106: What does the difference between transform and pipe mean for the output type?](#106-what-does-the-difference-between-transform-and-pipe-mean-for-the-output-type)
- [107: How do .default and .prefault differ in Zod 4?](#107-how-do-default-and-prefault-differ-in-zod-4)
- [108: How do defaults behave inside optional object fields in Zod 4?](#108-how-do-defaults-behave-inside-optional-object-fields-in-zod-4)
- [109: What changed for z.coerce in Zod 4?](#109-what-changed-for-zcoerce-in-zod-4)
- [110: What is z.codec and when would you use it?](#110-what-is-zcodec-and-when-would-you-use-it)
- [111: How do you migrate a project from Zod 3 to Zod 4?](#111-how-do-you-migrate-a-project-from-zod-3-to-zod-4)
- [112: Why do some Zod 3 methods still work in Zod 4?](#112-why-do-some-zod-3-methods-still-work-in-zod-4)
- [113: How do you keep client and server validation in sync?](#113-how-do-you-keep-client-and-server-validation-in-sync)
- [114: What are the performance pitfalls in large schemas?](#114-what-are-the-performance-pitfalls-in-large-schemas)
- [115: How does z.intersection handle keys that appear on both sides?](#115-how-does-zintersection-handle-keys-that-appear-on-both-sides)
- [116: How do you map Zod issues to an RFC 9457 problem response?](#116-how-do-you-map-zod-issues-to-an-rfc-9457-problem-response)
- [117: What should you avoid putting in validation error responses?](#117-what-should-you-avoid-putting-in-validation-error-responses)
- [118: How do you handle a schema for a PATCH request safely?](#118-how-do-you-handle-a-schema-for-a-patch-request-safely)
- [119: How do you prevent mass assignment with Zod?](#119-how-do-you-prevent-mass-assignment-with-zod)
- [120: What is the risk of z.looseObject with Object.assign?](#120-what-is-the-risk-of-zlooseobject-with-objectassign)
- [121: How do you prevent ReDoS in a regex check?](#121-how-do-you-prevent-redos-in-a-regex-check)
- [122: Why does a schema with an async check need parseAsync?](#122-why-does-a-schema-with-an-async-check-need-parseasync)
- [123: How do you validate a large array without slowing the server?](#123-how-do-you-validate-a-large-array-without-slowing-the-server)
- [124: How do you generate OpenAPI docs from Zod schemas?](#124-how-do-you-generate-openapi-docs-from-zod-schemas)
- [125: What does the io option do in z.toJSONSchema?](#125-what-does-the-io-option-do-in-ztojsonschema)
- [126: How do you version an API schema?](#126-how-do-you-version-an-api-schema)
- [127: How do you handle a schema that has different behavior per environment?](#127-how-do-you-handle-a-schema-that-has-different-behavior-per-environment)
- [128: How do you localize error messages for each request?](#128-how-do-you-localize-error-messages-for-each-request)
- [129: How do you test that a schema rejects bad input and keeps good input?](#129-how-do-you-test-that-a-schema-rejects-bad-input-and-keeps-good-input)
- [130: What is the danger of z.any in a shared schema?](#130-what-is-the-danger-of-zany-in-a-shared-schema)
- [131: How do you validate data read back from a database?](#131-how-do-you-validate-data-read-back-from-a-database)
- [132: How do you handle money values in Zod?](#132-how-do-you-handle-money-values-in-zod)
- [133: How do you handle time zones in validated timestamps?](#133-how-do-you-handle-time-zones-in-validated-timestamps)
- [134: How does Zod compare with Joi, Yup, Valibot and Ajv?](#134-how-does-zod-compare-with-joi-yup-valibot-and-ajv)
- [135: Why do you still need runtime validation when you use TypeScript?](#135-why-do-you-still-need-runtime-validation-when-you-use-typescript)
- [136: How does a discriminated union help performance?](#136-how-does-a-discriminated-union-help-performance)
- [137: What steps help you debug a schema that always fails?](#137-what-steps-help-you-debug-a-schema-that-always-fails)
- [138: How do you handle a field that comes from a third-party API with inconsistent types?](#138-how-do-you-handle-a-field-that-comes-from-a-third-party-api-with-inconsistent-types)
- [139: How do you reuse error messages across many schemas?](#139-how-do-you-reuse-error-messages-across-many-schemas)
- [140: How do you structure schemas in a large project?](#140-how-do-you-structure-schemas-in-a-large-project)
- [141: How do you review a pull request that changes a Zod schema?](#141-how-do-you-review-a-pull-request-that-changes-a-zod-schema)
- [142: What is the risk of a transform that throws?](#142-what-is-the-risk-of-a-transform-that-throws)
- [143: How do you keep a schema from becoming a security hole in a file upload?](#143-how-do-you-keep-a-schema-from-becoming-a-security-hole-in-a-file-upload)
- [144: How do you handle optional fields that the client sends as null?](#144-how-do-you-handle-optional-fields-that-the-client-sends-as-null)
- [145: Scenario: an API accepts a user's age as a string, but some clients send a number. How do you design the schema?](#145-scenario-an-api-accepts-a-users-age-as-a-string-but-some-clients-send-a-number-how-do-you-design-the-schema)
- [146: Scenario: a PATCH endpoint must allow changing a user's email, but only after a verification step. How do you model that?](#146-scenario-a-patch-endpoint-must-allow-changing-a-users-email-but-only-after-a-verification-step-how-do-you-model-that)
- [147: Scenario: a webhook sends events with a type field and different payloads. How do you validate it?](#147-scenario-a-webhook-sends-events-with-a-type-field-and-different-payloads-how-do-you-validate-it)
- [148: Scenario: a team wants Zod to run on every request, and the API is slow. What do you check first?](#148-scenario-a-team-wants-zod-to-run-on-every-request-and-the-api-is-slow-what-do-you-check-first)
- [149: Scenario: a form library shows the wrong error for a nested field. How do you find the cause?](#149-scenario-a-form-library-shows-the-wrong-error-for-a-nested-field-how-do-you-find-the-cause)
- [150: Scenario: you must add a required field to a schema that already has live data. How do you roll it out?](#150-scenario-you-must-add-a-required-field-to-a-schema-that-already-has-live-data-how-do-you-roll-it-out)

---

# Easy Questions (1-50)

## 1: What is Zod?

Zod is a TypeScript-first schema validation library. You describe the shape of your data once as a schema, then use that schema to check values at runtime. It works in Node.js, the browser, and Deno or Bun. Zod has no dependencies of its own.

## 2: Why would you use Zod in a Node.js project?

TypeScript types disappear when the code runs, so they can't check data from a request body, a config file, or a database call. Zod checks the data while the program runs and gives you a typed result. This means one schema can serve as both the validator and the source of your TypeScript type.

## 3: How do you install Zod and import it?

Install it with npm:

```bash
npm install zod
```

Then import it. The namespace import is the style used in the official docs:

```js
import * as z from "zod";
```

Named imports such as `import { z } from "zod"` also work.

## 4: What is a schema in Zod?

A schema is an object that knows how to check a value and what type that value should have. Schemas are built with functions like `z.string()`, `z.number()` and `z.object()`. You can combine them to describe nested data.

## 5: How do you define an object schema?

Pass an object whose keys are field names and whose values are schemas:

```js
import * as z from "zod";

const User = z.object({
  name: z.string(),
  age: z.number(),
});
```

## 6: How do you check a value against a schema?

Call `parse` or `safeParse` on the schema. `parse` returns the valid data, or throws a `ZodError` when the value is wrong. `safeParse` never throws. It returns an object you check with `success`.

```js
const result = User.safeParse({ name: "Ada", age: 36 });
if (result.success) {
  console.log(result.data.name);
} else {
  console.log(result.error.issues);
}
```

## 7: What is the difference between parse and safeParse?

Both run the same checks. `parse` throws a `ZodError` when the input is invalid, so you need a `try/catch` or the error bubbles up. `safeParse` returns `{ success: true, data }` or `{ success: false, error }`. Use `safeParse` at boundaries, such as request handlers, where you want to send a clean response instead of throwing.

## 8: What does a ZodError contain?

A `ZodError` has an `issues` array. Each issue has a `code` (for example `invalid_type`), a `path` that points to the field that failed, and a `message`. A single parse can report many issues, because Zod checks every field and collects the failures.

## 9: How do you get a TypeScript type from a schema?

Use `z.infer` with `typeof` on the schema. This gives you the output type, so you don't have to write the type by hand twice.

```ts
import * as z from "zod";

const User = z.object({ name: z.string(), age: z.number() });
type User = z.infer<typeof User>;
// { name: string; age: number }
```

## 10: Which primitive schemas does Zod have?

The common ones are `z.string()`, `z.number()`, `z.boolean()`, `z.bigint()` and `z.date()`. Each one accepts only its own type. Zod 4 does not coerce values by default, so `z.number()` rejects the string `"42"`.

## 11: How do you make a field optional?

Call `.optional()` on the schema, or wrap it with `z.optional()`. An optional field may be missing or `undefined`. In the inferred type it becomes a property that may be `undefined`.

```js
const Profile = z.object({
  nickname: z.string().optional(),
});
```

## 12: How do you allow a value to be null?

Call `.nullable()`. The field then accepts the schema's type or `null`.

```js
const Address = z.object({
  line2: z.string().nullable(),
});
```

## 13: What does z.nullish mean?

`z.nullish()` accepts `null` or `undefined`. It is a shortcut for `.nullable().optional()`.

## 14: How do you define an array schema?

Pass the item schema to `z.array()`:

```js
const Tags = z.array(z.string());

Tags.parse(["node", "zod"]); // ok
Tags.parse(["node", 3]); // throws a ZodError
```

## 15: How do you limit the length of a string or the size of an array?

Use `.min()` and `.max()`. They work for strings and arrays alike.

```js
const Username = z.string().min(3).max(20);
const Tags = z.array(z.string()).max(5);
```

## 16: How do you validate an email address in Zod 4?

Use the top-level function `z.email()`:

```js
const Email = z.email();

Email.safeParse("ada@example.com").success; // true
```

In Zod 3 you wrote `z.string().email()`. That form still works in Zod 4, but it is deprecated.

## 17: How do you validate a URL?

Use `z.url()`. It checks that the string is a valid URL.

```js
const Website = z.url();

Website.parse("https://nodejs.org"); // ok
```

## 18: How do you validate a UUID?

Use `z.uuid()`. In Zod 4 it follows the strict RFC 9562 format. If you need a looser check that accepts any UUID-shaped value, use `z.guid()`.

```js
const Id = z.uuid();
```

## 19: How do you define a fixed set of allowed strings?

Use `z.enum()` with an array of strings:

```js
const Role = z.enum(["admin", "editor", "viewer"]);

Role.parse("editor"); // ok
Role.parse("owner"); // throws
```

You can also pass a TypeScript enum object, but a string array is usually simpler.

## 20: What is z.literal used for?

`z.literal()` accepts one exact value. Use it for fixed values, such as a `type` field that always says `"card"`. Combine several literals with `z.union()` when you need more than one allowed value.

```js
const Status = z.literal("active");
```

## 21: How do you set a default value for a field?

Call `.default()` with the value to use when the input is `undefined`.

```js
const Settings = z.object({
  theme: z.string().default("light"),
});

Settings.parse({}); // { theme: "light" }
```

## 22: How do you accept only whole numbers?

Use `z.int()` in Zod 4. It accepts only integers in the safe integer range. In Zod 3, the same check was `z.number().int()`, which also works in Zod 4.

```js
const Age = z.int().min(0).max(130);
```

## 23: How do you accept a value that can be one of several types?

Use `z.union()` with an array of schemas:

```js
const Id = z.union([z.string(), z.number()]);

Id.parse("abc"); // ok
Id.parse(42); // ok
```

## 24: What does z.record do?

`z.record(keySchema, valueSchema)` describes an object used as a dictionary, where every key and every value follows a rule. In Zod 4 you must pass both arguments.

```js
const Scores = z.record(z.string(), z.number());

Scores.parse({ ada: 10, grace: 12 }); // ok
```

## 25: What does z.tuple do?

A tuple is a fixed-length array where each position has its own schema. It is useful for pairs and similar shapes.

```js
const Point = z.tuple([z.number(), z.number()]);

Point.parse([10, 20]); // ok
Point.parse([10]); // throws, too short
```

## 26: How do you accept a Date object?

Use `z.date()`. It accepts only real `Date` objects. Values from JSON arrive as strings, so you need either a string schema with a date format or `z.coerce.date()`, which turns the input into a `Date` first.

```js
const Birthday = z.coerce.date();

Birthday.parse("1990-05-01").getFullYear(); // 1990
```

## 27: What is the difference between z.any and z.unknown?

Both accept any value. `z.any()` makes the type `any` in TypeScript, so the type checker stops helping you. `z.unknown()` gives the type `unknown`, which forces you to check the value before using it. Prefer `z.unknown()` when you only need to pass a value through and check it later.

## 28: How do you set a custom error message?

Pass an `error` option. You can put it on the schema itself, or on a single check such as `min`:

```js
const Name = z
  .string({ error: "Name must be text" })
  .min(2, { error: "Name is too short" });
```

Zod 3 used `message`, `invalid_type_error` and `required_error` for this. Zod 4 replaced them with `error`. The `message` option still works, but it is deprecated.

## 29: What happens to extra keys in an object?

By default `z.object()` removes keys that are not in the schema. The parsed result contains only the known fields. The input object itself is not changed.

```js
const User = z.object({ name: z.string() });

User.parse({ name: "Ada", role: "admin" }); // { name: "Ada" }
```

## 30: What is z.strictObject?

`z.strictObject()` rejects any key that is not in the schema. It returns an error instead of removing the extra key. Use it when unexpected fields should be treated as a mistake.

```js
const Login = z.strictObject({
  email: z.email(),
  password: z.string(),
});
```

## 31: What is z.looseObject?

`z.looseObject()` keeps unknown keys and passes them through to the output. The known fields are still checked. In Zod 3 this behavior came from `.passthrough()`, which is deprecated in Zod 4.

## 32: What do the fields of a safeParse result hold?

When the check passes, `result.success` is `true` and `result.data` holds the parsed value. When it fails, `result.success` is `false` and `result.error` holds the `ZodError`. Always check `success` before you read `data`, because TypeScript uses that check to narrow the type.

## 33: What does z.infer give for an optional field?

The inferred property is marked optional, so the key may be missing. The value type is the schema type plus `undefined`.

```ts
const Profile = z.object({ bio: z.string().optional() });
type Profile = z.infer<typeof Profile>;
// { bio?: string | undefined }
```

## 34: How do you add fields to an existing object schema?

Use `.extend()`. It returns a new schema and leaves the original alone.

```js
const Base = z.object({ id: z.uuid(), name: z.string() });

const Admin = Base.extend({
  role: z.literal("admin"),
});
```

## 35: How do you pick or omit fields from an object schema?

Use `.pick()` to keep only some fields, and `.omit()` to remove some fields. Both take an object whose keys are the field names set to `true`.

```js
const User = z.object({
  id: z.uuid(),
  name: z.string(),
  password: z.string(),
});

const PublicUser = User.pick({ id: true, name: true });
const NewUser = User.omit({ id: true });
```

## 36: How do you make every field optional?

Call `.partial()` with no arguments. It returns a copy of the object where all fields are optional. This is handy for PATCH endpoints, where the client sends only the fields that changed.

## 37: What is the difference between the input and output type of a schema?

The input type describes what the schema accepts. The output type describes what it returns after defaults, transforms and coercion run. They are often the same, but they differ when you use `.default()`, `z.coerce`, or `.transform()`. Use `z.input<typeof Schema>` and `z.infer<typeof Schema>` (the output) to see each one.

## 38: What does .trim() do on a string schema?

`.trim()` removes whitespace from both ends of the string before the other checks run. The trimmed value is the one that ends up in the parsed result.

```js
const Title = z.string().trim().min(1);

Title.parse("  hello  "); // "hello"
```

## 39: How do you check that a number is positive?

Use `.positive()` or `.nonnegative()` on a number schema. `.min(0)` also works for a non-negative check.

```js
const Price = z.number().positive();
```

## 40: How is z.object different from z.record?

`z.object()` describes an object with a fixed list of known keys. `z.record()` describes an object with any keys, where each key and value follow a rule. Use `z.object()` for a user profile, and `z.record()` for something like a map of feature flags keyed by name.

## 41: Can Zod run in the browser?

Yes. Zod is plain JavaScript with no Node.js-only APIs, so the same schemas can run in the browser, in a Node.js server, and in edge runtimes. That is one of the main reasons teams share schemas between the front end and the back end.

## 42: How does z.coerce work?

`z.coerce` converts the input to a type before it checks it. `z.coerce.number()` calls `Number()` on the value. This is useful for query strings and environment variables, where every value starts as a string.

```js
const Page = z.coerce.number().int().min(1);

Page.parse("3"); // 3
```

## 43: What does parse throw when the value is invalid?

It throws a `ZodError`. You can check the type with `instanceof` and read its `issues`.

```js
try {
  User.parse({ name: 42 });
} catch (err) {
  if (err instanceof z.ZodError) {
    console.log(err.issues);
  }
}
```

## 44: How do you validate a request body in Express?

Parse the body inside a small middleware or the handler itself. Use `safeParse` so you can return a `400` response with the errors.

```js
import express from "express";
import * as z from "zod";

const CreateUser = z.object({
  name: z.string().min(1),
  email: z.email(),
});

const app = express();
app.use(express.json());

app.post("/users", (req, res) => {
  const result = CreateUser.safeParse(req.body);
  if (!result.success) {
    return res.status(400).json({ error: z.flattenError(result.error) });
  }
  res.status(201).json(result.data);
});
```

## 45: What is the difference between a schema check and a check on the output?

A schema check runs on the input during parsing. Checks added later with `.transform()` run after the value changes. In most code you will check the input first and transform second, so the order of the chain decides what the transform receives.

## 46: What does z.boolean accept?

Only `true` and `false` in Zod 4. The strings `"true"` and `"false"` and the number `1` are rejected unless you use `z.coerce.boolean()` or `z.stringbool()`. Be careful with coerce, because `z.coerce.boolean()` treats any non-empty string as `true`.

## 47: How do you validate an ISO 8601 date-time string?

Use `z.iso.datetime()`. It checks the string format but returns the string, not a `Date` object. Add `z.coerce.date()` or a transform if you need a `Date`.

```js
const Timestamp = z.iso.datetime();

Timestamp.parse("2026-12-09T10:00:00Z"); // ok
```

## 48: How do you reuse a schema in several files?

Define it once in its own module and export it. Import the schema wherever you need it, and export its type too, so the types stay in sync.

```js
// schemas/user.js
import * as z from "zod";

export const User = z.object({
  name: z.string(),
  email: z.email(),
});
```

## 49: What does z.never mean?

`z.never()` accepts no value at all. It is rarely used in plain data validation. You will see it in types, for example to mark a branch that should not happen.

## 50: What is the basic workflow when you add Zod to a feature?

Define a schema for the input, validate it at the boundary with `safeParse` or `parse`, and use the inferred type for the rest of the code. Keep the schema next to the code that uses it, or in a shared module when the front end and back end both need it.

# Moderate Questions (51-100)

## 51: How do you add a custom rule with refine?

Call `.refine()` with a function that returns `true` when the value is valid. Pass an `error` option for the message, and a `path` when the error should point to a field.

```js
const Password = z
  .string()
  .min(8)
  .refine((value) => /\d/.test(value), {
    error: "Password needs at least one digit",
  });
```

## 52: How do you add several issues from one check?

Use `.superRefine()`. Its callback gets the value and a context object. Call `ctx.addIssue()` as many times as you need.

```js
const Signup = z
  .object({
    password: z.string(),
    confirm: z.string(),
  })
  .superRefine((data, ctx) => {
    if (data.password !== data.confirm) {
      ctx.addIssue({
        code: "custom",
        message: "Passwords do not match",
        path: ["confirm"],
      });
    }
  });
```

## 53: What is the difference between refine and transform?

`refine` checks the value and adds an error when the check fails. It does not change the value. `transform` changes the value and returns the new one. Use `refine` for rules, and `transform` for normalizing data such as trimming or lowercasing.

## 54: How do you normalize a string during parsing?

Add a `.transform()` after the checks. The returned value is what the caller gets.

```js
const Email = z.email().transform((value) => value.toLowerCase());

Email.parse("Ada@Example.com"); // "ada@example.com"
```

## 55: What does .pipe do?

`.pipe()` sends the output of one schema into another schema. A common use is to parse a string first and then check the result with a different schema, so the second schema sees the converted value.

```js
const NumberFromText = z
  .string()
  .transform((value) => Number(value))
  .pipe(z.number().int().min(0));

NumberFromText.parse("12"); // 12
```

## 56: What is z.preprocess used for?

`z.preprocess(fn, schema)` runs a function on the raw input before the schema checks it. It helps with inputs that need cleaning first, such as turning an empty string into `undefined`.

```js
const OptionalNumber = z.preprocess(
  (value) => (value === "" ? undefined : value),
  z.coerce.number().optional(),
);
```

## 57: What is a discriminated union?

It is a union of object schemas that share one field with a literal value. The shared field, called the discriminator, tells Zod which schema to use. Use `z.discriminatedUnion()` for it.

```js
const Payment = z.discriminatedUnion("method", [
  z.object({ method: z.literal("card"), last4: z.string().length(4) }),
  z.object({ method: z.literal("bank"), iban: z.string() }),
]);
```

## 58: Why use a discriminated union instead of a plain union?

Zod can look up the right branch by the discriminator, so it checks fewer branches. The error message also points at the failing branch, instead of listing every option as a mismatch. On a plain `z.union()`, a bad object can produce a long list of errors that is hard to read.

## 59: How do you write a password with several rules?

Chain the rules you need, and give each one its own error message. Zod collects every failing rule, unless you use `abort: true` to stop after the first problem.

```js
const Password = z
  .string()
  .min(8, { error: "At least 8 characters" })
  .regex(/[A-Z]/, { error: "Needs an uppercase letter" })
  .regex(/\d/, { error: "Needs a digit" });
```

## 60: How do you run an async check, such as a database lookup?

Write the callback as an `async` function, then call `parseAsync` or `safeParseAsync`. A sync `parse` cannot wait for the promise, so it throws if the schema contains an async check.

```js
const UniqueEmail = z.email().refine(
  async (email) => {
    const existing = await db.users.findByEmail(email);
    return existing === null;
  },
  { error: "Email is already registered" },
);

const result = await UniqueEmail.safeParseAsync("ada@example.com");
```

The `db` object in this example stands in for your own data layer.

## 61: How do you validate environment variables in Node.js?

Read `process.env` into a schema once at startup. Use `z.coerce` for numbers, and `z.stringbool()` for flags. Fail fast if a value is missing.

```js
import * as z from "zod";

const Env = z.object({
  PORT: z.coerce.number().int().default(3000),
  DATABASE_URL: z.url(),
  DEBUG: z.stringbool().default(false),
});

export const env = Env.parse(process.env);
```

## 62: How do you validate query string parameters?

Query values are always strings, so use coercion for numbers and booleans. Give defaults for optional values.

```js
const ListQuery = z.object({
  page: z.coerce.number().int().min(1).default(1),
  limit: z.coerce.number().int().max(100).default(20),
});

const query = ListQuery.parse(req.query);
```

## 63: What is the difference between optional and default?

`optional()` allows the value to be missing, and the result stays `undefined`. `default()` fills in a value when the input is `undefined`, so the result always has a value. Use `default()` when your code always needs something to use.

## 64: What does .prefault do?

In Zod 4, `.default()` returns the default as-is and skips the schema checks. `.prefault()` runs the default through the schema, the way Zod 3 `.default()` did. Use it when the default needs parsing or transforming.

```js
const Trimmed = z.string().trim().prefault("  tuna  ");

Trimmed.parse(undefined); // "tuna"
```

## 65: What does z.catch do?

`.catch()` returns a fallback value when parsing fails, instead of returning an error. It hides the problem, so use it carefully, for example for a non-critical display setting.

```js
const Theme = z.enum(["light", "dark"]).catch("light");

Theme.parse("blue"); // "light"
```

## 66: How do you turn errors into a simple object for a form?

Use `z.flattenError()`. It returns `formErrors` for errors on the whole form and `fieldErrors` with one array of messages per top-level field.

```js
const result = Signup.safeParse(formValues);
if (!result.success) {
  const { fieldErrors } = z.flattenError(result.error);
  // fieldErrors.email => ["Invalid email address"]
}
```

## 67: How do you format errors for nested data?

Use `z.treeifyError()`. It returns a tree that matches your data, with `errors` at each level, `properties` for object fields and `items` for array entries. This is useful when the form has nested objects or lists.

```js
const tree = z.treeifyError(result.error);
tree.properties?.address?.properties?.zip?.errors;
```

## 68: How do you print readable errors to the console?

Use `z.prettifyError()`. It returns one string with each problem on its own line, followed by the path. It is good for logs and command-line tools, not for API responses.

```js
console.error(z.prettifyError(result.error));
```

## 69: How do you return validation errors from an API?

Respond with `400` and a body that uses a stable shape. Use `flattenError` for simple forms or `treeifyError` for nested payloads, and avoid sending raw `ZodError` objects, which contain internal details.

## 70: How do you change the default messages for the whole app?

Use `z.config()` with a `customError` function. It runs for every issue that has no message of its own. Schema-level and per-check messages still win.

```js
z.config({
  customError: (issue) => {
    if (issue.code === "invalid_type") {
      return "This field has the wrong type";
    }
    return undefined;
  },
});
```

## 71: How do you use the built-in translations?

Import a locale from `zod/locales` and pass it to `z.config()`:

```js
import * as z from "zod";
import { en } from "zod/locales";

z.config(en());
```

Other locales are available from the same path.

## 72: How do you share a schema between create and update endpoints?

Define the base object once, then derive the other shapes. Use `.omit()` to remove server-set fields like `id`, and `.partial()` for updates where every field is optional.

```js
const Post = z.object({
  id: z.uuid(),
  title: z.string().min(1),
  body: z.string(),
});

const CreatePost = Post.omit({ id: true });
const UpdatePost = CreatePost.partial();
```

## 73: How do you validate an array of objects?

Pass the object schema to `z.array()`. Zod checks each item and reports the index in the error path.

```js
const Cart = z.object({
  items: z
    .array(
      z.object({
        sku: z.string(),
        qty: z.int().min(1),
      }),
    )
    .min(1),
});
```

## 74: How do you check a file upload?

Use `z.file()` and chain `.min()`, `.max()` and `.mime()`. The file size limits are in bytes. Check the type on the server too, because the browser value can be changed.

```js
const Avatar = z
  .file()
  .max(2 * 1024 * 1024)
  .mime(["image/png", "image/jpeg"]);
```

## 75: How do you check that two fields match, such as password and confirm?

Use `.refine()` or `.superRefine()` on the object, not on one field. Set `path` so the error appears on the field that the user needs to fix.

```js
const Signup = z
  .object({
    password: z.string().min(8),
    confirm: z.string(),
  })
  .refine((data) => data.password === data.confirm, {
    error: "Passwords must match",
    path: ["confirm"],
  });
```

## 76: How do you make one field required only when another field has a certain value?

Use `.superRefine()` on the object and add an issue when the condition fails. For a few known cases, a discriminated union is clearer, because each branch lists its own fields.

## 77: How do you use the when option in refine?

The `when` option lets you decide whether a refinement runs for a given input. It is useful when a check only makes sense if an earlier check passed. Keep the logic simple, because a long `when` function is harder to follow than a `superRefine`.

## 78: How do you stop a check after the first failure?

Set `abort: true` in the refine options. Zod then stops running later checks on that path, which avoids confusing follow-up errors, such as a regex error on a value that is already too short.

## 79: How do you validate a JSON string?

Parse the string with `JSON.parse` inside a `transform`, then pass the result to a `pipe` with your object schema. `JSON.parse` throws on bad input, so catch it and add an issue. The `z.json()` schema is another option when you want Zod to handle the parsing.

## 80: What is a branded type and how do you create one in Zod?

A branded type is a value with a TypeScript-only tag, so a `UserId` can't be used where a plain `string` for an order ID is expected. Call `.brand()` with a name. The brand exists only in the types, and it does not change the runtime value.

```ts
const UserId = z.uuid().brand<"UserId">();
type UserId = z.infer<typeof UserId>;
```

## 81: How do you use z.stringbool for flags?

`z.stringbool()` turns common string values, such as `"true"`, `"false"`, `"yes"` and `"no"`, into booleans. It is a good fit for environment variables and query strings. Check the options in the official docs if you need custom truthy or falsy values.

## 82: How do you combine two object schemas?

For two plain objects, use `.extend()` or spread the shapes. For a real intersection, use `z.intersection()`. In Zod 4, merge conflicts throw a plain `Error`, not a `ZodError`, so avoid intersections where both sides define the same key with different rules.

## 83: How do you write a recursive schema, such as a tree of categories?

Use `z.lazy()` so the schema can refer to itself. The schema is only read when it is parsed, so the reference works.

```js
const Category = z.object({
  name: z.string(),
  children: z.lazy(() => z.array(Category)),
});
```

## 84: How do you point an error at a nested field?

Pass a `path` option to `refine`, or use `ctx.addIssue` with a `path` array in `superRefine`. The path follows the same rules as the field names in the data.

## 85: How do you use a function for the error message?

Pass a function as `error`. It receives an issue object, and you can read `iss.code` and `iss.input` to pick the message.

```js
const Age = z.number({
  error: (iss) =>
    iss.input === undefined ? "Age is required" : "Age must be a number",
});
```

## 86: How do you mark a value as read-only in the output type?

Call `.readonly()` on the schema. The parsed value and its inferred type are marked as read-only, so code that uses the result can't change it by mistake. It does not freeze the object at runtime.

## 87: How do you use a template literal schema?

`z.templateLiteral()` checks strings that follow a pattern made of fixed text and other schemas.

```js
const OrderId = z.templateLiteral(["ord_", z.number().int()]);

OrderId.parse("ord_42"); // ok
```

## 88: How do you guard the arguments of a function with Zod?

Use `z.function()` with `input` and `output` options, then call `.implement()` on it. The returned function checks its arguments and its return value every time it runs.

```js
const add = z
  .function({
    input: [z.number(), z.number()],
    output: z.number(),
  })
  .implement((a, b) => a + b);
```

## 89: How do you check that a date range is valid?

Use `superRefine` or `refine` on the object that holds both dates. Compare the values there, and set `path` to the end date when the range is wrong.

```js
const Range = z
  .object({
    start: z.coerce.date(),
    end: z.coerce.date(),
  })
  .refine((range) => range.start <= range.end, {
    error: "End must be after start",
    path: ["end"],
  });
```

## 90: How do you turn a Zod schema into JSON Schema?

Use `z.toJSONSchema()`. It returns a plain object that you can give to documentation tools or other validators.

```js
const User = z.object({ name: z.string(), age: z.number() });

const jsonSchema = z.toJSONSchema(User);
```

## 91: How do you add a description that shows up in the JSON Schema?

Call `.meta()` with `title` or `description`. The metadata is stored with the schema, and `z.toJSONSchema()` includes it in the output.

```js
const Email = z.email().meta({
  title: "Email address",
  description: "Used for login and notifications",
});
```

## 92: How do you handle a query parameter that can repeat?

Express gives you a string when the parameter appears once, and an array when it appears more than once. Use `z.preprocess` to wrap a single string in an array before `z.array()` checks it.

```js
const Tags = z.preprocess(
  (value) => (typeof value === "string" ? [value] : value),
  z.array(z.string()),
);
```

## 93: How do you use Zod with React Hook Form?

Install the resolver package `@hookform/resolvers`, then pass `zodResolver(schema)` to `useForm`. The form library then runs your schema on submit and shows the messages on each field. Check the resolver docs for the version that matches your Zod release.

## 94: How do you write tests for a schema?

Call `safeParse` with valid and invalid inputs, then check `success` and the issue paths. Node.js has a built-in test runner, so you don't need another package.

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import * as z from "zod";

const Email = z.email();

test("rejects a missing @", () => {
  assert.equal(Email.safeParse("ada.example.com").success, false);
});
```

## 95: Should you use the output of parse or the original object?

Use the output of `parse` or `safeParse`. It contains the defaults, the transforms and the trimmed values, and it has only the keys the schema knows about by default. The original object still has the raw input, which may include values you did not expect.

## 96: How do you handle unexpected keys in a request body?

Pick the behavior on purpose. Use `z.strictObject()` to reject unknown keys with an error, or the default object to strip them silently. Stripping is fine for most APIs. Rejecting helps when a client sends a typo in a field name.

## 97: How do you treat empty strings from a form as missing values?

Use `z.preprocess` to turn `""` into `undefined`, then add `.optional()` or `.default()`. Without this step, an empty input can pass a `.optional()` check but still fail a `.min(1)` rule.

## 98: How do you accept either one item or a list of items?

Use a union of the item schema and an array of the item schema, then `transform` the result into an array. The caller then always gets an array.

```js
const Recipients = z
  .union([z.email(), z.array(z.email())])
  .transform((value) => (Array.isArray(value) ? value : [value]));
```

## 99: How do you accept a number or a numeric string?

Use `z.union()` with `z.number()` and `z.string().regex()`, then `transform` the result into a number. If the input always arrives as text, `z.coerce.number()` is simpler.

## 100: How do you handle a value that can be a string or a Date?

Use `z.union([z.iso.datetime(), z.date()])` and then `transform` both branches into one `Date`. This keeps the code that reads the value simple, because it only has one type to handle.

# Advanced Questions (101-150)

## 101: What changed in the internals of Zod 4 compared with Zod 3?

Zod 4 was rewritten to be smaller and faster, and it moved its core into a separate layer that other libraries build on. Schema internals now live under `._zod`, and the old `._def` property moved there too. Application code rarely touches these internals, but libraries that wrap Zod do.

## 102: What is zod/mini and when would you pick it?

`zod/mini` is a tree-shakable build of Zod with a functional API. You write `z.optional(z.string())` instead of `z.string().optional()`, and you add checks through `.check()`. It makes sense for browser bundles where every kilobyte matters. The trade-off is that autocomplete is less helpful, and the default English messages need to be loaded by hand.

## 103: How does the .check() method work in Zod 4?

`.check()` takes one or more check functions, such as `z.minLength()`, `z.maxLength()` and `z.refine()`. The full Zod build also offers these as chained methods. `.check()` is the lower-level form, and `zod/mini` uses it for everything. You can also write a custom check function there when a built-in does not fit.

## 104: In what order does Zod pick an error message?

A message set on the schema itself wins over one passed to `parse` in the options. The Zod 4 changelog gives this precedence as an example: a schema-level `error` beats a contextual error map given to `.parse()`. The global `z.config()` message is the fallback, and a custom error function can return `undefined` to pass the decision to the next level.

## 105: How does abort change the way checks run?

By default, Zod keeps running checks after one fails, so it can report several problems at once. `abort: true` on a check stops the checks on that path after it fails. Use it when the later checks would fail for the same reason, or when they could throw or do expensive work on a bad value.

## 106: What does the difference between transform and pipe mean for the output type?

A `.transform()` changes the output type, and the inferred type follows the function's return type. A `.pipe()` sends the output of one schema into another, so the final output type comes from the last schema in the chain. Reading the chain from left to right tells you which type the caller receives.

## 107: How do .default and .prefault differ in Zod 4?

`.default(value)` returns the value directly when the input is `undefined`, and the value must already match the output type. `.prefault(value)` treats the default as an input, so it runs through the schema's checks and transforms. This matters when the output type differs from the input type, such as with `.transform()`.

## 108: How do defaults behave inside optional object fields in Zod 4?

Zod 4 applies defaults inside optional fields of an object. In Zod 3, a field that was optional and had a default could come back as `undefined`. Test this behavior in your own schemas when you upgrade, because the result for a missing key can change.

## 109: What changed for z.coerce in Zod 4?

The input type of a coerced schema is now `unknown`, so it accepts any value and converts it. A missing key in an object is now an error for a coerced field. Add `.default()` if you want a missing value to get a fallback, instead of an error.

## 110: What is z.codec and when would you use it?

`z.codec(inputSchema, outputSchema, { decode, encode })` describes a two-way conversion between a wire format and an app format. For example, a JSON string holds an ISO date, and the app uses a `Date`. `decode` runs during parsing, and `encode` converts the app value back. It helps when the same shape must be read and written.

## 111: How do you migrate a project from Zod 3 to Zod 4?

Upgrade with `npm install zod@^4`, then fix the breaking changes. Replace `message`, `invalid_type_error` and `required_error` with `error`. Move `z.string().email()` and similar calls to top-level functions like `z.email()`. Change `.strict()` to `z.strictObject()` and `.passthrough()` to `z.looseObject()`. Replace `.format()` and `.flatten()` on errors with `z.treeifyError()` or `z.flattenError()`. Run your test suite, because defaults in optional objects and coercion changed.

## 112: Why do some Zod 3 methods still work in Zod 4?

It keeps the old methods so existing code still runs while teams move to the newer API. `.merge()` is deprecated in favor of `.extend()` or object spread. A deprecated method still works, but it may be removed in a later major version, so new code should avoid it.

## 113: How do you keep client and server validation in sync?

Put the schemas in a shared package in a monorepo, and depend on it from the client and the server. Use `zod/mini` in the browser when bundle size matters. Version the package with the API, so a schema change goes out with the code that uses it.

## 114: What are the performance pitfalls in large schemas?

Creating schemas inside a request handler adds work to every request, so define them once at module load. Very large unions with many branches are slower than a discriminated union, because Zod checks each branch. Long `superRefine` chains and async checks on big arrays can add up, so measure before you change the design.

## 115: How does z.intersection handle keys that appear on both sides?

It merges the parsed results of both schemas. If both sides give the same key different values, Zod 4 throws a regular `Error` instead of a `ZodError`. That means your error handler needs to catch it separately, or you should avoid the conflict in the schema.

## 116: How do you map Zod issues to an RFC 9457 problem response?

Build a problem object with a `type`, a `title` of `"Validation failed"`, a `status` of `400`, and an `errors` list. Each entry can use the issue `path` and `message`. Keep this mapping in one function, so every route returns the same shape.

```js
function toProblem(error) {
  return {
    type: "https://example.com/problems/validation",
    title: "Validation failed",
    status: 400,
    errors: error.issues.map((issue) => ({
      field: issue.path.join("."),
      message: issue.message,
    })),
  };
}
```

## 117: What should you avoid putting in validation error responses?

Avoid internal paths, database column names, stack traces and the raw input values for sensitive fields. Some issue objects hold the rejected value, so do not log whole issue objects when the input contains a password or a token. Map each issue to a safe message before it leaves the server.

## 118: How do you handle a schema for a PATCH request safely?

Start from the create schema, make it partial, and keep it strict so unknown fields fail. Then remove fields that clients must never set, such as `id`, `createdAt` and `ownerId`. Check the result against the current record in the database, because a partial schema doesn't know which fields are allowed to change for a given user.

## 119: How do you prevent mass assignment with Zod?

Only pass parsed data to the database, and make sure the schema lists just the fields the client may change. Use `z.strictObject()` when unknown fields should fail. Do not spread the raw request body into a database call, because Zod checks only what the schema describes and the caller may still choose to use the rest.

## 120: What is the risk of z.looseObject with Object.assign?

`z.looseObject()` keeps unknown keys, so its output can hold fields the schema never defined. If you merge that output into another object with `Object.assign` or spread, those keys end up in the target. Use the default object or `z.strictObject()` for input that gets merged, and watch out for keys like `__proto__` in untrusted data.

## 121: How do you prevent ReDoS in a regex check?

A regex with nested quantifiers, such as `(a+)+`, can take exponential time on certain inputs. Use simple patterns, avoid nested repeats, and set a `.max()` length before the regex runs, so the regex never sees a huge string. Test the pattern with long, near-miss inputs.

## 122: Why does a schema with an async check need parseAsync?

An async check returns a promise, and `parse` runs synchronously, so it cannot wait for the result. `parseAsync` and `safeParseAsync` await every check, and they are the only methods that handle async refinements and transforms. Use the async methods everywhere that the schema can contain async steps.

## 123: How do you validate a large array without slowing the server?

Set a `.max()` limit on the array first, so a huge request fails fast. Keep the item schema small, and avoid per-item database calls. For bulk checks, load the needed reference data once and check the items against that data in memory.

## 124: How do you generate OpenAPI docs from Zod schemas?

Convert the schemas with `z.toJSONSchema()`, and pass `target: "openapi-3.0"` when your tool expects that version. Many teams use a wrapper library on top of Zod that builds the full OpenAPI document. Check the wrapper's version against your Zod version before upgrading.

## 125: What does the io option do in z.toJSONSchema?

`io` picks which side of the schema becomes the JSON Schema. The default describes the output. With `io: "input"`, you get the shape that clients send. This matters when the schema uses `.transform()`, `.default()` or coercion, because the two sides can differ.

## 126: How do you version an API schema?

Keep one schema per API version, for example `UserV1` and `UserV2`, in separate modules. Route each request to the right schema by its version. Shared pieces, such as an `Address` schema, can be reused across versions so a fix in one place applies everywhere.

## 127: How do you handle a schema that has different behavior per environment?

Keep the shape the same and change only what the environment needs, such as a stricter email rule in production. Put the switch in one place, such as the schema factory, and test both modes. Avoid hidden flags that change the shape of the data, because callers then can't rely on the type.

## 128: How do you localize error messages for each request?

`z.config()` is global, so it affects the whole process. For per-request messages, pass an error map in the parse options. Schema-level messages still win over the parse options, so leave out per-field messages when you want the request locale to apply.

## 129: How do you test that a schema rejects bad input and keeps good input?

Write one test set for accepted values and one for rejected values, and check both `success` and the issue paths. Include edge cases like empty strings, `null`, extra keys and the largest allowed number. Keep these tests next to the schema, so a change to the schema breaks a test right away.

## 130: What is the danger of z.any in a shared schema?

`z.any()` accepts anything and types the value as `any`, which turns off the checks that TypeScript would otherwise run. Code downstream then reads fields that may not exist, and the bug appears far from the place where the data came in. Use `z.unknown()` and narrow the value, or define the real shape.

## 131: How do you validate data read back from a database?

Parse rows at the data layer, even though you wrote them yourself. Columns can change through migrations, and other services may write to the same table. A schema on read catches a mismatch early, and it gives the rest of the code a typed value.

## 132: How do you handle money values in Zod?

Don't use floating-point numbers for money. Store amounts as integers in the smallest unit, such as cents, with `z.int()`. For amounts sent as text, use a string schema with a regex for the decimal format, and convert it with `BigInt` or a decimal library if you need exact math.

## 133: How do you handle time zones in validated timestamps?

Use `z.iso.datetime()` for the wire format, and store or compare values as UTC. Check the options in the official docs for offsets, because the default expects a specific format. Convert to a local time only in the presentation layer.

## 134: How does Zod compare with Joi, Yup, Valibot and Ajv?

Joi and Yup are older JavaScript-first validators with their own rules and types. Valibot is similar to Zod's `zod/mini` style and is also small. Ajv validates against JSON Schema, which is standard and fast, but it is less friendly with TypeScript types. Zod is a good fit when you want one schema for types and runtime checks in a TypeScript project.

## 135: Why do you still need runtime validation when you use TypeScript?

TypeScript checks types at compile time only. Data from HTTP requests, files, environment variables and third-party APIs arrives at runtime, and the compiler cannot see it. A runtime check at the boundary is the only thing that stops bad data from reaching your code.

## 136: How does a discriminated union help performance?

The check reads the discriminator field, then runs only the matching branch. A plain union may try every branch until one works. With many variants, the discriminated form does less work and gives clearer errors.

## 137: What steps help you debug a schema that always fails?

Print the full `issues` array, or use `z.prettifyError()` to see every path. Check the order of transforms and coercions, because a check that runs before a transform may see a different value. Test the schema with a minimal input in a small script, then add fields back until the failure appears.

## 138: How do you handle a field that comes from a third-party API with inconsistent types?

Use `z.union()` or `z.preprocess()` to accept the known variants, then `transform` them into one type. Keep the normalization in the schema, so the rest of the app sees one shape. Log the raw input when a new variant shows up, so you can update the schema.

## 139: How do you reuse error messages across many schemas?

Put the messages in a shared object or a helper function, and pass them to `error` in each schema. This keeps the wording the same across the app and makes translations easier, because you change the text in one place.

## 140: How do you structure schemas in a large project?

Group them by domain, such as `users`, `orders` and `billing`, and keep shared base types, such as `Money` or `Address`, in a common module. Export the inferred types next to each schema. Avoid one giant schema file, because it makes merges and reviews harder.

## 141: How do you review a pull request that changes a Zod schema?

Check whether the change tightens or loosens validation, because a looser rule can let bad data into storage. Look at defaults and transforms, since they change the output. Confirm the error messages still make sense for users, and check whether the API docs or client types need an update.

## 142: What is the risk of a transform that throws?

A transform runs inside `parse`, so an exception in it bubbles out as a plain error, not a `ZodError`. Wrap risky code in the transform and add an issue with `ctx.addIssue`, or catch the error at the boundary. Keep transforms small and free of side effects.

## 143: How do you keep a schema from becoming a security hole in a file upload?

Check the size, the MIME type and the file name with `z.file()`, then check the file's real content on the server, because a client can lie about the type. Store uploads outside the web root, and never trust the original name.

## 144: How do you handle optional fields that the client sends as null?

Decide what null means for the field. If null means "clear the value", use `.nullable()` and map `null` to `undefined` or an empty value in a transform. If null is a mistake, reject it with the default schema, which does not accept null unless you ask for it.

## 145: Scenario: an API accepts a user's age as a string, but some clients send a number. How do you design the schema?

Accept both with a union, then transform the result into a number, and check it with `.int()` and `.min()`. Name the rule in one place, so the API docs and the code agree. Log the input type during the rollout, so you can see when the old clients stop sending strings.

## 146: Scenario: a PATCH endpoint must allow changing a user's email, but only after a verification step. How do you model that?

Remove `email` from the PATCH schema, then add a separate endpoint for email changes with its own schema. The verification token goes in that schema. This keeps the simple update from bypassing the check, and it makes the rules clear to reviewers.

## 147: Scenario: a webhook sends events with a type field and different payloads. How do you validate it?

Use `z.discriminatedUnion("type", [...])` with one object schema per event type. Reject unknown types with a clear error, and log them so you notice new event types quickly. Keep the payload schemas next to the code that handles each event.

## 148: Scenario: a team wants Zod to run on every request, and the API is slow. What do you check first?

Confirm that schemas are created once at startup, not inside handlers. Check for async checks or database calls inside refinements that run on every item. Measure the time spent in parsing with a simple timer before you change the schema, because the slowdown may come from the database, not from Zod.

## 149: Scenario: a form library shows the wrong error for a nested field. How do you find the cause?

Print `z.treeifyError()` for the failing result, and check the `path` of the issue. A `path` set in the wrong place, or a refinement that targets the parent object, is a common cause. Fix the path in the schema, not in the form code, so every consumer gets the right field.

## 150: Scenario: you must add a required field to a schema that already has live data. How do you roll it out?

Add the field as optional with a default first, so old records and old clients still parse. Backfill the data, then switch the field to required in a later release. Watch the error logs during the change, because clients that have not updated will start failing when the field becomes required.
