# Joi and class-validator Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. Joi answers target Joi 18 (the latest release, 18.3.x, which needs Node.js 20 or later), with notes on Joi 17 where it matters. class-validator answers target the 0.14 line (0.14.4 is the latest 0.14 release), with class-transformer used for conversion and NestJS `ValidationPipe` for the framework examples. Where 0.15 changes something, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Joi?](#1-what-is-joi)
- [2: What is class-validator?](#2-what-is-class-validator)
- [3: How do Joi and class-validator differ in how they define rules?](#3-how-do-joi-and-class-validator-differ-in-how-they-define-rules)
- [4: How do you install Joi?](#4-how-do-you-install-joi)
- [5: How do you install class-validator and class-transformer?](#5-how-do-you-install-class-validator-and-class-transformer)
- [6: How do you load Joi in a Node.js file?](#6-how-do-you-load-joi-in-a-nodejs-file)
- [7: How do you create a simple string schema in Joi?](#7-how-do-you-create-a-simple-string-schema-in-joi)
- [8: How do you check a value with Joi?](#8-how-do-you-check-a-value-with-joi)
- [9: What is the difference between validate and validateAsync in Joi?](#9-what-is-the-difference-between-validate-and-validateasync-in-joi)
- [10: What does Joi.attempt do?](#10-what-does-joiattempt-do)
- [11: What does the abortEarly option do in Joi?](#11-what-does-the-abortearly-option-do-in-joi)
- [12: What does convert do in Joi?](#12-what-does-convert-do-in-joi)
- [13: What does presence mean in Joi?](#13-what-does-presence-mean-in-joi)
- [14: How do you define an object schema in Joi?](#14-how-do-you-define-an-object-schema-in-joi)
- [15: What does Joi do with keys that are not in the schema?](#15-what-does-joi-do-with-keys-that-are-not-in-the-schema)
- [16: What does stripUnknown do in Joi?](#16-what-does-stripunknown-do-in-joi)
- [17: How do you set a default value in Joi?](#17-how-do-you-set-a-default-value-in-joi)
- [18: How do you limit a string to a fixed set of values in Joi?](#18-how-do-you-limit-a-string-to-a-fixed-set-of-values-in-joi)
- [19: How do you reject certain values in Joi?](#19-how-do-you-reject-certain-values-in-joi)
- [20: How do you validate an email address in Joi?](#20-how-do-you-validate-an-email-address-in-joi)
- [21: What is the ValidationError object in Joi?](#21-what-is-the-validationerror-object-in-joi)
- [22: How do you change an error message in Joi?](#22-how-do-you-change-an-error-message-in-joi)
- [23: What is a label in Joi?](#23-what-is-a-label-in-joi)
- [24: What does .empty() do in Joi?](#24-what-does-empty-do-in-joi)
- [25: What is the difference between Joi.string() and Joi.any()?](#25-what-is-the-difference-between-joistring-and-joiany)
- [26: How do you add a validation rule to a class property?](#26-how-do-you-add-a-validation-rule-to-a-class-property)
- [27: How do you run class-validator on an object?](#27-how-do-you-run-class-validator-on-an-object)
- [28: What is validateSync in class-validator?](#28-what-is-validatesync-in-class-validator)
- [29: What does @IsOptional do?](#29-what-does-isoptional-do)
- [30: Why does class-validator need a class instance and not a plain object?](#30-why-does-class-validator-need-a-class-instance-and-not-a-plain-object)
- [31: What does plainToInstance do?](#31-what-does-plaintoinstance-do)
- [32: What does @IsEmail check?](#32-what-does-isemail-check)
- [33: How do you validate a number that arrives as a string in a query string?](#33-how-do-you-validate-a-number-that-arrives-as-a-string-in-a-query-string)
- [34: How do you validate a nested object in class-validator?](#34-how-do-you-validate-a-nested-object-in-class-validator)
- [35: How do you validate every item in an array of objects?](#35-how-do-you-validate-every-item-in-an-array-of-objects)
- [36: What is the difference between @IsNotEmpty and @IsDefined?](#36-what-is-the-difference-between-isnotempty-and-isdefined)
- [37: How do you change the error message for one decorator?](#37-how-do-you-change-the-error-message-for-one-decorator)
- [38: What does the constraints object on a ValidationError contain?](#38-what-does-the-constraints-object-on-a-validationerror-contain)
- [39: What fields does a class-validator ValidationError have?](#39-what-fields-does-a-class-validator-validationerror-have)
- [40: How do you validate a number range in class-validator?](#40-how-do-you-validate-a-number-range-in-class-validator)
- [41: How do you validate an enum value in class-validator?](#41-how-do-you-validate-an-enum-value-in-class-validator)
- [42: How do you validate an array in class-validator?](#42-how-do-you-validate-an-array-in-class-validator)
- [43: How do you validate a date in class-validator?](#43-how-do-you-validate-a-date-in-class-validator)
- [44: How do you validate a boolean in class-validator?](#44-how-do-you-validate-a-boolean-in-class-validator)
- [45: How do you check a password's strength in class-validator?](#45-how-do-you-check-a-passwords-strength-in-class-validator)
- [46: What does the groups option do in class-validator?](#46-what-does-the-groups-option-do-in-class-validator)
- [47: What does @Allow do in class-validator?](#47-what-does-allow-do-in-class-validator)
- [48: What does @ValidateIf do in class-validator?](#48-what-does-validateif-do-in-class-validator)
- [49: What is the main use of Joi in an Express app?](#49-what-is-the-main-use-of-joi-in-an-express-app)
- [50: What is the main difference between the two libraries in practice?](#50-what-is-the-main-difference-between-the-two-libraries-in-practice)

### Moderate Questions (51-100)

- [51: How do you use a Joi schema as Express middleware?](#51-how-do-you-use-a-joi-schema-as-express-middleware)
- [52: How do you make one field required only when another field has a certain value?](#52-how-do-you-make-one-field-required-only-when-another-field-has-a-certain-value)
- [53: What does Joi.ref do?](#53-what-does-joiref-do)
- [54: How do you compare two dates in Joi?](#54-how-do-you-compare-two-dates-in-joi)
- [55: What do the object rules xor, or, and, with and without do?](#55-what-do-the-object-rules-xor-or-and-with-and-without-do)
- [56: What is Joi.alternatives used for?](#56-what-is-joialternatives-used-for)
- [57: How do you choose between alternatives and when?](#57-how-do-you-choose-between-alternatives-and-when)
- [58: How do you write a custom rule in Joi?](#58-how-do-you-write-a-custom-rule-in-joi)
- [59: How do you create a reusable custom type in Joi?](#59-how-do-you-create-a-reusable-custom-type-in-joi)
- [60: How do you use fork to reuse a schema with small changes?](#60-how-do-you-use-fork-to-reuse-a-schema-with-small-changes)
- [61: How do you validate an array in Joi?](#61-how-do-you-validate-an-array-in-joi)
- [62: How do you match a string against a pattern in Joi?](#62-how-do-you-match-a-string-against-a-pattern-in-joi)
- [63: What does trim do in Joi?](#63-what-does-trim-do-in-joi)
- [64: What does lowercase do in Joi?](#64-what-does-lowercase-do-in-joi)
- [65: How do you match a string case-insensitively in Joi?](#65-how-do-you-match-a-string-case-insensitively-in-joi)
- [66: How do you accept true-like and false-like strings in Joi?](#66-how-do-you-accept-true-like-and-false-like-strings-in-joi)
- [67: How do you validate an integer port in Joi?](#67-how-do-you-validate-an-integer-port-in-joi)
- [68: How do you validate environment variables with Joi?](#68-how-do-you-validate-environment-variables-with-joi)
- [69: Why call .unknown(true) on the env schema?](#69-why-call-unknowntrue-on-the-env-schema)
- [70: How do you read the path of a failed field in Joi?](#70-how-do-you-read-the-path-of-a-failed-field-in-joi)
- [71: What does error.details contain when abortEarly is false?](#71-what-does-errordetails-contain-when-abortearly-is-false)
- [72: How do you use an async check with Joi?](#72-how-do-you-use-an-async-check-with-joi)
- [73: Can you use Joi schemas for a PATCH request with class-validator?](#73-can-you-use-joi-schemas-for-a-patch-request-with-class-validator)
- [74: How do you validate that one array item has a unique key?](#74-how-do-you-validate-that-one-array-item-has-a-unique-key)
- [75: What does Joi.object().pattern do?](#75-what-does-joiobjectpattern-do)
- [76: How do you turn on validation for a whole NestJS app?](#76-how-do-you-turn-on-validation-for-a-whole-nestjs-app)
- [77: What is the difference between whitelist and forbidNonWhitelisted?](#77-what-is-the-difference-between-whitelist-and-forbidnonwhitelisted)
- [78: What does transform: true do in the NestJS ValidationPipe?](#78-what-does-transform-true-do-in-the-nestjs-validationpipe)
- [79: Does the ValidationPipe validate query and path parameters?](#79-does-the-validationpipe-validate-query-and-path-parameters)
- [80: How do you change the error response from the ValidationPipe?](#80-how-do-you-change-the-error-response-from-the-validationpipe)
- [81: How do you write a custom class-validator decorator?](#81-how-do-you-write-a-custom-class-validator-decorator)
- [82: How do you write an async custom validator in class-validator?](#82-how-do-you-write-an-async-custom-validator-in-class-validator)
- [83: How do you use NestJS dependency injection inside a class-validator constraint?](#83-how-do-you-use-nestjs-dependency-injection-inside-a-class-validator-constraint)
- [84: What is the job of @Exclude and @Expose in class-transformer?](#84-what-is-the-job-of-exclude-and-expose-in-class-transformer)
- [85: How does @Transform work in class-transformer?](#85-how-does-transform-work-in-class-transformer)
- [86: Why do decorators not work in my TypeScript project?](#86-why-do-decorators-not-work-in-my-typescript-project)
- [87: Does ValidationPipe work outside HTTP routes?](#87-does-validationpipe-work-outside-http-routes)
- [88: How do you unit test a DTO class?](#88-how-do-you-unit-test-a-dto-class)
- [89: How do you unit test a Joi schema?](#89-how-do-you-unit-test-a-joi-schema)
- [90: What happens when you give a Joi.number() an input such as 'abc'?](#90-what-happens-when-you-give-a-joinumber-an-input-such-as-abc)
- [91: How does Joi.date() accept input?](#91-how-does-joidate-accept-input)
- [92: What does .strip() do in Joi?](#92-what-does-strip-do-in-joi)
- [93: How do you combine two Joi object schemas?](#93-how-do-you-combine-two-joi-object-schemas)
- [94: How do you use a conditional rule with several values in Joi?](#94-how-do-you-use-a-conditional-rule-with-several-values-in-joi)
- [95: How do you make a nested class-validator object optional?](#95-how-do-you-make-a-nested-class-validator-object-optional)
- [96: Does Joi know the TypeScript type of a schema?](#96-does-joi-know-the-typescript-type-of-a-schema)
- [97: How do you keep validation messages in one language or translate them?](#97-how-do-you-keep-validation-messages-in-one-language-or-translate-them)
- [98: Should you create schemas inside a request handler?](#98-should-you-create-schemas-inside-a-request-handler)
- [99: What does Joi.any().custom() expect the function to return?](#99-what-does-joianycustom-expect-the-function-to-return)
- [100: What is a good way to organize validation code in a Node.js project?](#100-what-is-a-good-way-to-organize-validation-code-in-a-nodejs-project)

### Advanced Questions (101-150)

- [101: How do Joi schemas handle immutability, and why does it matter?](#101-how-do-joi-schemas-handle-immutability-and-why-does-it-matter)
- [102: How do Joi references resolve, and what are the options for them?](#102-how-do-joi-references-resolve-and-what-are-the-options-for-them)
- [103: How do per-call options and schema-level preferences interact in Joi?](#103-how-do-per-call-options-and-schema-level-preferences-interact-in-joi)
- [104: How do you describe a recursive structure, like a tree, in Joi?](#104-how-do-you-describe-a-recursive-structure-like-a-tree-in-joi)
- [105: What is the risk with regular expressions in Joi schemas?](#105-what-is-the-risk-with-regular-expressions-in-joi-schemas)
- [106: Why should you use the validated value and not the original request body?](#106-why-should-you-use-the-validated-value-and-not-the-original-request-body)
- [107: How does Joi.any().custom() differ from the external rules in Joi?](#107-how-does-joianycustom-differ-from-the-external-rules-in-joi)
- [108: What does the @standard-schema/spec dependency in Joi 18 mean?](#108-what-does-the-standard-schemaspec-dependency-in-joi-18-mean)
- [109: What can go wrong with class-validator metadata when two copies of the package are installed?](#109-what-can-go-wrong-with-class-validator-metadata-when-two-copies-of-the-package-are-installed)
- [110: Why is an async uniqueness check in class-validator not enough to guarantee uniqueness?](#110-why-is-an-async-uniqueness-check-in-class-validator-not-enough-to-guarantee-uniqueness)
- [111: How does the NestJS ValidationPipe decide what to validate?](#111-how-does-the-nestjs-validationpipe-decide-what-to-validate)
- [112: How should validation errors be shaped for API clients?](#112-how-should-validation-errors-be-shaped-for-api-clients)
- [113: What changed in class-validator 0.14 that can break an upgrade from 0.13?](#113-what-changed-in-class-validator-014-that-can-break-an-upgrade-from-013)
- [114: What changed in class-validator 0.15 that might break an upgrade?](#114-what-changed-in-class-validator-015-that-might-break-an-upgrade)
- [115: How do you plan an upgrade from Joi 17 to Joi 18?](#115-how-do-you-plan-an-upgrade-from-joi-17-to-joi-18)
- [116: How do you validate a payload that can be one of several subtypes in class-validator?](#116-how-do-you-validate-a-payload-that-can-be-one-of-several-subtypes-in-class-validator)
- [117: How do you handle partial updates in class-validator without making every field optional by hand?](#117-how-do-you-handle-partial-updates-in-class-validator-without-making-every-field-optional-by-hand)
- [118: How do you write a cross-field rule in class-validator?](#118-how-do-you-write-a-cross-field-rule-in-class-validator)
- [119: Where in a layered app should validation happen?](#119-where-in-a-layered-app-should-validation-happen)
- [120: How do you validate a large import file where each row can fail?](#120-how-do-you-validate-a-large-import-file-where-each-row-can-fail)
- [121: What affects the cost of validating large payloads?](#121-what-affects-the-cost-of-validating-large-payloads)
- [122: How do you measure the cost of validation in a Node.js service?](#122-how-do-you-measure-the-cost-of-validation-in-a-nodejs-service)
- [123: When would you pick Joi over Zod?](#123-when-would-you-pick-joi-over-zod)
- [124: When would you pick class-validator over Zod?](#124-when-would-you-pick-class-validator-over-zod)
- [125: How do you log validation failures without leaking personal data?](#125-how-do-you-log-validation-failures-without-leaking-personal-data)
- [126: How do you check a cross-field rule that depends on the signed-in user?](#126-how-do-you-check-a-cross-field-rule-that-depends-on-the-signed-in-user)
- [127: How do you handle unknown fields from a third-party webhook?](#127-how-do-you-handle-unknown-fields-from-a-third-party-webhook)
- [128: How do you validate GraphQL input in NestJS with class-validator?](#128-how-do-you-validate-graphql-input-in-nestjs-with-class-validator)
- [129: How do you validate outgoing data, such as an API response?](#129-how-do-you-validate-outgoing-data-such-as-an-api-response)
- [130: How do you validate dates for a user in a different time zone?](#130-how-do-you-validate-dates-for-a-user-in-a-different-time-zone)
- [131: What does number.unsafe() do in Joi?](#131-what-does-numberunsafe-do-in-joi)
- [132: What does .precision() do in Joi?](#132-what-does-precision-do-in-joi)
- [133: How do Joi rules run when there are many keys in an object?](#133-how-do-joi-rules-run-when-there-are-many-keys-in-an-object)
- [134: How do you use Joi with the hapi framework?](#134-how-do-you-use-joi-with-the-hapi-framework)
- [135: How do you avoid double validation in a request flow?](#135-how-do-you-avoid-double-validation-in-a-request-flow)
- [136: How do you reject extra input in a public API without breaking old clients?](#136-how-do-you-reject-extra-input-in-a-public-api-without-breaking-old-clients)
- [137: Is validation enough to protect against XSS?](#137-is-validation-enough-to-protect-against-xss)
- [138: How do you enforce a rule that needs several database rows at once?](#138-how-do-you-enforce-a-rule-that-needs-several-database-rows-at-once)
- [139: How do you validate a message from a queue whose producer may be on an older version?](#139-how-do-you-validate-a-message-from-a-queue-whose-producer-may-be-on-an-older-version)
- [140: What is the difference between an allowlist and a denylist for input fields?](#140-what-is-the-difference-between-an-allowlist-and-a-denylist-for-input-fields)
- [141: How does a mass assignment bug happen, and how does validation help?](#141-how-does-a-mass-assignment-bug-happen-and-how-does-validation-help)
- [142: How do you test a schema with many possible inputs?](#142-how-do-you-test-a-schema-with-many-possible-inputs)
- [143: What is the role of a body size limit when you validate input?](#143-what-is-the-role-of-a-body-size-limit-when-you-validate-input)
- [144: Why might an external rule in Joi be a bad design?](#144-why-might-an-external-rule-in-joi-be-a-bad-design)
- [145: How would you move a service from class-validator to Joi without a big rewrite?](#145-how-would-you-move-a-service-from-class-validator-to-joi-without-a-big-rewrite)
- [146: How do you share validation rules between a backend and a browser app?](#146-how-do-you-share-validation-rules-between-a-backend-and-a-browser-app)
- [147: What should you check before you trust a validated number for money?](#147-what-should-you-check-before-you-trust-a-validated-number-for-money)
- [148: How do you design error codes that stay stable across library upgrades?](#148-how-do-you-design-error-codes-that-stay-stable-across-library-upgrades)
- [149: How do you handle a field that can be null in the database but must be a non-empty string in the API?](#149-how-do-you-handle-a-field-that-can-be-null-in-the-database-but-must-be-a-non-empty-string-in-the-api)
- [150: How would you pick a validation approach for a new team project?](#150-how-would-you-pick-a-validation-approach-for-a-new-team-project)

---

# Easy Questions (1-50)

## 1: What is Joi?

Joi is a schema description and validation library for JavaScript. You describe the shape of a value with chained functions such as `Joi.object()` and `Joi.string()`, then call `validate` to check a value against that description. It was built in the hapi ecosystem but works in any Node.js project, and in the browser too.

## 2: What is class-validator?

class-validator is a library that validates class instances. You put decorators such as `@IsString()` and `@IsEmail()` on the properties of a class, then call `validate()` on an instance. It is most often used with TypeScript and NestJS, where the classes double as request DTOs.

## 3: How do Joi and class-validator differ in how they define rules?

Joi uses plain schema objects built with method chains, so you do not need classes at all. class-validator attaches rules to class properties with decorators, so the rules live on a class that you create and fill with data. Joi is a natural fit for plain JavaScript. class-validator fits projects that already use classes and decorators.

## 4: How do you install Joi?

Run `npm install joi`. Joi 18 requires Node.js 20 or later. Joi 17 still works on older Node.js versions, but it is no longer the current line.

## 5: How do you install class-validator and class-transformer?

Run `npm install class-validator class-transformer`. class-transformer converts plain objects, such as a parsed JSON body, into class instances. class-validator only checks instances that carry the decorator metadata, so you usually need class-transformer to bridge the two.

## 6: How do you load Joi in a Node.js file?

With CommonJS, use `const Joi = require('joi');`. In an ES module you can use `import Joi from 'joi';`, because the default import gives you the same exported object.

## 7: How do you create a simple string schema in Joi?

```javascript
const Joi = require("joi");

const nameSchema = Joi.string().min(3).max(30).required();
```

The schema is a value you can reuse. Each chained call returns a new schema, so the original is not changed.

## 8: How do you check a value with Joi?

Call `schema.validate(value)`. It returns an object with two main fields: `value`, which holds the (possibly converted) value, and `error`, which is `undefined` when the value is valid. Check `error` before you use `value`.

```javascript
const { error, value } = nameSchema.validate("Ana");

if (error) {
  console.log(error.details[0].message);
} else {
  console.log("Valid:", value);
}
```

## 9: What is the difference between validate and validateAsync in Joi?

`validate` runs synchronously and returns `{ value, error }`. `validateAsync` returns a promise. It resolves with the value when the input is valid and rejects with a `ValidationError` when it is not. Use `validateAsync` when your schema includes asynchronous rules, such as checks that call a database.

## 10: What does Joi.attempt do?

`Joi.attempt(value, schema)` returns the validated value on success and throws a `ValidationError` on failure. It is handy for config values that must be correct at startup, because the process should stop if they are wrong.

## 11: What does the abortEarly option do in Joi?

`abortEarly` is `true` by default, so Joi stops at the first error. Set it to `false` when you want every error returned at once, for example to show all form problems in one response.

```javascript
const { error } = schema.validate(input, { abortEarly: false });
```

## 12: What does convert do in Joi?

`convert` is `true` by default. Joi tries to change the value into the expected type before it checks it. For example, `Joi.number()` accepts the string `'42'` and returns the number `42`. Set `convert: false` when you need strict types, such as data that must already be a number.

## 13: What does presence mean in Joi?

Presence controls whether a key must be present. The default is `optional`, which means a missing key is fine. Use `.required()` to make the key mandatory, and `.forbidden()` to reject the key completely.

## 14: How do you define an object schema in Joi?

Pass a map of key names to schemas into `Joi.object()`:

```javascript
const userSchema = Joi.object({
  name: Joi.string().min(1).required(),
  age: Joi.number().integer().min(0),
  email: Joi.string().email().required(),
});
```

## 15: What does Joi do with keys that are not in the schema?

By default, unknown keys are an error with the message that the key is "not allowed". This is the `allowUnknown: false` default. Call `.unknown(true)` on the object schema to allow extra keys, or pass `allowUnknown: true` to `validate`.

## 16: What does stripUnknown do in Joi?

`stripUnknown: true` removes unknown keys from the returned `value` instead of reporting an error. Your code gets back only the fields you defined, which helps when clients send extra data.

```javascript
const { value } = userSchema.validate(req.body, { stripUnknown: true });
```

## 17: How do you set a default value in Joi?

Call `.default(value)` on the schema. Joi uses the default when the input is `undefined`. You can pass a function to `.default()` to create a fresh value on each call, for example `Joi.date().default(() => new Date())`.

## 18: How do you limit a string to a fixed set of values in Joi?

Use `.valid()`. The value must match one of the listed items:

```javascript
const roleSchema = Joi.string().valid("admin", "editor", "viewer");
```

The matching list is strict, so anything else fails validation.

## 19: How do you reject certain values in Joi?

Use `.invalid()`. It lists values that fail validation even if the base type accepts them, for example `Joi.string().invalid('null', 'undefined')`.

## 20: How do you validate an email address in Joi?

Use `Joi.string().email()`. By default, Joi checks the top-level domain against the IANA list. You can change this with the `tlds` option, for example `.email({ tlds: { allow: ['com', 'net'] } })`, or set `tlds: false` to skip the check.

## 21: What is the ValidationError object in Joi?

A failed `validate` call returns an error of type `ValidationError`. Its `details` array holds one entry per problem. Each entry has a `message`, a `path` (an array of keys to the bad value), a `type` such as `string.min`, and a `context` object with extra information.

## 22: How do you change an error message in Joi?

Use `.messages()` on the schema with a map of error codes to text. Use `.message()` to replace the message of the last rule only:

```javascript
const nameSchema = Joi.string().min(3).messages({
  "string.min": "Name must be at least {#limit} characters long",
  "any.required": "Name is required",
});
```

Joi fills in `{#limit}` with the rule value.

## 23: What is a label in Joi?

A label is the name used in error messages. By default, Joi uses the key name, such as `"name" is required`. Call `.label('Full name')` to change it to `"Full name" is required`.

## 24: What does .empty() do in Joi?

`.empty(value)` treats a given value as if the key were missing. For example, `Joi.string().empty('')` turns an empty string into `undefined`, so `.required()` then reports the field as missing. This is useful for form inputs that send empty strings for blank fields.

## 25: What is the difference between Joi.string() and Joi.any()?

`Joi.string()` accepts only strings, and it has string rules such as `min`, `max`, `pattern` and `email`. `Joi.any()` accepts any type and has only the rules that apply to all values, such as `valid`, `invalid`, `required` and `default`. Use `Joi.any()` when a field can be more than one type, and combine it with `alternatives()` if the choices are clear.

## 26: How do you add a validation rule to a class property?

Put a decorator above the property. Each decorator is one rule, and you can stack several:

```typescript
import { IsString, IsNotEmpty, MaxLength } from "class-validator";

class CreateUserDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(50)
  name!: string;
}
```

## 27: How do you run class-validator on an object?

Create an instance of the class and call `validate()` from class-validator. It returns a promise of an array of `ValidationError` objects. An empty array means the object is valid.

```typescript
import { validate } from "class-validator";

const dto = Object.assign(new CreateUserDto(), { name: "" });
const errors = await validate(dto);

if (errors.length > 0) {
  console.log(errors[0].constraints);
}
```

## 28: What is validateSync in class-validator?

`validateSync()` runs the same checks but returns the array directly, without a promise. It skips async validators, so use `validate()` when any custom rule is asynchronous.

## 29: What does @IsOptional do?

`@IsOptional()` tells class-validator to skip the other validators on a property when its value is `null` or `undefined`. Other values still go through every rule.

```typescript
import { IsOptional, IsEmail } from "class-validator";

class ContactDto {
  @IsOptional()
  @IsEmail()
  email?: string;
}
```

## 30: Why does class-validator need a class instance and not a plain object?

Decorators store their rules as metadata on the class. class-validator reads that metadata from the instance's class. A plain object has no class, so there are no rules to read. In 0.14, validating a plain object with no metadata fails by default, because `forbidUnknownValues` is `true`. Convert the object first with `plainToInstance` from class-transformer.

## 31: What does plainToInstance do?

`plainToInstance(ClassName, plainObject)` from class-transformer creates an instance of the class and copies the properties over. Nested classes are converted only if you mark them with `@Type`.

```typescript
import { plainToInstance } from "class-transformer";

const dto = plainToInstance(CreateUserDto, req.body);
const errors = await validate(dto);
```

## 32: What does @IsEmail check?

It checks that a string looks like an email address. It uses the validator.js library behind the scenes. It does not confirm the mailbox exists. Send a confirmation email if you need that.

## 33: How do you validate a number that arrives as a string in a query string?

Query values are always strings. Use `@Type(() => Number)` from class-transformer so the value is converted before the check, then use number rules such as `@IsInt()` and `@Min(1)`:

```typescript
import { Type } from "class-transformer";
import { IsInt, Min } from "class-validator";

class PageQueryDto {
  @Type(() => Number)
  @IsInt()
  @Min(1)
  page!: number;
}
```

## 34: How do you validate a nested object in class-validator?

Mark the property with `@ValidateNested()` and tell class-transformer its class with `@Type()`. Without `@Type`, the nested value stays a plain object and its rules are not checked.

```typescript
import { Type } from "class-transformer";
import { IsString, ValidateNested } from "class-validator";

class AddressDto {
  @IsString()
  city!: string;
}

class CustomerDto {
  @ValidateNested()
  @Type(() => AddressDto)
  address!: AddressDto;
}
```

## 35: How do you validate every item in an array of objects?

Add `{ each: true }` to `@ValidateNested()`. class-validator then checks each item in the array against its class:

```typescript
@ValidateNested({ each: true })
@Type(() => AddressDto)
addresses!: AddressDto[];
```

## 36: What is the difference between @IsNotEmpty and @IsDefined?

`@IsDefined()` fails only when the value is `undefined` or `null`. `@IsNotEmpty()` also fails for an empty string, so `''` is rejected. Use `@IsNotEmpty()` for required text fields.

## 37: How do you change the error message for one decorator?

Pass an options object with a `message` key. The message can be a string or a function that receives the validation arguments:

```typescript
@IsString({ message: 'Name must be text' })
name!: string;
```

## 38: What does the constraints object on a ValidationError contain?

`constraints` is a map from a constraint name to a message. Constraint names look like `isString` or `isNotEmpty`. The map is empty when the property has no failed rules. Use `children` to read errors inside nested objects.

## 39: What fields does a class-validator ValidationError have?

The main fields are `property` (the name of the bad property), `value` (the value that failed), `constraints` (the failed rules and their messages), `children` (errors for nested objects) and `target` (the validated object, which is included unless you set the `validationError.target` option to `false`).

## 40: How do you validate a number range in class-validator?

Use `@Min()` and `@Max()` for numbers. Use `@IsPositive()` to require a number greater than zero.

```typescript
@Min(0)
@Max(100)
score!: number;
```

## 41: How do you validate an enum value in class-validator?

Use `@IsEnum(EnumType)`. It checks that the value is one of the enum's values. In 0.14, the error message lists the allowed values.

```typescript
enum Role {
  Admin = "admin",
  Editor = "editor",
}

class UserDto {
  @IsEnum(Role)
  role!: Role;
}
```

## 42: How do you validate an array in class-validator?

Use `@IsArray()` to check the type. Use `@ArrayMinSize(1)` or `@ArrayNotEmpty()` for size, and `@ArrayUnique()` to reject duplicate items. To check each item's type, add `{ each: true }` to a decorator such as `@IsString({ each: true })`.

## 43: How do you validate a date in class-validator?

For ISO 8601 text, use `@IsDateString()` or `@IsISO8601()`. For a `Date` object, use `@IsDate()` and add `@Type(() => Date)` so a string from JSON becomes a `Date` first.

## 44: How do you validate a boolean in class-validator?

Use `@IsBoolean()`. It checks for a real boolean, so the string `'true'` fails unless you convert it first with class-transformer.

## 45: How do you check a password's strength in class-validator?

Use `@IsStrongPassword()` with an options object for the rules you want, such as minimum length, uppercase letters and digits. This decorator was added in 0.14.0.

## 46: What does the groups option do in class-validator?

Groups let you run a subset of rules. Give decorators a group name, such as `{ groups: ['create'] }`, and pass the group to `validate`. Rules without a group run only when no group is passed.

```typescript
const errors = await validate(dto, { groups: ["create"] });
```

## 47: What does @Allow do in class-validator?

`@Allow()` marks a property as allowed to be present without running any validators on it. It is useful with the `forbidNonWhitelisted` and `whitelist` options, because a property with `@Allow()` is not stripped and is not rejected.

## 48: What does @ValidateIf do in class-validator?

`@ValidateIf(condition)` runs the other validators on a property only when the condition returns `true`. The condition receives the whole object, so you can check a second field.

```typescript
@ValidateIf((o) => o.contactType === 'phone')
@IsPhoneNumber()
phone?: string;
```

## 49: What is the main use of Joi in an Express app?

Joi is commonly used in a middleware function that checks `req.body`, `req.query` or `req.params`. If `validate` returns an error, the middleware sends a 400 response with the messages. If it passes, the middleware replaces the request data with the validated `value`, then calls `next()`.

## 50: What is the main difference between the two libraries in practice?

Pick Joi when you work with plain JavaScript objects, schemas need to be built or changed at runtime, or the code runs in the browser and on the server. Pick class-validator when your app already uses TypeScript classes and decorators, especially NestJS, where the same DTO classes also feed Swagger docs and the framework's `ValidationPipe`.

# Moderate Questions (51-100)

## 51: How do you use a Joi schema as Express middleware?

Write a small function that takes a schema and returns a middleware. Validate the request part you need, return a 400 response if there is an error, and store the validated value otherwise.

```javascript
function validateBody(schema) {
  return (req, res, next) => {
    const { error, value } = schema.validate(req.body, {
      abortEarly: false,
      stripUnknown: true,
    });

    if (error) {
      return res.status(400).json({
        errors: error.details.map((d) => ({
          field: d.path.join("."),
          message: d.message,
        })),
      });
    }

    req.body = value;
    next();
  };
}
```

## 52: How do you make one field required only when another field has a certain value?

Use `.when()` on the field. Pass the sibling key, a condition, and `then` and `otherwise` schemas:

```javascript
const paymentSchema = Joi.object({
  method: Joi.string().valid("card", "bank").required(),
  cardNumber: Joi.string().when("method", {
    is: "card",
    then: Joi.required(),
    otherwise: Joi.forbidden(),
  }),
});
```

## 53: What does Joi.ref do?

`Joi.ref(key)` points to another value in the same object, or to a value passed through the `context` option. Rules can compare against it. For example, a password confirmation can require the same value as the password:

```javascript
const signupSchema = Joi.object({
  password: Joi.string().min(8).required(),
  confirmPassword: Joi.valid(Joi.ref("password")).required(),
});
```

## 54: How do you compare two dates in Joi?

Use `Joi.date()` with `.greater(Joi.ref('start'))` or `.min(Joi.ref('start'))`. The reference resolves to the other date's value when the schema runs, so the check follows the actual input.

```javascript
const eventSchema = Joi.object({
  start: Joi.date().iso().required(),
  end: Joi.date().iso().greater(Joi.ref("start")).required(),
});
```

## 55: What do the object rules xor, or, and, with and without do?

They describe how keys relate to each other. `xor('a', 'b')` requires exactly one of the keys, `or('a', 'b')` requires at least one, and `and('a', 'b')` requires all or none. `with('a', 'b')` means if key `a` is present, key `b` must be too. `without('a', 'b')` means if `a` is present, `b` must not be.

## 56: What is Joi.alternatives used for?

`Joi.alternatives()` accepts a value that matches one of several schemas. Use `.try()` to list the choices. For example, a field may be a number or a string that looks like a number. Joi tries each schema in order and uses the first one that passes.

```javascript
const idSchema = Joi.alternatives().try(
  Joi.number().integer(),
  Joi.string().guid(),
);
```

## 57: How do you choose between alternatives and when?

Use `alternatives` when the value can be one of several types or shapes and you do not know the type from another field. Use `when` when another field in the same object decides which rule applies. A `when` condition based on a sibling key is easier to read than a long list of alternatives.

## 58: How do you write a custom rule in Joi?

Use `.custom(fn)`. The function gets the value and a `helpers` object. Return the value to accept it, or call `helpers.error()` with an error code to reject it. The function must be synchronous.

```javascript
const evenSchema = Joi.number().custom((value, helpers) => {
  if (value % 2 !== 0) {
    return helpers.error("number.even");
  }
  return value;
}, "even number check");
```

The error code `number.even` needs a message, which you can set with `.messages()`.

## 59: How do you create a reusable custom type in Joi?

Use `Joi.extend()`. It returns a new Joi object with the extra types or rules, and it does not change the original `Joi`. This example adds a `slug` type based on string:

```javascript
const CustomJoi = Joi.extend((joi) => ({
  type: "slug",
  base: joi.string(),
  messages: {
    "slug.invalid":
      "{#label} must contain only lowercase letters, numbers and dashes",
  },
  rules: {
    slugFormat: {
      validate(value, helpers) {
        if (!/^[a-z0-9-]+$/.test(value)) {
          return helpers.error("slug.invalid");
        }
        return value;
      },
    },
  },
}));

const postSchema = CustomJoi.object({
  slug: CustomJoi.slug().slugFormat().required(),
});
```

## 60: How do you use fork to reuse a schema with small changes?

`schema.fork(keys, adjuster)` returns a new schema where the listed keys are changed. The original schema is not touched. It is useful for PATCH endpoints, where every field becomes optional:

```javascript
const createSchema = Joi.object({
  title: Joi.string().required(),
  body: Joi.string().required(),
});

const patchSchema = createSchema.fork(["title", "body"], (s) => s.optional());
```

## 61: How do you validate an array in Joi?

Use `Joi.array().items(schema)` to check each item. Add `.min()`, `.max()` or `.length()` for size, `.unique()` to reject duplicates, and `.has(schema)` to require at least one matching item.

```javascript
const tagsSchema = Joi.array()
  .items(Joi.string().max(20))
  .min(1)
  .max(10)
  .unique();
```

## 62: How do you match a string against a pattern in Joi?

Use `.pattern(regex)`. You can add a message for that rule with `.messages({ 'string.pattern.base': '...' })`. Keep the regex simple, because a slow regex can be used for a denial-of-service attack.

```javascript
const codeSchema = Joi.string().pattern(/^[A-Z]{3}-\d{4}$/);
```

## 63: What does trim do in Joi?

`.trim()` removes spaces from the start and end of a string. With `convert` enabled, which is the default, Joi trims the value before it checks the length and returns the trimmed value. Without `convert`, the trim rule only reports an error when extra spaces are present.

## 64: What does lowercase do in Joi?

`.lowercase()` converts the string to lowercase when `convert` is on. `.uppercase()` does the opposite. The returned `value` has the new case, so store that value and not the original input.

## 65: How do you match a string case-insensitively in Joi?

Use `.valid()` with `.insensitive()`, for example `Joi.string().valid('admin', 'user').insensitive()`. The input `ADMIN` passes, but the returned value is the original text, not the matched item.

## 66: How do you accept true-like and false-like strings in Joi?

Use `.truthy()` and `.falsy()` on a boolean schema. For example, `Joi.boolean().truthy('yes', 'on').falsy('no', 'off')` accepts `yes` and `no` from a form. Joi converts them to `true` and `false`.

## 67: How do you validate an integer port in Joi?

Use `Joi.number().port()`. It checks that the value is an integer from 0 to 65535. It is handy for environment variables such as `PORT`.

## 68: How do you validate environment variables with Joi?

Build an object schema, then call `Joi.attempt` or `validate` on `process.env` at startup. Set defaults for optional values, and convert the strings to the right types with `Joi.number()` and `Joi.boolean()`.

```javascript
const envSchema = Joi.object({
  NODE_ENV: Joi.string()
    .valid("development", "test", "production")
    .default("development"),
  PORT: Joi.number().port().default(3000),
  DEBUG: Joi.boolean().default(false),
}).unknown(true);

const env = Joi.attempt(process.env, envSchema);
```

## 69: Why call .unknown(true) on the env schema?

`process.env` has many keys set by the operating system and shell, so an object schema without `.unknown(true)` would reject them. `.unknown(true)` allows the extra keys and still checks the ones you list.

## 70: How do you read the path of a failed field in Joi?

Each entry in `error.details` has a `path` array. Join it with dots to get a string such as `address.city`:

```javascript
const field = error.details[0].path.join(".");
```

## 71: What does error.details contain when abortEarly is false?

It contains one entry for every failed rule across the whole object, in the order Joi checked them. You can group the entries by `path` to build a form-level error map for a UI.

## 72: How do you use an async check with Joi?

Use `.external(async (value, helpers) => {...})` for checks that need I/O, such as looking up a username. External rules run after all the normal rules pass, and they are skipped when the normal rules fail. Use `validateAsync` for schemas with externals. Calling the synchronous `validate` on such a schema throws an error, unless you pass `externals: false`. An external method reports a problem by throwing an error, or by returning a replacement value.

```javascript
const usernameSchema = Joi.string()
  .min(3)
  .external(async (value) => {
    const taken = await userRepo.existsByUsername(value);
    if (taken) {
      throw new Error("Username is taken");
    }
    return value;
  });

await usernameSchema.validateAsync(req.body.username);
```

## 73: Can you use Joi schemas for a PATCH request with class-validator?

Yes, in Joi use `fork`. In class-validator, decorators are not optional by default. Use `@IsOptional()` on each property of a separate update DTO, or generate the update class from the create class with `PartialType` from `@nestjs/mapped-types` or `@nestjs/swagger`.

## 74: How do you validate that one array item has a unique key?

In Joi, use `.unique('id')` on the array, which compares objects by one key. In class-validator, use `@ArrayUnique((item) => item.id)`, which takes a function that picks the value to compare.

## 75: What does Joi.object().pattern do?

`pattern(regex, schema)` validates keys that match a regex, not a fixed key list. Use it for dictionary-like objects, such as a map of language codes to translated text:

```javascript
const translationsSchema = Joi.object().pattern(
  /^[a-z]{2}$/,
  Joi.string().max(500),
);
```

## 76: How do you turn on validation for a whole NestJS app?

Register a global `ValidationPipe` in `main.ts`. It validates every route parameter whose type is a class with decorators, so DTO classes are the usual input type.

```typescript
import { NestFactory } from "@nestjs/core";
import { ValidationPipe } from "@nestjs/common";
import { AppModule } from "./app.module";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      forbidNonWhitelisted: true,
      transform: true,
    }),
  );
  await app.listen(3000);
}
bootstrap();
```

`ValidationPipe` loads `class-validator` and `class-transformer` at runtime, so both packages must be installed in the project.

## 77: What is the difference between whitelist and forbidNonWhitelisted?

`whitelist: true` removes any property that has no class-validator decorator, without an error. `forbidNonWhitelisted: true` also rejects the request if such a property is present. It only works together with `whitelist: true`. Turn on both when you want to reject unexpected input instead of silently dropping it.

## 78: What does transform: true do in the NestJS ValidationPipe?

With `transform: true`, the pipe returns a class instance of the DTO to your handler instead of the raw body. Types are converted, so a `@Type(() => Number)` property gets a number. Without it, the handler still gets the plain request data after validation.

## 79: Does the ValidationPipe validate query and path parameters?

Yes. The pipe runs for `@Body()`, `@Query()` and `@Param()`, as long as the parameter has a class type with decorators. Use a DTO class for query values and add `@Type(() => Number)` to number fields, since query values arrive as strings.

## 80: How do you change the error response from the ValidationPipe?

Pass an `exceptionFactory` option. It receives the array of `ValidationError` objects and returns an exception, so you can change the response shape:

```typescript
new ValidationPipe({
  exceptionFactory: (errors) =>
    new BadRequestException(
      errors.map((e) => ({
        field: e.property,
        messages: Object.values(e.constraints ?? {}),
      })),
    ),
});
```

You can also change the status code with `errorHttpStatusCode`, which defaults to 400.

## 81: How do you write a custom class-validator decorator?

Use `registerDecorator` with a validator object. Its `validate` method returns `true` for a valid value and `false` otherwise. Give the decorator a message through the `defaultMessage` option.

```typescript
import { registerDecorator, ValidationOptions } from "class-validator";

export function IsEvenNumber(options?: ValidationOptions) {
  return function (object: object, propertyName: string) {
    registerDecorator({
      name: "isEvenNumber",
      target: object.constructor,
      propertyName,
      options,
      validator: {
        validate(value: unknown) {
          return typeof value === "number" && value % 2 === 0;
        },
        defaultMessage() {
          return "value must be an even number";
        },
      },
    });
  };
}
```

## 82: How do you write an async custom validator in class-validator?

Create a class that implements `ValidatorConstraintInterface` and mark it with `@ValidatorConstraint({ async: true })`. Its `validate` method returns a promise. Attach it to a property with `@Validate(ClassName)`. Call `validate()`, not `validateSync()`, when async checks are present.

```typescript
import {
  ValidatorConstraint,
  ValidatorConstraintInterface,
  Validate,
} from "class-validator";

@ValidatorConstraint({ name: "uniqueEmail", async: true })
class UniqueEmailConstraint implements ValidatorConstraintInterface {
  async validate(email: string): Promise<boolean> {
    const exists = await userRepo.existsByEmail(email);
    return !exists;
  }
}

class SignupDto {
  @Validate(UniqueEmailConstraint)
  email!: string;
}
```

## 83: How do you use NestJS dependency injection inside a class-validator constraint?

Call `useContainer` from class-validator with the Nest container, so Nest creates the constraint class and injects its dependencies. Use `fallbackOnErrors: true` so built-in validators still work for classes that Nest does not manage.

```typescript
import { useContainer } from "class-validator";

const app = await NestFactory.create(AppModule);
useContainer(app.select(AppModule), { fallbackOnErrors: true });
```

The constraint class must be decorated with `@Injectable()` and listed as a provider in a module.

## 84: What is the job of @Exclude and @Expose in class-transformer?

`@Exclude()` removes a property when you convert a class instance to a plain object with `instanceToPlain`. `@Expose()` adds a property that is not in the plain input, often a getter. Use them to control what the API returns, such as hiding a password hash.

## 85: How does @Transform work in class-transformer?

`@Transform(({ value }) => ...)` runs a function on the property value during conversion. Use it to trim strings or parse a custom date format before validation runs. The transform runs on `plainToInstance`, so it is applied before class-validator checks the field.

```typescript
import { Transform } from "class-transformer";
import { IsEmail } from "class-validator";

class LoginDto {
  @Transform(({ value }) =>
    typeof value === "string" ? value.trim().toLowerCase() : value,
  )
  @IsEmail()
  email!: string;
}
```

## 86: Why do decorators not work in my TypeScript project?

Decorators are still an experimental feature in TypeScript. class-validator expects the legacy decorator form, so set `"experimentalDecorators": true` in `tsconfig.json`. Nest's default config already sets it. If a decorator runs but the rule has no effect, check that the class is passed to `validate()` as an instance.

## 87: Does ValidationPipe work outside HTTP routes?

Yes. The same pipe can be used on microservice message handlers and WebSocket gateways, with `@Payload()` or `@MessageBody()`. Each input type that is a class with decorators is checked the same way.

## 88: How do you unit test a DTO class?

Create the instance with `plainToInstance`, call `validate()`, and check the returned array. Test one valid input and one invalid input per rule. This is fast and does not need a running server.

```typescript
const dto = plainToInstance(CreateUserDto, { name: "" });
const errors = await validate(dto);
expect(errors.length).toBeGreaterThan(0);
```

## 89: How do you unit test a Joi schema?

Call `schema.validate()` with a valid input and check that `error` is `undefined`. Then call it with several bad inputs and check the `type` of the first error detail, such as `string.min` or `any.required`. Testing by error type is more stable than testing message text.

## 90: What happens when you give a Joi.number() an input such as 'abc'?

Joi returns an error with the type `number.base`, and the message says the value must be a number. Joi does not return `NaN`, so the value you use after validation is never an invalid number.

## 91: How does Joi.date() accept input?

With `convert` on, `Joi.date()` accepts a `Date` object, a number of milliseconds, and most date strings. Add `.iso()` to accept only ISO 8601 strings. It is safer for public APIs, because loose date formats are hard to parse the same way in every environment.

## 92: What does .strip() do in Joi?

`.strip()` removes a key from the returned value, but still validates it. It is useful for a field such as `confirmPassword`, which you check against another field and then do not want to store.

## 93: How do you combine two Joi object schemas?

Call `.concat()` on one schema with the other. Both must be the same base type, so you can merge two object schemas. Keys in the second schema override the same keys in the first.

```javascript
const baseSchema = Joi.object({ id: Joi.string().uuid().required() });
const userSchema = baseSchema.concat(
  Joi.object({ name: Joi.string().required() }),
);
```

## 94: How do you use a conditional rule with several values in Joi?

Use the `is` option with a schema instead of a single value. `Joi.valid()` matches any of several values, so one condition can cover a group of options:

```javascript
const shippingSchema = Joi.object({
  method: Joi.string().valid("pickup", "courier", "post").required(),
  address: Joi.any().when("method", {
    is: Joi.valid("courier", "post"),
    then: Joi.object().required(),
    otherwise: Joi.forbidden(),
  }),
});
```

## 95: How do you make a nested class-validator object optional?

Put `@IsOptional()` above `@ValidateNested()` and `@Type()`. When the value is `null` or `undefined`, class-validator skips the nested check. If the value is present, every rule in the nested class runs.

## 96: Does Joi know the TypeScript type of a schema?

No. Joi does not infer static types from a schema the way Zod does. For Joi 17, install `@types/joi` for the typings. For Joi 18, check the package for bundled types before you add a separate type package. In either case, write an interface for the validated data and keep it in sync with the schema.

## 97: How do you keep validation messages in one language or translate them?

In Joi, put the text in `.messages()` or in a shared map of error codes, and set it per schema or per call. In class-validator, a message can be a function that receives `ValidationArguments`, so you can read the property name and pick a translated string. Keep the translation keys stable so the text can change without code changes.

## 98: Should you create schemas inside a request handler?

No. Build schemas once at module load and reuse them. Creating a schema on each request wastes work and makes the code harder to read. The schema objects are immutable, so sharing one across requests is safe.

## 99: What does Joi.any().custom() expect the function to return?

It should return the value, possibly converted, to accept it. To reject it, call `helpers.error()` with an error code and return that result. Returning the value explicitly on success keeps the function's behavior easy to read.

## 100: What is a good way to organize validation code in a Node.js project?

Keep one folder for schemas or DTOs, one file per resource, and a single middleware or pipe that applies them. Export types next to the schemas. Validate at the edge of the system, where input arrives, and pass the validated, typed data inward. This keeps business code free of checks on raw input.

# Advanced Questions (101-150)

## 101: How do Joi schemas handle immutability, and why does it matter?

Every chained method on a Joi schema returns a new schema, and the original is left alone. `Joi.string()` and `Joi.string().min(3)` are two separate objects. This means a shared base schema can be extended in several places without one change leaking into the others. It also means you have to keep the result of a chain. A line such as `schema.min(3)` on its own does nothing.

## 102: How do Joi references resolve, and what are the options for them?

A plain `Joi.ref('a')` resolves against the sibling key `a`. Reference paths can also point up to an ancestor object or to the root, using the path prefixes described in the Joi API docs. `Joi.ref('$name')` reads a value from the `context` option that you pass to `validate`. Use context values for things that are not part of the input, such as the current user's ID or the time the request started.

## 103: How do per-call options and schema-level preferences interact in Joi?

Options passed to `validate` apply to the whole schema tree, including nested schemas. `.prefs()` sets options on one schema, and it is more specific. Use it when one nested object needs different behavior, such as allowing unknown keys, while the rest of the tree stays strict.

## 104: How do you describe a recursive structure, like a tree, in Joi?

Give the schema an id with `.id('node')`, then refer to it inside itself with `Joi.link('#node')`. This builds a recursive schema without infinite nesting. Keep the depth in mind, because a payload that is deeply nested can take a long time to check. Set a size or depth limit at the HTTP layer as well.

## 105: What is the risk with regular expressions in Joi schemas?

A regex that has nested quantifiers, such as `(a+)+$`, can take exponential time on a crafted input. This is called ReDoS. Joi runs the regex synchronously, so one bad request can block the event loop. Use simple patterns, check the length of the input with `.max()` before the pattern runs, and test the regex with long inputs.

## 106: Why should you use the validated value and not the original request body?

The returned `value` can contain defaults, converted types, trimmed strings, and removed keys with `stripUnknown` or `.strip()`. If the handler reads the original body, it can see a string where a number was expected, or a field that should have been removed. Always pass the returned `value` to the next step, and never merge the raw input into a database object.

## 107: How does Joi.any().custom() differ from the external rules in Joi?

`custom` is synchronous. It runs in both `validate` and `validateAsync`. `external` is asynchronous, runs only after the rest of the schema passes, and works only with `validateAsync`. Use `custom` for pure checks on the value, and `external` for checks that need a database or an HTTP call.

## 108: What does the @standard-schema/spec dependency in Joi 18 mean?

Standard Schema is a shared TypeScript interface that schema libraries can implement, so tools can accept a schema from any library. Joi 18 lists `@standard-schema/spec` as a dependency. Check the Joi 18 docs for how this is used before you depend on it in your own code, since the exact integration can change between releases.

## 109: What can go wrong with class-validator metadata when two copies of the package are installed?

class-validator stores decorator metadata in a global store. If one package version registers the metadata and another version reads it, the rules can be missing and validation passes when it should fail. This often happens in monorepos or when a library bundles its own copy. Check with `npm ls class-validator` and keep one copy in the project.

## 110: Why is an async uniqueness check in class-validator not enough to guarantee uniqueness?

Two requests can check at the same time and both see the email as free. Both then insert it. The check is useful for a clear error message, but only a unique index in the database can stop duplicates under concurrency. Handle the database error and return the same 409 or 400 response as the validator.

## 111: How does the NestJS ValidationPipe decide what to validate?

The pipe reads the parameter's `metatype`, which Nest gets from the emitted type metadata. It skips built-in types such as `String`, `Number` and `Boolean`, and skips parameters that have no metatype. A class is validated only when it is not a built-in type. This is why `emitDecoratorMetadata` must be on for the pipe to see the DTO class.

## 112: How should validation errors be shaped for API clients?

Return a stable shape with a machine-readable code, the field path, and a short message. Do not return stack traces, database names, or internal paths such as `src/models/user.ts`. In Joi, map `error.details` to your own shape. In NestJS, use `exceptionFactory` to change what class-validator errors look like.

## 113: What changed in class-validator 0.14 that can break an upgrade from 0.13?

`forbidUnknownValues` is now `true` by default. A plain object or a class with no decorators fails validation unless you pass `forbidUnknownValues: false`. The `@NestedValidation` behavior also changed, so errors now belong to the correct child object. Run your tests after the upgrade, and check any code that validates objects from `plainToInstance` that have no matching decorators.

## 114: What changed in class-validator 0.15 that might break an upgrade?

The 0.15.1 release added an options argument to `@IsIBAN()`, so code that passes an argument to it can break, according to the changelog. The release also added a `validateIf` option that works on all validators, and new validators such as `@IsISO6391()`. Check your use of `@IsIBAN()` after upgrading.

## 115: How do you plan an upgrade from Joi 17 to Joi 18?

Check that the runtime is Node.js 20 or later, since the Joi 18 package declares that engine. Read the release notes for any API changes, then run the full test suite with the new version. Pin the version in `package.json` and upgrade in a separate commit so a bad change is easy to revert.

## 116: How do you validate a payload that can be one of several subtypes in class-validator?

Use class-transformer's `discriminator` option on `@Type()`. It reads a property such as `type` and creates the right subclass. Each subclass has its own decorators. Mark the property with `@ValidateNested()`, and set `keepDiscriminatorProperty: true` if the handler still needs the `type` field.

```typescript
import { Type } from "class-transformer";
import { IsIn, IsString, ValidateNested } from "class-validator";

class Payment {
  @IsIn(["card", "bank"])
  type!: string;
}

class CardPayment extends Payment {
  @IsString()
  cardToken!: string;
}

class BankPayment extends Payment {
  @IsString()
  iban!: string;
}

class CheckoutDto {
  @ValidateNested()
  @Type(() => Payment, {
    keepDiscriminatorProperty: true,
    discriminator: {
      property: "type",
      subTypes: [
        { value: CardPayment, name: "card" },
        { value: BankPayment, name: "bank" },
      ],
    },
  })
  payment!: CardPayment | BankPayment;
}
```

## 117: How do you handle partial updates in class-validator without making every field optional by hand?

Generate an update DTO from the create DTO with `PartialType` from `@nestjs/mapped-types` or `@nestjs/swagger`. It makes every field optional but keeps the rules for the values that are sent. Remember that `@IsOptional()` skips `null` as well as `undefined`, so decide whether a PATCH may clear a field with `null`, and validate that case on purpose.

## 118: How do you write a cross-field rule in class-validator?

class-validator has no built-in reference to another property. Write a custom constraint and read the other value from `ValidationArguments.object`. The `object` argument is the whole instance, so the rule can compare two fields.

```typescript
import {
  ValidationArguments,
  ValidatorConstraint,
  ValidatorConstraintInterface,
} from "class-validator";

@ValidatorConstraint({ name: "matchesField" })
class MatchesFieldConstraint implements ValidatorConstraintInterface {
  validate(value: unknown, args: ValidationArguments): boolean {
    const [relatedField] = args.constraints as [string];
    return value === (args.object as Record<string, unknown>)[relatedField];
  }
}
```

## 119: Where in a layered app should validation happen?

Validate at the edge, in the controller or the route, where raw input arrives. The service layer should trust typed input from the edge and enforce business rules, such as "an order cannot be cancelled after shipping". Mixing the two layers makes errors harder to trace and tends to duplicate checks.

## 120: How do you validate a large import file where each row can fail?

Parse the file in a stream or in batches. Validate each row on its own, and collect the row number and errors for every failed row, instead of stopping at the first one. Return a report with the valid rows accepted and the failed rows listed. In Joi, use `abortEarly: false` for each row. In class-validator, call `validate()` per instance and keep the results.

## 121: What affects the cost of validating large payloads?

The work grows with the number of nested objects and array items, and with the number of rules on each field. `abortEarly: false` checks more rules, so it costs more when many fields are bad. class-transformer conversion adds a second pass over the data. Set a body size limit before the parser runs, and measure with realistic payloads before tuning.

## 122: How do you measure the cost of validation in a Node.js service?

Run the same schema or DTO against a set of realistic inputs in a loop, and measure the time with `process.hrtime.bigint()` or `console.time`. Compare the valid and invalid cases separately, since invalid input often costs more when errors are built. Test with the real payload sizes that your clients send.

## 123: When would you pick Joi over Zod?

Pick Joi when you want a runtime schema in plain JavaScript without a TypeScript build step, when the schema is built or changed at runtime, or when the team already uses hapi or Joi. Zod is better when you want static types inferred from the schema, and you want to share one schema with TypeScript front-end code. Both are good choices. The main question is whether you need types from the schema or rules built at runtime.

## 124: When would you pick class-validator over Zod?

Pick class-validator when the app is built on NestJS or another framework that already uses decorator-based DTOs, because the framework's pipes, Swagger integration and mapped types all expect classes. Zod fits better in a function-based codebase, or when the same schema must run in the browser without decorators.

## 125: How do you log validation failures without leaking personal data?

Log the field path, the error type and a request ID. Do not log the full input, because it can contain passwords, tokens or personal data. If you need the value for debugging, redact the sensitive fields before the log call, and keep the logs on a short retention schedule.

## 126: How do you check a cross-field rule that depends on the signed-in user?

Joi can pass request context through the `context` option, and a rule can read it with `Joi.ref('$userId')`. In class-validator, pass the context through a custom constraint's `validate` arguments or check it in a service method. Keep the rule in one place, because a rule that depends on the current user is also a business rule.

## 127: How do you handle unknown fields from a third-party webhook?

Choose between `unknown(true)` and `stripUnknown`. `unknown(true)` keeps extra fields in the value, which helps if your code reads them later. `stripUnknown` drops them, which keeps the data small and safe. For a webhook that adds fields over time, allow unknown keys but validate only the fields you use, so the provider can add data without breaking your service.

## 128: How do you validate GraphQL input in NestJS with class-validator?

Use the same `ValidationPipe` with the `@Args()` input types. NestJS GraphQL uses the class-based input type as the DTO, so the decorators on that class apply. Keep the GraphQL schema and the validation rules in sync, because the GraphQL type system cannot express all the rules that class-validator checks.

## 129: How do you validate outgoing data, such as an API response?

Request validation is the common case. For responses, you can validate in tests or in a development mode to catch a handler that returns the wrong shape. Keep this out of the hot path in production unless the cost is low, and prefer typed response DTOs plus tests over runtime checks on every response.

## 130: How do you validate dates for a user in a different time zone?

Accept an ISO 8601 string with an offset, such as `2026-12-09T10:00:00+02:00`, and convert it to UTC with the offset applied. A date-only string such as `2026-12-09` has no time zone, so decide what it means before you store it. Joi's `date().iso()` and class-validator's `@IsISO8601()` check the format, but they do not decide the business meaning of the time zone.

## 131: What does number.unsafe() do in Joi?

By default, `Joi.number()` rejects numbers outside the safe integer range, which is `Number.MAX_SAFE_INTEGER`. Use `.unsafe()` to allow them. It only matters when the value is used as a plain JavaScript number. For IDs or money amounts beyond that range, store and read them as strings, or as `BigInt`, instead.

## 132: What does .precision() do in Joi?

`Joi.number().precision(2)` limits the number of decimal places. It is useful for money values sent as numbers. For money, many teams use integer cents instead, because decimal floating-point numbers cannot store every decimal exactly.

## 133: How do Joi rules run when there are many keys in an object?

With `abortEarly` set to `false`, you get every error, but the list order is not a contract you should build logic on. When you show errors in a UI, group them by `path` so each field shows its own messages. Do not rely on the order of the request body either, because JSON key order is not something your schema controls.

## 134: How do you use Joi with the hapi framework?

hapi accepts a Joi schema directly in the route config, under `options.validate`, with keys such as `payload`, `query` and `params`. hapi calls `failAction` when validation fails, which you can customize. This is the most direct use of Joi, and it is a good reference when you compare it with an Express middleware.

## 135: How do you avoid double validation in a request flow?

Validate once at the edge, then pass typed data to the next layer. If a service must be callable from other code paths, validate at its public method and mark the input type clearly. Repeated checks in every layer make the code slower and hide where the real rule lives.

## 136: How do you reject extra input in a public API without breaking old clients?

Turn on `forbidNonWhitelisted` or `unknown(false)` for new fields that you add to a version. Keep older versions of the DTO if clients are still sending fields you no longer use. Versioned DTO classes or schemas make the rules for each version clear.

## 137: Is validation enough to protect against XSS?

No. Validation checks the shape and format of the input. It does not escape HTML. Use output encoding in the template or front-end framework, and a sanitizer for rich text. Keep the validation and the escaping separate, because each handles a different risk.

## 138: How do you enforce a rule that needs several database rows at once?

Use a database transaction with a constraint or a lock. A validator that reads a value and then writes it has a race condition. For example, a rule that a user can have only three active sessions needs a transaction with a count and an insert, or a database trigger. The validator alone cannot make the check safe.

## 139: How do you validate a message from a queue whose producer may be on an older version?

Add a version field to the message and keep one schema or DTO per version. Route each message to the right validator. Reject unknown versions with a dead-letter queue, so you can inspect them later and do not lose them.

## 140: What is the difference between an allowlist and a denylist for input fields?

An allowlist lists the fields that are accepted, and everything else is rejected or removed. A denylist lists fields that are blocked, and everything else is accepted. Allowlists are safer, because a new sensitive field is blocked by default. Joi's object schema works as an allowlist, and class-validator's `whitelist` option does the same thing.

## 141: How does a mass assignment bug happen, and how does validation help?

A handler copies the whole request body into a model, so a client can set fields like `role` or `isAdmin`. Validation with an allowlist stops this, because those keys are rejected or removed before the copy. You still need the handler to pick the fields it writes, because a schema can change over time.

## 142: How do you test a schema with many possible inputs?

Use property-based testing with a library such as `fast-check`. Generate random valid inputs and check that they pass, then generate random invalid inputs and check that they fail with the expected error type. This finds edge cases that hand-written examples miss, such as empty strings and very long values.

## 143: What is the role of a body size limit when you validate input?

Validation runs after the body is parsed. Parsing a very large body uses memory and CPU before any rule runs. Set a limit in the body parser, such as `express.json({ limit: '100kb' })`, so oversized requests are rejected early. Validation is not a replacement for this limit.

## 144: Why might an external rule in Joi be a bad design?

External rules run after the other rules, so an expensive check runs only for inputs that already pass the cheap checks, which is good. But if the external check is the only guard for a unique value, two requests can both pass it. External checks are fine for early feedback, but the database constraint must enforce the final rule.

## 145: How would you move a service from class-validator to Joi without a big rewrite?

Start with the new endpoints. Write Joi schemas beside the existing DTOs, validate the same input in both for a short time, and compare the results in logs. Once the results match, switch the route to Joi and remove the old DTO. Keep the response shapes the same, so clients do not notice the change.

## 146: How do you share validation rules between a backend and a browser app?

Joi runs in the browser, so the same schema can check a form and the API request. class-validator needs decorators and metadata, which are harder to ship to the browser and need extra setup. For a shared rule set, put the schema in a package with no Node-only code, and import it in both places.

## 147: What should you check before you trust a validated number for money?

Check the currency, the range, and the precision. Reject values with more decimal places than the currency allows, and set a maximum. Store the amount in the smallest unit, such as cents, and use `BigInt` or integers for large amounts. Validation can confirm the format, but the business rules about limits belong in the service.

## 148: How do you design error codes that stay stable across library upgrades?

Use your own error codes, and map Joi or class-validator messages to them. Library messages change between versions, and a client that matches on text breaks. Keep the mapping in one file, so a change to the library only touches that file.

## 149: How do you handle a field that can be null in the database but must be a non-empty string in the API?

Make the API rule explicit. In Joi, use `.allow(null)` or `.optional()` with a clear rule for the empty case. In class-validator, use `@IsOptional()` for null and undefined, plus `@IsNotEmpty()` on the value when it is present. Document the difference between an absent field and a null field, because clients often treat them as the same thing.

## 150: How would you pick a validation approach for a new team project?

Start from the stack. In NestJS, use class-validator with the built-in pipe unless the team strongly prefers schemas. In an Express or hapi app, Joi is a direct choice. For a TypeScript project with a shared front end, Zod can give static types from one schema. Whatever you pick, validate at the edge, pass the validated value inward, keep rules for each field in one place, and test the rules with real invalid inputs.
