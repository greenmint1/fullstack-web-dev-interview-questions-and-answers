# date-fns and Day.js Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. The answers target date-fns 4.x (the latest release checked is 4.4.0) and Day.js 1.11.x. Code examples are written in JavaScript and Node.js, using ES module imports.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is date-fns?](#1-what-is-date-fns)
- [2: What is Day.js?](#2-what-is-dayjs)
- [3: What is the main difference between date-fns and Day.js?](#3-what-is-the-main-difference-between-date-fns-and-dayjs)
- [4: How do you install date-fns and Day.js?](#4-how-do-you-install-date-fns-and-dayjs)
- [5: How do you import a function from date-fns?](#5-how-do-you-import-a-function-from-date-fns)
- [6: How do you import Day.js in a Node.js project?](#6-how-do-you-import-dayjs-in-a-nodejs-project)
- [7: Is date-fns immutable?](#7-is-date-fns-immutable)
- [8: Is Day.js immutable?](#8-is-dayjs-immutable)
- [9: How do you get the current date in date-fns?](#9-how-do-you-get-the-current-date-in-date-fns)
- [10: How do you get the current date in Day.js?](#10-how-do-you-get-the-current-date-in-dayjs)
- [11: How do you format a date in date-fns?](#11-how-do-you-format-a-date-in-date-fns)
- [12: How do you format a date in Day.js?](#12-how-do-you-format-a-date-in-dayjs)
- [13: What is the difference between the date-fns yyyy and YYYY tokens?](#13-what-is-the-difference-between-the-date-fns-yyyy-and-yyyy-tokens)
- [14: What does the dd token mean in date-fns?](#14-what-does-the-dd-token-mean-in-date-fns)
- [15: What does MM mean in date-fns format tokens?](#15-what-does-mm-mean-in-date-fns-format-tokens)
- [16: What do the HH and hh tokens mean?](#16-what-do-the-hh-and-hh-tokens-mean)
- [17: How do you parse an ISO date string in date-fns?](#17-how-do-you-parse-an-iso-date-string-in-date-fns)
- [18: How do you parse a date string in Day.js?](#18-how-do-you-parse-a-date-string-in-dayjs)
- [19: How do you add days to a date in date-fns?](#19-how-do-you-add-days-to-a-date-in-date-fns)
- [20: How do you add days to a date in Day.js?](#20-how-do-you-add-days-to-a-date-in-dayjs)
- [21: How do you compare two dates in date-fns?](#21-how-do-you-compare-two-dates-in-date-fns)
- [22: How do you compare two dates in Day.js?](#22-how-do-you-compare-two-dates-in-dayjs)
- [23: How do you find the difference between two dates in date-fns?](#23-how-do-you-find-the-difference-between-two-dates-in-date-fns)
- [24: How do you find the difference between two dates in Day.js?](#24-how-do-you-find-the-difference-between-two-dates-in-dayjs)
- [25: What does the Day.js object return from .toDate()?](#25-what-does-the-dayjs-object-return-from-todate)
- [26: What is tree-shaking and why does it matter for date-fns?](#26-what-is-tree-shaking-and-why-does-it-matter-for-date-fns)
- [27: Why is Day.js small?](#27-why-is-dayjs-small)
- [28: How do you load a Day.js plugin?](#28-how-do-you-load-a-dayjs-plugin)
- [29: What does the format string 'PPP' give in date-fns?](#29-what-does-the-format-string-ppp-give-in-date-fns)
- [30: How do you format a time in date-fns?](#30-how-do-you-format-a-time-in-date-fns)
- [31: How do you use a locale in date-fns?](#31-how-do-you-use-a-locale-in-date-fns)
- [32: How do you use a locale in Day.js?](#32-how-do-you-use-a-locale-in-dayjs)
- [33: How do you get the start of a day in date-fns?](#33-how-do-you-get-the-start-of-a-day-in-date-fns)
- [34: How do you get the start of a day in Day.js?](#34-how-do-you-get-the-start-of-a-day-in-dayjs)
- [35: How do you check whether a date is valid in date-fns?](#35-how-do-you-check-whether-a-date-is-valid-in-date-fns)
- [36: How do you check whether a date is valid in Day.js?](#36-how-do-you-check-whether-a-date-is-valid-in-dayjs)
- [37: What does date-fns parse do?](#37-what-does-date-fns-parse-do)
- [38: What does the Day.js customParseFormat plugin do?](#38-what-does-the-dayjs-customparseformat-plugin-do)
- [39: How do you get the year, month and day from a date in date-fns?](#39-how-do-you-get-the-year-month-and-day-from-a-date-in-date-fns)
- [40: How do you get the year, month and day from a Day.js object?](#40-how-do-you-get-the-year-month-and-day-from-a-dayjs-object)
- [41: How do you set a part of a date in date-fns?](#41-how-do-you-set-a-part-of-a-date-in-date-fns)
- [42: How do you set a part of a date in Day.js?](#42-how-do-you-set-a-part-of-a-date-in-dayjs)
- [43: How do you get the week start in date-fns?](#43-how-do-you-get-the-week-start-in-date-fns)
- [44: What does getDay return in date-fns?](#44-what-does-getday-return-in-date-fns)
- [45: What does isWeekend do in date-fns?](#45-what-does-isweekend-do-in-date-fns)
- [46: How do you get the distance between two dates as text in date-fns?](#46-how-do-you-get-the-distance-between-two-dates-as-text-in-date-fns)
- [47: How do you show a relative time with Day.js?](#47-how-do-you-show-a-relative-time-with-dayjs)
- [48: What is the difference between a native Date and a Day.js object?](#48-what-is-the-difference-between-a-native-date-and-a-dayjs-object)
- [49: What is a timestamp in JavaScript dates?](#49-what-is-a-timestamp-in-javascript-dates)
- [50: How do you convert a date to an ISO string in date-fns?](#50-how-do-you-convert-a-date-to-an-iso-string-in-date-fns)

### Moderate Questions (51-100)

- [51: What is TZDate in date-fns?](#51-what-is-tzdate-in-date-fns)
- [52: How do you install @date-fns/tz?](#52-how-do-you-install-date-fnstz)
- [53: What does the tz helper do in date-fns?](#53-what-does-the-tz-helper-do-in-date-fns)
- [54: What is the in option in date-fns v4?](#54-what-is-the-in-option-in-date-fns-v4)
- [55: Why does the in option matter for differenceInBusinessDays?](#55-why-does-the-in-option-matter-for-differenceinbusinessdays)
- [56: How do you format a date in a specific time zone in date-fns v4?](#56-how-do-you-format-a-date-in-a-specific-time-zone-in-date-fns-v4)
- [57: How do you use a time zone in Day.js?](#57-how-do-you-use-a-time-zone-in-dayjs)
- [58: What does the Day.js timezone plugin depend on?](#58-what-does-the-dayjs-timezone-plugin-depend-on)
- [59: What does dayjs.utc do?](#59-what-does-dayjsutc-do)
- [60: What does dayjs.tz.guess do?](#60-what-does-dayjstzguess-do)
- [61: How do you set a default time zone in Day.js?](#61-how-do-you-set-a-default-time-zone-in-dayjs)
- [62: What is the difference between date-fns TZDate and the tz helper?](#62-what-is-the-difference-between-date-fns-tzdate-and-the-tz-helper)
- [63: What is TZDateMini?](#63-what-is-tzdatemini)
- [64: How does date-fns handle the system time zone by default?](#64-how-does-date-fns-handle-the-system-time-zone-by-default)
- [65: What are the main Day.js plugins?](#65-what-are-the-main-dayjs-plugins)
- [66: How do you add a duration in Day.js?](#66-how-do-you-add-a-duration-in-dayjs)
- [67: How do you check whether a date is between two others in date-fns?](#67-how-do-you-check-whether-a-date-is-between-two-others-in-date-fns)
- [68: How do you check whether a date is between two others in Day.js?](#68-how-do-you-check-whether-a-date-is-between-two-others-in-dayjs)
- [69: How do you list every day in a range with date-fns?](#69-how-do-you-list-every-day-in-a-range-with-date-fns)
- [70: How do you get the number of days in a month in Day.js?](#70-how-do-you-get-the-number-of-days-in-a-month-in-dayjs)
- [71: How do you get the end of a month in date-fns?](#71-how-do-you-get-the-end-of-a-month-in-date-fns)
- [72: What does addMonths do at the end of a month?](#72-what-does-addmonths-do-at-the-end-of-a-month)
- [73: How do you convert a date to the start of the week in Day.js?](#73-how-do-you-convert-a-date-to-the-start-of-the-week-in-dayjs)
- [74: What is the isoWeek plugin in Day.js?](#74-what-is-the-isoweek-plugin-in-dayjs)
- [75: How do you parse a date in a non-English format with date-fns?](#75-how-do-you-parse-a-date-in-a-non-english-format-with-date-fns)
- [76: Why does new Date('2026-01-15') give a different day than new Date(2026, 0, 15) in some zones?](#76-why-does-new-date2026-01-15-give-a-different-day-than-new-date2026-0-15-in-some-zones)
- [77: What does parseISO do with a date-only string?](#77-what-does-parseiso-do-with-a-date-only-string)
- [78: How does Day.js parse a date-only string?](#78-how-does-dayjs-parse-a-date-only-string)
- [79: Why are date-fns functions called with an options object at the end?](#79-why-are-date-fns-functions-called-with-an-options-object-at-the-end)
- [80: What is the difference between differenceInDays and differenceInCalendarDays?](#80-what-is-the-difference-between-differenceindays-and-differenceincalendardays)
- [81: Why can addDays and addHours give different results across a DST change?](#81-why-can-adddays-and-addhours-give-different-results-across-a-dst-change)
- [82: What happens to the time when the clocks go forward?](#82-what-happens-to-the-time-when-the-clocks-go-forward)
- [83: How do you handle a repeated hour when the clocks go back?](#83-how-do-you-handle-a-repeated-hour-when-the-clocks-go-back)
- [84: How do you store dates in a database?](#84-how-do-you-store-dates-in-a-database)
- [85: How do you send dates in a JSON API?](#85-how-do-you-send-dates-in-a-json-api)
- [86: What is the difference between a calendar date and an instant?](#86-what-is-the-difference-between-a-calendar-date-and-an-instant)
- [87: How do you use Day.js with strict parsing?](#87-how-do-you-use-dayjs-with-strict-parsing)
- [88: What does the Day.js advancedFormat plugin add?](#88-what-does-the-dayjs-advancedformat-plugin-add)
- [89: How do you get the quarter of a date in Day.js?](#89-how-do-you-get-the-quarter-of-a-date-in-dayjs)
- [90: How do you get a Unix timestamp in seconds in Day.js?](#90-how-do-you-get-a-unix-timestamp-in-seconds-in-dayjs)
- [91: How do you compare dates without the time part in date-fns?](#91-how-do-you-compare-dates-without-the-time-part-in-date-fns)
- [92: How do you compare dates without the time part in Day.js?](#92-how-do-you-compare-dates-without-the-time-part-in-dayjs)
- [93: What does format return for an invalid Day.js object?](#93-what-does-format-return-for-an-invalid-dayjs-object)
- [94: How do you avoid mutating a Date in JavaScript when using date-fns?](#94-how-do-you-avoid-mutating-a-date-in-javascript-when-using-date-fns)
- [95: What is a common mistake with native Date setters?](#95-what-is-a-common-mistake-with-native-date-setters)
- [96: How do you test code that depends on the current date?](#96-how-do-you-test-code-that-depends-on-the-current-date)
- [97: How do you pass the current date into a function so it is easy to test?](#97-how-do-you-pass-the-current-date-into-a-function-so-it-is-easy-to-test)
- [98: How do you format a number of seconds as a duration?](#98-how-do-you-format-a-number-of-seconds-as-a-duration)
- [99: What is a good way to show a date in the user's locale without a library?](#99-what-is-a-good-way-to-show-a-date-in-the-users-locale-without-a-library)
- [100: What are the main trade-offs between date-fns and Day.js?](#100-what-are-the-main-trade-offs-between-date-fns-and-dayjs)

### Advanced Questions (101-150)

- [101: How does TZDate get the offset for a time zone?](#101-how-does-tzdate-get-the-offset-for-a-time-zone)
- [102: How does the in option work internally in date-fns v4?](#102-how-does-the-in-option-work-internally-in-date-fns-v4)
- [103: Why is the Intl formatter a performance concern when using time zones?](#103-why-is-the-intl-formatter-a-performance-concern-when-using-time-zones)
- [104: What is the valid range of a JavaScript Date?](#104-what-is-the-valid-range-of-a-javascript-date)
- [105: How do you handle dates before 1582 or other calendar changes?](#105-how-do-you-handle-dates-before-1582-or-other-calendar-changes)
- [106: How do you test code that depends on a time zone?](#106-how-do-you-test-code-that-depends-on-a-time-zone)
- [107: What do you need to know about Node.js and full ICU data?](#107-what-do-you-need-to-know-about-nodejs-and-full-icu-data)
- [108: How do you reduce the bundle size of date-fns in a front-end app?](#108-how-do-you-reduce-the-bundle-size-of-date-fns-in-a-front-end-app)
- [109: Why might a Day.js bundle include more code than expected?](#109-why-might-a-dayjs-bundle-include-more-code-than-expected)
- [110: How do you prevent server and client hydration mismatches with dates?](#110-how-do-you-prevent-server-and-client-hydration-mismatches-with-dates)
- [111: What is a good approach for storing a recurring meeting that must stay at 09:00 local time?](#111-what-is-a-good-approach-for-storing-a-recurring-meeting-that-must-stay-at-0900-local-time)
- [112: How do you compute an age in years in date-fns?](#112-how-do-you-compute-an-age-in-years-in-date-fns)
- [113: How do you compute the number of business days between two dates in Day.js?](#113-how-do-you-compute-the-number-of-business-days-between-two-dates-in-dayjs)
- [114: What does the date-fns differenceInBusinessDays function do?](#114-what-does-the-date-fns-differenceinbusinessdays-function-do)
- [115: How do you build a calendar month grid with date-fns?](#115-how-do-you-build-a-calendar-month-grid-with-date-fns)
- [116: How do you handle a deadline that is "end of day" in the user's zone?](#116-how-do-you-handle-a-deadline-that-is-end-of-day-in-the-users-zone)
- [117: What is Temporal?](#117-what-is-temporal)
- [118: What is the current support for Temporal?](#118-what-is-the-current-support-for-temporal)
- [119: How do you use Temporal in Node.js 26?](#119-how-do-you-use-temporal-in-nodejs-26)
- [120: How is Temporal different from date-fns and Day.js?](#120-how-is-temporal-different-from-date-fns-and-dayjs)
- [121: How do you move an existing date to Temporal?](#121-how-do-you-move-an-existing-date-to-temporal)
- [122: Why did Moment.js get replaced so often?](#122-why-did-momentjs-get-replaced-so-often)
- [123: What is the main difference in mutability between Moment.js and Day.js?](#123-what-is-the-main-difference-in-mutability-between-momentjs-and-dayjs)
- [124: How do you migrate from Moment.js to Day.js?](#124-how-do-you-migrate-from-momentjs-to-dayjs)
- [125: How do you migrate from Moment.js to date-fns?](#125-how-do-you-migrate-from-momentjs-to-date-fns)
- [126: What is a global side effect with Day.js plugins, and why does it matter in a library?](#126-what-is-a-global-side-effect-with-dayjs-plugins-and-why-does-it-matter-in-a-library)
- [127: Why do two copies of date-fns in one app cause problems?](#127-why-do-two-copies-of-date-fns-in-one-app-cause-problems)
- [128: How do you sort an array of dates in date-fns?](#128-how-do-you-sort-an-array-of-dates-in-date-fns)
- [129: How do you sort an array of dates in Day.js?](#129-how-do-you-sort-an-array-of-dates-in-dayjs)
- [130: What is the cost of creating many Day.js objects?](#130-what-is-the-cost-of-creating-many-dayjs-objects)
- [131: How does date-fns performance compare with native Date methods?](#131-how-does-date-fns-performance-compare-with-native-date-methods)
- [132: How do you handle time zone abbreviations such as EST and PST?](#132-how-do-you-handle-time-zone-abbreviations-such-as-est-and-pst)
- [133: What is a leap second and does JavaScript represent it?](#133-what-is-a-leap-second-and-does-javascript-represent-it)
- [134: How do you avoid a bug where a date is shown one day earlier to users in the Americas?](#134-how-do-you-avoid-a-bug-where-a-date-is-shown-one-day-earlier-to-users-in-the-americas)
- [135: How do you design a scheduled job that runs every day at 08:00 in the user's zone?](#135-how-do-you-design-a-scheduled-job-that-runs-every-day-at-0800-in-the-users-zone)
- [136: How do you compute a due date that is 30 days after an invoice date in a given zone?](#136-how-do-you-compute-a-due-date-that-is-30-days-after-an-invoice-date-in-a-given-zone)
- [137: What happens if you add 30 * 24 hours instead of 30 days across DST?](#137-what-happens-if-you-add-30--24-hours-instead-of-30-days-across-dst)
- [138: How do you show a time from the server in the user's zone?](#138-how-do-you-show-a-time-from-the-server-in-the-users-zone)
- [139: How do you prevent user input in date format strings from causing problems?](#139-how-do-you-prevent-user-input-in-date-format-strings-from-causing-problems)
- [140: How do you handle very large date ranges efficiently?](#140-how-do-you-handle-very-large-date-ranges-efficiently)
- [141: What is the impact of locale data on bundle size?](#141-what-is-the-impact-of-locale-data-on-bundle-size)
- [142: How do you load a Day.js locale on demand?](#142-how-do-you-load-a-dayjs-locale-on-demand)
- [143: How do you test a function that formats dates in many locales?](#143-how-do-you-test-a-function-that-formats-dates-in-many-locales)
- [144: Why might date-fns and Day.js give different output for the same format string?](#144-why-might-date-fns-and-dayjs-give-different-output-for-the-same-format-string)
- [145: What should you do when the team must choose one date library for a new app in 2026?](#145-what-should-you-do-when-the-team-must-choose-one-date-library-for-a-new-app-in-2026)
- [146: How do you find where date bugs happen in production?](#146-how-do-you-find-where-date-bugs-happen-in-production)
- [147: What is a good way to debug a date that looks wrong in the UI?](#147-what-is-a-good-way-to-debug-a-date-that-looks-wrong-in-the-ui)
- [148: How do you handle a daily report that must include all events in the user's day?](#148-how-do-you-handle-a-daily-report-that-must-include-all-events-in-the-users-day)
- [149: What should you watch for when you upgrade date-fns from v3 to v4?](#149-what-should-you-watch-for-when-you-upgrade-date-fns-from-v3-to-v4)
- [150: How would you explain the difference between a date library and Temporal to a junior developer?](#150-how-would-you-explain-the-difference-between-a-date-library-and-temporal-to-a-junior-developer)

---

# Easy Questions (1-50)

## 1: What is date-fns?

date-fns is a JavaScript library with small functions for working with dates. You call functions like `format`, `addDays` and `differenceInDays` on plain `Date` objects. It does not wrap dates in a class, so the values you pass in and get back are normal JavaScript dates.

## 2: What is Day.js?

Day.js is a small JavaScript library that wraps a date in an object with chainable methods, such as `dayjs().add(1, 'day').format('YYYY-MM-DD')`. It has a Moment.js compatible API, and its core is about 2 KB when gzipped. Extra features come from plugins.

## 3: What is the main difference between date-fns and Day.js?

date-fns is a set of separate functions that take dates as arguments. Day.js is an object with methods that you chain. date-fns works directly with the built-in `Date` type, while Day.js uses its own wrapper object and gives you `.toDate()` when you need a native `Date`.

## 4: How do you install date-fns and Day.js?

Install both with npm. The commands are `npm install date-fns` and `npm install dayjs`. Both packages ship their own type definitions, so you do not need a separate `@types` package for TypeScript.

## 5: How do you import a function from date-fns?

Use named imports from the package root. Bundlers can then remove the functions you do not use.

```js
import { format, addDays } from "date-fns";

const tomorrow = addDays(new Date(), 1);
console.log(format(tomorrow, "yyyy-MM-dd"));
```

## 6: How do you import Day.js in a Node.js project?

Use the default import in an ES module, or `require` in CommonJS. Day.js itself is small, so you only add plugins when you need them.

```js
import dayjs from "dayjs";

console.log(dayjs().format("YYYY-MM-DD"));
```

## 7: Is date-fns immutable?

Yes. date-fns functions never change the date you pass in. They return a new `Date` object. For example, `addDays(date, 1)` leaves `date` alone and returns a new value.

## 8: Is Day.js immutable?

Yes. Methods such as `add`, `subtract`, `startOf` and `set` return a new Day.js object and leave the original unchanged. Calling `.toDate()` returns a copy of the underlying date, so changing that copy does not affect the Day.js object.

## 9: How do you get the current date in date-fns?

Call the native constructor. date-fns does not have its own "now" function. Use `new Date()` and pass it to any function you need.

```js
import { format } from "date-fns";

console.log(format(new Date(), "PPP"));
```

## 10: How do you get the current date in Day.js?

Call `dayjs()` with no arguments. It returns the current date and time in the local time zone.

```js
import dayjs from "dayjs";

const now = dayjs();
console.log(now.toISOString());
```

## 11: How do you format a date in date-fns?

Use `format(date, formatString)`. The format string uses tokens such as `yyyy` for the year, `MM` for the month and `dd` for the day of the month.

```js
import { format } from "date-fns";

format(new Date(2026, 0, 15), "yyyy-MM-dd"); // '2026-01-15'
```

## 12: How do you format a date in Day.js?

Call `.format(formatString)` on the Day.js object. Day.js tokens are different from date-fns tokens, for example `YYYY` for the year and `DD` for the day of the month.

```js
import dayjs from "dayjs";

dayjs(new Date(2026, 0, 15)).format("YYYY-MM-DD"); // '2026-01-15'
```

## 13: What is the difference between the date-fns yyyy and YYYY tokens?

In date-fns, `yyyy` is the calendar year. `YYYY` is the week-numbering year, which can differ from the calendar year near the start or end of January. Most of the time you want `yyyy`. Using `YYYY` in a date-fns format string by mistake can give the wrong year on dates like December 31.

## 14: What does the dd token mean in date-fns?

In date-fns, `dd` means the day of the month with a leading zero, so the 5th becomes `05`. The token `DD` means the day of the year, from 1 to 366, so it is not the same thing.

## 15: What does MM mean in date-fns format tokens?

`MM` is the month number with a leading zero, from `01` to `12`. `MMM` gives a short month name such as `Jan`, and `MMMM` gives the full month name. These tokens use the locale you pass in.

## 16: What do the HH and hh tokens mean?

`HH` is the hour in 24-hour format, from `00` to `23`. `hh` is the hour in 12-hour format, from `01` to `12`. Use `a` for the AM or PM marker when you use `hh`.

## 17: How do you parse an ISO date string in date-fns?

Use `parseISO`. date-fns v3 and later no longer accept strings in most functions, so you must parse a string into a `Date` first.

```js
import { parseISO, format } from "date-fns";

const date = parseISO("2026-03-01T10:30:00");
console.log(format(date, "PPP p"));
```

## 18: How do you parse a date string in Day.js?

Pass the string to `dayjs()`. Day.js understands ISO 8601 strings without extra setup. For other formats, you need the `customParseFormat` plugin.

```js
import dayjs from "dayjs";

const d = dayjs("2026-03-01");
console.log(d.year(), d.month(), d.date()); // 2026 2 1
```

Note that `month()` is zero based in Day.js, the same as the native `Date`.

## 19: How do you add days to a date in date-fns?

Use `addDays(date, amount)`. It returns a new date and does not change the original value.

```js
import { addDays } from "date-fns";

const start = new Date(2026, 0, 30);
const later = addDays(start, 3); // Feb 2, 2026
```

## 20: How do you add days to a date in Day.js?

Call `.add(amount, unit)`. The unit can be `'day'`, `'month'`, `'year'` and others.

```js
import dayjs from "dayjs";

const later = dayjs("2026-01-30").add(3, "day");
console.log(later.format("YYYY-MM-DD")); // 2026-02-02
```

## 21: How do you compare two dates in date-fns?

Use `isBefore`, `isAfter` or `isEqual`. You can also compare the results of `getTime()`, but the named functions read more clearly.

```js
import { isBefore, isAfter } from "date-fns";

const a = new Date(2026, 0, 1);
const b = new Date(2026, 0, 2);
console.log(isBefore(a, b)); // true
console.log(isAfter(a, b)); // false
```

## 22: How do you compare two dates in Day.js?

Use `.isBefore()`, `.isAfter()` and `.isSame()`. These are part of core Day.js. Checks such as `.isSameOrBefore()` and `.isBetween()` need extra plugins.

```js
import dayjs from "dayjs";

dayjs("2026-01-01").isBefore(dayjs("2026-01-02")); // true
```

## 23: How do you find the difference between two dates in date-fns?

Use `differenceInDays`, `differenceInHours` or similar functions. The result is a whole number of the chosen unit. The first argument is the later date.

```js
import { differenceInDays } from "date-fns";

const days = differenceInDays(new Date(2026, 0, 10), new Date(2026, 0, 1));
console.log(days); // 9
```

## 24: How do you find the difference between two dates in Day.js?

Call `.diff(other, unit)`. The result is the difference from the current object to `other`, so the order matters. Pass `true` as a third argument to get a decimal value.

```js
import dayjs from "dayjs";

const a = dayjs("2026-01-01");
const b = dayjs("2026-01-10");
console.log(b.diff(a, "day")); // 9
```

## 25: What does the Day.js object return from .toDate()?

It returns a native JavaScript `Date` with the same point in time. Use it when an API expects a native `Date`. Changing the returned `Date` does not change the Day.js object.

## 26: What is tree-shaking and why does it matter for date-fns?

Tree-shaking is the step where a bundler such as webpack, Rollup, Vite or esbuild removes code you never import. date-fns is built from one module per function, so `import { format } from 'date-fns'` should only add `format` and the code it needs to your bundle. Moment.js had no such structure, which is one reason date-fns became popular for front-end code.

## 27: Why is Day.js small?

Day.js keeps the core small and moves optional features into plugins. The core only includes the basic parse, format, get and set methods. You add `utc`, `timezone`, `relativeTime` and other plugins only when your app uses them.

## 28: How do you load a Day.js plugin?

Import the plugin file and pass it to `dayjs.extend`. Do this once, near the start of your app, before you use the feature.

```js
import dayjs from "dayjs";
import relativeTime from "dayjs/plugin/relativeTime.js";

dayjs.extend(relativeTime);

console.log(dayjs("2026-01-01").fromNow());
```

## 29: What does the format string 'PPP' give in date-fns?

`PPP` is a locale-aware long date format. In English it gives something like `January 15th, 2026`. Other locales produce their own long date format. Date-fns has several of these shortcut tokens, such as `PP` for a medium date and `p` for the time.

## 30: How do you format a time in date-fns?

Use `p` for a localized time such as `10:30 AM`, or `HH:mm` for a 24-hour time. Put both in the format string when you need the date and the time together.

```js
import { format } from "date-fns";

format(new Date(2026, 0, 15, 14, 5), "HH:mm"); // '14:05'
format(new Date(2026, 0, 15, 14, 5), "PPP p"); // 'January 15th, 2026 at 2:05 PM'
```

## 31: How do you use a locale in date-fns?

Import the locale from `date-fns/locale` and pass it in the options object as `locale`. Without it, date-fns uses English.

```js
import { format } from "date-fns";
import { de } from "date-fns/locale";

format(new Date(2026, 0, 15), "PPP", { locale: de });
```

## 32: How do you use a locale in Day.js?

Load the locale file, then set it with `dayjs.locale(name)`. Day.js loads locales as plugins and does not include them all by default.

```js
import dayjs from "dayjs";
import "dayjs/locale/de.js";

dayjs.locale("de");
console.log(dayjs("2026-01-15").format("MMMM")); // Januar
```

## 33: How do you get the start of a day in date-fns?

Use `startOfDay(date)`. It returns a new date with the time set to 00:00:00.000 in the local time zone.

```js
import { startOfDay } from "date-fns";

startOfDay(new Date(2026, 4, 20, 15, 45)); // May 20, 2026 at 00:00
```

## 34: How do you get the start of a day in Day.js?

Call `.startOf('day')`. The units you can pass include `'year'`, `'month'`, `'week'`, `'day'` and `'hour'`.

```js
import dayjs from "dayjs";

dayjs("2026-05-20T15:45:00").startOf("day").format(); // '2026-05-20T00:00:00+00:00' in UTC
```

The printed offset depends on the local time zone of the machine running the code.

## 35: How do you check whether a date is valid in date-fns?

Use `isValid`. It returns `false` for an invalid `Date`, such as one made from a string that could not be read.

```js
import { isValid, parseISO } from "date-fns";

isValid(parseISO("2026-02-30")); // false
isValid(parseISO("2026-02-28")); // true
```

## 36: How do you check whether a date is valid in Day.js?

Call `.isValid()` on the Day.js object. It returns `false` if the input could not be parsed.

```js
import dayjs from "dayjs";

dayjs("not a date").isValid(); // false
```

## 37: What does date-fns parse do?

`parse` reads a string using a format string you give, and it returns a `Date`. It takes a reference date as the third argument to fill in missing parts, such as the year when the string has only a day and month.

```js
import { parse } from "date-fns";

const d = parse("15/01/2026", "dd/MM/yyyy", new Date());
```

## 38: What does the Day.js customParseFormat plugin do?

It lets Day.js parse strings in a custom format, such as `15/01/2026`. You pass the format as the second argument, and the plugin is needed for that case only.

```js
import dayjs from "dayjs";
import customParseFormat from "dayjs/plugin/customParseFormat.js";

dayjs.extend(customParseFormat);

const d = dayjs("15/01/2026", "DD/MM/YYYY", true);
console.log(d.isValid()); // true
```

The third argument `true` makes the parse strict.

## 39: How do you get the year, month and day from a date in date-fns?

Use `getYear`, `getMonth` and `getDate`. `getMonth` is zero based, so January returns 0. You can also use `format` if you want the values as text.

```js
import { getYear, getMonth, getDate } from "date-fns";

const d = new Date(2026, 0, 15);
getYear(d); // 2026
getMonth(d); // 0
getDate(d); // 15
```

## 40: How do you get the year, month and day from a Day.js object?

Call `.year()`, `.month()` and `.date()`. The `.day()` method returns the day of the week, not the day of the month. This is a common mistake.

```js
import dayjs from "dayjs";

const d = dayjs("2026-01-15");
d.year(); // 2026
d.month(); // 0
d.date(); // 15
d.day(); // day of the week, 0 for Sunday
```

## 41: How do you set a part of a date in date-fns?

date-fns has functions such as `setYear`, `setMonth` and `setDate`. Each one returns a new date. You can also use `set`, which takes an object with the parts you want to change.

```js
import { set } from "date-fns";

const d = new Date(2026, 0, 15, 9, 0);
const noon = set(d, { hours: 12, minutes: 0, seconds: 0, milliseconds: 0 });
```

## 42: How do you set a part of a date in Day.js?

Call `.set(unit, value)` or the shortcut methods such as `.hour(12)`. Each call returns a new Day.js object.

```js
import dayjs from "dayjs";

const noon = dayjs("2026-01-15").hour(12).minute(0).second(0);
```

## 43: How do you get the week start in date-fns?

Use `startOfWeek`. By default weeks start on Sunday. Pass `weekStartsOn: 1` to start on Monday.

```js
import { startOfWeek } from "date-fns";

startOfWeek(new Date(2026, 0, 15), { weekStartsOn: 1 }); // Monday, Jan 12, 2026
```

## 44: What does getDay return in date-fns?

`getDay` returns the day of the week as a number from 0 to 6, where 0 is Sunday. It is the same as `Date.prototype.getDay`.

## 45: What does isWeekend do in date-fns?

`isWeekend` returns `true` for Saturday and Sunday in the local time zone. It is a small helper that saves you from checking `getDay` yourself.

```js
import { isWeekend } from "date-fns";

isWeekend(new Date(2026, 0, 17)); // true, a Saturday
```

## 46: How do you get the distance between two dates as text in date-fns?

Use `formatDistance(date, baseDate)` or `formatDistanceToNow(date)`. They return text such as `about 2 hours` or `3 days`. The text depends on the locale you pass in.

```js
import { formatDistanceToNow, subHours } from "date-fns";

formatDistanceToNow(subHours(new Date(), 2)); // 'about 2 hours'
```

## 47: How do you show a relative time with Day.js?

Load the `relativeTime` plugin and call `.fromNow()`. The output is text such as `2 hours ago`.

```js
import dayjs from "dayjs";
import relativeTime from "dayjs/plugin/relativeTime.js";

dayjs.extend(relativeTime);

dayjs().subtract(2, "hour").fromNow(); // '2 hours ago'
```

## 48: What is the difference between a native Date and a Day.js object?

A native `Date` holds a single timestamp and has methods such as `getFullYear`. A Day.js object holds a `Date` internally and adds methods such as `.add`, `.format` and `.startOf`. You can create a Day.js object from a native `Date`, and get a native `Date` back with `.toDate()`.

## 49: What is a timestamp in JavaScript dates?

A timestamp is the number of milliseconds since 1 January 1970 at 00:00:00 UTC. `Date.now()` returns the current timestamp. Both date-fns and Day.js can accept or return this number, and `date.getTime()` gives it from a `Date`.

## 50: How do you convert a date to an ISO string in date-fns?

Use `formatISO` from date-fns, or the native `toISOString` method. `formatISO` uses the local time zone and includes the offset. `toISOString` always gives UTC with a `Z` suffix.

```js
import { formatISO } from "date-fns";

formatISO(new Date(2026, 0, 15, 9, 0)); // '2026-01-15T09:00:00+00:00' in UTC
```

# Moderate Questions (51-100)

## 51: What is TZDate in date-fns?

`TZDate` comes from the `@date-fns/tz` package. It is a `Date` extension that does all of its calculations in a named time zone instead of the system time zone. You create one with a time zone name as the last argument.

```js
import { TZDate } from "@date-fns/tz";

const tokyo = new TZDate(2026, 0, 15, 9, 0, 0, "Asia/Tokyo");
console.log(tokyo.toISOString()); // the UTC value of 09:00 in Tokyo
```

## 52: How do you install @date-fns/tz?

Install it with npm next to date-fns. It is a separate package, so it is only needed when your code works with named time zones.

```bash
npm install date-fns @date-fns/tz
```

## 53: What does the tz helper do in date-fns?

`tz(name)` returns an option object that you pass as the `in` option to a date-fns function. It tells that function which time zone to use for its calculations. It works with normal `Date` objects, so you do not need to switch to `TZDate`.

```js
import { startOfDay } from "date-fns";
import { tz } from "@date-fns/tz";

const start = startOfDay(new Date(), { in: tz("America/New_York") });
```

## 54: What is the in option in date-fns v4?

The `in` option lets a function run in a specific context. Most date-fns v4 functions accept it. The context is usually a time zone from `tz()`, and the result has the same type as the first date argument. Without `in`, the function uses the system time zone.

## 55: Why does the in option matter for differenceInBusinessDays?

Business days depend on the calendar, so the answer changes with the time zone. In the date-fns docs, the same two dates give 262 by default but 261 when the calculation is forced into Los Angeles time. The `in` option makes the result the same on every machine.

## 56: How do you format a date in a specific time zone in date-fns v4?

Pass `in: tz(...)` to `format`. The output uses the wall clock time in that zone.

```js
import { format } from "date-fns";
import { tz } from "@date-fns/tz";

const instant = new Date("2026-06-01T12:00:00Z");
format(instant, "yyyy-MM-dd HH:mm xxx", { in: tz("Europe/Berlin") }); // '2026-06-01 14:00 +02:00'
```

The `xxx` token prints the UTC offset of the zone at that moment.

## 57: How do you use a time zone in Day.js?

Load the `utc` and `timezone` plugins. Then use `dayjs.tz(value, zone)` to parse a value in a zone, or `.tz(zone)` to convert an existing object.

```js
import dayjs from "dayjs";
import utc from "dayjs/plugin/utc.js";
import timezone from "dayjs/plugin/timezone.js";

dayjs.extend(utc);
dayjs.extend(timezone);

const taipei = dayjs.tz("2026-01-15 11:55", "Asia/Taipei");
console.log(taipei.format()); // 2026-01-15T11:55:00+08:00
```

## 58: What does the Day.js timezone plugin depend on?

The `timezone` plugin depends on `utc`, so you must extend `utc` first. If you extend `timezone` without `utc`, the time zone methods do not work.

## 59: What does dayjs.utc do?

`dayjs.utc()` creates a Day.js object in UTC mode. It needs the `utc` plugin. The object formats its output in UTC, and `.local()` switches it back to the local zone.

```js
import dayjs from "dayjs";
import utc from "dayjs/plugin/utc.js";

dayjs.extend(utc);

dayjs.utc("2026-01-15T10:00:00Z").format("HH:mm"); // '10:00'
```

## 60: What does dayjs.tz.guess do?

`dayjs.tz.guess()` returns the name of the time zone the environment uses, such as `Europe/London`. It is useful for showing dates in the user's zone in a browser. Node.js and browsers can give different results, so check the value in your target environment.

## 61: How do you set a default time zone in Day.js?

Call `dayjs.tz.setDefault(zone)`. After that, `dayjs()` and `dayjs.tz()` use this zone when you do not pass one. Call `dayjs.tz.setDefault()` with no argument to reset it.

```js
import dayjs from "dayjs";

dayjs.tz.setDefault("America/New_York");
```

## 62: What is the difference between date-fns TZDate and the tz helper?

`TZDate` is a date object that always carries its time zone. The `tz()` helper is an option that you pass to one call. Use `TZDate` when a value should keep its zone across your code. Use `tz()` when you work with normal `Date` values and only need the zone for some calls.

## 63: What is TZDateMini?

`TZDateMini` is a lighter version of `TZDate` in the `@date-fns/tz` package. It has fewer methods, which keeps the bundle smaller. Use it when you only need the basic time zone behavior.

## 64: How does date-fns handle the system time zone by default?

date-fns uses the system time zone of the machine or browser where the code runs. The same code can give different results on a server in UTC and on a laptop in Berlin. Setting the zone with `in: tz(...)` or using `TZDate` removes that dependency.

## 65: What are the main Day.js plugins?

The most common plugins are `utc`, `timezone`, `customParseFormat`, `relativeTime`, `duration`, `isBetween`, `isSameOrBefore`, `isSameOrAfter` and `advancedFormat`. Each one is loaded with `dayjs.extend`. `advancedFormat` adds tokens such as `Q` and `X`.

## 66: How do you add a duration in Day.js?

Load the `duration` plugin and create a duration with `dayjs.duration`. You can add it to a Day.js object with `.add(duration)`.

```js
import dayjs from "dayjs";
import duration from "dayjs/plugin/duration.js";

dayjs.extend(duration);

const length = dayjs.duration({ hours: 2, minutes: 30 });
console.log(dayjs("2026-01-15T09:00").add(length).format("HH:mm")); // 11:30
```

## 67: How do you check whether a date is between two others in date-fns?

Use `isWithinInterval(date, { start, end })`. Both ends are included. If `start` is later than `end`, the function throws a `RangeError`.

```js
import { isWithinInterval } from "date-fns";

isWithinInterval(new Date(2026, 0, 15), {
  start: new Date(2026, 0, 1),
  end: new Date(2026, 0, 31),
}); // true
```

## 68: How do you check whether a date is between two others in Day.js?

Load the `isBetween` plugin, then call `.isBetween(start, end, unit, inclusivity)`. The default is an exclusive check, which means the ends are not included. Use `'[]'` as the inclusivity to include both ends.

```js
import dayjs from "dayjs";
import isBetween from "dayjs/plugin/isBetween.js";

dayjs.extend(isBetween);

dayjs("2026-01-15").isBetween("2026-01-01", "2026-01-31", "day", "[]"); // true
```

## 69: How do you list every day in a range with date-fns?

Use `eachDayOfInterval({ start, end })`. It returns an array of dates from the start to the end, including both ends.

```js
import { eachDayOfInterval } from "date-fns";

const days = eachDayOfInterval({
  start: new Date(2026, 0, 1),
  end: new Date(2026, 0, 3),
});
console.log(days.length); // 3
```

## 70: How do you get the number of days in a month in Day.js?

Use `.daysInMonth()`. The method is part of core Day.js.

```js
import dayjs from "dayjs";

dayjs("2026-02-01").daysInMonth(); // 28
```

## 71: How do you get the end of a month in date-fns?

Use `endOfMonth(date)`. It returns the last moment of the month, at 23:59:59.999 in the local time zone.

```js
import { endOfMonth, format } from "date-fns";

format(endOfMonth(new Date(2026, 1, 10)), "yyyy-MM-dd"); // '2026-02-28'
```

## 72: What does addMonths do at the end of a month?

`addMonths` keeps the date within the target month. If the day does not exist there, it moves to the last day of that month. For example, adding one month to January 31 gives February 28 or 29.

```js
import { addMonths, format } from "date-fns";

format(addMonths(new Date(2026, 0, 31), 1), "yyyy-MM-dd"); // '2026-02-28'
```

## 73: How do you convert a date to the start of the week in Day.js?

Call `.startOf('week')`. The first day of the week depends on the locale. Use the `weekday` or `isoWeek` plugins if you need a fixed Monday start.

## 74: What is the isoWeek plugin in Day.js?

The `isoWeek` plugin uses ISO 8601 weeks, which start on Monday. It adds `.isoWeek()` and `.isoWeekday()`. Without it, Day.js uses the locale's week start.

## 75: How do you parse a date in a non-English format with date-fns?

Use `parse` with a format string that matches the input, and pass the locale in the options. The locale only affects month and day names. A numeric format like `dd/MM/yyyy` does not need a locale at all.

```js
import { parse } from "date-fns";
import { fr } from "date-fns/locale";

parse("15 janvier 2026", "d MMMM yyyy", new Date(), { locale: fr });
```

## 76: Why does new Date('2026-01-15') give a different day than new Date(2026, 0, 15) in some zones?

A date-only ISO string such as `'2026-01-15'` is read as UTC midnight. The constructor with separate numbers uses local time. In a zone west of UTC, UTC midnight is still the previous day in local time, so the printed date can move back by one day. Use `parseISO` from date-fns, or pass the parts to the constructor when you want local time.

## 77: What does parseISO do with a date-only string?

date-fns `parseISO` reads a date-only string as local midnight, not UTC midnight. That makes it a safer choice than `new Date(string)` when the value is meant as a calendar date.

```js
import { parseISO, format } from "date-fns";

format(parseISO("2026-01-15"), "yyyy-MM-dd"); // '2026-01-15' in any zone
```

## 78: How does Day.js parse a date-only string?

Day.js reads `'2026-01-15'` as local midnight, the same as `parseISO`. You only get UTC if you use `dayjs.utc(...)` or pass a string with `Z` or an offset.

## 79: Why are date-fns functions called with an options object at the end?

Options like `locale`, `weekStartsOn` and `in` go in the last argument. This keeps the required arguments in a fixed position and lets you add options later without breaking older calls. The pattern is the same in most date-fns functions.

## 80: What is the difference between differenceInDays and differenceInCalendarDays?

`differenceInDays` counts whole days between two dates, using the local time of each date. `differenceInCalendarDays` counts the change in calendar date, so 23:59 on one day and 00:01 on the next day count as 1. The two can differ near midnight.

## 81: Why can addDays and addHours give different results across a DST change?

`addDays` moves the calendar date and keeps the local clock time, so the result is correct for a DST day that is 23 or 25 hours long. `addHours(date, 24)` adds exactly 24 real hours, which can land at a different wall clock time after a clock change.

## 82: What happens to the time when the clocks go forward?

In a zone with DST, the local times from 02:00 to 02:59 do not exist on the spring change day. Parsing or adding a time that falls in the gap moves it forward, so a nonexistent time such as 02:30 may become 03:30. Check any scheduled job that runs in that window.

## 83: How do you handle a repeated hour when the clocks go back?

On the autumn change day, one local hour happens twice. A plain local time such as 01:30 is ambiguous. Store the value as UTC or as a timestamp with an offset, and do not rely on local wall clock time for the exact moment.

## 84: How do you store dates in a database?

Store a UTC timestamp, such as a `timestamptz` column in PostgreSQL or a `DATETIME` in UTC in MySQL. Convert to the user's zone only when you display the value. This avoids bugs when servers and users are in different zones.

## 85: How do you send dates in a JSON API?

Send ISO 8601 strings in UTC, for example `2026-01-15T10:00:00.000Z`, from `toISOString()`. Parse them back with `parseISO` (date-fns) or `dayjs(value)` (Day.js), and convert to a zone when you show them.

## 86: What is the difference between a calendar date and an instant?

A calendar date, such as 15 January 2026, has no time or zone. An instant is one point in time, usually stored as a timestamp. A birthday or a holiday is a calendar date, while a meeting start is an instant. Mixing them causes many time zone bugs.

## 87: How do you use Day.js with strict parsing?

Pass `true` as the third argument to `dayjs(input, format, true)` with `customParseFormat` loaded. Strict mode rejects input that does not match the format exactly. Without it, Day.js may accept a value that looks wrong.

## 88: What does the Day.js advancedFormat plugin add?

It adds format tokens beyond the core list, such as `Q` for the quarter and `X` and `x` for Unix timestamps. Without it, those tokens are printed as plain text.

## 89: How do you get the quarter of a date in Day.js?

Load `advancedFormat` and use the `Q` token, or call `.quarter()` with the `quarterOfYear` plugin. The `quarterOfYear` plugin is the clearer choice when you need the number in code.

```js
import dayjs from "dayjs";
import quarterOfYear from "dayjs/plugin/quarterOfYear.js";

dayjs.extend(quarterOfYear);

dayjs("2026-05-10").quarter(); // 2
```

## 90: How do you get a Unix timestamp in seconds in Day.js?

Call `.unix()`. This returns the timestamp in seconds, rounded down. `.valueOf()` returns milliseconds.

```js
import dayjs from "dayjs";

dayjs("2026-01-15T00:00:00Z").unix(); // 1768435200
```

## 91: How do you compare dates without the time part in date-fns?

Use `isSameDay(a, b)` for a yes or no answer. Use `startOfDay` on both values when you need to sort or group them.

```js
import { isSameDay } from "date-fns";

isSameDay(new Date(2026, 0, 15, 8), new Date(2026, 0, 15, 22)); // true
```

## 92: How do you compare dates without the time part in Day.js?

Compare the `.format('YYYY-MM-DD')` strings, or use `.isSame(other, 'day')`. The second form is clearer and does not depend on the format string.

## 93: What does format return for an invalid Day.js object?

An invalid Day.js object gives `'Invalid Date'` from `.format()`, and `.isValid()` returns `false`. Check `.isValid()` after parsing user input, before you format or save the value.

## 94: How do you avoid mutating a Date in JavaScript when using date-fns?

date-fns functions do not mutate, so you only need to avoid direct calls to `setDate`, `setHours` and the other native setters. Native setters change the object in place, and a shared `Date` in a function argument can then change for every caller.

## 95: What is a common mistake with native Date setters?

A native setter such as `setMonth` changes the original object and returns a timestamp, not a `Date`. Code that expects a new value can end up changing data that another part of the app still uses.

```js
const d = new Date(2026, 0, 15);
d.setMonth(5); // d is now June 15, 2026, and the return value is a number
```

## 96: How do you test code that depends on the current date?

Use fake timers. In Jest or Vitest, you can call `vi.useFakeTimers()` or `jest.useFakeTimers()` and set the system time. Pass the date in as an argument where you can, so most tests do not need timers at all.

## 97: How do you pass the current date into a function so it is easy to test?

Give the function a `now` parameter with a default value of `new Date()`. Tests can then pass a fixed date and get the same result on every run.

```js
import { differenceInDays } from "date-fns";

export function daysLeft(deadline, now = new Date()) {
  return differenceInDays(deadline, now);
}
```

## 98: How do you format a number of seconds as a duration?

In date-fns, use `intervalToDuration` with a start and end, or `secondsToHours` and similar helpers. `formatDuration` takes a duration object and formats it as text such as `2 hours 30 minutes`.

```js
import { formatDuration, intervalToDuration } from "date-fns";

const d = intervalToDuration({ start: 0, end: 9000 * 1000 });
formatDuration(d); // '2 hours 30 minutes'
```

## 99: What is a good way to show a date in the user's locale without a library?

Use `Intl.DateTimeFormat`. It is built into the platform, so it adds no bundle size. Use date-fns or Day.js when you need date math or tokens that `Intl` does not offer.

```js
const formatter = new Intl.DateTimeFormat("de-DE", { dateStyle: "long" });
console.log(formatter.format(new Date(2026, 0, 15))); // 15. Januar 2026
```

## 100: What are the main trade-offs between date-fns and Day.js?

date-fns works well when you want tree-shaken functions, plain `Date` values and explicit time zone options. Day.js works well when you want chained calls, a Moment.js style API and a small starting size, plus plugins when you need them. Both are fine for most apps. The choice often comes down to team habits and how much you chain.

# Advanced Questions (101-150)

## 101: How does TZDate get the offset for a time zone?

TZDate needs the UTC offset of a zone at a given moment. It gets that data from the time zone database that the runtime (the browser or Node.js) ships with, which the `Intl` API exposes. Results can therefore depend on the runtime version, so keeping Node.js or the browser up to date matters when you work with old or future dates.

## 102: How does the in option work internally in date-fns v4?

The `in` option takes a context function, such as the one returned by `tz()`. date-fns uses that function to build the result and to pick the zone for the calculation. Most code only needs `tz()`, and writing a custom context is an advanced step that you should check against the date-fns docs for your version.

## 103: Why is the Intl formatter a performance concern when using time zones?

Creating an `Intl.DateTimeFormat` object is expensive. If a library creates one for each date in a loop, a long list can slow down a lot. Reuse one formatter per zone and option set, or cache it in a module-level map.

```js
const cache = new Map();

export function zoneFormatter(zone) {
  if (!cache.has(zone)) {
    cache.set(
      zone,
      new Intl.DateTimeFormat("en-US", {
        timeZone: zone,
        hour12: false,
        year: "numeric",
        month: "2-digit",
        day: "2-digit",
        hour: "2-digit",
        minute: "2-digit",
        second: "2-digit",
      }),
    );
  }
  return cache.get(zone);
}
```

## 104: What is the valid range of a JavaScript Date?

A `Date` stores milliseconds since the Unix epoch in a number. The range is 8.64e15 milliseconds on each side of 1 January 1970 UTC, which covers the years -271821 to 275760. Values outside that range are invalid, and `new Date(...)` gives an `Invalid Date` for them.

## 105: How do you handle dates before 1582 or other calendar changes?

JavaScript uses the proleptic Gregorian calendar, so dates before the Gregorian reform in 1582 do not match historical records in many countries. Historical date work needs a dedicated calendar library. Do not expect date-fns or Day.js to convert Julian dates for you.

## 106: How do you test code that depends on a time zone?

Run the test with a fixed zone, for example by setting `TZ=America/New_York` before the Node.js command. Pair it with fixed input dates around DST changes. Run the same tests in more than one zone, since a test that passes in UTC can fail in other zones.

```bash
TZ=Europe/Berlin node --test
```

## 107: What do you need to know about Node.js and full ICU data?

Node.js builds with full ICU data by default, so `Intl` supports all locales and time zones. Older or custom builds may use a smaller ICU set, which can give wrong names or missing zones. Check `process.versions.icu` and `Intl.supportedValuesOf('timeZone')` when you run in a special environment.

## 108: How do you reduce the bundle size of date-fns in a front-end app?

Import named functions from `date-fns`, not from the whole package object. Avoid importing the locales you do not need, since each locale adds code. Check the result with a bundle analyzer, and confirm that your bundler actually removes unused exports.

## 109: Why might a Day.js bundle include more code than expected?

Plugins and locales are added by `dayjs.extend` and `dayjs.locale` calls at import time. If you import a plugin module in a shared file, it adds code to every bundle that imports that file. Keep plugin setup in one place, and load only the locales your app uses.

## 110: How do you prevent server and client hydration mismatches with dates?

Render the same value on the server and the client. Dates that depend on the current time or the user's zone can differ between the two. Render a stable value first, format the local time after the component mounts, or pass the zone from the server request so both sides match.

## 111: What is a good approach for storing a recurring meeting that must stay at 09:00 local time?

Store the local time and the zone name, such as `09:00` and `Europe/Berlin`, plus the recurrence rule. Compute each occurrence in that zone when you need it, with `TZDate` or `dayjs.tz`. Storing only a UTC timestamp would move the meeting by an hour after each DST change.

## 112: How do you compute an age in years in date-fns?

Use `differenceInYears(today, birthDate)`. It counts full years, so a birthday that has not happened yet this year is not included.

```js
import { differenceInYears } from "date-fns";

differenceInYears(new Date(2026, 5, 1), new Date(1990, 6, 10)); // 35
```

## 113: How do you compute the number of business days between two dates in Day.js?

Day.js has no business day function in core. Write a loop that skips Saturdays and Sundays, or use a plugin from the community. Test edge cases such as holidays and time zones before you depend on it.

```js
import dayjs from "dayjs";

function businessDays(start, end) {
  let count = 0;
  for (let d = dayjs(start); d.isBefore(end, "day"); d = d.add(1, "day")) {
    if (d.day() !== 0 && d.day() !== 6) count += 1;
  }
  return count;
}
```

## 114: What does the date-fns differenceInBusinessDays function do?

It counts the weekdays between two dates, not counting weekends. Public holidays are not included, so you need your own list if you must skip them. Time zone choice can change the answer, which is why the `in` option is useful here.

## 115: How do you build a calendar month grid with date-fns?

Use `startOfMonth`, `startOfWeek` and `eachDayOfInterval`. Compute the first and last visible day from the month start and end, then list the days. This gives the rows in a calendar view.

```js
import {
  startOfMonth,
  endOfMonth,
  startOfWeek,
  endOfWeek,
  eachDayOfInterval,
} from "date-fns";

export function monthGrid(date) {
  const start = startOfWeek(startOfMonth(date));
  const end = endOfWeek(endOfMonth(date));
  return eachDayOfInterval({ start, end });
}
```

## 116: How do you handle a deadline that is "end of day" in the user's zone?

Find the end of the day in the user's zone, not in UTC or the server zone. With date-fns, use `endOfDay(date, { in: tz(userZone) })`. With Day.js, use `dayjs.tz(dateString, userZone).endOf('day')`, then store the UTC value.

## 117: What is Temporal?

Temporal is a new built-in JavaScript API for dates, times and zones. It replaces the old `Date` object with immutable types such as `Temporal.PlainDate`, `Temporal.ZonedDateTime` and `Temporal.Instant`. It reached TC39 Stage 4 in March 2026, which means it is expected in the ECMAScript 2026 specification.

## 118: What is the current support for Temporal?

Node.js 26 enables Temporal without a flag. Chrome and Edge 144, and Firefox 139, ship it as well. Safari support was still the gap in the sources checked, so check MDN or caniuse before you depend on it in browser code without a polyfill.

## 119: How do you use Temporal in Node.js 26?

Use the global `Temporal` object. Create a zoned value with a zone name and call the methods on the object.

```js
const meeting = Temporal.ZonedDateTime.from("2026-06-01T09:00[Europe/Berlin]");
console.log(meeting.toInstant().toString());
```

## 120: How is Temporal different from date-fns and Day.js?

date-fns and Day.js are libraries that work with the old `Date` type. Temporal is a built-in standard with its own types. Its objects are immutable, and it keeps calendar dates, times and zones apart. When Temporal is available everywhere you need it, you may not need either library for simple work, but date-fns and Day.js still help with formatting and locales for now.

## 121: How do you move an existing date to Temporal?

Convert the `Date` to an instant, then to a zoned value. `Temporal.Instant.fromEpochMilliseconds` takes the timestamp from `date.getTime()`. Keep the conversion at the edge of your code so the rest of the app can use Temporal types.

```js
const instant = Temporal.Instant.fromEpochMilliseconds(new Date().getTime());
const local = instant.toZonedDateTimeISO("Asia/Tokyo");
```

## 122: Why did Moment.js get replaced so often?

Moment.js objects are mutable, and many of its methods change the value in place. Its large size and its locale loading also made it hard to tree-shake. Moment has been in maintenance mode since 2020, and its own docs recommend other libraries for new projects.

## 123: What is the main difference in mutability between Moment.js and Day.js?

Moment.js changes the object you call a method on, so `m.add(1, 'day')` updates `m`. Day.js returns a new object, so you must use the return value, such as `d = d.add(1, 'day')`. When you port code, look for places that relied on in-place changes.

## 124: How do you migrate from Moment.js to Day.js?

Replace `moment` with `dayjs` and check each method. Day.js has a similar API, so many calls stay the same. Watch for mutable code, moment-specific locale behavior, `moment.duration` objects, and tokens that differ. Load the plugins that replace Moment features, such as `utc`, `timezone` and `duration`.

```js
// Moment.js
// const d = moment(input).add(1, 'day');

import dayjs from "dayjs";

const d = dayjs(input).add(1, "day");
```

## 125: How do you migrate from Moment.js to date-fns?

Replace each call with the matching date-fns function, such as `addDays` for `moment().add(1, 'day')`. This adds more code change than a Day.js move, since you go from methods to functions. In return, you get explicit immutable functions, tree-shaking and an `in` option for zones.

## 126: What is a global side effect with Day.js plugins, and why does it matter in a library?

`dayjs.extend` changes the shared Day.js class, so every module in the process sees the change. If your library calls `dayjs.extend(utc)` and the app calls it too, the plugin runs twice or conflicts with a different version. Libraries should avoid global setup and ask the app to load the plugins, or use their own Day.js instance.

## 127: Why do two copies of date-fns in one app cause problems?

Two versions of date-fns in the same bundle add code twice and may use different `Date` helpers or locale objects. Locales from one copy may not match the functions from another. Check with `npm ls date-fns` and dedupe the tree in your package manager.

## 128: How do you sort an array of dates in date-fns?

Use `compareAsc` or `compareDesc`. They return a number that works with `Array.prototype.sort`. Use them instead of subtracting `Date` objects, so the intent is clear.

```js
import { compareAsc } from "date-fns";

const sorted = [...events].sort((a, b) => compareAsc(a.startsAt, b.startsAt));
```

## 129: How do you sort an array of dates in Day.js?

Compare with `.valueOf()` inside the sort function. `a - b` also works on two Day.js objects because JavaScript converts them with `valueOf`, but the explicit form makes the intent clear.

```js
const sorted = [...items].sort((a, b) => a.date.valueOf() - b.date.valueOf());
```

## 130: What is the cost of creating many Day.js objects?

Each `dayjs()` call makes a wrapper object and a native `Date`. For a few thousand values this is fine. For millions of rows in a loop, use plain timestamps or a single parse step, then convert only the values you display.

## 131: How does date-fns performance compare with native Date methods?

date-fns functions call native methods, so they add a small layer of function calls and argument checks. For most UI code the cost is not measurable. In hot loops over very large arrays, native arithmetic on timestamps is faster and worth measuring before you choose.

## 132: How do you handle time zone abbreviations such as EST and PST?

Abbreviations are ambiguous, and one name can cover more than one zone. Store IANA zone names such as `America/New_York`, and only show abbreviations for display. Use `Intl.DateTimeFormat` with `timeZoneName: 'short'` to print the abbreviation for a given zone and date.

## 133: What is a leap second and does JavaScript represent it?

A leap second is an extra second added to UTC at irregular times. JavaScript time values do not count leap seconds, and each day has exactly 86,400,000 milliseconds. Systems that need leap seconds must use a different time scale, and date libraries do not add them.

## 134: How do you avoid a bug where a date is shown one day earlier to users in the Americas?

Parse date-only values as calendar dates in the zone where they belong, not as UTC midnight. For example, a due date `2026-01-15` should parse as local midnight, or be kept as a string and formatted directly. Converting UTC midnight into a zone west of UTC shows the previous day.

## 135: How do you design a scheduled job that runs every day at 08:00 in the user's zone?

Store the user's zone name. Each day, compute the next 08:00 with that zone, using `TZDate` or `dayjs.tz`, then schedule the job for that instant. Recompute after the DST change, rather than adding 24 hours to the last run.

## 136: How do you compute a due date that is 30 days after an invoice date in a given zone?

Use calendar math, not a fixed number of hours. With date-fns, `addDays(invoiceDate, 30, { in: tz(zone) })` keeps the local time and handles DST. With Day.js, use `dayjs.tz(invoiceDate, zone).add(30, 'day')`.

## 137: What happens if you add 30 * 24 hours instead of 30 days across DST?

On a DST day the local clock moves by an hour, so 30 * 24 real hours can end at 23:00 or 01:00 local time, not at the same wall clock time as the start. The due date then looks wrong to users. Add calendar days for business rules.

## 138: How do you show a time from the server in the user's zone?

Send the timestamp as UTC from the server, and convert it in the browser with the user's zone from `Intl.DateTimeFormat().resolvedOptions().timeZone`. Doing the conversion on the server needs the zone name, which the server must learn from a stored profile or request header.

## 139: How do you prevent user input in date format strings from causing problems?

Do not build format strings from user input. Use a fixed list of formats that your app accepts. If you must accept a format from input, check it against an allow list first, and validate the parsed result with `isValid` before you use it.

## 140: How do you handle very large date ranges efficiently?

Do not create a list of every day unless you need it. Compute the count with `differenceInCalendarDays`, process the range in chunks, and use streaming or pagination when you query a database. A `eachDayOfInterval` call over ten years creates thousands of objects.

## 141: What is the impact of locale data on bundle size?

Each locale adds its own month names, weekday names and format patterns. With date-fns, a locale module is only included when imported. With Day.js, each locale file is a separate module that you load with `import`. In both libraries, import only the locales your users need, or load them on demand.

## 142: How do you load a Day.js locale on demand?

Use a dynamic import, then call `dayjs.locale` with the locale name after the file loads. This keeps the initial bundle smaller for users who use the default language.

```js
import dayjs from "dayjs";

export async function useLocale(name) {
  await import(`dayjs/locale/${name}.js`);
  dayjs.locale(name);
}
```

## 143: How do you test a function that formats dates in many locales?

Write a table of input dates, locales and expected outputs. Include months and weekdays that differ across locales, and run the test in CI with full ICU data. Compare with `Intl` output for a sanity check.

## 144: Why might date-fns and Day.js give different output for the same format string?

They use different token sets. For example, date-fns uses `yyyy` for the calendar year and `d` for the day, while Day.js uses `YYYY` and `D`. Some tokens exist in only one library. Check the token table in the docs for the library you use.

## 145: What should you do when the team must choose one date library for a new app in 2026?

Consider how much of the app needs time zones, whether the team likes chained calls, the bundle size budget, and the state of Temporal in your target browsers. For a front end with many zone features, date-fns with `@date-fns/tz` is a good fit. For a team that already uses Moment-style code, Day.js with the `utc` and `timezone` plugins is a good fit. Plan a path to Temporal if the app will live for years.

## 146: How do you find where date bugs happen in production?

Log dates in UTC ISO strings along with the user's zone and the server zone. Add a test for each reported bug, using the same zone and input. Watch for DST days and month ends in the logs, since they are common sources of errors.

## 147: What is a good way to debug a date that looks wrong in the UI?

Print the timestamp with `date.getTime()`, the ISO string with `toISOString()`, and the local time with `toString()`. Compare these values with the zone the user is in. Most problems show up as a difference between the stored value and the displayed value.

## 148: How do you handle a daily report that must include all events in the user's day?

Compute the start and end of the day in the user's zone, convert both to UTC timestamps, and query the database with a range. This is more reliable than filtering in local time on the server, because the server zone may differ from the user's zone.

```js
import { startOfDay, endOfDay } from "date-fns";
import { tz } from "@date-fns/tz";

const zone = "Asia/Tokyo";
const from = startOfDay(new Date(), { in: tz(zone) });
const to = endOfDay(new Date(), { in: tz(zone) });
// query events where startsAt >= from and startsAt <= to
```

## 149: What should you watch for when you upgrade date-fns from v3 to v4?

v4 adds time zone support through `@date-fns/tz` and the `in` option. Most v4 breaking changes are type-related, so check your TypeScript types and any code that uses internal date-fns types. Read the v4 release notes and the changelog for the version you install.

## 150: How would you explain the difference between a date library and Temporal to a junior developer?

A date library gives you helper functions for the old `Date` type. Temporal is a new built-in set of types that keep calendar dates, clock times, instants and zones separate, and every value is immutable. Until Temporal is available in every browser you support, a library like date-fns or Day.js is still the practical choice for most front-end code. Learn the concepts behind both, since the same bugs appear in each.
