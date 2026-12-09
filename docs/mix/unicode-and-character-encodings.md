# Unicode and Character Encodings Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about text encoding and Unicode: 50 easy, 50 moderate and 50 advanced. The examples use JavaScript and Node.js (version 22 or newer). The answers describe the current Unicode standard (version 16 and later) and the Encoding Standard used by browsers and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is ASCII?](#1-what-is-ascii)
- [2: What is a code point?](#2-what-is-a-code-point)
- [3: What is the difference between Unicode and UTF-8?](#3-what-is-the-difference-between-unicode-and-utf-8)
- [4: What is an encoding?](#4-what-is-an-encoding)
- [5: What is UTF-8?](#5-what-is-utf-8)
- [6: Why is UTF-8 backward compatible with ASCII?](#6-why-is-utf-8-backward-compatible-with-ascii)
- [7: What is UTF-16?](#7-what-is-utf-16)
- [8: What is UTF-32?](#8-what-is-utf-32)
- [9: What is a byte order mark (BOM)?](#9-what-is-a-byte-order-mark-bom)
- [10: What is a surrogate pair?](#10-what-is-a-surrogate-pair)
- [11: What is the length of the emoji "😀" in JavaScript?](#11-what-is-the-length-of-the-emoji--in-javascript)
- [12: What does String.prototype.codePointAt do?](#12-what-does-stringprototypecodepointat-do)
- [13: What is String.fromCodePoint?](#13-what-is-stringfromcodepoint)
- [14: How do you loop over the characters of a string correctly?](#14-how-do-you-loop-over-the-characters-of-a-string-correctly)
- [15: What is a grapheme cluster?](#15-what-is-a-grapheme-cluster)
- [16: How do you count user-visible characters in JavaScript?](#16-how-do-you-count-user-visible-characters-in-javascript)
- [17: What is a combining character?](#17-what-is-a-combining-character)
- [18: What is Unicode normalization?](#18-what-is-unicode-normalization)
- [19: What is the difference between NFC and NFD?](#19-what-is-the-difference-between-nfc-and-nfd)
- [20: Why do two strings that look the same sometimes not match in a comparison?](#20-why-do-two-strings-that-look-the-same-sometimes-not-match-in-a-comparison)
- [21: What is the ASCII range of printable characters?](#21-what-is-the-ascii-range-of-printable-characters)
- [22: What is UTF-8 used for in HTML pages?](#22-what-is-utf-8-used-for-in-html-pages)
- [23: What is a replacement character?](#23-what-is-a-replacement-character)
- [24: How do you check whether a string has a lone surrogate?](#24-how-do-you-check-whether-a-string-has-a-lone-surrogate)
- [25: What does the TextEncoder class do?](#25-what-does-the-textencoder-class-do)
- [26: What does the TextDecoder class do?](#26-what-does-the-textdecoder-class-do)
- [27: What happens when TextDecoder gets invalid UTF-8 bytes?](#27-what-happens-when-textdecoder-gets-invalid-utf-8-bytes)
- [28: How do you read a file as text in Node.js with a specific encoding?](#28-how-do-you-read-a-file-as-text-in-nodejs-with-a-specific-encoding)
- [29: What is a Buffer in Node.js?](#29-what-is-a-buffer-in-nodejs)
- [30: How do you turn a string into a Buffer and back in Node.js?](#30-how-do-you-turn-a-string-into-a-buffer-and-back-in-nodejs)
- [31: What is Base64 and how is it related to text encoding?](#31-what-is-base64-and-how-is-it-related-to-text-encoding)
- [32: What does Buffer.byteLength return?](#32-what-does-bufferbytelength-return)
- [33: What is the difference between "utf8" and "utf-8" in Node.js?](#33-what-is-the-difference-between-utf8-and-utf-8-in-nodejs)
- [34: What is the hex encoding of a Buffer?](#34-what-is-the-hex-encoding-of-a-buffer)
- [35: What does the "latin1" encoding do in Node.js?](#35-what-does-the-latin1-encoding-do-in-nodejs)
- [36: What does the "binary" encoding mean in Node.js?](#36-what-does-the-binary-encoding-mean-in-nodejs)
- [37: What is the emoji skin tone modifier?](#37-what-is-the-emoji-skin-tone-modifier)
- [38: Why does the string length of a flag emoji equal 4?](#38-why-does-the-string-length-of-a-flag-emoji-equal-4)
- [39: What is a zero width joiner?](#39-what-is-a-zero-width-joiner)
- [40: What is the difference between code units and code points?](#40-what-is-the-difference-between-code-units-and-code-points)
- [41: What does toUpperCase do with the German letter ß?](#41-what-does-touppercase-do-with-the-german-letter-ß)
- [42: What does toLowerCase do with the Turkish dotted capital I?](#42-what-does-tolowercase-do-with-the-turkish-dotted-capital-i)
- [43: What is a Unicode block or script?](#43-what-is-a-unicode-block-or-script)
- [44: How do you match all letters in any language in a regular expression?](#44-how-do-you-match-all-letters-in-any-language-in-a-regular-expression)
- [45: What does the dot in a regular expression match with the u flag?](#45-what-does-the-dot-in-a-regular-expression-match-with-the-u-flag)
- [46: What is the sort order problem with JavaScript default sort?](#46-what-is-the-sort-order-problem-with-javascript-default-sort)
- [47: What is a locale in the context of text?](#47-what-is-a-locale-in-the-context-of-text)
- [48: What is the Byte Order Mark problem when reading UTF-16 text?](#48-what-is-the-byte-order-mark-problem-when-reading-utf-16-text)
- [49: What does a Unicode escape like é mean in JavaScript?](#49-what-does-a-unicode-escape-like-é-mean-in-javascript)
- [50: What is the difference between a character and a byte?](#50-what-is-the-difference-between-a-character-and-a-byte)

### Moderate Questions (51-100)

- [51: How do you convert a Latin-1 file to UTF-8 in Node.js?](#51-how-do-you-convert-a-latin-1-file-to-utf-8-in-nodejs)
- [52: How do you find and remove a UTF-8 BOM?](#52-how-do-you-find-and-remove-a-utf-8-bom)
- [53: How do you read a UTF-16 file in Node.js?](#53-how-do-you-read-a-utf-16-file-in-nodejs)
- [54: What does the stream option of TextDecoder do?](#54-what-does-the-stream-option-of-textdecoder-do)
- [55: How does StringDecoder help with split characters?](#55-how-does-stringdecoder-help-with-split-characters)
- [56: What is mojibake and how do you debug it?](#56-what-is-mojibake-and-how-do-you-debug-it)
- [57: How does the charset in Content-Type affect text on the web?](#57-how-does-the-charset-in-content-type-affect-text-on-the-web)
- [58: Why is Content-Length different from the string length?](#58-why-is-content-length-different-from-the-string-length)
- [59: How do you truncate a string to N bytes without breaking a character?](#59-how-do-you-truncate-a-string-to-n-bytes-without-breaking-a-character)
- [60: How do you truncate text to N characters without splitting an emoji or accent?](#60-how-do-you-truncate-text-to-n-characters-without-splitting-an-emoji-or-accent)
- [61: How do you build a URL slug from text with accents?](#61-how-do-you-build-a-url-slug-from-text-with-accents)
- [62: How do you compare strings without caring about case or accents?](#62-how-do-you-compare-strings-without-caring-about-case-or-accents)
- [63: How do you sort file names with numbers in them?](#63-how-do-you-sort-file-names-with-numbers-in-them)
- [64: How do you check that a Buffer contains valid UTF-8?](#64-how-do-you-check-that-a-buffer-contains-valid-utf-8)
- [65: What does encodeURIComponent do with non-ASCII text?](#65-what-does-encodeuricomponent-do-with-non-ascii-text)
- [66: What is TextEncoder.encodeInto used for?](#66-what-is-textencoderencodeinto-used-for)
- [67: Why does Unicode normalization matter for database unique keys?](#67-why-does-unicode-normalization-matter-for-database-unique-keys)
- [68: Does a case-insensitive regex work with accented letters?](#68-does-a-case-insensitive-regex-work-with-accented-letters)
- [69: How do you count words in text with Intl.Segmenter?](#69-how-do-you-count-words-in-text-with-intlsegmenter)
- [70: What does sentence granularity give you, and what are its limits?](#70-what-does-sentence-granularity-give-you-and-what-are-its-limits)
- [71: How do you match emoji in a regular expression?](#71-how-do-you-match-emoji-in-a-regular-expression)
- [72: How do you remove accents from text?](#72-how-do-you-remove-accents-from-text)
- [73: What are homoglyphs and why do they matter?](#73-what-are-homoglyphs-and-why-do-they-matter)
- [74: How do you detect a string that mixes scripts?](#74-how-do-you-detect-a-string-that-mixes-scripts)
- [75: How do internationalized domain names work?](#75-how-do-internationalized-domain-names-work)
- [76: How do you prevent confusing characters in usernames?](#76-how-do-you-prevent-confusing-characters-in-usernames)
- [77: Why does MySQL need utf8mb4 for emoji?](#77-why-does-mysql-need-utf8mb4-for-emoji)
- [78: What is a database collation?](#78-what-is-a-database-collation)
- [79: How do you set the encoding of a PostgreSQL database?](#79-how-do-you-set-the-encoding-of-a-postgresql-database)
- [80: Why does ORDER BY give different results in different databases?](#80-why-does-order-by-give-different-results-in-different-databases)
- [81: What problems can JSON cause with Unicode?](#81-what-problems-can-json-cause-with-unicode)
- [82: How do you read a CSV file that is not UTF-8?](#82-how-do-you-read-a-csv-file-that-is-not-utf-8)
- [83: How do you guess the encoding of an unknown file?](#83-how-do-you-guess-the-encoding-of-an-unknown-file)
- [84: What does the sensitivity option in Intl.Collator control?](#84-what-does-the-sensitivity-option-in-intlcollator-control)
- [85: How do you display text with wide characters in a terminal?](#85-how-do-you-display-text-with-wide-characters-in-a-terminal)
- [86: How do you print Unicode text correctly in Node.js?](#86-how-do-you-print-unicode-text-correctly-in-nodejs)
- [87: What are zero width characters and why do they matter?](#87-what-are-zero-width-characters-and-why-do-they-matter)
- [88: How do bidirectional (bidi) characters create security problems?](#88-how-do-bidirectional-bidi-characters-create-security-problems)
- [89: How do you handle right to left text in HTML?](#89-how-do-you-handle-right-to-left-text-in-html)
- [90: What is the difference between a string and what the user sees?](#90-what-is-the-difference-between-a-string-and-what-the-user-sees)
- [91: How do you safely store user text in a database?](#91-how-do-you-safely-store-user-text-in-a-database)
- [92: How do you reverse a string that has emoji or accents?](#92-how-do-you-reverse-a-string-that-has-emoji-or-accents)
- [93: How do you handle legacy data that mixes UTF-8 and Windows-1252?](#93-how-do-you-handle-legacy-data-that-mixes-utf-8-and-windows-1252)
- [94: How does JSON.stringify handle surrogate pairs?](#94-how-does-jsonstringify-handle-surrogate-pairs)
- [95: Why does a hash of a string depend on normalization?](#95-why-does-a-hash-of-a-string-depend-on-normalization)
- [96: Where should normalization happen in a web app?](#96-where-should-normalization-happen-in-a-web-app)
- [97: How does collation affect sorting in a UI?](#97-how-does-collation-affect-sorting-in-a-ui)
- [98: What is a grapheme-aware maximum length check for a form field?](#98-what-is-a-grapheme-aware-maximum-length-check-for-a-form-field)
- [99: How do you test code that handles Unicode?](#99-how-do-you-test-code-that-handles-unicode)
- [100: What is the most common cause of Unicode bugs in web apps?](#100-what-is-the-most-common-cause-of-unicode-bugs-in-web-apps)

### Advanced Questions (101-150)

- [101: How does V8 store strings in memory?](#101-how-does-v8-store-strings-in-memory)
- [102: What is a cons string and why does it matter?](#102-what-is-a-cons-string-and-why-does-it-matter)
- [103: How much memory does a string with emoji use in JavaScript?](#103-how-much-memory-does-a-string-with-emoji-use-in-javascript)
- [104: Why does Buffer.from not throw on invalid UTF-8 or lone surrogates?](#104-why-does-bufferfrom-not-throw-on-invalid-utf-8-or-lone-surrogates)
- [105: How does the Unicode grapheme cluster algorithm work?](#105-how-does-the-unicode-grapheme-cluster-algorithm-work)
- [106: What is canonical equivalence?](#106-what-is-canonical-equivalence)
- [107: What does NFKC lose, and why should you not store NFKC text?](#107-what-does-nfkc-lose-and-why-should-you-not-store-nfkc-text)
- [108: How does Hangul handle normalization?](#108-how-does-hangul-handle-normalization)
- [109: Why does Buffer latin1 give different results from TextDecoder latin1?](#109-why-does-buffer-latin1-give-different-results-from-textdecoder-latin1)
- [110: Why does TextDecoder("ascii") use windows-1252?](#110-why-does-textdecoderascii-use-windows-1252)
- [111: What is the WHATWG Encoding Standard?](#111-what-is-the-whatwg-encoding-standard)
- [112: How does UTS 39 help with identifier security?](#112-how-does-uts-39-help-with-identifier-security)
- [113: What is Trojan Source?](#113-what-is-trojan-source)
- [114: What does the v flag add to JavaScript regular expressions?](#114-what-does-the-v-flag-add-to-javascript-regular-expressions)
- [115: How do you match only the emoji that real users see?](#115-how-do-you-match-only-the-emoji-that-real-users-see)
- [116: Why does the u flag reject some escapes?](#116-why-does-the-u-flag-reject-some-escapes)
- [117: How does the Unicode Collation Algorithm order text?](#117-how-does-the-unicode-collation-algorithm-order-text)
- [118: Why do sort orders change between Node.js versions?](#118-why-do-sort-orders-change-between-nodejs-versions)
- [119: What is the default collation in MySQL 8?](#119-what-is-the-default-collation-in-mysql-8)
- [120: How do collations affect unique indexes?](#120-how-do-collations-affect-unique-indexes)
- [121: How do you make a case-insensitive unique field in PostgreSQL?](#121-how-do-you-make-a-case-insensitive-unique-field-in-postgresql)
- [122: How do macOS file names cause sync problems?](#122-how-do-macos-file-names-cause-sync-problems)
- [123: Why can Linux and Windows file names differ for the same text?](#123-why-can-linux-and-windows-file-names-differ-for-the-same-text)
- [124: How does Git handle NFD file names from macOS?](#124-how-does-git-handle-nfd-file-names-from-macos)
- [125: How do you design an encoding strategy for a multi-service system?](#125-how-do-you-design-an-encoding-strategy-for-a-multi-service-system)
- [126: How often should you create an Intl.Segmenter?](#126-how-often-should-you-create-an-intlsegmenter)
- [127: How do you add a fast ASCII path to text processing?](#127-how-do-you-add-a-fast-ascii-path-to-text-processing)
- [128: How does an HTML parser pick the encoding of a page?](#128-how-does-an-html-parser-pick-the-encoding-of-a-page)
- [129: What happens when a UTF-16 buffer has an odd number of bytes?](#129-what-happens-when-a-utf-16-buffer-has-an-odd-number-of-bytes)
- [130: Why is it dangerous to use latin1 to encode text?](#130-why-is-it-dangerous-to-use-latin1-to-encode-text)
- [131: What do you do with characters that a target encoding cannot represent?](#131-what-do-you-do-with-characters-that-a-target-encoding-cannot-represent)
- [132: How should a password field handle Unicode?](#132-how-should-a-password-field-handle-unicode)
- [133: How can Unicode be used for path traversal?](#133-how-can-unicode-be-used-for-path-traversal)
- [134: Why does PostgreSQL reject some strings that are valid in JavaScript?](#134-why-does-postgresql-reject-some-strings-that-are-valid-in-javascript)
- [135: Why can a NUL character in a string break C based code?](#135-why-can-a-nul-character-in-a-string-break-c-based-code)
- [136: Does Intl.Segmenter support line breaking?](#136-does-intlsegmenter-support-line-breaking)
- [137: Why does LIKE search ignore accents in one database and not another?](#137-why-does-like-search-ignore-accents-in-one-database-and-not-another)
- [138: How does full text search handle accents and stemming?](#138-how-does-full-text-search-handle-accents-and-stemming)
- [139: How do you prevent log injection with Unicode?](#139-how-do-you-prevent-log-injection-with-unicode)
- [140: What are Unicode tag characters and why are they a risk?](#140-what-are-unicode-tag-characters-and-why-are-they-a-risk)
- [141: What does the variation selector do in emoji?](#141-what-does-the-variation-selector-do-in-emoji)
- [142: How does VARCHAR length work in each database?](#142-how-does-varchar-length-work-in-each-database)
- [143: How do you move the caret over emoji in a text editor?](#143-how-do-you-move-the-caret-over-emoji-in-a-text-editor)
- [144: Why are locale-dependent case conversions risky for identifiers?](#144-why-are-locale-dependent-case-conversions-risky-for-identifiers)
- [145: How do Unicode and ICU updates affect your app?](#145-how-do-unicode-and-icu-updates-affect-your-app)
- [146: Scenario: a partner's CSV shows garbled names for some rows only](#146-scenario-a-partners-csv-shows-garbled-names-for-some-rows-only)
- [147: Scenario: searching for "cafe" does not find "café"](#147-scenario-searching-for-cafe-does-not-find-café)
- [148: Scenario: design a username system that blocks lookalike accounts](#148-scenario-design-a-username-system-that-blocks-lookalike-accounts)
- [149: Scenario: a file download with a non-ASCII name fails](#149-scenario-a-file-download-with-a-non-ascii-name-fails)
- [150: Scenario: Turkish users report wrong search results and sort order](#150-scenario-turkish-users-report-wrong-search-results-and-sort-order)

---

# Easy Questions (1-50)

## 1: What is ASCII?

ASCII is a character set from the 1960s that assigns numbers from 0 to 127 to English letters, digits, punctuation and control characters. Each character fits in 7 bits. It has no accented letters and no characters from other languages, which is why other encodings were created.

## 2: What is a code point?

A code point is the number that Unicode gives to one character. It is written in the form U+0041 for the letter A. Unicode has room for over 1.1 million code points, and about 150,000 of them are assigned to characters today.

## 3: What is the difference between Unicode and UTF-8?

Unicode is the big list of characters and their code points. UTF-8 is one way to store those code points as bytes. UTF-16 and UTF-32 are other ways to store the same code points. Unicode is the what, and UTF-8 is the how.

## 4: What is an encoding?

An encoding is a set of rules that turns characters into bytes and back again. A file, a network packet or a database field stores bytes, so the program needs to know the encoding to read the text correctly.

## 5: What is UTF-8?

UTF-8 is a variable width encoding for Unicode. It uses 1 to 4 bytes per code point. ASCII characters use 1 byte, most European letters use 2 bytes, most Asian characters use 3 bytes, and emoji and rare symbols use 4 bytes. It is the most common encoding on the web and in files.

## 6: Why is UTF-8 backward compatible with ASCII?

Every ASCII character from 0 to 127 is stored as the same single byte in UTF-8. A byte below 128 always means the ASCII character. So an ASCII file is also a valid UTF-8 file without any change.

## 7: What is UTF-16?

UTF-16 stores code points as 16-bit units. Most common characters take 2 bytes. Characters above U+FFFF take 4 bytes, using two 16-bit units called a surrogate pair. JavaScript strings use UTF-16 internally.

## 8: What is UTF-32?

UTF-32 stores every code point as a fixed 4-byte value. It is simple because each character has the same size, but it uses much more memory than UTF-8 for typical text. It is rarely used for storage or the web.

## 9: What is a byte order mark (BOM)?

A BOM is a special character, U+FEFF, placed at the start of a file to show the byte order and encoding. In UTF-8 it is the three bytes EF BB BF. It is optional and not needed in UTF-8. Some tools add it, and it can break scripts or parsers that do not expect it.

## 10: What is a surrogate pair?

A surrogate pair is two 16-bit code units in UTF-16 that together stand for one code point above U+FFFF. The first unit is in the range D800 to DBFF, and the second is in the range DC00 to DFFF. For example, the emoji U+1F600 is stored as the pair D83D DE00.

## 11: What is the length of the emoji "😀" in JavaScript?

The length is 2, not 1. JavaScript counts UTF-16 code units, and this emoji needs a surrogate pair. You can check it with `"😀".length`, which returns 2. Use `[..."😀"].length` to count code points, which returns 1.

```js
console.log("😀".length); // 2
console.log([..."😀"].length); // 1
console.log("😀".codePointAt(0).toString(16)); // 1f600
```

## 12: What does String.prototype.codePointAt do?

It returns the full code point at a given index. If the index points to the start of a surrogate pair, it returns the whole code point. Use `charCodeAt` if you want the single 16-bit code unit.

```js
const s = "a😀";
console.log(s.codePointAt(1)); // 128512
console.log(s.charCodeAt(1)); // 55357 (the high surrogate)
```

## 13: What is String.fromCodePoint?

It creates a string from a code point value. It works for any code point, including those above U+FFFF. Its counterpart `String.fromCharCode` only works with 16-bit code units.

```js
console.log(String.fromCodePoint(0x1f600)); // 😀
console.log(String.fromCharCode(0x1f600)); // a character with a truncated value, not the emoji
```

## 14: How do you loop over the characters of a string correctly?

Use `for...of` or the spread syntax. Both iterate by code point, so surrogate pairs stay together. A plain `for` loop with an index goes by code unit and can split an emoji in half.

```js
for (const ch of "a😀") {
  console.log(ch);
}
// a
// 😀
```

## 15: What is a grapheme cluster?

A grapheme cluster is what a user sees as one character on screen. It can be made of several code points. For example, the letter e followed by a combining accent is one grapheme but two code points. A family emoji is one grapheme made of several code points joined by zero width joiners.

## 16: How do you count user-visible characters in JavaScript?

Use `Intl.Segmenter` with the grapheme granularity. It splits the string the way users see it. Counting the segments gives the number of visible characters.

```js
const seg = new Intl.Segmenter("en", { granularity: "grapheme" });
const count = [...seg.segment("👨‍👩‍👧")].length;
console.log(count); // 1
console.log([..."👨‍👩‍👧"].length); // 5
```

## 17: What is a combining character?

A combining character is a code point that adds a mark to the character before it, such as an accent or a dot. The mark does not stand alone. For example, U+0301 is the combining acute accent. The text e followed by U+0301 shows as é.

## 18: What is Unicode normalization?

Normalization converts text to one standard form, so that the same visible text always has the same code points. The four forms are NFC, NFD, NFKC and NFKD. Without normalization, two strings that look the same can compare as not equal.

## 19: What is the difference between NFC and NFD?

NFC composes characters, so é is stored as the single code point U+00E9. NFD decomposes them, so é is stored as e plus U+0301. Most text on the web is NFC. NFD is useful when you need to remove accents, because you can then delete the combining marks.

```js
const composed = "é";
const decomposed = "é";
console.log(composed === decomposed); // false
console.log(composed.normalize("NFD") === decomposed); // true
console.log(decomposed.length); // 2
console.log(decomposed.normalize("NFC").length); // 1
```

## 20: Why do two strings that look the same sometimes not match in a comparison?

They may use different code points for the same visible text, for example a precomposed é and an e with a combining accent. The fix is to normalize both strings to the same form, usually NFC, before comparing them.

## 21: What is the ASCII range of printable characters?

The printable ASCII characters go from code 32 (space) to code 126 (the tilde). Codes 0 to 31 and code 127 are control characters, such as newline (10), carriage return (13) and tab (9).

## 22: What is UTF-8 used for in HTML pages?

The page should declare its encoding with `<meta charset="utf-8">` near the top of the head. The server should also send `Content-Type: text/html; charset=utf-8`. Without this, browsers may guess the wrong encoding and show garbled text.

## 23: What is a replacement character?

The replacement character U+FFFD (�) is shown when a decoder finds bytes that are not valid in the encoding. It keeps the text readable but hides the original bytes. Seeing many � characters in a page usually means the encoding was set wrong or the data was damaged.

## 24: How do you check whether a string has a lone surrogate?

Use `String.prototype.isWellFormed()`, which is available in modern engines (ES2024). It returns false when the string has a lone high or low surrogate. Use `toWellFormed()` to replace those with U+FFFD.

```js
console.log("ok 😀".isWellFormed()); // true
console.log("bad \uD83D".isWellFormed()); // false
console.log("bad \uD83D".toWellFormed()); // "bad �"
```

## 25: What does the TextEncoder class do?

`TextEncoder` converts a JavaScript string to UTF-8 bytes. It always uses UTF-8 and cannot be set to another encoding. It is available in browsers and in Node.js as a global.

```js
const bytes = new TextEncoder().encode("é€😀");
console.log(bytes); // Uint8Array(9) [195, 169, 226, 130, 172, 240, 159, 152, 128]
console.log(bytes.length); // 9
```

## 26: What does the TextDecoder class do?

`TextDecoder` converts bytes to a JavaScript string in a given encoding. The default is UTF-8. It supports many encodings, such as windows-1252 and UTF-16LE, as long as the runtime has them.

```js
const decoder = new TextDecoder("utf-8");
console.log(decoder.decode(new Uint8Array([104, 105]))); // hi
```

## 27: What happens when TextDecoder gets invalid UTF-8 bytes?

By default it replaces each invalid sequence with U+FFFD and continues. If you pass `{ fatal: true }`, it throws a TypeError instead. Use the fatal option when you want to reject bad input rather than hide it.

```js
const bad = new Uint8Array([0xc3, 0x28]);
console.log(new TextDecoder().decode(bad)); // "�("
try {
  new TextDecoder("utf-8", { fatal: true }).decode(bad);
} catch (err) {
  console.log(err.name); // TypeError
}
```

## 28: How do you read a file as text in Node.js with a specific encoding?

Pass the encoding name as the second argument to `fs.readFile` or `fs.readFileSync`. If you omit it, you get a Buffer. Node.js supports `utf8`, `utf16le`, `latin1`, `ascii`, `base64` and `hex`.

```js
import { readFileSync } from "node:fs";

const text = readFileSync("notes.txt", "utf8");
console.log(text);
```

## 29: What is a Buffer in Node.js?

A Buffer is a fixed size chunk of raw bytes. It is how Node.js handles binary data, such as file contents, network packets and encoded strings. You can turn a Buffer into a string with `toString(encoding)` and turn a string into a Buffer with `Buffer.from(string, encoding)`.

## 30: How do you turn a string into a Buffer and back in Node.js?

Use `Buffer.from(text, "utf8")` to encode and `buf.toString("utf8")` to decode. The same pattern works for other encodings, as long as you use the same name on both sides.

```js
const buf = Buffer.from("héllo", "utf8");
console.log(buf); // <Buffer 68 c3 a9 6c 6c 6f>
console.log(buf.toString("utf8")); // héllo
```

## 31: What is Base64 and how is it related to text encoding?

Base64 is not a character set. It turns any bytes into a string of 64 safe ASCII characters. You first encode text as bytes (usually UTF-8) and then encode those bytes as Base64. Base64 makes the output about 33% bigger than the input.

```js
const b64 = Buffer.from("héllo").toString("base64");
console.log(b64); // aMOpbGxv
console.log(Buffer.from(b64, "base64").toString("utf8")); // héllo
```

## 32: What does Buffer.byteLength return?

It returns the number of bytes a string takes in a given encoding. It is different from `string.length`, which counts UTF-16 code units. Use `Buffer.byteLength` when you need the size on disk or on the wire.

```js
console.log("😀".length); // 2
console.log(Buffer.byteLength("😀")); // 4
console.log(Buffer.byteLength("é")); // 2
```

## 33: What is the difference between "utf8" and "utf-8" in Node.js?

Both names work in Node.js. Node.js accepts many spellings, and the names are not case sensitive. The Web Encoding Standard uses the name "utf-8" with a hyphen. Use one style across your codebase to keep it easy to read.

## 34: What is the hex encoding of a Buffer?

Hex encoding writes each byte as two hex digits. It is useful for debugging, because you can see the exact bytes.

```js
console.log(Buffer.from("é").toString("hex")); // c3a9
console.log(Buffer.from("c3a9", "hex").toString("utf8")); // é
```

## 35: What does the "latin1" encoding do in Node.js?

The `latin1` encoding maps each byte directly to the code point with the same value, from 0 to 255. It is not the same as ISO-8859-1 in every detail, but for most purposes it works like it. It is often used by mistake when UTF-8 bytes are read as text, which produces mojibake.

```js
console.log(Buffer.from("é").toString("latin1")); // Ã©
```

## 36: What does the "binary" encoding mean in Node.js?

`binary` is an alias for `latin1` in Node.js. The name is misleading, because it does not mean raw bytes. Avoid it in new code and use `latin1` or `Buffer` methods instead.

## 37: What is the emoji skin tone modifier?

A skin tone modifier is a code point in the range U+1F3FB to U+1F3FF. It follows a base emoji, such as a hand, and changes its color. For example, 👍 followed by U+1F3FD shows as a medium skin tone thumbs up. The two code points show as one emoji.

## 38: Why does the string length of a flag emoji equal 4?

A flag emoji is made of two regional indicator symbols. Each one is a code point above U+FFFF, so each one takes a surrogate pair. Two symbols make 4 code units. Users see one flag, but JavaScript counts four units.

```js
console.log("🇫🇷".length); // 4
console.log([..."🇫🇷"].length); // 2
```

## 39: What is a zero width joiner?

The zero width joiner (U+200D) is an invisible code point that joins emoji into one glyph. For example, the family emoji is a man, a woman and a girl joined with ZWJ characters. If a font or device does not know the combined emoji, it shows the parts separately.

## 40: What is the difference between code units and code points?

A code unit is a single 16-bit value in UTF-16. A code point is a full Unicode number. One code point can be one or two code units in JavaScript. Length and index in JavaScript use code units, while iteration with `for...of` uses code points.

## 41: What does toUpperCase do with the German letter ß?

It becomes "SS" (two letters). The uppercase form of ß is not a single character in the standard mapping, so the length can change. Be careful when you assume that case changes keep the length the same.

```js
console.log("straße".toUpperCase()); // STRASSE
```

## 42: What does toLowerCase do with the Turkish dotted capital I?

In the default locale, "İ" (U+0130) lowercases to "i" followed by a combining dot above, which makes two code points. For Turkish casing rules, use `toLocaleLowerCase("tr-TR")`. Locale matters for case changes.

```js
console.log("I".toLowerCase()); // i
console.log("I".toLocaleLowerCase("tr-TR")); // ı
```

## 43: What is a Unicode block or script?

A block is a range of code points with a related purpose, such as Basic Latin or Greek. A script is a writing system, such as Latin, Greek or Han. Every code point has a script property. In JavaScript regular expressions you can match a script with `\p{Script=Greek}`.

## 44: How do you match all letters in any language in a regular expression?

Use the `u` flag with `\p{L}`. The `\p{L}` class matches any Unicode letter. Without the `u` flag, the regex engine works on code units, so it fails on emoji and some letters above U+FFFF.

```js
console.log(/^\p{L}+$/u.test("Crème")); // true
console.log(/^\p{L}+$/u.test("東京")); // true
```

Without the `u` flag, `\p{L}` is not a property escape at all, so the pattern silently matches the wrong text.

## 45: What does the dot in a regular expression match with the u flag?

With the `u` flag, the dot matches a whole code point, so it can match an emoji in one step. Without the flag, the dot matches a single code unit, so an emoji takes two dots.

```js
console.log(/^.$/u.test("😀")); // true
console.log(/^.$/.test("😀")); // false
```

## 46: What is the sort order problem with JavaScript default sort?

The default `Array.prototype.sort` compares strings by UTF-16 code units. That puts uppercase letters before lowercase ones, and accented letters after z. For human-friendly order, use `Intl.Collator` with `compare`.

```js
console.log(["b", "a", "B", "á"].sort()); // [ 'B', 'a', 'b', 'á' ]
console.log(["b", "a", "B", "á"].sort(new Intl.Collator("en").compare));
// [ 'a', 'á', 'b', 'B' ]
```

## 47: What is a locale in the context of text?

A locale is a language and region code, such as en-US, de-DE or tr-TR. It changes how dates, numbers, case mapping and sorting work. Set the locale explicitly when your output depends on language rules, instead of relying on the user's machine settings.

## 48: What is the Byte Order Mark problem when reading UTF-16 text?

A UTF-16 file can start with the BOM FF FE (little endian) or FE FF (big endian). The BOM is read as the character U+FEFF. `TextDecoder` removes a leading BOM by default. If you pass `{ ignoreBOM: true }`, the BOM stays in the string, and that invisible character can break string comparisons and JSON parsing.

## 49: What does a Unicode escape like é mean in JavaScript?

It is a way to write a code unit in a string literal. `é` is the letter é. For code points above FFFF, use `\u{1F600}` with the braces, which needs the `u` flag only in regular expressions, not in string literals.

```js
console.log("é"); // é
console.log("\u{1F600}"); // 😀
```

## 50: What is the difference between a character and a byte?

A byte is 8 bits and holds a number from 0 to 255. A character is a unit of text. One character can be one, two, three or four bytes in UTF-8, and one code point can be one or two code units in UTF-16. Mixing the two up is the main source of encoding bugs.

# Moderate Questions (51-100)

## 51: How do you convert a Latin-1 file to UTF-8 in Node.js?

Read the bytes, decode them as `latin1`, and write the text back as UTF-8. Latin-1 maps every byte to one code point, so the decoding never fails. The result is the same text, now stored in UTF-8.

```js
import { readFileSync, writeFileSync } from "node:fs";

const text = readFileSync("legacy.txt").toString("latin1");
writeFileSync("converted.txt", Buffer.from(text, "utf8"));
```

Be careful: some "Latin-1" files are really Windows-1252. For those, use `TextDecoder("windows-1252")`, because the bytes 0x80 to 0x9F mean different characters in that encoding.

## 52: How do you find and remove a UTF-8 BOM?

A UTF-8 BOM is the three bytes EF BB BF at the start of the file. `TextDecoder` removes it by default, so decoding with the default settings gives you clean text. If you need the BOM for a round trip, set `ignoreBOM: true`, which keeps it.

```js
const bytes = Buffer.from([0xef, 0xbb, 0xbf, 0x7b, 0x7d]); // BOM + "{}"
console.log(new TextDecoder("utf-8").decode(bytes)); // {}
console.log(
  JSON.stringify(new TextDecoder("utf-8", { ignoreBOM: true }).decode(bytes)),
);
// "﻿{}" (the BOM is still there)
```

Check the bytes yourself if you read files with `toString()`, because `Buffer.toString("utf8")` does not remove the BOM.

## 53: How do you read a UTF-16 file in Node.js?

Use the `utf16le` encoding in `toString`, or `TextDecoder` with `utf-16le` or `utf-16be`. UTF-16 files often start with a BOM, so check the first two bytes first. If they are FF FE, the file is little endian. If they are FE FF, it is big endian.

```js
import { readFileSync } from "node:fs";

const buf = readFileSync("report.txt");
const text = buf.toString("utf16le");
console.log(text);
```

Note that Node.js `utf16le` does not handle big endian files. Use `TextDecoder("utf-16be")` for those.

## 54: What does the stream option of TextDecoder do?

When data arrives in chunks, a multi-byte character can be split between two chunks. With `{ stream: true }`, the decoder keeps the incomplete bytes and joins them with the next chunk. Without it, the split character becomes U+FFFD.

```js
const decoder = new TextDecoder();
const euro = Buffer.from("€"); // three bytes: e2 82 ac
console.log(
  JSON.stringify(decoder.decode(euro.subarray(0, 1), { stream: true })),
); // ""
console.log(decoder.decode(euro.subarray(1), { stream: true })); // €
```

Call `decode()` with no input at the end to flush any leftover bytes.

## 55: How does StringDecoder help with split characters?

`StringDecoder` from `node:string_decoder` does the same job for Buffer chunks in Node.js streams. It keeps incomplete bytes between calls to `write`. Call `end()` at the close of the stream to get any remaining output.

```js
import { StringDecoder } from "node:string_decoder";

const decoder = new StringDecoder("utf8");
const euro = Buffer.from("€");
console.log(JSON.stringify(decoder.write(euro.subarray(0, 1)))); // ""
console.log(decoder.write(euro.subarray(1))); // €
console.log(JSON.stringify(decoder.end())); // ""
```

Do not call `chunk.toString()` on each chunk in a stream, because that breaks characters that cross chunk boundaries.

## 56: What is mojibake and how do you debug it?

Mojibake is text that shows garbage characters, such as "cafÃ©" in place of "café". It happens when bytes written in one encoding are read as another. To debug it, look at the raw bytes with `hex` and try decoding them with the likely encodings.

```js
const original = "café";
const bytes = Buffer.from(original, "utf8");
console.log(bytes.toString("hex")); // 636166c3a9
console.log(bytes.toString("latin1")); // cafÃ©
console.log(Buffer.from(bytes.toString("latin1"), "latin1").toString("utf8")); // café
```

If the fix works by re-decoding the bytes, the problem is a wrong decode step. If the bytes are already garbage, the data was damaged before you got it.

## 57: How does the charset in Content-Type affect text on the web?

The `charset` parameter in the `Content-Type` header tells the browser which encoding to use for the body. For example, `text/html; charset=utf-8`. A browser uses this header before the `<meta charset>` tag, so a wrong header overrides a correct meta tag. Always send the header for text responses.

```js
import { createServer } from "node:http";

createServer((req, res) => {
  res.setHeader("Content-Type", "text/plain; charset=utf-8");
  res.end("price: €5");
}).listen(3000);
```

Without the charset, the browser might guess Windows-1252 and show the euro sign as garbage.

## 58: Why is Content-Length different from the string length?

`Content-Length` counts bytes, not characters. A string with accents or emoji has fewer characters than bytes. If you set the header with `string.length`, the response is cut off or too long. Use `Buffer.byteLength(body)` instead.

```js
const body = "price: €5";
console.log(body.length); // 9
console.log(Buffer.byteLength(body)); // 11
```

Frameworks usually compute this for you, but a hand-written header needs the byte count.

## 59: How do you truncate a string to N bytes without breaking a character?

Encode the string to UTF-8, cut the byte array, and move the cut point back while the next byte is a continuation byte. A continuation byte has the bit pattern 10xxxxxx. Then decode the result. This keeps every character whole.

```js
function truncateBytes(str, maxBytes) {
  const bytes = new TextEncoder().encode(str);
  if (bytes.length <= maxBytes) return str;
  let end = maxBytes;
  while (end > 0 && (bytes[end] & 0xc0) === 0x80) end--;
  return new TextDecoder().decode(bytes.subarray(0, end));
}

console.log(truncateBytes("héllo wörld", 8)); // héllo w
console.log(truncateBytes("é€", 4)); // é
```

## 60: How do you truncate text to N characters without splitting an emoji or accent?

Use `Intl.Segmenter` with grapheme granularity, so each segment is one user-visible character. Take the first N segments and join them. This is safer than `slice`, which works on code units.

```js
function truncateGraphemes(text, n) {
  const seg = new Intl.Segmenter("en", { granularity: "grapheme" });
  return [...seg.segment(text)]
    .slice(0, n)
    .map((s) => s.segment)
    .join("");
}

console.log(truncateGraphemes("👨‍👩‍👧 family ok", 2)); // "👨‍👩‍👧 " (family emoji and a space)
```

## 61: How do you build a URL slug from text with accents?

Normalize to NFD, remove the combining marks (`\p{M}`), lowercase the text, and replace everything that is not a letter or digit with a hyphen. Use the `u` flag so the regex works with any language.

```js
function slugify(text) {
  return text
    .normalize("NFD")
    .replace(/\p{M}/gu, "")
    .toLowerCase()
    .replace(/[^\p{L}\p{N}]+/gu, "-")
    .replace(/^-+|-+$/g, "");
}

console.log(slugify("Crème brûlée & Café!")); // creme-brulee-cafe
```

Some languages need special rules, such as German "ß" becoming "ss". The function above does not do that.

## 62: How do you compare strings without caring about case or accents?

Use `Intl.Collator` with `sensitivity: "base"`. Base sensitivity ignores both case and accents. Use `"accent"` if you want accents to count but not case.

```js
const collator = new Intl.Collator("en", { sensitivity: "base" });
console.log(collator.compare("Résumé", "resume") === 0); // true
console.log(
  new Intl.Collator("en", { sensitivity: "accent" }).compare(
    "Résumé",
    "resume",
  ) === 0,
); // false
```

Do not lowercase both sides and compare with `===` when you need accent folding. That does not remove accents.

## 63: How do you sort file names with numbers in them?

Use `Intl.Collator` with `numeric: true`. It compares digit runs as numbers, so "file2" comes before "file10". The default sort puts "file10" first because it compares characters one at a time.

```js
const collator = new Intl.Collator("en", {
  numeric: true,
  sensitivity: "base",
});
console.log(["file10.txt", "file2.txt", "File1.txt"].sort(collator.compare));
// [ 'File1.txt', 'file2.txt', 'file10.txt' ]
```

## 64: How do you check that a Buffer contains valid UTF-8?

Decode it with `TextDecoder` and `fatal: true`. If the bytes are not valid, the decoder throws a TypeError. Catching the error is the simplest check.

```js
function isValidUtf8(buf) {
  try {
    new TextDecoder("utf-8", { fatal: true }).decode(buf);
    return true;
  } catch {
    return false;
  }
}

console.log(isValidUtf8(Buffer.from("é"))); // true
console.log(isValidUtf8(Buffer.from([0xc3, 0x28]))); // false
```

## 65: What does encodeURIComponent do with non-ASCII text?

It converts the text to UTF-8 and then percent-encodes each byte. So "é" becomes `%C3%A9`, and "€" becomes `%E2%82%AC`. The server must decode the URL as UTF-8 to read the same text.

```js
console.log(encodeURIComponent("café €")); // caf%C3%A9%20%E2%82%AC
console.log(decodeURIComponent("caf%C3%A9%20%E2%82%AC")); // café €
```

Be careful with `decodeURIComponent` on user input. It throws a URIError for malformed sequences such as `%E2%82`, so wrap it in try and catch.

## 66: What is TextEncoder.encodeInto used for?

`encodeInto` writes UTF-8 bytes into a fixed size buffer and returns how many input code units were read and how many bytes were written. It never splits a character, so it stops before a character that does not fit. This is useful when you have a preallocated buffer.

```js
const target = new Uint8Array(5);
const result = new TextEncoder().encodeInto("é€a", target);
console.log(result); // { read: 2, written: 5 }
```

Here "é" takes 2 bytes and "€" takes 3 bytes, so the "a" does not fit and is not read.

## 67: Why does Unicode normalization matter for database unique keys?

Two strings with the same visible text can have different bytes. If you insert a username with NFC and another with NFD, a unique index sees two different values. Normalize user input to one form (usually NFC) before saving, and before checking uniqueness.

```js
function normalizeKey(value) {
  return value.normalize("NFC").trim().toLowerCase();
}

console.log(normalizeKey("José") === normalizeKey("José")); // true
```

Apply the same function on every write and every lookup, or the index will not help.

## 68: Does a case-insensitive regex work with accented letters?

Yes, if you use the `i` flag with the `u` flag. Without `u`, case folding works mostly for ASCII and some Latin letters. Using `iu` gives the Unicode case folding rules, which handle letters such as "ß" and "Å" more reliably.

```js
console.log(/straße/iu.test("STRAßE")); // true
console.log(/é/iu.test("É")); // true
```

## 69: How do you count words in text with Intl.Segmenter?

Use the `word` granularity and count only the segments where `isWordLike` is true. This skips spaces and punctuation. It works for languages without spaces between words, such as Japanese, when the runtime has the right dictionary.

```js
const seg = new Intl.Segmenter("en", { granularity: "word" });
const words = [...seg.segment("It's 3 o'clock, café time.")]
  .filter((s) => s.isWordLike)
  .map((s) => s.segment);

console.log(words); // [ "It's", '3', "o'clock", 'café', 'time' ]
console.log(words.length); // 5
```

## 70: What does sentence granularity give you, and what are its limits?

Sentence granularity splits text into sentences based on punctuation and locale rules. It is better than splitting on "." but it is not perfect. Abbreviations can still cause a break.

```js
const seg = new Intl.Segmenter("en", { granularity: "sentence" });
const parts = [
  ...seg.segment("Dr. Smith went home. He was tired! Was it late?"),
].map((s) => s.segment);
console.log(parts);
// [ 'Dr. ', 'Smith went home. ', 'He was tired! ', 'Was it late?' ]
```

Here the first split after "Dr." is wrong. If your text has many abbreviations, check the output on real data.

## 71: How do you match emoji in a regular expression?

Use the Unicode property `\p{Extended_Pictographic}` with the `u` flag. It matches most emoji base characters. Modifiers and joiners are separate code points, so a full emoji sequence needs more than one match.

```js
const emojiRe = /\p{Extended_Pictographic}/u;
console.log(emojiRe.test("😀")); // true
console.log(emojiRe.test("a")); // false
```

For a full emoji sequence, use `Intl.Segmenter` with grapheme granularity, and check each segment.

## 72: How do you remove accents from text?

Normalize to NFD so each accent becomes a separate combining mark. Then remove the marks with the regex `\p{M}`, or `\p{Mn}` for only nonspacing marks. Normalize back to NFC if you need composed text.

```js
const plain = "Crème brûlée".normalize("NFD").replace(/\p{Mn}/gu, "");
console.log(plain); // Creme brulee
```

This works for Latin letters. It does not map letters like "ø" or "ł" to a base letter, because those are not decomposed.

## 73: What are homoglyphs and why do they matter?

A homoglyph is a character that looks like another one. For example, the Cyrillic "а" (U+0430) looks like the Latin "a" (U+0061). Attackers use them in domain names, usernames and file names to fool people. A fake domain can look identical to a real one.

Do not trust visual checks on text from users. Check the script of the characters, and compare normalized and confusable-mapped values when security matters.

## 74: How do you detect a string that mixes scripts?

Check the script of each letter with `\p{Script=...}`. A word that uses both Latin and Cyrillic letters is a warning sign, especially in a domain name or a username. Collect the set of scripts and reject or flag strings that use more than one for a single label.

```js
const scriptOf = (ch) => {
  if (/\p{Script=Latin}/u.test(ch)) return "Latin";
  if (/\p{Script=Cyrillic}/u.test(ch)) return "Cyrillic";
  return null;
};

const word = "pаypal"; // the second letter is Cyrillic
const scripts = new Set([...word].map(scriptOf).filter(Boolean));
console.log(scripts); // Set(2) { 'Latin', 'Cyrillic' }
```

Real checks use a list of confusable characters, such as the Unicode confusables file, not just script names.

## 75: How do internationalized domain names work?

Domain names must be ASCII in DNS, so an internationalized name is converted to Punycode. The result starts with `xn--`. The URL API does this for you. Browsers show the Unicode form only when the name does not look like a spoof.

```js
import { domainToASCII } from "node:url";

console.log(domainToASCII("café.fr")); // xn--caf-dma.fr
console.log(new URL("https://café.fr/").hostname); // xn--caf-dma.fr
```

Mixed-script names are a common phishing trick, because the Punycode looks random and the Unicode form looks like a real brand.

## 76: How do you prevent confusing characters in usernames?

Normalize the input with NFKC, reject control and format characters, and enforce one script per name or a short allowed list. Compare usernames after a confusable mapping so that two names that look the same are treated as the same. Keep the original text for display.

```js
function checkUsername(name) {
  const normalized = name.normalize("NFKC");
  if (/[\p{Cc}\p{Cf}]/u.test(normalized)) return null; // control or format characters
  return normalized;
}
```

The rules depend on your product. A short allowed list of scripts is usually easier to maintain than a full confusables table.

## 77: Why does MySQL need utf8mb4 for emoji?

MySQL has a legacy charset called `utf8` that only stores up to 3 bytes per character. Emoji need 4 bytes, so they fail or get cut. Use `utf8mb4`, which supports the full Unicode range. Set it for the database, the tables, and the connection.

```sql
CREATE DATABASE app CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
```

In a Node.js app, set the charset on the connection too, for example with `charset: "utf8mb4"` in the mysql2 options.

## 78: What is a database collation?

A collation sets how text is compared and sorted in the database. It decides whether "a" equals "A", whether accents matter, and the order of letters. Two columns with the same text can sort differently if their collations are different.

```sql
SELECT name FROM users ORDER BY name COLLATE utf8mb4_0900_ai_ci;
```

Pick a collation when you create the column or database. Changing it later can affect unique indexes and sort results.

## 79: How do you set the encoding of a PostgreSQL database?

Set the encoding when you create the database, using `UTF8`. Pick a collation that matches your needs, or use the default. PostgreSQL can also use ICU collations, which follow Unicode rules for sorting.

```sql
CREATE DATABASE app
  ENCODING 'UTF8'
  LC_COLLATE 'en_US.UTF-8'
  LC_CTYPE 'en_US.UTF-8'
  TEMPLATE template0;
```

Use `template0` when you set a different collation, because the default template may use another one.

## 80: Why does ORDER BY give different results in different databases?

Each database has its own collation rules. One database might ignore case and accents, and another might sort by raw code points. A query that sorts fine in one place can sort differently in production. Test sort order against the real database, and choose a collation that matches the users' expectations.

## 81: What problems can JSON cause with Unicode?

JSON allows escapes like `é`, and RFC 8259 says text for exchange must be UTF-8. Problems come from lone surrogates, which are valid in a JavaScript string but not in well-formed Unicode text. `JSON.stringify` escapes lone surrogates, so its output stays valid.

```js
console.log(JSON.stringify("😀")); // "😀"
console.log(JSON.stringify("\uD83D")); // "\ud83d"
console.log(JSON.parse('"\\ud83d\\ude00"')); // 😀
```

When you send JSON to a system that expects valid UTF-8, check for lone surrogates first.

## 82: How do you read a CSV file that is not UTF-8?

Detect or know the encoding first, then decode the bytes with `TextDecoder` before you parse the rows. Do not use a CSV parser on raw bytes with the wrong encoding, because the separators and quotes will look wrong too.

```js
import { readFileSync } from "node:fs";

const bytes = readFileSync("export.csv");
const text = new TextDecoder("windows-1252").decode(bytes);
const rows = text.split("\n").map((line) => line.split(","));
console.log(rows[0]);
```

Use a real CSV parser for quoted fields. The split above is only for simple files.

## 83: How do you guess the encoding of an unknown file?

There is no perfect way. Try a strict UTF-8 decode first, since invalid UTF-8 is rare in real text. If it fails, try a legacy encoding like windows-1252 and check the result by eye. Libraries such as `chardet` or `jschardet` can guess, but they are not always right, especially for short text.

```js
function looksLikeUtf8(buf) {
  try {
    new TextDecoder("utf-8", { fatal: true }).decode(buf);
    return true;
  } catch {
    return false;
  }
}
```

Ask the sender for the encoding when you can. Guessing should be the last option.

## 84: What does the sensitivity option in Intl.Collator control?

It sets which differences count as equal. `base` ignores case and accents. `accent` ignores case but keeps accents. `case` ignores accents but keeps case. `variant` (the default) keeps everything.

```js
const base = new Intl.Collator("en", { sensitivity: "base" });
const accent = new Intl.Collator("en", { sensitivity: "accent" });
console.log(base.compare("a", "á")); // 0
console.log(accent.compare("a", "á")); // -1
```

Pick the level that matches the task. Search usually needs `base`, and sorting a list for display usually needs the default.

## 85: How do you display text with wide characters in a terminal?

Some characters, like Chinese, Japanese and most emoji, take two columns in a terminal. String length gives the wrong layout width. You need the East Asian Width property to compute the display width. Libraries such as `string-width` do this for you.

```js
const wide = (ch) =>
  /\p{Script=Han}|\p{Extended_Pictographic}/u.test(ch) ? 2 : 1;
const width = [..."日本😀a"].reduce((sum, ch) => sum + wide(ch), 0);
console.log(width); // 7
```

The function above is a rough check. Use a real width library for production tables.

## 86: How do you print Unicode text correctly in Node.js?

Write strings to `process.stdout` as UTF-8, which is the default for Node.js. Problems usually come from the terminal, not from Node. Check that the terminal and its font support the code points, and set the locale to a UTF-8 one (such as `en_US.UTF-8`) on Unix systems.

```js
console.log("Привет, 世界 😀");
```

If the output shows boxes or question marks, test with `hex` output to see if the bytes are right.

## 87: What are zero width characters and why do they matter?

Zero width characters such as U+200B (zero width space), U+200C, U+200D and U+FEFF take no space on screen. They can hide text in usernames, filenames or code. A string can look like "paypal" but have a hidden character and fail every match.

```js
const hidden = "pay​pal";
console.log(hidden === "paypal"); // false
console.log(hidden.replace(/[​-‍﻿]/g, "") === "paypal"); // true
```

Strip or reject these characters in inputs that are used as identifiers.

## 88: How do bidirectional (bidi) characters create security problems?

Right to left text can be mixed with left to right text in the same line. Attackers use bidi control characters, such as U+202E (right to left override), to make a file name look like a different extension. A file named `invoice‮fdp.exe` can display as `invoiceexe.pdf`.

Strip bidi controls from file names and identifiers. For display of user text in an RTL language, use the proper `dir` attribute in HTML rather than control characters.

## 89: How do you handle right to left text in HTML?

Set the `dir` attribute on the element or the page, such as `<html dir="rtl">` for Arabic or Hebrew. The browser then applies the bidi algorithm for that block. For mixed content, wrap parts in `<bdi>` so that names and numbers do not mix with the surrounding text.

```html
<p dir="rtl">مرحبا <bdi>John</bdi></p>
```

Use `dir="auto"` when you do not know the direction of user input ahead of time.

## 90: What is the difference between a string and what the user sees?

A string is a sequence of code units. What the user sees depends on the font, the shaping engine, the bidi rules and the locale. Two strings with the same code points can render differently in different places. Do not test display rules by string length alone.

## 91: How do you safely store user text in a database?

Use a Unicode encoding (UTF-8 with utf8mb4 in MySQL, or UTF8 in PostgreSQL). Normalize the text to NFC on input. Use parameterized queries. Set a limit by bytes or by graphemes, based on the column type. Check that the driver and the connection use the same encoding.

```js
function clampGraphemes(input, max) {
  const normalized = input.normalize("NFC");
  const segments = [...new Intl.Segmenter().segment(normalized)];
  return segments
    .slice(0, max)
    .map((s) => s.segment)
    .join("");
}
```

Use a grapheme limit when users enter emoji and you want the limit to match what they see. Use a byte limit when the column has a fixed byte size.

## 92: How do you reverse a string that has emoji or accents?

Split it into grapheme clusters with `Intl.Segmenter`, reverse the list, and join it. Reversing with `split("")` or `[...str]` breaks combining marks and emoji sequences, because it works on code units or code points.

```js
const graphemes = [...new Intl.Segmenter().segment("éx")].map((s) => s.segment);
console.log(graphemes.reverse().join("")); // xé
console.log([..."éx"].reverse().join("")); // "x́e" (the accent now sits on the x)
```

## 93: How do you handle legacy data that mixes UTF-8 and Windows-1252?

Some databases have rows where part of the text was saved in Windows-1252 and part in UTF-8. Mixed content is hard to fix in bulk. Try each row in UTF-8 with `fatal: true`. If it fails, decode it as windows-1252. Save the result as UTF-8 and keep a backup of the original rows.

```js
function decodeRow(bytes) {
  try {
    return new TextDecoder("utf-8", { fatal: true }).decode(bytes);
  } catch {
    return new TextDecoder("windows-1252").decode(bytes);
  }
}
```

This is a heuristic. Check the results on a sample before you run it on all the rows.

## 94: How does JSON.stringify handle surrogate pairs?

Valid emoji stay as they are, because they are full surrogate pairs. Lone surrogates become escapes such as `\ud83d`. This was added in ES2019 so that the output is always valid Unicode text.

```js
console.log(JSON.stringify("a\uD800")); // "a\ud800"
console.log(JSON.stringify("😀")); // "😀"
```

Older engines printed lone surrogates raw, which broke some systems that read the JSON as UTF-8.

## 95: Why does a hash of a string depend on normalization?

A hash function works on bytes. The text "é" as one code point and "e" plus a combining accent are different bytes, so they hash to different values. If you sign, cache or dedupe content, normalize it to one form first.

```js
import { createHash } from "node:crypto";

const hash = (s) => createHash("sha256").update(s).digest("hex").slice(0, 8);
console.log(hash("é") === hash("é")); // false
console.log(hash("é".normalize("NFC")) === hash("é".normalize("NFC"))); // true
```

## 96: Where should normalization happen in a web app?

Normalize at the edge of the system, when text enters it. Do the normalization in the API layer before validation and storage. Then all later code, including the database, search and comparison, works on one form. Do not normalize only in some places, because the same user text can then be stored in two forms.

## 97: How does collation affect sorting in a UI?

Users expect "Ä" to sort near "A" in German and after "Z" in Swedish. A plain code point sort puts accented letters at the end. Use `Intl.Collator` with the user's locale when you sort names or labels for display.

```js
const names = ["Zoë", "Äsa", "Anna"];
console.log(names.sort(new Intl.Collator("de").compare)); // [ 'Anna', 'Äsa', 'Zoë' ]
console.log(names.sort(new Intl.Collator("sv").compare)); // [ 'Anna', 'Zoë', 'Äsa' ]
```

Keep the same rules on the server and the client, or the order will change when data moves between them.

## 98: What is a grapheme-aware maximum length check for a form field?

A form field limit based on `string.length` can reject valid emoji and accept strings that look longer. Count graphemes with `Intl.Segmenter` for the user's limit. Also check the byte length if the value goes into a database column that counts bytes.

```js
function graphemeCount(text) {
  return [...new Intl.Segmenter().segment(text)].length;
}

console.log("👍🏽".length); // 4
console.log(graphemeCount("👍🏽")); // 1
```

Use both checks when the field is stored in a column with a byte limit.

## 99: How do you test code that handles Unicode?

Add test cases with real non-ASCII input: accented letters in both NFC and NFD form, emoji with modifiers, a flag, a right to left string, a string with a BOM, and a lone surrogate. Check the length, the sort order and the encoded byte size. Tests that only use ASCII miss most encoding bugs.

```js
const cases = ["", "a", "é", "😀", "é", "\uD800"];
console.log(cases.map((c) => [...c].length)); // [ 0, 1, 1, 1, 2, 1 ]
```

Keep a fixture file with tricky strings and run it in every test suite.

## 100: What is the most common cause of Unicode bugs in web apps?

The most common cause is mixing up characters and bytes. Code counts length in code units but stores bytes, or assumes a file is UTF-8 when it is not. The fix is to decide one encoding for every boundary (input, storage, network, output), set it explicitly in headers, database settings and code, and test with non-ASCII text.

# Advanced Questions (101-150)

## 101: How does V8 store strings in memory?

V8 keeps two main string representations. A one-byte string is used when every character fits in Latin-1 (code points up to U+00FF), so each character takes one byte. A two-byte string is used when at least one character needs more, and each code unit takes two bytes. The engine picks the smaller form automatically, so plain English text uses about half the memory of text with emoji or CJK characters.

## 102: What is a cons string and why does it matter?

A cons string (also called a rope) is a lazy concatenation. When you write `a + b` on long strings, V8 often stores a small node that points to the two parts instead of copying the text. The string is flattened into one buffer only when it is read by index or used in a way that needs a flat form. Repeated concatenation in a loop is usually fast for this reason, but reading one character from a huge rope can trigger a flatten step.

## 103: How much memory does a string with emoji use in JavaScript?

Each UTF-16 code unit takes 2 bytes in a two-byte string, so an emoji takes 4 bytes and a CJK character takes 2 bytes. Plain Latin text may use one byte per character in V8. So a text full of emoji can be several times bigger in memory than the same number of ASCII characters. Measure with real data if memory is tight, and do not guess from the character count.

## 104: Why does Buffer.from not throw on invalid UTF-8 or lone surrogates?

Node.js replaces invalid input with U+FFFD and keeps going. It does not throw for bad data. A lone surrogate in a string becomes the three bytes EF BF BD, and an invalid byte in a UTF-8 buffer becomes U+FFFD when decoded. This is convenient for display, but it means data can change silently. Use `buffer.isUtf8()` or `TextDecoder` with `fatal: true` when you need to reject bad input.

```js
import { isUtf8 } from "node:buffer";

console.log(Buffer.from("\uD800")); // <Buffer ef bf bd>
console.log(isUtf8(Buffer.from([0x61, 0xff]))); // false
console.log(Buffer.from([0x61, 0xff, 0x62]).toString("utf8")); // a�b
```

## 105: How does the Unicode grapheme cluster algorithm work?

Unicode Standard Annex #29 defines grapheme cluster boundaries with rules over properties such as Extend, ZWJ, Prepend, SpacingMark and Regional_Indicator. The rules say when a boundary is allowed between two code points. Examples include: do not break before a combining mark, keep a ZWJ with the next emoji, and pair regional indicators in twos. `Intl.Segmenter` with grapheme granularity follows these rules, so you get one segment per user-perceived character.

## 106: What is canonical equivalence?

Two strings are canonically equivalent when they represent the same abstract character sequence, even if the code points differ. For example, "é" (U+00E9) and "e" plus U+0301 are canonically equivalent. Normalization forms NFC and NFD turn all canonically equivalent strings into the same form. This is different from compatibility equivalence, where characters only look similar, such as "ﬁ" and "fi".

## 107: What does NFKC lose, and why should you not store NFKC text?

NFKC applies compatibility mappings, such as turning "ﬁ" into "fi", "①" into "1", and full width letters into normal ones. These mappings can change meaning, for example a superscript 2 becomes a plain 2. NFKC is a good choice for search keys, usernames and password checks where you want to match loose forms. Do not overwrite stored user text with NFKC, because you lose the original form.

```js
console.log("ﬁ".normalize("NFKC")); // fi
console.log("①".normalize("NFKC")); // 1
console.log("ｈｅｌｌｏ".normalize("NFKC")); // hello
```

## 108: How does Hangul handle normalization?

Korean syllables can be built by algorithm from leading consonants, vowels and trailing consonants, called jamo. NFD breaks each syllable into its jamo, and NFC puts them back together. This is done by a formula in the Unicode standard, not by a table. A Hangul syllable like "한" becomes three jamo code points under NFD.

```js
console.log("한".normalize("NFD").length); // 3
console.log("한".normalize("NFD").normalize("NFC") === "한"); // true
```

## 109: Why does Buffer latin1 give different results from TextDecoder latin1?

Node.js `Buffer` maps each byte to the code point with the same value, so byte 0x80 becomes U+0080. The WHATWG Encoding Standard maps the label "latin1" to windows-1252, so byte 0x80 becomes the euro sign U+20AC. Both are called latin1 in different places. If you need a specific mapping, pick the decoder that matches the spec you are reading.

```js
const b = Buffer.from([0x80]);
console.log(b.toString("latin1").charCodeAt(0).toString(16)); // 80
console.log(new TextDecoder("latin1").decode(b).charCodeAt(0).toString(16)); // 20ac
```

## 110: Why does TextDecoder("ascii") use windows-1252?

The Encoding Standard does not have a true ASCII decoder. The labels "ascii", "latin1" and "iso-8859-1" all map to windows-1252. This is a superset of ASCII, so plain ASCII text decodes the same way. Bytes above 127 decode as windows-1252 characters, not as an error. Do not use these labels to test that input is pure ASCII. Use `buffer.isAscii()` instead.

## 111: What is the WHATWG Encoding Standard?

It is the spec that browsers follow for text encodings. It defines the labels (names and aliases such as "utf8", "UTF-8" and "unicode-1-1-utf-8"), the decoders, and the rules for replacement characters. `TextDecoder` and `TextEncoder` in browsers and Node.js follow it. `TextEncoder` only does UTF-8, as the spec requires. Other decoders depend on what the runtime supports, so an unknown label throws a RangeError.

## 112: How does UTS 39 help with identifier security?

Unicode Technical Standard #39 defines a set of security mechanisms for identifiers. It includes a confusables table (characters that look alike), and restriction levels that limit which scripts can mix in one identifier. For example, the "Highly Restrictive" level only allows a single script, or a few approved script combinations, in one identifier. That blocks most spoofs. Browsers use similar rules to decide when to show Punycode in a domain name.

## 113: What is Trojan Source?

Trojan Source (CVE-2021-42574) is an attack where bidirectional control characters in source code make the code look different from what the compiler reads. For example, a comment can hide a string end, so the visible code looks safe while the real code runs something else. Defenses include: reject or flag bidi control characters in source files, enable compiler warnings for them, and check diffs with a tool that shows hidden characters.

## 114: What does the v flag add to JavaScript regular expressions?

The `v` flag (unicodeSets) extends the `u` flag. It adds set operations inside a character class, such as subtraction and intersection, and lets you use properties of strings like `\p{RGI_Emoji}`. Nested classes are written with `[...]`, and operators are `--` for difference and `&&` for intersection.

```js
console.log(/[\p{L}--[a-z]]/v.test("a")); // false
console.log(/[\p{L}--[a-z]]/v.test("é")); // true
```

## 115: How do you match only the emoji that real users see?

Use `\p{RGI_Emoji}` with the `v` flag. RGI stands for recommended for general interchange, so this matches the emoji sequences in the Unicode emoji list, including ZWJ families and flags. It is more accurate than `\p{Extended_Pictographic}`, which matches characters that could be emoji but may not be valid sequences.

```js
const rgi = /^\p{RGI_Emoji}$/v;
console.log(rgi.test("👨‍👩‍👧")); // true
console.log(rgi.test("🇫🇷")); // true
console.log(rgi.test("a")); // false
```

## 116: Why does the u flag reject some escapes?

With the `u` flag, the regex engine is strict about escapes. Only syntax characters and `/` can be escaped with a backslash. An unknown escape such as `\a` throws a SyntaxError. Without `u`, these escapes are accepted and mean the literal character. Always test regexes with `u` on, so that a typo fails early.

```js
try {
  new RegExp("\\a", "u");
} catch (err) {
  console.log(err.name); // SyntaxError
}
```

## 117: How does the Unicode Collation Algorithm order text?

The Unicode Collation Algorithm (UCA) uses the Default Unicode Collation Element Table (DUCET) to compare strings in levels. The primary level compares base letters, the secondary level compares accents, and the tertiary level compares case. Strings are equal only if all levels are equal, or if a strength setting ignores some levels. `Intl.Collator` and ICU use this algorithm, with locale tailoring on top.

## 118: Why do sort orders change between Node.js versions?

Sort order depends on the ICU data bundled with the runtime. When Unicode or CLDR updates the collation data, the order of some letters or symbols can change. Node.js builds with full ICU by default, but the version still changes over time. If you store sorted data or use it as a key, store the result of a stable sort, or sort on the database side with a fixed collation.

## 119: What is the default collation in MySQL 8?

MySQL 8.0 uses `utf8mb4_0900_ai_ci` by default for utf8mb4. It is based on UCA 9.0.0, so it is more correct for many languages than the older `utf8mb4_general_ci`. The `ai` means accent insensitive and `ci` means case insensitive. Choose a collation on purpose, because it affects comparisons, unique indexes and sorting.

```sql
SELECT 'é' = 'e' COLLATE utf8mb4_0900_ai_ci; -- 1 (equal)
SELECT 'é' = 'e' COLLATE utf8mb4_0900_as_cs; -- 0 (not equal)
```

## 120: How do collations affect unique indexes?

A unique index uses the collation to decide which values are equal. In a case-insensitive collation, "Ann" and "ann" are the same key, so the second insert fails. This is useful for usernames, but it can surprise you when the column also holds data from other systems. Also check index size limits: they are in bytes, so a utf8mb4 column of 255 characters can take up to 1020 bytes per key.

## 121: How do you make a case-insensitive unique field in PostgreSQL?

Three common options exist. You can use the `citext` extension, which compares values case-insensitively. You can create a unique index on `lower(email)`. Or you can create a nondeterministic ICU collation (PostgreSQL 12 and later) with `deterministic = false`, which also ignores accents if you choose the right rules.

```sql
CREATE UNIQUE INDEX users_email_lower ON users (lower(email));
```

Use the expression index when the app always queries with `lower()`. Otherwise, the index is not used.

## 122: How do macOS file names cause sync problems?

Some file systems store names in NFD, which breaks "café" into "cafe" plus a combining accent. Others compare names after normalization. Git, cloud sync tools and build tools can see the same name as two different strings. A file that was created on one machine with NFC may appear as a different name on another. Normalize names in your tools, or test sync with accented file names.

## 123: Why can Linux and Windows file names differ for the same text?

Linux file systems store names as raw bytes. Any byte sequence except the slash and NUL is allowed, so a name might not be valid UTF-8. Windows NTFS stores names as UTF-16 and does not check normalization. A program that moves files between the two may fail on names it cannot convert. Store the original name separately if you need to round trip it.

## 124: How does Git handle NFD file names from macOS?

Git has a setting called `core.precomposeunicode`. When it is true, Git converts names to NFC when it writes the index, so names match what other systems use. macOS Git sets this to true by default. If you see a file as modified after a clone on Linux, check whether the names differ in normalization.

```bash
git config --get core.precomposeunicode
```

## 125: How do you design an encoding strategy for a multi-service system?

Write down one rule for each boundary. Use UTF-8 for files, HTTP bodies and database storage. Normalize text to NFC on input and check it at the API edge. Set charset headers and database settings explicitly. Decode legacy data at a single import step, never in the middle of the app. Add tests with tricky strings in each service, so that a change in one place is caught in the others.

## 126: How often should you create an Intl.Segmenter?

Create it once and reuse it. Creating a segmenter loads locale data and is much slower than calling `segment()` on an existing one. Put it in a module-level constant, or cache one per locale if your app handles many locales.

```js
const graphemes = new Intl.Segmenter("en", { granularity: "grapheme" });

export function countGraphemes(text) {
  let count = 0;
  for (const _ of graphemes.segment(text)) count++;
  return count;
}
```

For plain ASCII input, a fast path with `buffer.isAscii()` or a regex check can skip segmenting in many cases. The one exception is a CR LF pair, which is a single grapheme, so count it with care.

## 127: How do you add a fast ASCII path to text processing?

Most text in many systems is ASCII. Check for ASCII first with a cheap test, and use the simple code path when it passes. For a Buffer, `isAscii()` from `node:buffer` runs in native code and is much faster than a JavaScript loop.

```js
import { isAscii } from "node:buffer";

function fastLength(buf) {
  return isAscii(buf) ? buf.length : new TextDecoder().decode(buf).length;
}
```

Measure with your real data. The benefit depends on how common non-ASCII text is in your input.

## 128: How does an HTML parser pick the encoding of a page?

Browsers check, in order: the BOM, the charset in the HTTP `Content-Type` header, then a `<meta charset>` or `http-equiv` tag found in the first 1024 bytes (the prescan), and finally a guess based on the locale. This means the meta tag has to appear early in the head, and it must be ASCII compatible. Put `<meta charset="utf-8">` as one of the first elements of the head.

## 129: What happens when a UTF-16 buffer has an odd number of bytes?

A UTF-16 code unit takes 2 bytes, so an odd length means the data is cut or corrupt. Node.js drops the last byte when it decodes, and no error is thrown. Check the length before you decode, and reject or log the buffer if it is odd.

```js
const odd = Buffer.from([0x68, 0x00, 0x69]); // 3 bytes
console.log(JSON.stringify(odd.toString("utf16le"))); // "h"
```

## 130: Why is it dangerous to use latin1 to encode text?

`latin1` only has 256 characters. When you encode a character above U+00FF, Node.js keeps only the low byte, so the result is a different character. The euro sign becomes byte 0xAC, which is the "¬" sign in Latin-1. No error is raised, so the data is quietly wrong.

```js
console.log(Buffer.from("€", "latin1")); // <Buffer ac>
console.log(Buffer.from("€", "utf8")); // <Buffer e2 82 ac>
```

Use `latin1` only when you know the source is Latin-1 and check the text before you encode it.

## 131: What do you do with characters that a target encoding cannot represent?

`TextEncoder` always produces UTF-8, so it never has this problem. For other encodings, a library such as `iconv-lite` lets you choose the behavior for characters with no mapping. Common options are: replace them with "?", stop with an error, or escape them as HTML or XML character references such as `&#8364;`. Pick one on purpose and log the replacements, so that you can see the data loss.

## 132: How should a password field handle Unicode?

NIST guidance (SP 800-63B) recommends applying NFKC normalization to passwords before hashing. Then a password typed with full width letters on one device matches the same password typed on another. Hash the normalized value and never store the original text. Keep the normalization in one function, and test it with composed and decomposed input.

```js
function normalizePassword(password) {
  return password.normalize("NFKC");
}
```

Check your password policy after normalization too, because the length can change.

## 133: How can Unicode be used for path traversal?

Some servers and frameworks normalize URLs with NFKC after the security check. A full width dot "．" (U+FF0E) and a full width slash "／" (U+FF0F) look harmless to the check, but NFKC turns them into "." and "/". An attacker can then reach `../` paths. Normalize and check the path the same way the file system will use it, and reject any path that changes under NFKC.

```js
const raw = "．．／etc／passwd";
console.log(raw.normalize("NFKC")); // ../etc/passwd
```

The fix is to resolve the path and check that it stays inside the base folder, after the same normalization your framework uses.

## 134: Why does PostgreSQL reject some strings that are valid in JavaScript?

PostgreSQL text cannot contain the NUL character (U+0000). A JavaScript string can hold it, so an insert can fail with an error such as `invalid byte sequence for encoding "UTF8": 0x00`. Also, lone surrogates are not valid UTF-8, so the driver can reject them. Clean these characters in the app before you save, or store the value as bytes.

## 135: Why can a NUL character in a string break C based code?

C functions treat a zero byte as the end of a string. If your JavaScript string has a NUL character, and it is passed to a native library, the library may see only the text before it. This is a common cause of truncated file names or log lines. Check for U+0000 at the boundary to native code and reject or escape it.

## 136: Does Intl.Segmenter support line breaking?

No. `Intl.Segmenter` supports grapheme, word and sentence granularity. Line breaking is defined by Unicode Standard Annex #14, and the browser or layout engine does it for you in CSS. Asking for `granularity: "line"` throws a RangeError.

```js
try {
  new Intl.Segmenter("en", { granularity: "line" });
} catch (err) {
  console.log(err.name); // RangeError
}
```

If you need to wrap text in a canvas or a PDF, use a layout library that implements UAX #14.

## 137: Why does LIKE search ignore accents in one database and not another?

Accent sensitivity depends on the collation. In MySQL with an `_ai_ci` collation, `LIKE 'cafe%'` matches "café". In PostgreSQL with the default collation, the same query does not match. Two databases can give different results for the same query. Decide on the search rule, then set it in the database, or normalize both sides in the app.

```sql
SELECT name FROM products WHERE name LIKE 'cafe%'; -- MySQL with _ai_ci matches café
```

## 138: How does full text search handle accents and stemming?

Full text search uses a language setting to split words and remove common word endings. PostgreSQL has the `unaccent` extension, which removes accents from text before the search. Combine it with a language dictionary, for example `to_tsvector('french', unaccent(body))`. Apply the same function to the query, so both sides match.

## 139: How do you prevent log injection with Unicode?

Log injection uses newline characters to fake new log lines. Besides CR (U+000D) and LF (U+000A), some Unicode line separators such as U+2028 and U+2029 can break log viewers and some parsers. Escape control characters and these separators before writing user text to logs, and log structured data as JSON so each record is one line.

```js
const safe = (text) => text.replace(/[\p{Cc}  ]/gu, (ch) => `\\u${ch.codePointAt(0).toString(16).padStart(4, "0")}`);
console.log(safe("ok\nadmin: true "));
```

## 140: What are Unicode tag characters and why are they a risk?

Tag characters (the block from U+E0000 to U+E007F) are invisible. Each one has a matching visible ASCII letter in its code point, so a string of tag characters can carry a hidden message that most people and many filters do not see. They have been used to hide text in prompts and messages. Strip characters in that block from any input that an AI model, a parser or a reviewer reads.

```js
const hidden = "Hello\u{E0049}\u{E0047}";
console.log(hidden.replace(/[\u{E0000}-\u{E007F}]/gu, "")); // Hello
```

## 141: What does the variation selector do in emoji?

The variation selector U+FE0F asks for the emoji style of a character that can also be text. "❤" alone is a text heart, and "❤️" with U+FE0F is the red emoji. Some platforms count these differently, so a length limit or a database key can change. Normalize the selectors in your inputs if you compare emoji.

```js
console.log("❤".length); // 1
console.log("❤️".length); // 2
console.log([..."\u{1F44D}️"].length); // 2
console.log([...new Intl.Segmenter().segment("\u{1F44D}️")].length); // 1
```

## 142: How does VARCHAR length work in each database?

In PostgreSQL and MySQL, `VARCHAR(n)` counts characters, not bytes. But the storage and index sizes are in bytes, so a column with 255 utf8mb4 characters can need 1020 bytes. SQLite does not enforce VARCHAR length at all. When you size a column, think about the worst case of 4 bytes per character in UTF-8, and check the limits of your index.

## 143: How do you move the caret over emoji in a text editor?

A rich text editor must move and delete by grapheme, not by code unit. If the caret moves one code unit at a time, it can stop inside a surrogate pair or a combining mark. Use `Intl.Segmenter` to find the boundary, or rely on the browser's built in handling in `contenteditable`. Backspace should remove one grapheme, which for a family emoji is the whole sequence.

## 144: Why are locale-dependent case conversions risky for identifiers?

Case mapping depends on the locale. In Turkish, "I" lowercases to "ı", so a check based on `toLocaleLowerCase()` can give a different answer on a Turkish device. Some characters also fold to ASCII, for example the Kelvin sign U+212A lowercases to "k". That lets an attacker create a name that looks and compares equal to another name. Use one fixed rule for identifiers, such as NFKC plus a fixed case mapping, and reject lookalike characters.

```js
console.log("K".toLowerCase() === "k"); // true
console.log("I".toLocaleLowerCase("tr-TR")); // ı
```

## 145: How do Unicode and ICU updates affect your app?

Unicode adds new characters and emoji every year. Node.js and browsers update their ICU data and CLDR locale data with each release. A new emoji can show as a box on an old OS, and a collation change can reorder a list. Pin tests that check sorting and rendering, and review the release notes of Node.js and ICU when you upgrade.

## 146: Scenario: a partner's CSV shows garbled names for some rows only

Start by checking the bytes of one bad row with `hex` output. If the row is valid UTF-8 and other rows are not, the file likely mixes encodings. Many exports write Windows-1252 for old rows and UTF-8 for new ones. Try a strict UTF-8 decode per row, and fall back to windows-1252 for rows that fail. Then ask the partner for a single UTF-8 export, and add a test that fails on invalid bytes at import time.

## 147: Scenario: searching for "cafe" does not find "café"

Two things can cause this. The stored text may be NFD while the query is NFC, so the bytes differ. Or the search does not fold accents. Fix both: normalize stored and query text to NFC on input, then use an accent-insensitive comparison in the database, such as an `_ai_` collation in MySQL or the `unaccent` extension in PostgreSQL. Add a migration to normalize old rows, and test with both forms of the text.

## 148: Scenario: design a username system that blocks lookalike accounts

Normalize with NFKC and lowercase with a fixed rule. Reject control and format characters. Allow only a small set of scripts, and reject names that mix scripts in one word. Store a "skeleton" key that maps confusable characters to a common form, and make it unique. Show the original name to the user, but check uniqueness by the skeleton. Test with examples such as Cyrillic "а" and Latin "a".

## 149: Scenario: a file download with a non-ASCII name fails

HTTP headers are limited. In Node.js, a header value with a character above U+00FF makes `setHeader` throw `ERR_INVALID_CHAR`, and characters from U+0080 to U+00FF are sent as single bytes that the client may read as Latin-1. The fix is to send an ASCII fallback name and the full name in the RFC 5987 form, which uses UTF-8 percent encoding.

```js
const name = "résumé €.pdf";
const header = `attachment; filename="resume.pdf"; filename*=UTF-8''${encodeURIComponent(name)}`;
console.log(header);
// attachment; filename="resume.pdf"; filename*=UTF-8''r%C3%A9sum%C3%A9%20%E2%82%AC.pdf
```

Browsers that support `filename*` show the full name. Others use the plain fallback.

## 150: Scenario: Turkish users report wrong search results and sort order

Check the code for locale-free case mapping. A call such as `toLowerCase()` ignores the Turkish rules for "I" and "İ", so "Istanbul" and "istanbul" can be treated differently in a search index. Use the user's locale with `toLocaleLowerCase(locale)` for display text, and use `Intl.Collator` with the same locale for sorting. Keep the storage key on one fixed rule, such as NFC plus a case fold that does not depend on locale, so that data does not change when a user changes device language.
