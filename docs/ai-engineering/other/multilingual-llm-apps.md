# Multilingual LLM Apps Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about building LLM apps that work across languages, split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers cover Unicode and text handling in JavaScript and Node.js, the Intl APIs, language detection, token costs by language, multilingual embeddings and retrieval, translation pipelines, and how to evaluate quality in more than one language. The examples use Node.js 22 and current browser APIs. Model names and benchmark numbers change often, so check the provider's docs and model cards before you rely on them.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does it mean to build a multilingual LLM app?](#1-what-does-it-mean-to-build-a-multilingual-llm-app)
- [2: Why is testing only in English not enough?](#2-why-is-testing-only-in-english-not-enough)
- [3: What is a locale?](#3-what-is-a-locale)
- [4: What is the difference between a language and a locale?](#4-what-is-the-difference-between-a-language-and-a-locale)
- [5: What is Unicode?](#5-what-is-unicode)
- [6: What is UTF-8 and why does it matter?](#6-what-is-utf-8-and-why-does-it-matter)
- [7: What is a grapheme cluster?](#7-what-is-a-grapheme-cluster)
- [8: Why does the length of an emoji look wrong in JavaScript?](#8-why-does-the-length-of-an-emoji-look-wrong-in-javascript)
- [9: What is Intl.Segmenter?](#9-what-is-intlsegmenter)
- [10: What is the Intl object in JavaScript?](#10-what-is-the-intl-object-in-javascript)
- [11: How do you format a currency for a locale with Intl.NumberFormat?](#11-how-do-you-format-a-currency-for-a-locale-with-intlnumberformat)
- [12: How do you format a date for a locale?](#12-how-do-you-format-a-date-for-a-locale)
- [13: What is Intl.PluralRules?](#13-what-is-intlpluralrules)
- [14: What is Intl.RelativeTimeFormat?](#14-what-is-intlrelativetimeformat)
- [15: What is Intl.ListFormat?](#15-what-is-intllistformat)
- [16: What is Intl.DisplayNames?](#16-what-is-intldisplaynames)
- [17: What is a BCP 47 language tag?](#17-what-is-a-bcp-47-language-tag)
- [18: What does the Accept-Language header do?](#18-what-does-the-accept-language-header-do)
- [19: What is the difference between internationalization and localization?](#19-what-is-the-difference-between-internationalization-and-localization)
- [20: What is the difference between translation and localization?](#20-what-is-the-difference-between-translation-and-localization)
- [21: What is a right-to-left (RTL) language?](#21-what-is-a-right-to-left-rtl-language)
- [22: What does the dir attribute do in HTML?](#22-what-does-the-dir-attribute-do-in-html)
- [23: What is a message catalog?](#23-what-is-a-message-catalog)
- [24: Why should you avoid joining translated strings in code?](#24-why-should-you-avoid-joining-translated-strings-in-code)
- [25: What is ICU MessageFormat?](#25-what-is-icu-messageformat)
- [26: Should the system prompt be written in English?](#26-should-the-system-prompt-be-written-in-english)
- [27: How do you get an LLM to reply in the user's language?](#27-how-do-you-get-an-llm-to-reply-in-the-users-language)
- [28: What is language detection?](#28-what-is-language-detection)
- [29: What is a tokenizer?](#29-what-is-a-tokenizer)
- [30: Why do some languages need more tokens for the same meaning?](#30-why-do-some-languages-need-more-tokens-for-the-same-meaning)
- [31: What is the difference between a multilingual model and a monolingual model?](#31-what-is-the-difference-between-a-multilingual-model-and-a-monolingual-model)
- [32: What is an embedding?](#32-what-is-an-embedding)
- [33: What is a multilingual embedding model?](#33-what-is-a-multilingual-embedding-model)
- [34: What is cross-lingual retrieval?](#34-what-is-cross-lingual-retrieval)
- [35: Why does sorting text need a locale?](#35-why-does-sorting-text-need-a-locale)
- [36: What is Unicode normalization?](#36-what-is-unicode-normalization)
- [37: What is a fallback language?](#37-what-is-a-fallback-language)
- [38: What is text direction in mixed content?](#38-what-is-text-direction-in-mixed-content)
- [39: What is the Unicode bidi algorithm used for in an app?](#39-what-is-the-unicode-bidi-algorithm-used-for-in-an-app)
- [40: How do you check whether a string uses only Latin letters?](#40-how-do-you-check-whether-a-string-uses-only-latin-letters)
- [41: What is the difference between the prompt language and the output language?](#41-what-is-the-difference-between-the-prompt-language-and-the-output-language)
- [42: What is Intl.Locale?](#42-what-is-intllocale)
- [43: What is hreflang?](#43-what-is-hreflang)
- [44: What is a glossary in translation?](#44-what-is-a-glossary-in-translation)
- [45: What is a translation memory?](#45-what-is-a-translation-memory)
- [46: What is pseudo-localization?](#46-what-is-pseudo-localization)
- [47: Why do translated strings often get longer?](#47-why-do-translated-strings-often-get-longer)
- [48: What is a locale-aware string comparison for search?](#48-what-is-a-locale-aware-string-comparison-for-search)
- [49: Why do Thai and Japanese text need special word splitting?](#49-why-do-thai-and-japanese-text-need-special-word-splitting)
- [50: What is a script in Unicode?](#50-what-is-a-script-in-unicode)

### Moderate Questions (51-100)

- [51: How would you detect the language of user input in Node.js?](#51-how-would-you-detect-the-language-of-user-input-in-nodejs)
- [52: Why is language detection unreliable for short text?](#52-why-is-language-detection-unreliable-for-short-text)
- [53: How do you get a confidence score from a language detector?](#53-how-do-you-get-a-confidence-score-from-a-language-detector)
- [54: How can script detection help before language detection?](#54-how-can-script-detection-help-before-language-detection)
- [55: How do you safely truncate a string to a token or character budget?](#55-how-do-you-safely-truncate-a-string-to-a-token-or-character-budget)
- [56: How do you count tokens for a prompt before you send it?](#56-how-do-you-count-tokens-for-a-prompt-before-you-send-it)
- [57: Why should you measure token cost per language?](#57-why-should-you-measure-token-cost-per-language)
- [58: How do you set the context window budget for different languages?](#58-how-do-you-set-the-context-window-budget-for-different-languages)
- [59: How should you write the instruction for the reply language?](#59-how-should-you-write-the-instruction-for-the-reply-language)
- [60: What is language confusion?](#60-what-is-language-confusion)
- [61: How do you enforce the output language in code?](#61-how-do-you-enforce-the-output-language-in-code)
- [62: What are the trade-offs between translating to English first and working in the source language?](#62-what-are-the-trade-offs-between-translating-to-english-first-and-working-in-the-source-language)
- [63: How would you build a translation pipeline for chat messages?](#63-how-would-you-build-a-translation-pipeline-for-chat-messages)
- [64: Why should the cache key include the locale?](#64-why-should-the-cache-key-include-the-locale)
- [65: How do you handle named entities when translating?](#65-how-do-you-handle-named-entities-when-translating)
- [66: How should you store multilingual text in a SQL database?](#66-how-should-you-store-multilingual-text-in-a-sql-database)
- [67: How do you choose an embedding model for many languages?](#67-how-do-you-choose-an-embedding-model-for-many-languages)
- [68: What does BGE-M3 provide that a simple dense model does not?](#68-what-does-bge-m3-provide-that-a-simple-dense-model-does-not)
- [69: How do you build a multilingual RAG index?](#69-how-do-you-build-a-multilingual-rag-index)
- [70: Should you keep one index per language or one shared index?](#70-should-you-keep-one-index-per-language-or-one-shared-index)
- [71: How do you chunk text in languages without spaces?](#71-how-do-you-chunk-text-in-languages-without-spaces)
- [72: What is a keyword search problem in multilingual search?](#72-what-is-a-keyword-search-problem-in-multilingual-search)
- [73: How do you evaluate a multilingual RAG app?](#73-how-do-you-evaluate-a-multilingual-rag-app)
- [74: What is Global-MMLU?](#74-what-is-global-mmlu)
- [75: What is MMMLU?](#75-what-is-mmmlu)
- [76: What is FLORES-200 used for?](#76-what-is-flores-200-used-for)
- [77: What metrics do you use to score machine translation?](#77-what-metrics-do-you-use-to-score-machine-translation)
- [78: How do you run LLM-as-judge evals across languages?](#78-how-do-you-run-llm-as-judge-evals-across-languages)
- [79: How do you build an eval set for a new language?](#79-how-do-you-build-an-eval-set-for-a-new-language)
- [80: How do you detect quality regressions in one language only?](#80-how-do-you-detect-quality-regressions-in-one-language-only)
- [81: How do you format numbers for a locale without a library?](#81-how-do-you-format-numbers-for-a-locale-without-a-library)
- [82: How should you pass dates to the model?](#82-how-should-you-pass-dates-to-the-model)
- [83: What is the risk of letting the model format dates and numbers?](#83-what-is-the-risk-of-letting-the-model-format-dates-and-numbers)
- [84: How do you use ICU MessageFormat for plurals in an app?](#84-how-do-you-use-icu-messageformat-for-plurals-in-an-app)
- [85: Why should you not use the same LLM prompt for every language?](#85-why-should-you-not-use-the-same-llm-prompt-for-every-language)
- [86: How do you handle formal and informal address in a reply?](#86-how-do-you-handle-formal-and-informal-address-in-a-reply)
- [87: How do you handle input from an IME, such as for Japanese or Chinese?](#87-how-do-you-handle-input-from-an-ime-such-as-for-japanese-or-chinese)
- [88: What should you check in CSS for a multilingual chat UI?](#88-what-should-you-check-in-css-for-a-multilingual-chat-ui)
- [89: How does the lang attribute affect font choice?](#89-how-does-the-lang-attribute-affect-font-choice)
- [90: How do you handle speech input and output in several languages?](#90-how-do-you-handle-speech-input-and-output-in-several-languages)
- [91: How should you handle mixed-language input?](#91-how-should-you-handle-mixed-language-input)
- [92: What is transliteration and why does it matter in chat apps?](#92-what-is-transliteration-and-why-does-it-matter-in-chat-apps)
- [93: How do you normalize user input before you send it to a model?](#93-how-do-you-normalize-user-input-before-you-send-it-to-a-model)
- [94: What does Intl.Collator do that localeCompare does not?](#94-what-does-intlcollator-do-that-localecompare-does-not)
- [95: How do you handle Turkish casing?](#95-how-do-you-handle-turkish-casing)
- [96: How do you store the user's language preference?](#96-how-do-you-store-the-users-language-preference)
- [97: How do you cache LLM responses across languages?](#97-how-do-you-cache-llm-responses-across-languages)
- [98: What are the costs of translating the whole UI with an LLM?](#98-what-are-the-costs-of-translating-the-whole-ui-with-an-llm)
- [99: What is a pseudo-locale check in CI?](#99-what-is-a-pseudo-locale-check-in-ci)
- [100: How do you test RTL layouts?](#100-how-do-you-test-rtl-layouts)

### Advanced Questions (101-150)

- [101: When should you translate first, and when should you use a native multilingual pipeline?](#101-when-should-you-translate-first-and-when-should-you-use-a-native-multilingual-pipeline)
- [102: How do you design a routing layer for languages?](#102-how-do-you-design-a-routing-layer-for-languages)
- [103: How do you choose a model for a low-resource language?](#103-how-do-you-choose-a-model-for-a-low-resource-language)
- [104: What is the tokenizer tax and how does it affect your product?](#104-what-is-the-tokenizer-tax-and-how-does-it-affect-your-product)
- [105: How would you reduce the token cost for a language that uses many tokens?](#105-how-would-you-reduce-the-token-cost-for-a-language-that-uses-many-tokens)
- [106: What are the risks of extending a tokenizer vocabulary?](#106-what-are-the-risks-of-extending-a-tokenizer-vocabulary)
- [107: How do you measure answer quality across languages at scale?](#107-how-do-you-measure-answer-quality-across-languages-at-scale)
- [108: What biases appear in multilingual evals?](#108-what-biases-appear-in-multilingual-evals)
- [109: How do you handle evaluation of tool calls in multiple languages?](#109-how-do-you-handle-evaluation-of-tool-calls-in-multiple-languages)
- [110: How do you keep structured output stable across languages?](#110-how-do-you-keep-structured-output-stable-across-languages)
- [111: How do you prevent a model from translating code, URLs and identifiers?](#111-how-do-you-prevent-a-model-from-translating-code-urls-and-identifiers)
- [112: What is the risk of unicode look-alike characters in user input?](#112-what-is-the-risk-of-unicode-look-alike-characters-in-user-input)
- [113: How can bidi control characters be used to attack an LLM app?](#113-how-can-bidi-control-characters-be-used-to-attack-an-llm-app)
- [114: How do safety filters work differently across languages?](#114-how-do-safety-filters-work-differently-across-languages)
- [115: How would you design a moderation pipeline for many languages?](#115-how-would-you-design-a-moderation-pipeline-for-many-languages)
- [116: How do you handle prompt injection written in another language?](#116-how-do-you-handle-prompt-injection-written-in-another-language)
- [117: What is the difference between an English-only guardrail and a multilingual guardrail?](#117-what-is-the-difference-between-an-english-only-guardrail-and-a-multilingual-guardrail)
- [118: How do you reduce latency for a multilingual streaming reply?](#118-how-do-you-reduce-latency-for-a-multilingual-streaming-reply)
- [119: How does Intl.Segmenter help with sentence splitting, and what are its limits?](#119-how-does-intlsegmenter-help-with-sentence-splitting-and-what-are-its-limits)
- [120: How do you compute the display width of text in a terminal or fixed UI?](#120-how-do-you-compute-the-display-width-of-text-in-a-terminal-or-fixed-ui)
- [121: How should chunk size be defined for a multilingual RAG pipeline?](#121-how-should-chunk-size-be-defined-for-a-multilingual-rag-pipeline)
- [122: What is the hubness problem in cross-lingual search?](#122-what-is-the-hubness-problem-in-cross-lingual-search)
- [123: How do you rerank results in several languages?](#123-how-do-you-rerank-results-in-several-languages)
- [124: How should you handle a translated corpus that falls out of date?](#124-how-should-you-handle-a-translated-corpus-that-falls-out-of-date)
- [125: How do you design a translation review workflow for an LLM product?](#125-how-do-you-design-a-translation-review-workflow-for-an-llm-product)
- [126: How do you deal with idioms and culture-specific content in generated replies?](#126-how-do-you-deal-with-idioms-and-culture-specific-content-in-generated-replies)
- [127: How do you keep an LLM's tone consistent across languages?](#127-how-do-you-keep-an-llms-tone-consistent-across-languages)
- [128: How would you fine-tune a model for one additional language?](#128-how-would-you-fine-tune-a-model-for-one-additional-language)
- [129: What is catastrophic forgetting in a multilingual fine-tune?](#129-what-is-catastrophic-forgetting-in-a-multilingual-fine-tune)
- [130: How do you use language-specific routing for model fallback?](#130-how-do-you-use-language-specific-routing-for-model-fallback)
- [131: How do you design the data model for multilingual content?](#131-how-do-you-design-the-data-model-for-multilingual-content)
- [132: What is the best way to store translations in a document database?](#132-what-is-the-best-way-to-store-translations-in-a-document-database)
- [133: How do you prevent duplicate translations from concurrent requests?](#133-how-do-you-prevent-duplicate-translations-from-concurrent-requests)
- [134: How do you measure the business impact of language support?](#134-how-do-you-measure-the-business-impact-of-language-support)
- [135: How do you handle time zones and calendars across cultures?](#135-how-do-you-handle-time-zones-and-calendars-across-cultures)
- [136: How do you choose between a multilingual embedding model and a language-specific one?](#136-how-do-you-choose-between-a-multilingual-embedding-model-and-a-language-specific-one)
- [137: How do you test cross-lingual retrieval?](#137-how-do-you-test-cross-lingual-retrieval)
- [138: How does caching interact with translation and retrieval?](#138-how-does-caching-interact-with-translation-and-retrieval)
- [139: How do you estimate the cost of a launch in ten new languages?](#139-how-do-you-estimate-the-cost-of-a-launch-in-ten-new-languages)
- [140: What are the main trade-offs of using one prompt for all languages?](#140-what-are-the-main-trade-offs-of-using-one-prompt-for-all-languages)
- [141: How do you handle user-generated content that mixes scripts and emoji?](#141-how-do-you-handle-user-generated-content-that-mixes-scripts-and-emoji)
- [142: How do you design the chunking strategy for a document with several languages?](#142-how-do-you-design-the-chunking-strategy-for-a-document-with-several-languages)
- [143: What is the role of BLEU and chrF in an LLM app?](#143-what-is-the-role-of-bleu-and-chrf-in-an-llm-app)
- [144: How do you handle a user who switches language in the middle of a conversation?](#144-how-do-you-handle-a-user-who-switches-language-in-the-middle-of-a-conversation)
- [145: How do you keep conversation history readable across languages?](#145-how-do-you-keep-conversation-history-readable-across-languages)
- [146: What are the privacy concerns for multilingual logs?](#146-what-are-the-privacy-concerns-for-multilingual-logs)
- [147: How do you write an incident runbook for a language-specific outage?](#147-how-do-you-write-an-incident-runbook-for-a-language-specific-outage)
- [148: How would you plan the launch of a new locale in a regulated market?](#148-how-would-you-plan-the-launch-of-a-new-locale-in-a-regulated-market)
- [149: How would you explain to a product manager why a language is slower and more expensive?](#149-how-would-you-explain-to-a-product-manager-why-a-language-is-slower-and-more-expensive)
- [150: How do you decide which languages to support first?](#150-how-do-you-decide-which-languages-to-support-first)

---

# Easy Questions (1-50)

## 1: What does it mean to build a multilingual LLM app?

It means the app accepts input, produces output, and presents its interface in more than one human language. The work covers more than translation. You also need to handle text encoding, number and date formats, text direction, language-specific tokenization costs, and quality checks for each language you support.

## 2: Why is testing only in English not enough?

Models and prompts often behave differently across languages. An answer can be fluent in English and weak in Swahili, or it can drop the requested reply language. Costs also differ, because the same meaning can take more tokens in some languages. You need test cases in each language you ship.

## 3: What is a locale?

A locale is a set of user preferences tied to a language and a region, such as `en-US`, `de-CH` or `pt-BR`. It decides things like the decimal separator, the date order, the currency symbol and the sort order. The same language can have several locales, and each locale can format data differently.

## 4: What is the difference between a language and a locale?

A language is what people speak or write, such as Portuguese. A locale adds a region and formatting rules to that language, such as Brazilian Portuguese (`pt-BR`) or European Portuguese (`pt-PT`). Two locales with the same language can use different dates, money formats and spelling.

## 5: What is Unicode?

Unicode is a standard that gives a number, called a code point, to each character in most of the world's writing systems. It covers Latin, Cyrillic, Arabic, Devanagari, Han characters, emoji and many symbols. Your app needs Unicode to store and show text from any language without losing characters.

## 6: What is UTF-8 and why does it matter?

UTF-8 is a way to encode Unicode code points as one to four bytes. It is backward compatible with ASCII for the basic Latin letters, and it is the default encoding for JSON, HTTP bodies and most modern databases. Use UTF-8 end to end so that text does not get garbled between the browser, the server and the model API.

## 7: What is a grapheme cluster?

A grapheme cluster is what a user sees as one character. A single letter like `é` can be one code point or two, and an emoji with a skin tone modifier is a cluster made from several code points. Text tools that count characters should count grapheme clusters, not code units.

## 8: Why does the length of an emoji look wrong in JavaScript?

JavaScript strings use UTF-16, so `.length` counts UTF-16 code units. A thumbs up with a skin tone is two emoji code points, and each takes two code units, so the string length is 4 even though a user sees one symbol.

```js
const s = "👍🏽";
console.log(s.length); // 4 (UTF-16 code units)
console.log([...s].length); // 2 (code points)

const seg = new Intl.Segmenter("en", { granularity: "grapheme" });
console.log([...seg.segment(s)].length); // 1 (what the user sees)
```

## 9: What is Intl.Segmenter?

`Intl.Segmenter` splits text into grapheme clusters, words or sentences, using locale rules. It works for languages without spaces between words, such as Japanese and Thai, when you pick the `word` granularity. It is the right tool for counting characters, truncating text and splitting sentences in multilingual apps.

## 10: What is the Intl object in JavaScript?

`Intl` is a built-in namespace for locale-aware formatting and comparison. It includes `Intl.NumberFormat`, `Intl.DateTimeFormat`, `Intl.Collator`, `Intl.PluralRules`, `Intl.RelativeTimeFormat`, `Intl.ListFormat`, `Intl.DisplayNames`, `Intl.Segmenter` and `Intl.Locale`. Browsers and Node.js ship these APIs, so you do not need a library for most formatting work.

## 11: How do you format a currency for a locale with Intl.NumberFormat?

Pass a locale and a currency style to the constructor. The output follows the rules of that locale for separators and symbol placement.

```js
const price = 1234.5;

console.log(
  new Intl.NumberFormat("en-US", { style: "currency", currency: "USD" }).format(
    price,
  ),
);
// $1,234.50
console.log(
  new Intl.NumberFormat("de-DE", { style: "currency", currency: "EUR" }).format(
    price,
  ),
);
// 1.234,50 €  (the space before the euro sign is a non-breaking space)
```

## 12: How do you format a date for a locale?

Use `Intl.DateTimeFormat` with a locale and an explicit time zone. The date order, month names and calendar follow the locale. Always pass a `timeZone` option when the output depends on where the user is, so that the server and the client agree.

```js
const date = new Date("2026-12-09T15:30:00Z");

new Intl.DateTimeFormat("ja-JP", {
  dateStyle: "long",
  timeStyle: "short",
  timeZone: "Asia/Tokyo",
}).format(date);
// 2026年12月10日 0:30 (exact spacing depends on the ICU data)
```

## 13: What is Intl.PluralRules?

`Intl.PluralRules` tells you which plural category a number falls into for a locale. English has two categories, `one` and `other`. Arabic has six, including `zero`, `two`, `few` and `many`. Use it to pick the right form of a word, rather than writing `count === 1 ? ... : ...`, which is wrong for many languages.

```js
const rules = new Intl.PluralRules("ar");
console.log(rules.select(0)); // 'zero'
console.log(rules.select(2)); // 'two'
console.log(rules.select(3)); // 'few'
```

## 14: What is Intl.RelativeTimeFormat?

It formats phrases such as "3 days ago" or "in 2 hours" in a locale. With `numeric: 'auto'`, it can output words like "yesterday" and "tomorrow" in the right language.

```js
const rtf = new Intl.RelativeTimeFormat("es", { numeric: "auto" });
console.log(rtf.format(-1, "day")); // 'ayer'
console.log(rtf.format(3, "hour")); // 'dentro de 3 horas'
```

## 15: What is Intl.ListFormat?

It joins a list of items with the right conjunction and punctuation for a locale. English gives "a, b, and c", while other languages use their own words and separators.

```js
const list = new Intl.ListFormat("en", { style: "long", type: "conjunction" });
console.log(list.format(["apples", "pears", "plums"]));
// apples, pears, and plums
```

## 16: What is Intl.DisplayNames?

It returns the name of a language, region, currency or script in another language. Use it to build language pickers, so that users see "Deutsch" or "German" in the labels they expect.

```js
const names = new Intl.DisplayNames(["fr"], { type: "language" });
console.log(names.of("de")); // 'allemand'
console.log(names.of("pt-BR")); // the name of Brazilian Portuguese in French
```

## 17: What is a BCP 47 language tag?

A BCP 47 tag is the standard format for locale identifiers. A tag has a language subtag, and it can add a script, a region and variants, as in `en`, `en-GB`, `zh-Hant-TW` or `sr-Latn`. Use these tags in HTML `lang` attributes, the `Accept-Language` header and the `Intl` constructors.

## 18: What does the Accept-Language header do?

The browser sends `Accept-Language` with the languages the user prefers, in priority order, such as `fr-CA,fr;q=0.9,en;q=0.8`. The server can use it to pick the best supported locale. Do not trust it as the only source. Let users change the language in your UI and store that choice.

## 19: What is the difference between internationalization and localization?

Internationalization (i18n) is the engineering work that makes an app ready for many locales. It covers Unicode, locale-aware formatting, and moving text out of the code. Localization (l10n) is the work of adapting the app for one locale, such as translating strings, choosing images and setting currency.

## 20: What is the difference between translation and localization?

Translation converts words from one language to another. Localization goes further and adapts content for a market. It can change examples, units, date formats, legal text, payment methods and tone. A correct translation can still feel wrong to users if the localization is poor.

## 21: What is a right-to-left (RTL) language?

An RTL language is written from right to left, such as Arabic, Hebrew, Persian and Urdu. The text direction changes the layout of the whole interface, including menus, icons with arrows, and the order of chat bubbles. Numbers and Latin words inside RTL text still run left to right.

## 22: What does the dir attribute do in HTML?

The `dir` attribute sets the base text direction of an element. Put `dir="rtl"` on the `<html>` element for RTL pages, and use `dir="auto"` on user-generated content so the browser picks a direction from the first strong character.

```html
<html lang="ar" dir="rtl">
  <body>
    <p dir="auto">User message here</p>
  </body>
</html>
```

## 23: What is a message catalog?

A message catalog is a file or table that stores translated strings, usually keyed by an ID and a locale. The app loads the catalog for the user's locale and looks up each string by its key. Keeping strings out of the code makes translation and review easier.

## 24: Why should you avoid joining translated strings in code?

Word order and grammar change from language to language, so `'You have ' + count + ' messages'` breaks in many languages. Put the whole sentence in the catalog with placeholders, such as `You have {count} messages`. Then the translator can move the words and forms as the language needs.

## 25: What is ICU MessageFormat?

ICU MessageFormat is a syntax for messages with placeholders, plurals and selections. It lets one message handle plural forms and gender for every locale.

```txt
{count, plural, one {You have # message} other {You have # messages}}
```

Libraries such as `intl-messageformat` and the formatters in many i18n frameworks use this syntax.

## 26: Should the system prompt be written in English?

Many teams write the system prompt in English because most models follow English instructions well, and it is easier for the team to maintain. Keep the output language as a separate instruction, such as "Reply in the same language as the user's last message." Test the prompt in each language you support, because quality can differ.

## 27: How do you get an LLM to reply in the user's language?

Pass the target locale or detected language in the request, and state it in the prompt. Asking the model to "match the user's language" works for many cases. For strict control, pass an explicit language name, such as "Reply in Japanese," and check the output with a language detector.

## 28: What is language detection?

Language detection is the task of guessing the language of a piece of text. In apps, it is used to choose the reply language, route requests to the right model or index, and decide which locale to load. Detection is less reliable for very short text, such as a single word.

## 29: What is a tokenizer?

A tokenizer splits text into tokens, the units a model reads and writes. Tokens are often word pieces, so a rare word can take several tokens, and a common word in one language can take one. The tokenizer decides how many tokens your prompt and reply use, and so how much they cost.

## 30: Why do some languages need more tokens for the same meaning?

Tokenizers are often trained with more English text, so English words map to fewer tokens. Scripts such as Thai, Hindi or Bengali can split into many more tokens for a sentence with the same meaning. The gap depends on the tokenizer and the language, and it can be several times larger in some cases.

## 31: What is the difference between a multilingual model and a monolingual model?

A monolingual model is trained mainly on one language, such as a Korean-only model. A multilingual model is trained on many languages at once and can answer in several of them. Large general LLMs are multilingual, but their quality still varies by language, so check each language you plan to support.

## 32: What is an embedding?

An embedding is a list of numbers that represents the meaning of a piece of text. Texts with similar meaning have vectors that are close together, measured with cosine similarity or a dot product. Search and retrieval features use embeddings to find relevant documents.

## 33: What is a multilingual embedding model?

A multilingual embedding model maps text from many languages into one shared vector space. A question in Spanish and a document in English about the same topic can end up close together. This lets you search a mixed-language corpus with one index, without translating every document first.

## 34: What is cross-lingual retrieval?

Cross-lingual retrieval means the query and the documents are in different languages. For example, a user asks in Vietnamese and the answer is in an English manual. It works when the embedding model maps both languages into a shared space, and it is usually less accurate than same-language retrieval.

## 35: Why does sorting text need a locale?

Different languages order letters differently. In Swedish, `ö` comes after `z`, and in German it sorts close to `o`. JavaScript's default string comparison sorts by code unit, which gives wrong results for accented letters. Use `localeCompare` with a locale, or an `Intl.Collator`.

```js
const words = ["zebra", "öl", "apfel"];

console.log(words.sort((a, b) => a.localeCompare(b, "sv")));
// ['apfel', 'zebra', 'öl']  (Swedish puts ö after z)
```

## 36: What is Unicode normalization?

Normalization converts text to one standard form, so that visually identical strings compare as equal. The letter `é` can be one code point (NFC) or an `e` followed by a combining accent (NFD). Call `String.prototype.normalize('NFC')` on input before you compare, store or index text.

```js
const a = "café"; // é as one code point
const b = "café"; // e plus a combining accent

console.log(a === b); // false
console.log(a.normalize() === b.normalize()); // true
```

## 37: What is a fallback language?

A fallback language is the language the app uses when a translation is missing or the user's locale is not supported. A common chain is the exact locale, then the base language, then English. For example, `pt-BR` falls back to `pt`, and then to `en`.

## 38: What is text direction in mixed content?

Mixed content has words in more than one direction, such as an English brand name inside an Arabic sentence. The bidirectional algorithm (bidi) decides how these runs are ordered on screen. Wrap user content in `<bdi>` or use Unicode isolates, so that a name or number does not flip the punctuation around it.

## 39: What is the Unicode bidi algorithm used for in an app?

The bidi algorithm controls the visual order of mixed left-to-right and right-to-left text. Browsers run it automatically. You help it by setting `dir`, using `<bdi>` for user input and avoiding manual control characters, because wrong controls can make text look different from what is stored.

## 40: How do you check whether a string uses only Latin letters?

Use a Unicode property escape with the `u` flag. The regular expression below matches strings that contain only characters in the Latin script.

```js
const onlyLatin = /^\p{Script=Latin}+$/u;

console.log(onlyLatin.test("Hello")); // true
console.log(onlyLatin.test("Привет")); // false
console.log(onlyLatin.test("Hello 👋")); // false (emoji and space are not Latin)
```

## 41: What is the difference between the prompt language and the output language?

The prompt language is the language of the instructions and context you send to the model. The output language is the language the model should answer in. They can differ. An English system prompt with a Hindi reply, for example, is common, and you should set the output language explicitly.

## 42: What is Intl.Locale?

`Intl.Locale` parses and builds locale tags as objects. You can read the parts of a tag, such as the language, script and region, and change them. It helps when you need to normalize tags from users, browsers or your database.

```js
const loc = new Intl.Locale("zh-Hant-TW");

console.log(loc.language); // 'zh'
console.log(loc.script); // 'Hant'
console.log(loc.region); // 'TW'
```

## 43: What is hreflang?

`hreflang` is an HTML link attribute and sitemap setting that tells search engines which language and region a page targets. It helps search engines show the right page to each user. It is an SEO feature, but it matters for multilingual apps that serve separate URLs per language.

```html
<link rel="alternate" hreflang="en" href="https://example.com/en/" />
<link rel="alternate" hreflang="de" href="https://example.com/de/" />
<link rel="alternate" hreflang="x-default" href="https://example.com/" />
```

## 44: What is a glossary in translation?

A glossary is a list of approved translations for key terms, such as product names and domain words. Translators and machine translation systems use it to keep terms consistent. In an LLM app, you can pass the glossary in the prompt for the target language.

## 45: What is a translation memory?

A translation memory stores pairs of source sentences and their approved translations. When a new sentence is close to a stored one, the system suggests the saved translation. It cuts cost and keeps wording consistent across releases.

## 46: What is pseudo-localization?

Pseudo-localization replaces text with accented or longer fake strings, such as `Ĥéļļö`, and adds padding. It helps you find layout bugs, hard-coded strings and encoding errors before you have real translations. Many i18n tools can generate it.

## 47: Why do translated strings often get longer?

Many languages need more characters than English for the same message. German and Finnish often run longer, and some languages expand a button label by 30 percent or more. Design UI boxes and buttons to grow, and do not cut text at a fixed width.

## 48: What is a locale-aware string comparison for search?

Users expect a search for `cafe` to find `café`. You can normalize text to NFD, remove diacritics with the `\p{Diacritic}` property, and lowercase it. This makes the match easier, but it can merge words that differ in meaning, so decide per language whether that is acceptable.

```js
const fold = (s) =>
  s
    .normalize("NFD")
    .replace(/\p{Diacritic}/gu, "")
    .toLocaleLowerCase("en");

console.log(fold("Café")); // 'cafe'
```

## 49: Why do Thai and Japanese text need special word splitting?

Thai and Japanese do not put spaces between words, so splitting on spaces gives wrong results. `Intl.Segmenter` with `granularity: 'word'` uses dictionary rules for these languages. Use it for word counts, search tokens and highlighting.

```js
const seg = new Intl.Segmenter("ja", { granularity: "word" });
const words = [...seg.segment("東京に行きます")]
  .filter((s) => s.isWordLike)
  .map((s) => s.segment);

console.log(words); // [ '東京', 'に', '行き', 'ます' ] (exact output depends on the ICU data)
```

## 50: What is a script in Unicode?

A script is a writing system, such as Latin, Cyrillic, Arabic, Han, Devanagari or Thai. Each character belongs to one script, and Unicode property escapes like `\p{Script=Han}` let you match it. Scripts help with language detection, font choice and validation of user input.

# Moderate Questions (51-100)

## 51: How would you detect the language of user input in Node.js?

You can use a small statistical detector such as `franc`, which returns an ISO 639-3 code, such as `fra` for French. Map the code to your locale list, and fall back to a default when the result is not supported. The example below assumes an ESM project, because `franc` is published as an ES module.

```js
import { franc } from "franc";

const code = franc("Bonjour tout le monde, comment ça va ?", { minLength: 10 });
console.log(code); // 'fra'

const supported = { fra: "fr", eng: "en", deu: "de" };
const locale = supported[code] ?? "en";
```

## 52: Why is language detection unreliable for short text?

A short input such as "ok" or a product name has too few characters for the model to find patterns. Detectors guess wrong, or they return a language that matches the script but not the user's real language. Use a minimum length, combine the result with the user's stored locale, or ask the user when the detection confidence is low.

## 53: How do you get a confidence score from a language detector?

Some detectors return a list of candidate languages with scores. For example, `franc-all` returns all candidates with scores, and you can compare the top two. If the gap is small, treat the result as uncertain. Store the detected language with the message, so you can audit the choices later.

## 54: How can script detection help before language detection?

Script detection is cheap and gives a strong signal. If the input is all Hangul, the language is likely Korean. If the input is Cyrillic, the candidates are Russian, Ukrainian or others. Use script to narrow the candidates before you run a full detector.

## 55: How do you safely truncate a string to a token or character budget?

Truncate by grapheme cluster, not by code unit. Otherwise you can cut an emoji or a combining accent in half and get broken text. Use `Intl.Segmenter` to walk the clusters and stop when you reach the budget.

```js
function truncateGraphemes(text, maxGraphemes) {
  const seg = new Intl.Segmenter(undefined, { granularity: "grapheme" });
  let out = "";
  let count = 0;
  for (const { segment } of seg.segment(text)) {
    if (count === maxGraphemes) break;
    out += segment;
    count += 1;
  }
  return out;
}
```

## 56: How do you count tokens for a prompt before you send it?

Use the tokenizer that matches the model, or the provider's token counting endpoint when one exists. For OpenAI models, `js-tiktoken` runs the same byte pair encoding in Node.js. For other providers, use their count endpoint or measure a sample of real traffic. Counting by characters is only a rough estimate, and the estimate is worse for non-Latin scripts.

## 57: Why should you measure token cost per language?

Two texts with the same meaning can cost very different amounts. A Hindi support ticket can use several times more tokens than the English version. Measure the average input and output tokens for each locale, then set budgets, prices and limits per language. A flat price per user can hide large cost gaps.

## 58: How do you set the context window budget for different languages?

Reserve space for the system prompt, the conversation history and the reply, then fit retrieved content into what is left. Use a per-locale estimate of tokens per word, based on measured data. A language that uses more tokens needs a smaller number of retrieved chunks, or shorter history, for the same window.

## 59: How should you write the instruction for the reply language?

Put it in the system prompt and keep it short. For example: "Always reply in the language given in the `reply_language` field. Keep code, product names and URLs unchanged." Pass the value as a structured field, so the model does not have to guess it from the user message.

## 60: What is language confusion?

Language confusion is when a model answers in a different language than the one requested, often English, or mixes two languages in one reply. It happens more often with low-resource languages and with long English context. Detect it with a language check on the output, and retry or repair the reply when the check fails.

## 61: How do you enforce the output language in code?

Run the reply through a detector and compare it with the expected language. If it does not match, send a second request that asks the model to rewrite the reply in the target language. Limit retries to one or two, and return a fallback message when the check still fails.

## 62: What are the trade-offs between translating to English first and working in the source language?

Translating to English first lets you reuse English-only prompts, tools and evaluation sets. But each translation step adds latency and cost, and it can lose names, idioms, numbers and tone. Working in the source language keeps the meaning closer to the original, but you need prompts and evals for each language. Measure both on your own test set.

## 63: How would you build a translation pipeline for chat messages?

Detect the source language, translate to the target language with a dedicated machine translation service or an LLM, and keep the original text. Store both, along with the language codes and the model version. Add a glossary to the prompt, and cache results by source text, source language and target language.

```js
async function translateMessage({
  text,
  from,
  to,
  glossary,
  translate,
  cache,
}) {
  const key = `${from}:${to}:${text}`;
  if (cache.has(key)) return cache.get(key);

  const result = await translate({ text, from, to, glossary });
  cache.set(key, result);
  return result;
}
```

## 64: Why should the cache key include the locale?

The same source text can need different translations or formats for different locales. For example, a price or date in a reply should match the user's region, not the source text. Include the target locale and the prompt version in the cache key, or users can get the wrong cached answer.

## 65: How do you handle named entities when translating?

Names of people, brands and places should often stay the same, but some have accepted local forms, such as city names. Keep a list of entities that must not change, and pass it in the glossary. Check the output for missing or changed entities with a simple string test.

## 66: How should you store multilingual text in a SQL database?

Use UTF-8 encoding for the database, the connection and the columns. In MySQL, use `utf8mb4`, because the older `utf8` charset cannot store emoji or some characters. Store the locale next to text fields, and use a collation that matches the language for sorting.

## 67: How do you choose an embedding model for many languages?

Pick a model that lists the languages you need in its model card, and test it on your own queries. Open models such as BGE-M3 cover more than 100 languages and produce dense, sparse and multi-vector outputs. Compare recall at a fixed cut-off for each language, because a model can be strong in English and weak in one of your markets.

## 68: What does BGE-M3 provide that a simple dense model does not?

BGE-M3 gives three kinds of representation from one model: a dense vector, a sparse lexical weight vector and multi-vector outputs for late interaction. The sparse part helps with exact terms, such as product codes and names. You can combine the scores from the paths to get better hybrid search across languages.

## 69: How do you build a multilingual RAG index?

Store one index for all languages and add metadata such as `lang`, `source_locale` and `version` to each chunk. Chunk text with a segmenter that knows the language, so that Thai or Japanese text is not cut in the wrong place. Embed each chunk with the same multilingual model you use for queries.

## 70: Should you keep one index per language or one shared index?

A shared index is simpler, and cross-lingual queries work without extra steps. Per-language indexes can give better results when you have strong monolingual models and a clear routing step. Many teams start with one shared index, add a `lang` filter, and measure whether per-language indexes help.

## 71: How do you chunk text in languages without spaces?

Use `Intl.Segmenter` with the `sentence` granularity first, then split long sentences by a token budget. For Japanese or Chinese, sentence boundaries use punctuation such as `。`, which the segmenter understands. Fixed-size character chunks can split words, so avoid them for these scripts.

```js
const seg = new Intl.Segmenter("zh", { granularity: "sentence" });
const sentences = [...seg.segment("今天天气很好。我们去公园吧！")].map(
  (s) => s.segment,
);

console.log(sentences); // [ '今天天气很好。', '我们去公园吧！' ]
```

## 72: What is a keyword search problem in multilingual search?

Keyword search depends on exact tokens, and tokens differ by language. Stemming and stop word lists also differ. A query in German about "Häuser" can miss "Haus" if the analyzer does not stem it. Use a language-aware analyzer for each index, such as the ICU analyzer in Elasticsearch or OpenSearch, and combine keyword search with dense search.

## 73: How do you evaluate a multilingual RAG app?

Build a test set with questions in each language, and mark the right source chunks. Measure retrieval recall and answer quality for each language separately, and track the gap between the best and worst language. A single average score can hide a language that fails.

## 74: What is Global-MMLU?

Global-MMLU is a multilingual version of the MMLU benchmark, covering 42 languages, English included. It mixes professional, crowd-sourced and machine translations, and it flags culturally sensitive questions. Use it as one signal for knowledge quality by language, and check the subset labels before you compare results.

## 75: What is MMMLU?

MMMLU is a multilingual version of MMLU released by OpenAI. It covers 14 languages, including Arabic, German, Swahili, Bengali and Yoruba, and was made with professional human translators. It is useful for comparing models across a range of languages, but it does not cover every language that your users speak.

## 76: What is FLORES-200 used for?

FLORES-200 is a translation benchmark from Meta that covers around 200 languages. It has sentences that are translated across all of them, which makes it useful for measuring translation quality and for evaluating low-resource languages. It is a benchmark for translation tasks, not for chat quality.

## 77: What metrics do you use to score machine translation?

BLEU and chrF are common automatic metrics. BLEU counts n-gram overlap and depends on tokenization, which makes it weak for Chinese and Japanese unless you segment the text first. chrF uses character n-grams and works better across scripts. For high-stakes content, add human review by native speakers.

## 78: How do you run LLM-as-judge evals across languages?

Write the judge prompt in English, give it the source and the answer in their languages, and ask for a score on a fixed rubric. Check that the judge model is reliable in each language, because judges can favor English-like phrasing. Spot-check the judge's scores with native speakers.

## 79: How do you build an eval set for a new language?

Start with real user questions in that language, not translated English questions, because translated sets miss local topics and phrasing. Get native speakers to write or check the answers. Keep the set balanced across topics, and version it so that you can compare runs over time.

## 80: How do you detect quality regressions in one language only?

Run the eval suite on every change, and report results per language with a confidence interval. Set a threshold for each language, and block a release when one language drops, even if the average stays the same. Keep a separate dashboard for each locale.

## 81: How do you format numbers for a locale without a library?

Use `Intl.NumberFormat`. It handles grouping, decimal marks, percent signs and currency, and it can pick the numbering system with the `nu` extension. The example below shows Indian digit grouping and Arabic-Indic digits.

```js
console.log(new Intl.NumberFormat("en-IN").format(1234567));
// 12,34,567

console.log(
  new Intl.NumberFormat("ar-EG", { numberingSystem: "arab" }).format(123),
);
// ١٢٣
```

## 82: How should you pass dates to the model?

Send ISO 8601 dates with a time zone, such as `2026-12-09T15:30:00+09:00`, in the structured data. Add the user's time zone and locale in the prompt, so the model can phrase the date in the right language. Do not let the model guess the time zone from the language.

## 83: What is the risk of letting the model format dates and numbers?

Models can get formats wrong, such as swapping day and month or using the wrong decimal mark. For money, dates and units, format them in code with `Intl` and pass the formatted text to the model, or ask it to copy the formatted value. This keeps the output correct and easy to test.

## 84: How do you use ICU MessageFormat for plurals in an app?

Load the message from the catalog with the locale, and pass the variables. A library such as `intl-messageformat` does the plural selection with `Intl.PluralRules` internally. This keeps the plural rules in the catalog and the code simple.

```js
import IntlMessageFormat from "intl-messageformat";

const msg = new IntlMessageFormat(
  "{count, plural, one {# file} few {# files} other {# files}}",
  "ru",
);
console.log(msg.format({ count: 3 })); // '3 files' in Russian (few form)
```

## 85: Why should you not use the same LLM prompt for every language?

Instructions that work in English can need changes in other languages. Formality levels, examples, tone and idioms differ. Keep one prompt template, add a per-language block with examples and style notes, and test each variant with its own eval set.

## 86: How do you handle formal and informal address in a reply?

Some languages, such as German, French and Japanese, have formal and informal forms of address. Let the product choose the register with a setting or a default by locale, and pass it in the prompt. Test that the model keeps the same form through the whole reply.

## 87: How do you handle input from an IME, such as for Japanese or Chinese?

An input method editor (IME) builds the text in steps, and the browser fires `compositionstart` and `compositionend` events. During composition, pressing Enter confirms a candidate, not a message send. Check `event.isComposing` before you submit on Enter.

```js
input.addEventListener("keydown", (event) => {
  if (event.key === "Enter" && !event.isComposing) {
    send(input.value);
  }
});
```

## 88: What should you check in CSS for a multilingual chat UI?

Use `lang` on the root element or the message, so the browser picks the right font. Give Thai and Indic scripts more line height, because their marks sit above and below the base letters. Test long words and RTL layouts, and avoid fixed heights for message bubbles.

## 89: How does the lang attribute affect font choice?

The `lang` attribute lets the browser choose a font that fits the language, which matters for CJK text where the same code point can look different in Chinese, Japanese and Korean fonts. Set `lang` on each block that changes language, such as a quoted English phrase inside a Japanese reply.

## 90: How do you handle speech input and output in several languages?

For speech recognition in the browser, set the `lang` property of `SpeechRecognition` to the user's locale. For speech output, choose a voice whose language matches the reply. Recognition quality varies by language and accent, so show the recognized text and let the user edit it before sending.

## 91: How should you handle mixed-language input?

Users often mix languages, such as English words in a Hindi question. Do not force one language for the whole message. Detect the dominant language, keep the mixed terms, and tell the model to keep names and technical words as they are. Test with real mixed-language samples.

## 92: What is transliteration and why does it matter in chat apps?

Transliteration writes a language with another script, such as Hindi written in Latin letters, often called Hinglish. Users type this way on phones. Search and models may handle it worse than the native script, so include transliterated examples in the eval set.

## 93: How do you normalize user input before you send it to a model?

Normalize to NFC, trim extra spaces, and remove control characters that are not needed. Keep the original text for audit. Do not change the words or the script, because that can change the meaning.

```js
function cleanInput(text) {
  return text
    .normalize("NFC")
    .replace(/[\u0000-\u0008\u000B\u000C\u000E-\u001F]/g, "")
    .trim();
}
```

## 94: What does Intl.Collator do that localeCompare does not?

`Intl.Collator` creates a reusable comparison function with options such as `numeric` and `sensitivity`. It is faster when you sort many items, because it does not rebuild the locale data on each call. Use it for sorting large lists of names or product titles.

```js
const collator = new Intl.Collator("en", {
  numeric: true,
  sensitivity: "base",
});
const files = ["file10.txt", "file2.txt", "File1.txt"];

console.log(files.sort(collator.compare));
// [ 'File1.txt', 'file2.txt', 'file10.txt' ]
```

## 95: How do you handle Turkish casing?

In Turkish, `i` uppercases to `İ` (dotted) and `I` lowercases to `ı` (dotless). The default `toUpperCase` does not follow this rule. Use `toLocaleUpperCase('tr')` and `toLocaleLowerCase('tr')` when the text is Turkish.

```js
console.log("istanbul".toLocaleUpperCase("tr")); // 'İSTANBUL'
console.log("istanbul".toUpperCase()); // 'ISTANBUL'
```

## 96: How do you store the user's language preference?

Store the locale as a BCP 47 tag in the user profile, and keep a cookie or local storage copy for anonymous users. Read the stored value first, then the browser language, then the default. Show the choice in the settings page, and let users change it at any time.

## 97: How do you cache LLM responses across languages?

Do not reuse an answer across languages unless the cache key includes the reply language. A semantic cache can match a Spanish question to an English answer with the same meaning, which may be wrong for the user. Key the cache by normalized query, reply language and prompt version, and test the hit rate per language.

## 98: What are the costs of translating the whole UI with an LLM?

Each string is a request, and the total token count grows with the number of strings and locales. Batch strings into one request with IDs, and cache the results. Review the output with native speakers before shipping, because LLM translations can drift in tone or miss context that the translator had.

## 99: What is a pseudo-locale check in CI?

A pseudo-locale check renders the UI in a fake locale with long strings, RTL text and accented characters, then looks for layout problems or hard-coded text. Run it in CI with screenshot tests. It catches bugs early, before real translations arrive.

## 100: How do you test RTL layouts?

Render the page with `dir="rtl"` on the root element, and check the layout, icons with directional arrows, and the order of inputs and buttons. Use screenshot tests for the main pages, and test a mixed-direction message with numbers and English names. Check that the CSS uses logical properties, such as `margin-inline-start`, rather than fixed left and right values.

# Advanced Questions (101-150)

## 101: When should you translate first, and when should you use a native multilingual pipeline?

Translate first when your core stack, prompts and evals are English-only, and the volume of languages is small. Use a native multilingual pipeline when translation loses too much meaning, adds too much latency, or when users mix languages. Decide with data: run both designs on the same per-language eval set and compare quality, latency and cost.

## 102: How do you design a routing layer for languages?

Detect the language at the edge, then route by locale to a model, index or prompt template. Keep the route table in config, so you can change it without a deploy. Log the detected language and the route, and check the fallback rate for each language, because a high fallback rate means the routing is wrong for that market.

## 103: How do you choose a model for a low-resource language?

Start from public benchmarks such as FLORES-200 and Global-MMLU, then test on your own data with native speakers. Check the tokens per request, because cost and context limits can be worse in that language. A cheaper model that is strong in your language can beat a larger model that is weak in it.

## 104: What is the tokenizer tax and how does it affect your product?

The tokenizer tax is the extra cost that users pay when their language takes more tokens for the same content. Research has measured gaps of several times between languages for some tokenizers. It affects pricing, context limits, latency and answer length. Show the cost per language in your planning, and consider per-locale limits when the gap is large.

## 105: How would you reduce the token cost for a language that uses many tokens?

Use a tokenizer with better coverage, compress the prompt by removing repeated text, and retrieve fewer and shorter chunks. Cache frequent answers by normalized query. For self-hosted models, you can extend the vocabulary with tokens for the target script, but this needs continued training and careful evaluation.

## 106: What are the risks of extending a tokenizer vocabulary?

Adding tokens changes the model's input and output space, so the embeddings for new tokens must be trained. Without enough data, the model can produce odd output for the old languages too. Run regression tests for every language after the change, not only the new one.

## 107: How do you measure answer quality across languages at scale?

Combine automatic metrics, LLM-as-judge scores with calibration, and a sample of human reviews per language. Track the scores in a dashboard by locale and topic. Use paired tests when you compare two models, because the same questions run through both models give a more precise result.

## 108: What biases appear in multilingual evals?

Translated benchmarks often carry the source culture, so questions about local history or law can be unfair to users in other regions. Machine-translated test items can be easier than native ones. Global-MMLU labels culturally sensitive items for this reason. Use culturally local test items for product decisions.

## 109: How do you handle evaluation of tool calls in multiple languages?

Tool names, arguments and enum values should stay in English, while user-facing text should follow the locale. Test that the model picks the right tool for queries in each language, and that arguments are not translated by mistake. Include edge cases such as a city name in a local script.

## 110: How do you keep structured output stable across languages?

Make the schema language-neutral: use English keys and enum values, and put localized labels in separate fields. Validate the output with a JSON schema, and fail closed on invalid values. Test the structured output with each language, since models can translate keys or add text outside the JSON.

## 111: How do you prevent a model from translating code, URLs and identifiers?

State the rule in the system prompt, and use delimiters around code and identifiers in the input. Check the output with a parser or a regex for code blocks and URLs. For strict cases, extract these items before the call, replace them with placeholders, and restore them after the reply.

## 112: What is the risk of unicode look-alike characters in user input?

Attackers can use homoglyphs, such as a Cyrillic `а` in place of a Latin `a`, to fake a brand name or bypass a filter. Invisible characters, such as zero-width joiners and bidi controls, can hide text or reverse the order of words. Normalize, strip invisible format characters where the context allows it, and run a confusables check on identifiers and URLs.

## 113: How can bidi control characters be used to attack an LLM app?

Bidi overrides, such as U+202E, can make a string look different on screen from its stored content. A reviewer might read a harmless-looking command that is actually something else. Show user input and tool arguments with escaped control characters in review tools and logs, and reject controls in fields where they have no use.

## 114: How do safety filters work differently across languages?

Safety training data and classifiers are often stronger in high-resource languages. Requests in a low-resource language can get past filters that catch the same request in English. Research has shown this gap for some models. Test refusals and harmful content checks with native-language red team sets, and add a language-aware moderation layer.

## 115: How would you design a moderation pipeline for many languages?

Run a multilingual classifier on input and output, then an LLM check for context on flagged content. Log the language, the category and the decision. Send edge cases to human review by native speakers. Measure false positive and false negative rates per language, because a filter can block one community more than others.

## 116: How do you handle prompt injection written in another language?

Injected instructions can be in any language, and a filter for English may miss them. Keep the system prompt and tool rules separate from user content, and mark user content as data. Test injection attempts in each supported language, and limit what tools can do, so a successful injection has little effect.

## 117: What is the difference between an English-only guardrail and a multilingual guardrail?

An English-only guardrail uses English keywords, English classifiers or English prompts, so it misses content in other languages. A multilingual guardrail uses a model or classifier that understands many languages, plus per-language tests. Choose the approach by the languages you serve, and measure the gap instead of assuming parity.

## 118: How do you reduce latency for a multilingual streaming reply?

Stream tokens to the client as they arrive, and do not wait for the full reply to detect the language. For translation, split the stream into sentences with `Intl.Segmenter` and translate each sentence as it completes. Measure time to first token per language, because the tokenizer and the model can differ in speed.

```js
const seg = new Intl.Segmenter("es", { granularity: "sentence" });
let buffer = "";

async function* sentences(stream) {
  for await (const chunk of stream) {
    buffer += chunk;
    const parts = [...seg.segment(buffer)];
    // Keep the last part in the buffer, it may still be unfinished.
    for (const part of parts.slice(0, -1)) yield part.segment;
    buffer = parts.at(-1)?.segment ?? "";
  }
  if (buffer) yield buffer;
}
```

## 119: How does Intl.Segmenter help with sentence splitting, and what are its limits?

It uses locale rules, so it handles abbreviations and punctuation in many languages better than a regex on periods. It does not understand meaning, so quotes and unusual punctuation can still split in the wrong place. Use it for chunking and streaming, and treat the output as good enough for those tasks, not as a grammar parser.

## 120: How do you compute the display width of text in a terminal or fixed UI?

Characters from East Asian scripts and some emoji take two columns, and combining marks take zero. Count graphemes with `Intl.Segmenter`, then add the width of each grapheme with an East Asian Width lookup, such as the `string-width` package, which does this for you. Use the width for padding and wrapping in CLI tools.

## 121: How should chunk size be defined for a multilingual RAG pipeline?

Define chunk size in tokens for the embedding model, not in characters, because the same character count can hold very different amounts of text in different languages. Measure the token count per language on a sample, and set limits per locale or use a token-based splitter. Check the chunk boundaries for each script.

## 122: What is the hubness problem in cross-lingual search?

Some vectors become close to many queries, often because of the language or the style of the text. In a mixed index, this can push results from one language above more relevant ones in another. Reduce it with per-language score normalization, a reranker that is tested per language, or balanced sampling in evals.

## 123: How do you rerank results in several languages?

Use a multilingual reranker that scores the query and each candidate together. Check its scores by language, because some rerankers score one language higher. Apply the reranker after retrieval, and keep the candidate list large enough that a good result in a weaker language is not dropped before reranking.

## 124: How should you handle a translated corpus that falls out of date?

Store the source text and a version for each translation. When the source changes, mark the translations as stale, re-translate them in a queue, and serve the old version until the new one is ready. Track the share of stale content per language, so you can see which markets lag behind.

## 125: How do you design a translation review workflow for an LLM product?

Use LLM output as a first draft, then route samples or flagged items to native reviewers. Give reviewers a glossary and the source text, and record their edits. Feed the edits back into the glossary and the prompt, and measure how much review effort drops over time.

## 126: How do you deal with idioms and culture-specific content in generated replies?

Models may translate idioms word for word, which sounds odd or wrong. Tell the model to use a natural equivalent, and give a few examples in the prompt for the target language. For content with cultural meaning, such as holidays or legal terms, add reference text or a local glossary.

## 127: How do you keep an LLM's tone consistent across languages?

Write a tone guide with examples for each language, such as formal or casual register, sentence length and use of emoji. Include the guide in the prompt for the target locale, and score tone with a judge rubric in each language. Brand voice often needs a native writer to check the examples.

## 128: How would you fine-tune a model for one additional language?

Collect high-quality native data for the language, mix it with data for the existing languages, and keep a share of the original data to limit forgetting. Start with a small learning rate and an evaluation set that covers both the new and old languages. Check the tokenizer fit before training, because a poor fit makes the model slower and more expensive.

## 129: What is catastrophic forgetting in a multilingual fine-tune?

Catastrophic forgetting is when training on new data makes the model lose skills it had before. In a multilingual fine-tune, the model can get worse in the languages that were not in the new data. Protect against it with mixed data, regular evals on all languages, and an early stop when an old language drops.

## 130: How do you use language-specific routing for model fallback?

Set a fallback model for each language, chosen by eval results, not by price alone. When the primary model fails or times out, call the fallback that is tested for that language. Log the fallback use per locale, and alert when a language depends on the fallback for a large share of traffic.

## 131: How do you design the data model for multilingual content?

Use one row per content item and language, with a shared ID, a locale column and a status field. Or store each translation as a separate record linked to the source. Index the locale and status columns, and avoid storing many languages in one JSON blob, because queries and updates become hard.

## 132: What is the best way to store translations in a document database?

Store the source text with a `locale` key and use a map of translations keyed by BCP 47 tags. Add a fallback field and a version for each translation. Index the fields you query for stale or missing translations. Keep the schema documented, so that each new language follows the same pattern.

## 133: How do you prevent duplicate translations from concurrent requests?

Use a unique key on the source ID, locale and source version, and an upsert with a conflict rule. Put a lock or a queue around the translation job for the same key. This avoids double charges and last-write-wins bugs when two users ask for the same content at once.

## 134: How do you measure the business impact of language support?

Track conversion, retention and support ticket rate by locale. Compare the same metrics before and after launch, and against a control group where possible. Add quality metrics too, such as thumbs-down rate per language, because low quality can cancel the gain from more users.

## 135: How do you handle time zones and calendars across cultures?

Some locales use non-Gregorian calendars, such as the Japanese era calendar or the Thai Buddhist calendar. Use `Intl.DateTimeFormat` with the `calendar` option, and store times in UTC with the user's time zone. Test month names, week start days and holidays for each market.

```js
const fmt = new Intl.DateTimeFormat("th-TH", {
  dateStyle: "long",
  calendar: "buddhist",
  timeZone: "Asia/Bangkok",
});
console.log(fmt.format(new Date("2026-12-09T00:00:00Z")));
// 9 ธันวาคม 2569 (the year is the Buddhist era year 2026 + 543)
```

## 136: How do you choose between a multilingual embedding model and a language-specific one?

A language-specific model can be stronger for one language, but you then need one index and one model per language, and cross-lingual search becomes harder. A multilingual model is simpler to run and works across languages with one index. Test both on your own queries, and pick the simpler one unless the gap is large for a key market.

## 137: How do you test cross-lingual retrieval?

Create query and document pairs where the query and the answer are in different languages, and measure recall at k. Include pairs for every direction you support, such as Spanish to English and English to Spanish, because the results can be asymmetric. Track the gap compared with same-language retrieval.

## 138: How does caching interact with translation and retrieval?

A cache of translations can hide model updates, so include the model version in the key. A cache of retrieval results can go stale when the index changes, so include the index version. Measure hit rate and error rate per language, and check that the cache does not serve a reply in the wrong language.

## 139: How do you estimate the cost of a launch in ten new languages?

Measure the tokens per request for each language on a sample of real traffic, then multiply by the expected volume. Add translation costs for the UI strings, review costs for native speakers and eval costs for each model change. Include a buffer for the languages with the highest token ratio.

## 140: What are the main trade-offs of using one prompt for all languages?

A single prompt is easier to maintain and version, but it can give worse results in the languages where it does not fit the style or examples. Per-language prompts are more work, yet they can match local norms. A common approach is one shared core prompt with small per-language blocks, tested separately.

## 141: How do you handle user-generated content that mixes scripts and emoji?

Do not assume one script per message. Store the text as NFC, segment it with `Intl.Segmenter` for display and limits, and keep emoji as their own grapheme clusters. For search, index the normalized text and the original. Test with long mixed-script messages, because truncation and width bugs often show up there.

## 142: How do you design the chunking strategy for a document with several languages?

Detect the language at the section level, not only the document level, because a manual can include a translated appendix. Use the section language to choose the segmenter and the token budget. Keep the language in each chunk's metadata, so queries can filter or boost by language.

## 143: What is the role of BLEU and chrF in an LLM app?

BLEU and chrF measure how close a translation is to a reference, which is useful for regression checks on a translation service. They do not measure whether an answer is helpful, correct or in the right tone. Use them as one signal, and combine them with human or judge scores for user-facing quality.

## 144: How do you handle a user who switches language in the middle of a conversation?

Detect the language of each message, then decide whether to switch the reply language. Ask the user if the switch is ambiguous, such as a single English word in a Spanish chat. Keep a conversation-level setting for the reply language, and let the user change it explicitly.

## 145: How do you keep conversation history readable across languages?

Store each message with its language code and original text, and avoid translating history on each request, because it adds cost and drift. Pass the history as is, and tell the model the reply language. When you summarize older turns, summarize in the reply language, and check that important names are kept.

## 146: What are the privacy concerns for multilingual logs?

Logs in some languages can reveal the user's location, religion or ethnicity through script, names or content. Apply the same data rules to all languages, and do not treat non-English content as less sensitive. Keep detected-language metadata only when it helps the product, and document the retention period.

## 147: How do you write an incident runbook for a language-specific outage?

Name the language, the route, the model and the index that are affected. Add checks for the fallback path, the cache state and the per-language error rate. Include a way to turn off the affected route and show a message in the user's language. Review the runbook with a native speaker on the team.

## 148: How would you plan the launch of a new locale in a regulated market?

Review the legal text, consent flows and content rules for that market with local counsel. Translate and review the required notices, and test the moderation filters in the local language. Start with a limited release, monitor quality and complaints per locale, and expand when the data supports it.

## 149: How would you explain to a product manager why a language is slower and more expensive?

Show the token count for the same message in each language, then show the cost and latency per request. Explain that the tokenizer and the training data drive the gap, and that prices and limits follow tokens. Offer options such as a shorter reply setting, a different model for that language or a price tier, and let the manager pick the trade-off.

## 150: How do you decide which languages to support first?

Rank languages by user count, revenue, support cost and quality. Measure the model quality and cost in each candidate language on your own eval set before you commit. Launch with a small set that you can test and support well, add a clear fallback for the rest, and review the list every quarter, since model quality changes over time.
