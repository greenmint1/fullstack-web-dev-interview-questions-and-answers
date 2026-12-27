# Data Structures and Algorithms Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers on data structures and algorithms: 50 easy, 50 moderate and 50 advanced. The ideas apply to any programming language. Where code is needed, the examples use JavaScript and Node.js and assume modern ES2022 or later features.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a data structure?](#1-what-is-a-data-structure)
- [2: What is an algorithm?](#2-what-is-an-algorithm)
- [3: What is Big O notation?](#3-what-is-big-o-notation)
- [4: What is the difference between best case, average case and worst case?](#4-what-is-the-difference-between-best-case-average-case-and-worst-case)
- [5: What is an array?](#5-what-is-an-array)
- [6: What is the time complexity of reading an element by index in an array?](#6-what-is-the-time-complexity-of-reading-an-element-by-index-in-an-array)
- [7: What is the time complexity of inserting or removing an item in the middle of an array?](#7-what-is-the-time-complexity-of-inserting-or-removing-an-item-in-the-middle-of-an-array)
- [8: What is a linked list?](#8-what-is-a-linked-list)
- [9: What is the difference between a singly linked list and a doubly linked list?](#9-what-is-the-difference-between-a-singly-linked-list-and-a-doubly-linked-list)
- [10: How do you reverse a singly linked list?](#10-how-do-you-reverse-a-singly-linked-list)
- [11: What is a stack and where is it used?](#11-what-is-a-stack-and-where-is-it-used)
- [12: What is a queue?](#12-what-is-a-queue)
- [13: How do you implement a stack and a queue in JavaScript?](#13-how-do-you-implement-a-stack-and-a-queue-in-javascript)
- [14: What is a deque?](#14-what-is-a-deque)
- [15: What is a hash table?](#15-what-is-a-hash-table)
- [16: What is a hash collision and how is it handled?](#16-what-is-a-hash-collision-and-how-is-it-handled)
- [17: What is the average time complexity of lookup in a hash table?](#17-what-is-the-average-time-complexity-of-lookup-in-a-hash-table)
- [18: How is a Map in JavaScript different from a plain object?](#18-how-is-a-map-in-javascript-different-from-a-plain-object)
- [19: What is a Set in JavaScript?](#19-what-is-a-set-in-javascript)
- [20: What is a tree?](#20-what-is-a-tree)
- [21: What is a binary tree?](#21-what-is-a-binary-tree)
- [22: What is a binary search tree?](#22-what-is-a-binary-search-tree)
- [23: What is the difference between the height and the depth of a tree node?](#23-what-is-the-difference-between-the-height-and-the-depth-of-a-tree-node)
- [24: What is a heap?](#24-what-is-a-heap)
- [25: What is the difference between a min heap and a max heap?](#25-what-is-the-difference-between-a-min-heap-and-a-max-heap)
- [26: What is recursion?](#26-what-is-recursion)
- [27: What is the call stack and what happens when recursion goes too deep?](#27-what-is-the-call-stack-and-what-happens-when-recursion-goes-too-deep)
- [28: How does linear search work and what is its complexity?](#28-how-does-linear-search-work-and-what-is-its-complexity)
- [29: How does binary search work?](#29-how-does-binary-search-work)
- [30: How does bubble sort work and why is it rarely used?](#30-how-does-bubble-sort-work-and-why-is-it-rarely-used)
- [31: How does selection sort work?](#31-how-does-selection-sort-work)
- [32: How does insertion sort work and when is it a good choice?](#32-how-does-insertion-sort-work-and-when-is-it-a-good-choice)
- [33: What is merge sort?](#33-what-is-merge-sort)
- [34: What is quick sort?](#34-what-is-quick-sort)
- [35: What does it mean for a sort to be stable?](#35-what-does-it-mean-for-a-sort-to-be-stable)
- [36: How does sorting work in JavaScript?](#36-how-does-sorting-work-in-javascript)
- [37: What is a graph?](#37-what-is-a-graph)
- [38: What is the difference between an adjacency list and an adjacency matrix?](#38-what-is-the-difference-between-an-adjacency-list-and-an-adjacency-matrix)
- [39: What is breadth first search?](#39-what-is-breadth-first-search)
- [40: What is depth first search?](#40-what-is-depth-first-search)
- [41: What are the main ways to traverse a binary tree?](#41-what-are-the-main-ways-to-traverse-a-binary-tree)
- [42: What is a trie?](#42-what-is-a-trie)
- [43: What is the two pointers technique?](#43-what-is-the-two-pointers-technique)
- [44: What is the sliding window technique?](#44-what-is-the-sliding-window-technique)
- [45: What is a greedy algorithm?](#45-what-is-a-greedy-algorithm)
- [46: What is dynamic programming?](#46-what-is-dynamic-programming)
- [47: What is the difference between memoization and tabulation?](#47-what-is-the-difference-between-memoization-and-tabulation)
- [48: How can you reduce the space used by a DP table?](#48-how-can-you-reduce-the-space-used-by-a-dp-table)
- [49: What is space complexity?](#49-what-is-space-complexity)
- [50: What is amortized time complexity?](#50-what-is-amortized-time-complexity)

### Moderate Questions (51-100)

- [51: How do you turn a recursive function into an iterative one?](#51-how-do-you-turn-a-recursive-function-into-an-iterative-one)
- [52: How do you build a hash table with chaining in JavaScript?](#52-how-do-you-build-a-hash-table-with-chaining-in-javascript)
- [53: What is the load factor and why does it matter?](#53-what-is-the-load-factor-and-why-does-it-matter)
- [54: How do you implement an LRU cache in JavaScript?](#54-how-do-you-implement-an-lru-cache-in-javascript)
- [55: How do you detect a cycle in a linked list?](#55-how-do-you-detect-a-cycle-in-a-linked-list)
- [56: How do you merge two sorted linked lists?](#56-how-do-you-merge-two-sorted-linked-lists)
- [57: How do you check for balanced brackets with a stack?](#57-how-do-you-check-for-balanced-brackets-with-a-stack)
- [58: How do you build a stack that returns its minimum in O(1)?](#58-how-do-you-build-a-stack-that-returns-its-minimum-in-o1)
- [59: What is a monotonic stack and what is it used for?](#59-what-is-a-monotonic-stack-and-what-is-it-used-for)
- [60: How do you implement a min heap in JavaScript?](#60-how-do-you-implement-a-min-heap-in-javascript)
- [61: How do you find the k largest numbers in a list?](#61-how-do-you-find-the-k-largest-numbers-in-a-list)
- [62: What is the difference between a heap and a binary search tree?](#62-what-is-the-difference-between-a-heap-and-a-binary-search-tree)
- [63: How do you traverse a binary tree level by level?](#63-how-do-you-traverse-a-binary-tree-level-by-level)
- [64: How do you find the height of a binary tree?](#64-how-do-you-find-the-height-of-a-binary-tree)
- [65: How do you check whether a tree is a valid binary search tree?](#65-how-do-you-check-whether-a-tree-is-a-valid-binary-search-tree)
- [66: How do you find the lowest common ancestor of two nodes in a BST?](#66-how-do-you-find-the-lowest-common-ancestor-of-two-nodes-in-a-bst)
- [67: What are self balancing trees and why are they needed?](#67-what-are-self-balancing-trees-and-why-are-they-needed)
- [68: How do you detect a cycle in a directed graph?](#68-how-do-you-detect-a-cycle-in-a-directed-graph)
- [69: What is topological sort and how do you compute it?](#69-what-is-topological-sort-and-how-do-you-compute-it)
- [70: How does Dijkstra's algorithm work?](#70-how-does-dijkstras-algorithm-work)
- [71: When does Dijkstra fail and what do you use instead?](#71-when-does-dijkstra-fail-and-what-do-you-use-instead)
- [72: How do you find the number of islands in a grid?](#72-how-do-you-find-the-number-of-islands-in-a-grid)
- [73: How do you find the shortest path in an unweighted grid?](#73-how-do-you-find-the-shortest-path-in-an-unweighted-grid)
- [74: What is union find (disjoint set union)?](#74-what-is-union-find-disjoint-set-union)
- [75: How do Kruskal's and Prim's algorithms differ?](#75-how-do-kruskals-and-prims-algorithms-differ)
- [76: How do you write quick sort in JavaScript?](#76-how-do-you-write-quick-sort-in-javascript)
- [77: How do you write merge sort in JavaScript?](#77-how-do-you-write-merge-sort-in-javascript)
- [78: When can you sort faster than O(n log n)?](#78-when-can-you-sort-faster-than-on-log-n)
- [79: What is binary search on the answer?](#79-what-is-binary-search-on-the-answer)
- [80: What is a lower bound search?](#80-what-is-a-lower-bound-search)
- [81: How do you solve two sum with a hash table?](#81-how-do-you-solve-two-sum-with-a-hash-table)
- [82: How do you find the longest substring without repeating characters?](#82-how-do-you-find-the-longest-substring-without-repeating-characters)
- [83: How do you find the container that holds the most water?](#83-how-do-you-find-the-container-that-holds-the-most-water)
- [84: How do you solve 3Sum?](#84-how-do-you-solve-3sum)
- [85: How do you solve the coin change problem with dynamic programming?](#85-how-do-you-solve-the-coin-change-problem-with-dynamic-programming)
- [86: How do you find the longest common subsequence of two strings?](#86-how-do-you-find-the-longest-common-subsequence-of-two-strings)
- [87: How do you solve the 0/1 knapsack problem?](#87-how-do-you-solve-the-01-knapsack-problem)
- [88: What is edit distance and where is it used?](#88-what-is-edit-distance-and-where-is-it-used)
- [89: How do you solve the house robber problem?](#89-how-do-you-solve-the-house-robber-problem)
- [90: How do you generate all subsets of a list?](#90-how-do-you-generate-all-subsets-of-a-list)
- [91: How do you generate all permutations of a list?](#91-how-do-you-generate-all-permutations-of-a-list)
- [92: How do you find all combinations that add up to a target?](#92-how-do-you-find-all-combinations-that-add-up-to-a-target)
- [93: How do you merge overlapping intervals?](#93-how-do-you-merge-overlapping-intervals)
- [94: How does the jump game work with a greedy approach?](#94-how-does-the-jump-game-work-with-a-greedy-approach)
- [95: What are prefix sums and when do you use them?](#95-what-are-prefix-sums-and-when-do-you-use-them)
- [96: What is Kadane's algorithm?](#96-what-is-kadanes-algorithm)
- [97: How do you find the single number when every other number appears twice?](#97-how-do-you-find-the-single-number-when-every-other-number-appears-twice)
- [98: How do you rotate an array in place?](#98-how-do-you-rotate-an-array-in-place)
- [99: How do you delete a node from a binary search tree?](#99-how-do-you-delete-a-node-from-a-binary-search-tree)
- [100: How do you choose the right data structure for a problem?](#100-how-do-you-choose-the-right-data-structure-for-a-problem)

### Advanced Questions (101-150)

- [101: Why does growing a dynamic array by a fixed amount give a poor result, and why does doubling work?](#101-why-does-growing-a-dynamic-array-by-a-fixed-amount-give-a-poor-result-and-why-does-doubling-work)
- [102: How does a hash table resize, and why can a single insert be slow?](#102-how-does-a-hash-table-resize-and-why-can-a-single-insert-be-slow)
- [103: What is a hash flooding attack and how do you defend against it?](#103-what-is-a-hash-flooding-attack-and-how-do-you-defend-against-it)
- [104: How do rotations keep an AVL tree balanced?](#104-how-do-rotations-keep-an-avl-tree-balanced)
- [105: Why do databases use B-trees instead of binary search trees?](#105-why-do-databases-use-b-trees-instead-of-binary-search-trees)
- [106: What is a skip list and where is it used?](#106-what-is-a-skip-list-and-where-is-it-used)
- [107: How do you build a segment tree for range sums with point updates?](#107-how-do-you-build-a-segment-tree-for-range-sums-with-point-updates)
- [108: What is a Fenwick tree (binary indexed tree) and how does it differ from a segment tree?](#108-what-is-a-fenwick-tree-binary-indexed-tree-and-how-does-it-differ-from-a-segment-tree)
- [109: How do LSM trees differ from B-trees?](#109-how-do-lsm-trees-differ-from-b-trees)
- [110: What is a Bloom filter and what are its trade-offs?](#110-what-is-a-bloom-filter-and-what-are-its-trade-offs)
- [111: How does consistent hashing work?](#111-how-does-consistent-hashing-work)
- [112: What is a suffix array and how does it compare with a suffix tree?](#112-what-is-a-suffix-array-and-how-does-it-compare-with-a-suffix-tree)
- [113: How does the KMP string search algorithm work?](#113-how-does-the-kmp-string-search-algorithm-work)
- [114: How does Rabin-Karp string matching use hashing?](#114-how-does-rabin-karp-string-matching-use-hashing)
- [115: How does the A* search algorithm improve on Dijkstra?](#115-how-does-the-a-search-algorithm-improve-on-dijkstra)
- [116: How does Floyd-Warshall find all pairs shortest paths?](#116-how-does-floyd-warshall-find-all-pairs-shortest-paths)
- [117: How does Bellman-Ford detect a negative cycle?](#117-how-does-bellman-ford-detect-a-negative-cycle)
- [118: What is the maximum flow problem and how is it solved?](#118-what-is-the-maximum-flow-problem-and-how-is-it-solved)
- [119: What are strongly connected components and how are they found?](#119-what-are-strongly-connected-components-and-how-are-they-found)
- [120: What does NP-complete mean and why does it matter in interviews?](#120-what-does-np-complete-mean-and-why-does-it-matter-in-interviews)
- [121: What is an approximation algorithm?](#121-what-is-an-approximation-algorithm)
- [122: Why is randomized quick sort safe against bad inputs?](#122-why-is-randomized-quick-sort-safe-against-bad-inputs)
- [123: What sort do JavaScript engines and Python use, and why?](#123-what-sort-do-javascript-engines-and-python-use-and-why)
- [124: How do you sort a file that is too big to fit in memory?](#124-how-do-you-sort-a-file-that-is-too-big-to-fit-in-memory)
- [125: How does memory layout affect the speed of an algorithm?](#125-how-does-memory-layout-affect-the-speed-of-an-algorithm)
- [126: What is bitmask dynamic programming?](#126-what-is-bitmask-dynamic-programming)
- [127: What is digit dynamic programming?](#127-what-is-digit-dynamic-programming)
- [128: What is a persistent data structure and how does a persistent linked list share nodes?](#128-what-is-a-persistent-data-structure-and-how-does-a-persistent-linked-list-share-nodes)
- [129: How do you share a counter safely between worker threads in Node.js?](#129-how-do-you-share-a-counter-safely-between-worker-threads-in-nodejs)
- [130: How do you build a token bucket rate limiter?](#130-how-do-you-build-a-token-bucket-rate-limiter)
- [131: What is the difference between a sliding window log and fixed window counters for rate limiting?](#131-what-is-the-difference-between-a-sliding-window-log-and-fixed-window-counters-for-rate-limiting)
- [132: What is a count-min sketch?](#132-what-is-a-count-min-sketch)
- [133: What is HyperLogLog and what problem does it solve?](#133-what-is-hyperloglog-and-what-problem-does-it-solve)
- [134: How would you design autocomplete for a very large set of search terms?](#134-how-would-you-design-autocomplete-for-a-very-large-set-of-search-terms)
- [135: How does quick select find the k-th smallest value in linear average time?](#135-how-does-quick-select-find-the-k-th-smallest-value-in-linear-average-time)
- [136: How do you find the median of a stream of numbers?](#136-how-do-you-find-the-median-of-a-stream-of-numbers)
- [137: When do you use an interval tree instead of a segment tree?](#137-when-do-you-use-an-interval-tree-instead-of-a-segment-tree)
- [138: How do you keep a sorted set in JavaScript, and what does it cost?](#138-how-do-you-keep-a-sorted-set-in-javascript-and-what-does-it-cost)
- [139: What is a trampoline and why would you use one in JavaScript?](#139-what-is-a-trampoline-and-why-would-you-use-one-in-javascript)
- [140: How do generators help with large or infinite sequences?](#140-how-do-generators-help-with-large-or-infinite-sequences)
- [141: How do you design a leaderboard that shows the top N players and updates often?](#141-how-do-you-design-a-leaderboard-that-shows-the-top-n-players-and-updates-often)
- [142: What edge cases should you check for graph algorithms?](#142-what-edge-cases-should-you-check-for-graph-algorithms)
- [143: How do you test an algorithm against a simple reference?](#143-how-do-you-test-an-algorithm-against-a-simple-reference)
- [144: How do you check whether a slow algorithm really has the complexity you think it has?](#144-how-do-you-check-whether-a-slow-algorithm-really-has-the-complexity-you-think-it-has)
- [145: When is a hash table a bad choice?](#145-when-is-a-hash-table-a-bad-choice)
- [146: How do you find a file by path in a file system tree?](#146-how-do-you-find-a-file-by-path-in-a-file-system-tree)
- [147: How do you prove that a greedy algorithm is correct?](#147-how-do-you-prove-that-a-greedy-algorithm-is-correct)
- [148: How would you remove duplicate URLs from a file too big to fit in memory?](#148-how-would-you-remove-duplicate-urls-from-a-file-too-big-to-fit-in-memory)
- [149: How do you find the running time of a divide and conquer algorithm?](#149-how-do-you-find-the-running-time-of-a-divide-and-conquer-algorithm)
- [150: How do you detect a deadlock in a system of locks?](#150-how-do-you-detect-a-deadlock-in-a-system-of-locks)

---

# Easy Questions (1-50)

## 1: What is a data structure?

A data structure is a way of storing and organizing data so it can be used efficiently. Each structure makes some operations fast and others slow. An array is good for reading by index, while a hash table is good for finding a value by key. The right choice depends on which operations your program does most often.

## 2: What is an algorithm?

An algorithm is a clear set of steps that solves a problem and always ends with an answer. The same problem can often be solved by several algorithms, and they differ in speed, memory use and how easy they are to get right. In interviews you are usually asked to explain the idea, walk through the steps and state how much time and memory it needs.

## 3: What is Big O notation?

Big O notation describes how the running time or memory use of an algorithm grows as the input size n grows. It ignores constant factors and smaller terms, so 2n + 5 is written as O(n). It describes the upper bound, which is the growth rate in the worst case. Common classes, from fastest to slowest, are O(1), O(log n), O(n), O(n log n), O(n^2) and O(2^n).

## 4: What is the difference between best case, average case and worst case?

These describe the inputs that make an algorithm do the least, a typical amount, or the most work. For linear search, the best case is finding the item at the first position, which is O(1). The worst case is when the item is missing or at the end, which is O(n). Big O is usually quoted for the worst case unless the answer says otherwise. Quicksort is a good example where the average and worst cases are very different.

## 5: What is an array?

An array is a list of values with an index for each one, starting at 0. In most languages the items sit side by side in memory, which is why reading by index is fast. In JavaScript, arrays are objects with a length property and many built in methods, and they can hold mixed types. Fast code usually keeps the values in an array the same type.

## 6: What is the time complexity of reading an element by index in an array?

It is O(1). The position of the item is computed from its index and the size of each element, so the time does not depend on the length of the array. In JavaScript, reading arr[i] from a normal array is a constant time operation.

```javascript
const scores = [90, 75, 88, 60];
console.log(scores[2]); // 88, found directly by its index
```

## 7: What is the time complexity of inserting or removing an item in the middle of an array?

It is O(n). Every item after the position has to move one place to make room or to close the gap. Adding or removing at the end with push and pop is O(1) amortized. Adding at the start with unshift or removing from the start with shift also moves every item, so those are O(n) too.

## 8: What is a linked list?

A linked list is a chain of nodes. Each node holds a value and a reference to the next node. Unlike an array, the nodes do not need to sit next to each other in memory. Inserting or removing a node is O(1) once you have a reference to the node before it. Finding a node by its position takes O(n), because you have to walk the list from the head.

## 9: What is the difference between a singly linked list and a doubly linked list?

A node in a singly linked list has one pointer, to the next node. A node in a doubly linked list also has a pointer to the previous node. The extra pointer lets you walk backwards and remove a node in O(1) when you already have a reference to it. The cost is more memory and more pointers to keep correct. LRU caches and the undo history in many editors use doubly linked lists.

## 10: How do you reverse a singly linked list?

Walk the list once and point each node's next pointer at the node before it. Keep track of the previous node and the next node as you go. The work takes O(n) time and O(1) extra space.

```javascript
function reverseList(head) {
  let prev = null;
  let current = head;
  while (current !== null) {
    const next = current.next;
    current.next = prev;
    prev = current;
    current = next;
  }
  return prev;
}
```

## 11: What is a stack and where is it used?

A stack is a last in, first out (LIFO) collection. You push items onto the top and pop them off the top. The JavaScript call stack, undo features, the browser back button and checking balanced brackets all rely on stack ideas. Push, pop and peek are all O(1).

## 12: What is a queue?

A queue is a first in, first out (FIFO) collection. Items join at the back and leave from the front. Queues are used for task scheduling, breadth first search, print jobs and message processing. Enqueue and dequeue should both be O(1) in a good implementation.

## 13: How do you implement a stack and a queue in JavaScript?

A stack can use an array with push and pop, which are both O(1). A queue should not use shift on a big array, because shift moves every remaining item and is O(n) in most engines. Instead, keep a head index and move it forward. Here is a simple version of both.

```javascript
class Stack {
  #items = [];
  push(value) {
    this.#items.push(value);
  }
  pop() {
    return this.#items.pop();
  }
  peek() {
    return this.#items[this.#items.length - 1];
  }
  get size() {
    return this.#items.length;
  }
}

class Queue {
  #items = [];
  #head = 0;
  enqueue(value) {
    this.#items.push(value);
  }
  dequeue() {
    if (this.#head >= this.#items.length) return undefined;
    const value = this.#items[this.#head];
    this.#items[this.#head] = undefined; // release the reference
    this.#head++;
    return value;
  }
  get size() {
    return this.#items.length - this.#head;
  }
}
```

## 14: What is a deque?

A deque (double ended queue) lets you add and remove items at both ends in O(1). It can work as a stack or as a queue. The sliding window maximum algorithm uses a deque to keep indexes in order. JavaScript has no built in deque, so you can build one with a doubly linked list or a ring buffer.

## 15: What is a hash table?

A hash table stores key and value pairs. A hash function turns each key into an index in an internal array of buckets. Lookup, insert and delete take O(1) on average. Hash tables are behind objects, Maps, sets and many database indexes.

## 16: What is a hash collision and how is it handled?

A collision happens when two different keys produce the same bucket index. The two common ways to handle it are chaining and open addressing. With chaining, each bucket holds a list of entries. With open addressing, the table probes other slots until it finds a free one. A good hash function and a low load factor keep collisions rare.

## 17: What is the average time complexity of lookup in a hash table?

It is O(1) on average for lookup, insert and delete, when the hash function is good and the table is not too full. The worst case is O(n), when many keys land in the same bucket. Interviewers often want you to mention both.

## 18: How is a Map in JavaScript different from a plain object?

A Map accepts keys of any type, keeps insertion order, has a size property and is built for frequent adds and removes. A plain object only uses strings and symbols as keys, and its prototype adds keys like toString that can clash with your data. Use a Map when the keys come from user input or are not strings.

```javascript
const counts = new Map();
counts.set(42, "number key");
counts.set({ id: 1 }, "object key");
console.log(counts.size); // 2
```

## 19: What is a Set in JavaScript?

A Set stores unique values. Adding a value that is already there does nothing. Checking membership with has is O(1) on average. A Set is a good way to remove duplicates or to track which items you have already seen.

```javascript
const unique = new Set([1, 2, 2, 3, 3, 3]);
console.log([...unique]); // [1, 2, 3]
console.log(unique.has(2)); // true
```

## 20: What is a tree?

A tree is a connected structure of nodes and edges with no cycles. One node is the root. Each node can have child nodes, and every node except the root has exactly one parent. Trees model file systems, HTML documents, organization charts and the syntax of code.

## 21: What is a binary tree?

A binary tree is a tree where each node has at most two children, usually called left and right. A node with no children is a leaf. Binary trees are the base for binary search trees, heaps and expression trees.

```javascript
class TreeNode {
  constructor(value) {
    this.value = value;
    this.left = null;
    this.right = null;
  }
}
```

## 22: What is a binary search tree?

A binary search tree (BST) is a binary tree where every value in the left subtree is smaller than the node, and every value in the right subtree is larger. This rule lets search work like binary search. On a balanced tree, search, insert and delete are O(log n). If you insert sorted values into a plain BST, it becomes a straight line and those operations drop to O(n).

## 23: What is the difference between the height and the depth of a tree node?

Depth is the number of edges from the root down to a node. The root has depth 0. Height is the number of edges on the longest path from a node down to a leaf. A leaf has height 0, and the height of the tree is the height of its root. Some textbooks count nodes instead of edges, so say which one you use.

## 24: What is a heap?

A heap is a complete binary tree that follows a heap property. In a min heap, every parent is less than or equal to its children, so the smallest value is at the root. In a max heap, the largest value is at the root. Heaps are usually stored in an array, where the children of index i are at 2i + 1 and 2i + 2. Insert and remove are O(log n), and reading the top value is O(1).

## 25: What is the difference between a min heap and a max heap?

The only difference is the direction of the heap property. A min heap always keeps the smallest item at the top, and a max heap keeps the largest. You can turn one into the other by flipping the comparison or by storing negated values. Priority queues are usually built on one of them.

## 26: What is recursion?

Recursion is when a function calls itself to solve a smaller version of the same problem. Every recursive function needs a base case that stops the calls, and each call should move closer to that base case. Tree traversal, divide and conquer and many searches are easier to write with recursion.

```javascript
function factorial(n) {
  if (n <= 1) return 1; // base case
  return n * factorial(n - 1);
}

console.log(factorial(5)); // 120
```

## 27: What is the call stack and what happens when recursion goes too deep?

Each function call adds a frame to the call stack, and the frame is removed when the call returns. The stack has a fixed size. If the recursion goes too deep, the engine throws an error. In Node.js this is a RangeError with the message "Maximum call stack size exceeded". To avoid it, rewrite the code as a loop or use an explicit stack in an array.

## 28: How does linear search work and what is its complexity?

Linear search checks each item one by one until it finds the target or reaches the end. It works on any array, sorted or not. The time is O(n) in the worst case and O(1) in the best case.

```javascript
function linearSearch(arr, target) {
  for (let i = 0; i < arr.length; i++) {
    if (arr[i] === target) return i;
  }
  return -1;
}
```

## 29: How does binary search work?

Binary search works on a sorted array. It looks at the middle item and throws away the half that cannot contain the target. Each step halves the search range, so it takes O(log n) time. Binary search needs random access to the array, so it fits arrays better than linked lists.

```javascript
function binarySearch(arr, target) {
  let low = 0;
  let high = arr.length - 1;
  while (low <= high) {
    const mid = low + Math.floor((high - low) / 2);
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) low = mid + 1;
    else high = mid - 1;
  }
  return -1;
}

console.log(binarySearch([1, 3, 5, 7, 9], 7)); // 3
```

## 30: How does bubble sort work and why is it rarely used?

Bubble sort walks through the array and swaps neighbors that are in the wrong order. After each pass, the largest remaining item moves to the end. It is O(n^2) in the average and worst cases. The only real advantage is that it is simple and stable, and it can stop early if a pass makes no swaps.

```javascript
function bubbleSort(arr) {
  for (let i = 0; i < arr.length - 1; i++) {
    let swapped = false;
    for (let j = 0; j < arr.length - 1 - i; j++) {
      if (arr[j] > arr[j + 1]) {
        [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
        swapped = true;
      }
    }
    if (!swapped) break;
  }
  return arr;
}
```

## 31: How does selection sort work?

Selection sort finds the smallest item in the unsorted part and swaps it into the next position at the front. It always scans the rest of the array, so it is O(n^2) in every case. It makes only O(n) swaps, which can matter when writes are expensive. It is usually not stable.

## 32: How does insertion sort work and when is it a good choice?

Insertion sort builds a sorted part at the front of the array. For each new item, it shifts larger items to the right and inserts the item in its place. It is O(n^2) in the worst case, but on a nearly sorted array it is close to O(n). Many standard library sorts use insertion sort for small slices of data.

## 33: What is merge sort?

Merge sort splits the array in half, sorts each half and then merges the two sorted halves. Merging two sorted lists takes linear time. Because the array is halved about log n times, the total time is O(n log n) in every case. It needs O(n) extra space for the merge step, and it is stable.

## 34: What is quick sort?

Quick sort picks a pivot value, moves smaller items to its left and larger items to its right, and then sorts each side. On average it is O(n log n). If the pivot is always the smallest or largest item, it degrades to O(n^2). Choosing a random pivot or the median of three values makes the bad case very unlikely. It sorts in place, but it is not stable.

## 35: What does it mean for a sort to be stable?

A stable sort keeps items that compare as equal in their original order. This matters when you sort by one field after another. For example, if you sort people by age and the list was already sorted by name, a stable sort keeps the names in order inside each age group.

## 36: How does sorting work in JavaScript?

Array.prototype.sort sorts in place and returns the same array. Since ES2019 it is stable. Without a comparator, it compares values as strings, so numbers come out in the wrong order. Pass a comparator function to sort numbers. If you need a copy instead of changing the original, use toSorted, which is available since ES2023.

```javascript
const nums = [10, 9, 1, 100];

console.log([...nums].sort()); // [1, 10, 100, 9] (string order)
console.log(nums.toSorted((a, b) => a - b)); // [1, 9, 10, 100]
console.log(nums); // [10, 9, 1, 100] (unchanged)
```

## 37: What is a graph?

A graph is a set of vertices (nodes) connected by edges. Edges can be directed or undirected, and they can have weights. Graphs model social networks, maps, dependencies between packages and the web itself. A graph with no cycles that is connected is a tree.

## 38: What is the difference between an adjacency list and an adjacency matrix?

An adjacency list stores, for each vertex, the list of its neighbors. It uses O(V + E) space and is good for sparse graphs. An adjacency matrix is a V by V table of booleans or weights. It uses O(V^2) space and checks whether an edge exists in O(1). Most real graphs are sparse, so adjacency lists are the common choice.

```javascript
// Adjacency list using a Map
const graph = new Map([
  ["A", ["B", "C"]],
  ["B", ["D"]],
  ["C", ["D"]],
  ["D", []],
]);

console.log(graph.get("A")); // ['B', 'C']
```

## 39: What is breadth first search?

Breadth first search (BFS) visits the vertices level by level, starting from a source. It uses a queue to keep the order. In an unweighted graph, the first time BFS reaches a vertex it has found a shortest path to it. The time is O(V + E).

```javascript
function bfs(graph, start) {
  const visited = new Set([start]);
  const queue = [start];
  const order = [];
  let head = 0;
  while (head < queue.length) {
    const node = queue[head++];
    order.push(node);
    for (const next of graph.get(node) ?? []) {
      if (!visited.has(next)) {
        visited.add(next);
        queue.push(next);
      }
    }
  }
  return order;
}
```

## 40: What is depth first search?

Depth first search (DFS) goes as deep as it can along one path before it backs up and tries another. It is usually written with recursion or with an explicit stack. DFS is used for cycle detection, topological sorting, finding connected components and solving maze problems. The time is O(V + E).

```javascript
function dfs(graph, node, visited = new Set(), order = []) {
  visited.add(node);
  order.push(node);
  for (const next of graph.get(node) ?? []) {
    if (!visited.has(next)) dfs(graph, next, visited, order);
  }
  return order;
}
```

## 41: What are the main ways to traverse a binary tree?

There are three depth first orders. Preorder visits the node, then the left subtree, then the right subtree. Inorder visits the left subtree, then the node, then the right subtree. Postorder visits both subtrees before the node. Level order uses BFS with a queue. Inorder traversal of a binary search tree gives the values in sorted order.

```javascript
function inorder(node, out = []) {
  if (node === null) return out;
  inorder(node.left, out);
  out.push(node.value);
  inorder(node.right, out);
  return out;
}
```

## 42: What is a trie?

A trie is a tree where each edge is a character and each path from the root spells a prefix. Words that share a prefix share nodes. Tries are used for autocomplete, spell checking and IP routing tables. Looking up a word takes O(L), where L is the length of the word, and this does not depend on how many words are stored.

```javascript
class TrieNode {
  constructor() {
    this.children = new Map();
    this.isEnd = false;
  }
}

class Trie {
  constructor() {
    this.root = new TrieNode();
  }

  insert(word) {
    let node = this.root;
    for (const ch of word) {
      if (!node.children.has(ch)) node.children.set(ch, new TrieNode());
      node = node.children.get(ch);
    }
    node.isEnd = true;
  }

  search(word) {
    const node = this.#find(word);
    return node !== null && node.isEnd;
  }

  startsWith(prefix) {
    return this.#find(prefix) !== null;
  }

  #find(str) {
    let node = this.root;
    for (const ch of str) {
      node = node.children.get(ch);
      if (!node) return null;
    }
    return node;
  }
}
```

## 43: What is the two pointers technique?

Two pointers uses two indexes that move through an array or string, often from both ends toward the middle. It often turns an O(n^2) nested loop into an O(n) pass. It works well on sorted arrays and on problems about pairs or palindromes.

```javascript
// Does any pair in a sorted array add up to the target?
function hasPairWithSum(sorted, target) {
  let left = 0;
  let right = sorted.length - 1;
  while (left < right) {
    const sum = sorted[left] + sorted[right];
    if (sum === target) return true;
    if (sum < target) left++;
    else right--;
  }
  return false;
}

console.log(hasPairWithSum([1, 3, 4, 7, 11], 11)); // true (4 + 7)
```

## 44: What is the sliding window technique?

A sliding window keeps a range of items in an array or string and moves its edges as it goes. It avoids recalculating the whole range each time. A fixed size window updates its total by adding the new item and removing the old one. A variable size window grows and shrinks to meet a condition. Both are usually O(n).

```javascript
// Largest sum of any run of k numbers in a row
function maxSumWindow(arr, k) {
  let windowSum = 0;
  for (let i = 0; i < k; i++) windowSum += arr[i];
  let best = windowSum;
  for (let i = k; i < arr.length; i++) {
    windowSum += arr[i] - arr[i - k];
    best = Math.max(best, windowSum);
  }
  return best;
}

console.log(maxSumWindow([2, 1, 5, 1, 3, 2], 3)); // 9 (5 + 1 + 3)
```

## 45: What is a greedy algorithm?

A greedy algorithm makes the best choice it can see at each step and never goes back. It is fast and simple, but it only gives the best overall answer for certain problems. Activity selection, where you always pick the task that ends earliest, is a case where greedy is correct. Making change with the coins 1, 3 and 4 for an amount of 6 shows where it fails: greedy picks 4, 1, 1 (three coins), but 3 and 3 needs only two.

## 46: What is dynamic programming?

Dynamic programming (DP) solves a problem by breaking it into overlapping subproblems and saving each answer so it is computed only once. It applies when the problem has optimal substructure, meaning the best answer is built from best answers to smaller parts. Fibonacci is the usual first example. A naive recursive version takes exponential time, while DP takes linear time.

## 47: What is the difference between memoization and tabulation?

Memoization is top down. You write a recursive function and cache each result the first time it is computed. Tabulation is bottom up. You fill a table from the smallest subproblem up to the answer, usually with a loop. Both give the same time complexity. Memoization only computes subproblems that are needed, while tabulation is often easier to optimize for space.

```javascript
function fibMemo(n, memo = new Map()) {
  if (n <= 1) return n;
  if (memo.has(n)) return memo.get(n);
  const value = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
  memo.set(n, value);
  return value;
}

console.log(fibMemo(50)); // 12586269025
```

## 48: How can you reduce the space used by a DP table?

Often each row or entry only depends on a few recent values. In that case you can keep just those values. For Fibonacci, two variables are enough, which brings the space from O(n) down to O(1). The same idea works for many DP problems that use a two dimensional table, where each row only needs the row before it.

```javascript
function fibTab(n) {
  if (n <= 1) return n;
  let prev = 0;
  let curr = 1;
  for (let i = 2; i <= n; i++) {
    [prev, curr] = [curr, prev + curr];
  }
  return curr;
}

console.log(fibTab(10)); // 55
```

## 49: What is space complexity?

Space complexity describes how much extra memory an algorithm needs as the input size n grows. It does not count the input itself. Recursion uses memory for the call stack, so a recursive function that goes n calls deep uses O(n) space even if it stores nothing else. Interviewers often ask for both time and space when you describe an answer.

## 50: What is amortized time complexity?

Amortized analysis gives the average cost of an operation over a long sequence of operations. A dynamic array's push is usually O(1), but every so often it has to copy all its items into a bigger buffer, which is O(n). Spread over many pushes, the average cost is still O(1). The idea is that the expensive steps are rare and the cost is shared out across the cheap ones.

# Moderate Questions (51-100)

## 51: How do you turn a recursive function into an iterative one?

Replace the call stack with an explicit array. Push the starting work onto the array, then loop until it is empty, popping an item and pushing the work that the recursive calls would have done. This removes the risk of stack overflow on deep inputs. Tree traversals are the most common example.

```javascript
// Recursive preorder traversal turned into a loop with an explicit stack
function preorderIterative(root) {
  const out = [];
  const stack = root ? [root] : [];
  while (stack.length > 0) {
    const node = stack.pop();
    out.push(node.value);
    if (node.right) stack.push(node.right); // pushed first, so left is handled first
    if (node.left) stack.push(node.left);
  }
  return out;
}
```

## 52: How do you build a hash table with chaining in JavaScript?

Create an array of buckets. Hash each key to a bucket index, then store the key and value in a list in that bucket. Look up by hashing the key and scanning only that bucket. Resize the array and rehash when the load factor gets too high, so lookups stay close to O(1).

```javascript
class HashTable {
  constructor(size = 8) {
    this.buckets = Array.from({ length: size }, () => []);
    this.count = 0;
  }

  #hash(key) {
    let h = 0;
    for (const ch of String(key)) h = (h * 31 + ch.charCodeAt(0)) >>> 0;
    return h % this.buckets.length;
  }

  set(key, value) {
    const bucket = this.buckets[this.#hash(key)];
    const entry = bucket.find((e) => e.key === key);
    if (entry) {
      entry.value = value;
    } else {
      bucket.push({ key, value });
      this.count++;
    }
  }

  get(key) {
    const entry = this.buckets[this.#hash(key)].find((e) => e.key === key);
    return entry ? entry.value : undefined;
  }
}
```

## 53: What is the load factor and why does it matter?

The load factor is the number of stored entries divided by the number of buckets. When it is low, most buckets hold zero or one item and lookups are fast. When it is high, buckets get long and lookups slow down toward O(n). Most implementations resize when the load factor passes a fixed limit, often around 0.75, and then rehash every key into the new array.

## 54: How do you implement an LRU cache in JavaScript?

An LRU cache removes the least recently used item when it is full. A plain Map is enough, because Map keeps insertion order. On each read, delete the key and set it again so it moves to the end. When the cache is full, delete the first key from the iterator. Get and put are both O(1).

```javascript
class LRUCache {
  constructor(capacity) {
    this.capacity = capacity;
    this.map = new Map();
  }

  get(key) {
    if (!this.map.has(key)) return -1;
    const value = this.map.get(key);
    this.map.delete(key);
    this.map.set(key, value); // mark as most recently used
    return value;
  }

  put(key, value) {
    if (this.map.has(key)) this.map.delete(key);
    this.map.set(key, value);
    if (this.map.size > this.capacity) {
      const oldest = this.map.keys().next().value;
      this.map.delete(oldest);
    }
  }
}

const cache = new LRUCache(2);
cache.put(1, "a");
cache.put(2, "b");
cache.get(1);
cache.put(3, "c"); // evicts key 2
console.log(cache.get(2)); // -1
```

## 55: How do you detect a cycle in a linked list?

Use Floyd's cycle detection, also called the tortoise and hare method. Move one pointer one step at a time and another pointer two steps at a time. If there is a cycle, the fast pointer eventually catches the slow one. If the fast pointer reaches null, the list ends. The time is O(n) and the extra space is O(1).

```javascript
function hasCycle(head) {
  let slow = head;
  let fast = head;
  while (fast !== null && fast.next !== null) {
    slow = slow.next;
    fast = fast.next.next;
    if (slow === fast) return true;
  }
  return false;
}
```

## 56: How do you merge two sorted linked lists?

Create a dummy head node and keep a tail pointer. Compare the front nodes of both lists, attach the smaller one to the tail and advance that list. When one list runs out, attach the rest of the other. The time is O(n + m) and the space is O(1) because the existing nodes are reused.

```javascript
function mergeLists(a, b) {
  const dummy = { next: null };
  let tail = dummy;
  while (a !== null && b !== null) {
    if (a.value <= b.value) {
      tail.next = a;
      a = a.next;
    } else {
      tail.next = b;
      b = b.next;
    }
    tail = tail.next;
  }
  tail.next = a !== null ? a : b;
  return dummy.next;
}
```

## 57: How do you check for balanced brackets with a stack?

Push each opening bracket onto a stack. When you see a closing bracket, check that the top of the stack is its matching opening bracket, and pop it. At the end the stack must be empty. Any mismatch or leftover opening bracket means the string is not balanced. The time is O(n).

```javascript
function isValid(s) {
  const pairs = { ")": "(", "]": "[", "}": "{" };
  const stack = [];
  for (const ch of s) {
    if (ch === "(" || ch === "[" || ch === "{") {
      stack.push(ch);
    } else if (pairs[ch]) {
      if (stack.pop() !== pairs[ch]) return false;
    }
  }
  return stack.length === 0;
}

console.log(isValid("{[()]}")); // true
console.log(isValid("{[(])}")); // false
```

## 58: How do you build a stack that returns its minimum in O(1)?

Keep a second stack that tracks the minimum value at each height. When you push a value, also push the smaller of the new value and the current minimum. When you pop, pop from both stacks. The top of the second stack is always the minimum of the current items.

```javascript
class MinStack {
  #items = [];
  #mins = [];

  push(value) {
    this.#items.push(value);
    const currentMin = this.#mins.length
      ? this.#mins[this.#mins.length - 1]
      : value;
    this.#mins.push(Math.min(value, currentMin));
  }

  pop() {
    this.#mins.pop();
    return this.#items.pop();
  }

  getMin() {
    return this.#mins[this.#mins.length - 1];
  }
}
```

## 59: What is a monotonic stack and what is it used for?

A monotonic stack keeps its items in increasing or decreasing order. When a new value would break the order, you pop the items that are no longer useful. It solves problems such as the next greater element, daily temperatures and the largest rectangle in a histogram. Each item is pushed and popped at most once, so the time is O(n).

```javascript
// For each number, find the next value to its right that is larger (or -1)
function nextGreater(nums) {
  const result = new Array(nums.length).fill(-1);
  const stack = []; // indexes whose values are still waiting for a larger value
  for (let i = 0; i < nums.length; i++) {
    while (stack.length && nums[stack[stack.length - 1]] < nums[i]) {
      result[stack.pop()] = nums[i];
    }
    stack.push(i);
  }
  return result;
}

console.log(nextGreater([2, 1, 2, 4, 3])); // [4, 2, 4, -1, -1]
```

## 60: How do you implement a min heap in JavaScript?

Store the heap in an array. To insert, push the value at the end and move it up while it is smaller than its parent. To remove the top, move the last item to the root and move it down, swapping with its smaller child, until the heap property holds again. Both operations are O(log n).

```javascript
class MinHeap {
  #data = [];

  get size() {
    return this.#data.length;
  }

  peek() {
    return this.#data[0];
  }

  push(value) {
    const data = this.#data;
    data.push(value);
    let i = data.length - 1;
    while (i > 0) {
      const parent = (i - 1) >> 1;
      if (data[parent] <= data[i]) break;
      [data[parent], data[i]] = [data[i], data[parent]];
      i = parent;
    }
  }

  pop() {
    const data = this.#data;
    if (data.length === 0) return undefined;
    const top = data[0];
    const last = data.pop();
    if (data.length > 0) {
      data[0] = last;
      let i = 0;
      while (true) {
        const left = 2 * i + 1;
        const right = 2 * i + 2;
        let smallest = i;
        if (left < data.length && data[left] < data[smallest]) smallest = left;
        if (right < data.length && data[right] < data[smallest])
          smallest = right;
        if (smallest === i) break;
        [data[i], data[smallest]] = [data[smallest], data[i]];
        i = smallest;
      }
    }
    return top;
  }
}
```

## 61: How do you find the k largest numbers in a list?

The simplest way is to sort the list and take the last k items, which is O(n log n). A better way for large lists is to keep a min heap of size k. For each number, push it, and if the heap grows past k, pop the smallest. At the end the heap holds the k largest values in O(n log k) time. This works well when the data is a stream that does not fit in memory.

## 62: What is the difference between a heap and a binary search tree?

A heap only guarantees that a parent is smaller (min heap) or larger (max heap) than its children. It does not order siblings, so you cannot search for an arbitrary value fast. A binary search tree orders values across the whole tree, so search, insert and delete are O(log n) when balanced. A heap is best for getting the minimum or maximum repeatedly, and a BST is best for ordered lookups.

## 63: How do you traverse a binary tree level by level?

Use a queue. Start with the root. For each level, record the number of nodes in the queue, then process exactly that many nodes and add their children to the queue. Each group of processed nodes forms one level. The time is O(n).

```javascript
function levelOrder(root) {
  if (root === null) return [];
  const levels = [];
  let queue = [root];
  while (queue.length > 0) {
    const values = [];
    const next = [];
    for (const node of queue) {
      values.push(node.value);
      if (node.left) next.push(node.left);
      if (node.right) next.push(node.right);
    }
    levels.push(values);
    queue = next;
  }
  return levels;
}
```

## 64: How do you find the height of a binary tree?

Use recursion. An empty tree has height 0. Otherwise, the height is 1 plus the larger height of the left and right subtrees. Each node is visited once, so the time is O(n). The space is O(h) for the call stack, where h is the height.

```javascript
function height(node) {
  if (node === null) return 0;
  return 1 + Math.max(height(node.left), height(node.right));
}
```

## 65: How do you check whether a tree is a valid binary search tree?

Checking only each node against its direct children is not enough. Each node must fall inside a range of allowed values, which is set by its ancestors. Pass a minimum and maximum down the recursion. The left child gets the current node as its new maximum, and the right child gets it as its new minimum.

```javascript
function isValidBST(node, min = -Infinity, max = Infinity) {
  if (node === null) return true;
  if (node.value <= min || node.value >= max) return false;
  return (
    isValidBST(node.left, min, node.value) &&
    isValidBST(node.right, node.value, max)
  );
}
```

## 66: How do you find the lowest common ancestor of two nodes in a BST?

Start at the root. If both values are smaller than the current node, the answer is in the left subtree. If both are larger, it is in the right subtree. Otherwise the current node splits the two values, so it is the lowest common ancestor. This takes O(h) time, where h is the height of the tree.

```javascript
function lowestCommonAncestor(root, p, q) {
  let node = root;
  while (node !== null) {
    if (p < node.value && q < node.value) node = node.left;
    else if (p > node.value && q > node.value) node = node.right;
    else return node;
  }
  return null;
}
```

## 67: What are self balancing trees and why are they needed?

A plain BST can become a long chain if values arrive in sorted order, and then every operation is O(n). Self balancing trees such as AVL trees and red black trees fix the shape after each insert or delete, using rotations. This keeps the height at O(log n). Red black trees are used in many language libraries for ordered maps, and they need fewer rotations than AVL trees.

## 68: How do you detect a cycle in a directed graph?

Use DFS with three colors. White means not visited, gray means on the current DFS path, and black means finished. If DFS reaches a gray node, it has found a back edge, which means a cycle. Undirected graphs are different: there you track the parent of each node instead.

```javascript
function hasCycle(graph) {
  const state = new Map(); // undefined = white, 'gray', 'black'
  function visit(node) {
    if (state.get(node) === "gray") return true;
    if (state.get(node) === "black") return false;
    state.set(node, "gray");
    for (const next of graph.get(node) ?? []) {
      if (visit(next)) return true;
    }
    state.set(node, "black");
    return false;
  }
  for (const node of graph.keys()) {
    if (visit(node)) return true;
  }
  return false;
}
```

## 69: What is topological sort and how do you compute it?

A topological sort puts the vertices of a directed acyclic graph in an order where every edge goes forward. It is used for build order, task scheduling and package installs. Kahn's algorithm does it with in-degrees: start with vertices that have no incoming edges, remove them, and reduce the in-degree of their neighbors. If not all vertices are output, the graph has a cycle.

```javascript
function topoSort(graph) {
  const inDegree = new Map();
  for (const [node, edges] of graph) {
    if (!inDegree.has(node)) inDegree.set(node, 0);
    for (const next of edges) {
      inDegree.set(next, (inDegree.get(next) ?? 0) + 1);
    }
  }
  const queue = [...inDegree].filter(([, d]) => d === 0).map(([node]) => node);
  const order = [];
  let head = 0;
  while (head < queue.length) {
    const node = queue[head++];
    order.push(node);
    for (const next of graph.get(node) ?? []) {
      inDegree.set(next, inDegree.get(next) - 1);
      if (inDegree.get(next) === 0) queue.push(next);
    }
  }
  if (order.length !== inDegree.size) throw new Error("Graph has a cycle");
  return order;
}

const deps = new Map([
  ["app", ["lib"]],
  ["lib", ["utils"]],
  ["utils", []],
]);
console.log(topoSort(deps)); // ['app', 'lib', 'utils']
```

## 70: How does Dijkstra's algorithm work?

Dijkstra's algorithm finds the shortest path from one source to every other vertex when all edge weights are zero or positive. It keeps a distance for each vertex, starting at infinity except the source. Each step takes the unvisited vertex with the smallest distance and relaxes its edges, which means it updates a neighbor's distance if going through this vertex is shorter. With a min heap the time is O((V + E) log V).

## 71: When does Dijkstra fail and what do you use instead?

Dijkstra assumes that once a vertex is picked, its distance cannot get shorter. A negative edge breaks that assumption. Use Bellman-Ford, which relaxes every edge up to V minus 1 times, and it can also report a negative cycle. It takes O(V times E) time. For a graph with negative edges and many sources, Johnson's algorithm reweights the edges and then uses Dijkstra.

## 72: How do you find the number of islands in a grid?

Scan every cell. When you find land that has not been visited, count one island and run a DFS or BFS from that cell to mark every connected land cell. Each cell is visited once, so the time is O(rows times cols).

```javascript
function numIslands(grid) {
  const rows = grid.length;
  const cols = rows ? grid[0].length : 0;
  let count = 0;

  function sink(r, c) {
    if (r < 0 || c < 0 || r >= rows || c >= cols) return;
    if (grid[r][c] !== "1") return;
    grid[r][c] = "0";
    sink(r + 1, c);
    sink(r - 1, c);
    sink(r, c + 1);
    sink(r, c - 1);
  }

  for (let r = 0; r < rows; r++) {
    for (let c = 0; c < cols; c++) {
      if (grid[r][c] === "1") {
        count++;
        sink(r, c);
      }
    }
  }
  return count;
}
```

## 73: How do you find the shortest path in an unweighted grid?

Use BFS from the start cell, moving in four directions and skipping walls and visited cells. Store the distance with each cell in the queue. The first time you reach the target, its distance is the shortest number of steps. This is O(rows times cols), because each cell is visited once.

## 74: What is union find (disjoint set union)?

Union find keeps groups of elements that are connected. It supports two operations: find, which returns the group representative of an item, and union, which merges two groups. With path compression and union by rank or size, each operation is nearly O(1), more precisely the inverse Ackermann function. It is used in Kruskal's algorithm and for detecting cycles in undirected graphs.

```javascript
class UnionFind {
  constructor(n) {
    this.parent = Array.from({ length: n }, (_, i) => i);
    this.size = new Array(n).fill(1);
  }

  find(x) {
    if (this.parent[x] !== x) this.parent[x] = this.find(this.parent[x]); // path compression
    return this.parent[x];
  }

  union(a, b) {
    let rootA = this.find(a);
    let rootB = this.find(b);
    if (rootA === rootB) return false;
    if (this.size[rootA] < this.size[rootB]) [rootA, rootB] = [rootB, rootA];
    this.parent[rootB] = rootA;
    this.size[rootA] += this.size[rootB];
    return true;
  }
}
```

## 75: How do Kruskal's and Prim's algorithms differ?

Both find a minimum spanning tree of a connected weighted graph. Kruskal sorts all edges by weight and adds each edge that does not form a cycle, using union find to check this. It works well for sparse graphs. Prim grows one tree from a starting vertex and always adds the cheapest edge that leaves the tree, usually with a min heap. It works well for dense graphs. Both give a correct minimum spanning tree.

## 76: How do you write quick sort in JavaScript?

This version is easy to read. It picks the first item as the pivot and builds two new arrays, one with smaller items and one with the rest. It returns the sorted smaller side, the pivot and the sorted larger side. It creates new arrays at every level, so it uses more memory than an in-place version, but it shows the idea clearly.

```javascript
function quickSort(arr) {
  if (arr.length <= 1) return arr;
  const [pivot, ...rest] = arr;
  const smaller = rest.filter((x) => x < pivot);
  const larger = rest.filter((x) => x >= pivot);
  return [...quickSort(smaller), pivot, ...quickSort(larger)];
}

console.log(quickSort([5, 2, 9, 1, 5, 6])); // [1, 2, 5, 5, 6, 9]
```

## 77: How do you write merge sort in JavaScript?

Split the array in half, sort each half recursively, and merge the two sorted results. The merge step uses <= when it compares, so equal items keep their order and the sort is stable. The time is O(n log n) in every case.

```javascript
function mergeSort(arr) {
  if (arr.length <= 1) return arr;
  const mid = Math.floor(arr.length / 2);
  const left = mergeSort(arr.slice(0, mid));
  const right = mergeSort(arr.slice(mid));

  const out = [];
  let i = 0;
  let j = 0;
  while (i < left.length && j < right.length) {
    if (left[i] <= right[j]) out.push(left[i++]);
    else out.push(right[j++]);
  }
  return out.concat(left.slice(i), right.slice(j));
}

console.log(mergeSort([38, 27, 43, 3, 9, 82, 10])); // [3, 9, 10, 27, 38, 43, 82]
```

## 78: When can you sort faster than O(n log n)?

Comparison sorts such as quick sort and merge sort cannot go below O(n log n) in the worst case. Counting sort and radix sort do better when the keys are integers in a small known range. Counting sort counts how many times each value appears and runs in O(n + k), where k is the range. Radix sort sorts by one digit at a time, from least significant to most significant, using a stable sort for each digit, and takes O(d(n + b)) time for d digits in base b.

## 79: What is binary search on the answer?

Sometimes you do not have a sorted array to search. Instead you have a yes or no question that gets true above some threshold, such as the smallest speed that finishes all tasks in time. Search the range of possible answers with binary search, and check each middle value with the yes or no test. This turns an unknown answer into O(log range) checks, each of which costs as much as the test itself.

```javascript
// Integer square root: the largest x where x * x <= n
function integerSqrt(n) {
  let low = 0;
  let high = n;
  let answer = 0;
  while (low <= high) {
    const mid = Math.floor((low + high) / 2);
    if (mid * mid <= n) {
      answer = mid;
      low = mid + 1;
    } else {
      high = mid - 1;
    }
  }
  return answer;
}

console.log(integerSqrt(17)); // 4
```

## 80: What is a lower bound search?

A lower bound search finds the first index where the value is greater than or equal to the target in a sorted array. It returns the array length if no value qualifies. This is the same as the C++ std::lower_bound idea. It is useful when values repeat, because plain binary search may return any matching index.

```javascript
function lowerBound(arr, target) {
  let low = 0;
  let high = arr.length;
  while (low < high) {
    const mid = Math.floor((low + high) / 2);
    if (arr[mid] < target) low = mid + 1;
    else high = mid;
  }
  return low;
}

console.log(lowerBound([1, 2, 2, 2, 5], 2)); // 1
console.log(lowerBound([1, 2, 2, 2, 5], 6)); // 5
```

## 81: How do you solve two sum with a hash table?

For each number, compute the value it needs to reach the target and check whether that value was already seen. If it was, you have a pair. If not, store the current number and its index. This runs in O(n) time with O(n) extra space, compared with O(n^2) for checking every pair.

```javascript
function twoSum(nums, target) {
  const seen = new Map();
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    if (seen.has(need)) return [seen.get(need), i];
    seen.set(nums[i], i);
  }
  return null;
}

console.log(twoSum([2, 7, 11, 15], 9)); // [0, 1]
```

## 82: How do you find the longest substring without repeating characters?

Use a sliding window with a map of the last position of each character. Move the left edge forward when you see a character that is already inside the window. Track the best window length as you go. This is O(n) because each character enters and leaves the window once.

```javascript
function lengthOfLongestSubstring(s) {
  const lastSeen = new Map();
  let start = 0;
  let best = 0;
  for (let i = 0; i < s.length; i++) {
    const ch = s[i];
    if (lastSeen.has(ch) && lastSeen.get(ch) >= start) {
      start = lastSeen.get(ch) + 1;
    }
    lastSeen.set(ch, i);
    best = Math.max(best, i - start + 1);
  }
  return best;
}

console.log(lengthOfLongestSubstring("abcabcbb")); // 3
```

## 83: How do you find the container that holds the most water?

Put one pointer at each end of the array. The area is the smaller height times the distance between the pointers. Move the pointer that points at the shorter line, because the shorter line limits the area and moving the taller one can only make the distance smaller. This is O(n) time and O(1) space.

```javascript
function maxArea(height) {
  let left = 0;
  let right = height.length - 1;
  let best = 0;
  while (left < right) {
    const area = Math.min(height[left], height[right]) * (right - left);
    best = Math.max(best, area);
    if (height[left] < height[right]) left++;
    else right--;
  }
  return best;
}

console.log(maxArea([1, 8, 6, 2, 5, 4, 8, 3, 7])); // 49
```

## 84: How do you solve 3Sum?

Sort the array first. Fix one number, then use two pointers on the rest to find pairs that add up to the negative of that number. Skip repeated values so the same triplet is not returned twice. The time is O(n^2) after the sort.

```javascript
function threeSum(nums) {
  const sorted = [...nums].sort((a, b) => a - b);
  const result = [];
  for (let i = 0; i < sorted.length - 2; i++) {
    if (i > 0 && sorted[i] === sorted[i - 1]) continue;
    let left = i + 1;
    let right = sorted.length - 1;
    while (left < right) {
      const sum = sorted[i] + sorted[left] + sorted[right];
      if (sum === 0) {
        result.push([sorted[i], sorted[left], sorted[right]]);
        while (left < right && sorted[left] === sorted[left + 1]) left++;
        while (left < right && sorted[right] === sorted[right - 1]) right--;
        left++;
        right--;
      } else if (sum < 0) {
        left++;
      } else {
        right--;
      }
    }
  }
  return result;
}

console.log(threeSum([-1, 0, 1, 2, -1, -4])); // [[-1, -1, 2], [-1, 0, 1]]
```

## 85: How do you solve the coin change problem with dynamic programming?

To find the fewest coins that make an amount, let dp[a] be the fewest coins for amount a. Start with dp[0] = 0 and every other entry at infinity. For each amount, try each coin and use dp[a - coin] + 1 if it is better. If the answer is still infinity, the amount cannot be made. This takes O(amount times coins) time.

```javascript
function minCoins(coins, amount) {
  const dp = new Array(amount + 1).fill(Infinity);
  dp[0] = 0;
  for (let a = 1; a <= amount; a++) {
    for (const coin of coins) {
      if (coin <= a && dp[a - coin] + 1 < dp[a]) {
        dp[a] = dp[a - coin] + 1;
      }
    }
  }
  return dp[amount] === Infinity ? -1 : dp[amount];
}

console.log(minCoins([1, 3, 4], 6)); // 2 (3 + 3)
```

## 86: How do you find the longest common subsequence of two strings?

A subsequence keeps the order of the characters but does not need them to be next to each other. Let dp[i][j] be the answer for the first i characters of one string and the first j of the other. If the characters match, add one to the diagonal value. Otherwise take the larger of the value above and the value to the left. The time and space are O(m times n).

```javascript
function longestCommonSubsequence(a, b) {
  const m = a.length;
  const n = b.length;
  const dp = Array.from({ length: m + 1 }, () => new Array(n + 1).fill(0));
  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (a[i - 1] === b[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1] + 1;
      } else {
        dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
      }
    }
  }
  return dp[m][n];
}

console.log(longestCommonSubsequence("abcde", "ace")); // 3
```

## 87: How do you solve the 0/1 knapsack problem?

You have items with a weight and a value, and a bag with a capacity. Each item can be taken at most once. Use a one dimensional array where best[w] is the best value for capacity w. For each item, loop the capacity from high to low, so an item is not counted twice. The time is O(items times capacity).

```javascript
function knapsack(items, capacity) {
  const best = new Array(capacity + 1).fill(0);
  for (const { weight, value } of items) {
    for (let w = capacity; w >= weight; w--) {
      best[w] = Math.max(best[w], best[w - weight] + value);
    }
  }
  return best[capacity];
}

const items = [
  { weight: 1, value: 1 },
  { weight: 3, value: 4 },
  { weight: 4, value: 5 },
  { weight: 5, value: 7 },
];
console.log(knapsack(items, 7)); // 9 (weights 3 and 4)
```

## 88: What is edit distance and where is it used?

Edit distance, also called Levenshtein distance, is the fewest insertions, deletions and replacements needed to turn one string into another. A table dp[i][j] holds the distance between the first i characters of one string and the first j of the other. Each cell takes the minimum of three choices. Spell checkers, fuzzy search and diff tools use this idea. The time is O(m times n).

## 89: How do you solve the house robber problem?

You cannot rob two houses that are next to each other, and you want the most money. Keep two running values: the best total if you rob the current house, and the best total if you skip it. Each new house updates both values. This is O(n) time and O(1) space.

```javascript
function rob(nums) {
  let take = 0;
  let skip = 0;
  for (const money of nums) {
    [take, skip] = [skip + money, Math.max(skip, take)];
  }
  return Math.max(take, skip);
}

console.log(rob([2, 7, 9, 3, 1])); // 12 (2 + 9 + 1)
```

## 90: How do you generate all subsets of a list?

Use backtracking. Walk through the items and at each step decide whether to include the current item. Record the current path every time you enter a call, so you get every subset, including the empty one. A list of n items gives 2^n subsets.

```javascript
function subsets(nums) {
  const result = [];
  function build(start, current) {
    result.push([...current]);
    for (let i = start; i < nums.length; i++) {
      current.push(nums[i]);
      build(i + 1, current);
      current.pop();
    }
  }
  build(0, []);
  return result;
}

console.log(subsets([1, 2, 3]).length); // 8
```

## 91: How do you generate all permutations of a list?

Use backtracking with a used flag for each item. At each step, pick any unused item, add it to the path, recurse, then remove it and mark it unused again. When the path has the same length as the input, save a copy. A list of n distinct items has n! permutations.

```javascript
function permutations(nums) {
  const result = [];
  const used = new Array(nums.length).fill(false);
  const current = [];
  function build() {
    if (current.length === nums.length) {
      result.push([...current]);
      return;
    }
    for (let i = 0; i < nums.length; i++) {
      if (used[i]) continue;
      used[i] = true;
      current.push(nums[i]);
      build();
      current.pop();
      used[i] = false;
    }
  }
  build();
  return result;
}

console.log(permutations([1, 2, 3]).length); // 6
```

## 92: How do you find all combinations that add up to a target?

Use backtracking with a start index, so you only move forward through the candidates and do not repeat the same set in a different order. Each candidate can be used again, so the recursive call keeps the same start index. Stop a branch when the remaining value becomes zero, and skip any candidate that is bigger than what is left.

```javascript
function combinationSum(candidates, target) {
  const result = [];
  function search(start, remaining, path) {
    if (remaining === 0) {
      result.push([...path]);
      return;
    }
    for (let i = start; i < candidates.length; i++) {
      if (candidates[i] > remaining) continue;
      path.push(candidates[i]);
      search(i, remaining - candidates[i], path);
      path.pop();
    }
  }
  search(0, target, []);
  return result;
}

console.log(combinationSum([2, 3, 6, 7], 7)); // [[2, 2, 3], [7]]
```

## 93: How do you merge overlapping intervals?

Sort the intervals by their start value. Walk through them and compare each one with the last merged interval. If it starts before or when the last one ends, extend the end of the last interval. Otherwise start a new one. The time is O(n log n), mostly for the sort.

```javascript
function mergeIntervals(intervals) {
  const sorted = [...intervals].sort((a, b) => a[0] - b[0]);
  const merged = [];
  for (const [start, end] of sorted) {
    const last = merged[merged.length - 1];
    if (last && start <= last[1]) {
      last[1] = Math.max(last[1], end);
    } else {
      merged.push([start, end]);
    }
  }
  return merged;
}

console.log(
  mergeIntervals([
    [1, 3],
    [2, 6],
    [8, 10],
    [15, 18],
  ]),
);
// [[1, 6], [8, 10], [15, 18]]
```

## 94: How does the jump game work with a greedy approach?

Each value tells how far you can jump from that index. Track the farthest index you can reach so far. If you reach an index beyond that farthest point, you are stuck. Otherwise, keep extending the farthest point. This is O(n) time and O(1) space, and you never need to try every jump.

```javascript
function canJump(nums) {
  let reach = 0;
  for (let i = 0; i < nums.length; i++) {
    if (i > reach) return false;
    reach = Math.max(reach, i + nums[i]);
  }
  return true;
}

console.log(canJump([2, 3, 1, 1, 4])); // true
console.log(canJump([3, 2, 1, 0, 4])); // false
```

## 95: What are prefix sums and when do you use them?

A prefix sum array stores the total of all values up to each index. Once it is built in O(n), you can get the sum of any range in O(1) by subtracting two entries. This is useful when you ask many range sum questions on the same data that does not change. Prefix sums also help with counting subarrays that sum to a target.

```javascript
function buildPrefix(nums) {
  const prefix = [0];
  for (const n of nums) prefix.push(prefix[prefix.length - 1] + n);
  return prefix;
}

// Sum of the values from index l to index r, inclusive
function rangeSum(prefix, l, r) {
  return prefix[r + 1] - prefix[l];
}

const p = buildPrefix([3, 1, 4, 1, 5]);
console.log(rangeSum(p, 1, 3)); // 6 (1 + 4 + 1)
```

## 96: What is Kadane's algorithm?

Kadane's algorithm finds the largest sum of a contiguous subarray in O(n) time. Track the best sum that ends at the current index. At each value, either start a new subarray there or extend the previous one, whichever gives the larger sum. Keep the largest of these values seen so far.

```javascript
function maxSubarraySum(nums) {
  let best = nums[0];
  let current = nums[0];
  for (let i = 1; i < nums.length; i++) {
    current = Math.max(nums[i], current + nums[i]);
    best = Math.max(best, current);
  }
  return best;
}

console.log(maxSubarraySum([-2, 1, -3, 4, -1, 2, 1, -5, 4])); // 6
```

## 97: How do you find the single number when every other number appears twice?

Use the XOR operator. XORing a number with itself gives 0, and XORing 0 with a number gives that number. So XOR across the whole list cancels every pair and leaves the single value. This uses O(n) time and O(1) space. Bit tricks like this often appear in interviews because they show that you know how numbers are stored.

```javascript
function singleNumber(nums) {
  let result = 0;
  for (const n of nums) result ^= n;
  return result;
}

console.log(singleNumber([4, 1, 2, 1, 2])); // 4
```

## 98: How do you rotate an array in place?

Rotating right by k is the same as reversing the whole array, then reversing the first k items, then reversing the rest. Reversing is done in place with two pointers. Take k modulo the length first, so a large k does not do extra work. The time is O(n) and the space is O(1).

```javascript
function rotate(nums, k) {
  const n = nums.length;
  const shift = k % n;
  const reverse = (l, r) => {
    while (l < r) {
      [nums[l], nums[r]] = [nums[r], nums[l]];
      l++;
      r--;
    }
  };
  reverse(0, n - 1);
  reverse(0, shift - 1);
  reverse(shift, n - 1);
  return nums;
}

console.log(rotate([1, 2, 3, 4, 5, 6, 7], 3)); // [5, 6, 7, 1, 2, 3, 4]
```

## 99: How do you delete a node from a binary search tree?

There are three cases. A leaf is removed directly. A node with one child is replaced by that child. A node with two children is replaced by its in-order successor, which is the smallest value in its right subtree, and then that successor is removed from the right subtree. Each step follows one path down the tree, so the time is O(h).

## 100: How do you choose the right data structure for a problem?

Start by listing the operations you need most often and how fast each one must be. Need fast lookup by key? Use a hash table. Need the smallest or largest item again and again? Use a heap. Need items in sorted order with range queries? Use a balanced tree or a sorted array. Need first in first out order? Use a queue. Then check the memory limit and whether the data changes often. Saying this out loud shows the interviewer how you think.

# Advanced Questions (101-150)

## 101: Why does growing a dynamic array by a fixed amount give a poor result, and why does doubling work?

If the array grows by a fixed amount, say 100 slots each time, a long sequence of pushes copies the data again and again. The total copying cost grows like n^2 / 100, so each push costs O(n) on average. If the capacity doubles each time, the total copying over n pushes is less than 2n, which gives amortized O(1) per push. Engines use a geometric growth factor for this reason, and the exact factor varies between runtimes.

## 102: How does a hash table resize, and why can a single insert be slow?

When the load factor passes its limit, the table allocates a bigger bucket array and moves every entry into it. That move costs O(n) for a single insert, which is a spike in latency. Averaged over many inserts, the cost is still O(1). Some systems avoid the spike by moving a few entries on each operation (incremental rehashing), so no single call pays the full cost.

## 103: What is a hash flooding attack and how do you defend against it?

If an attacker knows the hash function, they can pick many keys that all land in the same bucket. Lookups then become O(n), and a server that stores request parameters in a hash table can be slowed down a lot. The defense is a keyed or randomized hash, where a secret seed is chosen when the table is created, so the attacker cannot predict the buckets. Language runtimes and web frameworks use this approach for their maps.

## 104: How do rotations keep an AVL tree balanced?

After an insert or delete, the heights of the two subtrees of a node can differ by at most 1 in a valid AVL tree. If they differ by 2, the tree rotates to fix it. The four cases are left, right, left right and right left. A right rotation lifts the left child above its parent, and it only changes a few pointers. Each insert needs at most two rotations, so the tree stays at height O(log n).

```javascript
// Right rotation around node y. Returns the new subtree root.
function rotateRight(y) {
  const x = y.left;
  y.left = x.right;
  x.right = y;
  return x;
}
```

## 105: Why do databases use B-trees instead of binary search trees?

Databases read data in fixed size pages from disk, and a disk read is far slower than a memory access. A B-tree node holds hundreds of keys, so each node fits in one page and the tree has very few levels. A binary tree with a million keys can have about 20 levels, while a B-tree with a high fanout might have 3 or 4. Fewer levels means fewer disk reads per lookup. B-trees also keep keys sorted for range scans.

## 106: What is a skip list and where is it used?

A skip list is a linked list with extra forward pointers on some nodes, arranged in layers. Each node gets a random height, and higher layers skip over more items, like express lanes. Search, insert and delete take O(log n) on average without any rebalancing. Some databases and concurrent maps use skip lists because insertions are simpler to make safe with threads than tree rotations.

## 107: How do you build a segment tree for range sums with point updates?

A segment tree stores the sum of each range in a tree. This version uses a flat array of size 2n, where the leaves are at positions n to 2n - 1, and each parent is the sum of its two children. A range query covers the half open range [l, r) and takes O(log n) time. A point update also takes O(log n) time.

```javascript
class SegmentTree {
  constructor(nums) {
    this.n = nums.length;
    this.tree = new Array(2 * this.n).fill(0);
    for (let i = 0; i < this.n; i++) this.tree[this.n + i] = nums[i];
    for (let i = this.n - 1; i > 0; i--) {
      this.tree[i] = this.tree[2 * i] + this.tree[2 * i + 1];
    }
  }

  update(i, value) {
    let pos = i + this.n;
    this.tree[pos] = value;
    for (pos >>= 1; pos >= 1; pos >>= 1) {
      this.tree[pos] = this.tree[2 * pos] + this.tree[2 * pos + 1];
    }
  }

  // Sum of values in [l, r)
  query(l, r) {
    let sum = 0;
    for (l += this.n, r += this.n; l < r; l >>= 1, r >>= 1) {
      if (l & 1) sum += this.tree[l++];
      if (r & 1) sum += this.tree[--r];
    }
    return sum;
  }
}

const st = new SegmentTree([1, 2, 3, 4]);
console.log(st.query(1, 3)); // 5 (2 + 3)
st.update(2, 10);
console.log(st.query(0, 4)); // 17
```

## 108: What is a Fenwick tree (binary indexed tree) and how does it differ from a segment tree?

A Fenwick tree stores prefix sums in a flat array, where each index covers a range whose length is the lowest set bit of the index. It supports point updates and prefix sum queries in O(log n), and it uses less code and memory than a segment tree. A segment tree is more flexible: it can handle any associative operation, such as min or max, and range updates with lazy propagation. A Fenwick tree works best for sums and counts.

```javascript
class FenwickTree {
  constructor(n) {
    this.tree = new Array(n + 1).fill(0);
  }

  // Add delta to the value at index i (0 based)
  add(i, delta) {
    for (let k = i + 1; k < this.tree.length; k += k & -k)
      this.tree[k] += delta;
  }

  // Sum of the values at indexes 0 through i
  prefixSum(i) {
    let sum = 0;
    for (let k = i + 1; k > 0; k -= k & -k) sum += this.tree[k];
    return sum;
  }
}

const bit = new FenwickTree(5);
bit.add(0, 3);
bit.add(1, 2);
bit.add(2, 5);
console.log(bit.prefixSum(1)); // 5
```

## 109: How do LSM trees differ from B-trees?

A B-tree updates pages in place, so a write can cause several random disk writes. A log structured merge tree (LSM tree) writes new data to memory first, flushes it to disk as sorted files, and merges those files in the background. Writes are fast because they are sequential. Reads may have to check several files, so they are slower, and compaction uses extra disk work. Many modern write heavy stores, such as RocksDB and Cassandra, use LSM trees.

## 110: What is a Bloom filter and what are its trade-offs?

A Bloom filter is a bit array plus several hash functions. Adding an item sets one bit for each hash. Checking an item returns false if any of its bits is 0, which means it was definitely not added. It returns true if all bits are 1, which means it was probably added. It can give false positives but never false negatives, and it cannot delete items. It is useful for skipping disk reads or checking whether a URL was seen before.

```javascript
class BloomFilter {
  constructor(size = 1024, hashCount = 3) {
    this.size = size;
    this.hashCount = hashCount;
    this.bits = new Uint8Array(size);
  }

  #hashes(item) {
    const str = String(item);
    const out = [];
    for (let seed = 0; seed < this.hashCount; seed++) {
      let h = (2166136261 ^ seed) >>> 0; // FNV-1a with a seed
      for (const ch of str) {
        h ^= ch.charCodeAt(0);
        h = Math.imul(h, 16777619);
      }
      out.push((h >>> 0) % this.size);
    }
    return out;
  }

  add(item) {
    for (const i of this.#hashes(item)) this.bits[i] = 1;
  }

  mightContain(item) {
    return this.#hashes(item).every((i) => this.bits[i] === 1);
  }
}

const seen = new BloomFilter();
seen.add("https://example.com/a");
console.log(seen.mightContain("https://example.com/a")); // true
```

## 111: How does consistent hashing work?

Plain modulo hashing (hash % number of servers) moves almost every key when a server is added or removed. Consistent hashing places servers and keys on a ring of hash values. A key belongs to the first server clockwise from its position. When a server joins or leaves, only the keys between it and its neighbor move. Virtual nodes, several points per server on the ring, spread the load more evenly.

## 112: What is a suffix array and how does it compare with a suffix tree?

A suffix tree stores every suffix of a string in a compressed trie, and it answers substring queries in O(m) time, where m is the length of the pattern. It needs a lot of memory. A suffix array is a sorted array of the starting positions of all suffixes, usually paired with an LCP array. It uses much less memory and can answer substring queries with binary search. Both are used in bioinformatics and text indexes.

## 113: How does the KMP string search algorithm work?

Naive string search can take O(n times m) time because it starts over after each mismatch. KMP precomputes, for each position in the pattern, the length of the longest proper prefix that is also a suffix (the LPS table). When a mismatch happens, it uses that table to continue from the best position without moving back in the text. The total time is O(n + m).

```javascript
function kmpSearch(text, pattern) {
  const lps = new Array(pattern.length).fill(0);
  for (let i = 1, len = 0; i < pattern.length;) {
    if (pattern[i] === pattern[len]) {
      lps[i++] = ++len;
    } else if (len > 0) {
      len = lps[len - 1];
    } else {
      lps[i++] = 0;
    }
  }

  const matches = [];
  for (let i = 0, j = 0; i < text.length;) {
    if (text[i] === pattern[j]) {
      i++;
      j++;
      if (j === pattern.length) {
        matches.push(i - j);
        j = lps[j - 1];
      }
    } else if (j > 0) {
      j = lps[j - 1];
    } else {
      i++;
    }
  }
  return matches;
}

console.log(kmpSearch("abababca", "abab")); // [0, 2]
```

## 114: How does Rabin-Karp string matching use hashing?

Rabin-Karp computes a hash of the pattern and a rolling hash of each window of the text with the same length. When the rolling hash matches, it compares the actual characters to rule out a collision. The rolling hash is updated in O(1) by removing the leftmost character and adding the new one. The average time is O(n + m), but the worst case is O(n times m) if there are many collisions. It is useful for searching many patterns at once, such as plagiarism checks.

## 115: How does the A* search algorithm improve on Dijkstra?

A* adds a heuristic estimate of the remaining distance to the goal. It picks the next node by the cost so far plus the estimate, so it explores fewer nodes when the goal is far away. The heuristic must never overestimate the true distance, which is called admissible. With an admissible heuristic, the first time A* reaches the goal, the path it found is the shortest. Route planning on maps often uses straight line distance as the heuristic.

## 116: How does Floyd-Warshall find all pairs shortest paths?

Floyd-Warshall starts with the direct edge weights between every pair of vertices. For each possible middle vertex k, it checks whether going from i to k and then to j is shorter than the current i to j distance. After all k values have been tried, the table holds the shortest distance for every pair. It handles negative edges (but not negative cycles), and it runs in O(V^3) time.

```javascript
function floydWarshall(n, edges) {
  const dist = Array.from({ length: n }, (_, i) =>
    Array.from({ length: n }, (_, j) => (i === j ? 0 : Infinity)),
  );
  for (const [u, v, w] of edges) {
    dist[u][v] = Math.min(dist[u][v], w);
  }
  for (let k = 0; k < n; k++) {
    for (let i = 0; i < n; i++) {
      for (let j = 0; j < n; j++) {
        if (dist[i][k] + dist[k][j] < dist[i][j]) {
          dist[i][j] = dist[i][k] + dist[k][j];
        }
      }
    }
  }
  return dist;
}

const d = floydWarshall(3, [
  [0, 1, 4],
  [1, 2, 1],
  [0, 2, 7],
]);
console.log(d[0][2]); // 5 (0 to 1 to 2)
```

## 117: How does Bellman-Ford detect a negative cycle?

Bellman-Ford relaxes every edge V minus 1 times. A shortest path uses at most V minus 1 edges, so after that many rounds all distances should be final. If one more pass can still shorten a distance, the graph has a negative cycle reachable from the source. The time is O(V times E). The check after the main loop is the key step, and it is easy to forget it.

```javascript
function bellmanFord(n, edges, source) {
  const dist = new Array(n).fill(Infinity);
  dist[source] = 0;
  for (let round = 0; round < n - 1; round++) {
    let changed = false;
    for (const [u, v, w] of edges) {
      if (dist[u] + w < dist[v]) {
        dist[v] = dist[u] + w;
        changed = true;
      }
    }
    if (!changed) break;
  }
  for (const [u, v, w] of edges) {
    if (dist[u] + w < dist[v]) throw new Error("Negative cycle detected");
  }
  return dist;
}
```

## 118: What is the maximum flow problem and how is it solved?

Maximum flow asks how much material can move from a source to a sink through a network where each edge has a capacity. The Ford-Fulkerson method repeatedly finds a path with spare capacity and pushes flow along it. Edmonds-Karp does this with BFS, which gives O(V times E^2) time. Max flow is used for matching problems, network reliability and project allocation. By the max flow min cut theorem, the maximum flow equals the capacity of the smallest cut.

## 119: What are strongly connected components and how are they found?

A strongly connected component is a set of vertices in a directed graph where every vertex can reach every other one. Tarjan's algorithm finds them in one DFS pass by tracking discovery times and the lowest reachable time, using a stack. Kosaraju's algorithm uses two DFS passes, one on the graph and one on its reverse. Both run in O(V + E). Condensing each component into one node gives a DAG, which is useful for dependency analysis.

## 120: What does NP-complete mean and why does it matter in interviews?

A problem is in NP if a proposed answer can be checked in polynomial time. A problem is NP-complete if it is in NP and every other NP problem can be reduced to it in polynomial time. Traveling salesman, subset sum and graph coloring are NP-complete, so no known algorithm solves all cases quickly. In an interview, the useful move is to recognize this, then propose an exact method for small inputs, a heuristic, or an approximation algorithm.

## 121: What is an approximation algorithm?

An approximation algorithm gives an answer that is guaranteed to be within some factor of the best possible answer, and it runs in polynomial time. For example, a simple greedy method for vertex cover picks both ends of an uncovered edge, which gives a cover at most twice the optimal size. Approximation is the right tool when the exact answer is too slow and a provable bound is needed. A heuristic may be faster in practice, but it gives no bound.

## 122: Why is randomized quick sort safe against bad inputs?

Quick sort is O(n^2) when the pivot is always the smallest or largest value. If the pivot is chosen at random, no fixed input can force that behavior every time. The expected running time is O(n log n) for every input, because each partition splits the data well on average. The randomness is in the algorithm, not in the data, so an attacker cannot predict it.

## 123: What sort do JavaScript engines and Python use, and why?

V8 uses TimSort, and Python's built in sort also uses TimSort. TimSort is a merge sort that detects runs of already sorted data and merges them, with insertion sort for short runs. It is stable and runs in O(n log n) worst case. Real world data often contains sorted runs, so TimSort is much faster than the worst case suggests. The exact details are an implementation choice, so you should not rely on a specific internal algorithm in your own code.

## 124: How do you sort a file that is too big to fit in memory?

Use external sorting. Read chunks of the file that fit in memory, sort each chunk and write it to a temporary file as a sorted run. Then do a k-way merge of the runs, using a min heap of size k to pick the smallest next item from all the runs at once. The number of disk passes depends on how many runs you can merge at a time. The total time is O(n log n), and the memory use is limited to the chunk size plus one buffer per run.

## 125: How does memory layout affect the speed of an algorithm?

CPUs load memory in cache lines, so reading items that sit next to each other is much faster than jumping around in memory. An array of small numbers scanned in order is usually faster than a linked list with the same number of items, even though both are O(n). For data that is processed field by field, a struct of arrays layout can be faster than an array of objects, because each loop reads contiguous data. Big O hides this, so profile when speed really matters.

## 126: What is bitmask dynamic programming?

Bitmask DP uses an integer whose bits mark which items in a small set have been used or visited. With n items there are 2^n masks, so it works when n is about 20 or less. The traveling salesman problem can be solved this way in O(2^n times n^2) time, instead of trying every ordering. The memory is O(2^n times n), so the limit on n is set by memory as much as by time.

## 127: What is digit dynamic programming?

Digit DP counts the numbers up to a limit N that have a property, such as "the digits sum to 10" or "no digit repeats". It processes the digits of N from left to right and tracks two things: whether the number is already smaller than N, and the state of the property so far. Results are cached on (position, state, tight flag). It turns a count over a huge range into a small table with a few hundred states.

## 128: What is a persistent data structure and how does a persistent linked list share nodes?

A persistent data structure keeps the old version when you change it. Instead of editing a node, you create a new node that points at the existing rest of the list. Two versions can share most of their nodes, so an update costs O(1) time and memory. Old versions stay valid, which makes undo and version history cheap. Immutable data libraries use this idea for their updates.

```javascript
// Each cons creates a new head that points at the old list
const cons = (value, next) => ({ value, next });

const v1 = cons(1, cons(2, null));
const v2 = cons(0, v1); // shares the nodes of v1
const v3 = cons(9, v1); // another version that also shares v1

console.log(v2.next === v1); // true, nothing was copied
console.log(v3.next === v1); // true
```

## 129: How do you share a counter safely between worker threads in Node.js?

Worker threads do not share normal objects, so you put the data in a SharedArrayBuffer and wrap it in a typed array. Changing the value with Atomics.add is an indivisible operation, so two threads never lose an update. A plain counter++ on shared memory is a read followed by a write, and two threads can interleave between the steps. Atomics.load reads the value safely.

```javascript
const shared = new SharedArrayBuffer(4);
const counter = new Int32Array(shared);

// Atomic increment. Safe when called from several worker threads.
Atomics.add(counter, 0, 1);
console.log(Atomics.load(counter, 0)); // 1
```

## 130: How do you build a token bucket rate limiter?

A token bucket holds up to a fixed number of tokens. Tokens refill at a steady rate over time, and each request takes one token. If there is no token, the request is rejected or delayed. It allows short bursts up to the bucket size while keeping the long run rate fixed. Refill is computed from the elapsed time on each call, so no timer is needed.

```javascript
class TokenBucket {
  constructor(capacity, refillPerSecond) {
    this.capacity = capacity;
    this.tokens = capacity;
    this.refillPerSecond = refillPerSecond;
    this.last = Date.now();
  }

  tryTake() {
    const now = Date.now();
    const elapsedSeconds = (now - this.last) / 1000;
    this.tokens = Math.min(
      this.capacity,
      this.tokens + elapsedSeconds * this.refillPerSecond,
    );
    this.last = now;
    if (this.tokens >= 1) {
      this.tokens -= 1;
      return true;
    }
    return false;
  }
}

const bucket = new TokenBucket(5, 1); // bursts of 5, then 1 request per second
console.log(bucket.tryTake()); // true
```

## 131: What is the difference between a sliding window log and fixed window counters for rate limiting?

A fixed window counter counts requests in each clock window, such as each minute. It is cheap, but a client can send a full limit at the end of one window and another full limit at the start of the next, which doubles the real rate. A sliding window log stores the timestamp of each request and counts those in the last N seconds. It is accurate but uses memory in proportion to the request rate. A sliding window counter, which mixes two fixed counters, is a common middle ground.

## 132: What is a count-min sketch?

A count-min sketch estimates how many times each item appeared in a stream, using a small two dimensional array of counters and several hash functions. Each item increments one counter per row. To estimate a count, take the minimum of its counters. The estimate never goes below the true count, but it can be too high when items collide. It uses fixed memory no matter how many distinct items the stream has, which suits top K and heavy hitter questions.

## 133: What is HyperLogLog and what problem does it solve?

HyperLogLog estimates the number of distinct items in a huge stream, such as unique visitors, using only a few kilobytes. Each item is hashed, and the algorithm tracks the longest run of leading zeros seen in each of many buckets. Rare long runs suggest many distinct items. The result has a typical error of about 1 to 2 percent. It can merge counts from several machines, which makes it useful in distributed systems.

## 134: How would you design autocomplete for a very large set of search terms?

A trie works for a small dictionary, but for millions of terms you usually store the top suggestions at each prefix node. Precompute the top results for each prefix from search logs, so a lookup walks the prefix and returns the stored list in O(prefix length). Ranking should use frequency or recency. Cache the most common prefixes and shard the data by first letters. Update the suggestions on a schedule, because the data is read far more often than it changes.

## 135: How does quick select find the k-th smallest value in linear average time?

Quick select uses the partition step of quick sort but only keeps the side that contains the target index. On average each step halves the work, so the total is O(n). A random pivot keeps the worst case unlikely. The worst case is still O(n^2), and the median of medians method gives a guaranteed O(n) at a higher constant cost. The example below uses Hoare style partitioning and returns the 0 based k-th smallest value.

```javascript
// k is 0 based: k = 0 gives the smallest value
function quickSelect(arr, k) {
  const nums = [...arr];
  let lo = 0;
  let hi = nums.length - 1;
  while (lo < hi) {
    const pivot = nums[lo + Math.floor(Math.random() * (hi - lo + 1))];
    let i = lo;
    let j = hi;
    while (i <= j) {
      while (nums[i] < pivot) i++;
      while (nums[j] > pivot) j--;
      if (i <= j) {
        [nums[i], nums[j]] = [nums[j], nums[i]];
        i++;
        j--;
      }
    }
    if (k <= j) hi = j;
    else if (k >= i) lo = i;
    else break; // k is between j and i, so nums[k] equals the pivot
  }
  return nums[k];
}

console.log(quickSelect([7, 10, 4, 3, 20, 15], 2)); // 7
```

## 136: How do you find the median of a stream of numbers?

Keep two heaps. A max heap holds the smaller half of the numbers, and a min heap holds the larger half. Keep the sizes equal or differ by one. The median is the top of the bigger heap, or the average of both tops when the sizes are equal. Each insert is O(log n) and reading the median is O(1). The example uses the MinHeap class from question 60, and stores negated values to get a max heap.

```javascript
// Assumes the MinHeap class from question 60 is in scope
class MedianFinder {
  constructor() {
    this.low = new MinHeap(); // negated values, so this acts as a max heap
    this.high = new MinHeap();
  }

  addNum(num) {
    this.low.push(-num);
    this.high.push(-this.low.pop()); // move the largest of the low half up
    if (this.high.size > this.low.size) {
      this.low.push(-this.high.pop()); // keep the low half at least as big
    }
  }

  findMedian() {
    if (this.low.size > this.high.size) return -this.low.peek();
    return (-this.low.peek() + this.high.peek()) / 2;
  }
}

const mf = new MedianFinder();
[5, 15, 1, 3].forEach((n) => mf.addNum(n));
console.log(mf.findMedian()); // 4
```

## 137: When do you use an interval tree instead of a segment tree?

A segment tree works on fixed positions, such as array indexes, and answers range queries over those positions. An interval tree stores ranges, such as meeting times or IP address blocks, and answers questions like "which stored intervals overlap this one?" It is built on a balanced tree keyed by the interval start, with extra data about the largest end in each subtree. Use a segment tree for aggregates over positions, and an interval tree for finding overlaps.

## 138: How do you keep a sorted set in JavaScript, and what does it cost?

JavaScript has no built in sorted set. A sorted array with binary search finds the insert position in O(log n), but inserting with splice moves the items after it, so each insert is O(n). For small or read heavy data this is fine. For many inserts and deletes, use a balanced tree or a library that offers one, or a skip list. Be honest in an interview about the cost of the simple version.

```javascript
// Insert value into a sorted array and return its index
function insertSorted(arr, value) {
  let low = 0;
  let high = arr.length;
  while (low < high) {
    const mid = (low + high) >> 1;
    if (arr[mid] < value) low = mid + 1;
    else high = mid;
  }
  arr.splice(low, 0, value);
  return low;
}

const list = [1, 4, 9];
insertSorted(list, 5);
console.log(list); // [1, 4, 5, 9]
```

## 139: What is a trampoline and why would you use one in JavaScript?

JavaScript does not do tail call optimization in most engines, so a deep recursive call can overflow the stack. A trampoline changes the recursive call to return a function instead. A loop keeps calling the returned function until it gets a plain value. The stack depth stays constant. It costs some speed and makes the code less direct, so it is mostly useful when a loop cannot express the algorithm clearly.

```javascript
function trampoline(fn) {
  return (...args) => {
    let result = fn(...args);
    while (typeof result === "function") {
      result = result();
    }
    return result;
  };
}

const sumTo = trampoline(function sum(n, acc = 0) {
  if (n === 0) return acc;
  return () => sum(n - 1, acc + n); // defer the next call instead of making it
});

console.log(sumTo(100000)); // 5000050000
```

## 140: How do generators help with large or infinite sequences?

A generator produces values one at a time when they are requested. You can chain generators into a pipeline, and each item flows through the whole pipeline before the next one starts. This uses little memory, even for infinite sources, and you only compute what you use. The take generator below stops the infinite sequence after five values.

```javascript
function* naturals() {
  let n = 1;
  while (true) yield n++;
}

function* map(iterable, fn) {
  for (const x of iterable) yield fn(x);
}

function* take(iterable, count) {
  let taken = 0;
  for (const x of iterable) {
    if (taken++ >= count) return;
    yield x;
  }
}

console.log([
  ...take(
    map(naturals(), (x) => x * x),
    5,
  ),
]); // [1, 4, 9, 16, 25]
```

## 141: How do you design a leaderboard that shows the top N players and updates often?

Store each player's score in a map for fast lookup by player id. For the ranking, use a balanced tree or skip list keyed by score, or a sorted structure with an order statistic query, so you can read the top N in O(N) and update one player in O(log n). For very large sets, shard the players by id range, keep a local top N per shard, and merge the shard lists when reading. Decide whether ties need a stable order, and whether reads can be a little stale.

## 142: What edge cases should you check for graph algorithms?

Check an empty graph, a single vertex, and a graph with no edges. Check disconnected graphs, where a single BFS or DFS does not reach everything, so you need to loop over all vertices. Check self loops and duplicate edges, which can break cycle detection and degree counts. For weighted graphs, check zero weights, negative weights, and whether the graph is directed. Also check large inputs, because recursive DFS can overflow the call stack.

## 143: How do you test an algorithm against a simple reference?

Write a slow but obviously correct version, such as sorting with the built in sort or checking all pairs, and compare the results on many random inputs. This is called differential or property based testing. Keep the random inputs small enough that the slow version finishes quickly, and print the seed when a test fails so you can reproduce it. Edge inputs such as empty arrays, duplicates and already sorted data should be in the test set.

```javascript
// ESM test file run with: node --test
import assert from "node:assert/strict";
import { test } from "node:test";

// mergeSort is the function from question 77
import { mergeSort } from "./sorting.js";

test("mergeSort matches the built in sort on random input", () => {
  for (let trial = 0; trial < 200; trial++) {
    const input = Array.from({ length: 20 }, () =>
      Math.floor(Math.random() * 100),
    );
    assert.deepEqual(
      mergeSort(input),
      [...input].sort((a, b) => a - b),
    );
  }
});
```

## 144: How do you check whether a slow algorithm really has the complexity you think it has?

Run it on inputs that double in size and measure the time for each. If the time roughly doubles, the algorithm is linear. If it roughly quadruples, it is quadratic. Use performance.now from node:perf_hooks, run each size several times and take the median, and warm up the code first so the JIT compiler has run. Benchmarks are noisy, so look at the trend across sizes rather than one number.

```javascript
import { performance } from "node:perf_hooks";

function timeIt(fn, input) {
  const start = performance.now();
  fn(input);
  return performance.now() - start;
}

for (const n of [10000, 20000, 40000]) {
  const data = Array.from({ length: n }, (_, i) => n - i);
  console.log(
    n,
    timeIt((arr) => arr.slice().sort((a, b) => a - b), data).toFixed(2),
    "ms",
  );
}
```

## 145: When is a hash table a bad choice?

A hash table does not keep keys in order, so it cannot answer range queries or "next larger key" questions well. Its memory use is higher than an array for dense integer keys, because of the buckets and the spare capacity. Its average O(1) time assumes a good hash and no attacker, and collisions can make it slow. If you need sorted iteration, nearest key searches or predictable worst case time, use a balanced tree or a sorted array instead.

## 146: How do you find a file by path in a file system tree?

Split the path on the separator and walk the tree one segment at a time. Each directory node has a map from child name to child node, so each step is O(1) on average. The total time is O(number of segments), which does not depend on how many files exist. Caching the full path in a hash table speeds up repeated lookups, at the cost of invalidating the cache when files move. Symbolic links and ".." segments need special handling.

## 147: How do you prove that a greedy algorithm is correct?

The usual method is an exchange argument. Assume an optimal solution that differs from the greedy choice at the first point of difference. Show you can swap the optimal solution's choice for the greedy one without making the result worse. Repeat this until the optimal solution matches the greedy one. If no such swap exists, greedy is wrong, and a counterexample such as the coin set 1, 3, 4 for amount 6 shows it.

## 148: How would you remove duplicate URLs from a file too big to fit in memory?

If the duplicates only need to be found roughly, a Bloom filter sized for the expected number of URLs can flag most repeats in a single pass, with a small rate of false positives. For exact deduplication, hash each URL into partitions on disk, so all copies of a URL land in the same partition. Then deduplicate each partition in memory with a Set. This is a form of external sorting or hash partitioning, and its cost is mostly disk I/O.

## 149: How do you find the running time of a divide and conquer algorithm?

Write the recurrence. For example, merge sort splits the input in two, solves each half and does linear work to combine them, so T(n) = 2T(n/2) + O(n). The master theorem compares the work at each level with the number of subproblems. Here the work per level is O(n), and there are log n levels, so the total is O(n log n). Also look at the extra space used by the recursion, which is a separate question.

## 150: How do you detect a deadlock in a system of locks?

Model the system as a wait for graph. Each thread or transaction is a vertex, and an edge from A to B means A is waiting for a lock that B holds. A deadlock is a cycle in this graph, so run cycle detection, such as DFS with colors, on it. Databases do this periodically or when a lock wait is too long, then abort one transaction in the cycle. Preventing deadlocks is also common, by always acquiring locks in one global order.
