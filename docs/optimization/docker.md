# Docker Optimization Interview Questions and Answers

_Last updated: December 7, 2026_

This file has 150 questions about making Docker images and containers faster, smaller and cheaper to run: 50 easy, 50 moderate and 50 advanced. The answers target Docker Engine 28 and newer, BuildKit (the default builder), Docker Buildx and Node.js 24 LTS images. Examples use a Node.js app unless the question is about Docker itself.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: Why does Docker image size matter?](#1-why-does-docker-image-size-matter)
- [2: What is a Docker layer?](#2-what-is-a-docker-layer)
- [3: What is a base image?](#3-what-is-a-base-image)
- [4: What is the difference between the alpine, slim and full Node.js images?](#4-what-is-the-difference-between-the-alpine-slim-and-full-nodejs-images)
- [5: What does a .dockerignore file do?](#5-what-does-a-dockerignore-file-do)
- [6: Why should you exclude node_modules in .dockerignore?](#6-why-should-you-exclude-node_modules-in-dockerignore)
- [7: What does the build context mean?](#7-what-does-the-build-context-mean)
- [8: Why does the order of lines in a Dockerfile matter for speed?](#8-why-does-the-order-of-lines-in-a-dockerfile-matter-for-speed)
- [9: Why copy package.json before the rest of the source code?](#9-why-copy-packagejson-before-the-rest-of-the-source-code)
- [10: What does npm ci do differently from npm install?](#10-what-does-npm-ci-do-differently-from-npm-install)
- [11: What does the --omit=dev flag do?](#11-what-does-the---omitdev-flag-do)
- [12: What is a multi-stage build?](#12-what-is-a-multi-stage-build)
- [13: Why combine apt-get update and apt-get install in one RUN line?](#13-why-combine-apt-get-update-and-apt-get-install-in-one-run-line)
- [14: What does docker image ls show?](#14-what-does-docker-image-ls-show)
- [15: How do you find out which layer makes an image big?](#15-how-do-you-find-out-which-layer-makes-an-image-big)
- [16: What does docker system df show?](#16-what-does-docker-system-df-show)
- [17: How do you clean up unused images and build cache?](#17-how-do-you-clean-up-unused-images-and-build-cache)
- [18: What is the Node.js image tag I should pick today?](#18-what-is-the-nodejs-image-tag-i-should-pick-today)
- [19: Why should a production image set NODE_ENV to production?](#19-why-should-a-production-image-set-node_env-to-production)
- [20: What does the WORKDIR instruction do for performance?](#20-what-does-the-workdir-instruction-do-for-performance)
- [21: Why does running as the node user matter in a container?](#21-why-does-running-as-the-node-user-matter-in-a-container)
- [22: What is the difference between the exec form and the shell form of CMD?](#22-what-is-the-difference-between-the-exec-form-and-the-shell-form-of-cmd)
- [23: How does the exec form help stop containers faster?](#23-how-does-the-exec-form-help-stop-containers-faster)
- [24: What does docker stop -t do?](#24-what-does-docker-stop--t-do)
- [25: What is the --init flag in docker run?](#25-what-is-the---init-flag-in-docker-run)
- [26: How do you limit memory for a container?](#26-how-do-you-limit-memory-for-a-container)
- [27: How do you limit CPU for a container?](#27-how-do-you-limit-cpu-for-a-container)
- [28: What does docker stats show?](#28-what-does-docker-stats-show)
- [29: What is the difference between memory limit and reserved memory?](#29-what-is-the-difference-between-memory-limit-and-reserved-memory)
- [30: Why does a Node.js app need a memory limit?](#30-why-does-a-nodejs-app-need-a-memory-limit)
- [31: What is the --max-old-space-size flag?](#31-what-is-the---max-old-space-size-flag)
- [32: How do you pass Node flags in a container?](#32-how-do-you-pass-node-flags-in-a-container)
- [33: How does the number of CPU cores affect Node.js in a container?](#33-how-does-the-number-of-cpu-cores-affect-nodejs-in-a-container)
- [34: What is the libuv thread pool size?](#34-what-is-the-libuv-thread-pool-size)
- [35: Why do containers start slowly?](#35-why-do-containers-start-slowly)
- [36: Does image size affect how fast a container starts?](#36-does-image-size-affect-how-fast-a-container-starts)
- [37: What is the difference between docker build and docker buildx build?](#37-what-is-the-difference-between-docker-build-and-docker-buildx-build)
- [38: What is BuildKit?](#38-what-is-buildkit)
- [39: How do you turn on verbose build output?](#39-how-do-you-turn-on-verbose-build-output)
- [40: What does a cache hit look like in the build output?](#40-what-does-a-cache-hit-look-like-in-the-build-output)
- [41: Why did my build ignore the cache?](#41-why-did-my-build-ignore-the-cache)
- [42: How does Docker decide if a COPY step changed?](#42-how-does-docker-decide-if-a-copy-step-changed)
- [43: What is the difference between COPY and ADD?](#43-what-is-the-difference-between-copy-and-add)
- [44: Why should you avoid putting secrets in build arguments?](#44-why-should-you-avoid-putting-secrets-in-build-arguments)
- [45: How do you keep a container image free of build tools?](#45-how-do-you-keep-a-container-image-free-of-build-tools)
- [46: What does npm prune do in a Dockerfile?](#46-what-does-npm-prune-do-in-a-dockerfile)
- [47: How do you check what files are in an image?](#47-how-do-you-check-what-files-are-in-an-image)
- [48: What is the main cause of a big Node.js image?](#48-what-is-the-main-cause-of-a-big-nodejs-image)
- [49: Should you clean the npm cache in a Docker image?](#49-should-you-clean-the-npm-cache-in-a-docker-image)
- [50: What does the EXPOSE instruction do for performance?](#50-what-does-the-expose-instruction-do-for-performance)

### Moderate Questions (51-100)

- [51: What is a BuildKit cache mount?](#51-what-is-a-buildkit-cache-mount)
- [52: How do you add an npm cache mount to a Dockerfile?](#52-how-do-you-add-an-npm-cache-mount-to-a-dockerfile)
- [53: What does the sharing option on a cache mount do?](#53-what-does-the-sharing-option-on-a-cache-mount-do)
- [54: Why do cache mounts not make the final image bigger?](#54-why-do-cache-mounts-not-make-the-final-image-bigger)
- [55: What is a bind mount in a RUN step?](#55-what-is-a-bind-mount-in-a-run-step)
- [56: How do you pass a secret to a build without saving it?](#56-how-do-you-pass-a-secret-to-a-build-without-saving-it)
- [57: What is the difference between a cache mount and a layer cache?](#57-what-is-the-difference-between-a-cache-mount-and-a-layer-cache)
- [58: When does a cache mount not help?](#58-when-does-a-cache-mount-not-help)
- [59: What does docker buildx build --cache-to do?](#59-what-does-docker-buildx-build---cache-to-do)
- [60: What does mode=max mean in a cache export?](#60-what-does-modemax-mean-in-a-cache-export)
- [61: What are the common cache export types?](#61-what-are-the-common-cache-export-types)
- [62: How does CI caching differ from local caching?](#62-how-does-ci-caching-differ-from-local-caching)
- [63: How do multi-stage builds help run stages in parallel?](#63-how-do-multi-stage-builds-help-run-stages-in-parallel)
- [64: How do you skip stages you do not need?](#64-how-do-you-skip-stages-you-do-not-need)
- [65: What is COPY --link?](#65-what-is-copy---link)
- [66: Why should base images be pinned by tag or digest?](#66-why-should-base-images-be-pinned-by-tag-or-digest)
- [67: What is a distroless image?](#67-what-is-a-distroless-image)
- [68: Does Alpine always give the smallest Node.js image?](#68-does-alpine-always-give-the-smallest-nodejs-image)
- [69: How do you build an image for both amd64 and arm64?](#69-how-do-you-build-an-image-for-both-amd64-and-arm64)
- [70: Why is a multi-platform build slow for non-native platforms?](#70-why-is-a-multi-platform-build-slow-for-non-native-platforms)
- [71: Why are bind mounts slow on macOS?](#71-why-are-bind-mounts-slow-on-macos)
- [72: How do you keep node_modules fast in a dev container with a bind mount?](#72-how-do-you-keep-node_modules-fast-in-a-dev-container-with-a-bind-mount)
- [73: What does the --memory-swap flag do?](#73-what-does-the---memory-swap-flag-do)
- [74: How does --pids-limit help performance?](#74-how-does---pids-limit-help-performance)
- [75: What does --read-only do for a container?](#75-what-does---read-only-do-for-a-container)
- [76: How do you use tmpfs for temporary files?](#76-how-do-you-use-tmpfs-for-temporary-files)
- [77: What is the default logging driver and why does it matter?](#77-what-is-the-default-logging-driver-and-why-does-it-matter)
- [78: What is non-blocking log mode?](#78-what-is-non-blocking-log-mode)
- [79: Why do Node.js containers take a long time to shut down?](#79-why-do-nodejs-containers-take-a-long-time-to-shut-down)
- [80: What is a HEALTHCHECK and how does it affect startup?](#80-what-is-a-healthcheck-and-how-does-it-affect-startup)
- [81: Why should a Node.js app listen for requests before it runs slow setup work?](#81-why-should-a-nodejs-app-listen-for-requests-before-it-runs-slow-setup-work)
- [82: What makes Node.js startup slow?](#82-what-makes-nodejs-startup-slow)
- [83: What does module.enableCompileCache do?](#83-what-does-moduleenablecompilecache-do)
- [84: How do you make the compile cache work in a container?](#84-how-do-you-make-the-compile-cache-work-in-a-container)
- [85: How do you size the number of Node.js worker processes in a container?](#85-how-do-you-size-the-number-of-nodejs-worker-processes-in-a-container)
- [86: What is the difference between the cluster module and a thread pool in a container?](#86-what-is-the-difference-between-the-cluster-module-and-a-thread-pool-in-a-container)
- [87: How does Node.js use memory in a container?](#87-how-does-nodejs-use-memory-in-a-container)
- [88: Why does memory grow in a Node.js container even with a heap limit?](#88-why-does-memory-grow-in-a-nodejs-container-even-with-a-heap-limit)
- [89: What does an OOM kill look like?](#89-what-does-an-oom-kill-look-like)
- [90: What is the restart policy and does it affect performance?](#90-what-is-the-restart-policy-and-does-it-affect-performance)
- [91: How do you run a quick check on a container's resource use over time?](#91-how-do-you-run-a-quick-check-on-a-containers-resource-use-over-time)
- [92: How does Docker Compose apply resource limits?](#92-how-does-docker-compose-apply-resource-limits)
- [93: Why is layer size per instruction important when you delete files?](#93-why-is-layer-size-per-instruction-important-when-you-delete-files)
- [94: What does docker image inspect show about size?](#94-what-does-docker-image-inspect-show-about-size)
- [95: What tools help you find and shrink large images?](#95-what-tools-help-you-find-and-shrink-large-images)
- [96: How do you remove dev dependencies from a multi-stage build without installing them twice?](#96-how-do-you-remove-dev-dependencies-from-a-multi-stage-build-without-installing-them-twice)
- [97: What is the benefit of a separate dependencies stage?](#97-what-is-the-benefit-of-a-separate-dependencies-stage)
- [98: Why does copying the whole source tree slow down the final image build?](#98-why-does-copying-the-whole-source-tree-slow-down-the-final-image-build)
- [99: How do you compare two Docker images for performance?](#99-how-do-you-compare-two-docker-images-for-performance)
- [100: How do you measure cold start time for a container?](#100-how-do-you-measure-cold-start-time-for-a-container)

### Advanced Questions (101-150)

- [101: How does BuildKit decide whether a cached step is still valid?](#101-how-does-buildkit-decide-whether-a-cached-step-is-still-valid)
- [102: Why can changing a file's mtime without changing its content still matter?](#102-why-can-changing-a-files-mtime-without-changing-its-content-still-matter)
- [103: What is the risk of a build arg in the middle of a Dockerfile?](#103-what-is-the-risk-of-a-build-arg-in-the-middle-of-a-dockerfile)
- [104: How do you handle a RUN step that needs a fresh timestamp or a git SHA?](#104-how-do-you-handle-a-run-step-that-needs-a-fresh-timestamp-or-a-git-sha)
- [105: What is the difference between cache mode min and cache mode max for registry caches?](#105-what-is-the-difference-between-cache-mode-min-and-cache-mode-max-for-registry-caches)
- [106: How do you keep the build cache from filling the build host's disk?](#106-how-do-you-keep-the-build-cache-from-filling-the-build-hosts-disk)
- [107: What does docker buildx bake do for a multi-image project?](#107-what-does-docker-buildx-bake-do-for-a-multi-image-project)
- [108: How does a registry pull-through cache help build and deploy speed?](#108-how-does-a-registry-pull-through-cache-help-build-and-deploy-speed)
- [109: How do lazy-loading image formats speed up container start?](#109-how-do-lazy-loading-image-formats-speed-up-container-start)
- [110: Why do parallel layer downloads matter for image pulls?](#110-why-do-parallel-layer-downloads-matter-for-image-pulls)
- [111: How does a shared base image affect pull time across services?](#111-how-does-a-shared-base-image-affect-pull-time-across-services)
- [112: What is the cost of rebuilding base images on a schedule?](#112-what-is-the-cost-of-rebuilding-base-images-on-a-schedule)
- [113: How does the Linux kernel's CFS quota affect a container with a CPU limit?](#113-how-does-the-linux-kernels-cfs-quota-affect-a-container-with-a-cpu-limit)
- [114: How do you check if a container is being CPU throttled?](#114-how-do-you-check-if-a-container-is-being-cpu-throttled)
- [115: Why can a CPU limit make a Node.js server slower than no limit?](#115-why-can-a-cpu-limit-make-a-nodejs-server-slower-than-no-limit)
- [116: What is the difference between a request and a limit in Kubernetes?](#116-what-is-the-difference-between-a-request-and-a-limit-in-kubernetes)
- [117: How do you tune V8 garbage collection for throughput?](#117-how-do-you-tune-v8-garbage-collection-for-throughput)
- [118: How does a memory limit interact with the V8 heap in a container?](#118-how-does-a-memory-limit-interact-with-the-v8-heap-in-a-container)
- [119: What is Node.js startup snapshot and when does it help?](#119-what-is-nodejs-startup-snapshot-and-when-does-it-help)
- [120: Why does the number of modules loaded at startup matter?](#120-why-does-the-number-of-modules-loaded-at-startup-matter)
- [121: How does esbuild or a similar bundler help a container image?](#121-how-does-esbuild-or-a-similar-bundler-help-a-container-image)
- [122: What is the trade-off of a bundled Node.js image?](#122-what-is-the-trade-off-of-a-bundled-nodejs-image)
- [123: How does the ESM vs CommonJS choice affect startup?](#123-how-does-the-esm-vs-commonjs-choice-affect-startup)
- [124: What is a health check's cost at scale?](#124-what-is-a-health-checks-cost-at-scale)
- [125: How do you choose an interval and timeout for a container health check?](#125-how-do-you-choose-an-interval-and-timeout-for-a-container-health-check)
- [126: How do you avoid a cold start on a scale-out event?](#126-how-do-you-avoid-a-cold-start-on-a-scale-out-event)
- [127: What does an image pull policy do for speed?](#127-what-does-an-image-pull-policy-do-for-speed)
- [128: How can you reduce image pull time across a cluster?](#128-how-can-you-reduce-image-pull-time-across-a-cluster)
- [129: How does ulimit nofile affect Node.js performance?](#129-how-does-ulimit-nofile-affect-nodejs-performance)
- [130: How do connection pools behave in a container with a tight memory limit?](#130-how-do-connection-pools-behave-in-a-container-with-a-tight-memory-limit)
- [131: Why is a keep-alive setting for an upstream load balancer important?](#131-why-is-a-keep-alive-setting-for-an-upstream-load-balancer-important)
- [132: How does Docker's storage driver affect container performance?](#132-how-does-dockers-storage-driver-affect-container-performance)
- [133: When should you use a named volume instead of the container layer?](#133-when-should-you-use-a-named-volume-instead-of-the-container-layer)
- [134: How do you improve disk I/O for a containerized database?](#134-how-do-you-improve-disk-io-for-a-containerized-database)
- [135: What is the performance cost of a container network bridge?](#135-what-is-the-performance-cost-of-a-container-network-bridge)
- [136: What is the cost of running many small containers on one host?](#136-what-is-the-cost-of-running-many-small-containers-on-one-host)
- [137: How do you find the right CPU and memory for a Node.js container?](#137-how-do-you-find-the-right-cpu-and-memory-for-a-nodejs-container)
- [138: How do you measure request latency inside a Node.js container?](#138-how-do-you-measure-request-latency-inside-a-nodejs-container)
- [139: How do you profile a Node.js process running in a container?](#139-how-do-you-profile-a-nodejs-process-running-in-a-container)
- [140: How do you handle a memory leak in a Node.js container?](#140-how-do-you-handle-a-memory-leak-in-a-nodejs-container)
- [141: Why do you rebuild an image when the lock file changes but not the source?](#141-why-do-you-rebuild-an-image-when-the-lock-file-changes-but-not-the-source)
- [142: How do you handle native modules in a multi-stage build?](#142-how-do-you-handle-native-modules-in-a-multi-stage-build)
- [143: What is the cost of npm install scripts in Docker?](#143-what-is-the-cost-of-npm-install-scripts-in-docker)
- [144: How do you speed up pnpm in Docker?](#144-how-do-you-speed-up-pnpm-in-docker)
- [145: How can you deploy only production files with pnpm?](#145-how-can-you-deploy-only-production-files-with-pnpm)
- [146: How do you make a Dockerfile rebuild faster for monorepos?](#146-how-do-you-make-a-dockerfile-rebuild-faster-for-monorepos)
- [147: What does a cache hit on the registry cost compared to a local cache hit?](#147-what-does-a-cache-hit-on-the-registry-cost-compared-to-a-local-cache-hit)
- [148: How do you decide between a bigger instance and more instances?](#148-how-do-you-decide-between-a-bigger-instance-and-more-instances)
- [149: How does image size affect cloud cost?](#149-how-does-image-size-affect-cloud-cost)
- [150: How would you build a performance checklist for Docker and Node.js in a team?](#150-how-would-you-build-a-performance-checklist-for-docker-and-nodejs-in-a-team)

---

# Easy Questions (1-50)

## 1: Why does Docker image size matter?

A smaller image downloads faster, so a new server or a fresh CI runner can start a container sooner. It also takes less disk space on every host, uses less storage in the registry, and has fewer packages that can contain security bugs. Small images are a cost saver when you pay for registry storage and egress.

## 2: What is a Docker layer?

A layer is the result of one instruction in a Dockerfile, such as `RUN`, `COPY` or `ADD`. Layers stack on top of each other to make the final image. Docker stores each layer once and reuses it across images, so shared layers save disk space and download time.

## 3: What is a base image?

A base image is the image your Dockerfile starts from, set with the `FROM` instruction. Everything in the base image is part of your image, including the operating system files, libraries and tools. Picking a smaller base image is often the quickest way to cut the final size.

## 4: What is the difference between the alpine, slim and full Node.js images?

The full `node` image includes many build tools and system packages, so it is the biggest. The `-slim` tags use Debian with only the most basic packages, and the `-alpine` tags use Alpine Linux, which is very small. Alpine uses musl instead of glibc, so some native npm packages may need extra work or may run slower, which is why many teams choose `-slim`.

## 5: What does a .dockerignore file do?

It lists files and folders that Docker should not send to the build context. The build context is everything the builder can see when it runs `COPY`. Excluding large folders such as `node_modules`, `.git`, test output and logs makes the build start faster and keeps unwanted files out of the image.

## 6: Why should you exclude node_modules in .dockerignore?

Your local `node_modules` folder may contain packages built for your laptop's operating system, and it is often very large. Sending it to the build context slows the build and can break the image if native modules were built for a different CPU or OS. Install dependencies inside the image instead.

## 7: What does the build context mean?

The build context is the set of files sent to the Docker builder, usually the folder you pass to `docker build`. Docker sends the whole folder before the build starts, unless a `.dockerignore` file trims it. A big build context adds time to every build, even when the Dockerfile only copies one small file.

## 8: Why does the order of lines in a Dockerfile matter for speed?

Docker reuses a cached layer only when that instruction and everything before it has not changed. Put the instructions that change rarely, such as installing system packages and npm dependencies, near the top. Put the instructions that change often, such as copying your source code, near the bottom.

## 9: Why copy package.json before the rest of the source code?

The `npm ci` step depends only on `package.json` and `package-lock.json`. If you copy those two files first, Docker can reuse the cached dependency layer whenever you change only your application code. This can save minutes on every build.

```dockerfile
FROM node:24-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY . .
CMD ["node", "server.js"]
```

## 10: What does npm ci do differently from npm install?

`npm ci` installs exactly the versions listed in `package-lock.json`, and it deletes any existing `node_modules` first. It fails if `package.json` and the lock file do not match, which makes builds repeatable. In Docker, `npm ci` is the usual choice because it is faster and predictable.

## 11: What does the --omit=dev flag do?

It skips packages listed under `devDependencies` in `package.json`, such as test runners, linters and build tools. The image gets smaller and installs faster, and the production container does not carry tools it never uses. Older guides use `--production`, but npm now recommends `--omit=dev`.

## 12: What is a multi-stage build?

A multi-stage build uses more than one `FROM` line in one Dockerfile. You build your code in an early stage that has all the build tools, then copy only the output into a clean final stage. The final image does not include the compilers, caches and source files from the build stage, so it is smaller.

## 13: Why combine apt-get update and apt-get install in one RUN line?

If `apt-get update` runs in its own layer, Docker can cache the old package list and later install stale or missing packages. Putting the update and install in the same `RUN` line keeps them in step. Add `--no-install-recommends` to skip optional packages, and delete the package lists in the same line to keep the layer small.

```dockerfile
RUN apt-get update \
  && apt-get install -y --no-install-recommends ca-certificates \
  && rm -rf /var/lib/apt/lists/*
```

## 14: What does docker image ls show?

It lists the images on your machine with their repository, tag, image ID, creation time and size. Use it to check whether a new build is smaller than the old one. The `docker images` command does the same thing.

## 15: How do you find out which layer makes an image big?

Run `docker history <image>` to see every layer and how much space each one adds. The biggest rows point to the instructions that need work. A layer that installs a package and then deletes its cache in a later line still counts toward the size, because the earlier layer stays in the image.

## 16: What does docker system df show?

It reports how much disk space Docker uses for images, containers, volumes and build cache. It helps you see whether old build cache is filling the disk. Use `docker system df -v` for a detailed list.

## 17: How do you clean up unused images and build cache?

Use `docker image prune` to remove dangling images, and `docker image prune -a` to remove every image that no container is using. Use `docker builder prune` to clear the build cache. Be careful with these commands on a shared machine, because the next build may be slower after the cache is gone.

## 18: What is the Node.js image tag I should pick today?

Use the tag for the current Node.js LTS line, for example `node:24-slim`, and pin it to a specific version so builds do not change without notice. Node 24 became LTS in October 2025. Check the official Node.js release schedule before you pick a tag for a new project.

## 19: Why should a production image set NODE_ENV to production?

Many libraries, including Express, check `NODE_ENV` and turn on faster code paths or skip development-only checks when it is set to `production`. It also tells npm to skip dev dependencies in some setups. Set it in the Dockerfile with `ENV NODE_ENV=production`, after the install step that needs dev tools.

## 20: What does the WORKDIR instruction do for performance?

It sets the working directory for the next instructions and creates the folder if it does not exist. It does not change speed by itself. Using `WORKDIR` instead of long `cd` commands in `RUN` lines makes the Dockerfile clearer and keeps each step easy to cache.

## 21: Why does running as the node user matter in a container?

It does not make the app faster, but it limits damage if the app is hacked, and some hosting platforms refuse to run root containers. The official Node.js images include a `node` user with UID 1000. Add `USER node` near the end of the Dockerfile, after you copy files and set permissions.

## 22: What is the difference between the exec form and the shell form of CMD?

The shell form, `CMD node server.js`, starts a shell that then runs Node as a child process. The exec form, `CMD ["node", "server.js"]`, runs Node directly as process ID 1. The exec form receives stop signals correctly, so the app can shut down fast when Docker stops it.

## 23: How does the exec form help stop containers faster?

When you run `docker stop`, Docker sends SIGTERM to process ID 1 and waits for the process to exit. If the shell form is used, the shell may ignore the signal, and Docker waits the full timeout, which is 10 seconds by default, before it sends SIGKILL. A good shutdown handler in Node.js plus the exec form lets the container stop in milliseconds.

## 24: What does docker stop -t do?

The `-t` flag sets how many seconds Docker waits after SIGTERM before it sends SIGKILL. Setting it lower makes deploys faster when your app shuts down quickly. Setting it too low can cut off in-flight requests, so match it to how long your app really needs.

## 25: What is the --init flag in docker run?

The `--init` flag runs a small init process as PID 1, which forwards signals to your app and cleans up zombie processes. When your app spawns child processes that spawn their own children, orphaned processes are handed to PID 1, and without a reaper they stay in the process table as zombies. Use `docker run --init` or set `init: true` in Compose.

## 26: How do you limit memory for a container?

Use the `--memory` flag, for example `docker run --memory=512m my-app`. When the container goes past the limit, the kernel stops the process with an out-of-memory error. This keeps one container from using all the RAM on the host.

## 27: How do you limit CPU for a container?

Use the `--cpus` flag, for example `docker run --cpus=1.5 my-app`. It sets how much CPU time the container can use, measured in CPU cores. A limit protects other containers on the same host, but it can make the app slower when it is under heavy load.

## 28: What does docker stats show?

It shows live CPU, memory, network and disk use for each running container. Use it to see if a container is near its memory limit or using too much CPU. Pass a container name to see just one container.

## 29: What is the difference between memory limit and reserved memory?

A memory limit is the hard maximum a container can use. A reservation, set with `--memory-reservation`, is a soft target that the host tries to honor when memory is tight. Use the limit for protection and the reservation to hint how much memory the container needs.

## 30: Why does a Node.js app need a memory limit?

Node.js uses a V8 heap that grows as your app allocates objects. Without a limit, one memory leak can take down the whole host. Set a limit on the container and keep the Node heap a little below it, so Node can run garbage collection before the kernel kills the process.

## 31: What is the --max-old-space-size flag?

It sets the maximum size of the V8 old-generation heap in megabytes. For example, `node --max-old-space-size=384 server.js` lets the heap grow to about 384 MB. Use it when you want to match the Node heap to the container memory limit.

## 32: How do you pass Node flags in a container?

You can add flags to the `CMD` line, such as `CMD ["node", "--max-old-space-size=384", "server.js"]`. You can also set `NODE_OPTIONS` as an environment variable, for example `ENV NODE_OPTIONS=--max-old-space-size=384`. Both work, but `NODE_OPTIONS` applies even when someone overrides the command.

## 33: How does the number of CPU cores affect Node.js in a container?

Node.js runs your JavaScript on one main thread. Extra cores help with worker threads, the cluster module, and the libuv thread pool, which handles file system and DNS work. A container with one CPU limit still runs your app, but it will not run JavaScript on more than one core at a time.

## 34: What is the libuv thread pool size?

The libuv thread pool runs some blocking work such as file reads, `crypto` functions and DNS lookups. Its default size is 4 threads. You can change it with the `UV_THREADPOOL_SIZE` environment variable, but only raise it after you measure a bottleneck.

## 35: Why do containers start slowly?

Startup time depends on how big the image is, whether it needs to be pulled, how much work the app does before it listens for requests, and how long the runtime takes to load code. A Node.js app that loads many modules at boot, or that runs migrations on start, will start slowly even from a small image.

## 36: Does image size affect how fast a container starts?

Yes, when the image is not on the host yet. Docker must pull every layer before it can start the container, so a 1 GB image takes much longer than a 100 MB image on a new machine. Once the layers are on disk, the size has little effect on the start time, because Docker uses the layers in place.

## 37: What is the difference between docker build and docker buildx build?

`docker build` is the usual command for building images. `docker buildx build` uses the Buildx plugin, which gives you multi-platform builds, remote builders, and cache export to registries or files. Since Docker 23, `docker build` also uses BuildKit by default, but Buildx gives you more cache options.

## 38: What is BuildKit?

BuildKit is the build engine behind `docker build` and `docker buildx build`. It runs build steps in parallel when they do not depend on each other, skips unused stages, and gives you cache mounts and secrets. It is the default builder in current Docker versions.

## 39: How do you turn on verbose build output?

Add `--progress=plain` to the build command, for example `docker buildx build --progress=plain .`. It prints every step, its timing and its output in order. This is useful when you want to see which step is slow or which step runs again on every build.

## 40: What does a cache hit look like in the build output?

Each cached step prints `CACHED` next to its step number. If a step shows `CACHED`, Docker did not run it again. Look for the first step that is not cached, because every step after it usually runs again as well.

## 41: Why did my build ignore the cache?

Docker rebuilds a step when the instruction text changes, when a copied file changes, or when an earlier step was rebuilt. A `COPY . .` line that runs before `npm ci` is a common cause, because any source change then breaks the cache for the install step. Use `--no-cache` only for debugging, since it makes every build slow.

## 42: How does Docker decide if a COPY step changed?

For `COPY`, BuildKit checks the content of the files it copies, not the timestamp. If the file content is the same, the step can use the cache. Renaming a file or changing its permissions does change the result.

## 43: What is the difference between COPY and ADD?

`COPY` copies files from the build context into the image. `ADD` does the same and also extracts local tar archives and downloads remote URLs. Use `COPY` for normal files, because it is easier to understand and cache. Only use `ADD` when you need the tar extraction.

## 44: Why should you avoid putting secrets in build arguments?

Build arguments show up in `docker history` and can be read from the image. Build args also change the cache key when their value changes. For secrets such as npm tokens, use BuildKit secret mounts instead, so the value is never stored in a layer.

## 45: How do you keep a container image free of build tools?

Use a multi-stage build and copy only the built files and production dependencies into the last stage. Avoid installing `build-essential`, `python3` or `git` in the final stage. If a native npm package needs them to compile, do the install in the build stage.

## 46: What does npm prune do in a Dockerfile?

`npm prune --omit=dev` removes packages that are not needed for production from `node_modules`. It is an option when you install everything in one stage and want to keep only production packages in the final stage. In many cases, `npm ci --omit=dev` in the final stage is simpler.

## 47: How do you check what files are in an image?

Run `docker run --rm -it <image> sh` to open a shell in the image. You can also list files with `docker run --rm <image> ls -la /app`. This helps you find large files, leftover caches, or source code that should not be in the final image.

## 48: What is the main cause of a big Node.js image?

The most common causes are a full base image, dev dependencies installed in the final stage, an npm cache left in the image, and a build context that copies `.git` or test data. Fixing these usually cuts the image size by more than half. Measure the image with `docker image ls` before and after each change.

## 49: Should you clean the npm cache in a Docker image?

Yes, if the cache stays in a layer. Run `npm cache clean --force` in the same `RUN` line as the install, so the cache does not stay in the layer. If you use a BuildKit cache mount for the npm cache, you do not need to clean it, because the cache is not saved in the image.

## 50: What does the EXPOSE instruction do for performance?

`EXPOSE` only documents which port the app listens on. It does not open the port, make the app faster, or change the image size. Publish the port with `-p` when you run the container, for example `docker run -p 3000:3000 my-app`.

# Moderate Questions (51-100)

## 51: What is a BuildKit cache mount?

A cache mount gives a `RUN` step a folder that lives outside the image layers and survives between builds. Package managers use it to keep downloaded packages, so the next build does not download them again. The data is not stored in the image, so the image stays small.

## 52: How do you add an npm cache mount to a Dockerfile?

Add `# syntax=docker/dockerfile:1` at the top, then use `RUN --mount=type=cache` with the npm cache folder as the target. The cache folder is `/root/.npm` when the build runs as root, which is the default for `RUN` steps in the official Node.js images.

```dockerfile
# syntax=docker/dockerfile:1
FROM node:24-slim
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev
COPY . .
CMD ["node", "server.js"]
```

## 53: What does the sharing option on a cache mount do?

The `sharing` option controls what happens when two builds use the same cache at once. `shared` lets both use it at the same time, `private` gives each build its own copy, and `locked` makes one build wait for the other. Use `locked` when the tool does not handle concurrent writes well, such as some apt setups.

## 54: Why do cache mounts not make the final image bigger?

The cache mount exists only while that `RUN` step runs. Docker does not save its content into a layer, so files you write there are not part of the image. This is different from running `npm cache clean` in a `RUN` step, which still leaves the earlier download in the layer.

## 55: What is a bind mount in a RUN step?

A bind mount lets a `RUN` step read a file or folder from the build context or another stage without copying it into a layer. It is useful for reading `package.json` or a lock file just to run an install. The step can use the file, but the file does not become part of the image.

```dockerfile
RUN --mount=type=bind,source=package.json,target=package.json \
    --mount=type=bind,source=package-lock.json,target=package-lock.json \
    --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev
```

## 56: How do you pass a secret to a build without saving it?

Use `RUN --mount=type=secret,id=npmrc` in the Dockerfile, then pass the file with `docker buildx build --secret id=npmrc,src=$HOME/.npmrc .`. The secret appears at `/run/secrets/npmrc` only during that step. It is not stored in any layer or in `docker history`.

## 57: What is the difference between a cache mount and a layer cache?

A layer cache stores the result of a step, and Docker skips the step when its inputs have not changed. A cache mount stores the working files a tool uses while it runs, and the step still runs every time. Layer caching avoids work completely. Cache mounts make the work that does run faster.

## 58: When does a cache mount not help?

It does not help when the step is already cached, because Docker skips the step entirely. It also does not help when the build runs on a fresh CI machine that has no previous cache. In that case, you need to export the build cache to a registry or a file.

## 59: What does docker buildx build --cache-to do?

It exports the build cache to another place, such as a registry, a local folder or GitHub Actions cache. A later build on another machine can import that cache with `--cache-from`. This makes CI builds fast even when they start with an empty local cache.

```bash
docker buildx build \
  --cache-from type=registry,ref=registry.example.com/app:buildcache \
  --cache-to type=registry,ref=registry.example.com/app:buildcache,mode=max \
  -t registry.example.com/app:latest \
  --push .
```

## 60: What does mode=max mean in a cache export?

By default, `mode=min` exports only the layers that end up in the final image. `mode=max` exports the layers from every stage, including build stages that were not copied into the final image. Use `mode=max` for multi-stage builds, because it keeps the cache for the slow build stage.

## 61: What are the common cache export types?

The usual types are `registry`, which stores the cache as an image in a registry, `gha`, which uses the GitHub Actions cache service, and `local`, which writes files to a folder. `inline` is older and stores the cache inside the image, but it supports fewer features than `registry` with `mode=max`.

## 62: How does CI caching differ from local caching?

A developer laptop keeps the Docker cache between builds, so most steps are cached. A CI runner often starts clean, so the first build can be very slow. Export the cache from CI to a registry or the GitHub Actions cache, and import it at the start of the next run.

## 63: How do multi-stage builds help run stages in parallel?

BuildKit builds stages as a graph. If two stages do not depend on each other, BuildKit can run them at the same time. For example, you can build a test stage and a production build stage in parallel, and both run after the shared install stage finishes.

## 64: How do you skip stages you do not need?

Use `--target` to build only one stage, such as `docker buildx build --target test .`. BuildKit does not run the stages after the target. This lets CI run a fast test stage without building the production image.

## 65: What is COPY --link?

`COPY --link` makes the copied files a separate layer that does not depend on the layers before it. When an earlier step changes, BuildKit can reuse the linked layer and only rebuild the parts that changed. It needs BuildKit and a recent Dockerfile syntax version, so add `# syntax=docker/dockerfile:1` at the top to get it.

## 66: Why should base images be pinned by tag or digest?

An unpinned tag like `node:24-slim` can change under you, which makes builds slower and sometimes breaks them. Pinning to a version tag, or to a digest such as `node:24-slim@sha256:...`, makes the build repeatable. A digest also lets the builder skip the registry check when the layers are already cached.

## 67: What is a distroless image?

A distroless image contains only your app and the runtime, without a shell, package manager or other OS tools. Google publishes distroless images for Node.js. They are smaller and have fewer packages to patch, but you cannot run `sh` inside them, so debugging takes more work.

## 68: Does Alpine always give the smallest Node.js image?

Alpine is usually the smallest base, but the size gain is often smaller than people expect once you add the Node.js runtime and your dependencies. Native packages built for musl may also be slower or need extra build tools. Measure both `-slim` and `-alpine` before you choose.

## 69: How do you build an image for both amd64 and arm64?

Use Buildx with the `--platform` flag, for example `docker buildx build --platform linux/amd64,linux/arm64 -t app --push .`. Multiple platforms need a registry or a builder that supports them, because a local image store holds only one platform at a time.

## 70: Why is a multi-platform build slow for non-native platforms?

When you build for a CPU that does not match your machine, Docker runs the other CPU's binaries through emulation, usually QEMU. Each `RUN` step can be many times slower than native. Use a native builder for each architecture when you can, and combine the results into one manifest.

## 71: Why are bind mounts slow on macOS?

Docker Desktop on macOS runs a Linux VM, and file access from the host goes through a sharing layer. Each file read or write costs more than it does on Linux. Large folders such as `node_modules` are the usual problem, so keep dependencies inside the container or in a named volume.

## 72: How do you keep node_modules fast in a dev container with a bind mount?

Mount the source folder with a bind mount, then add an anonymous or named volume for `/app/node_modules`. The volume keeps the dependency folder inside the Linux VM, so reads are faster. Run `npm ci` in the container, so the packages match the container's OS.

```yaml
services:
  app:
    build: .
    volumes:
      - .:/app
      - node_modules:/app/node_modules
volumes:
  node_modules:
```

## 73: What does the --memory-swap flag do?

It sets the total of memory plus swap that a container can use. If you set `--memory-swap` equal to `--memory`, the container cannot use swap at all. Swap is slow, so disabling it often gives more predictable latency for a Node.js service.

## 74: How does --pids-limit help performance?

It limits how many processes or threads a container can create. A bug that forks processes in a loop can fill the host's process table and slow everything else down. Set a limit that is a little above what your app normally uses.

## 75: What does --read-only do for a container?

It mounts the container's root filesystem as read-only. The app must write only to paths you mount, such as a `tmpfs` folder. This reduces disk writes and blocks some attacks, but make sure your app does not write logs or caches to a path that is now read-only.

## 76: How do you use tmpfs for temporary files?

Run `docker run --tmpfs /tmp my-app`, and the container gets an in-memory folder at `/tmp`. Reads and writes there do not touch the disk. It is useful for scratch files and caches, but the data goes away when the container stops and it uses RAM.

## 77: What is the default logging driver and why does it matter?

The default driver is `json-file`, and it writes every log line to a file on the host. A chatty app can fill the disk and slow the host if you do not rotate the logs. Set `max-size` and `max-file` options to cap the file size.

```bash
docker run --log-opt max-size=10m --log-opt max-file=3 my-app
```

## 78: What is non-blocking log mode?

The `mode=non-blocking` log option lets the container keep running when the log driver is slow. Docker stores log messages in a memory buffer, sized by `max-buffer-size`, and drops messages if the buffer fills up. Use it when a slow log backend would otherwise slow down your app.

## 79: Why do Node.js containers take a long time to shut down?

Node.js keeps the process alive while it has open sockets, timers or child processes. If the app does not handle SIGTERM, Docker waits the full stop timeout and then kills the container. Close the HTTP server, finish pending work and exit when SIGTERM arrives.

```javascript
const server = app.listen(3000);
process.on("SIGTERM", () => {
  server.close(() => process.exit(0));
});
```

## 80: What is a HEALTHCHECK and how does it affect startup?

A `HEALTHCHECK` tells Docker how to test if the app is ready, such as calling an HTTP endpoint. The `--start-period` option gives the app time to start before failed checks count. Set it to the real startup time, so a slow boot is not marked as unhealthy and restarted again and again.

## 81: Why should a Node.js app listen for requests before it runs slow setup work?

Load balancers and orchestrators send traffic as soon as the port is open or the health check passes. If the app runs slow setup work before it listens, the container looks ready too late and requests may fail. Start the server quickly, then warm caches in the background, or make the health check wait for the warm-up to finish.

## 82: What makes Node.js startup slow?

Startup cost comes from loading many modules with `require` or `import`, parsing large files, running side effects on import, and connecting to databases before listening. Big frameworks with many plugins also take time to set up. Measure with `node --cpu-prof` or by timing the boot steps in your code.

## 83: What does module.enableCompileCache do?

It asks Node.js to save compiled bytecode for the modules it loads into a cache folder. The next start can reuse that cache and skip some parsing work. It was added in Node.js 22.1, and you can also set the `NODE_COMPILE_CACHE` environment variable to a folder.

```javascript
const { enableCompileCache } = require("node:module");
enableCompileCache();
```

## 84: How do you make the compile cache work in a container?

Point the cache to a folder that the container can write to, and keep that folder in a volume or cache mount if you want it to survive restarts. A read-only root filesystem needs the cache folder mounted as writable. Measure the boot time with and without the cache, because the gain depends on how much code the app loads.

## 85: How do you size the number of Node.js worker processes in a container?

Use the CPU limit you gave the container, not `os.cpus().length`. The `os.cpus()` call returns the host CPUs, so a host with 64 cores would start 64 workers in a container with a 1 CPU limit. Pass the count in an environment variable, or compute it from the limit.

```javascript
const workers = Number(process.env.WEB_CONCURRENCY) || 1;
```

## 86: What is the difference between the cluster module and a thread pool in a container?

The cluster module starts separate Node processes, each with its own heap and event loop. Worker threads share the process and use less memory per worker, but they need careful handling of shared data. In containers with small memory limits, many processes can use too much RAM, so measure both options.

## 87: How does Node.js use memory in a container?

Node uses memory for the V8 heap, for buffers outside the heap, and for native code. The container limit counts all of it, so a heap limit alone does not stop the process from using more RAM. Watch the RSS value from `process.memoryUsage()` as well as the heap values.

## 88: Why does memory grow in a Node.js container even with a heap limit?

Large `Buffer` objects, native addons, and the libuv thread pool all use memory outside the V8 heap. Also, Node can grow the heap up to its limit before it runs a full garbage collection. A container can reach its memory limit and be killed even when the heap is below its limit.

## 89: What does an OOM kill look like?

When a container goes past its memory limit, the kernel kills a process, and Docker records the container exit code as 137. You can check it with `docker inspect --format '{{.State.OOMKilled}}' <container>`. If you see this, raise the limit or find the leak, rather than only restarting the container.

## 90: What is the restart policy and does it affect performance?

A restart policy, such as `--restart on-failure`, brings a container back after it exits. A crash loop that restarts again and again uses CPU, fills logs and slows other services. Pair the policy with a health check, a back-off, and a fix for the crash.

## 91: How do you run a quick check on a container's resource use over time?

Use `docker stats --no-stream` for a single snapshot, or run `docker stats` without the flag for a live view. For longer runs, export metrics with a tool such as cAdvisor or the Docker Engine metrics endpoint. Short checks can miss spikes that happen during deploys or traffic bursts.

## 92: How does Docker Compose apply resource limits?

In Compose, you can set `deploy.resources.limits` for `cpus` and `memory` on a service. Older files also accept `mem_limit` and `cpus` at the service level. Check the Compose specification for your version, because the field names have changed over time.

```yaml
services:
  api:
    image: my-app
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
```

## 93: Why is layer size per instruction important when you delete files?

Deleting a file in a later layer does not shrink the image. The earlier layer still holds the file, and the image still downloads it. To remove a file from the final image, delete it in the same `RUN` step that creates it, or build it in an earlier stage.

## 94: What does docker image inspect show about size?

The `Size` field shows the total size of the image's layers, which is the number to watch when you compare builds. Use `docker image inspect --format '{{.Size}}' <image>` for a quick number in bytes. The `docker image ls` output is easier to read for a list of images.

## 95: What tools help you find and shrink large images?

`docker history` and `docker image ls` show the layers and their sizes. The `dive` tool shows each layer's file changes in a terminal view, which helps find files you did not expect. Use the output to change the Dockerfile, not just to read the numbers.

## 96: How do you remove dev dependencies from a multi-stage build without installing them twice?

Install all dependencies in the build stage, run the build, then copy `node_modules` into the final stage after pruning. You can also install production dependencies in a separate stage that does not need the build tools. Choose the approach that matches your build, and measure the build time after the change.

## 97: What is the benefit of a separate dependencies stage?

A separate stage that runs `npm ci` can be cached on its own. The build stage and the final stage both copy from it, so a change in your source code does not reinstall packages. Keep the stage small by copying only `package.json` and the lock file into it.

```dockerfile
FROM node:24-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

FROM node:24-slim
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
USER node
CMD ["node", "server.js"]
```

## 98: Why does copying the whole source tree slow down the final image build?

Every `COPY . .` step checks every file in the build context, and any change in those files breaks the cache for that step and every step after it. Copy only the files the step needs. Also keep test files and docs out of the final stage with `.dockerignore` or a separate `COPY` line.

## 99: How do you compare two Docker images for performance?

Build both images, then run each one with the same memory and CPU limits and the same load. Compare the image size, the startup time, the first response time, and the memory use after the load test. A smaller image is only better if the app still starts and handles the same traffic.

## 100: How do you measure cold start time for a container?

Use `time` around `docker run --rm` with a health check or a simple request loop that waits until the app answers. Run the test with the image not pulled, and again with the image already local, because the two numbers are very different. Repeat the test a few times and use the median.

# Advanced Questions (101-150)

## 101: How does BuildKit decide whether a cached step is still valid?

BuildKit builds a cache key for each step from the instruction text, the parent layer's key, and a checksum of any files the step reads. For `RUN`, the instruction text is the main input, and for `COPY` it is the file content and metadata. If the key matches a stored result, BuildKit reuses it, and a changed parent key invalidates all children.

## 102: Why can changing a file's mtime without changing its content still matter?

For `COPY`, BuildKit uses content checksums, so a touched file with the same bytes keeps the cache. But a file's permission bits and ownership are part of the checksum. A `chmod` on a script changes the key and rebuilds the layer, even though the contents are the same.

## 103: What is the risk of a build arg in the middle of a Dockerfile?

An `ARG` value that changes, for example a git commit SHA, invalidates the cache for every instruction after it when that `ARG` is used. The common mistake is putting `ARG GIT_SHA` above the `npm ci` step. Move volatile args down to the last steps, so the expensive layers stay cached.

## 104: How do you handle a RUN step that needs a fresh timestamp or a git SHA?

Put the step that needs fresh data as late as possible, and keep it small. Pass the value through a build arg or a label, and only use it in the final steps. If the value is only metadata, use `LABEL` instead of `RUN`, because labels do not run commands.

## 105: What is the difference between cache mode min and cache mode max for registry caches?

With `min`, the exported cache has only the final image's layers, so intermediate stages such as a build stage do not get cached for the next run. With `max`, every stage's layers are exported, which uses more registry storage but speeds up multi-stage builds. Pick `max` when the slow work is in an intermediate stage.

## 106: How do you keep the build cache from filling the build host's disk?

BuildKit keeps cache records and blobs in its own store, and it has garbage collection rules you can set in the buildkitd configuration. You can view cache usage with `docker buildx du` and prune with `docker buildx prune`, using a filter such as `--filter until=24h`. Set the limits before the disk fills, because a full disk fails builds in a confusing way.

## 107: What does docker buildx bake do for a multi-image project?

Bake reads a file that lists several targets, each with its own Dockerfile, platforms and cache settings, and builds them in one command. Targets can share a parent target so common steps are built once. This is useful for monorepos where the API, worker and migrator images share a base.

## 108: How does a registry pull-through cache help build and deploy speed?

A pull-through cache is a registry that stores copies of images from an upstream registry. The first pull fetches from the source, and later pulls on the same network use the local copy. It reduces latency, saves egress costs, and protects you from upstream rate limits.

## 109: How do lazy-loading image formats speed up container start?

Formats such as eStargz and Nydus let the runtime start a container before every layer is downloaded, and fetch the file blocks the app actually reads. The gain is largest for big images where the app reads only a small part of the files at boot. These formats need support from the registry, the builder and the runtime, so test them before you use them in production.

## 110: Why do parallel layer downloads matter for image pulls?

A container runtime pulls layers in parallel, so an image with many medium layers can pull faster than one big layer. But the total size still matters, and a very slow registry can make the pull the bottleneck. Check the pull time with a clean host, not a host that already has the base layers.

## 111: How does a shared base image affect pull time across services?

If ten services share the same base layers, the host downloads those layers once. A new service that uses a different base image needs its own copy of every layer. Standardize on one or two base images across the team to reduce total pulls and disk use.

## 112: What is the cost of rebuilding base images on a schedule?

A scheduled rebuild of base images keeps them patched, but every rebuild invalidates the cache for every app that uses the base. Schedule app rebuilds after base rebuilds, or pin the base by digest and update it on purpose. Measure how many CI minutes the rebuild wave costs before you pick a schedule.

## 113: How does the Linux kernel's CFS quota affect a container with a CPU limit?

The `--cpus` flag sets a CFS quota, which allows a fixed amount of CPU time in each scheduling period, usually 100 ms. A process that uses its quota early in the period is paused until the next period. This throttling shows up as latency spikes even when the average CPU use is below the limit.

## 114: How do you check if a container is being CPU throttled?

Read the cgroup CPU stat file, such as `nr_throttled` and `throttled_usec`, from inside the container at `/sys/fs/cgroup/cpu.stat` on cgroup v2. A rising throttled count means the app wanted more CPU than its limit allowed. Raise the limit, or reduce the work per request, before you blame the app code.

## 115: Why can a CPU limit make a Node.js server slower than no limit?

Node.js runs the event loop on one thread, and garbage collection and the libuv pool add more threads. A limit of one CPU can throttle these threads in bursts, which delays callbacks and raises p99 latency. Setting a CPU request with no hard limit is a common choice for latency-sensitive services.

## 116: What is the difference between a request and a limit in Kubernetes?

A request is the amount the scheduler uses to place the pod on a node. A limit is the maximum the container can use at runtime. Setting the memory limit protects the node, while a CPU limit causes throttling. Many teams set memory requests and limits equal, and set CPU requests without a CPU limit.

## 117: How do you tune V8 garbage collection for throughput?

The `--max-semi-space-size` flag controls the size of V8's young generation. A larger value means fewer minor garbage collections, which can raise throughput for short-lived objects, but it also uses more memory. Test the value under a real load and watch both latency and RSS before you change production.

```bash
node --max-semi-space-size=32 server.js
```

## 118: How does a memory limit interact with the V8 heap in a container?

V8 sizes its heap based on the memory it sees, and it does not know about the container's limit in the same way the kernel does. If the heap plus native memory is larger than the limit, the kernel kills the process without warning. Set `--max-old-space-size` to about 70 to 80 percent of the container limit as a starting point, then measure.

## 119: What is Node.js startup snapshot and when does it help?

A startup snapshot saves the heap state after the app has loaded its modules, so the next start skips that work. Node.js has an experimental `--build-snapshot` flag for this, added in Node.js 18.8. It helps most for big apps with many modules and heavy setup, and it is not a fit for code that depends on the environment at start.

## 120: Why does the number of modules loaded at startup matter?

Each module needs a file system lookup, parsing, and evaluation. A server that loads a thousand small files can spend seconds in that phase before it listens. Bundling the app with a tool such as esbuild cuts the file count and makes the cold start faster, at the cost of a more complex build.

## 121: How does esbuild or a similar bundler help a container image?

A bundle packs the app code and its dependencies into fewer files, and it can remove unused code with tree shaking. The image can then skip the full `node_modules` folder for the runtime code, if you bundle everything the app imports. Keep native addons and dynamically loaded files out of the bundle, because they must stay on disk.

## 122: What is the trade-off of a bundled Node.js image?

A bundle is faster to start and smaller to ship, but debugging stack traces needs source maps, and some packages break when bundled because they use dynamic requires. Native modules must be marked as external and shipped beside the bundle. Test the bundle with the same load as the unbundled version before you switch.

## 123: How does the ESM vs CommonJS choice affect startup?

Both module systems can be fast, but ESM loads asynchronously and resolves module paths in a different way. Large ESM graphs with many small files can start slower than the same code in CommonJS, depending on the Node.js version. Measure both if startup time is a goal, instead of guessing.

## 124: What is a health check's cost at scale?

Each health check is a request, and it runs on the same event loop as your traffic. A check that queries the database or calls three services can load the database and slow the app. Keep the liveness check cheap, and put deeper checks in the readiness path with a longer interval.

## 125: How do you choose an interval and timeout for a container health check?

Pick an interval long enough that the check does not add load, such as 10 to 30 seconds. Set a timeout a little longer than the usual response time, and a retries count that tolerates one slow check. A short interval with a tight timeout creates restart loops during traffic spikes.

## 126: How do you avoid a cold start on a scale-out event?

Keep a few warm instances running, or pre-pull the image on the nodes that are likely to scale. Use a smaller image and fewer startup steps, and move non-critical warm-up work out of the critical path. Measure the time from scale event to first successful request, because that is what users feel.

## 127: What does an image pull policy do for speed?

In Kubernetes, `IfNotPresent` uses the image on the node when it is there, which avoids a pull on every start. `Always` checks the registry on each pod start, which adds latency and registry load. Use immutable tags or digests, so `IfNotPresent` is safe.

## 128: How can you reduce image pull time across a cluster?

Use a node image preloader, a daemon set that pulls new images before the pods need them, or a registry cache close to the cluster. Keep images small, use the same base for many services, and avoid tags that change often. Each of these lowers the time a new node takes to become ready.

## 129: How does ulimit nofile affect Node.js performance?

Each socket and open file uses a file descriptor, and the default limit comes from the Docker daemon and the host, so it can be low. A busy server can hit the limit and start to refuse connections. Raise the limit with `docker run --ulimit nofile=65536:65536` when the load test shows it is the bottleneck.

## 130: How do connection pools behave in a container with a tight memory limit?

Each pool connection uses memory on the app side and on the database side. A pool that is too large can push the container past its limit, and a pool that is too small makes requests queue. Size the pool from the database's connection limit and the number of instances, not from the number of CPUs.

## 131: Why is a keep-alive setting for an upstream load balancer important?

If the load balancer closes idle connections before Node.js does, requests can fail with reset errors and retries add latency. Set the Node.js keep-alive timeout longer than the load balancer's idle timeout. Node.js exposes `server.keepAliveTimeout` for this.

```javascript
const server = app.listen(3000);
server.keepAliveTimeout = 65000;
server.headersTimeout = 66000;
```

## 132: How does Docker's storage driver affect container performance?

On most Linux hosts, Docker stores a container's layers with overlayfs. Writes to a container's writable layer go through copy-on-write, which can be slower than writes to a volume. Put write-heavy paths such as databases and upload folders in a volume, not in the container layer.

## 133: When should you use a named volume instead of the container layer?

Use a named volume for data that must survive a container restart, or for data that is written often, such as a database. Volumes bypass the copy-on-write layer and perform closer to the host disk. Keep volumes for data only, and keep the image itself read-only and small.

## 134: How do you improve disk I/O for a containerized database?

Use a named volume on fast storage, keep the database off a macOS bind mount, and set the data directory on the host's SSD. Tune the database's own cache size relative to the container memory limit. The right fix depends on the database, so measure with its own tools.

## 135: What is the performance cost of a container network bridge?

A bridge network adds a NAT step and a veth pair for each packet, which costs CPU and a little latency. For high-throughput services, host networking removes that cost but gives up port isolation. Measure the difference with a load test before you switch.

## 136: What is the cost of running many small containers on one host?

Each container has overhead for its process, its network namespace, its logs and its health checks. Many small containers can use more total memory than a few larger ones with the same work. Consolidate services that scale together, and keep the number of containers per host under the level your load test shows is safe.

## 137: How do you find the right CPU and memory for a Node.js container?

Run a load test with a realistic request mix and record the p50, p95 and p99 latency, the RSS, and the CPU throttling count. Lower the limit until latency or throttling starts to rise, then add a margin. Repeat after each change to the code or the dependencies.

## 138: How do you measure request latency inside a Node.js container?

Use `perf_hooks` with `performance.now()` or `monitorEventLoopDelay` from `node:perf_hooks` to track event loop lag. A rising event loop delay means the process is busy or throttled, even if the CPU graph looks fine. Export these numbers to your metrics system with a histogram.

```javascript
const { monitorEventLoopDelay } = require("node:perf_hooks");
const h = monitorEventLoopDelay({ resolution: 20 });
h.enable();
setInterval(() => console.log("p99 lag ms", h.percentile(99) / 1e6), 10000);
```

## 139: How do you profile a Node.js process running in a container?

Start the container with `--cpu-prof` or use the inspector on a port you publish, then copy the profile out with `docker cp`. For a live process, `node --inspect` with a bound port can attach a debugger. Keep the debug port closed in production, because it can run code.

## 140: How do you handle a memory leak in a Node.js container?

Take heap snapshots at two times under the same load and compare the retained objects, or use `--heapsnapshot-signal` to create them on demand. Check for growing arrays, caches with no size limit, and event listeners that are never removed. Fix the leak in code, and do not only raise the memory limit.

## 141: Why do you rebuild an image when the lock file changes but not the source?

The lock file changes the dependency install step, which sits high in the Dockerfile. Because the install is cached on the lock file checksum, a lock change rebuilds that step and everything after it. Keep the install step separate from source copies, so a lock change does not force a full rebuild of the app layers.

## 142: How do you handle native modules in a multi-stage build?

Install build tools in the build stage, compile the native package, and copy the built `node_modules` into the final stage. The final stage must use the same libc as the build stage, so glibc and musl images cannot be mixed. Pick one base family for both stages.

## 143: What is the cost of npm install scripts in Docker?

Install scripts run shell commands and sometimes download binaries, which adds time and a network dependency to every build. Use `npm ci --ignore-scripts` when you can, and run only the scripts you need with `npm rebuild <package>`. Check each script first, because skipping a script can break a package silently.

## 144: How do you speed up pnpm in Docker?

Use `pnpm fetch` in an early stage with only the lock file, which downloads packages into the pnpm store. Then use `pnpm install --offline` in the next stage with the source copied in. Mount the store as a BuildKit cache so the packages stay on the builder between runs.

## 145: How can you deploy only production files with pnpm?

The `pnpm deploy` command copies a package and its production dependencies into a target folder. This gives you a clean folder with no dev dependencies or workspace links, which makes a small runtime image easy to build. Check the pnpm documentation for the flags that match your workspace layout.

## 146: How do you make a Dockerfile rebuild faster for monorepos?

Copy only the workspace folders the target app uses, and install the workspace dependencies with a filter. Use a bind mount for the lock file, and a cache mount for the package manager store. Build each target with `--target` or Bake, so unrelated packages do not rebuild.

## 147: What does a cache hit on the registry cost compared to a local cache hit?

A local cache hit reads from disk and is nearly free. A registry cache hit needs a network download of the cache blobs, which can be slower than a rebuild for small steps. Import only the cache you need, and use `mode=max` only for stages where the build time saved is larger than the transfer time.

## 148: How do you decide between a bigger instance and more instances?

A bigger instance has more memory and CPU per process, which helps apps that run one heavy job. More instances handle more parallel requests and recover better from one crash. Test both with the same load, because Node.js uses one event loop per process, so a bigger single process often wastes the extra cores.

## 149: How does image size affect cloud cost?

Image size affects registry storage, egress when pulled across regions, and disk on each node. Pulls also add time to scale events, which can mean paying for extra instances while they wait. Multiply the image size by the number of pulls per day to see the real cost, and check the registry and cloud pricing pages for the rates.

## 150: How would you build a performance checklist for Docker and Node.js in a team?

Start with a small image using a pinned slim base, a multi-stage build, a `.dockerignore`, and a cache mount for npm. Add CPU and memory limits that come from load tests, a readiness check, an exit-safe SIGTERM handler, and event loop metrics. Review the checklist when the base image or the Node.js version changes, and record the before and after numbers in each pull request.
