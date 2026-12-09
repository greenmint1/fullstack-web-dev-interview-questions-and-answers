# tmux and Terminal Productivity Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers: 50 easy, 50 moderate and 50 advanced. It covers tmux (sessions, windows, panes, the prefix key, config files, copy mode, plugins and remote sessions) and the shell tools that make a terminal faster, such as zsh and bash config, fzf, ripgrep, fd, jq, direnv, job control and dotfiles. The answers describe current tmux 3.x behavior and modern zsh and bash.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is tmux and why would you use it?](#1-what-is-tmux-and-why-would-you-use-it)
- [2: What is the difference between a session, a window and a pane?](#2-what-is-the-difference-between-a-session-a-window-and-a-pane)
- [3: How do you start a new named tmux session?](#3-how-do-you-start-a-new-named-tmux-session)
- [4: How do you detach from a session and come back to it later?](#4-how-do-you-detach-from-a-session-and-come-back-to-it-later)
- [5: What is the tmux prefix key?](#5-what-is-the-tmux-prefix-key)
- [6: How do you split a window into panes?](#6-how-do-you-split-a-window-into-panes)
- [7: How do you move between panes?](#7-how-do-you-move-between-panes)
- [8: How do you create, switch and close windows?](#8-how-do-you-create-switch-and-close-windows)
- [9: How do you rename a window or a session?](#9-how-do-you-rename-a-window-or-a-session)
- [10: How do you list sessions and attach to one?](#10-how-do-you-list-sessions-and-attach-to-one)
- [11: What does zoom do in tmux?](#11-what-does-zoom-do-in-tmux)
- [12: How do you open the tmux command prompt?](#12-how-do-you-open-the-tmux-command-prompt)
- [13: How do you close a pane, a window or a session?](#13-how-do-you-close-a-pane-a-window-or-a-session)
- [14: What is the tmux config file and where does tmux read it?](#14-what-is-the-tmux-config-file-and-where-does-tmux-read-it)
- [15: How do you reload the config without restarting tmux?](#15-how-do-you-reload-the-config-without-restarting-tmux)
- [16: How do you change the prefix key from Ctrl-b to Ctrl-a?](#16-how-do-you-change-the-prefix-key-from-ctrl-b-to-ctrl-a)
- [17: How do you turn on mouse support in tmux?](#17-how-do-you-turn-on-mouse-support-in-tmux)
- [18: How can you see which keys are bound in tmux?](#18-how-can-you-see-which-keys-are-bound-in-tmux)
- [19: What is copy mode and how do you enter it?](#19-what-is-copy-mode-and-how-do-you-enter-it)
- [20: How do you select and copy text in copy mode?](#20-how-do-you-select-and-copy-text-in-copy-mode)
- [21: What does the status bar show by default?](#21-what-does-the-status-bar-show-by-default)
- [22: How do you change what the status bar shows?](#22-how-do-you-change-what-the-status-bar-shows)
- [23: What does the -d flag do in tmux new-session?](#23-what-does-the--d-flag-do-in-tmux-new-session)
- [24: What is a shell alias?](#24-what-is-a-shell-alias)
- [25: What is shell history and how do you search it?](#25-what-is-shell-history-and-how-do-you-search-it)
- [26: What is the difference between zsh and bash?](#26-what-is-the-difference-between-zsh-and-bash)
- [27: What is the difference between .zprofile and .zshrc, or between .bash_profile and .bashrc?](#27-what-is-the-difference-between-zprofile-and-zshrc-or-between-bash_profile-and-bashrc)
- [28: How do you define an alias in zsh or bash?](#28-how-do-you-define-an-alias-in-zsh-or-bash)
- [29: How do you rerun the last command?](#29-how-do-you-rerun-the-last-command)
- [30: What does Ctrl-r do in the shell?](#30-what-does-ctrl-r-do-in-the-shell)
- [31: What do Ctrl-c, Ctrl-z and Ctrl-d do?](#31-what-do-ctrl-c-ctrl-z-and-ctrl-d-do)
- [32: What is job control in a shell?](#32-what-is-job-control-in-a-shell)
- [33: How do you use the jobs, fg and bg commands?](#33-how-do-you-use-the-jobs-fg-and-bg-commands)
- [34: What is fzf?](#34-what-is-fzf)
- [35: How do you set up fzf key bindings in zsh?](#35-how-do-you-set-up-fzf-key-bindings-in-zsh)
- [36: What is ripgrep and how is it different from grep?](#36-what-is-ripgrep-and-how-is-it-different-from-grep)
- [37: How do you search for a text pattern with line numbers using ripgrep?](#37-how-do-you-search-for-a-text-pattern-with-line-numbers-using-ripgrep)
- [38: What is fd and how is it different from find?](#38-what-is-fd-and-how-is-it-different-from-find)
- [39: How do you find files by extension with fd?](#39-how-do-you-find-files-by-extension-with-fd)
- [40: What is jq and what does a basic filter look like?](#40-what-is-jq-and-what-does-a-basic-filter-look-like)
- [41: How do you print a raw string from jq without the quotes?](#41-how-do-you-print-a-raw-string-from-jq-without-the-quotes)
- [42: What is direnv?](#42-what-is-direnv)
- [43: What is the .envrc file and why do you have to run direnv allow?](#43-what-is-the-envrc-file-and-why-do-you-have-to-run-direnv-allow)
- [44: What is a dotfile and why should you keep your dotfiles in git?](#44-what-is-a-dotfile-and-why-should-you-keep-your-dotfiles-in-git)
- [45: What does Ctrl-l do in the terminal?](#45-what-does-ctrl-l-do-in-the-terminal)
- [46: What do Ctrl-a and Ctrl-e do on the command line?](#46-what-do-ctrl-a-and-ctrl-e-do-on-the-command-line)
- [47: What do Ctrl-u, Ctrl-k and Ctrl-w do?](#47-what-do-ctrl-u-ctrl-k-and-ctrl-w-do)
- [48: What does cd - do?](#48-what-does-cd---do)
- [49: What does !$ mean in the shell?](#49-what-does--mean-in-the-shell)
- [50: What is a shell function and how is it different from an alias?](#50-what-is-a-shell-function-and-how-is-it-different-from-an-alias)

### Moderate Questions (51-100)

- [51: Which tmux options are most useful to set in a starter config?](#51-which-tmux-options-are-most-useful-to-set-in-a-starter-config)
- [52: Why does tmux delay the Escape key, and how do you fix it?](#52-why-does-tmux-delay-the-escape-key-and-how-do-you-fix-it)
- [53: How do you start window and pane numbers at 1 instead of 0?](#53-how-do-you-start-window-and-pane-numbers-at-1-instead-of-0)
- [54: How do you copy text from tmux copy mode to the macOS clipboard?](#54-how-do-you-copy-text-from-tmux-copy-mode-to-the-macos-clipboard)
- [55: How do you turn on vi keys in copy mode and bind selection keys?](#55-how-do-you-turn-on-vi-keys-in-copy-mode-and-bind-selection-keys)
- [56: How do you make new panes open in the current folder?](#56-how-do-you-make-new-panes-open-in-the-current-folder)
- [57: How do you make a new window keep the current path?](#57-how-do-you-make-a-new-window-keep-the-current-path)
- [58: What do default-terminal and the RGB terminal feature do?](#58-what-do-default-terminal-and-the-rgb-terminal-feature-do)
- [59: What is TPM and how do you install it?](#59-what-is-tpm-and-how-do-you-install-it)
- [60: How do you update and remove TPM plugins?](#60-how-do-you-update-and-remove-tpm-plugins)
- [61: What does tmux-resurrect save and how do you restore it?](#61-what-does-tmux-resurrect-save-and-how-do-you-restore-it)
- [62: How does tmux-continuum work with tmux-resurrect?](#62-how-does-tmux-continuum-work-with-tmux-resurrect)
- [63: How do you create a dev layout from a shell script?](#63-how-do-you-create-a-dev-layout-from-a-shell-script)
- [64: How do you run a command in a pane from a script?](#64-how-do-you-run-a-command-in-a-pane-from-a-script)
- [65: How do you make a tmux setup script safe to run twice?](#65-how-do-you-make-a-tmux-setup-script-safe-to-run-twice)
- [66: How do you target a specific session, window or pane?](#66-how-do-you-target-a-specific-session-window-or-pane)
- [67: What does synchronize-panes do and when is it useful?](#67-what-does-synchronize-panes-do-and-when-is-it-useful)
- [68: How do you show pane titles on the pane borders?](#68-how-do-you-show-pane-titles-on-the-pane-borders)
- [69: How do you keep a remote tmux session running over SSH?](#69-how-do-you-keep-a-remote-tmux-session-running-over-ssh)
- [70: What is the difference between tmux new -A and tmux attach?](#70-what-is-the-difference-between-tmux-new--a-and-tmux-attach)
- [71: What does mosh add when you run tmux on a remote server?](#71-what-does-mosh-add-when-you-run-tmux-on-a-remote-server)
- [72: How does OSC 52 let a remote tmux copy text to your local clipboard?](#72-how-does-osc-52-let-a-remote-tmux-copy-text-to-your-local-clipboard)
- [73: What is display-popup and where is it useful?](#73-what-is-display-popup-and-where-is-it-useful)
- [74: What problems come up with nested tmux, and how do you handle them?](#74-what-problems-come-up-with-nested-tmux-and-how-do-you-handle-them)
- [75: How do you make fzf use fd and show file previews?](#75-how-do-you-make-fzf-use-fd-and-show-file-previews)
- [76: Which zsh history options are worth setting?](#76-which-zsh-history-options-are-worth-setting)
- [77: How do you set up bash history to behave like that?](#77-how-do-you-set-up-bash-history-to-behave-like-that)
- [78: How do you edit a long command in your editor in zsh?](#78-how-do-you-edit-a-long-command-in-your-editor-in-zsh)
- [79: What does compinit do?](#79-what-does-compinit-do)
- [80: What do AUTO_CD and AUTO_PUSHD do in zsh?](#80-what-do-auto_cd-and-auto_pushd-do-in-zsh)
- [81: What is zoxide and how do you set it up?](#81-what-is-zoxide-and-how-do-you-set-it-up)
- [82: How do you turn on vi key bindings in the shell?](#82-how-do-you-turn-on-vi-key-bindings-in-the-shell)
- [83: How do you bind a key to a zsh function?](#83-how-do-you-bind-a-key-to-a-zsh-function)
- [84: How do you pick a git branch with fzf?](#84-how-do-you-pick-a-git-branch-with-fzf)
- [85: How do you stop processes with fzf?](#85-how-do-you-stop-processes-with-fzf)
- [86: How do you store default ripgrep options?](#86-how-do-you-store-default-ripgrep-options)
- [87: How do you search hidden or ignored files with ripgrep?](#87-how-do-you-search-hidden-or-ignored-files-with-ripgrep)
- [88: What is the difference between fd -x and fd -X?](#88-what-is-the-difference-between-fd--x-and-fd--x)
- [89: How do you filter an array in jq?](#89-how-do-you-filter-an-array-in-jq)
- [90: How do you pass a shell variable into jq safely?](#90-how-do-you-pass-a-shell-variable-into-jq-safely)
- [91: How do you update a JSON file with jq without corrupting it?](#91-how-do-you-update-a-json-file-with-jq-without-corrupting-it)
- [92: How do you use direnv for Python and for .env files?](#92-how-do-you-use-direnv-for-python-and-for-env-files)
- [93: Why does a background job stop when you close the terminal?](#93-why-does-a-background-job-stop-when-you-close-the-terminal)
- [94: How do you wait for a background job in a shell script?](#94-how-do-you-wait-for-a-background-job-in-a-shell-script)
- [95: How do you keep dotfiles in a bare git repository?](#95-how-do-you-keep-dotfiles-in-a-bare-git-repository)
- [96: What is GNU Stow and how do you use it for dotfiles?](#96-what-is-gnu-stow-and-how-do-you-use-it-for-dotfiles)
- [97: What does stty -ixon do, and why do people run it?](#97-what-does-stty--ixon-do-and-why-do-people-run-it)
- [98: How do you search inside tmux copy mode?](#98-how-do-you-search-inside-tmux-copy-mode)
- [99: How do you choose the default shell for new tmux windows?](#99-how-do-you-choose-the-default-shell-for-new-tmux-windows)
- [100: How do you make tmux resize keys repeat without pressing the prefix each time?](#100-how-do-you-make-tmux-resize-keys-repeat-without-pressing-the-prefix-each-time)

### Advanced Questions (101-150)

- [101: How is the tmux server organized, and what do clients do?](#101-how-is-the-tmux-server-organized-and-what-do-clients-do)
- [102: Where does tmux keep its socket, and what do -L and -S change?](#102-where-does-tmux-keep-its-socket-and-what-do--l-and--s-change)
- [103: What happens to running programs when the tmux server exits?](#103-what-happens-to-running-programs-when-the-tmux-server-exits)
- [104: What is a tmux hook and how do you use set-hook?](#104-what-is-a-tmux-hook-and-how-do-you-use-set-hook)
- [105: How do formats and conditionals work in tmux configuration?](#105-how-do-formats-and-conditionals-work-in-tmux-configuration)
- [106: What does pipe-pane do, and how can you use it to log output?](#106-what-does-pipe-pane-do-and-how-can-you-use-it-to-log-output)
- [107: How do you read pane content from a script with capture-pane?](#107-how-do-you-read-pane-content-from-a-script-with-capture-pane)
- [108: What is tmux control mode?](#108-what-is-tmux-control-mode)
- [109: How do you make a tmux config depend on the machine or on an optional file?](#109-how-do-you-make-a-tmux-config-depend-on-the-machine-or-on-an-optional-file)
- [110: Why is SSH_AUTH_SOCK sometimes wrong inside tmux?](#110-why-is-ssh_auth_sock-sometimes-wrong-inside-tmux)
- [111: How do you share one tmux session between two users?](#111-how-do-you-share-one-tmux-session-between-two-users)
- [112: How do you measure why a zsh shell starts slowly?](#112-how-do-you-measure-why-a-zsh-shell-starts-slowly)
- [113: How do you speed up a slow shell startup?](#113-how-do-you-speed-up-a-slow-shell-startup)
- [114: Which startup files run for a non-interactive ssh command?](#114-which-startup-files-run-for-a-non-interactive-ssh-command)
- [115: How does job control decide which process receives keyboard input?](#115-how-does-job-control-decide-which-process-receives-keyboard-input)
- [116: What is SIGWINCH and why do programs misdraw after a resize?](#116-what-is-sigwinch-and-why-do-programs-misdraw-after-a-resize)
- [117: How does fzf run a preview, and what should you watch for?](#117-how-does-fzf-run-a-preview-and-what-should-you-watch-for)
- [118: How does ripgrep stay fast on large trees?](#118-how-does-ripgrep-stay-fast-on-large-trees)
- [119: How do you process a huge JSON file with jq without loading it all?](#119-how-do-you-process-a-huge-json-file-with-jq-without-loading-it-all)
- [120: How does direnv decide whether to trust an .envrc file?](#120-how-does-direnv-decide-whether-to-trust-an-envrc-file)
- [121: What are the trade-offs between GNU Stow, a bare git repository and chezmoi for dotfiles?](#121-what-are-the-trade-offs-between-gnu-stow-a-bare-git-repository-and-chezmoi-for-dotfiles)
- [122: How do you keep secrets out of a dotfiles repository?](#122-how-do-you-keep-secrets-out-of-a-dotfiles-repository)
- [123: How do you handle one config that must work on several machines?](#123-how-do-you-handle-one-config-that-must-work-on-several-machines)
- [124: How do you debug a tmux config that does not behave as expected?](#124-how-do-you-debug-a-tmux-config-that-does-not-behave-as-expected)
- [125: What does a slow status line cost, and how do you keep it fast?](#125-what-does-a-slow-status-line-cost-and-how-do-you-keep-it-fast)
- [126: What goes wrong when you ssh to a server that lacks the tmux-256color terminfo entry?](#126-what-goes-wrong-when-you-ssh-to-a-server-that-lacks-the-tmux-256color-terminfo-entry)
- [127: What does allow-passthrough do?](#127-what-does-allow-passthrough-do)
- [128: How does window-size affect a session with several clients?](#128-how-does-window-size-affect-a-session-with-several-clients)
- [129: How do you use key tables to get different bindings in different contexts?](#129-how-do-you-use-key-tables-to-get-different-bindings-in-different-contexts)
- [130: Why do root key bindings sometimes break nested applications?](#130-why-do-root-key-bindings-sometimes-break-nested-applications)
- [131: How do you build a repeatable test for a tmux script?](#131-how-do-you-build-a-repeatable-test-for-a-tmux-script)
- [132: When would you pick tmux over screen or zellij, and what do you give up?](#132-when-would-you-pick-tmux-over-screen-or-zellij-and-what-do-you-give-up)
- [133: How do you clean up a tmux session that a script created?](#133-how-do-you-clean-up-a-tmux-session-that-a-script-created)
- [134: How do you pick a tmux session with fzf and switch to it?](#134-how-do-you-pick-a-tmux-session-with-fzf-and-switch-to-it)
- [135: How do you run a command in every window of every session?](#135-how-do-you-run-a-command-in-every-window-of-every-session)
- [136: What does the exec builtin do in a launcher script?](#136-what-does-the-exec-builtin-do-in-a-launcher-script)
- [137: How do the precmd and preexec hooks work in zsh and bash?](#137-how-do-the-precmd-and-preexec-hooks-work-in-zsh-and-bash)
- [138: What is the difference between a bind in the prefix table and a bind with -n?](#138-what-is-the-difference-between-a-bind-in-the-prefix-table-and-a-bind-with--n)
- [139: How do you get a clean command history for shared or sensitive work?](#139-how-do-you-get-a-clean-command-history-for-shared-or-sensitive-work)
- [140: How would you set up the same terminal on a new Mac?](#140-how-would-you-set-up-the-same-terminal-on-a-new-mac)
- [141: Why might tmux sessions disappear after you log out of a Linux server?](#141-why-might-tmux-sessions-disappear-after-you-log-out-of-a-linux-server)
- [142: What does the prefix key do when you nest a second tmux session over SSH?](#142-what-does-the-prefix-key-do-when-you-nest-a-second-tmux-session-over-ssh)
- [143: How do you debug a shell key binding that does nothing?](#143-how-do-you-debug-a-shell-key-binding-that-does-nothing)
- [144: How does fzf find and cache its input, and why does large input get slow?](#144-how-does-fzf-find-and-cache-its-input-and-why-does-large-input-get-slow)
- [145: How do you make a command history search in fzf show each command once?](#145-how-do-you-make-a-command-history-search-in-fzf-show-each-command-once)
- [146: Which parts of a jq filter cost the most when you run it on a big file?](#146-which-parts-of-a-jq-filter-cost-the-most-when-you-run-it-on-a-big-file)
- [147: How does jq compare with yq or gron for working with structured data?](#147-how-does-jq-compare-with-yq-or-gron-for-working-with-structured-data)
- [148: Why does a new direnv setting not show up in a pane that is already open?](#148-why-does-a-new-direnv-setting-not-show-up-in-a-pane-that-is-already-open)
- [149: How would you explain the difference between a login shell and an interactive shell to a new teammate?](#149-how-would-you-explain-the-difference-between-a-login-shell-and-an-interactive-shell-to-a-new-teammate)
- [150: What makes a terminal setup productive for a team, and what should stay out of the shared config?](#150-what-makes-a-terminal-setup-productive-for-a-team-and-what-should-stay-out-of-the-shared-config)

---

# Easy Questions (1-50)

## 1: What is tmux and why would you use it?

tmux is a terminal multiplexer. It runs inside a terminal window and lets you open several shell sessions, split the screen into panes and keep work running after you close the terminal app. The tmux server keeps the processes alive in the background, so a dropped SSH connection does not kill a long build or a running editor. Many developers use it mostly on remote servers.

## 2: What is the difference between a session, a window and a pane?

A session is a named group of windows that the tmux server keeps running. A window is one full-screen view inside a session, similar to a tab in a browser. A pane is a split region inside a window, and each pane runs its own shell.

```bash
# one session named "work" that holds one window with one pane
tmux new-session -s work
```

## 3: How do you start a new named tmux session?

Run `tmux new-session -s work` (the short form `tmux new -s work` also works). The `-s` flag sets the session name. Without a name, tmux uses a number such as 0 or 1, and names are much easier to manage when you have several sessions open.

## 4: How do you detach from a session and come back to it later?

Press the prefix key followed by `d`, which by default is Ctrl-b then d. The session keeps running on the server while you are outside it. Reattach with `tmux attach -t work`, or `tmux a -t work` for the short form.

## 5: What is the tmux prefix key?

The prefix is a key you press first, before a tmux command key. By default it is Ctrl-b. When tmux sees the prefix, it treats the next key as a tmux command instead of sending it to the shell. For example, Ctrl-b c creates a new window.

## 6: How do you split a window into panes?

Press Ctrl-b then `%` to split the pane into a left and right pair. Press Ctrl-b then `"` (double quote) to split it into a top and bottom pair. From the command line, `tmux split-window -h` makes a side by side split and `tmux split-window -v` makes a stacked split.

## 7: How do you move between panes?

Press Ctrl-b and then an arrow key to move in that direction. Ctrl-b followed by `o` cycles through the panes in order. Ctrl-b followed by `q` shows a number on each pane, and pressing that number jumps to it. If mouse support is on, clicking a pane also selects it.

## 8: How do you create, switch and close windows?

Ctrl-b c creates a new window. Ctrl-b n and Ctrl-b p move to the next and previous window, and Ctrl-b with a number jumps to that window index. Ctrl-b w opens a list of windows to choose from. Ctrl-b & closes the current window after asking for confirmation.

## 9: How do you rename a window or a session?

Press Ctrl-b then `,` (comma) to rename the current window, and Ctrl-b then `$` to rename the current session. From the shell you can run `tmux rename-window -t work:1 api` or `tmux rename-session -t work backend`. Good names make it easier to find things in the window list.

## 10: How do you list sessions and attach to one?

Run `tmux ls` to list all sessions on the server, with their window counts and creation times. Run `tmux attach -t work` to attach to the session named work. If only one session exists, `tmux attach` with no target is enough.

## 11: What does zoom do in tmux?

Ctrl-b then `z` toggles zoom on the current pane. The pane fills the whole window, and the other panes keep running in the background. Press the same keys again to bring back the old layout. It is useful for reading a long log or typing in a small pane for a moment.

## 12: How do you open the tmux command prompt?

Press Ctrl-b then `:` (colon). A prompt appears at the bottom of the screen where you can type any tmux command, such as `new-window` or `set -g mouse on`. Tab completion works in this prompt, and it is a quick way to test a setting before you add it to the config file.

## 13: How do you close a pane, a window or a session?

Typing `exit` in a pane's shell closes that pane, and when the last pane in a window closes, the window closes too. Ctrl-b then `x` kills the current pane after a confirmation. To remove a whole session from the command line, use `tmux kill-session -t work`. `tmux kill-server` stops tmux and every session on it.

## 14: What is the tmux config file and where does tmux read it?

The config file holds the settings and key bindings that tmux loads at startup. The usual location is `~/.tmux.conf`. Newer tmux versions also read `~/.config/tmux/tmux.conf`. Lines in the file are normal tmux commands, such as `set -g` to change an option and `bind` to add a key binding.

## 15: How do you reload the config without restarting tmux?

Run `tmux source-file ~/.tmux.conf` from a shell outside tmux, or run `source-file ~/.tmux.conf` at the command prompt inside tmux (Ctrl-b then `:`). Existing sessions pick up the new settings right away. A common habit is to bind a key in the config so that reloading takes one keystroke.

## 16: How do you change the prefix key from Ctrl-b to Ctrl-a?

Put these lines in the config file and reload it:

```conf
# ~/.tmux.conf
unbind C-b
set -g prefix C-a
bind C-a send-prefix
```

The `send-prefix` line lets you send a real Ctrl-a to the shell by pressing Ctrl-a twice. Without it, you could not use Ctrl-a in programs like Emacs or bash line editing when tmux is running.

## 17: How do you turn on mouse support in tmux?

Add `set -g mouse on` to the config file. Mouse support lets you click to select a pane or a window, drag borders to resize panes and scroll with the wheel, which enters copy mode. Many terminals need you to hold Shift while selecting text with the mouse, because tmux now captures the mouse events.

## 18: How can you see which keys are bound in tmux?

Run `tmux list-keys` in a shell to print every binding with its table name. Inside tmux, Ctrl-b then `?` opens a key list you can scroll through. To check one table, such as the copy mode keys, use `tmux list-keys -T copy-mode-vi`.

## 19: What is copy mode and how do you enter it?

Copy mode lets you move a cursor through the scrollback history of a pane, select text and copy it. Press Ctrl-b then `[` to enter it. Scroll with the arrow keys, Page Up and Page Down, or the mouse wheel. Press `q` to leave copy mode and return to the normal shell.

## 20: How do you select and copy text in copy mode?

With the default emacs-style keys, Space starts a selection and Enter copies it and leaves copy mode. If you set `mode-keys` to `vi`, press `v` to start a selection and `y` to copy it. Press Ctrl-b then `]` to paste the most recent tmux buffer into the current pane.

## 21: What does the status bar show by default?

The status bar sits at the bottom of the screen. By default it shows the session name, a list of windows with their index and name, the host name and the time. The current window is marked with `*`, the last window used is marked with `-`, and a zoomed window shows `Z`.

## 22: How do you change what the status bar shows?

Set the `status-left` and `status-right` options in the config file. For example, this line shows the host name and the time on the right:

```conf
set -g status-right '#H %H:%M'
```

The `#H` part is replaced by the host name, and `%H:%M` is a time format. You can also change the colors with `status-style` and how often it refreshes with `status-interval`.

## 23: What does the -d flag do in tmux new-session?

The `-d` flag creates the session in the background without attaching to it. This is handy in scripts, where you create a session first and attach later. For example, `tmux new-session -d -s build` makes the session, and `tmux attach -t build` opens it when you need it.

## 24: What is a shell alias?

An alias is a short name that the shell replaces with a longer command when you type it as the first word. For example, `alias ll='ls -lah'` makes `ll` run `ls -lah`. Aliases cannot take arguments in the middle of the command, so use a function when you need that.

## 25: What is shell history and how do you search it?

Shell history is the list of commands you have run, saved to a file such as `~/.zsh_history` or `~/.bash_history`. Pressing the Up arrow steps back through the list one command at a time. Pressing Ctrl-r starts a reverse search, where you type part of an old command and the shell finds the newest match.

## 26: What is the difference between zsh and bash?

Both are shells that run commands and offer scripting, history and line editing. Bash is the default shell on many Linux systems, and zsh has been the default on macOS since macOS Catalina. Zsh has better completion, themes and plugin support out of the box, but scripts written for bash may need changes to run in zsh.

## 27: What is the difference between .zprofile and .zshrc, or between .bash_profile and .bashrc?

The profile file runs once, when you log in to a login shell. The rc file runs every time you open an interactive shell, including each new terminal tab or pane. Put PATH and environment variables in the profile file, and put aliases, prompts and key bindings in the rc file, so they are set for every shell.

## 28: How do you define an alias in zsh or bash?

Add the alias to your rc file, then open a new shell or run `source ~/.zshrc`. For example:

```bash
# ~/.zshrc or ~/.bashrc
alias gs='git status -sb'
alias ll='ls -lah'
```

To see what a name expands to, run `type gs`. The output shows whether the name is an alias, a function or a program.

## 29: How do you rerun the last command?

Press the Up arrow and Enter, or type `!!` and press Enter. The `!!` shortcut is useful after you forgot `sudo`, because `sudo !!` runs the previous command again with sudo. Both zsh and bash support it.

## 30: What does Ctrl-r do in the shell?

Ctrl-r starts a reverse incremental search through your history. Type a few characters from the command you want, and the shell shows the newest match. Press Ctrl-r again to move to an older match, and press Enter to run it or Right arrow to edit it first. With fzf installed, Ctrl-r opens a fuzzy finder over the same history.

## 31: What do Ctrl-c, Ctrl-z and Ctrl-d do?

Ctrl-c sends the interrupt signal (SIGINT) to the running program, which usually stops it. Ctrl-z sends the stop signal (SIGTSTP), which pauses the program so you can resume it later with `fg` or `bg`. Ctrl-d sends an end of file signal, and on an empty line it closes the shell.

## 32: What is job control in a shell?

Job control lets you run several programs from one shell and move them between the foreground and the background. Adding `&` to the end of a command starts it in the background. The `jobs` command lists the jobs in the current shell, and `fg` and `bg` move a job to the foreground or the background.

## 33: How do you use the jobs, fg and bg commands?

Suppose you started a long server with Ctrl-z. Run `jobs` to see it with its job number, then `bg %1` to let it keep running in the background, and `fg %1` to bring it back. The `%` before the number refers to a job, not a process ID. Use `kill %1` to stop job 1.

```bash
sleep 300 &      # start in the background
jobs             # list jobs in this shell
fg %1            # bring job 1 to the foreground
```

## 34: What is fzf?

fzf is a general purpose fuzzy finder for the terminal. It reads a list of lines from standard input, shows an interactive filter, and prints the line you pick. Because it works on any list, you can use it with files, command history, git branches or process lists. For example, `ls | fzf` lets you choose one file from the list.

## 35: How do you set up fzf key bindings in zsh?

Newer fzf versions can print the shell integration for you. Add this line to `~/.zshrc`:

```bash
# ~/.zshrc
eval "$(fzf --zsh)"
```

For bash, use `eval "$(fzf --bash)"` in `~/.bashrc`. You then get Ctrl-t to pick files, Ctrl-r to search history and Alt-c to jump to a directory. Check that your fzf version supports these flags before you add the line.

## 36: What is ripgrep and how is it different from grep?

ripgrep is a command line search tool, run as `rg`, that searches file contents recursively. It is usually much faster than grep on large code trees. By default it respects `.gitignore`, skips hidden files and skips binary files, which saves a lot of noise. grep is available on every system, but it does not skip ignored files by default.

## 37: How do you search for a text pattern with line numbers using ripgrep?

Run `rg -n 'useState' src` to search the `src` folder for the text and show each match with its file name and line number. Add `-i` for a case insensitive search, or `-F` to treat the pattern as plain text instead of a regular expression. Use `-w` to match whole words only.

## 38: What is fd and how is it different from find?

fd is a simpler and faster replacement for the `find` command. Its syntax is shorter, so `fd pattern` searches file names for a pattern. It skips hidden files and anything in `.gitignore` by default, and it uses smart case, which means a lower case pattern matches both cases. The `find` command is installed everywhere, but its syntax is more verbose.

## 39: How do you find files by extension with fd?

Run `fd -e js` to list all JavaScript files under the current folder. To search a specific folder, add it at the end, as in `fd -e md docs`. Add `-H` to include hidden files and `-I` to ignore the `.gitignore` rules.

## 40: What is jq and what does a basic filter look like?

jq is a command line tool for reading, filtering and changing JSON. A filter describes the part of the data you want. For example, `jq '.name' package.json` prints the value of the name key, and `jq '.dependencies' package.json` prints the dependencies object. jq also pretty prints JSON when you run it with a filter of just `.`.

## 41: How do you print a raw string from jq without the quotes?

Add the `-r` flag, which stands for raw output. Without it, jq prints strings in JSON format with quotes around them. This matters when you pipe the value into another command or save it to a variable.

```bash
jq -r '.name' package.json   # prints: my-app
jq '.name' package.json      # prints: "my-app"
```

## 42: What is direnv?

direnv is a tool that loads and unloads environment variables when you enter and leave a folder. It works through a small hook in your shell. You can use it to set a project's Node version, API keys or database URLs without touching your global shell config. It runs on zsh, bash and several other shells.

## 43: What is the .envrc file and why do you have to run direnv allow?

An `.envrc` file is a shell script placed in a project folder that sets variables for that folder. Because it runs code, direnv refuses to load it until you approve it once with `direnv allow`. If you edit the file later, direnv blocks it again until you run `direnv allow` once more. This protects you from running a malicious file just because you cd'ed into a folder.

## 44: What is a dotfile and why should you keep your dotfiles in git?

A dotfile is a configuration file whose name starts with a dot, such as `.zshrc`, `.gitconfig`, `.tmux.conf` or `.vimrc`. Keeping them in a git repository gives you a history of changes and an easy way to set up a new machine. Keep secrets such as tokens and passwords out of the repo, and put them in a separate local file that is not committed.

## 45: What does Ctrl-l do in the terminal?

Ctrl-l clears the screen and moves the current line to the top, so the output above it disappears. The `clear` command does the same thing. Your command history is not affected, so the Up arrow still works after you clear the screen.

## 46: What do Ctrl-a and Ctrl-e do on the command line?

Ctrl-a moves the cursor to the start of the line, and Ctrl-e moves it to the end. These are part of the default emacs style editing keys in bash and zsh. They are faster than holding the Left or Right arrow for a long command. If you set Ctrl-a as the tmux prefix, the shell still gets Ctrl-a after you press it twice.

## 47: What do Ctrl-u, Ctrl-k and Ctrl-w do?

Ctrl-u deletes from the cursor back to the start of the line. Ctrl-k deletes from the cursor to the end of the line. Ctrl-w deletes the word just before the cursor. These are the quickest way to fix a long command without retyping it, and they all save the deleted text in a buffer that Ctrl-y can paste back.

## 48: What does cd - do?

`cd -` changes to the directory you were in before the last `cd`, and it prints the path as it goes. It works like a back button for directories. Running `cd -` twice moves you back and forth between the two folders.

## 49: What does !$ mean in the shell?

`!$` expands to the last argument of the previous command. For example, after `mkdir -p build/out`, typing `cd !$` runs `cd build/out`. In both bash and zsh, Alt-. inserts the last argument of the previous command at the cursor, which does the same job without typing `!$`.

## 50: What is a shell function and how is it different from an alias?

A shell function is a named block of commands that can take arguments and run several steps. An alias only replaces a name with fixed text. Here is a function that creates a folder and moves into it:

```bash
# ~/.zshrc or ~/.bashrc
mkcd() {
  mkdir -p "$1" && cd "$1"
}
```

Running `mkcd api/v2` creates the folder path and changes into it, which an alias cannot do.

# Moderate Questions (51-100)

## 51: Which tmux options are most useful to set in a starter config?

The usual starter set covers the prefix key, mouse support, the history size, the escape delay and the copy mode keys. A small example:

```conf
set -g mouse on
set -g history-limit 50000
set -sg escape-time 10
set -g mode-keys vi
```

`history-limit` sets how many lines each pane keeps for scrollback, and the default is much smaller than this. `mode-keys vi` makes copy mode use vi style movement. Each option is a single line, so the file stays easy to read.

## 52: Why does tmux delay the Escape key, and how do you fix it?

tmux waits for a short time after an Escape press, to see whether the next keys form an escape sequence such as an arrow key. The default delay is long enough to make Vim feel slow when you leave insert mode. Lowering `escape-time` fixes it. A value around 10 milliseconds is common. Setting it to 0 is also possible, but a very low value can break some key sequences on slow connections.

## 53: How do you start window and pane numbers at 1 instead of 0?

Set `base-index` for windows and `pane-base-index` for panes. Keys on the keyboard row start at 1, so this matches the way most people count.

```conf
set -g base-index 1
setw -g pane-base-index 1
```

Existing windows keep their numbers until you move or recreate them, so reload the config in a fresh session to see the change everywhere.

## 54: How do you copy text from tmux copy mode to the macOS clipboard?

Use the `copy-pipe-and-cancel` command in the copy mode table. It sends the selection to a program's standard input, and on macOS the program is `pbcopy`.

```conf
bind -T copy-mode-vi y send -X copy-pipe-and-cancel "pbcopy"
```

On Linux the same idea works with `xclip` or `wl-copy`, if those tools are installed. Terminal clipboard support through OSC 52 is an alternative when the copy happens on a remote host.

## 55: How do you turn on vi keys in copy mode and bind selection keys?

Set `mode-keys` to `vi`, then bind `v` to start a selection and `y` to copy it. The `send -X` form runs a copy mode command, so each binding names the action it performs.

```conf
set -g mode-keys vi
bind -T copy-mode-vi v send -X begin-selection
bind -T copy-mode-vi y send -X copy-pipe-and-cancel "pbcopy"
```

The `-T copy-mode-vi` part sets which key table the binding goes into, so the key only applies inside copy mode.

## 56: How do you make new panes open in the current folder?

Use the `-c` flag with the `#{pane_current_path}` format. The format expands to the working directory of the pane you split from, so the new pane starts there.

```conf
bind | split-window -h -c "#{pane_current_path}"
bind - split-window -v -c "#{pane_current_path}"
```

Without this, a new split starts in the home directory, which is the default working directory of the shell.

## 57: How do you make a new window keep the current path?

Use the same `-c` flag with `new-window`. This is a small change that saves a lot of `cd` commands when you move between projects.

```conf
bind c new-window -c "#{pane_current_path}"
```

The same format works for `new-session` in scripts when you pass the path directly with `-c`.

## 58: What do default-terminal and the RGB terminal feature do?

`default-terminal` sets the `TERM` value that programs inside tmux see. Setting it to `tmux-256color` matches the terminfo entry shipped with modern tmux. The RGB feature tells tmux that the outer terminal supports 24-bit colors, so themes in Neovim or other apps show the right colors.

```conf
set -g default-terminal "tmux-256color"
set -as terminal-features ",xterm-256color:RGB"
```

The `terminal-features` option is available in tmux 3.2 and later. On older versions the equivalent is `terminal-overrides` with the `Tc` capability.

## 59: What is TPM and how do you install it?

TPM is the Tmux Plugin Manager. It is a small script that downloads and loads plugins listed in your config. Clone it into `~/.tmux/plugins/tpm`, then add plugin lines and a final line that runs TPM.

```conf
# ~/.tmux.conf
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'tmux-plugins/tmux-sensible'

run '~/.tmux/plugins/tpm/tpm'
```

The run line must be the last line of the config. After you add plugins, press the prefix key and then `I` (capital i) to install them.

## 60: How do you update and remove TPM plugins?

Press the prefix key then `U` to update plugins, and the prefix key then `alt` with `u` to remove plugins that you no longer list in the config. Because TPM reads the list of `@plugin` lines, deleting a line and running the clean step keeps the plugin folder in sync with your file.

## 61: What does tmux-resurrect save and how do you restore it?

tmux-resurrect saves the layout of your sessions, windows and panes, the working directories and, for some programs, the running command. Press the prefix key then Ctrl-s to save, and the prefix key then Ctrl-r to restore. This helps after a reboot, because tmux itself does not keep sessions across a restart of the machine.

## 62: How does tmux-continuum work with tmux-resurrect?

tmux-continuum saves the environment automatically on a timer, using tmux-resurrect underneath. By default it saves about every 15 minutes. Set `@continuum-restore` to `on` to restore the last save when the tmux server starts.

```conf
set -g @plugin 'tmux-plugins/tmux-continuum'
set -g @continuum-restore 'on'
```

Load tmux-resurrect and tmux-continuum in the config, and make sure TPM runs after the plugin lines.

## 63: How do you create a dev layout from a shell script?

Create a detached session, then add windows and splits with `new-window`, `split-window` and `select-layout`. Each command takes a target, so the script does not depend on which window is active.

```bash
#!/usr/bin/env bash
tmux new-session -d -s dev -n editor -c ~/code/api
tmux split-window -h -t dev:editor -c ~/code/api
tmux new-window -t dev -n server -c ~/code/api
tmux select-layout -t dev:editor main-vertical
tmux attach -t dev
```

The script makes an editor window with two panes, a server window, and attaches at the end. The `-c` flag sets the working directory for each new pane or window.

## 64: How do you run a command in a pane from a script?

Use `send-keys` with a target. Text is typed into the pane as if you pressed the keys, and `Enter` presses the Enter key.

```bash
tmux send-keys -t dev:server 'npm run dev' Enter
```

Be careful with quoting, because the shell in the pane receives the text exactly as typed. Commands that print a prompt or wait for input will also receive the keys, so send them only to panes you control.

## 65: How do you make a tmux setup script safe to run twice?

Check whether the session exists with `tmux has-session`, and only build the layout when it does not. The `2>/dev/null` part hides the error that appears when the session is missing.

```bash
if ! tmux has-session -t dev 2>/dev/null; then
  tmux new-session -d -s dev -n editor
  tmux new-window -t dev -n server
fi
tmux attach -t dev
```

Without the check, a second run creates duplicate windows, or fails with a duplicate session error.

## 66: How do you target a specific session, window or pane?

The target format is `session:window.pane`. For example, `dev:server.1` means pane 1 of the window named server in the session named dev. Tmux also accepts IDs: `$` followed by a number for a session, `@` for a window and `%` for a pane. IDs stay the same when you rename or move things, so scripts that store them break less often.

```bash
tmux display-message -p -t dev:server.1 '#{pane_id}'
```

## 67: What does synchronize-panes do and when is it useful?

Synchronize-panes sends every key you type to all panes in the current window. It is useful when you need the same command run on several servers at once, such as checking the same version on each. Turn it on with `setw synchronize-panes on`, and turn it off with the same command set to `off`. Leaving it on by mistake can run destructive commands in every pane, so turn it off as soon as the job is done.

## 68: How do you show pane titles on the pane borders?

Turn on the border status line with `pane-border-status`, and set `pane-border-format` to a template. The template can use formats such as `#{pane_index}` and `#{pane_current_command}`.

```conf
set -g pane-border-status top
set -g pane-border-format " #{pane_index} #{pane_current_command} "
```

This is useful when you have many panes and need to see which one runs the server, the tests or the editor.

## 69: How do you keep a remote tmux session running over SSH?

Start the session on the remote host with `tmux new -A`, and run it through SSH with `-t` to allocate a terminal. The command below attaches to a session named main, or creates it if it is missing.

```bash
ssh -t dev-box 'tmux new -A -s main'
```

When the network drops, the remote tmux server keeps the work running. Connect again with the same command and you return to the same screen.

## 70: What is the difference between tmux new -A and tmux attach?

`tmux new -A -s main` attaches to the session named main if it exists, and creates it if it does not. `tmux attach -t main` fails with an error when the session is missing. The `-A` form is the safer choice for an SSH login command, because it works the first time and every time after.

## 71: What does mosh add when you run tmux on a remote server?

mosh is a remote shell tool that keeps the connection alive when your IP address changes, or when the network is slow or drops for a moment. tmux keeps the session alive on the server side, and mosh keeps the link to it stable. They solve different problems, so people often use them together, as in `mosh dev-box -- tmux new -A -s main`.

## 72: How does OSC 52 let a remote tmux copy text to your local clipboard?

OSC 52 is an escape sequence that a program can send to the terminal, asking it to put text on the local clipboard. Turn it on with the `set-clipboard` option. The option is set in the config file, and the terminal app you use must support it.

```conf
set -g set-clipboard on
```

This works across SSH without any extra tools on the remote host, which is why it is popular for remote work.

## 73: What is display-popup and where is it useful?

`display-popup` opens a floating window on top of the current pane and runs a command in it. The `-E` flag closes the popup when the command exits, and `-w` and `-h` set its width and height as a percent of the window. It is a good place for a quick tool such as a git diff, a log viewer or a process monitor, without changing your pane layout.

```conf
bind g display-popup -E -w 80% -h 80% "htop"
```

Popups need tmux 3.2 or later.

## 74: What problems come up with nested tmux, and how do you handle them?

If you run tmux inside another tmux session, the inner session may receive your prefix key and the outer one may take it. tmux also warns when you start a session inside another one. To run an inner session on purpose, clear the `TMUX` variable for that command, as in `TMUX= tmux`. Another option is to run the inner tmux on its own socket with `tmux -L inner`, which keeps its server and key handling separate.

## 75: How do you make fzf use fd and show file previews?

Set `FZF_DEFAULT_COMMAND` so fzf reads its list from fd, which is faster than scanning with find. Add `--preview` to show the first lines of the file under the cursor.

```bash
# ~/.zshrc
export FZF_DEFAULT_COMMAND='fd --type f --hidden --exclude .git'
export FZF_DEFAULT_OPTS='--height 40% --reverse'
export FZF_CTRL_T_OPTS="--preview 'head -100 {}'"
```

The `--exclude .git` flag keeps the repository internals out of the list. The `{}` placeholder in the preview command is replaced with the file name fzf is showing.

## 76: Which zsh history options are worth setting?

Set a large history size, save it to a file, and turn on the options that keep it clean and shared between tabs. Here is a common setup:

```bash
# ~/.zshrc
HISTFILE=~/.zsh_history
HISTSIZE=50000
SAVEHIST=50000
setopt HIST_IGNORE_DUPS HIST_IGNORE_SPACE SHARE_HISTORY
```

`HIST_IGNORE_DUPS` skips a command that is the same as the last one. `HIST_IGNORE_SPACE` skips any command typed with a leading space, which is handy for commands with secrets. `SHARE_HISTORY` writes history as you go and shares it between open shells.

## 77: How do you set up bash history to behave like that?

Bash needs a few settings to match zsh. The `histappend` option adds to the history file instead of overwriting it, and the `PROMPT_COMMAND` line writes each command to the file as soon as it runs.

```bash
# ~/.bashrc
HISTSIZE=50000
HISTFILESIZE=100000
HISTCONTROL=ignoreboth:erasedups
shopt -s histappend
PROMPT_COMMAND="history -a; ${PROMPT_COMMAND}"
```

`ignoreboth` skips duplicate lines and lines that start with a space. `erasedups` removes older copies of a command, so Ctrl-r shows each one once.

## 78: How do you edit a long command in your editor in zsh?

zsh has a built in widget called `edit-command-line`, and by default Ctrl-x Ctrl-e runs it. The current command opens in the editor set by `$EDITOR`. You can then edit it with the full power of your editor, save, and quit to run it. This is much easier than editing a multi line pipeline in the terminal.

## 79: What does compinit do?

`compinit` loads the completion system, which gives you tab completion for commands, options and file names. It is usually called in `~/.zshrc` after you load the autoload function. Keep it in one place, because calling it twice slows the shell start.

```bash
# ~/.zshrc
autoload -Uz compinit
compinit
```

Some setups cache the result to a file, so the start is faster on each new shell.

## 80: What do AUTO_CD and AUTO_PUSHD do in zsh?

`AUTO_CD` lets you type a directory name alone to change into it, so `api` works the same as `cd api`. `AUTO_PUSHD` saves each directory you leave onto a stack, so you can go back to any of them. `PUSHD_IGNORE_DUPS` keeps that stack free of repeats.

```bash
# ~/.zshrc
setopt AUTO_CD AUTO_PUSHD PUSHD_IGNORE_DUPS
```

Run `dirs -v` to see the stack with numbers, and `cd -` to step back to the last directory.

## 81: What is zoxide and how do you set it up?

zoxide is a smarter `cd` that learns the folders you use most. Each time you change directory, it records the path, and `z` jumps to the best match for a few characters you type. `zi` opens an interactive picker. Add this line to the shell config after installing zoxide:

```bash
# ~/.zshrc
eval "$(zoxide init zsh)"
```

For bash, use `eval "$(zoxide init bash)"` in `~/.bashrc`. `z api` might jump to `~/code/work/api` after a few visits, without you typing the full path.

## 82: How do you turn on vi key bindings in the shell?

In bash, run `set -o vi` in `~/.bashrc`. In zsh, run `bindkey -v` in `~/.zshrc`. Both switch line editing to vi style, where Esc enters command mode and `k` and `j` move through history. Use it only if you already know vi, because the default emacs style is what most shell guides and tools assume.

```bash
set -o vi       # bash
bindkey -v      # zsh
```

## 83: How do you bind a key to a zsh function?

Write a function, turn it into a widget with `zle -N`, and then bind a key to the widget with `bindkey`. A widget can read and change the command line through `LBUFFER` (text before the cursor) and `RBUFFER` (text after it).

```bash
# ~/.zshrc
insert-date() {
  LBUFFER+=$(date +%F)
}
zle -N insert-date
bindkey '^Xd' insert-date
```

Pressing Ctrl-x then d inserts today's date at the cursor. Pick a key that is not already used, and check with `bindkey` which keys are taken.

## 84: How do you pick a git branch with fzf?

Pipe the branch names into fzf, then pass the result to `git switch`. Using `--format` avoids the leading `*` marker that `git branch` prints next to the current branch.

```bash
git branch --format='%(refname:short)' | fzf | xargs git switch
```

If you press Escape in fzf, nothing is chosen and `xargs` still runs `git switch` with no branch, which prints an error. A small shell function that checks for an empty choice is a cleaner version of this.

## 85: How do you stop processes with fzf?

List the processes with `ps`, pick the ones you want with fzf, then pull out the process ID column and send it to `kill`. The `-m` flag lets you select more than one line by pressing Tab.

```bash
ps -ef | fzf -m | awk '{print $2}' | xargs kill
```

The second column of `ps -ef` is the process ID (PID). Check the list before you press Enter, because `kill` sends SIGTERM by default and you cannot undo it.

## 86: How do you store default ripgrep options?

Create a file with one option per line, then point the `RIPGREP_CONFIG_PATH` variable at it. Every `rg` call reads the file first, so you do not need to type the same flags again. Command line flags still override the file.

```bash
# ~/.ripgreprc
--smart-case
--hidden
--glob=!.git
--max-columns=200
```

```bash
# ~/.zshrc
export RIPGREP_CONFIG_PATH="$HOME/.ripgreprc"
```

## 87: How do you search hidden or ignored files with ripgrep?

Use `--hidden` to include dot files and folders, and `--no-ignore` to ignore `.gitignore` and similar rules. The `-u` flag adds the same effect in steps, so `-uu` means no ignore rules plus hidden files, and `-uuu` also includes binary files. Use these flags only when you need them, because they make searches slower and noisier.

## 88: What is the difference between fd -x and fd -X?

Both run a command on each file that fd finds. With `-x`, fd runs the command once per file, in parallel. With `-X`, fd passes all the files to a single command call, which is useful for tools that take a list of files, such as `wc`.

```bash
fd -e md -X wc -l    # one wc call with all the markdown files
fd -e log -x gzip    # one gzip call per log file, in parallel
```

Note that `-x` runs the command for each match, so check the match list first with a plain `fd -e log` before you run anything that changes files.

## 89: How do you filter an array in jq?

Use `map` with `select` to keep only the items that match a condition. The `select` function keeps values where the condition is true, and `map` applies it to each item of an array.

```bash
jq '.users | map(select(.active)) | length' data.json
```

This counts the users whose `active` field is true. A comparison such as `select(.age > 30)` works the same way for numbers.

## 90: How do you pass a shell variable into jq safely?

Use `--arg` for strings and `--argjson` for JSON values such as numbers, booleans and objects. Inside the filter, the name you gave becomes a variable with a dollar sign. This avoids quoting bugs, because the value never becomes part of the jq program text.

```bash
jq --arg env "$DEPLOY_ENV" '.environment = $env' config.json
jq --argjson port 8080 '.server.port = $port' config.json
```

Never paste a shell variable into the filter text with string interpolation, because a value with a quote in it can change the meaning of the program.

## 91: How do you update a JSON file with jq without corrupting it?

jq writes its output to standard output, so you cannot read and write the same file in one step. Write the result to a temporary file, check it, and then move it over the original. Shell redirection with `>` empties the file before jq reads it, so never redirect to the input file.

```bash
jq '.version = "2.0.0"' package.json > package.tmp.json \
  && mv package.tmp.json package.json
```

The `&&` makes sure the move only runs when jq exited with success. If jq fails, the original file stays as it was.

## 92: How do you use direnv for Python and for .env files?

direnv has helper functions in its standard library. `layout python` creates a virtual environment for the folder, and `dotenv` loads variables from a `.env` file. Both go in the `.envrc` file, and you approve the file with `direnv allow` each time it changes.

```bash
# .envrc
layout python
dotenv
```

The helper names are part of direnv's standard library, so check `direnv stdlib` or the direnv wiki for the full list. The `dotenv` helper reads the file in the same folder and exports its variables.

## 93: Why does a background job stop when you close the terminal?

When the terminal closes, the shell gets a hangup signal (SIGHUP) and passes it to the jobs it started. Most programs exit when they receive it. To keep a job running, start it with `nohup`, which ignores SIGHUP, or remove it from the shell's job table with `disown`. A tmux session is often a better choice, because the program stays attached to a pseudo terminal that does not close.

```bash
nohup ./long-task.sh > task.log 2>&1 &
disown
```

## 94: How do you wait for a background job in a shell script?

Save the process ID of the background job in `$!`, then call `wait` with that ID. `wait` pauses the script until the job ends and returns its exit status in `$?`. This lets a script start several jobs in parallel and then check that each one succeeded.

```bash
./build-api.sh & api_pid=$!
./build-web.sh & web_pid=$!

wait "$api_pid" || echo "api build failed"
wait "$web_pid" || echo "web build failed"
```

## 95: How do you keep dotfiles in a bare git repository?

A bare repository has no working tree, so you point git at your home folder with `--work-tree`. An alias makes this easy to use. Track files with the alias, and turn off untracked file output so `status` only lists the files you chose to track.

```bash
git init --bare "$HOME/.dotfiles"
alias dotfiles='git --git-dir="$HOME/.dotfiles" --work-tree="$HOME"'
dotfiles config --local status.showUntrackedFiles no
dotfiles add ~/.zshrc
dotfiles commit -m "Add zshrc"
```

Put the alias in your shell config so it works in every new shell.

## 96: What is GNU Stow and how do you use it for dotfiles?

Stow manages symbolic links. You keep each set of config files in its own folder, such as `zsh/.zshrc` and `tmux/.tmux.conf`, and Stow creates links from your home folder to those files. Run it from the dotfiles folder, and use `-n` for a dry run before the real change.

```bash
cd ~/dotfiles
stow -n -v -t "$HOME" zsh   # dry run, shows the links it would make
stow -t "$HOME" zsh         # create the links
stow -D -t "$HOME" zsh      # remove the links
stow -R -t "$HOME" zsh      # restow after you edit the files
```

## 97: What does stty -ixon do, and why do people run it?

Terminals use Ctrl-s and Ctrl-q for flow control. Ctrl-s pauses the output and Ctrl-q resumes it, so a stray Ctrl-s can make the terminal look frozen. `stty -ixon` turns off that flow control, which frees Ctrl-s for other uses such as forward search in tools like vim or the shell.

```bash
stty -ixon
```

Put the line in your shell config if you want it in every session. Some people prefer to keep the default, so only change it if you use Ctrl-s for something else.

## 98: How do you search inside tmux copy mode?

In vi mode, press `/` to search forward and `?` to search backward, then type the text and press Enter. Press `n` to jump to the next match and `N` for the previous one. In emacs mode, use Ctrl-s and Ctrl-r instead. Searching works on the whole scrollback, so it is a fast way to find an error from earlier in a long build log.

## 99: How do you choose the default shell for new tmux windows?

Set `default-shell` to the full path of the shell you want. The value must be a real path, because tmux starts the program directly and does not look it up in `$PATH`. On macOS with Homebrew zsh, the path is often `/opt/homebrew/bin/zsh`, but check with `which zsh` first.

```conf
set -g default-shell /opt/homebrew/bin/zsh
```

Use `default-command` instead if you want to start a specific command in each new pane rather than a shell.

## 100: How do you make tmux resize keys repeat without pressing the prefix each time?

Use the `-r` flag on the `bind` command. A repeatable binding can be pressed several times within the repeat time, which is 500 milliseconds by default, without repeating the prefix. This makes resizing with a few keys feel quick.

```conf
bind -r H resize-pane -L 5
bind -r J resize-pane -D 5
bind -r K resize-pane -U 5
bind -r L resize-pane -R 5
```

Pressing the prefix once and then `H` a few times moves the divider to the left in steps of five cells.

# Advanced Questions (101-150)

## 101: How is the tmux server organized, and what do clients do?

tmux runs one server process for each user and socket. The server owns the sessions, windows, panes and the pseudo terminals that the shells run in. A client is a small process that connects to the server over a Unix domain socket and shows the screen to your terminal. Detaching only closes the client, so the server and the programs in its panes keep running.

## 102: Where does tmux keep its socket, and what do -L and -S change?

By default the socket is a file in a folder named after your user ID, under the temporary directory, and its name is `default`. `tmux -L name` keeps the same folder but uses a different socket name, which gives you a separate server. `tmux -S /path/to/socket` uses an exact path, which is useful for shared sessions or for scripts that need a private server. Each separate socket has its own sessions, options and key bindings.

## 103: What happens to running programs when the tmux server exits?

The server holds the pseudo terminals for every pane. When it exits, the terminals close and the programs in those panes receive a hangup signal, so most of them stop. Plugins such as tmux-resurrect can recreate the layout and working directories later, but they cannot bring back the running processes or their in memory state. That is why long jobs are best started with an explicit log file or a tool built for restarts.

## 104: What is a tmux hook and how do you use set-hook?

A hook is a command that tmux runs when an event happens, such as a new window being created or a pane exiting. You add one with `set-hook`, and the `-g` flag applies it to the whole server. The command after the hook name runs for each event.

```conf
set-hook -g after-new-window 'display-message "new window created"'
set-hook -g pane-exited 'run-shell "echo pane closed >> ~/tmux-events.log"'
```

Hooks are powerful, but a slow hook runs every time the event fires, so keep the commands short.

## 105: How do formats and conditionals work in tmux configuration?

Formats are placeholders in double braces, such as `#{pane_current_path}` or `#{session_name}`. A conditional has the form `#{?condition,if true,if false}`, and the condition is true when it is a non-empty, non-zero value. This lets you show a marker only in some cases, such as when panes are synchronized.

```conf
set -g status-right '#{?pane_synchronized,[SYNC] ,}%H:%M'
```

Formats are expanded when they are used, so the value is always current when tmux draws the status line or a menu.

## 106: What does pipe-pane do, and how can you use it to log output?

`pipe-pane` sends everything printed in a pane to a shell command. With `-o`, tmux only starts the pipe if one is not already running, so the command is safe to bind to a key. The example below appends the output of each pane to a log file named after the session, window and pane.

```bash
tmux pipe-pane -o -t dev:server 'cat >> ~/logs/#S-#I-#P.log'
```

This only captures output from the moment you start it, so it does not replace the scrollback. Logs can contain secrets printed by programs, so keep them private.

## 107: How do you read pane content from a script with capture-pane?

`capture-pane` copies the visible text of a pane, or a range of its scrollback, to standard output with `-p`. The `-S` option sets the start line, where negative numbers go back into history and `-` means the start of the history. This is how tests and scripts check what a program printed.

```bash
tmux capture-pane -p -t dev:server -S -200 | grep -i "error"
```

Pair it with `send-keys` for a simple automated test: send a command, wait, then capture and check the text.

## 108: What is tmux control mode?

Control mode is started with `tmux -C` or `tmux -CC`. Instead of drawing the screen, tmux sends structured messages about windows, panes and output to a program on the other end. iTerm2 uses `-CC` so that each tmux window becomes a native iTerm2 tab, and other tools can build their own front ends the same way. The `-CC` form also turns off the echo of the control protocol in the terminal.

## 109: How do you make a tmux config depend on the machine or on an optional file?

Use `if-shell` to run a shell test and choose between two tmux commands. The first command runs when the test succeeds, and the optional second command runs when it fails. A common pattern is to load a local override file only if it exists.

```conf
if-shell "test -f ~/.tmux.local.conf" "source-file ~/.tmux.local.conf"
```

For a per machine choice, a format conditional based on `#{host}` works without running a shell. The `if-shell` route is slower, because it starts a process at config load time.

## 110: Why is SSH_AUTH_SOCK sometimes wrong inside tmux?

When you connect with agent forwarding, the SSH agent socket path changes for each new login. A shell started in an old tmux session keeps the old path, so git or ssh fails to reach the agent. tmux updates some variables when a client attaches, listed in the `update-environment` option. `SSH_AUTH_SOCK` is in that list by default, so re-attaching usually fixes it. You can see the stored values with `tmux show-environment -g`, and you can add a variable to the list if you need it.

## 111: How do you share one tmux session between two users?

Create a socket that both users can reach, usually with a shared group and the right file permissions, and start the server with `tmux -S`. Both users attach with the same `-S` path. This gives both users the same shell, so anyone who can use the socket can type into the session as its owner. Use it for pair work on a trusted machine, and remove it when the work is done.

```bash
tmux -S /var/run/shared-pair.sock new-session -d -s pair
tmux -S /var/run/shared-pair.sock attach -t pair
```

## 112: How do you measure why a zsh shell starts slowly?

Time the start of a new shell with `time zsh -i -c exit`, which runs an interactive shell and exits right away. To find the slow part, load the `zsh/zprof` module at the top of `~/.zshrc` and call `zprof` at the bottom. The profile lists how long each function and completion step took.

```bash
time zsh -i -c exit
```

Common causes are slow plugin managers, a `compinit` that runs on every start, and tools that spawn subprocesses in the prompt.

## 113: How do you speed up a slow shell startup?

Load the slow parts only when you need them. For completion, run `compinit` once and cache the result, and skip the security check on each start when your system is trusted. For tools such as version managers, wrap the first call in a function that loads the real tool and then replaces itself. Keep the prompt free of commands that run on every keypress, because those add delay to each prompt.

## 114: Which startup files run for a non-interactive ssh command?

When you run `ssh host 'command'`, the shell does not start as an interactive shell, so `.bashrc` and `.zshrc` are not read. zsh always reads `~/.zshenv`, so this is the place for variables that scripts need. bash reads `$BASH_ENV` in non-interactive mode, and `.bash_profile` is read only for login shells. Put variables such as `PATH` changes in a file that both interactive and non-interactive runs read, or the remote command will fail to find your tools.

## 115: How does job control decide which process receives keyboard input?

Each job runs in its own process group. The terminal has one foreground process group, and only that group gets keyboard signals such as Ctrl-c and Ctrl-z. The shell moves groups with the `tcsetpgrp` system call. A background job that tries to read from the terminal gets SIGTTIN, and one that tries to write with the `tostop` option gets SIGTTOU, so it stops until you bring it to the foreground with `fg`.

## 116: What is SIGWINCH and why do programs misdraw after a resize?

When the window size changes, the terminal driver sends SIGWINCH to the foreground process group. Programs that read the new size and redraw handle it well, but a program that ignores the signal keeps drawing for the old size. In tmux, each pane has its own size, so a resize sends the signal to that pane's program. If a screen looks broken, pressing Ctrl-l or resizing again usually makes the program redraw.

## 117: How does fzf run a preview, and what should you watch for?

fzf runs the `--preview` command through a shell each time the highlighted line changes. It cancels a running preview when you move to another line, so a slow command only delays that one preview. Keep preview commands fast, because they run often. Use `--preview-window` to set the position and size, and avoid commands that write to disk or start long processes in the preview.

```bash
fzf --preview 'head -50 {}' --preview-window right:60%
```

## 118: How does ripgrep stay fast on large trees?

ripgrep walks the directory tree with several threads and searches files in parallel. It applies ignore rules as it walks, so it never opens files that `.gitignore` excludes, which saves time on folders such as `node_modules`. It also detects binary files early and skips them. Because of this design, a search that uses `--no-ignore` or `-uuu` can be much slower on a large tree.

## 119: How do you process a huge JSON file with jq without loading it all?

jq normally reads the whole input into memory, which is a problem for very large files. The `--stream` option turns the input into a series of small events that describe each path and value. Combined with `-n` and `inputs`, you can read the events one at a time and keep only what you need.

```bash
jq -n --stream 'fromstream(1 | truncate_stream(inputs))' big.json
```

This example rebuilds each top level item of an array from the stream, one at a time. The `-s` (slurp) flag does the opposite, since it reads the whole input into one array in memory.

## 120: How does direnv decide whether to trust an .envrc file?

direnv keeps a record of each approved file, keyed by the full path and a hash of its contents. When you run `direnv allow`, it stores the current hash. If the file changes, the hash no longer matches, and direnv refuses to load it until you approve it again. This means a file that someone else changed after your approval is blocked by default, which is the point of the check.

## 121: What are the trade-offs between GNU Stow, a bare git repository and chezmoi for dotfiles?

A bare repository is simple and has no extra tools, but it has no template system, so machine specific values need manual work. Stow is a symlink manager that keeps each package in a folder, which is easy to reason about, but it does not render files. chezmoi keeps the source files in a repository and can render templates per machine, which helps when work and home laptops differ. Pick the simplest option that covers the differences between your machines.

## 122: How do you keep secrets out of a dotfiles repository?

Never commit tokens, passwords or private keys to the repo. Put machine specific secrets in a local file such as `~/.zshrc.local` that is listed in `.gitignore`, and source it from the main config only if it exists. For shared secrets, use a password manager CLI or an encryption tool, and load the values when a command runs instead of storing them in a file. Also check the history of the repo, because a secret removed in a later commit is still in older commits.

## 123: How do you handle one config that must work on several machines?

Use conditionals that depend on the machine. In tmux, a format such as `#{==:#{host},work-laptop}` can choose settings per host. In zsh or bash, check `uname` or a variable such as `$HOST` before setting a value. Keep the shared settings in one file, and put the differences in small files that load only on the matching machine. This is easier to review than a long file full of nested `if` checks.

## 124: How do you debug a tmux config that does not behave as expected?

Start with `tmux show-options -g` to print the global options, and `tmux show -g prefix` for a single value. To see whether a key is bound, run `tmux list-keys` and search for the key. For a deeper look, start tmux with `-v` (one or more times), which writes log files for the client and the server to the current folder. Reload the config after each change, because a bad line can stop the rest of the file from loading.

## 125: What does a slow status line cost, and how do you keep it fast?

The status line is redrawn each `status-interval` seconds. A `#(command)` in the status format starts a shell command at each refresh, so a slow command makes the whole UI feel sluggish. Keep the command short, raise `status-interval` for slow data, and cache results in a file that a background job updates. Avoid running network calls from the status line at all.

```conf
set -g status-interval 5
set -g status-right '#(cat ~/.cache/battery-status) %H:%M'
```

## 126: What goes wrong when you ssh to a server that lacks the tmux-256color terminfo entry?

tmux sets `TERM` to the value in `default-terminal`, and programs look up that name in the terminfo database. If the remote host does not have the entry, programs such as `clear`, `vim` or `less` print an error about an unknown terminal, or they draw with the wrong codes. Check with `infocmp tmux-256color`. The fix is to install the terminfo entry on the host, or to fall back to `screen-256color` or `xterm-256color` for remote sessions.

## 127: What does allow-passthrough do?

Some programs send escape sequences that the terminal should handle, such as image protocols or notifications. Normally tmux swallows these sequences. The `allow-passthrough` option, available in tmux 3.3 and later, lets certain sequences reach the outer terminal. Turn it on only when you need it, because it lets any program inside a pane send sequences to your terminal.

```conf
set -g allow-passthrough on
```

## 128: How does window-size affect a session with several clients?

When two clients of different sizes attach to the same window, tmux has to pick a size. The `window-size` option controls this. `smallest` fits the window to the smallest client, `largest` fits it to the largest, `latest` uses the size of the client you used last, and `manual` keeps a size you set. The default and the choice you want depend on whether you work from a laptop and a large monitor, or from a phone over SSH.

## 129: How do you use key tables to get different bindings in different contexts?

tmux has several key tables, such as `prefix`, `root` and `copy-mode-vi`. A binding in the `prefix` table runs after you press the prefix. A binding in the `root` table runs with no prefix, which you add with `bind -n`. Copy mode has its own tables, so `v` means something different there than in the shell. Choosing the table is how you keep the same key useful in several places.

```conf
bind -n M-h select-pane -L
bind -n M-l select-pane -R
```

Root bindings are global, so they can conflict with vim or other programs that want the same keys. Use the `M-` (Alt) prefix in root bindings to keep them out of the way.

## 130: Why do root key bindings sometimes break nested applications?

A root binding catches the key before the application inside the pane sees it. If you bind `C-h` in the root table, vim running in that pane never receives Ctrl-h, and a plugin that uses it to move between vim and tmux panes must pass the key on when vim is the active program. Plugins such as vim-tmux-navigator solve this by checking the pane's current command and sending the key through when needed.

## 131: How do you build a repeatable test for a tmux script?

Run the test on a separate server by using a private socket with `-L`, so it never touches your real sessions. Start a detached session, send the commands, wait for the output, then capture the pane and check it. Always kill the test server at the end, even when a check fails, by using a `trap`.

```bash
#!/usr/bin/env bash
sock=test-$$
trap 'tmux -L "$sock" kill-server 2>/dev/null' EXIT
tmux -L "$sock" new-session -d -s t
tmux -L "$sock" send-keys -t t 'echo hello' Enter
sleep 1
tmux -L "$sock" capture-pane -p -t t | grep -q '^hello$' && echo PASS
```

The fixed `sleep` makes the test slower and less reliable, so poll for the expected text in a loop with a timeout when you can.

## 132: When would you pick tmux over screen or zellij, and what do you give up?

tmux is installed on most Linux servers, has a large plugin ecosystem, and its scripting commands are stable and well documented, which makes it a common choice for shared servers and automation. screen is older and has fewer features, but it is still found on many systems where nothing else is installed. zellij gives a friendlier default layout and built in discoverability, but it is newer and has a smaller plugin base. The trade-off is familiarity and scripting power against the easier out of the box experience.

## 133: How do you clean up a tmux session that a script created?

Use a `trap` on `EXIT` in the script, so the session is removed when the script ends, whether it finished or failed. Keep the session name unique with the process ID or a timestamp if several copies of the script can run at once. Without a trap, failed runs leave sessions behind that take up memory and names.

```bash
session="build-$$"
trap 'tmux kill-session -t "$session" 2>/dev/null' EXIT
tmux new-session -d -s "$session"
tmux send-keys -t "$session" 'make test' Enter
```

## 134: How do you pick a tmux session with fzf and switch to it?

List the session names with `tmux ls -F '#S'`, pass them to fzf, and then switch. Inside tmux, `switch-client` moves the current client to the chosen session. Outside tmux, use `attach` instead.

```bash
target=$(tmux ls -F '#S' | fzf) && tmux switch-client -t "$target"
```

The `&&` stops the command if you cancel fzf, so you do not switch to an empty name.

## 135: How do you run a command in every window of every session?

Use `list-windows` with the `-a` flag to list all windows on the server, and a format that gives a target for each one. Loop over the results and send the command or query the value you need. The format `#{session_name}:#{window_index}` gives a target that works in later commands.

```bash
tmux list-windows -a -F '#{session_name}:#{window_index}' | while read -r target; do
  tmux send-keys -t "$target" 'clear' Enter
done
```

Running commands in other people's windows is risky, so limit the loop to sessions you own.

## 136: What does the exec builtin do in a launcher script?

`exec` replaces the current shell process with the command you give it, instead of starting a child process. This means signals and the exit status go straight to the new program, and the shell does not wait around. Launcher scripts use it so that a tool such as a server receives Ctrl-c and the process list stays clean.

```bash
#!/usr/bin/env bash
cd "$HOME/code/api" || exit 1
exec node server.js
```

## 137: How do the precmd and preexec hooks work in zsh and bash?

zsh has `precmd` and `preexec` functions, and `add-zsh-hook` registers your own functions for them. `precmd` runs before each prompt is drawn, and `preexec` runs after you press Enter and before the command starts. Bash does not have these hooks, so tools use `PROMPT_COMMAND` for the prompt side and the `DEBUG` trap for the command side, which is less reliable.

```bash
# ~/.zshrc
autoload -Uz add-zsh-hook
show_time() { print -P "%F{yellow}$(date +%T)%f" }
add-zsh-hook precmd show_time
```

## 138: What is the difference between a bind in the prefix table and a bind with -n?

A binding in the prefix table runs only after you press the prefix key, so it does not conflict with the program in the pane. A `-n` binding is in the root table and runs on the key alone, with no prefix. Root bindings are faster to use but take keys away from the program inside the pane, so they need a careful choice of keys.

## 139: How do you get a clean command history for shared or sensitive work?

Start a command with a space when you do not want it saved, which works when `HIST_IGNORE_SPACE` (zsh) or `ignorespace` in `HISTCONTROL` (bash) is set. To remove a command that was already saved, use `history -d` with its number in bash, or edit the history file directly in zsh and then reload it with `fc -R`. Also check that tools such as database clients do not save their own history files in shared places.

## 140: How would you set up the same terminal on a new Mac?

Keep the dotfiles in a repository, and keep the list of packages in a `Brewfile` so `brew bundle` installs them. A bootstrap script can link the dotfiles with Stow or chezmoi, install the tmux plugin manager and run the plugin install step. The script should be safe to run twice, so each step checks whether its work is done before it runs. Secrets are added by hand or from a password manager, and not from the repo.

## 141: Why might tmux sessions disappear after you log out of a Linux server?

On systemd systems, the login manager can stop every process of a user when the user logs out, and that includes the tmux server. The `KillUserProcesses` setting controls this behavior. Enabling lingering with `loginctl enable-linger` keeps a user's services and processes running after logout, so tmux survives. Check the setting before you rely on tmux for long running work on a shared server.

## 142: What does the prefix key do when you nest a second tmux session over SSH?

Your local tmux takes the prefix key first, so the remote tmux never receives it. The usual fix is to press the prefix twice, which sends it on to the inner session. That only works when the outer config has a `send-prefix` binding, as shown in the earlier question about changing the prefix to Ctrl-a. Another fix is to use a different prefix for the inner session, such as Ctrl-a for the outer one and Ctrl-b for the inner one. Choose one approach and document it, so the keys do not feel random.

## 143: How do you debug a shell key binding that does nothing?

Find out what the terminal sends for the key. Run `cat -v` in a shell, press the key, then Enter, and read the escape code it prints. Compare that code with the key sequence the shell or tmux expects. Terminal emulators can send different codes for the same key, so a binding that works in one app can fail in another.

## 144: How does fzf find and cache its input, and why does large input get slow?

fzf reads its input from standard input as it arrives, and it starts showing matches before the list is complete. A very large list still costs memory and time to filter on each keystroke. To speed this up, make the source command produce fewer lines, such as searching only the current project, and use `--tiebreak` or `--nth` to limit which fields are matched.

## 145: How do you make a command history search in fzf show each command once?

The `history` output has a number in front of each line, so a plain `awk` de-duplication would never match. Strip the number with `sed`, then walk the lines from the end so the newest copy of each command is the one that stays. This works without `tac`, which macOS does not ship.

```bash
history | sed 's/^ *[0-9]* *//' \
  | awk '{ line[NR] = $0 } END { for (i = NR; i > 0; i--) if (!seen[line[i]]++) print line[i] }' \
  | fzf
```

Check the output in your shell, because the exact `history` format differs a little between bash and zsh.

## 146: Which parts of a jq filter cost the most when you run it on a big file?

Each step in a pipeline processes the whole output of the step before it, so a `map` followed by a `select` on a huge array creates intermediate values in memory. Filter early to keep the data small, and use `first`, `limit` or streaming to stop reading when you have enough.

## 147: How does jq compare with yq or gron for working with structured data?

jq works on JSON with its own filter language, and it is very flexible for transforms. yq does a similar job for YAML and can read other formats in some versions, but its features depend on which yq you install. gron turns JSON into lines of assignments, which makes it easy to grep for a value. Use jq for transforms and scripts, and gron when you need to search a document you do not know well.

## 148: Why does a new direnv setting not show up in a pane that is already open?

direnv updates the environment when the shell shows its next prompt, so panes that were idle still have the old values until you press Enter. Each new shell or pane loads the current `.envrc` when the hook runs. Run `direnv reload` in an open shell to load the change right away, and use `direnv status` to see whether the file is approved.

## 149: How would you explain the difference between a login shell and an interactive shell to a new teammate?

An interactive shell reads commands from a terminal and shows a prompt, such as a shell in a tmux pane. A login shell is the first shell started for a user session, such as a shell from an SSH login. Login shells read the profile files first, and interactive shells read the rc files. A shell can be interactive without being a login shell, which is why tmux panes usually read `.zshrc` but not the profile file.

## 150: What makes a terminal setup productive for a team, and what should stay out of the shared config?

A shared setup should be small, documented and easy to undo. Keep the common parts in the repo, such as the prefix, key bindings, the fzf and ripgrep defaults and a few aliases that the team agrees on. Keep personal taste, machine specific paths and secrets in local override files that are not committed. Review the config when tools change, remove anything nobody uses, and measure startup time now and then so the setup does not slow everyone down over time.
