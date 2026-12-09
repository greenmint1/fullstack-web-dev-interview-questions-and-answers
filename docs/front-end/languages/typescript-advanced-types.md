# TypeScript Advanced Types Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions about the TypeScript type system: 50 easy, 50 moderate and 50 advanced. The answers target TypeScript 7.0, the current stable release, which ships the compiler rewritten in Go. The type features covered here (conditional types, mapped types, template literal types, const type parameters, NoInfer and satisfies) behave the same in TypeScript 7.0 as they did in the 5.x line.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a generic type parameter and why use one?](#1-what-is-a-generic-type-parameter-and-why-use-one)
- [2: How does a generic constraint work?](#2-how-does-a-generic-constraint-work)
- [3: What is the difference between a type alias and an interface?](#3-what-is-the-difference-between-a-type-alias-and-an-interface)
- [4: What does the keyof operator return?](#4-what-does-the-keyof-operator-return)
- [5: What is an indexed access type?](#5-what-is-an-indexed-access-type)
- [6: What does typeof do in a type position?](#6-what-does-typeof-do-in-a-type-position)
- [7: What is a literal type?](#7-what-is-a-literal-type)
- [8: How do you narrow a union type?](#8-how-do-you-narrow-a-union-type)
- [9: What does the never type mean?](#9-what-does-the-never-type-mean)
- [10: What is the difference between any and unknown?](#10-what-is-the-difference-between-any-and-unknown)
- [11: What does the satisfies operator do?](#11-what-does-the-satisfies-operator-do)
- [12: What does as const do?](#12-what-does-as-const-do)
- [13: What does the Partial utility type do?](#13-what-does-the-partial-utility-type-do)
- [14: What does the Required utility type do?](#14-what-does-the-required-utility-type-do)
- [15: What does the Readonly utility type do?](#15-what-does-the-readonly-utility-type-do)
- [16: How does the Pick utility type work?](#16-how-does-the-pick-utility-type-work)
- [17: How does the Omit utility type work?](#17-how-does-the-omit-utility-type-work)
- [18: How does the Record utility type work?](#18-how-does-the-record-utility-type-work)
- [19: What do Exclude and Extract do?](#19-what-do-exclude-and-extract-do)
- [20: What does the NonNullable utility type do?](#20-what-does-the-nonnullable-utility-type-do)
- [21: What do ReturnType and Parameters do?](#21-what-do-returntype-and-parameters-do)
- [22: What is a type predicate?](#22-what-is-a-type-predicate)
- [23: What is an assertion function?](#23-what-is-an-assertion-function)
- [24: What is a discriminated union?](#24-what-is-a-discriminated-union)
- [25: What is a conditional type?](#25-what-is-a-conditional-type)
- [26: What is a mapped type?](#26-what-is-a-mapped-type)
- [27: What are template literal types?](#27-what-are-template-literal-types)
- [28: What is the difference between an array and a readonly array?](#28-what-is-the-difference-between-an-array-and-a-readonly-array)
- [29: What is an index signature?](#29-what-is-an-index-signature)
- [30: What is declaration merging for interfaces?](#30-what-is-declaration-merging-for-interfaces)
- [31: What does the infer keyword do?](#31-what-does-the-infer-keyword-do)
- [32: What are labeled tuples and optional tuple elements?](#32-what-are-labeled-tuples-and-optional-tuple-elements)
- [33: What is a default for a generic type parameter?](#33-what-is-a-default-for-a-generic-type-parameter)
- [34: How do you write function overloads?](#34-how-do-you-write-function-overloads)
- [35: What is a type-only import?](#35-what-is-a-type-only-import)
- [36: What does the Awaited utility type do?](#36-what-does-the-awaited-utility-type-do)
- [37: What do the string manipulation types do?](#37-what-do-the-string-manipulation-types-do)
- [38: What is structural typing?](#38-what-is-structural-typing)
- [39: What is the excess property check?](#39-what-is-the-excess-property-check)
- [40: Which compiler flags matter most for type-level work?](#40-which-compiler-flags-matter-most-for-type-level-work)
- [41: What does exactOptionalPropertyTypes change?](#41-what-does-exactoptionalpropertytypes-change)
- [42: What does strictNullChecks do?](#42-what-does-strictnullchecks-do)
- [43: What is a branded type?](#43-what-is-a-branded-type)
- [44: What is the difference between a generic function and a generic type?](#44-what-is-the-difference-between-a-generic-function-and-a-generic-type)
- [45: When do you write a generic interface?](#45-when-do-you-write-a-generic-interface)
- [46: How does TypeScript infer generic types from arguments?](#46-how-does-typescript-infer-generic-types-from-arguments)
- [47: Why does Object.keys return string instead of the exact keys?](#47-why-does-objectkeys-return-string-instead-of-the-exact-keys)
- [48: Why is a type assertion unsafe?](#48-why-is-a-type-assertion-unsafe)
- [49: What is the this parameter in a function type?](#49-what-is-the-this-parameter-in-a-function-type)
- [50: How does satisfies differ from as?](#50-how-does-satisfies-differ-from-as)

### Moderate Questions (51-100)

- [51: What is a distributive conditional type?](#51-what-is-a-distributive-conditional-type)
- [52: How do you stop a conditional type from distributing?](#52-how-do-you-stop-a-conditional-type-from-distributing)
- [53: How does infer with extends work?](#53-how-does-infer-with-extends-work)
- [54: How do you parse a string with template literal types?](#54-how-do-you-parse-a-string-with-template-literal-types)
- [55: What is key remapping in a mapped type?](#55-what-is-key-remapping-in-a-mapped-type)
- [56: How do you keep only the keys whose value has a certain type?](#56-how-do-you-keep-only-the-keys-whose-value-has-a-certain-type)
- [57: What do the plus and minus modifiers do in a mapped type?](#57-what-do-the-plus-and-minus-modifiers-do-in-a-mapped-type)
- [58: How do you write a deep Readonly type?](#58-how-do-you-write-a-deep-readonly-type)
- [59: How do you write a DeepPartial type?](#59-how-do-you-write-a-deeppartial-type)
- [60: How do you type event handler props from a plain object type?](#60-how-do-you-type-event-handler-props-from-a-plain-object-type)
- [61: How do you extract route parameter names from a path type?](#61-how-do-you-extract-route-parameter-names-from-a-path-type)
- [62: How do you flatten a nested array type?](#62-how-do-you-flatten-a-nested-array-type)
- [63: What is a tail-recursive conditional type?](#63-what-is-a-tail-recursive-conditional-type)
- [64: What are variadic tuple types?](#64-what-are-variadic-tuple-types)
- [65: How do you turn a tuple into a union?](#65-how-do-you-turn-a-tuple-into-a-union)
- [66: How do you turn a union into an intersection?](#66-how-do-you-turn-a-union-into-an-intersection)
- [67: How do overloads work with generic functions?](#67-how-do-overloads-work-with-generic-functions)
- [68: What does a const type parameter do?](#68-what-does-a-const-type-parameter-do)
- [69: What does NoInfer do?](#69-what-does-noinfer-do)
- [70: How do you combine as const with satisfies?](#70-how-do-you-combine-as-const-with-satisfies)
- [71: What is a branded type and why use one?](#71-what-is-a-branded-type-and-why-use-one)
- [72: How do you make a brand that cannot be guessed?](#72-how-do-you-make-a-brand-that-cannot-be-guessed)
- [73: How do you write a generic type guard?](#73-how-do-you-write-a-generic-type-guard)
- [74: How do you write a generic assertion function?](#74-how-do-you-write-a-generic-assertion-function)
- [75: What do covariance and contravariance mean for types?](#75-what-do-covariance-and-contravariance-mean-for-types)
- [76: What do the in and out variance annotations do?](#76-what-do-the-in-and-out-variance-annotations-do)
- [77: What does ReturnType return for a generic function?](#77-what-does-returntype-return-for-a-generic-function)
- [78: How does Awaited help with async helpers?](#78-how-does-awaited-help-with-async-helpers)
- [79: How do you type an event emitter from one event map?](#79-how-do-you-type-an-event-emitter-from-one-event-map)
- [80: How do you get the keys of an object value as a type?](#80-how-do-you-get-the-keys-of-an-object-value-as-a-type)
- [81: How do you make a switch on a union exhaustive?](#81-how-do-you-make-a-switch-on-a-union-exhaustive)
- [82: How do you get the union of value types from a union of objects?](#82-how-do-you-get-the-union-of-value-types-from-a-union-of-objects)
- [83: Why is the Function type unsafe to call?](#83-why-is-the-function-type-unsafe-to-call)
- [84: How do you write a typed Object.entries helper?](#84-how-do-you-write-a-typed-objectentries-helper)
- [85: How do you constrain a generic class?](#85-how-do-you-constrain-a-generic-class)
- [86: How does a generic default interact with inference?](#86-how-does-a-generic-default-interact-with-inference)
- [87: How does the in operator narrow a union?](#87-how-does-the-in-operator-narrow-a-union)
- [88: How do you type a reducer with discriminated actions?](#88-how-do-you-type-a-reducer-with-discriminated-actions)
- [89: How do you add a method to a built-in type with module augmentation?](#89-how-do-you-add-a-method-to-a-built-in-type-with-module-augmentation)
- [90: Can keyof return number and symbol keys?](#90-can-keyof-return-number-and-symbol-keys)
- [91: How does a template literal type combine two unions?](#91-how-does-a-template-literal-type-combine-two-unions)
- [92: How do you drop keys with a name pattern in a mapped type?](#92-how-do-you-drop-keys-with-a-name-pattern-in-a-mapped-type)
- [93: How do you get only the method names of a type?](#93-how-do-you-get-only-the-method-names-of-a-type)
- [94: How do you write a typed pick helper for several keys?](#94-how-do-you-write-a-typed-pick-helper-for-several-keys)
- [95: Why does a mutable variable widen a literal type?](#95-why-does-a-mutable-variable-widen-a-literal-type)
- [96: What is an impossible intersection?](#96-what-is-an-impossible-intersection)
- [97: How do you return a different type based on a literal argument?](#97-how-do-you-return-a-different-type-based-on-a-literal-argument)
- [98: How do you turn a runtime list of values into a union type?](#98-how-do-you-turn-a-runtime-list-of-values-into-a-union-type)
- [99: What is the difference between a Record with literal keys and an index signature?](#99-what-is-the-difference-between-a-record-with-literal-keys-and-an-index-signature)
- [100: What are the trade-offs of very large unions?](#100-what-are-the-trade-offs-of-very-large-unions)

### Advanced Questions (101-150)

- [101: Why does a conditional type on a generic parameter stay unresolved?](#101-why-does-a-conditional-type-on-a-generic-parameter-stay-unresolved)
- [102: What is the "Type instantiation is excessively deep" error?](#102-what-is-the-type-instantiation-is-excessively-deep-error)
- [103: How do you emulate higher-kinded types in TypeScript?](#103-how-do-you-emulate-higher-kinded-types-in-typescript)
- [104: How do you type a builder that accumulates information?](#104-how-do-you-type-a-builder-that-accumulates-information)
- [105: How do you type all dot-notation paths of an object?](#105-how-do-you-type-all-dot-notation-paths-of-an-object)
- [106: How do you get the value type at a dot-notation path?](#106-how-do-you-get-the-value-type-at-a-dot-notation-path)
- [107: How do you do arithmetic on types?](#107-how-do-you-do-arithmetic-on-types)
- [108: How do you split a string into a tuple at the type level?](#108-how-do-you-split-a-string-into-a-tuple-at-the-type-level)
- [109: How do you type a curry function?](#109-how-do-you-type-a-curry-function)
- [110: How do variadic tuple types help with a function like Promise.all?](#110-how-do-variadic-tuple-types-help-with-a-function-like-promiseall)
- [111: How does inference handle several candidates in parameter positions?](#111-how-does-inference-handle-several-candidates-in-parameter-positions)
- [112: How does TypeScript measure the variance of a generic type?](#112-how-does-typescript-measure-the-variance-of-a-generic-type)
- [113: Why is an array of a subtype assignable to an array of its supertype?](#113-why-is-an-array-of-a-subtype-assignable-to-an-array-of-its-supertype)
- [114: Why are method parameters bivariant but function properties are not?](#114-why-are-method-parameters-bivariant-but-function-properties-are-not)
- [115: How does the this return type help with class hierarchies?](#115-how-does-the-this-return-type-help-with-class-hierarchies)
- [116: How do you force a record to cover every member of a union?](#116-how-do-you-force-a-record-to-cover-every-member-of-a-union)
- [117: How do you type a select function that returns only the chosen columns?](#117-how-do-you-type-a-select-function-that-returns-only-the-chosen-columns)
- [118: What does "parse, do not validate" mean in types?](#118-what-does-parse-do-not-validate-mean-in-types)
- [119: How do you keep a brand from being forged outside its module?](#119-how-do-you-keep-a-brand-from-being-forged-outside-its-module)
- [120: What does isolatedDeclarations do?](#120-what-does-isolateddeclarations-do)
- [121: Why can satisfies give better inference than an annotation?](#121-why-can-satisfies-give-better-inference-than-an-annotation)
- [122: What makes type checking slow, and how do you reduce it?](#122-what-makes-type-checking-slow-and-how-do-you-reduce-it)
- [123: How do you type a route handler from its path?](#123-how-do-you-type-a-route-handler-from-its-path)
- [124: How does the expected return type affect inference?](#124-how-does-the-expected-return-type-affect-inference)
- [125: What does Parameters return for optional and rest parameters?](#125-what-does-parameters-return-for-optional-and-rest-parameters)
- [126: How do you use NoInfer to stop a default from driving inference?](#126-how-do-you-use-noinfer-to-stop-a-default-from-driving-inference)
- [127: How does TypeScript order inference when a callback is passed?](#127-how-does-typescript-order-inference-when-a-callback-is-passed)
- [128: Does Object.freeze change the type of an object?](#128-does-objectfreeze-change-the-type-of-an-object)
- [129: What does ReturnType return for an overloaded function?](#129-what-does-returntype-return-for-an-overloaded-function)
- [130: How do you write a generic memoize function?](#130-how-do-you-write-a-generic-memoize-function)
- [131: How do you type JSON values recursively?](#131-how-do-you-type-json-values-recursively)
- [132: When does a recursive type alias fail?](#132-when-does-a-recursive-type-alias-fail)
- [133: Why does Omit break a type with an index signature?](#133-why-does-omit-break-a-type-with-an-index-signature)
- [134: Why does a conditional type on boolean give odd results?](#134-why-does-a-conditional-type-on-boolean-give-odd-results)
- [135: What happens when a conditional type receives any?](#135-what-happens-when-a-conditional-type-receives-any)
- [136: What does a distributive conditional type return for never?](#136-what-does-a-distributive-conditional-type-return-for-never)
- [137: Is a generic function assignable to a more specific function type?](#137-is-a-generic-function-assignable-to-a-more-specific-function-type)
- [138: Why is a typed Object.keys wrapper unsound?](#138-why-is-a-typed-objectkeys-wrapper-unsound)
- [139: How would you type an API client from a route map?](#139-how-would-you-type-an-api-client-from-a-route-map)
- [140: How do you type a form from a schema of field kinds?](#140-how-do-you-type-a-form-from-a-schema-of-field-kinds)
- [141: How do you move a JavaScript codebase to strict types without many casts?](#141-how-do-you-move-a-javascript-codebase-to-strict-types-without-many-casts)
- [142: How do you fix an "excessively deep" error in a real project?](#142-how-do-you-fix-an-excessively-deep-error-in-a-real-project)
- [143: How do you check at compile time that two types are equal?](#143-how-do-you-check-at-compile-time-that-two-types-are-equal)
- [144: What is a phantom type parameter?](#144-what-is-a-phantom-type-parameter)
- [145: How would you type translation keys in a large app?](#145-how-would-you-type-translation-keys-in-a-large-app)
- [146: How do you model a state machine so that events match the state?](#146-how-do-you-model-a-state-machine-so-that-events-match-the-state)
- [147: How do you type a component that renders a button or a link?](#147-how-do-you-type-a-component-that-renders-a-button-or-a-link)
- [148: What should you think about before you export advanced types in a library?](#148-what-should-you-think-about-before-you-export-advanced-types-in-a-library)
- [149: How do you review a pull request that adds many advanced types?](#149-how-do-you-review-a-pull-request-that-adds-many-advanced-types)
- [150: What changes for advanced types in TypeScript 7.0?](#150-what-changes-for-advanced-types-in-typescript-70)

---

# Easy Questions (1-50)

## 1: What is a generic type parameter and why use one?

A generic type parameter is a placeholder that gets filled in when a function or type is used. It lets one definition work for many types and still keeps the link between input and output types. Without generics you would use `any` and lose type safety.

```ts
function firstItem<T>(items: T[]): T | undefined {
  return items[0];
}

const n = firstItem([1, 2, 3]); // number | undefined
const s = firstItem(["a", "b"]); // string | undefined
```

## 2: How does a generic constraint work?

A constraint limits which types can fill a type parameter. You write it with `extends`. Inside the function you can use the members that the constraint guarantees.

```ts
interface HasLength {
  length: number;
}

function longest<T extends HasLength>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
}

longest("hello", "hi"); // ok, strings have length
longest([1, 2, 3], [4]); // ok, arrays have length
// @ts-expect-error numbers have no length property
longest(10, 20);
```

## 3: What is the difference between a type alias and an interface?

Both can describe the shape of an object. Interfaces can be declared twice and merged, and they can be extended with `extends`. A type alias can also name unions, tuples, mapped types and conditional types, which an interface cannot do.

## 4: What does the keyof operator return?

`keyof T` gives a union of the property names of `T`, written as literal types.

```ts
type User = { id: number; name: string };
type UserKey = keyof User; // "id" | "name"

function getField<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
```

## 5: What is an indexed access type?

`T["key"]` reads the type of one property. You can pass a union of keys to get a union of value types, and you can use `number` to get the element type of an array.

```ts
type User = { id: number; name: string; tags: string[] };

type Id = User["id"]; // number
type IdOrName = User["id" | "name"]; // number | string
type Tag = User["tags"][number]; // string
```

## 6: What does typeof do in a type position?

In a type position, `typeof` reads the type of a value. It saves you from writing the same shape twice.

```ts
const config = {
  host: "localhost",
  port: 5432,
  ssl: false,
};

type Config = typeof config; // { host: string; port: number; ssl: boolean }
```

## 7: What is a literal type?

A literal type is a type that allows exactly one value, such as `"GET"`, `42` or `true`. You get literal types when you annotate with a specific value, or when you use `const` with a primitive.

```ts
type Method = "GET" | "POST" | "PUT" | "DELETE";

let m: Method = "GET";
// @ts-expect-error PATCH is not in the union
m = "PATCH";
```

## 8: How do you narrow a union type?

Narrowing means checking a value at runtime so TypeScript knows which member of the union it is. The usual tools are `typeof`, `instanceof`, the `in` operator, equality checks and truthiness checks.

```ts
function format(value: string | number): string {
  if (typeof value === "number") {
    return value.toFixed(2);
  }
  return value.trim();
}
```

## 9: What does the never type mean?

`never` is the type of a value that can never happen. Functions that always throw have a `never` return type. It also shows up when an intersection or a narrowing has no possible values. It is useful for exhaustive checks.

```ts
function fail(message: string): never {
  throw new Error(message);
}
```

## 10: What is the difference between any and unknown?

`any` turns off type checking for a value. `unknown` accepts any value, but you have to narrow it before you use it. Use `unknown` for data that comes from outside your code, such as parsed JSON.

```ts
declare const data: unknown;

if (typeof data === "number") {
  console.log(data.toFixed(2)); // ok after narrowing
}
```

## 11: What does the satisfies operator do?

`satisfies` checks that a value matches a type, but it keeps the value's own, more specific type. A type annotation would widen the type to the annotation. `satisfies` does not.

```ts
type Palette = Record<string, string | number[]>;

const palette = {
  red: "#f00",
  green: [0, 255, 0],
} satisfies Palette;

palette.green.map((n) => n * 2); // ok, green is known to be number[]
```

## 12: What does as const do?

`as const` makes a literal expression readonly and narrows each value to its literal type. An array becomes a readonly tuple.

```ts
const routes = ["home", "about", "contact"] as const;
// readonly ["home", "about", "contact"]

type Route = (typeof routes)[number]; // "home" | "about" | "contact"
```

## 13: What does the Partial utility type do?

`Partial<T>` makes every property of `T` optional. It is handy for update functions that accept only some of the fields.

```ts
interface Todo {
  title: string;
  done: boolean;
}

function update(todo: Todo, patch: Partial<Todo>): Todo {
  return { ...todo, ...patch };
}
```

## 14: What does the Required utility type do?

`Required<T>` makes every property non-optional. It is the reverse of `Partial`. In a mapped type you can also remove optionality with the minus question mark modifier, which is what `Required` does internally.

```ts
interface Options {
  host?: string;
  port?: number;
}

type StrictOptions = Required<Options>; // { host: string; port: number }
```

## 15: What does the Readonly utility type do?

`Readonly<T>` marks each property as read-only at the type level. It only affects the type checker, so the runtime object can still change. It is shallow, which means nested objects stay mutable.

```ts
const point: Readonly<{ x: number; inner: { y: number } }> = {
  x: 1,
  inner: { y: 2 },
};

// @ts-expect-error x is read-only
point.x = 2;
point.inner.y = 3; // allowed, because Readonly is shallow
```

## 16: How does the Pick utility type work?

`Pick<T, K>` builds a new object type that keeps only the keys in `K`. Every key in `K` must be a key of `T`.

```ts
interface Book {
  id: string;
  title: string;
  pages: number;
}

type BookPreview = Pick<Book, "id" | "title">; // { id: string; title: string }
```

## 17: How does the Omit utility type work?

`Omit<T, K>` removes the keys in `K` from `T`. It is defined with `Pick` and `Exclude`, as `Pick<T, Exclude<keyof T, K>>`.

```ts
interface Book {
  id: string;
  title: string;
  pages: number;
}

type BookWithoutId = Omit<Book, "id">; // { title: string; pages: number }
```

## 18: How does the Record utility type work?

`Record<K, V>` makes an object type whose keys are `K` and whose values are `V`. It is a mapped type under the hood.

```ts
type Role = "admin" | "editor" | "viewer";

const limits: Record<Role, number> = {
  admin: 100,
  editor: 20,
  viewer: 5,
};
// Leaving out one role is a compile error.
```

## 19: What do Exclude and Extract do?

Both filter the members of a union. `Exclude<T, U>` keeps the members of `T` that are not assignable to `U`. `Extract<T, U>` keeps the members that are assignable to `U`.

```ts
type Shape = "circle" | "square" | "triangle";

type Round = Extract<Shape, "circle">; // "circle"
type NotRound = Exclude<Shape, "circle">; // "square" | "triangle"
```

## 20: What does the NonNullable utility type do?

`NonNullable<T>` removes `null` and `undefined` from a type. It is the same as `Exclude<T, null | undefined>`.

```ts
type MaybeName = string | null | undefined;

type Name = NonNullable<MaybeName>; // string
```

## 21: What do ReturnType and Parameters do?

They read information from a function type. `ReturnType` gives the return type, and `Parameters` gives the parameter list as a tuple. Both are built with `infer`.

```ts
function createUser(name: string, age: number) {
  return { name, age, createdAt: new Date() };
}

type NewUser = ReturnType<typeof createUser>;
type CreateArgs = Parameters<typeof createUser>; // [name: string, age: number]
```

## 22: What is a type predicate?

A type predicate is a return type in the form `value is Type`. It tells the caller that the function returned true only when the argument has that type. TypeScript then narrows the value inside the true branch.

```ts
function isString(value: unknown): value is string {
  return typeof value === "string";
}

declare const input: unknown;
if (isString(input)) {
  console.log(input.toUpperCase()); // input is string here
}
```

## 23: What is an assertion function?

An assertion function throws when a condition is false. Its return type is written as `asserts value is Type` or `asserts condition`. After a call that does not throw, TypeScript narrows the value. The function has to be declared with a `function` statement or with an explicit type annotation for the narrowing to work.

```ts
function assertIsNumber(value: unknown): asserts value is number {
  if (typeof value !== "number") {
    throw new TypeError("Expected a number");
  }
}

function double(input: unknown): number {
  assertIsNumber(input);
  return input * 2;
}
```

## 24: What is a discriminated union?

A discriminated union is a union of object types that share one property with a literal type. That property is called the tag or discriminant. Checking the tag narrows the union to one member.

```ts
type Result =
  { status: "ok"; data: string } | { status: "error"; message: string };

function show(result: Result): string {
  if (result.status === "ok") {
    return result.data;
  }
  return result.message;
}
```

## 25: What is a conditional type?

A conditional type picks one of two types based on a check, written as `T extends U ? X : Y`. Many of the built-in utility types are built this way.

```ts
type IsString<T> = T extends string ? "yes" : "no";

type A = IsString<"hi">; // "yes"
type B = IsString<42>; // "no"
```

## 26: What is a mapped type?

A mapped type builds a new object type by looping over a union of keys with the `in` keyword. It is the way built-in types like `Partial` and `Record` are written.

```ts
type Flags<T> = { [K in keyof T]: boolean };

interface Settings {
  darkMode: string;
  fontSize: number;
}

type SettingFlags = Flags<Settings>; // { darkMode: boolean; fontSize: boolean }
```

## 27: What are template literal types?

A template literal type uses the backtick syntax inside a type. It builds string types from other string types, and when you combine unions, it produces every combination.

```ts
type Color = "red" | "blue";
type Size = "sm" | "lg";

type ClassName = `btn-${Color}-${Size}`;
// "btn-red-sm" | "btn-red-lg" | "btn-blue-sm" | "btn-blue-lg"

const cls: ClassName = "btn-red-lg";
```

## 28: What is the difference between an array and a readonly array?

A `readonly` array type removes the methods that change the array, such as `push` and `pop`. A normal array type allows them. A readonly array is a good parameter type when a function only reads the list.

```ts
function sum(values: readonly number[]): number {
  return values.reduce((a, b) => a + b, 0);
}

const frozen: readonly number[] = [1, 2];
// @ts-expect-error push is not available on readonly arrays
frozen.push(3);
```

## 29: What is an index signature?

An index signature describes an object that can have any number of keys of one type. You write it as `[key: string]: Type`. Reading a key that does not exist still gives the value type, unless you turn on `noUncheckedIndexedAccess`.

```ts
interface Scores {
  [player: string]: number;
}

const scores: Scores = { alice: 90 };
const bob: number = scores.bob; // typed as number, even though it may not exist
```

## 30: What is declaration merging for interfaces?

When you declare an interface with the same name twice, TypeScript merges the members into one interface. This is how libraries let you add fields to their types. Type aliases cannot be merged this way.

```ts
interface Window2 {
  title: string;
}

interface Window2 {
  version: number;
}

const w: Window2 = { title: "app", version: 1 };
```

## 31: What does the infer keyword do?

`infer` declares a type variable inside the `extends` clause of a conditional type. TypeScript fills it in from the type it matches. It is how you pull a part out of a type.

```ts
type ElementOf<T> = T extends (infer U)[] ? U : never;

type E = ElementOf<string[]>; // string
```

## 32: What are labeled tuples and optional tuple elements?

A tuple type can name each position, which makes the type easier to read. A position can also be optional with a question mark, but optional positions must come after the required ones.

```ts
type Range = [start: number, end?: number];

const a: Range = [0];
const b: Range = [0, 10];
```

## 33: What is a default for a generic type parameter?

A generic type parameter can have a default that is used when the caller does not pass a type and TypeScript cannot infer one. The default is written with an equals sign after the parameter.

```ts
interface ApiResponse<T = unknown> {
  data: T;
  status: number;
}

const res: ApiResponse = { data: "anything", status: 200 };
```

## 34: How do you write function overloads?

Overloads are several signatures that share one implementation. The callers see only the overload signatures. The implementation signature is not visible to callers, and it must be wide enough to cover all the overloads.

```ts
function parse(input: string): number;
function parse(input: number): string;
function parse(input: string | number): number | string {
  return typeof input === "string" ? Number(input) : String(input);
}

const a = parse("42"); // number
const b = parse(42); // string
```

## 35: What is a type-only import?

`import type` loads a name only for type checking. The import is erased when the code is compiled, so it adds nothing at runtime. Use it for interfaces and type aliases.

```ts
// types.ts
export interface Point {
  x: number;
  y: number;
}

// main.ts
import type { Point } from "./types";

const origin: Point = { x: 0, y: 0 };
```

## 36: What does the Awaited utility type do?

`Awaited<T>` gives the type that a promise resolves to. It unwraps nested promises too, so the result is never a promise.

```ts
type A = Awaited<Promise<number>>; // number
type B = Awaited<Promise<Promise<string>>>; // string
```

## 37: What do the string manipulation types do?

TypeScript has built-in types that change the case of a string literal type: `Uppercase`, `Lowercase`, `Capitalize` and `Uncapitalize`. They work on literal types and on unions of literals.

```ts
type Loud = Uppercase<"hello">; // "HELLO"
type Title = Capitalize<"hello">; // "Hello"
type Quiet = Lowercase<"HeLLo">; // "hello"
```

## 38: What is structural typing?

TypeScript checks types by their shape, not by their names. An object is compatible with an interface when it has the required members, even if it was never declared as that interface.

```ts
interface Named {
  name: string;
}

const dog = { name: "Rex", breed: "lab" };
const named: Named = dog; // ok, dog has a name property
```

## 39: What is the excess property check?

When you assign an object literal directly to a type, TypeScript reports properties that the type does not declare. The check does not run when the object is first stored in a variable, so an extra property can slip through that way.

```ts
interface Config {
  port: number;
}

// const c1: Config = { port: 1, prot: 2 }; // error on the typo

const extra = { port: 1, prot: 2 };
const c2: Config = extra; // ok, the check does not run on variables
```

## 40: Which compiler flags matter most for type-level work?

The `strict` flag turns on several checks, and the most important for type work are `strictNullChecks`, `noImplicitAny`, and `strictFunctionTypes`. `exactOptionalPropertyTypes` and `noUncheckedIndexedAccess` are stricter options that are off under `strict`. Without `strictNullChecks`, `null` and `undefined` are part of every type, so many type errors go unnoticed.

```json
{
  "compilerOptions": {
    "strict": true,
    "exactOptionalPropertyTypes": true,
    "noUncheckedIndexedAccess": true
  }
}
```

## 41: What does exactOptionalPropertyTypes change?

With this flag on, an optional property can be missing, but it cannot be set to `undefined` on purpose. Without the flag, `undefined` is allowed for every optional property.

```ts
interface Options {
  label?: string;
}

const a: Options = {};
const b: Options = { label: "x" };
// With exactOptionalPropertyTypes on, this line is an error:
// const c: Options = { label: undefined };
```

## 42: What does strictNullChecks do?

With `strictNullChecks` on, `null` and `undefined` are not members of other types. You have to handle them with a check before you use the value.

```ts
function length(s: string | null): number {
  // With strictNullChecks, s.length is an error because s may be null.
  return s === null ? 0 : s.length;
}
```

## 43: What is a branded type?

A branded type is a primitive with an extra fake property that exists only in the type system. Two branded types with the same primitive base cannot be mixed up. The brand has no runtime effect.

```ts
type Brand<T, B extends string> = T & { readonly brand: B };

type UserId = Brand<string, "UserId">;
type OrderId = Brand<string, "OrderId">;

const userId = "u-1" as UserId;
const orderId = "o-1" as OrderId;

declare function loadUser(id: UserId): void;
loadUser(userId); // ok
// @ts-expect-error an OrderId is not a UserId
loadUser(orderId);
```

## 44: What is the difference between a generic function and a generic type?

A generic function has type parameters on its signature. A generic type, such as a type alias or an interface, has type parameters that you fill in when you write the type. You can use both together.

```ts
type Mapper<T, U> = (value: T) => U;

function applyMapper<T, U>(value: T, fn: Mapper<T, U>): U {
  return fn(value);
}
```

## 45: When do you write a generic interface?

Use a generic interface when one contract applies to many entity types. The type parameter is filled in when someone implements or uses the interface.

```ts
interface Repository<T> {
  findById(id: string): Promise<T | undefined>;
  save(item: T): Promise<void>;
}

interface Product {
  id: string;
  price: number;
}

declare const productRepo: Repository<Product>;
```

## 46: How does TypeScript infer generic types from arguments?

TypeScript looks at the arguments you pass and picks the type parameter from them. It usually keeps the type the argument has, so an object literal gives its full shape back.

```ts
function wrap<T>(value: T): { value: T } {
  return { value };
}

const w = wrap({ id: 1 }); // { value: { id: number } }
```

## 47: Why does Object.keys return string instead of the exact keys?

`Object.keys` returns `string[]`, because an object can have extra keys that the type does not show. If you know the keys, you have to tell TypeScript yourself with a cast or a helper function.

```ts
const prices = { apple: 1, pear: 2 };

const keys = Object.keys(prices); // string[]
// keys[0] is typed as string, not "apple" | "pear"
```

## 48: Why is a type assertion unsafe?

A type assertion with `as` tells the compiler to trust you. The compiler does not check the value at runtime, so a wrong assertion compiles and then fails when the code runs. Going through `unknown` lets you cast anything, which is the easiest way to hide a real bug.

```ts
const raw = "42" as unknown as number; // compiles
console.log(raw.toFixed(2)); // throws at runtime, raw is still a string
```

## 49: What is the this parameter in a function type?

A function can declare a fake first parameter named `this`. It types the object that the function expects as its receiver. The parameter is removed from the call signature, so callers do not pass it.

```ts
function greet(this: { name: string }): string {
  return `hi ${this.name}`;
}

greet.call({ name: "Ada" }); // "hi Ada"
```

## 50: How does satisfies differ from as?

`as` changes the type of a value and does not check the extra properties. `satisfies` checks the value against the type and keeps the precise type. Prefer `satisfies` when you want the compiler to catch mistakes.

```ts
type Theme = { mode: "light" | "dark" };

const t1 = { mode: "dark", extra: 1 } as Theme; // allowed, extra is not checked

// @ts-expect-error extra is not in Theme
const t2 = { mode: "dark", extra: 1 } satisfies Theme;
```

# Moderate Questions (51-100)

## 51: What is a distributive conditional type?

When the checked type is a naked type parameter, a conditional type runs once for each member of a union. The results are then joined back into one union.

```ts
type ToArray<T> = T extends unknown ? T[] : never;

type R = ToArray<string | number>; // string[] | number[]
```

## 52: How do you stop a conditional type from distributing?

Wrap the checked type in a tuple. A tuple is not a naked type parameter, so the check runs once on the whole union.

```ts
type ToArrayWhole<T> = [T] extends [unknown] ? T[] : never;

type R2 = ToArrayWhole<string | number>; // (string | number)[]
```

## 53: How does infer with extends work?

Since TypeScript 4.7, `infer` can carry a constraint with `extends`. If the matched part does not satisfy the constraint, the conditional type takes the false branch.

```ts
type FirstString<T> = T extends [infer H extends string, ...unknown[]]
  ? H
  : never;

type F1 = FirstString<["a", 1]>; // "a"
type F2 = FirstString<[1, "a"]>; // never
```

## 54: How do you parse a string with template literal types?

Put `infer` inside a template literal type. TypeScript matches the string against the pattern and captures the pieces.

```ts
type ParsePair<S> = S extends `${infer Name}=${infer Value}`
  ? { name: Name; value: Value }
  : never;

type P = ParsePair<"color=red">; // { name: "color"; value: "red" }
```

## 55: What is key remapping in a mapped type?

A mapped type can rename keys with an `as` clause. The clause runs once for each key and returns the new name, or `never` to drop the key.

```ts
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface Person {
  name: string;
  age: number;
}

type PersonGetters = Getters<Person>; // { getName: () => string; getAge: () => number }
```

## 56: How do you keep only the keys whose value has a certain type?

Use key remapping to return the key when its value matches, and `never` when it does not.

```ts
type OnlyStrings<T> = {
  [K in keyof T as T[K] extends string ? K : never]: T[K];
};

type S = OnlyStrings<{ a: string; b: number; c: string }>; // { a: string; c: string }
```

## 57: What do the plus and minus modifiers do in a mapped type?

`readonly` and `?` can be added with a plus sign or removed with a minus sign inside a mapped type. A bare modifier means add it. This is how `Required` and `Mutable` style types are written.

```ts
type Mutable<T> = { -readonly [K in keyof T]: T[K] };
type Optional<T> = { [K in keyof T]+?: T[K] };
type Concrete<T> = { [K in keyof T]-?: T[K] };
```

## 58: How do you write a deep Readonly type?

Write a conditional type that calls itself on each property. Arrays and objects need their own branch. This version does not handle functions, so a real library would add a branch for them.

```ts
type DeepReadonly<T> = T extends (infer U)[]
  ? ReadonlyArray<DeepReadonly<U>>
  : T extends object
    ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
    : T;

interface State {
  user: { name: string; tags: string[] };
}

type FrozenState = DeepReadonly<State>;
```

## 59: How do you write a DeepPartial type?

Make each property optional, and recurse into object values. The recursion stops at primitive values.

```ts
type DeepPartial<T> = {
  [K in keyof T]?: T[K] extends object ? DeepPartial<T[K]> : T[K];
};

interface Settings {
  display: { theme: string; fontSize: number };
}

const patch: DeepPartial<Settings> = { display: { theme: "dark" } };
```

## 60: How do you type event handler props from a plain object type?

Combine key remapping with template literal types to turn each key into an `on` handler name. This is a common pattern for component prop types.

```ts
type Handlers<T> = {
  [K in keyof T as `on${Capitalize<string & K>}`]?: (value: T[K]) => void;
};

interface Fields {
  name: string;
  age: number;
}

const handlers: Handlers<Fields> = {
  onName: (value) => console.log(value.toUpperCase()),
  onAge: (value) => console.log(value.toFixed(0)),
};
```

## 61: How do you extract route parameter names from a path type?

Use a recursive conditional type to collect the names after each colon. Then map those names to `string`. The result is a typed params object.

```ts
type ParamNames<P extends string> =
  P extends `${string}:${infer Name}/${infer Rest}`
    ? Name | ParamNames<Rest>
    : P extends `${string}:${infer Name}`
      ? Name
      : never;

type Params<P extends string> = { [K in ParamNames<P>]: string };

type UserParams = Params<"/users/:userId/posts/:postId">;
// { userId: string; postId: string }
```

## 62: How do you flatten a nested array type?

A conditional type can call itself until it reaches a type that is not an array. This works for any depth.

```ts
type Flatten<T> = T extends (infer U)[] ? Flatten<U> : T;

type F = Flatten<number[][][]>; // number
```

## 63: What is a tail-recursive conditional type?

A conditional type is tail recursive when the recursive call is the last thing it does, and the result is carried along in an accumulator. TypeScript can run such types up to 1000 steps deep. Without an accumulator, the limit is much lower.

```ts
type Length<T extends unknown[], Acc extends unknown[] = []> = T extends [
  unknown,
  ...infer Rest,
]
  ? Length<Rest, [...Acc, unknown]>
  : Acc["length"];

type L = Length<[1, 2, 3]>; // 3
```

## 64: What are variadic tuple types?

A tuple type can spread another array type with `...`. This lets you add, join and reshape tuples while keeping their exact element types.

```ts
type Append<T extends unknown[], V> = [...T, V];

type X = Append<[1, 2], 3>; // [1, 2, 3]
type Mixed = [...string[], number]; // a number at the end, with strings before it
```

## 65: How do you turn a tuple into a union?

Index the tuple with `number`. The result is the union of all of its element types.

```ts
type Tuple = readonly ["a", "b"];

type Union = Tuple[number]; // "a" | "b"
```

## 66: How do you turn a union into an intersection?

Turn each member into a function parameter, which puts the members in a contravariant position. Then use `infer` on the parameter. The result is an intersection of all members.

```ts
type UnionToIntersection<U> = (
  U extends unknown ? (arg: U) => void : never
) extends (arg: infer I) => void
  ? I
  : never;

type X = UnionToIntersection<{ a: 1 } | { b: 2 }>; // { a: 1 } & { b: 2 }
```

## 67: How do overloads work with generic functions?

Each overload can have its own type parameters. Callers see only the overload signatures, so the return type can depend on which overload matched.

```ts
function first<T>(items: T[]): T | undefined;
function first<T>(items: T[], fallback: T): T;
function first<T>(items: T[], fallback?: T): T | undefined {
  return items.length > 0 ? items[0] : fallback;
}

const a = first([1, 2]); // number | undefined
const b = first([1, 2], 0); // number
```

## 68: What does a const type parameter do?

Added in TypeScript 5.0, the `const` modifier on a type parameter makes TypeScript infer the narrowest type for the argument, as if it had been written with `as const`. It is useful for functions that take a literal list. The constraint should be a readonly type, because a mutable constraint would fall back to a wider type.

```ts
function routes<const T extends readonly string[]>(items: T): T {
  return items;
}

const r = routes(["home", "about"]); // readonly ["home", "about"]
```

## 69: What does NoInfer do?

Added in TypeScript 5.4, `NoInfer<T>` marks a position that should not be used to infer `T`. TypeScript infers `T` from the other arguments and then checks this position against that type. In the example, the list cannot widen `S`. Without `NoInfer`, `S` would be inferred from both arguments and the second call would compile.

```ts
declare function createMachine<S extends string>(
  initial: S,
  states: NoInfer<S>[],
): S;

createMachine("idle", ["idle"]); // ok
// @ts-expect-error "busy" is not assignable to "idle", so S was not widened
createMachine("idle", ["busy"]);
```

## 70: How do you combine as const with satisfies?

Use `as const` to keep the literal values, and `satisfies` to check the shape. You get a precise type and a check against a type you wrote.

```ts
const config = {
  env: "prod",
  retries: 3,
} as const satisfies { env: "dev" | "prod"; retries: number };

type Env = (typeof config)["env"]; // "prod"
```

## 71: What is a branded type and why use one?

A brand is a fake property added to a primitive type, so that two values with the same base type cannot be swapped. It stops mistakes like passing a product ID where an order ID is expected. The brand exists only in the type system.

```ts
type Brand<T, B extends string> = T & { readonly brand: B };

type Email = Brand<string, "Email">;

function parseEmail(input: string): Email | null {
  return input.includes("@") ? (input as Email) : null;
}

function sendWelcome(to: Email): void {
  console.log(`welcome, ${to}`);
}
```

## 72: How do you make a brand that cannot be guessed?

Use a `unique symbol` as the key of the brand. Only code that can see that symbol can create the brand, and the symbol is not a string that other code can type by hand.

```ts
declare const metersBrand: unique symbol;

type Meters = number & { readonly [metersBrand]: true };

function meters(value: number): Meters {
  return value as Meters;
}
```

## 73: How do you write a generic type guard?

Make the type predicate refer to a type parameter. The predicate type must be assignable to the parameter type, so an intersection is a safe choice.

```ts
function isKind<T extends { kind: string }, K extends T["kind"]>(
  value: T,
  kind: K,
): value is T & { kind: K } {
  return value.kind === kind;
}

type Shape =
  { kind: "circle"; radius: number } | { kind: "square"; side: number };

declare const shape: Shape;
if (isKind(shape, "circle")) {
  console.log(shape.radius); // narrowed to the circle member
}
```

## 74: How do you write a generic assertion function?

An assertion function can be generic too. The asserted type is often the input type with `null` and `undefined` removed.

```ts
function assertDefined<T>(value: T): asserts value is NonNullable<T> {
  if (value === undefined || value === null) {
    throw new Error("Value is missing");
  }
}

declare const maybeName: string | undefined;
assertDefined(maybeName);
console.log(maybeName.toUpperCase()); // maybeName is string here
```

## 75: What do covariance and contravariance mean for types?

A type is covariant when a subtype can be used where the supertype is expected, such as a `Dog[]` used as an `Animal[]`. A type is contravariant in a parameter when the direction flips: a function that accepts an `Animal` can be used where a function that accepts a `Dog` is expected. TypeScript checks function parameters contravariantly under `strictFunctionTypes`.

```ts
interface Animal {
  name: string;
}

interface Dog extends Animal {
  bark(): void;
}

const dogs: Dog[] = [];
const animals: Animal[] = dogs; // covariant, allowed

type Handler<T> = (value: T) => void;

const handleAnimal: Handler<Animal> = (a) => console.log(a.name);
const handleDog: Handler<Dog> = handleAnimal; // contravariant, allowed
```

## 76: What do the in and out variance annotations do?

Since TypeScript 4.7, you can write `in` or `out` on a type parameter of an interface or type alias. `out` says the type is only read (covariant), and `in` says it is only written (contravariant). The compiler checks the annotation against the body, and the annotation makes variance checks faster.

```ts
interface Producer<out T> {
  get(): T;
}

interface Consumer<in T> {
  put(value: T): void;
}
```

## 77: What does ReturnType return for a generic function?

For a generic function, `ReturnType` cannot know the type parameter, so it falls back to the constraint. An unconstrained parameter becomes `unknown`. This is a common surprise when you pass a generic function to a utility type.

```ts
function identity<T>(value: T): T {
  return value;
}

type R = ReturnType<typeof identity>; // unknown
```

## 78: How does Awaited help with async helpers?

Combine `Awaited` with `ReturnType` to get the resolved value of an async function. This keeps the helper type in sync with the function, so you do not have to write the type twice.

```ts
async function fetchUser() {
  return { id: 1, name: "Ada" };
}

type User = Awaited<ReturnType<typeof fetchUser>>; // { id: number; name: string }
```

## 79: How do you type an event emitter from one event map?

Describe the events with one object type. Then make the event name a type parameter, and use it to pick the payload type for the listener and for `emit`. The types of all handlers stay in step with the event map.

```ts
type Events = {
  login: { userId: string };
  logout: void;
};

class Emitter<E extends Record<string, unknown>> {
  private handlers: { [K in keyof E]?: Array<(payload: E[K]) => void> } = {};

  on<K extends keyof E>(event: K, handler: (payload: E[K]) => void): void {
    (this.handlers[event] ??= []).push(handler);
  }

  emit<K extends keyof E>(event: K, payload: E[K]): void {
    this.handlers[event]?.forEach((handler) => handler(payload));
  }
}

const bus = new Emitter<Events>();
bus.on("login", (payload) => console.log(payload.userId));
bus.emit("login", { userId: "u-1" });
```

## 80: How do you get the keys of an object value as a type?

Use `keyof typeof` on a value. Pair it with `as const` so the values stay literal and the keys are exact.

```ts
const statusText = { ok: "OK", notFound: "Not found" } as const;

type StatusKey = keyof typeof statusText; // "ok" | "notFound"
```

## 81: How do you make a switch on a union exhaustive?

Add a default branch that assigns the leftover value to a `never` parameter. If a new member is added to the union and the switch is not updated, the call stops compiling.

```ts
type Shape =
  { kind: "circle"; radius: number } | { kind: "square"; side: number };

function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${JSON.stringify(value)}`);
}

function area(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "square":
      return shape.side ** 2;
    default:
      return assertNever(shape);
  }
}
```

## 82: How do you get the union of value types from a union of objects?

Use an indexed access on the union. Indexing a union with a property name gives the union of that property's types. You can also use `Extract` first to narrow down to one member.

```ts
type Action = { type: "add"; item: string } | { type: "remove"; id: number };

type AllTypes = Action["type"]; // "add" | "remove"
type AddPayload = Extract<Action, { type: "add" }>["item"]; // string
```

## 83: Why is the Function type unsafe to call?

The `Function` type accepts any function, and calling a value of that type skips argument checks. Use a specific function type instead.

```ts
const callLater: Function = (x: number) => x * 2;
callLater("nope"); // no error, Function accepts any call

const safe: (x: number) => number = (x) => x * 2;
// @ts-expect-error a string is not a number
safe("nope");
```

## 84: How do you write a typed Object.entries helper?

`Object.entries` returns `[string, unknown][]` for most objects, because the keys are strings. A helper can restore the key and value types. Keep the cast in one place and document why it is safe.

```ts
function typedEntries<T extends Record<string, unknown>>(
  obj: T,
): [keyof T & string, T[keyof T]][] {
  return Object.entries(obj) as [keyof T & string, T[keyof T]][];
}

const pairs = typedEntries({ width: 10, label: "box" });
// pairs is typed as [("width" | "label"), string | number][]
```

## 85: How do you constrain a generic class?

Put the constraint on the class type parameter. Methods can then use the members the constraint guarantees, and callers get an error for keys that are not allowed.

```ts
class Cache<K extends string | number, V> {
  private items = new Map<K, V>();

  set(key: K, value: V): this {
    this.items.set(key, value);
    return this;
  }

  get(key: K): V | undefined {
    return this.items.get(key);
  }
}

const cache = new Cache<string, number>().set("a", 1);
```

## 86: How does a generic default interact with inference?

When TypeScript has no candidates to infer a type parameter from, it uses the default. When there are candidates, the inferred type wins.

```ts
function createState<T = string>(initial?: T): { value: T | undefined } {
  return { value: initial };
}

const empty = createState(); // T is string, value is string | undefined
const numeric = createState(42); // T is number
```

## 87: How does the in operator narrow a union?

`"prop" in value` narrows a union to the members that declare that property. It is handy when the union members do not share a tag.

```ts
type Fish = { swim(): void };
type Bird = { fly(): void };

function move(animal: Fish | Bird): void {
  if ("swim" in animal) {
    animal.swim();
  } else {
    animal.fly();
  }
}
```

## 88: How do you type a reducer with discriminated actions?

Give each action a literal `type` and make the action a union. The reducer then narrows on `action.type`, and TypeScript checks that every case returns.

```ts
type Action = { type: "increment"; by: number } | { type: "reset" };

function reducer(count: number, action: Action): number {
  switch (action.type) {
    case "increment":
      return count + action.by;
    case "reset":
      return 0;
  }
}
```

## 89: How do you add a method to a built-in type with module augmentation?

Put a `declare global` block in a module file to add members to a global interface. The file must have an `export` so that it is a module. Only the types are added here, so you still need the runtime code somewhere else.

```ts
export {};

declare global {
  interface Array<T> {
    last(): T | undefined;
  }
}
```

## 90: Can keyof return number and symbol keys?

Yes. `keyof` returns string literals, number literals and unique symbols, depending on the keys of the type. An object literal type with a numeric key gives a number literal in its `keyof`.

```ts
const id = Symbol("id");

type Keys = keyof { [id]: 1; 0: "zero"; name: string };
// typeof id | 0 | "name"
```

## 91: How does a template literal type combine two unions?

When you use a union inside a template literal, TypeScript builds every combination. Large unions create large result types, so keep the inputs small.

```ts
type Lang = "en" | "de";
type Page = "home" | "about";

type Path = `/${Lang}/${Page}`;
// "/en/home" | "/en/about" | "/de/home" | "/de/about"
```

## 92: How do you drop keys with a name pattern in a mapped type?

Return `never` from the `as` clause for the keys to remove. This example removes keys that start with an underscore.

```ts
type WithoutInternal<T> = {
  [K in keyof T as K extends `_${string}` ? never : K]: T[K];
};

type Public = WithoutInternal<{ _cache: number; name: string }>; // { name: string }
```

## 93: How do you get only the method names of a type?

Map each key to itself when its value is a function, and to `never` otherwise. Index the result with `keyof T` to get the union of the kept keys. The `-?` modifier stops optional properties from adding `undefined` to the union.

```ts
type MethodKeys<T> = {
  [K in keyof T]-?: T[K] extends (...args: never[]) => unknown ? K : never;
}[keyof T];

interface UserService {
  id: number;
  load(): void;
  save(name: string): boolean;
}

type Methods = MethodKeys<UserService>; // "load" | "save"
```

## 94: How do you write a typed pick helper for several keys?

Use a generic key parameter that is an array of keys of `T`. The return type is `Pick` with that key union. Inside the function, a cast creates the empty result object.

```ts
function pick<T extends object, K extends keyof T>(
  obj: T,
  keys: K[],
): Pick<T, K> {
  const out = {} as Pick<T, K>;
  for (const key of keys) {
    out[key] = obj[key];
  }
  return out;
}

const user = { id: 1, name: "Ada", email: "ada@example.com" };
const preview = pick(user, ["id", "name"]); // { id: number; name: string }
```

## 95: Why does a mutable variable widen a literal type?

A `const` declaration keeps the literal type of a primitive. A `let` declaration or a property of an object literal widens to the base type, because the value can change later.

```ts
const a = "hi"; // type "hi"
let b = "hi"; // type string

const c = { mode: "dark" };
type ModeType = typeof c.mode; // string
```

## 96: What is an impossible intersection?

When two object types give one property conflicting literal types, the intersection still exists, but the property has type `never`. The object can never be created.

```ts
type Impossible = { kind: "a" } & { kind: "b" };

type Kind = Impossible["kind"]; // never
```

## 97: How do you return a different type based on a literal argument?

Use a conditional return type that depends on a type parameter. Inside the function, the value still needs a cast, because TypeScript cannot check the body against a deferred conditional type.

```ts
type Reply<F extends "json" | "text"> = F extends "json"
  ? { body: { ok: boolean } }
  : { body: string };

function respond<F extends "json" | "text">(format: F): Reply<F> {
  const body = format === "json" ? { ok: true } : "ok";
  return { body } as unknown as Reply<F>;
}

const asJson = respond("json"); // { body: { ok: boolean } }
const asText = respond("text"); // { body: string }
```

## 98: How do you turn a runtime list of values into a union type?

Keep one array as the source of truth with `as const`, and derive the union from it. Adding a value to the array updates the type automatically.

```ts
const logLevels = ["debug", "info", "warn", "error"] as const;

type LogLevel = (typeof logLevels)[number];
// "debug" | "info" | "warn" | "error"

function log(level: LogLevel, message: string): void {
  console.log(`[${level}] ${message}`);
}
```

## 99: What is the difference between a Record with literal keys and an index signature?

An index signature accepts any key of that type. A `Record` with literal keys requires exactly those keys. Use the literal form when the set of keys is known.

```ts
type AnyKey = Record<string, number>;
type KnownKeys = Record<"a" | "b", number>;

const x: AnyKey = { anything: 1 }; // ok
// @ts-expect-error b is missing
const y: KnownKeys = { a: 1 };
```

## 100: What are the trade-offs of very large unions?

A large union makes the type checker do more work, makes autocomplete lists long and makes error messages hard to read. Large unions produced by template literal types or by mapped types can slow down editors noticeably. A good rule is to keep unions small in public APIs and split big ones into named groups.

```ts
type Small = "create" | "read" | "update" | "delete";

// Splitting a big union into named groups keeps errors and autocomplete readable.
type ReadOps = "read" | "list";
type WriteOps = "create" | "update" | "delete";
type Operation = ReadOps | WriteOps;
```

# Advanced Questions (101-150)

## 101: Why does a conditional type on a generic parameter stay unresolved?

When the checked type is still a type parameter, TypeScript cannot pick a branch yet. The conditional type stays deferred until the parameter is known at the call site. Inside the generic body, values are only assignable to a deferred type when the compiler can prove it, so you often need a cast or a different design.

```ts
type Check<T> = T extends string ? "yes" : "no";

function describe<T>(): Check<T> {
  // @ts-expect-error "yes" is not assignable to the deferred Check<T>
  return "yes";
}
```

## 102: What is the "Type instantiation is excessively deep" error?

TypeScript limits how deep it expands nested generic instantiations, so that it does not loop forever. Non-tail recursive conditional types hit a small limit quickly. Tail-recursive ones with an accumulator can go about 1000 steps. The fix is usually to restructure the type with an accumulator, to cap the input size, or to replace the type with a simpler one.

```ts
type Repeat<
  S extends string,
  N extends number,
  Acc extends string = "",
  Count extends unknown[] = [],
> = Count["length"] extends N
  ? Acc
  : Repeat<S, N, `${Acc}${S}`, [...Count, unknown]>;

type Three = Repeat<"ab", 3>; // "ababab"
```

## 103: How do you emulate higher-kinded types in TypeScript?

TypeScript has no type-constructor parameters, so libraries use an interface with a placeholder field. A type function reads the output from an interface by applying the input through `this`. This lets generic helpers work with types like `Array` or `Promise`.

```ts
interface HKT {
  readonly Input: unknown;
  readonly Output: unknown;
}

interface ArrayOf extends HKT {
  readonly Output: this["Input"][];
}

type Apply<F extends HKT, A> = (F & { readonly Input: A })["Output"];

type Numbers = Apply<ArrayOf, number>; // number[]
```

## 104: How do you type a builder that accumulates information?

Carry the accumulated information in a type parameter. Each method returns a new type with the extra piece added. The final type then knows everything that was added.

```ts
class QueryBuilder<Selected extends string = never> {
  private fields: string[] = [];

  select<K extends string>(field: K): QueryBuilder<Selected | K> {
    this.fields.push(field);
    return this as unknown as QueryBuilder<Selected | K>;
  }

  columns(): Selected[] {
    return this.fields as Selected[];
  }
}

const cols = new QueryBuilder().select("id").select("name").columns();
// ("id" | "name")[]
```

## 105: How do you type all dot-notation paths of an object?

Recurse into object properties and join each key to the paths below it with a dot. Use `keyof T & string` so the template literal gets string keys only.

```ts
type Paths<T> = T extends object
  ? {
      [K in keyof T & string]: T[K] extends object
        ? K | `${K}.${Paths<T[K]>}`
        : K;
    }[keyof T & string]
  : never;

interface Config {
  db: { host: string; port: number };
  debug: boolean;
}

type ConfigPath = Paths<Config>; // "db" | "db.host" | "db.port" | "debug"
```

## 106: How do you get the value type at a dot-notation path?

Split the path at the first dot, look up the head key, and recurse on the rest. The function signature ties the path argument to the valid paths, so a typo is an error.

```ts
type Paths<T> = T extends object
  ? {
      [K in keyof T & string]: T[K] extends object
        ? K | `${K}.${Paths<T[K]>}`
        : K;
    }[keyof T & string]
  : never;

type PathValue<T, P extends string> = P extends `${infer K}.${infer Rest}`
  ? K extends keyof T
    ? PathValue<T[K], Rest>
    : never
  : P extends keyof T
    ? T[P]
    : never;

function get<T, P extends Paths<T> & string>(obj: T, path: P): PathValue<T, P> {
  return path.split(".").reduce<any>((acc, key) => acc[key], obj);
}

interface AppConfig {
  db: { host: string; port: number };
  debug: boolean;
}

const cfg: AppConfig = { db: { host: "localhost", port: 5432 }, debug: true };
const port: number = get(cfg, "db.port");

// @ts-expect-error "db.user" is not a path of AppConfig
get(cfg, "db.user");
```

## 107: How do you do arithmetic on types?

Represent numbers as the length of a tuple. Concatenating two tuples and reading `length` adds their sizes. This works for small numbers, and it is a classic exercise for type-level programming.

```ts
type Add<A extends unknown[], B extends unknown[]> = [...A, ...B]["length"];

type Sum = Add<[1, 1], [1, 1, 1]>; // 5
```

## 108: How do you split a string into a tuple at the type level?

Match the string against a template with `infer`, take the first piece, and recurse on the rest. The base case returns the whole string as a one-item tuple.

```ts
type Split<
  S extends string,
  D extends string,
> = S extends `${infer Head}${D}${infer Tail}`
  ? [Head, ...Split<Tail, D>]
  : [S];

type Parts = Split<"a.b.c", ".">; // ["a", "b", "c"]
```

## 109: How do you type a curry function?

Use a recursive conditional type over the parameter tuple. Each step takes the first argument and returns a function for the rest. When no arguments are left, the type is the return type.

```ts
type Curried<Args extends unknown[], R> = Args extends [infer H, ...infer T]
  ? (arg: H) => Curried<T, R>
  : R;

declare function curry<Args extends unknown[], R>(
  fn: (...args: Args) => R,
): Curried<Args, R>;

const add3 = (a: number, b: number, c: number) => a + b + c;
const curried = curry(add3);
const total = curried(1)(2)(3); // number
```

## 110: How do variadic tuple types help with a function like Promise.all?

Map over a tuple type with a mapped type. A mapped type over a tuple produces a tuple, so each element type can be changed in order.

```ts
type Unwrapped<T extends readonly unknown[]> = {
  [K in keyof T]: Awaited<T[K]>;
};

declare function all<T extends readonly unknown[]>(
  values: [...T],
): Promise<Unwrapped<T>>;

async function run(): Promise<void> {
  const [n, s] = await all([Promise.resolve(1), Promise.resolve("a")]);
  console.log(n.toFixed(0), s.toUpperCase()); // n is number, s is string
}
```

## 111: How does inference handle several candidates in parameter positions?

When a type parameter appears in a covariant position, such as a return type, TypeScript combines the candidates into a union or a common supertype. When it appears only in parameter positions, the candidates are contravariant, and TypeScript picks a common subtype. If no candidate is a subtype of all the others, the call reports an error.

```ts
declare function mix<T>(...handlers: Array<(value: T) => void>): T;

const merged = mix(
  (value: { a: number; b: string }) => console.log(value.a, value.b),
  (value: { a: number }) => console.log(value.a),
);
// merged has the type { a: number; b: string }
```

## 112: How does TypeScript measure the variance of a generic type?

For a generic interface or alias, the compiler checks assignability using marker types, once with a subtype and once with a supertype in each position. It records whether the result is covariant, contravariant, invariant or bivariant, and caches that result. Variance annotations skip this measurement and state the answer directly.

```ts
interface Getter<T> {
  get(): T; // covariant in T
}

interface Setter<T> {
  set(value: T): void; // contravariant in T under strictFunctionTypes for properties
}
```

## 113: Why is an array of a subtype assignable to an array of its supertype?

TypeScript treats arrays as covariant, so `Cat[]` is assignable to `Animal[]`. This is unsound, because you can push a value that is not a `Cat` into the `Animal[]` view. TypeScript accepts this trade-off for convenience.

```ts
interface Animal {
  name: string;
}

interface Cat extends Animal {
  meow(): void;
}

const cats: Cat[] = [{ name: "tom", meow() {} }];
const animals: Animal[] = cats; // allowed

animals.push({ name: "rex" }); // allowed, but cats now holds a value that is not a Cat
```

## 114: Why are method parameters bivariant but function properties are not?

Under `strictFunctionTypes`, parameters of function-typed properties are checked contravariantly. Method syntax keeps the older bivariant check, so either direction is accepted. This is why a method-style declaration can be less strict than a property with the same signature.

```ts
interface Animal {
  name: string;
}

interface Cat extends Animal {
  meow(): void;
}

declare let byMethod: { run(a: Animal): void };
declare let byProp: { run: (a: Animal) => void };

byMethod = {
  run(c: Cat) {
    c.meow(); // allowed, because method parameters are bivariant
  },
};

// @ts-expect-error property functions are checked contravariantly
byProp = { run: (c: Cat) => c.meow() };
```

## 115: How does the this return type help with class hierarchies?

Returning `this` from a method makes the return type the runtime class of the receiver, including subclasses. A plain `Shape` return type would hide the subclass members.

```ts
class Shape {
  scale(factor: number): this {
    console.log(`scaling by ${factor}`);
    return this;
  }
}

class Circle extends Shape {
  radius = 1;
}

const c = new Circle().scale(2); // type Circle, so c.radius is available
console.log(c.radius);
```

## 116: How do you force a record to cover every member of a union?

Use `Record` with the union as its key type. A missing member is a compile error, so adding a new status to the union makes every such record fail to compile until it is updated.

```ts
type Status = "idle" | "loading" | "done";

const labels: Record<Status, string> = {
  idle: "Idle",
  loading: "Loading",
  done: "Done",
};
```

## 117: How do you type a select function that returns only the chosen columns?

Use a generic column parameter constrained to the keys of the row type. The return type is `Pick` with those keys, so the result has exactly the selected fields.

```ts
declare function select<T extends object, K extends keyof T>(
  rows: T[],
  columns: readonly K[],
): Pick<T, K>[];

const users = [{ id: 1, name: "Ada", email: "ada@example.com" }];
const preview = select(users, ["id", "name"]); // { id: number; name: string }[]
```

## 118: What does "parse, do not validate" mean in types?

Turn an unchecked value into a branded type once, at the boundary of your code. Later functions accept only the branded type, so they never need to check again. The compiler then enforces that the check happened.

```ts
type Email = string & { readonly brand: "Email" };

function parseEmail(input: string): Email | null {
  return input.includes("@") ? (input as Email) : null;
}

function sendReceipt(to: Email): void {
  console.log(`receipt sent to ${to}`);
}

const raw = "ada@example.com";
const email = parseEmail(raw);
if (email !== null) {
  sendReceipt(email);
}
```

## 119: How do you keep a brand from being forged outside its module?

Declare the `unique symbol` in the module without exporting it. Other modules can use the exported type, but they cannot name the symbol, so they cannot write the brand property by hand.

```ts
declare const meterBrand: unique symbol;

export type Meters = number & { readonly [meterBrand]: true };

export function meters(value: number): Meters {
  return value as Meters;
}
```

## 120: What does isolatedDeclarations do?

Added in TypeScript 5.5, the `isolatedDeclarations` flag requires exported values to have explicit type annotations. This lets a tool write declaration files for one file at a time, without running the full type checker. It is useful for very large codebases and build tools.

```ts
// With isolatedDeclarations enabled:
// export const retries = 3; // error, the export needs a type annotation
export const retriesTyped: number = 3; // ok
```

## 121: Why can satisfies give better inference than an annotation?

An annotation sets the type of the variable, so the value loses its precise shape. `satisfies` checks the value and keeps the inferred type. Later code gets the exact types, not the wide annotation type.

```ts
const annotated: Record<string, string | number[]> = { a: [1] };
// @ts-expect-error the type is string | number[], so map is not known to exist
annotated.a.map((n) => n);

const checked = { a: [1] } satisfies Record<string, string | number[]>;
checked.a.map((n) => n + 1); // ok, a is number[]
```

## 122: What makes type checking slow, and how do you reduce it?

Heavy use of intersections, very large unions and deep conditional types makes the checker do more work. Interfaces are cheaper than intersections of many object types, because TypeScript caches the members of an interface. Keep hot types simple, and move the complex ones behind names.

```ts
interface Base {
  id: string;
}

interface Named extends Base {
  name: string;
}

// Cheaper to check than a long chain of intersections such as
// Base & { name: string } & { email: string } & ...
```

## 123: How do you type a route handler from its path?

Combine the path parameter types with the handler signature. The handler receives exactly the params the path declares. The helper types are repeated here so the example is complete.

```ts
type ParamNames<P extends string> =
  P extends `${string}:${infer Name}/${infer Rest}`
    ? Name | ParamNames<Rest>
    : P extends `${string}:${infer Name}`
      ? Name
      : never;

type Params<P extends string> = { [K in ParamNames<P>]: string };

declare function route<P extends string>(
  path: P,
  handler: (params: Params<P>) => void,
): void;

route("/users/:id", (params) => {
  console.log(params.id.toUpperCase());
});
```

## 124: How does the expected return type affect inference?

TypeScript uses the type a value is assigned to as a hint when it infers a generic return type. This is called return type inference from context. It lets a generic call fill in its type parameter from the variable's annotation.

```ts
declare function makeBox<T>(): { value: T | null };

const box: { value: string | null } = makeBox(); // T is inferred as string
```

## 125: What does Parameters return for optional and rest parameters?

`Parameters` returns a tuple that keeps optional markers and rest elements. Optional parameters stay optional in the tuple, and rest parameters become a rest element.

```ts
declare function log(message: string, level?: number, ...tags: string[]): void;

type LogArgs = Parameters<typeof log>;
// [message: string, level?: number, ...tags: string[]]
```

## 126: How do you use NoInfer to stop a default from driving inference?

`NoInfer` keeps a fallback argument from deciding the type. TypeScript infers the type from the main argument, then checks the fallback against it.

```ts
declare function withFallback<T>(value: T | undefined, fallback: NoInfer<T>): T;

const port = withFallback(undefined as number | undefined, 8080); // T is number
// @ts-expect-error "eighty" is not a number
withFallback(undefined as number | undefined, "eighty");
```

## 127: How does TypeScript order inference when a callback is passed?

TypeScript infers type parameters from non-callback arguments first, then types the callback with the results. This is why an untyped arrow function gets its parameter type from the earlier arguments.

```ts
declare function mapValues<T, U>(items: T[], fn: (item: T) => U): U[];

const lengths = mapValues(["a", "bb"], (s) => s.length); // s is string, result is number[]
```

## 128: Does Object.freeze change the type of an object?

No. `Object.freeze` returns `Readonly<T>`, which is a shallow, type-level marker. The runtime freeze is also shallow, so nested arrays and objects stay writable. For deep immutability you need a deep readonly type and a deep freeze helper.

```ts
const frozen = Object.freeze({ tags: ["a"] }); // Readonly<{ tags: string[] }>

frozen.tags.push("b"); // allowed, the nested array is not frozen
```

## 129: What does ReturnType return for an overloaded function?

For an overloaded function, `ReturnType` uses the last overload signature. Put the most general overload last if you rely on this behavior, or write a specific type for the result you need.

```ts
declare function parse(input: string): number;
declare function parse(input: number): string;

type P = ReturnType<typeof parse>; // string, from the last overload
```

## 130: How do you write a generic memoize function?

Keep the argument tuple and the return type as type parameters, so the wrapped function keeps its signature. The cache key here is simple JSON, which works for plain data arguments.

```ts
function memoize<Args extends unknown[], R>(
  fn: (...args: Args) => R,
): (...args: Args) => R {
  const cache = new Map<string, R>();

  return (...args: Args): R => {
    const key = JSON.stringify(args);
    if (!cache.has(key)) {
      cache.set(key, fn(...args));
    }
    return cache.get(key) as R;
  };
}

const square = memoize((n: number) => n * n);
const nine = square(3); // number
```

## 131: How do you type JSON values recursively?

A JSON value is a primitive, an array of JSON values, or an object whose values are JSON values. A recursive type alias can refer to itself inside arrays and objects.

```ts
type Json = string | number | boolean | null | Json[] | { [key: string]: Json };

const doc: Json = { name: "report", tags: ["a", 1, null] };
```

## 132: When does a recursive type alias fail?

A type alias cannot refer to itself directly as a union member, because the expansion would never end. A self-reference is allowed when it sits inside an object, an array or another type that delays the expansion.

```ts
// type Loop = Loop | string; // error, the alias circularly references itself

type Tree = { value: number; children: Tree[] }; // ok, the reference is inside an object
```

## 133: Why does Omit break a type with an index signature?

`Omit` uses `keyof`, and the `keyof` of a type with an index signature is `string` or `number`. Removing one literal key leaves the index signature, so the named key is no longer in the result, and the result accepts any key.

```ts
type Dict = { [key: string]: number; total: number };

type Rest = Omit<Dict, "total">; // { [x: string]: number }

const r: Rest = { anything: 1 }; // ok, the result accepts any string key
```

## 134: Why does a conditional type on boolean give odd results?

`boolean` is the union `true | false`. A distributive conditional type runs once for each member, so `boolean` splits into two checks and the results join back together.

```ts
type Flip<T> = T extends true ? false : true;

type F = Flip<boolean>; // boolean, from Flip<true> | Flip<false>
```

## 135: What happens when a conditional type receives any?

When the checked type is `any`, TypeScript returns the union of both branches. This is why a conditional type can give a surprising result for `any` values.

```ts
type Kind<T> = T extends string ? "text" : "other";

type R = Kind<any>; // "text" | "other"
```

## 136: What does a distributive conditional type return for never?

A distributive conditional type over `never` returns `never`, because a union with no members is empty. This is different from a wrapped check, which treats `never` as one type.

```ts
type Wrap<T> = T extends unknown ? [T] : never;
type W = Wrap<never>; // never

type WrapWhole<T> = [T] extends [unknown] ? [T] : never;
type W2 = WrapWhole<never>; // [never]
```

## 137: Is a generic function assignable to a more specific function type?

Yes. TypeScript instantiates the generic function with the types it needs, so the identity function can be used where a `number` function is expected.

```ts
declare let identity: <T>(value: T) => T;

const numberFn: (value: number) => number = identity; // ok
```

## 138: Why is a typed Object.keys wrapper unsound?

A typed `keys` helper claims to return only the keys of `T`. At runtime an object can have more keys than its type shows, so the claim is not always true. The cast trusts the caller, so the type can lie.

```ts
function keysOf<T extends object>(obj: T): (keyof T)[] {
  return Object.keys(obj) as (keyof T)[];
}

interface Point {
  x: number;
  y: number;
}

const extra = { x: 1, y: 2, z: 3 };
const p: Point = extra; // allowed, because the check does not run on variables

keysOf(p); // typed as "x" | "y", but the runtime result includes "z"
```

## 139: How would you type an API client from a route map?

Describe each endpoint in one object type with its request body and response type. Build the client function from that map, so a call to an unknown endpoint or with a wrong body is a compile error. The response type comes from the same map, so the caller never writes it twice.

```ts
type Routes = {
  "GET /users": { response: { id: number; name: string }[] };
  "POST /users": { body: { name: string }; response: { id: number } };
};

type RouteKey = keyof Routes;

type BodyOf<K extends RouteKey> = Routes[K] extends { body: infer B }
  ? B
  : never;
type ResponseOf<K extends RouteKey> = Routes[K] extends { response: infer R }
  ? R
  : never;

declare function call<K extends RouteKey>(
  key: K,
  ...body: BodyOf<K> extends never ? [] : [body: BodyOf<K>]
): Promise<ResponseOf<K>>;

async function demo(): Promise<void> {
  const users = await call("GET /users");
  const created = await call("POST /users", { name: "Ada" });
  console.log(users.length, created.id);
}
```

## 140: How do you type a form from a schema of field kinds?

Map a schema of field names to kind names, then map each kind to a value type. The form values type follows the schema, so adding a field updates the values.

```ts
type FieldKinds = { string: string; number: number; boolean: boolean };

type Schema = { email: "string"; age: "number"; subscribed: "boolean" };

type FormValues<S extends Record<string, keyof FieldKinds>> = {
  [K in keyof S]: FieldKinds[S[K]];
};

type Values = FormValues<Schema>;
// { email: string; age: number; subscribed: boolean }
```

## 141: How do you move a JavaScript codebase to strict types without many casts?

Type the boundary first, with `unknown` for inputs and narrowing functions that turn them into real types. Inside the code, the narrowed types flow through without casts. This keeps the unsafe part small and easy to review.

```ts
interface User {
  id: string;
}

function parseUser(json: unknown): User {
  if (
    typeof json === "object" &&
    json !== null &&
    "id" in json &&
    typeof json.id === "string"
  ) {
    return { id: json.id };
  }
  throw new Error("Invalid user payload");
}
```

## 142: How do you fix an "excessively deep" error in a real project?

First find the type that expands too far, often a recursive type applied to a large input. Then cap the input size, switch to a tail-recursive form with an accumulator, or replace the type with a simpler interface. If the type cannot be simplified, a runtime check with a narrow cast at the boundary is often the better trade-off.

```ts
// Before: recursion over an input that can be very large
// type Digits<N extends string> = N extends `${infer H}${infer T}` ? [H, ...Digits<T>] : [];

// After: a plain union that is cheap to check, sized to the real data
type Digit = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9";
```

## 143: How do you check at compile time that two types are equal?

A common trick compares two generic function types whose return types differ only by the checked type. It returns `true` only when the two types are identical, which is stricter than mutual assignability.

```ts
type Equals<A, B> =
  (<T>() => T extends A ? 1 : 2) extends <T>() => T extends B ? 1 : 2
    ? true
    : false;

const a: Equals<string, string> = true;
const b: Equals<string, number> = false;
```

## 144: What is a phantom type parameter?

A phantom type parameter is a type parameter that the runtime value does not use. It only exists in the type system, to tell apart values that have the same runtime shape. A brand is one kind of phantom type.

```ts
declare const userTag: unique symbol;

type Id<Entity> = string & { readonly [userTag]?: Entity };

type UserId = Id<"user">;
const id = "u-1" as UserId; // the Entity tag exists only in the type
```

## 145: How would you type translation keys in a large app?

Build the keys from the nested dictionary with a paths type, like the one for dot-notation paths. Then a `t` function accepts only valid keys and returns a string. The dictionary is the one source of truth, so a missing key is a compile error.

```ts
const messages = {
  home: { title: "Home", subtitle: "Welcome" },
  login: { button: "Sign in" },
} as const;

type MessagePath = "home.title" | "home.subtitle" | "login.button";

declare function t(key: MessagePath): string;

t("home.title"); // ok
// @ts-expect-error "login.title" does not exist
t("login.title");
```

## 146: How do you model a state machine so that events match the state?

Make a map from each state to the events it accepts, and type the transition function with that map. Calling an event that the current state does not accept is a compile error.

```ts
type Transitions = {
  idle: "start";
  running: "pause" | "stop";
  paused: "resume";
};

type State = keyof Transitions;
type Event<S extends State> = Transitions[S];

function send<S extends State>(state: S, event: Event<S>): State {
  console.log(`state ${state} got ${event}`);
  return state;
}

send("idle", "start"); // ok
// @ts-expect-error idle does not accept pause
send("idle", "pause");
```

## 147: How do you type a component that renders a button or a link?

Use a discriminated union on the `as` property. Each variant gets only the props it needs, and the code can narrow on `as` to read them.

```ts
type ButtonProps = { as: "button"; onClick: () => void };
type LinkProps = { as: "a"; href: string };
type Props = ButtonProps | LinkProps;

function render(props: Props): string {
  if (props.as === "a") {
    return `<a href="${props.href}"></a>`;
  }
  return "<button></button>";
}
```

## 148: What should you think about before you export advanced types in a library?

Exported types are part of the public API, so they affect every user. Complex conditional types can produce error messages that users cannot read, and slow the editors of everyone who uses the library. Prefer simple named types, document what each generic parameter means, and test the types with type-level assertions.

```ts
type Equals<A, B> =
  (<T>() => T extends A ? 1 : 2) extends <T>() => T extends B ? 1 : 2
    ? true
    : false;

type Expect<T extends true> = T;

// Public type tests: these lines fail to compile if the type changes.
type Tests = [
  Expect<Equals<ReturnType<() => string>, string>>,
  Expect<Equals<Parameters<(a: number) => void>, [a: number]>>,
];
```

## 149: How do you review a pull request that adds many advanced types?

Check that each type is used, has a clear name and has a test. Ask whether a plain interface or a generic with one constraint would do the same job. Compare the error message for a common mistake before and after the change, and check the type checking time on the project. A type that only the author can read is a maintenance risk.

```ts
// A question to ask in review: can this be a simple generic?
// Hard to read: a nested conditional type with four levels.
// Easier: a named helper with one job, such as IsNever.
type IsNever<T> = [T] extends [never] ? true : false;

const yes: IsNever<never> = true;
const no: IsNever<string> = false;
```

## 150: What changes for advanced types in TypeScript 7.0?

TypeScript 7.0 is the first stable release built on the native compiler written in Go. The type system and the language features covered in this file work the same way, so the type code you write does not change. The main difference is speed: builds and editor checks are much faster on large projects. The programmatic API used by some build tools is still being stabilized, so tools that call the compiler API may need an update or to stay on the older release for now.
