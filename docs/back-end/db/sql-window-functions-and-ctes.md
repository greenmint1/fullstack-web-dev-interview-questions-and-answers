# SQL Window Functions and CTEs Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on SQL window functions and common table expressions (CTEs): 50 easy, 50 moderate and 50 advanced. The examples use standard SQL with PostgreSQL 16 as the main dialect. Where MySQL 8+, SQL Server or SQLite behave differently, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a window function?](#1-what-is-a-window-function)
- [2: How is a window function different from GROUP BY?](#2-how-is-a-window-function-different-from-group-by)
- [3: What does the OVER clause do?](#3-what-does-the-over-clause-do)
- [4: What does PARTITION BY do in a window?](#4-what-does-partition-by-do-in-a-window)
- [5: Can you use a window function in a WHERE clause?](#5-can-you-use-a-window-function-in-a-where-clause)
- [6: What is ROW_NUMBER?](#6-what-is-row_number)
- [7: What is RANK and how does it handle ties?](#7-what-is-rank-and-how-does-it-handle-ties)
- [8: What is DENSE_RANK?](#8-what-is-dense_rank)
- [9: What is the difference between ROW_NUMBER, RANK and DENSE_RANK?](#9-what-is-the-difference-between-row_number-rank-and-dense_rank)
- [10: What does NTILE do?](#10-what-does-ntile-do)
- [11: What does LAG do?](#11-what-does-lag-do)
- [12: What does LEAD do?](#12-what-does-lead-do)
- [13: How do you use LAG to compute the change from the previous row?](#13-how-do-you-use-lag-to-compute-the-change-from-the-previous-row)
- [14: What is FIRST_VALUE?](#14-what-is-first_value)
- [15: What is LAST_VALUE and why does it sometimes return the current row?](#15-what-is-last_value-and-why-does-it-sometimes-return-the-current-row)
- [16: What is NTH_VALUE?](#16-what-is-nth_value)
- [17: What is the default window frame when ORDER BY is used?](#17-what-is-the-default-window-frame-when-order-by-is-used)
- [18: What is the default frame when there is no ORDER BY?](#18-what-is-the-default-frame-when-there-is-no-order-by)
- [19: What does a running total look like in SQL?](#19-what-does-a-running-total-look-like-in-sql)
- [20: What is a moving average and how do you write one?](#20-what-is-a-moving-average-and-how-do-you-write-one)
- [21: What are the common frame bounds?](#21-what-are-the-common-frame-bounds)
- [22: What is the difference between ROWS and RANGE in a frame?](#22-what-is-the-difference-between-rows-and-range-in-a-frame)
- [23: What does PARTITION BY look like with more than one column?](#23-what-does-partition-by-look-like-with-more-than-one-column)
- [24: What is a CTE?](#24-what-is-a-cte)
- [25: Why use a CTE instead of a subquery?](#25-why-use-a-cte-instead-of-a-subquery)
- [26: Can one WITH clause define more than one CTE?](#26-can-one-with-clause-define-more-than-one-cte)
- [27: Is a CTE the same as a view?](#27-is-a-cte-the-same-as-a-view)
- [28: What is a recursive CTE?](#28-what-is-a-recursive-cte)
- [29: What does the anchor member of a recursive CTE do?](#29-what-does-the-anchor-member-of-a-recursive-cte-do)
- [30: What does the recursive member do?](#30-what-does-the-recursive-member-do)
- [31: Write a recursive query that lists an employee and all their managers up the chain.](#31-write-a-recursive-query-that-lists-an-employee-and-all-their-managers-up-the-chain)
- [32: Do you need the RECURSIVE keyword in PostgreSQL?](#32-do-you-need-the-recursive-keyword-in-postgresql)
- [33: What is the difference between UNION and UNION ALL in a recursive CTE?](#33-what-is-the-difference-between-union-and-union-all-in-a-recursive-cte)
- [34: How do you stop a recursive CTE from running forever?](#34-how-do-you-stop-a-recursive-cte-from-running-forever)
- [35: How do you generate a series of dates with a CTE?](#35-how-do-you-generate-a-series-of-dates-with-a-cte)
- [36: What is the ROW_NUMBER used for deduplication?](#36-what-is-the-row_number-used-for-deduplication)
- [37: How do you get the top N rows per group?](#37-how-do-you-get-the-top-n-rows-per-group)
- [38: What is a percent of total in a window?](#38-what-is-a-percent-of-total-in-a-window)
- [39: What does an empty OVER clause mean?](#39-what-does-an-empty-over-clause-mean)
- [40: What does COUNT(*) OVER () return?](#40-what-does-count-over--return)
- [41: Can you name a window and reuse it?](#41-can-you-name-a-window-and-reuse-it)
- [42: What is the difference between a CTE and a temporary table?](#42-what-is-the-difference-between-a-cte-and-a-temporary-table)
- [43: Can a CTE insert, update or delete rows?](#43-can-a-cte-insert-update-or-delete-rows)
- [44: What is the difference between a window function and a scalar subquery in SELECT?](#44-what-is-the-difference-between-a-window-function-and-a-scalar-subquery-in-select)
- [45: How do you get the previous and next value in one query?](#45-how-do-you-get-the-previous-and-next-value-in-one-query)
- [46: What is a gap and island problem?](#46-what-is-a-gap-and-island-problem)
- [47: Do window functions work with JOIN?](#47-do-window-functions-work-with-join)
- [48: Can you use aggregate functions as window functions?](#48-can-you-use-aggregate-functions-as-window-functions)
- [49: Which databases support window functions?](#49-which-databases-support-window-functions)
- [50: What is the most common mistake beginners make with window functions?](#50-what-is-the-most-common-mistake-beginners-make-with-window-functions)

### Moderate Questions (51-100)

- [51: How does the frame differ between ROWS and RANGE when values repeat?](#51-how-does-the-frame-differ-between-rows-and-range-when-values-repeat)
- [52: How do you compute a running total that resets for each group?](#52-how-do-you-compute-a-running-total-that-resets-for-each-group)
- [53: How do you find the difference between each row and the first row of its group?](#53-how-do-you-find-the-difference-between-each-row-and-the-first-row-of-its-group)
- [54: How do you find users whose activity streak was at least three days long?](#54-how-do-you-find-users-whose-activity-streak-was-at-least-three-days-long)
- [55: How do you compute the median with window functions?](#55-how-do-you-compute-the-median-with-window-functions)
- [56: What is PERCENT_RANK?](#56-what-is-percent_rank)
- [57: What is CUME_DIST?](#57-what-is-cume_dist)
- [58: How do you use PERCENT_RANK to find the top 10 percent of customers?](#58-how-do-you-use-percent_rank-to-find-the-top-10-percent-of-customers)
- [59: How does FIRST_VALUE with IGNORE NULLS work?](#59-how-does-first_value-with-ignore-nulls-work)
- [60: How do you fill forward missing values in PostgreSQL?](#60-how-do-you-fill-forward-missing-values-in-postgresql)
- [61: What is the difference between COUNT(column) and COUNT(*) in a window?](#61-what-is-the-difference-between-countcolumn-and-count-in-a-window)
- [62: How do you calculate a year over year change?](#62-how-do-you-calculate-a-year-over-year-change)
- [63: What does the NTH_VALUE frame issue look like?](#63-what-does-the-nth_value-frame-issue-look-like)
- [64: How do you pick the latest row per group without ROW_NUMBER?](#64-how-do-you-pick-the-latest-row-per-group-without-row_number)
- [65: Is DISTINCT ON faster than ROW_NUMBER?](#65-is-distinct-on-faster-than-row_number)
- [66: How do you write a CTE that calculates a total and then uses it in the main query?](#66-how-do-you-write-a-cte-that-calculates-a-total-and-then-uses-it-in-the-main-query)
- [67: What is the difference between a MATERIALIZED and a NOT MATERIALIZED CTE in PostgreSQL?](#67-what-is-the-difference-between-a-materialized-and-a-not-materialized-cte-in-postgresql)
- [68: Why would you force a CTE to be materialized?](#68-why-would-you-force-a-cte-to-be-materialized)
- [69: Can a CTE be used more than once in the same query?](#69-can-a-cte-be-used-more-than-once-in-the-same-query)
- [70: How do you rank rows within each group and show the rank next to the group total?](#70-how-do-you-rank-rows-within-each-group-and-show-the-rank-next-to-the-group-total)
- [71: How do you find the first and last event per user in one query?](#71-how-do-you-find-the-first-and-last-event-per-user-in-one-query)
- [72: How do you compute time between consecutive events?](#72-how-do-you-compute-time-between-consecutive-events)
- [73: How do you sessionize events where a gap of 30 minutes starts a new session?](#73-how-do-you-sessionize-events-where-a-gap-of-30-minutes-starts-a-new-session)
- [74: What happens to a window function when you add a JOIN to a one to many table?](#74-what-happens-to-a-window-function-when-you-add-a-join-to-a-one-to-many-table)
- [75: How do you compute the share of a group total inside a GROUP BY query?](#75-how-do-you-compute-the-share-of-a-group-total-inside-a-group-by-query)
- [76: How do you write a CTE that is easier to read than nested subqueries?](#76-how-do-you-write-a-cte-that-is-easier-to-read-than-nested-subqueries)
- [77: What does the WITH clause look like for a query that reads its own previous step?](#77-what-does-the-with-clause-look-like-for-a-query-that-reads-its-own-previous-step)
- [78: Can a non-recursive CTE refer to itself?](#78-can-a-non-recursive-cte-refer-to-itself)
- [79: How do you avoid running a window over too many rows?](#79-how-do-you-avoid-running-a-window-over-too-many-rows)
- [80: What is a window over an expression in the ORDER BY of the OVER clause?](#80-what-is-a-window-over-an-expression-in-the-order-by-of-the-over-clause)
- [81: How do NULLs sort in window ORDER BY clauses?](#81-how-do-nulls-sort-in-window-order-by-clauses)
- [82: How do you rank with a secondary sort that makes ties deterministic?](#82-how-do-you-rank-with-a-secondary-sort-that-makes-ties-deterministic)
- [83: How do you paginate with keyset pagination using window functions?](#83-how-do-you-paginate-with-keyset-pagination-using-window-functions)
- [84: How do you call this query from Node.js with the pg package?](#84-how-do-you-call-this-query-from-nodejs-with-the-pg-package)
- [85: How do you run a recursive CTE in Node.js with pg?](#85-how-do-you-run-a-recursive-cte-in-nodejs-with-pg)
- [86: Why does a window function sometimes give a different result after you add an index?](#86-why-does-a-window-function-sometimes-give-a-different-result-after-you-add-an-index)
- [87: What is the cost of a window function?](#87-what-is-the-cost-of-a-window-function)
- [88: How can you reduce sorts when you have several windows?](#88-how-can-you-reduce-sorts-when-you-have-several-windows)
- [89: How do you find the rows that changed from the previous day?](#89-how-do-you-find-the-rows-that-changed-from-the-previous-day)
- [90: How do you get the most recent value for each column across rows with gaps?](#90-how-do-you-get-the-most-recent-value-for-each-column-across-rows-with-gaps)
- [91: What does a cross join with a CTE look like?](#91-what-does-a-cross-join-with-a-cte-look-like)
- [92: What is the difference between PARTITION BY and GROUP BY for the final result?](#92-what-is-the-difference-between-partition-by-and-group-by-for-the-final-result)
- [93: Can window functions be used in an UPDATE statement?](#93-can-window-functions-be-used-in-an-update-statement)
- [94: What is the order of execution for a query with CTEs and windows?](#94-what-is-the-order-of-execution-for-a-query-with-ctes-and-windows)
- [95: How do you compare the current row with the average of its group?](#95-how-do-you-compare-the-current-row-with-the-average-of-its-group)
- [96: What does a window function with a fixed-size ROWS frame return for the first rows?](#96-what-does-a-window-function-with-a-fixed-size-rows-frame-return-for-the-first-rows)
- [97: How do you write a moving window based on time, not rows?](#97-how-do-you-write-a-moving-window-based-on-time-not-rows)
- [98: Why do you need a unique column in the ORDER BY of a running total?](#98-why-do-you-need-a-unique-column-in-the-order-by-of-a-running-total)
- [99: How do you find duplicate rows with window functions without deleting them?](#99-how-do-you-find-duplicate-rows-with-window-functions-without-deleting-them)
- [100: What are common problems with window functions in production queries?](#100-what-are-common-problems-with-window-functions-in-production-queries)

### Advanced Questions (101-150)

- [101: How does PostgreSQL evaluate window functions internally?](#101-how-does-postgresql-evaluate-window-functions-internally)
- [102: How does the frame affect performance?](#102-how-does-the-frame-affect-performance)
- [103: What is the difference between a sort-based and an index-based window plan?](#103-what-is-the-difference-between-a-sort-based-and-an-index-based-window-plan)
- [104: Why can a top N per group query be slow, and how do you speed it up?](#104-why-can-a-top-n-per-group-query-be-slow-and-how-do-you-speed-it-up)
- [105: What does the planner do with CTEs in PostgreSQL 12 and later?](#105-what-does-the-planner-do-with-ctes-in-postgresql-12-and-later)
- [106: Does a CTE with a volatile function get inlined?](#106-does-a-cte-with-a-volatile-function-get-inlined)
- [107: How do you reason about recursive CTE performance?](#107-how-do-you-reason-about-recursive-cte-performance)
- [108: How does the SEARCH clause work in a recursive CTE?](#108-how-does-the-search-clause-work-in-a-recursive-cte)
- [109: How does the CYCLE clause stop a recursive loop?](#109-how-does-the-cycle-clause-stop-a-recursive-loop)
- [110: How does recursion in SQL Server differ from PostgreSQL?](#110-how-does-recursion-in-sql-server-differ-from-postgresql)
- [111: How do window functions interact with DISTINCT?](#111-how-do-window-functions-interact-with-distinct)
- [112: What does a frame with EXCLUDE do?](#112-what-does-a-frame-with-exclude-do)
- [113: How do you compute a weighted moving average?](#113-how-do-you-compute-a-weighted-moving-average)
- [114: How do you compute a standard deviation over a window?](#114-how-do-you-compute-a-standard-deviation-over-a-window)
- [115: What is a numerically stable way to compute a running average?](#115-what-is-a-numerically-stable-way-to-compute-a-running-average)
- [116: How do you handle a window over an ordered set with ties that must share a rank across partitions?](#116-how-do-you-handle-a-window-over-an-ordered-set-with-ties-that-must-share-a-rank-across-partitions)
- [117: How do you calculate the longest streak of consecutive values?](#117-how-do-you-calculate-the-longest-streak-of-consecutive-values)
- [118: How do you compute the funnel conversion between steps with windows?](#118-how-do-you-compute-the-funnel-conversion-between-steps-with-windows)
- [119: What is a correlated subquery versus a window function?](#119-what-is-a-correlated-subquery-versus-a-window-function)
- [120: How do window functions behave with NULL partition keys?](#120-how-do-window-functions-behave-with-null-partition-keys)
- [121: How can you use a CTE to improve an update that touches millions of rows?](#121-how-can-you-use-a-cte-to-improve-an-update-that-touches-millions-of-rows)
- [122: Why can a data modifying CTE show surprising results?](#122-why-can-a-data-modifying-cte-show-surprising-results)
- [123: How do you find gaps in an ID sequence?](#123-how-do-you-find-gaps-in-an-id-sequence)
- [124: How do you find the median of a value per group with a window?](#124-how-do-you-find-the-median-of-a-value-per-group-with-a-window)
- [125: How do you compute a running median?](#125-how-do-you-compute-a-running-median)
- [126: How do you model a slowly changing dimension and query its current version with windows?](#126-how-do-you-model-a-slowly-changing-dimension-and-query-its-current-version-with-windows)
- [127: How do you build a valid time range for each version with LEAD?](#127-how-do-you-build-a-valid-time-range-for-each-version-with-lead)
- [128: How do you detect overlapping time ranges?](#128-how-do-you-detect-overlapping-time-ranges)
- [129: How would you design a leaderboard that updates often?](#129-how-would-you-design-a-leaderboard-that-updates-often)
- [130: How do you use windows for funnel analysis at scale?](#130-how-do-you-use-windows-for-funnel-analysis-at-scale)
- [131: How do you make a recursive query safe against very deep graphs?](#131-how-do-you-make-a-recursive-query-safe-against-very-deep-graphs)
- [132: How does a path array help with cycle detection?](#132-how-does-a-path-array-help-with-cycle-detection)
- [133: How do you compute a hierarchy total, such as all sales under each manager?](#133-how-do-you-compute-a-hierarchy-total-such-as-all-sales-under-each-manager)
- [134: How do you explain a query plan for a window query?](#134-how-do-you-explain-a-query-plan-for-a-window-query)
- [135: What does work_mem have to do with window functions?](#135-what-does-work_mem-have-to-do-with-window-functions)
- [136: How do you make a window query more repeatable for tests?](#136-how-do-you-make-a-window-query-more-repeatable-for-tests)
- [137: How do you use a CTE in a Node.js service that returns paged data with totals?](#137-how-do-you-use-a-cte-in-a-nodejs-service-that-returns-paged-data-with-totals)
- [138: Why does pg return COUNT(*) OVER () as a string?](#138-why-does-pg-return-count-over--as-a-string)
- [139: How do you handle transactions around a CTE that updates and reads in one statement?](#139-how-do-you-handle-transactions-around-a-cte-that-updates-and-reads-in-one-statement)
- [140: What isolation level issue can window functions face?](#140-what-isolation-level-issue-can-window-functions-face)
- [141: How do you choose between a window function, a GROUP BY and a materialized view for reports?](#141-how-do-you-choose-between-a-window-function-a-group-by-and-a-materialized-view-for-reports)
- [142: How does a CTE affect locking?](#142-how-does-a-cte-affect-locking)
- [143: How do you find the row that caused a sudden drop in a metric?](#143-how-do-you-find-the-row-that-caused-a-sudden-drop-in-a-metric)
- [144: How do you use window functions to compute attribution, such as last touch?](#144-how-do-you-use-window-functions-to-compute-attribution-such-as-last-touch)
- [145: How do you spot data skew in a partitioned window?](#145-how-do-you-spot-data-skew-in-a-partitioned-window)
- [146: How do you compare the performance of a CTE and a subquery in a migration?](#146-how-do-you-compare-the-performance-of-a-cte-and-a-subquery-in-a-migration)
- [147: How do you design a schema so window queries stay fast?](#147-how-do-you-design-a-schema-so-window-queries-stay-fast)
- [148: What does a window function do with an expression that calls a volatile function?](#148-what-does-a-window-function-do-with-an-expression-that-calls-a-volatile-function)
- [149: How would you explain to a team when a CTE is a bad idea?](#149-how-would-you-explain-to-a-team-when-a-cte-is-a-bad-idea)
- [150: How do you decide between window functions and application code for a calculation?](#150-how-do-you-decide-between-window-functions-and-application-code-for-a-calculation)

---

# Easy Questions (1-50)

## 1: What is a window function?

A window function performs a calculation across a set of rows that are related to the current row, but it does not collapse those rows into one result the way `GROUP BY` does. Every input row still appears in the output, and each row gets its own computed value. It is called with an `OVER` clause that describes the window.

## 2: How is a window function different from GROUP BY?

`GROUP BY` reduces many rows to one row per group. A window function keeps every row and adds a new column with the result of the calculation for that row's window. You can select plain columns next to a window function, which you cannot do with an aggregate and no `GROUP BY` for those columns.

```sql
SELECT department, employee, salary,
       AVG(salary) OVER (PARTITION BY department) AS dept_avg
FROM employees;
```

## 3: What does the OVER clause do?

`OVER` turns a function into a window function. It can be empty, which means the window is the whole result set. It can also contain `PARTITION BY` to split rows into groups, `ORDER BY` to set the row order inside the window, and a frame clause that limits which rows count.

## 4: What does PARTITION BY do in a window?

`PARTITION BY` splits the rows into independent groups. The window function restarts for each group, the same way a `GROUP BY` would split the data, but the rows stay in the output.

```sql
SELECT region, order_date, total,
       SUM(total) OVER (PARTITION BY region ORDER BY order_date) AS running_total
FROM orders;
```

## 5: Can you use a window function in a WHERE clause?

No. Window functions run after `WHERE`, `GROUP BY` and `HAVING`, so the values do not exist yet when `WHERE` runs. To filter on a window result, wrap the query in a subquery or a CTE and filter in the outer query.

```sql
WITH ranked AS (
  SELECT id, customer_id, total,
         ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY total DESC) AS rn
  FROM orders
)
SELECT id, customer_id, total
FROM ranked
WHERE rn = 1;
```

## 6: What is ROW_NUMBER?

`ROW_NUMBER()` gives each row a unique number inside its window, starting at 1. When two rows tie on the `ORDER BY` value, one of them still gets the next number, and which one comes first is not guaranteed unless you add a tie breaker to the `ORDER BY`.

## 7: What is RANK and how does it handle ties?

`RANK()` gives tied rows the same number. After a tie, it skips numbers. For example, values 10, 10, 8 get ranks 1, 1, 3.

## 8: What is DENSE_RANK?

`DENSE_RANK()` also gives tied rows the same number, but it does not skip numbers after a tie. Values 10, 10, 8 get dense ranks 1, 1, 2.

## 9: What is the difference between ROW_NUMBER, RANK and DENSE_RANK?

All three number rows in order. `ROW_NUMBER` always gives unique numbers, even for ties. `RANK` gives ties the same number and leaves gaps. `DENSE_RANK` gives ties the same number with no gaps. Pick the one that matches what the business means by "top N" when ties happen.

## 10: What does NTILE do?

`NTILE(n)` splits the ordered rows of a window into `n` buckets of roughly equal size and returns the bucket number for each row. It is often used to split customers into quartiles or deciles.

```sql
SELECT customer_id, lifetime_value,
       NTILE(4) OVER (ORDER BY lifetime_value DESC) AS quartile
FROM customers;
```

## 11: What does LAG do?

`LAG(column, offset, default)` reads a value from an earlier row in the same window. The default offset is 1, so `LAG(price)` returns the previous row's price. If there is no earlier row, it returns NULL unless you pass a default value as the third argument.

## 12: What does LEAD do?

`LEAD` works like `LAG`, but it reads from a later row. It is useful for comparing a row with what comes next, such as the next event time.

## 13: How do you use LAG to compute the change from the previous row?

Subtract the lagged value from the current value inside the window's order.

```sql
SELECT day, closing_price,
       closing_price - LAG(closing_price) OVER (ORDER BY day) AS daily_change
FROM stock_prices;
```

## 14: What is FIRST_VALUE?

`FIRST_VALUE(column)` returns the value from the first row of the window frame. Because the frame decides which rows are "first", the result depends on the `ORDER BY` and the frame.

## 15: What is LAST_VALUE and why does it sometimes return the current row?

`LAST_VALUE(column)` returns the value from the last row of the frame. With the default frame, which ends at the current row when there is an `ORDER BY`, the last row is the current row itself. To get the real last row of the partition, extend the frame with `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`.

```sql
SELECT id, price,
       LAST_VALUE(price) OVER (
         ORDER BY id
         ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
       ) AS final_price
FROM quotes;
```

## 16: What is NTH_VALUE?

`NTH_VALUE(column, n)` returns the value of the nth row in the window frame. It returns NULL when the frame has fewer than `n` rows. PostgreSQL, MySQL 8+ and SQLite support it.

## 17: What is the default window frame when ORDER BY is used?

When a window has an `ORDER BY` and no explicit frame, the frame is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. This means the window covers everything from the start of the partition up to the current row, including peers, which are rows with the same `ORDER BY` value.

## 18: What is the default frame when there is no ORDER BY?

Without an `ORDER BY`, the whole partition is the frame. Every row sees all rows in its partition, so `SUM(x) OVER (PARTITION BY g)` gives the group total on every row.

## 19: What does a running total look like in SQL?

Use `SUM` with an `ORDER BY` in the `OVER` clause.

```sql
SELECT sale_date, amount,
       SUM(amount) OVER (ORDER BY sale_date) AS running_total
FROM sales;
```

## 20: What is a moving average and how do you write one?

A moving average uses a frame of a fixed number of rows. The frame below averages the current row and the two rows before it.

```sql
SELECT day, temperature,
       AVG(temperature) OVER (
         ORDER BY day
         ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
       ) AS three_day_avg
FROM readings;
```

## 21: What are the common frame bounds?

The bounds are `UNBOUNDED PRECEDING`, `n PRECEDING`, `CURRENT ROW`, `n FOLLOWING` and `UNBOUNDED FOLLOWING`. A frame is written as `ROWS BETWEEN <start> AND <end>` or `RANGE BETWEEN <start> AND <end>`, and `GROUPS` is also allowed in PostgreSQL 11+ and SQLite.

## 22: What is the difference between ROWS and RANGE in a frame?

`ROWS` counts physical rows. `RANGE` counts by the value of the `ORDER BY` expression, so all peers with the same value are included together. If two rows have the same date and you use `RANGE`, both are treated as part of the frame at the same time.

## 23: What does PARTITION BY look like with more than one column?

You can list several columns separated by commas. Each unique combination of values forms its own partition.

```sql
SELECT country, city, year, population,
       RANK() OVER (PARTITION BY country, year ORDER BY population DESC) AS city_rank
FROM city_stats;
```

## 24: What is a CTE?

A CTE, or common table expression, is a named temporary result set defined with `WITH` at the start of a query. The name can be used in the main query like a table. It lasts only for the one statement that defines it.

```sql
WITH active_users AS (
  SELECT id, email FROM users WHERE last_login >= now() - interval '30 days'
)
SELECT COUNT(*) FROM active_users;
```

## 25: Why use a CTE instead of a subquery?

A CTE gives a name to an intermediate result, so the query reads from top to bottom. The same CTE can be used more than once in the main query, which a subquery cannot do without repeating it. CTEs also make complex logic easier to test one step at a time.

## 26: Can one WITH clause define more than one CTE?

Yes. Separate the definitions with commas. Later CTEs can refer to earlier ones.

```sql
WITH paid AS (
  SELECT * FROM orders WHERE status = 'paid'
),
monthly AS (
  SELECT date_trunc('month', created_at) AS month, SUM(total) AS revenue
  FROM paid
  GROUP BY 1
)
SELECT * FROM monthly ORDER BY month;
```

## 27: Is a CTE the same as a view?

No. A view is a saved query stored in the database schema and can be used by any session. A CTE exists only inside the one statement that defines it and disappears when the statement ends.

## 28: What is a recursive CTE?

A recursive CTE refers to itself. It has an anchor member that produces the first rows and a recursive member that joins to the previous results. The two parts are joined with `UNION ALL` or `UNION`. It is used for hierarchies, such as org charts, and for graphs.

## 29: What does the anchor member of a recursive CTE do?

The anchor member is the non-recursive part at the top of the `WITH RECURSIVE` definition. It returns the starting rows. It runs once.

## 30: What does the recursive member do?

The recursive member joins the CTE to the table and returns rows that are one step further away. The engine runs it again and again, each time using only the rows produced by the previous step, until it returns no rows.

## 31: Write a recursive query that lists an employee and all their managers up the chain.

```sql
WITH RECURSIVE chain AS (
  SELECT id, name, manager_id, 0 AS depth
  FROM employees
  WHERE id = 42
  UNION ALL
  SELECT e.id, e.name, e.manager_id, c.depth + 1
  FROM employees e
  JOIN chain c ON e.id = c.manager_id
)
SELECT id, name, depth FROM chain ORDER BY depth;
```

## 32: Do you need the RECURSIVE keyword in PostgreSQL?

Yes, PostgreSQL requires `WITH RECURSIVE` when a CTE refers to itself. MySQL 8+ and SQLite also use `WITH RECURSIVE`. SQL Server does not use that keyword and just writes `WITH` with a self reference.

## 33: What is the difference between UNION and UNION ALL in a recursive CTE?

`UNION ALL` keeps duplicate rows and is faster. `UNION` removes duplicates on each iteration, which can stop a recursion that would otherwise loop forever over the same rows. Use `UNION` when the graph can contain cycles and you do not have another stop condition.

## 34: How do you stop a recursive CTE from running forever?

Add a stop condition in the recursive member, such as a depth limit. The recursion also ends when the recursive member returns no new rows.

```sql
WITH RECURSIVE counter AS (
  SELECT 1 AS n
  UNION ALL
  SELECT n + 1 FROM counter WHERE n < 10
)
SELECT n FROM counter;
```

## 35: How do you generate a series of dates with a CTE?

PostgreSQL has `generate_series`, which is the simplest choice. A recursive CTE works in any engine that supports recursion.

```sql
SELECT d::date AS day
FROM generate_series('2026-01-01'::date, '2026-01-07'::date, interval '1 day') AS d;
```

## 36: What is the ROW_NUMBER used for deduplication?

You can number rows within each duplicate group and delete or keep the first row. This works well when a table has duplicate records with no unique key.

```sql
WITH numbered AS (
  SELECT ctid, ROW_NUMBER() OVER (PARTITION BY email ORDER BY created_at) AS rn
  FROM users
)
DELETE FROM users
WHERE ctid IN (SELECT ctid FROM numbered WHERE rn > 1);
```

`ctid` is a PostgreSQL system column. In other databases, use the table's primary key instead.

## 37: How do you get the top N rows per group?

Number the rows per group with `ROW_NUMBER`, `RANK` or `DENSE_RANK`, then filter in the outer query.

```sql
WITH ranked AS (
  SELECT product_id, category_id, sales,
         ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY sales DESC) AS rn
  FROM product_sales
)
SELECT * FROM ranked WHERE rn <= 3;
```

## 38: What is a percent of total in a window?

Divide the row's value by the sum over the whole result set, or over a partition, using an empty `OVER ()` for the total.

```sql
SELECT product, revenue,
       ROUND(100.0 * revenue / SUM(revenue) OVER (), 2) AS pct_of_total
FROM product_revenue;
```

## 39: What does an empty OVER clause mean?

An empty `OVER ()` makes the window the whole result set. There is no partition and no order, so every row sees all rows.

## 40: What does COUNT(*) OVER () return?

It returns the total number of rows in the query result on every row. This is useful for showing "row 3 of 120" in paged results, but the count is taken before any `LIMIT` is applied in the same query.

## 41: Can you name a window and reuse it?

Yes. PostgreSQL, MySQL 8+ and SQLite support a `WINDOW` clause at the end of the query. It defines a name you can reuse in several `OVER` clauses.

```sql
SELECT id, sale_date, amount,
       SUM(amount) OVER w AS running,
       AVG(amount) OVER w AS running_avg
FROM sales
WINDOW w AS (ORDER BY sale_date);
```

## 42: What is the difference between a CTE and a temporary table?

A CTE is only for the one statement. A temporary table lives for the session and can be indexed, analyzed and reused across many statements. Use a temporary table when the intermediate data is large and read several times in separate queries.

## 43: Can a CTE insert, update or delete rows?

In PostgreSQL, yes. A data modifying CTE can contain `INSERT`, `UPDATE` or `DELETE` with `RETURNING`, and the outer query can read the returned rows. SQL Server and MySQL do not allow this form.

```sql
WITH moved AS (
  DELETE FROM pending_orders WHERE created_at < now() - interval '7 days'
  RETURNING *
)
INSERT INTO expired_orders SELECT * FROM moved;
```

## 44: What is the difference between a window function and a scalar subquery in SELECT?

A scalar subquery runs once per row and usually needs its own table access. A window function computes over a set of rows in one pass over the data. For big tables, window functions are usually faster than repeated subqueries.

## 45: How do you get the previous and next value in one query?

Use `LAG` and `LEAD` in the same `SELECT`.

```sql
SELECT reading_time, value,
       LAG(value) OVER (ORDER BY reading_time) AS prev_value,
       LEAD(value) OVER (ORDER BY reading_time) AS next_value
FROM sensor_data;
```

## 46: What is a gap and island problem?

It is a problem where you need to find ranges of consecutive values in a column, such as consecutive login days. A common solution is to subtract a `ROW_NUMBER` from the value and group by the result, because consecutive values produce the same difference.

## 47: Do window functions work with JOIN?

Yes. Joins run before window functions, so the window sees the joined rows. A join that multiplies rows also multiplies the rows the window function sees, which can change the result. Check the row count before and after joining.

## 48: Can you use aggregate functions as window functions?

Yes. `SUM`, `AVG`, `MIN`, `MAX`, `COUNT` and others can be used with `OVER`. When they are used with an `ORDER BY` inside `OVER`, they produce running values.

## 49: Which databases support window functions?

PostgreSQL, MySQL 8.0+, SQL Server 2005+, Oracle, SQLite 3.25+ and most modern analytics engines support them. MySQL 5.7 and older do not.

## 50: What is the most common mistake beginners make with window functions?

Forgetting that window functions run after `WHERE`, so they try to filter on a window result in the same query. The fix is to move the window calculation into a CTE or subquery and filter in the outer query. Beginners also often forget that the default frame includes peers, which can give surprising results for `LAST_VALUE`.

# Moderate Questions (51-100)

## 51: How does the frame differ between ROWS and RANGE when values repeat?

With `ROWS`, the frame ends at the physical current row, so tied rows that come later are not included yet. With `RANGE`, the frame includes all peers of the current row. If three orders share the same timestamp, a running `SUM` with `RANGE` gives all three the same running total, while `ROWS` gives each a different one.

## 52: How do you compute a running total that resets for each group?

Add `PARTITION BY` to the window so each group starts at zero.

```sql
SELECT account_id, txn_date, amount,
       SUM(amount) OVER (
         PARTITION BY account_id
         ORDER BY txn_date, txn_id
       ) AS balance
FROM transactions;
```

Adding a unique column such as `txn_id` to the `ORDER BY` keeps the result stable when two transactions share a date.

## 53: How do you find the difference between each row and the first row of its group?

Use `FIRST_VALUE` over the group's order, then subtract.

```sql
SELECT plan_id, month, mrr,
       mrr - FIRST_VALUE(mrr) OVER (PARTITION BY plan_id ORDER BY month) AS growth_since_start
FROM plan_revenue;
```

## 54: How do you find users whose activity streak was at least three days long?

Use the gap and island pattern. Subtract a row number from the day number, group by the result, and count the group size.

```sql
WITH days AS (
  SELECT DISTINCT user_id, active_day FROM logins
),
grp AS (
  SELECT user_id, active_day,
         active_day - (ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY active_day))::int AS island
  FROM days
)
SELECT user_id, MIN(active_day) AS start_day, COUNT(*) AS streak
FROM grp
GROUP BY user_id, island
HAVING COUNT(*) >= 3;
```

This assumes `active_day` is an integer day number. For a `date` column, subtract the row number as days, for example `active_day - (ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY active_day)) * interval '1 day'`, which gives a `timestamp` island key.

## 55: How do you compute the median with window functions?

PostgreSQL has `percentile_cont(0.5) WITHIN GROUP`, which is an ordered-set aggregate and not a window function. For a window version, use `PERCENT_RANK` or a `ROW_NUMBER` with a count, then pick the middle row or average the two middle rows.

```sql
SELECT percentile_cont(0.5) WITHIN GROUP (ORDER BY response_ms) AS median_ms
FROM api_calls;
```

## 56: What is PERCENT_RANK?

`PERCENT_RANK()` returns a value from 0 to 1 for each row, computed as `(rank - 1) / (rows in partition - 1)`. The first row gets 0 and the last gets 1. With one row in the partition, the result is 0.

## 57: What is CUME_DIST?

`CUME_DIST()` returns the fraction of rows with a value less than or equal to the current row's value. It is the cumulative distribution. Values run from above 0 up to 1.

## 58: How do you use PERCENT_RANK to find the top 10 percent of customers?

Filter on the percent rank in an outer query, since window functions cannot be used in `WHERE`.

```sql
WITH scored AS (
  SELECT customer_id, total_spend,
         PERCENT_RANK() OVER (ORDER BY total_spend DESC) AS pr
  FROM customer_totals
)
SELECT customer_id, total_spend
FROM scored
WHERE pr <= 0.10;
```

## 59: How does FIRST_VALUE with IGNORE NULLS work?

The SQL standard and some engines, such as Oracle and BigQuery, support `IGNORE NULLS` on `FIRST_VALUE`, `LAST_VALUE`, `LAG` and `LEAD`. PostgreSQL and MySQL 8+ do not support this option, so a common workaround in PostgreSQL is to pick the last non-null value with a window that counts non-null values as groups.

```sql
SELECT ts, reading,
       MAX(reading) OVER (PARTITION BY grp) AS filled_reading
FROM (
  SELECT ts, reading,
         COUNT(reading) OVER (ORDER BY ts) AS grp
  FROM sensor_log
) t;
```

Each non-null reading starts a new group. The `MAX` over that group fills later null rows with the last real value.

## 60: How do you fill forward missing values in PostgreSQL?

Use the same grouping trick as question 59. Count the non-null values up to each row to get a group key, then take the one non-null value in that group.

## 61: What is the difference between COUNT(column) and COUNT(*) in a window?

`COUNT(*) OVER` counts all rows in the frame. `COUNT(column) OVER` counts only the rows where that column is not NULL, which matters when you need the number of real values.

## 62: How do you calculate a year over year change?

Join the data to itself with an offset, or use `LAG` with an offset of 12 for monthly data grouped by month.

```sql
WITH monthly AS (
  SELECT date_trunc('month', order_date) AS month, SUM(total) AS revenue
  FROM orders
  GROUP BY 1
)
SELECT month, revenue,
       revenue - LAG(revenue, 12) OVER (ORDER BY month) AS yoy_change
FROM monthly;
```

## 63: What does the NTH_VALUE frame issue look like?

`NTH_VALUE` depends on the frame. With the default frame, the window grows row by row, so the nth row may not exist for early rows and returns NULL. Set an explicit frame such as `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` to get the same answer for every row in the partition.

## 64: How do you pick the latest row per group without ROW_NUMBER?

`DISTINCT ON` is a PostgreSQL shortcut. It keeps the first row for each value of the listed expressions, based on `ORDER BY`. It is not standard SQL, so other databases need `ROW_NUMBER`.

```sql
SELECT DISTINCT ON (device_id) device_id, reading_at, value
FROM readings
ORDER BY device_id, reading_at DESC;
```

## 65: Is DISTINCT ON faster than ROW_NUMBER?

It can be simpler and fast when there is a good index that matches the `DISTINCT ON` and `ORDER BY` columns. Results can differ from `ROW_NUMBER` if ties exist, because `DISTINCT ON` picks any one row among ties unless the `ORDER BY` is unique. Check the query plan rather than assume.

## 66: How do you write a CTE that calculates a total and then uses it in the main query?

Put the aggregate in a CTE and join it back to the detail rows. This is clearer than a correlated subquery.

```sql
WITH totals AS (
  SELECT order_id, SUM(price * qty) AS order_total
  FROM order_items
  GROUP BY order_id
)
SELECT o.id, o.customer_id, t.order_total
FROM orders o
JOIN totals t ON t.order_id = o.id
WHERE t.order_total > 500;
```

## 67: What is the difference between a MATERIALIZED and a NOT MATERIALIZED CTE in PostgreSQL?

Before PostgreSQL 12, every CTE was computed once and stored, which acted as an optimization fence. From PostgreSQL 12, a non-recursive CTE that is used once and has no side effects can be inlined into the query. `AS MATERIALIZED` forces the old behavior, and `AS NOT MATERIALIZED` forces inlining.

```sql
WITH recent AS MATERIALIZED (
  SELECT * FROM events WHERE created_at > now() - interval '1 day'
)
SELECT type, COUNT(*) FROM recent GROUP BY type;
```

## 68: Why would you force a CTE to be materialized?

If the CTE is expensive and used several times, computing it once can be faster. It can also stop the planner from pushing a bad filter into a complex CTE. Measure with `EXPLAIN ANALYZE` before you add the keyword.

## 69: Can a CTE be used more than once in the same query?

Yes. The CTE name can appear in several places in the main query and in later CTEs. In PostgreSQL 12+, if it is referenced more than once, the planner usually materializes it, so the work is done only once.

## 70: How do you rank rows within each group and show the rank next to the group total?

Combine a window aggregate with a ranking window in the same `SELECT`.

```sql
SELECT team, player, points,
       SUM(points) OVER (PARTITION BY team) AS team_points,
       RANK() OVER (PARTITION BY team ORDER BY points DESC) AS team_rank
FROM scores;
```

## 71: How do you find the first and last event per user in one query?

Use `FIRST_VALUE` and `LAST_VALUE` over the same partition with an explicit full frame, then pick one row per user with `DISTINCT` or a row number.

```sql
SELECT DISTINCT user_id,
       FIRST_VALUE(event) OVER w AS first_event,
       LAST_VALUE(event) OVER w AS last_event
FROM events
WINDOW w AS (
  PARTITION BY user_id
  ORDER BY created_at
  ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
);
```

## 72: How do you compute time between consecutive events?

Subtract the previous timestamp from the current one using `LAG`.

```sql
SELECT user_id, event_at,
       event_at - LAG(event_at) OVER (PARTITION BY user_id ORDER BY event_at) AS gap
FROM page_views;
```

In PostgreSQL, subtracting two `timestamp` values gives an `interval`.

## 73: How do you sessionize events where a gap of 30 minutes starts a new session?

Use `LAG` to get the previous timestamp, flag rows that start a new session, and take a running sum of the flags.

```sql
WITH flagged AS (
  SELECT user_id, event_at,
         CASE WHEN event_at - LAG(event_at) OVER (PARTITION BY user_id ORDER BY event_at)
                   > interval '30 minutes'
              OR LAG(event_at) OVER (PARTITION BY user_id ORDER BY event_at) IS NULL
              THEN 1 ELSE 0 END AS is_new
  FROM page_views
)
SELECT user_id, event_at,
       SUM(is_new) OVER (PARTITION BY user_id ORDER BY event_at) AS session_no
FROM flagged;
```

## 74: What happens to a window function when you add a JOIN to a one to many table?

The join repeats the parent row once for each child row. A `SUM` over the parent's value then counts it several times. Aggregate the child table first, or use a window only on the parent table.

## 75: How do you compute the share of a group total inside a GROUP BY query?

You can mix a `GROUP BY` aggregate and a window aggregate in the same `SELECT`. The window runs over the grouped rows.

```sql
SELECT region, SUM(sales) AS region_sales,
       ROUND(100.0 * SUM(sales) / SUM(SUM(sales)) OVER (), 1) AS pct
FROM sales
GROUP BY region;
```

The inner `SUM(sales)` is the group aggregate. The outer `SUM(...) OVER ()` runs over the groups.

## 76: How do you write a CTE that is easier to read than nested subqueries?

Give each step its own CTE name in order: filter, then aggregate, then join, then format. Each CTE should do one job and be readable on its own. Nested subqueries three levels deep usually hide bugs that a named CTE makes obvious.

## 77: What does the WITH clause look like for a query that reads its own previous step?

Each CTE can read the CTEs defined above it. The order matters, and a CTE cannot read one defined below it unless it is recursive.

## 78: Can a non-recursive CTE refer to itself?

No. A non-recursive CTE can only refer to CTEs listed before it, or to tables. A self reference needs `WITH RECURSIVE`.

## 79: How do you avoid running a window over too many rows?

Filter the rows in an earlier CTE before the window runs. Windows sort the data in each partition, so a smaller input is cheaper. A good index on the partition and order columns also helps.

## 80: What is a window over an expression in the ORDER BY of the OVER clause?

`ORDER BY` inside `OVER` can use any expression, including a `CASE` expression. This lets you put rows in a custom order, such as putting paid orders first.

```sql
SELECT id, status,
       ROW_NUMBER() OVER (
         ORDER BY CASE status WHEN 'paid' THEN 0 WHEN 'pending' THEN 1 ELSE 2 END, created_at
       ) AS queue_pos
FROM orders;
```

## 81: How do NULLs sort in window ORDER BY clauses?

It depends on the database. PostgreSQL sorts NULL as larger than all other values by default, so NULLs come last in ascending order and first in descending order. You can set `NULLS FIRST` or `NULLS LAST` explicitly, which PostgreSQL, Oracle and SQLite support. SQL Server and MySQL do not accept `NULLS FIRST` and `NULLS LAST`, so use a `CASE` expression there.

```sql
SELECT id, score,
       RANK() OVER (ORDER BY score DESC NULLS LAST) AS r
FROM results;
```

## 82: How do you rank with a secondary sort that makes ties deterministic?

Add a unique column to the `ORDER BY`. This makes `ROW_NUMBER` repeatable across runs, which matters for paging and tests.

```sql
ROW_NUMBER() OVER (ORDER BY created_at DESC, id DESC)
```

## 83: How do you paginate with keyset pagination using window functions?

Keyset pagination compares the last seen key instead of using `OFFSET`. It does not need a window function, because the `WHERE` clause picks up where the previous page stopped.

```sql
SELECT id, title, created_at
FROM posts
WHERE (created_at, id) < ($1, $2)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

The parameters come from the last row of the previous page. Using `OFFSET` on large tables forces the database to read and skip all earlier rows.

## 84: How do you call this query from Node.js with the pg package?

Use parameterized queries so values are never pasted into the SQL text.

```javascript
const { Pool } = require("pg");
const pool = new Pool();

async function nextPage(lastCreatedAt, lastId) {
  const sql = `
    SELECT id, title, created_at
    FROM posts
    WHERE (created_at, id) < ($1, $2)
    ORDER BY created_at DESC, id DESC
    LIMIT 20`;
  const { rows } = await pool.query(sql, [lastCreatedAt, lastId]);
  return rows;
}
```

## 85: How do you run a recursive CTE in Node.js with pg?

Pass the SQL to `client.query` like any other statement. The `WITH RECURSIVE` keyword stays in the SQL text.

```javascript
const { rows } = await pool.query(
  `WITH RECURSIVE tree AS (
     SELECT id, parent_id, name, 0 AS depth FROM categories WHERE id = $1
     UNION ALL
     SELECT c.id, c.parent_id, c.name, t.depth + 1
     FROM categories c JOIN tree t ON c.parent_id = t.id
   )
   SELECT * FROM tree ORDER BY depth`,
  [rootId],
);
```

## 86: Why does a window function sometimes give a different result after you add an index?

An index changes the physical order in which rows come back when there is no `ORDER BY`. A window with no order in `OVER` can still return rows in any order. Always put an explicit `ORDER BY` in the `OVER` clause when the result depends on order.

## 87: What is the cost of a window function?

The database sorts rows for each distinct `PARTITION BY` and `ORDER BY` combination. Several windows with different sort orders cause several sorts. Reusing one `WINDOW` name with the same sort order lets the planner share a single sort.

## 88: How can you reduce sorts when you have several windows?

Give the windows the same `PARTITION BY` and `ORDER BY` where possible, and define them once with a `WINDOW` clause. This lets the database do one sort for all of them.

## 89: How do you find the rows that changed from the previous day?

Use `LAG` and compare the current value with the previous value. Filter the changes in an outer query.

```sql
WITH history AS (
  SELECT sku, snapshot_date, price,
         LAG(price) OVER (PARTITION BY sku ORDER BY snapshot_date) AS prev_price
  FROM price_snapshots
)
SELECT sku, snapshot_date, prev_price, price
FROM history
WHERE price IS DISTINCT FROM prev_price;
```

`IS DISTINCT FROM` treats NULL as a value, so a change from NULL to a number is also caught.

## 90: How do you get the most recent value for each column across rows with gaps?

This is the fill forward pattern from earlier. Count non-null values in a running window to create a group key, then take the one value in each group.

## 91: What does a cross join with a CTE look like?

A CTE can be joined like a table. Cross joins are useful to build a calendar and then left join the actual data onto it so missing days show as zero.

```sql
WITH days AS (
  SELECT generate_series('2026-01-01'::date, '2026-01-31'::date, interval '1 day')::date AS day
)
SELECT d.day, COALESCE(SUM(o.total), 0) AS revenue
FROM days d
LEFT JOIN orders o ON o.created_at::date = d.day
GROUP BY d.day
ORDER BY d.day;
```

## 92: What is the difference between PARTITION BY and GROUP BY for the final result?

`GROUP BY` removes rows and leaves one row per group. `PARTITION BY` keeps all rows and only changes how the window function is computed. A query with `PARTITION BY` returns the same number of rows as the input.

## 93: Can window functions be used in an UPDATE statement?

Not directly in the `SET` clause. You can compute the window in a `FROM` subquery or CTE and join it to the table being updated.

```sql
WITH ranked AS (
  SELECT id, ROW_NUMBER() OVER (PARTITION BY team_id ORDER BY score DESC) AS pos
  FROM players
)
UPDATE players p
SET team_rank = r.pos
FROM ranked r
WHERE p.id = r.id;
```

## 94: What is the order of execution for a query with CTEs and windows?

The `WITH` clause is evaluated first, then `FROM` and joins, then `WHERE`, then `GROUP BY`, then `HAVING`, then window functions, then `SELECT` list expressions that are not windows, then `DISTINCT`, `ORDER BY`, and finally `LIMIT`. Window functions run after `HAVING` and before the final `ORDER BY`.

## 95: How do you compare the current row with the average of its group?

Use a window aggregate with `PARTITION BY` and compare in the same `SELECT` or an outer query.

```sql
SELECT employee_id, dept_id, salary,
       salary - AVG(salary) OVER (PARTITION BY dept_id) AS vs_dept_avg
FROM staff;
```

## 96: What does a window function with a fixed-size ROWS frame return for the first rows?

For the first few rows, the frame has fewer rows than the size you asked for, so the result is computed on a shorter window. A three row moving average at the first row is just that row. If you need to exclude incomplete windows, count the rows and return NULL when the count is below the size.

## 97: How do you write a moving window based on time, not rows?

Use `RANGE` with an interval offset on a timestamp or date `ORDER BY`. PostgreSQL 11 and later accept `RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW` on date and timestamp ordering. Some other engines do not accept interval offsets, so a join to a calendar table is the portable option.

```sql
SELECT day, amount,
       SUM(amount) OVER (
         ORDER BY day
         RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW
       ) AS rolling_7_day
FROM daily_sales;
```

## 98: Why do you need a unique column in the ORDER BY of a running total?

Two rows with the same order value are peers. With `RANGE`, peers share one running value, so the running total jumps by both amounts at once. Adding a unique column gives each row its own position and a clear, repeatable running order.

## 99: How do you find duplicate rows with window functions without deleting them?

Count rows per key with a window and filter on the count in an outer query.

```sql
SELECT *
FROM (
  SELECT u.*, COUNT(*) OVER (PARTITION BY lower(email)) AS copies
  FROM users u
) t
WHERE copies > 1;
```

## 100: What are common problems with window functions in production queries?

Common problems are missing deterministic order, filtering on window results in the wrong place, join fan out that double counts, `LAST_VALUE` returning the current row because of the default frame, and sorting large partitions without an index. Test each window on a copy of real data, and check the plan with `EXPLAIN ANALYZE`.

# Advanced Questions (101-150)

## 101: How does PostgreSQL evaluate window functions internally?

The executor uses a `WindowAgg` node. It takes input that is sorted by the partition and order columns of a window, which may come from an index or an explicit `Sort`. For each row it maintains the frame and calls the window function on the rows in it. When several windows share the same sort, one sort serves them all. The planner does not reorder windows freely, so the query text can change the number of sorts.

## 102: How does the frame affect performance?

A frame that starts at `UNBOUNDED PRECEDING` lets the engine keep a running state and avoid re-reading rows. Fixed-size `ROWS` frames can also be efficient. Very wide `RANGE` frames with many peers or interval offsets can cost more, because the engine must find the frame boundaries for each row. Measure with `EXPLAIN (ANALYZE, BUFFERS)` on real data.

## 103: What is the difference between a sort-based and an index-based window plan?

If an index already returns rows in the partition and order sequence, the planner can skip the `Sort` node and use the index order directly. This is faster for big tables with a `LIMIT`. Create an index on `(partition_col, order_col)` when a window query is slow and the plan shows an expensive sort on the same columns.

## 104: Why can a top N per group query be slow, and how do you speed it up?

It sorts every row in every group, even though only a few per group are needed. Alternatives include a `LATERAL` join that reads only the top rows of each group through an index, or a `DISTINCT ON` with a matching index.

```sql
SELECT c.id, t.id AS order_id, t.total
FROM customers c
CROSS JOIN LATERAL (
  SELECT id, total
  FROM orders o
  WHERE o.customer_id = c.id
  ORDER BY total DESC
  LIMIT 3
) t;
```

With an index on `orders (customer_id, total DESC)`, each lateral subquery reads only three index entries.

## 105: What does the planner do with CTEs in PostgreSQL 12 and later?

A non-recursive CTE referenced once and without side effects is inlined, so the planner can push filters into it and choose better join orders. A CTE referenced more than once, or marked `MATERIALIZED`, runs once and its rows are stored in a tuplestore. Inlining can make a query slower if the CTE is expensive and the outer query reads only part of it, which is when `MATERIALIZED` helps.

## 106: Does a CTE with a volatile function get inlined?

PostgreSQL does not inline a CTE that contains volatile functions or data modifying statements, since moving them could change how often the function runs. Check the plan with `EXPLAIN` to confirm.

## 107: How do you reason about recursive CTE performance?

Each iteration joins the working table to the base table. An index on the join column, such as `parent_id`, is the most important factor. Also watch the number of rows the recursion produces, because depth and fan out multiply. A breadth first and depth first search order can change memory use, so PostgreSQL 14+ `SEARCH` helps when you need a specific order.

## 108: How does the SEARCH clause work in a recursive CTE?

The `SEARCH` clause defines the output order of a recursive CTE. `SEARCH DEPTH FIRST BY col SET ord_col` or `SEARCH BREADTH FIRST BY col SET ord_col` adds an ordering column you can sort on. It is available in PostgreSQL 14+.

```sql
WITH RECURSIVE tree AS (
  SELECT id, parent_id, name FROM nodes WHERE parent_id IS NULL
  UNION ALL
  SELECT n.id, n.parent_id, n.name FROM nodes n JOIN tree t ON n.parent_id = t.id
)
SEARCH DEPTH FIRST BY id SET ord
SELECT * FROM tree ORDER BY ord;
```

## 109: How does the CYCLE clause stop a recursive loop?

The `CYCLE` clause names the columns that identify a row. When the recursion reaches a row with the same values as one it already visited on the current path, it marks that row and stops extending it. This avoids the `UNION` workaround, which compares whole rows and can be expensive on wide rows.

```sql
WITH RECURSIVE reach AS (
  SELECT src, dst FROM edges WHERE src = 1
  UNION ALL
  SELECT e.src, e.dst FROM edges e JOIN reach r ON e.src = r.dst
)
CYCLE dst SET is_cycle USING path
SELECT * FROM reach WHERE NOT is_cycle;
```

## 110: How does recursion in SQL Server differ from PostgreSQL?

SQL Server supports recursion with `WITH` and a self reference, but it does not use the `RECURSIVE` keyword. It has a default recursion limit of 100 levels, which you can change with `OPTION (MAXRECURSION n)`. Set `MAXRECURSION 0` only when you are sure the data cannot loop.

## 111: How do window functions interact with DISTINCT?

`DISTINCT` runs after window functions. If the window column makes every row unique, `DISTINCT` does not collapse anything. Use `DISTINCT` on the outer query after filtering the window result, not on the inner one.

## 112: What does a frame with EXCLUDE do?

Standard SQL has `EXCLUDE CURRENT ROW`, `EXCLUDE GROUP` and `EXCLUDE TIES`. PostgreSQL supports `EXCLUDE CURRENT ROW`, `EXCLUDE GROUP` and `EXCLUDE TIES` in the frame clause, which removes rows from the frame after it is chosen. They are useful for things like averages of neighbors that skip the current row.

```sql
SELECT id, score,
       AVG(score) OVER (
         ORDER BY id
         ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING EXCLUDE CURRENT ROW
       ) AS neighbor_avg
FROM samples;
```

## 113: How do you compute a weighted moving average?

Window functions do not have a built-in weight. Multiply each value by a weight that depends on its position in a helper column, then divide by the sum of the weights in the same window.

```sql
WITH base AS (
  SELECT id, value, ROW_NUMBER() OVER (ORDER BY id) AS pos FROM series
)
SELECT id,
       (SUM(value * pos) OVER w)::numeric / SUM(pos) OVER w AS weighted_avg
FROM base
WINDOW w AS (ORDER BY pos ROWS BETWEEN 2 PRECEDING AND CURRENT ROW);
```

The weights here grow with `pos`, so newer rows count more. Division by `SUM(pos)` keeps the result on the same scale as the input.

## 114: How do you compute a standard deviation over a window?

`STDDEV`, `STDDEV_SAMP`, `STDDEV_POP`, `VARIANCE` and similar aggregates work as window functions in PostgreSQL. Use `STDDEV_SAMP` for a sample and `STDDEV_POP` for a population.

```sql
SELECT day, value,
       STDDEV_SAMP(value) OVER (ORDER BY day ROWS BETWEEN 29 PRECEDING AND CURRENT ROW) AS vol_30
FROM metrics;
```

## 115: What is a numerically stable way to compute a running average?

A running `AVG` with `ORDER BY` is fine for most data. For very large streams, the database uses a floating point or numeric algorithm that can drift when values differ in magnitude. Use `NUMERIC` columns when exact decimal results matter, such as money, and check the result against a `SUM` divided by a `COUNT`.

## 116: How do you handle a window over an ordered set with ties that must share a rank across partitions?

Use `DENSE_RANK` over the whole set, then partition by another key in an outer query. Rank first across the full set, then filter or group by the partition column, so the numbers stay consistent for all groups.

## 117: How do you calculate the longest streak of consecutive values?

Build the islands with the gap pattern, then count the length of each island and take the maximum per user.

```sql
WITH islands AS (
  SELECT user_id, day,
         day - (ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY day))::int AS grp
  FROM (SELECT DISTINCT user_id, day FROM logins) d
),
lengths AS (
  SELECT user_id, grp, COUNT(*) AS len FROM islands GROUP BY user_id, grp
)
SELECT user_id, MAX(len) AS longest_streak FROM lengths GROUP BY user_id;
```

Here `day` is an integer day number. The islands table is built from the distinct day values, so duplicate logins do not break the streak.

## 118: How do you compute the funnel conversion between steps with windows?

Order each user's events by step time, use `LEAD` to get the next step, and check which users reached each step in order. A step is counted only when the next event follows in sequence.

## 119: What is a correlated subquery versus a window function?

A correlated subquery runs once for each outer row and reads the table again. A window function reads the data once and computes all rows together. For large data, the window version is usually more efficient, but the planner can sometimes turn a correlated subquery into a join, so compare plans.

## 120: How do window functions behave with NULL partition keys?

NULL values form one group in `PARTITION BY`, because grouping treats NULLs as equal. In `ORDER BY`, NULLs sort according to the rules in question 81. In joins, NULL keys do not match, which can drop rows, so check the data before you assume the windows cover every row.

## 121: How can you use a CTE to improve an update that touches millions of rows?

Batch the work by a key range, so each transaction stays small and locks are short. Put the selection in a CTE with a `LIMIT` and update only those rows. Repeat in a loop until no rows change.

```sql
WITH batch AS (
  SELECT id FROM orders
  WHERE status = 'legacy'
  ORDER BY id
  LIMIT 5000
  FOR UPDATE SKIP LOCKED
)
UPDATE orders o
SET status = 'archived'
FROM batch b
WHERE o.id = b.id;
```

`FOR UPDATE SKIP LOCKED` lets several workers take different batches at the same time.

## 122: Why can a data modifying CTE show surprising results?

All sub statements in one `WITH` see the same snapshot of the data. An `UPDATE` in a CTE does not change what a `SELECT` in the same statement sees. Rows changed by the CTE are visible only through `RETURNING`. This surprises people who expect sequential behavior.

## 123: How do you find gaps in an ID sequence?

Compare each ID with the next one using `LEAD`, and return the ranges where the difference is greater than 1.

```sql
SELECT id + 1 AS gap_start, next_id - 1 AS gap_end
FROM (
  SELECT id, LEAD(id) OVER (ORDER BY id) AS next_id FROM invoices
) t
WHERE next_id - id > 1;
```

## 124: How do you find the median of a value per group with a window?

Use `percentile_cont` as an aggregate with `GROUP BY`, or use a window with `PERCENT_RANK` and an average of the two middle values. The aggregate version is shorter and clearer, but it cannot give a running median.

## 125: How do you compute a running median?

A running median cannot be done with the built-in aggregates in a simple frame. It needs an algorithm that tracks two heaps, which is awkward in SQL. Compute it in application code or a procedure, or approximate it with a histogram or a percentile sketch extension.

## 126: How do you model a slowly changing dimension and query its current version with windows?

Store each version with a `valid_from` date. The current version is the row with the latest `valid_from` in each key group, which `ROW_NUMBER` finds. For a point in time query, pick the latest row whose `valid_from` is on or before the target date.

```sql
SELECT customer_id, plan, valid_from
FROM (
  SELECT customer_id, plan, valid_from,
         ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY valid_from DESC) AS rn
  FROM customer_plan_history
  WHERE valid_from <= DATE '2026-06-30'
) t
WHERE rn = 1;
```

## 127: How do you build a valid time range for each version with LEAD?

Use `LEAD` to find the next version's start date and set the end of the current version to that value. The last version uses a far future date or NULL, depending on your convention.

```sql
SELECT customer_id, plan, valid_from,
       COALESCE(LEAD(valid_from) OVER (PARTITION BY customer_id ORDER BY valid_from),
                DATE '9999-12-31') AS valid_to
FROM customer_plan_history;
```

## 128: How do you detect overlapping time ranges?

Use `LAG` to get the previous range's end, then check whether the current start is before it. Each overlap is a row where that is true.

## 129: How would you design a leaderboard that updates often?

Store scores in a table with an index on the score and the tie breaker columns. Compute ranks on read with `RANK` or `DENSE_RANK` over a limited set, or keep a materialized view refreshed on a schedule when exact live ranks are not needed. For very large boards, a Redis sorted set may be a better fit, but keep the SQL version for audit and reporting.

## 130: How do you use windows for funnel analysis at scale?

Pre-aggregate events to one row per user and step in a CTE, then compute conversion with windows over step order. Partition the data by time window, such as a day, so each partition is smaller and can be indexed. Use approximate distinct counts when exact numbers are too slow.

## 131: How do you make a recursive query safe against very deep graphs?

Add a depth column and stop at a limit, and use `CYCLE` or a path array to catch loops. Also limit the number of rows the recursion can produce per level, since a fan out of 10 at each of 6 levels produces a million rows.

```sql
WITH RECURSIVE walk AS (
  SELECT id, parent_id, 0 AS depth, ARRAY[id] AS path
  FROM nodes WHERE id = $1
  UNION ALL
  SELECT n.id, n.parent_id, w.depth + 1, w.path || n.id
  FROM nodes n
  JOIN walk w ON n.parent_id = w.id
  WHERE w.depth < 50 AND NOT n.id = ANY (w.path)
)
SELECT * FROM walk;
```

## 132: How does a path array help with cycle detection?

The array records every node on the current path. A node that is already in the array is skipped, so the walk cannot loop back to a visited node on the same path. This is the manual version of `CYCLE`.

## 133: How do you compute a hierarchy total, such as all sales under each manager?

Walk the hierarchy with a recursive CTE that carries the root id, then group the sales by root. Each node appears once for every ancestor it has, so the sum is correct per root. Be aware that the same sale is counted under each ancestor, which is the intended result for rollups but not for a grand total.

## 134: How do you explain a query plan for a window query?

Run `EXPLAIN (ANALYZE, BUFFERS)` and look for `WindowAgg`, `Sort` and the row estimates. A large `Sort` with a high `external merge` line means the sort spilled to disk, and `work_mem` may need to increase for the session. Compare estimated and actual rows, because a bad estimate can change the join order and the cost of the window.

## 135: What does work_mem have to do with window functions?

Each sort, including the sort for a window, uses `work_mem` memory. When the data does not fit, PostgreSQL writes sorted runs to disk. Raising `work_mem` for one session with `SET work_mem = '256MB'` is a common fix, but keep it low globally because many connections multiply the memory use.

## 136: How do you make a window query more repeatable for tests?

Add unique tie breakers to every `ORDER BY`, avoid relying on physical row order, and set a fixed time zone and dataset in the test. For floating point averages, round the output in the test so small rounding differences do not fail it.

## 137: How do you use a CTE in a Node.js service that returns paged data with totals?

Use one query with `COUNT(*) OVER ()` for the total and the page of rows together. This avoids a second query. The catch is that when the requested page is past the last row, no rows come back and the total is not visible, so the code above returns 0 in that case. If the UI must show the true total on every page, run a separate `COUNT(*)` query instead.

```javascript
async function listOrders(pool, customerId, limit, offset) {
  const sql = `
    SELECT id, total, created_at, COUNT(*) OVER () AS total_count
    FROM orders
    WHERE customer_id = $1
    ORDER BY created_at DESC, id DESC
    LIMIT $2 OFFSET $3`;
  const { rows } = await pool.query(sql, [customerId, limit, offset]);
  const total = rows.length ? Number(rows[0].total_count) : 0;
  return { total, items: rows.map(({ total_count, ...r }) => r) };
}
```

`pg` returns `bigint` values as strings, so `Number()` converts the count. Large counts above `Number.MAX_SAFE_INTEGER` need string handling.

## 138: Why does pg return COUNT(*) OVER () as a string?

`COUNT` returns `bigint` in PostgreSQL. The `pg` driver returns `int8` values as strings by default, so large numbers do not lose precision. Convert with `Number()` when the value is safe, or set a custom type parser with `pg.types.setTypeParser(20, parseInt)` when you know the count fits.

## 139: How do you handle transactions around a CTE that updates and reads in one statement?

A single statement is atomic, so a CTE that updates and returns rows is safe on its own. When several statements depend on each other, wrap them in `BEGIN` and `COMMIT` in Node.js with a client from `pool.connect()`, and release the client in a `finally` block.

```javascript
const client = await pool.connect();
try {
  await client.query("BEGIN");
  await client.query(
    `WITH moved AS (
    UPDATE stock SET qty = qty - 1 WHERE sku = $1 AND qty > 0 RETURNING sku
  ) SELECT sku FROM moved`,
    ["A-100"],
  );
  await client.query("COMMIT");
} catch (err) {
  await client.query("ROLLBACK");
  throw err;
} finally {
  client.release();
}
```

## 140: What isolation level issue can window functions face?

Under `READ COMMITTED`, each statement in a transaction takes a new snapshot. A running total computed in one statement is consistent with itself, but two separate statements in the same transaction can see different data if another transaction commits in between. Use `REPEATABLE READ` or `SERIALIZABLE` when several queries must agree with each other.

## 141: How do you choose between a window function, a GROUP BY and a materialized view for reports?

Use a window when you need per-row results with group context. Use `GROUP BY` when one row per group is enough. Use a materialized view when the same expensive result is read many times and freshness can lag. Each choice trades cost, freshness and complexity.

## 142: How does a CTE affect locking?

A plain `SELECT` in a CTE takes an `ACCESS SHARE` lock like any other read. `FOR UPDATE` in a CTE locks the selected rows until the transaction ends. Data modifying CTEs take row locks on the rows they change, so keep those statements short.

## 143: How do you find the row that caused a sudden drop in a metric?

Compute the change from the previous row with `LAG`, rank the changes with `RANK`, and return the top result. Pick the window size and the metric carefully, because noise can look like a drop.

```sql
WITH deltas AS (
  SELECT day, value, value - LAG(value) OVER (ORDER BY day) AS change
  FROM metrics
)
SELECT day, value, change
FROM deltas
ORDER BY change ASC
LIMIT 1;
```

## 144: How do you use window functions to compute attribution, such as last touch?

For each conversion, look at the touches that came before it in time order and choose the last one. Use `ROW_NUMBER` over touches sorted by time descending, partitioned by the conversion, then keep row 1.

## 145: How do you spot data skew in a partitioned window?

Count the rows per partition key first, then check the largest counts. A partition with millions of rows forces one large sort and one slow worker in parallel plans. Fix skew by salting the key, filtering out junk values, or splitting the work by a second key.

## 146: How do you compare the performance of a CTE and a subquery in a migration?

Run both versions with `EXPLAIN (ANALYZE, BUFFERS)` on a copy of production data, check the plan shape and the row estimates, and compare the timing over several runs with a warm cache. Pick the version that reads fewer buffers and has stable plans, not the one that looks shorter.

## 147: How do you design a schema so window queries stay fast?

Store the columns that you partition and order by together, and create a composite index in that order, such as `(account_id, created_at)`. Keep the data types small, avoid computed columns in the sort key, and partition large time series tables by range so each query reads fewer rows.

## 148: What does a window function do with an expression that calls a volatile function?

It is evaluated for each row in the window's input order, which can differ from the output order. Calls to `random()` or `now()` inside `OVER` are allowed, but the result of `now()` is the same for the whole transaction while `random()` changes on each call. Avoid volatile functions in partition and order keys, since they make the results hard to reproduce.

## 149: How would you explain to a team when a CTE is a bad idea?

A CTE is a bad idea when it is used only once in a simple query, when the team relies on the optimizer to keep it materialized, or when it hides a large intermediate result that a temporary table or index would handle better. It is also a poor fit for code that needs to be reused across many queries, where a view or function is clearer.

## 150: How do you decide between window functions and application code for a calculation?

Use the database for calculations that need the whole dataset, such as ranks, running totals and percentiles over large tables, because it avoids moving rows to the app. Use application code when the logic is complex, depends on external services, or must run on small in-memory data. Measure the cost of both in production conditions, and keep the logic in one place so it does not drift between the app and the reports.
