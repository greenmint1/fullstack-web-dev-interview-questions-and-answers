# Big-O and Complexity Analysis Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers on Big-O and complexity analysis: 50 easy, 50 moderate and 50 advanced. The answers use standard asymptotic notation and the current JavaScript (ES2024 and later) built-ins, with examples in JavaScript and Node.js. Complexity classes and the master theorem do not change, so the answers apply to any language, but the built-in method costs refer to the V8 engine used by Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Big-O notation?](#1-what-is-big-o-notation)
- [2: What does n mean in complexity analysis?](#2-what-does-n-mean-in-complexity-analysis)
- [3: What is the difference between Big-O, Big-Theta and Big-Omega?](#3-what-is-the-difference-between-big-o-big-theta-and-big-omega)
- [4: What is Big-Omega used for?](#4-what-is-big-omega-used-for)
- [5: What does O(1) mean?](#5-what-does-o1-mean)
- [6: What is O(n) and give an example?](#6-what-is-on-and-give-an-example)
- [7: What is O(log n) and where does it come from?](#7-what-is-olog-n-and-where-does-it-come-from)
- [8: What is O(n log n) and give an example?](#8-what-is-on-log-n-and-give-an-example)
- [9: What is O(n squared) and give an example?](#9-what-is-on-squared-and-give-an-example)
- [10: What is O(2 to the power of n) and why is it slow?](#10-what-is-o2-to-the-power-of-n-and-why-is-it-slow)
- [11: What is O(n!) and where do you see it?](#11-what-is-on-and-where-do-you-see-it)
- [12: What is the complexity of a constant-time check versus a linear check?](#12-what-is-the-complexity-of-a-constant-time-check-versus-a-linear-check)
- [13: How do you find the Big-O of a simple loop?](#13-how-do-you-find-the-big-o-of-a-simple-loop)
- [14: Do you keep the constant factors in Big-O?](#14-do-you-keep-the-constant-factors-in-big-o)
- [15: What is the complexity of a single array push in JavaScript?](#15-what-is-the-complexity-of-a-single-array-push-in-javascript)
- [16: What is the complexity of reading an array element by index?](#16-what-is-the-complexity-of-reading-an-array-element-by-index)
- [17: What is the complexity of inserting at the front of an array?](#17-what-is-the-complexity-of-inserting-at-the-front-of-an-array)
- [18: What is the complexity of object property access?](#18-what-is-the-complexity-of-object-property-access)
- [19: What is space complexity?](#19-what-is-space-complexity)
- [20: What is the space complexity of recursion?](#20-what-is-the-space-complexity-of-recursion)
- [21: What is the difference between time complexity and space complexity?](#21-what-is-the-difference-between-time-complexity-and-space-complexity)
- [22: What is the best case, average case and worst case?](#22-what-is-the-best-case-average-case-and-worst-case)
- [23: Is Big-O the same as worst-case complexity?](#23-is-big-o-the-same-as-worst-case-complexity)
- [24: What is the complexity of a binary search on a sorted array?](#24-what-is-the-complexity-of-a-binary-search-on-a-sorted-array)
- [25: What is the complexity of a linear search?](#25-what-is-the-complexity-of-a-linear-search)
- [26: What is the complexity of a nested loop where the inner loop runs a fixed number of times?](#26-what-is-the-complexity-of-a-nested-loop-where-the-inner-loop-runs-a-fixed-number-of-times)
- [27: What is the complexity of a loop that halves a value each time?](#27-what-is-the-complexity-of-a-loop-that-halves-a-value-each-time)
- [28: What is the complexity of a loop that multiplies i by 2?](#28-what-is-the-complexity-of-a-loop-that-multiplies-i-by-2)
- [29: What is the complexity of building a string with += in a loop?](#29-what-is-the-complexity-of-building-a-string-with--in-a-loop)
- [30: What is the complexity of Array.prototype.includes?](#30-what-is-the-complexity-of-arrayprototypeincludes)
- [31: What is the complexity of Array.prototype.indexOf and find?](#31-what-is-the-complexity-of-arrayprototypeindexof-and-find)
- [32: What is the complexity of Object.keys?](#32-what-is-the-complexity-of-objectkeys)
- [33: What is the complexity of Array.prototype.sort in JavaScript?](#33-what-is-the-complexity-of-arrayprototypesort-in-javascript)
- [34: What is the complexity of Array.prototype.slice?](#34-what-is-the-complexity-of-arrayprototypeslice)
- [35: What is the complexity of Array.prototype.splice?](#35-what-is-the-complexity-of-arrayprototypesplice)
- [36: What is the complexity of Array.prototype.map, filter and reduce?](#36-what-is-the-complexity-of-arrayprototypemap-filter-and-reduce)
- [37: What is the complexity of JSON.stringify and JSON.parse?](#37-what-is-the-complexity-of-jsonstringify-and-jsonparse)
- [38: What is the complexity of Set.prototype.add and has?](#38-what-is-the-complexity-of-setprototypeadd-and-has)
- [39: What is the complexity of Map.prototype.get and set?](#39-what-is-the-complexity-of-mapprototypeget-and-set)
- [40: What is the complexity of a for...of loop over an array?](#40-what-is-the-complexity-of-a-forof-loop-over-an-array)
- [41: What is the complexity of Array.from or spread on an array?](#41-what-is-the-complexity-of-arrayfrom-or-spread-on-an-array)
- [42: What is the complexity of a recursive Fibonacci function without memoization?](#42-what-is-the-complexity-of-a-recursive-fibonacci-function-without-memoization)
- [43: How does memoization change the complexity of Fibonacci?](#43-how-does-memoization-change-the-complexity-of-fibonacci)
- [44: What is the complexity of a function that checks if a string is a palindrome?](#44-what-is-the-complexity-of-a-function-that-checks-if-a-string-is-a-palindrome)
- [45: What is the complexity of finding the maximum value in an unsorted array?](#45-what-is-the-complexity-of-finding-the-maximum-value-in-an-unsorted-array)
- [46: What is the complexity of removing duplicates with a Set?](#46-what-is-the-complexity-of-removing-duplicates-with-a-set)
- [47: What is the complexity of a function that finds two numbers that add up to a target?](#47-what-is-the-complexity-of-a-function-that-finds-two-numbers-that-add-up-to-a-target)
- [48: What does it mean that an algorithm is in-place?](#48-what-does-it-mean-that-an-algorithm-is-in-place)
- [49: What is the complexity of a function that counts the characters in a string with an object?](#49-what-is-the-complexity-of-a-function-that-counts-the-characters-in-a-string-with-an-object)
- [50: How do you explain Big-O to a non-engineer?](#50-how-do-you-explain-big-o-to-a-non-engineer)

### Moderate Questions (51-100)

- [51: What is the complexity of a nested loop where the inner loop starts at i?](#51-what-is-the-complexity-of-a-nested-loop-where-the-inner-loop-starts-at-i)
- [52: What is the complexity of a loop that runs while i times i is at most n?](#52-what-is-the-complexity-of-a-loop-that-runs-while-i-times-i-is-at-most-n)
- [53: What is the two pointers technique and what is its complexity?](#53-what-is-the-two-pointers-technique-and-what-is-its-complexity)
- [54: What is the sliding window technique and what is its complexity?](#54-what-is-the-sliding-window-technique-and-what-is-its-complexity)
- [55: How do you find the complexity of a recursive function by looking at its calls?](#55-how-do-you-find-the-complexity-of-a-recursive-function-by-looking-at-its-calls)
- [56: What is the complexity of merge sort and why?](#56-what-is-the-complexity-of-merge-sort-and-why)
- [57: How do you count the calls in a recursion tree?](#57-how-do-you-count-the-calls-in-a-recursion-tree)
- [58: What is the complexity of a recursive function that calls itself once and halves n?](#58-what-is-the-complexity-of-a-recursive-function-that-calls-itself-once-and-halves-n)
- [59: What is the complexity of heap operations?](#59-what-is-the-complexity-of-heap-operations)
- [60: What is the complexity of a hash table lookup?](#60-what-is-the-complexity-of-a-hash-table-lookup)
- [61: What is the complexity of operations on a singly linked list?](#61-what-is-the-complexity-of-operations-on-a-singly-linked-list)
- [62: What is the complexity of a binary search tree?](#62-what-is-the-complexity-of-a-binary-search-tree)
- [63: What is the complexity of a trie lookup?](#63-what-is-the-complexity-of-a-trie-lookup)
- [64: What is the complexity of breadth-first search and depth-first search?](#64-what-is-the-complexity-of-breadth-first-search-and-depth-first-search)
- [65: Why does the adjacency list matter for graph complexity?](#65-why-does-the-adjacency-list-matter-for-graph-complexity)
- [66: What is the complexity of Dijkstra's algorithm?](#66-what-is-the-complexity-of-dijkstras-algorithm)
- [67: What is the complexity of topological sort?](#67-what-is-the-complexity-of-topological-sort)
- [68: What is the complexity of union-find with path compression and union by rank?](#68-what-is-the-complexity-of-union-find-with-path-compression-and-union-by-rank)
- [69: What is amortized analysis?](#69-what-is-amortized-analysis)
- [70: Why is a dynamic array push O(1) amortized?](#70-why-is-a-dynamic-array-push-o1-amortized)
- [71: What is amortized analysis for a stack with a multi-pop operation?](#71-what-is-amortized-analysis-for-a-stack-with-a-multi-pop-operation)
- [72: What is the complexity of Array.prototype.flat and flatMap?](#72-what-is-the-complexity-of-arrayprototypeflat-and-flatmap)
- [73: What is the complexity of Object.groupBy?](#73-what-is-the-complexity-of-objectgroupby)
- [74: What is the complexity of toSorted and reverse?](#74-what-is-the-complexity-of-tosorted-and-reverse)
- [75: What is the complexity of iterating over a Map or a Set?](#75-what-is-the-complexity-of-iterating-over-a-map-or-a-set)
- [76: How does a generator change the space complexity of a pipeline?](#76-how-does-a-generator-change-the-space-complexity-of-a-pipeline)
- [77: When is an O(n squared) algorithm acceptable?](#77-when-is-an-on-squared-algorithm-acceptable)
- [78: Why can an O(n log n) algorithm be slower than an O(n squared) one?](#78-why-can-an-on-log-n-algorithm-be-slower-than-an-on-squared-one)
- [79: What is the complexity of String.prototype.includes or indexOf?](#79-what-is-the-complexity-of-stringprototypeincludes-or-indexof)
- [80: What is catastrophic backtracking in a regular expression?](#80-what-is-catastrophic-backtracking-in-a-regular-expression)
- [81: What is the complexity of Array.prototype.join?](#81-what-is-the-complexity-of-arrayprototypejoin)
- [82: How do you analyze a function that loops over two arrays of sizes n and m?](#82-how-do-you-analyze-a-function-that-loops-over-two-arrays-of-sizes-n-and-m)
- [83: What is the complexity of merging two sorted arrays?](#83-what-is-the-complexity-of-merging-two-sorted-arrays)
- [84: What is the complexity of finding intersection of two arrays with nested loops versus a Set?](#84-what-is-the-complexity-of-finding-intersection-of-two-arrays-with-nested-loops-versus-a-set)
- [85: What is the complexity of finding the k-th largest item with a sort versus a heap?](#85-what-is-the-complexity-of-finding-the-k-th-largest-item-with-a-sort-versus-a-heap)
- [86: What is the complexity of counting sort and radix sort?](#86-what-is-the-complexity-of-counting-sort-and-radix-sort)
- [87: What is the complexity of a prefix sum array and a range query?](#87-what-is-the-complexity-of-a-prefix-sum-array-and-a-range-query)
- [88: How do you find the complexity of a memoized recursive function?](#88-how-do-you-find-the-complexity-of-a-memoized-recursive-function)
- [89: How does a Set fix an O(n squared) duplicate check?](#89-how-does-a-set-fix-an-on-squared-duplicate-check)
- [90: What is the complexity of the LRU cache built with a Map?](#90-what-is-the-complexity-of-the-lru-cache-built-with-a-map)
- [91: How do you analyze sorting an array of objects by several keys?](#91-how-do-you-analyze-sorting-an-array-of-objects-by-several-keys)
- [92: What is the complexity of Math.max with a spread of a large array?](#92-what-is-the-complexity-of-mathmax-with-a-spread-of-a-large-array)
- [93: What is the complexity of streaming a file line by line in Node.js compared with reading the whole file?](#93-what-is-the-complexity-of-streaming-a-file-line-by-line-in-nodejs-compared-with-reading-the-whole-file)
- [94: When would you pick a linked list over an array?](#94-when-would-you-pick-a-linked-list-over-an-array)
- [95: How do you compare the complexity of two algorithms for a code review?](#95-how-do-you-compare-the-complexity-of-two-algorithms-for-a-code-review)
- [96: What is the difference between O(log n) and O(n) search in a real app?](#96-what-is-the-difference-between-olog-n-and-on-search-in-a-real-app)
- [97: What is the complexity of a debounced function?](#97-what-is-the-complexity-of-a-debounced-function)
- [98: How does the choice between Array and Set affect a list of allowed values?](#98-how-does-the-choice-between-array-and-set-affect-a-list-of-allowed-values)
- [99: What is the cost of a database index in terms of complexity?](#99-what-is-the-cost-of-a-database-index-in-terms-of-complexity)
- [100: What is the most common mistake when estimating complexity?](#100-what-is-the-most-common-mistake-when-estimating-complexity)

### Advanced Questions (101-150)

- [101: What is the master theorem?](#101-what-is-the-master-theorem)
- [102: Use the master theorem on T(n) = 2T(n / 2) + n.](#102-use-the-master-theorem-on-tn--2tn--2--n)
- [103: Use the master theorem on T(n) = T(n / 2) + 1.](#103-use-the-master-theorem-on-tn--tn--2--1)
- [104: Use the master theorem on T(n) = 2T(n / 2) + n squared.](#104-use-the-master-theorem-on-tn--2tn--2--n-squared)
- [105: When does the master theorem not apply?](#105-when-does-the-master-theorem-not-apply)
- [106: What is the Akra-Bazzi method?](#106-what-is-the-akra-bazzi-method)
- [107: What is the recursion tree method?](#107-what-is-the-recursion-tree-method)
- [108: How does Strassen's algorithm change matrix multiplication complexity?](#108-how-does-strassens-algorithm-change-matrix-multiplication-complexity)
- [109: How do you prove a recurrence bound with the substitution method?](#109-how-do-you-prove-a-recurrence-bound-with-the-substitution-method)
- [110: Why can no comparison sort beat O(n log n) in the worst case?](#110-why-can-no-comparison-sort-beat-on-log-n-in-the-worst-case)
- [111: What is an adversary argument?](#111-what-is-an-adversary-argument)
- [112: Why does quick sort have O(n squared) worst case and how is it avoided?](#112-why-does-quick-sort-have-on-squared-worst-case-and-how-is-it-avoided)
- [113: What is expected running time?](#113-what-is-expected-running-time)
- [114: What are the three methods of amortized analysis?](#114-what-are-the-three-methods-of-amortized-analysis)
- [115: How do you prove a dynamic array has O(1) amortized push with the potential method?](#115-how-do-you-prove-a-dynamic-array-has-o1-amortized-push-with-the-potential-method)
- [116: What is the amortized cost of incrementing a binary counter?](#116-what-is-the-amortized-cost-of-incrementing-a-binary-counter)
- [117: What is a splay tree and what is its amortized cost?](#117-what-is-a-splay-tree-and-what-is-its-amortized-cost)
- [118: What is the expected cost of hash table operations with universal hashing?](#118-what-is-the-expected-cost-of-hash-table-operations-with-universal-hashing)
- [119: How can an attacker turn a hash table into an O(n squared) problem?](#119-how-can-an-attacker-turn-a-hash-table-into-an-on-squared-problem)
- [120: What is the complexity of the Floyd-Warshall algorithm and when do you use it?](#120-what-is-the-complexity-of-the-floyd-warshall-algorithm-and-when-do-you-use-it)
- [121: What is the complexity of Bellman-Ford and why use it over Dijkstra?](#121-what-is-the-complexity-of-bellman-ford-and-why-use-it-over-dijkstra)
- [122: What is the complexity of A* search?](#122-what-is-the-complexity-of-a-search)
- [123: What do P and NP mean in complexity analysis?](#123-what-do-p-and-np-mean-in-complexity-analysis)
- [124: What is pseudo-polynomial time?](#124-what-is-pseudo-polynomial-time)
- [125: Why does Big-O miss memory hierarchy effects?](#125-why-does-big-o-miss-memory-hierarchy-effects)
- [126: What are work and span in parallel analysis?](#126-what-are-work-and-span-in-parallel-analysis)
- [127: What does Amdahl's law say about speed-up?](#127-what-does-amdahls-law-say-about-speed-up)
- [128: What is the complexity of a B-tree in the external memory model?](#128-what-is-the-complexity-of-a-b-tree-in-the-external-memory-model)
- [129: What is the expected complexity of a skip list?](#129-what-is-the-expected-complexity-of-a-skip-list)
- [130: What is the complexity and trade-off of a Bloom filter?](#130-what-is-the-complexity-and-trade-off-of-a-bloom-filter)
- [131: Why is virtual DOM diffing O(n) with keys and much slower without them?](#131-why-is-virtual-dom-diffing-on-with-keys-and-much-slower-without-them)
- [132: What is the complexity of rendering a long list with virtualization?](#132-what-is-the-complexity-of-rendering-a-long-list-with-virtualization)
- [133: How does the cost of offset pagination compare with keyset pagination?](#133-how-does-the-cost-of-offset-pagination-compare-with-keyset-pagination)
- [134: How do you pick between a trie and a linear filter for autocomplete?](#134-how-do-you-pick-between-a-trie-and-a-linear-filter-for-autocomplete)
- [135: How does rate limiting compare in cost for a sliding log and a token bucket?](#135-how-does-rate-limiting-compare-in-cost-for-a-sliding-log-and-a-token-bucket)
- [136: How do you deduplicate events in a stream with bounded memory?](#136-how-do-you-deduplicate-events-in-a-stream-with-bounded-memory)
- [137: What is the difference in cost between running promises in series and in parallel?](#137-what-is-the-difference-in-cost-between-running-promises-in-series-and-in-parallel)
- [138: What is the complexity of the Myers diff algorithm?](#138-what-is-the-complexity-of-the-myers-diff-algorithm)
- [139: What is the complexity of edit distance and how do you reduce its space?](#139-what-is-the-complexity-of-edit-distance-and-how-do-you-reduce-its-space)
- [140: What is the complexity of the longest increasing subsequence and how do you get O(n log n)?](#140-what-is-the-complexity-of-the-longest-increasing-subsequence-and-how-do-you-get-on-log-n)
- [141: What is the complexity of a dynamic programming solution in general?](#141-what-is-the-complexity-of-a-dynamic-programming-solution-in-general)
- [142: Why is set cover or subset sum considered hard even though they look simple?](#142-why-is-set-cover-or-subset-sum-considered-hard-even-though-they-look-simple)
- [143: What is an algebraic decision tree lower bound?](#143-what-is-an-algebraic-decision-tree-lower-bound)
- [144: When is hashing better than sorting for deduplication?](#144-when-is-hashing-better-than-sorting-for-deduplication)
- [145: What is the complexity of updating an immutable data structure with path copying?](#145-what-is-the-complexity-of-updating-an-immutable-data-structure-with-path-copying)
- [146: How does structural sharing affect the cost of state updates in a UI store?](#146-how-does-structural-sharing-affect-the-cost-of-state-updates-in-a-ui-store)
- [147: How do you analyze the complexity of a concurrent data structure?](#147-how-do-you-analyze-the-complexity-of-a-concurrent-data-structure)
- [148: How do you choose an algorithm from the constraints of a problem?](#148-how-do-you-choose-an-algorithm-from-the-constraints-of-a-problem)
- [149: Why should you measure after you analyze complexity?](#149-why-should-you-measure-after-you-analyze-complexity)
- [150: How do you present a complexity analysis in an interview?](#150-how-do-you-present-a-complexity-analysis-in-an-interview)

---

# Easy Questions (1-50)

## 1: What is Big-O notation?

Big-O notation describes how the running time or memory use of an algorithm grows as the input size grows. We write the input size as n. Big-O ignores constant factors and smaller terms, so 3n + 10 and 100n are both O(n). It describes the growth rate, not the exact number of steps.

## 2: What does n mean in complexity analysis?

n is the size of the input. For an array it is usually the number of items. For a string it is the number of characters. For a graph you often use two values: V for vertices and E for edges. Always say what n stands for before you give a complexity.

## 3: What is the difference between Big-O, Big-Theta and Big-Omega?

Big-O is an upper bound. Big-Omega is a lower bound. Big-Theta is a tight bound, which means the function is both O and Omega of the same class. For example, the worst case of a linear search is Theta(n), because the item may be last or missing. Its best case is Omega(1), because the item may be first. In interviews people often say Big-O when they mean the tight bound, and that is usually accepted, but the difference is worth knowing.

## 4: What is Big-Omega used for?

Big-Omega gives a lower bound on how fast the work grows. It tells you the algorithm cannot do better than that on the given input. For example, any algorithm that sorts by comparing items needs Omega(n log n) comparisons in the worst case. Big-Omega is often used to prove that a problem is hard.

## 5: What does O(1) mean?

O(1) means the work does not change when the input grows. Reading an array element by index, reading a property from an object, and pushing to the end of an array (amortized) are all constant time. Constant time does not mean fast in an absolute sense. An O(1) step that takes 500 ms is still O(1).

## 6: What is O(n) and give an example?

O(n) means the work grows in a straight line with the input size. A loop that visits each item once is O(n).

```javascript
function sum(numbers) {
  let total = 0;
  for (const n of numbers) {
    total += n;
  }
  return total;
}
```

## 7: What is O(log n) and where does it come from?

O(log n) means the work grows by one step each time the input doubles. Binary search is the classic example. Each comparison throws away half of the remaining items, so 1,000,000 items need about 20 comparisons. The log is usually base 2 in computer science, but the base does not change the Big-O class.

## 8: What is O(n log n) and give an example?

O(n log n) is slightly more than linear. Good comparison sorts such as merge sort and heap sort have this complexity. It is the lower limit for comparison-based sorting in the worst case. JavaScript's Array.prototype.sort is O(n log n) in the worst case.

## 9: What is O(n squared) and give an example?

O(n squared) usually comes from a loop nested inside another loop, where both loops run up to n times. Bubble sort and checking every pair of items in an array are O(n squared).

```javascript
function hasDuplicatePair(items) {
  for (let i = 0; i < items.length; i++) {
    for (let j = i + 1; j < items.length; j++) {
      if (items[i] === items[j]) return true;
    }
  }
  return false;
}
```

## 10: What is O(2 to the power of n) and why is it slow?

O(2^n) doubles the work every time the input grows by one item. Solving the subset sum problem by trying every subset is an example. With n = 30 you already get about one billion steps, so these algorithms only work for small inputs. A common name for this class is exponential time.

## 11: What is O(n!) and where do you see it?

O(n!) is factorial time. It appears when you try every possible order of n items, such as brute-force solving the travelling salesman problem or generating all permutations of an array. It grows faster than exponential time and becomes unusable around n = 12 or 15.

## 12: What is the complexity of a constant-time check versus a linear check?

If you check whether a value exists in a Set, that is O(1) on average. If you check the same thing in an array with includes, that is O(n) because the engine may need to look at every item.

```javascript
const list = [1, 2, 3, 4, 5];
const set = new Set(list);

list.includes(4); // O(n): may scan every item
set.has(4); // O(1) on average
```

## 13: How do you find the Big-O of a simple loop?

Count how many times the loop body runs as a function of n. A loop from 0 to n - 1 runs n times, so it is O(n). If the loop body itself is O(1), the total is O(n). If the loop body is O(n), the total is O(n) times O(n), which is O(n squared).

## 14: Do you keep the constant factors in Big-O?

No. Big-O drops constant factors and lower-order terms. O(2n) becomes O(n), and O(n squared + n) becomes O(n squared). Constant factors still matter in real code, so a function that is 10 times faster by a constant may be the right choice, but it is still O(n) in complexity terms.

## 15: What is the complexity of a single array push in JavaScript?

A push to the end of an array is O(1) amortized. Most pushes are constant time. Once in a while the engine needs to allocate a bigger backing store and copy the items, which is O(n) for that one call. Spread over many pushes, the average cost per push is constant.

## 16: What is the complexity of reading an array element by index?

Reading arr[i] is O(1) because JavaScript arrays are indexed. The engine computes the memory address from the index. The same is true for writing to an index that already exists.

## 17: What is the complexity of inserting at the front of an array?

Using unshift on an array is O(n) because every existing item has to move one position to the right. The same applies to shift, which removes the first item and moves the rest. For a queue with many items, a linked list or a deque with a head index is a better choice.

## 18: What is the complexity of object property access?

On average, reading or writing a property of a plain object by key is O(1). Engines like V8 store objects with hidden classes and fast lookup tables, but very large objects that are used like dictionaries can fall back to a slower layout. A Map is designed for dictionary use and is usually the safer choice when keys are added and removed often.

## 19: What is space complexity?

Space complexity describes how much extra memory an algorithm needs as the input grows. It does not count the input itself, unless you say so. A function that sorts an array in place uses O(1) extra space. A function that copies the array first uses O(n) extra space.

## 20: What is the space complexity of recursion?

Each recursive call adds a frame to the call stack until it returns. A recursion that goes n levels deep uses O(n) stack space, even if it creates no other data. A recursive binary search uses O(log n) stack space, and an iterative version uses O(1).

## 21: What is the difference between time complexity and space complexity?

Time complexity measures how the number of steps grows with input size. Space complexity measures how the extra memory grows. Some algorithms trade one for the other. A hash map speeds up lookups from O(n) to O(1) but needs O(n) extra memory.

## 22: What is the best case, average case and worst case?

The best case is the input that makes the algorithm fastest. The worst case is the input that makes it slowest. The average case is the expected cost over a range of inputs. For linear search, the best case is O(1) when the item is first, the worst case is O(n) when the item is last or missing, and the average case is O(n).

## 23: Is Big-O the same as worst-case complexity?

No. Big-O is a bound on a function. People often use it for the worst case, but you can also say that the average case of an algorithm is O(n). Quick sort is O(n log n) on average and O(n squared) in the worst case. You should state which case you are talking about.

## 24: What is the complexity of a binary search on a sorted array?

Binary search is O(log n) time and O(1) extra space when written as a loop. Each step checks the middle item and removes half of the remaining range. The array must be sorted for this to work.

```javascript
function binarySearch(sorted, target) {
  let low = 0;
  let high = sorted.length - 1;
  while (low <= high) {
    const mid = Math.floor((low + high) / 2);
    if (sorted[mid] === target) return mid;
    if (sorted[mid] < target) low = mid + 1;
    else high = mid - 1;
  }
  return -1;
}
```

## 25: What is the complexity of a linear search?

Linear search checks each item one by one, so it is O(n) in the worst case. It needs no extra memory, so the space complexity is O(1). It works on unsorted data, which is its main advantage over binary search.

## 26: What is the complexity of a nested loop where the inner loop runs a fixed number of times?

If the inner loop always runs 3 times, the work is 3n, which is still O(n). The rule is that a fixed count does not change the class. Only when the inner loop depends on n do you multiply the two factors.

## 27: What is the complexity of a loop that halves a value each time?

A loop like `while (n > 1) n = n / 2` runs about log2(n) times, so it is O(log n). A loop that doubles a value until it reaches n also runs about log2(n) times.

## 28: What is the complexity of a loop that multiplies i by 2?

If you write for (let i = 1; i < n; i *= 2), the loop runs about log2(n) times. The variable i takes the values 1, 2, 4, 8 and so on until it reaches n.

## 29: What is the complexity of building a string with += in a loop?

Naive concatenation in a loop used to copy the whole string on each step, which made it O(n squared) for n pieces. Modern JavaScript engines use rope structures for string concatenation, so `+=` is usually fast. For building large strings, many engineers still push parts into an array and call join at the end, which is O(total length).

```javascript
function buildCsv(rows) {
  const parts = [];
  for (const row of rows) {
    parts.push(row.join(","));
  }
  return parts.join("\n");
}
```

## 30: What is the complexity of Array.prototype.includes?

includes is O(n) because it checks each item until it finds a match or reaches the end. It uses SameValueZero comparison, so NaN is found, but it still scans the array.

## 31: What is the complexity of Array.prototype.indexOf and find?

indexOf and find both scan from the start and stop at the first match. Their worst case is O(n). Their best case is O(1) when the match is the first item.

## 32: What is the complexity of Object.keys?

Object.keys is O(n) where n is the number of own enumerable keys, because it has to build a new array of all the keys. Calling it inside a loop over the same object repeatedly can add up to a lot of work.

## 33: What is the complexity of Array.prototype.sort in JavaScript?

The spec does not fix one algorithm, but V8 uses TimSort. TimSort is stable and runs in O(n log n) time in the worst case. On data that is already sorted or has long sorted runs, it can be close to O(n). The extra memory it uses is O(n) in the worst case.

## 34: What is the complexity of Array.prototype.slice?

slice is O(k), where k is the number of items in the returned range. It creates a new array and copies those items. Slicing a small part of a big array is cheap, but slicing a copy of the whole array is O(n).

## 35: What is the complexity of Array.prototype.splice?

splice is O(n) in general, because items after the change point have to move to fill or open the gap. Removing the last item with splice is O(1).

## 36: What is the complexity of Array.prototype.map, filter and reduce?

Each of these visits every item once, so each is O(n) for an array of n items. Chaining map, filter and reduce gives three passes, which is still O(n), but three times the work of one loop.

## 37: What is the complexity of JSON.stringify and JSON.parse?

Both are O(s), where s is the number of characters in the input or output. They have to read or write every character of the data. The cost grows with the size of the data, not with the number of keys alone.

## 38: What is the complexity of Set.prototype.add and has?

Both are O(1) on average. A Set uses a hash table internally, so lookups and inserts do not scan the whole collection. In the worst case, when many keys collide, a hash table can be O(n), but engines are designed to avoid that.

## 39: What is the complexity of Map.prototype.get and set?

Both are O(1) on average, like a Set. A Map also keeps keys in insertion order, which lets you iterate in that order, and it accepts any value as a key, not just strings.

## 40: What is the complexity of a for...of loop over an array?

A for...of loop over an array is O(n), because it visits each item once. It does not add a hidden cost per item in the usual case, so it runs as fast as a classic for loop in V8.

## 41: What is the complexity of Array.from or spread on an array?

Array.from(arr) and [...arr] both copy every item into a new array, so they are O(n) in time and O(n) in space.

## 42: What is the complexity of a recursive Fibonacci function without memoization?

A naive recursive Fibonacci calls itself twice for each step, so the number of calls grows like the Fibonacci numbers themselves. The time is O(2^n) in a simple bound, and about O(1.618^n) if you are exact. The space is O(n) because of the call stack depth.

```javascript
function fib(n) {
  if (n < 2) return n;
  return fib(n - 1) + fib(n - 2);
}
```

## 43: How does memoization change the complexity of Fibonacci?

With a cache, each value from 0 to n is computed once. The time becomes O(n) and the space is O(n) for the cache and the call stack. An iterative version with two variables reduces the space to O(1).

```javascript
function fibIterative(n) {
  let a = 0;
  let b = 1;
  for (let i = 0; i < n; i++) {
    [a, b] = [b, a + b];
  }
  return a;
}
```

## 44: What is the complexity of a function that checks if a string is a palindrome?

If you compare the first and last characters and move inward, the work is O(n) time, where n is the length of the string. It can stop early on the first mismatch, so the worst case is still O(n). It uses O(1) extra space if you compare by index instead of building a reversed copy.

## 45: What is the complexity of finding the maximum value in an unsorted array?

You have to look at every item, so it is O(n) time and O(1) extra space. There is no way to find the maximum of an unsorted array without looking at each value at least once, so O(n) is the best possible.

## 46: What is the complexity of removing duplicates with a Set?

Creating a Set from an array of n items adds each item once. Each add is O(1) on average, so the total is O(n) time and O(n) extra space for the Set.

```javascript
const unique = [...new Set([3, 1, 3, 2, 1])];
// [3, 1, 2]
```

## 47: What is the complexity of a function that finds two numbers that add up to a target?

The brute-force approach checks every pair and is O(n squared) time and O(1) space. Using a Set or Map to store numbers already seen gives O(n) time and O(n) space.

## 48: What does it mean that an algorithm is in-place?

An in-place algorithm uses only a small, fixed amount of extra memory, so its extra space is O(1). It usually changes the input directly. Quick sort and the usual swap-based reversal of an array are in-place. Merge sort on arrays is not in-place because it needs a temporary buffer.

## 49: What is the complexity of a function that counts the characters in a string with an object?

You loop over the string once and update a count for each character. Each update is O(1) on average, so the time is O(n). The space is O(k), where k is the number of distinct characters. For plain ASCII text k is small and constant, but for Unicode text k can grow.

## 50: How do you explain Big-O to a non-engineer?

Big-O tells you how much slower a task gets when the amount of data grows. If a task is O(n), doubling the data roughly doubles the time. If it is O(n squared), doubling the data makes it about four times slower. It helps you guess which part of a system will fail first when traffic grows, but it does not replace measuring real code.

# Moderate Questions (51-100)

## 51: What is the complexity of a nested loop where the inner loop starts at i?

Take this loop: for i from 0 to n - 1, and for j from i to n - 1. The inner loop runs n, n - 1, ..., 1 times, which adds up to n(n + 1) / 2. That is still O(n squared). The constant 1/2 is dropped, but the class stays the same.

## 52: What is the complexity of a loop that runs while i times i is at most n?

The loop stops when i * i is greater than n, so it runs about the square root of n times. Its complexity is O(sqrt(n)). Checking whether a number is prime by trying divisors up to its square root is an example.

```javascript
function isPrime(n) {
  if (n < 2) return false;
  for (let i = 2; i * i <= n; i++) {
    if (n % i === 0) return false;
  }
  return true;
}
```

## 53: What is the two pointers technique and what is its complexity?

Two pointers means you keep two indexes into a sorted array or string and move them toward each other or in the same direction. Each pointer only moves forward, so the total moves are about n. Checking if a sorted array has a pair with a given sum is O(n) time and O(1) extra space.

## 54: What is the sliding window technique and what is its complexity?

A sliding window keeps a range of items and moves its start and end forward. Each item enters and leaves the window at most once, so the total work is O(n). Finding the longest substring without repeating characters is a common example. A naive version that checks every start and end would be O(n squared) or worse.

## 55: How do you find the complexity of a recursive function by looking at its calls?

Write the work as a recurrence. For example, T(n) = T(n - 1) + O(1) means one call creates one smaller call with constant work, so the total is O(n). T(n) = T(n - 1) + O(n) means each level does linear work, so the total is O(n squared).

## 56: What is the complexity of merge sort and why?

Merge sort splits the array in half, sorts each half, and merges them in linear time. The recurrence is T(n) = 2T(n/2) + O(n). There are log n levels of splitting and each level does O(n) work, so the total is O(n log n). The extra space for the merge is O(n).

```javascript
function mergeSort(items) {
  if (items.length <= 1) return items;
  const mid = Math.floor(items.length / 2);
  const left = mergeSort(items.slice(0, mid));
  const right = mergeSort(items.slice(mid));
  const out = [];
  let i = 0;
  let j = 0;
  while (i < left.length && j < right.length) {
    out.push(left[i] <= right[j] ? left[i++] : right[j++]);
  }
  return out.concat(left.slice(i), right.slice(j));
}
```

## 57: How do you count the calls in a recursion tree?

Draw the calls as a tree. Each node is one call and its children are the calls it makes. Add the work at each node and then add all the nodes. For a function that calls itself twice on n - 1, the tree has about 2^n nodes, so the work is O(2^n).

## 58: What is the complexity of a recursive function that calls itself once and halves n?

If the function does constant work and then calls itself on n / 2, the recurrence is T(n) = T(n / 2) + O(1). There are log n levels and each costs O(1), so the total is O(log n). Binary search as a recursive function has this complexity.

## 59: What is the complexity of heap operations?

A binary heap stores items in an array in tree order. Peeking at the top is O(1). Inserting an item (push) is O(log n) because it may move up through the tree. Removing the top item (pop) is O(log n) because the last item moves to the top and sinks down. Building a heap from n items all at once takes O(n).

## 60: What is the complexity of a hash table lookup?

A hash table lookup is O(1) on average. It computes a hash of the key, finds a bucket and checks the few items in it. In the worst case, when many keys land in the same bucket, a lookup can take O(n). Good hash functions and resizing keep the average close to constant.

## 61: What is the complexity of operations on a singly linked list?

Access by position is O(n) because you have to walk from the head. Insertion or deletion right after a node you already hold is O(1). Finding a value is O(n). Adding to the head is O(1). A linked list is useful when you insert and remove a lot at known positions, but it is rarely faster than an array for scanning.

## 62: What is the complexity of a binary search tree?

A search, insert or delete in a binary search tree takes O(h) time, where h is the height of the tree. In a balanced tree h is about log n, so the operations are O(log n). If the tree is unbalanced, such as when keys are inserted in sorted order, h can be n and the operations become O(n). Self-balancing trees like AVL and red-black trees keep h near log n.

## 63: What is the complexity of a trie lookup?

A trie stores strings one character at a time in a tree. Looking up a word takes O(L) time, where L is the length of the word, and does not depend on how many words are stored. Checking a prefix works the same way. The space can be large because each character can need its own node.

## 64: What is the complexity of breadth-first search and depth-first search?

Both visit every vertex and every edge once in a graph with adjacency lists, so the time is O(V + E), where V is the number of vertices and E is the number of edges. The extra space is O(V) for the visited set and the queue or stack.

```javascript
function bfs(graph, start) {
  const visited = new Set([start]);
  const queue = [start];
  let head = 0;
  while (head < queue.length) {
    const node = queue[head++];
    for (const next of graph.get(node) ?? []) {
      if (!visited.has(next)) {
        visited.add(next);
        queue.push(next);
      }
    }
  }
  return [...visited];
}
```

## 65: Why does the adjacency list matter for graph complexity?

An adjacency list uses O(V + E) space. An adjacency matrix uses O(V squared) space no matter how many edges there are. Checking whether an edge exists is O(1) with a matrix and O(degree) with a list. For sparse graphs, where E is much smaller than V squared, lists are the better choice.

## 66: What is the complexity of Dijkstra's algorithm?

With a binary heap as the priority queue, Dijkstra's algorithm runs in O((V + E) log V) time. Each edge may cause a heap push, and each push or pop costs O(log V). With a simple array as the queue, it is O(V squared), which can be faster for dense graphs.

## 67: What is the complexity of topological sort?

Kahn's algorithm or a depth-first topological sort visits every vertex and edge once, so the time is O(V + E). The extra space is O(V). If the graph has a cycle, the sort cannot finish, and the algorithm detects it at the same cost.

## 68: What is the complexity of union-find with path compression and union by rank?

Each operation is almost constant. The exact bound uses the inverse Ackermann function, written alpha(n), which grows so slowly that it is 4 or less for any input you will meet. So m operations on n items take O(m * alpha(n)) time, which people often call near-linear.

## 69: What is amortized analysis?

Amortized analysis gives the average cost per operation over a sequence of operations, in the worst case of that sequence. Some single operations are expensive, but they are rare enough that the average stays low. A dynamic array push is O(1) amortized even though one push in a while costs O(n).

## 70: Why is a dynamic array push O(1) amortized?

When the array is full, the engine allocates a new buffer about twice as big and copies the old items. The copy costs O(n), but it happens only after the size doubles. The copies add up to at most about 2n over n pushes. Divide by n pushes and the average cost per push is constant.

## 71: What is amortized analysis for a stack with a multi-pop operation?

Suppose a stack has push, pop and a multiPop(k) that removes up to k items. A single multiPop can cost O(n), but each item is pushed once and popped once overall. Over a sequence of n operations, the total work is O(n), so each operation is O(1) amortized.

## 72: What is the complexity of Array.prototype.flat and flatMap?

flat(depth) visits every element of the nested arrays down to the given depth. It is O(total number of elements that it visits). flatMap does the same work as map followed by flat with depth 1, so it is O(n) for the total of its input and output.

## 73: What is the complexity of Object.groupBy?

Object.groupBy(items, callback) calls the callback once per item and adds each item to a group. If the callback is O(1), the total is O(n). Each group is an array, and adding to it is amortized O(1). It returns an object with no prototype, so lookups use the group keys directly.

## 74: What is the complexity of toSorted and reverse?

reverse changes the array in place and takes O(n) time. toReversed makes a copy first, so it is also O(n) time and O(n) space. toSorted makes a copy and sorts it, so it is O(n log n) time and O(n) space. Use sort when you can change the input and toSorted when you cannot.

## 75: What is the complexity of iterating over a Map or a Set?

Iterating over all entries of a Map or a Set takes O(n), where n is the number of entries. The order is insertion order. Deleting an entry while you iterate is allowed, and each delete is O(1) on average.

## 76: How does a generator change the space complexity of a pipeline?

If you map and filter a big array into new arrays at each step, you use O(n) extra space per step. A generator yields one item at a time, so the pipeline uses O(1) extra space for the items in flight. The time is the same, O(n) per step, but memory stays flat.

```javascript
function* mapFilter(items, fn, predicate) {
  for (const item of items) {
    const value = fn(item);
    if (predicate(value)) yield value;
  }
}
```

## 77: When is an O(n squared) algorithm acceptable?

When n is small and bounded, such as a list of 20 form fields or 50 menu items, an O(n squared) algorithm is fine. The clearer code may be worth more than the speed gain. You should still say what the expected maximum of n is, and add a note if the input may grow.

## 78: Why can an O(n log n) algorithm be slower than an O(n squared) one?

Big-O hides constant factors and does not describe small inputs. An algorithm with a large constant, many memory allocations or poor cache use can lose to a simpler algorithm at small n. Insertion sort is O(n squared), but it is faster than merge sort on very small arrays, which is why many sort libraries switch to it for small pieces.

## 79: What is the complexity of String.prototype.includes or indexOf?

A simple search for a pattern of length m in a text of length n is O(n * m) in the worst case. Engines use faster algorithms for common cases, so the practical cost is often close to O(n). When you care about the worst case, a linear algorithm like KMP gives O(n + m).

## 80: What is catastrophic backtracking in a regular expression?

Some regular expressions can take exponential time on certain inputs because the engine tries every way to split the text. The pattern /(a+)+$/ on a string of many a characters followed by a character that does not match is an example. This is called ReDoS. The fix is to rewrite the pattern so it has no nested quantifiers over the same characters, or to use a linear engine.

## 81: What is the complexity of Array.prototype.join?

join builds one string from all items, so it is O(total length of the output). It does not repeat work per item, so it is much faster than joining in a loop with +=, which may copy the result many times in older engines.

## 82: How do you analyze a function that loops over two arrays of sizes n and m?

Use two variables in the complexity, O(n + m) if you loop over each one once, or O(n * m) if you loop over every pair. Do not write O(n) when the input has two sizes that can both change. Stating both variables makes the answer clearer to the reader.

## 83: What is the complexity of merging two sorted arrays?

Use two pointers, one for each array, and take the smaller head each time. Each step moves one pointer, so the total work is O(n + m) time and O(n + m) space for the output.

## 84: What is the complexity of finding intersection of two arrays with nested loops versus a Set?

With nested loops, each item in the first array is compared with each item in the second, so the time is O(n * m). Put the second array in a Set, and each lookup is O(1) on average, so the time is O(n + m) with O(m) extra space.

```javascript
function intersect(a, b) {
  const lookup = new Set(b);
  return a.filter((item) => lookup.has(item));
}
```

## 85: What is the complexity of finding the k-th largest item with a sort versus a heap?

Sorting the whole array takes O(n log n) and then picks the item at position k. Keeping a min-heap of size k while you scan takes O(n log k), because each push or pop costs O(log k). When k is small compared with n, the heap approach is faster. Quickselect gives O(n) on average.

## 86: What is the complexity of counting sort and radix sort?

Counting sort works on integers in a known range from 0 to k. It takes O(n + k) time and O(k) extra space. Radix sort sorts integers digit by digit with a stable inner sort, which takes O(d * (n + b)) for d digits in base b. These sorts beat O(n log n) only when the keys fit the assumptions.

## 87: What is the complexity of a prefix sum array and a range query?

Building a prefix sum array takes O(n) time and O(n) space. After that, the sum of any range is one subtraction, so each query is O(1). This is a trade-off: you pay memory and a setup cost to make many queries fast.

```javascript
function buildPrefix(numbers) {
  const prefix = [0];
  for (let i = 0; i < numbers.length; i++) {
    prefix.push(prefix[i] + numbers[i]);
  }
  return prefix;
}

// sum of items from index l to r (inclusive)
const rangeSum = (prefix, l, r) => prefix[r + 1] - prefix[l];
```

## 88: How do you find the complexity of a memoized recursive function?

Count the number of distinct inputs the function can get, then multiply by the work done per input, excluding calls already cached. If there are n distinct states and each does O(1) work, the total is O(n). The cache takes O(n) space, and the call stack can reach O(n) depth.

## 89: How does a Set fix an O(n squared) duplicate check?

The naive check uses indexOf inside a loop, which is O(n) per item, so O(n squared) in total. Replacing indexOf with a Set lookup makes each check O(1) on average, so the total is O(n). The trade-off is O(n) extra memory for the Set.

## 90: What is the complexity of the LRU cache built with a Map?

A Map keeps insertion order. To mark a key as recently used, you delete it and set it again, and to evict the oldest key you take the first key from the iterator. Get, set and evict are O(1) on average, so the cache operations are O(1).

```javascript
class LruCache {
  constructor(limit) {
    this.limit = limit;
    this.map = new Map();
  }
  get(key) {
    if (!this.map.has(key)) return undefined;
    const value = this.map.get(key);
    this.map.delete(key);
    this.map.set(key, value);
    return value;
  }
  set(key, value) {
    this.map.delete(key);
    this.map.set(key, value);
    if (this.map.size > this.limit) {
      this.map.delete(this.map.keys().next().value);
    }
  }
}
```

## 91: How do you analyze sorting an array of objects by several keys?

The comparator runs once per comparison, and it reads each key in O(1). The sort still makes about n log n comparisons, so the total is O(n log n) times the cost of the comparator. If the comparator does heavy work, such as parsing dates on each call, precompute those values before sorting.

## 92: What is the complexity of Math.max with a spread of a large array?

Math.max(...arr) is O(n) in time, but spreading a huge array passes every item as an argument. Engines have a limit on the number of arguments, so very large arrays throw a RangeError. A loop or reduce avoids the limit and has the same O(n) time.

## 93: What is the complexity of streaming a file line by line in Node.js compared with reading the whole file?

Reading the whole file with fs.readFile takes O(s) time and O(s) memory, where s is the file size. Streaming with readline or a stream reads chunks and handles each line as it arrives, so the time is still O(s) but the memory stays small and constant for each chunk.

```javascript
import { createReadStream } from "node:fs";
import { createInterface } from "node:readline";

const lines = createInterface({ input: createReadStream("big.log") });
let count = 0;
for await (const line of lines) {
  count += 1;
}
console.log(count);
```

## 94: When would you pick a linked list over an array?

Pick a linked list when you insert or remove many items at a known node, and you do not need fast access by index. Arrays are usually faster in practice because their items sit next to each other in memory, which the CPU cache likes. A linked list makes sense for a few special cases, such as an LRU cache with a node reference.

## 95: How do you compare the complexity of two algorithms for a code review?

State the variables and the expected size of each input. Give the time and space for both options, and mention the worst case and the typical case. Then measure with realistic data, because constant factors and memory use can change the result. A short comment in the code with the complexity helps the next reader.

## 96: What is the difference between O(log n) and O(n) search in a real app?

For 1,000 items, a linear scan may take about 1,000 steps and a binary search about 10. For a few dozen items the difference is not noticeable. It starts to matter when the search runs in a hot path, such as on every key press, or when the data has millions of items.

## 97: What is the complexity of a debounced function?

The debounce itself is O(1) per call, because it only clears and sets a timer. The total work depends on how often the wrapped function runs. Debounce lowers the number of calls, which can turn an expensive function from running on every event into running once after events stop.

## 98: How does the choice between Array and Set affect a list of allowed values?

An array is fine for a short list that you scan once. For a list with many values that you check again and again, a Set gives O(1) checks, while includes on an array costs O(n) each time. Choose the Set when checks happen often and the list is large.

## 99: What is the cost of a database index in terms of complexity?

An index on a column is usually a B-tree, which gives lookups in O(log n) time. Without an index the database scans the table, which is O(n). Inserts and updates get slower with more indexes, because each index must also be changed, so the trade-off is read speed against write speed and storage.

## 100: What is the most common mistake when estimating complexity?

A common mistake is to ignore hidden loops. A call like includes, indexOf, splice or a database query inside a loop adds a factor of n. Another mistake is to forget that a helper function may cost more than it looks. Check each call inside the loop, not only the loop itself.

# Advanced Questions (101-150)

## 101: What is the master theorem?

The master theorem solves recurrences of the form T(n) = a T(n / b) + f(n), where a is the number of subproblems, b is how much the input shrinks, and f(n) is the work done outside the recursive calls. Let c = log base b of a. If f(n) is O(n^(c - e)) for some e > 0, then T(n) is Theta(n^c). If f(n) is Theta(n^c), then T(n) is Theta(n^c log n). If f(n) is Omega(n^(c + e)) and the regularity condition holds, then T(n) is Theta(f(n)).

## 102: Use the master theorem on T(n) = 2T(n / 2) + n.

Here a = 2, b = 2, so c = log2(2) = 1. The work f(n) = n is Theta(n^1), which matches the middle case. So T(n) is Theta(n log n). This is the recurrence for merge sort.

## 103: Use the master theorem on T(n) = T(n / 2) + 1.

Here a = 1, b = 2, so c = 0. The work f(n) = 1 is Theta(n^0), which matches the middle case. So T(n) is Theta(log n). This is the recurrence for binary search.

## 104: Use the master theorem on T(n) = 2T(n / 2) + n squared.

Here c = 1 and f(n) = n squared is Omega(n^(1 + e)) for e = 1. The regularity condition holds because 2 (n / 2) squared is n squared / 2, which is at most 1/2 times f(n). So the third case applies and T(n) is Theta(n squared). The work at the top level dominates.

## 105: When does the master theorem not apply?

It does not apply when the work does not fit one of the three polynomial cases. Examples are T(n) = 2T(n / 2) + n / log n, where the difference from n is a log factor, and T(n) = T(n - 1) + n, where the input shrinks by subtraction, not division. For these you use the recursion tree method, the substitution method, or the Akra-Bazzi method.

## 106: What is the Akra-Bazzi method?

Akra-Bazzi is a more general form of the master theorem. It handles unequal splits, such as T(n) = T(n / 3) + T(2n / 3) + n, where the subproblems are not the same size. You find a value p such that the sum of a_i times b_i to the power of p equals 1, then the answer is Theta(n^p times the integral of f(u) / u^(p + 1)). It is more work than the master theorem, but it covers more recurrences.

## 107: What is the recursion tree method?

You draw the tree of calls and add up the work at each level. For T(n) = 3T(n / 4) + n, the tree has log4(n) levels. Level i has 3^i subproblems of size n / 4^i, so its work is (3/4)^i times n. This is a geometric series with ratio less than 1, so the total is dominated by the root and T(n) is Theta(n).

## 108: How does Strassen's algorithm change matrix multiplication complexity?

The naive method multiplies two n by n matrices in O(n^3) time with 8 recursive products on half-size blocks. Strassen's method uses 7 products, which gives T(n) = 7T(n / 2) + O(n squared). The master theorem gives O(n^(log2 7)), about O(n^2.81). It is faster for large matrices but has big constants, so libraries use it only above a size threshold.

## 109: How do you prove a recurrence bound with the substitution method?

Guess the bound and prove it by induction. To show T(n) = 2T(n / 2) + n is O(n log n), assume T(k) is at most c k log k for smaller k. Then T(n) is at most 2 c (n / 2) log(n / 2) + n, which is c n log n - c n + n. This is at most c n log n when c is at least 1, so the guess holds. The proof must include the base case too.

## 110: Why can no comparison sort beat O(n log n) in the worst case?

A comparison sort can be drawn as a decision tree where each comparison splits the possible orders in two. There are n! possible orders of n distinct items, so the tree needs at least log2(n!) comparisons in the worst case. Stirling's approximation shows that log2(n!) is about n log2 n, so the lower bound is Omega(n log n).

## 111: What is an adversary argument?

An adversary argument proves a lower bound by letting an adversary answer each query in the way that keeps the answer unknown for as long as possible. For example, to find the largest of n items by comparisons, you need at least n - 1 comparisons, because each comparison can rule out at most one item as the maximum. The adversary always chooses the answer that keeps as many candidates alive.

## 112: Why does quick sort have O(n squared) worst case and how is it avoided?

Quick sort picks a pivot and partitions the array. If the pivot is always the smallest or largest item, each partition removes only one item, so the recurrence is T(n) = T(n - 1) + O(n), which is O(n squared). Choosing a random pivot makes this bad case very unlikely on any input, and the expected time becomes O(n log n). Median-of-three and introsort are other ways to reduce the risk.

## 113: What is expected running time?

Expected running time is the average time over the random choices the algorithm makes, for a fixed input. It is different from average-case time, which averages over the inputs. Randomized quick sort uses about 2n ln n comparisons in expectation for any input, which makes the bound hold for every input without assuming the data is random.

## 114: What are the three methods of amortized analysis?

The aggregate method adds the total cost of n operations and divides by n. The accounting method gives each operation a charge that may be more or less than its real cost, and the extra credit pays for later expensive steps. The potential method defines a potential function over the state of the data structure, and the amortized cost is the real cost plus the change in potential. All three give the same answers, but some proofs are easier with one method than another.

## 115: How do you prove a dynamic array has O(1) amortized push with the potential method?

Define the potential as 2 times the number of items minus the capacity. Right after a resize, the potential is near zero. A push without a resize adds 2 to the potential and costs 1, so the amortized cost is 3. A push with a resize copies n items, but the potential drops by about n, which pays for the copy. Each push has amortized cost O(1).

## 116: What is the amortized cost of incrementing a binary counter?

A single increment can flip many bits, so its worst case is O(k) for a k-bit counter. But the bit at position i flips once every 2^i increments. Adding the flips over n increments gives n + n/2 + n/4 + ... which is at most 2n. So the amortized cost is O(1) per increment. The accounting method charges one credit for each bit that becomes 1, which pays for its later flip back to 0.

## 117: What is a splay tree and what is its amortized cost?

A splay tree moves each accessed node to the root using rotations. A single access can cost O(n) if the tree is a long chain. Over a sequence of m operations on n keys, the total cost is O(m log n), so each operation is O(log n) amortized. The splay tree is self-adjusting, so it needs no balance information in each node.

## 118: What is the expected cost of hash table operations with universal hashing?

If keys are hashed with a hash function chosen at random from a universal family, then the expected number of collisions for any two distinct keys is at most 1 over the number of buckets. With a table of size m that holds n items and resizes to keep n / m at most a constant, the expected cost of a lookup is O(1). The randomness is in the hash choice, not in the input, so an attacker cannot force the worst case.

## 119: How can an attacker turn a hash table into an O(n squared) problem?

If the attacker knows the hash function and can pick keys that all land in the same bucket, each insert scans a growing list. Inserting n keys then costs O(n squared). This is called hash flooding. Good implementations defend against it with randomized hash seeds. Some other hash table designs, such as Java's HashMap, turn a long bucket into a balanced tree so the worst case is O(log n) per lookup.

## 120: What is the complexity of the Floyd-Warshall algorithm and when do you use it?

Floyd-Warshall finds the shortest path between every pair of vertices in O(V^3) time and O(V^2) space. It uses dynamic programming over intermediate vertices and works with negative edges as long as there are no negative cycles. For a dense graph with few vertices it is simple and fast. For a large sparse graph, running Dijkstra from each vertex is usually better.

## 121: What is the complexity of Bellman-Ford and why use it over Dijkstra?

Bellman-Ford runs in O(V * E) time because it relaxes every edge V - 1 times. It handles negative edge weights, and it detects a negative cycle if the distances still change after V - 1 rounds. Dijkstra is O((V + E) log V) with a heap, but it needs all weights to be non-negative.

## 122: What is the complexity of A* search?

A* has no simple general complexity because it depends on the heuristic. With a perfect heuristic it expands only the nodes on the best path. With a poor heuristic that gives no information, it behaves like Dijkstra. In the worst case, the number of expanded nodes can grow exponentially with the path length, so the heuristic quality decides the practical cost.

## 123: What do P and NP mean in complexity analysis?

P is the set of problems that can be solved by an algorithm in polynomial time, such as O(n^k) for some constant k. NP is the set of problems where a proposed answer can be checked in polynomial time. Problems like the travelling salesman decision problem and boolean satisfiability are NP-complete, which means they are as hard as any problem in NP. No polynomial algorithm is known for them, and finding one would prove P equals NP.

## 124: What is pseudo-polynomial time?

An algorithm is pseudo-polynomial if its time is polynomial in the value of the numbers in the input, not in the number of bits used to write them. The 0/1 knapsack algorithm with a table over capacity W takes O(n W) time. If W is written in binary, its size is about log W bits, so the running time is exponential in the input size. That is why knapsack is still NP-complete.

## 125: Why does Big-O miss memory hierarchy effects?

Big-O counts operations and assumes every memory access costs the same. In real machines, a cache miss can cost 100 times more than a cache hit. Two algorithms with the same O(n log n) bound can differ a lot if one walks memory in order and the other jumps around. Cache-friendly layouts, such as arrays of numbers instead of linked lists of objects, can be faster even with the same Big-O class.

## 126: What are work and span in parallel analysis?

Work is the total time of all the operations if one processor runs them. Span is the length of the longest chain of steps that must run one after another, which is the time with unlimited processors. For a parallel sum with a tree of additions, the work is O(n) and the span is O(log n). Brent's theorem says that with p processors the time is about work / p plus span.

## 127: What does Amdahl's law say about speed-up?

If a fraction f of a program can be made parallel and the rest is serial, the best speed-up with p processors is 1 / ((1 - f) + f / p). If 10 percent of the work is serial, the speed-up can never be more than 10 times, even with infinite processors. Big-O of the parallel part does not help if the serial part dominates.

## 128: What is the complexity of a B-tree in the external memory model?

In the external memory model, the cost is the number of disk blocks read or written, not the number of comparisons. A B-tree with branching factor B holds n keys in height log base B of n. A lookup reads O(log_B n) blocks. Because B can be hundreds, this is only a few disk reads for millions of keys.

## 129: What is the expected complexity of a skip list?

A skip list stores a sorted linked list with extra forward pointers at random levels. Each level is chosen with probability 1/2 or so, so there are about log n levels on average. Search, insert and delete take expected O(log n) time. The bound is in expectation, so the worst case is still O(n), but it is very unlikely.

## 130: What is the complexity and trade-off of a Bloom filter?

A Bloom filter uses m bits and k hash functions. Insert and lookup take O(k) time, which is constant for a fixed k. Space is O(m) bits and does not depend on the size of the items stored. It can say an item is probably in the set, but never says an item is absent when it is present. The false positive rate depends on m, k and n, and the optimal k is about (m / n) ln 2.

## 131: Why is virtual DOM diffing O(n) with keys and much slower without them?

General tree edit distance between two trees is far more expensive, around O(n cubed) for the best known general algorithms. React and similar libraries use heuristics: they only compare siblings at the same level, and they use keys to match items in a list. With keys, moving items in a list is handled in O(n) time. Without keys, the diff may treat many items as changed.

## 132: What is the complexity of rendering a long list with virtualization?

Without virtualization, rendering n rows costs O(n) for the DOM and layout work. With virtualization you render only the rows that fit in the viewport, about v items, so each scroll update is O(v) plus the cost to find the visible range. If you find the range with a binary search over row offsets, that step is O(log n).

## 133: How does the cost of offset pagination compare with keyset pagination?

With offset pagination, the database has to skip the first offset rows before it returns the next page, so the cost is roughly O(offset + limit). The cost grows with each page. Keyset pagination uses the last seen key, such as WHERE id > last_id ORDER BY id LIMIT 20. With an index on id, each page costs O(log n + limit), which stays flat as the user goes deeper.

## 134: How do you pick between a trie and a linear filter for autocomplete?

A linear filter checks each word against the prefix, so it costs O(total characters) per query. A trie walks the prefix once, which costs O(prefix length), and then collects the matches below that node, which costs O(number of matches) if you stop at a limit. For a small dictionary of a few hundred words, a filter is fine. For large dictionaries with frequent queries, the trie is better, and the trade-off is memory.

## 135: How does rate limiting compare in cost for a sliding log and a token bucket?

A sliding log keeps a timestamp for each request in the window. Checking the limit removes old timestamps and counts the rest, which costs O(k) memory for k requests in the window. A token bucket keeps two numbers, the token count and the last refill time, so it uses O(1) memory and O(1) time per request. The sliding log is more exact, and the token bucket is cheaper.

## 136: How do you deduplicate events in a stream with bounded memory?

Storing all event IDs in a Set grows without limit, which is O(n) memory. A bounded LRU cache of recent IDs keeps the memory fixed at O(k) and checks each event in O(1). A Bloom filter uses even less memory but can drop a new event by mistake at a small rate. Choose based on how many duplicates can arrive late and how much error the system can accept.

## 137: What is the difference in cost between running promises in series and in parallel?

In series, each await waits for the previous one, so the total time is the sum of all the times. In parallel with Promise.all, the total time is about the longest single task, as long as the tasks do not share a limited resource. The total work is the same, but the wall-clock time drops. For many requests, you may still need a concurrency limit so the server is not overloaded.

```javascript
// series: total time is the sum of all calls
for (const id of ids) {
  await fetchItem(id);
}

// parallel: total time is about the slowest call
const items = await Promise.all(ids.map((id) => fetchItem(id)));
```

## 138: What is the complexity of the Myers diff algorithm?

The Myers algorithm finds the shortest edit script between two sequences of lengths N and M, where D is the size of the edit. Its time is O((N + M) D) and it uses O(N + M) space in its basic form. When two files are similar, D is small, so the diff is fast even for long files. When they are very different, it can approach O((N + M) squared).

## 139: What is the complexity of edit distance and how do you reduce its space?

The Levenshtein edit distance between strings of length n and m fills an n by m table, so the time is O(n m). Each row depends only on the row above, so you can keep two rows and reduce the space from O(n m) to O(min(n, m)). To recover the actual edits, you need the full table or a more complex trace.

## 140: What is the complexity of the longest increasing subsequence and how do you get O(n log n)?

The simple dynamic programming version compares each pair of items and takes O(n squared). Keeping a list of the smallest tail value for each subsequence length, and using binary search to place each new value, gives O(n log n) time and O(n) space. The list does not show the actual subsequence, but you can recover it with extra links.

## 141: What is the complexity of a dynamic programming solution in general?

Count the number of states and the work per state. A table with n values and O(1) transitions is O(n). Two indexes give O(n m) states. The time is the number of states times the transitions, and the space is the table size unless you can drop old rows. Writing the states clearly first makes the complexity easy to read.

## 142: Why is set cover or subset sum considered hard even though they look simple?

Subset sum asks whether some subset of numbers adds up to a target. The trivial method checks all subsets, which is O(2^n). A dynamic programming table over sums runs in O(n * target), which is polynomial in the target value but exponential in the number of bits in the target. That is why the problem is NP-complete even though the table is fast for small targets.

## 143: What is an algebraic decision tree lower bound?

An algebraic decision tree is a model where each node tests the sign of a polynomial of the input. Element uniqueness, which asks whether any two numbers in a list are equal, needs Omega(n log n) operations in that model. The proof counts the connected components of the set of inputs with distinct values. It explains why hashing, which is outside this model, can beat the bound on average.

## 144: When is hashing better than sorting for deduplication?

Sorting the input takes O(n log n) time with no extra hashing cost and works for any key that can be compared. Hashing with a Set takes O(n) expected time and O(n) extra memory. Hashing is faster on large inputs when the keys are hashable and memory is available. Sorting is better when you need the output sorted anyway, or when memory is tight and streaming through a sorted file is possible.

## 145: What is the complexity of updating an immutable data structure with path copying?

Persistent trees and immutable lists copy only the nodes on the path from the root to the changed item. In a balanced tree with n items, that is O(log n) new nodes per update, and the rest of the tree is shared with the old version. Libraries such as Immer and persistent collections use this idea. A plain spread copy of an array costs O(n) per update.

## 146: How does structural sharing affect the cost of state updates in a UI store?

If a state update copies only the changed objects and their parents, the cost is proportional to the depth of the change, not the size of the state. Comparing the old and new state with reference checks is then cheap, because unchanged branches are the same object. A full deep clone on each update is O(size of state) and quickly becomes slow for large stores.

## 147: How do you analyze the complexity of a concurrent data structure?

Big-O counts steps, but with threads you also have to count waiting. A lock makes some operations wait for others, so the cost depends on contention. A lock-free queue may have O(1) amortized operations on average, but a retry can run again under heavy contention. In practice you measure throughput under load and check how it changes with the number of threads.

## 148: How do you choose an algorithm from the constraints of a problem?

Use the input limits to pick a class. If n is 10 to 20, exponential time may be fine. If n is about 1,000, O(n squared) is usually fine. If n is about 100,000, you need O(n log n) or better. If n is up to 10 to the power of 8, you need O(n) with a small constant. This rule of thumb is based on about 10^8 to 10^9 simple operations per second in a compiled language, and it is a starting point for the design.

## 149: Why should you measure after you analyze complexity?

Complexity gives you the shape of the cost, but constants, memory layout, garbage collection and I/O decide the real time. Benchmark with real data of the expected size, and warm up the code first in JavaScript, since the JIT compiler changes speed after the first runs. Profiling with the Node.js inspector or the flame graph shows where time goes. Use the measurement to decide, and use Big-O to reason about how the cost grows.

## 150: How do you present a complexity analysis in an interview?

State what n and any other variables mean. Give the time and space for the chosen approach, and say whether the bound is worst case, average case or amortized. Mention a better or simpler option and why you did not pick it. Test the edge cases, such as empty input, one item and very large input. Keep the answer short, and offer to show the code or a benchmark if the interviewer wants more detail.
