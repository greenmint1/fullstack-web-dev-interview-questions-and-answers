# Ruby Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about the Ruby language: 50 easy, 50 moderate and 50 advanced. The answers target Ruby 4.0, the current stable release line, and call out features that are experimental or that arrived in an earlier version. Rails is out of scope here, and it has its own file.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Ruby?](#1-what-is-ruby)
- [2: How do you run a Ruby script?](#2-how-do-you-run-a-ruby-script)
- [3: How do you start an interactive Ruby session?](#3-how-do-you-start-an-interactive-ruby-session)
- [4: Is everything in Ruby an object?](#4-is-everything-in-ruby-an-object)
- [5: What are the different variable scopes in Ruby?](#5-what-are-the-different-variable-scopes-in-ruby)
- [6: Which values are falsy in Ruby?](#6-which-values-are-falsy-in-ruby)
- [7: What is the difference between a symbol and a string?](#7-what-is-the-difference-between-a-symbol-and-a-string)
- [8: How does string interpolation work?](#8-how-does-string-interpolation-work)
- [9: How do you define and call a method?](#9-how-do-you-define-and-call-a-method)
- [10: What do the ? and ! suffixes mean on method names?](#10-what-do-the--and--suffixes-mean-on-method-names)
- [11: What is the difference between an array and a hash?](#11-what-is-the-difference-between-an-array-and-a-hash)
- [12: How do you write a hash with symbol keys?](#12-how-do-you-write-a-hash-with-symbol-keys)
- [13: What is a block?](#13-what-is-a-block)
- [14: What does yield do?](#14-what-does-yield-do)
- [15: How do you iterate over a collection with an index?](#15-how-do-you-iterate-over-a-collection-with-an-index)
- [16: How do you define a class and create an object?](#16-how-do-you-define-a-class-and-create-an-object)
- [17: What do attr_reader, attr_writer and attr_accessor do?](#17-what-do-attr_reader-attr_writer-and-attr_accessor-do)
- [18: What does self refer to?](#18-what-does-self-refer-to)
- [19: What is the difference between a module and a class?](#19-what-is-the-difference-between-a-module-and-a-class)
- [20: What is the difference between include and extend?](#20-what-is-the-difference-between-include-and-extend)
- [21: What is a range and how does its end behave?](#21-what-is-a-range-and-how-does-its-end-behave)
- [22: What is the difference between puts, print and p?](#22-what-is-the-difference-between-puts-print-and-p)
- [23: How do you write an if, unless and ternary?](#23-how-do-you-write-an-if-unless-and-ternary)
- [24: How does case/when work?](#24-how-does-casewhen-work)
- [25: What loops does Ruby have?](#25-what-loops-does-ruby-have)
- [26: What is the difference between require and require_relative?](#26-what-is-the-difference-between-require-and-require_relative)
- [27: What is RubyGems and how do you install a gem?](#27-what-is-rubygems-and-how-do-you-install-a-gem)
- [28: What is a Gemfile and what does Bundler do?](#28-what-is-a-gemfile-and-what-does-bundler-do)
- [29: What is duck typing?](#29-what-is-duck-typing)
- [30: What does map(&:upcase) mean?](#30-what-does-mapupcase-mean)
- [31: What is the difference between == , eql? and equal?](#31-what-is-the-difference-between---eql-and-equal)
- [32: How do you freeze an object?](#32-how-do-you-freeze-an-object)
- [33: What are some common String methods?](#33-what-are-some-common-string-methods)
- [34: What does reduce or inject do?](#34-what-does-reduce-or-inject-do)
- [35: What do select, reject and find do?](#35-what-do-select-reject-and-find-do)
- [36: How do keyword arguments work?](#36-how-do-keyword-arguments-work)
- [37: What are default arguments?](#37-what-are-default-arguments)
- [38: What do the splat operators do?](#38-what-do-the-splat-operators-do)
- [39: What does ||= do?](#39-what-does--do)
- [40: How does multiple assignment work?](#40-how-does-multiple-assignment-work)
- [41: What is a heredoc?](#41-what-is-a-heredoc)
- [42: How do you write comments in Ruby?](#42-how-do-you-write-comments-in-ruby)
- [43: What does integer division return?](#43-what-does-integer-division-return)
- [44: What is the magic frozen_string_literal comment?](#44-what-is-the-magic-frozen_string_literal-comment)
- [45: How do you run code only when a file is the main program?](#45-how-do-you-run-code-only-when-a-file-is-the-main-program)
- [46: How do you read command line arguments and input?](#46-how-do-you-read-command-line-arguments-and-input)
- [47: What is the difference between << and +?](#47-what-is-the-difference-between--and-)
- [48: What are public, protected and private methods?](#48-what-are-public-protected-and-private-methods)
- [49: How do you convert between strings and numbers?](#49-how-do-you-convert-between-strings-and-numbers)
- [50: Why do Ruby version managers matter for day-to-day work?](#50-why-do-ruby-version-managers-matter-for-day-to-day-work)

### Moderate Questions (51-100)

- [51: What is the difference between a proc and a lambda?](#51-what-is-the-difference-between-a-proc-and-a-lambda)
- [52: How do you pass a method as a value?](#52-how-do-you-pass-a-method-as-a-value)
- [53: What is an Enumerator and how do you make one?](#53-what-is-an-enumerator-and-how-do-you-make-one)
- [54: What is lazy evaluation in Ruby?](#54-what-is-lazy-evaluation-in-ruby)
- [55: What is pattern matching with case and in?](#55-what-is-pattern-matching-with-case-and-in)
- [56: What does the pin operator do in pattern matching?](#56-what-does-the-pin-operator-do-in-pattern-matching)
- [57: What is a find pattern?](#57-what-is-a-find-pattern)
- [58: How do deconstruct and deconstruct_keys work?](#58-how-do-deconstruct-and-deconstruct_keys-work)
- [59: What is Data.define?](#59-what-is-datadefine)
- [60: How is Struct different from Data?](#60-how-is-struct-different-from-data)
- [61: What are refinements?](#61-what-are-refinements)
- [62: How does method_missing work?](#62-how-does-method_missing-work)
- [63: What is the difference between send and public_send?](#63-what-is-the-difference-between-send-and-public_send)
- [64: What does define_method do?](#64-what-does-define_method-do)
- [65: What is a singleton method?](#65-what-is-a-singleton-method)
- [66: What is the difference between prepend and include?](#66-what-is-the-difference-between-prepend-and-include)
- [67: How does Comparable work?](#67-how-does-comparable-work)
- [68: How do you make a custom class work with Enumerable?](#68-how-do-you-make-a-custom-class-work-with-enumerable)
- [69: How do you define and raise a custom exception?](#69-how-do-you-define-and-raise-a-custom-exception)
- [70: How do retry, ensure and else work in begin blocks?](#70-how-do-retry-ensure-and-else-work-in-begin-blocks)
- [71: How do you give a hash a default value?](#71-how-do-you-give-a-hash-a-default-value)
- [72: Which Enumerable methods do grouping and counting?](#72-which-enumerable-methods-do-grouping-and-counting)
- [73: What are the Ruby string encodings and how do you convert them?](#73-what-are-the-ruby-string-encodings-and-how-do-you-convert-them)
- [74: When should you use a symbol instead of a string?](#74-when-should-you-use-a-symbol-instead-of-a-string)
- [75: What is the difference between dup and clone?](#75-what-is-the-difference-between-dup-and-clone)
- [76: What must you define for objects to work as Hash keys?](#76-what-must-you-define-for-objects-to-work-as-hash-keys)
- [77: How do you make a deep copy of an object?](#77-how-do-you-make-a-deep-copy-of-an-object)
- [78: How does argument forwarding with ... work?](#78-how-does-argument-forwarding-with--work)
- [79: What are anonymous parameters for splats and blocks?](#79-what-are-anonymous-parameters-for-splats-and-blocks)
- [80: What is an endless method definition?](#80-what-is-an-endless-method-definition)
- [81: What is the it parameter in blocks?](#81-what-is-the-it-parameter-in-blocks)
- [82: What is the shorthand for hash values from local variables?](#82-what-is-the-shorthand-for-hash-values-from-local-variables)
- [83: What do then, tap and clamp do?](#83-what-do-then-tap-and-clamp-do)
- [84: How do threads work in Ruby?](#84-how-do-threads-work-in-ruby)
- [85: How do you protect shared data between threads?](#85-how-do-you-protect-shared-data-between-threads)
- [86: What is a Fiber?](#86-what-is-a-fiber)
- [87: What is a Ractor?](#87-what-is-a-ractor)
- [88: How does Ruby's garbage collector work?](#88-how-does-rubys-garbage-collector-work)
- [89: How do you turn on YJIT?](#89-how-do-you-turn-on-yjit)
- [90: How do you measure how long code takes?](#90-how-do-you-measure-how-long-code-takes)
- [91: Which testing libraries come with Ruby?](#91-which-testing-libraries-come-with-ruby)
- [92: What is RuboCop?](#92-what-is-rubocop)
- [93: How do you check a file for syntax errors?](#93-how-do-you-check-a-file-for-syntax-errors)
- [94: How do you inspect the call stack in Ruby?](#94-how-do-you-inspect-the-call-stack-in-ruby)
- [95: How do you debug code in Ruby?](#95-how-do-you-debug-code-in-ruby)
- [96: What is the difference between lexical scope and ancestors for constant lookup?](#96-what-is-the-difference-between-lexical-scope-and-ancestors-for-constant-lookup)
- [97: How does autoload work?](#97-how-does-autoload-work)
- [98: How do you delegate methods to an object?](#98-how-do-you-delegate-methods-to-an-object)
- [99: Why should <=> return nil for incomparable values?](#99-why-should--return-nil-for-incomparable-values)
- [100: What does the -@ and +@ string method do?](#100-what-does-the---and--string-method-do)

### Advanced Questions (101-150)

- [101: How does method lookup work in Ruby?](#101-how-does-method-lookup-work-in-ruby)
- [102: What is the singleton class and why does it matter?](#102-what-is-the-singleton-class-and-why-does-it-matter)
- [103: How does super behave with and without arguments?](#103-how-does-super-behave-with-and-without-arguments)
- [104: How does Ruby cache method lookups?](#104-how-does-ruby-cache-method-lookups)
- [105: How does YJIT work internally?](#105-how-does-yjit-work-internally)
- [106: What is ZJIT and how is it different from YJIT?](#106-what-is-zjit-and-how-is-it-different-from-yjit)
- [107: What is the GVL and what does it limit?](#107-what-is-the-gvl-and-what-does-it-limit)
- [108: How do Ractors avoid sharing mutable state?](#108-how-do-ractors-avoid-sharing-mutable-state)
- [109: What is Ruby Box in Ruby 4.0?](#109-what-is-ruby-box-in-ruby-40)
- [110: What is the Prism parser?](#110-what-is-the-prism-parser)
- [111: What are object shapes?](#111-what-are-object-shapes)
- [112: What are chilled strings?](#112-what-are-chilled-strings)
- [113: How do you find slow code in a Ruby app?](#113-how-do-you-find-slow-code-in-a-ruby-app)
- [114: What is a fiber scheduler?](#114-what-is-a-fiber-scheduler)
- [115: How are external enumerators implemented?](#115-how-are-external-enumerators-implemented)
- [116: When should you use BigDecimal or Rational instead of Float?](#116-when-should-you-use-bigdecimal-or-rational-instead-of-float)
- [117: How does lexical scoping interact with refinements?](#117-how-does-lexical-scoping-interact-with-refinements)
- [118: What is the cost of raising exceptions?](#118-what-is-the-cost-of-raising-exceptions)
- [119: Why is Marshal.load dangerous on untrusted data?](#119-why-is-marshalload-dangerous-on-untrusted-data)
- [120: Why should you avoid YAML.load on untrusted input?](#120-why-should-you-avoid-yamlload-on-untrusted-input)
- [121: What is a ReDoS attack and how do you limit it?](#121-what-is-a-redos-attack-and-how-do-you-limit-it)
- [122: How do you avoid command injection with system or backticks?](#122-how-do-you-avoid-command-injection-with-system-or-backticks)
- [123: How do you write a C extension for Ruby?](#123-how-do-you-write-a-c-extension-for-ruby)
- [124: How do instance_eval and class_eval differ from a plain block?](#124-how-do-instance_eval-and-class_eval-differ-from-a-plain-block)
- [125: What is the difference between UnboundMethod and Method?](#125-what-is-the-difference-between-unboundmethod-and-method)
- [126: How do you keep a Ruby API stable while you refactor its internals?](#126-how-do-you-keep-a-ruby-api-stable-while-you-refactor-its-internals)
- [127: How does Ruby decide between a method call and a local variable?](#127-how-does-ruby-decide-between-a-method-call-and-a-local-variable)
- [128: How do you design a plugin system with hooks?](#128-how-do-you-design-a-plugin-system-with-hooks)
- [129: How do you choose between threads, fibers, Ractors and processes?](#129-how-do-you-choose-between-threads-fibers-ractors-and-processes)
- [130: How do you make a memoized method safe in a threaded app?](#130-how-do-you-make-a-memoized-method-safe-in-a-threaded-app)
- [131: How do you reduce allocations in a hot loop?](#131-how-do-you-reduce-allocations-in-a-hot-loop)
- [132: What is the Hash implementation in MRI like?](#132-what-is-the-hash-implementation-in-mri-like)
- [133: What are the immediate values in MRI?](#133-what-are-the-immediate-values-in-mri)
- [134: Why do ObjectSpace and symbol creation matter for memory?](#134-why-do-objectspace-and-symbol-creation-matter-for-memory)
- [135: How do Mutex, Monitor and ConditionVariable differ?](#135-how-do-mutex-monitor-and-conditionvariable-differ)
- [136: What is the risk with Timeout.timeout?](#136-what-is-the-risk-with-timeouttimeout)
- [137: How do you handle signals for a graceful shutdown?](#137-how-do-you-handle-signals-for-a-graceful-shutdown)
- [138: What happens with fork and copy-on-write?](#138-what-happens-with-fork-and-copy-on-write)
- [139: How does Bundler pick gem versions?](#139-how-does-bundler-pick-gem-versions)
- [140: What should you know about native gems and Ruby versions?](#140-what-should-you-know-about-native-gems-and-ruby-versions)
- [141: How do you debug a slow request in a Ruby service?](#141-how-do-you-debug-a-slow-request-in-a-ruby-service)
- [142: How do you find a memory leak in a long-running Ruby process?](#142-how-do-you-find-a-memory-leak-in-a-long-running-ruby-process)
- [143: How do you safely evaluate untrusted Ruby code?](#143-how-do-you-safely-evaluate-untrusted-ruby-code)
- [144: What are RBS and Steep, and how do they fit in?](#144-what-are-rbs-and-steep-and-how-do-they-fit-in)
- [145: How do you check which Ruby version and features a running process has?](#145-how-do-you-check-which-ruby-version-and-features-a-running-process-has)
- [146: How do you find deprecated behavior before an upgrade?](#146-how-do-you-find-deprecated-behavior-before-an-upgrade)
- [147: How does Ruby's constant lookup change with autoload and reloading in long-running apps?](#147-how-does-rubys-constant-lookup-change-with-autoload-and-reloading-in-long-running-apps)
- [148: What is the difference between a Module and a Class at runtime?](#148-what-is-the-difference-between-a-module-and-a-class-at-runtime)
- [149: How can you see how Ruby compiles a snippet to bytecode?](#149-how-can-you-see-how-ruby-compiles-a-snippet-to-bytecode)
- [150: How would you design a high-throughput Ruby job processor?](#150-how-would-you-design-a-high-throughput-ruby-job-processor)

---

# Easy Questions (1-50)

## 1: What is Ruby?

Ruby is a general purpose, interpreted, dynamically typed language created by Yukihiro Matsumoto. It is known for readable syntax and for treating everything as an object. The reference implementation is called MRI (also written CRuby), and most people use it for web apps, scripting, automation and tooling.

## 2: How do you run a Ruby script?

Save the code in a file with a `.rb` extension and pass it to the `ruby` command. Ruby reads the file from top to bottom and runs each statement as it goes.

```ruby
# hello.rb
puts "Hello, world"
```

```bash
ruby hello.rb
```

## 3: How do you start an interactive Ruby session?

Run `irb` (Interactive Ruby) from the terminal. It ships with Ruby, so there is nothing to install. For a quick one-liner you can also run `ruby -e 'puts 1 + 1'`.

## 4: Is everything in Ruby an object?

Yes. Numbers, strings, `nil`, `true`, classes and even methods are objects. Every object has a class, and you can call methods on almost any value.

```ruby
42.class        # => Integer
nil.class       # => NilClass
42.respond_to?(:+)  # => true
```

## 5: What are the different variable scopes in Ruby?

Ruby uses a prefix on the name to show the scope. A plain name like `total` is a local variable, `@name` is an instance variable, `@@count` is a class variable, `$log` is a global variable, and a name starting with a capital letter like `MAX_SIZE` is a constant. Class variables are shared across a class hierarchy, so most code uses instance variables instead.

## 6: Which values are falsy in Ruby?

Only `nil` and `false` are falsy. Every other value is truthy, including `0`, `""` and empty arrays. This is different from JavaScript, where `0` and `""` are falsy.

```ruby
if 0
  puts "0 is truthy in Ruby"
end
```

## 7: What is the difference between a symbol and a string?

A symbol like `:status` is an immutable name that exists once in memory, while each string literal creates a new mutable object. Symbols are a good choice for hash keys and option names. Strings are the right choice for text you plan to change or display.

```ruby
:status.equal?(:status)      # => true
"status".equal?("status")    # => false (usually, without frozen literals)
```

## 8: How does string interpolation work?

Double-quoted strings evaluate code inside `#{}`. Single-quoted strings do not interpolate and keep backslash escapes mostly as written.

```ruby
name = "Ada"
puts "Hello, #{name}!"   # Hello, Ada!
puts 'Hello, #{name}!'   # Hello, #{name}!
```

## 9: How do you define and call a method?

Use the `def` keyword and `end`. Ruby returns the value of the last expression, so the `return` keyword is optional. Parentheses around arguments are optional in most cases.

```ruby
def add(a, b)
  a + b
end

add(2, 3)   # => 5
add 2, 3    # => 5
```

## 10: What do the ? and ! suffixes mean on method names?

By convention, a `?` suffix marks a method that returns a boolean, like `empty?`. A `!` suffix marks a method that changes the receiver in place or is more dangerous than its non-bang version, like `upcase!` compared to `upcase`. The suffixes are naming conventions, not special syntax.

## 11: What is the difference between an array and a hash?

An array is an ordered list indexed by integers, and a hash is a collection of key and value pairs. Hashes keep insertion order, so iterating over them yields the pairs in the order you added them.

```ruby
colors = ["red", "green"]
colors[0]        # => "red"

ages = { "Ada" => 36, "Linus" => 54 }
ages["Ada"]      # => 36
```

## 12: How do you write a hash with symbol keys?

Use the `key: value` shorthand. It is the same as writing `:key => value`, and it is the style most Ruby code uses today.

```ruby
user = { name: "Ada", role: :admin }
user[:name]   # => "Ada"
```

## 13: What is a block?

A block is a chunk of code passed to a method, written with `{ ... }` or `do ... end`. Many built-in methods like `each` and `map` take a block. The braces and `do/end` forms do the same thing, but braces bind more tightly to the method call, so `do/end` is common for multi-line blocks.

```ruby
[1, 2, 3].each { |n| puts n }

[1, 2, 3].each do |n|
  puts n * 10
end
```

## 14: What does yield do?

`yield` runs the block that was passed to the current method. Use `block_given?` to check whether a block was passed before you call `yield`, so the method does not crash when it is called without one.

```ruby
def twice
  return "no block" unless block_given?

  yield
  yield
end

twice { puts "hi" }
```

## 15: How do you iterate over a collection with an index?

Use `each_with_index` to get the element and its position together. You can also use `each.with_index(1)` to start the count at 1.

```ruby
%w[apple pear].each_with_index do |fruit, i|
  puts "#{i}: #{fruit}"
end

%w[apple pear].each.with_index(1) do |fruit, i|
  puts "#{i}. #{fruit}"
end
```

## 16: How do you define a class and create an object?

Use the `class` keyword and define `initialize` for setup. Call `new` on the class to create an instance. Ruby calls `initialize` automatically after allocating the object.

```ruby
class Dog
  def initialize(name)
    @name = name
  end

  def bark
    "#{@name} says woof"
  end
end

Dog.new("Rex").bark   # => "Rex says woof"
```

## 17: What do attr_reader, attr_writer and attr_accessor do?

They generate getter and setter methods for instance variables. `attr_reader :name` creates a reader, `attr_writer :name` creates a writer, and `attr_accessor :name` creates both. They save you from writing the same boilerplate by hand.

```ruby
class Person
  attr_accessor :name
end

p1 = Person.new
p1.name = "Grace"
p1.name   # => "Grace"
```

## 18: What does self refer to?

`self` is the object that is currently running the code. Inside an instance method it is the instance, and inside a class body or a class method it is the class itself. Using `self.` with a setter is required, because `name = "x"` inside a method creates a local variable instead of calling the setter.

## 19: What is the difference between a module and a class?

A class can create instances and supports inheritance from one parent class. A module cannot create instances. It groups methods and constants, and you mix it into classes with `include` or `extend`.

```ruby
module Greetable
  def greet
    "Hi from #{self.class}"
  end
end

class Robot
  include Greetable
end

Robot.new.greet   # => "Hi from Robot"
```

## 20: What is the difference between include and extend?

`include` adds a module's methods as instance methods of the class. `extend` adds them as class-level methods on a single object or class. Use `include` for behavior that instances need, and `extend` for helpers that belong to the class itself.

## 21: What is a range and how does its end behave?

A range like `1..5` includes both ends, and `1...5` excludes the last value. Ranges work with `each`, `to_a`, `include?` and `step`.

```ruby
(1..5).to_a    # => [1, 2, 3, 4, 5]
(1...5).to_a   # => [1, 2, 3, 4]
(1..10).step(3).to_a   # => [1, 4, 7, 10]
```

## 22: What is the difference between puts, print and p?

`puts` prints the value and adds a newline. `print` prints without a newline. `p` prints the `inspect` form of the value, which is useful for debugging, and it returns the value it was given.

```ruby
puts "a"        # a
print "b"       # b (no newline)
p "c"           # "c"
```

## 23: How do you write an if, unless and ternary?

`if` runs the block when the condition is truthy, and `unless` runs it when the condition is falsy. Ruby also allows a short modifier form at the end of a line. The ternary `condition ? a : b` returns one of two values.

```ruby
age = 20
puts "adult" if age >= 18
puts "minor" unless age >= 18
status = age >= 18 ? "adult" : "minor"
```

## 24: How does case/when work?

`case` compares a value against each `when` clause using `===`. This lets you match classes, ranges, regular expressions and lambdas, not only literal values.

```ruby
def describe(value)
  case value
  when Integer then "an integer"
  when 1..10   then "a small number"
  when /^a/    then "a string starting with a"
  else "something else"
  end
end
```

## 25: What loops does Ruby have?

The most common loops are `each`, `times`, `while` and `until`. Idiomatic Ruby uses iterators like `each` and `times` more often than `while`. `loop do ... end` runs forever until you use `break`.

```ruby
3.times { |i| puts i }

n = 0
while n < 3
  n += 1
end
```

## 26: What is the difference between require and require_relative?

`require` loads a library by name from the load path, which includes the standard library and installed gems. `require_relative` loads a file by a path relative to the current file, which is how you load your own code. Both load a file only once per process.

```ruby
require "json"                 # standard library
require_relative "lib/parser"  # file next to this one
```

## 27: What is RubyGems and how do you install a gem?

RubyGems is Ruby's package manager. Each package is called a gem, and you install one with `gem install`. Most projects list their gems in a `Gemfile` and install them with Bundler.

```bash
gem install rake
bundle install
```

## 28: What is a Gemfile and what does Bundler do?

A `Gemfile` lists the gems a project needs and the version rules for each. Bundler resolves those rules, writes the exact versions it picked into `Gemfile.lock`, and makes sure only those versions load. Commit the lock file for apps so every machine uses the same versions.

```ruby
# Gemfile
source "https://rubygems.org"

gem "rake", "~> 13.0"
gem "minitest", group: :test
```

## 29: What is duck typing?

Duck typing means Ruby cares about what an object can do, not what class it is. If an object responds to the methods the code calls, it works, whatever its class. You can check this with `respond_to?`, but most Ruby code just calls the method and trusts it.

```ruby
def announce(thing)
  puts thing.to_s
end

announce(42)
announce(:ready)
```

## 30: What does map(&:upcase) mean?

The `&` operator converts a symbol into a proc by calling `Symbol#to_proc`. `&:upcase` is the same as `{ |s| s.upcase }`. It is a short and common way to call one method on every element.

```ruby
%w[ruby rails].map(&:upcase)   # => ["RUBY", "RAILS"]
```

## 31: What is the difference between == , eql? and equal?

`==` checks whether two values are equal and can allow type conversion for some numbers. `eql?` also checks the class, so `1.eql?(1.0)` is false. `equal?` checks whether both names point to the same object in memory.

```ruby
1 == 1.0        # => true
1.eql?(1.0)     # => false
"a".equal?("a") # => false
```

## 32: How do you freeze an object?

Calling `freeze` makes an object read-only, so changing it raises a `FrozenError`. Freezing is shallow, which means the object's own state is locked but objects it refers to can still change. Constants are not frozen automatically, so freezing them is a common practice.

```ruby
GREETING = "hello".freeze
GREETING << "!"   # raises FrozenError
```

## 33: What are some common String methods?

Strings have many built-in methods. `strip` removes surrounding whitespace, `split` breaks a string into an array, `sub` and `gsub` replace text, and `include?` checks for a substring. Methods that end in `!` change the string in place.

```ruby
"  hi there  ".strip              # => "hi there"
"a,b,c".split(",")                # => ["a", "b", "c"]
"cat hat".gsub("at", "og")        # => "cog hog"
```

## 34: What does reduce or inject do?

`reduce` (also called `inject`) combines all elements into one value by applying a block to an accumulator and each element. You can give it a starting value and a symbol for the operation.

```ruby
[1, 2, 3, 4].reduce(0) { |sum, n| sum + n }   # => 10
[1, 2, 3, 4].reduce(:*)                        # => 24
```

## 35: What do select, reject and find do?

`select` returns the elements where the block is truthy, `reject` returns the ones where it is falsy, and `find` returns the first element that matches. These methods come from the `Enumerable` module, so most collections support them.

```ruby
nums = [1, 2, 3, 4, 5, 6]
nums.select(&:even?)   # => [2, 4, 6]
nums.reject(&:even?)   # => [1, 3, 5]
nums.find { |n| n > 3 } # => 4
```

## 36: How do keyword arguments work?

Keyword arguments are passed by name, so callers do not need to remember the order. A name followed by a colon without a default is required. Ruby raises an `ArgumentError` when a required keyword is missing or an unknown one is passed.

```ruby
def greet(name:, greeting: "Hello")
  "#{greeting}, #{name}"
end

greet(name: "Ada")                    # => "Hello, Ada"
greet(greeting: "Hi", name: "Linus")  # => "Hi, Linus"
```

## 37: What are default arguments?

A positional parameter can have a default value, which is used when the caller does not pass that argument. Defaults are evaluated each time the method is called, so you can use other arguments or method calls in them.

```ruby
def repeat(text, times = 2)
  text * times
end

repeat("ha")      # => "haha"
repeat("ha", 3)   # => "hahaha"
```

## 38: What do the splat operators do?

A single `*` collects extra positional arguments into an array, and `**` collects extra keyword arguments into a hash. The same operators spread an array or hash into a method call. They are useful for wrapper methods that pass arguments along.

```ruby
def log(level, *messages, **meta)
  puts "#{level}: #{messages.join(' ')} #{meta}"
end

log(:info, "started", "ok", user: "ada")
```

## 39: What does ||= do?

`a ||= b` assigns `b` to `a` only when `a` is `nil` or `false`. It is a common way to memoize a value or set a default. It does not evaluate the right side when `a` already has a truthy value.

```ruby
config = nil
config ||= { retries: 3 }
config   # => { retries: 3 }
```

## 40: How does multiple assignment work?

Ruby can assign several variables at once from an array. Use `*` on one name to collect the remaining values. The swap idiom `a, b = b, a` works without a temporary variable.

```ruby
first, second, *rest = [10, 20, 30, 40]
first   # => 10
rest    # => [30, 40]

a, b = 1, 2
a, b = b, a
```

## 41: What is a heredoc?

A heredoc is a multi-line string literal. `<<~TEXT` removes the common leading indentation, so you can indent the text to match your code. Use `<<-TEXT` if you want to keep the indentation, or quote the marker to disable interpolation.

```ruby
message = <<~TEXT
  Dear #{"Ada"},
    Thanks for signing up.
TEXT

puts message
```

## 42: How do you write comments in Ruby?

A `#` starts a comment that runs to the end of the line. For a block of commented text, `=begin` and `=end` must each sit at the start of a line. Use `# frozen_string_literal: true` at the top of a file to change how string literals behave, which is a magic comment rather than a plain comment.

## 43: What does integer division return?

Dividing two integers with `/` rounds toward negative infinity and returns an integer, so `7 / 2` is `3`. Use `7.0 / 2` or `7.fdiv(2)` to get a float, and `7.divmod(2)` to get the quotient and remainder together.

```ruby
7 / 2          # => 3
7.0 / 2        # => 3.5
7.fdiv(2)      # => 3.5
7.divmod(2)    # => [3, 1]
```

## 44: What is the magic frozen_string_literal comment?

Putting `# frozen_string_literal: true` at the top of a file makes every string literal in that file frozen. This avoids allocating a new string each time the literal is evaluated. If the code later tries to change a literal, Ruby raises a `FrozenError`, so the comment also catches accidental mutation.

```ruby
# frozen_string_literal: true

s = "hello"
s.frozen?   # => true
```

## 45: How do you run code only when a file is the main program?

Compare `__FILE__` with `$0`, which holds the name of the script that was started. The block runs when you call the file directly, and it does not run when another file loads it with `require`.

```ruby
def main
  puts "running directly"
end

main if __FILE__ == $0
```

## 46: How do you read command line arguments and input?

`ARGV` is an array of the arguments passed to the script. `gets` reads one line from standard input and returns `nil` at the end of input. Use `$stdin.each_line` to process a stream line by line.

```ruby
name = ARGV[0] || "world"
puts "Hello, #{name}"

line = gets
puts line.chomp if line
```

## 47: What is the difference between << and +?

`<<` changes the receiver in place by appending to it, while `+` builds and returns a new string. Use `<<` in a loop to avoid creating many temporary strings. Be careful with `<<` on a frozen string, because it raises a `FrozenError`.

```ruby
s = +"ab"    # unary plus returns an unfrozen copy
s << "cd"    # s is now "abcd"
t = s + "!"  # t is "abcd!", s is unchanged
```

## 48: What are public, protected and private methods?

Public methods can be called from anywhere. Private methods can only be called without an explicit receiver, though since Ruby 2.7 you can call a private setter with `self.`. Protected methods can be called with an explicit receiver, but only from instances of the same class or its subclasses.

```ruby
class Account
  def balance
    secret + 0
  end

  private

  def secret
    100
  end
end

Account.new.balance   # => 100
Account.new.secret    # raises NoMethodError
```

## 49: How do you convert between strings and numbers?

Use `to_i`, `to_f` and `to_s` for lenient conversions. `"12abc".to_i` returns `12`, and `"abc".to_i` returns `0`. Use `Integer()` and `Float()` when you want strict conversion that raises `ArgumentError` for bad input.

```ruby
"12abc".to_i          # => 12
Integer("42")         # => 42
Integer("4x2") rescue puts "bad number"
Float("3.5")          # => 3.5
```

## 50: Why do Ruby version managers matter for day-to-day work?

Tools like `rbenv`, `asdf` and `mise` install several Ruby versions side by side and switch between them per project folder. Gems are installed per Ruby version, so a gem installed for Ruby 3.3 is not available under Ruby 4.0. Check the active version with `ruby -v` or the `RUBY_VERSION` constant.

```ruby
puts RUBY_VERSION
```

# Moderate Questions (51-100)

## 51: What is the difference between a proc and a lambda?

Both are closures that capture the variables around them. A lambda checks its argument count strictly and returns from itself with `return`. A proc is lenient about arguments, filling missing ones with `nil`, and a `return` inside a proc returns from the method where it was defined.

```ruby
l = ->(a, b) { a + b }
p = proc { |a, b| [a, b] }

p.call(1)        # => [1, nil]
l.call(1)        # raises ArgumentError
```

## 52: How do you pass a method as a value?

`method(:name)` returns a `Method` object that you can call, pass to `map` with `&`, or store in a variable. Use `unbind` to get an `UnboundMethod` that you can bind to another object later.

```ruby
def double(n) = n * 2

[1, 2, 3].map(&method(:double))   # => [2, 4, 6]
m = method(:double)
m.arity                           # => 1
```

## 53: What is an Enumerator and how do you make one?

An enumerator is an object that yields values one at a time. Most iteration methods return an enumerator when you call them without a block. You can also build one with `Enumerator.new` and call `yield` inside it.

```ruby
fib = Enumerator.new do |y|
  a, b = 0, 1
  loop do
    y << a
    a, b = b, a + b
  end
end

fib.take(8)   # => [0, 1, 1, 2, 3, 5, 8, 13]
```

## 54: What is lazy evaluation in Ruby?

`lazy` wraps an enumerable so that `map`, `select` and similar methods run only when the result is needed. This lets you work with infinite sequences. Call `first(n)` or `to_a` to force the pipeline to run.

```ruby
(1..Float::INFINITY).lazy
  .map { |n| n * n }
  .select(&:even?)
  .first(3)
# => [4, 16, 36]
```

## 55: What is pattern matching with case and in?

The `case/in` form compares a value against structural patterns. It can match arrays, hashes, classes and literal values, and it can bind variables in the same step. If no pattern matches and there is no `else`, Ruby raises `NoMatchingPatternError`.

```ruby
config = { host: "localhost", port: 8080 }

case config
in { host: String => host, port: Integer => port }
  puts "connect to #{host}:#{port}"
end
```

## 56: What does the pin operator do in pattern matching?

Without a pin, a name in a pattern is a new variable that overwrites any existing value. Putting `^` in front of a name makes the pattern compare against the current value of that variable instead.

```ruby
expected = 200
response = { status: 200 }

case response
in { status: ^expected } then puts "matched the expected status"
end
```

## 57: What is a find pattern?

A find pattern like `[*, x, *]` searches an array for a sub-sequence that matches, with splats on both ends. It is useful when you only care about one piece of a list. Use the splat names to capture what appears before and after the match.

```ruby
case [1, 42, 7]
in [*before, 42, *after]
  puts "before: #{before}, after: #{after}"
end
```

## 58: How do deconstruct and deconstruct_keys work?

Pattern matching calls `deconstruct` on objects in array patterns and `deconstruct_keys` on objects in hash patterns. Define these methods in your class to let it take part in pattern matching. Many built-in types and `Struct` and `Data` already provide them.

```ruby
class Point
  attr_reader :x, :y

  def initialize(x, y)
    @x, @y = x, y
  end

  def deconstruct_keys(_keys) = { x: x, y: y }
end

case Point.new(0, 5)
in { x: 0, y: } then puts "on the y axis at #{y}"
end
```

## 59: What is Data.define?

`Data.define` (added in Ruby 3.2) creates an immutable value class with named members. Instances are frozen, you create them with keyword or positional arguments, and `with` returns a copy with some fields changed. Use it for value objects where you do not want setters.

```ruby
Money = Data.define(:amount, :currency)

price = Money.new(amount: 10, currency: "USD")
discounted = price.with(amount: 8)
discounted.amount   # => 8
price.frozen?       # => true
```

## 60: How is Struct different from Data?

`Struct` creates a class with accessors and, by default, setters, so instances are mutable. `Data` creates read-only values. Use `keyword_init: true` on a `Struct` when you want to build it from keyword arguments.

```ruby
Pair = Struct.new(:left, :right, keyword_init: true)
pair = Pair.new(left: 1, right: 2)
pair.left = 5   # allowed, Struct is mutable
```

## 61: What are refinements?

Refinements let you change a class's methods inside a limited scope. You declare them with `refine` inside a module and turn them on with `using` in a file or module. Unlike monkey patching, they do not affect other code that does not call `using`.

```ruby
module ShoutyString
  refine String do
    def shout = upcase + "!"
  end
end

using ShoutyString
"hello".shout   # => "HELLO!"
```

## 62: How does method_missing work?

When you call a method that does not exist, Ruby calls `method_missing` with the name and arguments. Override it to handle dynamic calls, and also override `respond_to_missing?` so that `respond_to?` gives the right answer. Call `super` for names you do not handle so Ruby still raises `NoMethodError`.

```ruby
class Settings
  def initialize
    @data = { theme: "dark" }
  end

  def method_missing(name, *args)
    return @data[name] if @data.key?(name)

    super
  end

  def respond_to_missing?(name, include_private = false)
    @data.key?(name) || super
  end
end

Settings.new.theme   # => "dark"
```

## 63: What is the difference between send and public_send?

`send` calls a method even when it is private, which bypasses visibility checks. `public_send` only calls public methods and raises `NoMethodError` otherwise. Use `public_send` when the method name comes from untrusted input.

```ruby
class Vault
  private def secret = "hidden"
end

Vault.new.send(:secret)        # => "hidden"
Vault.new.public_send(:secret) # raises NoMethodError
```

## 64: What does define_method do?

`define_method` creates an instance method from a block at runtime. It is useful when you generate many similar methods in a loop. The block runs with the same closure rules as any block, so it can use local variables from where it was defined.

```ruby
class Status
  %w[active paused].each do |state|
    define_method("#{state}?") { @state == state }
  end

  def initialize(state)
    @state = state
  end
end

Status.new("active").active?   # => true
```

## 65: What is a singleton method?

A singleton method exists on one object only. You can define one with `def obj.name` or inside `class << obj`. Class methods are singleton methods on the class object, which is why `class << self` is a common way to group them.

```ruby
class Logger
  class << self
    def level = :info
  end
end

Logger.level   # => :info
```

## 66: What is the difference between prepend and include?

Both mix a module into a class, but `include` places the module after the class in the method lookup chain, while `prepend` places it before the class. A prepended module can wrap the class's method and call `super` to reach the original. You can see the order with `Class#ancestors`.

```ruby
module Loud
  def speak = super.upcase
end

class Dog
  def speak = "woof"
  prepend Loud
end

Dog.new.speak        # => "WOOF"
Dog.ancestors.first(3)  # => [Loud, Dog, Object]
```

## 67: How does Comparable work?

Define `<=>` in your class and include `Comparable`. You then get `<`, `<=`, `==`, `>`, `>=`, `between?` and `clamp` for free. The `<=>` method should return -1, 0, 1, or `nil` when the values cannot be compared.

```ruby
class Version
  include Comparable
  attr_reader :major

  def initialize(major)
    @major = major
  end
  def <=>(other) = major <=> other.major
end

Version.new(2) > Version.new(1)   # => true
```

## 68: How do you make a custom class work with Enumerable?

Define `each` in your class, yield each element, and include `Enumerable`. You then get `map`, `select`, `sort_by`, `first` and many other methods. Return an enumerator from `each` when no block is given so callers can chain calls.

```ruby
class Playlist
  include Enumerable

  def initialize(*songs)
    @songs = songs
  end

  def each(&block)
    return enum_for(:each) unless block

    @songs.each(&block)
    self
  end
end

Playlist.new("a", "bb").map(&:length)   # => [1, 2]
```

## 69: How do you define and raise a custom exception?

Create a class that inherits from `StandardError` (not `Exception`), so generic `rescue` clauses catch it. Raise it with `raise` and a message. Use `e.cause` to see the exception that was being handled when the new one was raised.

```ruby
class PaymentError < StandardError; end

begin
  begin
    Integer("x")
  rescue ArgumentError
    raise PaymentError, "could not parse amount"
  end
rescue PaymentError => e
  puts e.message        # could not parse amount
  puts e.cause.class    # ArgumentError
end
```

## 70: How do retry, ensure and else work in begin blocks?

`retry` runs the `begin` block again, which is useful for transient errors. `ensure` always runs, whether or not an error happened, so use it to close files or release locks. `else` runs only when no exception was raised.

```ruby
attempts = 0
begin
  attempts += 1
  raise IOError, "flaky" if attempts < 3
  puts "succeeded after #{attempts}"
rescue IOError
  retry
ensure
  puts "cleanup done"
end
```

## 71: How do you give a hash a default value?

Pass a default to `Hash.new`, like `Hash.new(0)`, for counters. Pass a block to build the default for each missing key, like `Hash.new { |h, k| h[k] = [] }`. The block form stores the new value, so the key exists afterward.

```ruby
counts = Hash.new(0)
%w[a b a].each { |w| counts[w] += 1 }
counts   # => {"a" => 2, "b" => 1}

groups = Hash.new { |h, k| h[k] = [] }
groups[:admins] << "ada"
```

## 72: Which Enumerable methods do grouping and counting?

`group_by` builds a hash of arrays keyed by the block's result, `tally` counts how often each element appears, and `each_slice` and `each_cons` split a collection into groups. `filter_map` maps and filters in a single pass, dropping `nil` and `false` results.

```ruby
%w[ant bee cat ape].group_by { |w| w[0] }
# => {"a" => ["ant", "ape"], "b" => ["bee"], "c" => ["cat"]}

%w[x y x].tally                       # => {"x" => 2, "y" => 1}
[1, 2, 3, 4].each_slice(2).to_a       # => [[1, 2], [3, 4]]
[1, 2, 3, 4].filter_map { |n| n * 10 if n.even? }  # => [20, 40]
```

## 73: What are the Ruby string encodings and how do you convert them?

Source files default to UTF-8. Every string carries an encoding, and `encoding` shows it. Use `encode` to convert to another encoding, which can raise an error for characters that do not fit. Use `force_encoding` only when you know the bytes are already in that encoding, because it changes the label without converting the data.

```ruby
s = "café"
s.encoding                         # => #<Encoding:UTF-8>
s.encode("ISO-8859-1").bytesize    # => 4
s.bytesize                         # => 5
```

## 74: When should you use a symbol instead of a string?

Use symbols for fixed names such as hash keys, method names and option flags, because they are compared by identity and are cheap to reuse. Use strings for data that comes from users or files, since symbols created from untrusted input can grow the symbol table. Converting input with `to_sym` should be limited to known values.

## 75: What is the difference between dup and clone?

Both create a shallow copy of an object. `dup` copies the instance variables but not the singleton methods and not the frozen state. `clone` keeps the singleton methods and the frozen state unless you pass `freeze: false`.

```ruby
s = "hi".freeze
s.dup.frozen?                 # => false
s.clone.frozen?               # => true
s.clone(freeze: false).frozen?  # => false
```

## 76: What must you define for objects to work as Hash keys?

Override `eql?` and `hash` together. Hashes use `hash` to find a bucket and `eql?` to confirm a match. If two objects are `eql?` but have different `hash` values, lookups will miss them.

```ruby
class Coord
  attr_reader :x, :y

  def initialize(x, y)
    @x = x
    @y = y
  end
  def eql?(other) = other.is_a?(Coord) && x == other.x && y == other.y
  def hash = [x, y].hash
end

seen = { Coord.new(1, 2) => "found" }
seen[Coord.new(1, 2)]   # => "found"
```

## 77: How do you make a deep copy of an object?

Ruby has no built-in deep copy. A common trick is `Marshal.load(Marshal.dump(obj))`, which serializes and rebuilds the object graph. It fails for objects that cannot be marshaled, such as procs and IO handles, and it should never be used on untrusted data.

```ruby
original = { tags: ["a", "b"] }
copy = Marshal.load(Marshal.dump(original))
copy[:tags] << "c"
original[:tags]   # => ["a", "b"]
```

## 78: How does argument forwarding with ... work?

The `...` parameter forwards all positional arguments, keyword arguments and the block to another method. It is shorter than listing `*args, **kwargs, &block` and avoids mistakes when you pass them along.

```ruby
def log(message, level: :info)
  puts "[#{level}] #{message}"
end

def notify(...)
  log(...)
end

notify("deploy done", level: :warn)
```

## 79: What are anonymous parameters for splats and blocks?

Ruby 3.2 lets you write `*` and `**` in a method signature without a name and pass them on with a bare `*` or `**`. Ruby 3.1 added anonymous block forwarding with `&`. These forms keep forwarding code short when you do not need to read the arguments.

```ruby
def wrapper(*, **, &)
  target(*, **, &)
end

def target(*args, **opts, &blk) = blk.call(args, opts)

wrapper(1, 2, flag: true) { |a, o| [a, o] }
```

## 80: What is an endless method definition?

Since Ruby 3.0 you can write a method's body after `=` when it is a single expression. This is handy for short helper methods and predicates. Keep it for one-liners, because long endless methods are harder to read.

```ruby
def square(x) = x * x
def adult? = age >= 18
```

## 81: What is the it parameter in blocks?

Ruby 3.4 added `it` as an implicit name for the single parameter of a block, so `[1, 2].map { it * 2 }` works without naming the argument. Before that, the numbered parameter `_1` did the same job. Use `it` only when the block has one parameter, since the meaning gets unclear with several.

```ruby
[1, 2, 3].map { it * 2 }     # => [2, 4, 6]
[1, 2, 3].map { _1 * 2 }     # => [2, 4, 6]
```

## 82: What is the shorthand for hash values from local variables?

If a local variable has the same name as a hash key, Ruby 3.1 lets you write the key alone. This is the hash form of `{ x: x, y: y }` written as `{ x:, y: }`. It is common when building a hash from method arguments.

```ruby
def point(x, y) = { x:, y: }

point(1, 2)   # => {x: 1, y: 2}
```

## 83: What do then, tap and clamp do?

`then` (also called `yield_self`) passes an object into a block and returns the block's result, which helps with chaining. `tap` passes the object into a block and returns the object itself, which is useful for side effects like logging. `clamp` limits a value to a range.

```ruby
5.then { it + 1 }        # => 6
[3, 1].tap { |a| a.sort! } # => [1, 3]
15.clamp(1, 10)          # => 10
```

## 84: How do threads work in Ruby?

`Thread.new` starts a thread that runs a block concurrently. MRI uses a global VM lock (the GVL), so only one thread runs Ruby code at a time, although threads are useful for I/O waiting. Call `join` to wait for a thread to finish, and use `value` to get its result.

```ruby
threads = 3.times.map { |i| Thread.new { i * 10 } }
threads.map(&:value)   # => [0, 10, 20]
```

## 85: How do you protect shared data between threads?

Use a `Mutex` and call `synchronize` around code that reads or writes the shared state. A `Queue` is a thread-safe way to pass work between threads without sharing state directly. Avoid sharing mutable objects without a lock.

```ruby
lock = Mutex.new
total = 0

5.times.map do
  Thread.new { 100.times { lock.synchronize { total += 1 } } }
end.each(&:join)

total   # => 500
```

## 86: What is a Fiber?

A fiber is a lightweight unit of control that you start and pause by hand. `Fiber.new` wraps a block, `resume` runs it until it calls `Fiber.yield`, and the next `resume` continues from that point. Enumerators use fibers internally when you call `next`.

```ruby
f = Fiber.new do
  Fiber.yield 1
  Fiber.yield 2
  3
end

f.resume   # => 1
f.resume   # => 2
f.resume   # => 3
```

## 87: What is a Ractor?

A Ractor is an actor-like abstraction that runs code in parallel without a shared GVL. Ractors do not share mutable objects. Values passed between them are copied or moved, and objects you want to share must be frozen or made shareable with `Ractor.make_shareable`. The feature is still marked experimental, so check the warnings your version prints.

## 88: How does Ruby's garbage collector work?

MRI uses a generational mark and sweep collector. Most objects die young, so the GC scans recently created objects often and older ones less often. You can read statistics with `GC.stat` and force a run with `GC.start`, though you rarely need to call them in production code.

```ruby
GC.start
GC.stat(:count)   # number of GC runs so far
```

## 89: How do you turn on YJIT?

YJIT is a just-in-time compiler built into MRI. Enable it with the `--yjit` flag or the `RUBY_YJIT_ENABLE=1` environment variable. It speeds up many workloads but uses extra memory for generated machine code.

```bash
ruby --yjit app.rb
RUBY_YJIT_ENABLE=1 ruby app.rb
```

## 90: How do you measure how long code takes?

Use the `Benchmark` module from the standard library. `Benchmark.realtime` returns elapsed seconds for a block, and `Benchmark.bm` prints a table for several labeled runs. Measure with realistic input and repeat runs, because one timing is noisy.

```ruby
require "benchmark"

seconds = Benchmark.realtime { 1_000_000.times { |i| i * 2 } }
puts "took #{seconds.round(3)}s"
```

## 91: Which testing libraries come with Ruby?

Ruby includes `Minitest` in the standard distribution as a bundled gem, so you can write tests with no extra install. RSpec is a popular third-party alternative with a different style. Both can run in CI and both work with Bundler.

```ruby
require "minitest/autorun"

class MathTest < Minitest::Test
  def test_addition
    assert_equal 4, 2 + 2
  end
end
```

## 92: What is RuboCop?

RuboCop is a popular linter and formatter for Ruby. It checks style, common bugs and complexity, and it can auto-correct many issues. Teams run it in CI so style discussions stay out of code review.

```bash
bundle exec rubocop -A
```

## 93: How do you check a file for syntax errors?

Run `ruby -c file.rb` to check syntax without running the program. It prints `Syntax OK` when the file parses. This is a quick check in editors and pre-commit hooks.

```bash
ruby -c app.rb   # Syntax OK
```

## 94: How do you inspect the call stack in Ruby?

`caller` returns the current stack as an array of strings, and an exception's `backtrace` gives the stack at the point it was raised. Use `caller_locations` for structured data with path, line and label. These help when you need to know where a call came from.

```ruby
def where_am_i
  caller_locations(1, 1).first.label
end

def outer = where_am_i
outer   # => "outer"
```

## 95: How do you debug code in Ruby?

Call `binding.irb` to pause and open an IRB session in the current scope. Ruby 3.1 and later include the `debug` gem, which you load with `require "debug"` and pause with `binding.break`. Remove the breakpoint calls before committing.

```ruby
require "debug"

def checkout(total)
  binding.break
  total * 1.1
end
```

## 96: What is the difference between lexical scope and ancestors for constant lookup?

Ruby first checks the lexical scope, which means the nested `module` and `class` blocks around the code. It then checks the ancestors of the innermost class. `Module.nesting` shows the lexical scope at a point in the code.

```ruby
module Outer
  LIMIT = 10

  class Inner
    def limit = LIMIT
    def scope = Module.nesting
  end
end

Outer::Inner.new.limit   # => 10
Outer::Inner.new.scope   # => [Outer::Inner, Outer]
```

## 97: How does autoload work?

`autoload` registers a constant name and the file that defines it. Ruby loads that file the first time the constant is used. It can speed up startup when a library has many rarely used pieces.

```ruby
autoload :PdfReport, "reports/pdf_report"

# The file loads only when PdfReport is first referenced.
```

## 98: How do you delegate methods to an object?

Use `Forwardable` from the standard library and call `def_delegators` to forward named methods to an instance variable. This is clearer than writing `method_missing` when you only need a few methods forwarded.

```ruby
require "forwardable"

class Inbox
  extend Forwardable
  def_delegators :@items, :size, :first, :<<

  def initialize = @items = []
end

q = Inbox.new
q << "job"
q.size   # => 1
```

## 99: Why should <=> return nil for incomparable values?

`sort` and `Comparable` rely on `<=>` returning -1, 0 or 1. Returning `nil` tells Ruby the two values cannot be ordered, and `sort` then raises an `ArgumentError`. Returning a fake value hides the problem and can produce a wrong order.

```ruby
1 <=> "a"   # => nil
[1, "a"].sort rescue puts "cannot compare"
```

## 100: What does the -@ and +@ string method do?

`+@` returns an unfrozen copy of a string, and `-@` returns a frozen, deduplicated copy. Ruby can reuse a single frozen copy for equal strings, which saves memory when many identical strings are stored. Use `-"text"` for values that repeat often, like keys in large data sets.

```ruby
a = -"status"
b = -"status"
a.equal?(b)   # => true
```

# Advanced Questions (101-150)

## 101: How does method lookup work in Ruby?

When you call a method, Ruby looks in the receiver's singleton class first, then in the modules mixed into that class, then in the class and its superclasses, and finally in `Object`, `Kernel` and `BasicObject`. Prepended modules come before the class itself. If nothing is found, Ruby calls `method_missing`.

```ruby
class A; def hi = "A"; end
class B < A; end

B.new.method(:hi).owner   # => A
B.ancestors.take(3)       # => [B, A, Object]
```

## 102: What is the singleton class and why does it matter?

Every object can have a hidden singleton class that holds methods defined only for that object. A class's singleton class holds its class methods, and singleton classes of classes form a chain that inherits from the superclass's singleton class. Understanding this chain explains why class methods are inherited and how `extend` works on one object.

```ruby
class Base
  def self.kind = "base"
end

class Child < Base; end

Child.kind                  # => "base"
Child.singleton_class.superclass   # => #<Class:Base>
```

## 103: How does super behave with and without arguments?

A bare `super` passes the same arguments and the same block that the current method received. `super()` with empty parentheses passes no arguments, and `super(a, b)` passes exactly what you list. Using a bare `super` inside a method that changed its arguments can send values the parent does not expect.

```ruby
class Parent
  def greet(name, punct: "!") = "hi #{name}#{punct}"
end

class Child < Parent
  def greet(name, punct: "?")
    name = name.capitalize
    super              # passes the updated name and punct
  end
end

Child.new.greet("ada")   # => "hi Ada?"
```

## 104: How does Ruby cache method lookups?

MRI keeps a global method cache and per-call-site inline caches. A call site remembers the class it last saw and the method it resolved, so repeated calls skip the full lookup. Defining or removing methods, or including modules, invalidates the relevant entries, so frequent monkey patching at runtime can slow down hot code.

## 105: How does YJIT work internally?

YJIT compiles Ruby bytecode to native machine code at runtime. It uses lazy basic block versioning: it compiles small blocks of bytecode when they are first reached and keeps several specialized versions based on the types it has observed. When an assumption breaks, such as a redefined method on Integer, YJIT falls back to the interpreter for that path.

## 106: What is ZJIT and how is it different from YJIT?

ZJIT is a method-based JIT compiler added to MRI in Ruby 4.0, and it is still experimental. It is written in Rust and is designed to be a foundation for future optimizations, while YJIT is the production-ready JIT that ships today. Enable ZJIT explicitly with its command line option, and check the release notes for the status of each version.

```bash
ruby --zjit app.rb
```

## 107: What is the GVL and what does it limit?

The global VM lock (GVL) in MRI means only one thread runs Ruby code at a time. Threads still help with I/O because the lock is released while a thread waits on a socket, a file or a database. CPU-bound work does not speed up with more threads in one process, so you use processes or Ractors for that.

## 108: How do Ractors avoid sharing mutable state?

Each Ractor has its own GVL and its own heap for objects it creates. Objects sent between Ractors are copied, unless they are shareable, which means deeply frozen or specially marked objects such as modules and some immutable values. This design prevents data races, but it also limits what you can do with a Ractor.

```ruby
config = Ractor.make_shareable({ env: "prod", retries: 3 })
config.frozen?   # => true
```

## 109: What is Ruby Box in Ruby 4.0?

Ruby Box is an experimental feature in Ruby 4.0 that lets you load code in isolated namespaces, so two libraries can define conflicting classes or monkey patches without affecting each other. It is aimed at test suites and plugin systems. Treat it as an area to watch and check the official docs before relying on it in production.

## 110: What is the Prism parser?

Prism is the parser that became the default in Ruby 3.4, replacing the older `parse.y` grammar. It is a hand-written, error-tolerant parser that produces a detailed syntax tree and gives the same results for valid code. Tools such as RuboCop and editor integrations use it to analyze code without running it.

## 111: What are object shapes?

Object shapes (added in Ruby 3.2) track the set and order of instance variables an object has. Objects that set their instance variables in the same order share a shape, which lets the VM read those variables with a fixed offset instead of a hash lookup. Setting instance variables in a consistent order in `initialize` helps the VM keep shapes small.

## 112: What are chilled strings?

In Ruby 3.4, string literals without the frozen comment became "chilled". They behave as unfrozen, but modifying one prints a deprecation warning when warnings are enabled. This gives teams a path toward frozen literals without breaking existing code at once.

## 113: How do you find slow code in a Ruby app?

Start with a profiler such as `stackprof` or `ruby-prof` to find where time goes, then benchmark the specific change. Check allocation counts with `GC.stat` or `ObjectSpace.count_objects`, because many slow paths are slow due to garbage collection. Measure in a production-like environment, since local timings can mislead.

```ruby
before = GC.stat(:total_allocated_objects)
work
puts GC.stat(:total_allocated_objects) - before
```

## 114: What is a fiber scheduler?

A fiber scheduler lets fibers handle non-blocking I/O transparently. You install one with `Fiber.set_scheduler`, and blocking calls such as `sleep` or socket reads pause the current fiber and let the scheduler run others. Gems like `async` implement schedulers so you can write straight-line code that handles many connections at once.

## 115: How are external enumerators implemented?

Calling `next` on an enumerator runs its `each` method inside a fiber. Each `next` resumes that fiber until the next value is yielded. This is why external iteration is slower than internal iteration with `each`, and why a fiber holds memory until the enumerator finishes or is discarded.

## 116: When should you use BigDecimal or Rational instead of Float?

Floats use binary floating point, so values like `0.1 + 0.2` are not exact. Use `Rational` for exact fractions and `BigDecimal` (a bundled gem in recent Ruby versions) for decimal money math. Store money as integer cents when you can, because it avoids rounding surprises entirely.

```ruby
0.1 + 0.2                 # => 0.30000000000000004
Rational(1, 10) + Rational(2, 10)   # => (3/10)
```

## 117: How does lexical scoping interact with refinements?

Refinements are active only in the lexical scope where `using` appears, which means the file or module body after that line. Code in other files does not see the refinement, even if they call the same method. Dynamic calls such as `send` also respect the refinement scope in the calling file, so refinements are less surprising than global monkey patches.

## 118: What is the cost of raising exceptions?

Raising an exception builds a backtrace, which is expensive when the stack is deep. Use exceptions for truly exceptional conditions, and use return values or `nil` for expected outcomes like a missing record. `catch` and `throw` are a lighter way to exit deep nested loops, but they are still less clear than plain returns.

```ruby
result = catch(:found) do
  [[1, 2], [3, 4]].each do |row|
    row.each { |v| throw :found, v if v == 3 }
  end
  nil
end
result   # => 3
```

## 119: Why is Marshal.load dangerous on untrusted data?

`Marshal.load` can create arbitrary objects and call methods during deserialization, which makes it a remote code execution risk when the data comes from users. Use JSON or another data-only format for input you do not control. Never store secrets or sessions in Marshal format that an attacker can alter.

## 120: Why should you avoid YAML.load on untrusted input?

Older YAML loaders could build arbitrary Ruby objects from tags. Psych 4 (used by Ruby 3.1 and later) changed `YAML.load` to behave like `YAML.safe_load`, which only allows basic types. Even so, parse untrusted YAML with explicit permissions and a schema check, because large or deeply nested input can still use a lot of memory.

## 121: What is a ReDoS attack and how do you limit it?

A regular expression with nested quantifiers can take exponential time on certain inputs, which is called ReDoS (regular expression denial of service). Ruby 3.2 added `Regexp.timeout` so a long match raises an error instead of hanging. Also avoid patterns like `(a+)+$` on user input and prefer simple, anchored expressions.

```ruby
Regexp.timeout = 0.5

begin
  /(a+)+$/.match?("a" * 30 + "!")
rescue Regexp::TimeoutError
  puts "pattern took too long"
end
```

## 122: How do you avoid command injection with system or backticks?

Passing a single string to `system`, backticks or `%x` runs it through a shell, so user input can add extra commands. Pass the command and each argument as separate strings to `system` or `Open3`, which skips the shell. Validate input anyway and avoid building shell strings by concatenation.

```ruby
filename = "report; rm -rf /"  # attacker input

system("cat", filename)        # safe: no shell parses the input
```

## 123: How do you write a C extension for Ruby?

A C extension exposes an `Init_` function that calls `rb_define_class`, `rb_define_method` and similar functions to register Ruby API methods. Data wrapped in a `TypedData` object must mark any Ruby objects it holds so the garbage collector does not free them. Many teams now use Rust bindings such as `magnus` or `rb-sys` to reduce memory bugs in native code.

## 124: How do instance_eval and class_eval differ from a plain block?

`instance_eval` runs a block with `self` set to the receiver, so it can read the receiver's instance variables. `class_eval` does the same for a class, and method definitions inside it become instance methods of that class. Both are the basis of many DSLs, but they make code harder to trace, so keep them narrow.

```ruby
class Builder
  def initialize
    @parts = []
  end

  def add(x) = @parts << x
  def result = @parts.join(" ")
end

b = Builder.new
b.instance_eval { add("hello"); add("world") }
b.result   # => "hello world"
```

## 125: What is the difference between UnboundMethod and Method?

`Method` is bound to a receiver, so calling it runs against that object. `UnboundMethod` is detached from any object, and you can bind it to an instance of a compatible class with `bind` or `bind_call`. This is useful for calling a superclass method from a subclass without `super`.

```ruby
class Greeter
  def hello = "hello from #{self.class}"
end

class Polite < Greeter; end

unbound = Greeter.instance_method(:hello)
unbound.bind_call(Polite.new)   # => "hello from Polite"
```

## 126: How do you keep a Ruby API stable while you refactor its internals?

Treat public methods and constants as the contract and mark everything else as private or internal. Use deprecation warnings with `warn` and a clear removal version rather than silently changing behavior. Keyword arguments and `**options` give room to add optional behavior without breaking callers.

## 127: How does Ruby decide between a method call and a local variable?

If a name has been assigned earlier in the scope, Ruby treats it as a local variable. Otherwise it is a method call, even without parentheses. This is why a setter inside a method needs `self.` to avoid creating a local variable by accident.

```ruby
class Counter
  attr_accessor :count

  def reset
    count = 0      # creates a local variable, the setter is not called
    self.count = 0 # calls the setter
  end
end
```

## 128: How do you design a plugin system with hooks?

Use the built-in hook methods such as `included`, `inherited`, `method_added` and `extended` to react when a class or module is used. A common pattern is a base module whose `included` hook extends the including class with class-level DSL methods. Keep hooks small so the load order of plugins stays predictable.

```ruby
module Validatable
  def self.included(base)
    base.extend(ClassMethods)
  end

  module ClassMethods
    def validates(*fields) = (@fields ||= []).concat(fields)
    def fields = @fields || []
  end
end

class User
  include Validatable
  validates :name, :email
end

User.fields   # => [:name, :email]
```

## 129: How do you choose between threads, fibers, Ractors and processes?

Use threads for I/O-bound work where most time is spent waiting, such as HTTP calls or database queries. Use fibers with a scheduler for very high concurrency on I/O. Use processes (or Ractors, if your code and data fit their rules) for CPU-bound work, since the GVL stops threads from running Ruby code in parallel in one process.

## 130: How do you make a memoized method safe in a threaded app?

A plain `@value ||= compute` can run `compute` twice when two threads race. Wrap the memoization in a `Mutex` with a double check, or compute the value during boot. Keep the locked section short so one slow computation does not block other requests.

```ruby
class Config
  def initialize
    @lock = Mutex.new
  end

  def settings
    return @settings if @settings

    @lock.synchronize { @settings ||= load_settings }
  end

  private

  def load_settings = { retries: 3 }
end
```

## 131: How do you reduce allocations in a hot loop?

Reuse buffers, use `each` and `map` with blocks instead of building intermediate arrays, and use `frozen_string_literal` to share literal strings. Prefer `-"str"` for strings that repeat as hash keys. Measure allocations with `GC.stat` before and after a change to confirm the gain.

```ruby
rows = Array.new(1_000) { |i| "row #{i}" }
# Rebuild the same array of symbols each call. Better: build it once.
KEYS = %i[id name status].freeze
```

## 132: What is the Hash implementation in MRI like?

MRI stores hash entries in insertion order and uses a separate index table to find them. Small hashes skip the index and use a simpler linear layout, which keeps lookups fast for a handful of keys. Mutating keys that are used in the hash, or changing a hash while you iterate over it and adding keys, can raise errors or give surprising results.

## 133: What are the immediate values in MRI?

Small integers (fixnums), `nil`, `true`, `false`, symbols and some floats (flonums) are stored directly in the value word instead of as heap objects. Because they need no allocation, arithmetic on small integers is fast. Very large integers become heap-allocated Bignum objects.

## 134: Why do ObjectSpace and symbol creation matter for memory?

Symbols are created once and kept for the life of the process, so generating symbols from unbounded input, such as keys from user data, grows memory without limit. ObjectSpace can help find object counts during debugging, but iterating it in production is slow. Convert untrusted names to strings or check them against a fixed list first.

## 135: How do Mutex, Monitor and ConditionVariable differ?

`Mutex` gives exclusive access and is not reentrant, so locking it twice in one thread raises an error. `Monitor` is a reentrant lock, which suits code where a locked method calls another locked method. `ConditionVariable` lets a thread wait until another thread signals a change while holding a lock.

## 136: What is the risk with Timeout.timeout?

`Timeout.timeout` works by raising an exception inside the block at an arbitrary point. This can skip cleanup, leave a shared resource in a bad state, or fire inside an `ensure` clause. Prefer timeouts that the I/O library supports directly, such as a socket read timeout, and keep work inside the block small.

## 137: How do you handle signals for a graceful shutdown?

Use `trap` to register a handler for signals like `INT` and `TERM`. The handler should set a flag or push to a queue rather than do heavy work, because trap handlers run in a restricted context. The main loop checks the flag and finishes the current job before exiting.

```ruby
running = true
trap("TERM") { running = false }

until running == false
  sleep 0.1
end
puts "shutting down cleanly"
```

## 138: What happens with fork and copy-on-write?

`fork` creates a child process that shares memory pages with its parent until one of them writes to a page, which then gets copied. Servers such as Puma use this to load the application once and then fork workers that reuse those pages. Running a GC in the child can touch many pages and reduce the memory saved, so tune GC settings for forked workers.

## 139: How does Bundler pick gem versions?

Bundler resolves the constraints in the `Gemfile` against all available versions and writes the chosen exact versions to `Gemfile.lock`. The pessimistic operator `~> 3.2` allows `3.2` and higher but not `4.0`, which is a useful default for libraries. Always run `bundle install` after changing the lock file, and commit the lock file for applications.

## 140: What should you know about native gems and Ruby versions?

Native gems compile C or Rust code against the Ruby headers of the installed version, so a binary built for one Ruby minor release can fail on another. When you upgrade Ruby, reinstall the bundle so native extensions rebuild. Check the gem's supported Ruby versions before the upgrade.

## 141: How do you debug a slow request in a Ruby service?

Start by finding which part of the request takes time: log timings around database calls, external HTTP requests and template rendering. Then profile the hot path with a sampling profiler such as `stackprof` on a copy of the workload. Fix the largest cost first and measure again, because a guess often points at the wrong code.

## 142: How do you find a memory leak in a long-running Ruby process?

Track `GC.stat` values such as live object counts over time and see which ones keep growing. Take a heap dump with `ObjectSpace.dump_all` (after `require "objspace"`) to find the retained objects and what refers to them. Common causes are global caches with no size limit, and long-lived arrays or hashes that keep collecting values.

## 143: How do you safely evaluate untrusted Ruby code?

`$SAFE` and the taint system were removed in Ruby 3.0, so Ruby has no built-in sandbox. Run untrusted code in a separate process with limited OS permissions, a time limit and a memory limit. Avoid `eval` on user input entirely, because even an isolated object can call `system` or read files.

## 144: What are RBS and Steep, and how do they fit in?

RBS is a language for writing type signatures for Ruby code, and Steep is a type checker that reads those signatures. Sorbet is another option with its own type syntax inside the code. Gradual typing lets you add signatures to one file at a time without rewriting the program.

## 145: How do you check which Ruby version and features a running process has?

Read `RUBY_VERSION`, `RUBY_PLATFORM` and `RUBY_DESCRIPTION` for the build details. Use `RubyVM::YJIT.enabled?` to see whether YJIT is on, and `defined?` checks to see whether a feature exists before calling it. Printing these at boot is a good way to confirm a deployment runs the expected build.

```ruby
puts RUBY_DESCRIPTION
puts RubyVM::YJIT.enabled?
```

## 146: How do you find deprecated behavior before an upgrade?

Run the test suite with deprecation warnings on, using `ruby -W:deprecated` or `Warning[:deprecated] = true`. Fix the warnings your code triggers and run the suite on the new Ruby version in CI. Keep an eye on the Ruby release notes for removed methods and changed defaults.

## 147: How does Ruby's constant lookup change with autoload and reloading in long-running apps?

An autoloaded constant is resolved on first use, so a reloader that removes constants can cause stale references to older class objects. Code that stores a class in a long-lived variable keeps the old version after a reload. Look up classes by name at call time when reloading matters.

## 148: What is the difference between a Module and a Class at runtime?

Classes are modules with extra behavior: they can be instantiated, they have a superclass, and they carry an allocator. Both are objects, both have method tables and constant tables, and both can have singleton classes. Knowing this helps when you reason about `Module#===`, `Class#new` and method lookup on class objects.

```ruby
Comparable.class   # => Module
String.superclass  # => Object
String.is_a?(Module)   # => true
```

## 149: How can you see how Ruby compiles a snippet to bytecode?

`RubyVM::InstructionSequence.compile` returns the bytecode for a string of Ruby code, and `disasm` prints it in a readable form. This is an internal API, so it can change between versions, but it is useful for learning how the VM runs a method. Use it to see why a small rewrite allocates or calls differently.

```ruby
puts RubyVM::InstructionSequence.compile("a = 1 + 2").disasm
```

## 150: How would you design a high-throughput Ruby job processor?

Use a process model with a fixed number of workers, one job per thread or fiber, and a queue that gives backpressure when it is full. Make jobs idempotent so retries are safe, keep payloads small, and record timing and failure counts per job type. Use `trap` for graceful shutdown, and size the pool from measured CPU and I/O waits rather than guesses.
