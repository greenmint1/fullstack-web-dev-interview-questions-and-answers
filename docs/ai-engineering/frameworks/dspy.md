# DSPy Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions about DSPy: 50 easy, 50 moderate and 50 advanced. The answers target DSPy 3.x, the current major line, and the code uses its `dspy.LM`, `dspy.Signature`, `dspy.Module` and optimizer APIs. Examples are in Python because DSPy is a Python framework.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is DSPy?](#1-what-is-dspy)
- [2: How is DSPy different from writing prompts by hand?](#2-how-is-dspy-different-from-writing-prompts-by-hand)
- [3: What is a signature in DSPy?](#3-what-is-a-signature-in-dspy)
- [4: How do you write a signature as a string?](#4-how-do-you-write-a-signature-as-a-string)
- [5: How do you write a signature as a class?](#5-how-do-you-write-a-signature-as-a-class)
- [6: What does dspy.Predict do?](#6-what-does-dspypredict-do)
- [7: What is dspy.ChainOfThought and how does it differ from Predict?](#7-what-is-dspychainofthought-and-how-does-it-differ-from-predict)
- [8: How do you configure the language model in DSPy?](#8-how-do-you-configure-the-language-model-in-dspy)
- [9: What is dspy.LM and what model string format does it use?](#9-what-is-dspylm-and-what-model-string-format-does-it-use)
- [10: What is dspy.configure used for?](#10-what-is-dspyconfigure-used-for)
- [11: What is a module in DSPy?](#11-what-is-a-module-in-dspy)
- [12: How do you write a custom module?](#12-how-do-you-write-a-custom-module)
- [13: What is the forward method in a dspy.Module?](#13-what-is-the-forward-method-in-a-dspymodule)
- [14: What is dspy.Example and how is it used?](#14-what-is-dspyexample-and-how-is-it-used)
- [15: What does with_inputs do on an Example?](#15-what-does-with_inputs-do-on-an-example)
- [16: What is a metric in DSPy?](#16-what-is-a-metric-in-dspy)
- [17: What is dspy.Evaluate?](#17-what-is-dspyevaluate)
- [18: What is a trainset and a devset?](#18-what-is-a-trainset-and-a-devset)
- [19: How do you call a program and read its outputs?](#19-how-do-you-call-a-program-and-read-its-outputs)
- [20: What is a dspy.Prediction?](#20-what-is-a-dspyprediction)
- [21: What is an InputField and an OutputField?](#21-what-is-an-inputfield-and-an-outputfield)
- [22: What are type hints on signature fields used for?](#22-what-are-type-hints-on-signature-fields-used-for)
- [23: How do you add an instruction to a signature?](#23-how-do-you-add-an-instruction-to-a-signature)
- [24: What does DSPy mean by a program?](#24-what-does-dspy-mean-by-a-program)
- [25: What is an optimizer in DSPy?](#25-what-is-an-optimizer-in-dspy)
- [26: Why does DSPy separate the prompt from the program logic?](#26-why-does-dspy-separate-the-prompt-from-the-program-logic)
- [27: What is dspy.ReAct at a high level?](#27-what-is-dspyreact-at-a-high-level)
- [28: What is a few-shot demo?](#28-what-is-a-few-shot-demo)
- [29: What does dspy.BootstrapFewShot do at a basic level?](#29-what-does-dspybootstrapfewshot-do-at-a-basic-level)
- [30: What is dspy.MIPROv2 in one sentence?](#30-what-is-dspymiprov2-in-one-sentence)
- [31: What is dspy.GEPA in one sentence?](#31-what-is-dspygepa-in-one-sentence)
- [32: Do you need an API key to use DSPy?](#32-do-you-need-an-api-key-to-use-dspy)
- [33: How do you install DSPy?](#33-how-do-you-install-dspy)
- [34: Which Python versions does DSPy support?](#34-which-python-versions-does-dspy-support)
- [35: What does compile mean in DSPy?](#35-what-does-compile-mean-in-dspy)
- [36: Is caching enabled in DSPy by default?](#36-is-caching-enabled-in-dspy-by-default)
- [37: What is the difference between a signature and a module?](#37-what-is-the-difference-between-a-signature-and-a-module)
- [38: How do you run the same program on many inputs at once?](#38-how-do-you-run-the-same-program-on-many-inputs-at-once)
- [39: What is dspy.context used for?](#39-what-is-dspycontext-used-for)
- [40: How do you inspect the prompts DSPy sends to the model?](#40-how-do-you-inspect-the-prompts-dspy-sends-to-the-model)
- [41: What are the basic field types in a signature?](#41-what-are-the-basic-field-types-in-a-signature)
- [42: What is a Literal output field?](#42-what-is-a-literal-output-field)
- [43: What happens when the model reply does not match the signature?](#43-what-happens-when-the-model-reply-does-not-match-the-signature)
- [44: How do you make a module use a fixed number of demos?](#44-how-do-you-make-a-module-use-a-fixed-number-of-demos)
- [45: Can you use DSPy without running any optimizer?](#45-can-you-use-dspy-without-running-any-optimizer)
- [46: How do you read the output of a ChainOfThought call?](#46-how-do-you-read-the-output-of-a-chainofthought-call)
- [47: What is the difference between dspy.Predict and calling a language model directly?](#47-what-is-the-difference-between-dspypredict-and-calling-a-language-model-directly)
- [48: What is a teacher program?](#48-what-is-a-teacher-program)
- [49: How does DSPy compare to LangChain?](#49-how-does-dspy-compare-to-langchain)
- [50: What should you measure before you optimize a DSPy program?](#50-what-should-you-measure-before-you-optimize-a-dspy-program)

### Moderate Questions (51-100)

- [51: How do you choose between Predict, ChainOfThought and ReAct?](#51-how-do-you-choose-between-predict-chainofthought-and-react)
- [52: How do you give tools to dspy.ReAct?](#52-how-do-you-give-tools-to-dspyreact)
- [53: What does dspy.Tool do?](#53-what-does-dspytool-do)
- [54: How does dspy.ReAct decide when to stop?](#54-how-does-dspyreact-decide-when-to-stop)
- [55: How do you handle tool errors inside a ReAct agent?](#55-how-do-you-handle-tool-errors-inside-a-react-agent)
- [56: What is dspy.Refine?](#56-what-is-dspyrefine)
- [57: What replaced dspy.Assert and dspy.Suggest?](#57-what-replaced-dspyassert-and-dspysuggest)
- [58: What is dspy.BestOfN?](#58-what-is-dspybestofn)
- [59: How does the ChatAdapter format the prompt?](#59-how-does-the-chatadapter-format-the-prompt)
- [60: What is dspy.JSONAdapter and when do you use it?](#60-what-is-dspyjsonadapter-and-when-do-you-use-it)
- [61: How do you switch the adapter?](#61-how-do-you-switch-the-adapter)
- [62: Why would you change the adapter for one model?](#62-why-would-you-change-the-adapter-for-one-model)
- [63: How do you write a metric function?](#63-how-do-you-write-a-metric-function)
- [64: Why does a metric take a trace argument?](#64-why-does-a-metric-take-a-trace-argument)
- [65: What does dspy.Evaluate return?](#65-what-does-dspyevaluate-return)
- [66: What are the main settings of BootstrapFewShot?](#66-what-are-the-main-settings-of-bootstrapfewshot)
- [67: What is the difference between BootstrapFewShot and BootstrapFewShotWithRandomSearch?](#67-what-is-the-difference-between-bootstrapfewshot-and-bootstrapfewshotwithrandomsearch)
- [68: How does MIPROv2 work at a high level?](#68-how-does-miprov2-work-at-a-high-level)
- [69: What does auto="light", "medium" or "heavy" mean in MIPROv2?](#69-what-does-autolight-medium-or-heavy-mean-in-miprov2)
- [70: How do the prompt model and the task model differ in MIPROv2?](#70-how-do-the-prompt-model-and-the-task-model-differ-in-miprov2)
- [71: What is the cost trade-off between MIPROv2 and BootstrapFewShot?](#71-what-is-the-cost-trade-off-between-miprov2-and-bootstrapfewshot)
- [72: How do you save an optimized program?](#72-how-do-you-save-an-optimized-program)
- [73: How do you load a saved program?](#73-how-do-you-load-a-saved-program)
- [74: Why should you not pickle a DSPy program?](#74-why-should-you-not-pickle-a-dspy-program)
- [75: How do you split data for an optimization run?](#75-how-do-you-split-data-for-an-optimization-run)
- [76: How do you keep an optimizer from overfitting to the trainset?](#76-how-do-you-keep-an-optimizer-from-overfitting-to-the-trainset)
- [77: What is dspy.Parallel?](#77-what-is-dspyparallel)
- [78: How do you call a DSPy program asynchronously?](#78-how-do-you-call-a-dspy-program-asynchronously)
- [79: How do you stream output from a DSPy program?](#79-how-do-you-stream-output-from-a-dspy-program)
- [80: How do you use a different model for one module?](#80-how-do-you-use-a-different-model-for-one-module)
- [81: How do you use a different model for the teacher in BootstrapFewShot?](#81-how-do-you-use-a-different-model-for-the-teacher-in-bootstrapfewshot)
- [82: How do you see which demos an optimizer picked?](#82-how-do-you-see-which-demos-an-optimizer-picked)
- [83: What is named_predictors used for?](#83-what-is-named_predictors-used-for)
- [84: How do you handle a language model that returns invalid output?](#84-how-do-you-handle-a-language-model-that-returns-invalid-output)
- [85: How do you use Pydantic models as output types?](#85-how-do-you-use-pydantic-models-as-output-types)
- [86: How do you pass an image into a DSPy program?](#86-how-do-you-pass-an-image-into-a-dspy-program)
- [87: How do you load a dataset into a list of dspy.Example objects?](#87-how-do-you-load-a-dataset-into-a-list-of-dspyexample-objects)
- [88: How do you add retrieval to a DSPy program?](#88-how-do-you-add-retrieval-to-a-dspy-program)
- [89: How do you evaluate retrieval separately from generation?](#89-how-do-you-evaluate-retrieval-separately-from-generation)
- [90: How do you use an embedding-based retriever in DSPy?](#90-how-do-you-use-an-embedding-based-retriever-in-dspy)
- [91: How do you write a metric that scores a multi-field output?](#91-how-do-you-write-a-metric-that-scores-a-multi-field-output)
- [92: What is a good way to write a simple LLM-as-judge metric?](#92-what-is-a-good-way-to-write-a-simple-llm-as-judge-metric)
- [93: What is the trace in a DSPy program?](#93-what-is-the-trace-in-a-dspy-program)
- [94: How do you debug a program that returns empty fields?](#94-how-do-you-debug-a-program-that-returns-empty-fields)
- [95: How do you set the number of threads for optimization?](#95-how-do-you-set-the-number-of-threads-for-optimization)
- [96: How does GEPA differ from MIPROv2 in what it changes?](#96-how-does-gepa-differ-from-miprov2-in-what-it-changes)
- [97: What feedback does GEPA need from a metric?](#97-what-feedback-does-gepa-need-from-a-metric)
- [98: How do you pick a reflection model for GEPA?](#98-how-do-you-pick-a-reflection-model-for-gepa)
- [99: How do you track DSPy runs in MLflow?](#99-how-do-you-track-dspy-runs-in-mlflow)
- [100: How do you use DSPy with a local model such as Ollama?](#100-how-do-you-use-dspy-with-a-local-model-such-as-ollama)

### Advanced Questions (101-150)

- [101: How does the adapter turn a signature into messages?](#101-how-does-the-adapter-turn-a-signature-into-messages)
- [102: How does DSPy parse the model reply back into typed fields?](#102-how-does-dspy-parse-the-model-reply-back-into-typed-fields)
- [103: What happens when the provider supports native structured output?](#103-what-happens-when-the-provider-supports-native-structured-output)
- [104: How does the LM cache key work?](#104-how-does-the-lm-cache-key-work)
- [105: How do BootstrapFewShot demos get selected?](#105-how-do-bootstrapfewshot-demos-get-selected)
- [106: How does MIPROv2 generate instruction candidates?](#106-how-does-miprov2-generate-instruction-candidates)
- [107: How do you stop data leakage between the trainset and the devset in an optimizer?](#107-how-do-you-stop-data-leakage-between-the-trainset-and-the-devset-in-an-optimizer)
- [108: How do you control the cost of a MIPROv2 run?](#108-how-do-you-control-the-cost-of-a-miprov2-run)
- [109: How does GEPA use reflection?](#109-how-does-gepa-use-reflection)
- [110: What is Pareto selection in GEPA?](#110-what-is-pareto-selection-in-gepa)
- [111: How do you write feedback that helps GEPA?](#111-how-do-you-write-feedback-that-helps-gepa)
- [112: How do you make an optimization run reproducible?](#112-how-do-you-make-an-optimization-run-reproducible)
- [113: How do you test a DSPy program in CI without calling a model?](#113-how-do-you-test-a-dspy-program-in-ci-without-calling-a-model)
- [114: How do you make a program behave the same on repeated calls for testing?](#114-how-do-you-make-a-program-behave-the-same-on-repeated-calls-for-testing)
- [115: How do you serve a compiled DSPy program over HTTP?](#115-how-do-you-serve-a-compiled-dspy-program-over-http)
- [116: Why must dspy.configure run in one thread only?](#116-why-must-dspyconfigure-run-in-one-thread-only)
- [117: How do you combine two optimizers?](#117-how-do-you-combine-two-optimizers)
- [118: How does a signature become a prompt, step by step?](#118-how-does-a-signature-become-a-prompt-step-by-step)
- [119: Why should a metric be fast and deterministic?](#119-why-should-a-metric-be-fast-and-deterministic)
- [120: What are the risks of using an LLM as the metric?](#120-what-are-the-risks-of-using-an-llm-as-the-metric)
- [121: How do you handle nested Pydantic outputs with a weaker model?](#121-how-do-you-handle-nested-pydantic-outputs-with-a-weaker-model)
- [122: How does dspy.Refine differ from plain retries?](#122-how-does-dspyrefine-differ-from-plain-retries)
- [123: How do you enforce a rule with dspy.BestOfN?](#123-how-do-you-enforce-a-rule-with-dspybestofn)
- [124: A program scores well on the devset but fails in production. What do you check?](#124-a-program-scores-well-on-the-devset-but-fails-in-production-what-do-you-check)
- [125: The optimizer cost is much higher than planned. What do you do?](#125-the-optimizer-cost-is-much-higher-than-planned-what-do-you-do)
- [126: A compiled program breaks after you change the signature. Why, and how do you fix it?](#126-a-compiled-program-breaks-after-you-change-the-signature-why-and-how-do-you-fix-it)
- [127: How do you handle a multi-stage pipeline where one stage is much weaker?](#127-how-do-you-handle-a-multi-stage-pipeline-where-one-stage-is-much-weaker)
- [128: How do you optimize each predictor in a multi-step program?](#128-how-do-you-optimize-each-predictor-in-a-multi-step-program)
- [129: What security risks do DSPy programs with tools have?](#129-what-security-risks-do-dspy-programs-with-tools-have)
- [130: How do you limit the size of tool output in a ReAct agent?](#130-how-do-you-limit-the-size-of-tool-output-in-a-react-agent)
- [131: How do you protect API keys in a DSPy app?](#131-how-do-you-protect-api-keys-in-a-dspy-app)
- [132: How do you stop a ReAct agent from looping on tool errors?](#132-how-do-you-stop-a-react-agent-from-looping-on-tool-errors)
- [133: How do you measure whether an optimizer really helped?](#133-how-do-you-measure-whether-an-optimizer-really-helped)
- [134: When is DSPy a better choice than fine-tuning?](#134-when-is-dspy-a-better-choice-than-fine-tuning)
- [135: What is BootstrapFinetune and how does it relate to prompt optimization?](#135-what-is-bootstrapfinetune-and-how-does-it-relate-to-prompt-optimization)
- [136: How does dspy.context affect thread-local state?](#136-how-does-dspycontext-affect-thread-local-state)
- [137: What are the limits of the teacher-based bootstrapping approach?](#137-what-are-the-limits-of-the-teacher-based-bootstrapping-approach)
- [138: How do you make a metric robust to formatting differences?](#138-how-do-you-make-a-metric-robust-to-formatting-differences)
- [139: How do you version signatures for backward compatibility?](#139-how-do-you-version-signatures-for-backward-compatibility)
- [140: How do you design instructions so an optimizer improves them instead of replacing them?](#140-how-do-you-design-instructions-so-an-optimizer-improves-them-instead-of-replacing-them)
- [141: How do you use a cheap model for proposals and a strong model for the task?](#141-how-do-you-use-a-cheap-model-for-proposals-and-a-strong-model-for-the-task)
- [142: How does a team organize a DSPy project so that it stays maintainable?](#142-how-does-a-team-organize-a-dspy-project-so-that-it-stays-maintainable)
- [143: How do you reproduce an optimizer run from its logs?](#143-how-do-you-reproduce-an-optimizer-run-from-its-logs)
- [144: What are common anti-patterns in DSPy projects?](#144-what-are-common-anti-patterns-in-dspy-projects)
- [145: How do you handle a model update that changes the scores of a compiled program?](#145-how-do-you-handle-a-model-update-that-changes-the-scores-of-a-compiled-program)
- [146: What is the role of the devset size in a MIPROv2 or GEPA run?](#146-what-is-the-role-of-the-devset-size-in-a-miprov2-or-gepa-run)
- [147: How do you compare two compiled programs fairly?](#147-how-do-you-compare-two-compiled-programs-fairly)
- [148: How would you scale a DSPy pipeline for high traffic?](#148-how-would-you-scale-a-dspy-pipeline-for-high-traffic)
- [149: How do you explain to a team that a DSPy program is working?](#149-how-do-you-explain-to-a-team-that-a-dspy-program-is-working)
- [150: When would you not use DSPy for a project?](#150-when-would-you-not-use-dspy-for-a-project)

---

# Easy Questions (1-50)

## 1: What is DSPy?

DSPy is a Python framework from Stanford NLP for building LLM programs. You describe what each step should take and return, and DSPy handles the prompt text, the parsing of the output, and the tuning of prompts and examples. The core idea is that you write code that looks like a program, not a long hand-written prompt.

## 2: How is DSPy different from writing prompts by hand?

A hand-written prompt is a fixed string that you edit by trial and error. In DSPy, the prompt is generated from a signature and a module, and an optimizer can rewrite the instructions and pick few-shot examples based on a metric. When the model or the task changes, you can re-run the optimizer instead of rewriting the prompt.

## 3: What is a signature in DSPy?

A signature describes the inputs and outputs of one LLM call. It gives the field names, their types, and optionally a short instruction. A signature does not say how the call is made. The module that uses the signature decides that.

## 4: How do you write a signature as a string?

Use the `"inputs -> outputs"` form. Field names are the words, and DSPy turns them into the prompt.

```python
import dspy

qa = dspy.Predict("question -> answer")
result = qa(question="What is the capital of France?")
print(result.answer)
```

## 5: How do you write a signature as a class?

Subclass `dspy.Signature`, add `dspy.InputField()` and `dspy.OutputField()` attributes, and put the instruction in the docstring. The class form lets you add descriptions and types to each field.

```python
import dspy

class Summarize(dspy.Signature):
    """Summarize the text in at most two sentences."""

    text: str = dspy.InputField()
    summary: str = dspy.OutputField(desc="a short summary")

summarize = dspy.Predict(Summarize)
```

## 6: What does dspy.Predict do?

`dspy.Predict` is the simplest module. It takes a signature, builds the prompt from it, calls the language model once, and parses the reply into the output fields. It does not add any reasoning step, so it is the baseline to compare other modules against.

## 7: What is dspy.ChainOfThought and how does it differ from Predict?

`dspy.ChainOfThought` takes the same signature as `dspy.Predict`, but it adds a `reasoning` output field before the real outputs. The model writes its reasoning first and then the answer. This often helps on multi-step questions, at the cost of more output tokens.

```python
cot = dspy.ChainOfThought("question -> answer")
pred = cot(question="If a train goes 60 km in 1.5 hours, what is its speed?")
print(pred.reasoning)
print(pred.answer)
```

## 8: How do you configure the language model in DSPy?

Create a `dspy.LM` object and pass it to `dspy.configure`. After that, every module uses that model unless you override it.

```python
import dspy

lm = dspy.LM("openai/gpt-4o-mini", api_key="YOUR_KEY")
dspy.configure(lm=lm)
```

In real code, read the key from an environment variable instead of writing it in the file.

## 9: What is dspy.LM and what model string format does it use?

`dspy.LM` is the wrapper that DSPy uses to talk to a model. It is built on LiteLLM, so the model string uses the `provider/model` form, for example `openai/gpt-4o-mini`, `anthropic/...` or `ollama_chat/llama3`. You can pass sampling options such as `temperature` and `max_tokens` as keyword arguments.

## 10: What is dspy.configure used for?

`dspy.configure` sets global defaults for the whole program, such as the language model (`lm=`) and the adapter (`adapter=`). It should be called once at startup by the main thread. Code that needs a different setting for a short block should use `dspy.context` instead.

## 11: What is a module in DSPy?

A module is a building block that takes inputs and returns outputs, the same way a `torch.nn.Module` does in PyTorch. Modules can wrap a signature, like `dspy.Predict`, or combine other modules into a larger pipeline. An optimizer can tune the prompts and demos inside any module.

## 12: How do you write a custom module?

Subclass `dspy.Module`, create the sub-modules in `__init__`, and write the flow in `forward`.

```python
import dspy

class AnswerWithContext(dspy.Module):
    def __init__(self):
        super().__init__()
        self.answer = dspy.ChainOfThought("context, question -> answer")

    def forward(self, context, question):
        return self.answer(context=context, question=question)
```

## 13: What is the forward method in a dspy.Module?

`forward` holds the logic of the module. Calling the module object, like `program(question="...")`, runs `forward`. Keep the body free of side effects, because the optimizer may call it many times on different inputs.

## 14: What is dspy.Example and how is it used?

`dspy.Example` is a labeled data row. It holds field values, such as a question and its gold answer. You create a list of them for training and for evaluation.

```python
example = dspy.Example(question="What is 2 + 2?", answer="4").with_inputs("question")
```

## 15: What does with_inputs do on an Example?

`with_inputs` marks which keys are inputs. The other keys are treated as labels or expected outputs. DSPy uses this split when it passes an example to a program and when it compares the result with the label.

## 16: What is a metric in DSPy?

A metric is a Python function that scores one prediction against one example. It usually takes `example` and `pred`, and returns a number or a boolean. Optimizers and `dspy.Evaluate` use the metric to decide which prompts and demos are better.

```python
def exact_match(example, pred, trace=None):
    return example.answer.strip().lower() == pred.answer.strip().lower()
```

## 17: What is dspy.Evaluate?

`dspy.Evaluate` runs a program over a dataset and reports the average metric score. You pass it a `devset`, a `metric`, and optionally `num_threads` to run calls in parallel. It is the standard way to measure a program before and after you optimize it.

## 18: What is a trainset and a devset?

The trainset is the data the optimizer learns from, such as picking demos or proposing instructions. The devset is held out and is used to measure how well the program does. Keeping them separate stops you from fooling yourself with a score that is too high.

## 19: How do you call a program and read its outputs?

Call the program with keyword arguments that match the input fields. The result is a `dspy.Prediction` object, and each output field is an attribute on it.

```python
pred = qa(question="Who wrote Hamlet?")
print(pred.answer)
```

## 20: What is a dspy.Prediction?

`dspy.Prediction` is the object that a module returns. It is a container for output fields, like `answer` or `reasoning`. Metrics and optimizers read those fields from it, so the names must match the signature.

## 21: What is an InputField and an OutputField?

`dspy.InputField()` marks a field the caller provides. `dspy.OutputField()` marks a field the language model must produce. You can add a `desc` argument to explain the field to the model.

## 22: What are type hints on signature fields used for?

DSPy uses the type hint to tell the model what kind of value to produce, and to parse the reply into that type. For example, a `list[str]` or an `int` output is parsed into a Python value instead of being left as raw text. If the reply does not match, DSPy raises a parsing error or retries, depending on the adapter.

## 23: How do you add an instruction to a signature?

Put it in the class docstring. DSPy places the docstring at the top of the prompt as the task instruction. With the string form, you can pass the instruction through the `dspy.Signature` helper: `dspy.Signature("question -> answer", "Answer briefly.")`.

## 24: What does DSPy mean by a program?

A DSPy program is any module, or a tree of modules, that you can call with inputs and get outputs from. The program is the unit you evaluate, optimize, save and load. The prompts inside it are the parts an optimizer can change.

## 25: What is an optimizer in DSPy?

An optimizer is a tool that takes a program, a trainset, and a metric, and returns a better version of the program. It can change the instructions, add few-shot demos, or both. You call it with `compile`, and the result is a new program object.

## 26: Why does DSPy separate the prompt from the program logic?

Hand-written prompts mix the task, the formatting and the data in one string, so changing one part breaks the others. DSPy keeps the program logic in modules and signatures, and builds the prompt at call time. That separation lets an optimizer change only the prompt parts without touching your code.

## 27: What is dspy.ReAct at a high level?

`dspy.ReAct` is a module for tool-using agents. It runs a loop: the model thinks, picks a tool and its arguments, sees the tool result, and repeats until it can finish with an answer. You give it a signature, a list of tools, and a maximum number of iterations.

## 28: What is a few-shot demo?

A demo is a completed example, with inputs and outputs, that DSPy puts into the prompt to show the model the expected format and style. A program can have zero demos, a few fixed ones, or demos that an optimizer picked from the trainset.

## 29: What does dspy.BootstrapFewShot do at a basic level?

It runs the program on training examples and keeps the runs that pass the metric. The passing runs become demos for the prompt. This is the simplest optimizer that picks demos automatically, and it does not change the instruction text.

## 30: What is dspy.MIPROv2 in one sentence?

MIPROv2 is an optimizer that proposes candidate instructions and few-shot demos, then searches over the combinations to find the set that scores best on the metric.

## 31: What is dspy.GEPA in one sentence?

GEPA is an optimizer that reads the traces and feedback from failed runs, asks a reflection model to write better instructions, and keeps the candidates that do well on different examples.

## 32: Do you need an API key to use DSPy?

Yes, when you call a hosted model. The key is passed to the provider through the environment or through the `api_key` argument of `dspy.LM`. Local models served by Ollama or vLLM usually need only an `api_base` URL.

## 33: How do you install DSPy?

Install the package from PyPI. The package name is `dspy`.

```bash
pip install -U dspy
```

## 34: Which Python versions does DSPy support?

DSPy 3.x supports the current supported Python 3 releases. Check the requirements on the PyPI page for the exact minimum, because it changes between major lines.

## 35: What does compile mean in DSPy?

`compile` is the method that runs an optimizer on a program. It takes the student program, a trainset, and often a metric. The optimizer uses the metric and the trainset to change the program, and `compile` returns the new program.

```python
optimizer = dspy.BootstrapFewShot(metric=exact_match, max_bootstrapped_demos=4)
compiled = optimizer.compile(qa, trainset=trainset)
```

## 36: Is caching enabled in DSPy by default?

Yes. DSPy caches language model calls, so the same request returns the stored answer without another API call. You can turn it off for one model with `cache=False` in `dspy.LM`.

```python
lm = dspy.LM("openai/gpt-4o-mini", cache=False)
```

## 37: What is the difference between a signature and a module?

A signature describes the shape of one call: its inputs, its outputs and its instruction. A module is code that runs calls. A module such as `dspy.Predict` uses a signature, and a custom module can combine several signatures and modules into a pipeline.

## 38: How do you run the same program on many inputs at once?

Use `batch` on the module with a list of examples and a thread count. `batch` returns the list of predictions in the same order as the inputs.

```python
preds = qa.batch(examples, num_threads=8)
```

## 39: What is dspy.context used for?

`dspy.context` sets settings for one block of code, such as a different language model or adapter. When the block ends, the global settings come back. It is the safe way to use a different model in one part of a program without changing the global setup.

```python
with dspy.context(lm=dspy.LM("openai/gpt-4o")):
    result = qa(question="Explain monads in one paragraph.")
```

## 40: How do you inspect the prompts DSPy sends to the model?

Call `dspy.inspect_history`. It prints the most recent calls, including the messages and the raw reply. This is the first tool to use when an output looks wrong.

```python
qa(question="What is 2 + 2?")
dspy.inspect_history(n=1)
```

## 41: What are the basic field types in a signature?

Fields can be plain types such as `str`, `int`, `float` and `bool`. They can also be `list[...]`, `dict`, `Literal[...]` for a fixed set of values, and Pydantic models for structured output. Richer types make the model's output easier to use in code.

## 42: What is a Literal output field?

A `Literal` type limits the output to a fixed set of strings. It is useful for labels, such as sentiment values, because the parser rejects any other value.

```python
from typing import Literal
import dspy

class Sentiment(dspy.Signature):
    """Classify the sentiment of the text."""

    text: str = dspy.InputField()
    label: Literal["positive", "neutral", "negative"] = dspy.OutputField()
```

## 43: What happens when the model reply does not match the signature?

The adapter tries to parse the reply into the output fields. If parsing fails, DSPy can retry the call, and the adapter may fall back to another format. If it still fails, you get an error, so it is good practice to catch it and handle it.

## 44: How do you make a module use a fixed number of demos?

Set the demo count in the optimizer, for example `max_bootstrapped_demos` and `max_labeled_demos` in `BootstrapFewShot`. Without an optimizer, you can set demos by hand on a predictor, but optimizers are usually the easier route.

## 45: Can you use DSPy without running any optimizer?

Yes. A signature with `dspy.Predict` or `dspy.ChainOfThought` works on its own. Optimizers are optional. Many teams start with a hand-set program, measure it with `dspy.Evaluate`, and add an optimizer only when the score needs to go up.

## 46: How do you read the output of a ChainOfThought call?

The result has the `reasoning` field and the declared output fields. The reasoning is useful for debugging, but you should not show it to users unless the product needs it.

## 47: What is the difference between dspy.Predict and calling a language model directly?

`dspy.Predict` builds the prompt from the signature, sends it through the configured model, and parses the output into typed fields. A direct call sends a string and returns a string, so you write the prompt and the parsing yourself.

## 48: What is a teacher program?

A teacher is a program that generates the demos, usually a stronger or more careful program than the student. Some optimizers accept a `teacher` argument, and they run the teacher to produce traces that become demos for the student.

## 49: How does DSPy compare to LangChain?

LangChain focuses on chains, integrations and prompt wiring that you write by hand. DSPy focuses on signatures, modules and optimizers that tune prompts from a metric. Many teams use the two together, or pick DSPy when they want to measure and improve prompts with data.

## 50: What should you measure before you optimize a DSPy program?

Measure a baseline with `dspy.Evaluate` on a held-out devset and a clear metric. Without a baseline, you cannot tell whether an optimizer helped, and you may tune a program that is already good enough.

# Moderate Questions (51-100)

## 51: How do you choose between Predict, ChainOfThought and ReAct?

Use `dspy.Predict` for simple, direct tasks such as classification or extraction. Use `dspy.ChainOfThought` when the answer needs multi-step reasoning. Use `dspy.ReAct` when the model must call tools, look things up, or act over several steps. Start with the simplest module and move up only when the metric shows it is needed.

## 52: How do you give tools to dspy.ReAct?

Pass a list of tools to the `tools` argument. Each tool can be a plain Python function with type hints and a docstring, or a `dspy.Tool` object.

```python
def search_docs(query: str) -> str:
    """Search the internal documentation for a query."""
    return "Top result for: " + query

agent = dspy.ReAct("question -> answer", tools=[search_docs], max_iters=5)
```

## 53: What does dspy.Tool do?

`dspy.Tool` wraps a function so DSPy knows its name, description, and argument schema. You can build it from a function, and you can pass extra settings such as the name or description. Wrapping is useful when the function's docstring is not enough for the model.

## 54: How does dspy.ReAct decide when to stop?

The model decides to finish by emitting the final output fields. The `max_iters` argument caps the loop, so a model that keeps calling tools will stop after that many steps. Set it to a value that fits your latency and cost budget.

## 55: How do you handle tool errors inside a ReAct agent?

Catch exceptions inside the tool function and return a short error string. The model reads that string as the tool result and can try again. If the tool raises instead, the agent run can fail, so returning errors as text is the safer default.

## 56: What is dspy.Refine?

`dspy.Refine` wraps a module and runs it up to `N` times. After each attempt it calls a `reward_fn` that scores the output. If the score reaches the `threshold`, it stops. On later attempts, DSPy gives the model feedback about earlier failures, so the retries are not blind.

```python
def reward(args, pred):
    return 1.0 if len(pred.answer) < 200 else 0.0

safe_qa = dspy.Refine(module=qa, N=3, reward_fn=reward, threshold=1.0)
```

## 57: What replaced dspy.Assert and dspy.Suggest?

Older DSPy releases had `dspy.Assert` and `dspy.Suggest`. Newer releases replace them with `dspy.Refine` and `dspy.BestOfN`, which take a reward function and a threshold. If you find the old names in a tutorial, treat them as legacy and port the checks to the new modules.

## 58: What is dspy.BestOfN?

`dspy.BestOfN` runs a module up to `N` times with different samples, scores each output with a `reward_fn`, and returns the best one. It stops early when an output reaches the `threshold`. It is a good fit when you want quality over cost, and when the reward can be computed in code.

## 59: How does the ChatAdapter format the prompt?

`dspy.ChatAdapter` is the default adapter. It turns the signature into a chat message with marked sections, one for each field, such as `[[ ## question ## ]]`. It asks the model to answer with the same markers, and it parses the markers back into fields. This works with almost any chat model.

## 60: What is dspy.JSONAdapter and when do you use it?

`dspy.JSONAdapter` asks the model for a JSON object that has the output fields as keys. It uses structured output when the provider supports it. Use it when your model handles JSON well and you need strict parsing, for example when fields hold nested objects.

## 61: How do you switch the adapter?

Pass the adapter to `dspy.configure`, or wrap a block with `dspy.context`. The signature and the module stay the same, so you can try a different adapter without changing the program.

```python
dspy.configure(lm=lm, adapter=dspy.JSONAdapter())
```

## 62: Why would you change the adapter for one model?

Models differ in how well they follow a format. A model that breaks the chat markers may do better with JSON, and a model that does not support structured output may do better with the chat format. Changing the adapter is a cheap fix that often removes parsing errors.

## 63: How do you write a metric function?

A metric takes `example`, `pred` and an optional `trace`, and returns a score. Return a boolean or a float. Keep it deterministic and fast, because optimizers call it many times.

```python
def answer_match(example, pred, trace=None):
    return example.answer.lower() in pred.answer.lower()
```

## 64: Why does a metric take a trace argument?

The `trace` argument is `None` during plain evaluation. Some optimizers pass a trace, which holds the inputs and outputs of each step during bootstrapping. A metric can use it to accept a step only when the intermediate outputs are also correct, for example when checking a tool call.

## 65: What does dspy.Evaluate return?

`dspy.Evaluate` returns the average score across the devset, and it can show a table of results. Pass `num_threads` to run calls in parallel and `display_progress=True` to see progress. The score is the same metric you passed in, averaged.

```python
evaluate = dspy.Evaluate(devset=devset, metric=answer_match, num_threads=8, display_progress=True)
score = evaluate(qa)
```

## 66: What are the main settings of BootstrapFewShot?

The main settings are `metric`, `max_bootstrapped_demos` (demos made by running the teacher), `max_labeled_demos` (demos taken directly from labeled examples), and `teacher` (the program that produces the bootstrapped demos). The first two control the prompt size, and the teacher controls the quality of the demos.

## 67: What is the difference between BootstrapFewShot and BootstrapFewShotWithRandomSearch?

`BootstrapFewShot` builds one set of demos. `BootstrapFewShotWithRandomSearch` builds several candidate sets, scores them on a devset, and keeps the best. The random search costs more calls but often finds a better set.

## 68: How does MIPROv2 work at a high level?

MIPROv2 has two parts. First it bootstraps demo sets and proposes candidate instructions for each predictor, using a prompt model that sees the task. Then it searches over combinations of instructions and demos on a minibatch of the trainset, with a surrogate model that guides the search. The best combination is returned as the compiled program.

## 69: What does auto="light", "medium" or "heavy" mean in MIPROv2?

Those values set the search budget. `light` uses a small number of candidates and trials, `medium` uses more, and `heavy` uses the most. They trade cost and run time for a better chance of a higher score. Start with `light` to check that the setup works before you spend more.

```python
optimizer = dspy.MIPROv2(metric=answer_match, auto="light")
compiled = optimizer.compile(qa, trainset=trainset)
```

## 70: How do the prompt model and the task model differ in MIPROv2?

The task model runs your program and answers the questions. The prompt model writes the candidate instructions. You can set them separately, so a strong model writes better instructions while a cheap model runs the many evaluation calls.

## 71: What is the cost trade-off between MIPROv2 and BootstrapFewShot?

BootstrapFewShot is cheap because it mostly runs the program once per example. MIPROv2 makes many more calls, because it proposes instructions and tests many combinations. Expect MIPROv2 to cost several times more, so set a budget and run it on a small devset first.

## 72: How do you save an optimized program?

Call `save` on the program with a file path. DSPy writes the learned instructions and demos to disk, usually as JSON. You can load the state later into a program with the same structure.

```python
compiled.save("qa_compiled.json")
```

## 73: How do you load a saved program?

Create a new program with the same structure, then call `load`. The predictors take their saved instructions and demos from the file. The structure must match the one that was saved, or the load can fail or give wrong results.

```python
loaded = QA()
loaded.load("qa_compiled.json")
```

## 74: Why should you not pickle a DSPy program?

Pickle stores the Python objects, so the saved file breaks when class names, module paths or library versions change. Saving the state with `save` and `load` stores only the prompt parts and demos, which is easier to version and review.

## 75: How do you split data for an optimization run?

Split the labeled data into three parts: trainset, devset and testset. The optimizer uses the trainset, and the devset guides its choices. You report the final score on the testset, which the optimizer never sees. A common split is around 20 percent for dev and 20 percent for test, with the rest for training, but the right ratio depends on the data size.

## 76: How do you keep an optimizer from overfitting to the trainset?

Use a devset that the optimizer scores against, and report the final number on a testset that was never used during optimization. Keep the trainset large enough to cover the task variety. If the optimized score is much higher on train than on test, the prompts have picked up the quirks of the training data.

## 77: What is dspy.Parallel?

`dspy.Parallel` runs a list of calls on multiple threads and returns the results in order. It is a lower-level tool than `batch`, and it is useful when your calls are different modules or when you need custom error handling per call.

## 78: How do you call a DSPy program asynchronously?

Use `await program.acall(...)` inside an async function. This runs the call without blocking the event loop, so a web server can handle other requests while the model responds.

```python
async def answer(question: str) -> str:
    pred = await qa.acall(question=question)
    return pred.answer
```

## 79: How do you stream output from a DSPy program?

Wrap the program with `dspy.streamify` and pass a `StreamListener` for the output field you want to stream. The wrapper returns an async generator. Streaming is useful for chat interfaces, where users want tokens as they arrive.

## 80: How do you use a different model for one module?

Use `dspy.context` around the call, or set the language model on that predictor. A common pattern is a cheap model for routing and a strong model for the final answer.

```python
with dspy.context(lm=strong_lm):
    final = answer_module(question=q)
```

## 81: How do you use a different model for the teacher in BootstrapFewShot?

Build the teacher program with its own language model, and pass it to the optimizer as `teacher`. The teacher's outputs become the demos for the student, so a stronger teacher often gives better demos for a cheaper student.

## 82: How do you see which demos an optimizer picked?

Read the predictors of the compiled program and look at their `demos` attribute. Use `named_predictors()` to get each predictor with its name, so you can see the demos and instructions for each step in a multi-step program.

```python
for name, predictor in compiled.named_predictors():
    print(name, len(predictor.demos))
```

## 83: What is named_predictors used for?

`named_predictors` returns each predictor in the program with a dotted name, such as `answer.predict`. You use it to inspect demos and instructions, to set a language model per predictor, or to check which steps an optimizer changed.

## 84: How do you handle a language model that returns invalid output?

Use an adapter that is more forgiving, such as the JSON adapter for models that follow JSON, or wrap the module in `dspy.Refine` so that the model gets feedback and retries. Also set `num_retries` on `dspy.LM` for transient API errors, since LiteLLM passes that option through.

## 85: How do you use Pydantic models as output types?

Define a Pydantic `BaseModel` and use it as the type of an output field. DSPy asks the model for that structure and parses the reply into the model object, so you get validation for free.

```python
from pydantic import BaseModel

class Ticket(BaseModel):
    title: str
    priority: int

class ExtractTicket(dspy.Signature):
    """Extract a support ticket from the message."""

    message: str = dspy.InputField()
    ticket: Ticket = dspy.OutputField()
```

## 86: How do you pass an image into a DSPy program?

Use the `dspy.Image` type for an input field. You can pass a URL, a local file path or raw bytes, depending on the constructor you use. The model must support vision for the call to work.

## 87: How do you load a dataset into a list of dspy.Example objects?

Read the rows with the standard library or pandas, then build one `dspy.Example` per row and call `with_inputs` with the input names. Keep the mapping in one function, so the same loading code runs in tests and in the optimizer.

```python
import csv

def load_examples(path):
    with open(path, newline="", encoding="utf-8") as f:
        return [
            dspy.Example(question=r["question"], answer=r["answer"]).with_inputs("question")
            for r in csv.DictReader(f)
        ]
```

## 88: How do you add retrieval to a DSPy program?

Write a retrieval step as a normal Python function or as a module, then call it before the model step. Store the retrieved text in a field that the signature takes as input, such as `context`. This keeps the retriever separate, so you can test and swap it on its own.

## 89: How do you evaluate retrieval separately from generation?

Give the retriever its own labeled set, where each question has the documents that should be found. Measure recall at k with a simple metric. Only then measure the full pipeline, so a bad answer can be traced to the right step.

## 90: How do you use an embedding-based retriever in DSPy?

DSPy has retriever modules that wrap an embedding index. You build the index from your documents, then call the retriever with a query to get passages. Check the current retriever names in the docs for your version before you copy them, since this area changes often.

## 91: How do you write a metric that scores a multi-field output?

Compare each field that matters and combine the results into one number. For example, average an exact-match check on a label with a similarity check on a summary. Keep the weights in code, so you can explain the score to the team.

## 92: What is a good way to write a simple LLM-as-judge metric?

Create a small signature that takes the question, the gold answer and the prediction, and outputs a yes or no field with a short reason. Wrap it in a module, call it inside the metric, and return a boolean. Test the judge on a few hand-labeled examples before you trust it.

## 93: What is the trace in a DSPy program?

A trace is the record of each predictor call during a run, with its inputs, outputs and demos. Optimizers such as `BootstrapFewShot` use the trace to decide which runs to keep as demos. Metrics can read the trace to check intermediate steps.

## 94: How do you debug a program that returns empty fields?

Call `dspy.inspect_history` to see the prompt and the raw reply. Check that the field names match between the signature and the call, that the output field is not optional by accident, and that the model did not stop early because of a short `max_tokens` value.

## 95: How do you set the number of threads for optimization?

Pass `num_threads` to the optimizer or to `dspy.Evaluate`. More threads speed up the run, but they raise the rate of API calls, so you may hit rate limits. Start with a small value and raise it while watching errors.

## 96: How does GEPA differ from MIPROv2 in what it changes?

Both change instructions. MIPROv2 searches over combinations of instructions and demos with a surrogate model. GEPA reads the feedback from failed examples, asks a reflection model to write a new instruction, and keeps candidates that score well on different subsets of the data.

## 97: What feedback does GEPA need from a metric?

GEPA works best when the metric returns more than a number. The metric can return a `dspy.Prediction` with a `score` and a `feedback` text that explains what went wrong. The feedback is what the reflection model reads, so clear feedback usually gives better instructions.

```python
def metric_with_feedback(gold, pred, trace=None, pred_name=None, pred_trace=None):
    ok = gold.answer.lower() in pred.answer.lower()
    feedback = "Correct." if ok else f"Expected '{gold.answer}' in the answer."
    return dspy.Prediction(score=float(ok), feedback=feedback)
```

## 98: How do you pick a reflection model for GEPA?

Pass a stronger model as `reflection_lm`. The reflection model writes the new instructions, so its quality matters more than the task model's. The task model can then stay cheap, because it runs the many evaluation calls.

## 99: How do you track DSPy runs in MLflow?

Call `mlflow.dspy.autolog()` at startup. MLflow then records the calls, traces and evaluation results. Use it to compare optimizer runs, and log the compiled program as an artifact so you can reload it later.

## 100: How do you use DSPy with a local model such as Ollama?

Use the `ollama_chat/` prefix and set `api_base` to the local server URL. The rest of the code stays the same, so you can test a program on a local model and switch to a hosted model later.

```python
lm = dspy.LM("ollama_chat/llama3.1", api_base="http://localhost:11434", api_key="")
dspy.configure(lm=lm)
```

# Advanced Questions (101-150)

## 101: How does the adapter turn a signature into messages?

The adapter reads the signature's fields, types, descriptions and instruction, and builds the message list. It adds a system message with the task and format rules, and a user message with the input values. Demos are added as earlier turns. The adapter is the only part that knows the wire format, so swapping it changes the prompt shape without touching the modules.

## 102: How does DSPy parse the model reply back into typed fields?

The adapter looks for the field markers (in the chat adapter) or the JSON keys (in the JSON adapter), then converts each piece to the declared type. Types such as `int`, `list` and Pydantic models go through a parser. If parsing fails, the adapter raises an error that the caller or a retry wrapper can handle.

## 103: What happens when the provider supports native structured output?

With the JSON adapter, DSPy can pass the output schema to the provider, so the provider enforces the shape. This reduces parse failures. The fallback path still exists for providers without that feature, so the same program runs on both kinds of models.

## 104: How does the LM cache key work?

The cache key is built from the request, including the messages, the model name and the sampling settings. The same request returns the stored response. Because sampling changes the output, a non-zero temperature combined with the cache can make runs look more stable than they are, so set `cache=False` when you measure variance.

## 105: How do BootstrapFewShot demos get selected?

The teacher runs on training examples, and each run is recorded as a trace. Runs that pass the metric become candidate demos, and the optimizer keeps up to the configured number. Demos that fail the metric are dropped. The quality of the demos depends on the metric, so a weak metric produces weak demos.

## 106: How does MIPROv2 generate instruction candidates?

The prompt model gets a summary of the task, the program's structure, examples from the data, and sometimes the bootstrapped demos. It writes candidate instructions for each predictor. The candidates are then tested as part of combinations, so a candidate that reads well but scores poorly is dropped.

## 107: How do you stop data leakage between the trainset and the devset in an optimizer?

Split the data before any optimizer runs, and never copy examples from the devset into the trainset. Check for near duplicates, because paraphrases of the same question in both sets inflate the score. Keep the testset sealed until the final report, and do not tune the program against it.

## 108: How do you control the cost of a MIPROv2 run?

Set the search budget explicitly, such as `auto="light"` or a fixed number of candidates and trials. Use a small minibatch from the trainset for the trials, and a cheaper task model. Estimate the number of calls first, then set a hard budget on the provider side, so a bad config cannot run up a bill.

## 109: How does GEPA use reflection?

GEPA takes the traces of a few examples, the inputs, the outputs and the feedback from the metric. It gives those to the reflection model and asks for an improved instruction for the predictor. The new instruction is tested on a set of examples, and it is kept only if it adds something new to the candidate pool.

## 110: What is Pareto selection in GEPA?

GEPA keeps several candidate programs that each do best on some examples, not only the one with the highest average score. This Pareto frontier keeps diverse candidates alive. It helps when different prompts fit different kinds of inputs, and the final pick comes from the candidates that do well overall.

## 111: How do you write feedback that helps GEPA?

Make the feedback specific to the failure. Say which field was wrong, what was expected, and why the output fails the rule. Feedback such as "wrong" gives the reflection model nothing to work with, while "the date should be in ISO format, and the answer used the local format" gives a clear edit.

## 112: How do you make an optimization run reproducible?

Fix the random seeds where the optimizer allows it, store the dataset hash, the model names and versions, the metric code, and the optimizer settings. Keep the compiled program file with the run record. LLM providers can change models behind the same name, so note the date of the run too.

## 113: How do you test a DSPy program in CI without calling a model?

Use `dspy.utils.DummyLM` with canned replies that match the signature format, then run the program and check the fields. This tests parsing, wiring and control flow. Keep a small number of live tests for model behavior, and run them on a schedule instead of on every commit.

## 114: How do you make a program behave the same on repeated calls for testing?

Set `temperature=0` in `dspy.LM`, and keep the cache on, so the same request returns the same stored answer. Still expect small changes after a provider model update. For true stability, store the outputs as golden files and compare the scores, not the exact text.

## 115: How do you serve a compiled DSPy program over HTTP?

Load the compiled program once at startup, then call it from each request handler. With FastAPI, load it in the lifespan handler and call `await program.acall(...)` in the route. Configure the language model at startup, not per request, so each request does not reset the global settings.

## 116: Why must dspy.configure run in one thread only?

`dspy.configure` sets global state, and DSPy only lets the thread that first configured it change those settings. Other threads that need a different model or adapter should use `dspy.context`. In a server, configure at startup in the main thread, and use context blocks in workers.

## 117: How do you combine two optimizers?

Run one optimizer first, then pass its output as the student to the second. A common pattern is bootstrapping demos first, then running an instruction optimizer on top, so the instructions are tuned for the demos that the program will actually use. Compare the final score with each single optimizer, since stacking does not always help.

## 118: How does a signature become a prompt, step by step?

The adapter reads the signature, then formats the system instruction, the field list and the demos. It fills in the input values and sends the messages to the model. The reply is parsed back into fields and wrapped in a `Prediction`. Each step can be changed through the adapter, the signature or the module, so you know where to fix a problem.

## 119: Why should a metric be fast and deterministic?

Optimizers call the metric many times, often thousands of times in one run. A slow metric makes the run slow, and a random metric makes the search noisy, so the optimizer may keep a worse program by chance. Use code checks where you can, and cache judge calls when the judge is an LLM.

## 120: What are the risks of using an LLM as the metric?

The judge can be biased toward longer answers, the judge can share blind spots with the task model, and the optimizer can learn to game the judge. Check the judge against human labels, use a different model family for the judge where possible, and keep a code-based check next to it.

## 121: How do you handle nested Pydantic outputs with a weaker model?

Keep the nested type shallow, add field descriptions, and give one demo that shows the exact structure. If the model still fails, split the call into two steps, one for each level, and combine the results in code. Weaker models do better with small, flat outputs.

## 122: How does dspy.Refine differ from plain retries?

A plain retry sends the same request again and hopes for a better sample. `dspy.Refine` adds the earlier output and the reward feedback to the next attempt, so the model can fix a specific problem. It also stops when the threshold is met, which saves calls.

## 123: How do you enforce a rule with dspy.BestOfN?

Write the rule as a reward function that returns a score, then wrap the module in `dspy.BestOfN` with `N` and a threshold. The module runs several times and returns the first output that passes or the best one. This works for checks such as length limits, banned words or valid JSON, but it does not guarantee the rule for every input.

## 124: A program scores well on the devset but fails in production. What do you check?

Compare the production inputs with the devset. Look for drift in length, language, topic or formatting. Check whether the metric covers the failure cases users hit. Re-label a sample of production traffic and re-run the evaluation, then decide whether to extend the devset or re-optimize.

## 125: The optimizer cost is much higher than planned. What do you do?

Stop the run and read the logs to see how many calls were made. Reduce the candidate count, the trials, the minibatch size, or the number of threads, and use a cheaper prompt model. Add a cost guard in code that stops the run after a set number of calls, then start again with a smaller budget.

## 126: A compiled program breaks after you change the signature. Why, and how do you fix it?

The saved file stores the predictors by name and by field. When the signature or the module structure changes, the names no longer match, so `load` fails or skips state. Re-run the optimizer on the new structure, or version the saved files with the code that produced them, and load only into a matching version.

## 127: How do you handle a multi-stage pipeline where one stage is much weaker?

Measure each stage with its own metric and devset. Optimize the weak stage on its own data, then optimize the full pipeline with the rest fixed. This avoids the optimizer spending its budget on stages that already work.

## 128: How do you optimize each predictor in a multi-step program?

Use `named_predictors` to list the steps, then check which ones the optimizer changed. Some optimizers tune all predictors together, and others need a metric that scores each step. If one step has bad inputs from an earlier step, fix that step first, since the later step cannot be tuned on bad data.

## 129: What security risks do DSPy programs with tools have?

A user can inject instructions through the input text, and the model may call a tool with those instructions. The biggest risk is a tool with side effects, such as sending email or writing to a database. Limit each tool to the smallest set of actions, require confirmation for writes, and validate the tool arguments in code before the call runs.

## 130: How do you limit the size of tool output in a ReAct agent?

Truncate or summarize the tool result inside the tool function before returning it. Large outputs fill the context, raise the cost and can push out the instructions. Return the fields the model needs, and include a short note when the output is cut.

## 131: How do you protect API keys in a DSPy app?

Read the keys from environment variables or a secret manager, never from source code. Do not log the `dspy.LM` config objects, since they can hold the key. Use separate keys per environment, and rotate them when a team member leaves.

## 132: How do you stop a ReAct agent from looping on tool errors?

Set `max_iters` to a low value, return clear error text from tools, and add a rule in the instruction about what to do after repeated failures, such as giving a partial answer. In production, also set a timeout on the whole call, so a stuck run cannot hold a request open.

## 133: How do you measure whether an optimizer really helped?

Compare the baseline program and the compiled program on the same held-out testset, with the same metric and the same model settings. Repeat the optimization with a few seeds, since one run can be lucky. Report the average and the spread, not only the best run.

## 134: When is DSPy a better choice than fine-tuning?

DSPy fits when the task can be described with a metric, the data is small, the model may change often, and the team wants to iterate on prompts quickly. Fine-tuning fits when the behavior must be fixed in the weights, the volume is high enough to pay for training, or the prompts get too long to keep. The two can also be combined.

## 135: What is BootstrapFinetune and how does it relate to prompt optimization?

`dspy.BootstrapFinetune` runs the program on training data, keeps the good traces, and uses them to fine-tune a model that runs the same steps without the long prompt. It moves the gains from prompts into weights. Use it when inference cost matters and you have enough successful traces.

## 136: How does dspy.context affect thread-local state?

`dspy.context` sets values for the current thread and any code that runs inside the block. When the block ends, the previous values return. Because it is scoped, it is safe for concurrent requests that need different models, provided each request uses its own context block.

## 137: What are the limits of the teacher-based bootstrapping approach?

The student can only learn what the teacher gets right. If the teacher fails on a class of inputs, those inputs produce no demos. Demos also reflect the teacher's style, which may not match the student model. Check the demos by hand, and add labeled examples for the hard cases.

## 138: How do you make a metric robust to formatting differences?

Normalize both the gold answer and the prediction before comparing. Lowercase the text, strip punctuation and extra spaces, and map known synonyms. For numbers, parse the value and compare with a tolerance. Test the metric on tricky pairs, such as "1,000" and "1000", before you trust it.

## 139: How do you version signatures for backward compatibility?

Give each signature a version name, such as `QAV2`, and keep the old one until every caller has moved. Add new output fields as optional, so old parsers keep working. Store the compiled programs with the signature version, so a loader can reject a mismatch.

## 140: How do you design instructions so an optimizer improves them instead of replacing them?

Write a clear first instruction that states the task, the output rules and the edge cases. Optimizers start from it and rewrite it, so a vague start usually gives a vague result. Keep the instruction short, and put the format rules in the field descriptions.

## 141: How do you use a cheap model for proposals and a strong model for the task?

Pass the strong model as the prompt model in MIPROv2, or as `reflection_lm` in GEPA. Use the cheaper model as the task model, since it runs the most calls during evaluation. Then test the compiled program with the cheaper model alone, because the instructions must work where they will be used.

## 142: How does a team organize a DSPy project so that it stays maintainable?

Put signatures and modules in a package, keep metrics and data loading in separate files, and store compiled programs under version control or an artifact store. Write tests with `DummyLM` for wiring and a live evaluation job for quality. Record the devset and the metric version with each compiled program.

## 143: How do you reproduce an optimizer run from its logs?

Record the dataset version, the split seeds, the optimizer name and settings, the model names, the DSPy version and the metric code. Then rebuild the same splits and call `compile` with the same settings. Expect small differences because the provider can change, so compare scores within a tolerance.

## 144: What are common anti-patterns in DSPy projects?

Common problems include optimizing with no baseline, using the testset for tuning, writing metrics that are slow or random, hiding the prompt in long string helpers instead of signatures, and calling `dspy.configure` in worker threads. Another is saving the compiled program with `pickle` and then changing the code under it.

## 145: How do you handle a model update that changes the scores of a compiled program?

Re-run `dspy.Evaluate` on the testset with the new model before you deploy. If the score drops, re-run the optimizer with the new model, or keep the old model pinned. Keep a regression set of hard examples, so you can spot changes that the average hides.

## 146: What is the role of the devset size in a MIPROv2 or GEPA run?

A small devset gives noisy scores, so the optimizer may pick a candidate by luck. A large devset costs more calls on every trial. Aim for enough examples that the scores of two candidates differ by more than the noise, and use a minibatch for the search, with a full devset check for the final picks.

## 147: How do you compare two compiled programs fairly?

Use the same testset, the same metric, the same model and adapter, and the same cache settings. Run each program several times if the model is random, and report the spread. Check the failures by hand, because a small average gain can hide a new class of errors.

## 148: How would you scale a DSPy pipeline for high traffic?

Run the calls async with `acall`, batch where the work is offline, and cache repeated requests. Keep each program stateless, so workers can share it. Watch provider rate limits, add retries with backoff, and move long optimization runs out of the request path into batch jobs.

## 149: How do you explain to a team that a DSPy program is working?

Show the metric on the testset, the baseline score, and the failure examples with the prompts from `dspy.inspect_history`. Explain what changed after compilation, such as the instruction text and the demos. A clear before and after table, plus a few real examples, usually convinces people more than a single number.

## 150: When would you not use DSPy for a project?

Skip DSPy when the task is a single fixed prompt that works well already, when there is no labeled data or metric, or when the team does not want to maintain a metric and an evaluation set. A plain API call with a good prompt is simpler in those cases. DSPy pays off when the prompts must be tuned with data and re-tuned as models change.
