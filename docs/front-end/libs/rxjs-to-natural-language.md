# RxJS to Natural Language Interview Questions and Answers

_Last updated: December 2, 2026_

210 interview questions that work like an English to RxJS dictionary: each one takes a phrase you would say out loud, like "only while the search box is focused" or "wait until the user stops typing", and shows the operators that mean the same thing. They are split into 70 easy (single words and short phrases), 70 moderate (operator combos for everyday UI and HTTP work) and 70 advanced (full sentences, words with more than one meaning, and edge cases). The examples target RxJS 7.8 and import operators straight from `rxjs`. Each answer starts with the English sentence as a quote, then the RxJS words for it, then the code and a short note on why it works.

## Table of Contents

- [Easy Questions (1-70)](#easy-questions-1-70)
- [Moderate Questions (71-140)](#moderate-questions-71-140)
- [Advanced Questions (141-210)](#advanced-questions-141-210)

### Easy Questions (1-70)

- [1: What does it mean to translate English into RxJS?](#1-what-does-it-mean-to-translate-english-into-rxjs)
- [2: How do you say "something that happens over time" in RxJS?](#2-how-do-you-say-something-that-happens-over-time-in-rxjs)
- [3: How do you say "start listening" in RxJS?](#3-how-do-you-say-start-listening-in-rxjs)
- [4: How do you say "stop listening" in RxJS?](#4-how-do-you-say-stop-listening-in-rxjs)
- [5: How do you say "every time the user clicks" in RxJS?](#5-how-do-you-say-every-time-the-user-clicks-in-rxjs)
- [6: How do you say "every second" in RxJS?](#6-how-do-you-say-every-second-in-rxjs)
- [7: How do you say "after 2 seconds" in RxJS?](#7-how-do-you-say-after-2-seconds-in-rxjs)
- [8: How do you say "turn each value into something else" in RxJS?](#8-how-do-you-say-turn-each-value-into-something-else-in-rxjs)
- [9: How do you say "only the ones that..." in RxJS?](#9-how-do-you-say-only-the-ones-that-in-rxjs)
- [10: How do you say "just the first one" in RxJS?](#10-how-do-you-say-just-the-first-one-in-rxjs)
- [11: How do you say "only the first five" in RxJS?](#11-how-do-you-say-only-the-first-five-in-rxjs)
- [12: How do you say "only the last one" in RxJS?](#12-how-do-you-say-only-the-last-one-in-rxjs)
- [13: How do you say "ignore the first three" in RxJS?](#13-how-do-you-say-ignore-the-first-three-in-rxjs)
- [14: How do you say "do something on the side, without changing the value" in RxJS?](#14-how-do-you-say-do-something-on-the-side-without-changing-the-value-in-rxjs)
- [15: How do you say "only when it changes" in RxJS?](#15-how-do-you-say-only-when-it-changes-in-rxjs)
- [16: How do you say "never the same value twice" in RxJS?](#16-how-do-you-say-never-the-same-value-twice-in-rxjs)
- [17: How do you say "keep a running total" in RxJS?](#17-how-do-you-say-keep-a-running-total-in-rxjs)
- [18: How do you say "add it all up at the end" in RxJS?](#18-how-do-you-say-add-it-all-up-at-the-end-in-rxjs)
- [19: How do you say "start with this value" in RxJS?](#19-how-do-you-say-start-with-this-value-in-rxjs)
- [20: How do you say "finish with this value" in RxJS?](#20-how-do-you-say-finish-with-this-value-in-rxjs)
- [21: How do you say "wait until the user stops typing" in RxJS?](#21-how-do-you-say-wait-until-the-user-stops-typing-in-rxjs)
- [22: How do you say "at most once per second" in RxJS?](#22-how-do-you-say-at-most-once-per-second-in-rxjs)
- [23: How do you say "wait a bit before passing it on" in RxJS?](#23-how-do-you-say-wait-a-bit-before-passing-it-on-in-rxjs)
- [24: How do you say "give me these values" in RxJS?](#24-how-do-you-say-give-me-these-values-in-rxjs)
- [25: How do you say "turn this array or promise into a stream" in RxJS?](#25-how-do-you-say-turn-this-array-or-promise-into-a-stream-in-rxjs)
- [26: How do you say "nothing, just finish" in RxJS?](#26-how-do-you-say-nothing-just-finish-in-rxjs)
- [27: How do you say "never, keep waiting forever" in RxJS?](#27-how-do-you-say-never-keep-waiting-forever-in-rxjs)
- [28: How do you say "fail with this error" in RxJS?](#28-how-do-you-say-fail-with-this-error-in-rxjs)
- [29: How do you say "if something goes wrong, use this instead" in RxJS?](#29-how-do-you-say-if-something-goes-wrong-use-this-instead-in-rxjs)
- [30: How do you say "try again if it fails" in RxJS?](#30-how-do-you-say-try-again-if-it-fails-in-rxjs)
- [31: How do you say "do it again when it's done" in RxJS?](#31-how-do-you-say-do-it-again-when-its-done-in-rxjs)
- [32: How do you say "when it's all over, no matter how" in RxJS?](#32-how-do-you-say-when-its-all-over-no-matter-how-in-rxjs)
- [33: How do you say "either one" or "both, as they come" in RxJS?](#33-how-do-you-say-either-one-or-both-as-they-come-in-rxjs)
- [34: How do you say "one after another" in RxJS?](#34-how-do-you-say-one-after-another-in-rxjs)
- [35: How do you say "whoever comes first wins" in RxJS?](#35-how-do-you-say-whoever-comes-first-wins-in-rxjs)
- [36: How do you say "pair them up one by one" in RxJS?](#36-how-do-you-say-pair-them-up-one-by-one-in-rxjs)
- [37: How do you say "wait for all of them to finish" in RxJS?](#37-how-do-you-say-wait-for-all-of-them-to-finish-in-rxjs)
- [38: How do you say "the latest of each" in RxJS?](#38-how-do-you-say-the-latest-of-each-in-rxjs)
- [39: How do you say "just this one field" in RxJS?](#39-how-do-you-say-just-this-one-field-in-rxjs)
- [40: How do you say "until something happens" in RxJS?](#40-how-do-you-say-until-something-happens-in-rxjs)
- [41: How do you say "as long as a condition is true" in RxJS?](#41-how-do-you-say-as-long-as-a-condition-is-true-in-rxjs)
- [42: How do you say "skip them while a condition is true" in RxJS?](#42-how-do-you-say-skip-them-while-a-condition-is-true-in-rxjs)
- [43: How do you say "ignore everything until something happens" in RxJS?](#43-how-do-you-say-ignore-everything-until-something-happens-in-rxjs)
- [44: How do you say "give me the previous and the current value" in RxJS?](#44-how-do-you-say-give-me-the-previous-and-the-current-value-in-rxjs)
- [45: How do you say "collect them all into a list" in RxJS?](#45-how-do-you-say-collect-them-all-into-a-list-in-rxjs)
- [46: How do you say "in groups of three" in RxJS?](#46-how-do-you-say-in-groups-of-three-in-rxjs)
- [47: How do you say "collect everything that happened in the last two seconds" in RxJS?](#47-how-do-you-say-collect-everything-that-happened-in-the-last-two-seconds-in-rxjs)
- [48: How do you say "are all of them valid" in RxJS?](#48-how-do-you-say-are-all-of-them-valid-in-rxjs)
- [49: How do you say "find the first one that matches" in RxJS?](#49-how-do-you-say-find-the-first-one-that-matches-in-rxjs)
- [50: How do you say "is there anything at all" in RxJS?](#50-how-do-you-say-is-there-anything-at-all-in-rxjs)
- [51: How do you say "if nothing comes, use this default" in RxJS?](#51-how-do-you-say-if-nothing-comes-use-this-default-in-rxjs)
- [52: How do you say "how many were there" in RxJS?](#52-how-do-you-say-how-many-were-there-in-rxjs)
- [53: How do you say "the biggest one" or "the smallest one" in RxJS?](#53-how-do-you-say-the-biggest-one-or-the-smallest-one-in-rxjs)
- [54: How do you say "number each one" in RxJS?](#54-how-do-you-say-number-each-one-in-rxjs)
- [55: How do you say "give up if it takes too long" in RxJS?](#55-how-do-you-say-give-up-if-it-takes-too-long-in-rxjs)
- [56: How do you say "I don't care about the values, just tell me when it's done" in RxJS?](#56-how-do-you-say-i-dont-care-about-the-values-just-tell-me-when-its-done-in-rxjs)
- [57: How do you say "build it fresh each time someone listens" in RxJS?](#57-how-do-you-say-build-it-fresh-each-time-someone-listens-in-rxjs)
- [58: How do you say "a stream I can push values into myself" in RxJS?](#58-how-do-you-say-a-stream-i-can-push-values-into-myself-in-rxjs)
- [59: How do you say "remember the current value" in RxJS?](#59-how-do-you-say-remember-the-current-value-in-rxjs)
- [60: How do you say "remember the last few values" in RxJS?](#60-how-do-you-say-remember-the-last-few-values-in-rxjs)
- [61: How do you say "only the final result, once it's done" in RxJS?](#61-how-do-you-say-only-the-final-result-once-its-done-in-rxjs)
- [62: How do you say "wait for the first value" with async/await?](#62-how-do-you-say-wait-for-the-first-value-with-asyncawait)
- [63: How do you say "wait for the last value" with async/await?](#63-how-do-you-say-wait-for-the-last-value-with-asyncawait)
- [64: How do you say "the numbers from 1 to 10" in RxJS?](#64-how-do-you-say-the-numbers-from-1-to-10-in-rxjs)
- [65: How do you say "make an HTTP request" in RxJS?](#65-how-do-you-say-make-an-http-request-in-rxjs)
- [66: How do you say "when it's done" in RxJS?](#66-how-do-you-say-when-its-done-in-rxjs)
- [67: How do you say "if it breaks, tell me" in RxJS?](#67-how-do-you-say-if-it-breaks-tell-me-in-rxjs)
- [68: How do you say "when did it happen" in RxJS?](#68-how-do-you-say-when-did-it-happen-in-rxjs)
- [69: How do you say "how long since the last one" in RxJS?](#69-how-do-you-say-how-long-since-the-last-one-in-rxjs)
- [70: How do you say "replace it with the same thing every time" in RxJS?](#70-how-do-you-say-replace-it-with-the-same-thing-every-time-in-rxjs)

### Moderate Questions (71-140)

- [71: How do you say "only while" in RxJS?](#71-how-do-you-say-only-while-in-rxjs)
- [72: How do you say "every time X happens, start Y and forget the old Y" in RxJS?](#72-how-do-you-say-every-time-x-happens-start-y-and-forget-the-old-y-in-rxjs)
- [73: How do you say "one at a time, in order" in RxJS?](#73-how-do-you-say-one-at-a-time-in-order-in-rxjs)
- [74: How do you say "all at once, as they come" in RxJS?](#74-how-do-you-say-all-at-once-as-they-come-in-rxjs)
- [75: How do you say "ignore new ones while busy" in RxJS?](#75-how-do-you-say-ignore-new-ones-while-busy-in-rxjs)
- [76: How do you say "at most three at a time" in RxJS?](#76-how-do-you-say-at-most-three-at-a-time-in-rxjs)
- [77: How do you say "search as I type" in RxJS?](#77-how-do-you-say-search-as-i-type-in-rxjs)
- [78: How do you say "only search if there are at least 3 letters, otherwise clear the results" in RxJS?](#78-how-do-you-say-only-search-if-there-are-at-least-3-letters-otherwise-clear-the-results-in-rxjs)
- [79: How do you say "when I click, take the latest value of something else" in RxJS?](#79-how-do-you-say-when-i-click-take-the-latest-value-of-something-else-in-rxjs)
- [80: How do you say "every 5 seconds, load fresh data" in RxJS?](#80-how-do-you-say-every-5-seconds-load-fresh-data-in-rxjs)
- [81: How do you say "keep checking until it's done" in RxJS?](#81-how-do-you-say-keep-checking-until-its-done-in-rxjs)
- [82: How do you say "retry 3 times, waiting a second between tries" in RxJS?](#82-how-do-you-say-retry-3-times-waiting-a-second-between-tries-in-rxjs)
- [83: How do you say "if one search fails, show an error but keep the search box working" in RxJS?](#83-how-do-you-say-if-one-search-fails-show-an-error-but-keep-the-search-box-working-in-rxjs)
- [84: How do you say "show a spinner while it loads" in RxJS?](#84-how-do-you-say-show-a-spinner-while-it-loads-in-rxjs)
- [85: How do you say "double click" in RxJS?](#85-how-do-you-say-double-click-in-rxjs)
- [86: How do you say "press and hold" in RxJS?](#86-how-do-you-say-press-and-hold-in-rxjs)
- [87: How do you say "drag" in RxJS?](#87-how-do-you-say-drag-in-rxjs)
- [88: How do you say "once the user is logged in, load their profile" in RxJS?](#88-how-do-you-say-once-the-user-is-logged-in-load-their-profile-in-rxjs)
- [89: How do you say "enable the button when every field is valid" in RxJS?](#89-how-do-you-say-enable-the-button-when-every-field-is-valid-in-rxjs)
- [90: How do you say "wait for all of them, even if some fail" in RxJS?](#90-how-do-you-say-wait-for-all-of-them-even-if-some-fail-in-rxjs)
- [91: How do you say "do these steps in order, and stop if one fails" in RxJS?](#91-how-do-you-say-do-these-steps-in-order-and-stop-if-one-fails-in-rxjs)
- [92: How do you say "use the result of the first request to make the second one" in RxJS?](#92-how-do-you-say-use-the-result-of-the-first-request-to-make-the-second-one-in-rxjs)
- [93: How do you say "pause and resume" in RxJS?](#93-how-do-you-say-pause-and-resume-in-rxjs)
- [94: How do you say "when the user presses Enter, take the text" in RxJS?](#94-how-do-you-say-when-the-user-presses-enter-take-the-text-in-rxjs)
- [95: How do you say "only when it changed by more than 5" in RxJS?](#95-how-do-you-say-only-when-it-changed-by-more-than-5-in-rxjs)
- [96: How do you say "only when the user's id changes" in RxJS?](#96-how-do-you-say-only-when-the-users-id-changes-in-rxjs)
- [97: How do you say "react right away, and also don't miss the last one" in RxJS?](#97-how-do-you-say-react-right-away-and-also-dont-miss-the-last-one-in-rxjs)
- [98: How do you say "do this separately for each document" in RxJS?](#98-how-do-you-say-do-this-separately-for-each-document-in-rxjs)
- [99: How do you say "keep the last 5" in RxJS?](#99-how-do-you-say-keep-the-last-5-in-rxjs)
- [100: How do you say "switch on and off with each click" in RxJS?](#100-how-do-you-say-switch-on-and-off-with-each-click-in-rxjs)
- [101: How do you say "show this source or that source depending on a setting" in RxJS?](#101-how-do-you-say-show-this-source-or-that-source-depending-on-a-setting-in-rxjs)
- [102: How do you say "load it once and give everyone the same result" in RxJS?](#102-how-do-you-say-load-it-once-and-give-everyone-the-same-result-in-rxjs)
- [103: How do you say "use one connection for all listeners" in RxJS?](#103-how-do-you-say-use-one-connection-for-all-listeners-in-rxjs)
- [104: How do you say "until this component goes away" in RxJS?](#104-how-do-you-say-until-this-component-goes-away-in-rxjs)
- [105: How do you say "count down from 10" in RxJS?](#105-how-do-you-say-count-down-from-10-in-rxjs)
- [106: How do you say "show it for 3 seconds, then hide it" in RxJS?](#106-how-do-you-say-show-it-for-3-seconds-then-hide-it-in-rxjs)
- [107: How do you say "ignore clicks until the work is done and a short cooldown has passed" in RxJS?](#107-how-do-you-say-ignore-clicks-until-the-work-is-done-and-a-short-cooldown-has-passed-in-rxjs)
- [108: How do you say "if it's slow, tell the user, but keep waiting" in RxJS?](#108-how-do-you-say-if-its-slow-tell-the-user-but-keep-waiting-in-rxjs)
- [109: How do you say "if it doesn't answer in 5 seconds, use the backup" in RxJS?](#109-how-do-you-say-if-it-doesnt-answer-in-5-seconds-use-the-backup-in-rxjs)
- [110: How do you say "use the network, but fall back to the saved copy" in RxJS?](#110-how-do-you-say-use-the-network-but-fall-back-to-the-saved-copy-in-rxjs)
- [111: How do you say "tell me when the user has been idle for 5 minutes" in RxJS?](#111-how-do-you-say-tell-me-when-the-user-has-been-idle-for-5-minutes-in-rxjs)
- [112: How do you say "when it fails because we're offline, try again once we're back online" in RxJS?](#112-how-do-you-say-when-it-fails-because-were-offline-try-again-once-were-back-online-in-rxjs)
- [113: How do you say "load more when the user reaches the bottom" in RxJS?](#113-how-do-you-say-load-more-when-the-user-reaches-the-bottom-in-rxjs)
- [114: How do you say "load now, and again whenever the user clicks Refresh" in RxJS?](#114-how-do-you-say-load-now-and-again-whenever-the-user-clicks-refresh-in-rxjs)
- [115: How do you say "while resizing, update at most every 100 ms with the newest size" in RxJS?](#115-how-do-you-say-while-resizing-update-at-most-every-100-ms-with-the-newest-size-in-rxjs)
- [116: How do you say "every 10 seconds, send the latest position, but only if it changed" in RxJS?](#116-how-do-you-say-every-10-seconds-send-the-latest-position-but-only-if-it-changed-in-rxjs)
- [117: How do you say "tell me when this element scrolls into view" in RxJS?](#117-how-do-you-say-tell-me-when-this-element-scrolls-into-view-in-rxjs)
- [118: How do you turn "read the file, then call me back" into an observable?](#118-how-do-you-turn-read-the-file-then-call-me-back-into-an-observable)
- [119: How do you say "read every line of this file, one at a time" in RxJS?](#119-how-do-you-say-read-every-line-of-this-file-one-at-a-time-in-rxjs)
- [120: How do you say "keep the state and update it with every action" in RxJS?](#120-how-do-you-say-keep-the-state-and-update-it-with-every-action-in-rxjs)
- [121: How do you say "keep going even if one of them fails" in RxJS?](#121-how-do-you-say-keep-going-even-if-one-of-them-fails-in-rxjs)
- [122: How do you say "load the details for every id and give me one list" in RxJS?](#122-how-do-you-say-load-the-details-for-every-id-and-give-me-one-list-in-rxjs)
- [123: How do you say "show a loading bar while any request is running" in RxJS?](#123-how-do-you-say-show-a-loading-bar-while-any-request-is-running-in-rxjs)
- [124: How do you say "play each animation only after the previous one finished" in RxJS?](#124-how-do-you-say-play-each-animation-only-after-the-previous-one-finished-in-rxjs)
- [125: How do you say "collect changes and save them in batches" in RxJS?](#125-how-do-you-say-collect-changes-and-save-them-in-batches-in-rxjs)
- [126: How do you say "save automatically when the user stops editing" in RxJS?](#126-how-do-you-say-save-automatically-when-the-user-stops-editing-in-rxjs)
- [127: How do you say "count up, but start over when Reset is clicked" in RxJS?](#127-how-do-you-say-count-up-but-start-over-when-reset-is-clicked-in-rxjs)
- [128: How do you say "close the dialog when Escape is pressed" in RxJS?](#128-how-do-you-say-close-the-dialog-when-escape-is-pressed-in-rxjs)
- [129: How do you say "tell me when the user changes scroll direction" in RxJS?](#129-how-do-you-say-tell-me-when-the-user-changes-scroll-direction-in-rxjs)
- [130: How do you say "show the list right away, and filter it when filters are set" in RxJS?](#130-how-do-you-say-show-the-list-right-away-and-filter-it-when-filters-are-set-in-rxjs)
- [131: How do you say "merge them, but tell me where each one came from" in RxJS?](#131-how-do-you-say-merge-them-but-tell-me-where-each-one-came-from-in-rxjs)
- [132: How do you say "log the error, but still let it fail" in RxJS?](#132-how-do-you-say-log-the-error-but-still-let-it-fail-in-rxjs)
- [133: How do you say "load details for the selected item, and clear them when nothing is selected" in RxJS?](#133-how-do-you-say-load-details-for-the-selected-item-and-clear-them-when-nothing-is-selected-in-rxjs)
- [134: How do you say "the latest of each stream in this list" when the list can change size?](#134-how-do-you-say-the-latest-of-each-stream-in-this-list-when-the-list-can-change-size)
- [135: How do you say "close the menu when the user clicks outside it" in RxJS?](#135-how-do-you-say-close-the-menu-when-the-user-clicks-outside-it-in-rxjs)
- [136: How do you say "show the tooltip after hovering for half a second" in RxJS?](#136-how-do-you-say-show-the-tooltip-after-hovering-for-half-a-second-in-rxjs)
- [137: How do you say "tell me the upload progress" in RxJS?](#137-how-do-you-say-tell-me-the-upload-progress-in-rxjs)
- [138: How do you say "when someone starts listening, and when they stop" in RxJS?](#138-how-do-you-say-when-someone-starts-listening-and-when-they-stop-in-rxjs)
- [139: How do you say "stop all of these at once" in RxJS?](#139-how-do-you-say-stop-all-of-these-at-once-in-rxjs)
- [140: How do you say "search again whenever the text or the filters change, but only the latest search counts" in RxJS?](#140-how-do-you-say-search-again-whenever-the-text-or-the-filters-change-but-only-the-latest-search-counts-in-rxjs)

### Advanced Questions (141-210)

- [141: Why is the word "and" hard to translate into RxJS?](#141-why-is-the-word-and-hard-to-translate-into-rxjs)
- [142: How do you say "retry with growing waits, but only for server errors" in RxJS?](#142-how-do-you-say-retry-with-growing-waits-but-only-for-server-errors-in-rxjs)
- [143: Why is the word "then" hard to translate into RxJS?](#143-why-is-the-word-then-hard-to-translate-into-rxjs)
- [144: What can "until" mean, and how do you translate each version?](#144-what-can-until-mean-and-how-do-you-translate-each-version)
- [145: How do you say "only while the tab is visible and we're online" in RxJS?](#145-how-do-you-say-only-while-the-tab-is-visible-and-were-online-in-rxjs)
- [146: What can "after" mean, and how do you translate each version?](#146-what-can-after-mean-and-how-do-you-translate-each-version)
- [147: When does "when I click, use the latest value" lose clicks, and how do you fix it?](#147-when-does-when-i-click-use-the-latest-value-lose-clicks-and-how-do-you-fix-it)
- [148: What is a "glitch" in combineLatest, and when does it break the English meaning?](#148-what-is-a-glitch-in-combinelatest-and-when-does-it-break-the-english-meaning)
- [149: How do you say "cache it for 5 minutes" in RxJS?](#149-how-do-you-say-cache-it-for-5-minutes-in-rxjs)
- [150: How do you say "keep the connection open for 5 seconds after the last listener leaves" in RxJS?](#150-how-do-you-say-keep-the-connection-open-for-5-seconds-after-the-last-listener-leaves-in-rxjs)
- [151: Where should takeUntil go so that "stop when the page closes" really stops everything?](#151-where-should-takeuntil-go-so-that-stop-when-the-page-closes-really-stops-everything)
- [152: How do you say "keep loading pages until there are no more" in RxJS?](#152-how-do-you-say-keep-loading-pages-until-there-are-no-more-in-rxjs)
- [153: How do you say "no more than 5 requests per second" in RxJS?](#153-how-do-you-say-no-more-than-5-requests-per-second-in-rxjs)
- [154: How do you say "if the token expired, refresh it once and retry, even if many requests fail at the same time" in RxJS?](#154-how-do-you-say-if-the-token-expired-refresh-it-once-and-retry-even-if-many-requests-fail-at-the-same-time-in-rxjs)
- [155: How do you say "update the screen right away, and undo it if the save fails" in RxJS?](#155-how-do-you-say-update-the-screen-right-away-and-undo-it-if-the-save-fails-in-rxjs)
- [156: How do you say "undo and redo" in RxJS?](#156-how-do-you-say-undo-and-redo-in-rxjs)
- [157: How do you say "delete it, but give the user 5 seconds to undo" in RxJS?](#157-how-do-you-say-delete-it-but-give-the-user-5-seconds-to-undo-in-rxjs)
- [158: How do you say "drag, but cancel with Escape and put it back" in RxJS?](#158-how-do-you-say-drag-but-cancel-with-escape-and-put-it-back-in-rxjs)
- [159: How do you say "show 'typing...' and hide it 1 second after the last key" in RxJS?](#159-how-do-you-say-show-typing-and-hide-it-1-second-after-the-last-key-in-rxjs)
- [160: How do you say "when the user types g and then h within one second" in RxJS?](#160-how-do-you-say-when-the-user-types-g-and-then-h-within-one-second-in-rxjs)
- [161: How do you say "warn me if the stream goes quiet for 10 seconds" in RxJS?](#161-how-do-you-say-warn-me-if-the-stream-goes-quiet-for-10-seconds-in-rxjs)
- [162: What is the difference between "give up after 10 seconds" and "give up if any step takes 10 seconds"?](#162-what-is-the-difference-between-give-up-after-10-seconds-and-give-up-if-any-step-takes-10-seconds)
- [163: How do you say "keep a live connection, and reconnect with growing waits if it drops" in RxJS?](#163-how-do-you-say-keep-a-live-connection-and-reconnect-with-growing-waits-if-it-drops-in-rxjs)
- [164: How do you say "use one socket for many topics" in RxJS?](#164-how-do-you-say-use-one-socket-for-many-topics-in-rxjs)
- [165: How do you say "if the same item is already loading, don't load it again" in RxJS?](#165-how-do-you-say-if-the-same-item-is-already-loading-dont-load-it-again-in-rxjs)
- [166: How do you say "run them in parallel, but give me the results in the original order" in RxJS?](#166-how-do-you-say-run-them-in-parallel-but-give-me-the-results-in-the-original-order-in-rxjs)
- [167: Why does "tell me about new messages" sometimes miss the first ones, and how do you fix it?](#167-why-does-tell-me-about-new-messages-sometimes-miss-the-first-ones-and-how-do-you-fix-it)
- [168: Why does "load the user" sometimes send the request twice, and how do you fix it?](#168-why-does-load-the-user-sometimes-send-the-request-twice-and-how-do-you-fix-it)
- [169: How do you say "on every animation frame" in RxJS?](#169-how-do-you-say-on-every-animation-frame-in-rxjs)
- [170: How do you say "tell me how long it took" in RxJS?](#170-how-do-you-say-tell-me-how-long-it-took-in-rxjs)
- [171: How do you say "get ready, but don't start until I say so" in RxJS?](#171-how-do-you-say-get-ready-but-dont-start-until-i-say-so-in-rxjs)
- [172: What happens when nobody handles an error, and how do you set a default for that?](#172-what-happens-when-nobody-handles-an-error-and-how-do-you-set-a-default-for-that)
- [173: Where should retry go so that "try the request again" doesn't restart everything?](#173-where-should-retry-go-so-that-try-the-request-again-doesnt-restart-everything)
- [174: How do you translate a full "Save button" requirement into RxJS?](#174-how-do-you-translate-a-full-save-button-requirement-into-rxjs)
- [175: How do you translate a complete "search box" requirement into RxJS?](#175-how-do-you-translate-a-complete-search-box-requirement-into-rxjs)
- [176: How do you say "load the user, then their orders and settings at the same time" in RxJS?](#176-how-do-you-say-load-the-user-then-their-orders-and-settings-at-the-same-time-in-rxjs)
- [177: How do you say "upload these files, 3 at a time, and show the total progress" in RxJS?](#177-how-do-you-say-upload-these-files-3-at-a-time-and-show-the-total-progress-in-rxjs)
- [178: How do you say "load more on scroll, and stop when there is nothing left" in RxJS?](#178-how-do-you-say-load-more-on-scroll-and-stop-when-there-is-nothing-left-in-rxjs)
- [179: How do you say "tell me when it changes, but not about the starting state" in RxJS?](#179-how-do-you-say-tell-me-when-it-changes-but-not-about-the-starting-state-in-rxjs)
- [180: How do you add your own word to the RxJS dictionary?](#180-how-do-you-add-your-own-word-to-the-rxjs-dictionary)
- [181: How do you say "wait until the user stops typing, unless they press Enter" in RxJS?](#181-how-do-you-say-wait-until-the-user-stops-typing-unless-they-press-enter-in-rxjs)
- [182: Why does "log after subscribing" sometimes print before the values and sometimes after?](#182-why-does-log-after-subscribing-sometimes-print-before-the-values-and-sometimes-after)
- [183: How do you test that your RxJS really says "wait until the user stops typing"?](#183-how-do-you-test-that-your-rxjs-really-says-wait-until-the-user-stops-typing)
- [184: How do you read a marble diagram as plain English?](#184-how-do-you-read-a-marble-diagram-as-plain-english)
- [185: Which English sentences describe streams that never end on their own?](#185-which-english-sentences-describe-streams-that-never-end-on-their-own)
- [186: What happens if you ask for "the last value" of a stream that never ends?](#186-what-happens-if-you-ask-for-the-last-value-of-a-stream-that-never-ends)
- [187: What is the difference between "what is it right now" and "tell me whenever it changes"?](#187-what-is-the-difference-between-what-is-it-right-now-and-tell-me-whenever-it-changes)
- [188: In Angular, when should "the current value" be a signal and "things that happen" be an observable?](#188-in-angular-when-should-the-current-value-be-a-signal-and-things-that-happen-be-an-observable)
- [189: How do you say "keep retrying, but stop when the user leaves the page" in RxJS?](#189-how-do-you-say-keep-retrying-but-stop-when-the-user-leaves-the-page-in-rxjs)
- [190: Why can "cache the latest value for everyone" cause a leak with shareReplay?](#190-why-can-cache-the-latest-value-for-everyone-cause-a-leak-with-sharereplay)
- [191: How do you translate "when X, do Y" without nesting subscribe calls?](#191-how-do-you-translate-when-x-do-y-without-nesting-subscribe-calls)
- [192: How do you say "if this, use that stream, otherwise the other one" in RxJS?](#192-how-do-you-say-if-this-use-that-stream-otherwise-the-other-one-in-rxjs)
- [193: How do you say "split these into two groups and handle each differently" in RxJS?](#193-how-do-you-say-split-these-into-two-groups-and-handle-each-differently-in-rxjs)
- [194: How do you say "keep the state in one place and let parts of the app watch only their piece" in RxJS?](#194-how-do-you-say-keep-the-state-in-one-place-and-let-parts-of-the-app-watch-only-their-piece-in-rxjs)
- [195: How would you translate this RxJS back into English, and what bug does that show?](#195-how-would-you-translate-this-rxjs-back-into-english-and-what-bug-does-that-show)
- [196: How would you read this sync logic as a sentence?](#196-how-would-you-read-this-sync-logic-as-a-sentence)
- [197: Which English words point to switchMap, concatMap, mergeMap and exhaustMap?](#197-which-english-words-point-to-switchmap-concatmap-mergemap-and-exhaustmap)
- [198: How do you say "wait until they stop typing, but never wait more than 2 seconds" in RxJS?](#198-how-do-you-say-wait-until-they-stop-typing-but-never-wait-more-than-2-seconds-in-rxjs)
- [199: How do you say "if it fails, try again when the user clicks Try again" in RxJS?](#199-how-do-you-say-if-it-fails-try-again-when-the-user-clicks-try-again-in-rxjs)
- [200: How do you say "keep showing the old results while the new ones load" in RxJS?](#200-how-do-you-say-keep-showing-the-old-results-while-the-new-ones-load-in-rxjs)
- [201: How do you say "check again 5 seconds after the last check finished" in RxJS?](#201-how-do-you-say-check-again-5-seconds-after-the-last-check-finished-in-rxjs)
- [202: How do you say "when both of these have happened, in any order" in RxJS?](#202-how-do-you-say-when-both-of-these-have-happened-in-any-order-in-rxjs)
- [203: How do you say "show the toasts one after another, each for its own time" in RxJS?](#203-how-do-you-say-show-the-toasts-one-after-another-each-for-its-own-time-in-rxjs)
- [204: How do you say "these two inputs mirror each other" without an endless loop?](#204-how-do-you-say-these-two-inputs-mirror-each-other-without-an-endless-loop)
- [205: How do you say "collect the ids asked for in the next 50 ms and load them in one request" in RxJS?](#205-how-do-you-say-collect-the-ids-asked-for-in-the-next-50-ms-and-load-them-in-one-request-in-rxjs)
- [206: What is the difference between "one item every 100 ms" and "at least 100 ms between items"?](#206-what-is-the-difference-between-one-item-every-100-ms-and-at-least-100-ms-between-items)
- [207: How do you say "show the full list, then apply live updates, without missing any in between" in RxJS?](#207-how-do-you-say-show-the-full-list-then-apply-live-updates-without-missing-any-in-between-in-rxjs)
- [208: How do you say "don't show the same message twice within 5 seconds" in RxJS?](#208-how-do-you-say-dont-show-the-same-message-twice-within-5-seconds-in-rxjs)
- [209: What is a reliable method for turning a long requirement into an RxJS pipe?](#209-what-is-a-reliable-method-for-turning-a-long-requirement-into-an-rxjs-pipe)
- [210: When is RxJS the wrong translation for a sentence?](#210-when-is-rxjs-the-wrong-translation-for-a-sentence)

---

# Easy Questions (1-70)

## 1: What does it mean to translate English into RxJS?

Most UI and async requirements are already written as sentences: "when the user clicks Save, send the form, but ignore extra clicks while it is saving". Translating means finding the RxJS word for each part of that sentence.

A simple rule of thumb:

- Things that happen over time (clicks, keystrokes, responses, timers) are **observables**.
- Words like "when", "every time" and "after" tell you where the stream starts.
- Words like "only", "until", "at most", "ignore" and "then" are **operators**.
- "Do something" at the end is the **subscribe** call.

> When the user clicks, log "clicked", but only the first 3 times.

```js
import { fromEvent, take } from "rxjs";

fromEvent(document, "click")
  .pipe(take(3))
  .subscribe(() => console.log("clicked"));
```

Once you know the dictionary, you can read RxJS code back as English too, which makes code reviews much easier.

## 2: How do you say "something that happens over time" in RxJS?

> The clicks on this button.

**RxJS:** `Observable`

```js
import { fromEvent } from "rxjs";

const button = document.querySelector("#save");
const clicks$ = fromEvent(button, "click");
```

An observable is a description of values that will arrive over time: zero, one or many of them, and then maybe a "done" or an "error". The `$` at the end of the name is just a common habit that tells readers "this is a stream".

## 3: How do you say "start listening" in RxJS?

> Start listening to clicks and log each one.

**RxJS:** `subscribe`

```js
import { fromEvent } from "rxjs";

const subscription = fromEvent(document, "click").subscribe((event) => {
  console.log("clicked at", event.clientX, event.clientY);
});
```

Nothing happens until you subscribe. An observable on its own is like a recipe; `subscribe` is the moment you start cooking. Most streams run their setup code again for each new subscriber.

## 4: How do you say "stop listening" in RxJS?

> Stop listening to clicks.

**RxJS:** `unsubscribe`

```js
import { fromEvent } from "rxjs";

const subscription = fromEvent(document, "click").subscribe(() =>
  console.log("click"),
);

// later
subscription.unsubscribe();
```

`unsubscribe` removes the event listener, clears timers and cancels pending requests that the stream set up. If you forget it on streams that never end (like clicks or intervals), you get memory leaks and handlers that still run after the page part is gone.

## 5: How do you say "every time the user clicks" in RxJS?

> Every time the user clicks the button, count up.

**RxJS:** `fromEvent`

```js
import { fromEvent } from "rxjs";

let count = 0;
fromEvent(document.querySelector("#plus"), "click").subscribe(() => {
  count += 1;
  console.log(count);
});
```

`fromEvent` turns any DOM event, Node.js `EventEmitter` event or similar source into an observable. "Every time X happens" almost always starts with `fromEvent`.

## 6: How do you say "every second" in RxJS?

> Every second, print the time.

**RxJS:** `interval`

```js
import { interval } from "rxjs";

interval(1000).subscribe(() => console.log(new Date().toLocaleTimeString()));
```

`interval(1000)` emits 0, 1, 2, 3... with one second between each value. Note that the first value comes after one second, not right away. If you want "now and then every second", use `timer(0, 1000)`.

## 7: How do you say "after 2 seconds" in RxJS?

> After 2 seconds, hide the toast.

**RxJS:** `timer`

```js
import { timer } from "rxjs";

timer(2000).subscribe(() => hideToast());
```

`timer(2000)` waits 2 seconds, emits one value (0) and completes. With a second argument, `timer(2000, 1000)` waits 2 seconds and then keeps ticking every second.

## 8: How do you say "turn each value into something else" in RxJS?

> Turn every click into the x position of the mouse.

**RxJS:** `map`

```js
import { fromEvent, map } from "rxjs";

const x$ = fromEvent(document, "click").pipe(map((event) => event.clientX));

x$.subscribe((x) => console.log(x));
```

`map` is the "turn into" or "convert to" word. It works like `Array.prototype.map`, but for values that arrive over time.

## 9: How do you say "only the ones that..." in RxJS?

> Only the key presses that are Enter.

**RxJS:** `filter`

```js
import { fromEvent, filter } from "rxjs";

const enter$ = fromEvent(document, "keydown").pipe(
  filter((event) => event.key === "Enter"),
);
```

"Only if", "only when" and "only the ones that" all translate to `filter`. Values that fail the test are dropped; nothing is sent in their place.

## 10: How do you say "just the first one" in RxJS?

> Give me only the first click, then stop listening.

**RxJS:** `take(1)` or `first()`

```js
import { fromEvent, take } from "rxjs";

fromEvent(document, "click")
  .pipe(take(1))
  .subscribe(() => console.log("first click"));
```

`take(1)` takes one value and completes, which also removes the listener. `first()` does the same but throws an `EmptyError` if the stream completes without any value, so prefer `take(1)` unless "there must be one" is part of the meaning.

## 11: How do you say "only the first five" in RxJS?

> Log the first five key presses, then stop.

**RxJS:** `take(n)`

```js
import { fromEvent, take } from "rxjs";

fromEvent(document, "keydown")
  .pipe(take(5))
  .subscribe((event) => console.log(event.key));
```

After the fifth value, `take` completes the stream and unsubscribes from the source. It is the simplest way to say "this many and no more".

## 12: How do you say "only the last one" in RxJS?

> When the list finishes loading, give me only the last item.

**RxJS:** `last()` or `takeLast(n)`

```js
import { of, last, takeLast } from "rxjs";

of(1, 2, 3, 4).pipe(last()).subscribe(console.log); // 4
of(1, 2, 3, 4).pipe(takeLast(2)).subscribe(console.log); // 3, 4
```

"Last" only makes sense for a stream that ends. Both operators wait for the source to complete before they emit, so on a click stream they would wait forever.

## 13: How do you say "ignore the first three" in RxJS?

> Ignore the first three values, then give me the rest.

**RxJS:** `skip(n)`

```js
import { interval, skip } from "rxjs";

interval(1000).pipe(skip(3)).subscribe(console.log); // 3, 4, 5, ...
```

`skip` is the opposite of `take`. A common use is `skip(1)` to ignore the starting value of a `BehaviorSubject` and react only to real changes.

## 14: How do you say "do something on the side, without changing the value" in RxJS?

> Log every value, but pass it on unchanged.

**RxJS:** `tap`

```js
import { of, tap, map } from "rxjs";

of(1, 2, 3)
  .pipe(
    tap((value) => console.log("before", value)),
    map((value) => value * 10),
  )
  .subscribe((value) => console.log("after", value));
```

`tap` is for side effects: logging, saving to local storage, setting a loading flag. Whatever it returns is ignored, so the value moves on as it was.

## 15: How do you say "only when it changes" in RxJS?

> Tell me the window width, but only when it is different from the last one.

**RxJS:** `distinctUntilChanged`

```js
import { fromEvent, map, distinctUntilChanged } from "rxjs";

fromEvent(window, "resize")
  .pipe(
    map(() => window.innerWidth),
    distinctUntilChanged(),
  )
  .subscribe((width) => console.log(width));
```

It compares each value with the one just before it, using `===` by default. Equal neighbors are dropped. It does not remember older values, so 1, 2, 1 passes through.

## 16: How do you say "never the same value twice" in RxJS?

> Give me each user id only once, no matter how often it shows up.

**RxJS:** `distinct`

```js
import { of, distinct } from "rxjs";

of(1, 2, 1, 3, 2).pipe(distinct()).subscribe(console.log); // 1, 2, 3
```

Unlike `distinctUntilChanged`, `distinct` remembers every value it has seen. On a long-lived stream that set keeps growing, so pass a key selector and a flush stream (`distinct(keyFn, flush$)`) if you need to clear it.

## 17: How do you say "keep a running total" in RxJS?

> Every time the user adds an item, show the new total price.

**RxJS:** `scan`

```js
import { of, scan } from "rxjs";

const prices$ = of(10, 5, 20);

prices$.pipe(scan((total, price) => total + price, 0)).subscribe(console.log); // 10, 15, 35
```

`scan` is like `Array.prototype.reduce`, but it emits every step. "So far", "running", "keep track of" and "accumulate" usually mean `scan`.

## 18: How do you say "add it all up at the end" in RxJS?

> When all orders are in, give me the total.

**RxJS:** `reduce`

```js
import { of, reduce } from "rxjs";

of(10, 5, 20)
  .pipe(reduce((total, price) => total + price, 0))
  .subscribe(console.log); // 35
```

`reduce` emits only once, after the source completes. If the words are "at the end" use `reduce`; if they are "so far" use `scan`.

## 19: How do you say "start with this value" in RxJS?

> Show "Loading..." first, then the real data.

**RxJS:** `startWith`

```js
import { startWith } from "rxjs";
import { ajax } from "rxjs/ajax";

ajax
  .getJSON("/api/user")
  .pipe(startWith("Loading..."))
  .subscribe((value) => render(value));
```

`startWith` emits its value right away on subscribe, before anything from the source. It is handy for initial state and for making `combineLatest` emit without waiting.

## 20: How do you say "finish with this value" in RxJS?

> After the last message, add "That's all".

**RxJS:** `endWith`

```js
import { of, endWith } from "rxjs";

of("Hi", "How are you?").pipe(endWith("That's all")).subscribe(console.log);
```

`endWith` emits its values when the source completes. If the source never completes, the extra value never shows up.

## 21: How do you say "wait until the user stops typing" in RxJS?

> Wait until the user has stopped typing for 300 ms, then give me the text.

**RxJS:** `debounceTime`

```js
import { fromEvent, map, debounceTime } from "rxjs";

const input = document.querySelector("#search");

fromEvent(input, "input")
  .pipe(
    map(() => input.value),
    debounceTime(300),
  )
  .subscribe((text) => console.log(text));
```

Each new value restarts the 300 ms wait. Only a value that is followed by 300 ms of silence gets through. "Once things calm down" and "after a pause" also mean `debounceTime`.

## 22: How do you say "at most once per second" in RxJS?

> Handle scroll events, but at most once per second.

**RxJS:** `throttleTime`

```js
import { fromEvent, throttleTime } from "rxjs";

fromEvent(window, "scroll")
  .pipe(throttleTime(1000))
  .subscribe(() => console.log(window.scrollY));
```

`throttleTime` lets the first value through and then ignores everything for the next second. Compare with `debounceTime`: throttle gives you regular updates during the activity, debounce waits until the activity is over.

## 23: How do you say "wait a bit before passing it on" in RxJS?

> Show each notification half a second after it arrives.

**RxJS:** `delay`

```js
import { of, delay } from "rxjs";

of("New message").pipe(delay(500)).subscribe(console.log);
```

`delay` shifts every value later by the same amount but keeps all of them and keeps their order. It does not drop anything, which is the key difference from `debounceTime`.

## 24: How do you say "give me these values" in RxJS?

> Give me 1, 2 and 3, then finish.

**RxJS:** `of`

```js
import { of } from "rxjs";

of(1, 2, 3).subscribe({
  next: (value) => console.log(value),
  complete: () => console.log("done"),
});
```

`of` emits its arguments one by one, right away and synchronously, then completes. It is great for tests, fallbacks and default values.

## 25: How do you say "turn this array or promise into a stream" in RxJS?

> Take this list of ids and handle them one by one as a stream.

**RxJS:** `from`

```js
import { from } from "rxjs";

from([1, 2, 3]).subscribe(console.log); // 1, 2, 3
from(fetch("/api/user")).subscribe((response) => console.log(response.status));
```

`from` accepts arrays, promises, iterables, async iterables and other observables. Note the difference with `of`: `of([1, 2, 3])` emits the whole array once, `from([1, 2, 3])` emits three numbers.

## 26: How do you say "nothing, just finish" in RxJS?

> If there is no user id, do nothing and finish.

**RxJS:** `EMPTY`

```js
import { EMPTY } from "rxjs";
import { ajax } from "rxjs/ajax";

function loadUser(id) {
  return id ? ajax.getJSON(`/api/users/${id}`) : EMPTY;
}
```

`EMPTY` completes right away with no values. It is the usual "skip this" answer inside `switchMap`, `mergeMap` and `catchError`.

## 27: How do you say "never, keep waiting forever" in RxJS?

> While the app is paused, don't send anything and don't finish either.

**RxJS:** `NEVER`

```js
import { NEVER } from "rxjs";

const paused$ = NEVER; // no values, no complete, no error
```

`NEVER` is useful when completing would trigger something you don't want, for example `concat` moving on or `forkJoin` giving up. Be careful: anything waiting for it to complete will wait forever.

## 28: How do you say "fail with this error" in RxJS?

> If the form is invalid, fail with "Invalid form".

**RxJS:** `throwError`

```js
import { of, throwError } from "rxjs";

function save(form) {
  return form.valid
    ? of(form.value)
    : throwError(() => new Error("Invalid form"));
}
```

In RxJS 7 you pass a factory function to `throwError`, so a new error is created for each subscriber. Passing the error object directly still works but is deprecated.

## 29: How do you say "if something goes wrong, use this instead" in RxJS?

> Load the settings. If that fails, use the default settings.

**RxJS:** `catchError`

```js
import { of, catchError } from "rxjs";
import { ajax } from "rxjs/ajax";

const defaults = { theme: "light" };

ajax
  .getJSON("/api/settings")
  .pipe(catchError(() => of(defaults)))
  .subscribe((settings) => applySettings(settings));
```

`catchError` replaces the failed stream with the stream you return. Return `of(value)` for a fallback, `EMPTY` to finish quietly, or `throwError` to pass on a different error.

## 30: How do you say "try again if it fails" in RxJS?

> Load the data, and if it fails, try again up to 3 times.

**RxJS:** `retry`

```js
import { retry } from "rxjs";
import { ajax } from "rxjs/ajax";

ajax
  .getJSON("/api/data")
  .pipe(retry(3))
  .subscribe({ next: render, error: showError });
```

`retry` subscribes to the source again after an error. With `retry(3)` you get up to 4 attempts in total. If all of them fail, the last error goes to the subscriber.

## 31: How do you say "do it again when it's done" in RxJS?

> Play the animation, and when it ends, play it again, three times in total.

**RxJS:** `repeat`

```js
import { of, repeat } from "rxjs";

of("frame 1", "frame 2").pipe(repeat(3)).subscribe(console.log);
```

`repeat` is to "complete" what `retry` is to "error": it subscribes again when the source finishes successfully. Without a count it repeats forever.

## 32: How do you say "when it's all over, no matter how" in RxJS?

> When the request ends, success or failure, hide the spinner.

**RxJS:** `finalize`

```js
import { finalize } from "rxjs";
import { ajax } from "rxjs/ajax";

showSpinner();
ajax
  .getJSON("/api/report")
  .pipe(finalize(() => hideSpinner()))
  .subscribe({ next: render, error: showError });
```

`finalize` runs on complete, on error and on unsubscribe. It is the RxJS version of a `finally` block.

## 33: How do you say "either one" or "both, as they come" in RxJS?

> React to a click on the button or a press of the Enter key.

**RxJS:** `merge`

```js
import { fromEvent, filter, merge } from "rxjs";

const click$ = fromEvent(document.querySelector("#send"), "click");
const enter$ = fromEvent(document, "keydown").pipe(
  filter((e) => e.key === "Enter"),
);

merge(click$, enter$).subscribe(() => sendMessage());
```

`merge` passes along values from all sources as soon as each one arrives. It is the "or" for events: any of them will do.

## 34: How do you say "one after another" in RxJS?

> Show the intro, and when it is done, show the main content.

**RxJS:** `concat`

```js
import { of, concat, delay } from "rxjs";

const intro$ = of("intro").pipe(delay(1000));
const main$ = of("main content");

concat(intro$, main$).subscribe(console.log); // intro, main content
```

`concat` subscribes to the next source only after the previous one completes. If the first source never completes, the second one never starts.

## 35: How do you say "whoever comes first wins" in RxJS?

> Use whichever server answers first.

**RxJS:** `race`

```js
import { race } from "rxjs";
import { ajax } from "rxjs/ajax";

race(
  ajax.getJSON("https://eu.example.com/data"),
  ajax.getJSON("https://us.example.com/data"),
).subscribe(render);
```

`race` picks the first source to emit anything and unsubscribes from all the others. The losing requests are cancelled.

## 36: How do you say "pair them up one by one" in RxJS?

> Match each question with its answer, first with first, second with second.

**RxJS:** `zip`

```js
import { of, zip } from "rxjs";

const questions$ = of("2 + 2?", "3 + 3?");
const answers$ = of(4, 6);

zip(questions$, answers$).subscribe(([q, a]) => console.log(q, a));
```

`zip` waits until every source has a value at the same position, then emits them together as an array. If one source is much faster, its values pile up in memory while waiting for a partner.

## 37: How do you say "wait for all of them to finish" in RxJS?

> Load the user and the settings, and when both are done, show the page.

**RxJS:** `forkJoin`

```js
import { forkJoin } from "rxjs";
import { ajax } from "rxjs/ajax";

forkJoin({
  user: ajax.getJSON("/api/user"),
  settings: ajax.getJSON("/api/settings"),
}).subscribe(({ user, settings }) => showPage(user, settings));
```

`forkJoin` waits for every source to complete and then emits their last values once. It is the RxJS version of `Promise.all`. If any source errors, the whole thing errors; if any source completes with no value, `forkJoin` completes with nothing.

## 38: How do you say "the latest of each" in RxJS?

> Whenever the price or the quantity changes, show price times quantity.

**RxJS:** `combineLatest`

```js
import { combineLatest, map } from "rxjs";

combineLatest([price$, quantity$])
  .pipe(map(([price, quantity]) => price * quantity))
  .subscribe((total) => console.log(total));
```

After each source has emitted at least once, `combineLatest` emits a new array every time any of them changes, with the latest value from each. Think of a spreadsheet cell that depends on other cells.

## 39: How do you say "just this one field" in RxJS?

> From each user, give me only the name.

**RxJS:** `map`

```js
import { of, map } from "rxjs";

of({ name: "Ana", age: 30 }, { name: "Ben", age: 25 })
  .pipe(map((user) => user.name))
  .subscribe(console.log);
```

Older code uses `pluck('name')` for this. `pluck` is deprecated in RxJS 7 because `map` with optional chaining does the same job and is type-safe.

## 40: How do you say "until something happens" in RxJS?

> Track the mouse until the user clicks.

**RxJS:** `takeUntil`

```js
import { fromEvent, takeUntil } from "rxjs";

fromEvent(document, "mousemove")
  .pipe(takeUntil(fromEvent(document, "click")))
  .subscribe((e) => console.log(e.clientX, e.clientY));
```

`takeUntil(notifier$)` passes values through until the notifier emits its first value, then completes. "Until", "stop when" and "as soon as X, stop" all point to `takeUntil`.

## 41: How do you say "as long as a condition is true" in RxJS?

> Keep counting while the number is below 5.

**RxJS:** `takeWhile`

```js
import { interval, takeWhile } from "rxjs";

interval(500)
  .pipe(takeWhile((n) => n < 5))
  .subscribe(console.log); // 0, 1, 2, 3, 4
```

The condition is checked against each value. The first value that fails it ends the stream, and that value is not emitted. Use `takeUntil` when the stop signal is another event, and `takeWhile` when it depends on the value itself.

## 42: How do you say "skip them while a condition is true" in RxJS?

> Ignore the readings while the sensor is warming up (values under 10).

**RxJS:** `skipWhile`

```js
import { of, skipWhile } from "rxjs";

of(2, 5, 12, 3, 15)
  .pipe(skipWhile((value) => value < 10))
  .subscribe(console.log); // 12, 3, 15
```

Once the condition fails one time, `skipWhile` stops checking and lets everything through, including the 3 above. If you want to drop every small value, you need `filter` instead.

## 43: How do you say "ignore everything until something happens" in RxJS?

> Ignore key presses until the game starts.

**RxJS:** `skipUntil`

```js
import { fromEvent, skipUntil } from "rxjs";

const start$ = fromEvent(document.querySelector("#start"), "click");

fromEvent(document, "keydown")
  .pipe(skipUntil(start$))
  .subscribe((e) => movePlayer(e.key));
```

`skipUntil` drops values until the notifier emits once, then lets everything through for good. It is the mirror image of `takeUntil`.

## 44: How do you say "give me the previous and the current value" in RxJS?

> Every time the score changes, tell me how much it went up or down.

**RxJS:** `pairwise`

```js
import { of, pairwise, map } from "rxjs";

of(10, 15, 12)
  .pipe(
    pairwise(),
    map(([previous, current]) => current - previous),
  )
  .subscribe(console.log); // 5, -3
```

`pairwise` emits `[previous, current]` starting from the second value. The first value has no partner, so it produces nothing on its own.

## 45: How do you say "collect them all into a list" in RxJS?

> Give me all the results as one array.

**RxJS:** `toArray`

```js
import { from, map, toArray } from "rxjs";

from([1, 2, 3])
  .pipe(
    map((n) => n * 2),
    toArray(),
  )
  .subscribe(console.log); // [2, 4, 6]
```

`toArray` waits for the source to complete and then emits one array. On a stream that never completes, it never emits.

## 46: How do you say "in groups of three" in RxJS?

> Send the log lines to the server in batches of three.

**RxJS:** `bufferCount`

```js
import { of, bufferCount } from "rxjs";

of("a", "b", "c", "d", "e").pipe(bufferCount(3)).subscribe(console.log); // ['a', 'b', 'c'], ['d', 'e']
```

`bufferCount(n)` collects values into arrays of size `n`. When the source completes, the leftover values come out as a smaller last batch.

## 47: How do you say "collect everything that happened in the last two seconds" in RxJS?

> Every 2 seconds, give me all the clicks from that period.

**RxJS:** `bufferTime`

```js
import { fromEvent, bufferTime } from "rxjs";

fromEvent(document, "click")
  .pipe(bufferTime(2000))
  .subscribe((clicks) => console.log(clicks.length, "clicks"));
```

`bufferTime` emits an array on a fixed timer, even if the array is empty. Add `filter((list) => list.length > 0)` if you only care about periods with activity.

## 48: How do you say "are all of them valid" in RxJS?

> When all the answers are in, tell me if every one is correct.

**RxJS:** `every`

```js
import { of, every } from "rxjs";

of(true, true, false)
  .pipe(every((correct) => correct))
  .subscribe(console.log); // false
```

`every` emits `false` as soon as one value fails, and completes. If all values pass, it emits `true` when the source completes.

## 49: How do you say "find the first one that matches" in RxJS?

> Find the first user who is an admin.

**RxJS:** `find`

```js
import { from, find } from "rxjs";

from([{ name: "Ana" }, { name: "Ben", admin: true }])
  .pipe(find((user) => user.admin))
  .subscribe(console.log); // { name: 'Ben', admin: true }
```

`find` emits the first matching value and completes. If nothing matches, it emits `undefined` when the source completes. `first(predicate)` is similar, but it throws an `EmptyError` instead of emitting `undefined`.

## 50: How do you say "is there anything at all" in RxJS?

> Tell me if the search returned no results.

**RxJS:** `isEmpty`

```js
import { EMPTY, of, isEmpty } from "rxjs";

EMPTY.pipe(isEmpty()).subscribe(console.log); // true
of("result").pipe(isEmpty()).subscribe(console.log); // false
```

`isEmpty` answers as soon as it knows: `false` on the first value, or `true` when the source completes without any.

## 51: How do you say "if nothing comes, use this default" in RxJS?

> If there are no saved drafts, start with an empty one.

**RxJS:** `defaultIfEmpty`

```js
import { EMPTY, defaultIfEmpty } from "rxjs";

EMPTY.pipe(defaultIfEmpty({ text: "" })).subscribe(console.log); // { text: '' }
```

It only kicks in when the source completes without emitting anything. Note that `null` or `undefined` values count as values, so they don't trigger the default.

## 52: How do you say "how many were there" in RxJS?

> When the upload is done, tell me how many files failed.

**RxJS:** `count`

```js
import { from, count } from "rxjs";

from(results)
  .pipe(count((result) => !result.ok))
  .subscribe((failed) => console.log(failed, "failed"));
```

`count` emits once, when the source completes. With a predicate it counts only the matching values.

## 53: How do you say "the biggest one" or "the smallest one" in RxJS?

> Out of all the bids, give me the highest.

**RxJS:** `max` and `min`

```js
import { from, max, min } from "rxjs";

from([5, 12, 8]).pipe(max()).subscribe(console.log); // 12
from([{ price: 5 }, { price: 3 }])
  .pipe(min((a, b) => a.price - b.price))
  .subscribe(console.log); // { price: 3 }
```

Both wait for the source to complete. For objects, pass a compare function, the same kind you would pass to `Array.prototype.sort`.

## 54: How do you say "number each one" in RxJS?

> Show each message with its position: "1. Hi", "2. Hello".

**RxJS:** `map` with the index argument

```js
import { of, map } from "rxjs";

of("Hi", "Hello")
  .pipe(map((text, index) => `${index + 1}. ${text}`))
  .subscribe(console.log);
```

Most operators that take a function (`map`, `filter`, `tap`, `takeWhile` and others) also pass a zero-based index as the second argument. The index restarts for every new subscription.

## 55: How do you say "give up if it takes too long" in RxJS?

> If the server doesn't answer within 5 seconds, show an error.

**RxJS:** `timeout`

```js
import { timeout } from "rxjs";
import { ajax } from "rxjs/ajax";

ajax
  .getJSON("/api/slow")
  .pipe(timeout(5000))
  .subscribe({ next: render, error: (err) => showError(err.name) }); // 'TimeoutError'
```

If no value arrives in time, `timeout` unsubscribes from the source (cancelling the request) and errors with a `TimeoutError`. You can also pass a config object with `first`, `each` and `with` for more control.

## 56: How do you say "I don't care about the values, just tell me when it's done" in RxJS?

> Run the save, and only tell me when it has finished.

**RxJS:** `ignoreElements`

```js
import { ignoreElements } from "rxjs";

saveAll$.pipe(ignoreElements()).subscribe({
  complete: () => console.log("all saved"),
  error: (err) => console.error(err),
});
```

`ignoreElements` drops every value but still passes on complete and error. It is also useful inside `concat` or `merge` when a stream should run without adding values to the output.

## 57: How do you say "build it fresh each time someone listens" in RxJS?

> Every time someone subscribes, read the current time at that moment.

**RxJS:** `defer`

```js
import { defer, of } from "rxjs";

const now$ = defer(() => of(Date.now()));

now$.subscribe(console.log);
setTimeout(() => now$.subscribe(console.log), 1000); // a different time
```

`defer` runs its factory on subscribe, not when you create the observable. Wrapping `fetch` or any promise-returning function in `defer` makes it lazy and retryable.

## 58: How do you say "a stream I can push values into myself" in RxJS?

> Let me send a "refresh" signal from anywhere in the app.

**RxJS:** `Subject`

```js
import { Subject } from "rxjs";

const refresh$ = new Subject();

refresh$.subscribe(() => console.log("refreshing"));

refresh$.next(); // "refreshing"
```

A `Subject` is both an observable (you can subscribe to it) and an observer (you can call `next`, `error` and `complete` on it). Subscribers only get values pushed after they subscribed.

## 59: How do you say "remember the current value" in RxJS?

> Keep the current theme, and give it to anyone who asks, right away.

**RxJS:** `BehaviorSubject`

```js
import { BehaviorSubject } from "rxjs";

const theme$ = new BehaviorSubject("light");

theme$.subscribe((theme) => console.log("A", theme)); // A light
theme$.next("dark"); // A dark
theme$.subscribe((theme) => console.log("B", theme)); // B dark
console.log(theme$.value); // dark
```

A `BehaviorSubject` needs a starting value and always has a "current" one. New subscribers get it immediately, which makes it a good fit for state.

## 60: How do you say "remember the last few values" in RxJS?

> Show the last 3 chat messages to anyone who joins late.

**RxJS:** `ReplaySubject`

```js
import { ReplaySubject } from "rxjs";

const messages$ = new ReplaySubject(3);

messages$.next("one");
messages$.next("two");
messages$.next("three");
messages$.next("four");

messages$.subscribe(console.log); // two, three, four
```

`ReplaySubject(n)` replays up to `n` past values to new subscribers. A second argument limits how long values are kept, in milliseconds.

## 61: How do you say "only the final result, once it's done" in RxJS?

> Tell everyone the final score, but only when the game is over.

**RxJS:** `AsyncSubject`

```js
import { AsyncSubject } from "rxjs";

const finalScore$ = new AsyncSubject();

finalScore$.subscribe(console.log);
finalScore$.next(10);
finalScore$.next(25);
finalScore$.complete(); // logs 25
```

`AsyncSubject` emits only its last value, and only after `complete` is called. It behaves a lot like a promise. You won't use it often, but it shows up in interviews.

## 62: How do you say "wait for the first value" with async/await?

> In this async function, wait for the first value and carry on.

**RxJS:** `firstValueFrom`

```js
import { firstValueFrom } from "rxjs";
import { ajax } from "rxjs/ajax";

async function loadUser() {
  const user = await firstValueFrom(ajax.getJSON("/api/user"));
  console.log(user.name);
}
```

`firstValueFrom` resolves with the first value and then unsubscribes. If the source completes with no value, it rejects with `EmptyError`, unless you pass `{ defaultValue }`. It replaces the deprecated `toPromise()`.

## 63: How do you say "wait for the last value" with async/await?

> Wait until the stream finishes and give me its final value.

**RxJS:** `lastValueFrom`

```js
import { lastValueFrom, of, delay } from "rxjs";

const value = await lastValueFrom(of(1, 2, 3).pipe(delay(100)));
console.log(value); // 3
```

`lastValueFrom` waits for completion, so never use it on a stream that doesn't end, such as `fromEvent` or `interval`. The promise would never settle.

## 64: How do you say "the numbers from 1 to 10" in RxJS?

> Give me page numbers 1 through 10.

**RxJS:** `range`

```js
import { range } from "rxjs";

range(1, 10).subscribe(console.log); // 1 ... 10
```

`range(start, count)` emits `count` numbers starting at `start`, synchronously. Watch the second argument: it is how many numbers, not where to stop.

## 65: How do you say "make an HTTP request" in RxJS?

> Load the list of products from the API.

**RxJS:** `ajax` or `fromFetch`

```js
import { fromFetch } from "rxjs/fetch";
import { ajax } from "rxjs/ajax";
import { switchMap } from "rxjs";

const products$ = ajax.getJSON("/api/products");

const products2$ = fromFetch("/api/products").pipe(
  switchMap((response) => response.json()),
);
```

Both are lazy and cancel the request on unsubscribe. `ajax` uses `XMLHttpRequest` and can report upload progress. `fromFetch` uses `fetch` and an `AbortController`. In Angular you would use `HttpClient` instead, which also returns observables.

## 66: How do you say "when it's done" in RxJS?

> When all the files are processed, show "Done".

**RxJS:** the `complete` callback

```js
import { from } from "rxjs";

from(["a.txt", "b.txt"]).subscribe({
  next: (file) => console.log("processed", file),
  complete: () => console.log("Done"),
});
```

`complete` is called once when the source says it will send nothing more. Streams like `fromEvent` and `interval` never complete on their own, so "when it's done" needs a `take` or `takeUntil` to give them an end.

## 67: How do you say "if it breaks, tell me" in RxJS?

> If loading fails, show the error message.

**RxJS:** the `error` callback

```js
import { ajax } from "rxjs/ajax";

ajax.getJSON("/api/data").subscribe({
  next: render,
  error: (err) => showError(err.message),
});
```

An error ends the stream: after it, no more values and no `complete`. If you don't pass an `error` callback, the error is reported as unhandled. To recover and keep going, use `catchError` inside the pipe.

## 68: How do you say "when did it happen" in RxJS?

> Log each click together with the time it happened.

**RxJS:** `timestamp`

```js
import { fromEvent, timestamp } from "rxjs";

fromEvent(document, "click")
  .pipe(timestamp())
  .subscribe(({ value, timestamp }) => console.log(value.type, timestamp));
```

`timestamp` wraps each value as `{ value, timestamp }`, where the time comes from the scheduler (by default `Date.now()`).

## 69: How do you say "how long since the last one" in RxJS?

> Tell me how much time passed between key presses.

**RxJS:** `timeInterval`

```js
import { fromEvent, timeInterval } from "rxjs";

fromEvent(document, "keydown")
  .pipe(timeInterval())
  .subscribe(({ value, interval }) => console.log(value.key, interval, "ms"));
```

`timeInterval` wraps each value as `{ value, interval }`. The first interval is measured from the moment you subscribed. It is handy for measuring typing speed or spotting bursts.

## 70: How do you say "replace it with the same thing every time" in RxJS?

> Every click means "1 point".

**RxJS:** `map(() => value)`

```js
import { fromEvent, map, scan } from "rxjs";

fromEvent(document, "click")
  .pipe(
    map(() => 1),
    scan((total, points) => total + points, 0),
  )
  .subscribe(console.log);
```

Older code uses `mapTo(1)`. It is deprecated in RxJS 7 in favor of `map(() => 1)`. Replacing events with constants is a common first step before `merge`, for example `merge(plus$.pipe(map(() => 1)), minus$.pipe(map(() => -1)))`.

# Moderate Questions (71-140)

## 71: How do you say "only while" in RxJS?

> Listen to key presses only while the search box is focused.

**RxJS:** `switchMap` + `takeUntil` (or `skipUntil` + `takeUntil` + `repeat`)

A common first try reads almost word for word like the sentence: skip keys until focus, take keys until blur, then start over.

```js
import { fromEvent, skipUntil, takeUntil, repeat } from "rxjs";

const input = document.querySelector("#search");

const keysWhileFocused$ = fromEvent(input, "keydown").pipe(
  skipUntil(fromEvent(input, "focus")),
  takeUntil(fromEvent(input, "blur")),
  repeat(),
);
```

It works, but it has a gap: if the box is already focused when you subscribe, the first keys are skipped until the user leaves and comes back. A cleaner way is to turn "focused" into a stream of `true`/`false` that knows its starting state, and switch the key stream on and off with it:

```js
import {
  fromEvent,
  merge,
  map,
  startWith,
  distinctUntilChanged,
  switchMap,
  EMPTY,
} from "rxjs";

const input = document.querySelector("#search");

const isFocused$ = merge(
  fromEvent(input, "focus").pipe(map(() => true)),
  fromEvent(input, "blur").pipe(map(() => false)),
).pipe(startWith(document.activeElement === input), distinctUntilChanged());

const keysWhileFocused$ = isFocused$.pipe(
  switchMap((focused) => (focused ? fromEvent(input, "keydown") : EMPTY)),
);
```

This second version reads as "whenever the focus state changes, listen to keys if focused, otherwise to nothing". It also works for any other "while" condition: while online, while the tab is visible, while the user is logged in.

## 72: How do you say "every time X happens, start Y and forget the old Y" in RxJS?

> Every time the user picks a different country, load its cities. If they change their mind, forget the old request.

**RxJS:** `switchMap`

```js
import { fromEvent, map, switchMap } from "rxjs";
import { ajax } from "rxjs/ajax";

const select = document.querySelector("#country");

fromEvent(select, "change")
  .pipe(
    map(() => select.value),
    switchMap((country) => ajax.getJSON(`/api/countries/${country}/cities`)),
  )
  .subscribe(renderCities);
```

`switchMap` unsubscribes from the previous inner stream when a new value comes in, so an old, slow response can never overwrite a newer one. "Only the latest matters" is the English for `switchMap`.

## 73: How do you say "one at a time, in order" in RxJS?

> Save each change, one after another, in the order they were made.

**RxJS:** `concatMap`

```js
import { concatMap } from "rxjs";
import { ajax } from "rxjs/ajax";

changes$
  .pipe(concatMap((change) => ajax.post("/api/changes", change)))
  .subscribe((response) => console.log("saved", response.status));
```

`concatMap` waits for each inner stream to complete before starting the next one, and queues the rest. Use it when order matters and nothing may be skipped, such as writes to a server.

## 74: How do you say "all at once, as they come" in RxJS?

> For every new message, mark it as read on the server. Don't wait for the others.

**RxJS:** `mergeMap`

```js
import { mergeMap } from "rxjs";
import { ajax } from "rxjs/ajax";

newMessages$
  .pipe(mergeMap((message) => ajax.post(`/api/messages/${message.id}/read`)))
  .subscribe();
```

`mergeMap` starts a new inner stream for every value and runs them in parallel. Results come out in whatever order they finish. Use it when the tasks are independent and none should be cancelled.

## 75: How do you say "ignore new ones while busy" in RxJS?

> When the user clicks Pay, send the payment. Ignore more clicks until it is done.

**RxJS:** `exhaustMap`

```js
import { fromEvent, exhaustMap } from "rxjs";
import { ajax } from "rxjs/ajax";

fromEvent(document.querySelector("#pay"), "click")
  .pipe(exhaustMap(() => ajax.post("/api/pay", order)))
  .subscribe(showReceipt);
```

`exhaustMap` drops any value that arrives while an inner stream is still running. It is the answer to "don't double submit", login buttons and "refresh" buttons that people click many times.

## 76: How do you say "at most three at a time" in RxJS?

> Upload all the photos, but no more than 3 at the same time.

**RxJS:** `mergeMap` with a concurrency limit

```js
import { from, mergeMap } from "rxjs";

from(photos)
  .pipe(mergeMap((photo) => uploadPhoto(photo), 3))
  .subscribe((result) => console.log("uploaded", result.name));
```

The second argument of `mergeMap` is how many inner streams may run at once. The rest wait in a queue. `concatMap` is the same thing as `mergeMap(fn, 1)`.

## 77: How do you say "search as I type" in RxJS?

> When the user stops typing, search for the text, but don't search the same text twice, and drop old searches.

**RxJS:** `debounceTime` + `distinctUntilChanged` + `switchMap`

```js
import {
  fromEvent,
  map,
  debounceTime,
  distinctUntilChanged,
  switchMap,
} from "rxjs";
import { ajax } from "rxjs/ajax";

const input = document.querySelector("#search");

fromEvent(input, "input")
  .pipe(
    map(() => input.value.trim()),
    debounceTime(300),
    distinctUntilChanged(),
    switchMap((term) =>
      ajax.getJSON(`/api/search?q=${encodeURIComponent(term)}`),
    ),
  )
  .subscribe(renderResults);
```

Each operator matches one part of the sentence: "when the user stops typing" (`debounceTime`), "not the same text twice" (`distinctUntilChanged`), "drop old searches" (`switchMap`). The order matters: debounce first, then compare, so you compare only the texts that would really be searched.

## 78: How do you say "only search if there are at least 3 letters, otherwise clear the results" in RxJS?

> If the text is shorter than 3 letters, show no results. Otherwise search.

**RxJS:** `switchMap` returning `of([])` or the request

```js
import { of, debounceTime, distinctUntilChanged, switchMap } from "rxjs";
import { ajax } from "rxjs/ajax";

term$
  .pipe(
    debounceTime(300),
    distinctUntilChanged(),
    switchMap((term) =>
      term.length < 3
        ? of([])
        : ajax.getJSON(`/api/search?q=${encodeURIComponent(term)}`),
    ),
  )
  .subscribe(renderResults);
```

A plain `filter` would hide short terms, but the old results would stay on screen. Returning `of([])` from `switchMap` both clears the list and cancels any search still in flight.

## 79: How do you say "when I click, take the latest value of something else" in RxJS?

> When the user clicks Save, send whatever the form contains at that moment.

**RxJS:** `withLatestFrom`

```js
import { fromEvent, withLatestFrom, map } from "rxjs";

fromEvent(saveButton, "click")
  .pipe(
    withLatestFrom(formValue$),
    map(([, value]) => value),
  )
  .subscribe((value) => save(value));
```

Only the click triggers an emission; changes to the form alone do not. That is the difference from `combineLatest`, where any source can trigger. If the form stream has not emitted yet, clicks are dropped, which question 147 looks at more closely.

## 80: How do you say "every 5 seconds, load fresh data" in RxJS?

> Load the prices now and then every 5 seconds.

**RxJS:** `timer(0, period)` + `switchMap` or `exhaustMap`

```js
import { timer, exhaustMap } from "rxjs";
import { ajax } from "rxjs/ajax";

timer(0, 5000)
  .pipe(exhaustMap(() => ajax.getJSON("/api/prices")))
  .subscribe(renderPrices);
```

`timer(0, 5000)` fires right away and then every 5 seconds. With `switchMap`, a request that takes longer than 5 seconds is cancelled by the next tick and may never finish. With `exhaustMap`, a slow request finishes and the ticks during it are skipped, which is usually what polling needs.

## 81: How do you say "keep checking until it's done" in RxJS?

> Check the job status every 2 seconds until it says "done", and show the final status too.

**RxJS:** `timer` + `exhaustMap` + `takeWhile(..., true)`

```js
import { timer, exhaustMap, takeWhile } from "rxjs";
import { ajax } from "rxjs/ajax";

timer(0, 2000)
  .pipe(
    exhaustMap(() => ajax.getJSON(`/api/jobs/${jobId}`)),
    takeWhile((job) => job.status !== "done", true),
  )
  .subscribe((job) => showStatus(job.status));
```

The second argument `true` makes `takeWhile` inclusive: the value that ends the loop (the "done" one) is still emitted. Without it you would stop polling but never see the final result.

## 82: How do you say "retry 3 times, waiting a second between tries" in RxJS?

> If loading fails, wait 1 second and try again, at most 3 times.

**RxJS:** `retry({ count, delay })`

```js
import { retry } from "rxjs";
import { ajax } from "rxjs/ajax";

ajax
  .getJSON("/api/data")
  .pipe(retry({ count: 3, delay: 1000 }))
  .subscribe({ next: render, error: showError });
```

The config form of `retry` replaced the old `retryWhen` pattern, which is deprecated. `delay` can also be a function that returns an observable, which lets you wait longer each time or retry only some errors (see question 142).

## 83: How do you say "if one search fails, show an error but keep the search box working" in RxJS?

> If a search fails, show "Search failed", but let the user search again.

**RxJS:** `catchError` inside `switchMap`

```js
import { of, switchMap, catchError } from "rxjs";
import { ajax } from "rxjs/ajax";

term$
  .pipe(
    switchMap((term) =>
      ajax
        .getJSON(`/api/search?q=${encodeURIComponent(term)}`)
        .pipe(catchError(() => of({ error: "Search failed" }))),
    ),
  )
  .subscribe(render);
```

Where you put `catchError` decides what "keep working" means. Inside `switchMap`, only that one request is replaced and the outer stream lives on. Placed after `switchMap`, the first error ends the whole stream and the search box goes dead.

## 84: How do you say "show a spinner while it loads" in RxJS?

> While the results load, show a spinner. When they arrive, show them.

**RxJS:** `startWith` on the inner stream

```js
import { map, startWith, switchMap } from "rxjs";
import { ajax } from "rxjs/ajax";

const state$ = term$.pipe(
  switchMap((term) =>
    ajax.getJSON(`/api/search?q=${encodeURIComponent(term)}`).pipe(
      map((results) => ({ loading: false, results })),
      startWith({ loading: true, results: [] }),
    ),
  ),
);

state$.subscribe(render);
```

Putting `startWith` inside `switchMap` means every new search first emits a "loading" state and then the result. Modelling loading as part of the value stream avoids a separate flag that can get out of sync.

## 85: How do you say "double click" in RxJS?

> Tell me when the user clicks twice within 250 ms.

**RxJS:** `buffer` + `debounceTime` + `filter`

```js
import { fromEvent, buffer, debounceTime, filter } from "rxjs";

const clicks$ = fromEvent(button, "click");

clicks$
  .pipe(
    buffer(clicks$.pipe(debounceTime(250))),
    filter((clicks) => clicks.length === 2),
  )
  .subscribe(() => console.log("double click"));
```

The idea: collect clicks into a group, and close the group when 250 ms pass with no new click. Groups of two are double clicks; change the check to `=== 3` for triple clicks. The browser also has a `dblclick` event, but this pattern works for any "N times quickly" rule.

## 86: How do you say "press and hold" in RxJS?

> If the user holds the button down for 1 second, delete the item. If they let go earlier, do nothing.

**RxJS:** `switchMap` + `timer` + `takeUntil`

```js
import { fromEvent, switchMap, timer, takeUntil } from "rxjs";

const down$ = fromEvent(button, "pointerdown");
const up$ = fromEvent(document, "pointerup");

down$
  .pipe(switchMap(() => timer(1000).pipe(takeUntil(up$))))
  .subscribe(() => deleteItem());
```

Read it as: "on every press, start a 1 second timer, unless the finger comes up first". Listening for `pointerup` on `document` catches the release even if the pointer has moved off the button.

## 87: How do you say "drag" in RxJS?

> When the user presses on the box, move it with the pointer until they let go.

**RxJS:** `switchMap` + `map` + `takeUntil`

```js
import { fromEvent, switchMap, map, takeUntil } from "rxjs";

const down$ = fromEvent(box, "pointerdown");
const move$ = fromEvent(document, "pointermove");
const up$ = fromEvent(document, "pointerup");

down$
  .pipe(
    switchMap((start) => {
      const offsetX = start.clientX - box.offsetLeft;
      const offsetY = start.clientY - box.offsetTop;
      return move$.pipe(
        map((move) => ({
          x: move.clientX - offsetX,
          y: move.clientY - offsetY,
        })),
        takeUntil(up$),
      );
    }),
  )
  .subscribe(({ x, y }) => {
    box.style.left = `${x}px`;
    box.style.top = `${y}px`;
  });
```

Drag is the classic "between" pattern: from pointer down to pointer up, use the pointer moves. The move listener only exists during a drag, so there is nothing to clean up between drags.

## 88: How do you say "once the user is logged in, load their profile" in RxJS?

> Wait until there is a user, then load their profile once.

**RxJS:** `filter` + `take(1)` + `switchMap`

```js
import { filter, take, switchMap } from "rxjs";
import { ajax } from "rxjs/ajax";

currentUser$
  .pipe(
    filter((user) => user !== null),
    take(1),
    switchMap((user) => ajax.getJSON(`/api/profiles/${user.id}`)),
  )
  .subscribe(renderProfile);
```

English "once" can mean "one time" or "as soon as". With `take(1)` you load one time. If the profile must follow the user when they log out and in as someone else, drop `take(1)` and let `switchMap` handle every change.

## 89: How do you say "enable the button when every field is valid" in RxJS?

> The Submit button is enabled only when the email and the password are both valid.

**RxJS:** `combineLatest` + `map` + `distinctUntilChanged`

```js
import { combineLatest, map, distinctUntilChanged } from "rxjs";

combineLatest([emailValid$, passwordValid$])
  .pipe(
    map((checks) => checks.every(Boolean)),
    distinctUntilChanged(),
  )
  .subscribe((valid) => {
    submitButton.disabled = !valid;
  });
```

"When every field" is about current state, so `combineLatest` fits: it recalculates whenever one field changes. Each field stream should start with a value (for example with `startWith(false)`), or `combineLatest` stays silent until the user has touched all of them.

## 90: How do you say "wait for all of them, even if some fail" in RxJS?

> Load the three widgets. Show the page when all have finished, and show a placeholder for any that failed.

**RxJS:** `forkJoin` with `catchError` on each source

```js
import { forkJoin, of, catchError } from "rxjs";
import { ajax } from "rxjs/ajax";

const safe = (request$) => request$.pipe(catchError(() => of(null)));

forkJoin({
  news: safe(ajax.getJSON("/api/news")),
  weather: safe(ajax.getJSON("/api/weather")),
  stocks: safe(ajax.getJSON("/api/stocks")),
}).subscribe(({ news, weather, stocks }) =>
  renderWidgets(news, weather, stocks),
);
```

Plain `forkJoin` fails as soon as one source fails, like `Promise.all`. Catching each error turns it into a value, which gives you the behavior of `Promise.allSettled`.

## 91: How do you say "do these steps in order, and stop if one fails" in RxJS?

> Create the account, then send the welcome email, then log the event. If any step fails, stop there.

**RxJS:** `concat`

```js
import { concat, defer } from "rxjs";

concat(
  defer(() => createAccount(data)),
  defer(() => sendWelcomeEmail(data.email)),
  defer(() => logEvent("signup")),
).subscribe({
  complete: () => console.log("all steps done"),
  error: (err) => console.error("stopped at a step:", err),
});
```

`concat` starts each step only after the previous one completes, and an error ends everything. `defer` makes sure promise-based steps don't start early, because a promise starts running the moment it is created.

## 92: How do you say "use the result of the first request to make the second one" in RxJS?

> Load the user, then load the orders for that user's id.

**RxJS:** `switchMap` (or `concatMap`) chaining

```js
import { switchMap, map } from "rxjs";
import { ajax } from "rxjs/ajax";

ajax
  .getJSON("/api/me")
  .pipe(
    switchMap((user) =>
      ajax
        .getJSON(`/api/users/${user.id}/orders`)
        .pipe(map((orders) => ({ user, orders }))),
    ),
  )
  .subscribe(({ user, orders }) => render(user, orders));
```

For a single-value source like one HTTP request, `switchMap`, `concatMap`, `mergeMap` and `exhaustMap` all behave the same here. The `map` inside keeps the user around, so the final value has both pieces.

## 93: How do you say "pause and resume" in RxJS?

> Show live updates, but when the user clicks Pause, ignore them until they click Resume.

**RxJS:** `switchMap` to the source or to `EMPTY`

```js
import { switchMap, EMPTY } from "rxjs";

paused$
  .pipe(switchMap((paused) => (paused ? EMPTY : liveUpdates$)))
  .subscribe(render);
```

When `paused$` emits `true`, `switchMap` unsubscribes from the updates; on `false` it subscribes again. Values sent during the pause are lost. If `liveUpdates$` is cold (like `interval`), it starts over from the beginning on resume, so for counters keep it hot with `share` or store the state outside.

## 94: How do you say "when the user presses Enter, take the text" in RxJS?

> When the user presses Enter in the box, send the message if it isn't blank.

**RxJS:** `filter` + `map` + `filter`

```js
import { fromEvent, filter, map } from "rxjs";

fromEvent(input, "keydown")
  .pipe(
    filter((event) => event.key === "Enter"),
    map(() => input.value.trim()),
    filter((text) => text.length > 0),
  )
  .subscribe((text) => {
    sendMessage(text);
    input.value = "";
  });
```

A sentence with two conditions often becomes two `filter` calls with a `map` in between: first decide if the event matters, then extract the data, then check the data.

## 95: How do you say "only when it changed by more than 5" in RxJS?

> Report the temperature only when it moved by more than 5 degrees since the last report.

**RxJS:** `distinctUntilChanged` with a compare function

```js
import { distinctUntilChanged } from "rxjs";

temperature$
  .pipe(
    distinctUntilChanged(
      (previous, current) => Math.abs(current - previous) <= 5,
    ),
  )
  .subscribe(report);
```

The function returns `true` when two values should count as "the same". RxJS compares each new value with the last value it let through, not with the last value it saw, so a slow drift of 1 degree at a time is still reported once it adds up to more than 5.

## 96: How do you say "only when the user's id changes" in RxJS?

> React when a different user is selected, not when the same user's data is refreshed.

**RxJS:** `distinctUntilKeyChanged`

```js
import { distinctUntilKeyChanged } from "rxjs";

selectedUser$
  .pipe(distinctUntilKeyChanged("id"))
  .subscribe((user) => loadUserDetails(user.id));
```

It is a shortcut for `distinctUntilChanged((a, b) => a.id === b.id)`. Objects are compared by reference by default, so without it, every refreshed copy of the same user would count as a change.

## 97: How do you say "react right away, and also don't miss the last one" in RxJS?

> While the user drags the slider, update the preview at most every 100 ms, and always show the final position.

**RxJS:** `throttleTime` with `leading` and `trailing`

```js
import { throttleTime, asyncScheduler } from "rxjs";

sliderValue$
  .pipe(throttleTime(100, asyncScheduler, { leading: true, trailing: true }))
  .subscribe(updatePreview);
```

The default `throttleTime` emits the first value and drops the rest of the window, so the final position can be lost. With `trailing: true`, the last value of each window is sent at the end of it. That gives "fast feedback" and "correct final state" at the same time.

## 98: How do you say "do this separately for each document" in RxJS?

> Auto-save each document 1 second after its own last change, without one document's typing delaying another's save.

**RxJS:** `groupBy` + `mergeMap`

```js
import { groupBy, mergeMap, debounceTime, switchMap } from "rxjs";

edits$
  .pipe(
    groupBy((edit) => edit.documentId),
    mergeMap((edits$) =>
      edits$.pipe(
        debounceTime(1000),
        switchMap((edit) => saveDocument(edit.documentId, edit.content)),
      ),
    ),
  )
  .subscribe();
```

`groupBy` splits one stream into one inner stream per key. Each group gets its own debounce, so "for each X" logic stays separate. To free memory for groups that went quiet, pass a `duration` option to `groupBy`.

## 99: How do you say "keep the last 5" in RxJS?

> Show the 5 most recent notifications, newest last.

**RxJS:** `scan` with a sliding window

```js
import { scan } from "rxjs";

notifications$
  .pipe(scan((list, item) => [...list, item].slice(-5), []))
  .subscribe(renderList);
```

Unlike `bufferCount(5)`, which emits only when a full group is ready, this emits a new list on every value. Create a new array each time instead of pushing into the old one, so change detection in UI frameworks notices the update.

## 100: How do you say "switch on and off with each click" in RxJS?

> Each click on the button turns dark mode on or off.

**RxJS:** `scan`

```js
import { fromEvent, scan, startWith } from "rxjs";

fromEvent(toggleButton, "click")
  .pipe(
    scan((isDark) => !isDark, false),
    startWith(false),
  )
  .subscribe((isDark) => document.body.classList.toggle("dark", isDark));
```

"Toggle", "flip" and "the opposite of last time" all need memory of the previous state, which is what `scan` gives you. `startWith` puts the page in a known state before the first click.

## 101: How do you say "show this source or that source depending on a setting" in RxJS?

> In "live" mode show the live feed; in "history" mode show the saved feed.

**RxJS:** `switchMap` on the setting

```js
import { switchMap } from "rxjs";

mode$
  .pipe(switchMap((mode) => (mode === "live" ? liveFeed$ : historyFeed$)))
  .subscribe(renderFeed);
```

When the mode changes, `switchMap` unsubscribes from the old feed and subscribes to the new one. "Depending on" and "based on the current X" are strong hints for `switchMap`.

## 102: How do you say "load it once and give everyone the same result" in RxJS?

> Load the app config once. Every component that asks should get the same copy without a new request.

**RxJS:** `shareReplay`

```js
import { shareReplay } from "rxjs";
import { ajax } from "rxjs/ajax";

const config$ = ajax.getJSON("/api/config").pipe(shareReplay(1));

config$.subscribe(setupHeader);
config$.subscribe(setupFooter); // no second request
```

`shareReplay(1)` runs the source once for all subscribers and replays the last value to anyone who comes later. For a request that completes, this works as a simple cache for the life of the app.

## 103: How do you say "use one connection for all listeners" in RxJS?

> Several parts of the page show the live price. Open only one price stream, and close it when nobody is looking.

**RxJS:** `share`

```js
import { share } from "rxjs";

const price$ = createPriceStream().pipe(share());

const a = price$.subscribe(updateHeader);
const b = price$.subscribe(updateChart); // same connection

a.unsubscribe();
b.unsubscribe(); // last one left, connection closes
```

Without `share`, every subscriber starts its own price stream. `share` connects on the first subscriber and disconnects when the last one leaves. Unlike `shareReplay`, it does not replay old values to late subscribers.

## 104: How do you say "until this component goes away" in RxJS?

> Listen to window resizes for as long as this component is on the screen.

**RxJS:** `takeUntilDestroyed` in Angular, or `takeUntil(destroy$)` anywhere

```js
import { Component } from "@angular/core";
import { takeUntilDestroyed } from "@angular/core/rxjs-interop";
import { fromEvent } from "rxjs";

@Component({ selector: "app-chart", template: "" })
export class ChartComponent {
  constructor() {
    fromEvent(window, "resize")
      .pipe(takeUntilDestroyed())
      .subscribe(() => this.redraw());
  }

  redraw() {}
}
```

Outside Angular, create a `Subject`, add `takeUntil(destroy$)` as the last operator and call `destroy$.next()` in your cleanup code. Either way, "for as long as X exists" means "until X is destroyed".

## 105: How do you say "count down from 10" in RxJS?

> Show 10, 9, 8 ... 0, one number per second, then say "Go!".

**RxJS:** `timer` + `map` + `take`

```js
import { timer, map, take } from "rxjs";

const start = 10;

timer(0, 1000)
  .pipe(
    map((tick) => start - tick),
    take(start + 1),
  )
  .subscribe({
    next: (n) => console.log(n),
    complete: () => console.log("Go!"),
  });
```

RxJS timers count up, so a countdown is a `map` from "ticks so far" to "seconds left". `take(start + 1)` includes 0 and then completes, which is where "then say Go!" lives.

## 106: How do you say "show it for 3 seconds, then hide it" in RxJS?

> When a message comes in, show it for 3 seconds and then hide it. A newer message replaces the old one and gets its own 3 seconds.

**RxJS:** `switchMap` + `concat` + `timer`

```js
import { of, concat, timer, map, switchMap } from "rxjs";

messages$
  .pipe(
    switchMap((message) =>
      concat(of(message), timer(3000).pipe(map(() => null))),
    ),
  )
  .subscribe((message) => renderToast(message)); // null means "hide"
```

Inside `switchMap`, each message becomes a small story: "show it, wait 3 seconds, hide". A new message cancels the old story, so an old timer can never hide a fresh toast.

## 107: How do you say "ignore clicks until the work is done and a short cooldown has passed" in RxJS?

> When the user clicks Send, send the message. Ignore clicks while it sends and for 1 second after.

**RxJS:** `exhaustMap` + `concat` + `timer` + `ignoreElements`

```js
import { concat, timer, exhaustMap, ignoreElements } from "rxjs";

sendClicks$
  .pipe(
    exhaustMap(() => concat(sendMessage(), timer(1000).pipe(ignoreElements()))),
  )
  .subscribe((result) => console.log("sent", result));
```

`exhaustMap` stays "busy" until its inner stream completes. Adding a silent `timer` to the end of the inner stream stretches the busy time by one second without adding any extra values.

## 108: How do you say "if it's slow, tell the user, but keep waiting" in RxJS?

> Load the report. If it takes more than 3 seconds, show "Still working...", but keep waiting for the result.

**RxJS:** `merge` + `timer` + `takeUntil` + `share`

```js
import { merge, timer, map, takeUntil, share, startWith } from "rxjs";
import { ajax } from "rxjs/ajax";

const report$ = ajax.getJSON("/api/report").pipe(share());

merge(
  report$.pipe(map((data) => ({ status: "done", data }))),
  timer(3000).pipe(
    map(() => ({ status: "slow" })),
    takeUntil(report$),
  ),
)
  .pipe(startWith({ status: "loading" }))
  .subscribe(render);
```

The timer only fires if the report hasn't arrived first. `share` matters: without it, `takeUntil(report$)` would subscribe a second time and send a second request.

## 109: How do you say "if it doesn't answer in 5 seconds, use the backup" in RxJS?

> Ask the main server. If it hasn't answered in 5 seconds, ask the backup server instead.

**RxJS:** `timeout` with a `with` option

```js
import { timeout } from "rxjs";
import { ajax } from "rxjs/ajax";

ajax
  .getJSON("https://main.example.com/data")
  .pipe(
    timeout({
      first: 5000,
      with: () => ajax.getJSON("https://backup.example.com/data"),
    }),
  )
  .subscribe(render);
```

`first` is the time allowed before the first value. When it runs out, `timeout` cancels the main request and switches to the stream returned by `with`, instead of throwing a `TimeoutError`.

## 110: How do you say "use the network, but fall back to the saved copy" in RxJS?

> Load the news. Save every good response. If loading fails, show the last saved copy if there is one.

**RxJS:** `tap` + `catchError`

```js
import { of, throwError, tap, catchError } from "rxjs";
import { ajax } from "rxjs/ajax";

ajax
  .getJSON("/api/news")
  .pipe(
    tap((news) => localStorage.setItem("news", JSON.stringify(news))),
    catchError((error) => {
      const saved = localStorage.getItem("news");
      return saved ? of(JSON.parse(saved)) : throwError(() => error);
    }),
  )
  .subscribe({ next: renderNews, error: showOfflineMessage });
```

`tap` handles "save every good response" and `catchError` handles "if it fails". When there is nothing saved, the original error is passed on, so the user still sees a real error instead of an empty page.

## 111: How do you say "tell me when the user has been idle for 5 minutes" in RxJS?

> If there is no mouse, keyboard or scroll activity for 5 minutes, log the user out.

**RxJS:** `merge` + `startWith` + `switchMap` + `timer`

```js
import { fromEvent, merge, startWith, switchMap, timer } from "rxjs";

const activity$ = merge(
  fromEvent(document, "mousemove"),
  fromEvent(document, "keydown"),
  fromEvent(window, "scroll"),
);

activity$
  .pipe(
    startWith(null),
    switchMap(() => timer(5 * 60 * 1000)),
  )
  .subscribe(() => logOut());
```

Every bit of activity restarts the 5 minute timer; only a full 5 minutes of silence lets it fire. `startWith` starts the timer right away, so a user who never touches anything is also caught. `debounceTime(5 * 60 * 1000)` would work too, but it would not fire if there was no activity at all.

## 112: How do you say "when it fails because we're offline, try again once we're back online" in RxJS?

> If the request fails, wait until the browser is online again, then retry.

**RxJS:** `retry` with a `delay` that returns an observable

```js
import { fromEvent, take, retry } from "rxjs";
import { ajax } from "rxjs/ajax";

ajax
  .getJSON("/api/messages")
  .pipe(retry({ delay: () => fromEvent(window, "online").pipe(take(1)) }))
  .subscribe(renderMessages);
```

When `delay` returns an observable, `retry` waits for that observable to emit before trying again. Here the "wait" is a real event instead of a fixed number of milliseconds, which reads exactly like the sentence.

## 113: How do you say "load more when the user reaches the bottom" in RxJS?

> When the user scrolls near the bottom, load the next page, but never load two pages at once.

**RxJS:** `map` + `distinctUntilChanged` + `filter` + `exhaustMap`

```js
import { fromEvent, map, distinctUntilChanged, filter, exhaustMap } from "rxjs";

const nearBottom$ = fromEvent(window, "scroll").pipe(
  map(
    () =>
      window.innerHeight + window.scrollY >= document.body.offsetHeight - 200,
  ),
  distinctUntilChanged(),
  filter((isNear) => isNear),
);

nearBottom$
  .pipe(exhaustMap((_, index) => loadPage(index + 1)))
  .subscribe(appendItems);
```

`distinctUntilChanged` turns many scroll events into one "reached the bottom" moment, and `exhaustMap` ignores that moment while a page is still loading. The `index` passed to `exhaustMap` only counts values it actually used, so it doubles as the page counter.

## 114: How do you say "load now, and again whenever the user clicks Refresh" in RxJS?

> Load the list when the page opens and every time Refresh is clicked.

**RxJS:** `startWith` + `switchMap`

```js
import { fromEvent, startWith, switchMap } from "rxjs";
import { ajax } from "rxjs/ajax";

fromEvent(refreshButton, "click")
  .pipe(
    startWith(null),
    switchMap(() => ajax.getJSON("/api/items")),
  )
  .subscribe(renderItems);
```

`startWith(null)` acts like a fake first click, so "now" and "on every click" share the same code path. `switchMap` makes sure a fast second click wins over a slow first load.

## 115: How do you say "while resizing, update at most every 100 ms with the newest size" in RxJS?

> As the user resizes the window, update the layout regularly, always using the newest size.

**RxJS:** `auditTime`

```js
import { fromEvent, auditTime, map } from "rxjs";

fromEvent(window, "resize")
  .pipe(
    auditTime(100),
    map(() => ({ width: window.innerWidth, height: window.innerHeight })),
  )
  .subscribe(updateLayout);
```

`auditTime` waits 100 ms after a value and then emits the newest value from that window. `throttleTime` emits the oldest one (the first), and `debounceTime` waits until resizing stops. "Regularly, but the newest" is `auditTime`.

## 116: How do you say "every 10 seconds, send the latest position, but only if it changed" in RxJS?

> Every 10 seconds, report where the user is, unless no new position came in since the last report.

**RxJS:** `sample`

```js
import { interval, sample } from "rxjs";

position$.pipe(sample(interval(10000))).subscribe(sendPositionToServer);
```

`sample(notifier$)` emits the newest source value each time the notifier fires, but only if the source has emitted something new since the last sample. The source sets the data, the notifier sets the rhythm.

## 117: How do you say "tell me when this element scrolls into view" in RxJS?

> When the image comes into view, load it, then stop watching.

**RxJS:** `new Observable` around `IntersectionObserver`, plus `filter` and `take(1)`

```js
import { Observable, filter, take } from "rxjs";

function intersections(element) {
  return new Observable((subscriber) => {
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => subscriber.next(entry));
    });
    observer.observe(element);
    return () => observer.disconnect();
  });
}

intersections(image)
  .pipe(
    filter((entry) => entry.isIntersecting),
    take(1),
  )
  .subscribe(() => {
    image.src = image.dataset.src;
  });
```

When there is no ready-made creation function, wrap the browser API in `new Observable` and return a cleanup function. `take(1)` then triggers that cleanup, which disconnects the observer.

## 118: How do you turn "read the file, then call me back" into an observable?

> Read the config file and give me its contents as a stream.

**RxJS:** `bindNodeCallback`

```js
import { bindNodeCallback, map } from "rxjs";
import fs from "node:fs";

const readFile$ = bindNodeCallback(fs.readFile);

readFile$("./config.json", "utf8")
  .pipe(map((text) => JSON.parse(text)))
  .subscribe({ next: console.log, error: console.error });
```

`bindNodeCallback` turns a function with a Node-style `(error, result)` callback into a function that returns an observable. For callbacks without an error argument, use `bindCallback`. For promise-based APIs like `fs/promises`, `from` or `defer` is simpler.

## 119: How do you say "read every line of this file, one at a time" in RxJS?

> Go through the log file line by line and count the errors.

**RxJS:** `from` with an async iterable

```js
import { from, filter, count } from "rxjs";
import fs from "node:fs";
import readline from "node:readline";

const lines = readline.createInterface({
  input: fs.createReadStream("./app.log"),
});

from(lines)
  .pipe(
    filter((line) => line.includes("ERROR")),
    count(),
  )
  .subscribe((errors) => console.log(errors, "errors"));
```

`from` accepts async iterables, such as readline interfaces, Node streams and async generators. RxJS pulls one item at a time and completes when the iterable ends.

## 120: How do you say "keep the state and update it with every action" in RxJS?

> Start with an empty cart. Add items when "add" happens and remove them when "remove" happens.

**RxJS:** `scan` as a reducer

```js
import { Subject, scan, startWith } from "rxjs";

const actions$ = new Subject();

const cart$ = actions$.pipe(
  scan((cart, action) => {
    switch (action.type) {
      case "add":
        return [...cart, action.item];
      case "remove":
        return cart.filter((item) => item.id !== action.id);
      default:
        return cart;
    }
  }, []),
  startWith([]),
);

cart$.subscribe(renderCart);
actions$.next({ type: "add", item: { id: 1, name: "Book" } });
```

This is the Redux idea in a few lines: a stream of actions folded into a stream of states. Libraries like NgRx build on the same pattern.

## 121: How do you say "keep going even if one of them fails" in RxJS?

> Delete all the selected files. If one delete fails, note it and carry on with the rest.

**RxJS:** `mergeMap` with `catchError` on each inner request

```js
import { from, of, map, mergeMap, catchError } from "rxjs";

from(selectedFiles)
  .pipe(
    mergeMap((file) =>
      deleteFile(file.id).pipe(
        map(() => ({ file, ok: true })),
        catchError((error) => of({ file, ok: false, error })),
      ),
    ),
  )
  .subscribe((result) => showResult(result));
```

An error that reaches the outer stream ends it, and every other delete is cancelled. Turning each failure into a normal value keeps the outer stream alive and gives you a list of what worked and what did not.

## 122: How do you say "load the details for every id and give me one list" in RxJS?

> For each of these 50 ids, load the details, at most 5 at a time, then give me all of them together.

**RxJS:** `mergeMap` with concurrency + `toArray`

```js
import { from, mergeMap, toArray } from "rxjs";
import { ajax } from "rxjs/ajax";

from(ids)
  .pipe(
    mergeMap((id) => ajax.getJSON(`/api/items/${id}`), 5),
    toArray(),
  )
  .subscribe((items) => console.log(items.length));
```

`forkJoin(ids.map(load))` also gives one list and keeps the order of the ids, but it fires all 50 requests at once. `mergeMap` with a limit protects the server, at the cost of results arriving in finishing order.

## 123: How do you say "show a loading bar while any request is running" in RxJS?

> Show the global loading bar while at least one request is still running.

**RxJS:** `BehaviorSubject` counter + `defer` + `finalize`

```js
import {
  BehaviorSubject,
  defer,
  finalize,
  map,
  distinctUntilChanged,
} from "rxjs";

const pending$ = new BehaviorSubject(0);

function track(request$) {
  return defer(() => {
    pending$.next(pending$.value + 1);
    return request$.pipe(finalize(() => pending$.next(pending$.value - 1)));
  });
}

const isLoading$ = pending$.pipe(
  map((count) => count > 0),
  distinctUntilChanged(),
);
```

"At least one" means you count, not toggle. `defer` adds one when a request starts and `finalize` removes one when it ends, also on error or cancel, so the counter can't drift.

## 124: How do you say "play each animation only after the previous one finished" in RxJS?

> Every time a new item is added, play its "appear" animation, but never two at the same time.

**RxJS:** `concatMap` + `defer`

```js
import { defer, concatMap } from "rxjs";

const appear = (element) =>
  defer(
    () =>
      element.animate([{ opacity: 0 }, { opacity: 1 }], { duration: 300 })
        .finished,
  );

addedElements$.pipe(concatMap((element) => appear(element))).subscribe();
```

`concatMap` queues the animations. `defer` matters here: it creates the animation only when `concatMap` is ready for it. Without `defer`, every animation would start as soon as its item was added.

## 125: How do you say "collect changes and save them in batches" in RxJS?

> Every 2 seconds, save all changes made in that time in one request. Skip the request if there were none.

**RxJS:** `bufferTime` + `filter` + `concatMap`

```js
import { bufferTime, filter, concatMap } from "rxjs";
import { ajax } from "rxjs/ajax";

changes$
  .pipe(
    bufferTime(2000),
    filter((batch) => batch.length > 0),
    concatMap((batch) => ajax.post("/api/changes/batch", batch)),
  )
  .subscribe();
```

`bufferTime` gives you "every 2 seconds", `filter` gives you "skip if none", and `concatMap` keeps batches in order so a later batch can't overtake an earlier one.

## 126: How do you say "save automatically when the user stops editing" in RxJS?

> One second after the user stops typing in the note, save it, unless nothing changed.

**RxJS:** `debounceTime` + `distinctUntilChanged` + `concatMap`

```js
import { debounceTime, distinctUntilChanged, concatMap } from "rxjs";

noteText$
  .pipe(
    debounceTime(1000),
    distinctUntilChanged(),
    concatMap((text) => saveNote(text)),
  )
  .subscribe(() => showSavedLabel());
```

For saves, `concatMap` is usually safer than `switchMap`. Cancelling a request in the browser does not undo it on the server, so with `switchMap` an older save can still land after a newer one.

## 127: How do you say "count up, but start over when Reset is clicked" in RxJS?

> Count clicks on Plus. When Reset is clicked, go back to zero.

**RxJS:** `merge` + `map` + `scan`

```js
import { fromEvent, merge, map, scan, startWith } from "rxjs";

const plus$ = fromEvent(plusButton, "click").pipe(map(() => "plus"));
const reset$ = fromEvent(resetButton, "click").pipe(map(() => "reset"));

merge(plus$, reset$)
  .pipe(
    scan((count, action) => (action === "reset" ? 0 : count + 1), 0),
    startWith(0),
  )
  .subscribe((count) => (counter.textContent = count));
```

Turn each event into a name, merge them, and let `scan` decide what each name does to the state. This scales well: adding "Minus" is one more stream and one more case.

## 128: How do you say "close the dialog when Escape is pressed" in RxJS?

> Each time the dialog opens, close it on the first press of Escape.

**RxJS:** `switchMap` + `filter` + `take(1)`

```js
import { fromEvent, filter, take, switchMap } from "rxjs";

dialogOpened$
  .pipe(
    switchMap(() =>
      fromEvent(document, "keydown").pipe(
        filter((event) => event.key === "Escape"),
        take(1),
      ),
    ),
  )
  .subscribe(() => closeDialog());
```

The key listener lives only while a dialog is open and is removed after the first Escape. That avoids a global listener that has to check "is a dialog even open?" on every key press.

## 129: How do you say "tell me when the user changes scroll direction" in RxJS?

> Hide the header when the user scrolls down, show it when they scroll up.

**RxJS:** `map` + `pairwise` + `map` + `distinctUntilChanged`

```js
import { fromEvent, map, pairwise, distinctUntilChanged } from "rxjs";

fromEvent(window, "scroll")
  .pipe(
    map(() => window.scrollY),
    pairwise(),
    map(([previous, current]) => (current > previous ? "down" : "up")),
    distinctUntilChanged(),
  )
  .subscribe((direction) =>
    header.classList.toggle("hidden", direction === "down"),
  );
```

"Direction" needs two positions, so `pairwise` comes first. `distinctUntilChanged` then turns hundreds of scroll events into a few "direction changed" moments.

## 130: How do you say "show the list right away, and filter it when filters are set" in RxJS?

> Show all products at once. When the user picks a category or types a search, filter them.

**RxJS:** `combineLatest` + `startWith`

```js
import { combineLatest, startWith, map } from "rxjs";

combineLatest([
  products$,
  category$.pipe(startWith("all")),
  search$.pipe(startWith("")),
])
  .pipe(
    map(([products, category, search]) =>
      products.filter(
        (p) =>
          (category === "all" || p.category === category) &&
          p.name.toLowerCase().includes(search.toLowerCase()),
      ),
    ),
  )
  .subscribe(renderProducts);
```

`combineLatest` only starts once every source has a value. Giving the filter streams a starting value with `startWith` means "right away" really is right away.

## 131: How do you say "merge them, but tell me where each one came from" in RxJS?

> Show notifications from email and chat in one list, with a label for each.

**RxJS:** `merge` with a `map` on each source

```js
import { merge, map } from "rxjs";

merge(
  email$.pipe(map((item) => ({ source: "email", item }))),
  chat$.pipe(map((item) => ({ source: "chat", item }))),
).subscribe(({ source, item }) => addNotification(source, item));
```

`merge` forgets the origin of each value. Tagging each source before merging keeps that information, and it is the same trick used to build action streams for `scan`.

## 132: How do you say "log the error, but still let it fail" in RxJS?

> If the request fails, send the error to the logging service, and let the caller handle it as usual.

**RxJS:** `tap` with an `error` handler

```js
import { tap } from "rxjs";
import { ajax } from "rxjs/ajax";

ajax
  .getJSON("/api/orders")
  .pipe(tap({ error: (error) => logError(error) }))
  .subscribe({ next: renderOrders, error: showError });
```

`tap` accepts an observer object with `next`, `error` and `complete`. Its `error` handler sees the error but does not catch it, unlike `catchError`, so the error keeps flowing to the subscriber.

## 133: How do you say "load details for the selected item, and clear them when nothing is selected" in RxJS?

> When an item is selected, load its details. When the selection is cleared, show nothing.

**RxJS:** `switchMap` with a condition

```js
import { of, switchMap } from "rxjs";
import { ajax } from "rxjs/ajax";

selectedId$
  .pipe(
    switchMap((id) =>
      id === null ? of(null) : ajax.getJSON(`/api/items/${id}`),
    ),
  )
  .subscribe(renderDetails);
```

Clearing the selection must also cancel a request that is still running, or its late response would fill the panel again. Returning `of(null)` from `switchMap` handles both.

## 134: How do you say "the latest of each stream in this list" when the list can change size?

> Show the live price of every stock in the user's watch list. The list itself can change.

**RxJS:** `switchMap` + `combineLatest` on an array

```js
import { of, combineLatest, switchMap } from "rxjs";

watchList$
  .pipe(
    switchMap((symbols) =>
      symbols.length === 0
        ? of([])
        : combineLatest(symbols.map((symbol) => price$(symbol))),
    ),
  )
  .subscribe(renderPrices);
```

`combineLatest` accepts an array of any length. When the list changes, `switchMap` drops the old combination and builds a new one. Note the empty list: `combineLatest([])` completes right away without emitting, so without the `of([])` the screen would keep showing the old prices.

## 135: How do you say "close the menu when the user clicks outside it" in RxJS?

> While the menu is open, close it on any click that is not inside the menu.

**RxJS:** `switchMap` + `filter` + `take(1)`

```js
import { fromEvent, filter, take, switchMap, EMPTY } from "rxjs";

menuOpen$
  .pipe(
    switchMap((open) =>
      open
        ? fromEvent(document, "click", { capture: true }).pipe(
            filter((event) => !menu.contains(event.target)),
            take(1),
          )
        : EMPTY,
    ),
  )
  .subscribe(() => closeMenu());
```

"Outside" becomes a `filter` on the click target. Listening only while the menu is open keeps the check cheap, and `capture: true` catches the click even if some inner element stops it from bubbling.

## 136: How do you say "show the tooltip after hovering for half a second" in RxJS?

> If the pointer stays on the button for 500 ms, show the tooltip. If it leaves earlier, don't.

**RxJS:** `switchMap` + `timer` + `takeUntil`

```js
import { fromEvent, switchMap, timer, takeUntil } from "rxjs";

const enter$ = fromEvent(button, "pointerenter");
const leave$ = fromEvent(button, "pointerleave");

enter$
  .pipe(switchMap(() => timer(500).pipe(takeUntil(leave$))))
  .subscribe(() => showTooltip());

leave$.subscribe(() => hideTooltip());
```

It has the same shape as "press and hold" in question 86, with different events: start a timer on one event and cancel it on another. Spotting shared shapes like this is most of the skill.

## 137: How do you say "tell me the upload progress" in RxJS?

> While the file uploads, show the percentage done.

**RxJS:** `ajax` with `includeUploadProgress` + `filter` + `map`

```js
import { filter, map } from "rxjs";
import { ajax } from "rxjs/ajax";

ajax({
  url: "/api/upload",
  method: "POST",
  body: formData,
  includeUploadProgress: true,
})
  .pipe(
    filter((event) => event.type === "upload_progress" && event.total > 0),
    map((event) => Math.round((event.loaded / event.total) * 100)),
  )
  .subscribe((percent) => (progressBar.value = percent));
```

With `includeUploadProgress`, `ajax` emits progress events before the final response, each with `type`, `loaded` and `total`. `fetch` has no upload progress events, so `fromFetch` can't do this.

## 138: How do you say "when someone starts listening, and when they stop" in RxJS?

> Log when a component starts and stops listening to the user stream.

**RxJS:** `tap` with `subscribe` and `unsubscribe` handlers

```js
import { tap } from "rxjs";

const user$ = userSource$.pipe(
  tap({
    subscribe: () => console.log("someone started listening"),
    unsubscribe: () => console.log("someone stopped listening early"),
    finalize: () => console.log("listening ended, for any reason"),
  }),
);
```

Since RxJS 7.3, `tap` can watch the life of a subscription, not only its values. `unsubscribe` runs only when the subscriber leaves before the stream ends; `finalize` runs in every case. It is a great debugging tool for leaks.

## 139: How do you say "stop all of these at once" in RxJS?

> When the widget closes, stop the timer, the clicks and the live data together.

**RxJS:** `Subscription.add`

```js
import { Subscription, interval, fromEvent } from "rxjs";

const subscriptions = new Subscription();

subscriptions.add(interval(1000).subscribe(tick));
subscriptions.add(fromEvent(widget, "click").subscribe(onClick));
subscriptions.add(liveData$.subscribe(render));

// when the widget closes
subscriptions.unsubscribe();
```

A parent `Subscription` collects child ones, and unsubscribing it stops all of them. The `takeUntil(destroy$)` pattern does the same job from inside each pipe instead.

## 140: How do you say "search again whenever the text or the filters change, but only the latest search counts" in RxJS?

> Whenever the search text or any filter changes, wait a moment and run the search with all current values. Drop older searches.

**RxJS:** `combineLatest` + `debounceTime` + `switchMap`

```js
import { combineLatest, debounceTime, switchMap } from "rxjs";

combineLatest({ term: term$, sort: sort$, onlyInStock: onlyInStock$ })
  .pipe(
    debounceTime(250),
    switchMap(({ term, sort, onlyInStock }) =>
      searchProducts({ term, sort, onlyInStock }),
    ),
  )
  .subscribe(renderResults);
```

`combineLatest` also accepts an object and then emits objects with the same keys, which reads better than array positions. `debounceTime` merges a quick burst of changes (like typing and then picking a sort order) into a single search.

# Advanced Questions (141-210)

## 141: Why is the word "and" hard to translate into RxJS?

"Show the user and their settings" sounds clear, but "and" can mean at least five different operators. You have to ask: when should something be emitted, and how often?

| English meaning                                        | RxJS             |
| ------------------------------------------------------ | ---------------- |
| "A and B, whichever comes, as it comes"                | `merge`          |
| "A and B, recalculated whenever either changes"        | `combineLatest`  |
| "A and B, the first of each together, then the second" | `zip`            |
| "A and B, once both have finished"                     | `forkJoin`       |
| "A, and whatever B is right now"                       | `withLatestFrom` |

```js
import { forkJoin, combineLatest } from "rxjs";

// "Show the page once the user and the settings have loaded" (one-time)
forkJoin({ user: user$, settings: settings$ }).subscribe(showPage);

// "Keep the header showing the current user and the current theme" (ongoing)
combineLatest({ user: currentUser$, theme: theme$ }).subscribe(renderHeader);
```

A good interview answer names the follow-up questions: do the sources complete, should a change in one cause a new result, and what happens before every source has a value?

## 142: How do you say "retry with growing waits, but only for server errors" in RxJS?

> If the server is having trouble (5xx), wait 1 s, then 2 s, then 4 s and try again. Don't retry bad requests (4xx).

**RxJS:** `retry` with a `delay` function

```js
import { timer, throwError, retry } from "rxjs";
import { ajax } from "rxjs/ajax";

ajax
  .getJSON("/api/orders")
  .pipe(
    retry({
      count: 3,
      delay: (error, retryCount) =>
        error.status >= 500
          ? timer(1000 * 2 ** (retryCount - 1))
          : throwError(() => error),
    }),
  )
  .subscribe({ next: renderOrders, error: showError });
```

The `delay` function decides per error: return a timer to retry after that wait, or return an error to give up right away. `retryCount` starts at 1. Adding a bit of random "jitter" to the wait helps when thousands of clients retry at the same moment.

## 143: Why is the word "then" hard to translate into RxJS?

"Then" always means "after", but after what?

- "Show the intro, **then** the content" means after the first stream completes: `concat`.
- "Load the user, **then** load their orders" means use each value to start something: `concatMap` or `switchMap`.
- "Save, **then** hide the spinner" (whatever happened) means after it ends in any way: `finalize`.
- "Wait 2 seconds, **then** show it" means a delay in time: `timer` or `delay`.

```js
import { concat, finalize, concatMap } from "rxjs";

concat(intro$, content$).subscribe(render); // after it completes
user$.pipe(concatMap((user) => loadOrders(user.id))).subscribe(render); // after each value
save$.pipe(finalize(hideSpinner)).subscribe(); // after it ends, any way
```

When an English requirement says "then", check if the next step needs the previous result (a mapping operator), only its completion (`concat`), or neither (`finalize`).

## 144: What can "until" mean, and how do you translate each version?

"Until" hides three questions: until what kind of thing, is the last item included, and what happens to work in progress?

```js
import { takeUntil, takeWhile, timer } from "rxjs";

// "until the user clicks Stop": an outside event
ticks$.pipe(takeUntil(stopClicks$));

// "until the value reaches 100": a check on the value, 100 not included
progress$.pipe(takeWhile((p) => p < 100));

// "until it reaches 100, and show the 100": inclusive
progress$.pipe(takeWhile((p) => p < 100, true));

// "until 10 seconds have passed": time
ticks$.pipe(takeUntil(timer(10000)));
```

Also watch for "until done", which often means "until the source completes" and needs no operator at all. And remember that `takeUntil` completes the stream; it does not send an error, so "until it fails" is a different thing.

## 145: How do you say "only while the tab is visible and we're online" in RxJS?

> Poll for messages every 10 seconds, but only while the tab is visible and the browser is online.

**RxJS:** `combineLatest` of two state streams + `switchMap`

```js
import {
  fromEvent,
  merge,
  map,
  startWith,
  combineLatest,
  distinctUntilChanged,
  switchMap,
  timer,
  exhaustMap,
  EMPTY,
} from "rxjs";

const visible$ = fromEvent(document, "visibilitychange").pipe(
  map(() => document.visibilityState === "visible"),
  startWith(document.visibilityState === "visible"),
);

const online$ = merge(
  fromEvent(window, "online").pipe(map(() => true)),
  fromEvent(window, "offline").pipe(map(() => false)),
).pipe(startWith(navigator.onLine));

combineLatest([visible$, online$])
  .pipe(
    map(([visible, online]) => visible && online),
    distinctUntilChanged(),
    switchMap((active) =>
      active ? timer(0, 10000).pipe(exhaustMap(() => loadMessages())) : EMPTY,
    ),
  )
  .subscribe(renderMessages);
```

The general recipe for "only while": turn each condition into a stream of booleans that starts with the current state, combine them into one boolean, and `switchMap` between the real work and `EMPTY`. The `startWith` calls are what make it correct on the very first render.

## 146: What can "after" mean, and how do you translate each version?

- "After 2 seconds" (time from now): `timer(2000)`.
- "Each value, 2 seconds after it arrives": `delay(2000)`.
- "After the data loads, show the chart" (after a value): `switchMap` or `concatMap`.
- "After the intro finishes" (after completion): `concat`.
- "Only clicks after the game starts" (ignore earlier ones): `skipUntil`.
- "Each item after its own delay": `delayWhen` or `concatMap` with a timer.

```js
import { of, delayWhen, timer } from "rxjs";

of({ text: "quick", wait: 100 }, { text: "slow", wait: 1000 })
  .pipe(delayWhen((toast) => timer(toast.wait)))
  .subscribe((toast) => console.log(toast.text));
```

`delayWhen` delays each value by its own amount, so values can come out in a different order than they went in. If order must be kept, use `concatMap((t) => timer(t.wait).pipe(map(() => t)))` instead.

## 147: When does "when I click, use the latest value" lose clicks, and how do you fix it?

> When the user clicks Share, share the current page title.

```js
import { withLatestFrom, map } from "rxjs";

shareClicks$
  .pipe(
    withLatestFrom(pageTitle$),
    map(([, title]) => title),
  )
  .subscribe(share);
```

`withLatestFrom` drops source values until every other stream has emitted at least once. If `pageTitle$` is a plain `Subject` that only emits on navigation, clicks before the first navigation are lost without any error.

Fixes, depending on what the sentence really means:

- Give the state a starting value: use a `BehaviorSubject`, or `startWith(document.title)`.
- If a click before the title exists should wait for it, use `concatMap(() => pageTitle$.pipe(take(1)))` with a replaying title stream.

The English "the current title" assumes there always is one. The code must make that true.

## 148: What is a "glitch" in combineLatest, and when does it break the English meaning?

> Show "first last" whenever the name changes.

```js
import { BehaviorSubject, combineLatest, map } from "rxjs";

const name$ = new BehaviorSubject({ first: "Ana", last: "Lee" });
const first$ = name$.pipe(map((n) => n.first));
const last$ = name$.pipe(map((n) => n.last));

combineLatest([first$, last$]).subscribe(([first, last]) =>
  console.log(first, last),
);

name$.next({ first: "Ben", last: "Kim" });
// Ana Lee
// Ben Lee   <- a name that never existed
// Ben Kim
```

Both streams come from the same source, so one update reaches `combineLatest` twice, one after the other, and the first emission mixes old and new. This "diamond" shape is the glitch.

Fixes: derive both values from the source in one `map` (``name$.pipe(map((n) => `${n.first} ${n.last}`))``), or, if the in-between state is only a visual problem, add `debounceTime(0)` or `auditTime(0)` to merge them into one. In Angular, signals with `computed` avoid this kind of glitch by design.

## 149: How do you say "cache it for 5 minutes" in RxJS?

> Load the product list once, give the same copy to everyone, and load it again only if the copy is older than 5 minutes.

**RxJS:** `share` with a `ReplaySubject` and `resetOnComplete`

```js
import { share, ReplaySubject, timer } from "rxjs";
import { ajax } from "rxjs/ajax";

const products$ = ajax.getJSON("/api/products").pipe(
  share({
    connector: () => new ReplaySubject(1),
    resetOnError: true,
    resetOnComplete: () => timer(5 * 60 * 1000),
    resetOnRefCountZero: false,
  }),
);
```

After the request completes, the replayed value stays for 5 minutes; when that timer fires, `share` resets and the next subscriber triggers a new request. A common wrong answer is `shareReplay({ bufferSize: 1, windowTime: 300000 })`: after the window passes, the value is dropped but the finished request is not run again, so late subscribers get a complete with no value.

## 150: How do you say "keep the connection open for 5 seconds after the last listener leaves" in RxJS?

> Several screens use the live feed. When the user switches screens, don't close and reopen the connection; only close it if nobody uses it for 5 seconds.

**RxJS:** `share` with `resetOnRefCountZero` as a timer

```js
import { share, timer } from "rxjs";

const feed$ = openLiveFeed().pipe(
  share({
    resetOnRefCountZero: () => timer(5000),
  }),
);
```

By default `share` disconnects the moment the subscriber count hits zero. Passing a function makes it wait for the returned observable: if someone subscribes again within 5 seconds, the reset is cancelled and the same connection is reused. This avoids reconnect storms during navigation.

## 151: Where should takeUntil go so that "stop when the page closes" really stops everything?

> Load the user's messages whenever the folder changes, and stop everything when the page closes.

```js
import { switchMap, takeUntil } from "rxjs";

// Wrong: switchMap is after takeUntil
folder$.pipe(
  takeUntil(pageClosed$),
  switchMap((folder) => pollMessages(folder)),
);

// Right: takeUntil is last
folder$.pipe(
  switchMap((folder) => pollMessages(folder)),
  takeUntil(pageClosed$),
);
```

In the wrong version, `takeUntil` completes the outer stream, but `switchMap` waits for its active inner stream before completing, and a polling inner stream never ends. The polling leaks. Putting `takeUntil` last means it unsubscribes from everything above it. The ESLint rule `rxjs-x/no-unsafe-takeuntil` (from `eslint-plugin-rxjs-x`) catches this.

## 152: How do you say "keep loading pages until there are no more" in RxJS?

> Load page 1, then keep following the "next" link until there isn't one, and give me all items.

**RxJS:** `expand` + `takeWhile` + `reduce`

```js
import { EMPTY, expand, reduce } from "rxjs";
import { ajax } from "rxjs/ajax";

ajax
  .getJSON("/api/items?page=1")
  .pipe(
    expand((page) => (page.next ? ajax.getJSON(page.next) : EMPTY)),
    reduce((all, page) => [...all, ...page.items], []),
  )
  .subscribe((items) => console.log(items.length, "items"));
```

`expand` feeds every result back into the same function, which makes it the RxJS word for "keep going based on the last answer". Returning `EMPTY` ends the loop. Drop the `reduce` if you want to show each page as it arrives.

## 153: How do you say "no more than 5 requests per second" in RxJS?

> Send the queued requests one by one, with at least 200 ms between their starts.

**RxJS:** `concatMap` + `merge` + `timer` + `ignoreElements`

```js
import { merge, timer, concatMap, ignoreElements } from "rxjs";

queue$
  .pipe(
    concatMap((job) =>
      merge(sendRequest(job), timer(200).pipe(ignoreElements())),
    ),
  )
  .subscribe(handleResult);
```

Each inner stream lasts at least 200 ms (the silent timer), and `concatMap` won't start the next one before the current one completes. So no two requests start less than 200 ms apart, whatever their own speed. Using `delay(200)` instead would only shift values later; it would not limit the rate of requests.

## 154: How do you say "if the token expired, refresh it once and retry, even if many requests fail at the same time" in RxJS?

> When a request fails with 401, refresh the token and retry it. If ten requests fail together, refresh only once.

**RxJS:** a shared refresh stream + `catchError` + `switchMap`

```js
import {
  defer,
  throwError,
  catchError,
  switchMap,
  share,
  finalize,
} from "rxjs";

let refresh$ = null;

function refreshTokenOnce() {
  if (!refresh$) {
    refresh$ = defer(() => callRefreshEndpoint()).pipe(
      finalize(() => {
        refresh$ = null;
      }),
      share(),
    );
  }
  return refresh$;
}

function authRequest(makeRequest) {
  return defer(() => makeRequest()).pipe(
    catchError((error) =>
      error.status === 401
        ? refreshTokenOnce().pipe(switchMap(() => makeRequest()))
        : throwError(() => error),
    ),
  );
}
```

The first 401 starts the refresh; every other 401 that arrives while it runs subscribes to the same shared stream instead of starting its own. `finalize` clears it when done, so a later expiry gets a fresh refresh. Retry only once: if the retried request also returns 401, let it fail, or you get an endless loop.

## 155: How do you say "update the screen right away, and undo it if the save fails" in RxJS?

> When the user likes a post, show the like at once. If the server says no, take it back and show an error.

**RxJS:** `concatMap` + `concat` + `catchError`

```js
import { of, concat, concatMap, map, catchError, scan } from "rxjs";

const likeActions$ = likeClicks$.pipe(
  concatMap((postId) =>
    concat(
      of({ type: "liked", postId }),
      likePost(postId).pipe(
        map(() => ({ type: "confirmed", postId })),
        catchError(() => of({ type: "rolledBack", postId })),
      ),
    ),
  ),
);

const likedPosts$ = likeActions$.pipe(
  scan((liked, action) => {
    const next = new Set(liked);
    if (action.type === "liked") next.add(action.postId);
    if (action.type === "rolledBack") next.delete(action.postId);
    return next;
  }, new Set()),
);
```

The inner stream tells the full story as actions: first "liked" (optimistic), then either "confirmed" or "rolled back". A reducer turns those actions into state, so a failed save cleanly reverses itself.

## 156: How do you say "undo and redo" in RxJS?

> Keep a history of the drawing. Undo goes one step back, Redo one step forward, and a new change clears the redo steps.

**RxJS:** `scan` over past, present and future

```js
import { merge, map, scan } from "rxjs";

const actions$ = merge(
  changes$.pipe(map((value) => ({ type: "change", value }))),
  undoClicks$.pipe(map(() => ({ type: "undo" }))),
  redoClicks$.pipe(map(() => ({ type: "redo" }))),
);

const history$ = actions$.pipe(
  scan(
    ({ past, present, future }, action) => {
      if (action.type === "change")
        return { past: [...past, present], present: action.value, future: [] };
      if (action.type === "undo" && past.length)
        return {
          past: past.slice(0, -1),
          present: past.at(-1),
          future: [present, ...future],
        };
      if (action.type === "redo" && future.length)
        return {
          past: [...past, present],
          present: future[0],
          future: future.slice(1),
        };
      return { past, present, future };
    },
    { past: [], present: initialDrawing, future: [] },
  ),
  map((state) => state.present),
);
```

All the logic is a pure function inside `scan`, which makes it easy to test without any streams. RxJS only supplies "every time one of these happens".

## 157: How do you say "delete it, but give the user 5 seconds to undo" in RxJS?

> When the user deletes an email, hide it and show "Undo". If they don't click Undo within 5 seconds, delete it for real.

**RxJS:** `mergeMap` + `race`

```js
import { race, timer, map, take, filter, mergeMap, EMPTY } from "rxjs";

deleteClicks$
  .pipe(
    mergeMap((emailId) => {
      hideEmail(emailId);
      return race(
        undoClicks$.pipe(
          filter((id) => id === emailId),
          take(1),
          map(() => "undo"),
        ),
        timer(5000).pipe(map(() => "delete")),
      ).pipe(
        mergeMap((decision) => {
          if (decision === "undo") {
            showEmail(emailId);
            return EMPTY;
          }
          return deleteEmailOnServer(emailId);
        }),
      );
    }),
  )
  .subscribe();
```

`race` reads like the sentence: whichever happens first, the undo click or the 5 seconds, decides what happens. `mergeMap` on the outside lets several deletes run their own countdowns at the same time.

## 158: How do you say "drag, but cancel with Escape and put it back" in RxJS?

> Drag the card with the pointer. Drop it on release. If the user presses Escape during the drag, put it back where it started.

**RxJS:** `switchMap` + `takeUntil` + `race` + `concat`

```js
import {
  fromEvent,
  switchMap,
  map,
  takeUntil,
  filter,
  race,
  concat,
  take,
  shareReplay,
} from "rxjs";

const down$ = fromEvent(card, "pointerdown");
const move$ = fromEvent(document, "pointermove");
const up$ = fromEvent(document, "pointerup");
const escape$ = fromEvent(document, "keydown").pipe(
  filter((e) => e.key === "Escape"),
);

down$
  .pipe(
    switchMap((start) => {
      const origin = { x: card.offsetLeft, y: card.offsetTop };
      const end$ = race(
        up$.pipe(map(() => ({ type: "drop" }))),
        escape$.pipe(map(() => ({ type: "cancel", ...origin }))),
      ).pipe(take(1), shareReplay(1));

      return concat(
        move$.pipe(
          map((e) => ({
            type: "move",
            x: origin.x + e.clientX - start.clientX,
            y: origin.y + e.clientY - start.clientY,
          })),
          takeUntil(end$),
        ),
        end$,
      );
    }),
  )
  .subscribe((event) => {
    if (event.type === "move" || event.type === "cancel")
      moveCard(event.x, event.y);
    if (event.type === "drop") saveCardPosition();
  });
```

The drag "ends with" either a drop or a cancel, which is a `race`. `shareReplay(1)` lets the same end event both stop the moves and be emitted as the final event, without listening twice. A plain `share` would not work here: by the time `concat` subscribes to `end$`, the event has already passed.

## 159: How do you say "show 'typing...' and hide it 1 second after the last key" in RxJS?

> When the user types, show "typing..." to the other person. Hide it when they've stopped for 1 second. Don't send the same state twice.

**RxJS:** `switchMap` + `concat` + `timer` + `distinctUntilChanged`

```js
import { of, concat, timer, map, switchMap, distinctUntilChanged } from "rxjs";

keystrokes$
  .pipe(
    switchMap(() => concat(of(true), timer(1000).pipe(map(() => false)))),
    distinctUntilChanged(),
  )
  .subscribe((isTyping) => sendTypingState(isTyping));
```

Each key press starts "typing now, not typing in 1 second", and the next key press cancels the "not typing" part. `distinctUntilChanged` makes sure you send `true` once at the start and `false` once at the end, not once per key.

## 160: How do you say "when the user types g and then h within one second" in RxJS?

> Open the help page when the user presses "g" followed by "h", with no more than 1 second between them.

**RxJS:** `map` + `timeInterval` + `pairwise` + `filter`

```js
import { fromEvent, map, timeInterval, pairwise, filter } from "rxjs";

fromEvent(document, "keydown")
  .pipe(
    map((e) => e.key),
    timeInterval(),
    pairwise(),
    filter(
      ([previous, current]) =>
        previous.value === "g" &&
        current.value === "h" &&
        current.interval <= 1000,
    ),
  )
  .subscribe(() => openHelp());
```

`timeInterval` adds "how long since the last key" to each key, and `pairwise` gives you the last two keys together. For longer sequences, replace `pairwise` with `bufferCount(n, 1)`, which gives a sliding window of the last `n` keys.

## 161: How do you say "warn me if the stream goes quiet for 10 seconds" in RxJS?

> The server sends a heartbeat every few seconds. If 10 seconds pass with nothing, treat the connection as dead.

**RxJS:** `timeout` with `each`

```js
import { timeout, throwError } from "rxjs";

heartbeats$
  .pipe(
    timeout({
      each: 10000,
      with: () => throwError(() => new Error("Connection lost")),
    }),
  )
  .subscribe({ next: markAlive, error: reconnect });
```

`each` checks the gap between every two values, while `first` checks only the wait for the first one. This is the "watchdog" pattern; combine it with `retry` to reconnect automatically.

## 162: What is the difference between "give up after 10 seconds" and "give up if any step takes 10 seconds"?

> A: Show live prices, but stop after 10 seconds total.
> B: Show live prices, but stop if no price arrives for 10 seconds.

```js
import { takeUntil, timer, timeout, EMPTY } from "rxjs";

// A: total time limit, ends normally
prices$.pipe(takeUntil(timer(10000)));

// B: gap limit, ends with a TimeoutError (or a fallback)
prices$.pipe(timeout({ each: 10000, with: () => EMPTY }));
```

The English word "timeout" usually means B, but people often mean A. A total limit is a `takeUntil(timer(...))`, which completes quietly. A gap limit is `timeout({ each })`, which errors unless you provide `with`. Also ask whether hitting the limit is a failure (error) or a normal end (complete), because that changes what the subscriber sees.

## 163: How do you say "keep a live connection, and reconnect with growing waits if it drops" in RxJS?

> Connect to the chat server. If the connection drops, reconnect after 1 s, 2 s, 4 s, up to 30 s. Reset the wait after a good connection.

**RxJS:** `webSocket` + `retry` with `delay` and `resetOnSuccess`

```js
import { timer, retry } from "rxjs";
import { webSocket } from "rxjs/webSocket";

const chat$ = webSocket("wss://chat.example.com");

chat$
  .pipe(
    retry({
      delay: (_error, retryCount) =>
        timer(Math.min(1000 * 2 ** (retryCount - 1), 30000)),
      resetOnSuccess: true,
    }),
  )
  .subscribe(showMessage);
```

`webSocket` opens the socket on subscribe and closes it on unsubscribe, so `retry` simply opens a new one. `resetOnSuccess: true` sets `retryCount` back to 1 once a message gets through, so a drop after an hour of good service starts with a short wait again. Note that a socket closed cleanly by the server completes rather than errors; use `repeat({ delay })` too if you want to reconnect in that case.

## 164: How do you say "use one socket for many topics" in RxJS?

> Over one WebSocket, subscribe to the "prices" topic and the "news" topic separately. Leaving a screen unsubscribes its topic.

**RxJS:** `webSocket(...).multiplex`

```js
import { webSocket } from "rxjs/webSocket";

const socket$ = webSocket("wss://feed.example.com");

const topic = (name) =>
  socket$.multiplex(
    () => ({ subscribe: name }),
    () => ({ unsubscribe: name }),
    (message) => message.topic === name,
  );

const prices = topic("prices").subscribe(renderPrices);
const news = topic("news").subscribe(renderNews);

news.unsubscribe(); // sends { unsubscribe: 'news' }, socket stays open for prices
```

`multiplex` sends a subscribe message when you subscribe, an unsubscribe message when you leave, and filters incoming messages for you. The socket stays open while any topic is in use.

## 165: How do you say "if the same item is already loading, don't load it again" in RxJS?

> Several components ask for user 42 at the same time. Send only one request and give them all the result.

**RxJS:** a map of shared observables + `share` + `finalize`

```js
import { defer, share, finalize } from "rxjs";
import { ajax } from "rxjs/ajax";

const inFlight = new Map();

function loadUser(id) {
  return defer(() => {
    if (!inFlight.has(id)) {
      const request$ = ajax.getJSON(`/api/users/${id}`).pipe(
        finalize(() => inFlight.delete(id)),
        share(),
      );
      inFlight.set(id, request$);
    }
    return inFlight.get(id);
  });
}
```

Requests for the same id while one is in flight join it through `share`. When it finishes, `finalize` removes the entry, so later calls fetch fresh data. Swap `share()` for the config from question 149 if you also want caching after the request ends.

## 166: How do you say "run them in parallel, but give me the results in the original order" in RxJS?

> Load 20 thumbnails, 4 at a time, and give me the results in the same order as the list.

**RxJS:** `mergeMap` with the index + `toArray` + sort, or `forkJoin`

```js
import { from, mergeMap, map, toArray } from "rxjs";

from(urls)
  .pipe(
    mergeMap(
      (url, index) =>
        loadThumbnail(url).pipe(map((image) => ({ index, image }))),
      4,
    ),
    toArray(),
    map((results) =>
      results.sort((a, b) => a.index - b.index).map((r) => r.image),
    ),
  )
  .subscribe(renderGallery);
```

`mergeMap` gives "parallel with a limit" but loses order; carrying the index along lets you restore it at the end. `forkJoin` keeps order for free but has no concurrency limit, and `concatMap` keeps order but runs one at a time.

## 167: Why does "tell me about new messages" sometimes miss the first ones, and how do you fix it?

> Subscribe to the messages stream and show all messages, including ones that arrived during startup.

```js
import { Subject, ReplaySubject } from "rxjs";

const messages$ = new Subject();
messages$.next("hello"); // nobody is listening yet: lost
messages$.subscribe(console.log); // never sees "hello"

const replayed$ = new ReplaySubject();
replayed$.next("hello");
replayed$.subscribe(console.log); // "hello"
```

A plain `Subject` is hot: values pushed before anyone subscribes are simply gone. The English "all messages" means you need memory: a `ReplaySubject` (all or the last N), a `BehaviorSubject` (the latest) or `shareReplay`. Also check the order of your code, because subscribing a line earlier often fixes it too.

## 168: Why does "load the user" sometimes send the request twice, and how do you fix it?

> Show the user's name in the header and their avatar in the sidebar.

```js
import { map, shareReplay } from "rxjs";
import { ajax } from "rxjs/ajax";

const user$ = ajax.getJSON("/api/me");

user$.pipe(map((u) => u.name)).subscribe(renderName); // request 1
user$.pipe(map((u) => u.avatar)).subscribe(renderAvatar); // request 2

const sharedUser$ = ajax
  .getJSON("/api/me")
  .pipe(shareReplay({ bufferSize: 1, refCount: true }));
```

HTTP observables are cold: every subscriber runs the request again. The English "the user" means one user, so the stream must be shared. In Angular templates, two `async` pipes on the same observable cause the same double request; share it, or use `toSignal` once and read the signal twice.

## 169: How do you say "on every animation frame" in RxJS?

> Move the ball every frame, using how much time has passed, until it hits the floor.

**RxJS:** `animationFrames` + `map` + `takeWhile`

```js
import { animationFrames, map, takeWhile } from "rxjs";

const gravity = 0.0098; // pixels per ms squared

animationFrames()
  .pipe(
    map(({ elapsed }) => 0.5 * gravity * elapsed * elapsed),
    takeWhile((y) => y < floorY, true),
  )
  .subscribe((y) => {
    ball.style.transform = `translateY(${Math.min(y, floorY)}px)`;
  });
```

`animationFrames()` emits once per `requestAnimationFrame` with `timestamp` and `elapsed` (ms since subscribing). Basing movement on `elapsed` instead of counting frames keeps the speed the same on 60 Hz and 120 Hz screens. To push other updates to the next frame, use `auditTime(0, animationFrameScheduler)`.

## 170: How do you say "tell me how long it took" in RxJS?

> Load the report and log how many milliseconds the request took, whether it worked or not.

**RxJS:** `defer` + `finalize`

```js
import { defer, finalize } from "rxjs";

function timed(label, source$) {
  return defer(() => {
    const start = performance.now();
    return source$.pipe(
      finalize(() =>
        console.log(label, Math.round(performance.now() - start), "ms"),
      ),
    );
  });
}

timed("report", loadReport()).subscribe(renderReport);
```

The start time must be taken on subscribe, not when you build the pipe, which is exactly what `defer` does. Every subscriber gets its own timer, and `finalize` covers success, error and cancel.

## 171: How do you say "get ready, but don't start until I say so" in RxJS?

> Set up all listeners on the data stream first, then start it, so none of them miss the first value.

**RxJS:** `connectable`

```js
import { connectable, interval, take, Subject } from "rxjs";

const data$ = connectable(interval(1000).pipe(take(3)), {
  connector: () => new Subject(),
});

data$.subscribe((v) => console.log("A", v));
data$.subscribe((v) => console.log("B", v));

const connection = data$.connect(); // now it starts, A and B both get 0, 1, 2
// connection.unsubscribe() to stop it
```

`connectable` replaced `multicast` and `publish` (deprecated in RxJS 7). Subscribing only registers listeners; `connect()` is the "go" signal. Use it when the start moment matters more than automatic connect and disconnect.

## 172: What happens when nobody handles an error, and how do you set a default for that?

> If any stream fails and nobody catches the error, report it to our error tracker.

**RxJS:** `config.onUnhandledError`

```js
import { config, throwError } from "rxjs";

config.onUnhandledError = (error) => reportToTracker(error);

throwError(() => new Error("boom")).subscribe(); // no error callback: goes to the handler
```

When a stream errors and the subscriber has no `error` callback, RxJS rethrows it asynchronously (in a `setTimeout`), so it can't be caught with `try/catch` around `subscribe`. `config.onUnhandledError` lets you route those errors somewhere useful. It is a safety net, not a replacement for handling errors where they happen.

## 173: Where should retry go so that "try the request again" doesn't restart everything?

> When the user clicks Load, load the data. If loading fails, retry the request, not the click.

```js
import { exhaustMap, retry } from "rxjs";

// Retry inside: only the request is repeated
loadClicks$.pipe(exhaustMap(() => loadData().pipe(retry(2))));

// Retry outside: resubscribes to the whole chain, including the click listener
loadClicks$.pipe(
  exhaustMap(() => loadData()),
  retry(2),
);
```

`retry` resubscribes to everything above it. Outside the mapping operator it works by accident for clicks, but with something like `timer(0, 5000)` or a `startWith` it restarts the whole flow, and with a cold source of values it replays them. Put `retry` (and `catchError`) as close as possible to the thing that can fail.

## 174: How do you translate a full "Save button" requirement into RxJS?

> When the user clicks Save, validate the form. If it is invalid, show the errors and stop. If it is valid, save it, ignoring extra clicks while saving. Show "Saved" for 2 seconds after a success, or the error message after a failure.

```js
import {
  of,
  concat,
  timer,
  map,
  exhaustMap,
  catchError,
  withLatestFrom,
} from "rxjs";

const status$ = saveClicks$.pipe(
  withLatestFrom(form$),
  exhaustMap(([, form]) => {
    const errors = validate(form);
    if (errors.length) return of({ state: "invalid", errors });

    return concat(
      of({ state: "saving" }),
      saveForm(form).pipe(
        exhaustMap(() =>
          concat(
            of({ state: "saved" }),
            timer(2000).pipe(map(() => ({ state: "idle" }))),
          ),
        ),
        catchError((error) => of({ state: "error", message: error.message })),
      ),
    );
  }),
);

status$.subscribe(renderStatus);
```

Read the requirement phrase by phrase: "when clicks" is the source, "the form" is `withLatestFrom`, "ignore extra clicks while saving" is `exhaustMap`, "show X then Y" is `concat`, "after a failure" is `catchError`. Because the 2 second timer is inside `exhaustMap`, clicks during "Saved" are also ignored; move it out if that's not what the product wants.

## 175: How do you translate a complete "search box" requirement into RxJS?

> As the user types, wait for a 300 ms pause. Ignore texts shorter than 2 letters (show nothing for them). Don't repeat the same search. Show "Loading" during a search, "No results" when empty, and an error message if it fails, without breaking the box. Only the newest search may update the screen.

```js
import {
  fromEvent,
  of,
  map,
  debounceTime,
  distinctUntilChanged,
  switchMap,
  startWith,
  catchError,
} from "rxjs";

const state$ = fromEvent(input, "input").pipe(
  map(() => input.value.trim()),
  debounceTime(300),
  distinctUntilChanged(),
  switchMap((term) => {
    if (term.length < 2) return of({ status: "idle", items: [] });

    return search(term).pipe(
      map((items) => ({ status: items.length ? "done" : "empty", items })),
      startWith({ status: "loading", items: [] }),
      catchError(() => of({ status: "error", items: [] })),
    );
  }),
);

state$.subscribe(render);
```

Every rule in the sentence maps to one line, and every possible screen state is a value with a `status`. The UI then only needs one `render` function with a `switch` on `status`, instead of several flags that might disagree.

## 176: How do you say "load the user, then their orders and settings at the same time" in RxJS?

> Load the current user. With their id, load orders and settings in parallel. Show everything together.

**RxJS:** `switchMap` + `forkJoin` + `map`

```js
import { forkJoin, switchMap, map } from "rxjs";

loadCurrentUser()
  .pipe(
    switchMap((user) =>
      forkJoin({
        orders: loadOrders(user.id),
        settings: loadSettings(user.id),
      }).pipe(map(({ orders, settings }) => ({ user, orders, settings }))),
    ),
  )
  .subscribe(renderDashboard);
```

The words "then" and "at the same time" give the shape: a sequence step (`switchMap`) that contains a parallel step (`forkJoin`). Total time is the user request plus the slower of the other two, not the sum of all three.

## 177: How do you say "upload these files, 3 at a time, and show the total progress" in RxJS?

> Upload all selected files, at most 3 at once, with one progress bar for all of them together.

**RxJS:** `mergeMap` with a limit + `scan` + `map`

```js
import { from, filter, map, mergeMap, scan } from "rxjs";
import { ajax } from "rxjs/ajax";

const totalBytes = files.reduce((sum, file) => sum + file.size, 0);

const upload = (file) =>
  ajax({
    url: "/api/upload",
    method: "POST",
    body: file,
    includeUploadProgress: true,
  }).pipe(
    filter((event) => event.type === "upload_progress"),
    map((event) => event.loaded),
  );

from(files)
  .pipe(
    mergeMap(
      (file, index) => upload(file).pipe(map((loaded) => ({ index, loaded }))),
      3,
    ),
    scan(
      (loadedByFile, { index, loaded }) => ({
        ...loadedByFile,
        [index]: loaded,
      }),
      {},
    ),
    map((loadedByFile) => {
      const loaded = Object.values(loadedByFile).reduce((sum, n) => sum + n, 0);
      return Math.round((loaded / totalBytes) * 100);
    }),
  )
  .subscribe((percent) => (progressBar.value = percent));
```

Each upload reports only its own bytes. `scan` remembers the latest number per file, and the total is recalculated from that memory on every event. Keying by index (not name) keeps two files with the same name apart.

## 178: How do you say "load more on scroll, and stop when there is nothing left" in RxJS?

> Load page 1 right away. Load the next page when the user is near the bottom, never two at once, and stop listening after the last page.

```js
import { startWith, exhaustMap, takeWhile, scan } from "rxjs";

nearBottom$
  .pipe(
    startWith(null),
    exhaustMap((_, index) => loadPage(index + 1)),
    takeWhile((page) => page.hasMore, true),
    scan((items, page) => [...items, ...page.items], []),
  )
  .subscribe(renderList);
```

`takeWhile(..., true)` keeps the last page and then completes, which also removes the scroll listener. `scan` builds the growing list. `nearBottom$` is the stream from question 113.

## 179: How do you say "tell me when it changes, but not about the starting state" in RxJS?

> Show "You are offline" or "Back online" when the connection changes. Don't show anything when the page first loads.

**RxJS:** `distinctUntilChanged` + `skip(1)`

```js
import {
  fromEvent,
  merge,
  map,
  startWith,
  distinctUntilChanged,
  skip,
} from "rxjs";

merge(
  fromEvent(window, "online").pipe(map(() => true)),
  fromEvent(window, "offline").pipe(map(() => false)),
)
  .pipe(startWith(navigator.onLine), distinctUntilChanged(), skip(1))
  .subscribe((online) =>
    showBanner(online ? "Back online" : "You are offline"),
  );
```

This is the difference between "state" and "change". The state stream starts with the current value; skipping that first value turns it into a stream of real transitions. Keeping `startWith` matters, because it lets `distinctUntilChanged` ignore an "online" event when you were already online.

## 180: How do you add your own word to the RxJS dictionary?

> I keep writing "only while X is true". I want a single operator for it.

**RxJS:** a custom operator, which is just a function from observable to observable

```js
import { distinctUntilChanged, switchMap, EMPTY } from "rxjs";

export const onlyWhile = (condition$) => (source$) =>
  condition$.pipe(
    distinctUntilChanged(),
    switchMap((active) => (active ? source$ : EMPTY)),
  );

keydown$.pipe(onlyWhile(isFocused$)).subscribe(handleKey);
poll$.pipe(onlyWhile(isVisible$)).subscribe(render);
```

A custom operator takes the source and returns a new observable, usually built from existing operators. Naming it after the English phrase makes pipes read like sentences. Keep it pure: no shared state outside the returned observable, so each subscriber gets its own run.

## 181: How do you say "wait until the user stops typing, unless they press Enter" in RxJS?

> Search 500 ms after the user stops typing. If they press Enter, search right away.

**RxJS:** `debounce` with a per-value duration

```js
import {
  fromEvent,
  map,
  debounce,
  timer,
  distinctUntilChanged,
  switchMap,
} from "rxjs";

fromEvent(input, "keyup")
  .pipe(
    map((event) => ({ key: event.key, text: input.value.trim() })),
    debounce(({ key }) => (key === "Enter" ? timer(0) : timer(500))),
    map(({ text }) => text),
    distinctUntilChanged(),
    switchMap((text) => search(text)),
  )
  .subscribe(renderResults);
```

`debounceTime` uses one fixed wait; `debounce` lets each value pick its own wait by returning an observable. Enter gets an almost-zero wait, so it wins over any pending keystroke. Use `timer(0)`, not `EMPTY`: a duration that completes without emitting does not release the value.

## 182: Why does "log after subscribing" sometimes print before the values and sometimes after?

> Subscribe, then print "after".

```js
import { of, observeOn, asyncScheduler } from "rxjs";

console.log("before");
of(1, 2).subscribe((v) => console.log(v));
console.log("after");
// before, 1, 2, after

console.log("before");
of(1, 2)
  .pipe(observeOn(asyncScheduler))
  .subscribe((v) => console.log(v));
console.log("after");
// before, after, 1, 2
```

Observables are not async by default. `of`, `from(array)`, `Subject.next` and `BehaviorSubject` on subscribe all deliver values synchronously, inside the `subscribe` or `next` call. Timers, events and HTTP are async. When "after" in English must really mean "later", use `observeOn(asyncScheduler)` or `asapScheduler`, but first check whether your code depends on the timing at all.

## 183: How do you test that your RxJS really says "wait until the user stops typing"?

Marble tests with `TestScheduler` run timing-based code in virtual time, so a 300 ms debounce is checked instantly.

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { debounceTime } from "rxjs";
import { TestScheduler } from "rxjs/testing";

test("emits only after a 300 ms pause", () => {
  const scheduler = new TestScheduler((actual, expected) =>
    assert.deepEqual(actual, expected),
  );

  scheduler.run(({ cold, expectObservable }) => {
    const typing = cold("ab 400ms c|");
    const expected = "301ms b 101ms (c|)";

    expectObservable(typing.pipe(debounceTime(300))).toBe(expected);
  });
});
```

Read the test as English: "the user types a and b quickly, pauses 400 ms, types c and leaves. We expect b once the 300 ms pause after it is over, and c when the input ends." Each character takes one frame, which is why the numbers are 301 and 101.

## 184: How do you read a marble diagram as plain English?

A marble diagram is a timeline drawn with characters:

- `-` one frame of time passes, nothing happens.
- `a`, `b` a value is emitted.
- `|` the stream completes.
- `#` the stream errors.
- `(ab)` values emitted in the same frame.
- `^` the moment of subscription (for hot streams).
- `100ms` a pause of that length.

```
source:   --a---b-c---|
filter:   --a-----c---|     (only the ones that are not b)
take(2):  --a---(b|)        (the first two, then stop)
```

Read `--a---b-c---|` as: "after a short wait a comes, then b, then c right after it, then it ends". Turning diagrams into sentences, and sentences into diagrams, is a good way to check that you picked the right operator before writing any code.

## 185: Which English sentences describe streams that never end on their own?

Some sources complete by themselves, others run forever until you unsubscribe. "Forever" streams are the ones that leak.

| Ends on its own                                 | Never ends on its own                           |
| ----------------------------------------------- | ----------------------------------------------- |
| `of`, `from(array)`, `range`                    | `fromEvent`                                     |
| HTTP: `ajax`, `fromFetch`, Angular `HttpClient` | `interval`, `timer(0, 1000)`                    |
| `timer(1000)` (single value)                    | `animationFrames()`                             |
| `forkJoin` of finite sources                    | `Subject`, `BehaviorSubject` until `complete()` |

```js
import { fromEvent, interval, takeUntil, take } from "rxjs";

fromEvent(window, "resize").pipe(takeUntil(destroy$)).subscribe(layout); // give it an end
interval(1000).pipe(take(10)).subscribe(tick); // give it an end
```

When the English has no end ("every time", "every second", "whenever"), the code needs one: `take`, `takeUntil`, `takeUntilDestroyed` or an explicit `unsubscribe`.

## 186: What happens if you ask for "the last value" of a stream that never ends?

> Wait for the final click count.

```js
import {
  fromEvent,
  scan,
  last,
  lastValueFrom,
  firstValueFrom,
  EMPTY,
} from "rxjs";

// Never emits: clicks never complete
fromEvent(document, "click").pipe(
  scan((n) => n + 1, 0),
  last(),
);

// Never settles: the promise hangs forever
await lastValueFrom(fromEvent(document, "click"));

// Rejects with EmptyError: there is no first value
await firstValueFrom(EMPTY);

// Resolves with the default instead
await firstValueFrom(EMPTY, { defaultValue: null });
```

"Last", "total", "in the end" and `toArray`, `reduce`, `count`, `last`, `takeLast`, `lastValueFrom` all need completion. When a test or a page hangs, look for one of these words sitting on an endless source. The opposite case is an empty source, where "first" has nothing to return.

## 187: What is the difference between "what is it right now" and "tell me whenever it changes"?

> A: What theme is set right now? B: Update the page whenever the theme changes.

```js
import { BehaviorSubject } from "rxjs";

const theme$ = new BehaviorSubject("light");

// A: a one-time question, answered synchronously
const current = theme$.value;

// B: an ongoing question, answered now and on every change
theme$.subscribe((theme) => applyTheme(theme));
```

`.value` is a snapshot; `subscribe` is a promise to keep you updated. Using `.value` in code that should react (for example inside a template or a computed result) is a common bug: it reads the right value once and then goes stale. Keep `.value` for event handlers that need the state at that exact moment.

## 188: In Angular, when should "the current value" be a signal and "things that happen" be an observable?

> The page shows the current user (state) and reacts to search typing over time (events).

```ts
import { Component, inject, signal } from "@angular/core";
import { toSignal, toObservable } from "@angular/core/rxjs-interop";
import { debounceTime, distinctUntilChanged, switchMap } from "rxjs";

@Component({
  selector: "app-search",
  template: `
    <p>Hi {{ user()?.name }}</p>
    <input (input)="term.set($any($event.target).value)" />
    @for (item of results(); track item.id) {
      <div>{{ item.title }}</div>
    }
  `,
})
export class SearchComponent {
  private api = inject(ApiService);

  user = toSignal(this.api.currentUser$, { initialValue: null });

  term = signal("");
  results = toSignal(
    toObservable(this.term).pipe(
      debounceTime(300),
      distinctUntilChanged(),
      switchMap((term) => this.api.search(term)),
    ),
    { initialValue: [] },
  );
}
```

A useful split: "is", "current" and "now" are state, which signals model well and read synchronously. "When", "every time", "wait", "cancel" and "retry" are about time, which is RxJS's strength. `toObservable` and `toSignal` move a value between the two worlds.

## 189: How do you say "keep retrying, but stop when the user leaves the page" in RxJS?

> Retry the connection every 5 seconds until it works, but give up when the user navigates away.

**RxJS:** `retry` with a delay + `takeUntil` at the end

```js
import { retry, takeUntil } from "rxjs";

connect()
  .pipe(retry({ delay: 5000 }), takeUntil(navigatedAway$))
  .subscribe(onConnected);
```

`retry` without `count` tries forever, which is only safe with a way out. `takeUntil` at the end unsubscribes from the retry loop, including a pending 5 second wait, so nothing is left running.

## 190: Why can "cache the latest value for everyone" cause a leak with shareReplay?

> Share the live location with every component, and remember the latest position.

```js
import { shareReplay } from "rxjs";

// Leaks: keeps watching location forever, even with no subscribers
const leaky$ = watchLocation().pipe(shareReplay(1));

// Stops watching when the last subscriber leaves
const location$ = watchLocation().pipe(
  shareReplay({ bufferSize: 1, refCount: true }),
);
```

`shareReplay(1)` keeps its subscription to the source after all subscribers leave. For a source that completes (an HTTP call) that's fine and is what makes it a cache. For an endless source (location, sockets, intervals) it means the work never stops. "Remember the latest" and "keep running when nobody listens" are two separate decisions; `refCount: true` says no to the second.

## 191: How do you translate "when X, do Y" without nesting subscribe calls?

> When the route id changes, load that product.

```js
import { switchMap } from "rxjs";

// A direct, word-for-word translation, with problems
routeId$.subscribe((id) => {
  loadProduct(id).subscribe(renderProduct);
});

// The RxJS translation
routeId$.pipe(switchMap((id) => loadProduct(id))).subscribe(renderProduct);
```

The nested version can't cancel old requests, so a slow old response can overwrite a newer one. It also creates inner subscriptions that nobody unsubscribes. "When X, do Y with it" is always a mapping operator, and choosing between `switchMap`, `concatMap`, `mergeMap` and `exhaustMap` forces you to answer the question English leaves open: what happens to the old Y when a new X arrives?

## 192: How do you say "if this, use that stream, otherwise the other one" in RxJS?

> If the user is a guest, use the demo data; otherwise load their real data.

**RxJS:** `iif`, or a condition inside `defer` or `switchMap`

```js
import { iif, defer, of, switchMap } from "rxjs";

// iif checks the condition when someone subscribes
const data$ = iif(() => isGuest(), of(demoData), loadRealData());

// defer does the same and only builds the stream it needs
const data2$ = defer(() => (isGuest() ? of(demoData) : loadRealData()));

// inside a stream, a ternary in switchMap is usually clearest
user$.pipe(
  switchMap((user) => (user.guest ? of(demoData) : loadRealData(user.id))),
);
```

Both branches given to `iif` are created right away as arguments, even though only one is subscribed to. That's fine for lazy observables, but wasteful or wrong if building the observable has side effects. `defer` with a ternary avoids that.

## 193: How do you say "split these into two groups and handle each differently" in RxJS?

> Send valid form submissions to the server, and show a message for the invalid ones.

**RxJS:** `partition`

```js
import { partition, share, concatMap } from "rxjs";

const shared$ = submissions$.pipe(share());
const [valid$, invalid$] = partition(shared$, (form) => isValid(form));

valid$.pipe(concatMap((form) => sendForm(form))).subscribe(showSuccess);
invalid$.subscribe(showValidationErrors);
```

`partition` returns two observables: values that pass the test and values that fail it. It subscribes to the source once per output, so share a cold source first, or the work would happen twice.

## 194: How do you say "keep the state in one place and let parts of the app watch only their piece" in RxJS?

> Keep the todo state in a store. Components can read the part they need and only hear about changes to that part.

**RxJS:** `BehaviorSubject` + `asObservable` + `map` + `distinctUntilChanged`

```js
import { BehaviorSubject, map, distinctUntilChanged } from "rxjs";

class TodoStore {
  #state = new BehaviorSubject({ todos: [], filter: "all" });

  state$ = this.#state.asObservable();

  select(pick) {
    return this.state$.pipe(map(pick), distinctUntilChanged());
  }

  update(change) {
    this.#state.next(change(this.#state.value));
  }
}

const store = new TodoStore();
store.select((s) => s.filter).subscribe(renderFilterTabs);
store.update((s) => ({ ...s, filter: "done" }));
```

`asObservable` hides `next`, so only the store can change the state. `select` with `distinctUntilChanged` means "tell me when my piece changes", which avoids wasted renders. Updates must create new objects; changing the state in place would slip past `distinctUntilChanged`.

## 195: How would you translate this RxJS back into English, and what bug does that show?

```js
fromEvent(input, "input").pipe(
  map(() => input.value.trim()),
  filter((text) => text.length >= 2),
  debounceTime(400),
  distinctUntilChanged(),
  switchMap((text) => suggest(text).pipe(catchError(() => of([])))),
  takeUntil(destroy$),
);
```

In English: "As the user types, take the trimmed text, ignore it if it's shorter than 2 letters, wait for a 400 ms pause, skip it if it's the same as last time, fetch suggestions and throw away outdated ones, show no suggestions if the request fails, and stop when the component is destroyed."

Saying it out loud shows the bug: when the user deletes the text down to 1 letter, the `filter` drops it, so the old suggestions stay on screen. The fix is to let short texts through and handle them in `switchMap` with `of([])`, as in question 78. Reading code back as English is a fast way to review RxJS.

## 196: How would you read this sync logic as a sentence?

```js
merge(
  fromEvent(document, "visibilitychange").pipe(
    filter(() => document.visibilityState === "visible"),
  ),
  fromEvent(window, "online"),
).pipe(
  startWith(null),
  throttleTime(30000),
  exhaustMap(() => syncData()),
);
```

In English: "Sync now. Sync again whenever the user comes back to the tab or the connection comes back. Do it at most once every 30 seconds, and never run two syncs at the same time."

Each line has a job: `merge` is "whenever A or B", `startWith` is "now", `throttleTime` is "at most once every 30 seconds", `exhaustMap` is "never two at the same time". If you can't put a line into words, it's often a line you don't need, or one in the wrong place.

## 197: Which English words point to switchMap, concatMap, mergeMap and exhaustMap?

All four mean "for each value, start something". They differ in what happens when a new value comes while the previous something is still running.

| English words                                          | Operator          | Example                              |
| ------------------------------------------------------ | ----------------- | ------------------------------------ |
| "latest", "newest wins", "cancel the old one"          | `switchMap`       | search, route params, selections     |
| "in order", "one at a time", "wait your turn", "queue" | `concatMap`       | saves, writes, animations            |
| "all", "in parallel", "independently"                  | `mergeMap`        | marking messages read, logging       |
| "at most N at once"                                    | `mergeMap(fn, N)` | uploads, crawling                    |
| "ignore while busy", "no double submit"                | `exhaustMap`      | login, pay, refresh buttons, polling |

```js
import { switchMap, concatMap, mergeMap, exhaustMap } from "rxjs";

search$.pipe(switchMap(search)); // newest wins
saves$.pipe(concatMap(save)); // wait your turn
reads$.pipe(mergeMap(markRead)); // all at once
payClicks$.pipe(exhaustMap(pay)); // ignore while busy
```

If the requirement doesn't say, ask. "What should happen if the user does it again before the first one finishes?" is one of the best questions you can ask in an RxJS interview.

## 198: How do you say "wait until they stop typing, but never wait more than 2 seconds" in RxJS?

> Save 500 ms after the user stops typing. If they type nonstop, still save at least every 2 seconds.

**RxJS:** a custom operator built on `debounce`

```js
import { defer, tap, debounce, timer } from "rxjs";

const debounceWithMaxWait = (wait, maxWait) => (source$) =>
  defer(() => {
    let burstStart = null;
    return source$.pipe(
      tap(() => {
        burstStart ??= Date.now();
      }),
      debounce(() =>
        timer(Math.max(0, Math.min(wait, burstStart + maxWait - Date.now()))),
      ),
      tap(() => {
        burstStart = null;
      }),
    );
  });

text$.pipe(debounceWithMaxWait(500, 2000)).subscribe(saveDraft);
```

Plain `debounceTime` can starve: as long as values keep coming, nothing is emitted. Here each value waits 500 ms or whatever is left of the 2 second budget, whichever is shorter. `defer` gives every subscriber its own `burstStart`. For marble tests, use the scheduler's `now()` instead of `Date.now()`.

## 199: How do you say "if it fails, try again when the user clicks Try again" in RxJS?

> Load the feed. If it fails, show a Try again button and retry when it is clicked.

**RxJS:** `tap` + `retry` with a `delay` observable

```js
import { take, tap, retry } from "rxjs";

loadFeed()
  .pipe(
    tap({ error: () => showTryAgainButton() }),
    retry({ delay: () => tryAgainClicks$.pipe(take(1)) }),
  )
  .subscribe((feed) => {
    hideTryAgainButton();
    renderFeed(feed);
  });
```

`retry` doesn't have to wait for time. It waits for whatever observable `delay` returns, here the next click. `tap` sits above `retry`, so it sees each failure and can show the button before the wait starts.

## 200: How do you say "keep showing the old results while the new ones load" in RxJS?

> When the filters change, show a small loading hint but keep the current results on screen until the new ones arrive.

**RxJS:** `switchMap` with partial updates + `scan` to merge them

```js
import { map, startWith, switchMap, scan } from "rxjs";

filters$
  .pipe(
    switchMap((filters) =>
      loadResults(filters).pipe(
        map((items) => ({ items, loading: false })),
        startWith({ loading: true }),
      ),
    ),
    scan((state, update) => ({ ...state, ...update }), {
      items: [],
      loading: false,
    }),
  )
  .subscribe(render);
```

The loading update doesn't carry `items`, so when `scan` merges it into the state, the old items stay. Only a real result replaces them. Compare with question 84, where every new search starts with an empty list.

## 201: How do you say "check again 5 seconds after the last check finished" in RxJS?

> Poll the status. Wait 5 seconds after each response before asking again, however long the request took.

**RxJS:** `repeat` with `delay`

```js
import { defer, repeat } from "rxjs";

defer(() => loadStatus())
  .pipe(repeat({ delay: 5000 }))
  .subscribe(renderStatus);
```

`timer(0, 5000)` with `exhaustMap` keeps a fixed rhythm: a request that takes 4 seconds is followed by the next one 1 second later. `repeat({ delay })` keeps a fixed gap: always 5 seconds of rest between requests. `delay` can also be a function of the repeat count, which lets you slow down polling over time.

## 202: How do you say "when both of these have happened, in any order" in RxJS?

> Start the video when it has loaded and the user has clicked Play, whichever comes first.

**RxJS:** `forkJoin` of `take(1)` streams

```js
import { fromEvent, forkJoin, take } from "rxjs";

forkJoin([
  fromEvent(video, "canplay").pipe(take(1)),
  fromEvent(playButton, "click").pipe(take(1)),
]).subscribe(() => video.play());
```

`forkJoin` waits for completion, and events never complete on their own, so each one needs `take(1)` to mean "it has happened". Without `take(1)` the code would never run. `combineLatest([...]).pipe(take(1))` gives the same result.

## 203: How do you say "show the toasts one after another, each for its own time" in RxJS?

> Show each notification for as long as its `duration` says. If more arrive, queue them.

**RxJS:** `concatMap` + `concat` + `timer`

```js
import { of, concat, timer, map, concatMap } from "rxjs";

toasts$
  .pipe(
    concatMap((toast) =>
      concat(of(toast), timer(toast.duration).pipe(map(() => null))),
    ),
  )
  .subscribe((toast) => renderToast(toast)); // null means "hide"
```

Compare with question 106: there `switchMap` lets a new message replace the current one. Here `concatMap` queues them, so every toast gets its full time. Changing one word in the English ("replace" versus "queue") changes one operator in the code.

## 204: How do you say "these two inputs mirror each other" without an endless loop?

> A slider and a number box show the same value. Changing either updates the other.

**RxJS:** one source of truth (`BehaviorSubject`) + `distinctUntilChanged`

```js
import {
  BehaviorSubject,
  fromEvent,
  merge,
  map,
  distinctUntilChanged,
} from "rxjs";

const value$ = new BehaviorSubject(50);

merge(
  fromEvent(slider, "input").pipe(map(() => Number(slider.value))),
  fromEvent(numberBox, "input").pipe(map(() => Number(numberBox.value))),
).subscribe((value) => value$.next(value));

value$.pipe(distinctUntilChanged()).subscribe((value) => {
  slider.value = value;
  numberBox.value = value;
});
```

Wiring two streams to update each other directly tends to loop: A changes B, B changes A, forever. Translating "mirror" as "both show one shared value" breaks the loop. `distinctUntilChanged` is a second guard if some code echoes the same value back.

## 205: How do you say "collect the ids asked for in the next 50 ms and load them in one request" in RxJS?

> Many components ask for users by id at about the same time. Group those asks into one request every 50 ms.

**RxJS:** `Subject` + `bufferTime` + `mergeMap` + `share`

```js
import {
  Observable,
  Subject,
  bufferTime,
  filter,
  mergeMap,
  share,
  map,
  take,
} from "rxjs";
import { ajax } from "rxjs/ajax";

const requestedIds$ = new Subject();

const batches$ = requestedIds$.pipe(
  bufferTime(50),
  filter((ids) => ids.length > 0),
  mergeMap((ids) =>
    ajax.getJSON(`/api/users?ids=${[...new Set(ids)].join(",")}`),
  ),
  share(),
);

function getUser(id) {
  return new Observable((subscriber) => {
    const subscription = batches$
      .pipe(
        map((users) => users.find((user) => user.id === id)),
        filter(Boolean),
        take(1),
      )
      .subscribe(subscriber);
    requestedIds$.next(id);
    return subscription;
  });
}
```

Each caller first starts listening for batch results and only then adds its id, so it can't miss its own answer. This is the DataLoader idea in RxJS. One gap to handle in real code: an id the server doesn't return would wait forever, so add a `timeout` or have the server return a placeholder.

## 206: What is the difference between "one item every 100 ms" and "at least 100 ms between items"?

> A: Show these 10 lines one every 100 ms. B: Show incoming log lines with at least 100 ms between them, so they're readable.

```js
import {
  from,
  interval,
  zip,
  map,
  of,
  concat,
  timer,
  concatMap,
  ignoreElements,
} from "rxjs";

// A: a fixed rhythm for a known list
zip(from(lines), interval(100))
  .pipe(map(([line]) => line))
  .subscribe(showLine);

// B: spacing for a live, unknown stream
logLines$
  .pipe(
    concatMap((line) => concat(of(line), timer(100).pipe(ignoreElements()))),
  )
  .subscribe(showLine);
```

`zip` with `interval` works for a finite list, but on a live stream it gets it wrong both ways: ticks that pass with no line are saved up, so a later burst comes out all at once, and if lines arrive faster than 100 ms they pile up in memory. The `concatMap` version shows a line right away when things are quiet and only adds a gap when lines come in quickly.

## 207: How do you say "show the full list, then apply live updates, without missing any in between" in RxJS?

> Load the current list, then keep it updated from the live feed. Updates that arrive while the list is still loading must not be lost or applied twice.

**RxJS:** `merge` of tagged events + `scan` that holds updates until the snapshot arrives

```js
import { merge, map, scan, filter } from "rxjs";

merge(
  liveUpdates$.pipe(map((update) => ({ type: "update", update }))),
  loadSnapshot().pipe(map((snapshot) => ({ type: "snapshot", snapshot }))),
)
  .pipe(
    scan(
      (state, event) => {
        if (event.type === "update") {
          return state.list
            ? { ...state, list: applyUpdate(state.list, event.update) }
            : { ...state, pending: [...state.pending, event.update] };
        }
        const { items, version } = event.snapshot;
        const list = state.pending
          .filter((u) => u.version > version)
          .reduce(applyUpdate, items);
        return { list, pending: [] };
      },
      { list: null, pending: [] },
    ),
    filter((state) => state.list !== null),
    map((state) => state.list),
  )
  .subscribe(renderList);
```

`merge` subscribes to the live feed first, so nothing is missed while the snapshot loads. Updates are held until the snapshot arrives; any that the snapshot already includes (by version) are dropped, and the rest are applied on top.

## 208: How do you say "don't show the same message twice within 5 seconds" in RxJS?

> If the same error message comes in repeatedly, show it once and then ignore repeats of that exact message for 5 seconds. Different messages show normally.

**RxJS:** `groupBy` + `mergeMap` + `throttleTime`

```js
import { groupBy, mergeMap, throttleTime, debounceTime } from "rxjs";

errorMessages$
  .pipe(
    groupBy((message) => message.text, {
      duration: (group$) => group$.pipe(debounceTime(60000)),
    }),
    mergeMap((group$) => group$.pipe(throttleTime(5000))),
  )
  .subscribe(showToast);
```

A plain `throttleTime(5000)` would also hide different messages. "The same message" means "per message", which is `groupBy`. The `duration` option closes a group after a minute with no repeats, so the group map doesn't grow forever.

## 209: What is a reliable method for turning a long requirement into an RxJS pipe?

Work through the sentence in a fixed order:

1. **Find the triggers.** What events start things? ("when the user clicks", "every 5 seconds") These become the source observables.
2. **Find the state.** What does the code need to know right now? ("the current form", "if online") These become `BehaviorSubject`s, `startWith` streams or `withLatestFrom`.
3. **Find the filters.** "Only", "unless", "not the same" become `filter`, `distinctUntilChanged`, `debounceTime`.
4. **Find the async work and the overlap rule.** "Load", "save", "send", plus what happens on repeat, decides `switchMap`, `concatMap`, `mergeMap` or `exhaustMap`.
5. **Find the failure rule.** "If it fails" becomes `catchError` or `retry`, placed inside the mapping operator.
6. **Find the end.** "Until", "while", "when the page closes" becomes `takeUntil`, `takeWhile` or `takeUntilDestroyed`, placed last.

```js
// "When the user clicks Refresh (trigger), if online (state), reload the feed,
// ignoring clicks while loading (overlap), show the cached feed if it fails (failure),
// until the widget closes (end)."
refreshClicks$.pipe(
  withLatestFrom(online$),
  filter(([, online]) => online),
  exhaustMap(() => loadFeed().pipe(catchError(() => of(cachedFeed)))),
  takeUntil(widgetClosed$),
);
```

Whatever the sentence doesn't say (the overlap rule and the failure rule most often) is where bugs come from. Ask about those before coding.

## 210: When is RxJS the wrong translation for a sentence?

> Load the user once when the page opens and show their name.

```js
// RxJS adds nothing here
const user = await fetch("/api/me").then((r) => r.json());
renderName(user.name);
```

If the sentence has no "every time", "until", "cancel", "at most", "latest" or "retry", it usually describes a single async step, and `async`/`await` reads more clearly. RxJS pays off when time is part of the requirement: many values, races between events, cancellation, rate limits and combining sources. For plain synchronous state in Angular, signals are often the better fit. A good answer in an interview shows you can pick RxJS when it fits and leave it out when it doesn't.
