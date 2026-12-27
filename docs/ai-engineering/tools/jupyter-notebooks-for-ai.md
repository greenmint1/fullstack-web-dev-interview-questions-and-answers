# Jupyter Notebooks for AI Work Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about using Jupyter notebooks for AI and machine learning work: 50 easy, 50 moderate and 50 advanced. The answers target JupyterLab 4.5, Notebook 7, ipykernel 7 and the notebook file format nbformat 4.5, with Jupyter AI v3 for the AI assistant features, as of December 2026. Jupyter changes often, so check the official docs for exact flags and settings.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a Jupyter notebook?](#1-what-is-a-jupyter-notebook)
- [2: What does the name Jupyter mean?](#2-what-does-the-name-jupyter-mean)
- [3: What is the difference between Jupyter Notebook, JupyterLab and Jupyter Lab Desktop?](#3-what-is-the-difference-between-jupyter-notebook-jupyterlab-and-jupyter-lab-desktop)
- [4: How do you install JupyterLab with Python?](#4-how-do-you-install-jupyterlab-with-python)
- [5: How do you start the classic Jupyter Notebook interface?](#5-how-do-you-start-the-classic-jupyter-notebook-interface)
- [6: What is a kernel?](#6-what-is-a-kernel)
- [7: What is a cell in a notebook?](#7-what-is-a-cell-in-a-notebook)
- [8: What is the difference between command mode and edit mode?](#8-what-is-the-difference-between-command-mode-and-edit-mode)
- [9: How do you run a cell?](#9-how-do-you-run-a-cell)
- [10: What does the number in square brackets next to a code cell mean?](#10-what-does-the-number-in-square-brackets-next-to-a-code-cell-mean)
- [11: What is Markdown used for in a notebook?](#11-what-is-markdown-used-for-in-a-notebook)
- [12: How do you create a new notebook in JupyterLab?](#12-how-do-you-create-a-new-notebook-in-jupyterlab)
- [13: How do you save a notebook?](#13-how-do-you-save-a-notebook)
- [14: What file format does a notebook use?](#14-what-file-format-does-a-notebook-use)
- [15: What is nbformat?](#15-what-is-nbformat)
- [16: How do you install a new Python package in a notebook?](#16-how-do-you-install-a-new-python-package-in-a-notebook)
- [17: What is a magic command?](#17-what-is-a-magic-command)
- [18: What does the %time magic do?](#18-what-does-the-time-magic-do)
- [19: How do you run a shell command in a notebook?](#19-how-do-you-run-a-shell-command-in-a-notebook)
- [20: How do you run a Python script from a notebook?](#20-how-do-you-run-a-python-script-from-a-notebook)
- [21: What is the difference between running a script with %run and importing it?](#21-what-is-the-difference-between-running-a-script-with-run-and-importing-it)
- [22: What does the _ variable hold in a notebook?](#22-what-does-the-_-variable-hold-in-a-notebook)
- [23: What is the Out dictionary?](#23-what-is-the-out-dictionary)
- [24: How do you clear the output of a notebook?](#24-how-do-you-clear-the-output-of-a-notebook)
- [25: How do you restart a kernel?](#25-how-do-you-restart-a-kernel)
- [26: What is hidden state in a notebook?](#26-what-is-hidden-state-in-a-notebook)
- [27: How do you load a CSV file with pandas in a notebook?](#27-how-do-you-load-a-csv-file-with-pandas-in-a-notebook)
- [28: How do you show a chart in a notebook?](#28-how-do-you-show-a-chart-in-a-notebook)
- [29: What is the purpose of the %matplotlib magic?](#29-what-is-the-purpose-of-the-matplotlib-magic)
- [30: How do you display a DataFrame with more rows or columns?](#30-how-do-you-display-a-dataframe-with-more-rows-or-columns)
- [31: What is the display function in IPython?](#31-what-is-the-display-function-in-ipython)
- [32: How do you show an image in a notebook?](#32-how-do-you-show-an-image-in-a-notebook)
- [33: What is an interactive widget in a notebook?](#33-what-is-an-interactive-widget-in-a-notebook)
- [34: How do you make a simple slider in a notebook?](#34-how-do-you-make-a-simple-slider-in-a-notebook)
- [35: What is Google Colab?](#35-what-is-google-colab)
- [36: What is Kaggle Notebooks?](#36-what-is-kaggle-notebooks)
- [37: Can you open a .ipynb file in VS Code?](#37-can-you-open-a-ipynb-file-in-vs-code)
- [38: What is the difference between a notebook and a Python script for AI work?](#38-what-is-the-difference-between-a-notebook-and-a-python-script-for-ai-work)
- [39: What is a virtual environment, and why use one with notebooks?](#39-what-is-a-virtual-environment-and-why-use-one-with-notebooks)
- [40: How do you make a virtual environment show up as a kernel?](#40-how-do-you-make-a-virtual-environment-show-up-as-a-kernel)
- [41: How do you list the kernels installed on your machine?](#41-how-do-you-list-the-kernels-installed-on-your-machine)
- [42: What is a kernelspec?](#42-what-is-a-kernelspec)
- [43: How do you remove a kernel you no longer need?](#43-how-do-you-remove-a-kernel-you-no-longer-need)
- [44: What is the file browser in JupyterLab?](#44-what-is-the-file-browser-in-jupyterlab)
- [45: How do you upload a file to a Jupyter server?](#45-how-do-you-upload-a-file-to-a-jupyter-server)
- [46: What is the terminal in JupyterLab used for?](#46-what-is-the-terminal-in-jupyterlab-used-for)
- [47: What is the Launcher?](#47-what-is-the-launcher)
- [48: How do you check your GPU from a notebook?](#48-how-do-you-check-your-gpu-from-a-notebook)
- [49: What is a notebook checkpoint?](#49-what-is-a-notebook-checkpoint)
- [50: How do you open a notebook from the command line on a remote machine?](#50-how-do-you-open-a-notebook-from-the-command-line-on-a-remote-machine)

### Moderate Questions (51-100)

- [51: How do you run a notebook from top to bottom without a manual step?](#51-how-do-you-run-a-notebook-from-top-to-bottom-without-a-manual-step)
- [52: What is papermill and when would you use it?](#52-what-is-papermill-and-when-would-you-use-it)
- [53: How do you tag a cell so papermill can find its parameters?](#53-how-do-you-tag-a-cell-so-papermill-can-find-its-parameters)
- [54: How do you convert a notebook to a plain Python script?](#54-how-do-you-convert-a-notebook-to-a-plain-python-script)
- [55: What is Jupytext?](#55-what-is-jupytext)
- [56: Why should you keep outputs out of version control?](#56-why-should-you-keep-outputs-out-of-version-control)
- [57: What does nbstripout do?](#57-what-does-nbstripout-do)
- [58: How do you handle secrets, such as an API key, in a notebook?](#58-how-do-you-handle-secrets-such-as-an-api-key-in-a-notebook)
- [59: How do you load environment variables from a .env file in a notebook?](#59-how-do-you-load-environment-variables-from-a-env-file-in-a-notebook)
- [60: What does %load_ext autoreload with %autoreload 2 do?](#60-what-does-load_ext-autoreload-with-autoreload-2-do)
- [61: What is the difference between %autoreload 1 and %autoreload 2?](#61-what-is-the-difference-between-autoreload-1-and-autoreload-2)
- [62: How do you structure a notebook for an AI experiment so it is easy to review?](#62-how-do-you-structure-a-notebook-for-an-ai-experiment-so-it-is-easy-to-review)
- [63: How do you keep training code and notebook code in sync?](#63-how-do-you-keep-training-code-and-notebook-code-in-sync)
- [64: How do you set a random seed for a reproducible experiment in a notebook?](#64-how-do-you-set-a-random-seed-for-a-reproducible-experiment-in-a-notebook)
- [65: How do you pin the packages a notebook needs?](#65-how-do-you-pin-the-packages-a-notebook-needs)
- [66: How do you run a notebook in a GPU environment on a cloud machine?](#66-how-do-you-run-a-notebook-in-a-gpu-environment-on-a-cloud-machine)
- [67: What is the difference between !pip install and %pip install?](#67-what-is-the-difference-between-pip-install-and-pip-install)
- [68: Why might a package install work but import still fail in a notebook?](#68-why-might-a-package-install-work-but-import-still-fail-in-a-notebook)
- [69: What is sys.executable used for in a notebook?](#69-what-is-sysexecutable-used-for-in-a-notebook)
- [70: How do you measure memory use of a DataFrame in a notebook?](#70-how-do-you-measure-memory-use-of-a-dataframe-in-a-notebook)
- [71: How do you profile slow code in a notebook?](#71-how-do-you-profile-slow-code-in-a-notebook)
- [72: What is the %%writefile magic for?](#72-what-is-the-writefile-magic-for)
- [73: What does %store do?](#73-what-does-store-do)
- [74: Why is Parquet a good format to save data between notebooks?](#74-why-is-parquet-a-good-format-to-save-data-between-notebooks)
- [75: How do you avoid running out of memory when training on a large dataset in a notebook?](#75-how-do-you-avoid-running-out-of-memory-when-training-on-a-large-dataset-in-a-notebook)
- [76: Does del free the memory of a large object?](#76-does-del-free-the-memory-of-a-large-object)
- [77: How do you track an experiment from a notebook?](#77-how-do-you-track-an-experiment-from-a-notebook)
- [78: What is TensorBoard and can you use it in a notebook?](#78-what-is-tensorboard-and-can-you-use-it-in-a-notebook)
- [79: How do you use a Hugging Face model in a notebook?](#79-how-do-you-use-a-hugging-face-model-in-a-notebook)
- [80: How do you call an LLM API from a notebook?](#80-how-do-you-call-an-llm-api-from-a-notebook)
- [81: How do you show a progress bar for a long loop in a notebook?](#81-how-do-you-show-a-progress-bar-for-a-long-loop-in-a-notebook)
- [82: What is the difference between %%capture and the ; at the end of a line?](#82-what-is-the-difference-between-capture-and-the--at-the-end-of-a-line)
- [83: How do you show all the variables defined in a notebook?](#83-how-do-you-show-all-the-variables-defined-in-a-notebook)
- [84: How do you reset the notebook namespace without restarting the kernel?](#84-how-do-you-reset-the-notebook-namespace-without-restarting-the-kernel)
- [85: How do you debug an error in a notebook?](#85-how-do-you-debug-an-error-in-a-notebook)
- [86: How do you use the JupyterLab debugger?](#86-how-do-you-use-the-jupyterlab-debugger)
- [87: Why does a notebook work on your machine but fail on a teammate's machine?](#87-why-does-a-notebook-work-on-your-machine-but-fail-on-a-teammates-machine)
- [88: How do you use relative paths in a notebook?](#88-how-do-you-use-relative-paths-in-a-notebook)
- [89: How do you read a large CSV file in chunks?](#89-how-do-you-read-a-large-csv-file-in-chunks)
- [90: How do you show a notebook as a web app?](#90-how-do-you-show-a-notebook-as-a-web-app)
- [91: How do you share a notebook with someone who needs to read the results?](#91-how-do-you-share-a-notebook-with-someone-who-needs-to-read-the-results)
- [92: What is the difference between nbconvert to HTML and Voila?](#92-what-is-the-difference-between-nbconvert-to-html-and-voila)
- [93: How do you use Git with notebooks?](#93-how-do-you-use-git-with-notebooks)
- [94: What is nbdime?](#94-what-is-nbdime)
- [95: How do you use a notebook inside a Docker container?](#95-how-do-you-use-a-notebook-inside-a-docker-container)
- [96: How do you protect a Jupyter server with a password?](#96-how-do-you-protect-a-jupyter-server-with-a-password)
- [97: What is the token in the Jupyter URL?](#97-what-is-the-token-in-the-jupyter-url)
- [98: How do you change the port or IP address for JupyterLab?](#98-how-do-you-change-the-port-or-ip-address-for-jupyterlab)
- [99: What is the difference between a notebook kernel crash and an exception?](#99-what-is-the-difference-between-a-notebook-kernel-crash-and-an-exception)
- [100: How do you make a notebook easier to read for a teammate?](#100-how-do-you-make-a-notebook-easier-to-read-for-a-teammate)

### Advanced Questions (101-150)

- [101: How is a Jupyter notebook kernel different from the Jupyter server?](#101-how-is-a-jupyter-notebook-kernel-different-from-the-jupyter-server)
- [102: What is the Jupyter messaging protocol?](#102-what-is-the-jupyter-messaging-protocol)
- [103: What are the main channels in the kernel connection?](#103-what-are-the-main-channels-in-the-kernel-connection)
- [104: How does a kernel interrupt work?](#104-how-does-a-kernel-interrupt-work)
- [105: How are notebook outputs stored in the file?](#105-how-are-notebook-outputs-stored-in-the-file)
- [106: What is the nbformat 4.5 change about cell IDs?](#106-what-is-the-nbformat-45-change-about-cell-ids)
- [107: How do you validate a notebook file with the nbformat library?](#107-how-do-you-validate-a-notebook-file-with-the-nbformat-library)
- [108: How would you write a notebook from code, for example a generated report?](#108-how-would-you-write-a-notebook-from-code-for-example-a-generated-report)
- [109: How does nbconvert process a notebook?](#109-how-does-nbconvert-process-a-notebook)
- [110: What is the execution preprocessor in nbconvert?](#110-what-is-the-execution-preprocessor-in-nbconvert)
- [111: How do you stop a notebook from hiding errors in an automated run?](#111-how-do-you-stop-a-notebook-from-hiding-errors-in-an-automated-run)
- [112: How would you run notebooks in a CI pipeline?](#112-how-would-you-run-notebooks-in-a-ci-pipeline)
- [113: What are the risks of running notebooks on a shared server?](#113-what-are-the-risks-of-running-notebooks-on-a-shared-server)
- [114: How do you run JupyterHub for a team?](#114-how-do-you-run-jupyterhub-for-a-team)
- [115: What is the difference between JupyterHub and a plain JupyterLab server?](#115-what-is-the-difference-between-jupyterhub-and-a-plain-jupyterlab-server)
- [116: How do you make a notebook reproducible across environments?](#116-how-do-you-make-a-notebook-reproducible-across-environments)
- [117: How do you handle a notebook that uses a lot of GPU memory and does not release it?](#117-how-do-you-handle-a-notebook-that-uses-a-lot-of-gpu-memory-and-does-not-release-it)
- [118: How do you run training across several GPUs from a notebook?](#118-how-do-you-run-training-across-several-gpus-from-a-notebook)
- [119: Why might a multi-process job fail inside a notebook?](#119-why-might-a-multi-process-job-fail-inside-a-notebook)
- [120: What is the Jupyter AI project?](#120-what-is-the-jupyter-ai-project)
- [121: How do you load the Jupyter AI magic commands?](#121-how-do-you-load-the-jupyter-ai-magic-commands)
- [122: What are the risks of sending notebook content to a model through an AI assistant?](#122-what-are-the-risks-of-sending-notebook-content-to-a-model-through-an-ai-assistant)
- [123: How do you make a notebook safe to run when it includes an LLM call?](#123-how-do-you-make-a-notebook-safe-to-run-when-it-includes-an-llm-call)
- [124: How do you test code that lives in a notebook?](#124-how-do-you-test-code-that-lives-in-a-notebook)
- [125: What is the difference between a notebook and a pipeline for AI work?](#125-what-is-the-difference-between-a-notebook-and-a-pipeline-for-ai-work)
- [126: How do you keep a notebook from holding a large dataset in memory for the whole session?](#126-how-do-you-keep-a-notebook-from-holding-a-large-dataset-in-memory-for-the-whole-session)
- [127: Why does pandas memory use grow when you run the same cell many times?](#127-why-does-pandas-memory-use-grow-when-you-run-the-same-cell-many-times)
- [128: How does Python's garbage collector handle reference cycles in a notebook?](#128-how-does-pythons-garbage-collector-handle-reference-cycles-in-a-notebook)
- [129: How do you diagnose a memory leak in a long notebook session?](#129-how-do-you-diagnose-a-memory-leak-in-a-long-notebook-session)
- [130: What is the cost of storing many figures in a notebook?](#130-what-is-the-cost-of-storing-many-figures-in-a-notebook)
- [131: How do you handle time zones and dates in a notebook used for analysis?](#131-how-do-you-handle-time-zones-and-dates-in-a-notebook-used-for-analysis)
- [132: How would you choose between a notebook, Streamlit and Gradio for a model demo?](#132-how-would-you-choose-between-a-notebook-streamlit-and-gradio-for-a-model-demo)
- [133: How do you move a notebook experiment into a production service?](#133-how-do-you-move-a-notebook-experiment-into-a-production-service)
- [134: What is a safe way to save a trained model from a notebook?](#134-what-is-a-safe-way-to-save-a-trained-model-from-a-notebook)
- [135: What are the security risks of unpickling a model file?](#135-what-are-the-security-risks-of-unpickling-a-model-file)
- [136: How do you secure a notebook server that is reachable from a network?](#136-how-do-you-secure-a-notebook-server-that-is-reachable-from-a-network)
- [137: What is the Jupyter server's allow_origin and why does it matter?](#137-what-is-the-jupyter-servers-allow_origin-and-why-does-it-matter)
- [138: How do you handle a notebook that reads a file path from a user input?](#138-how-do-you-handle-a-notebook-that-reads-a-file-path-from-a-user-input)
- [139: What is the difference between a kernel's namespace and a notebook's file on disk?](#139-what-is-the-difference-between-a-kernels-namespace-and-a-notebooks-file-on-disk)
- [140: How do you handle a notebook that needs a different Python version from the one the server uses?](#140-how-do-you-handle-a-notebook-that-needs-a-different-python-version-from-the-one-the-server-uses)
- [141: How do you design a notebook for a team that uses it in a code review?](#141-how-do-you-design-a-notebook-for-a-team-that-uses-it-in-a-code-review)
- [142: What are the trade-offs of storing data inside the notebook versus loading it from a file?](#142-what-are-the-trade-offs-of-storing-data-inside-the-notebook-versus-loading-it-from-a-file)
- [143: How do you handle a cell that runs a long job without losing progress?](#143-how-do-you-handle-a-cell-that-runs-a-long-job-without-losing-progress)
- [144: What does the autosave interval in JupyterLab control?](#144-what-does-the-autosave-interval-in-jupyterlab-control)
- [145: What happens to the kernel state when the browser tab closes?](#145-what-happens-to-the-kernel-state-when-the-browser-tab-closes)
- [146: How do you set up an idle timeout for kernels?](#146-how-do-you-set-up-an-idle-timeout-for-kernels)
- [147: How do you monitor notebook server resource use?](#147-how-do-you-monitor-notebook-server-resource-use)
- [148: What is the risk of an AI assistant editing a notebook file directly?](#148-what-is-the-risk-of-an-ai-assistant-editing-a-notebook-file-directly)
- [149: How would you design a notebook-based evaluation of an LLM feature?](#149-how-would-you-design-a-notebook-based-evaluation-of-an-llm-feature)
- [150: When should a team stop using notebooks for an AI project and move to other tooling?](#150-when-should-a-team-stop-using-notebooks-for-an-ai-project-and-move-to-other-tooling)

---

# Easy Questions (1-50)

## 1: What is a Jupyter notebook?

A Jupyter notebook is a document, saved as an `.ipynb` file, that mixes live code, text, equations, charts and output in one place. You run the code cells one at a time in a kernel, and the results appear under each cell.

Notebooks are popular in AI work because you can load data, try a model, look at the result and change the next step without rerunning the whole project.

## 2: What does the name Jupyter mean?

Jupyter is short for Julia, Python and R, the three languages the project was first built to support. Today Jupyter works with many languages through kernels, and Python is the most common one for AI work.

## 3: What is the difference between Jupyter Notebook, JupyterLab and Jupyter Lab Desktop?

Jupyter Notebook is the classic single-document interface. JupyterLab is a more flexible interface where you can open notebooks, terminals, text files and consoles in tabs and panels. Notebook 7 is built on the JupyterLab components, so both interfaces look and behave much the same.

JupyterLab is the one most teams use today, and it is the interface this file assumes unless it says otherwise.

## 4: How do you install JupyterLab with Python?

You can install it with pip into a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install jupyterlab
```

Then start it with `jupyter lab`. Your browser opens at a local address, usually `http://localhost:8888/lab`.

## 5: How do you start the classic Jupyter Notebook interface?

Install the `notebook` package and run `jupyter notebook`:

```bash
pip install notebook
jupyter notebook
```

Notebook 7 uses the same frontend as JupyterLab, so the two interfaces share most of their features.

## 6: What is a kernel?

A kernel is the process that runs the code in your notebook. When you run a cell, the notebook sends the code to the kernel, and the kernel sends the output back. For Python notebooks, the kernel is provided by the `ipykernel` package.

## 7: What is a cell in a notebook?

A cell is one block in the notebook. The main cell types are code cells, which run in the kernel, and Markdown cells, which hold formatted text, headings, images and LaTeX math. The Raw cell type is kept as plain text and is not run or rendered.

## 8: What is the difference between command mode and edit mode?

Edit mode lets you type inside a cell. Command mode lets you act on cells as a whole, such as moving them, changing their type or deleting them. In JupyterLab, press `Enter` to go into edit mode and `Esc` to go into command mode.

## 9: How do you run a cell?

Press `Shift+Enter` to run the cell and move to the next one. Press `Ctrl+Enter` to run the cell and stay on it. The run button in the toolbar does the same thing for the selected cell.

## 10: What does the number in square brackets next to a code cell mean?

It is the execution count. For example, `In [3]:` means this was the third cell run in the current kernel session. An empty `In [ ]:` means the cell has not run yet, and `In [*]:` means it is still running.

## 11: What is Markdown used for in a notebook?

Markdown cells explain what the code does. You can write headings, lists, links, tables and images, and you can write LaTeX math between dollar signs, such as `$E = mc^2$`. For AI work, Markdown cells are where you record your data source, model choice and results.

## 12: How do you create a new notebook in JupyterLab?

Open the Launcher and click the Python 3 notebook tile, or use the File menu and choose New, then Notebook. You can also choose a different kernel if more than one is installed.

## 13: How do you save a notebook?

Press `Ctrl+S` or `Cmd+S` on macOS, or choose File and then Save Notebook. Jupyter also saves on a timer, and it keeps checkpoints you can restore from the File menu.

## 14: What file format does a notebook use?

Notebooks are saved as JSON files with the `.ipynb` extension. The JSON holds the cells, their source code, their outputs and some metadata. Because it is plain JSON, you can read it with Python's `json` module or with the `nbformat` library.

## 15: What is nbformat?

`nbformat` is the Python library that reads, writes and validates `.ipynb` files. It is the reference implementation of the notebook file format.

```python
import nbformat

nb = nbformat.read("analysis.ipynb", as_version=4)
print(len(nb.cells), "cells")
```

## 16: How do you install a new Python package in a notebook?

Use the `%pip` magic in a cell. It installs into the environment that the kernel is using, which is safer than `!pip` because `!pip` can install into a different Python environment.

```python
%pip install scikit-learn
```

After installing, you may need to restart the kernel so the new package loads.

## 17: What is a magic command?

A magic command is a shortcut that IPython supports inside a notebook. A line magic starts with one `%`, such as `%time`, and applies to one line. A cell magic starts with `%%` and applies to the whole cell, such as `%%time` or `%%bash`.

## 18: What does the %time magic do?

`%time` measures how long one statement takes to run. `%timeit` runs a statement many times and gives an average. Use `%%time` at the top of a cell to time the whole cell.

```python
%%time
total = sum(i * i for i in range(10_000_000))
```

## 19: How do you run a shell command in a notebook?

Put `!` in front of a shell command, for example `!ls data/`. The output comes back into the notebook. For a whole cell of shell commands, use the `%%bash` cell magic.

```bash
%%bash
python --version
ls -lh data/
```

## 20: How do you run a Python script from a notebook?

Use `%run`. It runs the file in the notebook's kernel, so variables it defines become available in the notebook.

```python
%run preprocess.py
```

## 21: What is the difference between running a script with %run and importing it?

`%run` runs the whole file every time you call it, in the notebook's global namespace. An `import` runs the file once per kernel session and caches it in `sys.modules`. For code you change often, a normal module with `import` and `autoreload` is usually the better choice.

## 22: What does the _ variable hold in a notebook?

In IPython, `_` holds the output of the last cell that returned a value. `__` holds the one before it, and `_N` holds the output of the cell with execution count N. This is handy in a quick check, but it is easy to lose track of in a long notebook.

## 23: What is the Out dictionary?

`Out` is an IPython dictionary that stores the results of cells, keyed by execution count. For example, `Out[2]` gives the value of the cell that ran with `In [2]`. Avoid relying on `Out` in shared code, because the cell order matters.

## 24: How do you clear the output of a notebook?

In JupyterLab, use the Edit menu and choose Clear All Outputs. From the command line, you can use nbconvert:

```bash
jupyter nbconvert --clear-output --inplace analysis.ipynb
```

Clearing outputs before you commit a notebook keeps the diff small and removes data that should not be in version control.

## 25: How do you restart a kernel?

Choose Kernel, then Restart Kernel in JupyterLab. A restart clears all variables and loaded modules, so the next run starts from a clean state. Use Restart Kernel and Run All Cells to check that the notebook works from top to bottom.

## 26: What is hidden state in a notebook?

Hidden state happens when a cell depends on a variable that was set by a cell you ran earlier, or that was deleted from the file. The notebook looks correct on screen, but it fails when someone runs it from top to bottom in a new kernel. Restarting the kernel and running all cells is the usual way to find it.

## 27: How do you load a CSV file with pandas in a notebook?

Import pandas, then read the file into a DataFrame. Look at the first rows with `head()`:

```python
import pandas as pd

df = pd.read_csv("data/customers.csv")
df.head()
```

The last expression in a cell is shown automatically, so you do not need `print()` for a DataFrame.

## 28: How do you show a chart in a notebook?

With matplotlib, you can plot in a cell and the chart appears under it. In notebooks, the `%matplotlib inline` magic is the default for static images. Some libraries, such as Plotly, show interactive charts directly.

```python
import matplotlib.pyplot as plt

plt.plot([1, 2, 3], [2, 4, 9])
plt.title("Training loss")
plt.show()
```

## 29: What is the purpose of the %matplotlib magic?

It sets the backend that matplotlib uses. The `inline` backend shows static images in the output. `%matplotlib widget` (which needs the `ipympl` package) gives an interactive plot where you can zoom and pan.

## 30: How do you display a DataFrame with more rows or columns?

Set pandas display options before you show the data:

```python
import pandas as pd

pd.set_option("display.max_rows", 200)
pd.set_option("display.max_columns", 50)
```

## 31: What is the display function in IPython?

`display` shows an object in the notebook output without ending the cell. It is useful when a cell has several results to show, because only the last expression is shown by default.

```python
from IPython.display import display

display(df.head())
display(df.describe())
```

## 32: How do you show an image in a notebook?

Use `Image` or `display` from `IPython.display`. You can pass a file path, a URL or raw bytes.

```python
from IPython.display import Image, display

display(Image(filename="plots/confusion_matrix.png"))
```

## 33: What is an interactive widget in a notebook?

A widget is a control, such as a slider, dropdown or button, that you can use in the output area to change a value. The `ipywidgets` package provides them. Widgets are useful for trying different settings, such as a learning rate, without editing the code.

## 34: How do you make a simple slider in a notebook?

Use the `interact` helper from `ipywidgets`. Its function arguments become controls.

```python
import ipywidgets as widgets

@widgets.interact(threshold=(0.0, 1.0, 0.05))
def show_threshold(threshold):
    print(f"Current threshold: {threshold:.2f}")
```

## 35: What is Google Colab?

Google Colab is a hosted version of Jupyter notebooks that runs in your browser on Google's servers. It gives you free and paid access to GPUs and TPUs, and it saves notebooks to Google Drive. Colab notebooks are `.ipynb` files, so you can move them between Colab and a local Jupyter install.

## 36: What is Kaggle Notebooks?

Kaggle Notebooks is a hosted Jupyter environment on the Kaggle platform. It comes with datasets and competitions attached, and it offers GPU and TPU runtimes with limits on usage time. It is common for data science practice and competitions.

## 37: Can you open a .ipynb file in VS Code?

Yes. VS Code has a Jupyter extension that opens `.ipynb` files and runs cells in a kernel that you select. You can pick a Python environment as the kernel, so the notebook uses the same packages as your project.

## 38: What is the difference between a notebook and a Python script for AI work?

A notebook is good for exploring data, trying models and showing results step by step. A Python script is better for code that runs on a schedule, is tested or is deployed. Many teams explore in notebooks and then move the stable code into modules and scripts.

## 39: What is a virtual environment, and why use one with notebooks?

A virtual environment is an isolated Python install with its own packages. Using one keeps each project's libraries and versions separate. Create one, install `ipykernel` in it, and register it as a kernel, so the notebook uses the right packages.

## 40: How do you make a virtual environment show up as a kernel?

Install `ipykernel` in the environment, then register it with a display name:

```bash
source .venv/bin/activate
pip install ipykernel
python -m ipykernel install --user --name ai-project --display-name "Python (ai-project)"
```

After that, the kernel appears in the kernel picker in JupyterLab.

## 41: How do you list the kernels installed on your machine?

Run this from a terminal:

```bash
jupyter kernelspec list
```

It prints each kernel name and the folder where its kernel spec is stored.

## 42: What is a kernelspec?

A kernelspec is a small folder with a `kernel.json` file. It tells Jupyter how to start the kernel, including the command, the display name and the language. `ipykernel install` creates one for you.

## 43: How do you remove a kernel you no longer need?

Use the `jupyter kernelspec remove` command with the kernel name:

```bash
jupyter kernelspec remove ai-project
```

## 44: What is the file browser in JupyterLab?

The file browser is the panel on the left side of JupyterLab. It shows the files in the folder where you started Jupyter, and it lets you upload, rename, move and delete files. The folder you start Jupyter in becomes its root.

## 45: How do you upload a file to a Jupyter server?

Use the Upload button in the file browser, or drag the file into the panel. The file is saved on the machine that runs the server, not on your local computer, unless the server is local.

## 46: What is the terminal in JupyterLab used for?

JupyterLab can open a terminal in the same server, from the Launcher or the File menu. You can use it to install packages, run Git commands, check GPU use with `nvidia-smi`, or run long scripts that should not be tied to a notebook.

## 47: What is the Launcher?

The Launcher is the start page in JupyterLab. It shows tiles for new notebooks, consoles, terminals and text files for each kernel and tool that is installed.

## 48: How do you check your GPU from a notebook?

You can run a shell command with `!`:

```bash
!nvidia-smi
```

If the command is not found, there is no NVIDIA driver on that machine. In PyTorch, you can check with `torch.cuda.is_available()`.

## 49: What is a notebook checkpoint?

A checkpoint is a saved copy of the notebook that you can restore. JupyterLab creates one when you save for the first time, and you can make new ones from the File menu. It is a simple way to roll back a bad edit, but it is not a replacement for Git.

## 50: How do you open a notebook from the command line on a remote machine?

Start the server with a fixed address and port, then open it through an SSH tunnel from your computer:

```bash
# on the remote machine
jupyter lab --no-browser --port 8888

# on your computer
ssh -N -L 8888:localhost:8888 user@remote-host
```

Then open `http://localhost:8888` on your computer. Avoid exposing the server to the public internet without a password and HTTPS.

# Moderate Questions (51-100)

## 51: How do you run a notebook from top to bottom without a manual step?

Use nbconvert with the `--execute` flag. It runs every cell in a fresh kernel and saves the result as a new notebook or HTML file. This works well for checking that a notebook is reproducible.

```bash
jupyter nbconvert --to notebook --execute analysis.ipynb --output analysis-run.ipynb
```

Add `--ExecutePreprocessor.timeout=600` to allow cells up to 10 minutes each.

## 52: What is papermill and when would you use it?

Papermill runs a parameterized notebook from the command line or from a pipeline. You tag one cell with `parameters`, and papermill puts your values in a new cell before it runs. It is common for scheduled model training and for running the same notebook on many datasets.

```bash
pip install papermill
papermill train.ipynb train-output.ipynb -p learning_rate 0.01 -p epochs 20
```

## 53: How do you tag a cell so papermill can find its parameters?

Add the `parameters` tag to the cell's metadata. In JupyterLab, you can do this in the Property Inspector under Cell Tags. Papermill inserts the new values after that cell, so later cells see them.

## 54: How do you convert a notebook to a plain Python script?

Use nbconvert with the `script` target. Markdown cells become comments, and code cells are kept in order.

```bash
jupyter nbconvert --to script analysis.ipynb
```

For a clean script that works with diffs, Jupytext is often a better choice.

## 55: What is Jupytext?

Jupytext keeps a notebook and a text version of it in sync. You can store the text version, such as a `.py` file, in Git and keep the `.ipynb` for running. Diffs of the text file are easier to read, because outputs are not stored in it.

```bash
pip install jupytext
jupytext --set-formats ipynb,py:percent analysis.ipynb
```

## 56: Why should you keep outputs out of version control?

Outputs can be large, such as images, big tables or embedded data. They also change on every run, so Git diffs become noisy. Many teams clear outputs with nbconvert before a commit, or use a filter such as nbstripout.

## 57: What does nbstripout do?

nbstripout removes outputs and some metadata from notebooks as you commit them. You install it as a Git filter, so the repository stores clean notebooks while your local copy keeps the outputs.

```bash
pip install nbstripout
nbstripout --install
```

Run it inside the repository you want to filter.

## 58: How do you handle secrets, such as an API key, in a notebook?

Do not write the key in a cell, because the key is saved in the `.ipynb` file and in its outputs. Read it from an environment variable or a `.env` file that is not committed:

```python
import os

api_key = os.environ["OPENAI_API_KEY"]
```

Add the `.env` file to `.gitignore`. If a key was committed, revoke it and create a new one.

## 59: How do you load environment variables from a .env file in a notebook?

Use the python-dotenv package, which reads the file and sets the values in `os.environ`:

```python
from dotenv import load_dotenv

load_dotenv()  # reads .env from the working directory
```

## 60: What does %load_ext autoreload with %autoreload 2 do?

The `autoreload` extension reloads modules you have changed on disk before each cell runs. This lets you edit a helper module in an editor and use the change in the notebook without restarting the kernel. It does not reload objects you already created, so you may need to create them again.

```python
%load_ext autoreload
%autoreload 2

from my_project.features import build_features
```

## 61: What is the difference between %autoreload 1 and %autoreload 2?

Mode 1 reloads only the modules you listed with `%aimport`. Mode 2 reloads all modules before each cell runs, except those excluded. Mode 2 is more convenient but a little slower.

## 62: How do you structure a notebook for an AI experiment so it is easy to review?

Put the imports and config at the top, then the data loading, the cleaning, the features, the training and the evaluation in order. Use a Markdown heading for each step and write down the decision you made at each one. Keep long functions in a `.py` module, so the notebook stays readable.

## 63: How do you keep training code and notebook code in sync?

Move code that is used more than once into a Python package, and import it in the notebook. Use `autoreload` for development and tests in CI for the package. The notebook then shows the experiment, and the package holds the tested logic.

## 64: How do you set a random seed for a reproducible experiment in a notebook?

Set the seed for every library you use, not just one. Common choices are the standard library, NumPy and the framework you train with.

```python
import random
import numpy as np

SEED = 42
random.seed(SEED)
np.random.seed(SEED)
```

For PyTorch, also call `torch.manual_seed(SEED)`. Full determinism can still differ across hardware and library versions.

## 65: How do you pin the packages a notebook needs?

Write a `requirements.txt` file or a `pyproject.toml` file with exact versions for the libraries used. Export the current environment with `pip freeze > requirements.txt` after testing. This lets someone recreate the kernel with the same versions.

## 66: How do you run a notebook in a GPU environment on a cloud machine?

Start a cloud VM or container with a GPU, install JupyterLab and the matching CUDA-enabled framework build, and open the server through a secure tunnel or a managed service. Many teams use a managed platform, such as a hosted notebook service, so the GPU and the storage are set up for them.

## 67: What is the difference between !pip install and %pip install?

`!pip` runs the `pip` command found on the shell `PATH`, which may belong to a different Python. `%pip` runs pip for the Python that the kernel uses. In most notebooks, `%pip` is the one that installs packages the kernel can import.

## 68: Why might a package install work but import still fail in a notebook?

The package may have been installed in a different environment from the one the kernel uses. Check with `import sys; print(sys.executable)` and compare it to the environment you installed into. Selecting the correct kernel, or reinstalling `ipykernel` in that environment, usually fixes it.

## 69: What is sys.executable used for in a notebook?

It is the full path of the Python binary that runs the kernel. Checking it tells you which environment you are in.

```python
import sys

print(sys.executable)
```

## 70: How do you measure memory use of a DataFrame in a notebook?

Use the `memory_usage` method with `deep=True` to count object columns correctly:

```python
df.memory_usage(deep=True).sum() / 1e6  # megabytes
```

Use this to decide whether a dataset fits in RAM before you load more of it.

## 71: How do you profile slow code in a notebook?

Use `%%prun` to see which functions take the most time, or `%lprun` from the line_profiler package to see line-by-line timings. For a quick check of one statement, `%timeit` is enough.

```python
%prun process_batch(batch)
```

## 72: What is the %%writefile magic for?

It writes the contents of a cell to a file. This is handy for creating a small module or config file from a notebook, and then importing or running it.

```python
%%writefile features.py
def add_ratio(df, num, den):
    df[f"{num}_per_{den}"] = df[num] / df[den]
    return df
```

## 73: What does %store do?

`%store` saves a variable to disk so you can load it in another notebook session. Use `%store -r name` to restore it. It is a quick way to pass a value between notebooks, but for larger data a file format such as Parquet is safer.

## 74: Why is Parquet a good format to save data between notebooks?

Parquet is a columnar format that stores types, compresses well and loads fast. It keeps types such as dates and categories, which CSV loses. Use `df.to_parquet("data/clean.parquet")` and `pd.read_parquet` to read it back. It needs a library such as pyarrow installed.

## 75: How do you avoid running out of memory when training on a large dataset in a notebook?

Load data in chunks or use a lazy library such as Polars or Dask. Use smaller data types, such as `float32` instead of `float64`. Delete large objects you no longer need and call `gc.collect()`. Save intermediate results to disk, so a kernel crash does not lose the work.

## 76: Does del free the memory of a large object?

`del` removes one name. The memory is freed only when no other name refers to the object. Other references, such as entries in `Out` or the `_` variable, can keep it alive. Clearing those and calling `gc.collect()` can help.

## 77: How do you track an experiment from a notebook?

Use an experiment tracker such as MLflow, Weights and Biases, or TensorBoard. Log the parameters, metrics and model artifacts from a cell. The tracker stores each run so you can compare them later, which is harder to do by reading saved notebook outputs.

```python
import mlflow

with mlflow.start_run():
    mlflow.log_param("learning_rate", 0.01)
    mlflow.log_metric("val_accuracy", 0.92)
```

## 78: What is TensorBoard and can you use it in a notebook?

TensorBoard is a dashboard for training metrics, graphs and embeddings. In a notebook you can load its extension and show the dashboard inline:

```python
%load_ext tensorboard
%tensorboard --logdir logs
```

## 79: How do you use a Hugging Face model in a notebook?

Install the `transformers` library and load a model and tokenizer by name. The first load downloads the weights to a local cache.

```python
%pip install transformers torch

from transformers import pipeline

classifier = pipeline("sentiment-analysis")
print(classifier("This tutorial is clear."))
```

Check the model card for its license and the exact task name before you use it in a project.

## 80: How do you call an LLM API from a notebook?

Install the provider's SDK and read the key from an environment variable. Keep the prompt and the model name in cells you can edit, so you can compare results. Save the responses to a file, so you do not pay for the same call twice.

```python
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])
```

Keep the model name in one variable at the top, because model names change over time.

## 81: How do you show a progress bar for a long loop in a notebook?

Use `tqdm.notebook`, which draws a widget-based bar in the output area:

```python
from tqdm.notebook import tqdm

for batch in tqdm(batches):
    process(batch)
```

## 82: What is the difference between %%capture and the ; at the end of a line?

`%%capture` hides the output of the whole cell, including errors and printed text. A semicolon at the end of the last line hides only the return value of that expression. Use `%%capture output` to store the text in a variable for later.

## 83: How do you show all the variables defined in a notebook?

Use `%who` for a short list of names, or `%whos` for a table with the type and size of each variable. Use them to spot stale or large objects.

## 84: How do you reset the notebook namespace without restarting the kernel?

Use the `%reset` magic. It removes all variables from the namespace, but it does not clear loaded modules or GPU memory. Restarting the kernel is the only complete reset.

## 85: How do you debug an error in a notebook?

After an exception, run `%debug` in the next cell to open the post-mortem debugger at the line that failed. You can inspect variables and step through the frames. `%pdb on` makes the debugger open automatically for every error.

## 86: How do you use the JupyterLab debugger?

JupyterLab has a visual debugger for Python kernels that you can turn on in the notebook. You set breakpoints in cells and step through the code, and you can inspect variables in a panel. It works with `ipykernel` 6 and later.

## 87: Why does a notebook work on your machine but fail on a teammate's machine?

The usual causes are a different package version, a different kernel, a missing data file or a path that only exists on your machine. Hidden state, such as a cell that was run before the others, is another common reason. Pin the packages, use relative paths and run the notebook from top to bottom in a clean kernel.

## 88: How do you use relative paths in a notebook?

Relative paths are resolved from the notebook's working directory, which is usually the folder that holds the file. To check it, run `import os; os.getcwd()`. Keep data inside the project folder and reference it with paths like `data/raw/train.csv`.

## 89: How do you read a large CSV file in chunks?

Pass `chunksize` to `pd.read_csv`. It returns an iterator of DataFrames, so you can process each part and keep only the summary.

```python
import pandas as pd

total = 0
for chunk in pd.read_csv("data/events.csv", chunksize=100_000):
    total += (chunk["amount"] > 100).sum()
print(total)
```

## 90: How do you show a notebook as a web app?

Use Voila. It runs a notebook on a server and shows only the output and the widgets, not the code cells. It is useful for sharing a model demo with people who do not use Python.

```bash
pip install voila
voila dashboard.ipynb
```

## 91: How do you share a notebook with someone who needs to read the results?

Export it to HTML or PDF with nbconvert. Clear private data first, and check the output for file paths and keys.

```bash
jupyter nbconvert --to html analysis.ipynb
```

## 92: What is the difference between nbconvert to HTML and Voila?

nbconvert makes a static HTML file that holds the outputs at that moment. Voila runs the notebook on a server each time someone opens it, so the outputs are live and widgets work. Use nbconvert for reports and Voila for interactive demos.

## 93: How do you use Git with notebooks?

Commit the `.ipynb` file and the outputs as needed, but add a clean-up step first. Use nbstripout or Jupytext to keep diffs readable. For a notebook diff, a tool such as nbdime can show changed cells and outputs.

## 94: What is nbdime?

nbdime is a tool that compares and merges notebooks. It shows changes at the cell level and can show differences in outputs. It helps when two people edit the same notebook.

## 95: How do you use a notebook inside a Docker container?

Install JupyterLab and your packages in the image, expose the port, and start the server with an IP address that the host can reach. Mount the project folder as a volume so your changes are kept on the host.

```bash
docker run -p 8888:8888 -v "$PWD":/home/jovyan/work jupyter/scipy-notebook
```

The `jupyter/scipy-notebook` image is one of the official Jupyter Docker stacks. Check its tags for the current version.

## 96: How do you protect a Jupyter server with a password?

Set a password with the `jupyter server password` command. It stores a hashed value in your Jupyter config. Do not share the server URL with a token on a public network, and use HTTPS when you open it remotely.

```bash
jupyter server password
```

## 97: What is the token in the Jupyter URL?

The token is a random string that the server prints when it starts. It is the simplest form of login for a local server. Anyone with the full URL can use the server, so do not paste it into a chat or a public repo.

## 98: How do you change the port or IP address for JupyterLab?

Pass the options on the command line, or set them in the Jupyter config file. Use `--port` for the port and `--ip` for the address. Use `--ip 0.0.0.0` only when you know the network is safe, because it accepts connections from any machine.

```bash
jupyter lab --port 9999 --ip 127.0.0.1
```

## 99: What is the difference between a notebook kernel crash and an exception?

An exception is an error that the kernel catches and shows in the cell output. A crash means the kernel process died, usually from running out of memory or from a native library fault. After a crash, the kernel restarts with an empty namespace, so save intermediate results often.

## 100: How do you make a notebook easier to read for a teammate?

Start with a short Markdown cell that states the goal, the data and the result. Use headings for each section, keep cells small and give each output a clear label. Move reusable code into functions or modules, clear noisy outputs and run the notebook from top to bottom before you share it.

# Advanced Questions (101-150)

## 101: How is a Jupyter notebook kernel different from the Jupyter server?

The server handles the web app, file access, sessions and the connection to kernels. A kernel is a separate process that runs the code, and it talks to the server over ZeroMQ sockets using the Jupyter messaging protocol. The server can start, stop and restart kernels without touching the browser UI.

## 102: What is the Jupyter messaging protocol?

It is the set of message types that clients and kernels use to talk. A client sends an `execute_request`, and the kernel replies with `execute_reply`, plus `stream`, `display_data` and `status` messages on the IOPub channel while the code runs. Any frontend that speaks the protocol can work with any compatible kernel.

## 103: What are the main channels in the kernel connection?

The protocol uses several channels: shell for requests and replies, IOPub for broadcast output, stdin for input prompts, control for shutdown and interrupt requests, and heartbeat to check the kernel is alive. Output goes on IOPub, which is why the output can show up while code is still running.

## 104: How does a kernel interrupt work?

The control channel sends an interrupt request, and ipykernel raises a `KeyboardInterrupt` in the running code. Code that is stuck in a native library may not stop, because Python only checks for the signal between bytecode steps. In that case, restart the kernel.

## 105: How are notebook outputs stored in the file?

Each code cell stores its `outputs` list in the JSON, with types such as `stream`, `execute_result`, `display_data` and `error`. Rich outputs keep several MIME types, such as `text/plain`, `text/html` and `image/png`, so the frontend can choose the best one. Images are stored as base64 strings, which is why notebooks with plots get large.

## 106: What is the nbformat 4.5 change about cell IDs?

Since nbformat 4.5, each cell has a required `id` field. The id is a string of 1 to 64 characters, made of letters, digits, hyphens and underscores, and it must be unique in the notebook. Tools use it to track cells across edits, so a tool that drops the field can make the file invalid.

## 107: How do you validate a notebook file with the nbformat library?

Read it with `nbformat.read`, which checks the basic structure, and call `nbformat.validate` to check it against the schema. Validation returns nothing when the notebook is valid and raises an error when it is not.

```python
import nbformat

nb = nbformat.read("analysis.ipynb", as_version=4)
nbformat.validate(nb)
```

## 108: How would you write a notebook from code, for example a generated report?

Build the cells with the `nbformat.v4` helpers, then write the file with `nbformat.write`. Set the cell IDs when you create them, because newer tools expect them.

```python
import nbformat
from nbformat.v4 import new_notebook, new_code_cell, new_markdown_cell

nb = new_notebook(cells=[
    new_markdown_cell("# Weekly metrics"),
    new_code_cell("print('ready')"),
])
nbformat.write(nb, "report.ipynb")
```

## 109: How does nbconvert process a notebook?

nbconvert reads the notebook, passes it through a chain of preprocessors, such as the one that executes cells, and then through a template and exporter, such as HTML or LaTeX. You can add your own preprocessor to change cells before export, for example to hide cells with a certain tag.

## 110: What is the execution preprocessor in nbconvert?

It is the class that runs the code cells in a kernel and fills in their outputs. Its options include the timeout, the kernel name and whether to allow errors. You can set them on the command line, for example `--ExecutePreprocessor.kernel_name=python3`.

## 111: How do you stop a notebook from hiding errors in an automated run?

Set `--ExecutePreprocessor.allow_errors=False`, which is the default. With the default, nbconvert stops at the first failing cell and returns a non-zero exit code. Check the exit code in CI, and keep the failing notebook output for review.

## 112: How would you run notebooks in a CI pipeline?

Create a clean environment from a lock file, run nbconvert with `--execute` on each notebook in a fixed order, and fail the job on any error. Use small sample data in CI and a fixed seed. Keep the tests for shared logic in `pytest`, not in the notebook.

## 113: What are the risks of running notebooks on a shared server?

A notebook can run any code with the server's permissions, read files in the server folder and use its network access. A user can also exhaust CPU, memory or GPU time for others. Use separate user accounts or containers, set resource limits and keep secrets out of the shared folder.

## 114: How do you run JupyterHub for a team?

JupyterHub is a multi-user server. It starts a single-user notebook server for each person, handles login through an authenticator and runs the servers on a spawner, such as Docker or Kubernetes. Teams use it with Kubernetes and Zero to JupyterHub, which is a Helm-based setup for the cluster.

## 115: What is the difference between JupyterHub and a plain JupyterLab server?

A plain server is one user and one process with one set of files. JupyterHub gives each user their own server, storage and environment, and manages login and resource use. It adds moving parts, so use it only when several people need their own notebook environments.

## 116: How do you make a notebook reproducible across environments?

Pin the Python version and the exact package versions in a lock file. Record the data version, such as a file hash or a dataset snapshot. Set seeds, avoid network calls in the critical steps and store the environment definition, such as a Dockerfile, with the notebook. Then a clean run gives the same results on another machine.

## 117: How do you handle a notebook that uses a lot of GPU memory and does not release it?

Some frameworks cache memory in the process, so `del` alone does not free it. Restart the kernel between experiments, or run each experiment in a subprocess with papermill or nbconvert. In PyTorch, `torch.cuda.empty_cache()` releases cached blocks, but tensors that still have references stay in memory.

## 118: How do you run training across several GPUs from a notebook?

Multi-GPU training in PyTorch uses `torch.distributed` and launch tools such as `torchrun`. A kernel is a single process, so the common pattern is to put the training code in a script, call it from a shell command and show only the results in the notebook. Some frameworks support multi-process setups from notebooks, but they need care with the start method.

## 119: Why might a multi-process job fail inside a notebook?

Some start methods, such as `fork` on macOS and some Linux setups, do not work well with a kernel that has already loaded CUDA or threads. Functions defined in a notebook cell may not be picklable for worker processes. Moving the worker code into an importable module fixes many of these failures.

## 120: What is the Jupyter AI project?

Jupyter AI adds generative AI features to JupyterLab and IPython. In v3 it provides a chat panel, a notebook assistant and the `%ai` and `%%ai` magic commands through the separate `jupyter-ai-magic-commands` package. You choose the model provider, and the package sends your prompts to it.

## 121: How do you load the Jupyter AI magic commands?

Install the package in the kernel environment, then load the extension in a cell.

```python
%pip install jupyter-ai-magic-commands
%load_ext jupyter_ai_magic_commands
```

Run `%ai help` to see the syntax for the current version.

## 122: What are the risks of sending notebook content to a model through an AI assistant?

Code, data and outputs in the notebook can leave your machine, which may break data rules or contracts. Check which cells and files the assistant can read, and do not send secrets or personal data. Use a provider with the data terms you need, or a local model when the data must stay inside your network.

## 123: How do you make a notebook safe to run when it includes an LLM call?

Put a limit on the number of calls, the tokens per call and the total spend, and set a timeout. Use a retry with backoff for rate limits. Log the prompt, model and response version, and keep the API key out of the notebook. Add a cell that checks the cost before the full run.

## 124: How do you test code that lives in a notebook?

Move the logic into a module and test it with `pytest`. You can also run a notebook as a test with nbconvert or papermill, and check its outputs or saved metrics. Avoid testing a notebook by its printed output alone, because the output may change without a bug.

## 125: What is the difference between a notebook and a pipeline for AI work?

A notebook is interactive and holds state in the kernel. A pipeline is a set of steps that run in a fixed order, with inputs, outputs and logs for each step. Tools such as Kubeflow Pipelines, Airflow and Prefect run the steps, and a notebook can be one of the steps.

## 126: How do you keep a notebook from holding a large dataset in memory for the whole session?

Read only the columns you need, filter early, and use lazy frames in Polars or Dask. Save the result to Parquet and restart the kernel. A good rule is to keep one stage per kernel session, so memory is freed when the stage ends.

## 127: Why does pandas memory use grow when you run the same cell many times?

Each run can create new copies of the DataFrame, and the old copies stay referenced by names, by `Out` or by closures in a list. The memory is not released until those references go. Assign new results to new names only when needed, and clear the references you no longer need.

## 128: How does Python's garbage collector handle reference cycles in a notebook?

Reference counting frees most objects at once, but cycles, such as two objects that point to each other, are cleaned up by the cyclic garbage collector. Large graphs of objects, such as a model with callbacks, can keep memory longer than expected. Calling `gc.collect()` forces a collection, which helps when you check memory use.

## 129: How do you diagnose a memory leak in a long notebook session?

Track the process memory over time with a tool such as `psutil` in a background cell or a monitor. Use `tracemalloc` to find the lines that allocate the most memory. Compare snapshots before and after a step. Restart the kernel and check whether the memory is back to normal.

```python
import tracemalloc

tracemalloc.start()
# run the step
snapshot = tracemalloc.take_snapshot()
for stat in snapshot.statistics("lineno")[:5]:
    print(stat)
```

## 130: What is the cost of storing many figures in a notebook?

Each figure is stored as an image in the file, so the notebook grows with every plot, and the file can take a long time to open in the browser. Save plots to files with `savefig` and link to them, or clear the outputs before you save the notebook. Close figures with `plt.close()` so they do not stay in memory.

## 131: How do you handle time zones and dates in a notebook used for analysis?

Store timestamps in UTC, convert them when you display them, and use `pd.Timestamp` with a time zone object. Avoid naive datetimes when data comes from more than one source. The `zoneinfo` module in the standard library gives you named time zones.

## 132: How would you choose between a notebook, Streamlit and Gradio for a model demo?

A notebook is best for the team that builds the model. Streamlit and Gradio are better for a demo that other people use, because they are apps with a stable layout and run as a service. Gradio also makes it easy to share a link. Pick the tool by who uses the demo and how often it changes.

## 133: How do you move a notebook experiment into a production service?

Extract the data loading, feature code and model code into a package with tests. Save the trained model with a versioned format and record its inputs and metrics. Write a service that loads the model and serves predictions, and remove notebook-only code such as plots and prints. Monitor the model after release.

## 134: What is a safe way to save a trained model from a notebook?

Use the format of the framework, such as `joblib` or `pickle` for scikit-learn models, or `save_pretrained` for Hugging Face models. Pickle can run code on load, so only load files you trust. Save the model with its version, the library versions and the training data version, so you can load it again later.

## 135: What are the security risks of unpickling a model file?

Pickle runs code while it loads an object. A file from an unknown source can run any code on your machine. Use a safer format where possible, check the file's source and hash, and load it in an isolated environment.

## 136: How do you secure a notebook server that is reachable from a network?

Use a strong token or password, serve it over HTTPS with a reverse proxy, and limit the allowed IP addresses. Keep the server on a private network when possible, and do not run it as root. Update JupyterLab and its extensions, and review which extensions are installed.

## 137: What is the Jupyter server's allow_origin and why does it matter?

It controls which websites can make cross-origin requests to the server. A wrong value can let another site use your kernel while you are logged in. Keep the default, or set it to your own domain only. Check the setting after you change the server config.

## 138: How do you handle a notebook that reads a file path from a user input?

Treat the path as untrusted. Resolve it against an allowed folder, reject paths that escape that folder and never run the content as code. On a shared server, the notebook can otherwise read any file that the server account can read.

## 139: What is the difference between a kernel's namespace and a notebook's file on disk?

The kernel namespace holds the live objects, such as variables and open files. The `.ipynb` file holds the code and the saved outputs. Editing a cell in the file does not change objects already created in the kernel, and changing objects in the kernel does not change the file. This gap is the source of most hidden state problems.

## 140: How do you handle a notebook that needs a different Python version from the one the server uses?

Create an environment with the required version, install `ipykernel` in it, and register it as a kernel. Pick that kernel in the notebook. Tools such as `uv` or conda can install the Python version for you, and the server itself can keep its own version.

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
pip install ipykernel
python -m ipykernel install --user --name py312 --display-name "Python 3.12"
```

## 141: How do you design a notebook for a team that uses it in a code review?

Keep the code cells short, use functions for steps that repeat, and clear the outputs that are not needed. Put the conclusion at the top, and include the metrics and data version. Use Jupytext so reviewers see a readable diff of the code, and link the notebook to the issue or experiment it answers.

## 142: What are the trade-offs of storing data inside the notebook versus loading it from a file?

Embedding a small sample in a cell makes the notebook self-contained and easy to share, but it makes the file large and hides the real data source. Loading from a file or a data store keeps the notebook small and makes the data version explicit, but the notebook depends on that path and access. For real projects, load from a versioned source and keep only a tiny sample in tests.

## 143: How do you handle a cell that runs a long job without losing progress?

Save partial results to disk after each step, and make the step resume from the last saved point. Use a checkpoint for model training, so the job can restart from the last epoch. Run very long jobs as a script or a batch job, because a browser disconnect or a kernel restart stops the notebook run.

## 144: What does the autosave interval in JupyterLab control?

It sets how often JupyterLab saves the notebook file. A short interval protects against lost edits, but it saves a lot of writes when you edit large notebooks. The value is set in seconds in the settings, and it applies to the file, not to the kernel state.

## 145: What happens to the kernel state when the browser tab closes?

The kernel keeps running on the server, and the session stays open until the server or the kernel is shut down or idle timeouts expire. When you reconnect, you see the same variables and outputs. This is why a long run can keep using memory after you close the tab, and why you should shut down kernels you no longer need.

## 146: How do you set up an idle timeout for kernels?

JupyterLab and Jupyter Server can shut down idle kernels and sessions after a set time. The setting lives in the Jupyter server config, under the `MappingKernelManager` options, such as `cull_idle_timeout` and `cull_interval`. Check the current names in the docs for your server version before you set them.

## 147: How do you monitor notebook server resource use?

Use the server's API for sessions and kernels, a system tool such as `top` or `nvidia-smi`, and metrics exported to your monitoring system. Track CPU, RAM, GPU memory and the number of running kernels per user. Alert on kernels that run for a long time without activity.

## 148: What is the risk of an AI assistant editing a notebook file directly?

An editing tool may write the `.ipynb` JSON without the required fields, such as cell IDs, or leave the cell outputs out of sync with the code. The file can then fail validation in nbformat or nbconvert. After any automated edit, run `nbformat.validate` and run the notebook from top to bottom.

## 149: How would you design a notebook-based evaluation of an LLM feature?

Fix a test set with inputs and expected behavior, and store it as a versioned file. Run the same prompts through each model or prompt version, save the outputs and the cost, and score them with clear metrics or a rubric. Keep the model names, settings and dates with the results, so the comparison can be repeated later. Move the scoring code into a module and test it.

## 150: When should a team stop using notebooks for an AI project and move to other tooling?

Move to other tooling when the code needs to run on a schedule, has many users, must be tested and deployed, or runs in parallel across many inputs. Keep notebooks for exploration, analysis and reports. A common pattern is a notebook for the experiment, a package for the logic, a pipeline for the training runs and a service for the predictions.
