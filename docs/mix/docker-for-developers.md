# Docker for Developers Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions about using Docker in day-to-day local development: Dockerfiles, multi-stage builds, Docker Compose for dev, volumes, bind mounts, networking, debugging containers, image size and running Node.js apps in Docker. The questions are split into 50 easy, 50 moderate and 50 advanced. The answers assume a current Docker Engine with BuildKit (the default builder), Docker Compose v2 (used as `docker compose`), and Node.js 24 or newer as the example runtime.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Docker and why do developers use it?](#1-what-is-docker-and-why-do-developers-use-it)
- [2: What is the difference between a container and a virtual machine?](#2-what-is-the-difference-between-a-container-and-a-virtual-machine)
- [3: What is the difference between an image and a container?](#3-what-is-the-difference-between-an-image-and-a-container)
- [4: What is a Dockerfile?](#4-what-is-a-dockerfile)
- [5: What does the FROM instruction do?](#5-what-does-the-from-instruction-do)
- [6: What is the difference between RUN, CMD and ENTRYPOINT?](#6-what-is-the-difference-between-run-cmd-and-entrypoint)
- [7: What is the difference between the exec form and the shell form of CMD?](#7-what-is-the-difference-between-the-exec-form-and-the-shell-form-of-cmd)
- [8: What does WORKDIR do?](#8-what-does-workdir-do)
- [9: What is the difference between COPY and ADD?](#9-what-is-the-difference-between-copy-and-add)
- [10: Does EXPOSE publish a port to the host?](#10-does-expose-publish-a-port-to-the-host)
- [11: How do you build an image?](#11-how-do-you-build-an-image)
- [12: How do you run a container and reach it from the browser?](#12-how-do-you-run-a-container-and-reach-it-from-the-browser)
- [13: What do the -d, --rm and --name flags do in docker run?](#13-what-do-the--d---rm-and---name-flags-do-in-docker-run)
- [14: What is the difference between docker ps and docker ps -a?](#14-what-is-the-difference-between-docker-ps-and-docker-ps--a)
- [15: What is the difference between docker stop and docker kill?](#15-what-is-the-difference-between-docker-stop-and-docker-kill)
- [16: How do you see the logs of a container?](#16-how-do-you-see-the-logs-of-a-container)
- [17: How do you open a shell inside a running container?](#17-how-do-you-open-a-shell-inside-a-running-container)
- [18: What is a .dockerignore file for?](#18-what-is-a-dockerignore-file-for)
- [19: Why does the order of instructions in a Dockerfile matter?](#19-why-does-the-order-of-instructions-in-a-dockerfile-matter)
- [20: What is a registry, and how do docker pull and docker push fit in?](#20-what-is-a-registry-and-how-do-docker-pull-and-docker-push-fit-in)
- [21: Is the latest tag a safe version to use?](#21-is-the-latest-tag-a-safe-version-to-use)
- [22: What does docker compose up do?](#22-what-does-docker-compose-up-do)
- [23: What file name does Docker Compose use?](#23-what-file-name-does-docker-compose-use)
- [24: How do you pass environment variables to a container?](#24-how-do-you-pass-environment-variables-to-a-container)
- [25: What is the difference between a named volume, a bind mount and a tmpfs mount?](#25-what-is-the-difference-between-a-named-volume-a-bind-mount-and-a-tmpfs-mount)
- [26: What happens to data written inside a container when it is removed?](#26-what-happens-to-data-written-inside-a-container-when-it-is-removed)
- [27: What is the difference between node:24, node:24-slim and node:24-alpine?](#27-what-is-the-difference-between-node24-node24-slim-and-node24-alpine)
- [28: What does the ENV instruction do?](#28-what-does-the-env-instruction-do)
- [29: What is the difference between ARG and ENV?](#29-what-is-the-difference-between-arg-and-env)
- [30: How do you list and remove images?](#30-how-do-you-list-and-remove-images)
- [31: What is the default network mode for containers?](#31-what-is-the-default-network-mode-for-containers)
- [32: How does Compose name services for DNS?](#32-how-does-compose-name-services-for-dns)
- [33: What is the purpose of a restart policy?](#33-what-is-the-purpose-of-a-restart-policy)
- [34: How do you see which services in a Compose project are running?](#34-how-do-you-see-which-services-in-a-compose-project-are-running)
- [35: How do you see the volumes Docker knows about?](#35-how-do-you-see-the-volumes-docker-knows-about)
- [36: What is a Docker build context?](#36-what-is-a-docker-build-context)
- [37: What is the purpose of a HEALTHCHECK instruction?](#37-what-is-the-purpose-of-a-healthcheck-instruction)
- [38: Why should you avoid running npm install in a Dockerfile?](#38-why-should-you-avoid-running-npm-install-in-a-dockerfile)
- [39: What does docker inspect show?](#39-what-does-docker-inspect-show)
- [40: Why do Docker users say to keep one process per container?](#40-why-do-docker-users-say-to-keep-one-process-per-container)
- [41: What is the Docker daemon?](#41-what-is-the-docker-daemon)
- [42: What does the .env file do in a Compose project?](#42-what-does-the-env-file-do-in-a-compose-project)
- [43: What is the difference between stopping and removing a container?](#43-what-is-the-difference-between-stopping-and-removing-a-container)
- [44: Why is a container's writable layer a poor place for database files?](#44-why-is-a-containers-writable-layer-a-poor-place-for-database-files)
- [45: What is the benefit of running docker compose logs for several services?](#45-what-is-the-benefit-of-running-docker-compose-logs-for-several-services)
- [46: How do you stop all containers of one Compose project?](#46-how-do-you-stop-all-containers-of-one-compose-project)
- [47: What is the purpose of the -p flag in docker compose?](#47-what-is-the-purpose-of-the--p-flag-in-docker-compose)
- [48: Why do Dockerfiles often set WORKDIR to /app?](#48-why-do-dockerfiles-often-set-workdir-to-app)
- [49: What does docker run -it do?](#49-what-does-docker-run--it-do)
- [50: What are the main benefits of Docker for a developer's local setup?](#50-what-are-the-main-benefits-of-docker-for-a-developers-local-setup)

### Moderate Questions (51-100)

- [51: What is a multi-stage build and why use one?](#51-what-is-a-multi-stage-build-and-why-use-one)
- [52: What does COPY --from do?](#52-what-does-copy---from-do)
- [53: How do you build only one stage of a multi-stage Dockerfile?](#53-how-do-you-build-only-one-stage-of-a-multi-stage-dockerfile)
- [54: How do you speed up npm installs in a Dockerfile?](#54-how-do-you-speed-up-npm-installs-in-a-dockerfile)
- [55: Why run npm prune or npm ci --omit=dev in the final stage?](#55-why-run-npm-prune-or-npm-ci---omitdev-in-the-final-stage)
- [56: What does the develop section in a Compose file do?](#56-what-does-the-develop-section-in-a-compose-file-do)
- [57: What are the three actions of Compose watch?](#57-what-are-the-three-actions-of-compose-watch)
- [58: Why does node_modules sometimes disappear or break when you bind mount the project folder?](#58-why-does-node_modules-sometimes-disappear-or-break-when-you-bind-mount-the-project-folder)
- [59: What is a file permission problem with bind mounts on Linux?](#59-what-is-a-file-permission-problem-with-bind-mounts-on-linux)
- [60: How do you keep database data between docker compose down and up?](#60-how-do-you-keep-database-data-between-docker-compose-down-and-up)
- [61: What does depends_on with condition service_healthy do?](#61-what-does-depends_on-with-condition-service_healthy-do)
- [62: Why does depends_on alone not guarantee that a database is ready?](#62-why-does-depends_on-alone-not-guarantee-that-a-database-is-ready)
- [63: How does a container reach a service running on your host machine?](#63-how-does-a-container-reach-a-service-running-on-your-host-machine)
- [64: Why does localhost inside a container not reach another container?](#64-why-does-localhost-inside-a-container-not-reach-another-container)
- [65: What is the difference between expose and ports in Compose?](#65-what-is-the-difference-between-expose-and-ports-in-compose)
- [66: Why should you bind published ports to 127.0.0.1?](#66-why-should-you-bind-published-ports-to-127001)
- [67: How do custom networks help in Compose?](#67-how-do-custom-networks-help-in-compose)
- [68: How does Docker DNS work for containers on a user-defined network?](#68-how-does-docker-dns-work-for-containers-on-a-user-defined-network)
- [69: What is the difference between docker compose exec and docker compose run?](#69-what-is-the-difference-between-docker-compose-exec-and-docker-compose-run)
- [70: How do you debug a container that exits right after it starts?](#70-how-do-you-debug-a-container-that-exits-right-after-it-starts)
- [71: What do exit codes 1, 137 and 143 usually mean?](#71-what-do-exit-codes-1-137-and-143-usually-mean)
- [72: What does docker compose config do?](#72-what-does-docker-compose-config-do)
- [73: How do you debug a Node.js app running inside a container?](#73-how-do-you-debug-a-nodejs-app-running-inside-a-container)
- [74: How do you get hot reload for a Node app in a container?](#74-how-do-you-get-hot-reload-for-a-node-app-in-a-container)
- [75: Why do file watchers miss changes on Docker Desktop for macOS or Windows?](#75-why-do-file-watchers-miss-changes-on-docker-desktop-for-macos-or-windows)
- [76: Why does a Node process in Docker ignore SIGTERM sometimes?](#76-why-does-a-node-process-in-docker-ignore-sigterm-sometimes)
- [77: How do you handle graceful shutdown in a Node app in Docker?](#77-how-do-you-handle-graceful-shutdown-in-a-node-app-in-docker)
- [78: What does init: true do in Compose?](#78-what-does-init-true-do-in-compose)
- [79: What is the difference between env_file and environment in Compose?](#79-what-is-the-difference-between-env_file-and-environment-in-compose)
- [80: How do you keep secrets out of an image during build?](#80-how-do-you-keep-secrets-out-of-an-image-during-build)
- [81: How do you find out what makes an image large?](#81-how-do-you-find-out-what-makes-an-image-large)
- [82: What is the problem with native npm packages on Alpine?](#82-what-is-the-problem-with-native-npm-packages-on-alpine)
- [83: What is a distroless image?](#83-what-is-a-distroless-image)
- [84: How do you build an image for a different CPU architecture?](#84-how-do-you-build-an-image-for-a-different-cpu-architecture)
- [85: What are Compose profiles used for?](#85-what-are-compose-profiles-used-for)
- [86: Why should a Node container run as a non-root user?](#86-why-should-a-node-container-run-as-a-non-root-user)
- [87: What does docker system prune remove?](#87-what-does-docker-system-prune-remove)
- [88: How do Compose override files work?](#88-how-do-compose-override-files-work)
- [89: How do you use a second Compose file for a different environment?](#89-how-do-you-use-a-second-compose-file-for-a-different-environment)
- [90: What is the difference between a bind mount and a volume for performance on macOS?](#90-what-is-the-difference-between-a-bind-mount-and-a-volume-for-performance-on-macos)
- [91: How do you run database migrations in a Compose setup?](#91-how-do-you-run-database-migrations-in-a-compose-setup)
- [92: How do you test a Node app inside Docker?](#92-how-do-you-test-a-node-app-inside-docker)
- [93: How can integration tests start their own containers from Node?](#93-how-can-integration-tests-start-their-own-containers-from-node)
- [94: What is the risk of mounting the Docker socket into a container?](#94-what-is-the-risk-of-mounting-the-docker-socket-into-a-container)
- [95: How do you pass a build argument for the Node version?](#95-how-do-you-pass-a-build-argument-for-the-node-version)
- [96: Why can a Node app work on your laptop and fail in the image?](#96-why-can-a-node-app-work-on-your-laptop-and-fail-in-the-image)
- [97: How do you copy a file out of a container?](#97-how-do-you-copy-a-file-out-of-a-container)
- [98: What does the --memory flag do in docker run?](#98-what-does-the---memory-flag-do-in-docker-run)
- [99: Why does a container need a healthcheck if the process is running?](#99-why-does-a-container-need-a-healthcheck-if-the-process-is-running)
- [100: How do you take a quick look at what is running inside a container?](#100-how-do-you-take-a-quick-look-at-what-is-running-inside-a-container)

### Advanced Questions (101-150)

- [101: How does a container get isolation without a VM?](#101-how-does-a-container-get-isolation-without-a-vm)
- [102: How does the image file system work with layers?](#102-how-does-the-image-file-system-work-with-layers)
- [103: What is BuildKit and why does it matter for developers?](#103-what-is-buildkit-and-why-does-it-matter-for-developers)
- [104: What exactly invalidates a COPY layer cache?](#104-what-exactly-invalidates-a-copy-layer-cache)
- [105: What is a registry cache and when do you use it?](#105-what-is-a-registry-cache-and-when-do-you-use-it)
- [106: Why can build history expose secrets?](#106-why-can-build-history-expose-secrets)
- [107: How do you make Docker builds more reproducible?](#107-how-do-you-make-docker-builds-more-reproducible)
- [108: What is rootless Docker?](#108-what-is-rootless-docker)
- [109: How do you make a container's root file system read-only?](#109-how-do-you-make-a-containers-root-file-system-read-only)
- [110: What do cap_drop and security_opt do?](#110-what-do-cap_drop-and-security_opt-do)
- [111: How do you check an image for known vulnerabilities?](#111-how-do-you-check-an-image-for-known-vulnerabilities)
- [112: How do you keep Node images up to date without breaking builds?](#112-how-do-you-keep-node-images-up-to-date-without-breaking-builds)
- [113: How do multi-platform builds work under the hood?](#113-how-do-multi-platform-builds-work-under-the-hood)
- [114: How do you structure one Dockerfile for both dev and production?](#114-how-do-you-structure-one-dockerfile-for-both-dev-and-production)
- [115: Why is node_modules slow on bind mounts, and what is the fix?](#115-why-is-node_modules-slow-on-bind-mounts-and-what-is-the-fix)
- [116: What is the inotify limit problem on Linux?](#116-what-is-the-inotify-limit-problem-on-linux)
- [117: Why does the Node heap sometimes fail inside a container with a memory limit?](#117-why-does-the-node-heap-sometimes-fail-inside-a-container-with-a-memory-limit)
- [118: How does libuv thread pool size affect containers?](#118-how-does-libuv-thread-pool-size-affect-containers)
- [119: How does Docker DNS resolve names, and why do lookups sometimes fail?](#119-how-does-docker-dns-resolve-names-and-why-do-lookups-sometimes-fail)
- [120: Why does an npm start script ignore SIGTERM in some setups?](#120-why-does-an-npm-start-script-ignore-sigterm-in-some-setups)
- [121: What is the zombie process problem in containers?](#121-what-is-the-zombie-process-problem-in-containers)
- [122: What is the difference between a readiness check and a liveness check?](#122-what-is-the-difference-between-a-readiness-check-and-a-liveness-check)
- [123: Why should logs go to stdout and stderr in a container?](#123-why-should-logs-go-to-stdout-and-stderr-in-a-container)
- [124: What is a good way to handle config that differs between environments?](#124-what-is-a-good-way-to-handle-config-that-differs-between-environments)
- [125: Why should a Docker entrypoint script end with exec "$@"?](#125-why-should-a-docker-entrypoint-script-end-with-exec-)
- [126: Why should you copy the lock file before the rest of the source?](#126-why-should-you-copy-the-lock-file-before-the-rest-of-the-source)
- [127: What is the difference between npm ci and npm install in a Docker build?](#127-what-is-the-difference-between-npm-ci-and-npm-install-in-a-docker-build)
- [128: What is a digest and why is it better than a tag for production?](#128-what-is-a-digest-and-why-is-it-better-than-a-tag-for-production)
- [129: What supply chain risks come with base images and npm packages?](#129-what-supply-chain-risks-come-with-base-images-and-npm-packages)
- [130: How do you debug network problems between containers?](#130-how-do-you-debug-network-problems-between-containers)
- [131: Why does a published port fail even though the container is running?](#131-why-does-a-published-port-fail-even-though-the-container-is-running)
- [132: How do you handle time zones in a container?](#132-how-do-you-handle-time-zones-in-a-container)
- [133: How do you add a custom CA certificate for a corporate proxy in a Node container?](#133-how-do-you-add-a-custom-ca-certificate-for-a-corporate-proxy-in-a-node-container)
- [134: Why is a Docker socket mount the wrong way to run tests that build images?](#134-why-is-a-docker-socket-mount-the-wrong-way-to-run-tests-that-build-images)
- [135: How do Compose one-off tasks and profiles work together?](#135-how-do-compose-one-off-tasks-and-profiles-work-together)
- [136: What is the difference between docker compose down and docker compose down -v for data?](#136-what-is-the-difference-between-docker-compose-down-and-docker-compose-down--v-for-data)
- [137: How does a named volume get its first contents?](#137-how-does-a-named-volume-get-its-first-contents)
- [138: Why do file ownership issues appear with named volumes?](#138-why-do-file-ownership-issues-appear-with-named-volumes)
- [139: How does .dockerignore affect secrets and build speed?](#139-how-does-dockerignore-affect-secrets-and-build-speed)
- [140: What is a monorepo problem with Docker builds?](#140-what-is-a-monorepo-problem-with-docker-builds)
- [141: How do you rebuild only what changed in a Compose stack?](#141-how-do-you-rebuild-only-what-changed-in-a-compose-stack)
- [142: How do you debug a slow Docker build?](#142-how-do-you-debug-a-slow-docker-build)
- [143: What does docker compose up --watch do differently from docker compose up?](#143-what-does-docker-compose-up---watch-do-differently-from-docker-compose-up)
- [144: What is the best way to share a dev environment across a team?](#144-what-is-the-best-way-to-share-a-dev-environment-across-a-team)
- [145: How do you measure the cold start time of a Node container?](#145-how-do-you-measure-the-cold-start-time-of-a-node-container)
- [146: How do you handle Node native addon builds in a multi-stage build?](#146-how-do-you-handle-node-native-addon-builds-in-a-multi-stage-build)
- [147: Why does a bind mount sometimes overwrite a file baked into the image?](#147-why-does-a-bind-mount-sometimes-overwrite-a-file-baked-into-the-image)
- [148: What should you check when a container works on one laptop but not on a CI runner?](#148-what-should-you-check-when-a-container-works-on-one-laptop-but-not-on-a-ci-runner)
- [149: How do you find out why an image grew from 200 MB to over 1 GB?](#149-how-do-you-find-out-why-an-image-grew-from-200-mb-to-over-1-gb)
- [150: How do you design a Docker setup for a team that needs fast local dev and small production images?](#150-how-do-you-design-a-docker-setup-for-a-team-that-needs-fast-local-dev-and-small-production-images)

---

# Easy Questions (1-50)

## 1: What is Docker and why do developers use it?

Docker is a tool that packages an application and everything it needs (runtime, libraries, system tools) into a container. Developers use it so the app runs the same way on every laptop, in CI and in production. It also removes the "works on my machine" problem, because the team shares one definition of the environment.

## 2: What is the difference between a container and a virtual machine?

A virtual machine runs a full guest operating system on top of a hypervisor. A container shares the host kernel and only isolates processes, files and network with Linux namespaces and cgroups. Containers start in well under a second and use much less memory, but they can only run what the host kernel supports.

## 3: What is the difference between an image and a container?

An image is a read-only template made of layers. A container is a running (or stopped) instance of an image, with its own writable layer on top. You can start many containers from one image, and deleting a container does not delete the image.

## 4: What is a Dockerfile?

A Dockerfile is a text file with instructions that tell Docker how to build an image. Each instruction (such as `FROM`, `COPY` or `RUN`) usually creates a new layer. You build an image from it with `docker build`.

```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
CMD ["node", "server.js"]
```

## 5: What does the FROM instruction do?

`FROM` sets the base image that your image starts from, such as `node:24-alpine`. Every Dockerfile must start with a `FROM` line (ARG lines can come before it). Choosing the base image has a big effect on image size, security updates and which system libraries you get.

## 6: What is the difference between RUN, CMD and ENTRYPOINT?

`RUN` runs a command while the image is being built, and its result is saved in a layer. `CMD` sets the default command the container runs when it starts. `ENTRYPOINT` sets the fixed program that runs at start, and `CMD` then becomes the default arguments for it. You can override `CMD` at `docker run` time more easily than `ENTRYPOINT`.

## 7: What is the difference between the exec form and the shell form of CMD?

The exec form is a JSON array, such as `CMD ["node", "server.js"]`. Docker runs the program directly, so it becomes PID 1 and gets signals like SIGTERM. The shell form, such as `CMD node server.js`, wraps the command in `/bin/sh -c`, so the shell is PID 1 and may not pass signals on to Node. Use the exec form for apps.

## 8: What does WORKDIR do?

`WORKDIR` sets the working directory for the following `RUN`, `CMD`, `COPY` and `ADD` instructions. If the directory does not exist, Docker creates it. Using `WORKDIR /app` is cleaner than writing `cd /app` in every `RUN` line, because each `RUN` starts a fresh shell.

## 9: What is the difference between COPY and ADD?

`COPY` copies files and folders from the build context into the image. `ADD` does the same, but it can also fetch remote URLs and extract local tar archives. Most teams use `COPY` because it does exactly one thing and is easier to read.

## 10: Does EXPOSE publish a port to the host?

No. `EXPOSE 3000` only documents which port the app listens on, and it is metadata. To reach the port from your machine you must publish it with `-p` in `docker run` or with `ports` in Compose.

## 11: How do you build an image?

Run `docker build -t my-app:dev .` from the folder that has the Dockerfile. The `-t` flag gives the image a name and tag, and the final `.` is the build context, which is the set of files Docker can send to the builder. Use `-f path/to/Dockerfile` if the file has a different name or location.

## 12: How do you run a container and reach it from the browser?

Run `docker run -p 3000:3000 my-app:dev`. The first number is the port on your machine, and the second is the port inside the container. Then open `http://localhost:3000`. Without `-p`, the app runs but nothing outside the container can reach it.

## 13: What do the -d, --rm and --name flags do in docker run?

`-d` runs the container in the background (detached). `--rm` deletes the container automatically when it stops, which keeps your machine clean during development. `--name web` gives the container a fixed name, so you can use `docker logs web` instead of an ID.

## 14: What is the difference between docker ps and docker ps -a?

`docker ps` lists only running containers. `docker ps -a` lists all containers, including stopped and exited ones. Stopped containers still take up disk space until you remove them with `docker rm`.

## 15: What is the difference between docker stop and docker kill?

`docker stop` sends SIGTERM to the main process, waits for a grace period (10 seconds by default), and then sends SIGKILL if the process is still running. This gives the app time to close connections. `docker kill` sends the signal you choose (SIGKILL by default) right away, so it does not give the app a chance to clean up.

## 16: How do you see the logs of a container?

Run `docker logs <name>` to see the output, and add `-f` to follow it live. Docker captures anything the app writes to stdout and stderr. Logging to stdout and stderr, not to files inside the container, is the normal pattern for Docker apps.

## 17: How do you open a shell inside a running container?

Run `docker exec -it <name> sh`. The `-i` flag keeps stdin open and `-t` allocates a terminal. Alpine images usually have `sh` but not `bash`, so use `sh` there. The command only works while the container is running.

## 18: What is a .dockerignore file for?

A `.dockerignore` file lists files and folders that should not be sent to the build context. Typical entries are `node_modules`, `.git`, `.env` and build output. This makes builds faster, keeps secrets out of the image, and prevents your local `node_modules` from overwriting the ones installed in the image.

```text
node_modules
.git
.env
npm-debug.log
dist
```

## 19: Why does the order of instructions in a Dockerfile matter?

Docker reuses a cached layer only if the instruction and everything before it have not changed. Put instructions that change rarely (such as installing dependencies) before instructions that change often (such as copying source code). For Node apps, copy `package.json` and the lock file first, run `npm ci`, and only then copy the rest of the code.

## 20: What is a registry, and how do docker pull and docker push fit in?

A registry is a server that stores images. Docker Hub is the default public registry, and GitHub Container Registry, Amazon ECR and Google Artifact Registry are common alternatives. `docker pull` downloads an image from a registry, and `docker push` uploads one. You need `docker login` first when the registry is private.

## 21: Is the latest tag a safe version to use?

No. `latest` is just a tag name that someone has to move by hand, so it can point to a different image tomorrow. For reproducible local setups, use a specific tag such as `node:24-alpine`. For strict control, pin a digest like `node:24-alpine@sha256:...`.

## 22: What does docker compose up do?

`docker compose up` reads the Compose file, creates the network and volumes it needs, builds images if they are missing, and starts all services. Add `-d` to run them in the background, and use `docker compose down` to stop and remove the containers and network again.

## 23: What file name does Docker Compose use?

Current Compose reads `compose.yaml` by default. The older names `docker-compose.yml` and `docker-compose.yaml` still work. The file follows the Compose Specification, and the `version:` key at the top is no longer needed.

## 24: How do you pass environment variables to a container?

You can set them one by one with `-e NAME=value` in `docker run`, or load a whole file with `--env-file .env`. In Compose, use the `environment:` key for values written in the file, or `env_file:` to load a file. Environment variables set this way are visible to anyone who can run `docker inspect`, so do not put real secrets in them for shared machines.

## 25: What is the difference between a named volume, a bind mount and a tmpfs mount?

A named volume is storage managed by Docker and it survives container removal, which suits databases. A bind mount maps a folder from your machine into the container, which suits source code during development. A tmpfs mount keeps data only in memory and is lost when the container stops.

## 26: What happens to data written inside a container when it is removed?

Files written to the container's writable layer are deleted together with the container. The image itself is not changed. If data must survive, store it in a named volume or a bind mount.

## 27: What is the difference between node:24, node:24-slim and node:24-alpine?

`node:24` is based on a full Debian image and is the largest and easiest to debug. `node:24-slim` is a smaller Debian image without most extra packages. `node:24-alpine` is based on Alpine Linux, which is the smallest, but it uses the musl C library, which can cause problems with some native npm packages.

## 28: What does the ENV instruction do?

`ENV` sets an environment variable that is saved in the image and is available to all later instructions and to the running container. Use it for non-secret defaults, such as `ENV NODE_ENV=production`. Anyone who pulls the image can read ENV values with `docker image inspect`.

## 29: What is the difference between ARG and ENV?

`ARG` defines a variable that exists only during the build, for example `ARG NODE_VERSION=24`. `ENV` defines a variable that stays in the image and the running container. Build arguments are visible in `docker history`, so never pass secrets as `ARG`.

## 30: How do you list and remove images?

Use `docker images` (or `docker image ls`) to list them and `docker image rm <image>` to delete one. `docker image prune` removes dangling images that have no tag, and `docker system df` shows how much disk space Docker uses in total.

## 31: What is the default network mode for containers?

When you do not specify a network, containers join the default `bridge` network. Containers on the default bridge can reach each other by IP address but not by name. Compose creates its own user-defined network for each project, and on that network services can reach each other by service name.

## 32: How does Compose name services for DNS?

Each service in a Compose file becomes a hostname on the project network. If your app connects to a database service named `db`, its connection string uses `db` as the host, for example `postgres://db:5432`. Using `localhost` in that case would point at the app container itself.

## 33: What is the purpose of a restart policy?

A restart policy tells Docker to start a container again when it exits or when the Docker daemon restarts. In Compose you write `restart: unless-stopped`, which restarts the service unless you stopped it yourself. For local development many people leave it off, because a crash loop can hide errors.

## 34: How do you see which services in a Compose project are running?

Run `docker compose ps`. It shows each service, its status, the exit code if it stopped, and the published ports. Add `docker compose ps -a` to include stopped one-off containers.

## 35: How do you see the volumes Docker knows about?

Use `docker volume ls` to list volumes and `docker volume inspect <name>` to see where the data lives on the host and which containers use it. `docker volume rm` deletes one, and `docker compose down -v` removes the named volumes of a Compose project.

## 36: What is a Docker build context?

The build context is the folder (and its contents) sent to the Docker builder when you run `docker build`. The `COPY` and `ADD` instructions can only use files inside that context. A large context slows builds, which is why `.dockerignore` matters.

## 37: What is the purpose of a HEALTHCHECK instruction?

`HEALTHCHECK` tells Docker how to test whether the app is working, for example by requesting a URL. Docker then marks the container as healthy, unhealthy or starting. Compose can wait for a healthy status before starting other services.

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --retries=3 \
  CMD node -e "fetch('http://localhost:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
```

## 38: Why should you avoid running npm install in a Dockerfile?

`npm install` can change the versions in your lock file and gives different results over time. `npm ci` installs exactly what the lock file says, deletes an existing `node_modules` first, and fails if `package.json` and the lock file do not match. That makes builds repeatable.

## 39: What does docker inspect show?

`docker inspect <name>` prints a JSON document with the image, environment variables, mounts, network settings, IP address and state of a container or image. You can filter the output with `--format`, for example `docker inspect -f '{{.State.Status}}' web`.

## 40: Why do Docker users say to keep one process per container?

Each container has one main process, and when it exits the container stops. Running several unrelated programs in one container makes logging, restarts and scaling harder. For a Node app, run the app in one container and the database, cache or queue in their own containers.

## 41: What is the Docker daemon?

The Docker daemon (`dockerd`) is the background service that builds images, runs containers and manages networks and volumes. The `docker` command is a client that sends requests to the daemon through a socket. On Docker Desktop, the daemon runs inside a small Linux virtual machine.

## 42: What does the .env file do in a Compose project?

Compose reads a `.env` file in the project folder to fill in variables such as `${PORT:-3000}` inside `compose.yaml`. This is different from `env_file:`, which passes the variables into the container. Use `docker compose config` to see the final values after interpolation.

## 43: What is the difference between stopping and removing a container?

Stopping keeps the container and its writable layer, so you can start it again with `docker start`. Removing with `docker rm` deletes the container and that layer. Volumes are not deleted by `docker rm` unless you add `-v`.

## 44: Why is a container's writable layer a poor place for database files?

The writable layer is tied to one container, and it is deleted when the container is removed. It is also slower than volumes on some systems and harder to back up. Use a named volume for database data so it survives `docker compose down`.

## 45: What is the benefit of running docker compose logs for several services?

`docker compose logs` shows the output of every service in one stream, with each line prefixed by the service name. This makes it easy to see the request in the web service and the error in the database service at the same time. Add `-f` to follow and `--tail 100` to limit history.

## 46: How do you stop all containers of one Compose project?

Run `docker compose stop` to stop them but keep the containers, or `docker compose down` to stop and remove the containers and the project network. Add `--remove-orphans` to clean up containers from services that were removed from the file.

## 47: What is the purpose of the -p flag in docker compose?

`-p` (or `--project-name`) sets the project name. Compose uses the project name as a prefix for container, network and volume names, so two projects with different names can run side by side. By default the name is the folder name.

## 48: Why do Dockerfiles often set WORKDIR to /app?

`/app` is a common convention that keeps the app files in one clear place, away from system folders. It is not required. The important part is that the path is the same in the Dockerfile, the Compose volume settings and any scripts that refer to it.

## 49: What does docker run -it do?

`-i` keeps standard input open and `-t` allocates a pseudo-terminal. Together they give you an interactive session, for example `docker run -it --rm node:24-alpine sh`. Use it for trying commands in an image, not for long-running services.

## 50: What are the main benefits of Docker for a developer's local setup?

Docker lets you run databases, caches and the app itself with pinned versions, without installing them on your machine. A new team member can start the whole stack with one command. It also makes it easier to match production, because the same image can run locally, in CI and in the cloud.

# Moderate Questions (51-100)

## 51: What is a multi-stage build and why use one?

A multi-stage build uses more than one `FROM` line in the same Dockerfile. Each stage can install build tools, compile code and run tests, and the last stage copies only the results it needs. The final image does not include the compilers, dev dependencies or source files from earlier stages, so it is smaller and has a smaller attack surface.

```dockerfile
FROM node:24-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:24-alpine AS run
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
CMD ["node", "dist/server.js"]
```

## 52: What does COPY --from do?

`COPY --from=<stage>` copies files from an earlier build stage (or from another image) into the current stage. You can give a stage a name with `AS` and refer to that name, or use its index number. Only the copied files end up in the final image.

## 53: How do you build only one stage of a multi-stage Dockerfile?

Use `--target` with the stage name, for example `docker build --target dev -t my-app:dev .`. Docker stops at that stage and ignores the later ones. This is useful when one Dockerfile has a `dev` stage with tools and hot reload, and a `prod` stage for deployment.

## 54: How do you speed up npm installs in a Dockerfile?

Use a BuildKit cache mount so the npm cache survives between builds, even when the `RUN` line changes.

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
```

If the container runs as the `node` user, the cache path is `/home/node/.npm` instead. The cache is not stored in the image, so the final image stays small.

## 55: Why run npm prune or npm ci --omit=dev in the final stage?

Dev dependencies such as test runners, linters and bundlers are not needed to run the app. Installing with `npm ci --omit=dev` in the final stage keeps them out of the image. The `--production` flag still works but is deprecated in favor of `--omit=dev`.

## 56: What does the develop section in a Compose file do?

The `develop` key holds settings that only matter during development, and the main one is `watch`. Each rule watches a path on your machine and takes an action when a file changes. Watch rules work with `docker compose watch` and with `docker compose up --watch`.

## 57: What are the three actions of Compose watch?

`sync` copies changed files into the running container and does nothing else, which suits code that the app reloads on its own. `sync+restart` copies the file and then restarts the service, which suits config files. `rebuild` builds a new image and replaces the container, which you need when dependencies change in `package.json`.

```yaml
services:
  web:
    build:
      context: .
      target: dev
    ports:
      - "3000:3000"
    develop:
      watch:
        - action: sync
          path: ./src
          target: /app/src
        - action: sync+restart
          path: ./config
          target: /app/config
        - action: rebuild
          path: ./package.json
```

## 58: Why does node_modules sometimes disappear or break when you bind mount the project folder?

A bind mount of the whole project replaces the folder in the container with your host folder. If the host has no `node_modules` (or has one built for macOS while the container is Linux), the app breaks. A common fix is to put an anonymous volume on `/app/node_modules` so the container keeps its own copy.

```yaml
services:
  web:
    build: .
    volumes:
      - ./:/app
      - /app/node_modules
```

## 59: What is a file permission problem with bind mounts on Linux?

On Linux, file ownership uses numeric user IDs, and the container uses the same IDs as the host. If the container runs as `node` (UID 1000) and the host files belong to another user, the app gets `EACCES` errors when it writes files. Fix it by matching the UID, by running the container with `user:` set to your host UID and GID, or by fixing ownership of the files.

## 60: How do you keep database data between docker compose down and up?

Store the data in a named volume and do not use `-v` when stopping. Compose keeps named volumes unless you run `docker compose down -v`, which deletes them.

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: dev-only-password
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

## 61: What does depends_on with condition service_healthy do?

It makes Compose start a service only after another service reports a healthy status. Without it, the web service may start before the database accepts connections and crash on startup. The dependency service needs its own `healthcheck`.

```yaml
services:
  web:
    build: .
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: dev-only-password
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 10
```

## 62: Why does depends_on alone not guarantee that a database is ready?

`depends_on` without a condition only waits for the other container to start, not for the process inside it to accept connections. The database may need several seconds to initialize. Use a healthcheck, or make the app retry its connection on startup.

## 63: How does a container reach a service running on your host machine?

On Docker Desktop for macOS and Windows, use the hostname `host.docker.internal`. On Linux, add an entry that maps it to the host gateway, because the name is not set by default.

```yaml
services:
  web:
    build: .
    extra_hosts:
      - "host.docker.internal:host-gateway"
```

## 64: Why does localhost inside a container not reach another container?

Inside a container, `localhost` (127.0.0.1) means that container only. To reach another service, use its Compose service name (for example `db` or `redis`) and its container port, not its published host port. The published port is only for traffic from your machine.

## 65: What is the difference between expose and ports in Compose?

`expose` only makes a port available to other containers on the same network, and it does not publish it to the host. `ports` publishes the port to the host, so you can open it from your browser. Services that talk only to each other usually need `expose` or nothing at all.

## 66: Why should you bind published ports to 127.0.0.1?

By default `"3000:3000"` listens on all network interfaces, so other devices on your Wi-Fi can reach the app. Writing `"127.0.0.1:3000:3000"` limits access to your own machine. This matters for development servers that have weak or no authentication, such as a database with a default password.

## 67: How do custom networks help in Compose?

Each Compose project gets its own network by default, so unrelated projects cannot reach each other. You can also define extra networks, for example one for the database and one for the web app, and attach only the services that need each one. This limits which containers can talk to the database.

## 68: How does Docker DNS work for containers on a user-defined network?

Docker runs an embedded DNS server on user-defined networks, at address 127.0.0.11 inside the container. It resolves service names and container names to the right IP addresses. The default bridge network does not do this, which is one reason to avoid it in Compose.

## 69: What is the difference between docker compose exec and docker compose run?

`docker compose exec <service> <command>` runs a command inside a container that is already running. `docker compose run --rm <service> <command>` starts a new container for that service, runs the command and then exits. Use `run` for one-off tasks such as migrations or tests, and `exec` for debugging a live service.

## 70: How do you debug a container that exits right after it starts?

Check the logs with `docker logs <name>` and the exit code in `docker ps -a`. Then start the same image with a shell instead of the normal command, using `docker run -it --rm --entrypoint sh my-app:dev`, and run the start command by hand to see the error. You can also override the command in Compose with `command: sleep infinity` for a while.

## 71: What do exit codes 1, 137 and 143 usually mean?

Exit code 1 is a general application error. Code 137 means the process was killed with SIGKILL (128 + 9), which often means the container ran out of memory and was killed by the kernel. Code 143 means SIGTERM (128 + 15), which is a normal stop request from `docker stop`.

## 72: What does docker compose config do?

It prints the final Compose file after it merges override files, applies environment variables and resolves paths. Use it to check what Compose will actually run. It is also a quick way to catch YAML errors and wrong indentation before you start the stack.

## 73: How do you debug a Node.js app running inside a container?

Start Node with the inspector and bind it to all interfaces inside the container, then publish the inspector port to your own machine only. Your editor can attach to `localhost:9229`.

```yaml
services:
  web:
    build: .
    command: node --inspect=0.0.0.0:9229 server.js
    ports:
      - "127.0.0.1:3000:3000"
      - "127.0.0.1:9229:9229"
```

Binding the inspector to `0.0.0.0` inside the container is needed so Docker can forward the port, but the host side stays local because of `127.0.0.1`.

## 74: How do you get hot reload for a Node app in a container?

Use a file watcher inside the container, such as `node --watch server.js` in recent Node versions, or a tool like nodemon. Make sure the source folder is synced into the container, either with a bind mount or with `docker compose watch`. The watcher then restarts the process when a file changes.

## 75: Why do file watchers miss changes on Docker Desktop for macOS or Windows?

Events from the host file system do not always reach the Linux VM that runs containers, so some watchers only see changes when they poll. You can switch on polling with environment variables such as `CHOKIDAR_USEPOLLING=true` (used by many tools built on chokidar) or `WATCHPACK_POLLING=true` (for webpack). Polling uses more CPU, so enable it only when needed.

## 76: Why does a Node process in Docker ignore SIGTERM sometimes?

If the command is in shell form, `/bin/sh` is PID 1 and it may not forward the signal to Node. If you start Node through `npm start`, npm can also swallow signals. Use the exec form and start Node directly, for example `CMD ["node", "server.js"]`.

## 77: How do you handle graceful shutdown in a Node app in Docker?

Listen for SIGTERM, stop accepting new connections, finish current requests, close database pools and then exit. Docker waits for the stop timeout before it sends SIGKILL, so finish well within that time.

```js
const server = app.listen(3000);

function shutdown() {
  server.close(() => {
    process.exit(0);
  });
  setTimeout(() => process.exit(1), 9000).unref();
}

process.on("SIGTERM", shutdown);
process.on("SIGINT", shutdown);
```

## 78: What does init: true do in Compose?

It runs a small init process (tini) as PID 1 in the container. The init process forwards signals to your app and reaps zombie child processes. It helps when your app starts child processes, or when you see slow or ignored stops.

```yaml
services:
  web:
    build: .
    init: true
    stop_grace_period: 15s
```

## 79: What is the difference between env_file and environment in Compose?

`env_file` loads variables from one or more files into the container. `environment` sets them inline in the Compose file. Inline values override values from `env_file` when both set the same name. Neither one changes the `${...}` interpolation in the Compose file itself, which reads the `.env` file.

## 80: How do you keep secrets out of an image during build?

Do not put secrets in `ENV`, `ARG` or `COPY`, because they stay in the image history. With BuildKit, mount the secret only for one `RUN` instruction. The secret is not written into a layer.

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

Build it with `docker build --secret id=npmrc,src=$HOME/.npmrc -t my-app .`. If the build runs as the `node` user, use `/home/node/.npmrc` as the target instead.

## 81: How do you find out what makes an image large?

Use `docker images` to see the total size, then `docker history <image>` to see the size of each layer. Tools such as `dive` show the file contents of each layer. Common causes are a full OS image, dev dependencies, build caches, and source files that should have been excluded by `.dockerignore`.

## 82: What is the problem with native npm packages on Alpine?

Alpine uses the musl C library, while most prebuilt binaries are built for glibc. Packages with native code (such as some image processing or crypto modules) may fail to install or may need build tools. A `-slim` Debian image avoids most of these issues, at the cost of a larger image.

## 83: What is a distroless image?

A distroless image contains only the app runtime and its libraries, with no shell, package manager or other tools. It has a very small attack surface and a small size. The trade-off is that you cannot `docker exec` into it with `sh`, so debugging is harder. Many teams use a distroless image only for production.

## 84: How do you build an image for a different CPU architecture?

Use `docker buildx build --platform linux/amd64 -t my-app .` to target a specific platform. Apple Silicon Macs build `linux/arm64` by default, so an image built for a Linux x86 server must specify `linux/amd64`. For several platforms in one build, use a comma-separated list and `--push`, because a multi-platform image cannot be loaded into the local image store.

## 85: What are Compose profiles used for?

Profiles let you mark services that should start only when you ask for them. A `debug` profile might hold a database admin tool or a mail catcher. Start them with `docker compose --profile debug up`. Services without a profile always start.

```yaml
services:
  web:
    build: .
  mailpit:
    image: axllent/mailpit
    profiles: ["debug"]
```

## 86: Why should a Node container run as a non-root user?

If an attacker finds a bug in the app, a root user in the container has more power over mounted files and, in some setups, the host. The official Node images include a user named `node` with UID 1000. Add `USER node` after installing packages, and make sure the app folder is owned by that user.

```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY --chown=node:node . .
USER node
CMD ["node", "server.js"]
```

## 87: What does docker system prune remove?

It removes stopped containers, unused networks, dangling images and build cache. It does not remove named volumes unless you add `--volumes`. Pruning frees disk space, but it also means the next build starts slower because the cache is gone.

## 88: How do Compose override files work?

Compose reads `compose.yaml` and then `compose.override.yaml` from the same folder, if it exists. Values in the override file replace or extend the base values. Use the base file for things shared by all environments and the override file for local settings such as bind mounts and debug ports.

## 89: How do you use a second Compose file for a different environment?

Pass several `-f` flags, for example `docker compose -f compose.yaml -f compose.ci.yaml up`. Compose merges them in the order given, and later files win. This lets CI use a different image or environment without editing the main file.

## 90: What is the difference between a bind mount and a volume for performance on macOS?

Bind mounts from macOS go through a file sharing layer, which is slower for many small file reads and writes, such as `node_modules`. Docker Desktop uses VirtioFS by default, which is much faster than the older options. Keep dependency folders in a named volume and only bind mount the source code.

## 91: How do you run database migrations in a Compose setup?

Create a one-off service for migrations, or run `docker compose run --rm web npm run migrate` after the database is healthy. Avoid running migrations automatically in every app container at startup, because several containers might run them at the same time.

## 92: How do you test a Node app inside Docker?

Run the tests in a container that uses the same image as the app, so the environment matches. A simple way is `docker compose run --rm web npm test`. For tests that need a real database, start the database service first and point the tests at its service name.

## 93: How can integration tests start their own containers from Node?

The `testcontainers` npm package starts Docker containers from your test code and removes them when the tests finish. It needs access to the Docker daemon, usually through the Docker socket on your machine. This is a good option for tests that need a real Postgres or Redis instance.

## 94: What is the risk of mounting the Docker socket into a container?

Mounting `/var/run/docker.sock` gives the container control of the Docker daemon, which is effectively root on the host. Use it only for trusted dev tools that really need it, such as some CI agents or test helpers, and never for app containers.

## 95: How do you pass a build argument for the Node version?

Declare an `ARG` before `FROM` for the version and use it in the image name. Then pass the value with `--build-arg`. This keeps the Node version in one place and lets CI test several versions with the same Dockerfile.

```dockerfile
ARG NODE_VERSION=24
FROM node:${NODE_VERSION}-alpine
WORKDIR /app
```

Build a different version with `docker build --build-arg NODE_VERSION=22 -t my-app:node22 .`.

## 96: Why can a Node app work on your laptop and fail in the image?

Common causes are a `node_modules` folder copied from the host, a different OS or CPU architecture, missing files excluded by `.dockerignore`, or a lock file that was not committed. Build the image with `npm ci` from the lock file and run the same commands you run in CI, so the image and the laptop start from the same state.

## 97: How do you copy a file out of a container?

Use `docker cp <name>:/app/logs/error.log ./error.log`. It works on stopped containers as well as running ones. For files you need often, a bind mount or a volume is easier than copying each time.

## 98: What does the --memory flag do in docker run?

`--memory 512m` sets a hard memory limit for the container. If the process goes over the limit, the kernel kills it, usually with exit code 137. Compose uses `deploy.resources.limits` or `mem_limit` for the same purpose. Set limits in development when you want to catch memory problems early.

## 99: Why does a container need a healthcheck if the process is running?

A running process can still be stuck, for example when it is out of connections or waiting on a lock. A healthcheck asks the app whether it can serve requests. Docker uses the result to show the status and, in Compose, to decide when dependent services can start.

## 100: How do you take a quick look at what is running inside a container?

Use `docker top <name>` to see the processes, `docker stats` for live CPU and memory use, `docker inspect` for the configuration, and `docker exec -it <name> sh` for files and network tools. Add `docker events` to watch what Docker is doing while you reproduce a problem.

# Advanced Questions (101-150)

## 101: How does a container get isolation without a VM?

The Linux kernel provides namespaces, which give each container its own view of process IDs, mount points, network interfaces, hostnames and users. Control groups (cgroups) limit how much CPU, memory and I/O the container can use. Docker combines these with capabilities and seccomp filters to restrict what the process can do.

## 102: How does the image file system work with layers?

Each image layer is a set of file changes stored once on disk. When a container starts, the runtime stacks the layers as read-only lower directories and adds one writable upper directory on top. This is the copy-on-write model of OverlayFS. Writing to a file that exists in a lower layer copies it up first, which is why changing a big file in an early layer is costly.

## 103: What is BuildKit and why does it matter for developers?

BuildKit is the build engine behind `docker build` and `docker buildx build`. It runs build steps as a graph, not in strict order, skips unused stages, and supports cache mounts, secret mounts and SSH mounts. It also has better output and remote cache support. It has been the default builder since Docker 23.

## 104: What exactly invalidates a COPY layer cache?

For `COPY` and `ADD`, Docker checks the content and metadata of the files being copied. If a file changes, the layer and every layer after it are rebuilt. A change to a file that is copied but not used (such as a README) still invalidates the layer, so copy only what the step needs.

## 105: What is a registry cache and when do you use it?

A registry cache stores the build cache in an image registry, so other machines and CI runners can reuse layers. You enable it with `--cache-to` and `--cache-from` in buildx, using `type=registry`. It helps when a fresh CI machine would otherwise rebuild everything from scratch.

```bash
docker buildx build \
  --cache-from type=registry,ref=registry.example.com/my-app:buildcache \
  --cache-to type=registry,ref=registry.example.com/my-app:buildcache,mode=max \
  -t registry.example.com/my-app:latest --push .
```

## 106: Why can build history expose secrets?

Every layer stores the commands that created it, and `ARG` values are part of the build history. Anyone with the image can run `docker history --no-trunc` and read a token that was passed as a build argument. Even if a later instruction deletes the file, the earlier layer still holds it. This is why secrets must use BuildKit secret mounts.

## 107: How do you make Docker builds more reproducible?

Pin the base image by digest, use a lock file and `npm ci`, pin system packages where it makes sense, and avoid network calls that return different data over time. Also keep the build context clean with `.dockerignore`. The same inputs should give the same image digest in most cases, though timestamps in layers can still change it.

## 108: What is rootless Docker?

Rootless mode runs the Docker daemon and containers under a normal user account, using user namespaces. A bug in the runtime then gives an attacker the rights of that user, not root on the host. It has some limits, such as fewer supported network modes and no low ports without extra settings.

## 109: How do you make a container's root file system read-only?

Start it with `read_only: true` in Compose (or `--read-only` in `docker run`), and add `tmpfs` mounts for the folders the app must write to, such as `/tmp`. This blocks attackers from changing the app's files, and it forces you to be explicit about where state goes.

```yaml
services:
  web:
    build: .
    read_only: true
    tmpfs:
      - /tmp
```

## 110: What do cap_drop and security_opt do?

Linux capabilities split root's power into smaller parts. `cap_drop: [ALL]` removes all of them, and you can add back only the ones the app needs. `security_opt: ["no-new-privileges:true"]` stops processes from gaining more privileges through setuid binaries. Together they reduce what a compromised process can do.

## 111: How do you check an image for known vulnerabilities?

Use a scanner such as `docker scout cves <image>` or the open source Trivy (`trivy image <image>`). Scan the image you will deploy, not only the base image, because your npm packages add risk too. Fix by updating the base image and the dependencies, and rebuild regularly because new CVEs appear over time.

## 112: How do you keep Node images up to date without breaking builds?

Use a major version tag like `node:24-alpine` so you get security patches within that major line. Let a tool such as Renovate or Dependabot open pull requests when the tag or digest changes. Run tests in CI against the new image before merging.

## 113: How do multi-platform builds work under the hood?

Buildx can run a builder with QEMU emulation so that a build for `linux/arm64` can run on an `amd64` machine, or the reverse. Emulated `RUN` steps are slow, especially for native compilation. For large projects, use separate native builders for each architecture and combine the results into one manifest.

## 114: How do you structure one Dockerfile for both dev and production?

Use named stages such as `base`, `deps`, `dev` and `prod`. The `dev` stage installs all dependencies and runs a watcher, while the `prod` stage copies only what it needs and runs as a non-root user. Use `build.target` in Compose so local development picks `dev` and CI picks `prod`.

```dockerfile
FROM node:24-alpine AS base
WORKDIR /app
COPY package*.json ./

FROM base AS dev
RUN npm ci
COPY . .
CMD ["node", "--watch", "server.js"]

FROM base AS prod
RUN npm ci --omit=dev
COPY . .
USER node
CMD ["node", "server.js"]
```

## 115: Why is node_modules slow on bind mounts, and what is the fix?

Each `require` or `import` reads many small files, and every read crosses the host file sharing layer. Dependencies are the worst case because they contain thousands of small files. Keep `node_modules` in a named volume or an anonymous volume, so reads stay inside the Linux VM, and bind mount only the source code.

## 116: What is the inotify limit problem on Linux?

File watchers use inotify, which has a per-user limit on watches (`fs.inotify.max_user_watches`). Large Node projects with many files can exhaust it, and the watcher then fails silently or throws `ENOSPC`. Raise the limit on the host with `sysctl`, or reduce the number of watched folders.

## 117: Why does the Node heap sometimes fail inside a container with a memory limit?

Recent Node versions read the cgroup memory limit and set the default heap size from it, so they usually adapt. Problems come from setting a limit that is too low for the app or from native memory use, which the heap limit does not control. Watch the container's total memory with `docker stats` and set `--max-old-space-size` only when you have measured the need.

## 118: How does libuv thread pool size affect containers?

Node uses a thread pool (default 4 threads) for file system work, DNS lookups and some crypto operations. Setting `UV_THREADPOOL_SIZE` higher can help I/O-heavy apps, but more threads also use more memory and CPU. Measure before changing it, and do not assume the container's CPU count is the right number.

## 119: How does Docker DNS resolve names, and why do lookups sometimes fail?

Containers on user-defined networks send DNS queries to Docker's embedded resolver, which answers service names and forwards other queries to the host's DNS servers. Lookups can fail if the host has VPN or split-DNS settings that the resolver does not inherit. Check `/etc/resolv.conf` inside the container and test with `nslookup` or `getent hosts`.

## 120: Why does an npm start script ignore SIGTERM in some setups?

`npm` runs your script as a child process, and in older versions it did not forward signals. Newer npm versions behave better, but the safe pattern is still to run `node` directly as the container command. That way Node is PID 1 (or a child of tini) and gets the signal.

## 121: What is the zombie process problem in containers?

When a child process exits, the kernel keeps a small entry until its parent calls `wait`. If the parent is the app and it never waits, zombies pile up. PID 1 in a container is special, because it must reap orphaned children. An init process such as tini (`init: true` in Compose or `docker run --init`) handles this.

## 122: What is the difference between a readiness check and a liveness check?

A liveness check asks whether the process is stuck and should be restarted. A readiness check asks whether the app can take traffic right now, for example after warm-up or when a dependency is down. Docker's single `HEALTHCHECK` covers one of these. Kubernetes and some load balancers use both, which is why one health endpoint is often not enough.

## 123: Why should logs go to stdout and stderr in a container?

Docker and the log drivers collect stdout and stderr from the main process. If the app writes to files inside the container, the logs disappear when the container is removed, and they fill the writable layer. Use a structured logger that writes to stdout, and let Docker or the platform ship the logs.

## 124: What is a good way to handle config that differs between environments?

Follow the twelve-factor pattern: keep the image the same across environments and pass config through environment variables or mounted files at runtime. This means you build once, test the same image in CI and deploy the same image to production. Do not bake environment-specific config into the image.

## 125: Why should a Docker entrypoint script end with exec "$@"?

An entrypoint script often does setup work, such as waiting for a database or running migrations, and then starts the main command. Using `exec "$@"` replaces the shell with that command, so the app becomes PID 1 and receives signals. Without `exec`, the shell stays as PID 1 and the app may not stop cleanly.

```sh
#!/bin/sh
set -e
# setup work here
exec "$@"
```

## 126: Why should you copy the lock file before the rest of the source?

The `npm ci` layer depends only on `package.json` and the lock file. If you copy them first, Docker reuses the cached dependency layer when only source files change. Copying the whole project first would reinstall all packages on every code change.

## 127: What is the difference between npm ci and npm install in a Docker build?

`npm ci` uses the lock file exactly, removes `node_modules` first and fails if the lock file is out of date. `npm install` may update the lock file and install newer versions allowed by the ranges in `package.json`. In a build, `npm ci` gives a repeatable result, which is what you want.

## 128: What is a digest and why is it better than a tag for production?

A digest is a SHA-256 hash of the image manifest. A tag can be moved to a different image, but a digest always refers to the same content. Pinning the digest protects you from silent base image changes, and tools like Renovate can update the digest through pull requests.

## 129: What supply chain risks come with base images and npm packages?

A base image or npm package can contain malicious code or a vulnerable dependency. Use official or verified base images, pin digests, run `npm audit` or a scanner in CI, and use `npm ci` with lock files. Limit install scripts with `--ignore-scripts` when you can, and verify that the scripts you do run are expected.

## 130: How do you debug network problems between containers?

Start with `docker network inspect <network>` to see which containers are attached and their IP addresses. Then run `docker compose exec web sh` and test the connection with `getent hosts db` and `nc -zv db 5432` (if `nc` exists in the image). Check that both services are on the same network and that the app uses the service name, not `localhost`.

## 131: Why does a published port fail even though the container is running?

The app may listen on `127.0.0.1` inside the container, so Docker cannot forward traffic to it. Change the app to listen on `0.0.0.0` (or `::`). Also check that another process on your host does not already use the same host port.

```js
app.listen(3000, "0.0.0.0", () => {
  console.log("listening on port 3000");
});
```

## 132: How do you handle time zones in a container?

Containers use UTC by default, unless you set `TZ` or mount `/etc/localtime`. Node reads the `TZ` variable for local date functions on Linux. Set `TZ=Europe/Berlin` (or your zone) in Compose if the app depends on local time, and prefer storing dates in UTC in the database anyway.

## 133: How do you add a custom CA certificate for a corporate proxy in a Node container?

Set `NODE_EXTRA_CA_CERTS` to a file that contains the extra certificate, and copy the file into the image or mount it. Node then trusts that certificate in addition to its built-in list. Do not disable TLS verification with `NODE_TLS_REJECT_UNAUTHORIZED=0`, even in development.

```yaml
services:
  web:
    build: .
    environment:
      NODE_EXTRA_CA_CERTS: /certs/corp-ca.pem
    volumes:
      - ./certs:/certs:ro
```

## 134: Why is a Docker socket mount the wrong way to run tests that build images?

Mounting the socket into a test container gives it control of the host daemon, and the test can then start privileged containers. Use a separate builder with buildx, or run the build in CI on a dedicated runner. If you must use the socket, restrict it to a trusted tool and document the risk.

## 135: How do Compose one-off tasks and profiles work together?

A profile can hold a task service, such as `migrate` or `seed`, that normally does not start. You run it with `docker compose --profile tools run --rm migrate`. This keeps the normal `up` command simple while still letting the team run tools from the same file.

## 136: What is the difference between docker compose down and docker compose down -v for data?

`docker compose down` removes containers and the project network but keeps named volumes. `docker compose down -v` also deletes those volumes, so the next start creates an empty database. Use the second command only when you want a clean reset, and warn teammates before you run it on shared machines.

## 137: How does a named volume get its first contents?

When a named volume is mounted on a path that already has files in the image, Docker copies those files into the empty volume the first time. This is called copy-up. Later changes in the image do not update the volume, so an old volume can keep old files after you rebuild the image.

## 138: Why do file ownership issues appear with named volumes?

The copied files keep the ownership they had in the image, so if the image has root-owned folders and the app runs as `node`, writes fail. Fix it in the Dockerfile by creating the folder and running `chown node:node` before `USER node`. Named volumes that were already created will keep their old ownership until you remove them.

## 139: How does .dockerignore affect secrets and build speed?

Files excluded by `.dockerignore` are never sent to the builder, so they cannot be copied into an image by a broad `COPY . .`. A small context also speeds up the build because Docker does not hash and send large folders. Add `.env*`, `.git`, `node_modules`, test output and local cache folders.

## 140: What is a monorepo problem with Docker builds?

A service in a monorepo often depends on packages in other folders. The build context must include those folders, and the lock file lives at the root. Set the context to the repo root, use a `Dockerfile` per app or a shared one with a build argument, and copy the workspace `package.json` files before the source so the install layer stays cached.

## 141: How do you rebuild only what changed in a Compose stack?

Run `docker compose up --build web` to rebuild one service, or use `docker compose build web` first. Compose reuses the cache for unchanged layers, so only changed services rebuild. Use `--no-cache` only to chase a cache bug, because it makes every build slow.

## 142: How do you debug a slow Docker build?

Run `docker build --progress=plain` to see the time of each step, and look for steps that always rerun. A slow `npm ci` often means the cache mount is missing or the lock file changes often. A large context or a `COPY . .` placed too early can also invalidate many layers.

## 143: What does docker compose up --watch do differently from docker compose up?

It starts the stack like `up`, then keeps running and applies the `develop.watch` rules to your files. Sync rules copy files into containers, and rebuild rules build a new image and replace the container. Press Ctrl+C to stop watching, and the stack shuts down the same way it does with `up` in the foreground.

## 144: What is the best way to share a dev environment across a team?

Commit the Dockerfile, `compose.yaml` and a `.env.example` file, and keep real secrets out of the repository. Use one command in the README, such as `docker compose up --build`. Add a healthcheck and a seed script so new developers get a working app without manual steps.

## 145: How do you measure the cold start time of a Node container?

Use `time docker run --rm my-app node -e 0` to measure container start and Node boot, then time the real start command with a request to the health endpoint. Run each measurement several times and discard the first run, since image caching affects it. Keep the image small and avoid heavy work at import time.

## 146: How do you handle Node native addon builds in a multi-stage build?

Install the build tools (such as `python3`, `make` and `g++` on Alpine) in a build stage, run `npm ci` there, and copy the built `node_modules` into the runtime stage. The runtime image then does not include the compilers. Use the same base image in both stages, so the binary ABI matches.

## 147: Why does a bind mount sometimes overwrite a file baked into the image?

A bind mount hides whatever is in the container at that path, including files from the image. If you mount `./:/app`, the image's `/app` content is replaced by the host folder. This is useful for code, but it can remove generated files such as a built `dist` folder, so the app fails at start.

## 148: What should you check when a container works on one laptop but not on a CI runner?

Compare the image digest, the environment variables, the user ID, the CPU architecture and the file system. CI often runs as a different user, so bind-mounted files can fail with `EACCES`. Also check that CI builds from a clean context and does not rely on files that only exist on a developer machine.

## 149: How do you find out why an image grew from 200 MB to over 1 GB?

Compare `docker history` for the old and new images to find the layer that grew. Then use `dive` or `docker run --rm -it <image> sh` with `du -sh` to inspect the large folders. Common causes are a new `COPY . .` that pulls in `node_modules` or test data, a build tool left in the final stage, or a base image change.

## 150: How do you design a Docker setup for a team that needs fast local dev and small production images?

Use one Dockerfile with named stages: a shared base, a dev stage with watch and debug tools, and a prod stage that installs only production dependencies and runs as a non-root user. Use Compose with `develop.watch`, a named volume for `node_modules`, and healthchecks for dependencies. Build and scan the prod target in CI, pin base image digests, and keep secrets out of build args and image layers.
