# dotenv and Config Management Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target dotenv 18.0.x (the latest release on npm when this was written), the built-in env file features in Node.js 22.9 and later, Zod 4, envalid 9, convict 6, the config package 5, and dotenvx 2.x.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a .env file?](#1-what-is-a-env-file)
- [2: Why should configuration be kept out of the source code?](#2-why-should-configuration-be-kept-out-of-the-source-code)
- [3: What is the dotenv package?](#3-what-is-the-dotenv-package)
- [4: How do you install dotenv?](#4-how-do-you-install-dotenv)
- [5: How do you load a .env file in a CommonJS file?](#5-how-do-you-load-a-env-file-in-a-commonjs-file)
- [6: How do you load a .env file in an ES module?](#6-how-do-you-load-a-env-file-in-an-es-module)
- [7: Where does dotenv look for the .env file by default?](#7-where-does-dotenv-look-for-the-env-file-by-default)
- [8: How do you load a .env file from a path other than the default?](#8-how-do-you-load-a-env-file-from-a-path-other-than-the-default)
- [9: What does config() return?](#9-what-does-config-return)
- [10: What is the syntax of a line in a .env file?](#10-what-is-the-syntax-of-a-line-in-a-env-file)
- [11: How do comments work in a .env file?](#11-how-do-comments-work-in-a-env-file)
- [12: How do you put spaces or special characters in a value?](#12-how-do-you-put-spaces-or-special-characters-in-a-value)
- [13: Can a value span more than one line?](#13-can-a-value-span-more-than-one-line)
- [14: What type are values in process.env?](#14-what-type-are-values-in-processenv)
- [15: Why is a boolean read from the environment easy to get wrong?](#15-why-is-a-boolean-read-from-the-environment-easy-to-get-wrong)
- [16: How do you set a default for a variable that may be missing?](#16-how-do-you-set-a-default-for-a-variable-that-may-be-missing)
- [17: Why is ?? better than || for config defaults?](#17-why-is--better-than--for-config-defaults)
- [18: Should the .env file be committed to git?](#18-should-the-env-file-be-committed-to-git)
- [19: What is a .env.example file?](#19-what-is-a-envexample-file)
- [20: What happens when a variable is missing from both .env and the shell?](#20-what-happens-when-a-variable-is-missing-from-both-env-and-the-shell)
- [21: Does dotenv throw an error when the .env file does not exist?](#21-does-dotenv-throw-an-error-when-the-env-file-does-not-exist)
- [22: What is NODE_ENV used for?](#22-what-is-node_env-used-for)
- [23: What happens when a variable is set in the shell and also in .env?](#23-what-happens-when-a-variable-is-set-in-the-shell-and-also-in-env)
- [24: What is process.env?](#24-what-is-processenv)
- [25: How do you set a variable for a single command in the shell?](#25-how-do-you-set-a-variable-for-a-single-command-in-the-shell)
- [26: How do you load a .env file with Node.js without installing dotenv?](#26-how-do-you-load-a-env-file-with-nodejs-without-installing-dotenv)
- [27: What does --env-file-if-exists do?](#27-what-does---env-file-if-exists-do)
- [28: What does process.loadEnvFile do?](#28-what-does-processloadenvfile-do)
- [29: What does util.parseEnv do?](#29-what-does-utilparseenv-do)
- [30: How do you parse .env text without touching process.env?](#30-how-do-you-parse-env-text-without-touching-processenv)
- [31: Why do shell variables matter when you use --env-file?](#31-why-do-shell-variables-matter-when-you-use---env-file)
- [32: What is the 12-factor app approach to config?](#32-what-is-the-12-factor-app-approach-to-config)
- [33: What counts as config and what counts as code?](#33-what-counts-as-config-and-what-counts-as-code)
- [34: What is a secret?](#34-what-is-a-secret)
- [35: Is a private repository a safe place to store secrets in files?](#35-is-a-private-repository-a-safe-place-to-store-secrets-in-files)
- [36: How do you pass environment variables to a Docker container?](#36-how-do-you-pass-environment-variables-to-a-docker-container)
- [37: Why should .env be listed in .dockerignore?](#37-why-should-env-be-listed-in-dockerignore)
- [38: How does Docker Compose load variables from a file?](#38-how-does-docker-compose-load-variables-from-a-file)
- [39: What is dotenvx?](#39-what-is-dotenvx)
- [40: What is Zod in the context of config?](#40-what-is-zod-in-the-context-of-config)
- [41: What is envalid?](#41-what-is-envalid)
- [42: What is validating config at startup?](#42-what-is-validating-config-at-startup)
- [43: What happens when the process exits with code 1?](#43-what-happens-when-the-process-exits-with-code-1)
- [44: What is a connection string?](#44-what-is-a-connection-string)
- [45: Can http.listen accept the port as a string?](#45-can-httplisten-accept-the-port-as-a-string)
- [46: Why should you avoid logging the whole process.env?](#46-why-should-you-avoid-logging-the-whole-processenv)
- [47: What is a common naming pattern for environment-specific files?](#47-what-is-a-common-naming-pattern-for-environment-specific-files)
- [48: What does a .env.local file usually mean?](#48-what-does-a-envlocal-file-usually-mean)
- [49: What is the difference between a runtime variable and a build-time variable?](#49-what-is-the-difference-between-a-runtime-variable-and-a-build-time-variable)
- [50: Why should the browser never receive a secret through a bundled variable?](#50-why-should-the-browser-never-receive-a-secret-through-a-bundled-variable)

### Moderate Questions (51-100)

- [51: What does the override option do in dotenv?](#51-what-does-the-override-option-do-in-dotenv)
- [52: How does dotenv handle several files in the path option?](#52-how-does-dotenv-handle-several-files-in-the-path-option)
- [53: Why might the first file win surprise you?](#53-why-might-the-first-file-win-surprise-you)
- [54: What does the quiet option control?](#54-what-does-the-quiet-option-control)
- [55: How can you turn the dotenv startup message off without changing code?](#55-how-can-you-turn-the-dotenv-startup-message-off-without-changing-code)
- [56: What does the debug option do?](#56-what-does-the-debug-option-do)
- [57: What is the processEnv option for?](#57-what-is-the-processenv-option-for)
- [58: What is the fast option in dotenv 18?](#58-what-is-the-fast-option-in-dotenv-18)
- [59: What does the dotenv CLI do?](#59-what-does-the-dotenv-cli-do)
- [60: Why does a -- appear before the command in dotenv run?](#60-why-does-a----appear-before-the-command-in-dotenv-run)
- [61: How do you load the .env file in a monorepo package?](#61-how-do-you-load-the-env-file-in-a-monorepo-package)
- [62: What is a common pitfall with the import order of dotenv in an Express app?](#62-what-is-a-common-pitfall-with-the-import-order-of-dotenv-in-an-express-app)
- [63: How do you configure dotenv in Jest or another test runner?](#63-how-do-you-configure-dotenv-in-jest-or-another-test-runner)
- [64: Why is a separate .env.test file a good idea?](#64-why-is-a-separate-envtest-file-a-good-idea)
- [65: What does Zod add on top of reading process.env?](#65-what-does-zod-add-on-top-of-reading-processenv)
- [66: What is the difference between parse and safeParse in Zod?](#66-what-is-the-difference-between-parse-and-safeparse-in-zod)
- [67: Why is z.coerce.boolean() a trap for environment variables?](#67-why-is-zcoerceboolean-a-trap-for-environment-variables)
- [68: What does z.coerce.number() do with an empty string?](#68-what-does-zcoercenumber-do-with-an-empty-string)
- [69: How is envalid different from Zod for env validation?](#69-how-is-envalid-different-from-zod-for-env-validation)
- [70: What does envalid do when a required variable is missing?](#70-what-does-envalid-do-when-a-required-variable-is-missing)
- [71: How do you mark a variable as optional in envalid?](#71-how-do-you-mark-a-variable-as-optional-in-envalid)
- [72: Why should you create one config module instead of reading process.env everywhere?](#72-why-should-you-create-one-config-module-instead-of-reading-processenv-everywhere)
- [73: What is the config npm package?](#73-what-is-the-config-npm-package)
- [74: How does the config package choose which file to load?](#74-how-does-the-config-package-choose-which-file-to-load)
- [75: How do you read a value with the config package?](#75-how-do-you-read-a-value-with-the-config-package)
- [76: What is custom-environment-variables.json in the config package?](#76-what-is-custom-environment-variablesjson-in-the-config-package)
- [77: What is a risk when you put secrets in config/production.json?](#77-what-is-a-risk-when-you-put-secrets-in-configproductionjson)
- [78: What is convict?](#78-what-is-convict)
- [79: What does config.validate({ allowed: 'strict' }) do in convict?](#79-what-does-configvalidate-allowed-strict--do-in-convict)
- [80: Why would you pick convict over envalid or Zod?](#80-why-would-you-pick-convict-over-envalid-or-zod)
- [81: How does dotenv interact with the config package?](#81-how-does-dotenv-interact-with-the-config-package)
- [82: What are per-environment config files?](#82-what-are-per-environment-config-files)
- [83: How do you keep environments from drifting apart?](#83-how-do-you-keep-environments-from-drifting-apart)
- [84: How do you pass secrets into a CI job?](#84-how-do-you-pass-secrets-into-a-ci-job)
- [85: What is a common mistake with NEXT_PUBLIC_ variables?](#85-what-is-a-common-mistake-with-next_public_-variables)
- [86: What do Vite apps use for public environment variables?](#86-what-do-vite-apps-use-for-public-environment-variables)
- [87: Why should you avoid mutating process.env after startup?](#87-why-should-you-avoid-mutating-processenv-after-startup)
- [88: Should config be read once at startup or on every request?](#88-should-config-be-read-once-at-startup-or-on-every-request)
- [89: How do you freeze a config object?](#89-how-do-you-freeze-a-config-object)
- [90: How do you test code that reads config?](#90-how-do-you-test-code-that-reads-config)
- [91: What is a good error message for a bad config value?](#91-what-is-a-good-error-message-for-a-bad-config-value)
- [92: Why should the validation error avoid printing secret values?](#92-why-should-the-validation-error-avoid-printing-secret-values)
- [93: What is the difference between a default and a required value?](#93-what-is-the-difference-between-a-default-and-a-required-value)
- [94: How does dotenv handle a variable that is set to an empty string?](#94-how-does-dotenv-handle-a-variable-that-is-set-to-an-empty-string)
- [95: How do you read a .env file in a Node.js script that runs with ESM and top-level await?](#95-how-do-you-read-a-env-file-in-a-nodejs-script-that-runs-with-esm-and-top-level-await)
- [96: Why do Docker images and .env files cause confusion?](#96-why-do-docker-images-and-env-files-cause-confusion)
- [97: How do Kubernetes config maps and secrets fit with environment variables?](#97-how-do-kubernetes-config-maps-and-secrets-fit-with-environment-variables)
- [98: What is the difference between a config file and a feature flag?](#98-what-is-the-difference-between-a-config-file-and-a-feature-flag)
- [99: How do you document the config an app needs?](#99-how-do-you-document-the-config-an-app-needs)
- [100: What is a sensible workflow for adding a new config variable?](#100-what-is-a-sensible-workflow-for-adding-a-new-config-variable)

### Advanced Questions (101-150)

- [101: How do environment variables reach a running process on Linux?](#101-how-do-environment-variables-reach-a-running-process-on-linux)
- [102: Why does a child process inherit the parent's secrets by default?](#102-why-does-a-child-process-inherit-the-parents-secrets-by-default)
- [103: How can environment variables leak through crash reports and error tooling?](#103-how-can-environment-variables-leak-through-crash-reports-and-error-tooling)
- [104: How do you keep secrets out of logs when you use a logger like pino?](#104-how-do-you-keep-secrets-out-of-logs-when-you-use-a-logger-like-pino)
- [105: Why is a toJSON method useful on a config class?](#105-why-is-a-tojson-method-useful-on-a-config-class)
- [106: What does a secret scanner do, and where should it run?](#106-what-does-a-secret-scanner-do-and-where-should-it-run)
- [107: What do you do after a secret reaches git history?](#107-what-do-you-do-after-a-secret-reaches-git-history)
- [108: How does dotenvx encrypt a .env file?](#108-how-does-dotenvx-encrypt-a-env-file)
- [109: Why is a dotenvx private key handled differently from the encrypted file?](#109-why-is-a-dotenvx-private-key-handled-differently-from-the-encrypted-file)
- [110: How does dotenvx pick the key in production?](#110-how-does-dotenvx-pick-the-key-in-production)
- [111: What is key rotation with an encrypted .env file?](#111-what-is-key-rotation-with-an-encrypted-env-file)
- [112: What are the risks of using the .env file in production at all?](#112-what-are-the-risks-of-using-the-env-file-in-production-at-all)
- [113: What does AWS Secrets Manager offer that a .env file does not?](#113-what-does-aws-secrets-manager-offer-that-a-env-file-does-not)
- [114: How do you read a secret from AWS Secrets Manager in Node.js?](#114-how-do-you-read-a-secret-from-aws-secrets-manager-in-nodejs)
- [115: How do you avoid calling Secrets Manager on every request?](#115-how-do-you-avoid-calling-secrets-manager-on-every-request)
- [116: What happens when a secret rotates while the app is running?](#116-what-happens-when-a-secret-rotates-while-the-app-is-running)
- [117: What is AWS Systems Manager Parameter Store and how does it differ from Secrets Manager?](#117-what-is-aws-systems-manager-parameter-store-and-how-does-it-differ-from-secrets-manager)
- [118: How do you read a secure string from SSM in Node.js?](#118-how-do-you-read-a-secure-string-from-ssm-in-nodejs)
- [119: How do you load a whole path of SSM parameters at once?](#119-how-do-you-load-a-whole-path-of-ssm-parameters-at-once)
- [120: What IAM policy practice should apply to a secret read at runtime?](#120-what-iam-policy-practice-should-apply-to-a-secret-read-at-runtime)
- [121: Why should a missing secret fail closed instead of falling back?](#121-why-should-a-missing-secret-fail-closed-instead-of-falling-back)
- [122: How do you handle startup latency when fetching secrets?](#122-how-do-you-handle-startup-latency-when-fetching-secrets)
- [123: How do you test code that loads secrets from a remote service?](#123-how-do-you-test-code-that-loads-secrets-from-a-remote-service)
- [124: How do you keep config and code versions in step?](#124-how-do-you-keep-config-and-code-versions-in-step)
- [125: What is config drift and how do you detect it?](#125-what-is-config-drift-and-how-do-you-detect-it)
- [126: How do you design config so a rollback is safe?](#126-how-do-you-design-config-so-a-rollback-is-safe)
- [127: What is a good way to model nested config with validation?](#127-what-is-a-good-way-to-model-nested-config-with-validation)
- [128: What is the risk of reading process.env inside a library?](#128-what-is-the-risk-of-reading-processenv-inside-a-library)
- [129: How do you avoid exposing config through an HTTP endpoint?](#129-how-do-you-avoid-exposing-config-through-an-http-endpoint)
- [130: What is the danger of a stack trace that includes environment values?](#130-what-is-the-danger-of-a-stack-trace-that-includes-environment-values)
- [131: How do you handle secrets that are needed by a child process in a container?](#131-how-do-you-handle-secrets-that-are-needed-by-a-child-process-in-a-container)
- [132: Why is a secret written to a temporary file risky?](#132-why-is-a-secret-written-to-a-temporary-file-risky)
- [133: What does the 12-factor "dev/prod parity" idea mean for config?](#133-what-does-the-12-factor-devprod-parity-idea-mean-for-config)
- [134: How do you structure a secrets rotation runbook?](#134-how-do-you-structure-a-secrets-rotation-runbook)
- [135: What is the danger of a shared .env file across several services?](#135-what-is-the-danger-of-a-shared-env-file-across-several-services)
- [136: How do you verify that a config change works before a full deploy?](#136-how-do-you-verify-that-a-config-change-works-before-a-full-deploy)
- [137: How does envalid handle values that come from a secret manager?](#137-how-does-envalid-handle-values-that-come-from-a-secret-manager)
- [138: How do convict and config differ in how they handle overrides?](#138-how-do-convict-and-config-differ-in-how-they-handle-overrides)
- [139: What makes a config schema hard to maintain over time?](#139-what-makes-a-config-schema-hard-to-maintain-over-time)
- [140: How do you prevent a typo in a config key from silently doing nothing?](#140-how-do-you-prevent-a-typo-in-a-config-key-from-silently-doing-nothing)
- [141: What are the trade-offs between a central config service and environment variables?](#141-what-are-the-trade-offs-between-a-central-config-service-and-environment-variables)
- [142: How do you design a config reload without a restart?](#142-how-do-you-design-a-config-reload-without-a-restart)
- [143: Why must a reloaded config be validated before use?](#143-why-must-a-reloaded-config-be-validated-before-use)
- [144: What does a good audit of config and secrets access look like?](#144-what-does-a-good-audit-of-config-and-secrets-access-look-like)
- [145: How would you explain the difference between authentication config and authorization config?](#145-how-would-you-explain-the-difference-between-authentication-config-and-authorization-config)
- [146: Scenario: a new engineer committed a .env file with a live database password. What do you do?](#146-scenario-a-new-engineer-committed-a-env-file-with-a-live-database-password-what-do-you-do)
- [147: Scenario: production crashes on start with "DATABASE_URL is required" after a deploy. How do you find the cause?](#147-scenario-production-crashes-on-start-with-database_url-is-required-after-a-deploy-how-do-you-find-the-cause)
- [148: Scenario: a service works locally but fails in a container with a missing value. What is the likely cause?](#148-scenario-a-service-works-locally-but-fails-in-a-container-with-a-missing-value-what-is-the-likely-cause)
- [149: Scenario: you must add a secret that a team's staging environment and production both use, with different values. How do you set it up?](#149-scenario-you-must-add-a-secret-that-a-teams-staging-environment-and-production-both-use-with-different-values-how-do-you-set-it-up)
- [150: Scenario: a log line shows a full connection string with a password. How do you handle the incident?](#150-scenario-a-log-line-shows-a-full-connection-string-with-a-password-how-do-you-handle-the-incident)

---

# Easy Questions (1-50)

## 1: What is a .env file?

A .env file is a plain text file that holds configuration as KEY=value lines. An app reads it at startup and puts the values into process.env. Settings such as the port and the database URL stay out of the source code, so the same code can run with different settings in each environment.

```env
PORT=3000
DATABASE_URL=postgres://localhost:5432/app_dev
```

## 2: Why should configuration be kept out of the source code?

Settings written in code have to change with the code, so every change to a database host or a port needs a new commit and a new deploy. Anyone who can read the repo can also read the settings, including secrets. Reading config from the environment lets you change values per environment without touching the code.

## 3: What is the dotenv package?

dotenv is an npm package that reads a .env file and copies its values into process.env. It is the most common way to load .env files in Node.js projects. By default it does not overwrite variables that are already set in the environment.

## 4: How do you install dotenv?

Install it as a normal dependency, not a dev dependency, because the app needs it at runtime.

```bash
npm install dotenv
```

## 5: How do you load a .env file in a CommonJS file?

Call config() before you read any variable. Code that reads process.env before the call sees undefined.

```js
require("dotenv").config();

console.log(process.env.PORT);
```

## 6: How do you load a .env file in an ES module?

Use the side-effect import from dotenv/config as the first import in your entry file. Imports run before the body of the module, so a config() call written lower down in the file runs too late for modules that read variables at load time.

```js
import "dotenv/config";
import { startServer } from "./server.js";

startServer();
```

## 7: Where does dotenv look for the .env file by default?

It looks for a file named .env in the current working directory, which is process.cwd(). If you start the app from another folder, the file may not be found. The path option lets you point at a different file.

## 8: How do you load a .env file from a path other than the default?

Pass the path option. Build the path from the file location, not from the working directory, so the result does not depend on where you start the process.

```js
const path = require("node:path");
require("dotenv").config({
  path: path.resolve(__dirname, "../config/app.env"),
});
```

In an ES module, use import.meta.dirname (available in Node.js 20.11 and later) instead of __dirname.

## 9: What does config() return?

It returns an object. On success the object has a parsed property with the key/value pairs that were read. If the file cannot be read, for example because it does not exist, the object has an error property instead of the call throwing.

```js
const result = require("dotenv").config();

if (result.error) {
  console.error("Could not read .env", result.error.message);
}
```

## 10: What is the syntax of a line in a .env file?

Each line holds one KEY=value pair. Keys are case sensitive, and the common style is uppercase letters, digits and underscores, such as API_BASE_URL. Blank lines are ignored.

## 11: How do comments work in a .env file?

A line that starts with # is a comment. A # that comes after an unquoted value also starts a comment. A # inside quotes is part of the value.

```env
# Local development only
PORT=3000 # the default port
GREETING="hello # not a comment"
```

## 12: How do you put spaces or special characters in a value?

Wrap the value in quotes. Double quotes are the usual choice. In a double-quoted value, dotenv turns the two characters \n into a real newline, which is handy for keys that span lines.

```env
APP_NAME="My Demo App"
PRIVATE_KEY="-----BEGIN KEY-----\nabc123\n-----END KEY-----"
```

## 13: Can a value span more than one line?

Yes, but only when the value is quoted. The parser reads until the closing quote. Unquoted values have to fit on a single line.

## 14: What type are values in process.env?

They are always strings, or undefined when the variable is not set. PORT=3000 gives the string "3000", not the number 3000. Convert the value yourself before you use it as a number or a boolean.

```js
const port = Number(process.env.PORT); // 3000
```

## 15: Why is a boolean read from the environment easy to get wrong?

Every environment value is a string, and any non-empty string is truthy in JavaScript. So DEBUG=false gives the string "false", and if (process.env.DEBUG) is true. Compare against the exact string you expect.

```js
const debug = process.env.DEBUG === "true";
```

## 16: How do you set a default for a variable that may be missing?

Use the nullish coalescing operator. It only replaces undefined and null, so it keeps values you set on purpose.

```js
const port = Number(process.env.PORT ?? 3000);
```

## 17: Why is ?? better than || for config defaults?

An empty value such as PORT= arrives as the empty string. The || operator treats the empty string as missing and swaps in the default, which may hide a mistake. The ?? operator keeps the empty string, so you can decide what to do with it.

## 18: Should the .env file be committed to git?

No. A .env file usually holds real secrets or values that only make sense on one developer's machine. Add it to .gitignore and commit a template instead.

```gitignore
.env
.env.local
```

## 19: What is a .env.example file?

It is a template that lists every key the app needs, with fake or empty values. It is committed to git so a new developer can copy it to .env and fill in the real values.

## 20: What happens when a variable is missing from both .env and the shell?

The variable is undefined in process.env. Nothing throws at that point, so the bug usually shows up later as a confusing error, such as a failed database connection with an empty host. This is why many teams validate config at startup.

## 21: Does dotenv throw an error when the .env file does not exist?

No. config() returns an object with an error property. The app keeps running, which is useful in production where variables come from the platform instead of a file.

## 22: What is NODE_ENV used for?

It is a common convention that names the mode the app runs in, such as development, test or production. Many libraries, Express among them, change their behavior based on it. dotenv does not give it special meaning. It is just another variable.

## 23: What happens when a variable is set in the shell and also in .env?

By default the shell value wins. dotenv does not overwrite a variable that is already in process.env. This lets CI or a deploy platform override a value without editing the file.

## 24: What is process.env?

It is a global object that holds the environment variables of the running Node.js process. Its values are strings. You can read and assign to it at runtime, and child processes started after the change inherit the new values.

## 25: How do you set a variable for a single command in the shell?

Put the assignment before the command. This works in bash, zsh and similar shells. Windows PowerShell uses a different syntax.

```bash
PORT=4000 node server.js
```

## 26: How do you load a .env file with Node.js without installing dotenv?

Use the --env-file flag, available from Node.js 20.6. Node reads the file before your code runs.

```bash
node --env-file=.env server.js
```

## 27: What does --env-file-if-exists do?

It works like --env-file, but Node does not fail when the file is missing. This suits projects where a local .env is optional, for example in production where the platform provides the variables. It was added in Node.js 22.9.

```bash
node --env-file-if-exists=.env server.js
```

## 28: What does process.loadEnvFile do?

It reads a .env file and writes the values into process.env. Its default path is ./.env. Values already set in process.env are not overwritten. It was added in Node.js 20.12 and 21.7.

```js
process.loadEnvFile(".env");
console.log(process.env.PORT);
```

## 29: What does util.parseEnv do?

It takes the text of a .env file as a string and returns the parsed key/value pairs as an object. It does not change process.env, so you can use it to inspect a file or to write a custom loader. It was added in Node.js 20.12 and 21.7.

```js
const { parseEnv } = require("node:util");

console.log(parseEnv("HELLO=world"));
// { HELLO: 'world' }
```

## 30: How do you parse .env text without touching process.env?

Use dotenv.parse(), which takes a string or a Buffer and returns an object. It is useful in tests and in tools that need to read a file and compare the values.

```js
const dotenv = require("dotenv");

const values = dotenv.parse("PORT=3000\nDEBUG=true");
console.log(values.PORT); // "3000"
```

## 31: Why do shell variables matter when you use --env-file?

Node.js does not overwrite a variable that is already set in the environment. A value set in the shell or by the platform therefore beats the value in the file, the same as with dotenv.

## 32: What is the 12-factor app approach to config?

The twelve-factor method says an app should keep config in the environment, not in code. Config is anything that changes between deploys, such as hostnames, credentials and feature flags. The same build should run in every environment with only the environment values changed.

## 33: What counts as config and what counts as code?

Config is anything that differs between environments, such as a database URL or an API key. Code is the logic that stays the same. A useful test is whether you would need to open the source to change the value for staging.

## 34: What is a secret?

A secret is a value that gives access to something, such as a password, API key, signing key or token. It needs stricter handling than ordinary config. It should not appear in logs, error pages, git history or client-side bundles.

## 35: Is a private repository a safe place to store secrets in files?

Not really. Many people can read a private repo, the history keeps old values even after you delete them, and copies end up on laptops and CI logs. Store secrets in a secrets manager or in the platform's secret settings instead.

## 36: How do you pass environment variables to a Docker container?

Use the -e flag or --env-file with docker run. Both set variables inside the container at start time, so the values stay out of the image.

```bash
docker run --env-file .env -p 3000:3000 my-app
```

## 37: Why should .env be listed in .dockerignore?

If the file is inside the build context, a COPY instruction can bake it into an image layer. Anyone who pulls the image can then read the secrets. Exclude the file and pass values at run time.

```text
.env
.env.*
```

## 38: How does Docker Compose load variables from a file?

The env_file key in a service loads one or more files into that container. The environment key sets single values. Compose also reads a .env file in the project folder to fill in ${VARIABLE} references in the compose file.

## 39: What is dotenvx?

dotenvx is a command line tool from the same author as dotenv. It can run a command with variables loaded from a .env file, expand variables that reference other variables, and encrypt .env files so they can be committed safely. Its CLI is published as @dotenvx/dotenvx.

## 40: What is Zod in the context of config?

Zod is a TypeScript-first schema library that also works in plain JavaScript. You describe the shape and types of your config, and Zod checks the values and gives you errors that point to the bad key. It is a common way to validate process.env at startup.

## 41: What is envalid?

envalid is an npm package that validates environment variables. You list each variable with a validator such as str, num, bool, port or url, and it throws a clear error when a variable is missing or has the wrong format.

## 42: What is validating config at startup?

It means checking every required variable before the app starts serving traffic. A missing or malformed value stops the process with a clear message. This is called failing fast, and it is better than finding the problem when the first request runs.

## 43: What happens when the process exits with code 1?

A non-zero exit code tells the shell, the container runtime or the CI system that the process failed. Orchestrators usually restart the process or mark the deploy as failed, which is the behavior you want for missing config.

```js
if (!process.env.DATABASE_URL) {
  console.error("DATABASE_URL is required");
  process.exit(1);
}
```

## 44: What is a connection string?

A connection string is one value that packs the host, port, user, password and database name for a service. A typical example is postgres://user:pass@host:5432/db. Because it often contains a password, treat the whole string as a secret.

## 45: Can http.listen accept the port as a string?

Yes. The port argument of server.listen accepts a numeric string such as "3000". You still need to convert the value when you want to check that it is a number in a range.

## 46: Why should you avoid logging the whole process.env?

It holds every variable, including secrets injected by the platform. A single console.log(process.env) can write database passwords and tokens into your logs, which are often kept for a long time and shared widely.

## 47: What is a common naming pattern for environment-specific files?

Projects often use one file per mode, such as .env.development, .env.test and .env.production, plus a shared .env. The app loads the file that matches the mode. Keep the same keys in every file so a missing key is easy to spot.

## 48: What does a .env.local file usually mean?

It is a convention used by many frameworks for local machine overrides that are never committed. Frameworks such as Next.js and Vite read it with their own loaders. Plain dotenv does not read it unless you tell it to.

## 49: What is the difference between a runtime variable and a build-time variable?

A runtime variable is read by the server when the process runs. A build-time variable is baked into the output when the bundler runs. Front-end tools often inline build-time values into the browser bundle, so a secret in that kind of variable ends up public.

## 50: Why should the browser never receive a secret through a bundled variable?

Anything the bundler inlines is included in the JavaScript that every visitor downloads. Anyone can open the browser's developer tools and read it. Only put public values such as analytics IDs in browser variables, and keep API keys on the server.

# Moderate Questions (51-100)

## 51: What does the override option do in dotenv?

By default dotenv never changes a variable that is already set in process.env. With override: true, values from the .env file replace the existing ones. Use it carefully, because a value from the shell that was meant to win will be silently replaced.

```js
require("dotenv").config({ override: true });
```

## 52: How does dotenv handle several files in the path option?

Pass an array of paths. dotenv reads the files in order and merges them. Without override, the first value for a key wins. With override set, the last value wins. A common pattern is a local file first and a shared file second.

```js
require("dotenv").config({
  path: [".env.local", ".env"],
});
```

## 53: Why might the first file win surprise you?

If .env.local comes first and sets PORT, the value from .env is skipped without a warning. A developer who expects .env to be the final word may spend time looking at the wrong value. Check the order of the array when a value does not change as expected.

## 54: What does the quiet option control?

It controls the startup message that dotenv prints, which reports how many keys it loaded and from which file. The default for config() is false, so the message shows. Set quiet: true to hide it. In dotenv 18.0.4 and later, the import form import 'dotenv/config' defaults to quiet: true.

```js
require("dotenv").config({ quiet: true });
```

## 55: How can you turn the dotenv startup message off without changing code?

Set the environment variable DOTENV_QUIET=true. Be aware that a DOTENV_QUIET value written inside a .env file is honored in dotenv 18.0.3 and later, so the setting can be read from the file it controls.

## 56: What does the debug option do?

When debug is true, dotenv logs extra details about parsing, such as which lines were skipped and why. It helps when a value is not picked up. Turn it off again before you commit, because the logs may include variable names that you do not want in CI output.

## 57: What is the processEnv option for?

It tells dotenv which object to write into. The default is process.env. Passing your own object lets you load a file into a plain object, which is handy in tests or when you want to check the values without changing the real environment.

```js
const target = {};
require("dotenv").config({ path: ".env.test", processEnv: target });
console.log(target.PORT);
```

## 58: What is the fast option in dotenv 18?

It enables a faster parser that dotenv added in version 18.0.0. You can turn it on with config({ fast: true }), with the --fast CLI flag or with DOTENV_FAST=true. Test your files after you turn it on, since it is a separate code path from the default parser.

## 59: What does the dotenv CLI do?

The dotenv command can run another command with the variables from a .env file loaded into its environment. A common form is dotenv run -- node app.js. It removes the need to add a require line to the app code.

```bash
npx dotenv run -- node app.js
```

## 60: Why does a -- appear before the command in dotenv run?

It marks the end of the options for dotenv itself. Everything after -- is passed to the command you want to run, so flags such as --inspect reach Node.js and not dotenv.

## 61: How do you load the .env file in a monorepo package?

Resolve the path from the package directory, not from the repository root. Otherwise a script run from one package may read the wrong file or none at all. Using a path relative to the module file is more stable than relying on the working directory.

## 62: What is a common pitfall with the import order of dotenv in an Express app?

If another module reads process.env when it loads, for example a database client that builds its URL at import time, it runs before a config() call in the main file. The fix is to load dotenv in a file that is imported first, or to use --env-file so the values exist before any code runs.

## 63: How do you configure dotenv in Jest or another test runner?

Use a setup file listed in the test config, such as setupFiles, and call config() there. You can also keep a separate .env.test file and pass its path. Keep test values separate from development values so tests never touch a real database.

## 64: Why is a separate .env.test file a good idea?

Tests often need a different database, fake keys or shorter timeouts. A separate file makes that explicit and prevents a test run from writing to the development database by accident.

## 65: What does Zod add on top of reading process.env?

Reading process.env gives you untyped strings. Zod lets you declare the expected type and format of each variable, convert it, and collect all the errors at once. You then use a typed object in the rest of the app instead of raw strings.

```js
import { z } from "zod";

const EnvSchema = z.object({
  PORT: z.coerce.number().int().positive(),
  DATABASE_URL: z.url(),
  NODE_ENV: z.enum(["development", "test", "production"]),
});

const env = EnvSchema.parse(process.env);
```

## 66: What is the difference between parse and safeParse in Zod?

parse returns the value or throws a ZodError. safeParse never throws. It returns an object with success set to true or false, and error.issues lists every problem. Use safeParse when you want to print a readable message and exit in a controlled way.

```js
const result = EnvSchema.safeParse(process.env);

if (!result.success) {
  console.error(result.error.issues);
  process.exit(1);
}

export const env = result.data;
```

## 67: Why is z.coerce.boolean() a trap for environment variables?

Coercion calls Boolean() on the input. Any non-empty string is true, so the value "false" becomes true. Use an explicit mapping from the strings "true" and "false" instead.

```js
const Bool = z.enum(["true", "false"]).transform((v) => v === "true");
```

## 68: What does z.coerce.number() do with an empty string?

Number("") is 0, so an empty value passes as zero unless you guard against it. Add a check such as .positive() or use a string schema first, so that a blank variable is caught.

## 69: How is envalid different from Zod for env validation?

envalid is built for environment variables only. You call cleanEnv with a map of variables and validators such as str, num, bool, port and url. It is shorter for simple cases. Zod is a general schema library, so it fits better when you also validate request bodies and other data with the same tools.

```js
import { cleanEnv, str, port, url } from "envalid";

export const env = cleanEnv(process.env, {
  NODE_ENV: str({ choices: ["development", "test", "production"] }),
  PORT: port({ default: 3000 }),
  DATABASE_URL: url(),
});
```

## 70: What does envalid do when a required variable is missing?

It prints a message that lists the missing or invalid variables and exits the process with a failure code. The rest of the app never runs with bad values, so you do not need to write your own error handling for each key.

## 71: How do you mark a variable as optional in envalid?

Give it a default value, for example PORT: port({ default: 3000 }). Variables that have no default are required, and cleanEnv will fail if they are missing.

## 72: Why should you create one config module instead of reading process.env everywhere?

One module validates the values once, converts them to the right types, and exports a typed object. The rest of the app imports that object, so a typo in a variable name shows up in one place, and tests can replace the module.

```js
// config.js
import { z } from "zod";

const schema = z.object({ PORT: z.coerce.number().default(3000) });
export const config = schema.parse(process.env);
```

## 73: What is the config npm package?

The config package loads settings from files in a config folder, such as default.json, and picks extra files based on NODE_ENV. It has a get method for reading nested values. It is a file-based approach, so it fits projects that want readable defaults checked into the repo.

## 74: How does the config package choose which file to load?

It always loads default first. Then it loads a file named after NODE_ENV, such as production.json, and merges it on top. Settings in the environment file replace the matching keys from default. The NODE_CONFIG_ENV variable can override which environment name is used.

## 75: How do you read a value with the config package?

Use config.get with a dotted path. config.has checks whether a key exists. If a key is missing, config.get throws, which is a useful failure when a value is required.

```js
const config = require("config");

const port = config.get("server.port");
const hasDb = config.has("db.host");
```

## 76: What is custom-environment-variables.json in the config package?

It maps environment variable names to config keys. For example, a mapping can put the value of DB_HOST into db.host. This lets production read values from the environment without the code knowing where they came from.

## 77: What is a risk when you put secrets in config/production.json?

The file is committed to git, so the secret lives in history and in every clone. Keep only non-secret defaults in the JSON files, and map secret keys to environment variables with custom-environment-variables.json.

## 78: What is convict?

convict is a configuration library where you describe every setting in one schema. Each entry has a doc string, a format, a default and an optional env name. It can validate the whole config and produce documentation from the same schema.

```js
const convict = require("convict");

const config = convict({
  port: {
    doc: "HTTP port to listen on",
    format: "port",
    default: 3000,
    env: "PORT",
  },
});

config.validate({ allowed: "strict" });
```

## 79: What does config.validate({ allowed: 'strict' }) do in convict?

It makes convict throw when the loaded config has keys that are not in the schema. This catches typos in config files and environment-specific overrides that no code reads.

## 80: Why would you pick convict over envalid or Zod?

convict gives you one schema that describes files, environment variables and command line arguments together. It also produces a help text from the doc fields. If your app takes config from several sources and you want one place that documents them, convict fits. For env-only validation, envalid or Zod is smaller.

## 81: How does dotenv interact with the config package?

The config package reads files and the environment itself, so you usually do not need dotenv for it. You can still load a .env file first with dotenv or --env-file, and config will then see those variables through custom-environment-variables.json.

## 82: What are per-environment config files?

They are files that hold the settings for one environment, such as .env.production or config/staging.json. They share the same keys as the default file, so each environment changes values but not the list of settings.

## 83: How do you keep environments from drifting apart?

Use the same key list for every environment and validate each one with the same schema. A check in CI can load each file and fail if a key is missing. Without that check, staging often lacks a variable that production has.

## 84: How do you pass secrets into a CI job?

Store them in the CI system's secret store, such as GitHub Actions secrets, and map them to environment variables in the job. The values are masked in logs when they are printed by the CI runner, but the code can still leak them, so do not echo them.

```yaml
env:
  DATABASE_URL: ${{ secrets.DATABASE_URL }}
```

## 85: What is a common mistake with NEXT_PUBLIC_ variables?

Next.js inlines variables that start with NEXT_PUBLIC_ into the browser bundle. A value with that prefix is public. Putting a database password or private API key under that name exposes it to every visitor.

## 86: What do Vite apps use for public environment variables?

Vite only exposes variables that start with VITE_ to client code, through import.meta.env. Other variables stay on the build side. The same rule applies: anything that reaches the browser can be read by anyone.

## 87: Why should you avoid mutating process.env after startup?

Changes are global and hard to track. Another module may read a value you changed without knowing. Read the config once, keep it in a typed object, and treat it as read-only in the rest of the app.

## 88: Should config be read once at startup or on every request?

Read it once at startup and validate it. Reading process.env on every request costs little, but it hides errors until the code path runs. A single validated object also makes the app easier to test.

## 89: How do you freeze a config object?

Use Object.freeze on the top-level object. It stops new keys and reassignment of top-level values. Nested objects need a deep freeze if you want full protection. Freezing is a guard against accidental changes, not a security boundary.

```js
export const config = Object.freeze({ port: 3000 });
```

## 90: How do you test code that reads config?

Pass the config object into functions instead of importing a global. Tests can then build a small object with test values. For modules that read process.env directly, set the variable in the test before the import, or reset it in an afterEach hook.

## 91: What is a good error message for a bad config value?

It names the variable, says what was expected and shows the value that was received. For example, PORT must be a number between 1 and 65535, received "abc". Vague errors such as invalid config waste time on the next deploy.

## 92: Why should the validation error avoid printing secret values?

A message that shows the bad value can leak a secret into the logs when the value is a password or a key. Print the name of the variable and the reason, and leave out the value when the variable is marked as secret.

## 93: What is the difference between a default and a required value?

A default is used when the variable is missing. A required value stops the app from starting when it is missing. Use defaults for settings where a safe value exists, such as a port, and require values that have no safe fallback, such as a database URL.

## 94: How does dotenv handle a variable that is set to an empty string?

The key is set to the empty string, so the value is not undefined. Code that checks for undefined will treat it as present. Validation should treat the empty string as missing for required values.

## 95: How do you read a .env file in a Node.js script that runs with ESM and top-level await?

Use the --env-file flag or load the file in the first module. Top-level await runs in the module body, so a config() call there runs before the rest of the module only if it is written first. Relying on import order is fragile, so the flag is the safer choice.

## 96: Why do Docker images and .env files cause confusion?

A .env file in the image is a snapshot taken at build time. Changing it later means rebuilding the image. Passing values at run time with --env-file or an orchestrator makes the same image work in every environment.

## 97: How do Kubernetes config maps and secrets fit with environment variables?

A pod can read a ConfigMap or Secret as environment variables through envFrom or env entries in the pod spec. The app still reads process.env. This keeps the app code the same and moves the source of the values to the cluster.

## 98: What is the difference between a config file and a feature flag?

A config value changes how the app connects or behaves in an environment, such as a timeout. A feature flag turns a feature on or off, often per user or per percentage. Flags usually come from a flag service, so they can change without a deploy.

## 99: How do you document the config an app needs?

Keep the schema in code, such as a Zod or envalid definition, and keep .env.example in sync with it. A short table in the README that lists each key, its type and whether it is required also helps. The schema should be the source of truth.

## 100: What is a sensible workflow for adding a new config variable?

Add it to the schema with a type and a default or a required flag. Add it to .env.example and to the deploy settings for each environment. Use it through the typed config object. Run the app once with a missing value to confirm that the error message is clear.

# Advanced Questions (101-150)

## 101: How do environment variables reach a running process on Linux?

When a process starts, the kernel passes it an array of strings for the environment. Node.js copies that array into process.env when it starts. Later changes to process.env stay inside the Node.js process and are not visible to other processes, except child processes that are spawned after the change.

## 102: Why does a child process inherit the parent's secrets by default?

child_process functions use the parent's environment unless you pass an env option. If a parent holds database passwords and spawns a tool that logs its environment, the password leaks. Pass a small, explicit env object to child processes that do not need the full set.

```js
const { execFile } = require("node:child_process");

execFile(
  "pg_dump",
  ["app"],
  {
    env: { PATH: process.env.PATH, PGPASSWORD: process.env.PGPASSWORD },
  },
  () => {},
);
```

## 103: How can environment variables leak through crash reports and error tooling?

Many error reporters capture the process environment or the full request context. A secret in a variable can end up in a crash dump, a monitoring payload or a support ticket. Configure the reporter to drop known keys, and keep secret values out of error messages.

## 104: How do you keep secrets out of logs when you use a logger like pino?

pino supports a redact option with a list of paths. Matching fields are replaced with a placeholder before the log line is written. Add paths for headers, body fields and config keys that carry secrets, and test the list with a sample log call.

```js
const pino = require("pino");

const logger = pino({
  redact: ["req.headers.authorization", "config.databaseUrl"],
});
```

## 105: Why is a toJSON method useful on a config class?

It lets you control what happens when the config object is passed to JSON.stringify or logged. A toJSON method can return a copy with secrets masked, so a stray log line shows the shape of the config without the values.

```js
class Config {
  constructor(values) {
    this.values = values;
  }

  toJSON() {
    return { ...this.values, databaseUrl: "[redacted]", apiKey: "[redacted]" };
  }
}
```

## 106: What does a secret scanner do, and where should it run?

A scanner such as gitleaks or the secret scanning built into GitHub looks for patterns that match keys, tokens and connection strings. Running it in a pre-commit hook and in CI catches a secret before it reaches the remote. Scanners miss unusual formats, so they complement and do not replace a good process.

## 107: What do you do after a secret reaches git history?

Treat the secret as compromised and rotate it first. Deleting the commit is not enough, because clones, forks and caches keep the old objects. Rewriting history with git filter-repo can remove it from the main branch, but the rotation is the step that makes it safe.

## 108: How does dotenvx encrypt a .env file?

dotenvx replaces each value with ciphertext and keeps the keys in plain text, so a diff still shows which keys changed. It stores a public key in the file. The matching private key is kept outside the repo, such as in a .env.keys file that is git-ignored or in a secure store. The app decrypts the values when it runs.

## 109: Why is a dotenvx private key handled differently from the encrypted file?

The encrypted file can be committed because the public key cannot decrypt it. The private key can decrypt everything, so it must stay out of the repo and reach each server through a secure channel. Anyone who holds the private key and the encrypted file has the secrets.

## 110: How does dotenvx pick the key in production?

It looks for a variable named after the environment, such as DOTENV_PRIVATE_KEY_PRODUCTION, and uses it to decrypt the matching .env.production file. You set that variable in the deploy platform, so the key never lives in the repo.

## 111: What is key rotation with an encrypted .env file?

Rotation means generating a new key pair, re-encrypting the values with the new public key, and removing the old private key from every place it was stored. The old key must be revoked, not only replaced, if it may have leaked. Run the rotation in a planned change with a rollback plan.

## 112: What are the risks of using the .env file in production at all?

The file has to be copied to the server, and anyone with shell access can read it. File permissions and backups become part of the security story. Many teams prefer that production values come from the platform or a secrets manager, so the file is only for local work.

## 113: What does AWS Secrets Manager offer that a .env file does not?

It stores secrets encrypted with KMS, keeps versions and can rotate values on a schedule. Access is controlled with IAM policies and each read is logged in CloudTrail. The app asks for the value at runtime, so the secret never sits in a file on the server.

## 114: How do you read a secret from AWS Secrets Manager in Node.js?

Use the AWS SDK v3 client and send a GetSecretValueCommand with the secret name or ARN. The value is in SecretString for text secrets or SecretBinary for binary ones. Parse the JSON yourself when the secret holds several keys.

```js
const {
  SecretsManagerClient,
  GetSecretValueCommand,
} = require("@aws-sdk/client-secrets-manager");

const client = new SecretsManagerClient({ region: "us-east-1" });

async function getDbSecret() {
  const out = await client.send(
    new GetSecretValueCommand({ SecretId: "prod/app/db" }),
  );
  return JSON.parse(out.SecretString);
}
```

## 115: How do you avoid calling Secrets Manager on every request?

Fetch the secret once at startup, or cache it in memory with a time limit. Refresh the cache when you expect a rotation. A cache avoids throttling and extra cost, and it also makes the app depend on the secret being valid when it starts, which you should design for.

## 116: What happens when a secret rotates while the app is running?

A cached value keeps working until it expires or the process restarts. If the old credential is revoked at the same time as the rotation, requests fail until the cache refreshes. Use a rotation that keeps the old credential valid for a short overlap, and refresh on an authentication error.

## 117: What is AWS Systems Manager Parameter Store and how does it differ from Secrets Manager?

Parameter Store holds configuration values and optional encrypted strings. It is cheaper for plain settings and supports hierarchies such as /app/prod/. Secrets Manager adds automatic rotation and cross-account features and charges per secret. Choose by the kind of value and by whether it needs rotation.

## 118: How do you read a secure string from SSM in Node.js?

Send GetParameterCommand with WithDecryption set to true. The decrypted value is in Parameter.Value. Without WithDecryption, SSM returns the encrypted form, which is a common source of confusing errors.

```js
const { SSMClient, GetParameterCommand } = require("@aws-sdk/client-ssm");

const ssm = new SSMClient({ region: "us-east-1" });

async function getParam(name) {
  const out = await ssm.send(
    new GetParameterCommand({ Name: name, WithDecryption: true }),
  );
  return out.Parameter.Value;
}
```

## 119: How do you load a whole path of SSM parameters at once?

Use GetParametersByPath with Recursive and WithDecryption set to true. Loop over the NextToken pages, since one call returns a limited number of items. Map the names by stripping the path prefix to get clean config keys.

## 120: What IAM policy practice should apply to a secret read at runtime?

Grant read access only to the secret ARNs or parameter paths that the service needs. Use a separate role per service and environment. Add a condition on the KMS key if the secret uses a customer-managed key. Least privilege limits the damage if the app is compromised.

## 121: Why should a missing secret fail closed instead of falling back?

A fallback to a default password or a local file can make production run with test credentials, which is hard to notice. Failing closed means the process exits with a clear error, so the deploy stops. A safe default is fine for settings like a timeout, but not for credentials.

## 122: How do you handle startup latency when fetching secrets?

Fetch the secrets in parallel with Promise.all, set a timeout on each call, and retry with backoff for transient errors. The health check should report not ready until the config is loaded. Otherwise the load balancer sends traffic to a process that cannot yet connect to anything.

```js
const [db, api] = await Promise.all([
  getDbSecret(),
  getParam("/app/prod/api-key"),
]);
```

## 123: How do you test code that loads secrets from a remote service?

Inject the secret client into the config loader so tests can pass a fake that returns fixed values. Keep one integration test that runs against a non-production secret, and run it in CI with a restricted role. Unit tests should not call the real service.

## 124: How do you keep config and code versions in step?

Config changes can break a release that depends on a new key. Deploy the schema change and the code that reads the key in order, or make the key optional for one release. Store the config version with the deploy record so you can tell which values a release used.

## 125: What is config drift and how do you detect it?

Config drift happens when the values for one environment change by hand and no longer match the others. Export the key lists for each environment and diff them in CI, or check the platform settings with a script on a schedule. Drift is easiest to catch when the schema is the single source of truth.

## 126: How do you design config so a rollback is safe?

Avoid renaming or removing keys in the same release that starts using the new name. Read both names during a transition, prefer the new one, and remove the old one in a later release. This lets you roll back the code without breaking on a missing variable.

## 127: What is a good way to model nested config with validation?

Group related settings into objects, such as db with host, port and password. Validate the whole tree in one schema so cross-field rules are possible, for example requiring a replica URL when read replicas are enabled. Export the typed result and do not let the rest of the app reach into process.env.

```js
const Schema = z
  .object({
    DB_HOST: z.string(),
    DB_REPLICA_URL: z.url().optional(),
    DB_REPLICAS_ENABLED: z.enum(["true", "false"]).default("false"),
  })
  .refine((v) => v.DB_REPLICAS_ENABLED !== "true" || v.DB_REPLICA_URL, {
    message: "DB_REPLICA_URL is required when replicas are enabled",
  });
```

## 128: What is the risk of reading process.env inside a library?

A library that reads env variables on import creates hidden global dependencies. Consumers cannot override the values per instance and tests have to set variables before the import. Accept the options as arguments and let the application pass in the config.

## 129: How do you avoid exposing config through an HTTP endpoint?

Do not add a debug route that returns process.env or the config object, even behind a login. Such routes are a common source of leaks in staging, and a single misconfigured proxy can expose them. Health checks should report status only, not values.

## 130: What is the danger of a stack trace that includes environment values?

A thrown error may include a message that echoes a value, such as a failed connection string. The stack trace then goes to logs and error trackers. Wrap the error and rewrite the message without the value before it is logged.

## 131: How do you handle secrets that are needed by a child process in a container?

Pass them through the orchestrator's secret mechanism so they land in the container's environment only, then set env explicitly on the child process. Avoid writing them to a file in the image or to a shared volume that other containers can read.

## 132: Why is a secret written to a temporary file risky?

Temporary files can persist on disk, be included in backups or be readable by other users on the same host. If you must use a file, use a path with tight permissions, delete it as soon as it is read, and prefer in-memory delivery when the library allows it.

## 133: What does the 12-factor "dev/prod parity" idea mean for config?

Development, staging and production should differ as little as possible. Use the same backing services where you can, such as the same database engine, and vary only the values. Lots of per-environment code branches usually signal drift in config.

## 134: How do you structure a secrets rotation runbook?

List every secret, its owner, where it is stored and which services read it. Write the steps to create the new value, deploy it, confirm the services use it, and revoke the old one. Practice the runbook in staging so the first real rotation is not the first time anyone has tried it.

## 135: What is the danger of a shared .env file across several services?

Each service then gets every secret, so a bug or compromise in one service exposes the others. Give each service only the variables it reads. A per-service schema makes the list explicit and helps you see when a service uses too many secrets.

## 136: How do you verify that a config change works before a full deploy?

Run the validation step in CI against the target environment's values, using a dry run that does not start the server. Deploy to a canary or a staging copy first and watch the error rate. A validation pass only shows the values have the right shape, so behavior still needs a check.

## 137: How does envalid handle values that come from a secret manager?

envalid validates whatever is in process.env when cleanEnv runs. If you load secrets into process.env first, cleanEnv can validate them too. If you keep them in a separate object, pass that object to cleanEnv instead of process.env so the validation sees the same values.

## 138: How do convict and config differ in how they handle overrides?

config merges files by name and lets environment-specific files replace defaults at the key level. convict builds one schema with a default, a format and an env name per key, and it can load from several sources in an order you set. convict is stricter about unknown keys, while config is more relaxed.

## 139: What makes a config schema hard to maintain over time?

Keys are added and rarely removed, so the schema grows with names nobody uses. Old fallbacks stay in the code long after they matter. A periodic check that compares the schema with the keys read in the code finds the dead ones.

## 140: How do you prevent a typo in a config key from silently doing nothing?

Read config through a typed object instead of raw strings. A typo in a property name is then a compile error in TypeScript or a runtime error in plain JavaScript if the object is frozen. With the config package, use config.get, which throws for missing keys, and avoid default-returning helpers for required values.

## 141: What are the trade-offs between a central config service and environment variables?

A central service, such as a parameter store or a config server, lets you change values without a restart and gives you one audit trail. It adds a network call, a new failure point and an access policy. Environment variables are simple and always available, but changes need a redeploy or a restart.

## 142: How do you design a config reload without a restart?

Watch the source for changes, validate the new values before you swap them in, and keep the old object if validation fails. Swap the whole object at once so readers never see a half-updated config. Log the change without printing the values.

## 143: Why must a reloaded config be validated before use?

A bad value written to a central store would take down every instance at once if the app accepted it. Validation with the same schema as at startup rejects it and keeps the last good value running. This is the same fail-closed principle applied at runtime.

## 144: What does a good audit of config and secrets access look like?

Record who changed a secret, when, and which service read it. Cloud audit logs such as CloudTrail record reads from Secrets Manager and SSM. Review unused secrets and remove them, since an unused credential is still an attack surface.

## 145: How would you explain the difference between authentication config and authorization config?

Authentication config proves who the service is, such as a client secret or a signing key. Authorization config decides what that identity can do, such as allowed roles or scopes. Both need protection, but a leaked authentication secret gives an attacker the identity itself.

## 146: Scenario: a new engineer committed a .env file with a live database password. What do you do?

Rotate the password first, since the old one is now known. Revoke any sessions that used it and check the database logs for unexpected access. Remove the file from history if the repo is private, and add a secret scanner in pre-commit to stop a repeat. Then add .env to .gitignore if it was missing.

## 147: Scenario: production crashes on start with "DATABASE_URL is required" after a deploy. How do you find the cause?

Check whether the deploy sets the variable in the target environment, and whether the name matches exactly, since names are case sensitive. Compare the platform settings with the key list in .env.example. Roll back to the previous release while you fix the setting, and add the key to the CI check so the next deploy fails earlier.

## 148: Scenario: a service works locally but fails in a container with a missing value. What is the likely cause?

The local value probably comes from a shell variable or a local .env file that is not in the image or not passed to the container. Check that the run command or the compose file sets it, and that .dockerignore did not exclude a file the app needs. Use docker exec to print the container's variable names, not their values.

## 149: Scenario: you must add a secret that a team's staging environment and production both use, with different values. How do you set it up?

Use the same key name in both environments and store the value in each environment's own secret store, with separate paths or secrets. Give each environment its own IAM role so staging cannot read the production value. Validate the key in both pipelines so a missing value fails the matching deploy.

## 150: Scenario: a log line shows a full connection string with a password. How do you handle the incident?

Stop the log source or scrub the log store if you can, and rotate the password because it was written to logs. Find the code path that logged the value and add redaction for that field. Add a test that the redact list covers the field, so the next change does not bring it back.
