# Vim and Neovim Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about Vim and Neovim: 50 easy, 50 moderate and 50 advanced. The answers target Vim 9.1 and Neovim 0.11 or later, so the Lua examples use the current APIs such as `vim.lsp.config()` and `vim.lsp.enable()`. Where an older approach is still common, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Vim and where does it come from?](#1-what-is-vim-and-where-does-it-come-from)
- [2: What is Neovim and how is it different from Vim?](#2-what-is-neovim-and-how-is-it-different-from-vim)
- [3: What are the main modes in Vim?](#3-what-are-the-main-modes-in-vim)
- [4: How do you go back to Normal mode from Insert mode?](#4-how-do-you-go-back-to-normal-mode-from-insert-mode)
- [5: How do you quit Vim without saving changes?](#5-how-do-you-quit-vim-without-saving-changes)
- [6: What is the difference between :w and :x?](#6-what-is-the-difference-between-w-and-x)
- [7: How do you move the cursor with the keyboard?](#7-how-do-you-move-the-cursor-with-the-keyboard)
- [8: What is a count and how is it used?](#8-what-is-a-count-and-how-is-it-used)
- [9: What do dd, yy and p do?](#9-what-do-dd-yy-and-p-do)
- [10: What is the difference between x and dl?](#10-what-is-the-difference-between-x-and-dl)
- [11: What are the basic word motions?](#11-what-are-the-basic-word-motions)
- [12: What are the line motions?](#12-what-are-the-line-motions)
- [13: What is an operator and how does it combine with a motion?](#13-what-is-an-operator-and-how-does-it-combine-with-a-motion)
- [14: What are text objects?](#14-what-are-text-objects)
- [15: What is the difference between i, a, I, A, o and O?](#15-what-is-the-difference-between-i-a-i-a-o-and-o)
- [16: What are the Visual mode variants?](#16-what-are-the-visual-mode-variants)
- [17: How do undo and redo work?](#17-how-do-undo-and-redo-work)
- [18: What does the . command do?](#18-what-does-the--command-do)
- [19: How do you search in a file?](#19-how-do-you-search-in-a-file)
- [20: How do you open a file and switch between files?](#20-how-do-you-open-a-file-and-switch-between-files)
- [21: What is a buffer?](#21-what-is-a-buffer)
- [22: What is the difference between a window, a buffer and a tab page?](#22-what-is-the-difference-between-a-window-a-buffer-and-a-tab-page)
- [23: How do you split the screen into windows?](#23-how-do-you-split-the-screen-into-windows)
- [24: What is a register?](#24-what-is-a-register)
- [25: How do deletes and yanks use registers?](#25-how-do-deletes-and-yanks-use-registers)
- [26: How do you record and replay a macro?](#26-how-do-you-record-and-replay-a-macro)
- [27: What is the leader key?](#27-what-is-the-leader-key)
- [28: What do nmap, imap and vmap mean?](#28-what-do-nmap-imap-and-vmap-mean)
- [29: How do you turn on line numbers?](#29-how-do-you-turn-on-line-numbers)
- [30: Where does the Vim config file live?](#30-where-does-the-vim-config-file-live)
- [31: What is init.lua in Neovim?](#31-what-is-initlua-in-neovim)
- [32: What is the difference between vim.opt, vim.g, vim.b and vim.w?](#32-what-is-the-difference-between-vimopt-vimg-vimb-and-vimw)
- [33: How do you find help in Vim and Neovim?](#33-how-do-you-find-help-in-vim-and-neovim)
- [34: What is Command-line mode?](#34-what-is-command-line-mode)
- [35: How do you search and replace text?](#35-how-do-you-search-and-replace-text)
- [36: How do you save a file that needs sudo?](#36-how-do-you-save-a-file-that-needs-sudo)
- [37: How do you jump to a specific line?](#37-how-do-you-jump-to-a-specific-line)
- [38: What are marks?](#38-what-are-marks)
- [39: What is the jump list?](#39-what-is-the-jump-list)
- [40: What is the change list?](#40-what-is-the-change-list)
- [41: How does folding work?](#41-how-does-folding-work)
- [42: What happens when you press : in Visual mode?](#42-what-happens-when-you-press--in-visual-mode)
- [43: How do you copy to and paste from the system clipboard?](#43-how-do-you-copy-to-and-paste-from-the-system-clipboard)
- [44: What is the difference between cw and ciw?](#44-what-is-the-difference-between-cw-and-ciw)
- [45: How do you join lines?](#45-how-do-you-join-lines)
- [46: How do you indent code?](#46-how-do-you-indent-code)
- [47: How do you use a terminal inside Neovim?](#47-how-do-you-use-a-terminal-inside-neovim)
- [48: How do you run the built-in Vim tutorial?](#48-how-do-you-run-the-built-in-vim-tutorial)
- [49: How do you close a buffer without closing the window?](#49-how-do-you-close-a-buffer-without-closing-the-window)
- [50: How do you check whether Neovim is set up correctly?](#50-how-do-you-check-whether-neovim-is-set-up-correctly)

### Moderate Questions (51-100)

- [51: How do you define a keymap in init.lua?](#51-how-do-you-define-a-keymap-in-initlua)
- [52: How do you create an autocommand in Lua?](#52-how-do-you-create-an-autocommand-in-lua)
- [53: What is the difference between vim.keymap.set and vim.api.nvim_set_keymap?](#53-what-is-the-difference-between-vimkeymapset-and-vimapinvim_set_keymap)
- [54: How do you lazy load plugins with lazy.nvim?](#54-how-do-you-lazy-load-plugins-with-lazynvim)
- [55: How do you bootstrap lazy.nvim in init.lua?](#55-how-do-you-bootstrap-lazynvim-in-initlua)
- [56: What is the lazy-lock.json file?](#56-what-is-the-lazy-lockjson-file)
- [57: How do you set up a language server with the built-in LSP client?](#57-how-do-you-set-up-a-language-server-with-the-built-in-lsp-client)
- [58: What are the Neovim 0.11 default LSP keymaps?](#58-what-are-the-neovim-011-default-lsp-keymaps)
- [59: How do you configure diagnostics display?](#59-how-do-you-configure-diagnostics-display)
- [60: How do you format code on save with LSP?](#60-how-do-you-format-code-on-save-with-lsp)
- [61: What is Treesitter and what does Neovim use it for?](#61-what-is-treesitter-and-what-does-neovim-use-it-for)
- [62: How do you turn on Treesitter highlighting for a buffer?](#62-how-do-you-turn-on-treesitter-highlighting-for-a-buffer)
- [63: How does Treesitter highlighting differ from regex syntax highlighting?](#63-how-does-treesitter-highlighting-differ-from-regex-syntax-highlighting)
- [64: How do you use very magic mode in a substitute command?](#64-how-do-you-use-very-magic-mode-in-a-substitute-command)
- [65: What do the :global and :vglobal commands do?](#65-what-do-the-global-and-vglobal-commands-do)
- [66: How do you run a Normal mode command on a range of lines?](#66-how-do-you-run-a-normal-mode-command-on-a-range-of-lines)
- [67: How do you resize and balance windows?](#67-how-do-you-resize-and-balance-windows)
- [68: What is the quickfix list?](#68-what-is-the-quickfix-list)
- [69: How do you use ripgrep with :grep?](#69-how-do-you-use-ripgrep-with-grep)
- [70: What is the location list?](#70-what-is-the-location-list)
- [71: How do you use :bufdo and :argdo?](#71-how-do-you-use-bufdo-and-argdo)
- [72: What are the uses of :mksession and session files?](#72-what-are-the-uses-of-mksession-and-session-files)
- [73: What is the ShaDa file in Neovim?](#73-what-is-the-shada-file-in-neovim)
- [74: What are the stdpath() locations in Neovim?](#74-what-are-the-stdpath-locations-in-neovim)
- [75: How do you set options for one file type only?](#75-how-do-you-set-options-for-one-file-type-only)
- [76: What is the difference between :set and :setlocal?](#76-what-is-the-difference-between-set-and-setlocal)
- [77: How do you create a custom user command in Lua?](#77-how-do-you-create-a-custom-user-command-in-lua)
- [78: What is the difference between vim.cmd and vim.api.nvim_command?](#78-what-is-the-difference-between-vimcmd-and-vimapinvim_command)
- [79: How do you call Vimscript functions from Lua?](#79-how-do-you-call-vimscript-functions-from-lua)
- [80: What is the difference between vim.fn and vim.api?](#80-what-is-the-difference-between-vimfn-and-vimapi)
- [81: How do you read the lines of the current buffer in Lua?](#81-how-do-you-read-the-lines-of-the-current-buffer-in-lua)
- [82: How do you expand a snippet in Neovim?](#82-how-do-you-expand-a-snippet-in-neovim)
- [83: What is vim.ui.select and why would you override it?](#83-what-is-vimuiselect-and-why-would-you-override-it)
- [84: How do you set up undo that survives a restart?](#84-how-do-you-set-up-undo-that-survives-a-restart)
- [85: What is the difference between a swap file and an undo file?](#85-what-is-the-difference-between-a-swap-file-and-an-undo-file)
- [86: How do you compare two files with diff mode?](#86-how-do-you-compare-two-files-with-diff-mode)
- [87: What is the difference between :source and :runtime?](#87-what-is-the-difference-between-source-and-runtime)
- [88: What do timeout and timeoutlen control?](#88-what-do-timeout-and-timeoutlen-control)
- [89: How do you see where a mapping or option was set?](#89-how-do-you-see-where-a-mapping-or-option-was-set)
- [90: What is the difference between a package in the start and opt folders in a pack directory?](#90-what-is-the-difference-between-a-package-in-the-start-and-opt-folders-in-a-pack-directory)
- [91: How do you repeat a macro over many lines?](#91-how-do-you-repeat-a-macro-over-many-lines)
- [92: What is the :put command?](#92-what-is-the-put-command)
- [93: How do you count matches of a pattern?](#93-how-do-you-count-matches-of-a-pattern)
- [94: How do you debug a slow or broken Neovim config?](#94-how-do-you-debug-a-slow-or-broken-neovim-config)
- [95: How does lazy.nvim show what is slow?](#95-how-does-lazynvim-show-what-is-slow)
- [96: What is the difference between :noautocmd and :silent?](#96-what-is-the-difference-between-noautocmd-and-silent)
- [97: How do you check which key is mapped in Insert mode?](#97-how-do-you-check-which-key-is-mapped-in-insert-mode)
- [98: How do you set up a keymap that only works in one buffer?](#98-how-do-you-set-up-a-keymap-that-only-works-in-one-buffer)
- [99: How do you attach keymaps only when a language server starts?](#99-how-do-you-attach-keymaps-only-when-a-language-server-starts)
- [100: How do you install a formatter plugin and connect it to save?](#100-how-do-you-install-a-formatter-plugin-and-connect-it-to-save)

### Advanced Questions (101-150)

- [101: How does Neovim run jobs without blocking the editor?](#101-how-does-neovim-run-jobs-without-blocking-the-editor)
- [102: What is vim.system and how does it compare to jobstart?](#102-what-is-vimsystem-and-how-does-it-compare-to-jobstart)
- [103: Why does vim.schedule matter for callbacks from jobs or timers?](#103-why-does-vimschedule-matter-for-callbacks-from-jobs-or-timers)
- [104: How does the Neovim RPC API work?](#104-how-does-the-neovim-rpc-api-work)
- [105: How does require find Lua modules in Neovim?](#105-how-does-require-find-lua-modules-in-neovim)
- [106: What is vim.loader and when should you enable it?](#106-what-is-vimloader-and-when-should-you-enable-it)
- [107: How do you measure and reduce startup time?](#107-how-do-you-measure-and-reduce-startup-time)
- [108: How do you profile a slow Vimscript or Lua function?](#108-how-do-you-profile-a-slow-vimscript-or-lua-function)
- [109: How do you keep Vim fast when opening very large files?](#109-how-do-you-keep-vim-fast-when-opening-very-large-files)
- [110: How is Treesitter highlighting controlled with queries?](#110-how-is-treesitter-highlighting-controlled-with-queries)
- [111: How do you advertise client capabilities to a language server?](#111-how-do-you-advertise-client-capabilities-to-a-language-server)
- [112: How does root directory detection work in vim.lsp.config?](#112-how-does-root-directory-detection-work-in-vimlspconfig)
- [113: Can one buffer use more than one language server at once?](#113-can-one-buffer-use-more-than-one-language-server-at-once)
- [114: What is offset_encoding in LSP and why does it matter?](#114-what-is-offset_encoding-in-lsp-and-why-does-it-matter)
- [115: How do you read LSP diagnostics for one server only?](#115-how-do-you-read-lsp-diagnostics-for-one-server-only)
- [116: How do you write a health check for your own plugin?](#116-how-do-you-write-a-health-check-for-your-own-plugin)
- [117: What is the difference between vim.schedule and vim.defer_fn?](#117-what-is-the-difference-between-vimschedule-and-vimdefer_fn)
- [118: What causes the E5560 error and how do you fix it?](#118-what-causes-the-e5560-error-and-how-do-you-fix-it)
- [119: How does Vim9 script differ from legacy Vimscript?](#119-how-does-vim9-script-differ-from-legacy-vimscript)
- [120: What are modelines and why are they a security risk?](#120-what-are-modelines-and-why-are-they-a-security-risk)
- [121: How do you stop a project from running its own config code?](#121-how-do-you-stop-a-project-from-running-its-own-config-code)
- [122: How do you pin and review plugins safely?](#122-how-do-you-pin-and-review-plugins-safely)
- [123: How do you structure a large Neovim config?](#123-how-do-you-structure-a-large-neovim-config)
- [124: How do lazy.nvim build hooks and dependencies work?](#124-how-do-lazynvim-build-hooks-and-dependencies-work)
- [125: How do you set global defaults for all language servers?](#125-how-do-you-set-global-defaults-for-all-language-servers)
- [126: What is an extmark and how is it different from a sign or a highlight?](#126-what-is-an-extmark-and-how-is-it-different-from-a-sign-or-a-highlight)
- [127: How do you open a floating window in Neovim?](#127-how-do-you-open-a-floating-window-in-neovim)
- [128: What is the purpose of the plugin/, lua/, after/ and ftplugin/ folders?](#128-what-is-the-purpose-of-the-plugin-lua-after-and-ftplugin-folders)
- [129: How does filetype detection work and how do you add a custom filetype?](#129-how-does-filetype-detection-work-and-how-do-you-add-a-custom-filetype)
- [130: What is autoload in Vim plugins?](#130-what-is-autoload-in-vim-plugins)
- [131: How do you use Treesitter for folding?](#131-how-do-you-use-treesitter-for-folding)
- [132: What are Treesitter text objects and how do you define one?](#132-what-are-treesitter-text-objects-and-how-do-you-define-one)
- [133: How do you check which Treesitter node is under the cursor?](#133-how-do-you-check-which-treesitter-node-is-under-the-cursor)
- [134: How do you use vim.iter for list work?](#134-how-do-you-use-vimiter-for-list-work)
- [135: How does the completion menu work with the built-in LSP client?](#135-how-does-the-completion-menu-work-with-the-built-in-lsp-client)
- [136: What does vim.lsp.inlay_hint do?](#136-what-does-vimlspinlay_hint-do)
- [137: How do you handle a language server that crashes or hangs?](#137-how-do-you-handle-a-language-server-that-crashes-or-hangs)
- [138: How do you turn a language server on or off without editing your config?](#138-how-do-you-turn-a-language-server-on-or-off-without-editing-your-config)
- [139: How do you keep the Neovim config portable across machines?](#139-how-do-you-keep-the-neovim-config-portable-across-machines)
- [140: How do you test a Neovim plugin?](#140-how-do-you-test-a-neovim-plugin)
- [141: How do you set a highlight group in Lua?](#141-how-do-you-set-a-highlight-group-in-lua)
- [142: What is vim.uv and why is it in the config?](#142-what-is-vimuv-and-why-is-it-in-the-config)
- [143: How do you use the exrc and secure options?](#143-how-do-you-use-the-exrc-and-secure-options)
- [144: What is the difference between a buffer-local option and a window-local option?](#144-what-is-the-difference-between-a-buffer-local-option-and-a-window-local-option)
- [145: How do you write a :help page for your own plugin?](#145-how-do-you-write-a-help-page-for-your-own-plugin)
- [146: How do you handle a plugin that needs a Node or Python provider?](#146-how-do-you-handle-a-plugin-that-needs-a-node-or-python-provider)
- [147: How do you reduce repeated work when a plugin runs on every keystroke?](#147-how-do-you-reduce-repeated-work-when-a-plugin-runs-on-every-keystroke)
- [148: What is the best way to measure runtime cost inside a Lua function?](#148-what-is-the-best-way-to-measure-runtime-cost-inside-a-lua-function)
- [149: Why might a macro behave differently when recorded and replayed?](#149-why-might-a-macro-behave-differently-when-recorded-and-replayed)
- [150: When would you choose Neovim over Vim, and what are the trade-offs?](#150-when-would-you-choose-neovim-over-vim-and-what-are-the-trade-offs)

---

# Easy Questions (1-50)

## 1: What is Vim and where does it come from?

Vim stands for "Vi IMproved". It is a text editor that runs in the terminal, and it also has a GUI build. Bram Moolenaar released the first version in 1991 as an improved clone of the older `vi` editor. Vim is controlled mostly from the keyboard, so you rarely need the mouse.

## 2: What is Neovim and how is it different from Vim?

Neovim is a fork of Vim that started in 2014. It focuses on being easier to extend. It supports Lua as a first-class config and plugin language, has a built-in LSP client, a Treesitter integration, an async job API and a msgpack based RPC API. Most Vim plugins and key habits work the same way in Neovim.

## 3: What are the main modes in Vim?

The main modes are Normal, Insert, Visual, Command-line, Replace and Select. Normal mode is the default. You move and edit text in Normal mode, and you type text in Insert mode. Neovim also has a Terminal mode for `:terminal` buffers.

## 4: How do you go back to Normal mode from Insert mode?

Press `Esc`, or `Ctrl-[`, which sends the same code. Many people remap `jk` or `jj` to Esc in Insert mode, but the default keys work everywhere.

## 5: How do you quit Vim without saving changes?

Use `:q!` to quit the current window and discard changes. Use `:qa!` to quit all windows without saving. To save and quit, use `:wq`, or `:x` which writes only when the buffer has changes.

## 6: What is the difference between :w and :x?

`:w` always writes the buffer to disk. `:x` writes the buffer only if it was changed, and then quits. Both are useful in scripts and in tools like `git commit` that open Vim for an edit.

## 7: How do you move the cursor with the keyboard?

Use `h` for left, `j` for down, `k` for up and `l` for right. You can put a count in front of a motion, so `5j` moves five lines down and `3l` moves three characters right. The arrow keys also work, but Vim users usually avoid them.

## 8: What is a count and how is it used?

A count is a number you type before a command. `3dd` deletes three lines, `4w` moves forward four words, and `2p` pastes twice. Counts work with almost every Normal mode command, which makes repetition quick.

## 9: What do dd, yy and p do?

`dd` deletes the current line and stores it in a register. `yy` copies (yanks) the current line into a register without changing the text. `p` pastes the register contents after the cursor, or below the current line when the register holds whole lines.

## 10: What is the difference between x and dl?

They do the same thing in most cases. Both delete the character under the cursor. `x` is shorter, and it is an example of how Vim uses a few short keys for common operator plus motion pairs.

## 11: What are the basic word motions?

`w` moves to the start of the next word, `b` moves back to the start of a word, and `e` moves to the end of a word. The capital versions `W`, `B` and `E` use a WORD, which is any run of non-blank characters. So `W` skips over punctuation that `w` would stop at.

## 12: What are the line motions?

`0` moves to the first column. `^` moves to the first non-blank character. `$` moves to the end of the line. `g_` moves to the last non-blank character. `gg` goes to the first line of the file and `G` goes to the last line.

## 13: What is an operator and how does it combine with a motion?

An operator tells Vim what to do with a range of text. Common operators are `d` (delete), `c` (change), `y` (yank), `>` and `<` (indent), `gu` and `gU` (lowercase and uppercase). You combine an operator with a motion, so `dw` deletes a word, `d$` deletes to the end of the line and `y}` yanks to the end of the paragraph.

## 14: What are text objects?

Text objects select a logical unit of text, such as a word, a sentence, a paragraph, a quoted string or a block in brackets. They start with `i` (inner, without the delimiters) or `a` (around, with the delimiters). Examples are `diw` (delete inner word), `ci"` (change inside double quotes) and `da{` (delete around curly braces).

## 15: What is the difference between i, a, I, A, o and O?

`i` starts Insert mode before the cursor. `a` starts it after the cursor. `I` starts at the first non-blank character of the line and `A` at the end of the line. `o` opens a new line below and starts Insert mode there, and `O` opens a new line above.

## 16: What are the Visual mode variants?

`v` starts characterwise Visual mode, `V` selects whole lines, and `Ctrl-v` starts blockwise Visual mode, which selects a rectangle of text. After you select, an operator like `d`, `c` or `>` acts on the selection.

## 17: How do undo and redo work?

`u` undoes the last change and `Ctrl-r` redoes it. `U` undoes all recent changes on the last changed line. Vim keeps an undo tree, so `g-` and `g+` move through older and newer text states even after you branch your edits.

## 18: What does the . command do?

The `.` command repeats the last change. If you deleted a word with `dw`, pressing `.` deletes the next word too. Combined with motions, it is one of the most used commands in Vim, because it lets you repeat edits without typing them again.

## 19: How do you search in a file?

Type `/` followed by a pattern and press Enter to search forward. Use `?` to search backward. Press `n` to go to the next match and `N` to go to the previous one. `*` searches for the word under the cursor, and `#` searches backward for it.

## 20: How do you open a file and switch between files?

Start Vim with `vim file1.txt file2.txt`, or open one with `:e path/to/file`. Use `:bnext` and `:bprevious` to move between open buffers. `:e!` discards your changes and reloads the file from disk.

## 21: What is a buffer?

A buffer is the text of a file loaded in memory. A buffer can exist without any window showing it, which is called a hidden buffer. You list buffers with `:ls` and switch to one by number with `:b 3`, or by name with `:b name`.

## 22: What is the difference between a window, a buffer and a tab page?

A buffer is the text. A window is a view on a buffer, and you can have several windows showing the same buffer. A tab page is a set of window layouts. You open a new tab page with `:tabnew` and move between them with `gt` and `gT`.

## 23: How do you split the screen into windows?

Use `:split` for a horizontal split and `:vsplit` for a vertical split. The shortcuts `Ctrl-w s` and `Ctrl-w v` do the same. Move between windows with `Ctrl-w` followed by `h`, `j`, `k` or `l`, and close the current window with `Ctrl-w c` or `:close`.

## 24: What is a register?

A register is a named storage slot for text. The unnamed register `""` is used by default. You can write to a named register like `"a` by typing `"ayy` before the command, and paste from it with `"ap`. The system clipboard is the `"+` register, and the primary selection on X11 is `"*`.

## 25: How do deletes and yanks use registers?

Every yank goes to register `"0`, and every delete goes to `""` and to the numbered registers `"1` to `"9`. Deletes shorter than a line also go to the small delete register `"-`. Because of this, `"0p` pastes the last yanked text even after you deleted something else.

## 26: How do you record and replay a macro?

Press `qa` to start recording into register `a`, do your edits, then press `q` to stop. Run the macro with `@a`, and repeat the last macro with `@@`. You can run a macro on many lines with a count, such as `10@a`, or with `:%normal @a` for every line in the file.

## 27: What is the leader key?

The leader is a prefix for your own mappings, so you don't use up single letter keys. The default leader is the backslash. Many Neovim configs set it to Space in `init.lua` with `vim.g.mapleader = " "`. Set it before you define any mapping that uses `<leader>`.

## 28: What do nmap, imap and vmap mean?

They define a mapping for a specific mode. `nmap` is for Normal mode, `imap` for Insert mode and `vmap` for Visual mode. The plain `map` form is recursive, so the right side can trigger other mappings. The `nnoremap` form is safer because it does not remap the keys on the right side.

## 29: How do you turn on line numbers?

In Vim script, use `:set number` for absolute numbers and `:set relativenumber` for numbers relative to the cursor. You can use both at once, and the current line then shows its absolute number. In Neovim's Lua config, set them with `vim.opt.number = true` and `vim.opt.relativenumber = true`.

## 30: Where does the Vim config file live?

On Unix systems Vim reads `~/.vimrc`. On Windows it reads `$HOME/_vimrc` or `$HOME/vimfiles/vimrc`. Neovim reads `~/.config/nvim/init.vim` for Vimscript, or `~/.config/nvim/init.lua` for Lua. You can check where Neovim looks with `:echo stdpath("config")`.

## 31: What is init.lua in Neovim?

`init.lua` is the main Lua config file at `~/.config/nvim/init.lua`. If it exists, Neovim loads it and skips `init.vim`. You put options, keymaps, autocommands and the plugin manager setup here, and you can split the code into modules under `lua/` and load them with `require`.

## 32: What is the difference between vim.opt, vim.g, vim.b and vim.w?

`vim.opt` sets options, and it gives you a Lua table like interface for list and set options. `vim.g` sets global variables such as `vim.g.mapleader`. `vim.b` sets variables local to the current buffer, and `vim.w` sets variables local to the current window. Use `vim.bo` and `vim.wo` for buffer and window options.

## 33: How do you find help in Vim and Neovim?

Run `:help` and a topic name, for example `:help motion.txt`, `:help text-objects` or `:help vim.lsp.config()` in Neovim. Press `Ctrl-]` on a tag to jump to it, and `Ctrl-t` to go back. The help system is the best place to check exact option names and behavior.

## 34: What is Command-line mode?

Command-line mode is where you type Ex commands after a colon, such as `:write`, `:set` or `:%s/a/b/g`. Use the up arrow to see command history. You can insert the word under the cursor into the command line with `Ctrl-r Ctrl-w`.

## 35: How do you search and replace text?

Use `:substitute`, which is written as `:s`. For example, `:s/old/new/` replaces the first match on the current line. Add `g` to replace every match on the line, and use `%` as the range to work on the whole file: `:%s/old/new/g`. Add the `c` flag to confirm each replacement.

## 36: How do you save a file that needs sudo?

Run `:w !sudo tee % > /dev/null`. The `%` stands for the current file name, and the command pipes the buffer to `tee` with root rights. Vim then reloads the file, and you can answer the prompt that asks whether to reload.

## 37: How do you jump to a specific line?

Type the line number and `G`, such as `42G`, or use the command `:42`. Without a number, `G` goes to the last line. The jump counts as a jump in the jump list, so you can return with `Ctrl-o`.

## 38: What are marks?

A mark stores a cursor position. `ma` sets mark `a` at the cursor, `'a` jumps to the start of the line with that mark and `` `a `` jumps to the exact position. Lowercase marks are local to the file. Uppercase marks like `mA` work across files, and `:marks` lists them.

## 39: What is the jump list?

The jump list records cursor positions after big moves like searches, `G`, `%` and `:42`. Press `Ctrl-o` to go back through the list and `Ctrl-i` to go forward. This lets you return to where you were before a long jump.

## 40: What is the change list?

The change list stores positions where you last changed text. `g;` moves to the previous change and `g,` moves to the next one. Use it to find the place where you edited something earlier in a long file.

## 41: How does folding work?

Folds hide a range of lines and show a single summary line. Create a fold with `zf` in Visual mode or with `zfap`. Use `zo` to open a fold, `zc` to close it, `za` to toggle it, `zR` to open all folds and `zM` to close all of them. Set `foldmethod` to choose how Vim finds the folds, for example `indent`, `syntax` or `expr` with Treesitter.

## 42: What happens when you press : in Visual mode?

Vim puts `'<,'>` in the command line, which is the range of the visual selection. You can then type a command such as `s/a/b/g` and it applies only to the selected lines. This is one of the fastest ways to run a replace on a block.

## 43: How do you copy to and paste from the system clipboard?

Use the `"+` register. `"+y` yanks to the system clipboard and `"+p` pastes from it. Vim needs clipboard support, which you can check with `:echo has("clipboard")`. You can also set `clipboard=unnamedplus` so that normal yanks and pastes use the system clipboard.

## 44: What is the difference between cw and ciw?

`cw` changes from the cursor to the end of the word. `ciw` changes the whole word under the cursor, no matter where the cursor sits inside it. In Vim, `cw` on the last character of a word behaves like `ce`, which is a small detail that surprises people.

## 45: How do you join lines?

`J` joins the current line with the next one and adds a space between them. `gJ` joins the lines without adding a space. Use a count like `4J` to join four lines together.

## 46: How do you indent code?

Use `>>` to indent the current line and `<<` to unindent it. In Visual mode, select lines and press `>` or `<`. Use `=` to re-indent code using the indent rules, for example `gg=G` re-indents the whole file. `>ip` indents the current paragraph.

## 47: How do you use a terminal inside Neovim?

Run `:terminal` to open a terminal in a buffer. The buffer starts in Terminal mode, where keys go to the shell. Press `Ctrl-\ Ctrl-n` to return to Normal mode so you can scroll and copy text. Run `i` to go back to Terminal mode.

## 48: How do you run the built-in Vim tutorial?

Run `vimtutor` in the shell, or `:Tutor` inside Neovim. The tutorial takes about thirty minutes and walks through the basic motions, operators and commands. It is a good first step for someone new to modal editing.

## 49: How do you close a buffer without closing the window?

Use `:bdelete` or the short form `:bd`. The window then shows another buffer, and the window stays open. Use `:bwipeout` if you also want to remove the buffer from the buffer list and free its memory.

## 50: How do you check whether Neovim is set up correctly?

Run `:checkhealth` to see a report for the providers, LSP, Treesitter, the plugin manager and other parts. You can also check a single area, such as `:checkhealth vim.lsp` or `:checkhealth nvim-treesitter` if that plugin is installed. Each section shows a warning or error with a short hint on how to fix it.

# Moderate Questions (51-100)

## 51: How do you define a keymap in init.lua?

Use `vim.keymap.set`. It takes the mode, the left side, the right side and an options table. The options table can hold a `desc` so the mapping shows up in tools like which-key.

```lua
vim.keymap.set("n", "<leader>w", "<cmd>write<CR>", { desc = "Save file" })
vim.keymap.set("v", "<", "<gv", { desc = "Indent left and keep selection" })
```

## 52: How do you create an autocommand in Lua?

Call `vim.api.nvim_create_autocmd` with the event name, a pattern or buffer and a callback. Put related autocommands in a group so you can clear them when the config is sourced again.

```lua
local group = vim.api.nvim_create_augroup("trim-whitespace", { clear = true })

vim.api.nvim_create_autocmd("BufWritePre", {
  group = group,
  pattern = "*",
  callback = function()
    local view = vim.fn.winsaveview()
    vim.cmd([[keeppatterns %s/\s\+$//e]])
    vim.fn.winrestview(view)
  end,
})
```

## 53: What is the difference between vim.keymap.set and vim.api.nvim_set_keymap?

`vim.keymap.set` accepts a Lua function as the right side, which `nvim_set_keymap` does not do directly. It also uses non-recursive mappings by default, so you don't need to add `noremap` yourself. For new code, `vim.keymap.set` is the normal choice.

## 54: How do you lazy load plugins with lazy.nvim?

lazy.nvim loads a plugin only when one of its triggers fires. The common triggers are `event`, `cmd`, `ft` and `keys`. A plugin with no trigger still loads at startup unless you set `lazy = true`.

```lua
{
  "lewis6991/gitsigns.nvim",
  event = { "BufReadPre", "BufNewFile" },
},
{
  "nvim-telescope/telescope.nvim",
  cmd = "Telescope",
  keys = {
    { "<leader>ff", "<cmd>Telescope find_files<cr>", desc = "Find files" },
  },
},
```

## 55: How do you bootstrap lazy.nvim in init.lua?

The common pattern clones lazy.nvim into the data directory if it is missing, then adds it to the runtime path. After that, you call `require("lazy").setup` with your plugin specs.

```lua
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not vim.uv.fs_stat(lazypath) then
  vim.fn.system({
    "git", "clone", "--filter=blob:none", "--branch=stable",
    "https://github.com/folke/lazy.nvim.git", lazypath,
  })
end
vim.opt.rtp:prepend(lazypath)

require("lazy").setup({
  { "nvim-treesitter/nvim-treesitter", build = ":TSUpdate" },
})
```

## 56: What is the lazy-lock.json file?

It is the lock file that lazy.nvim writes next to your config. It stores the exact commit of each plugin. You commit it to git so every machine gets the same plugin versions. Run `:Lazy restore` to move the plugins to the commits in the lock file, and `:Lazy update` to move them forward.

## 57: How do you set up a language server with the built-in LSP client?

Since Neovim 0.11, you define each server with `vim.lsp.config` and turn it on with `vim.lsp.enable`. Neovim also reads server definitions from `lsp/<name>.lua` files in your config, so the setup can live in separate files.

```lua
vim.lsp.config("lua_ls", {
  cmd = { "lua-language-server" },
  filetypes = { "lua" },
  root_markers = { ".luarc.json", ".git" },
  settings = {
    Lua = { diagnostics = { globals = { "vim" } } },
  },
})

vim.lsp.enable("lua_ls")
```

## 58: What are the Neovim 0.11 default LSP keymaps?

Neovim sets several default LSP mappings when a server attaches. `grn` renames the symbol, `gra` opens code actions, `grr` lists references, `gri` goes to implementations, `grt` goes to type definitions and `gO` lists document symbols. `K` shows hover information. Check `:help lsp-defaults` for the full list, since the list has changed between releases.

## 59: How do you configure diagnostics display?

Use `vim.diagnostic.config` to set how diagnostics look. You can turn on inline text, change the signs, sort the results and set the float window border.

```lua
vim.diagnostic.config({
  virtual_text = { spacing = 2, prefix = "●" },
  severity_sort = true,
  float = { border = "rounded", source = "if_many" },
})
```

## 60: How do you format code on save with LSP?

Create an autocommand for `BufWritePre` that calls `vim.lsp.buf.format`. Pass `async = false` so the write waits for the formatter to finish. Only do this for servers that support formatting, or use a formatter plugin such as conform.nvim for more control.

```lua
vim.api.nvim_create_autocmd("BufWritePre", {
  callback = function()
    vim.lsp.buf.format({ async = false, timeout_ms = 2000 })
  end,
})
```

## 61: What is Treesitter and what does Neovim use it for?

Treesitter is an incremental parser that builds a syntax tree for the code in a buffer. It is fast, it handles code that has errors, and it updates only the changed part of the tree when you edit. Neovim uses it for syntax highlighting, folding, indentation and text objects. Parsers are compiled per language, and the nvim-treesitter plugin is the usual way to install them.

## 62: How do you turn on Treesitter highlighting for a buffer?

Call `vim.treesitter.start` for the buffer. The parser for the language must be installed. If you pass no arguments, it uses the current buffer and its filetype. Parser install and the `:TSInstall` command are handled by nvim-treesitter.

```lua
vim.api.nvim_create_autocmd("FileType", {
  pattern = { "lua", "javascript", "typescript" },
  callback = function(args)
    vim.treesitter.start(args.buf)
  end,
})
```

## 63: How does Treesitter highlighting differ from regex syntax highlighting?

Vim's built-in syntax engine uses regular expressions and works line by line, so it can be slow and it can get confused by multi line strings. Treesitter builds a real syntax tree, so the colors match the code structure. The downside is that each language needs a parser, and a bad query file can break highlighting.

## 64: How do you use very magic mode in a substitute command?

Put `\v` at the start of the pattern to turn on very magic mode. In this mode most characters with special meaning don't need a backslash, so `(` and `+` work as in most other regex flavors. This makes complex patterns easier to read.

```vim
:%s/\v(\w+)\s+(\w+)/\2 \1/g
```

## 65: What do the :global and :vglobal commands do?

`:g/pattern/command` runs the command on every line that matches the pattern. `:v/pattern/command` (or `:g!`) runs it on every line that does not match. For example, `:g/TODO/d` deletes all lines with TODO and `:v/\S/d` deletes all blank lines.

## 66: How do you run a Normal mode command on a range of lines?

Use `:normal` with a range. Each line in the range is treated as if you typed the keys in Normal mode on that line. This is a fast way to add text at the start or end of many lines.

```vim
:%normal A;
```

## 67: How do you resize and balance windows?

Use `Ctrl-w =` to make all windows the same size. Use `Ctrl-w _` to maximize the height of the current window and `Ctrl-w |` to maximize its width. The `:resize 20` and `:vertical resize 60` commands set an exact size.

## 68: What is the quickfix list?

The quickfix list is a list of locations, such as compiler errors or search results. Fill it with `:grep`, `:vimgrep` or `:make`, and open it with `:copen`. Use `:cnext` and `:cprevious` to jump between entries.

## 69: How do you use ripgrep with :grep?

Set `grepprg` and `grepformat` so that `:grep` calls ripgrep and reads its output format. Put these lines in your config, then run `:grep pattern` and open the results with `:copen`.

```lua
vim.opt.grepprg = "rg --vimgrep --smart-case --hidden"
vim.opt.grepformat = "%f:%l:%c:%m"
```

## 70: What is the location list?

The location list works like the quickfix list, but each window has its own copy. Commands such as `:lgrep`, `:lvimgrep` and `:lopen` use it. It is useful when you search in one split and want the results to stay with that window.

## 71: How do you use :bufdo and :argdo?

`:bufdo` runs a command on every loaded buffer, and `:argdo` runs it on every file in the argument list. For example, `:argdo %s/foo/bar/ge | update` replaces text in each file and saves it. Adding `| update` writes each file only when it changed.

## 72: What are the uses of :mksession and session files?

`:mksession` writes the current windows, tabs, buffers and layout to a Vim script file. You restore it later with `:source`. This is handy for a project you work on for days. Plugins such as persistence.nvim automate it.

```vim
:mksession! ~/sessions/project.vim
:source ~/sessions/project.vim
```

## 73: What is the ShaDa file in Neovim?

ShaDa (shared data) stores the command history, search history, registers, marks and buffer list between sessions. It lives in the state directory, which you can find with `vim.fn.stdpath("state")`. In Vim the same job is done by the viminfo file.

## 74: What are the stdpath() locations in Neovim?

`stdpath()` returns the directories Neovim uses for each kind of file. `config` holds your config, `data` holds installed plugins, `state` holds logs and ShaDa, and `cache` holds disposable files. Use `vim.fn.stdpath("config")` in your Lua code instead of hardcoding `~/.config/nvim`.

## 75: How do you set options for one file type only?

Put the settings in a `FileType` autocommand, or in a file under `ftplugin/` in your config. Use buffer-local options like `vim.bo` or `vim.opt_local` so the change applies only to that buffer.

```lua
vim.api.nvim_create_autocmd("FileType", {
  pattern = "markdown",
  callback = function()
    vim.opt_local.wrap = true
    vim.opt_local.spell = true
  end,
})
```

## 76: What is the difference between :set and :setlocal?

`:set` changes a global option, or the global and local value together. `:setlocal` changes only the value for the current buffer or window. Use `setlocal` in file type settings so that other buffers are not affected.

## 77: How do you create a custom user command in Lua?

Use `vim.api.nvim_create_user_command`. The callback receives a table with `args`, `fargs` and `bang`, and you set `nargs` and `complete` in the options.

```lua
vim.api.nvim_create_user_command("Greet", function(opts)
  vim.notify("Hello, " .. opts.args)
end, { nargs = 1, desc = "Say hello to a name" })
```

## 78: What is the difference between vim.cmd and vim.api.nvim_command?

Both run Ex commands. `vim.cmd` is the friendlier option. It accepts multi line strings, and it lets you call a command as a function, such as `vim.cmd.colorscheme("tokyonight")`. Use `vim.cmd` for most Ex commands in your config.

## 79: How do you call Vimscript functions from Lua?

Use `vim.fn`. Any Vimscript function is available as a field, for example `vim.fn.expand("%:p")` returns the full path of the current file. Values are converted between Lua and Vimscript automatically for common types.

## 80: What is the difference between vim.fn and vim.api?

`vim.fn` calls Vimscript functions, which are the older interface and can be slower. `vim.api` calls the Neovim C API directly, with functions such as `vim.api.nvim_buf_get_lines`. Prefer `vim.api` for new Lua code, and use `vim.fn` when no API function does the job.

## 81: How do you read the lines of the current buffer in Lua?

Use `vim.api.nvim_buf_get_lines`. Buffer `0` means the current buffer. The line range is zero based and the end index is exclusive, so `-1` means the last line.

```lua
local lines = vim.api.nvim_buf_get_lines(0, 0, -1, false)
print(#lines)
```

## 82: How do you expand a snippet in Neovim?

Neovim 0.10 added `vim.snippet.expand`, which takes a snippet string in the LSP snippet syntax. Tab stops are written as `${1:default}`, and `$0` marks the final cursor position. Many completion plugins call it for you.

```lua
vim.snippet.expand("for ${1:i} = 1, ${2:n} do\n\t$0\nend")
```

## 83: What is vim.ui.select and why would you override it?

`vim.ui.select` shows a list of choices and calls back with the chosen item. Neovim has a basic built in version. Plugins such as telescope or fzf-lua replace it, so that every plugin that uses `vim.ui.select` shows the same picker.

## 84: How do you set up undo that survives a restart?

Turn on `undofile`. Vim then writes the undo history to a file next to the edited file, or to the directory set in `undodir`. You get undo history back after you close and reopen the file.

```lua
vim.opt.undofile = true
```

## 85: What is the difference between a swap file and an undo file?

A swap file is written while a file is open for editing. It protects unsaved changes if Vim crashes, and Vim asks you to recover it on the next start. An undo file stores the undo history so you can undo edits after a restart. The two have different jobs and both can be on at the same time.

## 86: How do you compare two files with diff mode?

Run `:diffsplit other.txt` in a window, or start Vim with `vim -d file1 file2`. Diff mode highlights the changed lines and links the scroll positions. Use `do` to obtain a change from the other file, and `dp` to put a change into it.

## 87: What is the difference between :source and :runtime?

`:source` loads a file at the exact path you give it. `:runtime` searches the directories in `runtimepath` for a file with that name, and it can load more than one match with the `!` flag. Plugins and config modules use `runtime` so that the files can live in any plugin directory.

## 88: What do timeout and timeoutlen control?

`timeoutlen` is how long Vim waits for the next key in a mapping sequence, in milliseconds. If you press `<leader>` and then wait longer than this, Vim runs the single key action instead. Lower values make mappings feel faster. `ttimeoutlen` controls the wait for terminal key codes such as Esc.

## 89: How do you see where a mapping or option was set?

Use `:verbose`. For example, `:verbose map <leader>w` shows the mapping and the file and line where it was defined. `:verbose set tabstop?` shows the value of an option and where it was last set.

## 90: What is the difference between a package in the start and opt folders in a pack directory?

Plugins placed in `pack/<name>/start` are loaded at startup. Plugins in `pack/<name>/opt` stay on disk until you load them with `:packadd`. This is Vim's built in way to manage plugins without a plugin manager. Many people still use it for small local plugins.

## 91: How do you repeat a macro over many lines?

Use `:%normal @a` to run macro `a` on every line of the file. For a range, use the range before `normal`, as in `:2,20normal @a`. It is often more predictable than a count, because the macro runs once on each line in the range, and a failure on one line does not stop the others.

## 92: What is the :put command?

`:put` writes a register as new lines below the current line. `:put a` writes register `a`. Use `:put!` to insert above the line. It is useful when you collect text in several registers and want to paste them as lines.

## 93: How do you count matches of a pattern?

Use `:%s/pattern//gn`. The `n` flag reports the number of matches without changing the text. Use it before a real replace to see how many changes it will make.

## 94: How do you debug a slow or broken Neovim config?

Start Neovim with `--startuptime startup.log` to see where startup time goes. Use `:messages` to see errors, and `:checkhealth` for missing tools. For Lua errors, print values with `vim.print(value)` or run a single line with `:lua =vim.bo.filetype`.

## 95: How does lazy.nvim show what is slow?

Run `:Lazy profile` to see the time each plugin took to load. The Lazy UI also shows which plugins loaded at startup and which were loaded later by a trigger. Use this list to move expensive plugins to a lazy trigger.

## 96: What is the difference between :noautocmd and :silent?

`:noautocmd` runs a command without triggering autocommands, which can speed up scripts that change buffers many times. `:silent` hides the messages that a command would show, but it still runs the autocommands. They do not replace each other.

## 97: How do you check which key is mapped in Insert mode?

Use `:imap <key>` to list the Insert mode mappings for that key, or `:verbose imap <key>` to also see where it was set. For a single key in Lua, `vim.fn.maparg("<key>", "i", false, true)` returns a dictionary with the mapping details.

## 98: How do you set up a keymap that only works in one buffer?

Pass `buffer = true` or a buffer number in the options of `vim.keymap.set`. Keymaps set this way apply only to that buffer. Plugins often set buffer local keymaps in a `FileType` autocommand or in an `LspAttach` handler.

```lua
vim.keymap.set("n", "gd", vim.lsp.buf.definition, { buffer = 0, desc = "Go to definition" })
```

## 99: How do you attach keymaps only when a language server starts?

Create an autocommand for the `LspAttach` event. The callback receives `ev.buf`, which is the buffer the server attached to. Set buffer local keymaps there, so they do not appear in buffers where no server runs.

```lua
vim.api.nvim_create_autocmd("LspAttach", {
  group = vim.api.nvim_create_augroup("lsp-attach-keymaps", { clear = true }),
  callback = function(ev)
    local map = function(keys, fn, desc)
      vim.keymap.set("n", keys, fn, { buffer = ev.buf, desc = desc })
    end
    map("gd", vim.lsp.buf.definition, "Go to definition")
    map("<leader>rn", vim.lsp.buf.rename, "Rename symbol")
  end,
})
```

## 100: How do you install a formatter plugin and connect it to save?

Install a plugin such as conform.nvim with lazy.nvim, then give it a list of formatters per file type. Set `format_on_save` in its options, and the plugin runs the formatter on `BufWritePre`. This keeps formatter choice in one place, separate from the LSP setup.

```lua
{
  "stevearc/conform.nvim",
  event = "BufWritePre",
  opts = {
    formatters_by_ft = { lua = { "stylua" }, javascript = { "prettier" } },
    format_on_save = { timeout_ms = 2000, lsp_format = "fallback" },
  },
}
```

# Advanced Questions (101-150)

## 101: How does Neovim run jobs without blocking the editor?

Neovim uses libuv, a single threaded event loop, to watch files, sockets and child processes. Jobs run in the background, and their output comes back to the main loop as events. Your Lua callbacks run in that loop, so a slow callback makes the editor feel slow even though the job itself is async.

## 102: What is vim.system and how does it compare to jobstart?

`vim.system` (added in Neovim 0.10) runs an external command and calls a Lua function when it ends. It is simpler than `vim.fn.jobstart`, which uses callbacks for each output chunk and is more flexible for long running streams. For a one off command like `git rev-parse`, `vim.system` is the cleaner choice.

```lua
vim.system({ "git", "rev-parse", "--show-toplevel" }, { text = true }, function(obj)
  if obj.code == 0 then
    vim.schedule(function()
      vim.notify("Repo root: " .. vim.trim(obj.stdout))
    end)
  end
end)
```

## 103: Why does vim.schedule matter for callbacks from jobs or timers?

Callbacks from libuv, such as job output or timers, run in a fast event context. In that context you cannot call most API functions, and Neovim raises E5560 if you try. Wrap the body in `vim.schedule` or use `vim.schedule_wrap` so the work runs later in the main loop, where the API is safe.

## 104: How does the Neovim RPC API work?

Neovim listens for msgpack RPC messages on a socket or pipe. Any client can send a request, such as `nvim_buf_get_lines`, and Neovim sends back the result. This is how remote UIs, editor plugins and tools like `nvim --remote` control a running instance. You can list the sockets with `vim.fn.serverstart()` and see the address with `v:servername`.

## 105: How does require find Lua modules in Neovim?

Neovim adds the `lua/` folder of every directory in `runtimepath` to the Lua search path. A call like `require("config.keymaps")` looks for `lua/config/keymaps.lua` or `lua/config/keymaps/init.lua` in those folders. Modules are cached in `package.loaded`, so each file runs once per session.

## 106: What is vim.loader and when should you enable it?

`vim.loader` caches the compiled bytecode of Lua modules, so Neovim does not need to parse them on every startup. Call `vim.loader.enable()` at the top of `init.lua`. It helps most in configs with many modules, and the cache can be cleared with `:lua vim.loader.reset()` if a module seems stale.

## 107: How do you measure and reduce startup time?

Start with `nvim --startuptime startup.log` and read the times for each sourced file. Then move plugins to lazy triggers such as `event`, `cmd`, `ft` or `keys` in lazy.nvim. Avoid running slow commands at startup, like version checks or long shell calls, and move them into a deferred `vim.schedule` or a command the user runs on demand.

## 108: How do you profile a slow Vimscript or Lua function?

Use `:profile start profile.log`, then `:profile func *` and `:profile file *` to log every function and script. Run the slow action, then `:profile pause` and open the log. The log shows the total and self time of each function, so you can see where the time goes.

## 109: How do you keep Vim fast when opening very large files?

Several options help. Set `synmaxcol` to a small number so the regex syntax engine ignores very long lines. Turn off `syntax` or `foldmethod=expr` for huge files, and set `swapfile` and `undofile` to off if you don't need them. In Neovim you can also disable Treesitter for large buffers in the highlight config with a `disable` function.

## 110: How is Treesitter highlighting controlled with queries?

Highlight queries are `.scm` files in a `queries/<lang>/` folder inside `runtimepath`. Each query matches nodes in the syntax tree and attaches captures such as `@keyword` or `@function`. Neovim maps the captures to highlight groups, so you can override them in a colorscheme or in your own `queries` file.

```scheme
; queries/lua/highlights.scm
(function_declaration name: (identifier) @function)
```

## 111: How do you advertise client capabilities to a language server?

The client sends a capabilities table on initialize. Neovim builds the default with `vim.lsp.protocol.make_client_capabilities()`. Completion plugins like blink.cmp extend that table to say that they support snippets and extra completion features. Pass the result through the `capabilities` key in `vim.lsp.config`.

## 112: How does root directory detection work in vim.lsp.config?

The `root_markers` field lists files or folders such as `package.json` or `.git`. Neovim walks up from the buffer's file and uses the first folder that contains a marker as the root. For more control, `root_dir` can be a function that finds the root and reports it back with a callback. The root decides which client is reused for the buffer.

## 113: Can one buffer use more than one language server at once?

Yes. Each server enabled for a file type starts its own client, and every client attaches to the buffer. A typical example is a TypeScript server and a separate ESLint server. Diagnostics and code actions from both appear in the buffer, and each client keeps its own namespace in `vim.diagnostic`.

## 114: What is offset_encoding in LSP and why does it matter?

LSP positions are line and character pairs, and the character unit is set by the encoding. Servers usually use UTF-16 by default, while Neovim uses byte columns internally. Neovim negotiates `offset_encoding` with the server during initialization and converts the positions. If the conversion is wrong, cursor jumps and edits land on the wrong columns when a line has multibyte characters.

## 115: How do you read LSP diagnostics for one server only?

Each client writes its diagnostics to a namespace. Use `vim.diagnostic.get(bufnr, { namespace = ns })` to read only that namespace, where `ns` comes from `vim.lsp.diagnostic.get_namespace(client_id)` in older code. The `vim.diagnostic.get` call with no namespace returns the diagnostics from every source. Filtering by namespace helps when two servers report the same problem.

## 116: How do you write a health check for your own plugin?

Create `lua/<plugin>/health.lua` with a `check` function. Inside it, call `vim.health.start` for a section heading, then `vim.health.ok`, `vim.health.warn` or `vim.health.error` for each result, and `vim.health.info` for plain notes. Users then see your plugin in `:checkhealth <plugin>`.

```lua
local M = {}

function M.check()
  vim.health.start("my-plugin")
  if vim.fn.executable("rg") == 1 then
    vim.health.ok("ripgrep is installed")
  else
    vim.health.warn("ripgrep not found", { "Install ripgrep for faster search" })
  end
end

return M
```

## 117: What is the difference between vim.schedule and vim.defer_fn?

`vim.schedule` runs a function on the next pass of the main loop as soon as possible. `vim.defer_fn` waits for the given number of milliseconds and then runs the function. Use `vim.schedule` to leave the fast context, and `vim.defer_fn` when you want to delay work, such as a debounced refresh.

## 118: What causes the E5560 error and how do you fix it?

E5560 means you called a Neovim API function from a fast event context, such as a libuv callback for a file watcher or a job. The common fix is to wrap the callback body in `vim.schedule`. Before fixing, check that the code really runs in a callback and not in a normal autocommand.

## 119: How does Vim9 script differ from legacy Vimscript?

Vim9 script starts with `vim9script` and uses typed variables, `def` functions and `const`. Names are local to the script unless you export them, and it avoids a lot of the implicit behavior of legacy Vimscript. It also runs faster because the compiler can check types ahead of time. New plugins usually use Vim9 script, and legacy scripts still work.

```vim
vim9script

const greeting: string = "hello"

def Shout(word: string): string
  return toupper(word) .. "!"
enddef

echo Shout(greeting)
```

## 120: What are modelines and why are they a security risk?

A modeline is a comment near the start or end of a file that sets options, such as `vim: set ts=4:`. Opening a file from an untrusted source can change Vim's behavior because of its modeline. Older Vim versions had bugs where a crafted modeline ran commands. Set `nomodeline` in your config if you open files that you did not write, and keep Vim up to date.

## 121: How do you stop a project from running its own config code?

Neovim can load a `.nvim.lua` or `.nvimrc` file from the project folder when `exrc` is on. That is a risk when you open an unknown repo. Keep `exrc` off, or leave it on and approve the file with `:trust`, which Neovim added in 0.10. Some people load a project config only after they check the file by hand.

## 122: How do you pin and review plugins safely?

Pin each plugin to a tag or a commit in the spec, for example with `commit` or `version` in lazy.nvim. Commit the `lazy-lock.json` file so the versions stay the same on every machine. Read the code of new plugins before you install them, because a plugin runs Lua with the same rights as your editor.

## 123: How do you structure a large Neovim config?

Keep `init.lua` short. It should load core modules such as `config.options`, `config.keymaps` and `config.autocmds`, then set up the plugin manager. Put one plugin spec per file under `lua/plugins/`, and use `{ import = "plugins" }` in lazy.nvim to load them. This keeps each file small and makes it easy to remove a plugin.

## 124: How do lazy.nvim build hooks and dependencies work?

The `build` field runs a command or a Vim command after install or update, such as `build = ":TSUpdate"` for Treesitter or `build = "make"` for a native plugin. The `dependencies` field lists plugins that must be loaded first, and lazy.nvim loads them with the parent plugin when the trigger fires. Keep build steps short, because they run on every update.

## 125: How do you set global defaults for all language servers?

Use the wildcard name `"*"` in `vim.lsp.config`. The settings in that call apply to every server, and per server settings override them. This is a clean way to set shared values such as `capabilities` or a default `root_markers` list.

```lua
vim.lsp.config("*", {
  capabilities = require("blink.cmp").get_lsp_capabilities(),
})
```

## 126: What is an extmark and how is it different from a sign or a highlight?

An extmark is a marker in a buffer that moves with the text when lines are inserted or deleted. It can carry highlights, virtual text, signs and virtual lines. Plugins such as gitsigns and the LSP client use extmarks because their positions stay correct while you edit. Each extmark belongs to a namespace, so a plugin can clear only its own marks.

```lua
local ns = vim.api.nvim_create_namespace("my-hints")
vim.api.nvim_buf_set_extmark(0, ns, 0, 0, {
  virt_text = { { "<- first line", "Comment" } },
  virt_text_pos = "eol",
})
```

## 127: How do you open a floating window in Neovim?

Create a scratch buffer with `nvim_create_buf` and open it with `nvim_open_win`. Pass `relative = "editor"` or `"cursor"`, the position, the size and a border. Floating windows are used for hover docs, pickers and quick notes.

```lua
local buf = vim.api.nvim_create_buf(false, true)
vim.api.nvim_buf_set_lines(buf, 0, -1, false, { "Hello from a float" })
vim.api.nvim_open_win(buf, false, {
  relative = "editor",
  row = 2,
  col = 10,
  width = 30,
  height = 3,
  style = "minimal",
  border = "rounded",
})
```

## 128: What is the purpose of the plugin/, lua/, after/ and ftplugin/ folders?

They are standard places in a runtime path directory. `plugin/` files load at startup, so put global commands and mappings there, but keep them small. `lua/` holds modules you load with `require`. `after/` files load after the rest of the config, which lets you override a colorscheme or a plugin setting. `ftplugin/` holds per file type settings that load when a buffer gets that file type.

## 129: How does filetype detection work and how do you add a custom filetype?

Neovim checks the file name, the extension and the first line of the file. You can add your own rules with `vim.filetype.add`. This matters for LSP and Treesitter, because both pick the server and parser from the file type.

```lua
vim.filetype.add({
  extension = {
    tmpl = "html",
  },
  pattern = {
    [".*/hypr/.*%.conf"] = "hyprlang",
  },
})
```

## 130: What is autoload in Vim plugins?

Files in `autoload/` are loaded the first time one of their functions is called. A function named `foo#bar#baz()` lives in `autoload/foo/bar.vim`. This keeps startup fast because the code is not read until it is needed. Most big Vim plugins use this pattern.

## 131: How do you use Treesitter for folding?

Set `foldmethod` to `expr` and `foldexpr` to `v:lua.vim.treesitter.foldexpr()`. Folds then follow the syntax tree, so a function or a table folds as one block. Set `foldlevel` high enough to start with the folds open.

```lua
vim.opt.foldmethod = "expr"
vim.opt.foldexpr = "v:lua.vim.treesitter.foldexpr()"
vim.opt.foldlevel = 99
```

## 132: What are Treesitter text objects and how do you define one?

Treesitter text objects let you select a function, a class or an argument with a motion, such as `vaf` for a function. The nvim-treesitter-textobjects plugin provides them. You map a text object to a capture from a query file, so the selection follows the real structure of the code instead of counting braces.

## 133: How do you check which Treesitter node is under the cursor?

Run `:InspectTree` to see the whole tree in a split. In nvim-treesitter, `:Inspect` shows the highlight groups and captures at the cursor. In Lua, `vim.treesitter.get_node()` returns the node under the cursor, and `node:type()` gives its name.

## 134: How do you use vim.iter for list work?

`vim.iter` (added in Neovim 0.10) wraps a table or function so you can chain methods like `filter`, `map` and `totable`. It is a shorter way to write loops over lists and dictionaries.

```lua
local names = vim.iter(vim.lsp.get_clients())
  :filter(function(client) return client.name ~= "copilot" end)
  :map(function(client) return client.name end)
  :totable()
```

## 135: How does the completion menu work with the built-in LSP client?

Neovim 0.11 can turn on built-in completion for a server with `vim.lsp.completion.enable`. Most users still use a plugin such as blink.cmp or nvim-cmp, because those plugins add fuzzy matching, snippets and sources that the built-in version does not have. The built-in version is a good option for a small setup with no extra plugins.

## 136: What does vim.lsp.inlay_hint do?

It shows inlay hints, which are small labels that the server adds to the buffer, such as parameter names or inferred types. Turn it on with `vim.lsp.inlay_hint.enable(true)`, which applies to all buffers, or pass a buffer filter to limit it. Hints are only shown when the server supports them.

## 137: How do you handle a language server that crashes or hangs?

Run `:checkhealth vim.lsp` to see the active clients and any config problems. `vim.lsp.get_log_path()` returns the path of the LSP log file, which you can open to read the server output. A missing executable, a wrong `root_markers` list or a bad `root_dir` function are the most common causes. If you use nvim-lspconfig, its `:LspInfo` and `:LspRestart` commands do the same job.

## 138: How do you turn a language server on or off without editing your config?

Call `vim.lsp.enable(name, false)` to turn a server off. Calling it again with `true` turns it back on. You can also stop a running client with `vim.lsp.stop_client(client_id)` and reopen the buffer. Check `:help vim.lsp.enable()` in your version to confirm the exact behavior.

## 139: How do you keep the Neovim config portable across machines?

Keep the config in git and avoid absolute paths. Use `vim.fn.stdpath` for directories, and check with `vim.fn.executable` before you call an external tool. Keep machine specific settings in a file that is not committed, and load it only when it exists with `pcall(require, "local")`.

## 140: How do you test a Neovim plugin?

Run headless Neovim in CI with `nvim --headless` and a test runner. The mini.test module and plenary.nvim's busted runner (`PlenaryBustedDirectory`) are common choices. Write each test as a Lua file that calls `describe` and `it`, then run the suite in a fresh Neovim process so that state from one test does not leak into the next.

## 141: How do you set a highlight group in Lua?

Use `vim.api.nvim_set_hl` with the group name and a table of attributes. Use `link` to make one group point to another. Set highlights after the colorscheme loads, because a colorscheme change clears groups you defined earlier. A common way to do that is a `ColorScheme` autocommand.

```lua
vim.api.nvim_create_autocmd("ColorScheme", {
  callback = function()
    vim.api.nvim_set_hl(0, "CursorLineNr", { fg = "#ffcc66", bold = true })
    vim.api.nvim_set_hl(0, "MyHint", { link = "Comment" })
  end,
})
```

## 142: What is vim.uv and why is it in the config?

`vim.uv` gives Lua access to libuv functions for files, timers, pipes and processes. Neovim 0.10 exposes it as `vim.uv`, and older configs use `vim.loop`, which is the same API. Use `vim.uv` in new code, for example `vim.uv.fs_stat` to check whether a path exists.

## 143: How do you use the exrc and secure options?

`exrc` lets Neovim read a `.nvim.lua` or `.exrc` file from the current directory. `secure` blocks risky commands in those files, such as shell commands and writes. Neovim 0.10 added the `:trust` command so you can approve a project file once. Turn `exrc` on only when you know the project files are safe.

## 144: What is the difference between a buffer-local option and a window-local option?

Some options belong to the buffer, such as `filetype`, `tabstop` and `shiftwidth`. Others belong to the window, such as `number`, `wrap` and `foldmethod`. A window can show a buffer with its own window options, so two splits of the same file can have different line numbers. Use `vim.bo` and `vim.wo` to set them from Lua.

## 145: How do you write a :help page for your own plugin?

Put a file in `doc/` with a name like `myplugin.txt`. Use the help file format with a header line that has the plugin name and a tag like `*myplugin.txt*`, then use `|tag|` links inside the file. Run `:helptags ALL` or let the plugin manager do it, so that `:help myplugin` works.

## 146: How do you handle a plugin that needs a Node or Python provider?

Neovim has providers for Node, Python and Ruby, which plugins use for remote plugins and some features. Check them with `:checkhealth provider`. Install the package for each provider in its own environment and set `g:python3_host_prog` or the Neovim host setting to the path. Keep these environments separate from your project so the editor does not pull in project dependencies.

## 147: How do you reduce repeated work when a plugin runs on every keystroke?

Use debounce or throttle. Store a timer with `vim.uv.new_timer`, restart it on each change, and run the work only after the typing stops. Also avoid heavy work in `TextChangedI`, and use `vim.schedule` when the work needs the API. This keeps the editor responsive while the work still happens after typing.

## 148: What is the best way to measure runtime cost inside a Lua function?

Use `vim.uv.hrtime` before and after the code, then convert the difference to milliseconds. This is more precise than `os.time`, and it does not depend on the system clock. Print the result with `vim.notify` or write it to a log file. Measure in a loop with many runs, because a single run is noisy.

```lua
local start = vim.uv.hrtime()
-- work here
local elapsed_ms = (vim.uv.hrtime() - start) / 1e6
vim.notify(string.format("took %.2f ms", elapsed_ms))
```

## 149: Why might a macro behave differently when recorded and replayed?

Macros record keys, not intent. A search that finds a different match, a count that changes, or a line that is shorter than before can send the macro to a different place. Use motions that work from the start of the line, avoid `:s` patterns that depend on the cursor, and test the macro on a few lines before you run it on the whole file.

## 150: When would you choose Neovim over Vim, and what are the trade-offs?

Choose Neovim when you want Lua config, the built in LSP client, Treesitter and a large set of plugins built around them. Choose Vim when you need the same editor on a server where Neovim is not packaged, or you want a stable base with a long history of compatibility. The trade-offs are the learning curve for Lua, the plugin ecosystem split and the need to keep up with Neovim releases, which move faster than Vim.
