# Databricks AI/BI Dashboards and Genie Interview Questions and Answers

_Last updated: December 16, 2026_

This file has 150 questions and answers about Databricks AI/BI Dashboards (formerly Lakeview) and Genie: 50 easy, 50 moderate and 50 advanced. The answers target the current AI/BI dashboards and Genie Agents (formerly Genie spaces) as documented in late 2026, including publishing, embedding, the REST API, and Genie's conversation API.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Databricks AI/BI Dashboards?](#1-what-is-databricks-aibi-dashboards)
- [2: How are AI/BI dashboards related to Lakeview and legacy dashboards?](#2-how-are-aibi-dashboards-related-to-lakeview-and-legacy-dashboards)
- [3: What is a dataset in an AI/BI dashboard?](#3-what-is-a-dataset-in-an-aibi-dashboard)
- [4: What is the difference between a dataset and a visualization?](#4-what-is-the-difference-between-a-dataset-and-a-visualization)
- [5: How do you create a new dashboard in the Databricks workspace?](#5-how-do-you-create-a-new-dashboard-in-the-databricks-workspace)
- [6: What is the difference between the draft and the published dashboard?](#6-what-is-the-difference-between-the-draft-and-the-published-dashboard)
- [7: What is a page in an AI/BI dashboard?](#7-what-is-a-page-in-an-aibi-dashboard)
- [8: What widget types can you add to an AI/BI dashboard?](#8-what-widget-types-can-you-add-to-an-aibi-dashboard)
- [9: What is a counter visualization and when do you use it?](#9-what-is-a-counter-visualization-and-when-do-you-use-it)
- [10: What is a table widget used for in a dashboard?](#10-what-is-a-table-widget-used-for-in-a-dashboard)
- [11: What is a text widget used for?](#11-what-is-a-text-widget-used-for)
- [12: What is a filter widget?](#12-what-is-a-filter-widget)
- [13: What is a parameter in an AI/BI dashboard?](#13-what-is-a-parameter-in-an-aibi-dashboard)
- [14: What is cross-filtering?](#14-what-is-cross-filtering)
- [15: What is drill-through?](#15-what-is-drill-through)
- [16: Which SQL warehouse runs dashboard queries?](#16-which-sql-warehouse-runs-dashboard-queries)
- [17: Why does a dashboard need a SQL warehouse to be running?](#17-why-does-a-dashboard-need-a-sql-warehouse-to-be-running)
- [18: What is a Genie space and how does it relate to dashboards?](#18-what-is-a-genie-space-and-how-does-it-relate-to-dashboards)
- [19: What is a metric view?](#19-what-is-a-metric-view)
- [20: How do you create a dataset from a SQL query?](#20-how-do-you-create-a-dataset-from-a-sql-query)
- [21: What does the AI assistant do in an AI/BI dashboard?](#21-what-does-the-ai-assistant-do-in-an-aibi-dashboard)
- [22: How do you share a dashboard with other users?](#22-how-do-you-share-a-dashboard-with-other-users)
- [23: What do the CAN VIEW, CAN RUN, CAN EDIT and CAN MANAGE permissions mean for a dashboard?](#23-what-do-the-can-view-can-run-can-edit-and-can-manage-permissions-mean-for-a-dashboard)
- [24: How do you schedule a dashboard refresh?](#24-how-do-you-schedule-a-dashboard-refresh)
- [25: What is a subscription on a dashboard?](#25-what-is-a-subscription-on-a-dashboard)
- [26: How do you add a visualization to a dashboard?](#26-how-do-you-add-a-visualization-to-a-dashboard)
- [27: What is a field filter?](#27-what-is-a-field-filter)
- [28: What is a date range filter?](#28-what-is-a-date-range-filter)
- [29: What is the difference between a single value filter and a multiple values filter?](#29-what-is-the-difference-between-a-single-value-filter-and-a-multiple-values-filter)
- [30: What is the difference between a filter and a parameter?](#30-what-is-the-difference-between-a-filter-and-a-parameter)
- [31: Can a dataset query a Unity Catalog table directly?](#31-can-a-dataset-query-a-unity-catalog-table-directly)
- [32: What is a serverless SQL warehouse and why do dashboards like it?](#32-what-is-a-serverless-sql-warehouse-and-why-do-dashboards-like-it)
- [33: How do you change the chart type of an existing visualization?](#33-how-do-you-change-the-chart-type-of-an-existing-visualization)
- [34: What does the comparison value on a counter show?](#34-what-does-the-comparison-value-on-a-counter-show)
- [35: What is a pivot table visualization?](#35-what-is-a-pivot-table-visualization)
- [36: What chart types are available in AI/BI dashboards?](#36-what-chart-types-are-available-in-aibi-dashboards)
- [37: How do you sort the data in a visualization?](#37-how-do-you-sort-the-data-in-a-visualization)
- [38: Who owns a dashboard and why does it matter?](#38-who-owns-a-dashboard-and-why-does-it-matter)
- [39: Where do dashboards live in the workspace?](#39-where-do-dashboards-live-in-the-workspace)
- [40: What file format stores a dashboard definition?](#40-what-file-format-stores-a-dashboard-definition)
- [41: How do viewers open a published dashboard?](#41-how-do-viewers-open-a-published-dashboard)
- [42: Do viewers need access to the underlying tables to see a dashboard?](#42-do-viewers-need-access-to-the-underlying-tables-to-see-a-dashboard)
- [43: What is a date parameter and where does its default value come from?](#43-what-is-a-date-parameter-and-where-does-its-default-value-come-from)
- [44: How is the layout of a dashboard page built?](#44-how-is-the-layout-of-a-dashboard-page-built)
- [45: Can you duplicate a dashboard?](#45-can-you-duplicate-a-dashboard)
- [46: How do you add a Genie space to a dashboard?](#46-how-do-you-add-a-genie-space-to-a-dashboard)
- [47: What is the difference between a bar chart and a pie chart for dashboards?](#47-what-is-the-difference-between-a-bar-chart-and-a-pie-chart-for-dashboards)
- [48: What is a map visualization in an AI/BI dashboard?](#48-what-is-a-map-visualization-in-an-aibi-dashboard)
- [49: What is the purpose of a dashboard refresh?](#49-what-is-the-purpose-of-a-dashboard-refresh)
- [50: What is the difference between a SQL alert and a dashboard subscription?](#50-what-is-the-difference-between-a-sql-alert-and-a-dashboard-subscription)

### Moderate Questions (51-100)

- [51: How do you write a parameterized dataset query?](#51-how-do-you-write-a-parameterized-dataset-query)
- [52: How do field filters and parameter filters differ in performance?](#52-how-do-field-filters-and-parameter-filters-differ-in-performance)
- [53: How do you bind one filter widget to several datasets?](#53-how-do-you-bind-one-filter-widget-to-several-datasets)
- [54: How do you set up cross-filtering between two widgets?](#54-how-do-you-set-up-cross-filtering-between-two-widgets)
- [55: How do you stop a widget from responding to filters?](#55-how-do-you-stop-a-widget-from-responding-to-filters)
- [56: How do you configure drill-through from a bar chart to another page?](#56-how-do-you-configure-drill-through-from-a-bar-chart-to-another-page)
- [57: What does publishing a dashboard do, and how do you do it?](#57-what-does-publishing-a-dashboard-do-and-how-do-you-do-it)
- [58: How do embedded credentials differ from viewer credentials when publishing?](#58-how-do-embedded-credentials-differ-from-viewer-credentials-when-publishing)
- [59: When should you publish with embedded credentials instead of viewer credentials?](#59-when-should-you-publish-with-embedded-credentials-instead-of-viewer-credentials)
- [60: How do you share a dashboard with a group and which permissions apply?](#60-how-do-you-share-a-dashboard-with-a-group-and-which-permissions-apply)
- [61: How does publishing with a service principal change what viewers can see?](#61-how-does-publishing-with-a-service-principal-change-what-viewers-can-see)
- [62: How do you create a dashboard schedule and choose its warehouse?](#62-how-do-you-create-a-dashboard-schedule-and-choose-its-warehouse)
- [63: How do subscriptions deliver results to email and Slack?](#63-how-do-subscriptions-deliver-results-to-email-and-slack)
- [64: How does dashboard caching affect how fresh the numbers are?](#64-how-does-dashboard-caching-affect-how-fresh-the-numbers-are)
- [65: How do you choose which warehouse a dashboard uses?](#65-how-do-you-choose-which-warehouse-a-dashboard-uses)
- [66: How do you improve dashboard load time with datasets?](#66-how-do-you-improve-dashboard-load-time-with-datasets)
- [67: Why use pre-aggregated tables or materialized views for dashboards?](#67-why-use-pre-aggregated-tables-or-materialized-views-for-dashboards)
- [68: How do you find the queries a dashboard runs?](#68-how-do-you-find-the-queries-a-dashboard-runs)
- [69: How do you convert a legacy dashboard to an AI/BI dashboard?](#69-how-do-you-convert-a-legacy-dashboard-to-an-aibi-dashboard)
- [70: What changes or gets lost when you migrate a legacy dashboard?](#70-what-changes-or-gets-lost-when-you-migrate-a-legacy-dashboard)
- [71: How do you move legacy SQL alerts and refresh schedules to the new model?](#71-how-do-you-move-legacy-sql-alerts-and-refresh-schedules-to-the-new-model)
- [72: How do Power BI and Tableau connect to Databricks metric views?](#72-how-do-power-bi-and-tableau-connect-to-databricks-metric-views)
- [73: How do AI/BI dashboards compare with Power BI and Tableau?](#73-how-do-aibi-dashboards-compare-with-power-bi-and-tableau)
- [74: How do you embed a dashboard in a web page with basic embedding?](#74-how-do-you-embed-a-dashboard-in-a-web-page-with-basic-embedding)
- [75: What is external embedding and how does a service principal fit in?](#75-what-is-external-embedding-and-how-does-a-service-principal-fit-in)
- [76: How do you create a scoped token for an external embed in Node.js?](#76-how-do-you-create-a-scoped-token-for-an-external-embed-in-nodejs)
- [77: How do you keep dashboards in Git and deploy them with Asset Bundles?](#77-how-do-you-keep-dashboards-in-git-and-deploy-them-with-asset-bundles)
- [78: How do you list dashboards with the Lakeview REST API in Node.js?](#78-how-do-you-list-dashboards-with-the-lakeview-rest-api-in-nodejs)
- [79: How do you publish a dashboard with the REST API in Node.js?](#79-how-do-you-publish-a-dashboard-with-the-rest-api-in-nodejs)
- [80: How do you create a dashboard schedule with the REST API in Node.js?](#80-how-do-you-create-a-dashboard-schedule-with-the-rest-api-in-nodejs)
- [81: How do you query a metric view from a dashboard dataset?](#81-how-do-you-query-a-metric-view-from-a-dashboard-dataset)
- [82: How do you define dimensions and measures in a metric view?](#82-how-do-you-define-dimensions-and-measures-in-a-metric-view)
- [83: What are display names, synonyms and formats in a metric view?](#83-what-are-display-names-synonyms-and-formats-in-a-metric-view)
- [84: How do you write good Genie instructions?](#84-how-do-you-write-good-genie-instructions)
- [85: What are trusted assets in Genie and how do you add one?](#85-what-are-trusted-assets-in-genie-and-how-do-you-add-one)
- [86: What are benchmarks in Genie and how do you use them?](#86-what-are-benchmarks-in-genie-and-how-do-you-use-them)
- [87: How do you start a Genie conversation and read the answer in Node.js?](#87-how-do-you-start-a-genie-conversation-and-read-the-answer-in-nodejs)
- [88: How do you handle the statuses of a Genie message when polling?](#88-how-do-you-handle-the-statuses-of-a-genie-message-when-polling)
- [89: What Unity Catalog permissions do viewers and Genie users need?](#89-what-unity-catalog-permissions-do-viewers-and-genie-users-need)
- [90: How do row filters and column masks affect dashboards and Genie?](#90-how-do-row-filters-and-column-masks-affect-dashboards-and-genie)
- [91: How does the AI assistant help build a dashboard?](#91-how-does-the-ai-assistant-help-build-a-dashboard)
- [92: What is a custom Vega-Lite visualization?](#92-what-is-a-custom-vega-lite-visualization)
- [93: Who can chat with a Genie space?](#93-who-can-chat-with-a-genie-space)
- [94: What drives the cost of an AI/BI dashboard?](#94-what-drives-the-cost-of-an-aibi-dashboard)
- [95: How do you reduce dashboard cost without hurting users?](#95-how-do-you-reduce-dashboard-cost-without-hurting-users)
- [96: How do you deploy a dashboard to several environments with a bundle?](#96-how-do-you-deploy-a-dashboard-to-several-environments-with-a-bundle)
- [97: How do you troubleshoot a dashboard that shows no data for a viewer?](#97-how-do-you-troubleshoot-a-dashboard-that-shows-no-data-for-a-viewer)
- [98: When should you use a dashboard, Genie or a notebook?](#98-when-should-you-use-a-dashboard-genie-or-a-notebook)
- [99: What is the difference between a dashboard filter and a dataset WHERE clause?](#99-what-is-the-difference-between-a-dashboard-filter-and-a-dataset-where-clause)
- [100: How do you decide between a dataset SQL query and a metric view?](#100-how-do-you-decide-between-a-dataset-sql-query-and-a-metric-view)

### Advanced Questions (101-150)

- [101: How does a dashboard query travel from the browser to the warehouse?](#101-how-does-a-dashboard-query-travel-from-the-browser-to-the-warehouse)
- [102: How does a published dashboard differ from the draft in what it stores?](#102-how-does-a-published-dashboard-differ-from-the-draft-in-what-it-stores)
- [103: How do embedded credentials interact with Unity Catalog access controls?](#103-how-do-embedded-credentials-interact-with-unity-catalog-access-controls)
- [104: How would you design external embedding for a multi-tenant SaaS product?](#104-how-would-you-design-external-embedding-for-a-multi-tenant-saas-product)
- [105: How do you pass tenant context to an external embed securely?](#105-how-do-you-pass-tenant-context-to-an-external-embed-securely)
- [106: How do you prevent data leaking across tenants in embedded dashboards?](#106-how-do-you-prevent-data-leaking-across-tenants-in-embedded-dashboards)
- [107: How do you size a SQL warehouse for many concurrent dashboard viewers?](#107-how-do-you-size-a-sql-warehouse-for-many-concurrent-dashboard-viewers)
- [108: How do warehouse auto-stop and cold starts affect dashboard loads?](#108-how-do-warehouse-auto-stop-and-cold-starts-affect-dashboard-loads)
- [109: How do parameter filters change query count and caching?](#109-how-do-parameter-filters-change-query-count-and-caching)
- [110: How do you design dashboards over very large tables?](#110-how-do-you-design-dashboards-over-very-large-tables)
- [111: How do relationship-scoped filters change dashboard behavior?](#111-how-do-relationship-scoped-filters-change-dashboard-behavior)
- [112: What are the limits of cross-filtering with line charts and Vega-Lite?](#112-what-are-the-limits-of-cross-filtering-with-line-charts-and-vega-lite)
- [113: How do you manage dashboard code review and environment variables in a bundle?](#113-how-do-you-manage-dashboard-code-review-and-environment-variables-in-a-bundle)
- [114: How do you build a CI/CD pipeline for dashboards with a service principal?](#114-how-do-you-build-a-cicd-pipeline-for-dashboards-with-a-service-principal)
- [115: How do draft edits and API publishes cause drift, and how do you avoid it?](#115-how-do-draft-edits-and-api-publishes-cause-drift-and-how-do-you-avoid-it)
- [116: How do you scope a Genie space so it avoids ambiguous joins?](#116-how-do-you-scope-a-genie-space-so-it-avoids-ambiguous-joins)
- [117: How does Genie choose context and when does a trusted asset short-circuit SQL generation?](#117-how-does-genie-choose-context-and-when-does-a-trusted-asset-short-circuit-sql-generation)
- [118: How do you measure Genie accuracy with benchmarks over time?](#118-how-do-you-measure-genie-accuracy-with-benchmarks-over-time)
- [119: What are the trade-offs of Genie on raw tables versus metric views?](#119-what-are-the-trade-offs-of-genie-on-raw-tables-versus-metric-views)
- [120: What are the security trade-offs of embedded credentials for Genie?](#120-what-are-the-security-trade-offs-of-embedded-credentials-for-genie)
- [121: Why should you avoid reusing Genie conversation threads across sessions?](#121-why-should-you-avoid-reusing-genie-conversation-threads-across-sessions)
- [122: What causes Genie messages to get stuck in PENDING_WAREHOUSE or fail?](#122-what-causes-genie-messages-to-get-stuck-in-pending_warehouse-or-fail)
- [123: How does metric view materialization speed up dashboards?](#123-how-does-metric-view-materialization-speed-up-dashboards)
- [124: How do metric views keep KPI definitions consistent across dashboards and Genie?](#124-how-do-metric-views-keep-kpi-definitions-consistent-across-dashboards-and-genie)
- [125: How do you plan a migration of hundreds of legacy dashboards?](#125-how-do-you-plan-a-migration-of-hundreds-of-legacy-dashboards)
- [126: What are the caveats of importing Power BI or Tableau reports with Genie Code?](#126-what-are-the-caveats-of-importing-power-bi-or-tableau-reports-with-genie-code)
- [127: How do you migrate legacy refresh schedules into AI/BI schedules?](#127-how-do-you-migrate-legacy-refresh-schedules-into-aibi-schedules)
- [128: How do you audit who viewed and changed dashboards?](#128-how-do-you-audit-who-viewed-and-changed-dashboards)
- [129: How do you attribute dashboard and Genie cost to teams?](#129-how-do-you-attribute-dashboard-and-genie-cost-to-teams)
- [130: A dashboard is slow for executives. How do you diagnose it?](#130-a-dashboard-is-slow-for-executives-how-do-you-diagnose-it)
- [131: Viewers see different numbers than the publisher. Why?](#131-viewers-see-different-numbers-than-the-publisher-why)
- [132: A scheduled subscription did not arrive. How do you debug it?](#132-a-scheduled-subscription-did-not-arrive-how-do-you-debug-it)
- [133: How do you embed a dashboard in a React app with a Node.js backend?](#133-how-do-you-embed-a-dashboard-in-a-react-app-with-a-nodejs-backend)
- [134: How do you choose between a dashboard, Genie and a metric view for a KPI program?](#134-how-do-you-choose-between-a-dashboard-genie-and-a-metric-view-for-a-kpi-program)
- [135: How do time zones affect date filters and date truncation in dashboards?](#135-how-do-time-zones-affect-date-filters-and-date-truncation-in-dashboards)
- [136: What does an .lvdash.json file contain internally?](#136-what-does-an-lvdashjson-file-contain-internally)
- [137: How do the Workspace API and the Lakeview API differ for dashboards?](#137-how-do-the-workspace-api-and-the-lakeview-api-differ-for-dashboards)
- [138: How do you roll back a dashboard after a bad publish?](#138-how-do-you-roll-back-a-dashboard-after-a-bad-publish)
- [139: What are the security and performance trade-offs of custom Vega-Lite charts?](#139-what-are-the-security-and-performance-trade-offs-of-custom-vega-lite-charts)
- [140: How does drill-through choose which filter to set on the target page?](#140-how-does-drill-through-choose-which-filter-to-set-on-the-target-page)
- [141: Why do notebook widgets not carry over to AI/BI dashboards?](#141-why-do-notebook-widgets-not-carry-over-to-aibi-dashboards)
- [142: Who can see draft changes compared with the published dashboard?](#142-who-can-see-draft-changes-compared-with-the-published-dashboard)
- [143: How do you make a dashboard accessible to people using screen readers and color vision differences?](#143-how-do-you-make-a-dashboard-accessible-to-people-using-screen-readers-and-color-vision-differences)
- [144: How do you handle token refresh and caching in an app that embeds dashboards?](#144-how-do-you-handle-token-refresh-and-caching-in-an-app-that-embeds-dashboards)
- [145: How do you keep KPI definitions in one place across many dashboards?](#145-how-do-you-keep-kpi-definitions-in-one-place-across-many-dashboards)
- [146: How do you handle API rate limits when automating dashboards and Genie?](#146-how-do-you-handle-api-rate-limits-when-automating-dashboards-and-genie)
- [147: How do you recover a dashboard after someone deletes it?](#147-how-do-you-recover-a-dashboard-after-someone-deletes-it)
- [148: When is Genie a good fit for a customer-facing app, and what guardrails do you need?](#148-when-is-genie-a-good-fit-for-a-customer-facing-app-and-what-guardrails-do-you-need)
- [149: How do you evaluate whether a dashboard design meets users' needs?](#149-how-do-you-evaluate-whether-a-dashboard-design-meets-users-needs)
- [150: What would you check first when a dashboard cannot be published?](#150-what-would-you-check-first-when-a-dashboard-cannot-be-published)

---

# Easy Questions (1-50)

## 1: What is Databricks AI/BI Dashboards?

AI/BI dashboards are Databricks' built-in dashboard product for analyzing data in Databricks SQL. A dashboard holds one or more pages, and each page holds charts, tables, counters, text and filters that read from datasets. The data comes from SQL queries or tables in Unity Catalog and runs on a SQL warehouse, so access follows Unity Catalog governance. The product was previously called Lakeview, and it includes an AI assistant that helps build pages from a prompt.

## 2: How are AI/BI dashboards related to Lakeview and legacy dashboards?

AI/BI dashboards are the current name for what was called Lakeview dashboards, so you will still see "lakeview" in the REST API paths (for example /api/2.0/lakeview/dashboards) and in the CLI command group. Legacy SQL dashboards are the older type. Creating or cloning them was blocked on April 10, 2025, and they are being retired, so use AI/BI dashboards for all new work. Check the current docs for the exact retirement date in your workspace.

## 3: What is a dataset in an AI/BI dashboard?

A dataset is the data behind one or more widgets. It is usually a SQL query, though it can also point at a table or view, and it runs against a SQL warehouse. Several visualizations can share the same dataset, which keeps the query in one place and lets filters and cross-filtering work across those widgets.

## 4: What is the difference between a dataset and a visualization?

A dataset returns the rows, and a visualization shows those rows in a chart, table or counter. You write the query once in the dataset, then pick how to display its columns in each visualization. Changing the dataset changes every visualization that uses it, while changing a visualization does not change the data it reads.

## 5: How do you create a new dashboard in the Databricks workspace?

Open the workspace, go to the Dashboards area, and create a new AI/BI dashboard. Add a dataset from a SQL query or a table, then add a page and drag widgets onto it. Publish when you are ready to share, since viewers see only the published version. Check the current docs for the exact menu names, which can change between releases.

## 6: What is the difference between the draft and the published dashboard?

Every dashboard has a draft and a published version. Edits change the draft only, so viewers are not affected while you work. Publishing copies the current draft to the published version, and viewers see only that copy. Unpublishing does not delete or change the draft, but it pauses the dashboard's schedules.

## 7: What is a page in an AI/BI dashboard?

A page is one screen inside a dashboard, and a dashboard can have several pages. Each page has its own grid of widgets that you can drag and resize. Pages help you split a large report into sections, such as a summary page and a detail page, and you can link pages with drill-through.

## 8: What widget types can you add to an AI/BI dashboard?

The common widget types are counter, table, pivot table, bar, line, area, combo, pie, scatter, box, histogram, heatmap, funnel and waterfall. Map widgets include choropleth and point maps. There are also text widgets written in Markdown, filter widgets, and custom Vega-Lite visualizations for charts the standard types do not cover. Check the current docs for the full list in your release.

## 9: What is a counter visualization and when do you use it?

A counter shows a single headline number, such as total revenue or active users. It is useful for key performance indicators at the top of a page. A counter can also show a comparison value against a previous period, which helps viewers see whether the number went up or down.

## 10: What is a table widget used for in a dashboard?

A table widget shows rows and columns from a dataset so viewers can see the detail behind a chart. It is the right choice when people need exact values, not a visual trend. Tables can also respond to cross-filtering and drill-through, like other visualizations that use the same dataset.

## 11: What is a text widget used for?

A text widget holds Markdown content that is not driven by data. Authors use it for page titles, section headings, explanations of metrics, and notes about data freshness. It makes a dashboard easier to read without adding a query.

## 12: What is a filter widget?

A filter widget lets viewers narrow the data on a dashboard without editing it. It can bind to fields in one or more datasets, to parameters, or to both. Filter widgets come in several types, including multiple values, single value, date picker, date range, text entry and range slider.

## 13: What is a parameter in an AI/BI dashboard?

A parameter is a named value that a dataset query reads at runtime, written with a named marker such as :start_date. When a viewer changes a parameter filter, the value is substituted into the query and the query runs again. Parameters support the types String, Date, Date and Time, and Numeric.

## 14: What is cross-filtering?

Cross-filtering means that clicking an element in one visualization filters the other visualizations on the same dataset. For example, clicking a bar for one region can update a counter and a table to show only that region. Not every chart type supports it, and you can turn it off for a specific widget. Check the current docs for the list of supported types in your release.

## 15: What is drill-through?

Drill-through lets a viewer click a chart element and open a target page with filters already set to that element. It is a simple way to move from a summary to the detail behind it. Since October 2025, drill-through filters any visualization on the same dataset as the source without an explicit target filter.

## 16: Which SQL warehouse runs dashboard queries?

Dashboard queries run on a SQL warehouse, which is the compute that executes the SQL in each dataset. The dashboard uses the warehouse that is set for it, so choose one that your viewers can use and that has access to the data. Serverless SQL warehouses are a common choice for dashboards. Check the current docs for where the warehouse is selected in the interface.

## 17: Why does a dashboard need a SQL warehouse to be running?

Every dataset query, including the first load and every filter change, needs compute from a SQL warehouse. If the warehouse is stopped, the dashboard has to start it, which adds delay to the first load. Serverless warehouses start quickly, and auto-stop shuts them down after a period of idle time to limit cost.

## 18: What is a Genie space and how does it relate to dashboards?

A Genie space, now called a Genie Agent in the docs, is a chat interface where users ask questions about their data in plain language. It uses the Unity Catalog tables and metric views the author selected. Genie is a separate product from dashboards, but you can add a Genie space to a dashboard so that viewers can ask follow-up questions next to the charts.

## 19: What is a metric view?

A metric view is a Unity Catalog object that defines business metrics and dimensions in YAML, such as total revenue or order count by region. Because the definition lives in one governed place, every dashboard and Genie Agent that uses it gets the same calculation. You query it with SELECT and the MEASURE() function, and you can create it in the UI YAML editor or with CREATE VIEW ... WITH METRICS.

## 20: How do you create a dataset from a SQL query?

In the dashboard's data tab, add a new dataset and write the SQL query in the editor. Run the query against a SQL warehouse to check the result before you use it in widgets. Use named parameter markers, such as :start_date, when a viewer should be able to change a value. A simple example looks like this:

```sql
SELECT region, SUM(amount) AS total_sales
FROM main.sales.orders
WHERE order_date >= :start_date
GROUP BY region
```

## 21: What does the AI assistant do in an AI/BI dashboard?

The built-in AI assistant builds charts and dashboard pages from a natural language prompt. For example, you can ask it for a bar chart of monthly revenue by product, and it proposes the query and the visualization. Always review the generated SQL before you publish, because the assistant can pick the wrong columns or filters.

## 22: How do you share a dashboard with other users?

Open the dashboard's sharing or permissions settings and add users, groups or service principals with the permission level they need. Viewers then open the published dashboard from the workspace. Check the current docs for the exact share dialog wording, since it can change between releases.

## 23: What do the CAN VIEW, CAN RUN, CAN EDIT and CAN MANAGE permissions mean for a dashboard?

CAN VIEW lets a user open the published dashboard and read it. CAN EDIT lets a user change the draft, and CAN MANAGE gives full control, including managing who has access. CAN RUN lets a user run the dashboard's queries and refresh it. Check the current docs for the exact capabilities of CAN RUN, because the difference from CAN VIEW is easy to get wrong.

## 24: How do you schedule a dashboard refresh?

Create a schedule on the published dashboard, choose a cron-style time, and select the warehouse the scheduled run uses. Each schedule runs the published version, so publish any draft changes first. A dashboard can have up to 10 schedules. Check the current docs for the exact steps in the interface, since the menu labels can change.

## 25: What is a subscription on a dashboard?

A subscription sends the results of a scheduled dashboard run to people or destinations, such as email or a Slack channel through a notification destination. Subscriptions are attached to a schedule, and a schedule can have up to 100 subscriptions. You can list, create, get and delete subscriptions, but you cannot edit one in place.

## 26: How do you add a visualization to a dashboard?

Open the dashboard in edit mode, which changes the draft, and add a visualization from one of its datasets. Choose a chart type, then map dataset fields to the axes, values and colors in the widget settings. Drag the widget onto the page grid and resize it, and check the preview before you publish. Menu labels change between releases, so check the current docs for the exact steps.

## 27: What is a field filter?

A field filter is a filter bound directly to a column in a dataset. When a viewer picks a value, the dashboard narrows the rows that the widgets show, without changing the dataset SQL. Field filters are usually faster than parameter filters because the query does not run again on each change. They also work with cross-filtering when the widgets share the same dataset.

## 28: What is a date range filter?

A date range filter lets viewers pick a start date and an end date, and the widgets bound to it show only the rows in that window. You bind it to a date column, so it works like a field filter. Common uses are last 30 days, quarter to date, or a custom period chosen by the viewer. Check the current docs for the list of preset ranges the picker offers.

## 29: What is the difference between a single value filter and a multiple values filter?

A single value filter lets a viewer choose one option, such as one region. A multiple values filter lets the viewer select several options at once, and the widgets show the combined rows. Use single value when each comparison should focus on one item, and multiple values when viewers need to slice a view across a group of items. Both types can be drop-downs with values taken from the dataset.

## 30: What is the difference between a filter and a parameter?

A filter is the control that viewers see and use on the page, such as a drop-down or a date picker. A parameter is a named placeholder inside a dataset query, and its value is inserted when the query runs. A filter widget can feed a parameter, which re-runs the query on each change, or it can apply to a field, which narrows the results without a new query. Parameters are useful when the value must change the SQL itself.

```sql
SELECT region, SUM(amount) AS revenue
FROM main.sales.orders
WHERE order_date >= :start_date
GROUP BY region
```

## 31: Can a dataset query a Unity Catalog table directly?

Yes. A dataset can be a table, a view, or a SQL query that reads from a Unity Catalog table using the full three-level name of catalog, schema and table. The query runs on a SQL warehouse, and the user who edits or publishes the dashboard needs SELECT on the table and USE on its catalog and schema. The simplest dataset is just a select from the table.

```sql
SELECT order_id, order_date, region, amount
FROM main.sales.orders
```

## 32: What is a serverless SQL warehouse and why do dashboards like it?

A serverless SQL warehouse is compute that Databricks manages for you, so there are no clusters to size or patch. It starts in seconds, which keeps the first load of a dashboard fast even after the warehouse has been idle. It also stops automatically when idle, and you pay for active time, which keeps cost low for dashboards that people open only now and then. Check the current docs for available sizes and billing details.

## 33: How do you change the chart type of an existing visualization?

Select the visualization and open its settings, then choose a different chart type from the type selector. The fields you mapped may need to move to new roles, because a bar chart uses axes while a pie chart uses slices and colors. Review the preview after the change and adjust the mappings. Menu wording can change, so check the current docs for the exact path.

## 34: What does the comparison value on a counter show?

A counter shows one large number, and the comparison value adds a second number to compare it with. That second number is usually a previous period, a target, or another reference value taken from the dataset. The counter then shows the difference or the percentage change, so viewers can see whether the number went up or down. Set the comparison field in the counter settings and check the current docs for the exact options.

## 35: What is a pivot table visualization?

A pivot table groups data into rows and columns and shows an aggregated value in each cell, much like a pivot table in a spreadsheet. You might put product category in the rows, month in the columns, and revenue as the value. It is the right choice when viewers need a cross-tab view of two categories at once. Pivot tables also support cross-filtering in current releases.

## 36: What chart types are available in AI/BI dashboards?

The main chart types are bar, line, area, combo, pie, scatter, box, histogram, heatmap, funnel and waterfall. Maps are available as choropleth and point maps, and there are counter and table widgets for single numbers and rows. A pivot table, a text widget for markdown, and custom Vega-Lite charts round out the set. The list grows over time, so check the current docs for the full and latest list.

## 37: How do you sort the data in a visualization?

Open the visualization settings and set the sort on the field that drives the chart, choosing ascending or descending order. Sorting in the widget keeps the order consistent when viewers filter the data. Some chart types sort by a default field, so check that the order you expect is what the preview shows. The current docs describe the exact sort options for each chart type.

## 38: Who owns a dashboard and why does it matter?

The owner is the user who created the dashboard, and that identity matters for two things. Scheduled runs and embedded credentials use the owner's data permissions, so if the owner loses access to a table, the schedule can fail or viewers can lose data. Transferring ownership or publishing with a service principal avoids depending on one person. Check the current docs for the steps to change an owner.

## 39: Where do dashboards live in the workspace?

Dashboards are stored as workspace objects, so you find them in the Workspace browser next to notebooks and queries, in a personal folder or a shared folder. Their location controls who can find them, but sharing permissions control who can open and change them. Moving a dashboard to a shared folder does not by itself give anyone access. Check the current docs for where the dashboard list appears in the navigation.

## 40: What file format stores a dashboard definition?

A dashboard definition is stored in a file with the .lvdash.json extension. The file holds the pages, widgets, datasets, filters and layout as JSON. You can export and import it through the UI, the Workspace API, or the Lakeview REST API, and you can keep it in Git for code review. The name keeps the old Lakeview product name, which is still used in the API and CLI.

## 41: How do viewers open a published dashboard?

Viewers open the dashboard from the workspace list or from a shared link, and they sign in with their Databricks login. They see the published version, not the draft, so edits do not appear until the dashboard is published again. They need at least CAN VIEW permission on the dashboard. Embedded dashboards open the same published version inside a web page.

## 42: Do viewers need access to the underlying tables to see a dashboard?

It depends on how the dashboard is published. With embedded credentials, the queries run with the publisher's data permissions, so viewers can see results without access to the tables. With viewer credentials, each viewer needs SELECT on the tables and USE on their catalog and schema, so the dashboard shows only what that user is allowed to see. Check the current docs for the exact permissions in your workspace.

## 43: What is a date parameter and where does its default value come from?

A date parameter is a named value of type Date or Date and Time that dataset SQL reads with a colon, such as :start_date. Its default is set in the parameter settings, either as a fixed date or as a relative default that the editor offers. Viewers can change the value with a filter widget bound to the parameter. Check the current docs for the list of relative defaults.

## 44: How is the layout of a dashboard page built?

Each page is a grid, and you place widgets by dragging them to a position and resizing them from the corners. Widgets snap to the grid, so rows of counters and charts line up cleanly. A dashboard can have several pages, and text widgets with markdown work well for headings and notes. Check the current docs for the grid size and any layout presets.

## 45: Can you duplicate a dashboard?

Yes, you can copy a dashboard from its menu in the workspace, which gives you a new dashboard to change without touching the original. The copy starts as a draft, so you must publish it before viewers can see it. Check the current docs for exactly what the copy includes, such as whether schedules and subscriptions come with it. Copying is the usual way to test a change safely.

## 46: How do you add a Genie space to a dashboard?

Genie spaces are now called Genie Agents, and you can add one to a dashboard as a separate element next to your visualizations. In the dashboard editor, add the Genie Agent from the add menu and pick the agent you want to show. Viewers can then ask questions in the dashboard, and the answers follow the same credential rules as the dashboard. Check the current docs for the exact menu path in your release.

## 47: What is the difference between a bar chart and a pie chart for dashboards?

A bar chart compares values across many categories, and viewers can judge the lengths quickly, even when the values are close. A pie chart shows how parts add up to a whole, but it works only with a few slices, usually two to five. For most dashboards, use a bar chart by default and reserve a pie chart for a simple share-of-total view. This question is about choosing the right visual for a dashboard, and the answer is the same across AI/BI dashboard charts.

## 48: What is a map visualization in an AI/BI dashboard?

A map visualization shows geographic data on a map. A point map places markers at latitude and longitude values, which suits stores, sites or events. A choropleth map shades regions, such as countries or states, by a value, which suits sales or population by area. Check the current docs for the region types and the geographic fields that each map needs.

## 49: What is the purpose of a dashboard refresh?

A refresh runs the dashboard queries again so the numbers reflect the latest data in the tables. In the editor, a refresh shows the current data for the draft. For a published dashboard, a scheduled refresh updates the stored results on a cron-like schedule, so viewers load fresh numbers without waiting for the queries. Check the current docs for how refresh interacts with result caching.

## 50: What is the difference between a SQL alert and a dashboard subscription?

A dashboard subscription is a scheduled report. It sends a copy of the published dashboard to people by email, Slack or a webhook at a set time, whether or not anything changed. A SQL alert is different because it watches one query result and sends a notification only when a condition is met, such as a value going above a threshold. Use a subscription for a regular digest and an alert for an event that needs action. Check the current docs for alert setup, since that feature lives in the SQL editor.

# Moderate Questions (51-100)

## 51: How do you write a parameterized dataset query?

Write the dataset as a normal SQL query that runs on a SQL warehouse, and mark each variable with a named marker such as :region. Then define a parameter with the same name in the dataset, choose its type (String, Date, Date and Time, or Numeric), and set a default. The default is used until a filter sets a value, so pick one that loads quickly. Named markers are the syntax the dashboard expects, so older double-brace parameters need to be converted.

```sql
SELECT order_date, region, SUM(amount) AS revenue
FROM main.sales.orders
WHERE region = :region
  AND order_date BETWEEN :start_date AND :end_date
GROUP BY order_date, region
```

## 52: How do field filters and parameter filters differ in performance?

Field filters apply to fields the dataset already returns, and the docs describe them as usually faster. Parameter filters put the chosen value into the SQL at run time, so every change sends a new query to the warehouse. Parameter filters are more flexible because they can work inside subqueries and conditional logic, which a field filter cannot reach. Use field filters by default and switch to parameters only when the logic needs them. Check the current docs for the exact mechanism and how caching applies to each.

## 53: How do you bind one filter widget to several datasets?

A filter widget can bind to fields in more than one dataset, to parameters, or to both. Open the filter's settings, add the field from each dataset you want it to control, and pick the matching field in each one. The bound fields should hold the same kind of values, or some datasets will show no matching rows when the filter changes. A filter that must bind to a field for cross-filtering should use a static value list. Test each visualization after binding, since a visualization whose dataset has no bound field will ignore the filter. Check the current docs for the exact steps in the editor.

## 54: How do you set up cross-filtering between two widgets?

Cross-filtering works automatically for supported visualizations that use the same dataset. Put the two widgets on the same dataset, then click a bar or slice in the source widget, and the other widget updates to match. Widgets on different datasets do not cross-filter, so join the data in one dataset if you need that. Line, combo and area charts were added to cross-filtering in June 2026 according to the release notes. Custom Vega-Lite specs with more than one view need a declared point selection parameter, so check the current docs before relying on them.

## 55: How do you stop a widget from responding to filters?

Open the widget's filter settings and choose to ignore page-level or global filters, or to ignore cross-filter selections. This keeps the widget fixed to its author's view, which suits a reference figure such as an all-time total beside a filtered trend. Global filters still apply across pages to every visualization that shares the dataset, so check each widget after you add a new global filter. Check the current docs for the exact menu names, since the editor changes often.

## 56: How do you configure drill-through from a bar chart to another page?

Drill-through opens a target page when someone clicks an element in a source chart, and the target page starts with filters set from that click. Build the target page first, with the detail widgets you want to show. Then, in the bar chart's interaction settings, turn on drill-through and choose that page. Since the October 2025 release notes, the drill-through filter applies to any visualization on the same dataset as the source, so you may not need an explicit target filter. Publish and test as a viewer, because that is what your users will see. Check the current docs for the exact setting names.

## 57: What does publishing a dashboard do, and how do you do it?

Publishing copies the current draft to the published version, and viewers see only that published copy. Edits you make afterward stay in the draft until you publish again. You can publish from the editor's Publish button or with the REST publish call, a POST to /api/2.0/lakeview/dashboards/{dashboard_id}/published. Unpublishing leaves the draft unchanged but pauses the schedules. The publisher needs the Databricks SQL access entitlement, because the publish endpoint requires it.

## 58: How do embedded credentials differ from viewer credentials when publishing?

Embedded credentials, which is the API default with embed_credentials set to true, run viewers' queries with the publisher's data permissions. Viewer credentials, with embed_credentials set to false, run each query with the viewer's own Unity Catalog permissions, so each person sees only the data they can read. Embedded credentials are simpler to share widely, while viewer credentials are safer for per-user or row-restricted data. Genie inside a dashboard follows the same model. OpenSharing datasets are not supported with embedded credentials for Genie.

## 59: When should you publish with embedded credentials instead of viewer credentials?

Use embedded credentials when a team needs a curated view, such as an executive KPI dashboard, and the viewers should not need direct access to the underlying tables. Before you publish, check that the datasets return only what you intend to share, because every viewer gets the same result. Keep the dashboard owner a stable account, since the owner matters for scheduled runs and embedded credentials. Use viewer credentials when access is governed per person, for example regional sales where each manager should see only their own region. Check the current docs for the latest guidance on choosing between the two.

## 60: How do you share a dashboard with a group and which permissions apply?

Open the dashboard's share dialog, add the group, and choose one of CAN VIEW, CAN RUN, CAN EDIT, or CAN MANAGE. CAN EDIT lets a person change the draft, and CAN MANAGE also lets them manage who has access. Dashboard permissions control the dashboard itself, not the data behind it, so group members usually still need Unity Catalog access unless the dashboard uses embedded credentials. Grant the lowest level that does the job. Check the current docs for the exact actions each level allows.

## 61: How does publishing with a service principal change what viewers can see?

When a dashboard is published with a service principal's token, its queries run with that service principal's permissions. Viewers can then see the dashboard even if they have no direct access to the tables behind it. This suits a broad internal report or a customer-facing view, but everyone with dashboard access sees whatever the service principal can read. Give the service principal read-only access to only the schemas the dashboard needs, and rotate its credentials like any other service account. Check the current docs for the exact steps to publish with a service principal.

## 62: How do you create a dashboard schedule and choose its warehouse?

Open the schedule settings for the published dashboard, set a cron-like timetable and time zone, and choose the SQL warehouse that runs the refresh. Check the current docs for where the warehouse is set and how the schedule expression is written. A dashboard can have up to 10 schedules, and each one runs the published version, not the draft. Through the REST API, create a schedule with a POST to /api/2.0/lakeview/dashboards/{dashboard_id}/schedules. Confirm the schedule fires after the upstream data load finishes.

## 63: How do subscriptions deliver results to email and Slack?

A subscription attaches a recipient to a schedule. Recipients are either individual users or notification destinations, and a notification destination can be an email address, a Slack destination, or a webhook. Set up the notification destination in the workspace first, then add it as a subscriber on the schedule. Each schedule allows up to 100 subscriptions. Subscriptions support list, create, get, and delete through the API but not update, so to change one you delete it and create it again. Check the current docs for the message format and any attachment options.

## 64: How does dashboard caching affect how fresh the numbers are?

Dashboards cache results, so a repeat load can show a result computed earlier, and the numbers can lag behind the underlying tables. A scheduled refresh recomputes the published results on a timetable, which keeps viewers on fresh numbers after each run. If the schedule runs before the upstream load finishes, the cached result will still reflect the old data. Changing a parameter filter re-runs the query, so that view gets a new result. Check the current docs for how long cached results are kept.

## 65: How do you choose which warehouse a dashboard uses?

A dashboard runs its queries on a SQL warehouse, so the warehouse choice drives both speed and cost. Serverless warehouses start quickly and suit most dashboards, while a larger pro or classic warehouse may suit heavy queries with many concurrent viewers. Keep dashboard traffic on its own warehouse, separate from ETL jobs and ad hoc notebook work, so one workload does not slow the other. Schedules can use a warehouse too, so check which one each refresh uses. Check the current docs for the warehouse types and sizes on offer.

## 66: How do you improve dashboard load time with datasets?

Start with the datasets, because each widget reads from one. Build each dataset to return only the columns and rows its widgets need, with a sensible default date range, and do the aggregation in SQL rather than pulling detail rows into the browser. Prefer field filters over parameter filters where they do the job, and reduce the number of widgets on each page. For heavy calculations, use the pre-aggregated tables or materialized views described in the next question. Measure the result in the query history rather than guessing.

## 67: Why use pre-aggregated tables or materialized views for dashboards?

A pre-aggregated table or materialized view stores the answer ahead of time, so each dashboard load or filter change reads a small result instead of scanning raw rows. That lowers warehouse time, cost, and the wait for viewers. The trade-off is freshness, because the aggregate is only as current as its last refresh. Metric views can also materialize results through their own materialization block, with a schedule. A simple example:

```sql
CREATE MATERIALIZED VIEW main.sales.daily_revenue AS
SELECT order_date, region, SUM(amount) AS revenue
FROM main.sales.orders
GROUP BY order_date, region;
```

## 68: How do you find the queries a dashboard runs?

Open the dashboard editor and look at each dataset, since every dataset shows the SQL it runs. To see what actually ran, check the query history of the SQL warehouse, filtered to the dashboard's activity, or query the system.query.history system table if your workspace has it. Exporting the dashboard as a .lvdash.json file puts all the dataset queries in one reviewable file. Check which identity the queries ran as, because embedded credentials change that. Check the current docs for the columns and access rules of the query history table.

## 69: How do you convert a legacy dashboard to an AI/BI dashboard?

Open the legacy dashboard's menu and choose the option to clone it to an AI/BI dashboard. The tool creates a new copy and leaves the original unchanged. Legacy dashboards with more than 100 widgets are above the limit for conversion, so split them first. Review the new dashboard, fix the elements the tool marks as unsupported, check the converted parameter queries, and publish once it matches the original. Check the current docs for the menu wording.

## 70: What changes or gets lost when you migrate a legacy dashboard?

Unsupported elements show an error on the copy instead of being copied, so you must rebuild those by hand. Query parameters must use named marker syntax, and the tool tries to convert the old format, so check every converted query. Visual settings may not carry over exactly, so compare each page with the original. Do not assume schedules, subscriptions, or sharing came across; re-create and test each one. Check the current docs for the full list of what the migration keeps.

```sql
-- Legacy parameter (double braces)
SELECT * FROM main.sales.orders WHERE region = '{{ region }}'

-- AI/BI dataset parameter (named marker, defined on the dataset)
SELECT * FROM main.sales.orders WHERE region = :region
```

## 71: How do you move legacy SQL alerts and refresh schedules to the new model?

Legacy refresh schedules map to dashboard schedules, which run the published dashboard on a timetable and can send results through subscriptions. Legacy SQL alerts are a separate feature that checks a condition on a query result and notifies people when it is met, so they do not map one-to-one onto a dashboard subscription. Recreate each alert against the dataset query or a saved query, then set the same threshold and recipients. Check the current docs for the supported alert path. Test each replacement with a known value before you turn off the old one.

## 72: How do Power BI and Tableau connect to Databricks metric views?

Power BI and Tableau connect to a Databricks SQL warehouse through their Databricks connectors, and both can read metric views there. Measures defined in the metric view are then reused by the BI tool, so the business logic lives in one place in Unity Catalog. Check the partner docs for the connector version and how each tool queries metric view measures, because the level of support differs. Access to the metric view still follows Unity Catalog permissions.

## 73: How do AI/BI dashboards compare with Power BI and Tableau?

AI/BI dashboards are native to Databricks SQL and Unity Catalog, so governance and permissions come from the same place as the data, with no separate model to maintain. Power BI and Tableau offer deeper modeling, finer control over design, and wider adoption across many non-Databricks sources. For a team that already runs on Databricks and wants quick, governed dashboards, AI/BI is a good fit. For an organization with a large existing Power BI or Tableau estate, those tools may remain the better choice, and both can read the same warehouse or metric views. Genie Code can import Power BI and Tableau reports as a preview.

## 74: How do you embed a dashboard in a web page with basic embedding?

Basic embedding places the dashboard in an iframe. Copy the embed URL that the dashboard shows in the UI, and make sure a workspace admin has allowed embedding under Manage dashboard and Genie Agent embedding in the admin console. Viewers sign in with their own Databricks login, so they must be workspace users with access to the dashboard. Check the current docs for the exact embed URL format.

```html
<iframe
  src="PASTE_EMBED_URL_HERE"
  width="100%"
  height="600"
  frameborder="0"
></iframe>
```

## 75: What is external embedding and how does a service principal fit in?

External embedding is for apps whose viewers are not Databricks users, such as SaaS customers. A service principal authenticates your server to the Databricks API, and for each viewer your server exchanges that identity for a user-scoped scoped access token. Your server then returns the embed URL to the browser. The service principal secret must stay on the server, and the browser should only ever receive the short-lived token or URL. Check the current docs for the exact endpoints and token lifetimes.

## 76: How do you create a scoped token for an external embed in Node.js?

Your server authenticates as the service principal, asks Databricks for a scoped access token for one viewer, and returns the embed URL to the browser. The service principal secret and its token must stay on the server. The helper below wraps the Databricks REST API and is defined only here; later Node.js answers in this batch reuse it. The scoped token endpoint and its body fields are not covered in this summary, so check the current docs before you run this code.

```javascript
const DATABRICKS_HOST = process.env.DATABRICKS_HOST; // e.g. https://adb-123.azuredatabricks.net
const DATABRICKS_TOKEN = process.env.DATABRICKS_TOKEN;

async function dbx(path, init = {}) {
  const res = await fetch(`${DATABRICKS_HOST}${path}`, {
    ...init,
    headers: {
      Authorization: `Bearer ${DATABRICKS_TOKEN}`,
      "Content-Type": "application/json",
      ...init.headers,
    },
  });
  if (!res.ok)
    throw new Error(`Databricks API ${res.status}: ${await res.text()}`);
  return res.json();
}

// Server side only. Replace the placeholder path and body with the
// scoped token endpoint and fields from the current docs.
async function createViewerToken(dashboardId, viewerId) {
  return dbx("/api/2.0/<scoped-token-endpoint-from-current-docs>", {
    method: "POST",
    body: JSON.stringify({ dashboard_id: dashboardId, user_id: viewerId }),
  });
}
```

## 77: How do you keep dashboards in Git and deploy them with Asset Bundles?

Export the dashboard as a .lvdash.json file from the UI, the Workspace API, or the Lakeview REST API, then commit that file to Git so changes show up in diffs and pull requests. An Asset Bundle points at the file under resources.dashboards in databricks.yml using file_path. Deploying the bundle then pushes the dashboard to the workspace. Check the current docs for the full bundle schema.

```yaml
resources:
  dashboards:
    sales_overview:
      display_name: Sales overview
      file_path: ./dashboards/sales_overview.lvdash.json
```

## 78: How do you list dashboards with the Lakeview REST API in Node.js?

Send a GET request to /api/2.0/lakeview/dashboards, which returns a dashboards array of draft dashboards the token can see. If there are more results, follow the page token in the response; check the current docs for the exact paging parameter names. This reuses the dbx helper from question 76.

```javascript
const data = await dbx("/api/2.0/lakeview/dashboards?page_size=50");
for (const d of data.dashboards ?? []) {
  console.log(d.dashboard_id, d.display_name);
}
```

## 79: How do you publish a dashboard with the REST API in Node.js?

Publishing copies the current draft to the published version, which is the only version viewers see. Send a POST to the published path of the dashboard and set embed_credentials to decide whose data permissions viewers use. Set it to false if each viewer should use their own Unity Catalog permissions. This reuses the dbx helper from question 76, and the warehouse_id field is the warehouse that runs the queries; confirm the body fields in the current docs.

```javascript
const dashboardId = process.env.DASHBOARD_ID;
const WAREHOUSE_ID = process.env.WAREHOUSE_ID;

const published = await dbx(
  `/api/2.0/lakeview/dashboards/${dashboardId}/published`,
  {
    method: "POST",
    body: JSON.stringify({
      embed_credentials: true,
      warehouse_id: WAREHOUSE_ID,
    }),
  },
);
console.log(published);
```

## 80: How do you create a dashboard schedule with the REST API in Node.js?

A schedule runs the published dashboard on a cron-like timetable, so publish the dashboard first. Send a POST to the schedules path with a Quartz cron expression, a time zone, and the warehouse to use. A dashboard can have up to 10 schedules. This reuses the dbx helper from question 76; check the current docs for the exact body field names.

```javascript
const dashboardId = process.env.DASHBOARD_ID;
const WAREHOUSE_ID = process.env.WAREHOUSE_ID;

const schedule = await dbx(
  `/api/2.0/lakeview/dashboards/${dashboardId}/schedules`,
  {
    method: "POST",
    body: JSON.stringify({
      display_name: "Daily refresh",
      warehouse_id: WAREHOUSE_ID,
      cron_schedule: {
        quartz_cron_expression: "0 0 7 * * ?",
        timezone_id: "UTC",
      },
      pause_status: "UNPAUSED",
    }),
  },
);
console.log(schedule);
```

## 81: How do you query a metric view from a dashboard dataset?

Write a normal SELECT against the metric view by its three-part Unity Catalog name, list the dimensions you want in GROUP BY, and wrap each measure name in MEASURE(). Databricks applies the measure definition from the metric view, so a dashboard, Genie and other tools all get the same number. The same query works in a dataset.

```sql
SELECT
  region,
  MEASURE(total_revenue),
  MEASURE(order_count)
FROM main.sales.sales_metrics
GROUP BY region;
```

## 82: How do you define dimensions and measures in a metric view?

A metric view is a Unity Catalog object defined in YAML. Fields are the columns you group by, and measures are the aggregations you want to reuse, both set under a version and a source table. Use spec version 1.1 for the newer features. The key names below follow the current examples; check the current docs if your workspace reports an error.

```yaml
version: 1.1
source: main.sales.orders
fields:
  - name: region
    expr: region
  - name: order_month
    expr: date_trunc('MONTH', order_date)
measures:
  - name: total_revenue
    expr: SUM(amount)
  - name: order_count
    expr: COUNT(1)
```

## 83: What are display names, synonyms and formats in a metric view?

These are presentation and search aids on fields and measures. The display name is the friendly label people see in dashboards and Genie. Synonyms are alternate words users might type, such as sales for revenue. Synonyms need spec version 1.1, and you can add up to 10 per item, each up to 255 characters. Check the current docs for the accepted format values.

```yaml
measures:
  - name: total_revenue
    expr: SUM(amount)
    display_name: Total revenue
    synonyms:
      - sales
      - revenue
```

## 84: How do you write good Genie instructions?

A Genie space (now called Genie Agent) uses instructions as plain-text rules about business terms and logic, such as what revenue means in your company. Keep the list short and specific, because long instruction sets are hard for the agent to follow. The docs advise improving dataset descriptions, SQL expressions and example SQL first, and using instructions only as a last resort. Test each rule with a few questions before you rely on it.

## 85: What are trusted assets in Genie and how do you add one?

Trusted assets are parameterized example SQL queries and SQL functions whose logic an author has verified. When Genie uses one to answer a question, the answer comes from that verified logic instead of a fresh guess. Add them in the Genie Agent settings as example SQL with named parameters, or register a SQL function, and check the current docs for the exact screens in your workspace. Use them for the questions your business asks most often and where a wrong answer would be costly.

## 86: What are benchmarks in Genie and how do you use them?

Benchmarks are test sets of questions, with expected answers, that measure how accurately a Genie Agent responds. A set can hold up to 500 questions per agent. The docs recommend 2 to 4 phrasings for each question so you test how people really ask. Benchmarks only evaluate the agent; Genie does not learn from them. Rating modes differ by doc page, so check the mode your workspace uses before you compare scores.

## 87: How do you start a Genie conversation and read the answer in Node.js?

Start a conversation with a POST to the start-conversation path of the Genie Agent, which creates the conversation and sends the first message. The response gives you the conversation and message IDs, and you then GET that message to read its status and result. The message is not final until its status is terminal, so see the next question for polling. This reuses the dbx helper from question 76; check the current docs for the exact response fields.

```javascript
const GENIE_SPACE_ID = process.env.GENIE_SPACE_ID;
const spacePath = `/api/2.0/genie/spaces/${GENIE_SPACE_ID}`;

const start = await dbx(`${spacePath}/start-conversation`, {
  method: "POST",
  body: JSON.stringify({ content: "Total sales by region last quarter" }),
});

const msg = await dbx(
  `${spacePath}/conversations/${start.conversation_id}/messages/${start.message_id}`,
);
console.log(msg.status, msg.content);
```

## 88: How do you handle the statuses of a Genie message when polling?

A message moves through intermediate statuses such as FETCHING_METADATA, FILTERING_CONTEXT, ASKING_AI and PENDING_WAREHOUSE before it ends. COMPLETED, FAILED and CANCELLED are the terminal states, so stop polling when you see one of them. The docs suggest polling every 1 to 5 seconds, backing off up to 1 minute between tries, and giving up after about 10 minutes. This reuses the dbx helper from question 76.

```javascript
const TERMINAL = new Set(["COMPLETED", "FAILED", "CANCELLED"]);

async function waitForMessage(spaceId, conversationId, messageId) {
  const path = `/api/2.0/genie/spaces/${spaceId}/conversations/${conversationId}/messages/${messageId}`;
  const deadline = Date.now() + 10 * 60 * 1000;
  let delay = 1000;

  while (Date.now() < deadline) {
    const msg = await dbx(path);
    if (TERMINAL.has(msg.status)) return msg;
    await new Promise((resolve) => setTimeout(resolve, delay));
    delay = Math.min(delay * 2, 60000);
  }
  throw new Error("Genie message did not finish within 10 minutes");
}
```

## 89: What Unity Catalog permissions do viewers and Genie users need?

When a dashboard uses viewer credentials, each viewer needs SELECT on the tables or views and USE CATALOG and USE SCHEMA on their parent catalog and schema. With embedded credentials, viewers do not need direct table access, because the publisher's data permissions apply. Genie users need access to the Genie Agent itself, and to the data it reads when the agent is not using embedded credentials. Check the current docs for the exact warehouse permission wording in each case.

## 90: How do row filters and column masks affect dashboards and Genie?

Row filters and column masks are enforced by Unity Catalog on every query, so a dashboard or Genie answer only shows the rows and values the querying identity may see. That identity is the viewer when credentials are not embedded, and the publisher when they are. Publishing with embedded credentials therefore applies the publisher's policy for every viewer, which can expose data a viewer should not see or hide data they should see. Review the policies before you publish, and check the current docs for how Genie handles masks.

## 91: How does the AI assistant help build a dashboard?

The AI assistant takes a plain-English prompt and proposes a chart or a whole page using the datasets you already have. It writes the SQL behind each chart, so you must read that SQL and confirm the dataset it queries. It speeds up the first draft, but the author still checks the numbers, sets the layout and names the filters. Review it the same way you would review a query written by a colleague.

## 92: What is a custom Vega-Lite visualization?

A custom Vega-Lite visualization lets you write a Vega-Lite spec for a chart the built-in widget types cannot draw. A single-view spec cross-filters by default. A layered or multi-view spec must declare the databricks_mark_selection parameter as a point selection, because interval selections are not supported. Use it only when a built-in chart cannot show the design you need, and check the current docs for the supported spec details.

## 93: Who can chat with a Genie space?

Access to a Genie space (now called Genie Agent) is controlled by its own permissions, which decide who can open it and ask questions. Being able to chat is not the same as seeing data, because the agent still reads the underlying tables under the credentials it uses. Users without Unity Catalog access to those tables will not get answers from them unless embedded credentials are in use. Check the current docs for the exact permission levels that allow chat.

## 94: What drives the cost of an AI/BI dashboard?

Most of the cost is SQL warehouse compute time. Each dashboard query, each scheduled refresh and each Genie question runs on a SQL warehouse, and serverless warehouses bill for active time. Cached results avoid repeat compute, but changing a parameter filter runs the query again. Check the current billing docs for the exact SKUs and rates.

## 95: How do you reduce dashboard cost without hurting users?

Start with pre-aggregated datasets or metric views with materialization, so each load scans less data. Narrow the default date range and cut scheduled refreshes to the times people actually read the dashboard. Use a smaller warehouse and keep auto-stop short, so idle time does not bill. Users see the same numbers, just sooner and at lower cost.

## 96: How do you deploy a dashboard to several environments with a bundle?

Define the dashboard once in the bundle and declare a dev target and a prod target, each with its own settings. Point each target at its own workspace and catalog, so the same .lvdash.json file serves both places. Deploy to each target with the bundle deploy command, and keep the file under Git review so changes reach prod only after approval. Check the current docs for how variables and catalog names are handled per target.

```yaml
targets:
  dev:
    mode: development
  prod:
    mode: production
resources:
  dashboards:
    sales_overview:
      display_name: Sales overview
      file_path: ./dashboards/sales_overview.lvdash.json
```

## 97: How do you troubleshoot a dashboard that shows no data for a viewer?

Work through the likely causes in order. First, confirm the dashboard is published, since viewers see only the published version and a dashboard that was never published or was unpublished returns NOT_FOUND. Second, if credentials are not embedded, check that the viewer has SELECT, USE CATALOG and USE SCHEMA, and access to the warehouse. Third, check for row filters that hide all rows for that viewer, and for filter defaults that point at values with no data.

## 98: When should you use a dashboard, Genie or a notebook?

Use a dashboard for a fixed set of metrics that people check on a regular schedule, with a layout you control. Use Genie for ad hoc questions asked in plain English, especially by people who do not want to build charts. Use a notebook for exploration, custom code or multi-step analysis that a dashboard cannot express. The three often work together: the dashboard for the routine view, Genie for follow-up questions.

## 99: What is the difference between a dashboard filter and a dataset WHERE clause?

A WHERE clause in the dataset query is part of the data itself, so it applies to every visualization that uses that dataset and cannot be changed by viewers. A dashboard filter is applied at runtime and lets viewers choose the scope on their own. Use the WHERE clause to exclude data for everyone, such as test accounts, and use a filter when people should pick what they look at. Check the current docs for how parameters in the WHERE clause interact with filters.

## 100: How do you decide between a dataset SQL query and a metric view?

Use a metric view when a business measure must be defined once and reused across dashboards, Genie and other BI tools, because it carries the definitions, synonyms and governance with it. Use a dataset SQL query for a one-off shape that only one dashboard needs, or for logic a metric view cannot express. Metric views can also use materialization, so you do not have to give up speed to get consistency.

# Advanced Questions (101-150)

## 101: How does a dashboard query travel from the browser to the warehouse?

The browser renders the dashboard page and sends each widget's request to the Databricks workspace, which resolves the widget's dataset and parameter values into a SQL statement. The statement runs on the SQL warehouse attached to the dashboard, under the identity chosen at publish time (publisher credentials or the viewer's own). The result comes back to the browser, which draws the chart and applies field filters and cross-filters locally where it can. Results can be served from the dashboard result cache when the same query was already run. The internal service hops are not fully documented, so check the current docs before relying on a specific path in a design review.

## 102: How does a published dashboard differ from the draft in what it stores?

The draft is the working definition: pages, datasets, widgets, layout, filters and parameters, all editable. Publishing copies that definition into a separate published version, which is a snapshot. Viewers only ever see the snapshot, and later draft edits do not reach them until the next publish. The publish settings, such as whether embedded credentials are used and which identity runs the queries, are stored with the published version. Unpublishing keeps the draft intact but removes the live version and pauses its schedules.

## 103: How do embedded credentials interact with Unity Catalog access controls?

Unity Catalog still enforces every check, but the identity it checks changes. With embedded credentials, queries run as the publisher, so SELECT, USE CATALOG and USE SCHEMA are evaluated against the publisher, and row filters and column masks are applied for that identity. With viewer credentials, the same checks run for each viewer. A viewer can therefore see a subset of data in one mode and the full data in the other. Design the publisher identity with least privilege, because it becomes the ceiling for everything viewers see.

## 104: How would you design external embedding for a multi-tenant SaaS product?

Use one published dashboard, parameterized or filtered by tenant context, rather than one dashboard per customer. Your app authenticates end users itself. A service principal calls the Databricks API from your backend, and your backend exchanges it for a scoped token for each viewer, then returns the embed URL to the browser. Tenant isolation should come from the data layer: row filters keyed on the tenant identity, or separate schemas or catalogs per tenant for strong separation. Do not rely on dashboard filter widgets for security, because a viewer can change them. Test with at least two tenant identities before release.

## 105: How do you pass tenant context to an external embed securely?

The server decides the tenant. It reads the tenant from the authenticated session your backend already trusts, then uses that value when it requests the scoped token. The browser should never supply the tenant ID, because any value it sends can be changed. Keep the service principal secret on the server only. Check the current external embedding docs for the exact mechanism that carries the tenant into the token or the embed, since the parameter names may differ from what your code expects.

```javascript
// Server-side only (Node.js 18+). The browser never sees the secret or chooses the tenant.
async function createEmbedSession(req) {
  const session = await getAuthenticatedSession(req); // your existing auth layer
  const tenantId = session.tenantId; // from the server session, not the request body
  const token = await requestScopedToken({
    userId: session.userId,
    tenantId, // mapped to a row filter in Unity Catalog
  });
  return { embedUrl: buildEmbedUrl(token) };
}
```

## 106: How do you prevent data leaking across tenants in embedded dashboards?

Put the boundary where the query runs. Use Unity Catalog row filters and column masks keyed on the tenant or user identity, or give each tenant its own schema or catalog so a query cannot reach another tenant's rows at all. Never trust a dashboard filter or a client-side value as the boundary. Test with two tenant identities and confirm that each one sees only its own rows in every widget, including Genie answers. Check how result caching is keyed for your setup, and verify it with a cross-tenant test instead of assuming.

## 107: How do you size a SQL warehouse for many concurrent dashboard viewers?

Start from the query load, not the viewer count. Each dashboard load sends one query per widget that uses a dataset, and a cache hit avoids the warehouse entirely. Watch queue time and concurrency in the warehouse monitoring and query history, not only the query duration. Serverless warehouses scale out for concurrency, so the main decisions are the size of each cluster and the maximum scaling. Keep dashboard traffic on its own warehouse so that heavy ETL jobs do not slow executive views. Check the current scaling settings in the docs, since they change over time.

## 108: How do warehouse auto-stop and cold starts affect dashboard loads?

If the warehouse is stopped, the first viewer waits while it starts, and that delay shows up as a slow first load. Serverless warehouses start in seconds, which makes this much less of a problem than on classic warehouses. Set auto-stop long enough to cover business hours, and short enough to avoid idle cost. For a known morning peak, schedule the dashboard a few minutes before people arrive, so the warehouse and the cache are warm when they open it. A shorter auto-stop saves money but makes cold starts more frequent.

## 109: How do parameter filters change query count and caching?

A field filter works on the fields of a dataset result, so changing it usually does not require a new warehouse query. A parameter filter puts its value into the SQL, so every change re-runs the query for each widget that uses that parameter. Each distinct value is a separate cache entry, which means open-ended text parameters give poor cache hit rates. Use bounded choice lists or date ranges where possible, and bind a parameter only to the datasets that need it. Count the widgets on a page before adding a parameter, because the cost grows with that number.

## 110: How do you design dashboards over very large tables?

Move the heavy work out of the dashboard. Build datasets that already aggregate to the grain people read, such as day by region, instead of pointing widgets at fact tables. Require a date range parameter with a sensible default, so a page never scans all history by accident. Use materialized views or metric views with materialization for common KPIs. Avoid table widgets that list millions of rows, and offer a drill-through page for detail instead. Partition or cluster the underlying tables on the date columns people filter on, and check the data engineering docs for the details.

## 111: How do relationship-scoped filters change dashboard behavior?

Relationship-scoped filters are in public preview as of September 2026. Each widget responds only to filters whose dataset is related to the widget, so a filter that applies to sales data no longer changes an unrelated widget that only shows inventory. This reduces surprises on dashboards with many datasets. The consequence is that the relationships between datasets must be set correctly, or some widgets will stop responding to filters they should use. Because the feature is in preview, check the current docs for how relationships are defined and whether it is available in your workspace.

## 112: What are the limits of cross-filtering with line charts and Vega-Lite?

Cross-filtering works between visualizations that use the same dataset. Line, combo and area charts were added to cross-filtering in June 2026 according to the release notes, so confirm that against the docs for your workspace. Custom Vega-Lite specs are handled differently. A single-view spec cross-filters by default. A layered or multi-view spec must declare the databricks_mark_selection parameter as a point selection, and interval selections are not supported. Cross-filtering also does not cross datasets, so widgets built on different datasets will not respond to each other.

## 113: How do you manage dashboard code review and environment variables in a bundle?

Keep the dashboard definition file in Git, reference it from the bundle, and review changes as normal pull requests. Use bundle variables for values that differ by environment, such as the warehouse ID, and set the values per target. Keep host names and workspace-specific IDs out of the dashboard file so that the same file deploys everywhere. Review JSON diffs carefully, because a small layout change can look large. Check the current bundle docs for which values are substituted inside the dashboard file, since that support is limited.

```yaml
# databricks.yml (excerpt)
bundle:
  name: sales-analytics

variables:
  warehouse_id:
    description: SQL warehouse used by the dashboard

resources:
  dashboards:
    sales_overview:
      display_name: Sales overview
      file_path: ./src/sales_overview.lvdash.json
      warehouse_id: ${var.warehouse_id}

targets:
  dev:
    mode: development
    default: true
    variables:
      warehouse_id: <dev-warehouse-id>
  prod:
    mode: production
    variables:
      warehouse_id: <prod-warehouse-id>
```

## 114: How do you build a CI/CD pipeline for dashboards with a service principal?

Run the pipeline as a service principal with OAuth client credentials, not as a person. The pipeline validates the bundle, deploys to a staging target, runs checks against the staging dashboard, and then deploys to production. Store the client ID and secret in the CI secret store and expose them as the environment variables that the Databricks unified authentication reads. Publish through the bundle or the CLI, and check the flags in the CLI help for your version. Add a rollback path, such as redeploying the previous commit.

```bash
# CI job (excerpt). Secrets come from the CI secret store.
export DATABRICKS_HOST="https://<workspace-url>"
export DATABRICKS_CLIENT_ID="$SP_CLIENT_ID"
export DATABRICKS_CLIENT_SECRET="$SP_CLIENT_SECRET"

databricks bundle validate -t staging
databricks bundle deploy -t staging
# run your checks against the staging dashboard here, then:
databricks bundle deploy -t prod
```

## 115: How do draft edits and API publishes cause drift, and how do you avoid it?

Drift happens when someone edits the draft in the UI, or publishes a draft that was never committed to Git. The live dashboard then no longer matches the repository, and the next deploy can silently overwrite fixes or lose them. Avoid it by making the repository the only source of change. Give most users CAN VIEW or CAN RUN on production dashboards, and keep CAN EDIT for the deployment identity. Export the live definition on a schedule and diff it against Git to catch changes made outside the pipeline.

## 116: How do you scope a Genie space so it avoids ambiguous joins?

Include only the tables and metric views that answer the questions the space is for, and avoid putting overlapping fact tables in one space. Make the join keys explicit, using primary and foreign key constraints where your setup supports them, and describe each table and column in plain terms. Where two tables could join in more than one way, expose a single governed metric view instead, so Genie does not guess. If one space covers several business domains, split it into one space per domain. Check the current Genie docs for the exact way joins are inferred.

## 117: How does Genie choose context and when does a trusted asset short-circuit SQL generation?

Genie builds its context from the table and column metadata, descriptions, instructions, sample questions and example SQL in the space. It selects the parts that look relevant to the question and then generates SQL from them. A trusted asset is a parameterized example query or SQL function whose logic the author has verified. When Genie matches a question to a trusted asset, it uses that verified logic instead of generating new SQL, so the answer is more predictable. The exact matching rules are not fully documented, so check the current docs and test with real questions.

## 118: How do you measure Genie accuracy with benchmarks over time?

Create a benchmark set of real business questions, each with two to four phrasings and an expected answer or SQL. Run it after every change to instructions, trusted assets or tables, and record the pass rate per question. Compare runs across versions, so you can tell whether a change helped or broke another question. Benchmarks are used only for evaluation, and Genie does not learn from them. Rating behavior differs between the Agent mode and Chat mode pages in the docs, so check which mode your workspace uses before you compare numbers.

## 119: What are the trade-offs of Genie on raw tables versus metric views?

Raw tables give flexibility, because Genie can answer questions the author did not foresee. The cost is that Genie must infer joins and measure definitions, which raises the chance of wrong answers and of different answers to the same KPI. Metric views fix the measure definitions in one governed place, with synonyms and display names that help Genie match wording. The trade-off is that someone must maintain the metric view, and questions outside its dimensions and measures are harder to answer. Many teams use metric views for the core KPIs and raw tables for exploration.

## 120: What are the security trade-offs of embedded credentials for Genie?

With embedded credentials, Genie runs queries as the publisher, so any user of the space can ask ad hoc questions across everything the publisher can read. That is broader than a single dashboard, which shows fixed widgets. It is useful for shared metrics, but it can expose more data than intended. Use a publisher identity with least privilege, prefer viewer credentials for sensitive data, and remember that OpenSharing datasets are not supported with embedded credentials for Genie. Check the current docs for the exact list of restrictions.

## 121: Why should you avoid reusing Genie conversation threads across sessions?

A conversation keeps the earlier turns as context. A thread that a user started last week can carry old filters, assumptions or wording into a new question, which skews the answer. Reusing one thread across different users is worse, because context from one person can influence another person's answer, and it can mix data access in unexpected ways. Create a new conversation for each session or task, and keep conversation IDs tied to the user who created them. Store the IDs only as long as the session needs them.

## 122: What causes Genie messages to get stuck in PENDING_WAREHOUSE or fail?

PENDING_WAREHOUSE means the message is waiting for the SQL warehouse, usually because it is starting up, is stopped, or its concurrency slots are full. A long wait is often a sizing or concurrency problem, not a Genie problem. FAILED usually means the generated SQL errored, the user or publisher lacks permission on a table, the query timed out, or the warehouse was unavailable. Check the warehouse state and the query history first, then read the error on the failed message. Retry with a new message after fixing the cause, and do not loop on the same message forever.

## 123: How does metric view materialization speed up dashboards?

Materialization precomputes the aggregates that a metric view commonly needs, on the schedule you set in the materialization block. When a dashboard or Genie query matches the materialized data, the warehouse reads a small precomputed result instead of scanning the base tables. This lowers latency and cost for common KPIs. The trade-off is freshness, because the results are only as new as the last refresh. Align the materialization schedule with the dashboard refresh, and check the current docs for what the mode setting does before you choose it.

## 124: How do metric views keep KPI definitions consistent across dashboards and Genie?

A metric view defines each measure once, in Unity Catalog. Dashboard datasets, Genie spaces and connected tools such as Power BI and Tableau all query the same measure with MEASURE(name), so they return the same value for the same grouping. Changing the definition in one place updates every consumer. Unity Catalog permissions govern who can query the view. Avoid copying measure logic into individual dataset SQL, because copies drift apart over time. Display names and synonyms also help Genie map business wording to the same governed measure.

## 125: How do you plan a migration of hundreds of legacy dashboards?

Start with an inventory of which legacy dashboards are still used, ranked by viewers and by business importance. Use the audit and query history data in the workspace, and check the current docs for what inventory tools are supported, since the legacy migration API is deprecated. Group dashboards into tiers: clone the simple ones, rebuild the complex ones, and retire the unused ones. Pilot a small batch with the owners and compare the numbers side by side with the legacy versions before cutover. Assign an owner to each dashboard, and track progress against the legacy removal date, since legacy dashboards are already end of life.

## 126: What are the caveats of importing Power BI or Tableau reports with Genie Code?

Genie Code can import Power BI and Tableau reports as AI/BI dashboards, but the feature is in Public Preview, so treat it as a starting point rather than a finished migration. Expect the import to recreate the layout, visuals and basic fields, while complex DAX measures, calculated columns, custom Tableau calculations, row-level security rules and some visual formatting may not map cleanly. Every imported dataset query should be reviewed, because the generated SQL must be checked against the source model's business logic and filters. Compare key totals from the original report and the imported dashboard for the same date range and filters before retiring the source report. Also confirm that the underlying tables are in Unity Catalog and that the publisher and viewers have the right permissions, since the import does not grant access to data.

## 127: How do you migrate legacy refresh schedules into AI/BI schedules?

Legacy refresh schedules were attached to individual queries and alerts, so they do not carry over as-is. For each migrated AI/BI dashboard, first publish the draft so there is a published version to schedule, then create a new schedule on that dashboard with the cron expression, time zone and SQL warehouse you need. A dashboard can have up to 10 schedules, so consolidate legacy jobs that refreshed the same data into one schedule. Subscriptions are attached to each schedule afterwards and deliver the results to users or notification destinations. Pause the old legacy schedule only after the new one has run successfully and its numbers match, which avoids a gap in refreshes. Check the current docs for the exact request body field names before automating this.

```js
// Reuses the dbx helper defined in question 76.

// Creates a schedule on an already published AI/BI dashboard.
// Confirm the exact body field names in the current Lakeview API docs.
async function createSchedule(dashboardId, warehouseId) {
  return dbx(`/api/2.0/lakeview/dashboards/${dashboardId}/schedules`, {
    method: "POST",
    body: JSON.stringify({
      display_name: "Nightly refresh",
      warehouse_id: warehouseId,
      cron_schedule: {
        quartz_cron_expression: "0 0 6 * * ?",
        timezone_id: "UTC",
        pause_status: "UNPAUSED",
      },
    }),
  });
}
```

## 128: How do you audit who viewed and changed dashboards?

Use the audit logs that Databricks writes for the workspace, which are also available in the system.access.audit system table, to see dashboard and Genie events. Filter on the service and action names for dashboards and Genie, then group by the user identity to build a view of who published, edited, shared or ran a dashboard. Viewing and editing events are recorded differently, so confirm the exact action names in the current audit log reference before writing a long-lived report. Pair audit data with query history to see which SQL ran on behalf of a dashboard. Keep the audit query in version control so the team can rerun it for compliance reviews.

```sql
-- Dashboard and Genie activity for the last 30 days.
-- Confirm the service_name and action_name values in the audit log docs.
SELECT
  event_time,
  user_identity.email AS user_email,
  service_name,
  action_name,
  request_params
FROM system.access.audit
WHERE event_time >= current_timestamp() - INTERVAL 30 DAYS
  AND lower(service_name) IN ('dashboards', 'genie')
ORDER BY event_time DESC;
```

## 129: How do you attribute dashboard and Genie cost to teams?

Dashboard and Genie cost is mostly SQL warehouse compute, so the cleanest attribution is to give each team its own warehouse or to tag the warehouse with a team label. Billing usage records carry the warehouse identifier and any custom tags, so you can sum usage by team with a join or a grouped query over the billing system table. If several teams share one warehouse, attribution has to come from query history, which records the user who executed each statement and the warehouse used, so you can estimate each team's share by query duration. Document the method you pick, because shared-warehouse estimates are approximations. Review the tag names and column names in the current billing docs before you build dashboards on top of them.

```sql
-- Warehouse usage by team tag over the last 30 days.
-- Assumes warehouses are tagged with a custom 'team' tag. Confirm column names in the billing docs.
SELECT
  usage_date,
  custom_tags['team'] AS team,
  SUM(usage_quantity) AS dbus
FROM system.billing.usage
WHERE usage_date >= current_date() - INTERVAL 30 DAYS
GROUP BY usage_date, custom_tags['team']
ORDER BY usage_date DESC;
```

## 130: A dashboard is slow for executives. How do you diagnose it?

Start by separating the time spent waiting for the warehouse from the time spent rendering in the browser. Check query history for the queries behind the slow dashboard, looking at total duration, queued time and whether the warehouse had to cold start. If the queries are slow, look at the SQL: wide date ranges, joins to large fact tables, many datasets on one page and parameter filters that re-run queries on every change are the usual causes. The fix is often to move the heavy aggregation into a metric view with materialization or a pre-aggregated table, and to reduce the number of visuals that read the same expensive dataset. If the queries are fast but the page is still slow, reduce the number of widgets and tables on the first page and move detail to a drill-through page.

```sql
-- Slowest queries that ran for a dashboard warehouse in the last 7 days.
SELECT
  start_time,
  executed_by,
  warehouse_id,
  total_duration_ms / 1000 AS seconds,
  left(statement_text, 200) AS sql_preview
FROM system.query.history
WHERE start_time >= current_timestamp() - INTERVAL 7 DAYS
  AND warehouse_id = '<warehouse-id>'
ORDER BY total_duration_ms DESC
LIMIT 25;
```

## 131: Viewers see different numbers than the publisher. Why?

The most common causes are the credential mode and the data permissions. When a dashboard is published with viewer credentials, each viewer's Unity Catalog row filters and column masks apply, so a viewer may see fewer rows or masked values than the publisher. When it is published with embedded credentials, every viewer sees the data the publisher can see, so a difference points elsewhere. Other causes include a different default filter state, a different time zone for date filters, a stale published version that does not match the draft, or results served from the cache during a scheduled refresh. Compare the published dashboard, the draft and the same SQL run in the SQL editor under each identity to find which layer differs.

## 132: A scheduled subscription did not arrive. How do you debug it?

Work from the top of the delivery chain. Confirm that the dashboard is still published, because unpublishing pauses schedules, and that the schedule is not paused. Check the run history for the schedule to see whether the run started and whether the query succeeded, since a failed warehouse, a permission change for the owner or a broken query will stop the delivery. Then check the subscription itself: the recipient must be a valid user or a notification destination, and the destination, such as an email or Slack webhook, must still be configured and reachable. Remember that each schedule allows up to 100 subscriptions, so a full schedule can also explain missing recipients.

```js
// Reuses the dbx helper defined in question 76.

// Lists schedules, then subscriptions under each schedule, to check delivery setup.
async function inspectDelivery(dashboardId) {
  const { schedules = [] } = await dbx(
    `/api/2.0/lakeview/dashboards/${dashboardId}/schedules`,
  );
  for (const schedule of schedules) {
    const { subscriptions = [] } = await dbx(
      `/api/2.0/lakeview/dashboards/${dashboardId}/schedules/${schedule.schedule_id}/subscriptions`,
    );
    console.log(
      schedule.display_name,
      schedule.pause_status,
      subscriptions.length,
      "subscriptions",
    );
  }
}

inspectDelivery(process.env.DASHBOARD_ID).catch(console.error);
```

## 133: How do you embed a dashboard in a React app with a Node.js backend?

Keep the credentials on the server. The React app asks the Node.js backend for an embed URL for the signed-in user, and the backend obtains the scoped token from Databricks using a service principal secret stored in environment variables. The backend returns only the embed URL, which the React component places in an iframe. This keeps the service principal secret out of the browser and lets the backend apply your own authorization rules before issuing a URL. Check the current docs for the exact endpoint that issues the scoped token and for the embed URL format.

```js
// server.js: returns an embed URL for the current user only.
// getEmbedUrl is implemented in the token-exchange answer (question 144).
const express = require("express");
const { getEmbedUrl } = require("./embed");

const app = express();

app.get("/api/dashboard-embed", async (req, res) => {
  const userId = req.user?.id; // set by your own auth middleware
  if (!userId) return res.status(401).json({ error: "not signed in" });
  const url = await getEmbedUrl(userId);
  res.json({ url });
});

app.listen(3000);
```

```jsx
// DashboardEmbed.jsx
import { useEffect, useState } from "react";

export function DashboardEmbed() {
  const [url, setUrl] = useState(null);

  useEffect(() => {
    fetch("/api/dashboard-embed", { credentials: "include" })
      .then((r) => r.json())
      .then((data) => setUrl(data.url))
      .catch(() => setUrl(null));
  }, []);

  if (!url) return <p>Loading dashboard...</p>;
  return <iframe src={url} title="Dashboard" width="100%" height="800" />;
}
```

## 134: How do you choose between a dashboard, Genie and a metric view for a KPI program?

Treat these as layers rather than alternatives. The metric view is the single place where the KPI is defined, with its measures, dimensions, filters and display names, so the definition is governed in Unity Catalog. The dashboard is the monitoring surface where the KPI is tracked on a known schedule, with fixed filters and an agreed layout for the leadership team. Genie is the self-service layer for follow-up questions that the dashboard does not answer, and it reads the same metric view so the answers agree. If a KPI is needed by only one dashboard and nobody asks ad hoc questions about it, a metric view may be more structure than you need, but for a program with many consumers it pays off quickly.

## 135: How do time zones affect date filters and date truncation in dashboards?

Date handling depends on which time zone the SQL engine uses for the session and which time zone the viewer's browser shows in the date picker. A timestamp stored in UTC can fall on a different calendar day in another time zone, so a daily count can shift near midnight. To make reporting consistent, convert timestamps explicitly in the dataset SQL to the business time zone before truncating them, instead of relying on session defaults. Then state the time zone in the dashboard title or a text widget so viewers know what a day means. Test with a timestamp near midnight UTC to confirm the bucket is what you expect.

```sql
-- Truncate to a business day in New York time, not UTC.
SELECT
  date_trunc('DAY', convert_timezone('UTC', 'America/New_York', event_ts)) AS business_day,
  COUNT(*) AS orders
FROM sales.orders
GROUP BY 1
ORDER BY 1;
```

## 136: What does an .lvdash.json file contain internally?

An .lvdash.json file is the exported definition of an AI/BI dashboard. It holds the dashboard's pages and the layout of its widgets on each page, the datasets with their SQL and named parameters, the visualization specs and their settings, the filters and the parameters. Because it describes the draft, the file is what you review in a Git diff, while the published version is a separate copy that the server keeps. The schema is internal and can change between releases, so do not write tools that depend on specific keys without checking the current docs. Treat hand edits to the file as risky and validate the result by importing it into a development workspace before you deploy it.

## 137: How do the Workspace API and the Lakeview API differ for dashboards?

The Workspace API treats a dashboard as a file under a workspace path, so you can export and import the .lvdash.json content, set paths and manage it like other workspace objects. The Lakeview API manages the dashboard as a resource, with calls to get the draft, publish it, read the published version, and manage schedules and subscriptions. Use the Workspace API when you need to move the definition between workspaces or keep it in source control, and use the Lakeview API when you need to publish, schedule or inspect a dashboard that already exists. In a deployment pipeline, the two are often combined: import the file, then publish through the Lakeview API. Confirm the exact export and import parameters in the current Workspace API docs.

## 138: How do you roll back a dashboard after a bad publish?

Publishing copies the draft into the published version, so the published version cannot be rolled back on its own. The safe approach is to keep a known good copy of the definition before every publish, either in Git through the .lvdash.json file or by saving the draft definition from the API. To roll back, restore the earlier definition into the draft, verify it, and publish again. If the bad version must stop being shown right away, unpublish the dashboard, though that also pauses its schedules, so resume them after the fix. Build the backup step into your publish script so a rollback is a normal deploy rather than a manual repair.

```js
const fs = require("fs/promises");
// Reuses the dbx helper defined in question 76.

// Saves the current draft definition before a publish so it can be restored later.
async function backupDraft(dashboardId, file) {
  const dashboard = await dbx(`/api/2.0/lakeview/dashboards/${dashboardId}`);
  // The draft definition is returned in the dashboard object. Confirm the field name in the docs.
  await fs.writeFile(file, JSON.stringify(dashboard, null, 2));
  return file;
}

backupDraft(process.env.DASHBOARD_ID, "backup.json").then((f) =>
  console.log("saved", f),
);
```

## 139: What are the security and performance trade-offs of custom Vega-Lite charts?

A custom Vega-Lite visualization gives you full control over the chart, but the spec is code that runs in the viewer's browser, so only trusted authors should be allowed to write it. Large inline datasets or heavy transforms in the spec can slow the page for every viewer, so move aggregation into the dataset SQL and keep the spec to rendering. Cross-filtering behaves differently from built-in charts: single-view specs cross-filter by default, while layered or multi-view specs must declare a point selection parameter, and interval selections are not supported. Review each spec during code review the same way you would review a front-end component, and test it with the expected data volume.

## 140: How does drill-through choose which filter to set on the target page?

When a viewer clicks a chart element, the value of that element becomes a filter on the target page. Since the October 2025 release notes, drill-through applies that filter to any visualization on the target page that uses the same dataset as the source selection, even when no explicit target filter is defined. If you define an explicit target filter, it controls which fields are passed, so use it when the source and target fields have different names or when only some visualizations should respond. Check that the source and target visuals share the dataset you intend, because a visual on a different dataset will not respond. Test the click path with real data so the target page opens with the expected values.

## 141: Why do notebook widgets not carry over to AI/BI dashboards?

Notebook widgets, created with dbutils.widgets, belong to the notebook runtime and only exist while a notebook runs, so an AI/BI dashboard cannot reference them. A dashboard gets its inputs from filter widgets and dashboard parameters that feed named parameter markers in dataset SQL. When you migrate a notebook-driven view, move the input values into dashboard parameters and filter widgets, then rewrite the queries to use named markers. Keep the logic in the dataset SQL or in a metric view so the dashboard and any notebook use the same definition.

## 142: Who can see draft changes compared with the published dashboard?

The draft is the working copy that editors change, so users with edit access can see it and the changes they make in progress. Viewers and runners see only the published version, which changes only when someone publishes the draft. This means a viewer will not see a half-finished edit, but they will also not see a fix until it is published. Anyone with the permission to publish can make a draft change visible to everyone who can view the published dashboard, so limit publish rights to the people who own the dashboard. Check the current docs for the exact rights each permission level grants in your workspace.

## 143: How do you make a dashboard accessible to people using screen readers and color vision differences?

Do not rely on color alone to carry meaning. Pair each color with a label, a value or a pattern, and choose palettes that keep enough contrast for people with common color vision differences. Put a clear title and a short text widget at the top of each page that explains what the page shows and how the time range is defined, because viewers using assistive technology move through the page in order. Keep the number of visuals per page small, use tables for exact values next to charts, and avoid placing important numbers only inside a chart label. Check the current docs for the accessibility features available in the version you run, and test with a screen reader and a color blindness simulator before sharing widely.

## 144: How do you handle token refresh and caching in an app that embeds dashboards?

Create the scoped token on the server for each user, keep it in a server-side cache keyed by user and dashboard, and refresh it a little before it expires so an embed never loads with an expired token. Never store tokens in the browser or in shared logs. Use a single in-flight request per user so many simultaneous page loads do not create many tokens. When a token exchange fails, return a clear error rather than falling back to the service principal secret. For a multi-instance deployment, move the cache to a shared store such as Redis, with the same expiry rules.

```js
// embed.js: server-side cache for per-user embed URLs.
// Replace exchangeForEmbedUrl with the scoped token call from the current Databricks docs.
const cache = new Map(); // key: userId, value: { url, expiresAt, pending }
const REFRESH_MARGIN_MS = 5 * 60 * 1000;

async function exchangeForEmbedUrl(userId) {
  throw new Error("implement the scoped token exchange for " + userId);
}

async function getEmbedUrl(userId) {
  const entry = cache.get(userId);
  if (entry && entry.expiresAt - REFRESH_MARGIN_MS > Date.now())
    return entry.url;
  if (entry?.pending) return entry.pending;

  const pending = exchangeForEmbedUrl(userId)
    .then((token) => {
      cache.set(userId, {
        url: token.url,
        expiresAt: token.expiresAt,
        pending: null,
      });
      return token.url;
    })
    .catch((err) => {
      cache.delete(userId);
      throw err;
    });

  cache.set(userId, { ...(entry || {}), pending });
  return pending;
}

module.exports = { getEmbedUrl };
```

## 145: How do you keep KPI definitions in one place across many dashboards?

Define each KPI once as a measure in a Unity Catalog metric view, then have every dashboard dataset and every Genie space read from that view rather than repeating the aggregation in SQL. Keep the YAML in Git, review changes through pull requests, and deploy the view with the same pipeline as the dashboards. Use display names, descriptions and synonyms on the measures so the names match what the business uses. When a definition changes, the change reaches every dashboard on its next query, so announce breaking changes and version the view when the meaning changes. Restrict who can alter the metric view with Unity Catalog grants.

## 146: How do you handle API rate limits when automating dashboards and Genie?

Rate limits for the Lakeview and Genie APIs are not fixed in this guide, so check the current docs and your workspace limits before you size an automation. Design the client so it reads the response status and handles 429 responses by waiting and retrying, preferring the server's Retry-After value when it is provided. Use exponential backoff with jitter, cap the number of retries, and log failures with enough context to rerun them. Batch work where the API allows it, and avoid polling in tight loops, because polling is a common cause of throttling.

```js
// Reuses the dbx helper defined in question 76.

// Retries a request on 429 and 503 with exponential backoff and jitter.
async function withRetry(fn, maxAttempts = 5) {
  for (let attempt = 1; ; attempt++) {
    try {
      return await fn();
    } catch (err) {
      const retryable = /failed: (429|503)/.test(err.message);
      if (!retryable || attempt >= maxAttempts) throw err;
      const delay = Math.min(30000, 1000 * 2 ** attempt) + Math.random() * 500;
      await new Promise((r) => setTimeout(r, delay));
    }
  }
}

withRetry(() => dbx(`/api/2.0/lakeview/dashboards/${process.env.DASHBOARD_ID}`))
  .then((d) => console.log(d.display_name))
  .catch(console.error);
```

## 147: How do you recover a dashboard after someone deletes it?

Recovery depends on what your workspace supports, so check the current docs for deleted-object recovery before you plan around it. The most reliable recovery path is the definition in Git, either the .lvdash.json file or the bundle that deploys it, because that lets you recreate the dashboard, its datasets and its layout in a few minutes. After recreating it, republish, then recreate its schedules and subscriptions, since those are not part of the layout file and must be restored separately. Record the dashboard ID, the schedules and the subscribers in your runbook so the rebuild is repeatable. Restrict delete rights to the owners and use a bundle for production so deletion is a reviewed change.

## 148: When is Genie a good fit for a customer-facing app, and what guardrails do you need?

Genie suits a customer-facing app when the questions are bounded, the data is well described and the answers can be checked against verified logic, such as an analytics assistant over a defined set of tables. It is a poor fit when customers can ask anything and the data is broad, because the answers become hard to test. Guardrails include a service principal or per-user identity with only the rows and columns each customer may see, using row filters and column masks, trusted assets for the common questions, a benchmark set that you run before each change, and rate limits on your side. Keep one conversation per user session rather than sharing threads, and log questions and feedback so you can review failures. Embedded credentials give every viewer the publisher's data access, so avoid them when customers must be isolated.

## 149: How do you evaluate whether a dashboard design meets users' needs?

Start with the decisions the dashboard supports, then check whether each visual helps someone make one of them. Watch a few real users complete their main tasks, such as finding the latest value for a KPI or spotting an outlier, and note where they hesitate. Combine this with usage data from the audit logs, which show who opens the dashboard and how often, and with the feedback users give. A dashboard that few people open may be in the wrong place or solving the wrong problem, while a dashboard that many people open for one number may need a simpler counter and a link to detail. Revisit the design after each change to the questions people ask.

## 150: What would you check first when a dashboard cannot be published?

Read the error message from the publish call first, since it usually names the failing element, such as an unsupported widget, an invalid dataset query or a missing warehouse. Confirm that the user or service principal making the call has edit rights on the dashboard and access to the SQL warehouse, and that the workspace entitlement for Databricks SQL access is in place, because the publish endpoint requires it. Check the dataset SQL in the editor, including named parameter markers, because a query that works with a literal value may fail once the parameter is bound. If the dashboard was migrated from a legacy one, look for the elements the migration reported as unsupported. A published-dashboard request that returns NOT_FOUND only means nothing has been published yet, so it is not the publish failure itself.

```js
// Reuses the dbx helper defined in question 76.

// Publishes the draft and prints the server error body when it fails.
async function publish(dashboardId, warehouseId) {
  try {
    const result = await dbx(
      `/api/2.0/lakeview/dashboards/${dashboardId}/published`,
      {
        method: "POST",
        body: JSON.stringify({
          embed_credentials: true,
          warehouse_id: warehouseId,
        }),
      },
    );
    console.log("published", result.revision_create_time ?? "");
  } catch (err) {
    console.error(err.message);
    process.exitCode = 1;
  }
}

publish(process.env.DASHBOARD_ID, process.env.WAREHOUSE_ID);
```
