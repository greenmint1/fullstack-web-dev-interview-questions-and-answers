# Temporal API and Dates in JavaScript Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. The answers follow the Temporal API as it reached TC39 Stage 4, and the code uses the global `Temporal` object found in current Node.js and recent browsers. Where a runtime still lacks Temporal, the answers point to the `@js-temporal/polyfill` package.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is wrong with the legacy Date object?](#1-what-is-wrong-with-the-legacy-date-object)
- [2: What is the Temporal API?](#2-what-is-the-temporal-api)
- [3: Is Temporal available in all browsers and runtimes?](#3-is-temporal-available-in-all-browsers-and-runtimes)
- [4: How do you get the current date and time in Temporal?](#4-how-do-you-get-the-current-date-and-time-in-temporal)
- [5: What is Temporal.Instant?](#5-what-is-temporalinstant)
- [6: What is Temporal.ZonedDateTime?](#6-what-is-temporalzoneddatetime)
- [7: What is Temporal.PlainDate?](#7-what-is-temporalplaindate)
- [8: What is Temporal.PlainTime?](#8-what-is-temporalplaintime)
- [9: What is Temporal.PlainDateTime?](#9-what-is-temporalplaindatetime)
- [10: What is Temporal.PlainYearMonth?](#10-what-is-temporalplainyearmonth)
- [11: What is Temporal.PlainMonthDay?](#11-what-is-temporalplainmonthday)
- [12: What is Temporal.Duration?](#12-what-is-temporalduration)
- [13: How do you add days to a date with Temporal?](#13-how-do-you-add-days-to-a-date-with-temporal)
- [14: How do you subtract time from a Temporal value?](#14-how-do-you-subtract-time-from-a-temporal-value)
- [15: Are Temporal objects mutable?](#15-are-temporal-objects-mutable)
- [16: How do you change one field of a Temporal date without changing the others?](#16-how-do-you-change-one-field-of-a-temporal-date-without-changing-the-others)
- [17: How do you compare two Temporal dates?](#17-how-do-you-compare-two-temporal-dates)
- [18: Can you use the less-than operator to compare Temporal objects?](#18-can-you-use-the-less-than-operator-to-compare-temporal-objects)
- [19: How do you check whether two Temporal values are equal?](#19-how-do-you-check-whether-two-temporal-values-are-equal)
- [20: How do you get the difference between two dates?](#20-how-do-you-get-the-difference-between-two-dates)
- [21: How do you convert a PlainDate to a string?](#21-how-do-you-convert-a-plaindate-to-a-string)
- [22: What does the Date object return for new Date('2026-12-09')?](#22-what-does-the-date-object-return-for-new-date2026-12-09)
- [23: How do you get the day of the week in Temporal?](#23-how-do-you-get-the-day-of-the-week-in-temporal)
- [24: How do you find the number of days in a month?](#24-how-do-you-find-the-number-of-days-in-a-month)
- [25: What is the difference between an instant and a zoned date-time?](#25-what-is-the-difference-between-an-instant-and-a-zoned-date-time)
- [26: How do you create a ZonedDateTime from an ISO string with a time zone?](#26-how-do-you-create-a-zoneddatetime-from-an-iso-string-with-a-time-zone)
- [27: What does withTimeZone do?](#27-what-does-withtimezone-do)
- [28: How do you convert a ZonedDateTime to a plain date and time?](#28-how-do-you-convert-a-zoneddatetime-to-a-plain-date-and-time)
- [29: How do you turn a ZonedDateTime into an Instant?](#29-how-do-you-turn-a-zoneddatetime-into-an-instant)
- [30: What is the time zone ID and why not use an offset?](#30-what-is-the-time-zone-id-and-why-not-use-an-offset)
- [31: What does the Intl.DateTimeFormat object do?](#31-what-does-the-intldatetimeformat-object-do)
- [32: How do you format a Temporal value for a locale?](#32-how-do-you-format-a-temporal-value-for-a-locale)
- [33: How do you find the user's time zone in JavaScript?](#33-how-do-you-find-the-users-time-zone-in-javascript)
- [34: What does the Temporal.Now namespace contain?](#34-what-does-the-temporalnow-namespace-contain)
- [35: How do you parse a string that is only a date?](#35-how-do-you-parse-a-string-that-is-only-a-date)
- [36: What is RFC 9557 and how does Temporal use it?](#36-what-is-rfc-9557-and-how-does-temporal-use-it)
- [37: How do you convert a legacy Date to Temporal?](#37-how-do-you-convert-a-legacy-date-to-temporal)
- [38: How do you convert a Temporal Instant back to a Date?](#38-how-do-you-convert-a-temporal-instant-back-to-a-date)
- [39: What does JSON.stringify produce for a Date object?](#39-what-does-jsonstringify-produce-for-a-date-object)
- [40: How do you add months to a date without overflowing into the next month?](#40-how-do-you-add-months-to-a-date-without-overflowing-into-the-next-month)
- [41: What is the overflow option?](#41-what-is-the-overflow-option)
- [42: How do you get the start of a day in a time zone?](#42-how-do-you-get-the-start-of-a-day-in-a-time-zone)
- [43: How do you get the length of a day in hours?](#43-how-do-you-get-the-length-of-a-day-in-hours)
- [44: What is the calendarId property?](#44-what-is-the-calendarid-property)
- [45: How do you round a Duration or a time value?](#45-how-do-you-round-a-duration-or-a-time-value)
- [46: How do you get the total number of minutes in a Duration?](#46-how-do-you-get-the-total-number-of-minutes-in-a-duration)
- [47: How do you negate a Duration?](#47-how-do-you-negate-a-duration)
- [48: How do you compare two durations?](#48-how-do-you-compare-two-durations)
- [49: What does the sign property of a Duration tell you?](#49-what-does-the-sign-property-of-a-duration-tell-you)
- [50: What is a common first mistake when moving from Date to Temporal?](#50-what-is-a-common-first-mistake-when-moving-from-date-to-temporal)

### Moderate Questions (51-100)

- [51: How do you store a timestamp in a database with Temporal?](#51-how-do-you-store-a-timestamp-in-a-database-with-temporal)
- [52: How do you store a birthday or a due date?](#52-how-do-you-store-a-birthday-or-a-due-date)
- [53: How do you store a meeting that happens at a local time in a specific city?](#53-how-do-you-store-a-meeting-that-happens-at-a-local-time-in-a-specific-city)
- [54: How do you handle a time that does not exist because of a daylight saving gap?](#54-how-do-you-handle-a-time-that-does-not-exist-because-of-a-daylight-saving-gap)
- [55: How do you handle a local time that happens twice because of a daylight saving overlap?](#55-how-do-you-handle-a-local-time-that-happens-twice-because-of-a-daylight-saving-overlap)
- [56: How do you add exactly 24 hours to a meeting that crosses a daylight saving change?](#56-how-do-you-add-exactly-24-hours-to-a-meeting-that-crosses-a-daylight-saving-change)
- [57: How do you calculate a person's age in whole years?](#57-how-do-you-calculate-a-persons-age-in-whole-years)
- [58: How do you check whether two date ranges overlap?](#58-how-do-you-check-whether-two-date-ranges-overlap)
- [59: How do you list every day in a date range?](#59-how-do-you-list-every-day-in-a-date-range)
- [60: How do you count business days between two dates?](#60-how-do-you-count-business-days-between-two-dates)
- [61: How do you get the first and last day of a month?](#61-how-do-you-get-the-first-and-last-day-of-a-month)
- [62: How do you get the ISO week number?](#62-how-do-you-get-the-iso-week-number)
- [63: How do you format a relative time such as "3 days ago"?](#63-how-do-you-format-a-relative-time-such-as-3-days-ago)
- [64: What does Intl.DateTimeFormat formatToParts do?](#64-what-does-intldatetimeformat-formattoparts-do)
- [65: How does Intl.DateTimeFormat handle time zones?](#65-how-does-intldatetimeformat-handle-time-zones)
- [66: How do you pick a time zone for a user who only has a city name?](#66-how-do-you-pick-a-time-zone-for-a-user-who-only-has-a-city-name)
- [67: How do you validate a time zone name?](#67-how-do-you-validate-a-time-zone-name)
- [68: How do you sort an array of Temporal dates?](#68-how-do-you-sort-an-array-of-temporal-dates)
- [69: How do you find the next occurrence of a yearly event?](#69-how-do-you-find-the-next-occurrence-of-a-yearly-event)
- [70: How do you get the difference between two Instants in seconds?](#70-how-do-you-get-the-difference-between-two-instants-in-seconds)
- [71: What is the difference between Instant.until and ZonedDateTime.until for days?](#71-what-is-the-difference-between-instantuntil-and-zoneddatetimeuntil-for-days)
- [72: How do you get the difference in calendar days between two ZonedDateTime values?](#72-how-do-you-get-the-difference-in-calendar-days-between-two-zoneddatetime-values)
- [73: What does Temporal.Now.plainDateISO with a time zone argument do?](#73-what-does-temporalnowplaindateiso-with-a-time-zone-argument-do)
- [74: How do you add a Duration that contains months and days?](#74-how-do-you-add-a-duration-that-contains-months-and-days)
- [75: How do you convert a PlainDate to a ZonedDateTime at a specific time?](#75-how-do-you-convert-a-plaindate-to-a-zoneddatetime-at-a-specific-time)
- [76: How do you read the value of an HTML date input?](#76-how-do-you-read-the-value-of-an-html-date-input)
- [77: How do you read and write a datetime-local input?](#77-how-do-you-read-and-write-a-datetime-local-input)
- [78: How do you use Temporal with a JSON API?](#78-how-do-you-use-temporal-with-a-json-api)
- [79: How do you parse an incoming timestamp from an API?](#79-how-do-you-parse-an-incoming-timestamp-from-an-api)
- [80: What is the difference between Instant.from and Date.parse for strings with no offset?](#80-what-is-the-difference-between-instantfrom-and-dateparse-for-strings-with-no-offset)
- [81: How do you migrate code from moment.js to Temporal?](#81-how-do-you-migrate-code-from-momentjs-to-temporal)
- [82: How do you migrate from date-fns?](#82-how-do-you-migrate-from-date-fns)
- [83: How do you migrate from Luxon?](#83-how-do-you-migrate-from-luxon)
- [84: Why do fake timers from test libraries not change Temporal.Now?](#84-why-do-fake-timers-from-test-libraries-not-change-temporalnow)
- [85: How do you test code that depends on today's date?](#85-how-do-you-test-code-that-depends-on-todays-date)
- [86: What is the polyfill package for Temporal and how do you use it?](#86-what-is-the-polyfill-package-for-temporal-and-how-do-you-use-it)
- [87: How do you check whether Temporal is available at runtime?](#87-how-do-you-check-whether-temporal-is-available-at-runtime)
- [88: What is the difference between equals and compare for ZonedDateTime?](#88-what-is-the-difference-between-equals-and-compare-for-zoneddatetime)
- [89: How do you round a ZonedDateTime to the nearest hour?](#89-how-do-you-round-a-zoneddatetime-to-the-nearest-hour)
- [90: How do you format a Temporal PlainDate for a specific locale?](#90-how-do-you-format-a-temporal-plaindate-for-a-specific-locale)
- [91: How do you get a human-readable time zone name such as "PST"?](#91-how-do-you-get-a-human-readable-time-zone-name-such-as-pst)
- [92: How do you format a time with a 24-hour clock?](#92-how-do-you-format-a-time-with-a-24-hour-clock)
- [93: What is a common mistake when storing a Temporal value in localStorage?](#93-what-is-a-common-mistake-when-storing-a-temporal-value-in-localstorage)
- [94: How do you show a countdown until an event?](#94-how-do-you-show-a-countdown-until-an-event)
- [95: How do you handle a date that the user enters without a year?](#95-how-do-you-handle-a-date-that-the-user-enters-without-a-year)
- [96: What error does Temporal throw for an invalid date string?](#96-what-error-does-temporal-throw-for-an-invalid-date-string)
- [97: How do you add a number of working hours to a ZonedDateTime?](#97-how-do-you-add-a-number-of-working-hours-to-a-zoneddatetime)
- [98: How do you convert a PlainDateTime to an Instant without knowing the zone?](#98-how-do-you-convert-a-plaindatetime-to-an-instant-without-knowing-the-zone)
- [99: How do you compare the wall clock times of two zones?](#99-how-do-you-compare-the-wall-clock-times-of-two-zones)
- [100: What is the biggest risk when migrating a large codebase to Temporal?](#100-what-is-the-biggest-risk-when-migrating-a-large-codebase-to-temporal)

### Advanced Questions (101-150)

- [101: How does Temporal store an Instant internally?](#101-how-does-temporal-store-an-instant-internally)
- [102: What is the range of Temporal.Instant?](#102-what-is-the-range-of-temporalinstant)
- [103: How does a ZonedDateTime turn into a wall clock time?](#103-how-does-a-zoneddatetime-turn-into-a-wall-clock-time)
- [104: Why can a past local time show a different offset than you expect?](#104-why-can-a-past-local-time-show-a-different-offset-than-you-expect)
- [105: How do you check which time zone database version a runtime uses?](#105-how-do-you-check-which-time-zone-database-version-a-runtime-uses)
- [106: How does ZonedDateTime.add with days differ from add with hours?](#106-how-does-zoneddatetimeadd-with-days-differ-from-add-with-hours)
- [107: What does relativeTo do in Duration.round and Duration.total?](#107-what-does-relativeto-do-in-durationround-and-durationtotal)
- [108: How does Temporal balance a Duration?](#108-how-does-temporal-balance-a-duration)
- [109: What happens when a Duration has mixed signs?](#109-what-happens-when-a-duration-has-mixed-signs)
- [110: How does Temporal handle leap seconds?](#110-how-does-temporal-handle-leap-seconds)
- [111: How should you cache Intl.DateTimeFormat objects?](#111-how-should-you-cache-intldatetimeformat-objects)
- [112: Can you use structuredClone or postMessage with Temporal objects?](#112-can-you-use-structuredclone-or-postmessage-with-temporal-objects)
- [113: How do you design a schema for recurring events?](#113-how-do-you-design-a-schema-for-recurring-events)
- [114: How do you generate the next ten occurrences of a weekly meeting in a time zone?](#114-how-do-you-generate-the-next-ten-occurrences-of-a-weekly-meeting-in-a-time-zone)
- [115: What is the risk of scheduling a job with setTimeout across a daylight saving change?](#115-what-is-the-risk-of-scheduling-a-job-with-settimeout-across-a-daylight-saving-change)
- [116: How do you avoid running a daily job twice during a daylight saving overlap?](#116-how-do-you-avoid-running-a-daily-job-twice-during-a-daylight-saving-overlap)
- [117: What is the difference between a monotonic clock and Temporal.Now?](#117-what-is-the-difference-between-a-monotonic-clock-and-temporalnow)
- [118: How do you measure how long an operation took with Temporal?](#118-how-do-you-measure-how-long-an-operation-took-with-temporal)
- [119: What does the Temporal.Now.timeZoneId function depend on?](#119-what-does-the-temporalnowtimezoneid-function-depend-on)
- [120: How do you use a non-ISO calendar, such as the Japanese calendar?](#120-how-do-you-use-a-non-iso-calendar-such-as-the-japanese-calendar)
- [121: How do you compare a PlainDate from one calendar with one from another?](#121-how-do-you-compare-a-plaindate-from-one-calendar-with-one-from-another)
- [122: How do you handle a time zone that has no daylight saving time, but a rule change in the past?](#122-how-do-you-handle-a-time-zone-that-has-no-daylight-saving-time-but-a-rule-change-in-the-past)
- [123: What is the cost of a ZonedDateTime compared with an Instant?](#123-what-is-the-cost-of-a-zoneddatetime-compared-with-an-instant)
- [124: How do you design an API that accepts both a local time and an exact moment?](#124-how-do-you-design-an-api-that-accepts-both-a-local-time-and-an-exact-moment)
- [125: How do you prevent a user from entering a date that gives the wrong day after time zone conversion?](#125-how-do-you-prevent-a-user-from-entering-a-date-that-gives-the-wrong-day-after-time-zone-conversion)
- [126: How do you store a Temporal Instant in PostgreSQL?](#126-how-do-you-store-a-temporal-instant-in-postgresql)
- [127: What goes wrong when you store a ZonedDateTime in a MySQL DATETIME column?](#127-what-goes-wrong-when-you-store-a-zoneddatetime-in-a-mysql-datetime-column)
- [128: How does MongoDB store dates, and how does that affect Temporal values?](#128-how-does-mongodb-store-dates-and-how-does-that-affect-temporal-values)
- [129: How do you handle a database driver that returns Date objects for timestamps?](#129-how-do-you-handle-a-database-driver-that-returns-date-objects-for-timestamps)
- [130: How do you put a timestamp into a JWT expiry claim?](#130-how-do-you-put-a-timestamp-into-a-jwt-expiry-claim)
- [131: How do you build a rate limit window with Temporal?](#131-how-do-you-build-a-rate-limit-window-with-temporal)
- [132: How do you handle a subscription that renews on the 31st of each month?](#132-how-do-you-handle-a-subscription-that-renews-on-the-31st-of-each-month)
- [133: How do you show a date range in a locale-aware way?](#133-how-do-you-show-a-date-range-in-a-locale-aware-way)
- [134: How do you model a flight schedule that departs in one zone and arrives in another?](#134-how-do-you-model-a-flight-schedule-that-departs-in-one-zone-and-arrives-in-another)
- [135: What is an ISO week-year bug and how does Temporal avoid it?](#135-what-is-an-iso-week-year-bug-and-how-does-temporal-avoid-it)
- [136: How do you test a timezone-sensitive function across many zones?](#136-how-do-you-test-a-timezone-sensitive-function-across-many-zones)
- [137: What is the performance cost of the polyfill compared with native Temporal?](#137-what-is-the-performance-cost-of-the-polyfill-compared-with-native-temporal)
- [138: How do you avoid shipping the polyfill to browsers that already support Temporal?](#138-how-do-you-avoid-shipping-the-polyfill-to-browsers-that-already-support-temporal)
- [139: How do you make a date-based feature flag roll out at a specific local time in each user's zone?](#139-how-do-you-make-a-date-based-feature-flag-roll-out-at-a-specific-local-time-in-each-users-zone)
- [140: What is a common security concern with user-supplied date strings?](#140-what-is-a-common-security-concern-with-user-supplied-date-strings)
- [141: How do you prevent a daily report from skipping or doubling a day when the time zone changes?](#141-how-do-you-prevent-a-daily-report-from-skipping-or-doubling-a-day-when-the-time-zone-changes)
- [142: How do you show "last updated 2 hours ago" for a value stored as an Instant?](#142-how-do-you-show-last-updated-2-hours-ago-for-a-value-stored-as-an-instant)
- [143: What should you check when you change how the app stores dates in production?](#143-what-should-you-check-when-you-change-how-the-app-stores-dates-in-production)
- [144: How do you handle dates that were stored in local time without a zone?](#144-how-do-you-handle-dates-that-were-stored-in-local-time-without-a-zone)
- [145: Why does Temporal not offer a "now" type with a zone of the machine stored in the value?](#145-why-does-temporal-not-offer-a-now-type-with-a-zone-of-the-machine-stored-in-the-value)
- [146: How do you compare the performance of Date and Temporal for sorting a large list?](#146-how-do-you-compare-the-performance-of-date-and-temporal-for-sorting-a-large-list)
- [147: How do you design a time-slot picker for a booking system across zones?](#147-how-do-you-design-a-time-slot-picker-for-a-booking-system-across-zones)
- [148: How do you avoid a race where two servers compute "today" differently?](#148-how-do-you-avoid-a-race-where-two-servers-compute-today-differently)
- [149: How do you handle an event that spans midnight in a fixed-zone calendar?](#149-how-do-you-handle-an-event-that-spans-midnight-in-a-fixed-zone-calendar)
- [150: How do you decide between Temporal, the Date object and a library such as date-fns for a new project?](#150-how-do-you-decide-between-temporal-the-date-object-and-a-library-such-as-date-fns-for-a-new-project)

---

# Easy Questions (1-50)

## 1: What is wrong with the legacy Date object?

The `Date` object has several long-standing problems. Months are zero-based, so January is `0`. It only supports one time zone (the local zone of the machine) plus UTC. It mixes date-only and date-time values in confusing ways. And it is mutable, so methods like `setDate` change the object in place. Temporal was designed to fix these issues.

## 2: What is the Temporal API?

Temporal is a built-in JavaScript API for working with dates, times, time zones and durations. It replaces most uses of `Date`. It reached TC39 Stage 4 in March 2026, which means the spec is finished and it is expected in an upcoming ECMAScript edition. It is exposed as a global object called `Temporal`.

## 3: Is Temporal available in all browsers and runtimes?

Not yet everywhere. Firefox and Chromium-based browsers ship Temporal, and Node.js 26 includes it. Safari support is partial at the time of writing. For code that must run in older runtimes, use a polyfill such as `@js-temporal/polyfill`. Check the current support tables before you rely on it in production.

## 4: How do you get the current date and time in Temporal?

Use the `Temporal.Now` namespace. For example, `Temporal.Now.instant()` returns the current moment as an exact point in time, and `Temporal.Now.zonedDateTimeISO()` returns it in the system time zone.

```js
const now = Temporal.Now.instant();
console.log(now.toString()); // for example 2026-12-09T10:15:30.123456789Z

const local = Temporal.Now.zonedDateTimeISO();
console.log(local.timeZoneId); // for example Europe/Berlin
```

## 5: What is Temporal.Instant?

`Temporal.Instant` is an exact point on the global timeline, counted in nanoseconds from the Unix epoch. It has no calendar and no time zone. It is the best type to store as a timestamp, log or send between systems.

```js
const instant = Temporal.Instant.from("2026-12-09T12:00:00Z");
console.log(instant.epochMilliseconds);
```

## 6: What is Temporal.ZonedDateTime?

`Temporal.ZonedDateTime` is a date and time that includes a time zone and a calendar. It is the only Temporal type that knows about time zones, so it is the right choice when you need to show local times or handle daylight saving time.

```js
const meeting = Temporal.ZonedDateTime.from({
  timeZone: "America/New_York",
  year: 2026,
  month: 12,
  day: 9,
  hour: 14,
  minute: 30,
});
console.log(meeting.toString()); // 2026-12-09T14:30:00-05:00[America/New_York]
```

## 7: What is Temporal.PlainDate?

`Temporal.PlainDate` is a calendar date with no time and no time zone, such as a birthday or a holiday. Use it when the time of day does not matter.

```js
const birthday = Temporal.PlainDate.from("1990-07-14");
console.log(birthday.year, birthday.month, birthday.day); // 1990 7 14
```

## 8: What is Temporal.PlainTime?

`Temporal.PlainTime` is a wall clock time with no date and no time zone, such as "opens at 09:00". It is useful for schedules that repeat every day.

```js
const opening = Temporal.PlainTime.from("09:00");
console.log(opening.hour, opening.minute); // 9 0
```

## 9: What is Temporal.PlainDateTime?

`Temporal.PlainDateTime` combines a `PlainDate` and a `PlainTime` without a time zone. It fits values such as "a dentist appointment on 2026-12-09 at 15:00" where the zone is known from context but not stored.

```js
const appointment = Temporal.PlainDateTime.from("2026-12-09T15:00");
console.log(appointment.toString()); // 2026-12-09T15:00:00
```

## 10: What is Temporal.PlainYearMonth?

`Temporal.PlainYearMonth` stores a year and a month and nothing else. A typical use is a credit card expiry date or a monthly billing period.

```js
const expiry = Temporal.PlainYearMonth.from("2028-11");
console.log(expiry.year, expiry.month); // 2028 11
```

## 11: What is Temporal.PlainMonthDay?

`Temporal.PlainMonthDay` stores a month and a day without a year. It suits recurring events such as a company holiday that falls on the same date each year.

```js
const newYear = Temporal.PlainMonthDay.from("01-01");
console.log(newYear.monthCode, newYear.day); // M01 1
```

## 12: What is Temporal.Duration?

`Temporal.Duration` represents an amount of time, such as "2 hours and 30 minutes" or "3 months". It is not tied to a fixed start point, so you can add it to a date or time later.

```js
const d = Temporal.Duration.from({ hours: 2, minutes: 30 });
console.log(d.toString()); // PT2H30M
```

## 13: How do you add days to a date with Temporal?

Call `add` with a duration-like object. Temporal does the calendar math for you, including month and leap year rules.

```js
const date = Temporal.PlainDate.from("2026-12-25");
console.log(date.add({ days: 10 }).toString()); // 2027-01-04
```

## 14: How do you subtract time from a Temporal value?

Use `subtract` with a duration-like object. It returns a new value and does not change the original.

```js
const start = Temporal.PlainDate.from("2026-03-01");
console.log(start.subtract({ days: 1 }).toString()); // 2026-02-28
```

## 15: Are Temporal objects mutable?

No. Temporal objects are immutable. Methods such as `add`, `with` and `round` return a new object. This removes a common source of bugs with `Date`, where `setDate` changes the original object.

## 16: How do you change one field of a Temporal date without changing the others?

Use `with`. It returns a copy with the fields you pass changed.

```js
const d = Temporal.PlainDate.from("2026-12-09");
console.log(d.with({ day: 1 }).toString()); // 2026-12-01
```

## 17: How do you compare two Temporal dates?

Use the static `compare` method on the same type. It returns `-1`, `0` or `1`, which makes it easy to use with `Array.prototype.sort`.

```js
const a = Temporal.PlainDate.from("2026-05-01");
const b = Temporal.PlainDate.from("2026-03-15");
console.log(Temporal.PlainDate.compare(a, b)); // 1
```

## 18: Can you use the less-than operator to compare Temporal objects?

No. The `<` and `>` operators call `valueOf`, and Temporal objects throw a `TypeError` from `valueOf` to prevent accidental comparisons. Use `compare` or the `equals` method instead.

## 19: How do you check whether two Temporal values are equal?

Use `equals`. Note that two `ZonedDateTime` values are equal only if they have the same instant, the same time zone and the same calendar.

```js
const a = Temporal.PlainDate.from("2026-12-09");
const b = Temporal.PlainDate.from("2026-12-09");
console.log(a.equals(b)); // true
```

## 20: How do you get the difference between two dates?

Call `until` on the earlier value, or `since` on the later one. Pass `largestUnit` to control the result.

```js
const start = Temporal.PlainDate.from("2026-01-10");
const end = Temporal.PlainDate.from("2026-12-09");
console.log(start.until(end, { largestUnit: "months" }).toString()); // P10M29D
```

## 21: How do you convert a PlainDate to a string?

Call `toString`, which gives the ISO 8601 form such as `2026-12-09`. Calling `JSON.stringify` on a Temporal value also uses `toString`, so the result is a readable string.

## 22: What does the Date object return for new Date('2026-12-09')?

It returns midnight UTC for that date. A date-only ISO string is parsed as UTC, but a date-time string with no offset is parsed as local time. This difference causes off-by-one-day bugs in many apps. Temporal avoids the problem because `PlainDate` has no time at all.

## 23: How do you get the day of the week in Temporal?

Use the `dayOfWeek` property. It returns a number from 1 (Monday) to 7 (Sunday), following the ISO standard.

```js
const d = Temporal.PlainDate.from("2026-12-09");
console.log(d.dayOfWeek); // 3 (Wednesday)
```

## 24: How do you find the number of days in a month?

Use the `daysInMonth` property of a `PlainDate`. It handles leap years for you.

```js
console.log(Temporal.PlainDate.from("2028-02-10").daysInMonth); // 29
```

## 25: What is the difference between an instant and a zoned date-time?

An instant is one moment on the global timeline with no local context. A zoned date-time is the same moment shown with a time zone and a calendar, so it has a local wall clock time. You can convert between them with `toZonedDateTimeISO` and `toInstant`.

```js
const instant = Temporal.Instant.from("2026-12-09T12:00:00Z");
console.log(instant.toZonedDateTimeISO("Asia/Tokyo").toString());
// 2026-12-09T21:00:00+09:00[Asia/Tokyo]
```

## 26: How do you create a ZonedDateTime from an ISO string with a time zone?

Pass the string with the zone name in square brackets at the end. The offset in front is the offset at that moment, and the bracketed name tells Temporal which zone rules to use.

```js
const zdt = Temporal.ZonedDateTime.from(
  "2026-07-01T09:00:00+02:00[Europe/Paris]",
);
console.log(zdt.timeZoneId); // Europe/Paris
console.log(zdt.hour); // 9
```

## 27: What does withTimeZone do?

`withTimeZone` returns the same instant shown in another time zone. The moment in time stays the same, and only the wall clock time changes.

```js
const london = Temporal.ZonedDateTime.from(
  "2026-12-09T12:00:00[Europe/London]",
);
const tokyo = london.withTimeZone("Asia/Tokyo");
console.log(tokyo.toPlainTime().toString()); // 21:00:00
```

## 28: How do you convert a ZonedDateTime to a plain date and time?

Call `toPlainDate` for the date part and `toPlainTime` for the time part. You can also call `toPlainDateTime` to get both at once. The result has no time zone.

```js
const zdt = Temporal.ZonedDateTime.from("2026-12-09T08:45:00[America/Chicago]");
console.log(zdt.toPlainDate().toString()); // 2026-12-09
console.log(zdt.toPlainTime().toString()); // 08:45:00
```

## 29: How do you turn a ZonedDateTime into an Instant?

Use `toInstant`. The result is the same moment on the global timeline, with the zone information removed.

```js
const zdt = Temporal.ZonedDateTime.from("2026-12-09T08:45:00[America/Chicago]");
console.log(zdt.toInstant().toString()); // 2026-12-09T14:45:00Z
```

## 30: What is the time zone ID and why not use an offset?

A time zone ID is a name from the IANA database, such as `Europe/Berlin`. An offset like `+01:00` is fixed and does not change with daylight saving time. Store the ID when you need correct future local times. Store an instant when you need an exact moment.

## 31: What does the Intl.DateTimeFormat object do?

`Intl.DateTimeFormat` formats dates and times for a locale and a set of options. It works with `Date`, and it can also format Temporal values through `toLocaleString` in current runtimes.

```js
const fmt = new Intl.DateTimeFormat("en-GB", {
  dateStyle: "full",
  timeZone: "Europe/London",
});
console.log(fmt.format(new Date("2026-12-09T12:00:00Z")));
// Wednesday 9 December 2026
```

## 32: How do you format a Temporal value for a locale?

Call `toLocaleString` with a locale, and pass options if you need them. The time zone shown is the one stored in the value.

```js
const zdt = Temporal.ZonedDateTime.from("2026-12-09T14:30:00[Europe/Berlin]");
console.log(
  zdt.toLocaleString("de-DE", { dateStyle: "medium", timeStyle: "short" }),
);
// 09.12.2026, 14:30
```

## 33: How do you find the user's time zone in JavaScript?

Ask `Intl.DateTimeFormat`. Its `resolvedOptions().timeZone` property holds the IANA name of the zone the runtime uses by default. `Temporal.Now.timeZoneId()` returns the same value.

```js
console.log(Intl.DateTimeFormat().resolvedOptions().timeZone); // for example Europe/Berlin
console.log(Temporal.Now.timeZoneId());
```

## 34: What does the Temporal.Now namespace contain?

It has functions that read the current time. Examples are `instant()`, `plainDateISO()`, `plainDateTimeISO()`, `plainTimeISO()`, `zonedDateTimeISO()` and `timeZoneId()`. Each one reads the system clock and returns a value of the matching type.

## 35: How do you parse a string that is only a date?

Use `Temporal.PlainDate.from` with an ISO string. This avoids the UTC versus local confusion that comes with `new Date('2026-12-09')`.

```js
const d = Temporal.PlainDate.from("2026-12-09");
console.log(d.toString()); // 2026-12-09
```

## 36: What is RFC 9557 and how does Temporal use it?

RFC 9557 extends ISO 8601 by adding an optional time zone name and calendar in square brackets, for example `2026-12-09T14:30:00+01:00[Europe/Berlin][u-ca=gregory]`. Temporal uses this format in `toString` and `from`, so a value can carry its zone and calendar in one string.

## 37: How do you convert a legacy Date to Temporal?

Use `Temporal.Instant.fromEpochMilliseconds(date.getTime())` to get the exact moment. Then convert that instant to a zoned date-time with the zone you need.

```js
const legacy = new Date("2026-12-09T12:00:00Z");
const instant = Temporal.Instant.fromEpochMilliseconds(legacy.getTime());
console.log(instant.toString()); // 2026-12-09T12:00:00Z
```

## 38: How do you convert a Temporal Instant back to a Date?

Use `new Date(instant.epochMilliseconds)`. The conversion drops anything finer than a millisecond, so check that this is acceptable for your data.

```js
const instant = Temporal.Instant.from("2026-12-09T12:00:00Z");
const date = new Date(instant.epochMilliseconds);
console.log(date.toISOString()); // 2026-12-09T12:00:00.000Z
```

## 39: What does JSON.stringify produce for a Date object?

For a `Date`, `JSON.stringify` calls `toJSON`, which returns the UTC ISO string such as `2026-12-09T12:00:00.000Z`. Temporal types also have a `toJSON` method, which returns their ISO string.

## 40: How do you add months to a date without overflowing into the next month?

Temporal clamps the day when the target month is shorter. For example, adding one month to January 31 gives February 28 or 29, not March 3. This is the behavior you usually want for billing and subscriptions.

```js
const d = Temporal.PlainDate.from("2027-01-31");
console.log(d.add({ months: 1 }).toString()); // 2027-02-28
```

## 41: What is the overflow option?

The `overflow` option controls what happens when a field is out of range. `constrain` (the default for `from` and `with`) clamps the value, for example turning month 13 into 12 in some cases. `reject` throws a `RangeError` instead. Use `reject` when invalid input should fail loudly.

```js
try {
  Temporal.PlainDate.from(
    { year: 2026, month: 2, day: 30 },
    { overflow: "reject" },
  );
} catch (err) {
  console.log(err.name); // RangeError
}
```

## 42: How do you get the start of a day in a time zone?

Call `startOfDay` on a `ZonedDateTime`. It returns the first valid instant of that calendar day. In zones with daylight saving time changes at midnight, the first valid time may not be `00:00`.

```js
const zdt = Temporal.ZonedDateTime.from("2026-12-09T15:20:00[Europe/Madrid]");
console.log(zdt.startOfDay().toString());
```

## 43: How do you get the length of a day in hours?

Use the `hoursInDay` property of a `ZonedDateTime`. Most days have 24 hours, but the day when clocks change has 23 or 25.

```js
const spring = Temporal.ZonedDateTime.from(
  "2026-03-29T12:00:00[Europe/Berlin]",
);
console.log(spring.hoursInDay); // 23
```

## 44: What is the calendarId property?

Every `PlainDate`, `ZonedDateTime` and similar type has a calendar. The `calendarId` property returns its name, and most code uses `iso8601`. Other supported calendars include `japanese`, `hebrew` and `islamic`.

```js
const d = Temporal.PlainDate.from("2026-12-09");
console.log(d.calendarId); // iso8601
```

## 45: How do you round a Duration or a time value?

Use `round` with `smallestUnit` and, when needed, `roundingMode`. Temporal supports modes such as `halfExpand`, `floor` and `ceil`.

```js
const t = Temporal.PlainTime.from("10:37:45");
console.log(
  t.round({ smallestUnit: "minute", roundingMode: "floor" }).toString(),
); // 10:37:00
```

## 46: How do you get the total number of minutes in a Duration?

Call `total` with a unit. Use `total` when you need a fractional result, because `hours` and `minutes` only return the parts of the duration.

```js
const d = Temporal.Duration.from({ hours: 1, minutes: 30 });
console.log(d.total({ unit: "minutes" })); // 90
```

## 47: How do you negate a Duration?

Call `negated`. It returns a new duration with every field reversed in sign. You can also call `abs` to get the positive version.

```js
const d = Temporal.Duration.from({ days: 3 });
console.log(d.negated().toString()); // -P3D
```

## 48: How do you compare two durations?

You cannot compare durations with `Temporal.Duration.compare` unless they are relative to a starting date. Pass a `relativeTo` option so Temporal can resolve month and day lengths.

```js
const a = Temporal.Duration.from({ days: 30 });
const b = Temporal.Duration.from({ months: 1 });
const start = Temporal.PlainDate.from("2026-02-01");
console.log(Temporal.Duration.compare(a, b, { relativeTo: start })); // 1
```

Here February 2026 has 28 days, so one month is shorter than 30 days and the result is `1`.

## 49: What does the sign property of a Duration tell you?

`sign` returns `1` for a positive duration, `-1` for a negative one and `0` for a zero duration. The `blank` property is `true` when the duration is zero.

## 50: What is a common first mistake when moving from Date to Temporal?

Calling `new Date()` or `Date.now()` and then passing the result to Temporal as if it were a Temporal value. Convert the value with `Temporal.Instant.fromEpochMilliseconds`, or use `Temporal.Now` to read the clock directly. Another common mistake is treating a `PlainDate` as if it had a time zone, so convert to a `ZonedDateTime` first when you need a moment.

# Moderate Questions (51-100)

## 51: How do you store a timestamp in a database with Temporal?

Store the `Instant` as an exact UTC value. In a database column of type timestamp with time zone, or as an ISO string ending in `Z`, the stored value is unambiguous. Convert it to a `ZonedDateTime` only when you show it to a user, using the user's time zone.

```js
const instant = Temporal.Now.instant();
const toStore = instant.toString(); // 2026-12-09T10:15:30.123456789Z
```

## 52: How do you store a birthday or a due date?

Store a `PlainDate` as a date-only value, such as the SQL `DATE` type. These values have no time zone, so a due date of 2026-12-09 stays 2026-12-09 for every user in the world.

## 53: How do you store a meeting that happens at a local time in a specific city?

Store the wall clock time, the date and the time zone ID as separate fields, or store the RFC 9557 string that combines them. Storing only an offset breaks when daylight saving time changes. Rebuild the `ZonedDateTime` from the stored fields when you read it back.

```js
const meeting = Temporal.ZonedDateTime.from(
  "2027-03-15T09:00:00[Europe/London]",
);
const stored = meeting.toString(); // 2027-03-15T09:00:00+00:00[Europe/London]
```

## 54: How do you handle a time that does not exist because of a daylight saving gap?

When clocks jump forward, some local times never happen. `ZonedDateTime.from` with the default `compatible` disambiguation moves the time forward by the size of the gap. You can use `reject` to throw an error instead.

```js
// In Europe/Berlin, 02:30 on 2026-03-29 does not exist.
const shifted =
  Temporal.PlainDateTime.from("2026-03-29T02:30").toZonedDateTime(
    "Europe/Berlin",
  ); // 03:30 local time
console.log(shifted.toString());
```

## 55: How do you handle a local time that happens twice because of a daylight saving overlap?

When clocks go back, some local times happen twice. The `disambiguation` option picks one. `earlier` returns the first occurrence and `later` returns the second. `compatible` (the default) follows the behavior of legacy `Date`, which picks the earlier one.

```js
const pdt = Temporal.PlainDateTime.from("2026-10-25T01:30");
console.log(
  pdt.toZonedDateTime("Europe/Berlin", { disambiguation: "earlier" }).offset,
); // +02:00
console.log(
  pdt.toZonedDateTime("Europe/Berlin", { disambiguation: "later" }).offset,
); // +01:00
```

## 56: How do you add exactly 24 hours to a meeting that crosses a daylight saving change?

Adding `{ days: 1 }` keeps the wall clock time, so the result can be 23 or 25 hours later. Adding `{ hours: 24 }` adds exact elapsed time. Choose the one that matches what you mean.

```js
const start = Temporal.ZonedDateTime.from("2026-03-28T09:00:00[Europe/Berlin]");
console.log(start.add({ days: 1 }).toString()); // 2026-03-29T09:00:00+02:00[Europe/Berlin]
console.log(start.add({ hours: 24 }).toString()); // 2026-03-29T10:00:00+02:00[Europe/Berlin]
```

## 57: How do you calculate a person's age in whole years?

Use `until` on a `PlainDate` with `largestUnit: 'years'` and read the `years` field. Temporal handles leap days and month lengths correctly.

```js
const birth = Temporal.PlainDate.from("1990-07-14");
const today = Temporal.Now.plainDateISO("UTC");
console.log(birth.until(today, { largestUnit: "years" }).years);
```

## 58: How do you check whether two date ranges overlap?

Convert both ranges to `Instant` values or to `PlainDate` values that you can compare. A range overlaps another when each starts before the other ends. Use `Temporal.PlainDate.compare` for dates or `Temporal.Instant.compare` for exact times.

```js
function overlaps(aStart, aEnd, bStart, bEnd) {
  return (
    Temporal.PlainDate.compare(aStart, bEnd) <= 0 &&
    Temporal.PlainDate.compare(bStart, aEnd) <= 0
  );
}
```

## 59: How do you list every day in a date range?

Start from the first `PlainDate` and call `add({ days: 1 })` in a loop until you pass the end. Use `compare` to decide when to stop. Avoid `Date` arithmetic here, because adding 86400000 milliseconds breaks around daylight saving changes when you work in local time.

```js
function* daysBetween(start, end) {
  let current = start;
  while (Temporal.PlainDate.compare(current, end) <= 0) {
    yield current;
    current = current.add({ days: 1 });
  }
}

for (const day of daysBetween(
  Temporal.PlainDate.from("2026-12-30"),
  Temporal.PlainDate.from("2027-01-02"),
)) {
  console.log(day.toString());
}
```

## 60: How do you count business days between two dates?

Loop over the days and skip Saturdays and Sundays using `dayOfWeek`. Remember that `dayOfWeek` returns 6 for Saturday and 7 for Sunday. Public holidays need a separate list of `PlainDate` values.

```js
function businessDays(start, end) {
  let count = 0;
  for (
    let d = start;
    Temporal.PlainDate.compare(d, end) < 0;
    d = d.add({ days: 1 })
  ) {
    if (d.dayOfWeek < 6) count++;
  }
  return count;
}

console.log(
  businessDays(
    Temporal.PlainDate.from("2026-12-07"),
    Temporal.PlainDate.from("2026-12-14"),
  ),
); // 5
```

## 61: How do you get the first and last day of a month?

Convert the `PlainYearMonth` to a date, or use `with` on a `PlainDate`. The `daysInMonth` property gives the last day number.

```js
const ym = Temporal.PlainYearMonth.from("2026-02");
const first = ym.toPlainDate({ day: 1 });
const last = ym.toPlainDate({ day: ym.daysInMonth });
console.log(first.toString(), last.toString()); // 2026-02-01 2026-02-28
```

## 62: How do you get the ISO week number?

Use `weekOfYear` and `yearOfWeek` on a `PlainDate`. The year of a week can differ from the calendar year near January 1, so use `yearOfWeek` when you need the week's year.

```js
const d = Temporal.PlainDate.from("2027-01-01");
console.log(d.weekOfYear, d.yearOfWeek); // 53 2026
```

## 63: How do you format a relative time such as "3 days ago"?

Use `Intl.RelativeTimeFormat`. Pass a negative number for the past and a unit. Compute the difference with `until` first.

```js
const rtf = new Intl.RelativeTimeFormat("en", { numeric: "auto" });
const today = Temporal.PlainDate.from("2026-12-09");
const past = Temporal.PlainDate.from("2026-12-06");
const diff = past.until(today, { largestUnit: "days" }).days;
console.log(rtf.format(-diff, "day")); // 3 days ago
```

## 64: What does Intl.DateTimeFormat formatToParts do?

It splits the formatted output into typed parts, such as `day`, `month`, `literal` and `year`. Use it when you need to style or reorder part of a date, because the parts are safer to work with than string splitting.

```js
const fmt = new Intl.DateTimeFormat("en-US", {
  dateStyle: "medium",
  timeZone: "UTC",
});
console.log(fmt.formatToParts(new Date("2026-12-09T00:00:00Z")));
```

## 65: How does Intl.DateTimeFormat handle time zones?

Pass a `timeZone` option with an IANA name. Without it, the runtime uses its default zone. Always set the zone when formatting on a server, because the server's zone is not the user's zone.

```js
const fmt = new Intl.DateTimeFormat("en-US", {
  timeStyle: "short",
  timeZone: "Asia/Kolkata",
});
console.log(fmt.format(new Date("2026-12-09T12:00:00Z"))); // 5:30 PM
```

## 66: How do you pick a time zone for a user who only has a city name?

Look up the IANA zone ID from a mapping your app provides, or from a geocoding service that returns zone data. Validate the value with `Temporal.ZonedDateTime` or `Intl.DateTimeFormat` before storing it, because an invalid zone name throws a `RangeError`.

## 67: How do you validate a time zone name?

Try to use it. Creating a `ZonedDateTime` or an `Intl.DateTimeFormat` with the name throws a `RangeError` if the name is not known. Wrap the call in `try`/`catch`.

```js
function isValidTimeZone(name) {
  try {
    Temporal.Now.zonedDateTimeISO(name);
    return true;
  } catch {
    return false;
  }
}

console.log(isValidTimeZone("Europe/Berlin")); // true
console.log(isValidTimeZone("Mars/Olympus")); // false
```

## 68: How do you sort an array of Temporal dates?

Pass `Temporal.PlainDate.compare` (or the matching `compare` method) as the comparator to `Array.prototype.sort`. Sorting with the default comparator converts values to strings and gives wrong results for some values.

```js
const dates = [
  Temporal.PlainDate.from("2026-12-09"),
  Temporal.PlainDate.from("2025-01-03"),
  Temporal.PlainDate.from("2026-02-14"),
];
dates.sort(Temporal.PlainDate.compare);
console.log(dates.map(String)); // ['2025-01-03', '2026-02-14', '2026-12-09']
```

## 69: How do you find the next occurrence of a yearly event?

Create a `PlainMonthDay` for the event and combine it with the current year. If the date already passed this year, move to the next year.

```js
function nextOccurrence(monthDay, today) {
  const thisYear = monthDay.toPlainDate({ year: today.year });
  return Temporal.PlainDate.compare(thisYear, today) >= 0
    ? thisYear
    : monthDay.toPlainDate({ year: today.year + 1 });
}

const newYear = Temporal.PlainMonthDay.from("01-01");
console.log(
  nextOccurrence(newYear, Temporal.PlainDate.from("2026-12-09")).toString(),
);
// 2027-01-01
```

## 70: How do you get the difference between two Instants in seconds?

Use `until` with `largestUnit` set to `seconds`, or read `epochMilliseconds` and divide. `until` on an `Instant` returns a `Duration`, and `total` turns it into a number.

```js
const a = Temporal.Instant.from("2026-12-09T10:00:00Z");
const b = Temporal.Instant.from("2026-12-09T10:02:30Z");
console.log(a.until(b).total({ unit: "seconds" })); // 150
```

## 71: What is the difference between Instant.until and ZonedDateTime.until for days?

`Instant` has no calendar, so it can only count exact time in hours or smaller units. A `ZonedDateTime` counts days by calendar, so a day that is 23 hours long still counts as one day. Use `ZonedDateTime` when you need calendar days.

## 72: How do you get the difference in calendar days between two ZonedDateTime values?

Use `until` on the `ZonedDateTime` with `largestUnit: 'days'`. The result follows the wall clock, so it can differ from the exact hour count across daylight saving changes.

```js
const a = Temporal.ZonedDateTime.from("2026-03-28T08:00:00[Europe/Berlin]");
const b = Temporal.ZonedDateTime.from("2026-03-30T08:00:00[Europe/Berlin]");
console.log(a.until(b, { largestUnit: "days" }).days); // 2
```

## 73: What does Temporal.Now.plainDateISO with a time zone argument do?

It returns today's date in the time zone you pass, instead of the system zone. Use it on servers to get "today" for a given user or region.

```js
const todayInTokyo = Temporal.Now.plainDateISO("Asia/Tokyo");
console.log(todayInTokyo.toString());
```

## 74: How do you add a Duration that contains months and days?

Call `add` on a `PlainDate`. Temporal adds months first and then days, and it clamps the day when the month is shorter. Keep the order in mind when the result matters.

```js
const d = Temporal.PlainDate.from("2026-01-31");
console.log(d.add({ months: 1, days: 1 }).toString()); // 2026-03-01
```

## 75: How do you convert a PlainDate to a ZonedDateTime at a specific time?

Call `toZonedDateTime` with an object that holds the time zone and a `plainTime`. Without `plainTime`, Temporal uses the start of the day.

```js
const d = Temporal.PlainDate.from("2026-12-09");
const zdt = d.toZonedDateTime({
  timeZone: "Europe/Paris",
  plainTime: Temporal.PlainTime.from("18:00"),
});
console.log(zdt.toString()); // 2026-12-09T18:00:00+01:00[Europe/Paris]
```

## 76: How do you read the value of an HTML date input?

An `input type="date"` gives a string such as `2026-12-09`, which is a `PlainDate`. Parse it with `Temporal.PlainDate.from`. Do not pass it to `new Date`, because that adds a time zone shift.

```js
const input = document.querySelector('input[type="date"]');
const dueDate = Temporal.PlainDate.from(input.value); // throws if the value is empty
```

## 77: How do you read and write a datetime-local input?

A `datetime-local` input gives a string with no zone, such as `2026-12-09T14:30`. Parse it as a `PlainDateTime`. Then turn it into a `ZonedDateTime` in the zone the user picked, or the zone of the event.

```js
const input = document.querySelector('input[type="datetime-local"]');
const local = Temporal.PlainDateTime.from(input.value);
const eventTime = local.toZonedDateTime("Europe/Berlin");
```

## 78: How do you use Temporal with a JSON API?

Send ISO strings. Use an `Instant` string (ending in `Z`) for moments, a date-only string for `PlainDate` values, and the RFC 9557 form when the zone matters. Document the format in your API contract so clients know which type each field has.

```js
const payload = {
  createdAt: Temporal.Now.instant().toString(),
  dueOn: Temporal.PlainDate.from("2027-01-15").toString(),
  startsAt: Temporal.ZonedDateTime.from(
    "2027-01-15T09:00[Europe/Paris]",
  ).toString(),
};
console.log(JSON.stringify(payload));
```

## 79: How do you parse an incoming timestamp from an API?

Use `Temporal.Instant.from` for strings with an offset or `Z`. Use `Temporal.ZonedDateTime.from` when the string also includes a bracketed zone name. Keep the parsed value as a Temporal object for the rest of your code.

```js
const instant = Temporal.Instant.from("2026-12-09T10:15:30Z");
const zdt = Temporal.ZonedDateTime.from(
  "2026-12-09T11:15:30+01:00[Europe/Berlin]",
);
console.log(instant.equals(zdt.toInstant())); // true
```

## 80: What is the difference between Instant.from and Date.parse for strings with no offset?

`Date.parse` treats a date-time string with no offset as local time, so the result depends on the machine. `Temporal.Instant.from` rejects a string with no offset, which makes the input explicit. Use `PlainDateTime` if the string really has no offset and you know the zone from elsewhere.

## 81: How do you migrate code from moment.js to Temporal?

Map each common call to its Temporal equivalent. `moment()` becomes `Temporal.Now.zonedDateTimeISO()`, `moment(date).tz(zone)` becomes `withTimeZone(zone)`, `add(1, 'day')` becomes `add({ days: 1 })`, and `format` is replaced by `toLocaleString` or your own formatter. Move one module at a time and keep the tests passing after each step.

## 82: How do you migrate from date-fns?

date-fns works on `Date` objects. Replace `addDays(date, 3)` with `date.add({ days: 3 })` on a Temporal value, `differenceInDays` with `until` and `largestUnit: 'days'`, and `startOfMonth` with a `PlainDate` built from the year and month. Convert at the boundary where your app reads or writes data.

## 83: How do you migrate from Luxon?

Luxon's `DateTime` maps closely to `ZonedDateTime`. `DateTime.now().setZone('Asia/Tokyo')` becomes `Temporal.Now.zonedDateTimeISO('Asia/Tokyo')`, and `plus({ days: 1 })` becomes `add({ days: 1 })`. Luxon's `Duration` maps to `Temporal.Duration`. Luxon's `DateTime.fromISO` with a zone option maps to `ZonedDateTime.from`.

## 84: Why do fake timers from test libraries not change Temporal.Now?

Most fake timer libraries replace the global `Date` constructor and `Date.now`. Temporal reads the clock through its own internal function, so those fakes do not apply. In tests, inject a clock function into your code, or use a library that mocks Temporal directly. Do not rely on `Date` fakes to control `Temporal.Now`.

## 85: How do you test code that depends on today's date?

Pass the current date or instant into the function as an argument, and let the caller supply it. The default value can call `Temporal.Now`. This makes the function pure and easy to test with fixed values.

```js
function isOverdue(dueOn, today = Temporal.Now.plainDateISO()) {
  return Temporal.PlainDate.compare(dueOn, today) < 0;
}

console.log(
  isOverdue(
    Temporal.PlainDate.from("2026-12-01"),
    Temporal.PlainDate.from("2026-12-09"),
  ),
); // true
```

## 86: What is the polyfill package for Temporal and how do you use it?

`@js-temporal/polyfill` is a widely used package that implements Temporal in JavaScript. Import it in code that must run where Temporal is missing. It also exports `Intl`, which the polyfill needs for time zone support.

```js
import { Temporal, Intl } from "@js-temporal/polyfill";

const now = Temporal.Now.zonedDateTimeISO("UTC");
console.log(now.toString());
```

## 87: How do you check whether Temporal is available at runtime?

Check `typeof Temporal !== 'undefined'`. If it is missing, load the polyfill. Loading the polyfill conditionally keeps the bundle small for browsers that already support Temporal.

```js
if (typeof globalThis.Temporal === "undefined") {
  await import("@js-temporal/polyfill");
}
```

## 88: What is the difference between equals and compare for ZonedDateTime?

`compare` checks only the instant, so two values in different zones with the same instant compare as `0`. `equals` also checks the time zone and calendar, so the same two values are not equal. Use `compare` for ordering and `equals` for identity.

```js
const a = Temporal.ZonedDateTime.from("2026-12-09T12:00:00[UTC]");
const b = Temporal.ZonedDateTime.from("2026-12-09T13:00:00[Europe/Berlin]");
console.log(Temporal.ZonedDateTime.compare(a, b)); // 0
console.log(a.equals(b)); // false
```

## 89: How do you round a ZonedDateTime to the nearest hour?

Use `round` with `smallestUnit: 'hour'`. The default rounding mode is `halfExpand`, which rounds halves away from zero.

```js
const zdt = Temporal.ZonedDateTime.from("2026-12-09T14:31:00[Europe/Paris]");
console.log(zdt.round({ smallestUnit: "hour" }).toString());
// 2026-12-09T15:00:00+01:00[Europe/Paris]
```

## 90: How do you format a Temporal PlainDate for a specific locale?

Call `toLocaleString` on the `PlainDate` with a locale. For a `PlainDate` there is no time zone, so the output does not depend on the zone of the machine.

```js
const d = Temporal.PlainDate.from("2026-12-09");
console.log(d.toLocaleString("en-US", { dateStyle: "long" })); // December 9, 2026
```

## 91: How do you get a human-readable time zone name such as "PST"?

Use `Intl.DateTimeFormat` with the `timeZoneName` option. The short form depends on the locale, so for a fixed name use the `long` option or check the output for the locale you need.

```js
const fmt = new Intl.DateTimeFormat("en-US", {
  timeZone: "America/Los_Angeles",
  timeZoneName: "short",
  hour: "numeric",
});
console.log(fmt.format(new Date("2026-12-09T12:00:00Z"))); // 4 AM PST
```

## 92: How do you format a time with a 24-hour clock?

Set `hourCycle` to `h23`, or pass `hour12: false`. Prefer `hourCycle` because `hour12` can be ignored or overridden by the locale.

```js
const zdt = Temporal.ZonedDateTime.from("2026-12-09T20:05:00[Europe/London]");
console.log(
  zdt.toLocaleString("en-GB", { timeStyle: "short", hourCycle: "h23" }),
); // 20:05
```

## 93: What is a common mistake when storing a Temporal value in localStorage?

Storing the object directly. `localStorage` only holds strings, so `setItem` calls `toString` on the value. When you read it back, you need `Temporal.ZonedDateTime.from` (or the matching type) to rebuild the object. Store the RFC 9557 string, not the default object form.

## 94: How do you show a countdown until an event?

Compute the difference with `until` between the current `Instant` and the event's `Instant`. Use `Duration.round` to show a sensible unit, and `total` when you need a single number.

```js
const now = Temporal.Now.instant();
const launch = Temporal.Instant.from("2027-01-01T00:00:00Z");
const remaining = now.until(launch, { largestUnit: "hours" });
console.log(remaining.round({ smallestUnit: "minutes" }).toString());
```

## 95: How do you handle a date that the user enters without a year?

Use `PlainMonthDay` for the month and day, and decide which year to use in your code. Show the chosen year to the user if the date matters, because a date without a year is open to more than one reading.

## 96: What error does Temporal throw for an invalid date string?

It throws a `RangeError` when the string is malformed or a field is out of range, such as month 13. Catch `RangeError` when you parse user input, and show the user a clear message instead of letting the error reach the page.

```js
try {
  Temporal.PlainDate.from("2026-13-01");
} catch (err) {
  console.log(err.name); // RangeError
}
```

## 97: How do you add a number of working hours to a ZonedDateTime?

Add hours with `add({ hours })`, which adds exact elapsed time. Then check whether the result falls outside the working window. For a full working-hour engine, you need to skip weekends and holidays yourself.

## 98: How do you convert a PlainDateTime to an Instant without knowing the zone?

You cannot, because a `PlainDateTime` has no zone. Attach a zone first with `toZonedDateTime`, and then call `toInstant`.

```js
const pdt = Temporal.PlainDateTime.from("2026-12-09T10:00");
console.log(pdt.toZonedDateTime("Europe/Paris").toInstant().toString());
// 2026-12-09T09:00:00Z
```

## 99: How do you compare the wall clock times of two zones?

Convert both values to the same zone with `withTimeZone`, then compare the `PlainTime` parts with `PlainTime.compare`. Comparing the raw hour fields of two zones gives wrong answers.

```js
const a = Temporal.ZonedDateTime.from("2026-12-09T09:00:00[America/New_York]");
const b = a.withTimeZone("Europe/Berlin");
console.log(Temporal.PlainTime.compare(a.toPlainTime(), b.toPlainTime())); // -1
```

## 100: What is the biggest risk when migrating a large codebase to Temporal?

Mixing `Date` and Temporal values in the same code path, which causes silent conversion bugs. Set a boundary, convert once at the edge of the system (API input, database read, UI), and keep the core logic on Temporal types. Add tests around daylight saving dates, month ends and leap years before you change the code.

# Advanced Questions (101-150)

## 101: How does Temporal store an Instant internally?

An `Instant` holds a count of nanoseconds since the Unix epoch as a whole number. The `epochNanoseconds` property returns it as a `BigInt`, and `epochMilliseconds` returns a regular number that drops the extra precision. Using a `BigInt` avoids the loss of precision that a 64-bit float would cause at nanosecond scale.

```js
const i = Temporal.Instant.from("2026-12-09T12:00:00.000000123Z");
console.log(i.epochNanoseconds); // 1796817600000000123n (BigInt)
console.log(i.epochMilliseconds); // 1796817600000
```

## 102: What is the range of Temporal.Instant?

The range is 8.64e21 nanoseconds on each side of the epoch. That is 100,000,000 days, which is about 273,790 years. The legacy `Date` range is smaller, at 8.64e15 milliseconds (about 275,760 years), but it has millisecond precision only.

## 103: How does a ZonedDateTime turn into a wall clock time?

Temporal takes the stored instant, finds the offset in the time zone's rules for that moment, and adds the offset to get the local fields. The IANA rules include historical changes, so the same instant can have a different offset in 1990 than in 2026. This is why storing the instant and the zone is the reliable pattern.

## 104: Why can a past local time show a different offset than you expect?

Governments change time zone rules. The IANA time zone database records historical offsets, and the runtime's ICU data decides which version it uses. Two runtimes with different tzdb versions can disagree about a future or recent date. Keep your runtime updated, and test critical time zone logic on the versions you ship.

## 105: How do you check which time zone database version a runtime uses?

Temporal does not expose the tzdb version directly. In Node.js, `process.versions.tz` returns the version of the time zone data. Browsers do not expose it, so pin a polyfill with bundled data when you need a fixed version across clients.

## 106: How does ZonedDateTime.add with days differ from add with hours?

`add({ days })` moves the wall clock by calendar days and resolves the result in the zone, so the local time stays the same. `add({ hours })` moves the exact elapsed time, so the local time may jump by one hour across a daylight saving change. Choose days when you schedule local events and hours for elapsed timers.

## 107: What does relativeTo do in Duration.round and Duration.total?

When a duration has years, months, weeks or days, its length in hours depends on the start date and the zone. `relativeTo` supplies that start, so Temporal can convert calendar units into exact time. Without it, `total` or `round` throws for units that need a calendar.

```js
const d = Temporal.Duration.from({ months: 1 });
const start = Temporal.PlainDate.from("2026-02-01");
console.log(d.total({ unit: "days", relativeTo: start })); // 28
```

## 108: How does Temporal balance a Duration?

Balancing converts a duration into the largest units you request, keeping the rest in smaller units. `round` with `largestUnit` does this. For example, 90 minutes balances to 1 hour and 30 minutes. Balancing with calendar units needs `relativeTo`, for the same reason as above.

## 109: What happens when a Duration has mixed signs?

A valid `Temporal.Duration` must have all non-zero fields with the same sign. Creating one with `{ hours: 2, minutes: -30 }` throws a `RangeError`. Build the value as a single signed amount instead, such as `{ minutes: 90 }`.

## 110: How does Temporal handle leap seconds?

It does not model leap seconds. Like Unix time and the `Date` object, each day has a fixed count of seconds in the timeline. Systems that need leap second accuracy have to handle it outside of Temporal, which is rare in web applications.

## 111: How should you cache Intl.DateTimeFormat objects?

Creating an `Intl.DateTimeFormat` is expensive because the runtime loads locale data. Create the formatter once for each combination of locale and options, and reuse it. Calling `toLocaleString` in a tight loop creates a new formatter each time in many runtimes, so a shared formatter is faster.

```js
const fmt = new Intl.DateTimeFormat("en-US", {
  dateStyle: "medium",
  timeZone: "UTC",
});
const rows = [/* many instants */];
const labels = rows.map((instant) =>
  fmt.format(new Date(instant.epochMilliseconds)),
);
```

## 112: Can you use structuredClone or postMessage with Temporal objects?

Not safely. Temporal objects are not plain data, and `structuredClone` does not copy them as Temporal values. Send their string forms (`toString` or `toJSON`) over `postMessage`, and rebuild the objects on the other side.

## 113: How do you design a schema for recurring events?

Store the start as a `PlainDateTime` plus a zone ID, and store the recurrence rule separately, such as an RFC 5545 RRULE string. Generate each occurrence on demand by applying the rule in the zone. Do not store every occurrence as a fixed instant, because that breaks when the zone changes its rules.

## 114: How do you generate the next ten occurrences of a weekly meeting in a time zone?

Start from the first `ZonedDateTime`, then add `{ weeks: 1 }` in a loop. Adding weeks keeps the local time, so a meeting at 09:00 stays at 09:00 across daylight saving changes.

```js
function nextOccurrences(first, count) {
  const list = [];
  let current = first;
  for (let i = 0; i < count; i++) {
    list.push(current);
    current = current.add({ weeks: 1 });
  }
  return list;
}

const first = Temporal.ZonedDateTime.from("2026-03-20T09:00:00[Europe/Berlin]");
console.log(nextOccurrences(first, 3).map(String));
```

## 115: What is the risk of scheduling a job with setTimeout across a daylight saving change?

`setTimeout` counts elapsed milliseconds, not wall clock time. A job meant for 02:30 local time can run at the wrong hour, or twice, when clocks change. For jobs that depend on local time, compute the next run as a `ZonedDateTime` and wait until that instant.

## 116: How do you avoid running a daily job twice during a daylight saving overlap?

Store the last run as a `PlainDate` in the job's zone, not as an instant. Skip the job if the date is already recorded. This keeps the rule "once per local day" even when the local hour repeats.

## 117: What is the difference between a monotonic clock and Temporal.Now?

`Temporal.Now.instant` reads the system clock, which can jump when the machine syncs with a time server. A monotonic clock, such as `performance.now()`, only moves forward and suits measuring durations. Use a monotonic clock for timeouts and benchmarks, and `Temporal.Now` for timestamps.

## 118: How do you measure how long an operation took with Temporal?

Use `performance.now()` for the measurement, because it is monotonic. Temporal is for values that have a meaning in a calendar, not for measuring short intervals.

## 119: What does the Temporal.Now.timeZoneId function depend on?

It reads the runtime's default time zone, which the operating system or the `TZ` environment variable sets. On a server, the default zone is often UTC, which is why you should pass the user's zone explicitly to any function that depends on it.

## 120: How do you use a non-ISO calendar, such as the Japanese calendar?

Pass a `calendar` option, for example `Temporal.PlainDate.from({ year: 2026, month: 12, day: 9, calendar: 'japanese' })`. Fields such as `era` and `eraYear` become available. Store the calendar ID with the value, and format it with a locale that uses that calendar.

## 121: How do you compare a PlainDate from one calendar with one from another?

`PlainDate.compare` converts values to ISO fields before it compares them, so it works across calendars. Equality is stricter: `equals` checks the calendar too. Convert to the same calendar with `withCalendar` when you need matching fields for display.

## 122: How do you handle a time zone that has no daylight saving time, but a rule change in the past?

Use the instant to get the offset at that moment, not the current offset. A zone can change its offset for good, which affects old records as well as future ones. When you show old events, always convert from the stored instant.

## 123: What is the cost of a ZonedDateTime compared with an Instant?

A `ZonedDateTime` holds the time zone and calendar, and each local field needs a lookup in the zone rules. It takes more memory and time than an `Instant`. In a hot loop that only sorts or compares times, store and sort `Instant` values, and convert to `ZonedDateTime` for display.

## 124: How do you design an API that accepts both a local time and an exact moment?

Accept an RFC 9557 string or an object with explicit fields, and document which one is expected. Reject ambiguous input, such as a local time with no zone, unless the endpoint has a zone parameter. Convert once at the boundary and keep the rest of the code on Temporal values.

## 125: How do you prevent a user from entering a date that gives the wrong day after time zone conversion?

Keep the date as a `PlainDate` in the form and in the API, and never convert it through a `Date`. When you show it with a time, combine it with a time and a zone. This prevents the shift where a date picked in Tokyo lands on the previous day in New York.

## 126: How do you store a Temporal Instant in PostgreSQL?

Use a `timestamptz` column, which stores a UTC instant with microsecond precision. Write `instant.toString()` and read it back with `Temporal.Instant.from`. Any nanoseconds beyond microseconds are lost on write, so round the value first if you rely on them.

```js
const instant = Temporal.Now.instant();
const rounded = instant.round({
  smallestUnit: "microsecond",
  roundingMode: "floor",
});
await db.query("INSERT INTO events (happened_at) VALUES ($1)", [
  rounded.toString(),
]);
```

## 127: What goes wrong when you store a ZonedDateTime in a MySQL DATETIME column?

`DATETIME` has no time zone, so the zone is lost. If you write the local wall clock only, the value becomes ambiguous during daylight saving overlaps. Store the instant as UTC in the column and the zone ID in a second column, then rebuild the `ZonedDateTime` when you read it.

## 128: How does MongoDB store dates, and how does that affect Temporal values?

MongoDB `Date` values have millisecond precision and are stored as UTC. A `Temporal.Instant` with nanoseconds loses everything below a millisecond when you convert it with `new Date(instant.epochMilliseconds)`. Compare stored values with the same precision on both sides, or store the nanosecond part in a separate field if you need it.

## 129: How do you handle a database driver that returns Date objects for timestamps?

Convert the `Date` to an `Instant` at the data access layer, using `Temporal.Instant.fromEpochMilliseconds(date.getTime())`. Keep the rest of the code on Temporal values, so `Date` does not leak into business logic. Use a single helper function for the conversion, so the rule lives in one place.

## 130: How do you put a timestamp into a JWT expiry claim?

JWT `exp` and `iat` claims are whole seconds since the epoch. Compute them from the `Instant` with `Math.floor(instant.epochMilliseconds / 1000)`. Adding an expiry is `instant.add({ hours: 1 })` followed by the same conversion.

```js
const now = Temporal.Now.instant();
const exp = Math.floor(now.add({ hours: 1 }).epochMilliseconds / 1000);
const payload = { iat: Math.floor(now.epochMilliseconds / 1000), exp };
```

## 131: How do you build a rate limit window with Temporal?

Store the window start as an `Instant` and compare the current instant with the window end. Use `until` to find the time left for the `Retry-After` header, and round up to whole seconds so the client does not retry too early.

```js
const windowEnd = Temporal.Instant.from("2026-12-09T10:05:00Z");
const now = Temporal.Instant.from("2026-12-09T10:04:20.250Z");
const wait = now.until(windowEnd).total({ unit: "seconds" });
console.log(Math.ceil(wait)); // 40
```

## 132: How do you handle a subscription that renews on the 31st of each month?

Store the anchor day as 31 and apply `add({ months: 1 })` from the last renewal date. Temporal clamps the day in short months, so the renewal falls on the 30th or the 28th. Decide whether to keep the anchor day and re-clamp each month, or to move the anchor to the clamped day. Write the rule down, since the two options give different results after February.

```js
const anchor = Temporal.PlainDate.from("2026-01-31");
const feb = anchor.add({ months: 1 }); // 2026-02-28
const mar = feb.add({ months: 1 }); // 2026-03-28 (anchor lost)
const marFromAnchor = anchor.add({ months: 2 }); // 2026-03-31 (anchor kept)
console.log(mar.toString(), marFromAnchor.toString());
```

## 133: How do you show a date range in a locale-aware way?

Use `Intl.DateTimeFormat.prototype.formatRange` with a start and end date. It collapses shared parts, so the output reads like "9 to 12 December 2026" rather than two full dates.

```js
const fmt = new Intl.DateTimeFormat("en-GB", {
  dateStyle: "medium",
  timeZone: "UTC",
});
const start = new Date("2026-12-09T00:00:00Z");
const end = new Date("2026-12-12T00:00:00Z");
console.log(fmt.formatRange(start, end));
```

## 134: How do you model a flight schedule that departs in one zone and arrives in another?

Store the departure and arrival as `ZonedDateTime` values in their own zones, or as instants plus zone IDs. The flight duration is the difference between the two instants, not the difference between the wall clock times. Display the duration using `until` on the instants.

```js
const depart = Temporal.ZonedDateTime.from(
  "2026-12-09T08:00:00[Europe/London]",
);
const arrive = Temporal.ZonedDateTime.from(
  "2026-12-09T11:30:00[America/New_York]",
);
console.log(depart.toInstant().until(arrive.toInstant()).toString()); // PT8H30M
```

## 135: What is an ISO week-year bug and how does Temporal avoid it?

The ISO week of 2027-01-01 belongs to 2026, so code that combines the calendar year with the week number gives the wrong year. `yearOfWeek` gives the correct year for the week, and you should use it together with `weekOfYear`. Hand-written code often gets this wrong for the first and last days of a year.

## 136: How do you test a timezone-sensitive function across many zones?

Write a table of cases with a fixed instant, a list of zones, and the expected local output. Include zones with half-hour offsets, zones that skip a day, and dates on either side of a daylight saving change. Run the table in CI on the Node.js version you ship, because the tz data can change between releases.

## 137: What is the performance cost of the polyfill compared with native Temporal?

The polyfill runs in JavaScript and uses `Intl` for zone data, so it is slower than native code and adds bundle size. For most user interfaces the cost is small, but it can matter in a long list of thousands of rows. Measure with your own data, and prefer native Temporal where the runtime supports it.

## 138: How do you avoid shipping the polyfill to browsers that already support Temporal?

Load it only when the global is missing, using a dynamic `import()` in the entry point. Some teams build two bundles and serve the polyfill bundle only to older browsers, based on feature detection at the server or in a small loader script.

## 139: How do you make a date-based feature flag roll out at a specific local time in each user's zone?

Store the rollout as a `PlainDateTime` with a zone-independent meaning, such as "2027-02-01 09:00 in the user's zone." On each check, convert it with `toZonedDateTime(userZone)` and compare with `Temporal.Now.instant()`. This rolls out in every zone at its own local time, instead of one global instant.

## 140: What is a common security concern with user-supplied date strings?

Very large or very small values can produce a `RangeError` or a huge loop. Limit the range of accepted dates before you run calculations, for example by checking that a booking falls within the next two years. This protects a job that iterates over every day in a range from running for a very long time.

```js
function assertWithinRange(date, min, max) {
  if (
    Temporal.PlainDate.compare(date, min) < 0 ||
    Temporal.PlainDate.compare(date, max) > 0
  ) {
    throw new RangeError("Date is outside the allowed range");
  }
  return date;
}
```

## 141: How do you prevent a daily report from skipping or doubling a day when the time zone changes?

Generate the report boundaries as `ZonedDateTime` values with `startOfDay` for each local date. Use the next day's start as the end of the current day, not a fixed 24-hour offset. On a 23-hour or 25-hour day the boundaries still line up.

## 142: How do you show "last updated 2 hours ago" for a value stored as an Instant?

Compute the elapsed time with `until`, round it to the unit you show, and pass it to `Intl.RelativeTimeFormat`. Use `total` with `unit: 'hours'` if you need a number to pick the unit.

```js
const rtf = new Intl.RelativeTimeFormat("en", { numeric: "auto" });
const updated = Temporal.Instant.from("2026-12-09T08:00:00Z");
const now = Temporal.Instant.from("2026-12-09T10:00:00Z");
const hours = Math.round(updated.until(now).total({ unit: "hours" }));
console.log(rtf.format(-hours, "hour")); // 2 hours ago
```

## 143: What should you check when you change how the app stores dates in production?

Plan a data migration with both formats running side by side. Backfill old rows, check counts and sample values, and keep a rollback path. Watch for values that were stored in local time, because those cannot be converted to UTC without knowing the zone they were recorded in.

## 144: How do you handle dates that were stored in local time without a zone?

You need the zone that was in effect when the row was written. If the app recorded it, use that zone. If not, you can only guess, so flag the rows and ask users or the business to confirm. Converting the values silently gives wrong data for every affected row.

## 145: Why does Temporal not offer a "now" type with a zone of the machine stored in the value?

Each Temporal value carries its own zone, so the system zone only matters when a function reads it. Storing the machine zone in a value would make the same data behave differently on different servers. Explicit zones give predictable results.

## 146: How do you compare the performance of Date and Temporal for sorting a large list?

Sorting `Date` values with `a - b` uses number comparison and is fast. Temporal `compare` calls cost more, so measure first. For very large lists, sort the `epochMilliseconds` or `epochNanoseconds` values, or sort `Instant` values with a numeric key, and keep the Temporal objects for display.

## 147: How do you design a time-slot picker for a booking system across zones?

Store slots as `Instant` values, generate them from a provider's availability rules in the provider's zone, and convert them to the customer's zone only when you render the list. Validate that a chosen slot still exists before you confirm, because the availability can change between the page load and the click.

## 148: How do you avoid a race where two servers compute "today" differently?

Pick one zone for business dates, such as the company's head office zone, and pass it with every request. Compute `Temporal.Now.plainDateISO(zone)` on the server that handles the request, and log the instant with the result. Two servers in different zones then agree on the date.

## 149: How do you handle an event that spans midnight in a fixed-zone calendar?

Keep the start as a `ZonedDateTime` and the end as a `ZonedDateTime` or a `Duration`. Assign the event to the local day of its start, unless the product rules say otherwise. Showing the event on two days needs a rule, so write it into the design before coding.

## 150: How do you decide between Temporal, the Date object and a library such as date-fns for a new project?

Use Temporal when the runtime supports it or when a polyfill is acceptable. It covers time zones, calendars and durations without extra helper code. Use `Date` only for simple timestamps from external APIs that need no zone logic. If you already depend on date-fns for formatting helpers, keep it for now and move calculations to Temporal as you touch code. Make the decision per project, and document the rule so new code follows it.
