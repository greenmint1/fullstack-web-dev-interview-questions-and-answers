# Functional vs Object-Oriented Programming Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. It covers the core ideas of functional programming and object-oriented programming, how both styles look in JavaScript and TypeScript, and when each one fits. The examples use modern JavaScript (ES2023 and ES2024 features such as `toSorted` and `Object.groupBy`) and TypeScript 5.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a programming paradigm?](#1-what-is-a-programming-paradigm)
- [2: What is functional programming?](#2-what-is-functional-programming)
- [3: What is object-oriented programming?](#3-what-is-object-oriented-programming)
- [4: What is the main difference between functional and object-oriented programming?](#4-what-is-the-main-difference-between-functional-and-object-oriented-programming)
- [5: What is a pure function?](#5-what-is-a-pure-function)
- [6: Why are pure functions easier to test?](#6-why-are-pure-functions-easier-to-test)
- [7: What is a side effect? Give some examples.](#7-what-is-a-side-effect-give-some-examples)
- [8: What is immutability?](#8-what-is-immutability)
- [9: How do you make an object immutable in JavaScript?](#9-how-do-you-make-an-object-immutable-in-javascript)
- [10: What is the difference between const and Object.freeze?](#10-what-is-the-difference-between-const-and-objectfreeze)
- [11: What is a higher-order function?](#11-what-is-a-higher-order-function)
- [12: What do map, filter and reduce do?](#12-what-do-map-filter-and-reduce-do)
- [13: What is a first-class function?](#13-what-is-a-first-class-function)
- [14: What is a closure?](#14-what-is-a-closure)
- [15: What is an anonymous function?](#15-what-is-an-anonymous-function)
- [16: What is a class in JavaScript?](#16-what-is-a-class-in-javascript)
- [17: What is an object in OOP?](#17-what-is-an-object-in-oop)
- [18: What is encapsulation?](#18-what-is-encapsulation)
- [19: How do private fields work in JavaScript classes?](#19-how-do-private-fields-work-in-javascript-classes)
- [20: What is abstraction?](#20-what-is-abstraction)
- [21: What is inheritance?](#21-what-is-inheritance)
- [22: What is polymorphism?](#22-what-is-polymorphism)
- [23: What is a constructor?](#23-what-is-a-constructor)
- [24: Why does this get lost when a class method is passed as a callback?](#24-why-does-this-get-lost-when-a-class-method-is-passed-as-a-callback)
- [25: What is function composition?](#25-what-is-function-composition)
- [26: What is the difference between imperative and declarative code?](#26-what-is-the-difference-between-imperative-and-declarative-code)
- [27: What is referential transparency?](#27-what-is-referential-transparency)
- [28: What is a pipe function?](#28-what-is-a-pipe-function)
- [29: Why is shared mutable state a problem?](#29-why-is-shared-mutable-state-a-problem)
- [30: What is the difference between a function and a method?](#30-what-is-the-difference-between-a-function-and-a-method)
- [31: What is the difference between mutating and non-mutating array methods?](#31-what-is-the-difference-between-mutating-and-non-mutating-array-methods)
- [32: How does the spread operator help with immutable updates?](#32-how-does-the-spread-operator-help-with-immutable-updates)
- [33: What are getters and setters?](#33-what-are-getters-and-setters)
- [34: What is a static method?](#34-what-is-a-static-method)
- [35: What is a factory function?](#35-what-is-a-factory-function)
- [36: What is the prototype chain?](#36-what-is-the-prototype-chain)
- [37: What is the difference between a class and an instance?](#37-what-is-the-difference-between-a-class-and-an-instance)
- [38: What is method chaining?](#38-what-is-method-chaining)
- [39: How does this behave in arrow functions and regular functions?](#39-how-does-this-behave-in-arrow-functions-and-regular-functions)
- [40: How can a module hide internal details without a class?](#40-how-can-a-module-hide-internal-details-without-a-class)
- [41: What does structuredClone do?](#41-what-does-structuredclone-do)
- [42: What is the difference between Object.assign and spread for copying?](#42-what-is-the-difference-between-objectassign-and-spread-for-copying)
- [43: What is a stateless function?](#43-what-is-a-stateless-function)
- [44: Why do functional programmers use recursion?](#44-why-do-functional-programmers-use-recursion)
- [45: What is memoization?](#45-what-is-memoization)
- [46: What is the difference between an interface and a class in TypeScript?](#46-what-is-the-difference-between-an-interface-and-a-class-in-typescript)
- [47: What is the difference between a constructor function and a class?](#47-what-is-the-difference-between-a-constructor-function-and-a-class)
- [48: How do you compare a function that returns a value with one that changes an argument?](#48-how-do-you-compare-a-function-that-returns-a-value-with-one-that-changes-an-argument)
- [49: What is a getter used for in place of a method that computes a value?](#49-what-is-a-getter-used-for-in-place-of-a-method-that-computes-a-value)
- [50: Is JavaScript functional or object-oriented?](#50-is-javascript-functional-or-object-oriented)

### Moderate Questions (51-100)

- [51: How does currying work?](#51-how-does-currying-work)
- [52: Why would you use currying in practice?](#52-why-would-you-use-currying-in-practice)
- [53: What is partial application, and how is it different from currying?](#53-what-is-partial-application-and-how-is-it-different-from-currying)
- [54: How do you write compose and pipe in JavaScript?](#54-how-do-you-write-compose-and-pipe-in-javascript)
- [55: What is a functor?](#55-what-is-a-functor)
- [56: What is a monad?](#56-what-is-a-monad)
- [57: How do Promises relate to monads?](#57-how-do-promises-relate-to-monads)
- [58: How do you write a simple Maybe type in JavaScript?](#58-how-do-you-write-a-simple-maybe-type-in-javascript)
- [59: What is an Either type, and why is it used for errors?](#59-what-is-an-either-type-and-why-is-it-used-for-errors)
- [60: What is point-free style?](#60-what-is-point-free-style)
- [61: When is memoization unsafe?](#61-when-is-memoization-unsafe)
- [62: What is a thunk?](#62-what-is-a-thunk)
- [63: What is the difference between inheritance and composition?](#63-what-is-the-difference-between-inheritance-and-composition)
- [64: What does "composition over inheritance" look like in JavaScript?](#64-what-does-composition-over-inheritance-look-like-in-javascript)
- [65: What is the fragile base class problem?](#65-what-is-the-fragile-base-class-problem)
- [66: How does polymorphism work with duck typing in JavaScript?](#66-how-does-polymorphism-work-with-duck-typing-in-javascript)
- [67: What is the Liskov substitution principle?](#67-what-is-the-liskov-substitution-principle)
- [68: What is the single responsibility principle?](#68-what-is-the-single-responsibility-principle)
- [69: What is the open/closed principle?](#69-what-is-the-openclosed-principle)
- [70: What is the interface segregation principle in TypeScript?](#70-what-is-the-interface-segregation-principle-in-typescript)
- [71: What is the dependency inversion principle?](#71-what-is-the-dependency-inversion-principle)
- [72: How do you implement the strategy pattern in JavaScript?](#72-how-do-you-implement-the-strategy-pattern-in-javascript)
- [73: How do you implement the observer pattern?](#73-how-do-you-implement-the-observer-pattern)
- [74: What is the factory pattern?](#74-what-is-the-factory-pattern)
- [75: What is the decorator pattern?](#75-what-is-the-decorator-pattern)
- [76: What is the adapter pattern?](#76-what-is-the-adapter-pattern)
- [77: How do you write a singleton in JavaScript?](#77-how-do-you-write-a-singleton-in-javascript)
- [78: What is a mixin?](#78-what-is-a-mixin)
- [79: How do you mix functional and object-oriented styles in one codebase?](#79-how-do-you-mix-functional-and-object-oriented-styles-in-one-codebase)
- [80: How do TypeScript types help when you use both paradigms?](#80-how-do-typescript-types-help-when-you-use-both-paradigms)
- [81: What is a discriminated union, and how does it compare to polymorphism with classes?](#81-what-is-a-discriminated-union-and-how-does-it-compare-to-polymorphism-with-classes)
- [82: How do you model a state machine in each paradigm?](#82-how-do-you-model-a-state-machine-in-each-paradigm)
- [83: How does a Redux-style reducer manage state?](#83-how-does-a-redux-style-reducer-manage-state)
- [84: What is the difference between local state and global state?](#84-what-is-the-difference-between-local-state-and-global-state)
- [85: How do you update nested state immutably?](#85-how-do-you-update-nested-state-immutably)
- [86: What is Immer and how does it help?](#86-what-is-immer-and-how-does-it-help)
- [87: How do you test a class that has dependencies?](#87-how-do-you-test-a-class-that-has-dependencies)
- [88: How do you test a pure function?](#88-how-do-you-test-a-pure-function)
- [89: How do you test code that has side effects in a functional style?](#89-how-do-you-test-code-that-has-side-effects-in-a-functional-style)
- [90: What is the difference between testing state and testing behavior?](#90-what-is-the-difference-between-testing-state-and-testing-behavior)
- [91: What is the facade pattern?](#91-what-is-the-facade-pattern)
- [92: What is the command pattern?](#92-what-is-the-command-pattern)
- [93: What is the template method pattern?](#93-what-is-the-template-method-pattern)
- [94: What is the difference between Object.freeze and readonly in TypeScript?](#94-what-is-the-difference-between-objectfreeze-and-readonly-in-typescript)
- [95: What do Readonly and ReadonlyArray do?](#95-what-do-readonly-and-readonlyarray-do)
- [96: How do selectors compare to getters in a class?](#96-how-do-selectors-compare-to-getters-in-a-class)
- [97: What is the difference between a class with mutable fields and a plain object with functions?](#97-what-is-the-difference-between-a-class-with-mutable-fields-and-a-plain-object-with-functions)
- [98: Do arrow function class fields have a cost?](#98-do-arrow-function-class-fields-have-a-cost)
- [99: How do you sort an array without changing the original?](#99-how-do-you-sort-an-array-without-changing-the-original)
- [100: What is the difference between a shallow copy and a deep copy when you care about immutability?](#100-what-is-the-difference-between-a-shallow-copy-and-a-deep-copy-when-you-care-about-immutability)

### Advanced Questions (101-150)

- [101: What are the main trade-offs between functional and object-oriented design in a large codebase?](#101-what-are-the-main-trade-offs-between-functional-and-object-oriented-design-in-a-large-codebase)
- [102: What is the expression problem?](#102-what-is-the-expression-problem)
- [103: How do persistent data structures work?](#103-how-do-persistent-data-structures-work)
- [104: How does Immer use proxies to produce immutable updates?](#104-how-does-immer-use-proxies-to-produce-immutable-updates)
- [105: What is an algebraic data type, and how do you model one in TypeScript?](#105-what-is-an-algebraic-data-type-and-how-do-you-model-one-in-typescript)
- [106: What is effect-as-data, and why does it help?](#106-what-is-effect-as-data-and-why-does-it-help)
- [107: What is the functional core, imperative shell pattern?](#107-what-is-the-functional-core-imperative-shell-pattern)
- [108: How do you do dependency injection in a functional style?](#108-how-do-you-do-dependency-injection-in-a-functional-style)
- [109: How does Redux handle state, and why does it use reducers?](#109-how-does-redux-handle-state-and-why-does-it-use-reducers)
- [110: How does Redux compare with a class-based store such as MobX?](#110-how-does-redux-compare-with-a-class-based-store-such-as-mobx)
- [111: How do signals relate to functional and object-oriented state?](#111-how-do-signals-relate-to-functional-and-object-oriented-state)
- [112: What are the performance costs of immutable updates on large arrays?](#112-what-are-the-performance-costs-of-immutable-updates-on-large-arrays)
- [113: What do closures cost in memory and garbage collection?](#113-what-do-closures-cost-in-memory-and-garbage-collection)
- [114: How do hidden classes in V8 affect class-heavy code?](#114-how-do-hidden-classes-in-v8-affect-class-heavy-code)
- [115: How do you handle errors in functional style compared with exceptions in OOP?](#115-how-do-you-handle-errors-in-functional-style-compared-with-exceptions-in-oop)
- [116: How do you cancel an async pipeline?](#116-how-do-you-cancel-an-async-pipeline)
- [117: How do you design a plugin system in OOP and in functional style?](#117-how-do-you-design-a-plugin-system-in-oop-and-in-functional-style)
- [118: How do you find a Liskov violation in a real codebase?](#118-how-do-you-find-a-liskov-violation-in-a-real-codebase)
- [119: What are the risks of deep inheritance hierarchies in a long-lived codebase?](#119-what-are-the-risks-of-deep-inheritance-hierarchies-in-a-long-lived-codebase)
- [120: How do you test code that mixes pure logic and side effects at scale?](#120-how-do-you-test-code-that-mixes-pure-logic-and-side-effects-at-scale)
- [121: How does property-based testing help with pure functions?](#121-how-does-property-based-testing-help-with-pure-functions)
- [122: How do you mock time and randomness in tests?](#122-how-do-you-mock-time-and-randomness-in-tests)
- [123: What is the difference between a value object and an entity in domain-driven design?](#123-what-is-the-difference-between-a-value-object-and-an-entity-in-domain-driven-design)
- [124: How do you model domain logic functionally versus with a rich domain model?](#124-how-do-you-model-domain-logic-functionally-versus-with-a-rich-domain-model)
- [125: Is the anemic domain model an anti-pattern?](#125-is-the-anemic-domain-model-an-anti-pattern)
- [126: How do you decide when to use a class in a modern JavaScript codebase?](#126-how-do-you-decide-when-to-use-a-class-in-a-modern-javascript-codebase)
- [127: What is a monad transformer, and why do people avoid them in JavaScript?](#127-what-is-a-monad-transformer-and-why-do-people-avoid-them-in-javascript)
- [128: How do you use Result types for error handling at scale?](#128-how-do-you-use-result-types-for-error-handling-at-scale)
- [129: How do you handle concurrency with immutable state?](#129-how-do-you-handle-concurrency-with-immutable-state)
- [130: What is the actor model, and how does it compare to objects with methods?](#130-what-is-the-actor-model-and-how-does-it-compare-to-objects-with-methods)
- [131: How does garbage collection work differently for immutable data?](#131-how-does-garbage-collection-work-differently-for-immutable-data)
- [132: How do you move a class-heavy codebase to a functional style gradually?](#132-how-do-you-move-a-class-heavy-codebase-to-a-functional-style-gradually)
- [133: What are the risks of overusing closures and callbacks?](#133-what-are-the-risks-of-overusing-closures-and-callbacks)
- [134: How does immutable state help with debugging and time travel?](#134-how-does-immutable-state-help-with-debugging-and-time-travel)
- [135: What are the functor and monad laws?](#135-what-are-the-functor-and-monad-laws)
- [136: How do you model a shopping cart in functional style and in OOP?](#136-how-do-you-model-a-shopping-cart-in-functional-style-and-in-oop)
- [137: Should a rendering pipeline with 1000 nodes use mutable or immutable data?](#137-should-a-rendering-pipeline-with-1000-nodes-use-mutable-or-immutable-data)
- [138: A teammate has a 2000-line class. What steps would you take to refactor it?](#138-a-teammate-has-a-2000-line-class-what-steps-would-you-take-to-refactor-it)
- [139: A team wants to ban classes in the project. What is your view?](#139-a-team-wants-to-ban-classes-in-the-project-what-is-your-view)
- [140: How does the reducer pattern compare to the state pattern in OOP?](#140-how-does-the-reducer-pattern-compare-to-the-state-pattern-in-oop)
- [141: How do you structure side effects in a saga or epic?](#141-how-do-you-structure-side-effects-in-a-saga-or-epic)
- [142: How do covariance and contravariance affect OO subtyping in TypeScript?](#142-how-do-covariance-and-contravariance-affect-oo-subtyping-in-typescript)
- [143: How does strictFunctionTypes change the way you write OO-style callbacks?](#143-how-does-strictfunctiontypes-change-the-way-you-write-oo-style-callbacks)
- [144: How do you design a fluent API compared with a pipeline API?](#144-how-do-you-design-a-fluent-api-compared-with-a-pipeline-api)
- [145: How does tree-shaking favor function modules over classes?](#145-how-does-tree-shaking-favor-function-modules-over-classes)
- [146: What is the interpreter pattern, and how does it look in a functional style?](#146-what-is-the-interpreter-pattern-and-how-does-it-look-in-a-functional-style)
- [147: How does the visitor pattern compare with pattern matching?](#147-how-does-the-visitor-pattern-compare-with-pattern-matching)
- [148: How do you measure whether a functional or OO refactor helped?](#148-how-do-you-measure-whether-a-functional-or-oo-refactor-helped)
- [149: How would you explain the trade-offs between functional and OO styles to a junior developer?](#149-how-would-you-explain-the-trade-offs-between-functional-and-oo-styles-to-a-junior-developer)
- [150: What would you choose for a new JavaScript project today, and why?](#150-what-would-you-choose-for-a-new-javascript-project-today-and-why)

---

# Easy Questions (1-50)

## 1: What is a programming paradigm?

A programming paradigm is a style of organizing code. It sets the basic ideas you use to structure a program, such as how you handle data, how you group behavior, and how state changes over time. Common paradigms include procedural, object-oriented, functional and declarative. Most modern languages, JavaScript and TypeScript included, let you mix more than one paradigm.

## 2: What is functional programming?

Functional programming is a style where you build programs out of functions. Functions take inputs and return outputs, and they avoid changing data that already exists. Programs are written as a chain of transformations on data instead of a sequence of steps that change shared state.

## 3: What is object-oriented programming?

Object-oriented programming (OOP) is a style where you model a program as objects. Each object holds some data (its state) and the functions that work on that data (its behavior). Classes are blueprints for creating objects. The main ideas are encapsulation, inheritance, and polymorphism.

## 4: What is the main difference between functional and object-oriented programming?

The main difference is where you put the logic and the state. In OOP, data and the behavior that changes it live together inside an object, and you call methods that change the object over time. In functional programming, data is kept separate from behavior, functions take data as input and return new data, and state changes are kept to a minimum.

```javascript
// OOP: the object owns its state and changes it
class Counter {
  #count = 0;
  increment() {
    this.#count += 1;
    return this.#count;
  }
}

// Functional: data goes in, new data comes out
const increment = (count) => count + 1;
```

## 5: What is a pure function?

A pure function always returns the same output for the same input, and it does not cause any side effects. It does not change its arguments, does not read or write outside variables, and does not do I/O such as network calls or logging. Pure functions are the main building block of functional code.

```javascript
// Pure: same input, same output, nothing else touched
const add = (a, b) => a + b;

// Not pure: the result depends on the current time
const addWithTime = (a) => a + Date.now();
```

## 6: Why are pure functions easier to test?

A pure function has no hidden inputs or outputs. You pass in values and check the return value, so you do not need mocks, test setup, or a specific order of calls. You can call the function with many inputs in any order and get the same results each time, which makes tests short and reliable.

## 7: What is a side effect? Give some examples.

A side effect is anything a function does besides returning a value. Common examples are changing a global variable, mutating an argument, writing to the DOM, making an HTTP request, writing a file, logging to the console, and reading the current time or a random number. Side effects are not bad in themselves. The goal in functional design is to keep them in a few clear places.

## 8: What is immutability?

Immutability means a value cannot be changed after it is created. Instead of changing an object or an array, you make a new one with the change applied. The old value stays the same. Immutable data is easier to reason about because no other part of the code can change it while you are using it.

## 9: How do you make an object immutable in JavaScript?

You can use `Object.freeze`. It stops adding, removing, or changing the object's own properties. It is shallow, so nested objects are not frozen.

```javascript
const user = Object.freeze({
  name: "Ana",
  address: { city: "Tbilisi" },
});

user.name = "Bob"; // ignored in sloppy mode, throws in strict mode
user.address.city = "Paris"; // still works, because freeze is shallow
```

## 10: What is the difference between const and Object.freeze?

`const` stops you from assigning a new value to the variable name. It does not stop you from changing the contents of an object or array. `Object.freeze` stops changes to the object's own properties. They solve different problems, and you often need both: `const` for the binding and `Object.freeze` for the value.

## 11: What is a higher-order function?

A higher-order function is a function that takes another function as an argument, returns a function, or both. Array methods such as `map`, `filter`, and `reduce` are common examples. Higher-order functions let you reuse logic by passing in the parts that change.

```javascript
const withLogging =
  (fn) =>
  (...args) => {
    const result = fn(...args);
    console.log("result:", result);
    return result;
  };

const loggedAdd = withLogging((a, b) => a + b);
loggedAdd(2, 3); // logs "result: 5" and returns 5
```

## 12: What do map, filter and reduce do?

`map` transforms each item and returns a new array of the same length. `filter` keeps the items that pass a test and returns a new array. `reduce` combines all items into one value, such as a number, an object, or another array. None of them change the original array.

```javascript
const prices = [10, 25, 4];

const withTax = prices.map((p) => p * 1.2); // [12, 30, 4.8]
const expensive = prices.filter((p) => p > 5); // [10, 25]
const total = prices.reduce((sum, p) => sum + p, 0); // 39
```

## 13: What is a first-class function?

A first-class function is a function that can be treated like any other value. You can store it in a variable, put it in an array or object, pass it as an argument, and return it from another function. JavaScript has first-class functions, which is why higher-order functions and callbacks work so well in it.

## 14: What is a closure?

A closure is a function that remembers the variables from the scope where it was created, even after that outer function has finished running. The inner function keeps a live link to those variables. Closures are used for private state, factory functions, and callbacks.

```javascript
function makeCounter() {
  let count = 0; // only the returned functions can reach this
  return {
    increment: () => ++count,
    value: () => count,
  };
}

const counter = makeCounter();
counter.increment();
counter.increment();
console.log(counter.value()); // 2
```

## 15: What is an anonymous function?

An anonymous function is a function without a name. You often write it inline as an argument, for example `arr.map((x) => x * 2)`. Arrow functions are usually anonymous. Give a function a name when it is long, used more than once, or easier to read in a stack trace.

## 16: What is a class in JavaScript?

A class is a template for creating objects. It groups a constructor and methods. Under the hood, JavaScript classes use prototypes, but the syntax gives you a familiar OOP shape.

```javascript
class Account {
  constructor(owner, balance = 0) {
    this.owner = owner;
    this.balance = balance;
  }

  deposit(amount) {
    this.balance += amount;
  }
}

const acc = new Account("Ana", 100);
acc.deposit(50);
console.log(acc.balance); // 150
```

## 17: What is an object in OOP?

An object is a bundle of state and behavior. The state is stored in properties, and the behavior is in methods that read or change those properties. An object represents one thing in the program, such as a user, a cart, or a connection to a database.

## 18: What is encapsulation?

Encapsulation means hiding the internal details of an object and exposing only a small public interface. Callers use methods, and they do not reach into the object's data directly. This lets you change the internal design later without breaking the code that uses the object.

## 19: How do private fields work in JavaScript classes?

Private fields are written with a `#` prefix. They can only be read or written inside the class body. Any code outside the class gets a syntax error if it tries to access them.

```javascript
class BankAccount {
  #balance = 0;

  deposit(amount) {
    if (amount <= 0) throw new RangeError("Amount must be positive");
    this.#balance += amount;
  }

  get balance() {
    return this.#balance;
  }
}

const account = new BankAccount();
account.deposit(20);
console.log(account.balance); // 20
// account.#balance; // SyntaxError outside the class
```

## 20: What is abstraction?

Abstraction means showing only the parts of something that matter to the user and hiding the rest. In OOP, a class with a clear public API is an abstraction. In TypeScript, an interface describes what something can do without saying how it does it.

## 21: What is inheritance?

Inheritance lets one class reuse and extend another class. The child class (subclass) gets the properties and methods of the parent class (superclass) and can add or override some of them. In JavaScript you write it with `extends` and call the parent constructor with `super`.

```javascript
class Animal {
  speak() {
    return "Some sound";
  }
}

class Dog extends Animal {
  speak() {
    return "Woof";
  }
}

console.log(new Dog().speak()); // "Woof"
```

## 22: What is polymorphism?

Polymorphism means one interface can work with different types. The same method call can behave differently depending on the object it is called on. In JavaScript you often get it without classes at all, because any object with a matching method can be used in the same place. This is sometimes called duck typing.

```javascript
const shapes = [
  { area: () => 10 }, // a plain object
  { area: () => 4.5 },
];

const total = shapes.reduce((sum, s) => sum + s.area(), 0);
```

## 23: What is a constructor?

A constructor is a special method that runs when you create an object with `new`. It sets up the initial state of the object. A class has one constructor. If you do not write one, JavaScript provides an empty one. In a subclass, you must call `super()` before you use `this`.

## 24: Why does this get lost when a class method is passed as a callback?

Inside a method, `this` points to the object that the method was called on. When you pass the method as a plain function, for example `button.onclick = obj.handle`, the call happens without that object, so `this` is `undefined` in strict mode. You can fix this with an arrow function wrapper, `bind`, or by defining the method as an arrow function property.

```javascript
class Timer {
  seconds = 0;

  tick() {
    this.seconds += 1; // `this` is lost when tick is passed as a bare function
  }
}

const timer = new Timer();
const tick = timer.tick.bind(timer); // now this is the timer
setTimeout(tick, 1000);
```

## 25: What is function composition?

Function composition means combining small functions so the output of one becomes the input of the next. You build a bigger behavior from simple parts. It is one of the main tools of functional programming.

```javascript
const trim = (s) => s.trim();
const lower = (s) => s.toLowerCase();
const slugify = (s) => s.replace(/\s+/g, "-");

const makeSlug = (text) => slugify(lower(trim(text)));

console.log(makeSlug("  Hello World  ")); // "hello-world"
```

## 26: What is the difference between imperative and declarative code?

Imperative code tells the computer every step to take, in order, often with loops and changing variables. Declarative code describes the result you want and leaves the steps to the language or a library. Functional code leans declarative, and `map` and `filter` are a good example compared with a `for` loop that pushes into an array.

```javascript
const names = ["ana", "bob", "cy"];

// Imperative
const upperImperative = [];
for (let i = 0; i < names.length; i++) {
  upperImperative.push(names[i].toUpperCase());
}

// Declarative
const upperDeclarative = names.map((n) => n.toUpperCase());
```

## 27: What is referential transparency?

An expression is referentially transparent when you can replace it with its value without changing what the program does. Pure functions with the same arguments have this property. It is what makes it safe to cache results, reorder calls, or reason about code in small pieces.

## 28: What is a pipe function?

A pipe function takes a list of functions and runs them from left to right, passing each result to the next one. It is the same idea as composition, just read in the order the data flows. Many libraries call it `pipe`, and the TC39 pipeline operator is a proposal for the same thing.

```javascript
const pipe =
  (...fns) =>
  (input) =>
    fns.reduce((value, fn) => fn(value), input);

const double = (n) => n * 2;
const inc = (n) => n + 1;

const run = pipe(double, inc, String);
console.log(run(5)); // "11"
```

## 29: Why is shared mutable state a problem?

When two parts of a program can change the same object, a change in one place can break code somewhere else, often far away and at an unexpected time. The bugs are hard to reproduce because they depend on the order of calls. Immutable data and clear ownership of state remove most of these problems.

## 30: What is the difference between a function and a method?

A function is a standalone callable. A method is a function that belongs to an object or class, and it is called on that object. In a method, `this` refers to the object. A standalone function does not have an object attached unless you bind one.

## 31: What is the difference between mutating and non-mutating array methods?

Mutating methods change the original array. Examples are `push`, `pop`, `splice`, `sort`, and `reverse`. Non-mutating methods return a new array and leave the original alone. Examples are `concat`, `slice`, `map`, `filter`, and the newer `toSorted`, `toReversed`, and `with`.

```javascript
const scores = [30, 10, 20];

const sorted = scores.toSorted((a, b) => a - b); // new array
console.log(scores); // [30, 10, 20], unchanged

scores.sort((a, b) => a - b); // changes scores in place
console.log(scores); // [10, 20, 30]
```

## 32: How does the spread operator help with immutable updates?

Spread (`...`) copies the properties of an object or the items of an array into a new one. You can then override just the fields that change. The original object stays the same.

```javascript
const state = { user: { name: "Ana", age: 30 }, theme: "dark" };

const next = {
  ...state,
  user: { ...state.user, age: 31 },
};

console.log(state.user.age); // 30
console.log(next.user.age); // 31
```

## 33: What are getters and setters?

Getters and setters are methods that look like properties. A getter runs when you read the property, and a setter runs when you assign to it. They are useful for computing a value from other fields or for checking a value before storing it.

```javascript
class Temperature {
  #celsius = 0;

  get fahrenheit() {
    return (this.#celsius * 9) / 5 + 32;
  }

  set fahrenheit(value) {
    this.#celsius = ((value - 32) * 5) / 9;
  }
}

const t = new Temperature();
t.fahrenheit = 212;
console.log(t.fahrenheit); // 212
```

## 34: What is a static method?

A static method belongs to the class itself, not to instances. You call it on the class name, for example `Math.max` or `Array.from`. Static methods are useful for helpers that do not need the instance state.

```javascript
class Money {
  constructor(cents) {
    this.cents = cents;
  }

  static fromDollars(dollars) {
    return new Money(Math.round(dollars * 100));
  }
}

const price = Money.fromDollars(12.5);
console.log(price.cents); // 1250
```

## 35: What is a factory function?

A factory function is a plain function that creates and returns an object. It does not need `new` or `this`. Closures can hold private state, so the factory gives you encapsulation without a class. Many developers prefer factories for this reason.

```javascript
function createStack() {
  const items = [];
  return {
    push: (item) => items.push(item),
    pop: () => items.pop(),
    size: () => items.length,
  };
}

const stack = createStack();
stack.push("a");
console.log(stack.size()); // 1
```

## 36: What is the prototype chain?

Every JavaScript object has an internal link to another object called its prototype. When you read a property that the object does not have, JavaScript looks at the prototype, then the prototype's prototype, and so on until it reaches `null`. Classes are a syntax on top of this system, so a method defined in a class is stored on the prototype and shared by all instances.

## 37: What is the difference between a class and an instance?

A class is the blueprint, and an instance is an object created from it with `new`. One class can produce many instances, and each instance has its own state. Methods are shared, while fields are usually per instance.

## 38: What is method chaining?

Method chaining is calling several methods one after another on the same object, where each method returns the object (or a new one). It reads like a sentence and is common in builders and query APIs. Array methods chain in the same way, like `arr.filter(...).map(...)`.

```javascript
class QueryBuilder {
  #parts = [];

  select(fields) {
    this.#parts.push(`SELECT ${fields}`);
    return this;
  }

  from(table) {
    this.#parts.push(`FROM ${table}`);
    return this;
  }

  build() {
    return this.#parts.join(" ");
  }
}

const sql = new QueryBuilder().select("id, name").from("users").build();
```

## 39: How does this behave in arrow functions and regular functions?

A regular function gets its own `this`, which depends on how it is called. An arrow function does not have its own `this`. It uses the `this` from the place where it was written. Arrow functions are handy for callbacks inside methods, and regular functions are better for object methods that need their own `this`.

## 40: How can a module hide internal details without a class?

Before ES modules and private fields, developers used the module pattern: an IIFE or closure returns a small public API and keeps the rest private. ES modules now give you this for free, because only the names you `export` are visible to other files.

```javascript
// counter.js
let count = 0; // not exported, so other files cannot touch it

export function increment() {
  count += 1;
  return count;
}
```

## 41: What does structuredClone do?

`structuredClone` makes a deep copy of a value. It handles nested objects, arrays, dates, maps, and sets, and it works in browsers and in Node.js 17 and later. It throws a DataCloneError if the value contains a function, and class instances come back as plain objects without their prototype, so it works best for plain data.

```javascript
const original = { tags: ["a", "b"], meta: { created: new Date(0) } };
const copy = structuredClone(original);

copy.tags.push("c");
console.log(original.tags); // ['a', 'b']
```

## 42: What is the difference between Object.assign and spread for copying?

Both copy own enumerable properties into a new object. `Object.assign` writes into the first object you pass, so you need to pass `{}` first to avoid changing the original. Spread creates a new object directly and reads more clearly. Both make shallow copies only.

## 43: What is a stateless function?

A stateless function does not keep any data between calls. It gets everything it needs from its arguments. A pure function is always stateless. A closure that counts calls is stateful, even though it is still a function.

## 44: Why do functional programmers use recursion?

Recursion lets a function call itself to handle a smaller version of the same problem. Functional code uses it for tree walking and other nested data, and it avoids loop counters and mutable variables. JavaScript does not reliably remove tail calls, so deep recursion can overflow the call stack. For large inputs, a loop or an explicit stack is often safer.

```javascript
const sumTree = (node) =>
  node.value +
  (node.children ?? []).reduce((sum, child) => sum + sumTree(child), 0);
```

## 45: What is memoization?

Memoization stores the result of a pure function for a given input, so repeated calls with the same input return the cached value. It saves work for expensive calls. It only works safely for pure functions, because a function with side effects or hidden inputs would return stale results.

```javascript
const memoize = (fn) => {
  const cache = new Map();
  return (arg) => {
    if (!cache.has(arg)) cache.set(arg, fn(arg));
    return cache.get(arg);
  };
};

const slowSquare = (n) => n * n;
const fastSquare = memoize(slowSquare);
fastSquare(9); // computed
fastSquare(9); // from cache
```

## 46: What is the difference between an interface and a class in TypeScript?

An interface describes the shape of a value, such as which properties and methods it must have. It exists only at compile time and produces no JavaScript. A class is both a type and a runtime value, because it creates objects. You can use an interface to describe a contract, and then implement it with a class or with a plain object.

```typescript
interface Logger {
  log(message: string): void;
}

class ConsoleLogger implements Logger {
  log(message: string): void {
    console.log(message);
  }
}

const logger: Logger = { log: (m) => console.info(m) }; // a plain object works too
```

## 47: What is the difference between a constructor function and a class?

Before ES2015, JavaScript used a function as a constructor. You called it with `new` and attached methods to its `prototype` by hand. A class does the same job with cleaner syntax. Classes also cannot be called without `new`, and their body runs in strict mode. The underlying prototype model is the same.

## 48: How do you compare a function that returns a value with one that changes an argument?

A function that returns a new value is easier to use, test, and combine. A function that changes an argument is harder to reason about because the caller must remember that the input changed. Returning a new value is the functional approach, and it also makes it clear what the function does from its signature.

```javascript
// Harder to follow: changes the input
function addItemMutating(cart, item) {
  cart.items.push(item);
}

// Easier to reason about: returns a new cart
const addItem = (cart, item) => ({ ...cart, items: [...cart.items, item] });
```

## 49: What is a getter used for in place of a method that computes a value?

A getter lets you read a computed value like a property, for example `cart.total`. It is convenient when the result is cheap and you want it to stay in sync with the object's data. For expensive results, a method is often clearer because it signals that work is happening.

## 50: Is JavaScript functional or object-oriented?

JavaScript is multi-paradigm. Its core is built on objects and prototypes, and it has classes. It also has first-class functions, closures, and array methods that make functional code natural. Most real JavaScript codebases mix both styles, and the best choice depends on the problem and the team.

# Moderate Questions (51-100)

## 51: How does currying work?

Currying turns a function that takes several arguments into a chain of functions that each take one argument. Calling the first function returns a second function that remembers the first argument, and so on until all arguments are given. It lets you create specialized functions by supplying some arguments early.

```javascript
const curry = (fn) =>
  function curried(...args) {
    if (args.length >= fn.length) return fn(...args);
    return (...more) => curried(...args, ...more);
  };

const add = curry((a, b, c) => a + b + c);

console.log(add(1)(2)(3)); // 6
console.log(add(1, 2)(3)); // 6

const addTen = add(10);
console.log(addTen(5)(1)); // 16
```

## 52: Why would you use currying in practice?

Currying makes it easy to build reusable functions with a fixed configuration. For example, you can make a logger function that takes a level first and then a message, and then create `info` and `error` versions from it. It also pairs well with `map` and `filter`, because a curried function can be partially applied to produce the one-argument callback they expect.

```javascript
const matches = (field) => (value) => (item) => item[field] === value;

const isActive = matches("status")("active");
const activeUsers = users.filter(isActive);
```

## 53: What is partial application, and how is it different from currying?

Partial application fixes some arguments of a function and returns a new function that takes the rest. Currying always produces a chain of one-argument functions. Partial application can fix any number of arguments at once. In practice, the two are often mixed up, and `bind` is the built-in tool for partial application because it fixes the leading arguments.

```javascript
const greet = (greeting, name) => `${greeting}, ${name}`;

const sayHello = greet.bind(null, "Hello");
console.log(sayHello("Ana")); // "Hello, Ana"
```

## 54: How do you write compose and pipe in JavaScript?

`pipe` runs functions from left to right. `compose` runs them from right to left, like math notation. Both use `reduce`, and both work best with functions that take one argument. Pick one direction for your team and use it everywhere.

```javascript
const pipe =
  (...fns) =>
  (x) =>
    fns.reduce((acc, fn) => fn(acc), x);
const compose =
  (...fns) =>
  (x) =>
    fns.reduceRight((acc, fn) => fn(acc), x);

const trimLower = pipe(
  (s) => s.trim(),
  (s) => s.toLowerCase(),
);
const onlyLetters = compose((s) => s.replace(/\W/g, ""), trimLower);

console.log(onlyLetters("  Hello World! ")); // "helloworld"
```

## 55: What is a functor?

A functor is a container, or context, that you can map a function over. It has a `map` method that applies a function to the value inside and returns a new container with the result. Arrays are functors, because `map` applies a function to each item. A functor must keep the structure the same. Only the value inside changes.

```javascript
class Box {
  constructor(value) {
    this.value = value;
  }

  map(fn) {
    return new Box(fn(this.value));
  }
}

const result = new Box(3).map((n) => n + 1).map((n) => n * 10);
console.log(result.value); // 40
```

## 56: What is a monad?

A monad is a type that wraps a value and provides a `flatMap` (also called `bind` or `chain`) method. The method takes a function that returns the same kind of wrapper, and it flattens the result so you do not get nested wrappers. Monads let you chain steps that might fail, return nothing, or be asynchronous, without writing nested checks. Promises act like a monad for chaining async steps.

## 57: How do Promises relate to monads?

A Promise has a `then` method that takes a function returning another value or another Promise. If the function returns a Promise, `then` flattens it, so you never end up with a Promise of a Promise. That is the same behavior as `flatMap`. If a step rejects, the later `then` callbacks are skipped until a `catch` handles the error, which works much like an Either passing a Left along.

```javascript
const fetchUser = (id) => Promise.resolve({ id, teamId: 7 });
const fetchTeam = (id) => Promise.resolve({ id, name: "Core" });

fetchUser(1)
  .then((user) => fetchTeam(user.teamId)) // returns a Promise, and then flattens it
  .then((team) => console.log(team.name)); // "Core"
```

## 58: How do you write a simple Maybe type in JavaScript?

A Maybe type represents a value that might be missing. `Just` holds a value and `Nothing` holds nothing. `map` and `flatMap` skip work when the value is missing, so you can chain steps without `null` checks at each stop. Optional chaining (`?.`) and `??` cover many simple cases, and a Maybe type is useful for longer chains.

```javascript
class Maybe {
  static of(value) {
    return value == null ? new Nothing() : new Just(value);
  }
}

class Just extends Maybe {
  constructor(value) {
    super();
    this.value = value;
  }
  map(fn) {
    return Maybe.of(fn(this.value));
  }
  flatMap(fn) {
    return fn(this.value);
  }
  getOrElse() {
    return this.value;
  }
}

class Nothing extends Maybe {
  map() {
    return this;
  }
  flatMap() {
    return this;
  }
  getOrElse(fallback) {
    return fallback;
  }
}

const city = Maybe.of({ address: { city: "Tbilisi" } })
  .map((u) => u.address)
  .map((a) => a.city)
  .getOrElse("Unknown");
```

## 59: What is an Either type, and why is it used for errors?

Either holds one of two values: a `Left` for an error and a `Right` for a success. Unlike exceptions, the error is part of the return value, so the caller sees it in the types. A `map` on a `Left` does nothing, so errors pass along the chain until someone handles them. Many teams use a similar `Result` type, with `ok` and `err` cases, for the same purpose.

## 60: What is point-free style?

Point-free style, also called tacit programming, means writing a function without naming its arguments. You compose functions instead. It can make code short, but it is harder to read when the composition gets long or the names carry meaning. Use it for simple, well known steps and keep named arguments for complex logic.

```javascript
// Point-free
const sumOfSquares = pipe(
  (nums) => nums.map((n) => n * n),
  (nums) => nums.reduce((a, b) => a + b, 0),
);

// Easier to read for a team
const sumOfSquaresNamed = (nums) =>
  nums.map((n) => n * n).reduce((a, b) => a + b, 0);
```

## 61: When is memoization unsafe?

Memoization is unsafe when the function is not pure. If the result depends on something outside the arguments, such as the current time, a global setting, or a database value, the cache can return stale data. Memoization also grows memory use with every new input, so an unbounded cache can leak memory for functions called with many different values.

## 62: What is a thunk?

A thunk is a function with no arguments that wraps a computation so you can run it later. It delays work and can be passed around like a value. Redux Thunk and lazy evaluation patterns use this idea.

```javascript
const lazyValue = () => expensiveCalculation();

// Later, only if needed
const result = useCache ? cached : lazyValue();
```

## 63: What is the difference between inheritance and composition?

Inheritance builds a new type by extending a parent type, so the child is-a parent. Composition builds a type by holding other objects or functions, so the object has-a part. Inheritance ties the child to the parent's code. Composition lets you swap parts at runtime and combine behavior freely.

## 64: What does "composition over inheritance" look like in JavaScript?

You give an object the behavior it needs by passing in helper objects or functions, instead of extending a base class. This keeps each part small and lets you reuse it in unrelated objects.

```javascript
const canFly = (state) => ({
  fly() {
    return `${state.name} is flying`;
  },
});

const canSwim = (state) => ({
  swim() {
    return `${state.name} is swimming`;
  },
});

function createDuck(name) {
  const state = { name };
  return { ...canFly(state), ...canSwim(state) };
}

const duck = createDuck("Donald");
console.log(duck.fly()); // "Donald is flying"
```

## 65: What is the fragile base class problem?

The fragile base class problem happens when a change to a parent class breaks child classes, even though the child code did not change. A child may depend on how the parent calls its own methods. If the parent changes that internal order, the child behaves differently. Composition avoids this because the parts do not depend on each other's internal details.

## 66: How does polymorphism work with duck typing in JavaScript?

JavaScript does not check types at the point of a call. If an object has a method with the right name and behavior, you can pass it where another object is expected. This gives polymorphism without a shared base class. TypeScript adds compile-time checks, so the compiler still confirms that the shape matches.

## 67: What is the Liskov substitution principle?

The Liskov substitution principle says a subtype must work anywhere its parent type is expected, without breaking the code that uses it. The classic example is a Square that extends Rectangle. Setting width on a square also changes height, which breaks code that expects width and height to be independent.

```javascript
class Rectangle {
  constructor(width, height) {
    this.width = width;
    this.height = height;
  }

  setWidth(width) {
    this.width = width;
  }

  area() {
    return this.width * this.height;
  }
}

class Square extends Rectangle {
  constructor(side) {
    super(side, side);
  }

  setWidth(width) {
    this.width = width;
    this.height = width; // a square must keep its sides equal
  }
}

function stretch(rect) {
  rect.setWidth(5);
  return rect.area(); // a rectangle 5 by 2 gives 10, a square 5 by 5 gives 25
}

stretch(new Rectangle(2, 2)); // 10
stretch(new Square(2)); // 25, code that expects 10 breaks
```

A cleaner design is to have both types implement an `area()` method without one inheriting from the other.

## 68: What is the single responsibility principle?

A class or module should have one reason to change. If a class handles user data, sends emails, and writes to the database, a change to any of those areas affects the same class. Split the work into smaller units, each with one job. In functional code, this often means small functions with one clear purpose.

## 69: What is the open/closed principle?

Code should be open for extension and closed for modification. You add new behavior by adding new code, not by editing working code. A common way to do this in JavaScript is to pass in a strategy function, so the calling code does not change when a new strategy appears.

```javascript
const discounts = {
  none: (price) => price,
  tenPercent: (price) => price * 0.9,
};

function checkout(price, discount) {
  return discounts[discount](price); // add a new key to extend, without editing this function
}
```

## 70: What is the interface segregation principle in TypeScript?

The interface segregation principle says clients should not depend on methods they do not use. Instead of one large interface, define small interfaces that each describe one role. A function that only reads data should accept a reader type, not a full repository with write methods.

```typescript
interface Reader {
  find(id: string): Promise<User | undefined>;
}

interface Writer {
  save(user: User): Promise<void>;
}

// This function only needs reading, so it asks for only the reader
async function showProfile(repo: Reader, id: string) {
  return repo.find(id);
}
```

## 71: What is the dependency inversion principle?

High-level code should depend on abstractions, not on concrete implementations. Instead of creating a database client inside a service, you pass in something that has the methods the service needs. This makes it easy to swap the database or use a fake in tests.

```javascript
// The service receives its dependency
function createUserService(userRepo) {
  return {
    getName: async (id) => {
      const user = await userRepo.findById(id);
      return user.name;
    },
  };
}

// In tests, pass a fake repo
const service = createUserService({
  findById: async () => ({ name: "Test User" }),
});
```

## 72: How do you implement the strategy pattern in JavaScript?

The strategy pattern puts each algorithm behind the same interface and lets the caller pick one at runtime. In JavaScript, the simplest version uses functions as strategies. You can use an object map of functions or pass a function directly.

```javascript
const sortStrategies = {
  byName: (a, b) => a.name.localeCompare(b.name),
  byAge: (a, b) => a.age - b.age,
};

function listPeople(people, strategy) {
  return people.toSorted(sortStrategies[strategy]);
}
```

## 73: How do you implement the observer pattern?

An observer pattern has a subject that keeps a list of listeners and notifies each one when something changes. In Node.js you can use the built-in `EventEmitter` from the `events` module, and in browsers you can use `EventTarget`.

```javascript
import { EventEmitter } from "node:events";

class Store extends EventEmitter {
  #items = [];

  add(item) {
    this.#items.push(item);
    this.emit("changed", this.#items.length);
  }
}

const store = new Store();
store.on("changed", (count) => console.log(`now ${count} items`));
store.add("book");
```

## 74: What is the factory pattern?

A factory is a function or class that creates objects, so the caller does not need to know which concrete type it gets. It is useful when the choice depends on input or configuration. In JavaScript, a factory is often just a function that returns an object with the right methods.

```javascript
function createStorage(kind) {
  if (kind === "memory") return new Map();
  if (kind === "local") return globalThis.localStorage;
  throw new Error(`Unknown storage: ${kind}`);
}
```

## 75: What is the decorator pattern?

A decorator wraps an object or function to add behavior without changing the original. In functional JavaScript, a decorator is a higher-order function that returns a new function. Common examples are logging, caching, retry, and timing. TypeScript also has a decorator syntax for classes, which is a separate feature.

```javascript
const withRetry =
  (fn, times = 3) =>
  async (...args) => {
    let lastError;
    for (let i = 0; i < times; i++) {
      try {
        return await fn(...args);
      } catch (error) {
        lastError = error;
      }
    }
    throw lastError;
  };
```

## 76: What is the adapter pattern?

An adapter converts one interface into another, so code that expects one shape can use an object with a different shape. In JavaScript, an adapter is usually a small function that maps the fields or method names. It is common when wrapping a third-party library or an old API.

```javascript
// A third-party client returns snake_case fields
const legacyClient = {
  fetchUser: async (id) => ({ user_id: id, full_name: "Ana Lee" }),
};

// The adapter gives the app the shape it expects
const userApi = {
  async getUser(id) {
    const raw = await legacyClient.fetchUser(id);
    return { id: raw.user_id, name: raw.full_name };
  },
};
```

## 77: How do you write a singleton in JavaScript?

A module is already a singleton. Node.js and bundlers run a module once and cache its exports, so any file that imports the module gets the same object. A class with a static instance is the classic version, but for most cases a module-level object is enough. Singletons make testing harder because the state is shared, so pass dependencies in when you can.

## 78: What is a mixin?

A mixin is an object or function that adds methods to another object or class. It gives you reuse without single inheritance. In JavaScript, you can use `Object.assign` to copy methods, or write a function that takes a base class and returns a new class with extra methods.

```javascript
const Serializable = (Base) =>
  class extends Base {
    toJSON() {
      return JSON.stringify({ ...this });
    }
  };

const Timestamped = (Base) =>
  class extends Base {
    touch() {
      this.updatedAt = new Date();
    }
  };

class Post extends Timestamped(Serializable(Object)) {
  constructor(title) {
    super();
    this.title = title;
  }
}
```

## 79: How do you mix functional and object-oriented styles in one codebase?

A common approach is to use classes or objects for long-lived things that have identity and lifecycle, such as a connection, a store, or a UI widget. Use plain functions and data for the logic in between, such as calculations, validation, and transformations. Keep the boundary clear: the class calls pure functions for decisions, and the functions never hold hidden state.

## 80: How do TypeScript types help when you use both paradigms?

Types make the contract clear, whether the contract is a class interface or a plain data shape. You can describe plain data with `type` or `interface`, and describe behavior with functions that take those types. The compiler then checks that every call passes the right shape, so you can change code in either style with less risk.

## 81: What is a discriminated union, and how does it compare to polymorphism with classes?

A discriminated union is a set of object types that share a field, such as `kind`. You handle each case with a `switch` or `if`, and TypeScript narrows the type for you. With classes, you put the behavior in each class and call a method. The union keeps the logic in one place and is easy to extend with new data, while class polymorphism keeps the logic close to each type and is easy to extend with new types.

```typescript
type Shape =
  { kind: "circle"; radius: number } | { kind: "square"; side: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case "circle":
      return Math.PI * shape.radius ** 2;
    case "square":
      return shape.side ** 2;
  }
}
```

## 82: How do you model a state machine in each paradigm?

In OOP, a state machine is often a class with a `state` field and methods that check the state before they act. In a functional style, the machine is a transition function that takes the current state and an event and returns the next state. The functional version is easy to test because you call it with a state and check the result.

```javascript
const transitions = {
  idle: { start: "running" },
  running: { pause: "paused", stop: "idle" },
  paused: { resume: "running", stop: "idle" },
};

const next = (state, event) => transitions[state]?.[event] ?? state;

console.log(next("idle", "start")); // "running"
console.log(next("idle", "pause")); // "idle", unknown events keep the state
```

## 83: How does a Redux-style reducer manage state?

A reducer is a pure function that takes the current state and an action, and returns the next state. It never changes the old state. The store calls the reducer each time an action is dispatched. Because reducers are pure, you can replay actions, test each case alone, and log every change.

```javascript
function cartReducer(state = { items: [] }, action) {
  switch (action.type) {
    case "item/added":
      return { ...state, items: [...state.items, action.payload] };
    case "item/removed":
      return {
        ...state,
        items: state.items.filter((i) => i.id !== action.payload),
      };
    default:
      return state;
  }
}
```

## 84: What is the difference between local state and global state?

Local state lives inside one component or object and is only used there. Global state is shared across the app. In OOP, local state is usually a private field, and global state is a shared service or store. In a functional style, local state is a value passed as an argument, and global state is a store that many functions read. Keep state as local as you can, and only lift it when other code needs it.

## 85: How do you update nested state immutably?

You copy each level on the path to the value you change, and leave the other branches as they are. This is tedious with spread for deep objects. Helper libraries, such as Immer, let you write the update as if you were mutating, and they return a new object for you.

```javascript
const state = { profile: { address: { city: "Tbilisi", zip: "0101" } } };

const moved = {
  ...state,
  profile: {
    ...state.profile,
    address: { ...state.profile.address, city: "Batumi" },
  },
};
```

## 86: What is Immer and how does it help?

Immer lets you write code that looks like mutation on a draft object. When the update is done, Immer returns a new immutable object with only the changed branches copied, and it returns the original object if nothing changed. It is popular in reducers and state stores because it removes most of the spread boilerplate.

```javascript
import { produce } from "immer";

const next = produce(state, (draft) => {
  draft.profile.address.city = "Batumi";
});

console.log(state.profile.address.city); // "Tbilisi", unchanged
```

## 87: How do you test a class that has dependencies?

Pass the dependencies in through the constructor, then give the class fake versions in the test. The test checks the class's behavior and the calls it makes to the fakes. Avoid mocking internal private methods, because that ties the test to how the class works instead of what it does.

```javascript
class OrderService {
  constructor(paymentGateway) {
    this.paymentGateway = paymentGateway;
  }

  async pay(order) {
    return this.paymentGateway.charge(order.total);
  }
}

// In a test
const fakeGateway = { charge: async (amount) => ({ ok: amount > 0 }) };
const service = new OrderService(fakeGateway);
```

## 88: How do you test a pure function?

Call the function with inputs and check the output. You do not need setup or cleanup. Use `node:test` and `node:assert` in Node.js, or any test runner you already use. Cover normal inputs, edge cases such as empty arrays, and invalid inputs.

```javascript
import { test } from "node:test";
import assert from "node:assert/strict";

const sum = (nums) => nums.reduce((a, b) => a + b, 0);

test("sum adds numbers", () => {
  assert.equal(sum([1, 2, 3]), 6);
  assert.equal(sum([]), 0);
});
```

## 89: How do you test code that has side effects in a functional style?

Pass the side effect in as an argument so the test can replace it. For example, instead of calling `Date.now()` inside a function, accept a `now` function. The core logic stays pure, and the shell that calls real systems stays small and is tested with fewer, simpler checks.

```javascript
const isExpired = (expiresAt, now) => now > expiresAt;

// In production
isExpired(token.expiresAt, Date.now());

// In a test
isExpired(1000, 2000); // true, no clock needed
```

## 90: What is the difference between testing state and testing behavior?

State testing checks the final values of an object after an action. Behavior testing checks which methods were called and with what arguments. Functional code leans toward state testing because the output is a value you can compare. OOP code often needs behavior tests for interactions with collaborators, such as checking that an email was sent once.

## 91: What is the facade pattern?

A facade gives a simple interface to a larger or messier subsystem. Callers use the facade and do not need to know the details. In JavaScript, a facade is often a module that exports a few functions and hides several internal ones.

## 92: What is the command pattern?

The command pattern turns a request into an object that holds all the information needed to run it. You can queue commands, log them, undo them, or run them later. In functional code, the same idea is a plain object with a `type` and a payload, like a Redux action, handled by a reducer or a dispatcher.

## 93: What is the template method pattern?

A template method defines the steps of an algorithm in a base class and lets subclasses fill in some of them. The base class controls the order and the subclass fills in the details. In functional style, you get the same result by passing the varying steps as functions to a shared function.

```javascript
// Functional version of a template method
function runImport(source, { parse, validate, save }) {
  const rows = parse(source);
  const valid = rows.filter(validate);
  return save(valid);
}
```

## 94: What is the difference between Object.freeze and readonly in TypeScript?

`readonly` is a compile-time check. It stops the code from assigning to a property, but the JavaScript output does not change, so the object can still be changed at runtime by code that is not type checked. `Object.freeze` is a runtime check. It really stops changes, and it throws in strict mode. Use `readonly` for most typing needs, and use `Object.freeze` when you need protection at runtime.

## 95: What do Readonly and ReadonlyArray do?

`Readonly<T>` is a built-in TypeScript type that makes all top-level properties of `T` read-only. `ReadonlyArray<T>` (or `readonly T[]`) removes methods that change arrays, such as `push` and `sort`, from the type. Both are compile-time only. They help catch accidental mutation early, and they still need deep typing if you want nested objects to be read-only too.

```typescript
type Config = Readonly<{ host: string; port: number }>;

function listItems(items: readonly string[]): string[] {
  // items.push('x'); // compile error
  return items.toSorted();
}
```

## 96: How do selectors compare to getters in a class?

A selector is a function that reads a value from the state and returns a derived value, such as the number of completed todos. A getter is a property on a class that computes a value from its fields. They do the same job. Selectors are pure functions over plain data, so they are easy to test. Getters are convenient inside a class, but they depend on the instance.

## 97: What is the difference between a class with mutable fields and a plain object with functions?

A class with mutable fields keeps state inside the instance and changes it through methods. A plain object with functions keeps its data as values, and the functions take that data as an argument and return new data. Both work well. The plain version is easier to serialize, compare, and test, while the class version is clearer when an object has a clear lifecycle and many methods that change state.

## 98: Do arrow function class fields have a cost?

An arrow function class field is created once for each instance, and it keeps `this` bound to that instance. A normal method is shared on the prototype. If you have many instances, arrow fields use more memory. Use them for callbacks that are passed around, and use normal methods for everything else.

```javascript
class Button {
  label = "Save";

  // one copy per instance, bound to this
  handleClick = () => {
    console.log(this.label);
  };

  // one shared copy on the prototype
  render() {
    return `<button>${this.label}</button>`;
  }
}
```

## 99: How do you sort an array without changing the original?

Use `toSorted`, which is available in modern browsers and Node.js 20 and later. Before that, you copy the array with spread or `slice` and then call `sort` on the copy. Do not call `sort` on an array that another part of the code still uses.

```javascript
const items = [3, 1, 2];

const sorted = items.toSorted((a, b) => a - b);
console.log(items); // [3, 1, 2]
console.log(sorted); // [1, 2, 3]

// Older style
const sortedOld = [...items].sort((a, b) => a - b);
```

## 100: What is the difference between a shallow copy and a deep copy when you care about immutability?

A shallow copy makes a new top-level object, but nested objects are still shared. If you change a nested field on the copy, the original changes too. A deep copy copies every level, so the two are fully separate. For immutable updates, you only need to copy the path you change, which is a shallow copy at each level. A full deep copy is only needed when you want two fully separate values.

```javascript
const a = { list: [1, 2] };
const shallow = { ...a };
shallow.list.push(3);
console.log(a.list); // [1, 2, 3], shared by both

const deep = structuredClone(a);
deep.list.push(4);
console.log(a.list); // [1, 2, 3], unchanged
```

# Advanced Questions (101-150)

## 101: What are the main trade-offs between functional and object-oriented design in a large codebase?

OOP is strong when the domain has many named things with identity and lifecycle, and when you need to hide internal state behind a stable API. Functional design is strong when most of the code is calculations and transformations, and when you need predictable results, easy testing, and safe concurrency. OOP tends to make adding new types easy and adding new operations hard, while functional code is the opposite. Large systems usually need both, and the real cost is in the boundaries between them, where state moves in and out of objects.

## 102: What is the expression problem?

The expression problem asks how easy it is to add new data types and new operations to the same program. OOP makes it easy to add a new type, because you write a new class with its methods. It makes it hard to add a new operation across all existing types, because you must edit every class. Functional code with pattern matching is the reverse: adding an operation is easy, but adding a new type means editing every function. Languages try to solve this with visitors, type classes, or multimethods, and each one has a cost.

## 103: How do persistent data structures work?

Persistent data structures return a new version after each change, and they reuse most of the old structure. For example, a tree-based vector copies only the path from the root to the changed leaf and shares the rest. This makes each update cheap, typically O(log n) instead of a full copy. Libraries such as Immutable.js and the TC39 Records and Tuples proposal use this idea or a close relative.

## 104: How does Immer use proxies to produce immutable updates?

Immer wraps the original state in a Proxy when you call `produce`. Each write on the draft is recorded, and reads return proxies for nested objects, so Immer knows which parts were touched. When the recipe ends, Immer creates new objects only along the changed paths and reuses every other branch. If nothing changed, it returns the original reference, which helps React and other code skip work. Immer also freezes the objects it produces by default, so an accidental write to them throws.

## 105: What is an algebraic data type, and how do you model one in TypeScript?

An algebraic data type (ADT) is a type built from other types in two ways. A sum type is one of several options, such as a Shape that is a circle or a square. A product type is a bundle of fields, such as a record with a name and an age. In TypeScript, sum types are discriminated unions, and product types are object types. Pattern matching on the tag makes the cases exhaustive when you add a `never` check.

```typescript
type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };

function assertNever(x: never): never {
  throw new Error(`Unhandled case: ${JSON.stringify(x)}`);
}

function describe(r: Result<number, string>): string {
  if (r.ok) return `value ${r.value}`;
  return `error ${r.error}`;
}
```

## 106: What is effect-as-data, and why does it help?

Effect-as-data means a function returns a description of an action, such as "send this email", instead of doing the action. The caller or a runner decides when and how to run it. This keeps the core logic pure and makes it easy to test, log, retry, or run in a dry-run mode. Libraries such as Effect (for TypeScript) follow this model. The cost is more code and a steeper learning curve for the team.

```javascript
// Returns a description, performs nothing
const sendWelcome = (user) => ({
  type: "email/send",
  to: user.email,
  template: "welcome",
});

// The runner performs the effects
async function run(effect, mailer) {
  if (effect.type === "email/send") {
    await mailer.send(effect.to, effect.template);
  }
}
```

## 107: What is the functional core, imperative shell pattern?

The functional core holds the business rules as pure functions that take data and return decisions. The imperative shell is a thin layer that reads input, calls the core, and then performs the side effects, such as saving to the database or sending a response. This gives you most of the code as easy-to-test pure logic, and it keeps the messy I/O in one place that is tested with fewer, targeted tests.

## 108: How do you do dependency injection in a functional style?

You pass the dependencies as arguments, usually in the last position, or through partial application. A function that needs a database takes the database client as a parameter. You can then fix the dependency with a call such as `bind` or a small factory, so the rest of the code does not know about the real client. This works the same way as constructor injection in OOP, without a container.

```javascript
const getUser = (db, id) => db.users.findById(id);

// Wire the real dependency once at startup
const makeHandlers = (db) => ({
  getUser: (id) => getUser(db, id),
});
```

## 109: How does Redux handle state, and why does it use reducers?

Redux keeps one state tree in a store. Every change is an action, and a reducer computes the next state from the old state and the action. The reducer is pure, so the same sequence of actions always gives the same state. This makes it possible to log actions, replay them, and debug by stepping through history. At scale, teams split reducers by feature, normalize data, and use selectors with memoization to avoid unneeded re-renders.

## 110: How does Redux compare with a class-based store such as MobX?

MobX lets you write mutable class-like observables. It tracks reads and updates the parts of the UI that depend on changed values. Redux keeps state immutable and makes every change explicit through actions and reducers. MobX code is shorter and feels like plain objects. Redux is easier to trace, replay, and test with strict rules. The right choice depends on whether the team values explicit flow or less code.

## 111: How do signals relate to functional and object-oriented state?

A signal is a reactive value that tracks which computations read it. When it changes, only the dependent computations run again. Signals fit both styles: a signal can sit in a class field, as in Angular components, or live in a module as a function-based store. Computed signals are pure derived functions, so they combine the functional idea of derived values with the OOP idea of a stateful object.

## 112: What are the performance costs of immutable updates on large arrays?

Copying a big array on every update costs O(n) time and memory, and it can create a lot of garbage for the collector. In UI code, this can trigger re-renders because the reference changes. Practical fixes are to update only the changed items, use persistent data structures for very large collections, use keyed lists so the UI can reuse nodes, and keep the state as small as possible.

## 113: What do closures cost in memory and garbage collection?

A closure keeps every variable it references alive, even variables it does not use directly in some cases, depending on the engine. If a long-lived callback closes over a big object, that object stays in memory until the callback is released. Removing event listeners, clearing timers, and avoiding large captured variables help. Creating a new closure per render or per item is usually cheap, but in a hot loop it adds allocation pressure.

## 114: How do hidden classes in V8 affect class-heavy code?

V8 gives objects with the same shape a hidden class, and it uses that to speed up property access with inline caches. If you create objects with the same properties in the same order in the constructor, property reads stay fast. If you add or delete properties later, or create objects with different shapes at one call site, the engine has to fall back to slower lookups. Declaring all class fields in the constructor or as class fields helps keep shapes stable.

## 115: How do you handle errors in functional style compared with exceptions in OOP?

Exceptions jump out of the call stack, and the type system does not show them. A functional style returns an error as a value, such as a `Result` with an `ok` flag. The caller must check it, so the error path is visible in types. Exceptions are still fine for truly unexpected bugs. For expected failures, such as invalid input or a missing record, a returned value is clearer and easier to compose.

## 116: How do you cancel an async pipeline?

Pass an `AbortSignal` into each async step and check it, or let `fetch` and other APIs accept the signal directly. When the caller aborts, the signal rejects the pending work and the chain stops. Do this at the top level, so one controller can cancel the whole pipeline.

```javascript
async function loadReport(id, { signal } = {}) {
  const user = await fetch(`/api/users/${id}`, { signal }).then((r) =>
    r.json(),
  );
  const orders = await fetch(`/api/orders?user=${user.id}`, { signal }).then(
    (r) => r.json(),
  );
  return { user, orders };
}

const controller = new AbortController();
loadReport(1, { signal: controller.signal }).catch((err) => {
  if (err.name === "AbortError") console.log("cancelled");
});
controller.abort();
```

## 117: How do you design a plugin system in OOP and in functional style?

In OOP, a plugin is a class that implements an interface, such as `Plugin` with `init` and `run` methods. The host calls the methods and passes in a context object. In a functional style, a plugin is a function that takes the context and returns extra behavior, often as a list of handlers. Both work. The functional version is easy to compose and test, while the OOP version is clearer when plugins hold their own state and need a lifecycle.

## 118: How do you find a Liskov violation in a real codebase?

Look for subclasses that override a method and throw "not supported", return a different type, or ignore part of the contract. Look for `if (this instanceof ...)` checks in base class code, because they often mean the base class knows too much about its children. Write a shared test suite for the base type and run it against every subclass. Failures show the violations quickly.

## 119: What are the risks of deep inheritance hierarchies in a long-lived codebase?

Deep hierarchies make it hard to see where behavior comes from, because a method may be defined three levels up. A change in a base class can break many children. Tests for the children depend on the base class setup. New features often need a new subclass or an awkward override. Shallow trees, composition, and interfaces reduce these problems and make it easier to change the code later.

## 120: How do you test code that mixes pure logic and side effects at scale?

Separate the code into a pure core and a thin shell, as described in the functional core question. Test the core with many unit tests and property-based tests. Test the shell with a few integration tests that use real services in a test environment, or fakes at the boundary. Keep the boundary small so that most of the test suite runs fast and without network access.

## 121: How does property-based testing help with pure functions?

Property-based testing generates many random inputs and checks that a property holds for all of them. It is a natural fit for pure functions because you can state laws, such as "sorting twice gives the same result as sorting once" or "encoding then decoding returns the original value". The `fast-check` library is a common choice in JavaScript and TypeScript, and it shrinks failing inputs to a small example.

```javascript
import fc from "fast-check";

const reverse = (arr) => arr.toReversed();

fc.assert(
  fc.property(fc.array(fc.integer()), (arr) => {
    return JSON.stringify(reverse(reverse(arr))) === JSON.stringify(arr);
  }),
);
```

## 122: How do you mock time and randomness in tests?

Do not call `Date.now()` or `Math.random()` inside the logic you test. Pass them in as functions with defaults, such as `now = Date.now`. In tests, pass a fixed clock or a seeded random function. For code you cannot change, use fake timers from your test runner, such as `mock.timers` in `node:test`, to control the clock.

## 123: What is the difference between a value object and an entity in domain-driven design?

An entity has an identity that stays the same even when its data changes, such as a user with an id. A value object has no identity. Two value objects with the same data are equal, such as a `Money` or an `Address`. Value objects are often immutable, and they fit functional code well. Entities usually have methods that enforce rules and change their state, which fits OOP well.

## 124: How do you model domain logic functionally versus with a rich domain model?

A rich domain model puts the rules into entity classes. For example, `order.addItem(item)` checks the limits and updates the total. A functional model keeps the data as plain objects and writes rules as functions, such as `addItem(order, item)`, which returns a new order or an error. The functional model is easier to test and serialize. The rich model keeps related rules close to the data and is easier to discover for new team members.

## 125: Is the anemic domain model an anti-pattern?

An anemic domain model has plain data classes with getters and setters, and all the logic lives in service classes. Many people call this an anti-pattern because the objects do not protect their own rules, and the same checks end up repeated in many services. It is not always wrong, though. For simple CRUD code, plain data with functions can be the clearest choice. The problem appears when rules must hold in many places, and then the rules should move next to the data.

## 126: How do you decide when to use a class in a modern JavaScript codebase?

Use a class when the thing has identity, a lifecycle, and internal state that must stay consistent, such as a connection pool, a stream wrapper, or a UI widget library. Use plain functions and data for transformations, validation, and calculations. If you only need to group related functions, a module is enough. If the team already works with a framework that expects classes, follow that convention for the parts it owns.

## 127: What is a monad transformer, and why do people avoid them in JavaScript?

A monad transformer lets you combine two effects, such as async and error handling, into one chain. In Haskell and Scala, this is common. In JavaScript, the types are not built for it, so the code needs manual wrapping at each level and the error messages are hard to read. Most teams use `async` functions with `try` and `catch`, or a library such as Effect that gives one type for the combined effects. The simpler approach is usually easier to maintain.

## 128: How do you use Result types for error handling at scale?

A Result type makes every fallible function return either a success or a typed error. Callers must handle both cases, which the compiler can check with a discriminated union. At scale, define a small set of error types, avoid returning `any`, and convert third-party exceptions at the boundary into your error type. Keep exceptions for bugs and programmer mistakes, not for expected failures in the business logic.

## 129: How do you handle concurrency with immutable state?

Immutable values can be shared across threads or async tasks without locks, because no one changes them. The only shared mutable part is the place where new versions are stored, such as a variable or a queue. Keep that part small, update it in one step, and use compare-and-swap or a single owner. In Node.js, workers pass data by copying or with transferable objects, which fits the immutable style well.

## 130: What is the actor model, and how does it compare to objects with methods?

In the actor model, each actor has private state and handles one message at a time from its mailbox. Other actors cannot call its methods directly. They only send messages. This removes data races because no two calls touch the same state at once. An object with methods in a single thread has no such guarantee, and it can be called from many places at once in concurrent code. Actor frameworks such as Akka and Erlang's processes use this model.

## 131: How does garbage collection work differently for immutable data?

Immutable updates create new objects, so the young generation of the GC sees many short-lived allocations. This is cheap in V8 because most objects die quickly. The problem comes when new versions keep references to old parts, which keeps them alive for longer. Structural sharing reduces copying, but it can still hold onto old branches if you keep old states in memory, such as in a long undo history.

## 132: How do you move a class-heavy codebase to a functional style gradually?

Start with the code that has the fewest dependencies and the most pure logic, such as validation and calculations. Extract those into pure functions and keep the class as a wrapper that calls them. Add tests around the functions first. Then move state to plain data and reducers one feature at a time. Do not rewrite everything at once. Keep both styles working behind the same public API until the old classes are removed.

## 133: What are the risks of overusing closures and callbacks?

Deeply nested callbacks are hard to read, hard to debug, and hard to test. Closures can hide state in places that are hard to find, and they can cause memory leaks when they capture large objects. Error handling in nested callbacks is easy to miss. Promises and `async` functions make the flow flat and easier to follow, and named functions make stack traces clearer.

## 134: How does immutable state help with debugging and time travel?

Each state version is a separate value, so you can keep a history of states and move between them. Tools such as the Redux DevTools record actions and states, and you can jump to any earlier point. This works only because reducers are pure and states are not changed in place. Without immutability, the saved history would point to the same changing object, and the replay would show the wrong values.

## 135: What are the functor and monad laws?

A functor must satisfy two laws. Mapping the identity function changes nothing: `fa.map(x => x)` equals `fa`. Mapping a composition is the same as mapping each step: `fa.map(f).map(g)` equals `fa.map(x => g(f(x)))`. A monad adds laws for `flatMap`. A `flatMap` with a function that returns `of(x)` gives back the original value, and `of(x).flatMap(f)` equals `f(x)`. Checking these laws in a test is a good way to confirm a custom type is correct.

```javascript
const box = new Box(5);
const f = (n) => n + 1;
const g = (n) => n * 2;

// Functor law: mapping a composition equals composing the maps
console.log(box.map(f).map(g).value === box.map((x) => g(f(x))).value); // true
```

## 136: How do you model a shopping cart in functional style and in OOP?

In OOP, a `Cart` class holds the items, has methods such as `add`, `remove`, and `total`, and enforces rules like a maximum quantity. In a functional style, the cart is a plain object, and functions such as `addItem(cart, item)` return a new cart. The functional version is easy to serialize and to test with plain values. The OOP version keeps the rules in one place. A common mix is a plain cart data shape with pure functions for rules, and a class or store that owns the current cart in the UI.

## 137: Should a rendering pipeline with 1000 nodes use mutable or immutable data?

Use the approach that fits the hot path. For the rendering step itself, a mutable structure is often faster because it avoids copying 1000 nodes each frame. Keep the mutation local, inside one function or class that owns the data, and expose a read-only view to the rest of the app. Measure with the browser profiler before you decide, because a simple copy of 1000 small objects is often fast enough.

## 138: A teammate has a 2000-line class. What steps would you take to refactor it?

First, add tests that describe the current behavior, including edge cases, so you have a safety net. Next, look for groups of methods that use the same fields, because they form natural modules. Extract pure calculations into functions and test them directly. Move side effects behind small interfaces that you can fake. Then split the class into smaller classes or modules by responsibility, and keep the public API stable until callers are updated. Make small commits, and run the tests after each step.

## 139: A team wants to ban classes in the project. What is your view?

I would not ban them outright. Classes are useful for things with lifecycle and identity, and many libraries and frameworks expect them. A better rule is to write the logic as functions by default and use a class only when it solves a clear problem. Write the rule down in a short style guide, and review cases where a class is used. This keeps the code consistent without forcing a style that may be awkward in some parts of the app.

## 140: How does the reducer pattern compare to the state pattern in OOP?

The state pattern lets an object change its behavior by swapping its state object, usually with methods such as `handleClick` that differ per state. The reducer pattern uses one function that maps the current state and an action to the next state, with a `switch` or lookup table. The state pattern keeps behavior close to each state. The reducer keeps all transitions in one place and makes them easy to log and replay. Both solve the same problem of changing behavior based on state.

## 141: How do you structure side effects in a saga or epic?

Sagas and epics treat side effects as a stream of actions. A saga listens for an action, runs an async call, and dispatches a new action with the result. The reducers stay pure, and the side effects live in one layer. This makes the flow visible and testable: you can feed an action into the saga and check the actions it emits. The drawback is that sagas add concepts and can be hard to follow for small projects.

## 142: How do covariance and contravariance affect OO subtyping in TypeScript?

Covariance means a subtype can be used where a wider type is expected for outputs. For example, a function that returns `Dog` can be used where a function returning `Animal` is expected. Contravariance applies to inputs: a function that accepts `Animal` can be used where a function accepting `Dog` is expected. With `strictFunctionTypes`, TypeScript checks function parameters contravariantly for function types, which catches some unsafe assignments. Method parameters are still checked bivariantly, which is a known gap.

## 143: How does strictFunctionTypes change the way you write OO-style callbacks?

With `strictFunctionTypes` on, a function type's parameters are checked in the safe, contravariant direction. This can break code that assigned a function with a narrower parameter to a wider callback type. Method syntax in an interface is still bivariant, so writing a method signature instead of a function property changes the check. Use function property syntax for callbacks in interfaces if you want the stricter check.

```typescript
interface Handler {
  onEvent: (event: { type: string }) => void; // checked strictly
  onMessage(event: { type: string }): void; // method syntax, checked bivariantly
}
```

## 144: How do you design a fluent API compared with a pipeline API?

A fluent API is a class with methods that return `this`, so you chain calls on one object. A pipeline API is a set of functions that take data and return data, and you join them with `pipe` or an array. The fluent style is pleasant when there is one main object that changes as you go. The pipeline style is better when each step is independent and you want to reuse or reorder steps. Both can be built on the same underlying functions.

## 145: How does tree-shaking favor function modules over classes?

Bundlers can remove unused exports when the code is in ES modules with simple, side-effect-free functions. A class is one object, so its methods are attached to the class even if you call only one of them, and the bundler often cannot remove the unused ones. Modules with named functions let the bundler drop the unused code. This is one reason many libraries export functions instead of classes. Marking packages with `"sideEffects": false` helps tree-shaking too.

## 146: What is the interpreter pattern, and how does it look in a functional style?

The interpreter pattern represents a small language as a tree of objects, with each node class implementing an `evaluate` method. In functional style, the tree is a plain data structure, and an `evaluate` function uses pattern matching or a `switch` on the node type to compute the result. The functional version is shorter and easier to test with plain data, while the class version spreads each rule into its own class.

```javascript
// Tree as plain data
const expr = { op: "add", left: 2, right: { op: "mul", left: 3, right: 4 } };

const evaluate = (node) => {
  if (typeof node === "number") return node;
  switch (node.op) {
    case "add":
      return evaluate(node.left) + evaluate(node.right);
    case "mul":
      return evaluate(node.left) * evaluate(node.right);
    default:
      throw new Error(`Unknown op: ${node.op}`);
  }
};

console.log(evaluate(expr)); // 14
```

## 147: How does the visitor pattern compare with pattern matching?

The visitor pattern adds a new operation to a set of classes without changing the classes. Each class has an `accept` method that calls the right method on the visitor. Pattern matching in functional languages does the same job with one function that branches on the type. JavaScript has no built-in pattern matching yet, so a `switch` on a tag, as in a discriminated union, is the usual replacement. The visitor is still useful when the classes are fixed and you want to add many operations.

## 148: How do you measure whether a functional or OO refactor helped?

Pick measures before the change. Common ones are the number of tests that need mocks, the time to write a new test, the number of bugs in the area after release, the time to add a small feature, and the size of the change set for a typical task. You can also use tools such as dependency graphs and complexity reports to see coupling. Compare the numbers over a few months, because short-term results can be misleading.

## 149: How would you explain the trade-offs between functional and OO styles to a junior developer?

Start with the problem. Objects are good for things that have a life of their own and need to protect their data, such as a user session or a file handle. Functions are good for transformations, where you take input and produce output without side effects. Show a small example of each, and then a case where mixing them makes sense. Stress that the goal is code that is easy to read, test, and change, and that both styles can get there.

## 150: What would you choose for a new JavaScript project today, and why?

For most web apps, I would use modules with plain data and pure functions for the logic, and a small number of classes or stores for things that have lifecycle, such as a database client or a UI component. TypeScript types cover both styles, and I would keep side effects in a thin layer at the edges. I would use immutable updates for shared state, with a helper such as Immer where it saves effort. I would choose the simplest structure that the team understands, and I would revisit the choice when the code grows.
