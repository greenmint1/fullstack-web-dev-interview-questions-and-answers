# Docker Compose Interview Questions and Answers

_Last updated: December 8, 2026_

This file has 150 questions and answers about Docker Compose: 50 easy, 50 moderate and 50 advanced. The answers target Docker Compose v2, which runs as the `docker compose` plugin, and the Compose Specification that defines the `compose.yaml` file format. Most examples use a Node.js API with PostgreSQL and Redis.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Docker Compose?](#1-what-is-docker-compose)
- [2: What is the difference between docker compose and docker-compose?](#2-what-is-the-difference-between-docker-compose-and-docker-compose)
- [3: What is the Compose Specification?](#3-what-is-the-compose-specification)
- [4: What file names does Compose look for by default?](#4-what-file-names-does-compose-look-for-by-default)
- [5: Do you still need the top-level version key?](#5-do-you-still-need-the-top-level-version-key)
- [6: What is a service in a Compose file?](#6-what-is-a-service-in-a-compose-file)
- [7: How do you start a Compose project in the background?](#7-how-do-you-start-a-compose-project-in-the-background)
- [8: How do you stop and remove the containers of a project?](#8-how-do-you-stop-and-remove-the-containers-of-a-project)
- [9: What does docker compose ps show?](#9-what-does-docker-compose-ps-show)
- [10: How do you read the logs of one service?](#10-how-do-you-read-the-logs-of-one-service)
- [11: What does docker compose build do?](#11-what-does-docker-compose-build-do)
- [12: What is the difference between the image key and the build key?](#12-what-is-the-difference-between-the-image-key-and-the-build-key)
- [13: How do you publish a container port to the host?](#13-how-do-you-publish-a-container-port-to-the-host)
- [14: What is the difference between expose and ports?](#14-what-is-the-difference-between-expose-and-ports)
- [15: How do you set environment variables for a service?](#15-how-do-you-set-environment-variables-for-a-service)
- [16: What is env_file used for?](#16-what-is-env_file-used-for)
- [17: What is a named volume?](#17-what-is-a-named-volume)
- [18: What is a bind mount in Compose?](#18-what-is-a-bind-mount-in-compose)
- [19: Which network does Compose create by default?](#19-which-network-does-compose-create-by-default)
- [20: How do containers find each other by name?](#20-how-do-containers-find-each-other-by-name)
- [21: What does depends_on do by default?](#21-what-does-depends_on-do-by-default)
- [22: What does the restart key do?](#22-what-does-the-restart-key-do)
- [23: How is the project name chosen?](#23-how-is-the-project-name-chosen)
- [24: How do you run a one-off command in a service?](#24-how-do-you-run-a-one-off-command-in-a-service)
- [25: What is the difference between run and exec?](#25-what-is-the-difference-between-run-and-exec)
- [26: What is the difference between stop and down?](#26-what-is-the-difference-between-stop-and-down)
- [27: What does docker compose config do?](#27-what-does-docker-compose-config-do)
- [28: What does docker compose pull do?](#28-what-does-docker-compose-pull-do)
- [29: How do you pass a build argument to a Dockerfile?](#29-how-do-you-pass-a-build-argument-to-a-dockerfile)
- [30: What role does .dockerignore play in a Compose build?](#30-what-role-does-dockerignore-play-in-a-compose-build)
- [31: What is the .env file used for?](#31-what-is-the-env-file-used-for)
- [32: How does variable interpolation work in a Compose file?](#32-how-does-variable-interpolation-work-in-a-compose-file)
- [33: How do you write a literal dollar sign in a Compose file?](#33-how-do-you-write-a-literal-dollar-sign-in-a-compose-file)
- [34: What is a healthcheck?](#34-what-is-a-healthcheck)
- [35: What does container_name do?](#35-what-does-container_name-do)
- [36: What is the difference between command and entrypoint?](#36-what-is-the-difference-between-command-and-entrypoint)
- [37: What does working_dir do?](#37-what-does-working_dir-do)
- [38: How do you restart a single service?](#38-how-do-you-restart-a-single-service)
- [39: What does the --force-recreate flag do?](#39-what-does-the---force-recreate-flag-do)
- [40: How can you list the images used by a project?](#40-how-can-you-list-the-images-used-by-a-project)
- [41: How do you use a Compose file that has a different name?](#41-how-do-you-use-a-compose-file-that-has-a-different-name)
- [42: What is the -p flag?](#42-what-is-the--p-flag)
- [43: How do you mount the current folder into a container for development?](#43-how-do-you-mount-the-current-folder-into-a-container-for-development)
- [44: What is an anonymous volume?](#44-what-is-an-anonymous-volume)
- [45: How do you stop a single service without removing it?](#45-how-do-you-stop-a-single-service-without-removing-it)
- [46: What does docker compose rm do?](#46-what-does-docker-compose-rm-do)
- [47: How are container names generated?](#47-how-are-container-names-generated)
- [48: How do you see the events that happen in a project?](#48-how-do-you-see-the-events-that-happen-in-a-project)
- [49: How do you open a shell in a running container?](#49-how-do-you-open-a-shell-in-a-running-container)
- [50: How do you list the services defined in a file?](#50-how-do-you-list-the-services-defined-in-a-file)

### Moderate Questions (51-100)

- [51: How do you run a service only in some environments?](#51-how-do-you-run-a-service-only-in-some-environments)
- [52: How do you wait for a database to be ready before the API starts?](#52-how-do-you-wait-for-a-database-to-be-ready-before-the-api-starts)
- [53: What conditions can depends_on use?](#53-what-conditions-can-depends_on-use)
- [54: How do you run database migrations once before the API starts?](#54-how-do-you-run-database-migrations-once-before-the-api-starts)
- [55: What does restart: true do under depends_on?](#55-what-does-restart-true-do-under-depends_on)
- [56: What does docker compose up --wait do?](#56-what-does-docker-compose-up---wait-do)
- [57: What is the difference between depends_on with service_healthy and a wait script?](#57-what-is-the-difference-between-depends_on-with-service_healthy-and-a-wait-script)
- [58: How do you write a healthcheck for a Node.js API?](#58-how-do-you-write-a-healthcheck-for-a-nodejs-api)
- [59: How do you set a healthcheck to be disabled for one service?](#59-how-do-you-set-a-healthcheck-to-be-disabled-for-one-service)
- [60: What is the develop section with watch used for?](#60-what-is-the-develop-section-with-watch-used-for)
- [61: What are the watch actions in Compose?](#61-what-are-the-watch-actions-in-compose)
- [62: How do you start a stack with watch enabled?](#62-how-do-you-start-a-stack-with-watch-enabled)
- [63: When should you use watch instead of a bind mount?](#63-when-should-you-use-watch-instead-of-a-bind-mount)
- [64: What is the include key?](#64-what-is-the-include-key)
- [65: How does extends differ from include?](#65-how-does-extends-differ-from-include)
- [66: What does the compose.override.yaml file do?](#66-what-does-the-composeoverrideyaml-file-do)
- [67: How does Compose merge several files?](#67-how-does-compose-merge-several-files)
- [68: What do the !reset and !override tags do?](#68-what-do-the-reset-and-override-tags-do)
- [69: How do YAML anchors help in a Compose file?](#69-how-do-yaml-anchors-help-in-a-compose-file)
- [70: How do env_file and environment interact?](#70-how-do-env_file-and-environment-interact)
- [71: What is the difference between .env and env_file?](#71-what-is-the-difference-between-env-and-env_file)
- [72: How do you use a different env file for a run?](#72-how-do-you-use-a-different-env-file-for-a-run)
- [73: How do you keep a database password out of the Compose file?](#73-how-do-you-keep-a-database-password-out-of-the-compose-file)
- [74: Where do secrets come from in Compose?](#74-where-do-secrets-come-from-in-compose)
- [75: How do configs differ from secrets?](#75-how-do-configs-differ-from-secrets)
- [76: How do you define a custom network?](#76-how-do-you-define-a-custom-network)
- [77: What does internal: true do on a network?](#77-what-does-internal-true-do-on-a-network)
- [78: How do network aliases work?](#78-how-do-network-aliases-work)
- [79: How do you let a container reach a service running on the host?](#79-how-do-you-let-a-container-reach-a-service-running-on-the-host)
- [80: How do you use an existing Docker network in a Compose project?](#80-how-do-you-use-an-existing-docker-network-in-a-compose-project)
- [81: How do you declare an existing volume as external?](#81-how-do-you-declare-an-existing-volume-as-external)
- [82: What does tmpfs do in a service?](#82-what-does-tmpfs-do-in-a-service)
- [83: How do you limit CPU and memory for a service?](#83-how-do-you-limit-cpu-and-memory-for-a-service)
- [84: What does deploy.resources.reservations do?](#84-what-does-deployresourcesreservations-do)
- [85: How do you stop a container gracefully?](#85-how-do-you-stop-a-container-gracefully)
- [86: Why should you set init: true for a Node.js service?](#86-why-should-you-set-init-true-for-a-nodejs-service)
- [87: How do you set a stop signal other than SIGTERM?](#87-how-do-you-set-a-stop-signal-other-than-sigterm)
- [88: How do you run a container as a non-root user?](#88-how-do-you-run-a-container-as-a-non-root-user)
- [89: What does read_only do in a service?](#89-what-does-read_only-do-in-a-service)
- [90: How do you control logging for a service?](#90-how-do-you-control-logging-for-a-service)
- [91: What does the labels key do?](#91-what-does-the-labels-key-do)
- [92: What do the Compose labels look like?](#92-what-do-the-compose-labels-look-like)
- [93: How do you build with a multi-stage Dockerfile in Compose?](#93-how-do-you-build-with-a-multi-stage-dockerfile-in-compose)
- [94: How do you pass a secret to a Docker build without baking it into the image?](#94-how-do-you-pass-a-secret-to-a-docker-build-without-baking-it-into-the-image)
- [95: What does docker compose run --service-ports do?](#95-what-does-docker-compose-run---service-ports-do)
- [96: What is docker compose up --abort-on-container-exit used for?](#96-what-is-docker-compose-up---abort-on-container-exit-used-for)
- [97: How do you get logs from a service that has already exited?](#97-how-do-you-get-logs-from-a-service-that-has-already-exited)
- [98: How do you copy a file out of a running container?](#98-how-do-you-copy-a-file-out-of-a-running-container)
- [99: How do you find the host port that Compose assigned to a service?](#99-how-do-you-find-the-host-port-that-compose-assigned-to-a-service)
- [100: What is a common cause of "port is already allocated" errors?](#100-what-is-a-common-cause-of-port-is-already-allocated-errors)

### Advanced Questions (101-150)

- [101: How does Compose talk to Docker?](#101-how-does-compose-talk-to-docker)
- [102: How does Compose parse and merge files internally?](#102-how-does-compose-parse-and-merge-files-internally)
- [103: What is the order of variable interpolation?](#103-what-is-the-order-of-variable-interpolation)
- [104: How does Compose know when a container needs to be recreated?](#104-how-does-compose-know-when-a-container-needs-to-be-recreated)
- [105: What do the com.docker.compose.oneoff labels tell you?](#105-what-do-the-comdockercomposeoneoff-labels-tell-you)
- [106: How does networking work between containers on the same Compose network?](#106-how-does-networking-work-between-containers-on-the-same-compose-network)
- [107: How does DNS round robin work with scaled services?](#107-how-does-dns-round-robin-work-with-scaled-services)
- [108: How does Compose publish ports to the host?](#108-how-does-compose-publish-ports-to-the-host)
- [109: What are the trade-offs between named volumes and bind mounts?](#109-what-are-the-trade-offs-between-named-volumes-and-bind-mounts)
- [110: How does file ownership work with bind mounts on Linux?](#110-how-does-file-ownership-work-with-bind-mounts-on-linux)
- [111: How should a Node.js image handle node_modules in a Compose development setup?](#111-how-should-a-nodejs-image-handle-node_modules-in-a-compose-development-setup)
- [112: What happens to a named volume when you change the image that uses it?](#112-what-happens-to-a-named-volume-when-you-change-the-image-that-uses-it)
- [113: How does the restart policy interact with healthchecks?](#113-how-does-the-restart-policy-interact-with-healthchecks)
- [114: How does depends_on with service_healthy behave during a rolling update?](#114-how-does-depends_on-with-service_healthy-behave-during-a-rolling-update)
- [115: How do you make a Node.js API handle a database that restarts?](#115-how-do-you-make-a-nodejs-api-handle-a-database-that-restarts)
- [116: How do you run migrations safely when a service has several replicas?](#116-how-do-you-run-migrations-safely-when-a-service-has-several-replicas)
- [117: What are the security risks of putting secrets in environment variables?](#117-what-are-the-security-risks-of-putting-secrets-in-environment-variables)
- [118: How do you lock down a service in Compose?](#118-how-do-you-lock-down-a-service-in-compose)
- [119: How do you pin images in a Compose file for reproducible builds?](#119-how-do-you-pin-images-in-a-compose-file-for-reproducible-builds)
- [120: What is the difference between healthy and ready in a Node.js service?](#120-what-is-the-difference-between-healthy-and-ready-in-a-nodejs-service)
- [121: How does Compose handle graceful shutdown for a Node.js API with a worker?](#121-how-does-compose-handle-graceful-shutdown-for-a-nodejs-api-with-a-worker)
- [122: How do you make a Compose stack run on several architectures?](#122-how-do-you-make-a-compose-stack-run-on-several-architectures)
- [123: How do you use GPUs in a Compose service?](#123-how-do-you-use-gpus-in-a-compose-service)
- [124: What is the models top-level element?](#124-what-is-the-models-top-level-element)
- [125: How do you run a one-off task in CI and keep the stack clean afterwards?](#125-how-do-you-run-a-one-off-task-in-ci-and-keep-the-stack-clean-afterwards)
- [126: A Node.js API exits with ECONNREFUSED on startup. How do you debug it?](#126-a-nodejs-api-exits-with-econnrefused-on-startup-how-do-you-debug-it)
- [127: The API container restarts in a loop. What do you look at first?](#127-the-api-container-restarts-in-a-loop-what-do-you-look-at-first)
- [128: The bind mount hides the node_modules folder. Why, and how do you fix it?](#128-the-bind-mount-hides-the-node_modules-folder-why-and-how-do-you-fix-it)
- [129: File changes do not show up in the container on macOS. What do you check?](#129-file-changes-do-not-show-up-in-the-container-on-macos-what-do-you-check)
- [130: How do you debug a healthcheck that always fails?](#130-how-do-you-debug-a-healthcheck-that-always-fails)
- [131: How do you find which Compose file change caused a problem?](#131-how-do-you-find-which-compose-file-change-caused-a-problem)
- [132: How do you debug an interpolation problem where a value is empty?](#132-how-do-you-debug-an-interpolation-problem-where-a-value-is-empty)
- [133: Should you drop the migration dependency to speed up startup?](#133-should-you-drop-the-migration-dependency-to-speed-up-startup)
- [134: Why is a service with container_name a problem for scaling?](#134-why-is-a-service-with-container_name-a-problem-for-scaling)
- [135: What is the difference between scaling with the scale flag and deploy.replicas?](#135-what-is-the-difference-between-scaling-with-the-scale-flag-and-deployreplicas)
- [136: How do you share a Compose file across teams with different needs?](#136-how-do-you-share-a-compose-file-across-teams-with-different-needs)
- [137: How does Compose compare with Kubernetes for a production setup?](#137-how-does-compose-compare-with-kubernetes-for-a-production-setup)
- [138: How does Compose compare with Docker Swarm stack deploy?](#138-how-does-compose-compare-with-docker-swarm-stack-deploy)
- [139: What is a reasonable process for securing a Compose file in a repo?](#139-what-is-a-reasonable-process-for-securing-a-compose-file-in-a-repo)
- [140: Why should you avoid privileged: true?](#140-why-should-you-avoid-privileged-true)
- [141: How does a build cache work across Compose runs?](#141-how-does-a-build-cache-work-across-compose-runs)
- [142: How do you handle the lifecycle of containers that depend on each other during an upgrade?](#142-how-do-you-handle-the-lifecycle-of-containers-that-depend-on-each-other-during-an-upgrade)
- [143: What are the lifecycle hooks in Compose?](#143-what-are-the-lifecycle-hooks-in-compose)
- [144: How do you run commands on a schedule with Compose?](#144-how-do-you-run-commands-on-a-schedule-with-compose)
- [145: What is the impact of the json-file log driver on a long-running stack?](#145-what-is-the-impact-of-the-json-file-log-driver-on-a-long-running-stack)
- [146: How do you keep a Compose stack's data safe when upgrading Postgres?](#146-how-do-you-keep-a-compose-stacks-data-safe-when-upgrading-postgres)
- [147: How do Compose networks isolate tenants on one host?](#147-how-do-compose-networks-isolate-tenants-on-one-host)
- [148: A stack works on Linux but not on Windows. What do you check first?](#148-a-stack-works-on-linux-but-not-on-windows-what-do-you-check-first)
- [149: How do you design a Compose file for a Node.js API that must survive a Redis restart?](#149-how-do-you-design-a-compose-file-for-a-nodejs-api-that-must-survive-a-redis-restart)
- [150: What would you check before handing a Compose setup to another team?](#150-what-would-you-check-before-handing-a-compose-setup-to-another-team)

---

# Easy Questions (1-50)

## 1: What is Docker Compose?

Docker Compose is a tool for defining and running multi-container applications. You describe the services, networks and volumes of an app in a YAML file, and one command starts all of them. Compose is useful for local development, test environments and small single-host deployments.

## 2: What is the difference between docker compose and docker-compose?

`docker-compose` (with a hyphen) is Compose v1, a separate Python program that is no longer maintained. `docker compose` (with a space) is Compose v2, which ships as a plugin for the Docker CLI and is written in Go. New projects should use v2, and the examples in this file use it.

## 3: What is the Compose Specification?

The Compose Specification is the open standard that defines the `compose.yaml` format. Docker Compose v2 follows it, and other tools can implement it too. Because the specification is rolling, new keys are added over time without a new file version number.

## 4: What file names does Compose look for by default?

When you run a command without the `-f` flag, Compose looks in the current directory for `compose.yaml`, `compose.yml`, `docker-compose.yaml` or `docker-compose.yml`, in that order of preference. `compose.yaml` is the recommended name today.

## 5: Do you still need the top-level version key?

No. The top-level `version` key is obsolete. Compose v2 ignores it and prints a warning if it is present. You can remove it from your files, and a new file should start directly with `services:`.

```yaml
services:
  api:
    build: .
    ports:
      - "3000:3000"
```

## 6: What is a service in a Compose file?

A service is a definition for one kind of container. It describes which image or Dockerfile to use, how the container is configured, and how it connects to other services. A service can run many containers if you scale it, and all of them share the same definition.

## 7: How do you start a Compose project in the background?

Run `docker compose up -d` from the directory that contains the file. The `-d` flag runs the containers in detached mode, so the terminal is free again. Compose creates the networks and volumes it needs before it starts the containers.

## 8: How do you stop and remove the containers of a project?

Run `docker compose down`. It stops the containers and removes them, along with the networks the project created. It keeps named volumes by default. Add `-v` to remove the volumes too, which deletes database data, so use it with care.

## 9: What does docker compose ps show?

It lists the containers that belong to the current project, with their service name, state, health and published ports. Add `-a` to include stopped containers. This is the first command to run when you want to know whether a service is up.

## 10: How do you read the logs of one service?

Run `docker compose logs -f api`. The `-f` flag follows the output as new lines arrive, and the service name limits the output to that service. Add `--tail 100` to show only the last 100 lines before following.

## 11: What does docker compose build do?

It builds the images for services that have a `build` key, without starting any containers. `docker compose up --build` builds the images and then starts the services, which is useful after you change the source code or the Dockerfile.

## 12: What is the difference between the image key and the build key?

`image` tells Compose which image to use, such as `postgres:16`. It pulls the image if it is missing locally. `build` tells Compose to build an image from a Dockerfile in a build context. You can use both together, and then the built image gets the name from `image`.

```yaml
services:
  api:
    build:
      context: .
      dockerfile: Dockerfile
    image: my-api:dev
```

## 13: How do you publish a container port to the host?

Use the `ports` key with the form `HOST:CONTAINER`. For example, `"3000:3000"` makes port 3000 of the container reachable on port 3000 of the host. You can also write `"127.0.0.1:5432:5432"` to bind only to the local loopback interface.

## 14: What is the difference between expose and ports?

`ports` publishes a container port to the host, so you can reach it from your machine. `expose` only documents a port for other containers on the same network. Containers on the same Compose network can reach each other on any port without `ports` or `expose`, so `expose` is mostly informational.

## 15: How do you set environment variables for a service?

Use the `environment` key. It accepts a list of `KEY=value` strings or a map of key and value pairs. The map form is easier to read when you have many variables.

```yaml
services:
  api:
    build: .
    environment:
      NODE_ENV: production
      DATABASE_URL: postgres://app:secret@db:5432/app
```

## 16: What is env_file used for?

`env_file` loads variables from one or more files and passes them into the container. The file uses the `KEY=value` format, with one variable per line. A variable set in `environment` overrides the same name from `env_file`.

## 17: What is a named volume?

A named volume is storage that Docker manages and gives a name, such as `pgdata`. You declare it in the top-level `volumes` key and mount it into a service. The data survives `docker compose down` and is reused the next time you start the project.

```yaml
services:
  db:
    image: postgres:16
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

## 18: What is a bind mount in Compose?

A bind mount maps a file or folder from your host into the container, such as `./src:/app/src`. Changes you make on the host appear in the container right away. Bind mounts are common in development, so you can edit code on your machine while the app runs in a container.

## 19: Which network does Compose create by default?

Compose creates a bridge network for each project, named after the project, and attaches every service to it unless you define other networks. Services on that network can reach each other by service name, so an API can connect to `db` or `redis` without knowing their IP addresses.

## 20: How do containers find each other by name?

Docker runs an embedded DNS server on user-defined networks. Each service name becomes a hostname on the network, so a Node.js API connects to `postgres://app:secret@db:5432/app` if the database service is called `db`. The name is resolved inside the network only, so it does not work from the host.

## 21: What does depends_on do by default?

By default, `depends_on` only sets the start order. Compose starts the dependency before the dependent service. It does not wait until the dependency is ready to accept connections. A database can still be starting when the API begins to run, which is why health checks and conditions exist.

## 22: What does the restart key do?

`restart` sets the restart policy for a container, such as `no`, `always`, `on-failure` or `unless-stopped`. `unless-stopped` is a common choice for services that should come back after a crash or a Docker daemon restart, but not after you stop them yourself.

## 23: How is the project name chosen?

Compose uses the name of the directory that holds the file as the project name, after it lowercases the name and removes characters that are not allowed. You can override it with the `-p` flag, the `COMPOSE_PROJECT_NAME` environment variable or the top-level `name` key. The project name is the prefix for container, network and volume names.

## 24: How do you run a one-off command in a service?

Use `docker compose run --rm api npm test`. Compose starts a new container from the service definition, runs the command, and removes the container when it exits because of `--rm`. The service's dependencies also start unless you pass `--no-deps`.

## 25: What is the difference between run and exec?

`run` creates a new container for the service and runs a command in it. `exec` runs a command inside a container that is already running. For example, `docker compose exec db psql -U app` opens a shell on the running database, while `docker compose run --rm api node --version` starts a fresh container for one command.

## 26: What is the difference between stop and down?

`docker compose stop` stops the containers but keeps them, so `docker compose start` can start them again with the same state. `docker compose down` stops the containers and removes them along with the project networks. Use `stop` when you want to pause the project and `down` when you want a clean slate.

## 27: What does docker compose config do?

It reads your Compose files, merges them, resolves the variables, and prints the final configuration. It also reports syntax errors and unknown keys. Run it when a setting does not work as expected, because it shows what Compose actually uses.

## 28: What does docker compose pull do?

It downloads the images for services that use `image` without starting the containers. Run it before a deploy to make the start faster and to see early whether a registry tag exists.

## 29: How do you pass a build argument to a Dockerfile?

Add `args` under `build`. Each argument is available to the Dockerfile through an `ARG` instruction. The values are used only during the build, and they remain visible in the image history, so do not pass secrets this way.

```yaml
services:
  api:
    build:
      context: .
      args:
        NODE_VERSION: "22"
```

## 30: What role does .dockerignore play in a Compose build?

Compose sends the build context, which is the folder given to `build.context`, to the Docker builder. The `.dockerignore` file in that folder lists paths that are left out of the context. Add `node_modules`, `.git` and `.env` there so they do not slow the build or leak into the image.

## 31: What is the .env file used for?

A file named `.env` in the project directory supplies values for variables used in the Compose file itself, such as image tags or ports. Compose reads it for interpolation. It does not add the values to the containers unless you also reference them in `environment` or `env_file`.

## 32: How does variable interpolation work in a Compose file?

Write `${VAR}` to insert the value of a variable. `${VAR:-default}` uses a default when the variable is unset or empty, and `${VAR:?message}` stops with an error when it is missing. Compose reads values from the shell environment first and then from the `.env` file.

```yaml
services:
  api:
    image: my-api:${API_TAG:-latest}
    ports:
      - "${API_PORT:-3000}:3000"
```

## 33: How do you write a literal dollar sign in a Compose file?

Write `$$`. A single `$` starts an interpolation, so a password that contains a dollar sign must be escaped. For example, `$$` becomes a literal `$` after Compose processes the file.

## 34: What is a healthcheck?

A healthcheck is a command that Docker runs inside a container at a set interval to decide whether the service is healthy. It has `test`, `interval`, `timeout`, `retries` and `start_period` keys. Other services can wait for a healthy status with `depends_on` and the `service_healthy` condition.

```yaml
services:
  db:
    image: postgres:16
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10
```

## 35: What does container_name do?

It sets a fixed name for the container instead of the generated `project-service-1` name. The name must be unique on the host, so a service with `container_name` cannot be scaled to more than one container. Leave it out unless other tools need a fixed name.

## 36: What is the difference between command and entrypoint?

`entrypoint` sets the executable that always runs in the container. `command` sets the arguments passed to it. If the image has no entrypoint, `command` is the full command. For a Node.js service you might write `command: ["node", "server.js"]`, which replaces the default `CMD` from the Dockerfile.

## 37: What does working_dir do?

It sets the directory that the container starts in, which is the working directory for the entrypoint and command. It is equivalent to `WORKDIR` in a Dockerfile. Use it when a command expects relative paths to resolve from a certain folder.

## 38: How do you restart a single service?

Run `docker compose restart api`. It restarts only the containers of that service and leaves the rest of the project alone. The containers keep their configuration, so this does not pick up changes in the Compose file. Use `up -d api` for that.

## 39: What does the --force-recreate flag do?

It makes `up` recreate the containers even if their configuration has not changed. It is useful when a container is in a bad state, or when a config file mounted from the host changed and the container must read it again. The opposite flag, `--no-recreate`, keeps existing containers as they are.

## 40: How can you list the images used by a project?

Run `docker compose images`. It shows the image name, tag and size for each container in the project. This helps when you check which version of an image is running after an update.

## 41: How do you use a Compose file that has a different name?

Pass the file with the `-f` flag, for example `docker compose -f docker-compose.prod.yaml up -d`. You can repeat `-f` to merge several files. You can also set the `COMPOSE_FILE` environment variable, which takes a list of paths separated by colons on Linux and macOS.

## 42: What is the -p flag?

It sets the project name, which Compose uses as the prefix for container, network and volume names. Running the same file with two different project names creates two separate copies of the stack. That is useful for running a test copy next to a development copy.

## 43: How do you mount the current folder into a container for development?

Add a bind mount with the form `./:/app` under `volumes`. The container then sees the files in your project folder at `/app`. Combine it with a command such as `npm run dev` or `node --watch server.js` so the app reloads when the files change.

## 44: What is an anonymous volume?

An anonymous volume is a volume that Docker creates without a name. You get one when you list only a container path, such as `- /app/node_modules`. A common Node.js trick is to put an anonymous volume on `node_modules`, so the host folder mount does not hide the packages that were installed in the image.

## 45: How do you stop a single service without removing it?

Run `docker compose stop redis`. The container stays on disk in the stopped state. Run `docker compose start redis` to start it again, or `docker compose rm redis` to remove the stopped container.

## 46: What does docker compose rm do?

It removes stopped containers of the project. It does not remove running containers unless you add `-s` to stop them first. It does not remove named volumes unless you pass `-v`. Most of the time `down` is the better command because it also removes the networks.

## 47: How are container names generated?

Compose names containers in the form `project-service-N`, where `N` is the replica number starting at 1. For example, a project called `shop` with a service called `api` creates `shop-api-1`. Compose v1 used underscores in the names, so you may see both styles in older logs.

## 48: How do you see the events that happen in a project?

Run `docker compose events`. It streams Docker events for the containers in the project, such as start, die and health changes. It is a quick way to see when a container restarted or when a healthcheck failed.

## 49: How do you open a shell in a running container?

Run `docker compose exec api sh`. Most official Node.js images include `sh`, and the `bash` shell is available in many of them too. Use `-T` in scripts and CI pipelines to disable the pseudo-terminal, which avoids errors when there is no TTY.

## 50: How do you list the services defined in a file?

Run `docker compose config --services`. It prints one service name per line, which is handy in scripts that need to loop over every service. Use `docker compose config` alone to see the full resolved file.

# Moderate Questions (51-100)

## 51: How do you run a service only in some environments?

Use `profiles`. A service with a profile starts only when you activate that profile with `--profile debug` or the `COMPOSE_PROFILES` variable. Services without a profile always start. A service that you name explicitly on the command line starts even when its profile is not active.

```yaml
services:
  api:
    build: .
  adminer:
    image: adminer
    profiles: ["debug"]
```

## 52: How do you wait for a database to be ready before the API starts?

Give the database a healthcheck, then use `depends_on` with `condition: service_healthy` on the API. Compose waits until the database reports healthy before it starts the API. Without the condition, the API may start while PostgreSQL is still initializing.

```yaml
services:
  api:
    build: .
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      retries: 10
```

## 53: What conditions can depends_on use?

`service_started` waits only for the container to start, which is the default. `service_healthy` waits for the healthcheck to pass. `service_completed_successfully` waits for a container to exit with code 0, which suits one-off jobs such as migrations. Each condition is set per dependency.

## 54: How do you run database migrations once before the API starts?

Create a service for the migration that runs the migration command and sets `restart: "no"`. The API then lists it under `depends_on` with `condition: service_completed_successfully`. Compose runs the migration, waits for it to exit with code 0, and only then starts the API.

```yaml
services:
  migrate:
    build: .
    command: ["node", "scripts/migrate.js"]
    restart: "no"
    depends_on:
      db:
        condition: service_healthy
  api:
    build: .
    depends_on:
      migrate:
        condition: service_completed_successfully
```

## 55: What does restart: true do under depends_on?

When you set `restart: true` on a dependency, Compose restarts the dependent service after the dependency is restarted. Use it when the API caches a connection to a service that you restart. It is different from the container restart policy, which decides whether a container restarts after it exits.

## 56: What does docker compose up --wait do?

It starts the project and waits until every service is running and, where a healthcheck exists, healthy. The command implies detached mode and exits with a non-zero code when a container stops or becomes unhealthy. It is useful in CI, where the next step should run only after the stack is ready.

```bash
docker compose up --wait
npm run test:integration
```

## 57: What is the difference between depends_on with service_healthy and a wait script?

The `service_healthy` condition is declared in the file and enforced by Compose during startup. A wait script, such as a shell loop that checks a port, runs inside your container and needs its own tooling. Compose's condition is simpler and does not need extra packages in the image. A script is still useful when the target is not a container.

## 58: How do you write a healthcheck for a Node.js API?

Use a command that calls the health route and exits with a status code. Node.js 18 and later have a global `fetch`, so the check can use the runtime that is already in the image. Set `start_period` to give the app time to boot before failures count.

```yaml
services:
  api:
    build: .
    healthcheck:
      test:
        [
          "CMD",
          "node",
          "-e",
          "fetch('http://localhost:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))",
        ]
      interval: 10s
      timeout: 3s
      start_period: 15s
      retries: 3
```

## 59: How do you set a healthcheck to be disabled for one service?

Use `healthcheck: { disable: true }`, which tells Compose to ignore a healthcheck defined in the image. This is useful when the base image ships a healthcheck that does not fit your setup.

## 60: What is the develop section with watch used for?

The `develop` section with `watch` rules tells `docker compose watch` how to react to file changes. Each rule has a `path`, an `action` and sometimes a `target` and `ignore` list. It lets you sync source files into a running container or rebuild the image, without writing your own file watcher.

```yaml
services:
  api:
    build: .
    develop:
      watch:
        - action: sync
          path: ./src
          target: /app/src
          ignore:
            - "*.test.js"
        - action: rebuild
          path: ./package.json
```

## 61: What are the watch actions in Compose?

`sync` copies changed files into the container and does nothing else. `rebuild` builds a new image and replaces the container, which suits dependency changes such as `package.json`. `sync+restart` copies the files and then restarts the container. `sync+exec` copies the files and then runs a command inside the container.

## 62: How do you start a stack with watch enabled?

Run `docker compose watch` to run the watch rules in the foreground. You can also pass `--watch` or `-w` to `docker compose up`. Watching works with the normal stack, so you keep the same networks and dependencies while you edit.

## 63: When should you use watch instead of a bind mount?

Watch rules copy only the files you choose, so the container does not need to share the whole folder. They also handle rebuilds for dependency changes, which a bind mount cannot do. Bind mounts are simpler and give the container live access to the files, so they are still a fine choice for a small Node.js app.

## 64: What is the include key?

`include` pulls another Compose file into the current project, so you can split a large setup into smaller files, such as one for a shared database. Included files can have their own `include` entries. Compose reports a conflict when the same resource is defined twice, so you can use an override file to change an included model.

```yaml
include:
  - ./infra/postgres/compose.yaml
  - ./infra/redis/compose.yaml

services:
  api:
    build: .
    depends_on:
      - postgres
```

## 65: How does extends differ from include?

`extends` copies the settings of one service into another service, so the second service inherits them. It can read from another file or another project. `include` adds whole resources from another file as they are, with their own networks and volumes. `extends` is not supported by `docker stack deploy`.

```yaml
services:
  api:
    extends:
      file: common.yaml
      service: node-base
    command: ["node", "server.js"]
```

## 66: What does the compose.override.yaml file do?

When you run Compose without `-f`, it loads `compose.yaml` and then `compose.override.yaml` from the same folder if the second file exists. The override file is a good place for development settings such as bind mounts, extra ports and debug tools. Production runs can use an explicit file list with `-f` to skip it.

## 67: How does Compose merge several files?

Compose reads the files in the order you pass them and merges them. Maps are merged key by key, and a later file wins on a conflicting scalar value. For lists such as `ports` or `volumes`, entries are combined, and a matching key replaces the earlier entry. Run `docker compose config` to see the merged result.

## 68: What do the !reset and !override tags do?

They are YAML tags used in override files to control merging. `!reset` removes an attribute that a base file sets, so the override file can clear a value. `!override` replaces the whole attribute instead of merging it with the base file. These tags require a recent Compose v2 release.

```yaml
services:
  api:
    ports: !override
      - "8080:3000"
```

## 69: How do YAML anchors help in a Compose file?

YAML anchors (`&name`) and aliases (`*name`) let you define a block once and reuse it. Top-level keys that start with `x-` are allowed by Compose and are ignored by the engine, so they work well as a place for shared blocks. Use the `<<` merge key to combine a reused block with service-specific keys.

```yaml
x-node-service: &node-service
  build: .
  restart: unless-stopped

services:
  api:
    <<: *node-service
    ports:
      - "3000:3000"
  worker:
    <<: *node-service
    command: ["node", "worker.js"]
```

## 70: How do env_file and environment interact?

Compose loads each file in `env_file` in order, then applies `environment`. A later value wins over an earlier one. `environment` always has the final say, so you can keep shared values in a file and override one or two in the service. A file listed with `required: false` is skipped when it does not exist.

## 71: What is the difference between .env and env_file?

The `.env` file feeds variables into the Compose file during interpolation. `env_file` injects variables into a container's environment at runtime. You can use the same file for both jobs, but they do different things, so a variable in `.env` is not visible inside the container unless you pass it on.

## 72: How do you use a different env file for a run?

Pass the global `--env-file` flag, such as `docker compose --env-file .env.staging up -d`. Compose then reads that file for interpolation instead of the default `.env`. Use the same flag on every command for the project so the values stay consistent.

## 73: How do you keep a database password out of the Compose file?

Use the `secrets` key. Define a secret with a file path at the top level, then list it under the service. Compose mounts it as a file at `/run/secrets/<name>` inside the container. The official PostgreSQL image reads `POSTGRES_PASSWORD_FILE`, so the password never needs to appear in the environment.

```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

## 74: Where do secrets come from in Compose?

A secret can come from a file on the host with `file`, from an environment variable with `environment`, or from an external secret store that the platform provides. The `environment` form reads the value from the shell environment when the project starts. Keep secret files out of Git and add them to `.gitignore`.

## 75: How do configs differ from secrets?

`configs` mount a file into a container, such as an nginx config or a Node.js settings file, with the intent that the file is not sensitive. `secrets` also mount a file, but they are meant for sensitive values, and Compose stores them with stricter handling. Use configs for non-sensitive settings and secrets for passwords and keys.

## 76: How do you define a custom network?

Add a top-level `networks` key and list the networks under each service that should use them. Services on different networks cannot reach each other. A common setup puts the database on a private network and only the API on both the private and public networks.

```yaml
services:
  api:
    build: .
    networks:
      - backend
      - frontend
  db:
    image: postgres:16
    networks:
      - backend

networks:
  backend:
  frontend:
```

## 77: What does internal: true do on a network?

An `internal` network has no route to the outside world, so containers on it cannot reach the internet. Other containers on the same network can still reach them. This is a good way to keep a database or Redis server unreachable from anywhere except the API.

## 78: How do network aliases work?

The `aliases` key under a service's network adds extra DNS names for that service on that network. Other containers can connect to the service by the alias. It is useful when code expects a host name that differs from the service name, such as a legacy hostname.

## 79: How do you let a container reach a service running on the host?

On Linux, add `extra_hosts` with the entry `host.docker.internal:host-gateway`. Docker Desktop on macOS and Windows already provides `host.docker.internal`. The Node.js API can then connect to a database that runs outside Compose by using that host name.

```yaml
services:
  api:
    build: .
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

## 80: How do you use an existing Docker network in a Compose project?

Mark the network as `external: true` and give its real name under `name`. Compose attaches the services to the existing network and does not create or delete it. Use this to connect a project to a network that a reverse proxy or another stack already created.

## 81: How do you declare an existing volume as external?

Set `external: true` on the volume in the top-level `volumes` key. Compose uses the volume as it is and never removes it, even with `down -v`. This keeps production data safe when the volume is created outside the project.

## 82: What does tmpfs do in a service?

The `tmpfs` key mounts an in-memory filesystem into the container. Data written there is lost when the container stops and never reaches the disk. Use it for temporary files, such as a cache directory that should not persist.

## 83: How do you limit CPU and memory for a service?

Use `deploy.resources.limits` with `cpus` and `memory`. Compose applies these limits to a local project, so you do not need Swarm to use them. The older keys `cpus` and `mem_limit` also work in a Compose file and are often used in examples.

```yaml
services:
  api:
    build: .
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
```

## 84: What does deploy.resources.reservations do?

It sets the minimum resources that the scheduler should reserve for the service. It is most useful in Swarm and in other platforms that place containers across hosts. Locally, reservations mostly document the expected load. GPU devices can also be requested under reservations.

## 85: How do you stop a container gracefully?

Docker sends `SIGTERM` to PID 1 and waits for the grace period before it sends `SIGKILL`. Set `stop_grace_period` to change the wait, for example `20s` for an API with long requests. The Node.js process must handle `SIGTERM` and close the server, or the stop will hit the timeout.

## 86: Why should you set init: true for a Node.js service?

Node.js can run as PID 1 in a container, but it does not reap zombie child processes and does not forward signals the way a small init process does. Setting `init: true` runs a small init process as PID 1 that forwards signals and reaps children. It is a simple fix for shutdown and zombie process issues.

## 87: How do you set a stop signal other than SIGTERM?

Set `stop_signal` on the service, for example `stop_signal: SIGINT`. Use it when the application expects a different signal to shut down. The signal is sent when Compose stops the container, and the grace period still applies.

## 88: How do you run a container as a non-root user?

Use the `user` key with a user name or a numeric UID and GID, such as `user: "1000:1000"`. The official Node.js images include a `node` user with UID 1000. Running as a non-root user limits the damage that a compromised process can do.

```yaml
services:
  api:
    build: .
    user: "node"
```

## 89: What does read_only do in a service?

Setting `read_only: true` mounts the container's root filesystem as read-only. The app can still write to volumes and tmpfs mounts that you declare. Combine it with `tmpfs: /tmp` so Node.js and other tools have a writable temp folder.

## 90: How do you control logging for a service?

Use the `logging` key to choose a driver and its options. The default `json-file` driver can grow without limit, so set `max-size` and `max-file` to rotate the logs. These options apply per container and are a common fix for disks that fill up.

```yaml
services:
  api:
    build: .
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

## 91: What does the labels key do?

`labels` attaches metadata to containers, such as a team name or a reverse proxy rule. Tools like Traefik read labels to decide how to route traffic. Compose adds its own labels as well, which tell you the project, service and container number.

## 92: What do the Compose labels look like?

Each container has labels such as `com.docker.compose.project`, `com.docker.compose.service` and `com.docker.compose.container-number`. You can filter on them with `docker ps --filter label=com.docker.compose.service=api`. These labels are how Compose finds the containers that it manages.

## 93: How do you build with a multi-stage Dockerfile in Compose?

Set `build.target` to the name of the stage you want to build, such as `dev` or `prod`. Compose builds only that stage and stops there. The same Dockerfile can then produce a development image with dev dependencies and a slim production image.

```yaml
services:
  api:
    build:
      context: .
      target: dev
```

## 94: How do you pass a secret to a Docker build without baking it into the image?

Use `build.secrets` with a secret defined at the top level, and read it in the Dockerfile with `RUN --mount=type=secret,id=npmrc`. The secret is available only for that step and is not stored in any layer. This is the right way to install packages from a private registry.

## 95: What does docker compose run --service-ports do?

By default, `docker compose run` does not publish the ports of the service. The `--service-ports` flag publishes them, so you can open a debug server from a one-off container. The `--no-deps` flag skips starting the dependencies of the service.

## 96: What is docker compose up --abort-on-container-exit used for?

It stops the whole project when any container exits. Use it in CI when a test container finishes and the rest of the stack should stop too. Pair it with `--exit-code-from` to make Compose return the exit code of one service, such as the test runner.

```bash
docker compose up --abort-on-container-exit --exit-code-from tests
```

## 97: How do you get logs from a service that has already exited?

Run `docker compose logs tests`. The logs stay in the container until you remove it, so you can read them after the container exits. Use `--since` or `--until` to limit the time range when a service has been running for a long time.

## 98: How do you copy a file out of a running container?

Run `docker compose cp api:/app/logs/error.log ./error.log`. The `cp` command works in both directions, so you can also copy a file into the container. It is a quick way to inspect files in a container without an exec shell.

## 99: How do you find the host port that Compose assigned to a service?

Run `docker compose port api 3000`. It prints the host address and port mapped to container port 3000. This is useful when the file uses a random host port, such as `"3000"` without a host side.

## 100: What is a common cause of "port is already allocated" errors?

Another process, or another Compose project, already uses the host port that the service wants. Run `docker compose ps` to check for leftover containers, or use `lsof -i :3000` on the host to find the process. Change the host side of the mapping, or stop the other stack.

# Advanced Questions (101-150)

## 101: How does Compose talk to Docker?

The Compose CLI is a client of the Docker Engine API. It parses and merges the files, works out the desired state of each service, and then calls the engine to create, start, stop or remove containers, networks and volumes. The engine does the actual container work, so Compose itself is a planner and orchestrator on one host.

## 102: How does Compose parse and merge files internally?

Compose v2 uses the compose-go library, which implements the Compose Specification. The loader reads YAML, expands anchors, interpolates variables, applies the merge rules for each file in order, and validates the result against the schema. `docker compose config` prints the output of that pipeline.

## 103: What is the order of variable interpolation?

Compose resolves variables in the Compose file using values from the shell environment first, then from the `.env` file in the project directory, and then from `--env-file` when it is given. A variable that is unset and has no default produces an empty string with a warning. Values from `env_file` are not part of this step, because they reach the container at runtime.

## 104: How does Compose know when a container needs to be recreated?

Compose stores a hash of the service configuration in the `com.docker.compose.config-hash` label. On the next `up`, it compares the hash with the one from the current file. If the hash differs, Compose recreates the container. A change that does not affect the hash, such as a changed file on a bind mount, does not trigger a recreate.

## 105: What do the com.docker.compose.oneoff labels tell you?

The `oneoff` label marks containers that Compose created with `run`, rather than `up`. Those containers are not part of the normal service set, so `up` ignores them. The label explains why `docker compose ps` can show a container that looks like a service but was started as a one-off command.

## 106: How does networking work between containers on the same Compose network?

Each project network is a user-defined bridge. Docker attaches each container to it with its own IP address and runs an embedded DNS server at `127.0.0.11` inside each container. The DNS server answers service names and aliases with the IP addresses of the matching containers, which is why the service name works as a host name.

## 107: How does DNS round robin work with scaled services?

When a service has several replicas, its name resolves to the IP addresses of all the containers. The resolver returns them in a rotated order, so simple clients spread connections across replicas. This does not balance load well for long-lived connections, so a real load balancer such as nginx or Traefik is a better choice for production.

## 108: How does Compose publish ports to the host?

For a `ports` mapping, Docker programs a NAT rule on the host so traffic to the published port reaches the container. Binding the host side to `127.0.0.1` restricts the listener to the loopback interface. Published ports bypass some host firewall rules on Linux because Docker writes its own iptables rules, so a firewall rule that you expect to block a port may not apply.

## 109: What are the trade-offs between named volumes and bind mounts?

Named volumes are managed by Docker, perform well on macOS and Windows, and keep their data when a container is removed. Bind mounts depend on the host path, and on Docker Desktop they go through a file sharing layer that can be slow for large trees such as `node_modules`. Use named volumes for database data and bind mounts for source code you edit.

## 110: How does file ownership work with bind mounts on Linux?

Files on a bind mount keep their host UID and GID. If the container runs as a different user, such as `node` with UID 1000 while the host user has another UID, the app may be unable to write into the folder. Set `user` to match the host UID, or fix the ownership of the host folder.

## 111: How should a Node.js image handle node_modules in a Compose development setup?

Install dependencies during the image build with `npm ci`, then mount the source folder with a bind mount. Protect the installed packages with an anonymous volume on `/app/node_modules`, so the host folder does not hide them. If you add a dependency, run `docker compose build api` or use a `rebuild` watch rule to refresh the image.

## 112: What happens to a named volume when you change the image that uses it?

The volume keeps its data. Docker copies the image content into a new, empty named volume only the first time the volume is attached. After that, the data in the volume wins over the image, so a new image version does not overwrite files that the volume already has. Schema changes in a database volume therefore need migrations, not a new image.

## 113: How does the restart policy interact with healthchecks?

A restart policy reacts only to a container exit, not to an unhealthy status. A container that stays running with a failing healthcheck is marked unhealthy but is not restarted by the policy. To restart on health failures, an external tool or orchestrator must act on the unhealthy state, which Compose does not do on its own.

## 114: How does depends_on with service_healthy behave during a rolling update?

When you run `up` again and a dependency is recreated, Compose waits for the new container to become healthy before it continues with the dependents. The check runs only during startup, so a healthy dependency that later fails does not block the dependents that are already running. Dependents keep their current connections, and they may need reconnect logic in the app.

## 115: How do you make a Node.js API handle a database that restarts?

Use a connection pool with retry and reconnect logic, such as `pg` with error handlers that remove dead clients. Set `restart: unless-stopped` on the API so it comes back after a crash. The healthcheck of the API should report failure while the database is down, so a load balancer stops routing traffic to it.

## 116: How do you run migrations safely when a service has several replicas?

Do not run migrations in the startup command of every replica, because they race each other. Run the migration once as a separate service with `service_completed_successfully` in `depends_on`, or in a CI step before the deploy. Also make the migrations idempotent, so a retry after a partial failure does not break the schema.

## 117: What are the security risks of putting secrets in environment variables?

Anything in `environment` is visible with `docker inspect`, in the process environment of the container, and in child processes. Secrets can also appear in logs when an app prints its config. Mounting secrets as files under `/run/secrets` limits exposure, and the file can be read only by the service user.

## 118: How do you lock down a service in Compose?

Combine several options: run as a non-root `user`, set `read_only: true` with `tmpfs` for temp folders, drop capabilities with `cap_drop: [ALL]`, and add back only the ones the app needs with `cap_add`. The `security_opt` key can set `no-new-privileges:true` so a process cannot gain privileges through setuid binaries.

```yaml
services:
  api:
    build: .
    user: "node"
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
```

## 119: How do you pin images in a Compose file for reproducible builds?

Use a specific tag such as `postgres:16.4` and, for strict control, the image digest, such as `postgres@sha256:...`. Tags like `latest` change over time, so the same file can pull a different image next week. Digests guarantee the exact bytes, and they make rollbacks precise.

## 120: What is the difference between healthy and ready in a Node.js service?

A healthcheck says whether the process is alive and able to serve requests, such as a route that returns 200. A readiness check can include more conditions, such as a warm cache or a loaded config. Compose uses only the healthcheck, so put dependency checks such as a database ping in the health route only when the dependency being down should stop traffic.

## 121: How does Compose handle graceful shutdown for a Node.js API with a worker?

`docker compose down` sends SIGTERM to each container and waits for the grace period, and it stops containers in reverse dependency order. The API should stop accepting requests and finish in-flight work, while the worker should finish its current job. Set `stop_grace_period` long enough for the slowest job, and make sure the process handles signals.

## 122: How do you make a Compose stack run on several architectures?

Set `platform` on a service, such as `linux/arm64`, or build with `docker buildx` for several platforms at once. A service with `platform` runs under emulation if the host differs. Multi-architecture images, published as a manifest list, let Compose pick the right variant without a `platform` key.

## 123: How do you use GPUs in a Compose service?

Request them under `deploy.resources.reservations.devices` with `driver: nvidia`, `count` or `device_ids`, and `capabilities: [gpu]`. The host needs the NVIDIA Container Toolkit. This is a common setup for a local model server that runs next to a Node.js API.

## 124: What is the models top-level element?

The `models` element declares an AI model that the project uses, typically from a model runner that exposes an API. A service gets access only when it lists the model under its own `models` key. Compose then injects connection variables, such as the endpoint URL, into that service. It is a newer feature in Compose v2 and needs a recent release.

## 125: How do you run a one-off task in CI and keep the stack clean afterwards?

Run `docker compose up --wait` to start the services, run the tests with `docker compose run --rm`, and then run `docker compose down -v --remove-orphans`. The `-v` flag removes the volumes created for the test, and `--remove-orphans` clears containers from services that were removed from the file. Always run the teardown step even when the tests fail, for example with an `if: always()` condition in GitHub Actions.

## 126: A Node.js API exits with ECONNREFUSED on startup. How do you debug it?

Check that the service name in the connection string matches the service key in the file, and that the port is the container port, not the host port. Run `docker compose exec api getent hosts db` to confirm DNS works. Then check `docker compose logs db` and the healthcheck status with `docker compose ps`, because the database may not be ready yet.

## 127: The API container restarts in a loop. What do you look at first?

Run `docker compose logs --tail 200 api` to read the last exit reason, then `docker inspect` on the container to check `State.ExitCode` and `State.OOMKilled`. An exit code 137 with OOMKilled set means the memory limit was hit. A non-zero code from the app points to a startup error, such as a missing environment variable.

## 128: The bind mount hides the node_modules folder. Why, and how do you fix it?

A bind mount of `./:/app` mounts the whole host folder over `/app`, so the packages installed in the image are hidden. The host folder may have no `node_modules` at all, which causes module not found errors. Add an anonymous volume on `/app/node_modules`, or install dependencies in a separate named volume.

## 129: File changes do not show up in the container on macOS. What do you check?

Confirm that the folder is in the Docker Desktop file sharing list and that the file system events reach the container. Editors that save by replacing files can break a single-file bind mount, because the inode changes. Mount the parent folder instead, or use a watch rule that copies the file.

## 130: How do you debug a healthcheck that always fails?

Run the healthcheck command by hand with `docker compose exec api node -e "..."` and read the output. Check `docker inspect --format '{{json .State.Health}}'` on the container, which lists the recent check results and their output. Also confirm that the tool used in the command, such as `pg_isready` or `curl`, exists in the image.

## 131: How do you find which Compose file change caused a problem?

Run `docker compose config` on the old and new versions, save the output, and compare them with `diff`. The rendered output shows merged values, interpolated variables and overrides, so it is easier to compare than the raw YAML. This catches surprises from an override file or an environment variable.

## 132: How do you debug an interpolation problem where a value is empty?

Run `docker compose config` and look for the field. An unset variable with no default becomes an empty string, and Compose prints a warning in the output. Check the shell environment, then `.env`, then the `--env-file` flag, since those are the sources Compose reads in that order.

## 133: Should you drop the migration dependency to speed up startup?

No, in most projects. The API often runs queries as soon as it starts, so the schema must be ready first. If the migration is slow, give it more time through the healthcheck or the grace period, or make the API retry its startup queries. An override file that removes the `depends_on` condition hides a real race, so treat it as a last resort.

## 134: Why is a service with container_name a problem for scaling?

Each replica needs a unique container name, so `docker compose up --scale api=3` fails when the service has a fixed `container_name`. The same problem appears with fixed host ports, because only one container can bind a host port. Use a port range or put a load balancer in front of the scaled service.

## 135: What is the difference between scaling with the scale flag and deploy.replicas?

`docker compose up --scale api=3` starts three containers of the service for this run. `deploy.replicas` sets the same count in the file, so `up` uses it on each run. Both produce the same containers locally, but the file setting is better when the count belongs to the project.

## 136: How do you share a Compose file across teams with different needs?

Keep a base `compose.yaml` with the shared services, then add an override file per team or environment with `include`, `extends` or an explicit `-f` list. Use profiles for optional tools, such as an admin UI. Document the files and run `docker compose config` in CI to check that the merged result is valid.

## 137: How does Compose compare with Kubernetes for a production setup?

Compose runs on one host and has no built-in scheduling across machines, rolling updates across nodes, self-healing across hosts, or service mesh features. Kubernetes handles those, but it needs more operational work. Compose is a good fit for small single-host services and for local development, and teams often translate a Compose file to Kubernetes manifests when they outgrow one host.

## 138: How does Compose compare with Docker Swarm stack deploy?

`docker stack deploy` reads a Compose file and deploys it to a Swarm cluster, so services spread across nodes. Some keys are ignored or handled differently, such as `build`, which Swarm does not support, and `depends_on`, which Swarm ignores. Use `docker compose` for local work and a separate deploy path for a Swarm cluster.

## 139: What is a reasonable process for securing a Compose file in a repo?

Keep secrets out of the file and out of Git, and mount them with `secrets`. Pin image tags or digests, run services as non-root, and limit capabilities. Scan images in CI, and review changes to `ports` and `privileged` in code review, since those change what is exposed to the host.

## 140: Why should you avoid privileged: true?

`privileged` gives the container almost all the capabilities of the host and access to all devices. A compromised container can then affect the host. Add specific `cap_add` entries or device mappings instead, and only when the app really needs them.

## 141: How does a build cache work across Compose runs?

Docker's BuildKit caches each layer and reuses it when its inputs have not changed. Order the Dockerfile so dependencies install before the source is copied, which keeps the `npm ci` layer cached when only code changes. Compose can also use `cache_from` and `cache_to` to pull or push cache in CI.

```yaml
services:
  api:
    build:
      context: .
      cache_from:
        - type=registry,ref=ghcr.io/acme/api:buildcache
```

## 142: How do you handle the lifecycle of containers that depend on each other during an upgrade?

Build the new image first, then run `docker compose up -d` so Compose recreates only the containers whose config or image changed. Dependencies that did not change keep running. For zero downtime you need more than Compose, such as a second copy of the service behind a reverse proxy.

## 143: What are the lifecycle hooks in Compose?

Newer Compose releases support `post_start` and `pre_stop` hooks on a service. A `post_start` command runs after the container starts, with no guaranteed order against the main process. A `pre_stop` command runs before Compose stops the container, but only when the stop comes from a Compose command. The docs say `pre_stop` does not run if the container exits on its own.

## 144: How do you run commands on a schedule with Compose?

Compose does not include a scheduler. Use a dedicated service that runs a loop with `sleep`, a host cron job that calls `docker compose run --rm`, or the platform's scheduler. Keep the schedule outside Compose, since a restart policy will restart the container when the job exits.

## 145: What is the impact of the json-file log driver on a long-running stack?

The `json-file` driver writes every line to a file on the host, so a chatty Node.js service can fill the disk. Set `max-size` and `max-file` to rotate logs, or send them to a remote collector with another driver. Check `docker system df` when the disk is full, because logs and images are the usual causes.

## 146: How do you keep a Compose stack's data safe when upgrading Postgres?

A new major version of PostgreSQL cannot read the data directory of an older major version. Dump the data with `pg_dumpall` from the old container, start the new version in a fresh volume, and restore the dump. Test the restore on a copy before you change the production volume.

## 147: How do Compose networks isolate tenants on one host?

Give each tenant its own project name and its own network, so their containers cannot reach each other by default. Keep shared services, such as a reverse proxy, on a network that both tenants use. Isolation is only as strong as the network setup, so review the `networks` and `ports` settings for each project.

## 148: A stack works on Linux but not on Windows. What do you check first?

Look at line endings in shell scripts, which Windows may convert to CRLF and break in a Linux container. Check bind mount paths and file permissions, since NTFS does not map Linux modes. Also check for services that use Linux-only features, such as `network_mode: host`, which does not work the same way on Docker Desktop.

## 149: How do you design a Compose file for a Node.js API that must survive a Redis restart?

Use a Redis client with automatic reconnect and a timeout on commands, so requests fail fast instead of hanging. Set `restart: unless-stopped` on Redis and the API, and give Redis a healthcheck with `redis-cli ping`. The API should treat Redis as a cache where possible, so a failure does not take the whole service down.

## 150: What would you check before handing a Compose setup to another team?

Confirm that `docker compose config` runs without warnings, the healthchecks pass with `docker compose up --wait`, and the tear-down command removes the test data. Check that secrets are not in the file or in `.env` in Git, and that image tags are pinned. Write a short README section for the profiles and override files, since those are the parts a new team member is most likely to misread.
