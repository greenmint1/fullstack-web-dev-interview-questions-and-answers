# node-cron and Agenda Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. node-cron answers target version 4.6.0, the current release on npm. Agenda answers target version 6.x, which stores jobs through a backend package such as `@agendajs/mongo-backend`. Where the older Agenda 5 API still shows up in real projects, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is node-cron?](#1-what-is-node-cron)
- [2: What is Agenda?](#2-what-is-agenda)
- [3: What does a cron expression look like?](#3-what-does-a-cron-expression-look-like)
- [4: What are the fields in a five-field cron expression, in order?](#4-what-are-the-fields-in-a-five-field-cron-expression-in-order)
- [5: What does a cron expression with five stars do?](#5-what-does-a-cron-expression-with-five-stars-do)
- [6: How do you write "every 15 minutes" as a cron expression?](#6-how-do-you-write-every-15-minutes-as-a-cron-expression)
- [7: What does the comma do in a cron field?](#7-what-does-the-comma-do-in-a-cron-field)
- [8: How do you install node-cron?](#8-how-do-you-install-node-cron)
- [9: How do you schedule a simple task with node-cron?](#9-how-do-you-schedule-a-simple-task-with-node-cron)
- [10: What does cron.schedule() return?](#10-what-does-cronschedule-return)
- [11: How do you stop and start a node-cron task?](#11-how-do-you-stop-and-start-a-node-cron-task)
- [12: What is the difference between stop and destroy in node-cron?](#12-what-is-the-difference-between-stop-and-destroy-in-node-cron)
- [13: How do you find out when a node-cron task will run next?](#13-how-do-you-find-out-when-a-node-cron-task-will-run-next)
- [14: How do you check the state of a node-cron task?](#14-how-do-you-check-the-state-of-a-node-cron-task)
- [15: Does node-cron store its schedules anywhere?](#15-does-node-cron-store-its-schedules-anywhere)
- [16: What happens to node-cron tasks when the process exits?](#16-what-happens-to-node-cron-tasks-when-the-process-exits)
- [17: Why is the timezone option useful in node-cron?](#17-why-is-the-timezone-option-useful-in-node-cron)
- [18: What is the name option in node-cron?](#18-what-is-the-name-option-in-node-cron)
- [19: How do you pass a function that needs data to a node-cron task?](#19-how-do-you-pass-a-function-that-needs-data-to-a-node-cron-task)
- [20: What is the difference between a star and a question mark in a node-cron day field?](#20-what-is-the-difference-between-a-star-and-a-question-mark-in-a-node-cron-day-field)
- [21: What does the midnight cron expression mean?](#21-what-does-the-midnight-cron-expression-mean)
- [22: What is the day of week value 7 in cron?](#22-what-is-the-day-of-week-value-7-in-cron)
- [23: How do you run a node-cron task only on weekdays?](#23-how-do-you-run-a-node-cron-task-only-on-weekdays)
- [24: What is Agenda used for?](#24-what-is-agenda-used-for)
- [25: How do you install Agenda 6 with MongoDB?](#25-how-do-you-install-agenda-6-with-mongodb)
- [26: How do you create an Agenda instance?](#26-how-do-you-create-an-agenda-instance)
- [27: What does agenda.define() do?](#27-what-does-agendadefine-do)
- [28: What is job.attrs.data in Agenda?](#28-what-is-jobattrsdata-in-agenda)
- [29: What does agenda.start() do?](#29-what-does-agendastart-do)
- [30: What does agenda.now() do?](#30-what-does-agendanow-do)
- [31: What does agenda.schedule() do?](#31-what-does-agendaschedule-do)
- [32: What does agenda.every() do?](#32-what-does-agendaevery-do)
- [33: What is the default polling interval in Agenda?](#33-what-is-the-default-polling-interval-in-agenda)
- [34: What does agenda.stop() do?](#34-what-does-agendastop-do)
- [35: What is the difference between agenda.stop() and agenda.drain()?](#35-what-is-the-difference-between-agendastop-and-agendadrain)
- [36: How do you cancel a scheduled Agenda job?](#36-how-do-you-cancel-a-scheduled-agenda-job)
- [37: What is the difference between agenda.cancel() and agenda.disable()?](#37-what-is-the-difference-between-agendacancel-and-agendadisable)
- [38: How do you listen for job events in Agenda?](#38-how-do-you-listen-for-job-events-in-agenda)
- [39: What is a node-cron task that runs a file instead of a function?](#39-what-is-a-node-cron-task-that-runs-a-file-instead-of-a-function)
- [40: Why would you run a task in a separate process?](#40-why-would-you-run-a-task-in-a-separate-process)
- [41: What is the noOverlap option in node-cron?](#41-what-is-the-nooverlap-option-in-node-cron)
- [42: What does the maxExecutions option do?](#42-what-does-the-maxexecutions-option-do)
- [43: Can an Agenda job run more than once at the same time?](#43-can-an-agenda-job-run-more-than-once-at-the-same-time)
- [44: What does job.repeatEvery() do?](#44-what-does-jobrepeatevery-do)
- [45: Do you need to use Agenda if you only need to run something every hour in one server?](#45-do-you-need-to-use-agenda-if-you-only-need-to-run-something-every-hour-in-one-server)
- [46: What is the main difference between node-cron and Agenda?](#46-what-is-the-main-difference-between-node-cron-and-agenda)
- [47: Does Agenda need a database?](#47-does-agenda-need-a-database)
- [48: What are the Agenda 6 official backend packages?](#48-what-are-the-agenda-6-official-backend-packages)
- [49: What is a job name in Agenda?](#49-what-is-a-job-name-in-agenda)
- [50: What is the main job of a cron expression in Agenda?](#50-what-is-the-main-job-of-a-cron-expression-in-agenda)

### Moderate Questions (51-100)

- [51: Why do node-cron tasks run twice when you start several instances of the app?](#51-why-do-node-cron-tasks-run-twice-when-you-start-several-instances-of-the-app)
- [52: What does the distributed option do in node-cron 4?](#52-what-does-the-distributed-option-do-in-node-cron-4)
- [53: Why is a simple environment variable flag not enough to stop duplicate runs?](#53-why-is-a-simple-environment-variable-flag-not-enough-to-stop-duplicate-runs)
- [54: How does Agenda stop two workers from running the same job?](#54-how-does-agenda-stop-two-workers-from-running-the-same-job)
- [55: What do lockLimit and maxConcurrency control in Agenda?](#55-what-do-locklimit-and-maxconcurrency-control-in-agenda)
- [56: What is lockLifetime in Agenda and why does it matter?](#56-what-is-locklifetime-in-agenda-and-why-does-it-matter)
- [57: How do you define lock settings for one job only in Agenda 6?](#57-how-do-you-define-lock-settings-for-one-job-only-in-agenda-6)
- [58: Why do scheduled Agenda jobs get duplicated after each restart?](#58-why-do-scheduled-agenda-jobs-get-duplicated-after-each-restart)
- [59: What does job.unique() do in Agenda?](#59-what-does-jobunique-do-in-agenda)
- [60: What does insertOnly do in job.unique()?](#60-what-does-insertonly-do-in-jobunique)
- [61: What is the skipImmediate option in job.repeatEvery()?](#61-what-is-the-skipimmediate-option-in-jobrepeatevery)
- [62: How do you set a job priority in Agenda?](#62-how-do-you-set-a-job-priority-in-agenda)
- [63: How do you shut down an app cleanly with Agenda?](#63-how-do-you-shut-down-an-app-cleanly-with-agenda)
- [64: Why do you need a graceful shutdown for node-cron tasks too?](#64-why-do-you-need-a-graceful-shutdown-for-node-cron-tasks-too)
- [65: How do you track the last run of a node-cron task?](#65-how-do-you-track-the-last-run-of-a-node-cron-task)
- [66: What do the node-cron execution events tell you?](#66-what-do-the-node-cron-execution-events-tell-you)
- [67: What is the execution:missed event in node-cron?](#67-what-is-the-executionmissed-event-in-node-cron)
- [68: What does maxRandomDelay do in node-cron?](#68-what-does-maxrandomdelay-do-in-node-cron)
- [69: What are the daylight saving time risks for cron schedules?](#69-what-are-the-daylight-saving-time-risks-for-cron-schedules)
- [70: How do you handle a task that takes longer than its interval?](#70-how-do-you-handle-a-task-that-takes-longer-than-its-interval)
- [71: How do you run a node-cron task once and then remove it?](#71-how-do-you-run-a-node-cron-task-once-and-then-remove-it)
- [72: How do you run a node-cron task on demand, outside its schedule?](#72-how-do-you-run-a-node-cron-task-on-demand-outside-its-schedule)
- [73: What is createTask in node-cron 4?](#73-what-is-createtask-in-node-cron-4)
- [74: Why did the scheduled option stop working in node-cron 4?](#74-why-did-the-scheduled-option-stop-working-in-node-cron-4)
- [75: How do you test a node-cron task without waiting for the real time?](#75-how-do-you-test-a-node-cron-task-without-waiting-for-the-real-time)
- [76: How do you test an Agenda job handler?](#76-how-do-you-test-an-agenda-job-handler)
- [77: What makes a scheduled job handler idempotent, and why does it matter?](#77-what-makes-a-scheduled-job-handler-idempotent-and-why-does-it-matter)
- [78: What kind of data can you store in an Agenda job?](#78-what-kind-of-data-can-you-store-in-an-agenda-job)
- [79: How do you pass a MongoDB connection you already have to Agenda?](#79-how-do-you-pass-a-mongodb-connection-you-already-have-to-agenda)
- [80: What is the collection option in MongoBackend?](#80-what-is-the-collection-option-in-mongobackend)
- [81: What indexes does Agenda need in MongoDB?](#81-what-indexes-does-agenda-need-in-mongodb)
- [82: How do you view Agenda jobs in a browser?](#82-how-do-you-view-agenda-jobs-in-a-browser)
- [83: What happens when an Agenda job handler throws an error?](#83-what-happens-when-an-agenda-job-handler-throws-an-error)
- [84: How do you get more detail about an Agenda failure than the failReason text?](#84-how-do-you-get-more-detail-about-an-agenda-failure-than-the-failreason-text)
- [85: How do you report progress from a long Agenda job?](#85-how-do-you-report-progress-from-a-long-agenda-job)
- [86: What do the Agenda start and complete events give you?](#86-what-do-the-agenda-start-and-complete-events-give-you)
- [87: How do you listen for events on one job name only in Agenda?](#87-how-do-you-listen-for-events-on-one-job-name-only-in-agenda)
- [88: What is the difference between disabling a job and cancelling it in Agenda?](#88-what-is-the-difference-between-disabling-a-job-and-cancelling-it-in-agenda)
- [89: How do you change the schedule of an existing Agenda job?](#89-how-do-you-change-the-schedule-of-an-existing-agenda-job)
- [90: Should you put the schedule in an environment variable?](#90-should-you-put-the-schedule-in-an-environment-variable)
- [91: How do you run node-cron tasks in Docker?](#91-how-do-you-run-node-cron-tasks-in-docker)
- [92: When should you use the Kubernetes CronJob resource instead of node-cron?](#92-when-should-you-use-the-kubernetes-cronjob-resource-instead-of-node-cron)
- [93: Can node-cron run tasks in a PM2 cluster?](#93-can-node-cron-run-tasks-in-a-pm2-cluster)
- [94: What changed in the Agenda 6 constructor compared with Agenda 5?](#94-what-changed-in-the-agenda-6-constructor-compared-with-agenda-5)
- [95: How do you move from Agenda 5 to Agenda 6 safely?](#95-how-do-you-move-from-agenda-5-to-agenda-6-safely)
- [96: How do you migrate node-cron from version 3 to version 4?](#96-how-do-you-migrate-node-cron-from-version-3-to-version-4)
- [97: Why can a node-cron task cause problems when you call it from an HTTP handler?](#97-why-can-a-node-cron-task-cause-problems-when-you-call-it-from-an-http-handler)
- [98: What is the best way to log which scheduled task ran and how long it took?](#98-what-is-the-best-way-to-log-which-scheduled-task-ran-and-how-long-it-took)
- [99: How do you choose between a cron expression and an Agenda interval string?](#99-how-do-you-choose-between-a-cron-expression-and-an-agenda-interval-string)
- [100: What is a good first step when a scheduled job is not running?](#100-what-is-a-good-first-step-when-a-scheduled-job-is-not-running)

### Advanced Questions (101-150)

- [101: Why is node-cron not a durable scheduler?](#101-why-is-node-cron-not-a-durable-scheduler)
- [102: What delivery guarantee does Agenda give for scheduled jobs?](#102-what-delivery-guarantee-does-agenda-give-for-scheduled-jobs)
- [103: How can an Agenda job run twice even with locks?](#103-how-can-an-agenda-job-run-twice-even-with-locks)
- [104: How does clock skew affect scheduled jobs across servers?](#104-how-does-clock-skew-affect-scheduled-jobs-across-servers)
- [105: How does the polling interval affect load on MongoDB?](#105-how-does-the-polling-interval-affect-load-on-mongodb)
- [106: Which fields should an Agenda job collection be indexed on?](#106-which-fields-should-an-agenda-job-collection-be-indexed-on)
- [107: What is a thundering herd in scheduled jobs, and how do you limit it?](#107-what-is-a-thundering-herd-in-scheduled-jobs-and-how-do-you-limit-it)
- [108: What is a poison job and how do you protect against it?](#108-what-is-a-poison-job-and-how-do-you-protect-against-it)
- [109: What do you do when a job can run longer than its lock lifetime?](#109-what-do-you-do-when-a-job-can-run-longer-than-its-lock-lifetime)
- [110: How do you size maxConcurrency against the database connection pool?](#110-how-do-you-size-maxconcurrency-against-the-database-connection-pool)
- [111: What is a safe way to shut down a node-cron app with a running long task?](#111-what-is-a-safe-way-to-shut-down-a-node-cron-app-with-a-running-long-task)
- [112: How do you run a scheduler across several regions?](#112-how-do-you-run-a-scheduler-across-several-regions)
- [113: How can you build a leader election for a cron job with Redis?](#113-how-can-you-build-a-leader-election-for-a-cron-job-with-redis)
- [114: What is a fencing token and why does it matter for scheduled jobs?](#114-what-is-a-fencing-token-and-why-does-it-matter-for-scheduled-jobs)
- [115: How do you handle a task that needs to stay alive for a long time with a heartbeat?](#115-how-do-you-handle-a-task-that-needs-to-stay-alive-for-a-long-time-with-a-heartbeat)
- [116: What metrics should you track for scheduled jobs?](#116-what-metrics-should-you-track-for-scheduled-jobs)
- [117: How do you measure schedule drift in node-cron?](#117-how-do-you-measure-schedule-drift-in-node-cron)
- [118: Why can a sync function inside a cron task block other work?](#118-why-can-a-sync-function-inside-a-cron-task-block-other-work)
- [119: Why is setInterval a poor choice for a daily schedule?](#119-why-is-setinterval-a-poor-choice-for-a-daily-schedule)
- [120: How does a process pause, such as a long garbage collection, change scheduling?](#120-how-does-a-process-pause-such-as-a-long-garbage-collection-change-scheduling)
- [121: How do you design a scheduler that sends reminders at 9 a.m. in each user's time zone?](#121-how-do-you-design-a-scheduler-that-sends-reminders-at-9-am-in-each-users-time-zone)
- [122: How do you avoid sending the same reminder twice with a batch scanner?](#122-how-do-you-avoid-sending-the-same-reminder-twice-with-a-batch-scanner)
- [123: What is the outbox pattern and when does it help scheduled jobs?](#123-what-is-the-outbox-pattern-and-when-does-it-help-scheduled-jobs)
- [124: How do you change a schedule at runtime without restarting the app?](#124-how-do-you-change-a-schedule-at-runtime-without-restarting-the-app)
- [125: How do you keep an Agenda job collection from growing forever?](#125-how-do-you-keep-an-agenda-job-collection-from-growing-forever)
- [126: How do you chain a nightly ETL pipeline across several steps?](#126-how-do-you-chain-a-nightly-etl-pipeline-across-several-steps)
- [127: How would you handle retries with exponential backoff for a scheduled job?](#127-how-would-you-handle-retries-with-exponential-backoff-for-a-scheduled-job)
- [128: How does BullMQ handle repeating jobs compared with Agenda?](#128-how-does-bullmq-handle-repeating-jobs-compared-with-agenda)
- [129: When would you choose node-cron over BullMQ?](#129-when-would-you-choose-node-cron-over-bullmq)
- [130: When would you choose Agenda over BullMQ?](#130-when-would-you-choose-agenda-over-bullmq)
- [131: When is a cloud scheduler a better choice than node-cron or Agenda?](#131-when-is-a-cloud-scheduler-a-better-choice-than-node-cron-or-agenda)
- [132: Why might a scheduled HTTP call to your own app be a bad idea?](#132-why-might-a-scheduled-http-call-to-your-own-app-be-a-bad-idea)
- [133: How do you test that a schedule fires at the right local time?](#133-how-do-you-test-that-a-schedule-fires-at-the-right-local-time)
- [134: What do you check when a node-cron task runs at the wrong hour after a deploy?](#134-what-do-you-check-when-a-node-cron-task-runs-at-the-wrong-hour-after-a-deploy)
- [135: How do you make a scheduled job that updates a database and calls an external API safe?](#135-how-do-you-make-a-scheduled-job-that-updates-a-database-and-calls-an-external-api-safe)
- [136: What is an at-least-once versus at-most-once choice in scheduled jobs?](#136-what-is-an-at-least-once-versus-at-most-once-choice-in-scheduled-jobs)
- [137: How do you inject a clock into scheduled code so it is testable?](#137-how-do-you-inject-a-clock-into-scheduled-code-so-it-is-testable)
- [138: Why should a cron callback not return a value you depend on?](#138-why-should-a-cron-callback-not-return-a-value-you-depend-on)
- [139: How do you handle a job whose data is stale by the time it runs?](#139-how-do-you-handle-a-job-whose-data-is-stale-by-the-time-it-runs)
- [140: How do file path tasks in node-cron affect security?](#140-how-do-file-path-tasks-in-node-cron-affect-security)
- [141: What happens to node-cron background tasks if the forked process crashes?](#141-what-happens-to-node-cron-background-tasks-if-the-forked-process-crashes)
- [142: How do you prevent a memory leak from repeated node-cron task creation?](#142-how-do-you-prevent-a-memory-leak-from-repeated-node-cron-task-creation)
- [143: How do you choose between Agenda and a plain database table with a cron scan?](#143-how-do-you-choose-between-agenda-and-a-plain-database-table-with-a-cron-scan)
- [144: What does a good scheduled job log entry contain?](#144-what-does-a-good-scheduled-job-log-entry-contain)
- [145: How do you avoid running scheduled jobs during a deploy?](#145-how-do-you-avoid-running-scheduled-jobs-during-a-deploy)
- [146: How do you handle jobs whose handler code changes between deploys?](#146-how-do-you-handle-jobs-whose-handler-code-changes-between-deploys)
- [147: What is the risk of a scheduled task that calls a third-party API with a rate limit?](#147-what-is-the-risk-of-a-scheduled-task-that-calls-a-third-party-api-with-a-rate-limit)
- [148: How would you design a reminder feature with Agenda?](#148-how-would-you-design-a-reminder-feature-with-agenda)
- [149: What is wrong with scheduling a job with a fixed interval for each user, such as every 5 minutes?](#149-what-is-wrong-with-scheduling-a-job-with-a-fixed-interval-for-each-user-such-as-every-5-minutes)
- [150: How do you explain the trade-offs between node-cron, Agenda and BullMQ in one interview answer?](#150-how-do-you-explain-the-trade-offs-between-node-cron-agenda-and-bullmq-in-one-interview-answer)

---

# Easy Questions (1-50)

## 1: What is node-cron?

node-cron is a Node.js library that runs functions on a schedule written as cron expressions. You call `cron.schedule()` with an expression, a function and optional settings, and the function runs each time the schedule matches. It runs inside your own Node.js process, so it needs no separate server or database.

## 2: What is Agenda?

Agenda is a Node.js job scheduling library. You define named jobs, then schedule them to run once, at a later time or on a repeating schedule. Unlike node-cron, Agenda saves its jobs in a database, so scheduled work survives a restart of your app. The current major version is 6, and it uses MongoDB by default through a backend package.

## 3: What does a cron expression look like?

A cron expression is a short string of fields separated by spaces. The classic form has five fields: minute, hour, day of month, month and day of week. For example, `0 3 * * *` means "at 03:00 every day". node-cron also accepts a sixth field in front for seconds, so `*/10 * * * * *` runs every 10 seconds.

## 4: What are the fields in a five-field cron expression, in order?

The order is minute (0-59), hour (0-23), day of month (1-31), month (1-12) and day of week (0-7, where 0 and 7 are Sunday). A `*` in a field means "every value". So `30 9 * * 1-5` runs at 09:30 on Monday to Friday.

## 5: What does a cron expression with five stars do?

It runs once every minute, because every field is `*`. It is the easiest way to test that a schedule fires, but you should not leave it in production code unless the task really needs to run every minute.

## 6: How do you write "every 15 minutes" as a cron expression?

Use the step syntax in the minute field: `*/15 * * * *`. The `*/15` means "every 15th minute, starting at 0", so the job runs at minutes 0, 15, 30 and 45 of every hour.

## 7: What does the comma do in a cron field?

The comma lists several values. For example, `0 8,12,18 * * *` runs at 08:00, 12:00 and 18:00 every day. Use the hyphen for ranges, such as `9-17` in the hour field for each hour from 9 to 17.

## 8: How do you install node-cron?

Install it from npm with `npm install node-cron`. The package needs Node.js 20 or newer, based on the migration guide for version 4. You can import it as an ES module with `import cron from 'node-cron';`.

## 9: How do you schedule a simple task with node-cron?

Pass a cron expression and a function to `cron.schedule()`:

```javascript
import cron from "node-cron";

cron.schedule("*/5 * * * *", () => {
  console.log("Runs every 5 minutes");
});
```

The task starts right away. You do not need a separate start call for a plain schedule.

## 10: What does cron.schedule() return?

It returns a task object. You can keep the object and use it to stop, start, inspect or destroy the task later. If you do not need it, you can ignore the return value.

## 11: How do you stop and start a node-cron task?

Call `task.stop()` to pause it and `task.start()` to resume it. A stopped task keeps its settings, so starting it again picks up the same schedule.

```javascript
const task = cron.schedule("0 * * * *", hourlyReport);

task.stop(); // pause
task.start(); // resume
```

## 12: What is the difference between stop and destroy in node-cron?

`stop()` pauses the task and you can start it again. `destroy()` removes the task for good, and it cannot be started again. Create a new task if you need the same schedule after a destroy.

## 13: How do you find out when a node-cron task will run next?

Call `task.getNextRun()`. It returns a `Date` for the next scheduled run, or `null` when there is no next run. This is handy for logging or for a status endpoint.

## 14: How do you check the state of a node-cron task?

Call `task.getStatus()`. In version 4 it returns one of the strings `'stopped'`, `'idle'`, `'running'` or `'destroyed'`. `'idle'` means the task is waiting for its next tick. `'running'` means a run is in progress.

## 15: Does node-cron store its schedules anywhere?

No. node-cron keeps the schedules in memory inside the process that created them. If the process stops, the schedules are gone, and they come back only when the code runs again and calls `cron.schedule()` once more.

## 16: What happens to node-cron tasks when the process exits?

They stop, because they live in the process memory. If your app restarts, the schedule is set up again by your code on startup. A missed run during the downtime is not run later.

## 17: Why is the timezone option useful in node-cron?

By default, the expression is matched against the server's local time. The `timezone` option lets you match against a named zone, such as `'America/Sao_Paulo'` or `'UTC'`. Use an IANA zone name, not an abbreviation like `'EST'`.

```javascript
cron.schedule("0 9 * * *", sendDailySummary, {
  timezone: "Europe/Berlin",
});
```

## 18: What is the name option in node-cron?

The `name` option gives the task a label. It is useful in logs and events, so you can tell which task ran. It does not change when the task runs.

## 19: How do you pass a function that needs data to a node-cron task?

Wrap it in an arrow function. The cron callback does not receive your data as an argument, so the closure is the simplest way.

```javascript
const config = { region: "eu-west-1" };

cron.schedule("0 * * * *", () => syncRegion(config));
```

## 20: What is the difference between a star and a question mark in a node-cron day field?

In node-cron, `?` works like `*` in the day fields. It exists so that Quartz-style expressions still parse. The node-cron docs say it is not full Quartz compatibility, so do not rely on it for other Quartz behavior.

## 21: What does the midnight cron expression mean?

It runs at 00:00 (midnight) every day. The minute is 0 and the hour is 0, and the other fields match every value.

## 22: What is the day of week value 7 in cron?

It is Sunday, the same as 0. Both 0 and 7 mean Sunday in node-cron. Monday is 1.

## 23: How do you run a node-cron task only on weekdays?

Use the day-of-week range `1-5`. For example, `0 9 * * 1-5` runs at 09:00 from Monday to Friday. Month and weekday names such as `mon-fri` are also accepted by node-cron.

## 24: What is Agenda used for?

Agenda is used for background jobs that must run later or repeatedly, and that should survive a restart. Examples are sending a reminder email in three days, cleaning old records every night, or retrying a sync job. The jobs and their state are stored in the database.

## 25: How do you install Agenda 6 with MongoDB?

You install the core package and the backend package. Use `npm install agenda @agendajs/mongo-backend`. The core package is ESM, so use `import` syntax in your code and an ES module setup in your project.

## 26: How do you create an Agenda instance?

Create it with a backend object. The MongoDB backend takes the connection string as `address`:

```javascript
import { Agenda } from "agenda";
import { MongoBackend } from "@agendajs/mongo-backend";

const agenda = new Agenda({
  backend: new MongoBackend({ address: "mongodb://localhost/agenda" }),
});
```

## 27: What does agenda.define() do?

It registers a named job and the function that handles it. The name is a string that you use later when you schedule the job. Defining a job does not run it.

```javascript
agenda.define("send email", async (job) => {
  const { to } = job.attrs.data;
  await sendEmail(to);
});
```

## 28: What is job.attrs.data in Agenda?

It is the data object you passed when you scheduled the job. Your handler reads it from `job.attrs.data`. The data is stored in the database with the job.

## 29: What does agenda.start() do?

It starts the job processor, which polls the database for due jobs and runs their handlers. Call it after you define your jobs. The examples in the README call `start()` before they schedule anything with `every`, `schedule` or `now`.

## 30: What does agenda.now() do?

It creates a job that runs as soon as a worker picks it up. The call is async, so you use `await`.

```javascript
await agenda.now("send email", { to: "support@example.com" });
```

## 31: What does agenda.schedule() do?

It creates a job that runs once at a given time. The time can be a `Date` or a readable string such as `'in 5 minutes'` or `'tomorrow at noon'`.

```javascript
await agenda.schedule(new Date("2027-01-01T09:00:00Z"), "send email", {
  to: "a@example.com",
});
```

## 32: What does agenda.every() do?

It creates a job that repeats. The first argument is the interval. You can use a readable interval like `'5 minutes'` or a cron expression like `'0 * * * *'`.

```javascript
await agenda.every("1 hour", "send email", { to: "a@example.com" });
```

## 33: What is the default polling interval in Agenda?

The `processEvery` setting controls how often the processor checks the database for due jobs. The default is `'5 seconds'` in Agenda 6. You can change it in the backend or the constructor options, for example `processEvery: '30 seconds'`.

## 34: What does agenda.stop() do?

It stops processing and unlocks the jobs that are running, so another worker can pick them up. Use it when you need to stop fast. For a clean shutdown, `agenda.drain()` is usually the better choice.

## 35: What is the difference between agenda.stop() and agenda.drain()?

`stop()` stops right away and unlocks the running jobs, so they may run again on another worker. `drain()` waits for the running jobs to finish before it returns. It also accepts a timeout in milliseconds, which helps with platform shutdown limits.

## 36: How do you cancel a scheduled Agenda job?

Call `agenda.cancel()` with a query object. For example, `await agenda.cancel({ name: 'send email' })` removes every job with that name from the database. The filter can also match on the data field.

## 37: What is the difference between agenda.cancel() and agenda.disable()?

`cancel()` removes the matching jobs from the database. `disable()` keeps them but stops them from running until you call `enable()`. Use `disable()` when you may need the job again later.

## 38: How do you listen for job events in Agenda?

Use `agenda.on()` with an event name. The `start`, `complete`, `success` and `fail` events are emitted for every job. The `fail` handler receives the error and the job.

```javascript
agenda.on("fail", (err, job) => {
  console.error("Job failed:", job.attrs.name, err.message);
});
```

## 39: What is a node-cron task that runs a file instead of a function?

node-cron can take a file path instead of a function. The file runs in a separate forked process, so heavy work does not block your event loop. The file path is a string, such as `'./tasks/backup.js'`.

## 40: Why would you run a task in a separate process?

A long or CPU-heavy job can block the event loop of your web server. Running it in a forked process keeps the server responsive. The cost is more memory and a little more setup.

## 41: What is the noOverlap option in node-cron?

It skips a run when the previous run is still active. Without it, slow runs can stack up, with a new run starting before the old one ends. Set `noOverlap: true` for tasks that take longer than their interval sometimes.

```javascript
cron.schedule("* * * * *", syncOrders, { noOverlap: true });
```

## 42: What does the maxExecutions option do?

It limits how many times the task runs. After the limit is reached, the task stops running. Use it for a schedule that should only fire a fixed number of times.

## 43: Can an Agenda job run more than once at the same time?

Yes, when more than one worker processes the queue or when one worker is set to run several jobs at once. Agenda uses locks to make sure one job is not picked up by two workers at the same moment. The `maxConcurrency` and `lockLimit` settings control how many jobs a single process runs in parallel.

## 44: What does job.repeatEvery() do?

It changes a job so that it repeats at an interval. You set it on a job object you created with `agenda.create()`, then call `job.save()` to store it. It also accepts a `timezone` option.

## 45: Do you need to use Agenda if you only need to run something every hour in one server?

Probably not. If the work can be lost without harm and the app runs as one process, node-cron is simpler. Agenda is for work that must survive a restart or run from a database-backed queue.

## 46: What is the main difference between node-cron and Agenda?

node-cron keeps schedules in memory and runs them inside the same process. Agenda keeps jobs in a database, so they survive restarts, and workers in any process can run them. node-cron is simpler. Agenda is more durable.

## 47: Does Agenda need a database?

Yes. Agenda stores its jobs in a database, and the official MongoDB backend needs a running MongoDB server (version 4 or later, per the Agenda 6 README). The Agenda 6 README also lists PostgreSQL and Redis backends.

## 48: What are the Agenda 6 official backend packages?

The README lists `@agendajs/mongo-backend` for MongoDB, `@agendajs/postgres-backend` for PostgreSQL and `@agendajs/redis-backend` for Redis. You install the core `agenda` package plus one backend package.

## 49: What is a job name in Agenda?

It is the string you pass to `define()`, `every()`, `schedule()` and `now()`. Jobs are matched to handlers by this name. If a job name has no defined handler, the job does not run.

## 50: What is the main job of a cron expression in Agenda?

Agenda accepts cron syntax in `agenda.every()`. For example, `await agenda.every('0 * * * *', 'cleanup')` runs the job at the start of every hour. This lets you use one syntax across node-cron and Agenda.

# Moderate Questions (51-100)

## 51: Why do node-cron tasks run twice when you start several instances of the app?

node-cron has no shared state. Every process that calls `cron.schedule()` keeps its own timer, so each instance fires the task on its own. Three replicas of an API server mean three copies of a nightly report. You need a coordinator, a database lock or a single scheduler process to avoid that.

## 52: What does the distributed option do in node-cron 4?

With `distributed: true`, the instances agree that only one of them runs each fire. By default it uses an environment variable flag to decide. For real high availability, the node-cron docs suggest plugging in a Redis coordinator. Set a `name` too, so the coordinator can tell the tasks apart.

```javascript
cron.schedule("0 3 * * *", runNightlyBackup, {
  name: "nightly-backup",
  distributed: true,
});
```

## 53: Why is a simple environment variable flag not enough to stop duplicate runs?

A flag like `RUN_CRON=true` on only one instance works until someone deploys a second instance with the flag set, or a rolling deploy starts a new copy while the old one still runs. It also does not handle a crash in the chosen instance. A real lock or coordinator checks the state at run time, so it works without manual setup.

## 54: How does Agenda stop two workers from running the same job?

Each job is stored as a row or document with a lock field. When a worker picks up a due job, it sets a lock on it in the database. Other workers skip locked jobs. When the job ends, the lock is released. This is why Agenda works well across several processes that share one database.

## 55: What do lockLimit and maxConcurrency control in Agenda?

`maxConcurrency` sets how many jobs one Agenda process runs at the same time. The README gives 20 as the default. `lockLimit` caps how many jobs one process can lock at once. Use them together to keep one worker from taking more work than it can handle.

## 56: What is lockLifetime in Agenda and why does it matter?

It is how long a job lock lasts before it expires. The default is 10 minutes in Agenda 6, set by `defaultLockLifetime`. If a worker crashes while a job runs, the lock expires after this time and another worker can pick the job up again. If your job runs longer than the lock lifetime, a second worker may start it too, so set `lockLifetime` above the longest normal run time.

## 57: How do you define lock settings for one job only in Agenda 6?

Pass them in the options object of `define()`:

```javascript
agenda.define(
  "import catalog",
  async (job) => {
    await importCatalog(job.attrs.data);
  },
  {
    concurrency: 2,
    lockLimit: 5,
    lockLifetime: 15 * 60 * 1000,
  },
);
```

## 58: Why do scheduled Agenda jobs get duplicated after each restart?

If your startup code calls `agenda.every()` every time the app starts, each start adds another recurring job. Over time you get many copies. The fix is to create the recurring job once with a unique rule, using `job.unique()`, or to remove old jobs before you add the new ones.

## 59: What does job.unique() do in Agenda?

It tells Agenda to keep only one job that matches the given properties. You create the job object, call `unique()` with a filter such as `{ name: 'cleanup' }`, then set the interval and save it. Agenda then updates the existing job instead of adding a new one.

```javascript
const job = agenda.create("cleanup", {});

job.unique({ name: "cleanup" });
job.repeatEvery("1 hour");

await job.save();
```

## 60: What does insertOnly do in job.unique()?

It is an option that changes how the unique job is saved. When it is `true`, Agenda only inserts the job and does not update an existing one. The default is `false`, which means an existing matching job is updated.

## 61: What is the skipImmediate option in job.repeatEvery()?

It controls whether the job runs right away when you save it. The default is `false`, so the job runs once immediately and then at each interval. Set it to `true` when the first run should wait for the first full interval.

## 62: How do you set a job priority in Agenda?

Pass a `priority` value in the `define()` options. The README shows `priority: 'high'`. Use priorities when some jobs must start before others, for example a password reset email before a weekly digest.

## 63: How do you shut down an app cleanly with Agenda?

Listen for the shutdown signal, then call `drain()` with a timeout so the platform does not kill the process mid-job. The timeout value is in milliseconds.

```javascript
process.on("SIGTERM", async () => {
  const result = await agenda.drain(25000);

  if (result.timedOut) {
    console.warn(`${result.running} jobs still running`);
  }

  process.exit(0);
});
```

## 64: Why do you need a graceful shutdown for node-cron tasks too?

A cron tick can fire during shutdown and start a new run that the platform then kills. Stop the tasks first with `task.stop()` or `task.destroy()`, then wait for the active runs to finish. Otherwise you can end with half-written data.

## 65: How do you track the last run of a node-cron task?

Call `task.lastRun()`. It returns an object with a `date` and either a `result` or an `error`, or `null` if the task has never run. Use it for a status page or to alert when a task has not run for a while.

## 66: What do the node-cron execution events tell you?

They describe each run. `execution:started` and `execution:finished` mark the start and end. `execution:failed` gives you the error. `execution:overlap` means a run was skipped because the last one was still active, and `execution:skipped` means the task did not run on this instance because it was not elected in distributed mode.

```javascript
task.on("execution:failed", (ctx) => {
  console.error("Task failed:", ctx.execution?.error);
});
```

## 67: What is the execution:missed event in node-cron?

It fires when a scheduled run was missed, for example because the process was busy or paused when the time came. It helps you see gaps in a schedule. Your code still needs to decide how to catch up, because node-cron does not replay missed runs for you.

## 68: What does maxRandomDelay do in node-cron?

It adds a random wait before each run, up to the number of milliseconds you set. It helps when many instances share a schedule, because they will not all hit a shared API at the same second. The docs example uses `30000`.

## 69: What are the daylight saving time risks for cron schedules?

When clocks go back, the repeated hour can run a task twice or pause a sub-hourly schedule for part of that hour. node-cron says the repeated hour runs once, so a `*/15` schedule can pause during the shift. Set a `timezone` and test the schedule around the DST change dates if the timing matters.

## 70: How do you handle a task that takes longer than its interval?

First decide if overlapping is safe. If not, set `noOverlap: true` in node-cron so the next tick is skipped while the last run continues. Also make the task faster, or move it to a queue if it can take many minutes.

## 71: How do you run a node-cron task once and then remove it?

Use `maxExecutions: 1`. After the first run the task stops. You can also call `task.destroy()` inside the handler, but `maxExecutions` is clearer. Use it when a schedule should fire a set number of times.

## 72: How do you run a node-cron task on demand, outside its schedule?

In node-cron 4, `task.now()` was renamed to `task.execute()`, and it returns a promise. Use `await task.execute()` to run the task right away and wait for the result. Keep in mind that this run does not change the regular schedule.

## 73: What is createTask in node-cron 4?

`cron.createTask()` makes a task without starting it. The migration guide says it replaces the old `scheduled: false` pattern. You call `task.start()` when you are ready. Use it when the task should wait until the app finishes startup.

```javascript
const task = cron.createTask("0 * * * *", syncCache);

// later, after startup finishes
task.start();
```

## 74: Why did the scheduled option stop working in node-cron 4?

The option was removed in node-cron 4. Tasks from `cron.schedule()` now start right away. The migration guide tells you to use `cron.createTask()` followed by `start()` instead. If old code passes `scheduled: false`, it will not behave the way you expect after the upgrade.

## 75: How do you test a node-cron task without waiting for the real time?

Keep the work in a plain function and test that function directly, so you do not need the timer at all. For the schedule itself, use a fake timer library such as the one built into your test runner, and check the expression with `task.getNextRun()`. Avoid tests that sleep for real minutes.

## 76: How do you test an Agenda job handler?

Move the logic out of the `define()` callback into a normal async function, then test that function with a fake job object such as `{ attrs: { data: { to: 'a@example.com' } } }`. This keeps tests fast and avoids needing a running MongoDB server for each test.

## 77: What makes a scheduled job handler idempotent, and why does it matter?

An idempotent handler gives the same result when it runs twice with the same input. Jobs can run again after a crash, a lock expiry or a retry, so duplicate runs happen. Use a unique key per business event, check whether the work is already done, and write results in a way that a second write does not break anything.

## 78: What kind of data can you store in an Agenda job?

The data must be something the database can store, such as plain objects, arrays, strings, numbers, booleans and dates. Do not store functions, class instances with methods, or large files. Store an ID and load the rest in the handler, so the job stays small and current.

## 79: How do you pass a MongoDB connection you already have to Agenda?

Pass it through the `mongo` option of `MongoBackend`. The README shows `new MongoBackend({ mongo: db })`, where `db` is an existing database object. This lets Agenda share the connection pool with the rest of your app.

## 80: What is the collection option in MongoBackend?

It sets the name of the collection that stores the jobs. The default is `agendaJobs`. Change it if you run several Agenda instances against the same database and want to keep their jobs apart.

## 81: What indexes does Agenda need in MongoDB?

Agenda's MongoDB backend has an `ensureIndex` option that creates the indexes the poll query needs. Leave it on unless you manage indexes yourself. If you do manage them, check the query plan for the job poll in a test database.

## 82: How do you view Agenda jobs in a browser?

Use the `agendash` package. It is a web dashboard for Agenda that lists jobs, their status and their failures. The Agenda README links to it under related tools. Protect the dashboard route with authentication before you expose it.

## 83: What happens when an Agenda job handler throws an error?

The job is marked as failed and the error is saved on the job, with a `failReason` field that the README mentions. A `fail` event is emitted. The job does not run again unless your setup or a retry rule schedules it again, so you must check the failure path.

## 84: How do you get more detail about an Agenda failure than the failReason text?

Listen to the `fail` event and save the error name, message and stack to your own store. The README suggests this so that large data does not end up in `job.attrs.failReason`.

```javascript
agenda.on("fail", async (err, job) => {
  await saveJobError({
    jobId: job.attrs._id,
    jobName: job.attrs.name,
    message: err.message,
    stack: err.stack,
  });
});
```

## 85: How do you report progress from a long Agenda job?

Call `job.touch(percent)` inside the handler, with a value from 0 to 100. The README shows this pattern in a loop. It is useful for dashboards and for telling the job is still alive.

## 86: What do the Agenda start and complete events give you?

`start` fires when a worker begins a job, and `complete` fires when the job finishes, whether it succeeded or failed. Use them for timing and logging. The `success` event fires only for successful runs.

## 87: How do you listen for events on one job name only in Agenda?

Use the event name with the job name after a colon, such as `'start:send email'` or `'fail:send email'`. This avoids checking the name inside a shared handler.

## 88: What is the difference between disabling a job and cancelling it in Agenda?

Disabling keeps the job in the database but stops it from running. Cancelling deletes it. Disable a job when you need to pause a feature. Cancel it when the job is no longer needed.

## 89: How do you change the schedule of an existing Agenda job?

Find the job, change its interval or next run, and save it again. A simpler pattern is to cancel the old job by name and create the new one. Use `job.unique()` if the job must always exist.

## 90: Should you put the schedule in an environment variable?

Yes, it is a common practice when the timing differs by environment. Validate the value at startup, and fail fast if it is wrong. An invalid expression that is found only at 3 a.m. is hard to debug.

## 91: How do you run node-cron tasks in Docker?

Make sure the container's time zone is set the way you expect. Use the `timezone` option in node-cron to avoid relying on the container's default. Remember that the tasks run only while the container runs, so use a restart policy for the container.

## 92: When should you use the Kubernetes CronJob resource instead of node-cron?

Use a CronJob when the work is a short batch task that should run as its own container and be retried by the cluster. node-cron is better when the schedule is small, the task is part of an already running service, and the schedule does not need its own pod. CronJobs also give you history and clear logs per run.

## 93: Can node-cron run tasks in a PM2 cluster?

PM2 cluster mode starts several copies of your app, so each copy runs the schedules. Plan for it with `distributed: true`, a Redis coordinator, or by running the cron part as a separate single-instance app.

## 94: What changed in the Agenda 6 constructor compared with Agenda 5?

Agenda 5 took the database address on the constructor, with a `db` object that held the address and collection. Agenda 6 takes a `backend` object instead, such as a `MongoBackend`. The v6 migration guide in the Agenda repository lists the details. Old code must change before it can run on v6.

## 95: How do you move from Agenda 5 to Agenda 6 safely?

Read the Agenda v6 migration guide first. Install the new backend package, create a test database, and run your job handlers against it. Check that existing jobs in the old collection still match the new collection name and fields before you switch production traffic.

## 96: How do you migrate node-cron from version 3 to version 4?

Read the migration guide for node-cron. Remove the `scheduled` and `runOnInit` options, because they were removed. Use `createTask` followed by `start()` where you need a task that waits. Rename `task.now()` to `task.execute()`, and handle its promise.

## 97: Why can a node-cron task cause problems when you call it from an HTTP handler?

A request handler can call `cron.schedule()` many times if the code runs per request, and each call adds a new timer that never goes away. Schedules should be created once at startup. Keep the request path for work that the user waits for, and send slow work to a queue.

## 98: What is the best way to log which scheduled task ran and how long it took?

Use the task's `name` option, and log from the `execution:started` and `execution:finished` events. Record the time at each event. This gives you the duration without adding timers to your handler code.

## 99: How do you choose between a cron expression and an Agenda interval string?

Use a cron expression when the run should land at a fixed clock time, such as 03:00 every day. Use an interval like `'5 minutes'` when the run should come a set time after the last one, and the exact clock time does not matter.

## 100: What is a good first step when a scheduled job is not running?

Check that the process that owns the schedule is running, then check the expression and time zone. For node-cron, look at `task.getStatus()` and `task.getNextRun()`. For Agenda, check the job in the database, its `nextRunAt` field, whether it is disabled, and whether a worker is running and polling.

# Advanced Questions (101-150)

## 101: Why is node-cron not a durable scheduler?

node-cron keeps schedules and run state in process memory. If the process crashes during a run, nothing records that the run started or finished. If the process is down at the scheduled time, the run is simply missed. For work that must happen at least once, you need storage outside the process, such as a database or queue.

## 102: What delivery guarantee does Agenda give for scheduled jobs?

Agenda gives at-least-once behavior in practice. A job is stored and locked before it runs, and it is removed or updated when it finishes. If a worker dies in the middle, the lock expires and another worker can run the job again. Your handler must therefore be safe to run twice.

## 103: How can an Agenda job run twice even with locks?

The lock lifetime can expire while the first worker is still running, because the job took longer than expected or the worker was paused, for example by a long garbage collection pause. A second worker then acquires the expired lock. Another cause is clock skew between workers, which makes one worker think a lock has expired too early.

## 104: How does clock skew affect scheduled jobs across servers?

Each worker compares the current time with the due time stored in the database. If one server's clock is ahead, it starts jobs early and may take locks that should still belong to another worker. Keep all servers on NTP time sync, and monitor the offset. Agenda's behavior is only as accurate as the clocks that read it.

## 105: How does the polling interval affect load on MongoDB?

Each worker runs a query every `processEvery` interval to find due jobs. Shorter intervals give faster starts but more reads and lock updates. With many workers, the load grows with the worker count, not the job count. Pick the interval based on how late a job can start, and check the query plan in your database.

## 106: Which fields should an Agenda job collection be indexed on?

The poll filters by fields such as the next run time, the lock state and whether the job is disabled, plus the job name for lookups. Agenda's `ensureIndex` option creates indexes that match its own queries. If you manage indexes yourself, check the explain output for the poll query under real data volume.

## 107: What is a thundering herd in scheduled jobs, and how do you limit it?

After an outage, many jobs can become due at the same moment. When the app comes back, every worker tries to run them together, which overloads the database or an external API. Limit it with `maxConcurrency` and `lockLimit`, spread the schedules with a random delay or an offset, and let jobs drain in batches instead of all at once.

## 108: What is a poison job and how do you protect against it?

A poison job is one that fails every time it runs. If the scheduler keeps retrying it, it can block a worker or fill the logs. Catch permanent errors in the handler, record them, and stop the job, instead of rethrowing. Use a failure count stored in your own data, so a job that keeps failing gets flagged for a person to check.

## 109: What do you do when a job can run longer than its lock lifetime?

Do not rely on the lock to protect a long job. Either raise `lockLifetime` for that job so it is well above the normal run time, or split the work into smaller jobs that each finish within the lock window. For very long workflows, use a workflow engine or a queue built for long tasks.

## 110: How do you size maxConcurrency against the database connection pool?

Each running job may open database connections, so the total can be higher than you expect. If `maxConcurrency` is larger than the pool, jobs wait for connections and their lock time grows. Set the pool size to cover the worker's job count plus the web server's needs, and watch for waits in your connection pool metrics.

## 111: What is a safe way to shut down a node-cron app with a running long task?

Stop the tasks so no new runs start, then wait for the active runs with your own tracking. Keep a set of running promises, and await them with a timeout. Exit when they finish or when the deadline is near. Platforms such as Kubernetes send SIGTERM and then SIGKILL after a grace period, so the wait must fit inside that period.

## 112: How do you run a scheduler across several regions?

Choose one region as the owner of each schedule, or use a leader election so one region runs the schedule at a time. Running the same cron in every region creates duplicates and cross-region load. Write down which region owns each job, and handle failover as a deliberate step, not an accident.

## 113: How can you build a leader election for a cron job with Redis?

Use a key with a time-to-live. A process sets the key only if it does not exist, and it sets a short expiry. The leader renews the key on a timer. When the leader stops renewing, the key expires and another instance takes over. Use `SET key value NX PX ttl` in your Redis client, and never trust the key alone after a long pause.

## 114: What is a fencing token and why does it matter for scheduled jobs?

A fencing token is a number that increases each time a lock is taken. The protected resource rejects writes that carry an older token. It guards against a paused leader that wakes up and writes after another leader has taken over. Use one when a scheduled job writes to a shared store, and the lock alone is not enough.

## 115: How do you handle a task that needs to stay alive for a long time with a heartbeat?

Write a timestamp to your own store on a fixed interval while the task runs. Another process can check for old heartbeats and take over or raise an alert. This is clearer than relying on lock expiry, because you control the rules and the messages.

## 116: What metrics should you track for scheduled jobs?

Track the lag between the due time and the actual start, the run duration, the failure rate, the number of skipped or overlapping runs, and the time since the last success. A job that starts on time but fails every run needs a different alert than a job that never starts.

## 117: How do you measure schedule drift in node-cron?

Compare the time when `execution:started` fires with `task.getNextRun()` recorded at the previous run. The difference is the drift. Small delays are normal in a busy event loop. Large or growing drift points to blocking code, heavy CPU use or a paused process.

## 118: Why can a sync function inside a cron task block other work?

node-cron runs the callback on the main event loop unless you use a file path task. A long synchronous loop blocks HTTP handling and other timers. Use async I/O, break the work into chunks with `await`, or move CPU-heavy work to a worker thread or a file path task.

## 119: Why is setInterval a poor choice for a daily schedule?

`setInterval` counts elapsed milliseconds, so it drifts and does not know about time zones or daylight saving time. A 24-hour interval does not stay at 03:00 over months. A cron expression is matched against the clock, so it keeps the wall-clock time you asked for.

## 120: How does a process pause, such as a long garbage collection, change scheduling?

A paused process may miss its tick, or fire it late after it wakes. For node-cron, a missed tick may appear as `execution:missed`. For Agenda, a paused worker may still be running a job after its lock has expired, which can lead to a duplicate run on another worker. Watch heap size and pause times, and keep handlers small.

## 121: How do you design a scheduler that sends reminders at 9 a.m. in each user's time zone?

You can create one schedule per user with the user's `timezone`, but that does not scale to millions. A common design is one job that runs every few minutes, finds users whose local 9 a.m. has passed and has not been handled, and claims each one with a conditional write. This keeps the schedule count low and handles time zone changes in the data.

## 122: How do you avoid sending the same reminder twice with a batch scanner?

Mark each reminder as claimed with a conditional update, such as changing its status from pending to processing where the row or document still has the old status. Only the process that changes the status sends the email. The claim must include an owner and a time, so a stuck claim can be released later.

## 123: What is the outbox pattern and when does it help scheduled jobs?

You write the change and the outgoing message to the database in one transaction. A separate scheduled job reads the outbox table and publishes the messages. It helps when a scheduled job must update data and notify another system, because a crash between the two steps cannot lose the message.

## 124: How do you change a schedule at runtime without restarting the app?

For node-cron, keep the task object in a map by name, destroy the old task, and create a new one with the new expression. For Agenda, cancel or update the job by name and save it again. Test the change path, because a failed update can leave two schedules running.

## 125: How do you keep an Agenda job collection from growing forever?

Completed one-off jobs stay in the collection unless you cancel them. Add a cleanup job that removes old finished or failed jobs after a retention period. Keep the retention long enough to investigate failures, and check that the cleanup itself does not conflict with running jobs.

## 126: How do you chain a nightly ETL pipeline across several steps?

Make each step a separate job. The last action of step one schedules step two, passing the run ID in the data. Each step must be idempotent and must record its result under that run ID, so a retry does not repeat work. Avoid one long job that does everything, because a failure late in the run forces a full restart.

## 127: How would you handle retries with exponential backoff for a scheduled job?

Decide which errors are transient and which are permanent. Retry transient errors with increasing delays and a maximum number of attempts, and add jitter. Record the attempt count in the job's data or in your store. Queue systems such as BullMQ have retry and backoff settings built in, so they often fit this better than a plain scheduler.

## 128: How does BullMQ handle repeating jobs compared with Agenda?

BullMQ stores repeat rules in Redis, and it has job scheduler support for keeping one repeat rule per scheduler ID. Agenda stores jobs in MongoDB, and each recurring job has a name and a unique rule when you need one. Both avoid duplicate recurring entries, but the storage and the retry model differ.

## 129: When would you choose node-cron over BullMQ?

Choose node-cron when the work is cheap to repeat or can be missed, the schedule is small, and you do not want to run Redis. Examples are a cache refresh, a metrics flush or a cleanup that can run again later. If you need retries, a dashboard and a durable record of every run, BullMQ is the better fit.

## 130: When would you choose Agenda over BullMQ?

Choose Agenda when MongoDB is already in your stack, you need delayed one-off jobs stored in the database, and you do not want to add Redis. Choose BullMQ when you need Redis-backed queues, strong retry and backoff rules, rate limits or a queue shared with other services.

## 131: When is a cloud scheduler a better choice than node-cron or Agenda?

Use a cloud scheduler, such as AWS EventBridge Scheduler or a Kubernetes CronJob, when the trigger should run outside your app, when many services share one schedule, or when you want the platform to handle retries and history. The trigger calls an endpoint or starts a container, so your app only has to handle the work.

## 132: Why might a scheduled HTTP call to your own app be a bad idea?

If the schedule calls an endpoint on the same service, a slow or down app can cause the call to fail or pile up. Each replica may also send the call. Use a single worker or a platform trigger, set timeouts, and make the endpoint safe to call more than once.

## 133: How do you test that a schedule fires at the right local time?

Use a fixed clock in the test and check the next run from `task.getNextRun()` for the given expression and time zone. Add cases for a DST change day, a leap day and a year boundary. Do not depend on the machine's own time zone, because CI often runs in UTC.

## 134: What do you check when a node-cron task runs at the wrong hour after a deploy?

Check the server time zone, any `timezone` option in the code and the container's `TZ` variable. Then check whether the expression uses the right field order and whether the schedule uses UTC when you expected local time. The deploy often changes the environment, not the code.

## 135: How do you make a scheduled job that updates a database and calls an external API safe?

Record the intent in the database first, mark it as pending, then call the API with an idempotency key, and mark it as done. If the process dies after the call, a retry finds the pending record and sends the same key. Most payment and email APIs accept an idempotency key for this reason.

## 136: What is an at-least-once versus at-most-once choice in scheduled jobs?

At-least-once can run a job twice, which needs idempotent handlers. At-most-once can skip a job, which is safer for duplicate actions but loses work. Choose by the cost of each failure. A reminder email may be fine at most once. A charge must be exactly once with an idempotency key.

## 137: How do you inject a clock into scheduled code so it is testable?

Pass a `now()` function into the code that decides what is due, rather than calling `new Date()` in many places. In tests, pass a function that returns a fixed time. This lets you test the due-time logic without waiting for the real clock.

## 138: Why should a cron callback not return a value you depend on?

node-cron runs the callback and records the result in `task.lastRun()`, but the cron engine does not use the return value to control the schedule. Put any result you need into your own store, and handle the error path explicitly, so it does not disappear into logs.

## 139: How do you handle a job whose data is stale by the time it runs?

Store the ID in the job data and read the current state inside the handler. Check that the record still needs the action, and skip it if the state changed. This is safer than capturing a full object at schedule time, which can be out of date for a long delay.

## 140: How do file path tasks in node-cron affect security?

The file path points to code that runs in a forked process. Never build that path from user input. Keep the task files in a fixed folder, and review them like any other server code. A path from a config file should be checked against an allow list.

## 141: What happens to node-cron background tasks if the forked process crashes?

node-cron emits `task:failed` when the background daemon dies unexpectedly, such as from a crash or an out-of-memory kill. The docs say you must restart the task yourself, for example by calling `task.start()` in a listener. Watch for repeated failures so the restart does not loop forever.

## 142: How do you prevent a memory leak from repeated node-cron task creation?

Create each schedule once and keep a reference to it. Destroy tasks that you no longer need with `task.destroy()`. In tests, destroy every task in an `afterEach` hook. Creating a new task on every request is the most common cause of growing timers.

## 143: How do you choose between Agenda and a plain database table with a cron scan?

A table scan with a claim column is simple and fits when you already have the database and a small number of job types. Agenda adds a job model, handler registry, events, cancellation and a dashboard. Choose the table approach when you want full control of the schema, and Agenda when you want those features without building them.

## 144: What does a good scheduled job log entry contain?

The job name, run ID, due time, actual start time, duration, result and any error. Use the same run ID across all steps of a pipeline. Avoid logging the job data when it has personal or secret values, and log the IDs instead.

## 145: How do you avoid running scheduled jobs during a deploy?

Use a maintenance flag or a deploy hook that stops the schedules before the new version starts. For multi-instance apps, use a coordinator so the new and old versions do not both run the same job. Check that the old version's handlers can still read the data the new version writes.

## 146: How do you handle jobs whose handler code changes between deploys?

A job stored in the database keeps its name and data, so the new handler must still accept old data shapes. Version the data, or write a small adapter for old fields. Remove or rename a job name only after you confirm no stored jobs use it.

## 147: What is the risk of a scheduled task that calls a third-party API with a rate limit?

Many runs or many jobs can exceed the limit at the same time, and the API may block your account. Spread the runs, limit concurrency, and back off on 429 responses. Track the remaining quota if the API gives it to you.

## 148: How would you design a reminder feature with Agenda?

Schedule one job per reminder with `agenda.schedule()`, using the reminder ID as the data. Store the Agenda job name in your reminder row. When a reminder is edited, cancel the old job by its ID and schedule a new one. The handler checks that the reminder still exists and is active before it sends anything.

## 149: What is wrong with scheduling a job with a fixed interval for each user, such as every 5 minutes?

It creates one job per user, so the job count grows with the user count. Each job holds locks and polls the database. A single job that scans for users who are due is usually cheaper and easier to reason about.

## 150: How do you explain the trade-offs between node-cron, Agenda and BullMQ in one interview answer?

node-cron is in-process timers, with no storage and no retries, so it is simple and easy to lose runs. Agenda stores jobs in MongoDB, adds locks, delayed jobs and events, and works across processes sharing one database. BullMQ is a Redis-backed queue with retries, backoff, rate limits and repeat rules. Pick by the durability you need, the infrastructure you already run and the failure behavior you can accept.
