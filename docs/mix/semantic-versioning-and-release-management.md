# Semantic Versioning and Release Management Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers on semantic versioning and release management: 50 easy, 50 moderate and 50 advanced. The answers follow the SemVer 2.0.0 spec and npm's version range rules. They also cover lockfiles, Conventional Commits, changelogs, git tags, and the tools that automate releases, such as semantic-release, Changesets and release-please. Code examples use npm and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is semantic versioning?](#1-what-is-semantic-versioning)
- [2: What do the three parts of a version number mean?](#2-what-do-the-three-parts-of-a-version-number-mean)
- [3: When should the patch number go up?](#3-when-should-the-patch-number-go-up)
- [4: When should the minor number go up?](#4-when-should-the-minor-number-go-up)
- [5: When should the major number go up?](#5-when-should-the-major-number-go-up)
- [6: What does a version that starts with 0 mean?](#6-what-does-a-version-that-starts-with-0-mean)
- [7: Why does version 1.0.0 matter?](#7-why-does-version-100-matter)
- [8: What is a pre-release version?](#8-what-is-a-pre-release-version)
- [9: What is build metadata, and does it change version order?](#9-what-is-build-metadata-and-does-it-change-version-order)
- [10: How are pre-release versions sorted?](#10-how-are-pre-release-versions-sorted)
- [11: What is a release candidate, and how is it different from a beta?](#11-what-is-a-release-candidate-and-how-is-it-different-from-a-beta)
- [12: What does the caret range in npm mean?](#12-what-does-the-caret-range-in-npm-mean)
- [13: What does the tilde range in npm mean?](#13-what-does-the-tilde-range-in-npm-mean)
- [14: What do the star and x wildcards mean in npm?](#14-what-do-the-star-and-x-wildcards-mean-in-npm)
- [15: What is the difference between an exact version and a range?](#15-what-is-the-difference-between-an-exact-version-and-a-range)
- [16: What is package-lock.json for?](#16-what-is-package-lockjson-for)
- [17: Should you commit package-lock.json to git?](#17-should-you-commit-package-lockjson-to-git)
- [18: What is the difference between npm install and npm ci?](#18-what-is-the-difference-between-npm-install-and-npm-ci)
- [19: What does npm update do?](#19-what-does-npm-update-do)
- [20: How do you find packages that have newer versions?](#20-how-do-you-find-packages-that-have-newer-versions)
- [21: What is a git tag, and why do release teams use one?](#21-what-is-a-git-tag-and-why-do-release-teams-use-one)
- [22: What is the difference between a lightweight tag and an annotated tag?](#22-what-is-the-difference-between-a-lightweight-tag-and-an-annotated-tag)
- [23: What is a changelog?](#23-what-is-a-changelog)
- [24: What is Keep a Changelog?](#24-what-is-keep-a-changelog)
- [25: What are Conventional Commits?](#25-what-are-conventional-commits)
- [26: Which commit types cause a minor or patch release?](#26-which-commit-types-cause-a-minor-or-patch-release)
- [27: How do you mark a breaking change in a Conventional Commit?](#27-how-do-you-mark-a-breaking-change-in-a-conventional-commit)
- [28: What does npm version patch do?](#28-what-does-npm-version-patch-do)
- [29: What is a dist-tag on npm?](#29-what-is-a-dist-tag-on-npm)
- [30: How do you publish a pre-release so it does not take the latest tag?](#30-how-do-you-publish-a-pre-release-so-it-does-not-take-the-latest-tag)
- [31: What is a release branch?](#31-what-is-a-release-branch)
- [32: What is the difference between a release and a deployment?](#32-what-is-the-difference-between-a-release-and-a-deployment)
- [33: What is calendar versioning?](#33-what-is-calendar-versioning)
- [34: What does the engines field in package.json do?](#34-what-does-the-engines-field-in-packagejson-do)
- [35: What is semantic-release?](#35-what-is-semantic-release)
- [36: What is Changesets?](#36-what-is-changesets)
- [37: What is release-please?](#37-what-is-release-please)
- [38: How do you deprecate a version on npm?](#38-how-do-you-deprecate-a-version-on-npm)
- [39: What is a breaking change in a library?](#39-what-is-a-breaking-change-in-a-library)
- [40: What is the difference between publishing and releasing?](#40-what-is-the-difference-between-publishing-and-releasing)
- [41: What is the semver package used for?](#41-what-is-the-semver-package-used-for)
- [42: What is a monorepo?](#42-what-is-a-monorepo)
- [43: What does "private": true in package.json do?](#43-what-does-private-true-in-packagejson-do)
- [44: What does the files field in package.json do?](#44-what-does-the-files-field-in-packagejson-do)
- [45: What is the difference between a changelog entry and release notes?](#45-what-is-the-difference-between-a-changelog-entry-and-release-notes)
- [46: Why should you not move a git tag after you push it?](#46-why-should-you-not-move-a-git-tag-after-you-push-it)
- [47: What does the npm version command's preid option do?](#47-what-does-the-npm-version-commands-preid-option-do)
- [48: What does npm publish need to succeed?](#48-what-does-npm-publish-need-to-succeed)
- [49: What happens if you try to publish a version that already exists?](#49-what-happens-if-you-try-to-publish-a-version-that-already-exists)
- [50: What is the difference between a version and a tag in git and npm?](#50-what-is-the-difference-between-a-version-and-a-tag-in-git-and-npm)

### Moderate Questions (51-100)

- [51: How do you sort a list of versions in Node.js?](#51-how-do-you-sort-a-list-of-versions-in-nodejs)
- [52: How does semver.satisfies treat pre-release versions?](#52-how-does-semversatisfies-treat-pre-release-versions)
- [53: How do you read the current version inside your code without hard-coding it?](#53-how-do-you-read-the-current-version-inside-your-code-without-hard-coding-it)
- [54: How do you install the latest beta of a package?](#54-how-do-you-install-the-latest-beta-of-a-package)
- [55: How do you pin one package to an exact version and confirm it?](#55-how-do-you-pin-one-package-to-an-exact-version-and-confirm-it)
- [56: What does the overrides field in package.json do?](#56-what-does-the-overrides-field-in-packagejson-do)
- [57: What does npm dedupe do?](#57-what-does-npm-dedupe-do)
- [58: What is the difference between dependencies and peerDependencies in a library?](#58-what-is-the-difference-between-dependencies-and-peerdependencies-in-a-library)
- [59: Why is a peer dependency range a release risk?](#59-why-is-a-peer-dependency-range-a-release-risk)
- [60: What is the difference between dependencies and devDependencies when publishing?](#60-what-is-the-difference-between-dependencies-and-devdependencies-when-publishing)
- [61: How do you set up commitlint with husky?](#61-how-do-you-set-up-commitlint-with-husky)
- [62: How do you set up a beta channel with semantic-release?](#62-how-do-you-set-up-a-beta-channel-with-semantic-release)
- [63: What does the commit analyzer plugin do in semantic-release?](#63-what-does-the-commit-analyzer-plugin-do-in-semantic-release)
- [64: Why does semantic-release need the full git history in CI?](#64-why-does-semantic-release-need-the-full-git-history-in-ci)
- [65: How do you test a semantic-release setup without publishing?](#65-how-do-you-test-a-semantic-release-setup-without-publishing)
- [66: What does changeset add do?](#66-what-does-changeset-add-do)
- [67: What goes in a changeset file?](#67-what-goes-in-a-changeset-file)
- [68: What does changeset version do?](#68-what-does-changeset-version-do)
- [69: What is the difference between changeset version and changeset publish?](#69-what-is-the-difference-between-changeset-version-and-changeset-publish)
- [70: How do you run a pre-release with Changesets?](#70-how-do-you-run-a-pre-release-with-changesets)
- [71: What does release-please put in a release pull request?](#71-what-does-release-please-put-in-a-release-pull-request)
- [72: How do you configure release-please with a manifest file?](#72-how-do-you-configure-release-please-with-a-manifest-file)
- [73: How do semantic-release, Changesets and release-please differ in who decides the version?](#73-how-do-semantic-release-changesets-and-release-please-differ-in-who-decides-the-version)
- [74: How do you mark a function as deprecated in JavaScript?](#74-how-do-you-mark-a-function-as-deprecated-in-javascript)
- [75: How do you warn at runtime about a deprecated API in Node.js?](#75-how-do-you-warn-at-runtime-about-a-deprecated-api-in-nodejs)
- [76: How do you deprecate an option without breaking callers?](#76-how-do-you-deprecate-an-option-without-breaking-callers)
- [77: How do you ship a breaking change safely in a library?](#77-how-do-you-ship-a-breaking-change-safely-in-a-library)
- [78: What should a migration guide contain?](#78-what-should-a-migration-guide-contain)
- [79: How does a codemod help users upgrade?](#79-how-does-a-codemod-help-users-upgrade)
- [80: How do you backport a bug fix to an older release branch?](#80-how-do-you-backport-a-bug-fix-to-an-older-release-branch)
- [81: When do you use cherry-pick in release work, and what are its risks?](#81-when-do-you-use-cherry-pick-in-release-work-and-what-are-its-risks)
- [82: How do you name and protect release branches?](#82-how-do-you-name-and-protect-release-branches)
- [83: How do you create and push a signed annotated tag?](#83-how-do-you-create-and-push-a-signed-annotated-tag)
- [84: How do you create a GitHub release from a tag?](#84-how-do-you-create-a-github-release-from-a-tag)
- [85: What is npm provenance, and how do you publish with it?](#85-what-is-npm-provenance-and-how-do-you-publish-with-it)
- [86: What is trusted publishing on npm, and why use it?](#86-what-is-trusted-publishing-on-npm-and-why-use-it)
- [87: How do npm workspaces help release a monorepo?](#87-how-do-npm-workspaces-help-release-a-monorepo)
- [88: What is the difference between fixed and independent versioning in a monorepo?](#88-what-is-the-difference-between-fixed-and-independent-versioning-in-a-monorepo)
- [89: How do linked packages work in Changesets?](#89-how-do-linked-packages-work-in-changesets)
- [90: How do you release only the packages that changed in a monorepo?](#90-how-do-you-release-only-the-packages-that-changed-in-a-monorepo)
- [91: What does the ignore option do in the Changesets config?](#91-what-does-the-ignore-option-do-in-the-changesets-config)
- [92: How do you keep changesets consistent when people write them by hand?](#92-how-do-you-keep-changesets-consistent-when-people-write-them-by-hand)
- [93: How do you handle a bad release that has already reached npm users?](#93-how-do-you-handle-a-bad-release-that-has-already-reached-npm-users)
- [94: Why is unpublishing a package from npm risky?](#94-why-is-unpublishing-a-package-from-npm-risky)
- [95: How do you fix a wrong version that was published by mistake?](#95-how-do-you-fix-a-wrong-version-that-was-published-by-mistake)
- [96: How do you handle peer dependency warnings after a major upgrade?](#96-how-do-you-handle-peer-dependency-warnings-after-a-major-upgrade)
- [97: How do you update one package in the lockfile without changing the others?](#97-how-do-you-update-one-package-in-the-lockfile-without-changing-the-others)
- [98: How do you handle a vulnerable indirect dependency?](#98-how-do-you-handle-a-vulnerable-indirect-dependency)
- [99: How do you find out why a package is in the install tree?](#99-how-do-you-find-out-why-a-package-is-in-the-install-tree)
- [100: How do you make sure a git tag matches the version in package.json before publishing?](#100-how-do-you-make-sure-a-git-tag-matches-the-version-in-packagejson-before-publishing)

### Advanced Questions (101-150)

- [101: How does npm pick a version when two ranges overlap?](#101-how-does-npm-pick-a-version-when-two-ranges-overlap)
- [102: What does the integrity field in the lockfile protect against?](#102-what-does-the-integrity-field-in-the-lockfile-protect-against)
- [103: How does the lockfile version field affect upgrades?](#103-how-does-the-lockfile-version-field-affect-upgrades)
- [104: What is Corepack and how does it help with releases?](#104-what-is-corepack-and-how-does-it-help-with-releases)
- [105: How do you handle a lockfile merge conflict?](#105-how-do-you-handle-a-lockfile-merge-conflict)
- [106: How do you make a release reproducible from a tag?](#106-how-do-you-make-a-release-reproducible-from-a-tag)
- [107: What is the difference between a release tag and a branch-based release?](#107-what-is-the-difference-between-a-release-tag-and-a-branch-based-release)
- [108: How does semantic-release decide which commit range to read?](#108-how-does-semantic-release-decide-which-commit-range-to-read)
- [109: How do you set up semantic-release in a monorepo?](#109-how-do-you-set-up-semantic-release-in-a-monorepo)
- [110: What are the trade-offs between Changesets and semantic-release for a library?](#110-what-are-the-trade-offs-between-changesets-and-semantic-release-for-a-library)
- [111: What is a canary or snapshot release?](#111-what-is-a-canary-or-snapshot-release)
- [112: How do you publish to a private npm registry from CI?](#112-how-do-you-publish-to-a-private-npm-registry-from-ci)
- [113: What is the risk of the prepublish scripts during a release?](#113-what-is-the-risk-of-the-prepublish-scripts-during-a-release)
- [114: How do you check what a published tarball contains?](#114-how-do-you-check-what-a-published-tarball-contains)
- [115: How do you handle a breaking change that is hidden in a dependency upgrade?](#115-how-do-you-handle-a-breaking-change-that-is-hidden-in-a-dependency-upgrade)
- [116: How do you test a library against the versions of its peers?](#116-how-do-you-test-a-library-against-the-versions-of-its-peers)
- [117: What is the export map in package.json and why does it matter for versioning?](#117-what-is-the-export-map-in-packagejson-and-why-does-it-matter-for-versioning)
- [118: How do you write a deprecation path for a removed export in an exports map?](#118-how-do-you-write-a-deprecation-path-for-a-removed-export-in-an-exports-map)
- [119: How do you know which versions of a package are safe to remove from the registry index?](#119-how-do-you-know-which-versions-of-a-package-are-safe-to-remove-from-the-registry-index)
- [120: What are the tradeoffs of dist-tags for stable and beta channels?](#120-what-are-the-tradeoffs-of-dist-tags-for-stable-and-beta-channels)
- [121: How does semantic-release handle maintenance branches?](#121-how-does-semantic-release-handle-maintenance-branches)
- [122: What is the role of GitHub release environments and protected tags?](#122-what-is-the-role-of-github-release-environments-and-protected-tags)
- [123: How do you avoid publishing secrets in a package?](#123-how-do-you-avoid-publishing-secrets-in-a-package)
- [124: Why might a release go out with the wrong version even when tooling is correct?](#124-why-might-a-release-go-out-with-the-wrong-version-even-when-tooling-is-correct)
- [125: How do you handle release notes for a security fix that should not be public yet?](#125-how-do-you-handle-release-notes-for-a-security-fix-that-should-not-be-public-yet)
- [126: What is a GitHub security advisory and how does it link to a release?](#126-what-is-a-github-security-advisory-and-how-does-it-link-to-a-release)
- [127: How do you choose which versions an audit fix should target?](#127-how-do-you-choose-which-versions-an-audit-fix-should-target)
- [128: What does it mean that a semver range can change the install in a breaking way?](#128-what-does-it-mean-that-a-semver-range-can-change-the-install-in-a-breaking-way)
- [129: How do you run tests against the next major of a dependency without changing your range?](#129-how-do-you-run-tests-against-the-next-major-of-a-dependency-without-changing-your-range)
- [130: How do you handle two packages in the same release that depend on each other?](#130-how-do-you-handle-two-packages-in-the-same-release-that-depend-on-each-other)
- [131: What is a version range that is too wide and why is it a problem for a library?](#131-what-is-a-version-range-that-is-too-wide-and-why-is-it-a-problem-for-a-library)
- [132: How does npm treat a dependency range that points to a git URL or a tarball?](#132-how-does-npm-treat-a-dependency-range-that-points-to-a-git-url-or-a-tarball)
- [133: How do you migrate from an old major version of a tool without breaking the release process?](#133-how-do-you-migrate-from-an-old-major-version-of-a-tool-without-breaking-the-release-process)
- [134: What is a release train?](#134-what-is-a-release-train)
- [135: How do you measure release health?](#135-how-do-you-measure-release-health)
- [136: How do you write a release checklist that actually helps?](#136-how-do-you-write-a-release-checklist-that-actually-helps)
- [137: How do you roll back a bad release in a service that uses semver internally?](#137-how-do-you-roll-back-a-bad-release-in-a-service-that-uses-semver-internally)
- [138: How do you handle a database migration in a breaking release?](#138-how-do-you-handle-a-database-migration-in-a-breaking-release)
- [139: What is the difference between an API version and a package version?](#139-what-is-the-difference-between-an-api-version-and-a-package-version)
- [140: How do you version a GraphQL or REST API without breaking clients?](#140-how-do-you-version-a-graphql-or-rest-api-without-breaking-clients)
- [141: How do you handle versioning for a shared TypeScript types package?](#141-how-do-you-handle-versioning-for-a-shared-typescript-types-package)
- [142: What does the exports map say about the build output in a monorepo release?](#142-what-does-the-exports-map-say-about-the-build-output-in-a-monorepo-release)
- [143: How do you keep a changelog accurate for a monorepo with many packages?](#143-how-do-you-keep-a-changelog-accurate-for-a-monorepo-with-many-packages)
- [144: How do you handle a release that depends on an unreleased upstream fix?](#144-how-do-you-handle-a-release-that-depends-on-an-unreleased-upstream-fix)
- [145: How do you decide between a patch release and a minor release for a performance fix?](#145-how-do-you-decide-between-a-patch-release-and-a-minor-release-for-a-performance-fix)
- [146: What happens to the lockfile when you publish a library with a lockfile in git?](#146-what-happens-to-the-lockfile-when-you-publish-a-library-with-a-lockfile-in-git)
- [147: How do you handle a semver policy in a company with many internal packages?](#147-how-do-you-handle-a-semver-policy-in-a-company-with-many-internal-packages)
- [148: How do you measure whether a semver bump was correct after the fact?](#148-how-do-you-measure-whether-a-semver-bump-was-correct-after-the-fact)
- [149: What are the main risks of automatic dependency update bots in a release process?](#149-what-are-the-main-risks-of-automatic-dependency-update-bots-in-a-release-process)
- [150: How would you design a release process for a new library from scratch?](#150-how-would-you-design-a-release-process-for-a-new-library-from-scratch)

---

# Easy Questions (1-50)

## 1: What is semantic versioning?

Semantic versioning, or SemVer, is a way to number releases so the version number tells users what kind of change they are getting. A version has three numbers in the form MAJOR.MINOR.PATCH, for example 4.2.1. The rules are in the SemVer 2.0.0 spec, and npm, Cargo and many other package managers follow them.

## 2: What do the three parts of a version number mean?

- MAJOR goes up for incompatible changes to the public API.
- MINOR goes up when you add features in a backward compatible way.
- PATCH goes up for backward compatible bug fixes.

When MAJOR goes up, MINOR and PATCH reset to 0. When MINOR goes up, PATCH resets to 0. For example, 1.4.2 becomes 2.0.0 after a breaking change, and 1.4.2 becomes 1.5.0 after a new feature.

## 3: When should the patch number go up?

Bump the patch number when you fix a bug and callers do not need to change their code. For example, 1.4.2 becomes 1.4.3 after a fix to a date parser that returned the wrong day for leap years. The public API stays the same.

## 4: When should the minor number go up?

Bump the minor number when you add something new that old code can ignore. New functions, new exports, new optional parameters and new options all count. For example, 1.4.3 becomes 1.5.0 after you add a `formatCurrency` helper. The patch number goes back to 0.

## 5: When should the major number go up?

Bump the major number when you make a change that can break existing callers. Common cases are removing or renaming an export, changing a return type, or changing a default that callers rely on. For example, 1.5.0 becomes 2.0.0 when you remove a deprecated function. Some teams also treat dropping an old Node.js version as a major change.

## 6: What does a version that starts with 0 mean?

Versions in the 0.y.z form are for initial development. The SemVer spec says anything may change at any time, so the public API is not stable yet. Many projects still treat a minor bump in 0.x as a place for breaking changes. npm's caret rule is stricter for 0.x versions, so `^0.2.3` only allows 0.2.x patches, not 0.3.0.

## 7: Why does version 1.0.0 matter?

Version 1.0.0 is the first release that defines the public API. From that point on, the full SemVer rules apply, and a breaking change needs a major bump. Before 1.0.0, the project can still change its API in minor releases, and users should expect that.

## 8: What is a pre-release version?

A pre-release is a version with a label after a hyphen, such as `2.0.0-beta.1` or `2.0.0-rc.2`. It is unstable and comes before the normal version, so `2.0.0-rc.2` is lower than `2.0.0`. npm range checks skip pre-release versions unless the range names a pre-release on the same major, minor and patch numbers. That keeps unstable builds away from normal installs.

## 9: What is build metadata, and does it change version order?

Build metadata comes after a plus sign, for example `1.0.0+20260110.git5f2a9c`. It can hold a build date, a CI job number or a commit hash. The SemVer spec says it must be ignored when comparing versions, so `1.0.0+a` and `1.0.0+b` have the same precedence.

## 10: How are pre-release versions sorted?

SemVer compares the dot-separated parts of the pre-release label one by one. Numbers compare as numbers, text compares as text, numbers rank lower than text, and a shorter label ranks lower when the parts before it match. This is the full order:

```text
1.0.0-alpha
1.0.0-alpha.1
1.0.0-alpha.beta
1.0.0-beta
1.0.0-beta.2
1.0.0-beta.11
1.0.0-rc.1
1.0.0
```

You can check it with the `semver` package:

```js
import semver from "semver";

console.log(semver.lt("1.0.0-beta.2", "1.0.0-beta.11")); // true, because 2 is less than 11
```

## 11: What is a release candidate, and how is it different from a beta?

A release candidate (`rc`) is a build you believe is ready to ship. You test it, and if no blocking bugs turn up, you publish the same code as the normal version with no label. A beta is earlier. It is for wider testing, and the code can still change a lot before the stable release.

## 12: What does the caret range in npm mean?

A caret range allows any change that does not change the first non-zero number. `^1.2.3` means `>=1.2.3 <2.0.0`, so `1.9.0` matches and `2.0.0` does not. For `^0.2.3`, the range is `>=0.2.3 <0.3.0`. For `^0.0.3`, only `0.0.3` matches.

```json
{
  "dependencies": {
    "lodash": "^4.17.21"
  }
}
```

## 13: What does the tilde range in npm mean?

A tilde range allows patch-level changes only. `~1.2.3` means `>=1.2.3 <1.3.0`, and `~1.2` means `>=1.2.0 <1.3.0`. `~1` means `>=1.0.0 <2.0.0`. The tilde rule is stricter than the caret rule, so it is a common choice for teams that want fewer surprises from minor updates.

## 14: What do the star and x wildcards mean in npm?

A star (`*`) or `x` matches any version. A pattern like `1.x` or `1.*` matches any `1.y.z` version. Wildcards are fine for quick tests, but they make installs unpredictable in real projects. A hyphen range such as `1.2.3 - 2.3.4` is inclusive on both ends.

## 15: What is the difference between an exact version and a range?

An exact version such as `"4.17.21"` installs that version and nothing else. A range such as `"^4.17.21"` lets npm pick any version that matches, which is useful for libraries that need to work with other packages. Apps often pin exact versions, or rely on the lockfile to keep installs the same.

```bash
npm install --save-exact lodash@4.17.21
```

## 16: What is package-lock.json for?

The lockfile records the exact version of every package in the install tree, including indirect dependencies, along with an integrity hash for each one. When someone runs `npm ci` or `npm install` with the lockfile present, they get the same tree on every machine. Without it, npm resolves ranges again and may pick newer versions.

## 17: Should you commit package-lock.json to git?

For applications, yes. The lockfile makes builds and tests repeatable, and it shows exactly what shipped. For libraries, many teams also commit it so their own CI and local setups match. Consumers of a published library do not use its lockfile, so you should still treat the ranges in `package.json` as the contract with users. Never edit the lockfile by hand.

## 18: What is the difference between npm install and npm ci?

`npm ci` installs exactly what the lockfile says. It deletes `node_modules` first, fails if `package.json` and the lockfile do not match, and does not change either file. `npm install` can add packages and update the lockfile. Use `npm ci` in CI pipelines and `npm install` when you change dependencies.

```bash
npm ci          # CI: clean, exact install
npm install     # local: add or change dependencies
```

## 19: What does npm update do?

`npm update` moves each package to the newest version that still fits the range in `package.json`, then rewrites the lockfile. It does not cross a range boundary. A caret range like `^4.17.21` will not move to 5.0.0. To jump to a new major version, you change the range yourself, for example with `npm install lodash@latest`.

## 20: How do you find packages that have newer versions?

Run `npm outdated`. It prints three columns: the version installed, the highest version that matches your range (wanted), and the newest version published (latest). Use the output to decide which updates are safe to take now and which need a range change.

```bash
npm outdated
```

## 21: What is a git tag, and why do release teams use one?

A git tag is a name that points to one commit. Unlike a branch, a tag does not move when new commits arrive. Release teams tag each release, for example `v1.4.2`, so they can find exactly what shipped, check it out later, and compare it with newer code.

## 22: What is the difference between a lightweight tag and an annotated tag?

A lightweight tag is only a name for a commit. An annotated tag is a full git object that stores the tagger, the date, a message, and an optional signature. Use annotated tags for releases because they keep that information with the tag.

```bash
git tag -a v1.4.2 -m "Release 1.4.2"
git push origin v1.4.2
```

## 23: What is a changelog?

A changelog is a file, usually `CHANGELOG.md`, that lists the notable changes in each version. Users read it to see what is new, what broke, and what they need to do. It is written for people, so it is shorter and clearer than a raw git log.

## 24: What is Keep a Changelog?

Keep a Changelog is a common format for changelog files. The newest version is at the top, and each version has sections such as Added, Changed, Deprecated, Removed, Fixed and Security. An Unreleased section at the top collects changes that are not released yet. The format is described at keepachangelog.com.

## 25: What are Conventional Commits?

Conventional Commits is a commit message format: a type, an optional scope, a short description, and optional body and footers. For example, `feat(auth): add refresh token rotation`. Tools can read these messages to pick the next version number and to write the changelog.

## 26: Which commit types cause a minor or patch release?

A `feat` commit usually causes a minor release, and a `fix` commit usually causes a patch release. Types such as `docs`, `chore`, `test`, `ci`, `build`, `refactor` and `style` usually cause no release at all. Tools differ on `perf`, which many treat as a patch. Check the rules of your tool, because the defaults are not the same everywhere.

## 27: How do you mark a breaking change in a Conventional Commit?

Add an exclamation mark after the type or scope, or add a `BREAKING CHANGE:` footer. Either one means the next release is a major version.

```text
feat(api)!: drop support for v1 endpoints

BREAKING CHANGE: clients must call /v2 instead of /v1.
```

## 28: What does npm version patch do?

It increases the patch number in `package.json` and `package-lock.json`. By default it also creates a git commit with the new version as its message and a tag such as `v1.4.3`. It stops if the git working tree has uncommitted changes, unless you pass `--force`. Pass `--no-git-tag-version` if you want the version bump without git steps.

```bash
npm version patch
npm version minor --no-git-tag-version
```

## 29: What is a dist-tag on npm?

A dist-tag is a label that points to one published version of a package. The tag `latest` is what `npm install pkg` uses when you give no version. Other common tags are `beta` and `next`. Users can install a tagged version with `npm install pkg@beta`.

```bash
npm dist-tag ls my-lib
npm dist-tag add my-lib@2.0.0-beta.1 beta
```

## 30: How do you publish a pre-release so it does not take the latest tag?

Set the version to the pre-release, then publish with a tag other than `latest`. This way, normal installs keep getting the stable version.

```bash
npm version 2.0.0-beta.1 --no-git-tag-version
npm publish --tag beta
```

## 31: What is a release branch?

A release branch holds the code for one release line, such as `release/2.x`. Teams use it for patch fixes and security fixes to version 2 while `main` moves on to version 3 work. It lets a team ship fixes to older users without bringing in new features.

## 32: What is the difference between a release and a deployment?

A release is a versioned, named set of changes, such as a git tag, a package on npm or a GitHub release with notes. A deployment puts code into an environment such as production. You can deploy code without releasing a version, for example behind a feature flag. You can also publish a library version that no service has deployed yet.

## 33: What is calendar versioning?

Calendar versioning, or CalVer, uses dates in the version number, such as `2026.12.1` or `26.12`. Ubuntu uses the `YY.MM` form. It tells users when a release came out, but it does not say whether the release is breaking. Teams that use CalVer often publish on a fixed schedule.

## 34: What does the engines field in package.json do?

The `engines` field lists the Node.js or npm versions a package supports. npm warns when an install does not match, and it fails if the project sets `engine-strict`. Raising the minimum Node.js version is a change that users feel, so many teams treat it as a major change.

```json
{
  "engines": {
    "node": ">=20"
  }
}
```

## 35: What is semantic-release?

semantic-release is a tool that runs in CI after changes merge to a release branch such as `main`. It reads the commit messages since the last release, works out the next version, writes release notes, publishes to npm, and creates a git tag and a GitHub release. Teams that use it never bump the version by hand.

## 36: What is Changesets?

Changesets is a tool for libraries and monorepos. A contributor runs `npx changeset` and writes a small markdown file that names each changed package and the size of the change, such as minor or major. A later command reads those files, bumps the versions, and writes the changelog entries.

## 37: What is release-please?

release-please is a tool from Google that reads Conventional Commits on the default branch. It keeps an open release pull request that shows the next version and the changelog. When someone merges that pull request, the tool creates the git tag and the GitHub release.

## 38: How do you deprecate a version on npm?

Use `npm deprecate` with a version range and a message. Anyone who installs a matching version sees the message as a warning. The version stays published and still installs, so this is a notice, not a removal.

```bash
npm deprecate "my-lib@1.x" "Version 1 is no longer supported. Upgrade to 2.x."
```

## 39: What is a breaking change in a library?

A breaking change is any change that makes code that used to work fail, behave differently, or stop compiling. Examples are removing an export, renaming an option, changing a return type, and changing a default value. Adding a new required parameter is also breaking, even though it looks small.

## 40: What is the difference between publishing and releasing?

Publishing is the technical step of uploading a package to a registry, such as `npm publish`. A release is the whole act of making a version official. That includes choosing the version number, writing the changelog and release notes, tagging the commit, and telling users. You can publish without a proper release, but that is a common source of confusion.

## 41: What is the semver package used for?

`semver` is the official npm package for parsing, comparing and matching version numbers. npm itself uses it. Use it in scripts, tests or build tools that need to check versions.

```js
import semver from "semver";

semver.valid("1.2.3"); // '1.2.3'
semver.gt("2.0.0", "1.9.9"); // true
semver.satisfies("1.4.0", "^1.2.0"); // true
semver.inc("1.2.3", "minor"); // '1.3.0'
```

## 42: What is a monorepo?

A monorepo is one git repository that holds many packages or apps, usually with a shared tool setup. Releases in a monorepo need to decide which packages changed, what version each one gets, and whether they are released together or on their own. npm workspaces, Turborepo, Nx and pnpm workspaces are common ways to manage this.

## 43: What does "private": true in package.json do?

It tells npm to refuse to publish that package. Teams set it on the root of a monorepo and on apps that should never reach the registry. It does not change how the package installs locally.

```json
{
  "name": "my-app",
  "private": true
}
```

## 44: What does the files field in package.json do?

The `files` field lists the files and folders that go into the published package. Anything not listed, and not matched by the always-included files such as `package.json`, is left out. Check it before each release, because a wrong `files` list can publish test data or leave out the built code.

```json
{
  "files": ["dist", "README.md"]
}
```

## 45: What is the difference between a changelog entry and release notes?

A changelog entry is a short, permanent record in the changelog file for one version. Release notes are the text shown on a release page, such as on GitHub, and they can add context, upgrade steps and thanks to contributors. Many teams generate both from the same source, but they serve different readers.

## 46: Why should you not move a git tag after you push it?

Other people and build systems may already have fetched that tag and built from it. Moving it means the same name now points to different code, so builds stop being reproducible. If a release is wrong, publish a new patch version instead.

## 47: What does the npm version command's preid option do?

The `--preid` option sets the label used by pre-release bumps. Starting from `1.2.3`, `npm version prerelease --preid=beta` gives `1.2.4-beta.0`, and running it again gives `1.2.4-beta.1`. Without `--preid`, the label is just a number, such as `1.2.4-0`.

```bash
npm version prerelease --preid=beta --no-git-tag-version
```

## 48: What does npm publish need to succeed?

You need to be logged in with an account that can publish to the package name or scope, and the version must not already exist on the registry. The package must pass the checks npm runs, such as a valid `name` and `version` in `package.json`. For a scoped public package, you also need `--access public` the first time.

```bash
npm login
npm publish --access public
```

## 49: What happens if you try to publish a version that already exists?

npm rejects the publish with an error that says the version is already taken. The registry does not allow overwriting a published version, so you must bump the version and publish again. This rule is why release tools always move the version number before they publish.

## 50: What is the difference between a version and a tag in git and npm?

In git, a tag is a fixed name for a commit. In npm, a version is an immutable release of the package, and a dist-tag is a movable label such as `latest` that points at one version. You can move a dist-tag to fix which version a label points at, but you cannot change what a version contains.

# Moderate Questions (51-100)

## 51: How do you sort a list of versions in Node.js?

The `semver` package has `semver.sort`, which sorts ascending, and `semver.rsort`, which sorts descending. Both follow SemVer precedence, so `1.10.0` comes after `1.9.0`. Plain string sorting gets this wrong.

```js
import semver from "semver";

const versions = ["1.10.0", "1.9.0", "1.2.0-beta.1", "1.2.0"];
console.log(semver.rsort(versions));
// [ '1.10.0', '1.9.0', '1.2.0', '1.2.0-beta.1' ]
```

## 52: How does semver.satisfies treat pre-release versions?

By default, `semver.satisfies` returns false for a pre-release version unless the range has a pre-release on the same major, minor and patch numbers. So `semver.satisfies('2.0.0-beta.1', '^1.0.0')` is false, and `semver.satisfies('2.0.0-beta.1', '>=2.0.0-alpha')` is true. The `includePrerelease` option changes this rule when you need it.

```js
import semver from "semver";

semver.satisfies("2.0.0-beta.1", "^1.0.0"); // false
semver.satisfies("2.0.0-beta.1", "^1.0.0", { includePrerelease: true }); // true
```

## 53: How do you read the current version inside your code without hard-coding it?

Import `package.json` with an import attribute in ES modules. Node.js 22 and later need the `with` form, and Node.js 24 accepts it too. This keeps the version in one place, so a release bump updates the value everywhere it is used.

```js
import pkg from "./package.json" with { type: "json" };

console.log(`my-app v${pkg.version}`);
```

## 54: How do you install the latest beta of a package?

Install the tag name with `@`. Most packages publish betas under the `beta` tag, so `npm install my-lib@beta` gets the newest beta. The `latest` tag is never changed by this command, so your app keeps the stable version for everyone else.

```bash
npm install my-lib@beta
npm install my-lib@next
```

## 55: How do you pin one package to an exact version and confirm it?

Use `--save-exact` (or `-E`) when you install. npm then writes the version without a caret, and the lockfile records it. You can check the result with `npm ls`.

```bash
npm install --save-exact lodash@4.17.21
npm ls lodash
```

## 56: What does the overrides field in package.json do?

The `overrides` field forces npm to use a specific version of a package wherever it appears in the tree, including in packages you do not install directly. This is the usual fix when an indirect dependency has a security problem and its maintainer has not released a fix yet. Keep the override in place only until the parent package updates.

```json
{
  "overrides": {
    "minimist": "1.2.8"
  }
}
```

## 57: What does npm dedupe do?

`npm dedupe` looks for places where the tree has two copies of a package and tries to merge them into one version that satisfies every range. Fewer copies mean a smaller install and fewer surprises with `instanceof` checks. It only changes the lockfile when a shared version fits all the ranges.

```bash
npm dedupe
```

## 58: What is the difference between dependencies and peerDependencies in a library?

`dependencies` are installed with your library, so each user gets a private copy. `peerDependencies` say that the host project must provide the package, such as React for a React component library. The host controls the version, so a peer range has to be wide enough for the versions your users run.

```json
{
  "peerDependencies": {
    "react": ">=18"
  }
}
```

## 59: Why is a peer dependency range a release risk?

If you narrow a peer range, such as changing `>=18` to `^19.0.0`, users on React 18 get an install error or warning after they upgrade your library. That change breaks users even though your code did not change. Treat a narrower peer range as a breaking change.

## 60: What is the difference between dependencies and devDependencies when publishing?

npm installs `devDependencies` only in your own project. A consumer who installs your library does not get them. Put build tools, test runners and type checkers in `devDependencies`. If your published code needs a package at run time, it belongs in `dependencies`, even if you only use it during development.

## 61: How do you set up commitlint with husky?

Install `@commitlint/cli` and `@commitlint/config-conventional`, add a config file that extends the conventional config, and run commitlint from a `commit-msg` hook. Husky version 9 uses a `.husky` folder and `npx husky init` to create hooks. Commits that break the format are rejected before they reach git history.

```bash
npm install -D @commitlint/cli @commitlint/config-conventional husky
npx husky init
echo "npx --no -- commitlint --edit \$1" > .husky/commit-msg
```

```js
// commitlint.config.js
export default {
  extends: ["@commitlint/config-conventional"],
};
```

## 62: How do you set up a beta channel with semantic-release?

Add a branch entry with `prerelease` set in the release config. Commits merged to the `beta` branch then publish pre-release versions such as `2.0.0-beta.1`, and the npm tag comes from the branch name. The stable branch, `main`, keeps publishing normal versions.

```js
// release.config.js
export default {
  branches: ["main", { name: "beta", prerelease: true }],
};
```

## 63: What does the commit analyzer plugin do in semantic-release?

`@semantic-release/commit-analyzer` reads the commits since the last release and decides the change level: major, minor, patch or none. It uses Conventional Commits rules by default, and you can change the mapping with `releaseRules`. The release notes plugin then uses the same commits to write the notes.

## 64: Why does semantic-release need the full git history in CI?

semantic-release finds the last release tag and reads every commit after it. A shallow clone may not have the tag or the commits, so it cannot work out the next version. Set `fetch-depth: 0` in the checkout step of your CI config.

```yaml
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
```

## 65: How do you test a semantic-release setup without publishing?

Run it with `--dry-run`. It goes through the analysis and prints the version it would release, without publishing to npm or creating a GitHub release.

```bash
npx semantic-release --dry-run
```

## 66: What does changeset add do?

`npx changeset add` opens a short prompt. You pick the packages that changed and the size of each change, then write a summary. The command creates a markdown file in the `.changeset` folder with a random name, and that file is committed with your change.

## 67: What goes in a changeset file?

A changeset file has front matter that names each package and its bump type, followed by a plain summary for the changelog. The summary is what users read, so write it for them.

```md
---
"my-lib": minor
"my-cli": patch
---

Add a `--json` flag to the output command. Fix a crash when the config file is empty.
```

## 68: What does changeset version do?

It reads all the changeset files, works out the new version for each package, applies the bumps to `package.json` files, writes the changelog entries, and deletes the changeset files it used. It also updates the versions of internal packages that depend on the changed ones. It does not publish anything.

```bash
npx changeset version
```

## 69: What is the difference between changeset version and changeset publish?

`changeset version` changes the version numbers and changelogs in the repo, usually in a pull request that someone reviews. `changeset publish` runs later, checks each package against the registry, and publishes only the versions that are not there yet. Keeping the two steps apart lets a team review the release before it goes out.

```bash
npx changeset version
npx changeset publish
```

## 70: How do you run a pre-release with Changesets?

Enter pre-release mode with `changeset pre enter beta`. Later `changeset version` runs then give pre-release versions such as `2.0.0-beta.0`, and the packages publish under the `beta` tag. Run `changeset pre exit` when you are ready for the stable release.

```bash
npx changeset pre enter beta
npx changeset version
npx changeset pre exit
```

## 71: What does release-please put in a release pull request?

release-please opens or updates a pull request with the new version in the manifest, the version bumps in the package files, and the changelog entries generated from Conventional Commits since the last release. Nothing is published until someone merges that pull request. After the merge, the tool creates the tag and the GitHub release.

## 72: How do you configure release-please with a manifest file?

Create `release-please-config.json` with one entry per package, and `.release-please-manifest.json` with the current version of each package. The manifest is the file the tool updates after each release, so keep it in git. The GitHub Action reads both files.

```json
{
  "packages": {
    ".": {
      "release-type": "node",
      "changelog-path": "CHANGELOG.md"
    }
  }
}
```

```json
{
  ".": "1.4.2"
}
```

## 73: How do semantic-release, Changesets and release-please differ in who decides the version?

semantic-release decides the version on its own from the commit messages, so the release happens right after a merge. release-please also reads commit messages, but it waits for a person to merge the release pull request. Changesets uses files that contributors write by hand, so the people who make the change pick the bump type. Teams with strict commit rules often choose semantic-release or release-please, while libraries with many contributors often choose Changesets.

## 74: How do you mark a function as deprecated in JavaScript?

Add a `@deprecated` JSDoc tag above the function. Editors such as VS Code show the function with a strike-through and display the message. The tag is a hint for developers, so pair it with a runtime warning or a changelog note if callers may miss it.

```js
/**
 * @deprecated Use formatDate instead. Removed in 3.0.0.
 */
export function fmtDate(value) {
  return formatDate(value);
}
```

## 75: How do you warn at runtime about a deprecated API in Node.js?

Call `process.emitWarning` with a deprecation type and a code. Node.js prints the warning to stderr, and a user can silence all deprecation warnings with the `--no-deprecation` flag. For built-in APIs, Node.js uses codes such as DEP0005 for `new Buffer()`.

```js
export function legacyParse(input) {
  process.emitWarning("legacyParse is deprecated. Use parse instead.", {
    type: "DeprecationWarning",
    code: "MYLIB_DEP001",
  });
  return parse(input);
}
```

## 76: How do you deprecate an option without breaking callers?

Keep accepting the old option, map it to the new one, and warn when it is used. Document the change in the changelog and in the release notes, and name the release where it will be removed. Remove it only in a major release, after callers have had a full minor cycle to move.

```js
export function connect(options = {}) {
  if (options.timeout !== undefined) {
    process.emitWarning(
      "The timeout option is deprecated. Use requestTimeout.",
      "DeprecationWarning",
    );
    options.requestTimeout ??= options.timeout;
  }
  return createClient(options);
}
```

## 77: How do you ship a breaking change safely in a library?

Plan it in the minor releases before the major one. Add the new API first, mark the old one as deprecated with a warning, and write the migration guide. Give users a clear date or version when the old API is removed, then ship the removal in the next major release. Users who read the warnings have time to fix their code.

## 78: What should a migration guide contain?

It should list each breaking change, show the old and new code side by side, explain why the change was made, and give the exact steps for each case. It should also name any tool or codemod that helps and say what happens to the old API. Keep it in the repo with the docs, and link to it from the release notes.

## 79: How does a codemod help users upgrade?

A codemod is a script that rewrites source code automatically. For a rename, it can find every call to the old name and change it to the new one. Tools such as jscodeshift let you write these transforms in JavaScript, and shipping one with a major release removes most of the manual work for users.

```bash
npx jscodeshift -t ./codemods/rename-format-date.js src/
```

## 80: How do you backport a bug fix to an older release branch?

Fix the bug on `main` first, then cherry-pick the commit onto the release branch, run the tests there, and release a patch version from that branch. Some teams make the fix on the release branch and then merge it forward. Either way, the older branch gets a new patch version and the fix is recorded in its changelog.

```bash
git checkout release/1.x
git cherry-pick -x <commit-sha>
git push origin release/1.x
```

## 81: When do you use cherry-pick in release work, and what are its risks?

Cherry-pick copies one commit onto another branch. Use it for a small fix that must reach an older release line. The risk is drift: the two branches now have the same change under different hashes, so later merges can conflict or repeat work. The `-x` flag adds the original commit hash to the message, which makes the history easier to read.

## 82: How do you name and protect release branches?

A common pattern is `release/1.x` or `release/1.4` for each maintained line. Protect these branches the same way as `main`, so only reviewed changes land on them. Delete a release branch only when that version line is no longer supported, and say so in the docs first.

## 83: How do you create and push a signed annotated tag?

Use `git tag -s` to sign the tag with your GPG or SSH key. Push the tag by name, because `git push` alone does not send tags. Signed tags let users check that the release came from the maintainer.

```bash
git tag -s v2.0.0 -m "Release 2.0.0"
git push origin v2.0.0
```

## 84: How do you create a GitHub release from a tag?

Use the `gh` CLI. The `--generate-notes` flag builds the notes from merged pull requests since the last release, and you can add your own notes with `--notes-file`. Prefer the CLI in scripts because it needs no extra setup.

```bash
gh release create v2.0.0 --title "v2.0.0" --generate-notes
```

## 85: What is npm provenance, and how do you publish with it?

Provenance is a signed record that links a published package to the source repo, commit and CI build that made it. Consumers can check it to confirm the tarball came from the build they expect. Publish with `npm publish --provenance` from a CI system that supports it, such as GitHub Actions with the right permissions.

```bash
npm publish --provenance --access public
```

## 86: What is trusted publishing on npm, and why use it?

Trusted publishing lets a CI workflow publish to npm with a short-lived identity token instead of a long-lived npm token stored as a secret. The registry checks that the publish came from the workflow you approved. This lowers the risk of a leaked token. Check the npm docs for the current setup steps, since the settings change over time.

## 87: How do npm workspaces help release a monorepo?

Workspaces let one repo hold several packages that link to each other on disk. Installing once at the root sets up every package, and internal dependencies resolve to the local copy. Release tools can then read the workspace list to find each package and its version.

```json
{
  "private": true,
  "workspaces": ["packages/*"]
}
```

## 88: What is the difference between fixed and independent versioning in a monorepo?

Fixed versioning gives every package the same version number, so a release bumps them all together. Independent versioning lets each package have its own version and release on its own schedule. Fixed works well for a suite of tightly coupled packages. Independent suits packages with different users and different release rhythms.

## 89: How do linked packages work in Changesets?

Linked packages keep their version bumps in step, but only when both are being released. If `ui` and `theme` are linked and only `ui` changes, `theme` keeps its version. If both change, they use the higher bump type and the same new version. Use `linked` when packages must match for a set of changes, and `fixed` when they must always share one version.

```json
{
  "linked": [["ui", "theme"]]
}
```

## 90: How do you release only the packages that changed in a monorepo?

Changesets does this by default, since only packages named in a changeset get a new version. In other tools, you can compare git history since the last tag for each package folder. The key point is that a package with no changes should not get a release, so users do not see empty version bumps.

## 91: What does the ignore option do in the Changesets config?

`ignore` lists packages that should not get changesets or version bumps, such as an example app or a docs site. A changeset that names only ignored packages is an error. Use `ignore` for packages that never publish, and `privatePackages` if you want to control whether private packages get versions.

```json
{
  "ignore": ["docs-site", "example-app"]
}
```

## 92: How do you keep changesets consistent when people write them by hand?

Add a CI check that fails when a pull request changes a package and has no changeset. The command `changeset status --since=main` shows which packages would be released. Add a review rule that the summary is written for users, not for developers, so the changelog stays useful.

```bash
npx changeset status --since=main
```

## 93: How do you handle a bad release that has already reached npm users?

Do not try to delete it. Publish a patch release with the fix, then deprecate the bad version with `npm deprecate` so people see a warning. If the bad version is the one tagged `latest`, move `latest` to the fixed version with `npm dist-tag add`. Post a note in the release notes and the changelog that says what happened and what to do.

## 94: Why is unpublishing a package from npm risky?

Other people's builds may depend on that exact version, and removing it can break them. npm limits unpublishing and only allows it in narrow cases, such as recent publishes with no dependents. Even when it works, the version number can never be published again, so the gap stays in the version history. For most problems, a deprecation and a fixed patch release are the safer choice.

## 95: How do you fix a wrong version that was published by mistake?

Publish the correct code under the next version number, because you cannot replace the bad one. Deprecate the wrong version with a message that points to the new one. If the mistake is just the content of the package, such as a missing file, publish a patch that fixes it. Add a check to the release process so the same mistake does not happen again.

## 96: How do you handle peer dependency warnings after a major upgrade?

First, read the warning. It usually means a package you use expects a newer peer version than the one installed. Upgrade the peer package to a version in the range, or update the range in your own package if the new major is supported. Avoid `--legacy-peer-deps` as a permanent fix, because it hides the mismatch.

## 97: How do you update one package in the lockfile without changing the others?

Use `npm update` with the package name. It moves that package to the newest version that fits its range and leaves other packages where they are. If you need a version outside the range, install it with an explicit version, which changes that package and its place in the tree.

```bash
npm update lodash
npm install lodash@4.17.21
```

## 98: How do you handle a vulnerable indirect dependency?

Run `npm audit` to see the affected package and its path. If the parent package has a fix, update the parent. If not, add an entry under `overrides` that pins the fixed version, run `npm install`, and check with `npm audit` again. Remove the override when the parent package ships the fix, so you do not carry it forever.

## 99: How do you find out why a package is in the install tree?

Run `npm explain` with the package name. It prints every path that brings the package in, and the range each path asks for. This helps you decide whether to update a parent package, add an override, or remove a dependency.

```bash
npm explain minimist
npm ls minimist
```

## 100: How do you make sure a git tag matches the version in package.json before publishing?

Add a check in CI that reads the version from `package.json` and compares it with the tag name. Stop the job if they do not match. This catches a tag that was pushed without a version bump, and a version bump that was tagged with the wrong name.

```bash
TAG="${GITHUB_REF_NAME#v}"
PKG=$(node -p "require('./package.json').version")
if [ "$TAG" != "$PKG" ]; then
  echo "Tag $TAG does not match package.json version $PKG"
  exit 1
fi
```

# Advanced Questions (101-150)

## 101: How does npm pick a version when two ranges overlap?

npm builds the tree from the root and tries to reuse a version that already satisfies a new range. When no existing copy fits, it installs a new copy in a nested `node_modules` folder. The lockfile records the result, so the same tree comes back on every install. Two copies of one package can cause bugs such as failed `instanceof` checks, which is why duplicates are worth finding.

## 102: What does the integrity field in the lockfile protect against?

Each package entry in `package-lock.json` has an `integrity` value, a hash of the tarball in Subresource Integrity format, usually SHA-512. When npm downloads a tarball, it checks the hash. If the file from the registry changed, the install fails. This protects against a tampered or replaced tarball, but it does not check that the code is safe.

## 103: How does the lockfile version field affect upgrades?

The `lockfileVersion` field tells npm how to read the file. Version 3 is the default from npm 7 on, and it stores the full tree with paths. Older npm versions can read it poorly or refuse it, so teams that mix npm versions in CI and on laptops should pin the npm version through the `packageManager` field or a tool such as Corepack.

## 104: What is Corepack and how does it help with releases?

Corepack is a Node.js tool that runs the package manager named in the `packageManager` field of `package.json`. It ensures every developer and CI job uses the same npm, pnpm or Yarn version. This stops a lockfile from being rewritten by a different version of the tool.

```json
{
  "packageManager": "npm@10.8.0"
}
```

## 105: How do you handle a lockfile merge conflict?

Do not edit the conflict markers by hand. Accept one side, then run `npm install` to rebuild the lockfile from `package.json`. Check the diff afterward, since the rebuild may pick up new versions for packages that were not part of the change. Commit the result, and run the tests before you push.

## 106: How do you make a release reproducible from a tag?

Tag the commit, then have the release job check out that tag, run `npm ci`, run the tests and the build, and publish the artifact. Store the build output or the tarball hash in the release notes. Reproducible builds let you rebuild an old version later and get the same bytes, which helps when a user reports a bug in a version from a year ago.

## 107: What is the difference between a release tag and a branch-based release?

A branch-based release publishes whatever is at the tip of a branch, so the version is tied to a moving target. A tag-based release publishes a fixed commit, which is easier to audit. Many teams trigger the publish job on a tag push, and they run the test jobs on every commit before that.

## 108: How does semantic-release decide which commit range to read?

It finds the most recent git tag that matches its tag format, such as `v${version}`, and it reads commits from that tag up to the branch head. If it cannot find a matching tag, it treats the first release as the start and may read the full history. This is why the tag format in the config must match the tags already in the repo, or the tool will misjudge the next version.

## 109: How do you set up semantic-release in a monorepo?

Use a tool such as `semantic-release-monorepo` or the `multi-semantic-release` package, which runs semantic-release for each package. Each package needs its own tag prefix, such as `pkg-a@1.2.0`, and commits must be filtered by the folder they touch. Without the filter, every package gets a release for every commit.

## 110: What are the trade-offs between Changesets and semantic-release for a library?

Changesets makes the bump type a human decision, which suits libraries where a commit message can be wrong about the impact on users. It also handles several packages in one release and writes notes that users read. semantic-release is fully automatic, so it needs strict commit discipline and good tests to avoid surprise releases. Teams that choose semantic-release often add a review step through a pre-release branch.

## 111: What is a canary or snapshot release?

A canary release publishes a build from a pull request or a commit with a temporary version, such as `0.0.0-pr.123.abcdef`, under a tag like `canary`. Users can test it without touching `latest`. Changesets offers `changeset version --snapshot` for this, and other tools have similar options. Clean up old canary versions and tags on a schedule, since they clutter the registry.

## 112: How do you publish to a private npm registry from CI?

Set the registry in `.npmrc` or with `publishConfig` in `package.json`, and pass the token through an environment variable, not a file in git. The token should have only publish rights for the scope it needs. Check the registry URL before you publish, since a wrong URL can send a private package to a public registry.

```json
{
  "name": "@acme/ui",
  "publishConfig": {
    "registry": "https://npm.pkg.example.com/",
    "access": "restricted"
  }
}
```

## 113: What is the risk of the prepublish scripts during a release?

Scripts such as `prepublishOnly` run before `npm publish` and can change files. If they fail halfway, you can end up with a package that has missing or stale build output. Keep the build step in the release job itself, and check the tarball with `npm pack --dry-run` before publishing.

```bash
npm pack --dry-run
```

## 114: How do you check what a published tarball contains?

Run `npm pack` to build the tarball locally, then list its contents with `tar -tzf`. Compare the list with what you expect, looking for source maps, secrets, test fixtures and missing `dist` files. Do this in CI before the publish step, so a bad `files` setting never reaches the registry.

```bash
npm pack --dry-run
npm pack
tar -tzf my-lib-1.4.2.tgz
```

## 115: How do you handle a breaking change that is hidden in a dependency upgrade?

A major bump in one of your dependencies can change the behavior of your library even if your code is unchanged. Pin the range in your library and test it against the new major in CI. If the change leaks into your public API or behavior, treat your own release as major too. This is why a `^` range on a dependency is not a promise that nothing will change for your users.

## 116: How do you test a library against the versions of its peers?

Run the test suite in a matrix in CI, with each peer dependency set to the low and high ends of its range. Install a version such as React 18 and React 19 in separate jobs. This catches a range that claims support for a version that no longer works. It is cheap insurance before a release, and the matrix results can go in the release checklist.

## 117: What is the export map in package.json and why does it matter for versioning?

The `exports` field lists the entry points a package makes public, such as `"."` or `"./feature"`. Anything not listed cannot be imported by users, so the field is a public API. Removing or renaming an entry point is a breaking change. Adding one is a minor change. Many teams forget this and break users with a file move that looked internal.

```json
{
  "exports": {
    ".": "./dist/index.js",
    "./utils": "./dist/utils.js"
  }
}
```

## 118: How do you write a deprecation path for a removed export in an exports map?

Keep the old path in `exports`, point it to a small module that re-exports the new one, and emit a deprecation warning from that module. Remove the old path only in the next major release. This way, users who import the old path keep working during the deprecation window.

## 119: How do you know which versions of a package are safe to remove from the registry index?

You do not remove them. The registry keeps every published version, and old versions still install if someone pins them. The practical step is to deprecate old lines with a clear message and to stop supporting them in your docs and CI. Some teams also remove their own unneeded test tags, but published versions stay.

## 120: What are the tradeoffs of dist-tags for stable and beta channels?

Dist-tags let users pick a channel with one command, and the `latest` tag keeps the default install safe. The risk is that a tag can be moved by mistake, so a person can accidentally send a beta to every new user. Protect publish rights, and check the tag after each release with `npm dist-tag ls`.

## 121: How does semantic-release handle maintenance branches?

You can define a branch such as `1.x` in the release config with a `range`. Commits merged there publish patch releases within that major line. This lets a single repo publish fixes for two major lines at once, without merging one into the other by hand.

```js
// release.config.js
export default {
  branches: ["main", { name: "1.x", range: "1.x", channel: "1.x" }],
};
```

## 122: What is the role of GitHub release environments and protected tags?

Release environments let you require an approval before a job can run, and protected tags block unauthorized people from pushing a release tag. Together they make sure only the right person can trigger a publish. Use them with the publish token, so a pull request from a fork cannot read the secret.

## 123: How do you avoid publishing secrets in a package?

Use the `files` list to include only build output, and check the tarball in CI. Keep `.env` files, keys and test fixtures out of the package folder. Add a secret scanner to the release job, since a tarball is public once published and cannot be recalled.

## 124: Why might a release go out with the wrong version even when tooling is correct?

A common cause is a version set in two places, such as `package.json` and a constant in the source code. Another cause is a release job that runs on a stale branch. Read the version once from `package.json`, generate the constant from it during the build, and make the release job fail if the tag and the version differ.

## 125: How do you handle release notes for a security fix that should not be public yet?

Prepare the fix in a private fork or a private security advisory on GitHub. Publish the patch and the advisory on the same day, so users see the fix and the notes together. Avoid describing the bug in a public changelog before the patch is out. Give credit to the reporter if they agree.

## 126: What is a GitHub security advisory and how does it link to a release?

A security advisory is a record of a vulnerability in a repo. It can request a CVE and it tracks the affected versions and the patched version. npm and GitHub use it to warn users in `npm audit`. Link the advisory to the release that fixed it, so the affected range and the fixed version match the actual release.

## 127: How do you choose which versions an audit fix should target?

Look at the range of affected versions in the advisory, then choose the lowest fixed version on each maintained line. Ship a patch for each line that is still supported. For an old line without support, deprecate it and point users to the nearest fixed version. Do not force everyone onto the newest major unless that is the only fix.

## 128: What does it mean that a semver range can change the install in a breaking way?

Semver is a promise from the author, not a guarantee. Packages sometimes ship breaking changes in minor or patch versions by mistake, and some behavior changes are not in the spec at all. A caret range lets those changes in automatically on `npm update`. The lockfile and tests are what protect you from this, along with a habit of reading changelogs.

## 129: How do you run tests against the next major of a dependency without changing your range?

Install the new major in a separate branch or a CI job, using a command such as `npm install dep@next` or an explicit version, and run the tests. Keep the main range as it is until the tests pass. This lets you find breaking changes early, and it gives you a clear path for your own next major release.

## 130: How do you handle two packages in the same release that depend on each other?

Changesets and other tools bump the internal dependency range when the dependency gets a new version. Make sure the release order publishes the dependency first, or the dependent package will reference a version that does not exist yet on the registry. Most tools do this ordering for you, but check it in a dry run.

## 131: What is a version range that is too wide and why is it a problem for a library?

A wide range such as `*` or `>=1.0.0` lets npm pick any version, including future majors with breaking changes. Users then get your library working with a dependency it was never tested against. Choose a range for the major versions you have tested, such as `^2.4.0`, and widen it only after you run the tests on the new version.

## 132: How does npm treat a dependency range that points to a git URL or a tarball?

A dependency that points to a git URL or a tarball does not follow the registry's version rules. npm installs whatever the URL returns, at the commit or file named. Such dependencies are fine for testing a fix before release, but they should not ship in a published library, since users cannot resolve them reliably.

## 133: How do you migrate from an old major version of a tool without breaking the release process?

Run the old and new tool side by side in CI for a short time, compare the output, and fix any differences. Keep the old config until the new one passes. Then remove the old one in a separate commit, so a rollback is easy. Record the change in the release notes, even if users will not see it.

## 134: What is a release train?

A release train is a fixed schedule where releases ship on set days, such as every second Tuesday, whether or not every feature is ready. Work that is not ready waits for the next train. Teams that use a train can plan their changelog and their communication, and users learn when to expect updates.

## 135: How do you measure release health?

Track the number of releases, the time from merge to publish, the number of hotfix patches, the rollback or deprecation count, and the number of issues filed after each release. A high rate of hotfixes can mean the tests miss real cases. Review these numbers every few months, and use them to improve the release steps.

## 136: How do you write a release checklist that actually helps?

Keep it short and put each step in the order you do it: confirm the branch is green, check the version bump, read the changelog, run the dry run, publish, tag, write the notes, and check the registry. Link each step to the command that does it. Update the list after every release where something surprised you, so the checklist gets better over time.

## 137: How do you roll back a bad release in a service that uses semver internally?

For a deployed service, roll back by redeploying the previous tag or image, not by reverting code in production by hand. Keep the old artifact so the rollback is fast. Then cut a new patch with the fix, so the version history still moves forward. Do not reuse the bad version number.

## 138: How do you handle a database migration in a breaking release?

Use the expand and contract pattern. Ship a release that adds the new column or table and writes to both, then move the reads, and remove the old schema only in a later major release. This lets an old version of the app and a new version run at the same time during a rolling deploy.

## 139: What is the difference between an API version and a package version?

A package version is the version of the code that users install. An API version is the contract a service exposes over HTTP, such as `/v2/`. They can change on different schedules. A package can ship a patch that changes nothing in the API, and a service can keep an API version while the package behind it moves to a major release.

## 140: How do you version a GraphQL or REST API without breaking clients?

For REST, add a new version in the URL or a header, and keep the old one for a set time. For GraphQL, add fields and mark old ones with `@deprecated` in the schema, which keeps one endpoint and avoids a new major. In both cases, measure which clients still use the old contract before you remove it.

```graphql
type User {
  id: ID!
  fullName: String @deprecated(reason: "Use displayName instead.")
  displayName: String
}
```

## 141: How do you handle versioning for a shared TypeScript types package?

Treat the types package like any library. Adding an optional property is minor. Removing a property or narrowing a type is major, because code that compiles today can fail after the change. Use a CI job that runs `tsc` against the consuming packages, so a type break is caught before the release.

## 142: What does the exports map say about the build output in a monorepo release?

The exports map points to the built files, so a release is only as good as the build output. If the build is not run before publish, users get stale or missing files. Run the build in the release job, and use the `files` list and `npm pack --dry-run` to confirm the output is included.

## 143: How do you keep a changelog accurate for a monorepo with many packages?

Write one changeset per user-facing change, and name every package it touches. Use a changelog generator that writes one file per package, and link to the pull request in each entry. Review the changelog as part of the release pull request, so the notes match what the release really changed.

## 144: How do you handle a release that depends on an unreleased upstream fix?

Vendor the fix temporarily with a patch file such as those made by `patch-package`, or use an override that points to a fixed commit. Mark it in the changelog and remove it once the upstream release is out. Avoid shipping a git dependency in a published library, because it cannot be installed from npm.

## 145: How do you decide between a patch release and a minor release for a performance fix?

If the fix changes only speed and users get the same results, a patch is usually right. If the fix changes the output in a visible way, such as a different sort order or a new default cache size, treat it as a minor or major change. Check the behavior before the release, since the change can break users who rely on the old output.

## 146: What happens to the lockfile when you publish a library with a lockfile in git?

The lockfile is not used by consumers of a published library. npm ignores the lockfile in a dependency when it installs the library for someone else. The lockfile only affects your own installs and CI. Your published `package.json` ranges define what your users get, so test with those ranges, not only with the lockfile.

## 147: How do you handle a semver policy in a company with many internal packages?

Write the policy down: what counts as major, minor and patch, how deprecation works, and how long each major line is supported. Add a lint rule or a CI check for the common errors, such as a missing changeset or a narrowed peer range. Review exceptions as a team, so the rules stay consistent across packages.

## 148: How do you measure whether a semver bump was correct after the fact?

Use an API diff tool such as `api-extractor` or `@arethetypeswrong/cli` to compare the public surface of the old and new versions. The tool shows removed or changed exports, so you can see whether a minor bump hid a breaking change. Run it in CI before the release, so the mistake is caught before users find it.

## 149: What are the main risks of automatic dependency update bots in a release process?

Bots like Renovate and Dependabot open pull requests for every new version, including majors. If the tests are weak, a bad update can reach `main` and then a release. Group updates by type, auto-merge only patches that pass the full test suite, and review majors by hand. Set a schedule so updates do not land during a release freeze.

## 150: How would you design a release process for a new library from scratch?

Start with a strict commit or changeset rule and a CI check that blocks merges without one. Use a release tool such as Changesets or release-please, with a dry run in CI. Publish from a tag or a protected branch, with provenance and a token that only the publish job can read. Test the package tarball and a matrix of peer versions before each release. Keep a changelog, a deprecation policy, and a short checklist, and review the process after each major release.
