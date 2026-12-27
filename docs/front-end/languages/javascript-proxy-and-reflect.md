# JavaScript Proxy and Reflect Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers cover the Proxy object and the Reflect namespace as defined in ECMAScript 2015 and later, and the examples run in current Node.js and modern browsers.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a Proxy in JavaScript?](#1-what-is-a-proxy-in-javascript)
- [2: What are the two arguments to the Proxy constructor?](#2-what-are-the-two-arguments-to-the-proxy-constructor)
- [3: What is the Reflect object?](#3-what-is-the-reflect-object)
- [4: Why do Proxy traps often use Reflect?](#4-why-do-proxy-traps-often-use-reflect)
- [5: What does the get trap do?](#5-what-does-the-get-trap-do)
- [6: What does the set trap do?](#6-what-does-the-set-trap-do)
- [7: What does the has trap do?](#7-what-does-the-has-trap-do)
- [8: What does the deleteProperty trap do?](#8-what-does-the-deleteproperty-trap-do)
- [9: What does the apply trap do?](#9-what-does-the-apply-trap-do)
- [10: What does the construct trap do?](#10-what-does-the-construct-trap-do)
- [11: Does a Proxy copy the target object?](#11-does-a-proxy-copy-the-target-object)
- [12: What does the ownKeys trap do?](#12-what-does-the-ownkeys-trap-do)
- [13: What does the getOwnPropertyDescriptor trap do?](#13-what-does-the-getownpropertydescriptor-trap-do)
- [14: What does the defineProperty trap do?](#14-what-does-the-defineproperty-trap-do)
- [15: What does the getPrototypeOf trap do?](#15-what-does-the-getprototypeof-trap-do)
- [16: What is a revocable proxy?](#16-what-is-a-revocable-proxy)
- [17: What does Reflect.get do?](#17-what-does-reflectget-do)
- [18: What does Reflect.set do?](#18-what-does-reflectset-do)
- [19: What does Reflect.has do?](#19-what-does-reflecthas-do)
- [20: What does Reflect.ownKeys do?](#20-what-does-reflectownkeys-do)
- [21: What does Reflect.apply do?](#21-what-does-reflectapply-do)
- [22: What does Reflect.construct do?](#22-what-does-reflectconstruct-do)
- [23: What does Reflect.defineProperty return compared with Object.defineProperty?](#23-what-does-reflectdefineproperty-return-compared-with-objectdefineproperty)
- [24: What does Reflect.getOwnPropertyDescriptor do?](#24-what-does-reflectgetownpropertydescriptor-do)
- [25: What does Reflect.getPrototypeOf do?](#25-what-does-reflectgetprototypeof-do)
- [26: What does the setPrototypeOf trap do?](#26-what-does-the-setprototypeof-trap-do)
- [27: What does the isExtensible trap do?](#27-what-does-the-isextensible-trap-do)
- [28: What does the preventExtensions trap do?](#28-what-does-the-preventextensions-trap-do)
- [29: What does Reflect.setPrototypeOf do?](#29-what-does-reflectsetprototypeof-do)
- [30: What does Reflect.isExtensible do?](#30-what-does-reflectisextensible-do)
- [31: What does Reflect.preventExtensions do?](#31-what-does-reflectpreventextensions-do)
- [32: What does Reflect.deleteProperty do?](#32-what-does-reflectdeleteproperty-do)
- [33: Can a Proxy be polyfilled in old browsers?](#33-can-a-proxy-be-polyfilled-in-old-browsers)
- [34: Does a Proxy work with arrays?](#34-does-a-proxy-work-with-arrays)
- [35: What is the receiver argument in a trap?](#35-what-is-the-receiver-argument-in-a-trap)
- [36: What is the value of this when a method is called through a proxy?](#36-what-is-the-value-of-this-when-a-method-is-called-through-a-proxy)
- [37: How can a Proxy return default values?](#37-how-can-a-proxy-return-default-values)
- [38: How can a Proxy support negative array indexes?](#38-how-can-a-proxy-support-negative-array-indexes)
- [39: How can a Proxy log property access during debugging?](#39-how-can-a-proxy-log-property-access-during-debugging)
- [40: Does JSON.stringify work with a Proxy?](#40-does-jsonstringify-work-with-a-proxy)
- [41: What does typeof return for a Proxy?](#41-what-does-typeof-return-for-a-proxy)
- [42: Can a Proxy wrap a primitive value?](#42-can-a-proxy-wrap-a-primitive-value)
- [43: Which traps run for Object.keys?](#43-which-traps-run-for-objectkeys)
- [44: Does instanceof work with a Proxy?](#44-does-instanceof-work-with-a-proxy)
- [45: Can you put a Proxy inside another Proxy?](#45-can-you-put-a-proxy-inside-another-proxy)
- [46: What happens when a trap is not defined in the handler?](#46-what-happens-when-a-trap-is-not-defined-in-the-handler)
- [47: Do traps receive symbol keys?](#47-do-traps-receive-symbol-keys)
- [48: What happens to a Proxy when its target is frozen?](#48-what-happens-to-a-proxy-when-its-target-is-frozen)
- [49: In what order does Reflect.ownKeys return keys?](#49-in-what-order-does-reflectownkeys-return-keys)
- [50: What are common real-world uses of Proxy?](#50-what-are-common-real-world-uses-of-proxy)

### Moderate Questions (51-100)

- [51: How do you validate values with a Proxy?](#51-how-do-you-validate-values-with-a-proxy)
- [52: Why should a set trap return false instead of throwing in some cases?](#52-why-should-a-set-trap-return-false-instead-of-throwing-in-some-cases)
- [53: What is a common bug in a set trap?](#53-what-is-a-common-bug-in-a-set-trap)
- [54: What is the get invariant for non-writable, non-configurable properties?](#54-what-is-the-get-invariant-for-non-writable-non-configurable-properties)
- [55: What is the has invariant?](#55-what-is-the-has-invariant)
- [56: What is the deleteProperty invariant?](#56-what-is-the-deleteproperty-invariant)
- [57: What are the ownKeys invariants?](#57-what-are-the-ownkeys-invariants)
- [58: What are the defineProperty invariants?](#58-what-are-the-defineproperty-invariants)
- [59: What are the getOwnPropertyDescriptor invariants?](#59-what-are-the-getownpropertydescriptor-invariants)
- [60: What are the getPrototypeOf invariants?](#60-what-are-the-getprototypeof-invariants)
- [61: How does a Proxy in a prototype chain affect writes?](#61-how-does-a-proxy-in-a-prototype-chain-affect-writes)
- [62: How does a Proxy in a prototype chain affect reads?](#62-how-does-a-proxy-in-a-prototype-chain-affect-reads)
- [63: Why does the receiver argument matter for getters?](#63-why-does-the-receiver-argument-matter-for-getters)
- [64: How do you make a read-only view of an object?](#64-how-do-you-make-a-read-only-view-of-an-object)
- [65: How can you observe changes to an object with a Proxy?](#65-how-can-you-observe-changes-to-an-object-with-a-proxy)
- [66: How does Vue 3 reactivity use Proxy?](#66-how-does-vue-3-reactivity-use-proxy)
- [67: What were the limits of Vue 2 reactivity compared with Proxy-based reactivity?](#67-what-were-the-limits-of-vue-2-reactivity-compared-with-proxy-based-reactivity)
- [68: Why do libraries cache proxies in a WeakMap?](#68-why-do-libraries-cache-proxies-in-a-weakmap)
- [69: How can you wrap nested objects lazily?](#69-how-can-you-wrap-nested-objects-lazily)
- [70: Why can a method fail when it is called through a proxy and uses private fields?](#70-why-can-a-method-fail-when-it-is-called-through-a-proxy-and-uses-private-fields)
- [71: How do you fix private field access through a proxy?](#71-how-do-you-fix-private-field-access-through-a-proxy)
- [72: Can you check private fields on a proxy with the hash-name in obj syntax?](#72-can-you-check-private-fields-on-a-proxy-with-the-hash-name-in-obj-syntax)
- [73: Why do Map methods fail when called through a proxy?](#73-why-do-map-methods-fail-when-called-through-a-proxy)
- [74: How do you make Map methods work through a proxy?](#74-how-do-you-make-map-methods-work-through-a-proxy)
- [75: Why do Date objects break when wrapped in a Proxy?](#75-why-do-date-objects-break-when-wrapped-in-a-proxy)
- [76: How does a Proxy help with memoization?](#76-how-does-a-proxy-help-with-memoization)
- [77: How do you count how many times a function is called with a Proxy?](#77-how-do-you-count-how-many-times-a-function-is-called-with-a-proxy)
- [78: How do you add timing to a function with a Proxy?](#78-how-do-you-add-timing-to-a-function-with-a-proxy)
- [79: What is a good way to block access to a method on a class?](#79-what-is-a-good-way-to-block-access-to-a-method-on-a-class)
- [80: How do you make a proxy that only allows some keys?](#80-how-do-you-make-a-proxy-that-only-allows-some-keys)
- [81: What does the apply trap's thisArg argument hold?](#81-what-does-the-apply-traps-thisarg-argument-hold)
- [82: How do you make a proxy for a class so that every instance is tracked?](#82-how-do-you-make-a-proxy-for-a-class-so-that-every-instance-is-tracked)
- [83: What happens when you call a class without new through a proxy?](#83-what-happens-when-you-call-a-class-without-new-through-a-proxy)
- [84: How does Reflect.construct differ from calling new with a class?](#84-how-does-reflectconstruct-differ-from-calling-new-with-a-class)
- [85: Why is a Proxy slower than a plain object?](#85-why-is-a-proxy-slower-than-a-plain-object)
- [86: How can you reduce the cost of Proxy use?](#86-how-can-you-reduce-the-cost-of-proxy-use)
- [87: How do you measure the cost of a Proxy?](#87-how-do-you-measure-the-cost-of-a-proxy)
- [88: What does the handler object share with other proxies?](#88-what-does-the-handler-object-share-with-other-proxies)
- [89: Can you use Proxy to expose a function that is only callable a limited number of times?](#89-can-you-use-proxy-to-expose-a-function-that-is-only-callable-a-limited-number-of-times)
- [90: What is the difference between a Proxy and a getter or setter defined with Object.defineProperty?](#90-what-is-the-difference-between-a-proxy-and-a-getter-or-setter-defined-with-objectdefineproperty)
- [91: How do you check whether a value is a Proxy?](#91-how-do-you-check-whether-a-value-is-a-proxy)
- [92: What does Object.prototype.toString show for a Proxy?](#92-what-does-objectprototypetostring-show-for-a-proxy)
- [93: Does Array.isArray work on a Proxy?](#93-does-arrayisarray-work-on-a-proxy)
- [94: How can a Proxy track array length changes?](#94-how-can-a-proxy-track-array-length-changes)
- [95: What happens when you call Array.prototype methods with a proxied array as this?](#95-what-happens-when-you-call-arrayprototype-methods-with-a-proxied-array-as-this)
- [96: How do you cancel an operation from a trap?](#96-how-do-you-cancel-an-operation-from-a-trap)
- [97: What is the difference between a revocable proxy and a normal proxy with a flag?](#97-what-is-the-difference-between-a-revocable-proxy-and-a-normal-proxy-with-a-flag)
- [98: How would you use Proxy to hide a value from logging?](#98-how-would-you-use-proxy-to-hide-a-value-from-logging)
- [99: How does a Proxy work with Object.assign?](#99-how-does-a-proxy-work-with-objectassign)
- [100: How do you test code that uses Proxy?](#100-how-do-you-test-code-that-uses-proxy)

### Advanced Questions (101-150)

- [101: Why does the engine enforce invariants on proxy traps?](#101-why-does-the-engine-enforce-invariants-on-proxy-traps)
- [102: What is the get invariant for accessor properties?](#102-what-is-the-get-invariant-for-accessor-properties)
- [103: What is the set invariant for non-writable, non-configurable properties?](#103-what-is-the-set-invariant-for-non-writable-non-configurable-properties)
- [104: Why does a proxy around a class fail when its get trap changes prototype?](#104-why-does-a-proxy-around-a-class-fail-when-its-get-trap-changes-prototype)
- [105: Can a proxy change whether it is callable after it is created?](#105-can-a-proxy-change-whether-it-is-callable-after-it-is-created)
- [106: Why is typeof a Proxy based on the target and not on the handler?](#106-why-is-typeof-a-proxy-based-on-the-target-and-not-on-the-handler)
- [107: What is a membrane in the context of Proxy?](#107-what-is-a-membrane-in-the-context-of-proxy)
- [108: How would you build a simple membrane?](#108-how-would-you-build-a-simple-membrane)
- [109: How do you revoke every wrapper in a membrane at once?](#109-how-do-you-revoke-every-wrapper-in-a-membrane-at-once)
- [110: Can a Proxy with a has trap be used as a sandbox for a with statement?](#110-can-a-proxy-with-a-has-trap-be-used-as-a-sandbox-for-a-with-statement)
- [111: Is a Proxy enough to build a secure sandbox?](#111-is-a-proxy-enough-to-build-a-secure-sandbox)
- [112: How can a proxy help prevent prototype pollution?](#112-how-can-a-proxy-help-prevent-prototype-pollution)
- [113: What are the ways to hide internal state from users of an object?](#113-what-are-the-ways-to-hide-internal-state-from-users-of-an-object)
- [114: Why can a Proxy break identity checks?](#114-why-can-a-proxy-break-identity-checks)
- [115: Why does structuredClone fail on a Proxy?](#115-why-does-structuredclone-fail-on-a-proxy)
- [116: What happens when you read a revoked proxy?](#116-what-happens-when-you-read-a-revoked-proxy)
- [117: Does typeof still work on a revoked proxy?](#117-does-typeof-still-work-on-a-revoked-proxy)
- [118: How does a Proxy interact with Symbol.isConcatSpreadable?](#118-how-does-a-proxy-interact-with-symbolisconcatspreadable)
- [119: How can a Proxy support lazy loading of data?](#119-how-can-a-proxy-support-lazy-loading-of-data)
- [120: How would you build a schema validator with Proxy?](#120-how-would-you-build-a-schema-validator-with-proxy)
- [121: Why do reactive systems check whether a value changed before they trigger effects?](#121-why-do-reactive-systems-check-whether-a-value-changed-before-they-trigger-effects)
- [122: Why can a reactive setter run twice when the proxy is in a prototype chain?](#122-why-can-a-reactive-setter-run-twice-when-the-proxy-is-in-a-prototype-chain)
- [123: How do reactive libraries batch updates?](#123-how-do-reactive-libraries-batch-updates)
- [124: How would you build a lazy ORM-style relation with Proxy?](#124-how-would-you-build-a-lazy-orm-style-relation-with-proxy)
- [125: A bug shows that Set.has returns false for an object you added. What might cause it?](#125-a-bug-shows-that-sethas-returns-false-for-an-object-you-added-what-might-cause-it)
- [126: Does Object.freeze on a proxy freeze the target?](#126-does-objectfreeze-on-a-proxy-freeze-the-target)
- [127: Can a getOwnPropertyDescriptor trap report a property that is not on the target?](#127-can-a-getownpropertydescriptor-trap-report-a-property-that-is-not-on-the-target)
- [128: In what order do the traps run when you assign a property through a proxy whose set trap calls Reflect.set with the proxy as receiver?](#128-in-what-order-do-the-traps-run-when-you-assign-a-property-through-a-proxy-whose-set-trap-calls-reflectset-with-the-proxy-as-receiver)
- [129: Why does a set trap that writes to the receiver cause infinite recursion?](#129-why-does-a-set-trap-that-writes-to-the-receiver-cause-infinite-recursion)
- [130: What causes infinite recursion in a get trap?](#130-what-causes-infinite-recursion-in-a-get-trap)
- [131: How do you find a Proxy recursion bug quickly?](#131-how-do-you-find-a-proxy-recursion-bug-quickly)
- [132: What happens when a Proxy is converted to a string?](#132-what-happens-when-a-proxy-is-converted-to-a-string)
- [133: What traps run for Object.prototype.hasOwnProperty.call(proxy, key)?](#133-what-traps-run-for-objectprototypehasownpropertycallproxy-key)
- [134: How do you give a proxy a custom iteration behavior?](#134-how-do-you-give-a-proxy-a-custom-iteration-behavior)
- [135: What is the attenuation pattern with Proxy?](#135-what-is-the-attenuation-pattern-with-proxy)
- [136: Why is a blocklist in a get trap weak for security?](#136-why-is-a-blocklist-in-a-get-trap-weak-for-security)
- [137: Why is running code from an untrusted proxy risky?](#137-why-is-running-code-from-an-untrusted-proxy-risky)
- [138: How can a proxy hide the real object from callers while still forwarding calls?](#138-how-can-a-proxy-hide-the-real-object-from-callers-while-still-forwarding-calls)
- [139: Why can a Proxy-based permission check miss symbol keys?](#139-why-can-a-proxy-based-permission-check-miss-symbol-keys)
- [140: How do you test the traps of a Proxy without running the whole app?](#140-how-do-you-test-the-traps-of-a-proxy-without-running-the-whole-app)
- [141: How do you count trap calls in a test?](#141-how-do-you-count-trap-calls-in-a-test)
- [142: How does Vue wrap a primitive value when Proxy cannot wrap it?](#142-how-does-vue-wrap-a-primitive-value-when-proxy-cannot-wrap-it)
- [143: How does a reactive system track iteration over an object's keys?](#143-how-does-a-reactive-system-track-iteration-over-an-objects-keys)
- [144: Why do reactive Map and Set need special handling?](#144-why-do-reactive-map-and-set-need-special-handling)
- [145: How do you use a Proxy to build a copy-on-write snapshot?](#145-how-do-you-use-a-proxy-to-build-a-copy-on-write-snapshot)
- [146: How do you design a Proxy API for a library that other developers will use?](#146-how-do-you-design-a-proxy-api-for-a-library-that-other-developers-will-use)
- [147: How do you tie a revocable proxy to a component's lifetime?](#147-how-do-you-tie-a-revocable-proxy-to-a-components-lifetime)
- [148: When is a Proxy a poor choice?](#148-when-is-a-proxy-a-poor-choice)
- [149: What questions should you ask before adding a Proxy to a codebase?](#149-what-questions-should-you-ask-before-adding-a-proxy-to-a-codebase)
- [150: How would you explain Proxy and Reflect in a design review?](#150-how-would-you-explain-proxy-and-reflect-in-a-design-review)

---

# Easy Questions (1-50)

## 1: What is a Proxy in JavaScript?

A Proxy is an object that wraps another object (the target) and sits between the code and that object. Every operation on the proxy, such as reading a property or calling a function, can be intercepted by a handler function you provide. If the handler does not define a trap for an operation, the operation goes straight to the target.

```javascript
const target = { name: "Ada" };
const proxy = new Proxy(target, {});

console.log(proxy.name); // 'Ada', forwarded to target
```

## 2: What are the two arguments to the Proxy constructor?

The first argument is the target, which can be any object, including arrays, functions and class instances. The second argument is the handler, an object whose methods (called traps) define custom behavior for operations on the proxy. The handler can be empty.

```javascript
const proxy = new Proxy(
  {},
  {
    get(target, key, receiver) {
      return `You asked for ${String(key)}`;
    },
  },
);

console.log(proxy.hello); // 'You asked for hello'
```

## 3: What is the Reflect object?

Reflect is a built-in namespace object that holds methods for the internal operations of JavaScript objects, such as getting a property, setting a property or checking if a property exists. It is not a constructor, so you cannot write `new Reflect()`. Its methods have the same names as the matching Proxy traps, which makes it easy to forward the default behavior from inside a trap.

```javascript
const obj = { a: 1 };

console.log(Reflect.get(obj, "a")); // 1
console.log(Reflect.has(obj, "a")); // true
```

## 4: Why do Proxy traps often use Reflect?

Each trap receives the target and the arguments of the operation. Calling the matching Reflect method runs the default behavior for that operation, so you can add logic before or after it without writing the default code yourself. It also keeps the behavior correct for special cases, such as getters and inherited properties.

```javascript
const proxy = new Proxy(
  { x: 1 },
  {
    get(target, key, receiver) {
      console.log(`reading ${String(key)}`);
      return Reflect.get(target, key, receiver);
    },
  },
);

proxy.x; // logs 'reading x', returns 1
```

## 5: What does the get trap do?

The get trap runs when code reads a property, for example `proxy.name` or `proxy['name']`. It receives the target, the property key and the receiver (usually the proxy itself). Whatever the trap returns becomes the value of the read.

```javascript
const user = new Proxy(
  { name: "Ada" },
  {
    get(target, key) {
      return key in target ? target[key] : "unknown";
    },
  },
);

console.log(user.name); // 'Ada'
console.log(user.email); // 'unknown'
```

## 6: What does the set trap do?

The set trap runs when code assigns a value to a property, for example `proxy.age = 30`. It receives the target, the key, the new value and the receiver. It must return a truthy value when the assignment succeeds. In strict mode, returning a falsy value throws a TypeError.

```javascript
const store = new Proxy(
  {},
  {
    set(target, key, value) {
      console.log(`setting ${String(key)} to ${value}`);
      return Reflect.set(target, key, value);
    },
  },
);

store.count = 5; // logs 'setting count to 5'
```

## 7: What does the has trap do?

The has trap runs for the `in` operator, such as `'name' in proxy`. It lets you decide whether a property appears to exist. It does not run for `Object.keys` or `for...in`, which use the ownKeys trap and getOwnPropertyDescriptor trap instead.

```javascript
const hidden = new Proxy(
  { _secret: 1, visible: 2 },
  {
    has(target, key) {
      if (key.startsWith("_")) return false;
      return Reflect.has(target, key);
    },
  },
);

console.log("_secret" in hidden); // false
console.log("visible" in hidden); // true
```

## 8: What does the deleteProperty trap do?

The deleteProperty trap runs for the `delete` operator. It receives the target and the key. Return true to report that the delete worked. In strict mode, returning false throws a TypeError.

```javascript
const data = new Proxy(
  { id: 1, token: "abc" },
  {
    deleteProperty(target, key) {
      if (key === "id") {
        console.log("id cannot be removed");
        return false;
      }
      return Reflect.deleteProperty(target, key);
    },
  },
);

delete data.token; // removed
```

## 9: What does the apply trap do?

The apply trap runs when a proxy wraps a function and the function is called, for example `proxy(1, 2)`. It receives the target function, the value of `this` and an array of the arguments. This is a common way to add logging or timing around a function without changing its code.

```javascript
function add(a, b) {
  return a + b;
}

const loggedAdd = new Proxy(add, {
  apply(target, thisArg, args) {
    console.log("add called with", args);
    return Reflect.apply(target, thisArg, args);
  },
});

console.log(loggedAdd(2, 3)); // logs the args, then 5
```

## 10: What does the construct trap do?

The construct trap runs when a proxy wraps a constructor and it is called with `new`. It receives the target, the argument list and the new.target value. It must return an object.

```javascript
class Point {
  constructor(x, y) {
    this.x = x;
    this.y = y;
  }
}

const TrackedPoint = new Proxy(Point, {
  construct(target, args, newTarget) {
    console.log("creating a Point");
    return Reflect.construct(target, args, newTarget);
  },
});

const p = new TrackedPoint(1, 2); // logs 'creating a Point'
```

## 11: Does a Proxy copy the target object?

No. A proxy does not copy the target. It forwards operations to the same target object, so changes made directly to the target are visible through the proxy, and changes made through the proxy change the target. The only time the target is not updated is when a trap is written to not forward the operation.

```javascript
const target = { count: 0 };
const proxy = new Proxy(target, {});

target.count = 10;
console.log(proxy.count); // 10
```

## 12: What does the ownKeys trap do?

The ownKeys trap runs for operations that list the own property keys of an object, such as `Object.keys`, `Object.getOwnPropertyNames`, `Reflect.ownKeys` and `for...in` (together with other traps). It must return an array of strings and symbols. It is used when you want the proxy to show a custom list of keys.

```javascript
const config = new Proxy(
  { debug: true, _internal: 1 },
  {
    ownKeys(target) {
      return Reflect.ownKeys(target).filter((key) => !key.startsWith("_"));
    },
    getOwnPropertyDescriptor(target, key) {
      return Reflect.getOwnPropertyDescriptor(target, key);
    },
  },
);

console.log(Object.keys(config)); // ['debug']
```

## 13: What does the getOwnPropertyDescriptor trap do?

This trap runs when code asks for the descriptor of a property, for example with `Object.getOwnPropertyDescriptor` or when `Object.keys` checks that a key is enumerable. It must return a descriptor object or undefined. The result must follow the rules of the invariants, so you cannot report a property as existing when the target has no matching property that is configurable.

## 14: What does the defineProperty trap do?

The defineProperty trap runs for `Object.defineProperty`, `Reflect.defineProperty` and some assignments that create new properties. It receives the target, the key and the descriptor. Return true if the definition is accepted. You can use it to block or validate property definitions.

```javascript
const frozenish = new Proxy(
  {},
  {
    defineProperty(target, key, descriptor) {
      console.log(`defining ${String(key)}`);
      return Reflect.defineProperty(target, key, descriptor);
    },
  },
);

Object.defineProperty(frozenish, "id", { value: 7 });
```

## 15: What does the getPrototypeOf trap do?

The getPrototypeOf trap runs for `Object.getPrototypeOf`, `Reflect.getPrototypeOf`, the `instanceof` operator and some other checks. It must return an object or null. If the target is not extensible, the value returned must match the real prototype of the target.

```javascript
const proxy = new Proxy([], {
  getPrototypeOf(target) {
    return Reflect.getPrototypeOf(target);
  },
});

console.log(proxy instanceof Array); // true
```

## 16: What is a revocable proxy?

A revocable proxy is created with `Proxy.revocable(target, handler)`. It returns an object with two fields: `proxy`, the proxy itself, and `revoke`, a function that disables the proxy. After you call `revoke()`, any operation on the proxy throws a TypeError. This is useful when you want to give access to an object for a limited time.

```javascript
const { proxy, revoke } = Proxy.revocable({ secret: 42 }, {});

console.log(proxy.secret); // 42
revoke();
// proxy.secret now throws a TypeError
```

## 17: What does Reflect.get do?

Reflect.get(target, propertyKey, receiver) reads a property from an object. The optional third argument, receiver, sets the value of `this` for getter functions. Without the receiver argument, getters run with the target as `this`.

```javascript
const obj = {
  first: "Ada",
  get greeting() {
    return `Hello, ${this.first}`;
  },
};

console.log(Reflect.get(obj, "greeting")); // 'Hello, Ada'
```

## 18: What does Reflect.set do?

Reflect.set(target, propertyKey, value, receiver) sets a property and returns true or false. It does not throw when the assignment fails, which makes it safe to use inside a set trap. Use the return value to tell whether the set worked.

```javascript
const obj = Object.freeze({ a: 1 });

console.log(Reflect.set(obj, "a", 2)); // false, the object is frozen
console.log(obj.a); // 1
```

## 19: What does Reflect.has do?

Reflect.has(target, propertyKey) does the same check as the `in` operator. It returns true if the property exists on the object or in its prototype chain. It is a function, so it is easy to pass around or call from a trap.

```javascript
console.log(Reflect.has({ a: 1 }, "a")); // true
console.log(Reflect.has({ a: 1 }, "toString")); // true, from the prototype
```

## 20: What does Reflect.ownKeys do?

Reflect.ownKeys(target) returns an array of all the own property keys of an object. This includes string keys that are not enumerable and symbol keys. It is the most complete way to list keys, and it is the one to use inside an ownKeys trap.

```javascript
const sym = Symbol("id");
const obj = { name: "Ada", [sym]: 1 };
Object.defineProperty(obj, "hidden", { value: true, enumerable: false });

console.log(Reflect.ownKeys(obj)); // ['name', 'hidden', Symbol(id)]
```

## 21: What does Reflect.apply do?

Reflect.apply(fn, thisArg, argsArray) calls a function with a given `this` value and an array of arguments. It is the same as `fn.apply(thisArg, argsArray)`, but it works even if the function has its own `apply` property. Inside an apply trap, use it to call the original function.

```javascript
function greet(greeting, name) {
  return `${greeting}, ${name} (${this.role})`;
}

const admin = { role: "admin" };
console.log(Reflect.apply(greet, admin, ["Hi", "Ada"]));
// 'Hi, Ada (admin)'
```

## 22: What does Reflect.construct do?

Reflect.construct(target, argumentsList, newTarget) creates an object by calling a constructor, the same way `new` does. The optional newTarget argument decides which constructor the new object's prototype comes from. It is used in construct traps and when you build subclass behavior.

```javascript
class Base {
  constructor() {
    this.kind = "base";
  }
}

const obj = Reflect.construct(Base, []);
console.log(obj.kind); // 'base'
console.log(obj instanceof Base); // true
```

## 23: What does Reflect.defineProperty return compared with Object.defineProperty?

Object.defineProperty throws a TypeError when the definition fails. Reflect.defineProperty returns false instead. Because of that, Reflect.defineProperty is the better choice inside traps, where you want to check the result and not throw.

```javascript
const frozen = Object.freeze({});

console.log(Reflect.defineProperty(frozen, "x", { value: 1 })); // false

try {
  Object.defineProperty(frozen, "x", { value: 1 });
} catch (err) {
  console.log(err.name); // 'TypeError'
}
```

## 24: What does Reflect.getOwnPropertyDescriptor do?

Reflect.getOwnPropertyDescriptor(target, key) returns the descriptor of an own property, or undefined if the property does not exist on the object itself. Inherited properties are not included. Use it in a getOwnPropertyDescriptor trap to return the real descriptor.

```javascript
const obj = { a: 1 };
console.log(Reflect.getOwnPropertyDescriptor(obj, "a"));
// { value: 1, writable: true, enumerable: true, configurable: true }
console.log(Reflect.getOwnPropertyDescriptor(obj, "toString")); // undefined
```

## 25: What does Reflect.getPrototypeOf do?

Reflect.getPrototypeOf(target) returns the prototype of an object, or null if it has none. It is the same as `Object.getPrototypeOf`, but it is part of Reflect, so it can be used in traps and combined with the other Reflect methods.

```javascript
console.log(Reflect.getPrototypeOf([]) === Array.prototype); // true
console.log(Reflect.getPrototypeOf(Object.create(null))); // null
```

## 26: What does the setPrototypeOf trap do?

The setPrototypeOf trap runs for `Object.setPrototypeOf`, `Reflect.setPrototypeOf` and the `__proto__` setter. It receives the target and the new prototype, and it must return true or false. Use it when you want to stop code from changing the prototype of an object.

```javascript
const locked = new Proxy(
  {},
  {
    setPrototypeOf() {
      return false;
    },
  },
);

console.log(Reflect.setPrototypeOf(locked, {})); // false
```

## 27: What does the isExtensible trap do?

The isExtensible trap runs for `Object.isExtensible` and `Reflect.isExtensible`. It must return a boolean. The value must match the real state of the target, because the engine checks it against the target. You cannot report a different value than the target has.

## 28: What does the preventExtensions trap do?

The preventExtensions trap runs for `Object.preventExtensions`, `Object.seal`, `Object.freeze` and `Reflect.preventExtensions`. It returns true if the object can no longer get new properties. A proxy can only return true when the target has really been made non-extensible.

```javascript
const target = {};
const proxy = new Proxy(target, {
  preventExtensions(t) {
    return Reflect.preventExtensions(t);
  },
});

Object.preventExtensions(proxy);
console.log(Object.isExtensible(target)); // false
```

## 29: What does Reflect.setPrototypeOf do?

Reflect.setPrototypeOf(target, prototype) changes the prototype of an object. It returns true if the change worked and false if it did not, for example when the object is not extensible. It does not throw, so it is safe to use in traps.

```javascript
const child = {};
const parent = {
  greet() {
    return "hi";
  },
};

console.log(Reflect.setPrototypeOf(child, parent)); // true
console.log(child.greet()); // 'hi'
```

## 30: What does Reflect.isExtensible do?

Reflect.isExtensible(target) returns true if new properties can be added to the object. It returns false after the object has been made non-extensible with `Object.preventExtensions`, `Object.seal` or `Object.freeze`.

```javascript
const obj = { a: 1 };
console.log(Reflect.isExtensible(obj)); // true

Object.preventExtensions(obj);
console.log(Reflect.isExtensible(obj)); // false
```

## 31: What does Reflect.preventExtensions do?

Reflect.preventExtensions(target) stops an object from getting new properties. It returns true if the change worked. It does not freeze existing properties, so they can still be changed or deleted unless you set those attributes too.

```javascript
const obj = { a: 1 };
Reflect.preventExtensions(obj);

obj.a = 2; // allowed, the property already exists
obj.b = 3; // silently ignored in sloppy mode, TypeError in strict mode
console.log(obj); // { a: 2 }
```

## 32: What does Reflect.deleteProperty do?

Reflect.deleteProperty(target, key) removes an own property and returns true or false. It does not throw in strict mode when the property cannot be removed, which is different from the `delete` operator. Use it in a deleteProperty trap.

```javascript
const obj = { a: 1 };
Object.defineProperty(obj, "b", { value: 2, configurable: false });

console.log(Reflect.deleteProperty(obj, "a")); // true
console.log(Reflect.deleteProperty(obj, "b")); // false
```

## 33: Can a Proxy be polyfilled in old browsers?

No. A Proxy cannot be fully polyfilled because it needs to intercept built-in operations like property access, which older engines do not expose. Internet Explorer never supported Proxy, and it is not available in IE 11. Current browsers and Node.js all support it, so most projects no longer need to think about this.

## 34: Does a Proxy work with arrays?

Yes. Arrays can be wrapped in a proxy, and array methods like `push` still work because they read and write properties through the proxy. When you call `push`, the set trap runs for the new index and then for `length`. This makes arrays a common target for observing changes.

```javascript
const items = new Proxy([], {
  set(target, key, value) {
    console.log(`set ${String(key)} = ${value}`);
    return Reflect.set(target, key, value);
  },
});

items.push("a");
// logs: set 0 = a
// logs: set length = 1
```

## 35: What is the receiver argument in a trap?

The receiver is the object the operation was started on. For a direct property read, it is usually the proxy. When a proxy is in the prototype chain of another object, the receiver can be the child object instead. Passing the receiver to Reflect.get or Reflect.set keeps getters and setters working correctly.

## 36: What is the value of this when a method is called through a proxy?

When you call a method through a proxy, such as `proxy.method()`, `this` is the proxy, not the target. This means any property read inside the method goes through the get trap again. This is useful for tracking, but it can also cause surprises when a method stores data in private fields, which you will see later in this file.

```javascript
const obj = {
  name: "Ada",
  hello() {
    return `hi, ${this.name}`;
  },
};

const proxy = new Proxy(obj, {
  get(target, key, receiver) {
    console.log(`get ${String(key)}`);
    return Reflect.get(target, key, receiver);
  },
});

proxy.hello(); // logs 'get hello', then 'get name'
```

## 37: How can a Proxy return default values?

Inside the get trap, check whether the property exists. If it does not, return a default value. This is a simple way to avoid `undefined` errors for optional settings.

```javascript
const settings = new Proxy(
  { theme: "dark" },
  {
    get(target, key) {
      return key in target ? target[key] : "none";
    },
  },
);

console.log(settings.theme); // 'dark'
console.log(settings.language); // 'none'
```

## 38: How can a Proxy support negative array indexes?

Read the key in the get trap. If it is a string that looks like a negative number, convert it to a position counted from the end of the array. Array indexes are strings when they reach the trap, so you need to convert them.

```javascript
function fromEnd(array) {
  return new Proxy(array, {
    get(target, key, receiver) {
      const index = Number(key);
      if (typeof key === "string" && Number.isInteger(index) && index < 0) {
        return Reflect.get(target, target.length + index, receiver);
      }
      return Reflect.get(target, key, receiver);
    },
  });
}

const list = fromEnd(["a", "b", "c"]);
console.log(list[-1]); // 'c'
```

## 39: How can a Proxy log property access during debugging?

Add a get trap and a set trap that print the key and value, then forward the operation with Reflect. Remove the proxy when you are done, or keep the logging behind a flag, so you do not slow down production code.

```javascript
function debugLog(obj, label) {
  return new Proxy(obj, {
    get(target, key, receiver) {
      console.log(`[${label}] read ${String(key)}`);
      return Reflect.get(target, key, receiver);
    },
    set(target, key, value, receiver) {
      console.log(`[${label}] write ${String(key)}`);
      return Reflect.set(target, key, value, receiver);
    },
  });
}
```

## 40: Does JSON.stringify work with a Proxy?

Yes. JSON.stringify reads the keys with ownKeys and the values with get, so a proxy works as long as those traps return the right data. A proxy around a plain object produces the same JSON as the object.

```javascript
const data = new Proxy({ id: 1, name: "Ada" }, {});
console.log(JSON.stringify(data)); // '{"id":1,"name":"Ada"}'
```

## 41: What does typeof return for a Proxy?

The result depends on the target. A proxy around a plain object returns 'object'. A proxy around a function returns 'function', because the proxy is callable only when the target is callable. Typeof does not run any trap.

```javascript
console.log(typeof new Proxy({}, {})); // 'object'
console.log(typeof new Proxy(() => {}, {})); // 'function'
```

## 42: Can a Proxy wrap a primitive value?

No. The target of a Proxy must be an object or a function. Passing a string, number, boolean, symbol, bigint, null or undefined throws a TypeError.

```javascript
try {
  new Proxy("text", {});
} catch (err) {
  console.log(err.name); // 'TypeError'
}
```

## 43: Which traps run for Object.keys?

Object.keys calls the ownKeys trap to get the list of keys. For each key, it calls getOwnPropertyDescriptor to check whether the property is enumerable. Only enumerable string keys are returned. If you filter keys in ownKeys, you usually need to filter in getOwnPropertyDescriptor as well, or the result will be inconsistent.

## 44: Does instanceof work with a Proxy?

Yes. The instanceof operator walks the prototype chain of the left side using the getPrototypeOf trap. If the proxy has the same prototype as the class, `proxy instanceof MyClass` returns true. A proxy around an array, for example, returns true for `instanceof Array`.

```javascript
const list = new Proxy([], {});
console.log(list instanceof Array); // true
```

## 45: Can you put a Proxy inside another Proxy?

Yes. A proxy's target can be another proxy. Each layer runs its own traps and forwards operations to the layer below it. This is a clean way to split logic into small layers, such as one layer for validation and another for logging, though many layers slow down each operation.

```javascript
const inner = new Proxy(
  { n: 1 },
  {
    get(t, k, r) {
      return Reflect.get(t, k, r);
    },
  },
);

const outer = new Proxy(inner, {
  get(t, k, r) {
    console.log(`outer read ${String(k)}`);
    return Reflect.get(t, k, r);
  },
});

console.log(outer.n); // logs 'outer read n', then 1
```

## 46: What happens when a trap is not defined in the handler?

The operation is forwarded to the target as if there were no proxy. The handler does not need to define every trap. An empty handler `{}` makes the proxy behave like the target in all cases.

## 47: Do traps receive symbol keys?

Yes. The key argument can be a string or a symbol. Many built-in operations use symbols, such as `Symbol.iterator` for loops, `Symbol.toPrimitive` for conversions and `Symbol.toStringTag` for `Object.prototype.toString`. If your get trap assumes every key is a string, these built-in lookups can break, so check the type with `typeof key === 'string'` when needed.

```javascript
const proxy = new Proxy([1, 2], {
  get(target, key, receiver) {
    if (typeof key === "symbol") {
      console.log("symbol read:", key.toString());
    }
    return Reflect.get(target, key, receiver);
  },
});

for (const n of proxy) {
  console.log(n);
}
```

## 48: What happens to a Proxy when its target is frozen?

A frozen target cannot be changed, so the proxy has to follow the same rules. The traps that report property values must return the same values that the target has. If a get trap returns a different value for a non-writable, non-configurable property, the engine throws a TypeError. This is an invariant, covered later in this file.

## 49: In what order does Reflect.ownKeys return keys?

Reflect.ownKeys returns integer-like keys first, in ascending numeric order. Then it returns string keys in the order they were added. Symbol keys come last, also in the order they were added. Object.keys follows the same order, but it only includes enumerable string keys.

```javascript
const obj = { b: 1, 2: "two", a: 2, 1: "one", [Symbol("s")]: 3 };
console.log(Reflect.ownKeys(obj));
// ['1', '2', 'b', 'a', Symbol(s)]
```

## 50: What are common real-world uses of Proxy?

Common uses include validating assignments, providing default values, logging access, hiding internal fields, creating observable state (for example, in Vue 3), wrapping remote objects in client code, and building revocable access to sensitive objects. Each of these uses one or more traps and usually calls Reflect to keep the default behavior.

# Moderate Questions (51-100)

## 51: How do you validate values with a Proxy?

Put the check in the set trap. If the value is not allowed, throw an error or return false. If it is allowed, forward the write with Reflect.set. This keeps the rule in one place, no matter which code writes to the object.

```javascript
function createUser(data) {
  return new Proxy(data, {
    set(target, key, value, receiver) {
      if (key === "age" && (!Number.isInteger(value) || value < 0)) {
        throw new TypeError("age must be a non-negative integer");
      }
      return Reflect.set(target, key, value, receiver);
    },
  });
}

const user = createUser({ name: "Ada", age: 36 });
user.age = 37; // ok
user.age = -1; // throws TypeError
```

## 52: Why should a set trap return false instead of throwing in some cases?

If the trap returns false, the engine throws a TypeError only in strict mode. In sloppy mode, the assignment fails silently. Throwing your own error gives a clear message in both modes. Returning false is useful when you want the standard failure behavior and the caller can check the result.

## 53: What is a common bug in a set trap?

The most common bug is forgetting to return a value. If the set trap does not return true, strict mode code throws a TypeError even when the assignment was fine. Another bug is returning true after a failed validation, which hides the problem and lets bad data in.

```javascript
const bad = new Proxy(
  {},
  {
    set(target, key, value) {
      target[key] = value;
      // forgot to return true, strict mode code will throw
    },
  },
);
```

## 54: What is the get invariant for non-writable, non-configurable properties?

If the target has a property that is non-writable and non-configurable, the get trap must return the same value that the target holds. Returning anything else makes the engine throw a TypeError. This keeps frozen values consistent for all readers.

```javascript
const target = {};
Object.defineProperty(target, "id", {
  value: 1,
  writable: false,
  configurable: false,
});

const proxy = new Proxy(target, {
  get() {
    return 2;
  },
});

// proxy.id throws a TypeError, because the trap returned 2 instead of 1
```

## 55: What is the has invariant?

The has trap cannot hide a property that is non-configurable on the target. If the target has a non-configurable own property, `'key' in proxy` must return true. The has trap also cannot report a property as missing when the target is not extensible and still has that property.

## 56: What is the deleteProperty invariant?

A deleteProperty trap cannot report success when the property is non-configurable on the target. If it returns true for such a property, the engine throws a TypeError. Use Reflect.deleteProperty and return its result to avoid mistakes.

## 57: What are the ownKeys invariants?

The ownKeys trap must return an array of strings and symbols with no duplicates. The result must include every non-configurable own key of the target. If the target is not extensible, the result must contain exactly the keys of the target, no more and no fewer. Breaking any of these rules throws a TypeError.

```javascript
const target = {};
Object.defineProperty(target, "fixed", {
  value: 1,
  enumerable: true,
  configurable: false,
});

const proxy = new Proxy(target, {
  ownKeys() {
    return []; // fixed is missing, so this throws a TypeError
  },
});

// Object.keys(proxy) throws
```

## 58: What are the defineProperty invariants?

A defineProperty trap cannot say a definition worked when it would not be allowed on the target. For example, you cannot add a non-configurable property that the target does not have, and you cannot report success for a non-configurable change on a non-configurable target property. Forwarding to Reflect.defineProperty keeps you within the rules.

## 59: What are the getOwnPropertyDescriptor invariants?

The trap must return an object or undefined. It cannot report a property as non-configurable unless the target has that property as non-configurable. It also cannot hide a non-configurable property of the target. These rules make sure that the descriptors the proxy reports match what the target can actually support.

## 60: What are the getPrototypeOf invariants?

If the target is not extensible, the getPrototypeOf trap must return the same prototype as the target. In all cases, the return value must be an object or null. A proxy cannot pretend to have a prototype that the target does not have when the target is frozen or sealed.

## 61: How does a Proxy in a prototype chain affect writes?

When an object inherits from a proxy and you assign a property on the child, the set trap of the proxy runs. Its receiver argument is the child object. If you call Reflect.set without the receiver, the value is written to the proxy's target instead of the child, which is usually a bug.

```javascript
const parent = new Proxy(
  {},
  {
    set(target, key, value, receiver) {
      console.log("set trap, receiver is child:", receiver === child);
      return Reflect.set(target, key, value, receiver);
    },
  },
);

const child = Object.create(parent);
child.x = 1;

console.log(Object.keys(child)); // ['x']
console.log(Object.keys(parent)); // []
```

## 62: How does a Proxy in a prototype chain affect reads?

When a property is not found on the child, the lookup goes up the chain to the proxy. The get trap runs with the child as the receiver. This is how you can add default values or lazy properties to many objects at once, by putting one proxy at the top of their prototype chain.

## 63: Why does the receiver argument matter for getters?

A getter runs with `this` set to the receiver. If a trap reads the target with `target[key]`, a getter runs with `this` as the target. If the trap uses `Reflect.get(target, key, receiver)`, the getter runs with `this` as the receiver, which keeps the object's real behavior, including reads that go back through the proxy.

## 64: How do you make a read-only view of an object?

Return a proxy whose set, deleteProperty and defineProperty traps all return false. Reads still work, and writes fail. This is useful for exposing configuration or state to other code without letting it change the data.

```javascript
function readOnly(obj) {
  return new Proxy(obj, {
    set() {
      return false;
    },
    deleteProperty() {
      return false;
    },
    defineProperty() {
      return false;
    },
  });
}

const config = readOnly({ port: 3000 });
config.port = 4000; // fails in sloppy mode, TypeError in strict mode
```

## 65: How can you observe changes to an object with a Proxy?

Wrap the object in a proxy. In the get trap, record which key is being read. In the set trap, forward the write and then run the listeners for that key. This is the basic idea behind reactive state libraries.

```javascript
function observable(obj, onChange) {
  return new Proxy(obj, {
    set(target, key, value, receiver) {
      const ok = Reflect.set(target, key, value, receiver);
      if (ok) onChange(key, value);
      return ok;
    },
  });
}

const state = observable({ count: 0 }, (key, value) => {
  console.log(`${key} changed to ${value}`);
});

state.count++; // logs 'count changed to 1'
```

## 66: How does Vue 3 reactivity use Proxy?

Vue 3 wraps reactive objects in a Proxy. The get trap records the currently running effect as a dependency of that key, which is called tracking. The set trap runs the effects that depend on the key, which is called triggering. Dependencies are stored in a WeakMap keyed by the target object, then by property key, so unused objects can be garbage collected.

## 67: What were the limits of Vue 2 reactivity compared with Proxy-based reactivity?

Vue 2 used Object.defineProperty, which can only watch properties that exist when the object is made reactive. Adding a new property needed Vue.set, and changes to arrays by index or by length were not detected. Proxy watches the whole object, so new properties and array index changes are detected without special helpers.

## 68: Why do libraries cache proxies in a WeakMap?

Wrapping the same object twice would give two different proxies, and comparing them with === would be false. A WeakMap that maps each original object to its proxy returns the same proxy every time. Because the keys are weak, the cache does not stop objects from being garbage collected.

```javascript
const proxyCache = new WeakMap();

function reactiveProxy(obj) {
  if (proxyCache.has(obj)) return proxyCache.get(obj);
  const proxy = new Proxy(obj, {});
  proxyCache.set(obj, proxy);
  return proxy;
}
```

## 69: How can you wrap nested objects lazily?

In the get trap, check whether the returned value is an object. If it is, return a proxy for that object instead of the raw value. This way, nested objects are only wrapped when they are read, which saves work for large data.

```javascript
function deepObserve(obj, onChange) {
  return new Proxy(obj, {
    get(target, key, receiver) {
      const value = Reflect.get(target, key, receiver);
      if (value !== null && typeof value === "object") {
        return deepObserve(value, onChange);
      }
      return value;
    },
    set(target, key, value, receiver) {
      onChange(key, value);
      return Reflect.set(target, key, value, receiver);
    },
  });
}
```

## 70: Why can a method fail when it is called through a proxy and uses private fields?

Private fields (`#name`) are stored on the real instance, and only code running on that instance can read them. When you call a method through a proxy, `this` is the proxy, which does not have the private field. Reading `this.#name` then throws a TypeError.

```javascript
class Counter {
  #count = 0;
  increment() {
    this.#count++;
    return this.#count;
  }
}

const counter = new Counter();
const proxy = new Proxy(counter, {});

proxy.increment(); // TypeError: Cannot read private member
```

## 71: How do you fix private field access through a proxy?

Bind the methods to the real object before calling them, or make the methods use the original object, not the proxy. Another option is to return the original instance from the get trap for methods. Keep in mind that the proxy still cannot see the private fields by itself.

```javascript
const proxy = new Proxy(counter, {
  get(target, key, receiver) {
    const value = Reflect.get(target, key, target); // use target as receiver
    return typeof value === "function" ? value.bind(target) : value;
  },
});

proxy.increment(); // works, this is the real counter
```

## 72: Can you check private fields on a proxy with the hash-name in obj syntax?

The `#name in obj` check looks at the real object's private fields. It does not run any proxy trap, and it returns false for a proxy, because the proxy does not have the private field. It is useful for checking that a value is a real instance of a class with private fields.

## 73: Why do Map methods fail when called through a proxy?

Map methods check that `this` is a real Map with an internal slot. A proxy is a separate object, so `Map.prototype.get` called on the proxy throws a TypeError. The same is true for Set, WeakMap and other built-in types with internal slots.

```javascript
const map = new Map([["a", 1]]);
const proxy = new Proxy(map, {});

try {
  proxy.get("a");
} catch (err) {
  console.log(err.message); // 'Method Map.prototype.get called on incompatible receiver'
}
```

## 74: How do you make Map methods work through a proxy?

Bind the methods to the original Map inside the get trap. Return a function that calls the method with the real Map as `this`. This keeps the proxy in place for property reads while the built-in methods still run on the real object.

```javascript
const map = new Map([["a", 1]]);
const proxy = new Proxy(map, {
  get(target, key) {
    const value = Reflect.get(target, key, target);
    return typeof value === "function" ? value.bind(target) : value;
  },
});

console.log(proxy.get("a")); // 1
console.log(proxy.size); // 1
```

## 75: Why do Date objects break when wrapped in a Proxy?

Date methods need the internal time value, which is stored in an internal slot on the real Date object. When a method is called with a proxy as `this`, the engine finds no slot and throws a TypeError such as 'this is not a Date object.' Use the same binding trick as for Map, or avoid wrapping Dates at all.

## 76: How does a Proxy help with memoization?

Use the apply trap to check a cache before calling the function. Build a key from the arguments, return the cached result if one exists, and otherwise call the original function with Reflect.apply and store the result. This adds caching to an existing function without changing its code.

```javascript
function memoize(fn) {
  const cache = new Map();
  return new Proxy(fn, {
    apply(target, thisArg, args) {
      const key = JSON.stringify(args);
      if (cache.has(key)) return cache.get(key);
      const result = Reflect.apply(target, thisArg, args);
      cache.set(key, result);
      return result;
    },
  });
}

const slowSquare = (n) => n * n;
const square = memoize(slowSquare);
console.log(square(4)); // 16, computed once
```

## 77: How do you count how many times a function is called with a Proxy?

Use the apply trap to increase a counter and then forward the call with Reflect.apply. Keep the counter outside the proxy if other code needs to read it.

```javascript
function countCalls(fn) {
  const stats = { calls: 0 };
  const wrapped = new Proxy(fn, {
    apply(target, thisArg, args) {
      stats.calls++;
      return Reflect.apply(target, thisArg, args);
    },
  });
  return { wrapped, stats };
}
```

## 78: How do you add timing to a function with a Proxy?

Record the time before and after Reflect.apply in the apply trap. Return the result from the original function, so the caller gets the same value. If the function throws, use try and finally so the timing still gets logged.

```javascript
function timed(fn, label) {
  return new Proxy(fn, {
    apply(target, thisArg, args) {
      const start = performance.now();
      try {
        return Reflect.apply(target, thisArg, args);
      } finally {
        console.log(
          `${label} took ${(performance.now() - start).toFixed(2)} ms`,
        );
      }
    },
  });
}
```

## 79: What is a good way to block access to a method on a class?

In the get trap, return undefined or throw for the key you want to hide. Reflect.get forwards everything else. This is a simple way to hide an internal helper from code that uses the proxy, but it does not stop code that has the original object.

## 80: How do you make a proxy that only allows some keys?

In the get and set traps, check the key against an allowed list. Throw an error or return undefined for other keys. Keep the list in a Set so the check is fast.

```javascript
function allowOnly(obj, allowed) {
  const keys = new Set(allowed);
  return new Proxy(obj, {
    get(target, key, receiver) {
      if (!keys.has(key))
        throw new Error(`access to ${String(key)} is not allowed`);
      return Reflect.get(target, key, receiver);
    },
    set(target, key, value, receiver) {
      if (!keys.has(key))
        throw new Error(`write to ${String(key)} is not allowed`);
      return Reflect.set(target, key, value, receiver);
    },
  });
}
```

## 81: What does the apply trap's thisArg argument hold?

It holds the value of `this` used for the call. For a plain function call such as `fn()`, it is undefined in strict mode. For a method call such as `obj.fn()`, it is `obj`. Pass it through to Reflect.apply so that the original function works the same way.

## 82: How do you make a proxy for a class so that every instance is tracked?

Wrap the class in a proxy with a construct trap. In the trap, create the instance with Reflect.construct and store it in a list or WeakRef set. Return the instance so callers get a normal object.

```javascript
const instances = [];

class Session {
  constructor(id) {
    this.id = id;
  }
}

const TrackedSession = new Proxy(Session, {
  construct(target, args, newTarget) {
    const instance = Reflect.construct(target, args, newTarget);
    instances.push(instance);
    return instance;
  },
});

new TrackedSession("a1");
console.log(instances.length); // 1
```

## 83: What happens when you call a class without new through a proxy?

A class constructor can only be called with new, so a plain call throws a TypeError. The construct trap does not run for a plain call. If the proxy has an apply trap, that trap runs first. If it forwards the call with Reflect.apply, the same TypeError is thrown. To handle class instantiation, use a construct trap, not an apply trap.

## 84: How does Reflect.construct differ from calling new with a class?

`new Class(args)` always uses the class as the new.target. Reflect.construct accepts a third argument, newTarget, which chooses a different constructor for the prototype of the new object. This is how construct traps keep subclass behavior correct, since the prototype comes from the class that was originally called.

## 85: Why is a Proxy slower than a plain object?

Every operation on a proxy runs a trap function, which costs more than a direct property access. Engines often cannot use some of their usual speed-ups, such as inline caches, for proxied objects. For most app code, the cost is small, but in hot loops or large data sets, it can be large.

## 86: How can you reduce the cost of Proxy use?

Only add the traps you need, since a missing trap skips the handler. Avoid creating new proxies in hot code paths, and cache them with a WeakMap. Do not wrap large arrays or objects if you only read a few keys. Measure before and after changes with a benchmark, because the cost depends on the engine and the trap work.

## 87: How do you measure the cost of a Proxy?

Write a benchmark that reads the same property many times on a plain object and on a proxy around it. Run each case several times and compare the timings. Use `performance.now()` in Node.js or the browser, and make sure the compiler does not remove the code by using the results.

```javascript
const plain = { value: 1 };
const wrapped = new Proxy(plain, {
  get(target, key, receiver) {
    return Reflect.get(target, key, receiver);
  },
});

function run(obj) {
  let sum = 0;
  const start = performance.now();
  for (let i = 0; i < 1e7; i++) sum += obj.value;
  return { ms: performance.now() - start, sum };
}

console.log("plain", run(plain).ms.toFixed(1));
console.log("proxy", run(wrapped).ms.toFixed(1));
```

## 88: What does the handler object share with other proxies?

Each proxy has its own handler object, but many proxies can use the same handler. A shared handler is useful when the behavior is the same for many objects. The handler must not store state for a single proxy unless that state is keyed by target, for example with a WeakMap.

## 89: Can you use Proxy to expose a function that is only callable a limited number of times?

Yes. Count calls in the apply trap. After the limit is reached, throw an error or return a fixed value. This is a common pattern for one-time or limited-use functions, such as a token that can only be used a set number of times.

```javascript
function limitCalls(fn, max) {
  let used = 0;
  return new Proxy(fn, {
    apply(target, thisArg, args) {
      if (used >= max) throw new Error("call limit reached");
      used++;
      return Reflect.apply(target, thisArg, args);
    },
  });
}
```

## 90: What is the difference between a Proxy and a getter or setter defined with Object.defineProperty?

A getter or setter only works on the property it is defined on, and it must be defined in advance. A Proxy can watch every property, including ones that do not exist yet, and it can see method calls, the `in` operator, deletion and key listing. The trade-off is that a Proxy is slower and cannot be polyfilled.

## 91: How do you check whether a value is a Proxy?

JavaScript does not have a built-in method to check for a proxy. Libraries often store a special symbol in the get trap and check for it. Another approach is to keep a WeakSet of all proxies that your code creates. You cannot tell a proxy from a normal object by using `typeof`, `instanceof` or `Object.prototype.toString`.

```javascript
const PROXY_MARK = Symbol("isProxy");

function markedProxy(obj) {
  return new Proxy(obj, {
    get(target, key, receiver) {
      if (key === PROXY_MARK) return true;
      return Reflect.get(target, key, receiver);
    },
  });
}

const p = markedProxy({});
console.log(p[PROXY_MARK]); // true
console.log({}[PROXY_MARK]); // undefined
```

## 92: What does Object.prototype.toString show for a Proxy?

For a proxy of a plain object, it returns '[object Object]', because the lookup of Symbol.toStringTag goes through the get trap. For a proxy of an array, it returns '[object Array]', because Array.isArray sees through the proxy to the target. The result matches the target, not the proxy.

## 93: Does Array.isArray work on a Proxy?

Yes. Array.isArray returns true for a proxy whose target is an array. It looks through the proxy to the target, so code that checks for arrays still works with proxied arrays.

```javascript
console.log(Array.isArray(new Proxy([], {}))); // true
console.log(Array.isArray(new Proxy({}, {}))); // false
```

## 94: How can a Proxy track array length changes?

Array methods such as push, pop and splice change the length property. In the set trap, check for the key 'length', and then run any listeners for that key. Also watch index keys, because direct writes like `arr[5] = 'x'` do not change length through a method.

## 95: What happens when you call Array.prototype methods with a proxied array as this?

The methods use the get, set, has and deleteProperty traps to read and change the array. So each step of `map` or `splice` runs a trap. This can make array methods much slower through a proxy, and it can make them produce extra trap calls that you may not expect.

## 96: How do you cancel an operation from a trap?

Throw an error from the trap, or return false from a set, deleteProperty or defineProperty trap. Throwing gives a clear error message, while returning false only causes a TypeError in strict mode. Choose one approach per trap so the behavior is easy to follow.

## 97: What is the difference between a revocable proxy and a normal proxy with a flag?

A flag checked in the traps is under the control of the code that holds the proxy, so it can be changed by any code that can reach the handler. A revocable proxy hands back a revoke function. Calling it makes every later operation throw a TypeError, and it cannot be undone. Revocable proxies are better when access must end for good.

## 98: How would you use Proxy to hide a value from logging?

Return a placeholder value from the get trap for keys that contain sensitive data, such as passwords or tokens. This keeps the value out of logs or debug output that reads properties through the proxy. The real value stays in the target, so other code must not use the proxy when it needs the secret.

```javascript
function redacted(obj, sensitiveKeys) {
  return new Proxy(obj, {
    get(target, key, receiver) {
      if (sensitiveKeys.includes(key)) return "[redacted]";
      return Reflect.get(target, key, receiver);
    },
  });
}

const account = redacted({ user: "ada", password: "secret" }, ["password"]);
console.log(account.password); // '[redacted]'
```

## 99: How does a Proxy work with Object.assign?

Object.assign reads from its sources with the get trap and own keys with the ownKeys and getOwnPropertyDescriptor traps. When the target is a proxy, it writes with the set trap. This means that copying from or into a proxy runs traps and can trigger your validation or logging.

## 100: How do you test code that uses Proxy?

Test the traps directly by calling the handler methods with fake arguments, and test the wrapped object through normal use. Check both the forwarded result and any side effects, such as logs or thrown errors. Also test the edge cases, such as frozen targets, arrays, and nested objects, because many traps have invariant rules that only show up in those cases.

# Advanced Questions (101-150)

## 101: Why does the engine enforce invariants on proxy traps?

Invariants stop a proxy from lying about things that the target guarantees. For example, a non-configurable, non-writable property must always report the same value and cannot disappear. Without these checks, code that relies on frozen values or on the shape of an object could be broken by a proxy. The engine checks each trap result against the target after the trap runs and throws a TypeError if a rule is broken.

## 102: What is the get invariant for accessor properties?

If the target has a non-configurable accessor property with no getter (`get` is undefined), the get trap must return undefined. Returning any other value throws a TypeError. This rule keeps the target's accessor behavior consistent for every reader.

```javascript
const target = {};
Object.defineProperty(target, "x", {
  set(v) {},
  configurable: false,
});

const proxy = new Proxy(target, {
  get() {
    return 5; // TypeError, the property has no getter
  },
});
```

## 103: What is the set invariant for non-writable, non-configurable properties?

A set trap cannot return true for a non-writable, non-configurable data property unless the new value is the same as the current value (using SameValue, which treats NaN as equal to NaN). If the trap returns true for a different value, the engine throws a TypeError. Reflect.set with the target forwards this rule correctly.

## 104: Why does a proxy around a class fail when its get trap changes prototype?

A class's `prototype` property is non-writable and non-configurable. The get trap must therefore return the real prototype object. If it returns another value, the engine throws a TypeError.

```javascript
class Animal {}

const proxy = new Proxy(Animal, {
  get(target, key, receiver) {
    if (key === "prototype") return {};
    return Reflect.get(target, key, receiver);
  },
});

proxy.prototype; // TypeError, the value differs from the class prototype
```

## 105: Can a proxy change whether it is callable after it is created?

No. Whether a proxy is callable is fixed when it is created, based on whether the target is callable. A proxy around a function always has a [[Call]] method, and a proxy around an object never does. The apply trap can change what a call does, but not whether a call is allowed at all. The same rule applies to constructors with the construct trap.

## 106: Why is typeof a Proxy based on the target and not on the handler?

The spec defines a proxy's callability and constructor status from its target at creation time. The handler cannot change this, so typeof stays stable. This is one of the reasons a proxy can stand in for a function without breaking code that checks typeof.

## 107: What is a membrane in the context of Proxy?

A membrane is a set of proxies placed between two parts of a program, usually a trusted part and an untrusted part. Every object that crosses the boundary is wrapped in a proxy, so the trusted side can control what the untrusted side can do with it. Membranes are used in secure sandboxes and in some language runtimes to enforce access rules.

## 108: How would you build a simple membrane?

Keep two WeakMaps, one from original object to wrapper and one from wrapper back to original. Wrap any object that comes into the membrane, and unwrap any wrapper that goes out. The get trap wraps values that are objects, so nested data is also protected.

```javascript
function createMembrane(policy) {
  const toProxy = new WeakMap();
  const toOriginal = new WeakMap();

  function wrap(value) {
    if (value === null || typeof value !== "object") return value;
    if (toProxy.has(value)) return toProxy.get(value);
    if (toOriginal.has(value)) return value;

    const proxy = new Proxy(value, {
      get(target, key, receiver) {
        const result = Reflect.get(target, key, receiver);
        return policy.canRead(key) ? wrap(result) : undefined;
      },
      set(target, key, newValue, receiver) {
        if (!policy.canWrite(key)) return false;
        return Reflect.set(target, key, unwrap(newValue), receiver);
      },
    });

    toProxy.set(value, proxy);
    toOriginal.set(proxy, value);
    return proxy;
  }

  function unwrap(value) {
    return toOriginal.get(value) ?? value;
  }

  return { wrap, unwrap };
}
```

## 109: How do you revoke every wrapper in a membrane at once?

Create each wrapper with Proxy.revocable and store its revoke function in a list. Calling the revoke function for each entry disables all wrappers. This is how membranes cut off untrusted code when a session ends.

```javascript
const revokers = [];

function revocableWrap(obj) {
  const { proxy, revoke } = Proxy.revocable(obj, {});
  revokers.push(revoke);
  return proxy;
}

function revokeAll() {
  for (const revoke of revokers) revoke();
  revokers.length = 0;
}
```

## 110: Can a Proxy with a has trap be used as a sandbox for a with statement?

Yes, but it is only a partial sandbox. A `with` block looks up names with the `has` trap of the object you pass in. If `has` always returns true, every name resolves to the proxy, and the get trap decides what it returns. The `Symbol.unscopables` key must return undefined for this to work for names that are on the object.

```javascript
function runInSandbox(code, scope) {
  const proxy = new Proxy(scope, {
    has() {
      return true;
    },
    get(target, key) {
      if (key === Symbol.unscopables) return undefined;
      if (key === "globalThis") return undefined;
      return target[key];
    },
  });
  return new Function("scope", `with (scope) { return (${code}); }`)(proxy);
}

console.log(runInSandbox("a + b", { a: 1, b: 2 })); // 3
```

## 111: Is a Proxy enough to build a secure sandbox?

No. A proxy only controls the code that uses the proxy. Code inside the sandbox can still reach the global object through other paths, such as `this` in sloppy functions, the `constructor` property of an object, or `Function` constructor calls. Real sandboxes use separate realms, strict mode, and careful review of every reachable object. Treat a proxy as one layer in a larger design.

## 112: How can a proxy help prevent prototype pollution?

Prototype pollution happens when a merge or set function writes to a special key, such as the `__proto__` key, which changes `Object.prototype` for every object. A set trap can reject that key, or the code can skip it. Using Object.create(null) for dictionary objects also avoids the problem, because those objects have no prototype to change.

```javascript
const UNSAFE_KEYS = new Set(["__proto__", "constructor", "prototype"]);

function safeDict() {
  return new Proxy(Object.create(null), {
    set(target, key, value, receiver) {
      if (UNSAFE_KEYS.has(key)) return false;
      return Reflect.set(target, key, value, receiver);
    },
  });
}
```

## 113: What are the ways to hide internal state from users of an object?

Options include closures, WeakMaps keyed by the instance, private class fields (`#name`), and a Proxy that blocks access to certain keys. Closures and private fields are the strongest, since no code outside can reach the data. A Proxy can hide keys, but any code that holds the original object can still read the state. WeakMaps are a good middle option when you need to attach data to objects you do not own.

## 114: Why can a Proxy break identity checks?

A proxy and its target are two different objects. `proxy === target` is false, and a Set or Map that stores one will not find the other. If your code uses objects as keys, or compares them with `===`, it must always use the same form, usually the proxy, or it will see two different values for the same data.

```javascript
const target = {};
const proxy = new Proxy(target, {});

const seen = new Set([target]);
console.log(seen.has(proxy)); // false
```

## 115: Why does structuredClone fail on a Proxy?

structuredClone and postMessage use the structured clone algorithm. This algorithm does not clone proxies, so calling structuredClone on a proxy throws a DataCloneError. To send data, copy the values into a plain object first, for example with a loop over `Object.keys` and `get`, then clone that copy.

```javascript
const proxy = new Proxy({ id: 1 }, {});

try {
  structuredClone(proxy);
} catch (err) {
  console.log(err.name); // 'DataCloneError'
}

const plain = Object.assign({}, proxy);
console.log(structuredClone(plain)); // { id: 1 }
```

## 116: What happens when you read a revoked proxy?

Any trap call, property read, property write, call or `in` check on a revoked proxy throws a TypeError. Some built-in functions fail as well, such as JSON.stringify, because they start by reading the object. The one exception is typeof, which returns the same result as before the revoke, because it does not run any trap.

## 117: Does typeof still work on a revoked proxy?

Yes. typeof does not run a trap, so it returns the value it would have returned before the revoke. A revoked proxy of a function still reports 'function', and a revoked proxy of an object still reports 'object'. Do not use typeof to check whether the proxy is still usable.

## 118: How does a Proxy interact with Symbol.isConcatSpreadable?

Array.prototype.concat checks the Symbol.isConcatSpreadable property on each argument. A proxy can return true for that symbol to make an array-like object spread when it is concatenated. This is a small example of how built-in protocols read symbols through the get trap.

```javascript
const arrayLike = new Proxy(
  { length: 2, 0: "a", 1: "b" },
  {
    get(target, key, receiver) {
      if (key === Symbol.isConcatSpreadable) return true;
      return Reflect.get(target, key, receiver);
    },
  },
);

console.log([0].concat(arrayLike)); // [0, 'a', 'b']
```

## 119: How can a Proxy support lazy loading of data?

In the get trap, check whether a property has been loaded. If not, load it, store it on the target and return it. Later reads skip the load. This lets an object look complete to the caller while the data arrives in parts.

```javascript
function lazy(loaders) {
  const cache = {};
  return new Proxy(
    {},
    {
      get(target, key) {
        if (typeof key !== "string") return undefined;
        if (!(key in cache) && loaders[key]) {
          cache[key] = loaders[key]();
        }
        return cache[key];
      },
    },
  );
}

const page = lazy({ user: () => ({ name: "Ada" }) });
console.log(page.user.name); // 'Ada', loaded on first read
```

## 120: How would you build a schema validator with Proxy?

Give the proxy a schema that describes each key and its type. The set trap looks up the rule for the key and throws if the value does not match. Nested objects can get their own proxies with the same kind of schema. This gives early errors at the place of assignment, but it adds a cost on every write, so it suits boundary code more than hot loops.

## 121: Why do reactive systems check whether a value changed before they trigger effects?

If a set trap always triggers effects, an effect that writes back to the same key can start an endless loop. Vue, for example, compares the old and new values with Object.is and triggers only when they differ. The same check also avoids wasted work when code writes the same value again.

```javascript
function reactiveSet(target, key, value, receiver, trigger) {
  const oldValue = target[key];
  const result = Reflect.set(target, key, value, receiver);
  if (result && !Object.is(oldValue, value)) {
    trigger(key);
  }
  return result;
}
```

## 122: Why can a reactive setter run twice when the proxy is in a prototype chain?

When a child object inherits from a reactive proxy and a write happens on the child, the proxy's set trap runs with the child as the receiver. If the trap triggers effects for the proxy's target and the child also triggers them, the same effect can run twice. Libraries handle this by checking that the receiver is the reactive object before they trigger effects.

## 123: How do reactive libraries batch updates?

When many writes happen in the same tick, running the effects after each write wastes work. Libraries put the effects in a queue and flush it once, usually in a microtask. Each effect runs only once per flush, even if many of its dependencies changed.

```javascript
const queue = new Set();
let scheduled = false;

function schedule(effect) {
  queue.add(effect);
  if (!scheduled) {
    scheduled = true;
    queueMicrotask(() => {
      scheduled = false;
      const effects = [...queue];
      queue.clear();
      effects.forEach((effect) => effect());
    });
  }
}
```

## 124: How would you build a lazy ORM-style relation with Proxy?

Return a proxy from a getter that loads the related row on first access. The get trap calls the loader, caches the result and returns the property. Circular references can be handled by caching the proxies in a WeakMap, so repeated reads return the same object and loops in the data graph do not cause endless loading.

## 125: A bug shows that Set.has returns false for an object you added. What might cause it?

The Set may contain the target while the code checks the proxy, or the other way round. A proxy and its target are different identities. Pick one form, usually the proxy, and always store and check that form. Mixing them in caches, Sets or Maps is a common source of bugs in code that wraps existing objects.

## 126: Does Object.freeze on a proxy freeze the target?

Yes, if the proxy has no preventExtensions and defineProperty traps that block it. Object.freeze calls the preventExtensions trap and then the defineProperty trap for each key. If the trap forwards to Reflect, the target is frozen. If the target is frozen, every later read of a property must return the same value, which the invariants enforce.

```javascript
const target = { a: 1 };
const proxy = new Proxy(target, {});

Object.freeze(proxy);
console.log(Object.isFrozen(target)); // true
```

## 127: Can a getOwnPropertyDescriptor trap report a property that is not on the target?

Yes, but only when the property is configurable and the target is extensible. The trap can then make up a descriptor for a virtual property. Reporting a non-configurable property that the target does not have throws a TypeError, so the descriptor must stay configurable.

```javascript
const proxy = new Proxy(
  {},
  {
    getOwnPropertyDescriptor(target, key) {
      if (key === "virtual") {
        return {
          value: 42,
          writable: true,
          enumerable: true,
          configurable: true,
        };
      }
      return Reflect.getOwnPropertyDescriptor(target, key);
    },
    ownKeys(target) {
      return [...Reflect.ownKeys(target), "virtual"];
    },
  },
);

console.log(Object.keys(proxy)); // ['virtual']
```

## 128: In what order do the traps run when you assign a property through a proxy whose set trap calls Reflect.set with the proxy as receiver?

The set trap runs first. Reflect.set then looks up the property on the target. Because the receiver is the proxy, the engine also calls the getOwnPropertyDescriptor trap on the proxy and then the defineProperty trap on the proxy. Those two traps are how the value is actually written to the receiver. This surprises people who expected only the set trap to run.

```javascript
const proxy = new Proxy(
  {},
  {
    set(target, key, value, receiver) {
      console.log("set");
      return Reflect.set(target, key, value, receiver);
    },
    getOwnPropertyDescriptor(target, key) {
      console.log("getOwnPropertyDescriptor");
      return Reflect.getOwnPropertyDescriptor(target, key);
    },
    defineProperty(target, key, descriptor) {
      console.log("defineProperty");
      return Reflect.defineProperty(target, key, descriptor);
    },
  },
);

proxy.x = 1;
// logs: set, getOwnPropertyDescriptor, defineProperty
```

## 129: Why does a set trap that writes to the receiver cause infinite recursion?

If the set trap writes `receiver[key] = value`, and the receiver is the proxy, the write goes back into the same set trap. That call writes again, and so on, until the stack is full and the engine throws a RangeError: Maximum call stack size exceeded. Write to the target instead, or use Reflect.set with the target.

```javascript
const bad = new Proxy(
  {},
  {
    set(target, key, value, receiver) {
      receiver[key] = value; // calls this trap again
      return true;
    },
  },
);

// bad.x = 1 throws a RangeError
```

## 130: What causes infinite recursion in a get trap?

Reading `receiver[key]` or `proxy[key]` inside the get trap calls the same trap again. This is the same problem as the set trap. Use `target[key]` or `Reflect.get(target, key, receiver)` inside the trap. The Reflect form is safe because it reads the target's own property and does not call the proxy again for that key, unless a getter reads the receiver.

## 131: How do you find a Proxy recursion bug quickly?

Look at the top of the stack trace for the trap name, then find the line in that trap that reads or writes the proxy instead of the target. Setting a breakpoint in the trap and looking at the receiver argument usually shows the problem fast. Logging the key and the receiver in the first line of the trap also helps.

## 132: What happens when a Proxy is converted to a string?

The engine reads Symbol.toPrimitive through the get trap. If the value is missing or undefined, it reads toString and valueOf through the same trap. Each read is a trap call, so a template string or concatenation can cause several trap calls in one line of code.

```javascript
const proxy = new Proxy(
  {},
  {
    get(target, key, receiver) {
      console.log("get", typeof key === "symbol" ? key.toString() : key);
      return Reflect.get(target, key, receiver);
    },
  },
);

String(proxy);
// logs get Symbol(Symbol.toPrimitive), get toString, and get valueOf
```

## 133: What traps run for Object.prototype.hasOwnProperty.call(proxy, key)?

It calls the getOwnPropertyDescriptor trap. It does not call the has trap, because the has trap only handles the `in` operator and Reflect.has. The same is true for Object.hasOwn. If you want the same answer from both `in` and `hasOwn`, define both traps.

## 134: How do you give a proxy a custom iteration behavior?

Return a function from the get trap for Symbol.iterator. The function is called when code uses for...of or spreads the proxy. The function must return an iterator object with a next method. This lets you iterate over the keys of a plain object, or a custom list, without changing the target.

```javascript
const range = new Proxy(
  { from: 1, to: 3 },
  {
    get(target, key, receiver) {
      if (key === Symbol.iterator) {
        return function* () {
          for (let n = target.from; n <= target.to; n++) yield n;
        };
      }
      return Reflect.get(target, key, receiver);
    },
  },
);

console.log([...range]); // [1, 2, 3]
```

## 135: What is the attenuation pattern with Proxy?

Attenuation means giving someone a version of a capability with fewer rights. You wrap the full object in a proxy that allows only some methods or reads, then pass the wrapper to the other code. The caller can use what the proxy allows, but cannot reach the rest of the object through it.

```javascript
function readOnlyCapability(store) {
  return new Proxy(store, {
    get(target, key, receiver) {
      const value = Reflect.get(target, key, target);
      if (key === "get" || key === "keys") return value.bind(target);
      return undefined;
    },
    set() {
      return false;
    },
    deleteProperty() {
      return false;
    },
  });
}
```

## 136: Why is a blocklist in a get trap weak for security?

A blocklist only protects the keys it names, and it only guards the get trap. Other traps, like getOwnPropertyDescriptor, ownKeys and has, can still reveal the value. For example, `Object.getOwnPropertyDescriptor(proxy, 'token')` skips a get-only blocklist. Use an allowlist and check every trap that can expose data.

```javascript
const guarded = new Proxy(
  { token: "abc" },
  {
    get(target, key, receiver) {
      if (key === "token") return undefined;
      return Reflect.get(target, key, receiver);
    },
  },
);

console.log(guarded.token); // undefined
console.log(Object.getOwnPropertyDescriptor(guarded, "token").value); // 'abc'
```

## 137: Why is running code from an untrusted proxy risky?

When trusted code performs an operation on an object, such as `Object.keys`, a property read or a `JSON.stringify`, the engine calls the traps of that object. If the object is a proxy made by an attacker, the attacker's trap code runs inside your trusted code. That code can read data, cause errors or make your code slow. Treat proxies from untrusted sources the same way you treat any untrusted callback.

## 138: How can a proxy hide the real object from callers while still forwarding calls?

Return the proxy only, and keep the real object in a closure or WeakMap. Callers can use the proxy's methods, but they never see the original. Keep in mind that any code that gets the original reference from elsewhere still has full access. This is a hiding pattern, not a security boundary.

## 139: Why can a Proxy-based permission check miss symbol keys?

Permission rules often compare keys with strings, such as `key === 'secret'`. Symbol keys are never equal to a string, so a rule that blocks only strings lets a symbol key through. Built-in protocols use symbols such as Symbol.iterator, so the check should decide what to do with symbols explicitly, usually by allowing only the symbols you expect.

## 140: How do you test the traps of a Proxy without running the whole app?

Call the handler methods directly with a fake target and fake arguments. Check that the result matches what you expect, and that the trap called Reflect in the right way. Then write a few tests on the proxy itself to check how it behaves for common code paths, such as reads, writes, deletes and iteration.

```javascript
const calls = [];
const handler = {
  get(target, key, receiver) {
    calls.push(String(key));
    return Reflect.get(target, key, receiver);
  },
};

const target = { a: 1 };
const proxy = new Proxy(target, handler);

const value = proxy.a;
console.assert(value === 1, "get should return the target value");
console.assert(calls.join(",") === "a", "get trap should see key a");
```

## 141: How do you count trap calls in a test?

Wrap each trap in a function that increases a counter, then forward the call with Reflect. Compare the counters after the code under test runs. This shows whether a change added extra trap calls, which matters for performance and for reactive systems that track reads.

## 142: How does Vue wrap a primitive value when Proxy cannot wrap it?

Proxy requires an object or function target, so a primitive such as a number or string cannot be wrapped directly. Vue's `ref` puts the value inside a small object with a `value` getter and setter. The getter tracks reads and the setter triggers updates. Reactive objects use Proxy, and refs use the getter and setter.

## 143: How does a reactive system track iteration over an object's keys?

Reading a key with the get trap tracks that key. Iterating over the object, with `for...in`, `Object.keys` or `Reflect.ownKeys`, calls the ownKeys trap, so the system tracks a special iteration key. Adding or deleting any key triggers the iteration key, so effects that loop over the object run again.

```javascript
const ITERATE = Symbol("iterate");

function track(target, key) {
  console.log("track", String(key));
}

function trigger(target, key) {
  console.log("trigger", String(key));
}

const reactive = new Proxy(
  { a: 1 },
  {
    ownKeys(target) {
      track(target, ITERATE);
      return Reflect.ownKeys(target);
    },
    set(target, key, value, receiver) {
      const hadKey = Reflect.has(target, key);
      const result = Reflect.set(target, key, value, receiver);
      trigger(target, hadKey ? key : ITERATE);
      return result;
    },
  },
);
```

## 144: Why do reactive Map and Set need special handling?

Map and Set methods need the real collection as `this`, so a plain get trap that returns the method would fail with an incompatible receiver error. Reactive libraries return their own functions for methods like get, set, has and add. Those functions track or trigger the right keys, then call the method on the real collection.

## 145: How do you use a Proxy to build a copy-on-write snapshot?

Keep the original object unchanged, and store writes in a separate changes object in the set trap. The get trap checks the changes first and falls back to the original. This gives a cheap snapshot, since you only copy the changes. Use this carefully with nested objects, because nested writes need the same handling.

```javascript
function draft(base) {
  const changes = new Map();
  return new Proxy(base, {
    get(target, key) {
      return changes.has(key) ? changes.get(key) : target[key];
    },
    set(target, key, value) {
      changes.set(key, value);
      return true;
    },
    has(target, key) {
      return changes.has(key) || key in target;
    },
  });
}
```

## 146: How do you design a Proxy API for a library that other developers will use?

Keep the traps small, and document which operations the proxy changes. Prefer explicit methods for behavior that needs to be clear, and use the proxy only for the parts that really need to intercept access. Avoid surprising results, such as a get trap that returns a value for every key, because it makes debugging and type checking hard.

## 147: How do you tie a revocable proxy to a component's lifetime?

Create the proxy with Proxy.revocable when the component mounts, and store the revoke function. Call revoke when the component unmounts. Any code that still holds the proxy gets a TypeError on use, so a stale reference cannot update the page after the component is gone.

## 148: When is a Proxy a poor choice?

A Proxy is a poor choice when a plain getter, a method, a class or a Map would do the job. It adds cost to every operation, hides behavior from readers, makes debugging harder and can break identity checks and built-in methods. It also cannot be polyfilled. Use it when you need to intercept many operations on objects you do not control, not as a shortcut for simple property logic.

## 149: What questions should you ask before adding a Proxy to a codebase?

Ask whether a simpler design works, such as explicit getters, a class with methods or an event emitter. Ask which traps are needed, how often the proxy is used in hot code, and whether any code depends on identity or built-in methods. Also ask how the team will debug it and test it. A proxy should earn its cost with a clear benefit.

## 150: How would you explain Proxy and Reflect in a design review?

Proxy lets you run code for operations on an object, such as reads, writes, deletes and calls, while keeping the same object shape for callers. Reflect provides the default behavior for each of those operations, so traps can add logic and then forward. The engine enforces invariants so a proxy cannot break rules that the target guarantees. In a review, I would name the traps used, the invariants that matter, the cost in hot code and the identity or built-in method risks.
