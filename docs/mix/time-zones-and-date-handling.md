# Time Zones and Date Handling Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. The code examples use modern JavaScript and Node.js. Node.js 26 ships the Temporal API enabled by default, and Temporal reached Stage 4 of ECMAScript in 2026, but stable Safari does not support it yet, so browser code may still need a polyfill.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is UTC and how is it different from GMT?](#1-what-is-utc-and-how-is-it-different-from-gmt)
- [2: What is a time zone?](#2-what-is-a-time-zone)
- [3: What is a UTC offset?](#3-what-is-a-utc-offset)
- [4: What is the difference between a UTC offset and an IANA time zone name?](#4-what-is-the-difference-between-a-utc-offset-and-an-iana-time-zone-name)
- [5: Why are IANA time zone names better than fixed offsets for future events?](#5-why-are-iana-time-zone-names-better-than-fixed-offsets-for-future-events)
- [6: What is Unix time?](#6-what-is-unix-time)
- [7: What is the Unix epoch, and what do negative values mean?](#7-what-is-the-unix-epoch-and-what-do-negative-values-mean)
- [8: What is ISO 8601?](#8-what-is-iso-8601)
- [9: What does the Z at the end of an ISO 8601 string mean?](#9-what-does-the-z-at-the-end-of-an-iso-8601-string-mean)
- [10: What is the difference between a date, a time and a date-time?](#10-what-is-the-difference-between-a-date-a-time-and-a-date-time)
- [11: What is a leap second?](#11-what-is-a-leap-second)
- [12: What is daylight saving time?](#12-what-is-daylight-saving-time)
- [13: What is a wall clock time?](#13-what-is-a-wall-clock-time)
- [14: What is an instant?](#14-what-is-an-instant)
- [15: What is the difference between local time and UTC time?](#15-what-is-the-difference-between-local-time-and-utc-time)
- [16: How do you get the current time in milliseconds in JavaScript?](#16-how-do-you-get-the-current-time-in-milliseconds-in-javascript)
- [17: What does new Date() return, and how is it stored inside?](#17-what-does-new-date-return-and-how-is-it-stored-inside)
- [18: How do you get the current Unix timestamp in seconds in JavaScript?](#18-how-do-you-get-the-current-unix-timestamp-in-seconds-in-javascript)
- [19: How do you create a Date from an ISO 8601 string?](#19-how-do-you-create-a-date-from-an-iso-8601-string)
- [20: What is the difference between getDay and getDate?](#20-what-is-the-difference-between-getday-and-getdate)
- [21: Why does the month in a JavaScript Date start at 0?](#21-why-does-the-month-in-a-javascript-date-start-at-0)
- [22: What is the difference between getHours and getUTCHours?](#22-what-is-the-difference-between-gethours-and-getutchours)
- [23: How do you convert a Date to an ISO string?](#23-how-do-you-convert-a-date-to-an-iso-string)
- [24: What does toJSON do on a Date, and how does JSON.stringify use it?](#24-what-does-tojson-do-on-a-date-and-how-does-jsonstringify-use-it)
- [25: What is the range of a JavaScript Date?](#25-what-is-the-range-of-a-javascript-date)
- [26: What is an Invalid Date in JavaScript, and how do you detect it?](#26-what-is-an-invalid-date-in-javascript-and-how-do-you-detect-it)
- [27: How does Date.parse read a string with no time zone?](#27-how-does-dateparse-read-a-string-with-no-time-zone)
- [28: What is the difference between new Date("2026-12-09") and new Date("2026-12-09T00:00")?](#28-what-is-the-difference-between-new-date2026-12-09-and-new-date2026-12-09t0000)
- [29: What do toDateString and toUTCString return?](#29-what-do-todatestring-and-toutcstring-return)
- [30: Does toLocaleDateString give the same output everywhere?](#30-does-tolocaledatestring-give-the-same-output-everywhere)
- [31: What is a timestamp column in a database?](#31-what-is-a-timestamp-column-in-a-database)
- [32: What is the difference between a date column and a datetime column?](#32-what-is-the-difference-between-a-date-column-and-a-datetime-column)
- [33: What is a timezone-aware value and what is a naive value?](#33-what-is-a-timezone-aware-value-and-what-is-a-naive-value)
- [34: What does the sign of a UTC offset mean?](#34-what-does-the-sign-of-a-utc-offset-mean)
- [35: Why are some UTC offsets not whole hours?](#35-why-are-some-utc-offsets-not-whole-hours)
- [36: What is the problem with time zone abbreviations like PST or CET?](#36-what-is-the-problem-with-time-zone-abbreviations-like-pst-or-cet)
- [37: What is an ISO week date?](#37-what-is-an-iso-week-date)
- [38: How do you tell seconds from milliseconds in a Unix timestamp?](#38-how-do-you-tell-seconds-from-milliseconds-in-a-unix-timestamp)
- [39: What does Date.UTC do?](#39-what-does-dateutc-do)
- [40: How do you format a date as YYYY-MM-DD in JavaScript?](#40-how-do-you-format-a-date-as-yyyy-mm-dd-in-javascript)
- [41: What is the difference between a duration and a point in time?](#41-what-is-the-difference-between-a-duration-and-a-point-in-time)
- [42: What does the TZ environment variable do in Node.js?](#42-what-does-the-tz-environment-variable-do-in-nodejs)
- [43: What does getTimezoneOffset return?](#43-what-does-gettimezoneoffset-return)
- [44: How do you get the user's time zone name in the browser?](#44-how-do-you-get-the-users-time-zone-name-in-the-browser)
- [45: What is the IANA time zone database?](#45-what-is-the-iana-time-zone-database)
- [46: How can you list the time zones that the runtime knows?](#46-how-can-you-list-the-time-zones-that-the-runtime-knows)
- [47: What is the difference between a time zone and a locale?](#47-what-is-the-difference-between-a-time-zone-and-a-locale)
- [48: Why does the 12-hour or 24-hour clock matter for dates?](#48-why-does-the-12-hour-or-24-hour-clock-matter-for-dates)
- [49: Why does the first day of the week vary?](#49-why-does-the-first-day-of-the-week-vary)
- [50: What is the exp claim in a JWT, and why does it matter for time handling?](#50-what-is-the-exp-claim-in-a-jwt-and-why-does-it-matter-for-time-handling)

### Moderate Questions (51-100)

- [51: How do DST changes cause a local time to be skipped or repeated?](#51-how-do-dst-changes-cause-a-local-time-to-be-skipped-or-repeated)
- [52: How would you schedule a job at 02:30 on a DST change day?](#52-how-would-you-schedule-a-job-at-0230-on-a-dst-change-day)
- [53: Why is adding 24 hours not the same as moving to tomorrow?](#53-why-is-adding-24-hours-not-the-same-as-moving-to-tomorrow)
- [54: How do you store a weekly meeting at 09:00 that must stay at 09:00 local time?](#54-how-do-you-store-a-weekly-meeting-at-0900-that-must-stay-at-0900-local-time)
- [55: What is the difference between storing UTC and storing local time plus a zone ID?](#55-what-is-the-difference-between-storing-utc-and-storing-local-time-plus-a-zone-id)
- [56: How does PostgreSQL timestamptz differ from timestamp?](#56-how-does-postgresql-timestamptz-differ-from-timestamp)
- [57: How do you store dates in MongoDB?](#57-how-do-you-store-dates-in-mongodb)
- [58: How do you store a date of birth?](#58-how-do-you-store-a-date-of-birth)
- [59: How do you format a UTC instant in a specific zone with Intl?](#59-how-do-you-format-a-utc-instant-in-a-specific-zone-with-intl)
- [60: How do you format a date in a fixed zone in Node.js without a library?](#60-how-do-you-format-a-date-in-a-fixed-zone-in-nodejs-without-a-library)
- [61: What is the Year 2038 problem?](#61-what-is-the-year-2038-problem)
- [62: How do you parse a date in a custom format with Luxon?](#62-how-do-you-parse-a-date-in-a-custom-format-with-luxon)
- [63: How do you convert a time to another zone with Luxon?](#63-how-do-you-convert-a-time-to-another-zone-with-luxon)
- [64: How do you do date math with date-fns and handle time zones?](#64-how-do-you-do-date-math-with-date-fns-and-handle-time-zones)
- [65: What is Temporal.PlainDate and when do you use it?](#65-what-is-temporalplaindate-and-when-do-you-use-it)
- [66: How do you get the current instant with Temporal?](#66-how-do-you-get-the-current-instant-with-temporal)
- [67: How do you get the current date and time in the local zone with Temporal?](#67-how-do-you-get-the-current-date-and-time-in-the-local-zone-with-temporal)
- [68: How do you create a Temporal.ZonedDateTime?](#68-how-do-you-create-a-temporalzoneddatetime)
- [69: How does Temporal add a month to a date near the end of the month?](#69-how-does-temporal-add-a-month-to-a-date-near-the-end-of-the-month)
- [70: What is the difference between adding days and adding hours to a ZonedDateTime?](#70-what-is-the-difference-between-adding-days-and-adding-hours-to-a-zoneddatetime)
- [71: How do you compare two Temporal values?](#71-how-do-you-compare-two-temporal-values)
- [72: How do you get the difference between two dates in Temporal?](#72-how-do-you-get-the-difference-between-two-dates-in-temporal)
- [73: What does the disambiguation option do in Temporal?](#73-what-does-the-disambiguation-option-do-in-temporal)
- [74: How do you turn a JavaScript Date into a Temporal.Instant?](#74-how-do-you-turn-a-javascript-date-into-a-temporalinstant)
- [75: How do you parse an ISO string into a Temporal.Instant?](#75-how-do-you-parse-an-iso-string-into-a-temporalinstant)
- [76: How do you convert a Temporal.ZonedDateTime to another zone?](#76-how-do-you-convert-a-temporalzoneddatetime-to-another-zone)
- [77: How do you get the offset of a zone at a particular instant?](#77-how-do-you-get-the-offset-of-a-zone-at-a-particular-instant)
- [78: How do you calculate a recurring event that repeats monthly on the same day in Temporal?](#78-how-do-you-calculate-a-recurring-event-that-repeats-monthly-on-the-same-day-in-temporal)
- [79: What is an RRULE and where is it used?](#79-what-is-an-rrule-and-where-is-it-used)
- [80: Which library helps with RRULE in JavaScript?](#80-which-library-helps-with-rrule-in-javascript)
- [81: What is the difference between a floating event and a fixed-instant event in a calendar?](#81-what-is-the-difference-between-a-floating-event-and-a-fixed-instant-event-in-a-calendar)
- [82: How do you handle a meeting when a user moves to a different zone?](#82-how-do-you-handle-a-meeting-when-a-user-moves-to-a-different-zone)
- [83: How do you check if two date ranges overlap?](#83-how-do-you-check-if-two-date-ranges-overlap)
- [84: What is a business day calculation and why is it hard?](#84-what-is-a-business-day-calculation-and-why-is-it-hard)
- [85: How do you find the last day of the month in JavaScript?](#85-how-do-you-find-the-last-day-of-the-month-in-javascript)
- [86: How do you check for a leap year?](#86-how-do-you-check-for-a-leap-year)
- [87: What are non-Gregorian calendars and how does Temporal handle them?](#87-what-are-non-gregorian-calendars-and-how-does-temporal-handle-them)
- [88: How does Intl.DateTimeFormat help with calendars?](#88-how-does-intldatetimeformat-help-with-calendars)
- [89: What is the difference between a relative time and an absolute time in the UI?](#89-what-is-the-difference-between-a-relative-time-and-an-absolute-time-in-the-ui)
- [90: How do you show a timestamp that updates as the time passes, such as "5 minutes ago"?](#90-how-do-you-show-a-timestamp-that-updates-as-the-time-passes-such-as-5-minutes-ago)
- [91: How do you handle a date that a user typed in a form?](#91-how-do-you-handle-a-date-that-a-user-typed-in-a-form)
- [92: What is the Date input element in HTML and what value does it give?](#92-what-is-the-date-input-element-in-html-and-what-value-does-it-give)
- [93: How do you sort dates that come from different time zones?](#93-how-do-you-sort-dates-that-come-from-different-time-zones)
- [94: What does Temporal.Duration.round do?](#94-what-does-temporaldurationround-do)
- [95: How do you test the time zone of a deployed server?](#95-how-do-you-test-the-time-zone-of-a-deployed-server)
- [96: Why should a server avoid depending on the local time zone?](#96-why-should-a-server-avoid-depending-on-the-local-time-zone)
- [97: How do you log timestamps so they can be compared across servers?](#97-how-do-you-log-timestamps-so-they-can-be-compared-across-servers)
- [98: How do you handle a cron job that should run in a user's local time?](#98-how-do-you-handle-a-cron-job-that-should-run-in-a-users-local-time)
- [99: What happens to a cron job at a DST change?](#99-what-happens-to-a-cron-job-at-a-dst-change)
- [100: How do you design a scheduling feature that handles time zones well?](#100-how-do-you-design-a-scheduling-feature-that-handles-time-zones-well)

### Advanced Questions (101-150)

- [101: How does the IANA database reach a JavaScript runtime?](#101-how-does-the-iana-database-reach-a-javascript-runtime)
- [102: How does JavaScript Date decide the local zone for old dates?](#102-how-does-javascript-date-decide-the-local-zone-for-old-dates)
- [103: What does the ECMAScript spec say about Date and local time?](#103-what-does-the-ecmascript-spec-say-about-date-and-local-time)
- [104: How does Temporal represent a ZonedDateTime internally?](#104-how-does-temporal-represent-a-zoneddatetime-internally)
- [105: What is the difference between Temporal.PlainDateTime and Temporal.ZonedDateTime for storage?](#105-what-is-the-difference-between-temporalplaindatetime-and-temporalzoneddatetime-for-storage)
- [106: How do you resolve a PlainDateTime to an instant in a specific zone?](#106-how-do-you-resolve-a-plaindatetime-to-an-instant-in-a-specific-zone)
- [107: What is leap second smearing and why do cloud providers use it?](#107-what-is-leap-second-smearing-and-why-do-cloud-providers-use-it)
- [108: How do leap seconds affect timestamps in logs and distributed systems?](#108-how-do-leap-seconds-affect-timestamps-in-logs-and-distributed-systems)
- [109: What is a monotonic clock and when should you use it?](#109-what-is-a-monotonic-clock-and-when-should-you-use-it)
- [110: What is clock skew and how do you handle it between services?](#110-what-is-clock-skew-and-how-do-you-handle-it-between-services)
- [111: How do you store time-series data with timestamps in a database?](#111-how-do-you-store-time-series-data-with-timestamps-in-a-database)
- [112: How does the precision of a timestamp type affect your data?](#112-how-does-the-precision-of-a-timestamp-type-affect-your-data)
- [113: What problems come from storing timestamps as strings?](#113-what-problems-come-from-storing-timestamps-as-strings)
- [114: How do you design an API that accepts dates from clients?](#114-how-do-you-design-an-api-that-accepts-dates-from-clients)
- [115: How do you handle ambiguous local times that come from a form with no zone?](#115-how-do-you-handle-ambiguous-local-times-that-come-from-a-form-with-no-zone)
- [116: How do you test code that depends on the current time?](#116-how-do-you-test-code-that-depends-on-the-current-time)
- [117: How do you use fake timers to test a DST change?](#117-how-do-you-use-fake-timers-to-test-a-dst-change)
- [118: How would you test a recurring event that crosses a DST boundary?](#118-how-would-you-test-a-recurring-event-that-crosses-a-dst-boundary)
- [119: What is the difference between test time and wall clock time in CI?](#119-what-is-the-difference-between-test-time-and-wall-clock-time-in-ci)
- [120: How do you handle a date that is parsed by a third-party library with an unknown format?](#120-how-do-you-handle-a-date-that-is-parsed-by-a-third-party-library-with-an-unknown-format)
- [121: What is the cost of creating many Intl.DateTimeFormat objects?](#121-what-is-the-cost-of-creating-many-intldatetimeformat-objects)
- [122: How do you format a range of dates correctly with Intl?](#122-how-do-you-format-a-range-of-dates-correctly-with-intl)
- [123: How does Intl.DateTimeFormat.formatToParts help with custom UIs?](#123-how-does-intldatetimeformatformattoparts-help-with-custom-uis)
- [124: What are the limits of Intl.DateTimeFormat for time zone names?](#124-what-are-the-limits-of-intldatetimeformat-for-time-zone-names)
- [125: How does Node.js handle small ICU builds?](#125-how-does-nodejs-handle-small-icu-builds)
- [126: What is the Temporal.TimeZone.getNextTransition method used for?](#126-what-is-the-temporaltimezonegetnexttransition-method-used-for)
- [127: How do you migrate a database from local time to UTC?](#127-how-do-you-migrate-a-database-from-local-time-to-utc)
- [128: What does a conversion without the zone do to historical data?](#128-what-does-a-conversion-without-the-zone-do-to-historical-data)
- [129: How do you index date columns for range queries?](#129-how-do-you-index-date-columns-for-range-queries)
- [130: How do you group events by local day in SQL?](#130-how-do-you-group-events-by-local-day-in-sql)
- [131: Why can a daily report count be wrong for one day each year?](#131-why-can-a-daily-report-count-be-wrong-for-one-day-each-year)
- [132: How do you handle a time zone change for a user who is traveling?](#132-how-do-you-handle-a-time-zone-change-for-a-user-who-is-traveling)
- [133: How do you compute a deadline like "5 business days after the order" across zones?](#133-how-do-you-compute-a-deadline-like-5-business-days-after-the-order-across-zones)
- [134: What is the difference between a sliding window and a fixed window for rate limits in time terms?](#134-what-is-the-difference-between-a-sliding-window-and-a-fixed-window-for-rate-limits-in-time-terms)
- [135: How do you calculate an age in years exactly?](#135-how-do-you-calculate-an-age-in-years-exactly)
- [136: What is the risk of using floats for durations or time arithmetic?](#136-what-is-the-risk-of-using-floats-for-durations-or-time-arithmetic)
- [137: How does Temporal.Instant use BigInt, and when does that matter?](#137-how-does-temporalinstant-use-bigint-and-when-does-that-matter)
- [138: What are the security concerns with dates?](#138-what-are-the-security-concerns-with-dates)
- [139: How do you prevent a replay attack that depends on timestamps?](#139-how-do-you-prevent-a-replay-attack-that-depends-on-timestamps)
- [140: How do you choose between UTC storage and zone storage for a scheduling system?](#140-how-do-you-choose-between-utc-storage-and-zone-storage-for-a-scheduling-system)
- [141: How do you handle a tzdata update that changes a zone's rules?](#141-how-do-you-handle-a-tzdata-update-that-changes-a-zones-rules)
- [142: How does Temporal help with deterministic date logic compared to Date?](#142-how-does-temporal-help-with-deterministic-date-logic-compared-to-date)
- [143: How does Temporal handle a Date object with the zone of the machine?](#143-how-does-temporal-handle-a-date-object-with-the-zone-of-the-machine)
- [144: How do you round a Temporal.ZonedDateTime to the start of the day?](#144-how-do-you-round-a-temporalzoneddatetime-to-the-start-of-the-day)
- [145: What is the problem with midnight on some DST days?](#145-what-is-the-problem-with-midnight-on-some-dst-days)
- [146: What is the Date constructor behavior with out-of-range fields?](#146-what-is-the-date-constructor-behavior-with-out-of-range-fields)
- [147: How do you design a time-aware caching strategy?](#147-how-do-you-design-a-time-aware-caching-strategy)
- [148: How would you build a shared calendar for teams in many zones?](#148-how-would-you-build-a-shared-calendar-for-teams-in-many-zones)
- [149: How do you explain a time-related bug to a team after it is fixed?](#149-how-do-you-explain-a-time-related-bug-to-a-team-after-it-is-fixed)
- [150: What checklist do you use when reviewing code that handles dates and time zones?](#150-what-checklist-do-you-use-when-reviewing-code-that-handles-dates-and-time-zones)

---

# Easy Questions (1-50)

## 1: What is UTC and how is it different from GMT?

UTC, or Coordinated Universal Time, is the standard time scale that the world uses as a reference. It does not change with the seasons, and it has no time zone offset. GMT is Greenwich Mean Time, which is the same as UTC in practice, but GMT is a time zone name used in the United Kingdom. In code, you should use UTC, because GMT can carry a different meaning in some contexts.

## 2: What is a time zone?

A time zone is a region that uses the same local time. It is more than an offset. A time zone also has rules for daylight saving time and a history of past changes. For example, America/New_York is a time zone, and its offset is -05:00 in winter and -04:00 in summer.

## 3: What is a UTC offset?

A UTC offset is the difference between local time and UTC, written like +01:00 or -08:00. It tells you how far local clocks are ahead of or behind UTC at a given moment. An offset is a fixed number, so it does not know about daylight saving time or history.

## 4: What is the difference between a UTC offset and an IANA time zone name?

An offset is just a number, such as +02:00. An IANA time zone name, such as Europe/Berlin, is a key into the IANA time zone database. The database knows every offset that a place has used, including the daylight saving rules. For a future event, the IANA name is usually the right thing to store, because the offset for that place may change.

## 5: Why are IANA time zone names better than fixed offsets for future events?

Suppose you store a meeting as 10:00 at +01:00 for next July. In July, Berlin is on summer time, which is +02:00, so your stored value points to the wrong instant. If you store 10:00 with the zone Europe/Berlin, the system calculates the right offset for the date of the meeting. Governments do change their DST rules, so the zone name keeps working when the rules change.

## 6: What is Unix time?

Unix time, also called epoch time or POSIX time, counts the number of seconds since 1970-01-01T00:00:00Z, not counting leap seconds. It is one number, so it is easy to store, compare and sort. Many APIs and databases use it. The value is always in UTC, so it has no time zone.

## 7: What is the Unix epoch, and what do negative values mean?

The Unix epoch is the starting point, 1970-01-01 at midnight UTC. A negative Unix time is a moment before that point. For example, -1 is 1969-12-31T23:59:59Z. Most systems handle negative values fine, but some old code assumes the value is never negative.

## 8: What is ISO 8601?

ISO 8601 is an international standard for writing dates and times. The common form is 2026-12-09T14:30:00Z for a date-time in UTC, or 2026-12-09T14:30:00+01:00 with an offset. It sorts correctly as text when all values use the same format, and it is the format that JSON APIs and most databases use. Use it for data that moves between systems.

## 9: What does the Z at the end of an ISO 8601 string mean?

The Z stands for Zulu time, which is another name for UTC. The string 2026-12-09T14:30:00Z means 14:30 in UTC. Z has no offset, so +00:00 means the same thing. Some people get confused by it, but parsers treat Z and +00:00 as the same.

## 10: What is the difference between a date, a time and a date-time?

A date is a calendar day with no time, such as 2026-12-09. A time is a time of day with no date, such as 14:30:00. A date-time combines both, and it may or may not have a zone. Using the right type matters. A birthday is a date, and a store opening time is a time, so storing them as full instants can cause bugs.

## 11: What is a leap second?

A leap second is an extra second added to UTC now and then, so that UTC stays close to the Earth's rotation. A minute can have 61 seconds. The last leap second was added at the end of 2016, and there is an international agreement to stop adding them by 2035. Most software ignores leap seconds, and Unix time does not count them.

## 12: What is daylight saving time?

Daylight saving time, or DST, is a practice where clocks move forward in spring and back in autumn. Each region decides its own dates and rules, and some regions do not use it at all. DST means the offset for a place changes twice a year, so a naive offset stored for a date may be wrong later.

## 13: What is a wall clock time?

A wall clock time is the time you see on a clock on the wall, in local time, such as 09:00 on Monday. It is not tied to a specific moment by itself. The same wall clock time can happen at two different instants during a DST change. This is why wall clock times need a zone before they mean one moment.

## 14: What is an instant?

An instant is a single point on the global time line. It has no time zone and no calendar fields. Temporal calls this type Temporal.Instant, and a Unix timestamp is a simple way to store an instant. When you show an instant to a user, you convert it to a zone first.

## 15: What is the difference between local time and UTC time?

Local time is the time in a specific zone, such as 09:00 in Tokyo. UTC time is the same moment in the UTC reference, which is 00:00 in that example. Both show the same instant. The difference is only in how the value is written and read. Servers usually store and compare values in UTC, then convert to local time for display.

## 16: How do you get the current time in milliseconds in JavaScript?

You can use Date.now(), which returns the number of milliseconds since the Unix epoch. It does not create a Date object, so it is quick.

```javascript
const nowMs = Date.now();
console.log(typeof nowMs); // "number"
```

## 17: What does new Date() return, and how is it stored inside?

new Date() returns a Date object that holds one number internally: the milliseconds since the Unix epoch in UTC. The object has no time zone. Methods such as getHours() read that number and convert it to local time using the environment's zone. Two Date objects can be equal in time but show different wall clock values in different zones.

## 18: How do you get the current Unix timestamp in seconds in JavaScript?

Divide the milliseconds by 1000 and round down. Many APIs expect seconds, not milliseconds, so this is a common need.

```javascript
const unixSeconds = Math.floor(Date.now() / 1000);
```

## 19: How do you create a Date from an ISO 8601 string?

Pass the string to the Date constructor. A string with an offset or Z is read as that exact instant. Always include the zone in strings you pass in, so that the result does not depend on the machine's zone.

```javascript
const fromApi = new Date("2026-12-09T14:30:00Z");
console.log(fromApi.toISOString()); // "2026-12-09T14:30:00.000Z"
```

## 20: What is the difference between getDay and getDate?

getDay returns the day of the week, from 0 for Sunday to 6 for Saturday. getDate returns the day of the month, from 1 to 31. Mixing them up is a common bug, so name your variables clearly. For UTC values, use getUTCDay and getUTCDate.

## 21: Why does the month in a JavaScript Date start at 0?

JavaScript months are zero-based, so January is 0 and December is 11. This is a common trap when you build dates from numbers. The day of the month is still one-based.

```javascript
const newYearsDay = new Date(2027, 0, 1); // January 1, 2027, in local time
```

## 22: What is the difference between getHours and getUTCHours?

getHours returns the hour in the local time zone of the machine or browser. getUTCHours returns the hour in UTC. The stored instant is the same for both, only the reading changes. If you need the hour in a specific zone other than the local one, use Intl.DateTimeFormat with the timeZone option.

## 23: How do you convert a Date to an ISO string?

Call toISOString(). It always returns a UTC string with a Z, such as 2026-12-09T14:30:00.000Z. It does not show the local zone, which can surprise people who expect local time.

```javascript
const d = new Date(Date.UTC(2026, 11, 9, 14, 30));
console.log(d.toISOString()); // "2026-12-09T14:30:00.000Z"
```

## 24: What does toJSON do on a Date, and how does JSON.stringify use it?

Date.prototype.toJSON returns the same value as toISOString. When you call JSON.stringify on an object that has a Date, the Date becomes an ISO string in UTC. When you parse the JSON back, you get a string, not a Date, so you must convert it yourself.

## 25: What is the range of a JavaScript Date?

A JavaScript Date can hold values up to 8.64e15 milliseconds on either side of the Unix epoch. That is about 275,000 years, from roughly the year -271821 to +275760. This range is wide enough for most work. Values outside it become Invalid Date.

## 26: What is an Invalid Date in JavaScript, and how do you detect it?

When a Date cannot be built from the input, JavaScript gives you an object whose time value is NaN. Its toString gives "Invalid Date". Check it with Number.isNaN(date.getTime()). Note that typeof is "object" for both valid and invalid dates, so typeof does not help.

```javascript
const bad = new Date("not a date");
console.log(Number.isNaN(bad.getTime())); // true
```

## 27: How does Date.parse read a string with no time zone?

It depends on the format. A date-time string without an offset, such as 2026-12-09T14:30, is read as local time. A date-only string, such as 2026-12-09, is read as UTC. This difference causes bugs, so always include the zone or use a library when you parse dates from users.

## 28: What is the difference between new Date("2026-12-09") and new Date("2026-12-09T00:00")?

The first one is a date-only ISO string, so JavaScript reads it as midnight UTC. The second one has a time but no zone, so it is read as midnight local time. In a city west of UTC, the first value shows as December 8 in local time. Both are midnight, but they are different instants.

## 29: What do toDateString and toUTCString return?

toDateString returns the local date part, such as "Wed Dec 09 2026", and drops the time. toUTCString returns a UTC string in the RFC 7231 style, such as "Wed, 09 Dec 2026 14:30:00 GMT". These methods are for display only. Use toISOString or an Intl formatter when you need a stable or localized output.

## 30: Does toLocaleDateString give the same output everywhere?

No. The output depends on the user's locale, the time zone and the options you pass. The same Date can print as 12/9/2026 in the United States and 9.12.2026 in Germany. If you call it without options, you get the environment's defaults, which can change between machines.

## 31: What is a timestamp column in a database?

A timestamp column stores a point in time. Many databases have two types: one that stores a fixed instant, and one that stores a wall clock value with no zone. The names differ by engine. In PostgreSQL, timestamptz stores an instant, and timestamp stores a wall clock value. Pick the type based on what the value means.

## 32: What is the difference between a date column and a datetime column?

A date column stores only a calendar day, such as 2026-12-09. A datetime column stores both a day and a time. A date is good for birthdays, invoice dates and holidays. A datetime is good for events that happen at a specific time. Using a datetime for a birthday can shift the date when the zone changes.

## 33: What is a timezone-aware value and what is a naive value?

A timezone-aware value knows its zone or offset, so it means one exact moment. A naive value has no zone. For example, 2026-12-09 14:30 with no zone could be in any city. In Python these are called aware and naive. In JavaScript, a Date is always an instant, while a plain string may be naive.

## 34: What does the sign of a UTC offset mean?

A positive offset, such as +05:30, means the local time is ahead of UTC. A negative offset, such as -07:00, means the local time is behind UTC. If the local time is 12:00 at +05:30, UTC is 06:30. People often reverse the sign in code, so test with a known example.

## 35: Why are some UTC offsets not whole hours?

Some places use offsets like +05:30 for India, +05:45 for Nepal and +12:45 for Chatham Islands. These came from local decisions about time, often to match solar noon or a national identity. Never assume an offset is a multiple of one hour. Code that splits an offset into hours and minutes must handle the minutes too.

## 36: What is the problem with time zone abbreviations like PST or CET?

An abbreviation such as PST or CST can mean more than one zone. CST can mean China Standard Time, US Central Standard Time or Cuba Standard Time. Abbreviations also do not show DST rules clearly. Store IANA names instead, and only show abbreviations to users when the Intl API gives them.

## 37: What is an ISO week date?

ISO week dates give a year, a week number and a weekday, such as 2026-W50-3. Week 1 is the week that contains the first Thursday of the year. This means some dates in late December belong to week 1 of the next year, and some early January dates belong to the last week of the previous year. Use a library instead of writing this logic yourself.

## 38: How do you tell seconds from milliseconds in a Unix timestamp?

Look at the size of the number. A value around 1.8e9 is in seconds, which is around the year 2027. A value around 1.8e12 is in milliseconds. Many bugs happen when an API sends seconds and the client treats them as milliseconds, so the date ends up in 1970.

```javascript
function toMillis(ts) {
  // Values below 1e11 are treated as seconds, which covers dates up to the year 5138.
  return ts < 1e11 ? ts * 1000 : ts;
}
```

## 39: What does Date.UTC do?

Date.UTC builds a timestamp in milliseconds from UTC year, month, day and time parts. It does not use the local zone. Use it when you need a fixed UTC value from numbers, and remember that months are still zero-based.

```javascript
const ms = Date.UTC(2026, 11, 9, 14, 30); // December 9, 2026, 14:30 UTC
console.log(new Date(ms).toISOString());
```

## 40: How do you format a date as YYYY-MM-DD in JavaScript?

Do not use toISOString().slice(0, 10) for a local date. That method uses UTC, so a local date near midnight can become the previous or next day. Build the string from the local getters, or use a formatter that accepts a time zone.

```javascript
function localDateString(date) {
  const y = date.getFullYear();
  const m = String(date.getMonth() + 1).padStart(2, "0");
  const d = String(date.getDate()).padStart(2, "0");
  return `${y}-${m}-${d}`;
}
```

## 41: What is the difference between a duration and a point in time?

A point in time says when something happened, such as 2026-12-09T14:30Z. A duration says how long something lasts, such as 90 minutes or 2 months. A duration may depend on where you are measuring. Two months is not a fixed number of days, and 24 hours is not always one day when DST changes. Temporal has a separate Duration type for this reason.

## 42: What does the TZ environment variable do in Node.js?

The TZ variable sets the default time zone for the process. Node.js uses it for local time functions such as getHours and for Intl defaults. You can set it on the command line, for example TZ=UTC node app.js. Servers often run in UTC, but do not assume that. Check the value on your deployment target.

## 43: What does getTimezoneOffset return?

getTimezoneOffset returns the difference between UTC and local time in minutes, and the sign is the opposite of what you might expect. For a zone at UTC+1, the method returns -60. For a zone at UTC-5, it returns 300. The value also changes with DST, so it is different in summer and winter.

## 44: How do you get the user's time zone name in the browser?

Use Intl.DateTimeFormat().resolvedOptions().timeZone. It returns an IANA name such as "Europe/Lisbon" if the browser knows it. Send that name to your server when you need to show times in the user's zone later.

```javascript
const userZone = Intl.DateTimeFormat().resolvedOptions().timeZone;
console.log(userZone); // for example "America/Chicago"
```

## 45: What is the IANA time zone database?

The IANA time zone database, also called tzdata or the Olson database, is a public collection of time zone rules. It has zone names, offsets and DST rules for each place, and the history of changes since 1970 or earlier. Operating systems, browsers and Node.js use it, directly or through ICU. Keep it up to date, because governments do change rules.

## 46: How can you list the time zones that the runtime knows?

Use Intl.supportedValuesOf with the key "timeZone". It returns an array of IANA names that the runtime supports. The list depends on the runtime version, so older Node.js versions may return fewer names.

```javascript
const zones = Intl.supportedValuesOf("timeZone");
console.log(zones.includes("Europe/Berlin")); // true
```

## 47: What is the difference between a time zone and a locale?

A time zone decides the offset and DST rules for a place. A locale decides the language and format for text, such as month names, number separators and whether the week starts on Sunday or Monday. You often need both to show a date correctly to a user. A user in Canada might use the en-CA locale and the America/Toronto zone.

## 48: Why does the 12-hour or 24-hour clock matter for dates?

The clock format is only a display choice. The same instant can show as 2:30 PM or 14:30 depending on the locale and hour settings. Do not parse displayed times back into values. Store the instant, and use Intl with the hourCycle option or the hour12 option to show the clock format the user wants.

## 49: Why does the first day of the week vary?

In some countries the week starts on Sunday, and in others it starts on Monday. Some places use Saturday. Calendar widgets and reports need this setting. The locale data in Intl and some libraries knows the usual start day for each region, so you do not need to hard-code it in most apps.

## 50: What is the exp claim in a JWT, and why does it matter for time handling?

The exp claim is a Unix timestamp, in seconds, after which the token must not be accepted. The iat claim says when the token was issued. Both use UTC seconds, not milliseconds. If your server and the token issuer disagree about the current time, tokens can expire early or late, so many libraries allow a small clock skew.

# Moderate Questions (51-100)

## 51: How do DST changes cause a local time to be skipped or repeated?

In spring, clocks jump forward, so one hour of local time does not exist. For example, 02:30 on a spring change day in New York never happens. In autumn, clocks move back, so one hour repeats, and 01:30 happens twice. Code that assumes every local time maps to exactly one instant will break on these days.

## 52: How would you schedule a job at 02:30 on a DST change day?

You need a policy for the missing time. A common choice is to run the job at the first valid time after the gap, which is 03:00 in that example. For a repeated hour, choose the earlier or later occurrence and write it down. Most schedulers let you pick a zone, and they apply this policy for you. Test the job on the change dates for the zones you support.

## 53: Why is adding 24 hours not the same as moving to tomorrow?

A day with a DST change has 23 or 25 hours. If you add 24 hours to 10:00 on the day before the change, you may end at 11:00 or 09:00 local time. To move to the same wall clock time on the next calendar day, add one calendar day, not 24 hours. Temporal makes this difference clear with separate days and hours units.

```javascript
const zdt = Temporal.ZonedDateTime.from("2026-03-07T10:00[America/New_York]");
console.log(zdt.add({ days: 1 }).toString()); // 10:00 on March 8, local wall clock
console.log(zdt.add({ hours: 24 }).toString()); // 11:00 local time on March 8
```

## 54: How do you store a weekly meeting at 09:00 that must stay at 09:00 local time?

Store the local time of day, the zone name and the recurrence rule, not a fixed UTC time. For example, store 09:00, America/New_York and a weekly rule for Monday. Then calculate each instance in that zone. If you store only the UTC time, the meeting moves by an hour when DST starts or ends.

## 55: What is the difference between storing UTC and storing local time plus a zone ID?

Storing UTC gives you a fixed instant, which is good for logs, ordering and past events. Storing local time plus a zone ID keeps the intended wall clock time, which is good for future events that should follow local rules. Many systems store both: the UTC instant for querying and the local time with zone for display and future planning.

## 56: How does PostgreSQL timestamptz differ from timestamp?

timestamptz stores an instant. PostgreSQL converts the input to UTC when it saves the value, and it converts back to the session's zone when it shows the value. timestamp without time zone stores the digits you give it, with no zone attached. Use timestamptz for events. Use timestamp only for values that are local by definition and have no zone.

```sql
SET TIME ZONE 'America/New_York';
SELECT '2026-12-09 09:00'::timestamptz;   -- stored as 14:00 UTC
SELECT '2026-12-09 09:00'::timestamp;     -- stored as-is, no zone
```

## 57: How do you store dates in MongoDB?

MongoDB has a Date type that stores milliseconds since the Unix epoch in UTC. The driver turns a JavaScript Date into this type and back. Mongo does not keep a zone with the value, so store the user's zone in another field if you need local display or recurrence.

```javascript
// "events" is a collection handle from a connected MongoClient.
async function saveEvent(events) {
  await events.insertOne({
    startsAt: new Date("2026-12-09T14:30:00Z"),
    zone: "Europe/Paris",
  });
}
```

## 58: How do you store a date of birth?

Store it as a plain calendar date with no time and no zone. In SQL, use a date type. In JavaScript, a string such as 1990-05-17 is a good format. A timestamp would shift the date for users in some zones, which is wrong for a birthday. Compute the age from the local date, not from the instant.

## 59: How do you format a UTC instant in a specific zone with Intl?

Pass the timeZone option to Intl.DateTimeFormat. The instant stays the same, and the formatter does the conversion. You do not need to shift the Date object yourself.

```javascript
const instant = new Date("2026-12-09T14:30:00Z");
const fmt = new Intl.DateTimeFormat("en-GB", {
  timeZone: "Asia/Tokyo",
  dateStyle: "medium",
  timeStyle: "short",
});
console.log(fmt.format(instant)); // "9 Dec 2026, 23:30"
```

## 60: How do you format a date in a fixed zone in Node.js without a library?

Use Intl.DateTimeFormat with a timeZone option and the locale you want. Node.js ships full ICU data by default, so the names and zones are correct for most work. Reuse the formatter instead of creating a new one for each date, because creating a formatter costs time.

## 61: What is the Year 2038 problem?

Many systems store Unix time as a signed 32-bit integer. The largest value that fits is 2147483647, which is 2038-01-19T03:14:07Z. After that moment the value overflows. JavaScript numbers are 64-bit floats, so JS dates are not affected. Native code, old database columns and embedded devices may be.

## 62: How do you parse a date in a custom format with Luxon?

Use DateTime.fromFormat with a format string and a zone option. Luxon uses Unicode-style tokens, so dd means two-digit day and MM means two-digit month. It returns an object, and you check isValid before you use it.

```javascript
const { DateTime } = require("luxon");
const d = DateTime.fromFormat("09/12/2026 14:30", "dd/MM/yyyy HH:mm", {
  zone: "Europe/Berlin",
});
if (d.isValid) console.log(d.toISO());
```

## 63: How do you convert a time to another zone with Luxon?

Parse or create the DateTime, then call setZone with the target IANA name. The instant does not change. Only the zone used for the fields changes.

```javascript
const { DateTime } = require("luxon");
const ny = DateTime.fromISO("2026-12-09T09:00", { zone: "America/New_York" });
console.log(ny.setZone("Asia/Kolkata").toFormat("yyyy-MM-dd HH:mm ZZZZ"));
```

## 64: How do you do date math with date-fns and handle time zones?

date-fns works on local dates, with functions such as addDays, differenceInCalendarDays and startOfDay. For time zones, use date-fns-tz, which provides toZonedTime, fromZonedTime and formatInTimeZone. Use the core functions for local time in the browser, and the tz helpers when the zone is not the one on the machine.

```javascript
const { addDays, format } = require("date-fns");
const { formatInTimeZone } = require("date-fns-tz");
const next = addDays(new Date(), 1);
console.log(formatInTimeZone(next, "Europe/London", "yyyy-MM-dd HH:mm zzz"));
```

## 65: What is Temporal.PlainDate and when do you use it?

Temporal.PlainDate holds a calendar date with no time and no zone, such as 2026-12-09. Use it for birthdays, due dates and holidays. It supports arithmetic with days, months and years, and it does not know about DST.

```javascript
const due = Temporal.PlainDate.from("2026-12-09");
console.log(due.add({ months: 1 }).toString()); // "2027-01-09"
```

## 66: How do you get the current instant with Temporal?

Call Temporal.Now.instant(). It returns a Temporal.Instant for the current moment, with no zone. Convert it to a zone only when you show it to a user or need calendar fields.

```javascript
const now = Temporal.Now.instant();
console.log(now.epochMilliseconds);
```

## 67: How do you get the current date and time in the local zone with Temporal?

Call Temporal.Now.zonedDateTimeISO() with no argument for the runtime's default zone, or pass a zone name. Temporal.Now.timeZoneId() returns the default zone name. Use the zone argument when the user's zone is known from their profile.

```javascript
const here = Temporal.Now.zonedDateTimeISO();
const tokyo = Temporal.Now.zonedDateTimeISO("Asia/Tokyo");
console.log(here.timeZoneId, tokyo.hour);
```

## 68: How do you create a Temporal.ZonedDateTime?

Use Temporal.ZonedDateTime.from with a string that has a bracketed zone name at the end. The bracket is the IANA zone, and the offset before it is optional but checked when present. The bracket form keeps the zone, so arithmetic respects DST.

```javascript
const meeting = Temporal.ZonedDateTime.from(
  "2026-12-09T09:00[America/New_York]",
);
console.log(meeting.offset); // "-05:00"
```

## 69: How does Temporal add a month to a date near the end of the month?

By default, Temporal constrains the result to a valid date. Adding one month to January 31 gives February 28 in a non-leap year. You can change this with the overflow option, using "reject" to throw an error instead. Choose the rule based on what your business needs.

```javascript
const jan31 = Temporal.PlainDate.from("2027-01-31");
console.log(jan31.add({ months: 1 }).toString()); // "2027-02-28"
```

## 70: What is the difference between adding days and adding hours to a ZonedDateTime?

Adding days keeps the wall clock time and follows the calendar. Adding hours adds exact elapsed time. On a DST change day, these two give different results, as shown earlier. Pick days for "same time tomorrow" and hours for "one hour later" in real elapsed time.

## 71: How do you compare two Temporal values?

Each type has a static compare function that returns -1, 0 or 1. Use it for sorting. Do not use the == operator, because objects compare by reference. Temporal values of the same type can be sorted with compare directly.

```javascript
const a = Temporal.PlainDate.from("2026-12-09");
const b = Temporal.PlainDate.from("2026-11-30");
console.log(Temporal.PlainDate.compare(a, b)); // 1
const dates = [a, b].sort(Temporal.PlainDate.compare);
```

## 72: How do you get the difference between two dates in Temporal?

Call until or since on one value and pass the other. The result is a Temporal.Duration. Set largestUnit to control the output, such as "days" or "months". Without it, Temporal picks a sensible default for the type.

```javascript
const start = Temporal.PlainDate.from("2026-01-15");
const end = Temporal.PlainDate.from("2026-12-09");
console.log(start.until(end, { largestUnit: "months" }).toString());
```

## 73: What does the disambiguation option do in Temporal?

When a local time falls in a DST gap or repeats, the disambiguation option decides which instant you get. The values are "compatible", "earlier", "later" and "reject". The default, "compatible", matches how JavaScript Date behaves: it moves a gap time forward and picks the earlier instant for a repeated time. Use "reject" when you want an error for ambiguous input.

```javascript
const gap = Temporal.ZonedDateTime.from("2026-03-08T02:30[America/New_York]", {
  disambiguation: "reject",
});
```

## 74: How do you turn a JavaScript Date into a Temporal.Instant?

Use Temporal.Instant.fromEpochMilliseconds with the Date's getTime value. The result is an instant with no zone, which you can convert to a zone when needed. This is a simple bridge while old code still uses Date.

```javascript
const legacy = new Date("2026-12-09T14:30:00Z");
const instant = Temporal.Instant.fromEpochMilliseconds(legacy.getTime());
console.log(instant.toString()); // "2026-12-09T14:30:00Z"
```

## 75: How do you parse an ISO string into a Temporal.Instant?

Call Temporal.Instant.from with a string that ends in Z or an offset. Temporal does not accept a string without a zone for an instant, which is safer than Date. Use PlainDateTime if the string has no zone and you want to keep it that way.

```javascript
const i = Temporal.Instant.from("2026-12-09T14:30:00Z");
console.log(i.epochMilliseconds);
```

## 76: How do you convert a Temporal.ZonedDateTime to another zone?

Call withTimeZone with the new zone name. The instant stays the same, and the wall clock fields change. This is the Temporal version of Luxon's setZone.

```javascript
const ny = Temporal.ZonedDateTime.from("2026-12-09T09:00[America/New_York]");
console.log(ny.withTimeZone("Asia/Kolkata").toString());
```

## 77: How do you get the offset of a zone at a particular instant?

Use Temporal.TimeZone with the zone name and call getOffsetStringFor with an instant. The offset depends on the instant, so pass the exact moment. Do not assume one offset per zone for a whole year.

```javascript
const tz = Temporal.TimeZone.from("Europe/Berlin");
const summer = Temporal.Instant.from("2026-07-01T12:00:00Z");
console.log(tz.getOffsetStringFor(summer)); // "+02:00"
```

## 78: How do you calculate a recurring event that repeats monthly on the same day in Temporal?

Keep the start as a PlainDate or ZonedDateTime, then add one month for each occurrence from the original start, not from the last result. Adding from the last result drifts. For example, from January 31 with repeated monthly steps, you get February 28, then March 28, which loses the 31st. Computing each occurrence as start plus n months keeps the original day when possible.

```javascript
const start = Temporal.PlainDate.from("2027-01-31");
for (let n = 0; n < 4; n++) {
  console.log(start.add({ months: n }).toString());
}
// 2027-01-31, 2027-02-28, 2027-03-31, 2027-04-30
```

## 79: What is an RRULE and where is it used?

An RRULE is a line from the iCalendar standard (RFC 5545) that describes a repeating event. For example, FREQ=WEEKLY;BYDAY=MO,WE;COUNT=10 means every Monday and Wednesday, ten times. Calendar apps, Google Calendar exports and many scheduling libraries use RRULE. Parse it with a library, because the rules have many edge cases.

## 80: Which library helps with RRULE in JavaScript?

The rrule package is a common choice. You build a rule with options such as freq, dtstart and tzid, then ask it for the occurrences between two dates. Check the package docs for the current version, since the API and time zone support have changed over time. Always pass a time zone for events that should stay at the same local time.

## 81: What is the difference between a floating event and a fixed-instant event in a calendar?

A floating event happens at the same local time in whatever zone the attendee is in, such as a 9:00 breakfast. A fixed-instant event happens at one moment for everyone, such as a product launch at a given UTC time. iCalendar marks floating times without a zone. Pick the type that matches how the business thinks about the event.

## 82: How do you handle a meeting when a user moves to a different zone?

If the meeting is floating or stored with a zone, the displayed time changes to the local time in the new zone, which is correct for a local event. If it is a fixed instant, the displayed time changes too, but the moment does not. Decide which behavior your product needs, and make the rule clear in the UI. Many teams store the organizer's zone and show the time in the viewer's zone.

## 83: How do you check if two date ranges overlap?

Two ranges overlap when the start of each one is before the end of the other. Use half-open ranges, where the end is not included, so back-to-back meetings do not count as overlapping. Compare with the same type and zone on both sides.

```javascript
function overlaps(aStart, aEnd, bStart, bEnd) {
  // Half-open ranges: [start, end)
  return aStart < bEnd && bStart < aEnd;
}
```

## 84: What is a business day calculation and why is it hard?

A business day skips weekends and holidays, and holidays depend on the country and sometimes the region. Adding five business days to a date requires a calendar of holidays and a rule for weekends. Store holidays per region and version the calendar, because governments add or move holidays. Libraries such as date-fns and Temporal do not include holiday data by default.

## 85: How do you find the last day of the month in JavaScript?

Create a Date for the first day of the next month and subtract one day, or use the zero day trick with the local constructor. Date with day 0 gives the last day of the previous month. The same idea works with Temporal.PlainDate using with and daysInMonth.

```javascript
function lastDayOfMonth(year, monthOneBased) {
  return new Date(year, monthOneBased, 0).getDate();
}
console.log(lastDayOfMonth(2028, 2)); // 29, because 2028 is a leap year
```

## 86: How do you check for a leap year?

A year is a leap year if it is divisible by 4, except years divisible by 100 that are not also divisible by 400. You can write this yourself, but date libraries and Temporal provide inLeapYear and similar properties. Use the library version so the rule stays correct across calendars.

```javascript
const isLeap = Temporal.PlainDate.from("2028-06-01").inLeapYear;
console.log(isLeap); // true
```

## 87: What are non-Gregorian calendars and how does Temporal handle them?

Many people use other calendars, such as the Hijri, Hebrew, Japanese or Buddhist calendars. Temporal lets you attach a calendar to a PlainDate, for example "islamic-umalqura" or "japanese". The calendar changes how year, month and day are read, but the underlying day count does not change. Use the calendar that the user expects in your UI.

```javascript
const d = Temporal.PlainDate.from({
  year: 2026,
  month: 12,
  day: 9,
  calendar: "japanese",
});
console.log(d.eraYear, d.era);
```

## 88: How does Intl.DateTimeFormat help with calendars?

The calendar option in Intl.DateTimeFormat tells the formatter to use a non-Gregorian calendar, such as "hebrew" or "chinese". The formatter then prints the date in that calendar's names and numbers. Use this for display, and keep the stored value in a standard form such as UTC or ISO.

## 89: What is the difference between a relative time and an absolute time in the UI?

An absolute time is a fixed date and clock time, such as "Dec 9, 14:30". A relative time is a phrase like "3 hours ago" or "in 2 days". Intl.RelativeTimeFormat formats relative phrases in any locale. Use absolute times for schedules and relative times for recent activity.

```javascript
const rtf = new Intl.RelativeTimeFormat("en", { numeric: "auto" });
console.log(rtf.format(-1, "day")); // "yesterday"
console.log(rtf.format(3, "hour")); // "in 3 hours"
```

## 90: How do you show a timestamp that updates as the time passes, such as "5 minutes ago"?

Compute the difference between now and the instant, pick the largest sensible unit, and format it with Intl.RelativeTimeFormat. Refresh on a timer that matches the unit: every few seconds for seconds, every minute for minutes, and rarely for days. Do not set a timer every 100 milliseconds for every item on the page.

## 91: How do you handle a date that a user typed in a form?

Read the value as a plain date string, then build a PlainDate or a ZonedDateTime with the user's zone. Do not use new Date with a locale string, since the browser's parser varies. Validate the value with a schema, and show a clear error when it is not valid. Store the result in UTC or as a calendar date, depending on the field.

## 92: What is the Date input element in HTML and what value does it give?

The input type date gives a value in the form YYYY-MM-DD, with no time and no zone. The input type datetime-local gives a value with a time but no zone, such as 2026-12-09T14:30. Neither includes an offset. Convert them with the user's zone before you store them as instants.

## 93: How do you sort dates that come from different time zones?

Convert each value to an instant first, then sort by the instant. Sorting by the local wall clock text gives wrong results across zones and DST changes. With Temporal, use Temporal.Instant.compare or ZonedDateTime.compare, which compares the instant.

```javascript
const items = [
  Temporal.ZonedDateTime.from("2026-12-09T09:00[Asia/Tokyo]"),
  Temporal.ZonedDateTime.from("2026-12-09T01:00[Europe/London]"),
];
items.sort(Temporal.ZonedDateTime.compare);
```

## 94: What does Temporal.Duration.round do?

It rounds a duration to a chosen unit, using a rounding mode such as halfExpand or floor. This is useful for display, such as showing "about 2 hours". Pass smallestUnit and optionally relativeTo when the duration has months or days, because their length depends on the start date.

```javascript
const d = Temporal.Duration.from({ hours: 2, minutes: 37 });
console.log(
  d.round({ smallestUnit: "hours", roundingMode: "halfExpand" }).toString(),
);
// "PT3H"
```

## 95: How do you test the time zone of a deployed server?

Run a small script that prints the instant, the zone name and the local offset, then compare it to what you expect. Check the TZ environment variable and the operating system setting. Containers often run in UTC, which is fine if your code always uses UTC or explicit zones. A quick check on startup can prevent surprises.

```javascript
console.log({
  now: new Date().toISOString(),
  zone: Intl.DateTimeFormat().resolvedOptions().timeZone,
  offsetMinutes: new Date().getTimezoneOffset(),
});
```

## 96: Why should a server avoid depending on the local time zone?

A server may run in different zones in different regions, and a developer's laptop may be in another zone. Code that uses local getters gives different results on each machine. Store and compute in UTC on the server, and convert to a zone only in the presentation layer. This makes behavior the same everywhere.

## 97: How do you log timestamps so they can be compared across servers?

Log the ISO string in UTC with milliseconds, for example 2026-12-09T14:30:00.123Z. Use the same format in every service. Include the request ID so you can join logs from different systems. Avoid local time in logs, unless the log is only for a single developer on a single machine.

## 98: How do you handle a cron job that should run in a user's local time?

Store the cron expression with the zone name, such as "0 9 * * *" with Europe/Berlin. The scheduler then computes the next run in that zone, so DST changes do not shift the job by an hour. Check that your scheduler supports zones. Many schedulers use UTC only, and you must convert the expression yourself in that case.

## 99: What happens to a cron job at a DST change?

For a spring gap, a job at 02:30 may not run that day, or it may run right after the gap, depending on the scheduler. For an autumn repeat, a job may run twice. Good schedulers have a rule for this and document it. Look at the documentation for your scheduler, and decide whether running twice or skipping is acceptable for the job.

## 100: How do you design a scheduling feature that handles time zones well?

Store the user's intended local time and zone for recurring events, and store the UTC instants for each occurrence that is computed. Compute occurrences on demand for a time window, rather than storing millions of rows. Show times in the viewer's zone. Test around DST dates, leap years, month ends and zones with half-hour offsets.

# Advanced Questions (101-150)

## 101: How does the IANA database reach a JavaScript runtime?

Node.js bundles ICU data, which includes time zone rules, and V8 uses it for Intl and Date local time. Browsers use their own copy of tzdata, shipped with the browser or the operating system. Because the copies can differ, two environments can disagree about a zone rule for a recent year. You can check the version of the data with the runtime's ICU and tzdata versions, and update the runtime when a rule changes.

## 102: How does JavaScript Date decide the local zone for old dates?

Local time for a Date uses the zone rules for the date you ask about, so historical offsets apply. Some zones had local mean time before standard time was adopted, with odd offsets that include seconds. Those odd offsets are real, and they can make comparisons between old and new values surprising. Store old historical values in UTC to avoid mixing rules.

## 103: What does the ECMAScript spec say about Date and local time?

The spec defines a Date as a time value in milliseconds, with a range of 8.64e15 ms. It defines the local time zone as an implementation detail, but it requires the offset to be consistent with the host's rules. Parsing of non-standard strings is implementation-specific, which is why the same string can parse differently across engines. Prefer ISO strings with explicit offsets.

## 104: How does Temporal represent a ZonedDateTime internally?

A ZonedDateTime holds an exact instant in nanoseconds (as a BigInt internally) plus a time zone and a calendar. The calendar fields are derived from the instant and the zone when you read them. This is why ZonedDateTime arithmetic can respect DST, while PlainDateTime has no instant at all. The design avoids the single number trick of Date and keeps more precision.

## 105: What is the difference between Temporal.PlainDateTime and Temporal.ZonedDateTime for storage?

PlainDateTime is a wall clock value with no zone, so it can represent a time that does not exist in a zone, like a DST gap. ZonedDateTime is always a real instant in a zone. For a recurring event, you often store PlainDateTime plus the zone name, then resolve it to a ZonedDateTime for each occurrence. This lets you handle gap and repeat rules explicitly.

## 106: How do you resolve a PlainDateTime to an instant in a specific zone?

Call toZonedDateTime with the zone and pass disambiguation when needed. The method maps the local time to an instant, using the chosen rule for gaps and repeats. The default follows the same compatible rule as before, but you can choose "earlier", "later" or "reject".

```javascript
const local = Temporal.PlainDateTime.from("2026-11-01T01:30");
const zdt = local.toZonedDateTime("America/New_York", {
  disambiguation: "earlier",
});
console.log(zdt.toInstant().toString());
```

## 107: What is leap second smearing and why do cloud providers use it?

Leap second smearing spreads the extra second over a longer window, such as 24 hours, by making each second slightly longer. Clocks never show 23:59:60, which keeps software that assumes 60 seconds per minute from breaking. Google and some other providers smear. Smearing means the clock is not exactly UTC during the window, so mixing smeared and non-smeared servers can cause small offsets.

## 108: How do leap seconds affect timestamps in logs and distributed systems?

Unix time repeats a value during a leap second, so two events can get the same timestamp or time can appear to go back by one second. Systems that use the leap second handling of the kernel may show a jump. Ordering events across machines needs care. Use monotonic clocks for durations and a sequence number for ordering, and do not rely on wall clock time alone.

## 109: What is a monotonic clock and when should you use it?

A monotonic clock only moves forward, and it is not affected by NTP corrections or manual changes to the system time. Use it to measure durations, timeouts and intervals. In Node.js, process.hrtime.bigint() and performance.now() are monotonic. Do not use Date.now() to measure elapsed time in a service, because it can jump.

```javascript
const start = process.hrtime.bigint();
// ... work ...
const elapsedMs = Number(process.hrtime.bigint() - start) / 1e6;
console.log(`took ${elapsedMs.toFixed(1)} ms`);
```

## 110: What is clock skew and how do you handle it between services?

Clock skew is the difference between the clocks of two machines. Even with NTP, skew of tens of milliseconds is common. If a token expires based on one server's clock, another server may reject it early or late. Set a small tolerance for expiry checks, keep NTP running, and avoid designs that need exact ordering from wall clocks.

## 111: How do you store time-series data with timestamps in a database?

Store the instant as a UTC timestamp with millisecond or nanosecond precision, and index it. Partition tables by time range, such as one partition per day, so old data can be dropped quickly. Use the database's native timestamp type rather than a string. Keep the time zone out of the value, and convert in queries or in the client.

## 112: How does the precision of a timestamp type affect your data?

Some types store seconds, some microseconds and some nanoseconds. PostgreSQL timestamptz stores microseconds, so a nanosecond value from your code is rounded. MySQL datetime has precision set per column, such as datetime(3) for milliseconds. If two events differ by less than the precision, they can compare equal, so pick the precision that fits your ordering needs.

## 113: What problems come from storing timestamps as strings?

String timestamps can use different formats, offsets and zones, and the database cannot index or compare them correctly. A string like "12/09/2026" is read differently in different locales. Sorting by string works only for one fixed ISO format with the same offset. Use a native date type, or an ISO 8601 UTC format if the store has no date type.

## 114: How do you design an API that accepts dates from clients?

Accept ISO 8601 strings with an explicit offset or Z for instants, and a plain YYYY-MM-DD for dates. Reject values without a zone when the field needs an instant. Document the format in the API spec, and write a test with a DST date. Return values in UTC with Z, and include the zone name in a separate field if the client needs it for display.

## 115: How do you handle ambiguous local times that come from a form with no zone?

Ask the user for the zone, or use the zone from the user's profile or the browser. Do not guess a zone on the server from the request IP, since that can be wrong. If the local time falls in a DST repeat, show both options or pick a rule and label it in the UI. Record the chosen zone with the saved value.

## 116: How do you test code that depends on the current time?

Inject a clock instead of calling Date.now or new Date directly. Pass a function that returns the current instant, and use a fixed value in tests. This makes the test repeatable and avoids flaky boundaries near midnight. Jest and Vitest also offer fake timers, which control Date and timers, but an injected clock is clearer.

```javascript
function createInvoice(amount, clock = () => new Date()) {
  return { amount, createdAt: clock().toISOString() };
}

const fixed = () => new Date("2026-12-09T14:30:00Z");
console.log(createInvoice(40, fixed).createdAt); // "2026-12-09T14:30:00.000Z"
```

## 117: How do you use fake timers to test a DST change?

Set the system zone for the test, or inject a zone into your code, and set the fake clock to a time just before a DST change. Then advance the clock across the change and check the result. Node.js reads the TZ variable when the process starts, so for a unit test you usually run the test process with the TZ variable set, rather than changing it mid-run.

```javascript
// Run with: TZ=America/New_York node --test
const { test } = require("node:test");
const assert = require("node:assert");

test("local hour on the spring change day", () => {
  const d = new Date(2026, 2, 8, 1, 59); // March 8, 2026, 01:59 local (before the jump)
  const later = new Date(d.getTime() + 60 * 60 * 1000); // one real hour later
  assert.strictEqual(later.getHours(), 3); // 03:59 EDT, because 02:00 to 03:00 was skipped
  assert.strictEqual(later.getMinutes(), 59);
});
```

## 118: How would you test a recurring event that crosses a DST boundary?

Pick a start date near the change, such as the Sunday before a DST shift, and generate several occurrences. Check that the local time stays the same, and the UTC instant moves by an hour. Include the change day itself and the day after. Run the same test for a zone in the southern hemisphere, because its DST dates are different.

## 119: What is the difference between test time and wall clock time in CI?

CI runners often use UTC, while developers use local zones. A test that passes on a laptop may fail in CI if it depends on local midnight or a zone name. Set TZ explicitly in the test script, and make tests use fixed zones. This keeps results the same on every machine.

## 120: How do you handle a date that is parsed by a third-party library with an unknown format?

Do not trust the library's default parse for user or third-party data. Use an explicit format string, check the result for validity, and reject values outside a sane range. Log the raw input, because parse errors are hard to debug without it. Many incidents come from a parser that guessed the day and month order.

## 121: What is the cost of creating many Intl.DateTimeFormat objects?

Creating a formatter is expensive, because the runtime loads locale and zone data and builds an internal model. Reusing one formatter for many values is much faster than creating one per value. Cache formatters by the locale and options key, and do not put them in a hot loop without caching.

```javascript
const formatterCache = new Map();

function getFormatter(locale, timeZone) {
  const key = `${locale}|${timeZone}`;
  if (!formatterCache.has(key)) {
    formatterCache.set(
      key,
      new Intl.DateTimeFormat(locale, {
        timeZone,
        dateStyle: "medium",
        timeStyle: "short",
      }),
    );
  }
  return formatterCache.get(key);
}
```

## 122: How do you format a range of dates correctly with Intl?

Use Intl.DateTimeFormat.prototype.formatRange, which prints a compact range such as "Dec 9 - 12, 2026" in the right locale. It is better than joining two formatted strings by hand. Pass both dates and the same options, and make sure both are in the same zone.

```javascript
const fmt = new Intl.DateTimeFormat("en-US", {
  dateStyle: "medium",
  timeZone: "UTC",
});
const start = new Date("2026-12-09T00:00:00Z");
const end = new Date("2026-12-12T00:00:00Z");
console.log(fmt.formatRange(start, end));
```

## 123: How does Intl.DateTimeFormat.formatToParts help with custom UIs?

formatToParts returns an array of pieces, each with a type such as "day", "month", "literal" or "hour". This lets you build a UI with the parts in a custom layout, such as a date picker, while still using the locale order. Do not assume the position of the month or the day in the string, since that order changes by locale.

## 124: What are the limits of Intl.DateTimeFormat for time zone names?

The timeZoneName option can give short names like "PST" or long names like "Pacific Standard Time", depending on the locale. Some zones share names, and short names can be missing for many zones. For a clear label, show the offset or the IANA zone for the user, or use a library that uses the CLDR data for the zone.

## 125: How does Node.js handle small ICU builds?

Some Node.js builds use a small ICU, which includes only English data. In that case, Intl formatting for other locales falls back to English or gives poor results. Check process.versions.icu and run Intl.DateTimeFormat with a non-English locale in a smoke test. Official Node.js builds ship full ICU data.

## 126: What is the Temporal.TimeZone.getNextTransition method used for?

It returns the next time the zone changes its offset after a given instant, which is the next DST change or a historical rule change. Use it to show a warning before a change, or to test code near the change. The method is part of the zone API, so it avoids hard-coded DST dates.

```javascript
const tz = Temporal.TimeZone.from("America/New_York");
const now = Temporal.Now.instant();
const next = tz.getNextTransition(now);
console.log(next?.toString());
```

## 127: How do you migrate a database from local time to UTC?

Add a new UTC column, fill it with a conversion that uses the stored zone for each row, and verify the results. Use the original zone for each row, not the server's zone, since the server zone may be wrong. Switch the application to the new column, then drop the old column in a later release. Test with rows around DST changes, because a bad conversion can shift a meeting by an hour.

## 128: What does a conversion without the zone do to historical data?

If the old data has local times with no zone, you cannot know the exact instant. You need an external source, such as the user's profile zone at the time, or the event's own zone field. A common mistake is to assume the server's zone for all rows. Record the assumption, and mark the rows as uncertain if the source is not known.

## 129: How do you index date columns for range queries?

Create a B-tree index on the timestamp column, and query with a half-open range such as created_at >= start AND created_at < end. The half-open form avoids double counting at the boundary. For a day query in a user's zone, convert the local day to a UTC range first, then use that range in the query.

```sql
-- Events on December 9, 2026 in New York (UTC-5 in winter)
SELECT * FROM events
WHERE created_at >= '2026-12-09 05:00:00+00'
  AND created_at <  '2026-12-10 05:00:00+00';
```

## 130: How do you group events by local day in SQL?

Convert the timestamp to the zone in the query, then group by the converted date. In PostgreSQL, use AT TIME ZONE. The query must use the zone the report needs, and the result changes if the zone changes, so store the zone in the report config.

```sql
SELECT (created_at AT TIME ZONE 'America/New_York')::date AS local_day,
       COUNT(*) AS total
FROM events
GROUP BY local_day
ORDER BY local_day;
```

## 131: Why can a daily report count be wrong for one day each year?

On a DST change day, the local day has 23 or 25 hours. If the report uses fixed 24-hour buckets in UTC, the buckets do not match the local day. Use the zone-aware day boundaries from the database or from the zone rules, and make the report explain its buckets. Test the report on the change dates.

## 132: How do you handle a time zone change for a user who is traveling?

Keep the user's home zone for their settings, such as work hours, and show times in their current zone when they travel only if the product needs it. Detect a change from the device or browser, but ask before changing the stored preference. A traveler may want the home zone for meetings and the local zone for reminders, so support both.

## 133: How do you compute a deadline like "5 business days after the order" across zones?

Pick the zone that the business uses for the deadline, which is often the warehouse or the legal entity zone. Count business days in that zone using a holiday calendar for that region. Store the resulting deadline as an instant, and keep the rule and the zone so the result can be explained later.

## 134: What is the difference between a sliding window and a fixed window for rate limits in time terms?

A fixed window resets at a clock boundary, such as the top of the hour, and a sliding window counts recent events. A fixed window that uses local time boundaries can reset at odd times on DST days. Use UTC boundaries or monotonic elapsed time for rate limits, since these do not jump.

## 135: How do you calculate an age in years exactly?

Compare the birth date and today's date as calendar dates in one zone. Subtract the years, then subtract one more if the birthday has not happened yet this year. Do not divide the difference in milliseconds by a year length, because leap years and leap days make that inaccurate.

```javascript
function ageOn(birthDate, today) {
  // birthDate and today are Temporal.PlainDate values in the same calendar
  let age = today.year - birthDate.year;
  const birthdayPassed =
    today.month > birthDate.month ||
    (today.month === birthDate.month && today.day >= birthDate.day);
  if (!birthdayPassed) age -= 1;
  return age;
}
```

## 136: What is the risk of using floats for durations or time arithmetic?

JavaScript numbers are binary floats, so adding many fractional seconds can drift. For most apps, milliseconds as integers are fine. For billing or precise timers, use integers for the smallest unit, such as nanoseconds in BigInt or integer milliseconds. Avoid dividing and multiplying timestamps with decimals, and round at the end.

## 137: How does Temporal.Instant use BigInt, and when does that matter?

Temporal.Instant stores nanoseconds since the epoch, and it exposes epochNanoseconds as a BigInt. You get full precision without floating point rounding. Use epochNanoseconds for exact math and epochMilliseconds when you need a number for an older API. Converting down to milliseconds drops the sub-millisecond part.

```javascript
const i = Temporal.Instant.from("2026-12-09T14:30:00.123456789Z");
console.log(i.epochNanoseconds); // a BigInt with the full precision
console.log(i.epochMilliseconds); // 1796826600123 (integer, sub-ms dropped)
```

## 138: What are the security concerns with dates?

Dates can be used to bypass access rules, such as a token that is accepted for an hour too long because of a clock error. Attackers can also send far-future dates to fill a database or break reports. Validate date ranges on input, enforce expiry on the server, and use monotonic time for lock timeouts. Log the server time and the client time together when investigating abuse.

## 139: How do you prevent a replay attack that depends on timestamps?

Include a nonce or a unique ID with the timestamp, and store used IDs for the window of acceptance. A timestamp alone can be replayed inside the allowed window. Keep the window short, such as five minutes, and reject values far in the future. Make sure the server clock is synced, or the window will be wrong.

## 140: How do you choose between UTC storage and zone storage for a scheduling system?

Store the UTC instant for each occurrence because it is simple to query and sort. Store the intended local time, the zone and the rule as the source of truth for recurring events. Recompute occurrences when the zone rules change, using the latest tzdata. Document the rule, and run a job that flags events whose stored instants no longer match their rule after a tzdata update.

## 141: How do you handle a tzdata update that changes a zone's rules?

A government can change DST dates with little notice. After a tzdata update, future instants that depend on the old rule may move. Store the rule and zone, not only the instant, so you can recompute. Update the runtime, run a check that compares stored instants to recalculated ones, and notify users of meetings that changed.

## 142: How does Temporal help with deterministic date logic compared to Date?

Temporal types make the intent explicit: PlainDate has no zone, ZonedDateTime has one, and Instant has none. Arithmetic on PlainDate never depends on the machine's zone. Temporal also has no mutable Date objects, so functions do not change values by accident. The result is code that is easier to reason about and to test.

## 143: How does Temporal handle a Date object with the zone of the machine?

Temporal.Now.timeZoneId returns the zone that the runtime uses by default, and the default is taken from the environment. Passing that zone name explicitly is better in server code and tests. A function that takes a zone argument can be tested with different zones without changing the process settings.

## 144: How do you round a Temporal.ZonedDateTime to the start of the day?

Use round with smallestUnit set to "day" on the ZonedDateTime. This works in the zone, so it respects DST days that are 23 or 25 hours long. Use startOfDay when you need the first instant of the day, which may not be midnight in zones where DST starts at midnight.

```javascript
const zdt = Temporal.ZonedDateTime.from("2026-12-09T15:45[Europe/Paris]");
console.log(zdt.startOfDay().toString());
```

## 145: What is the problem with midnight on some DST days?

In some zones, DST starts at midnight, so midnight does not exist on that day. Code that calls setHours(0, 0, 0, 0) can get an unexpected time. Temporal's startOfDay handles this and returns the first valid instant. Test the start of day on the known zones that change at midnight, such as parts of South America.

## 146: What is the Date constructor behavior with out-of-range fields?

Date fields that are out of range roll over. new Date(2026, 12, 1) gives January 1, 2027, and new Date(2026, 1, 31) gives March 3 or March 2, depending on leap years. This can hide bugs when input is wrong. Validate the fields before you create a Date, or use Temporal, which throws for out-of-range fields by default.

```javascript
const rolled = new Date(2026, 1, 31);
console.log(rolled.getMonth()); // 2 (March), not February
```

## 147: How do you design a time-aware caching strategy?

Include the zone or locale in the cache key when the output depends on them. Set expiry in absolute instants, not in local time. For values that change at a known time, such as a daily price at midnight in a zone, expire at the next transition instant. Avoid caching a formatted string across zones.

## 148: How would you build a shared calendar for teams in many zones?

Store events as instants with the organizer's zone and rule. Show each viewer the time in their zone, and mark events outside working hours. Use a month or week view that is built from zone-aware day boundaries, and test around DST weeks. Let users pick a home zone, and make it clear whether an event is floating or fixed.

## 149: How do you explain a time-related bug to a team after it is fixed?

Name the exact input, the zone, the instant and what the code computed. Show the difference between the wall clock time and the instant, and say which rule failed, such as adding 24 hours across a DST change. Add a regression test with that input, and document the rule in the code comments or the design notes so the next person does not repeat it.

## 150: What checklist do you use when reviewing code that handles dates and time zones?

Check that every stored value has a clear type: instant, zone, or calendar date. Check that the code does not use the server's local zone, does not add 24 hours where it means one day, and does not parse strings without a zone. Check that tests cover a DST change, a month end, a leap day and a zone with a half-hour offset. Check that the code uses monotonic time for durations and that logs show UTC.
