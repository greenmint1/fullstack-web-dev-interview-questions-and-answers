# Model Distillation and Quantization Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. Distillation covers training a small student model from a larger teacher. Quantization covers storing weights at lower precision. The answers use current names for GGUF quant types (llama.cpp), Transformers.js dtype options, and GPU formats such as AWQ, GPTQ, FP8 and NVFP4. Code examples use JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is model quantization?](#1-what-is-model-quantization)
- [2: What is model distillation?](#2-what-is-model-distillation)
- [3: Why do teams quantize a model?](#3-why-do-teams-quantize-a-model)
- [4: What is the difference between a teacher model and a student model?](#4-what-is-the-difference-between-a-teacher-model-and-a-student-model)
- [5: What is numeric precision in a model?](#5-what-is-numeric-precision-in-a-model)
- [6: What is the difference between FP16 and BF16?](#6-what-is-the-difference-between-fp16-and-bf16)
- [7: What is INT8 quantization?](#7-what-is-int8-quantization)
- [8: What is INT4 quantization?](#8-what-is-int4-quantization)
- [9: What does a scale factor do in quantization?](#9-what-does-a-scale-factor-do-in-quantization)
- [10: What is a zero point in quantization?](#10-what-is-a-zero-point-in-quantization)
- [11: How do you quantize and dequantize a list of numbers to int8 in JavaScript?](#11-how-do-you-quantize-and-dequantize-a-list-of-numbers-to-int8-in-javascript)
- [12: What is post-training quantization (PTQ)?](#12-what-is-post-training-quantization-ptq)
- [13: What is quantization-aware training (QAT)?](#13-what-is-quantization-aware-training-qat)
- [14: What are soft labels in distillation?](#14-what-are-soft-labels-in-distillation)
- [15: What is temperature in distillation?](#15-what-is-temperature-in-distillation)
- [16: What is the GGUF format?](#16-what-is-the-gguf-format)
- [17: What is llama.cpp?](#17-what-is-llamacpp)
- [18: What does Q4_K_M mean in a GGUF file name?](#18-what-does-q4_k_m-mean-in-a-gguf-file-name)
- [19: What does Q8_0 mean?](#19-what-does-q8_0-mean)
- [20: What is the difference between a K-quant and a legacy quant in GGUF?](#20-what-is-the-difference-between-a-k-quant-and-a-legacy-quant-in-gguf)
- [21: What are I-quants (IQ) in llama.cpp?](#21-what-are-i-quants-iq-in-llamacpp)
- [22: What is an importance matrix (imatrix)?](#22-what-is-an-importance-matrix-imatrix)
- [23: What is Transformers.js?](#23-what-is-transformersjs)
- [24: What does the dtype option do in Transformers.js?](#24-what-does-the-dtype-option-do-in-transformersjs)
- [25: How do you load a model with 4-bit weights in Transformers.js?](#25-how-do-you-load-a-model-with-4-bit-weights-in-transformersjs)
- [26: What is ONNX and why does it matter for Transformers.js?](#26-what-is-onnx-and-why-does-it-matter-for-transformersjs)
- [27: Roughly how much memory do 7 billion weights take at FP16 and at 4-bit?](#27-roughly-how-much-memory-do-7-billion-weights-take-at-fp16-and-at-4-bit)
- [28: What is the difference between distillation and fine-tuning?](#28-what-is-the-difference-between-distillation-and-fine-tuning)
- [29: What is AWQ?](#29-what-is-awq)
- [30: What is GPTQ?](#30-what-is-gptq)
- [31: What is FP8?](#31-what-is-fp8)
- [32: What is a calibration dataset?](#32-what-is-a-calibration-dataset)
- [33: What is the difference between weight-only and weight-and-activation quantization?](#33-what-is-the-difference-between-weight-only-and-weight-and-activation-quantization)
- [34: What is perplexity, and why is it used to compare quantized models?](#34-what-is-perplexity-and-why-is-it-used-to-compare-quantized-models)
- [35: What is quality loss after quantization?](#35-what-is-quality-loss-after-quantization)
- [36: What is QLoRA?](#36-what-is-qlora)
- [37: What is NF4?](#37-what-is-nf4)
- [38: What is bits per weight (bpw)?](#38-what-is-bits-per-weight-bpw)
- [39: What is the llama-quantize tool?](#39-what-is-the-llama-quantize-tool)
- [40: How do you run a GGUF model with llama.cpp from the command line?](#40-how-do-you-run-a-gguf-model-with-llamacpp-from-the-command-line)
- [41: What is the difference between file size on disk and memory used at runtime?](#41-what-is-the-difference-between-file-size-on-disk-and-memory-used-at-runtime)
- [42: Does quantization change the model's architecture?](#42-does-quantization-change-the-models-architecture)
- [43: What does it mean that a model is quantized to 4 bits?](#43-what-does-it-mean-that-a-model-is-quantized-to-4-bits)
- [44: What is a hard label in training?](#44-what-is-a-hard-label-in-training)
- [45: Can a distilled student beat its teacher?](#45-can-a-distilled-student-beat-its-teacher)
- [46: What is the main risk of quantizing a model too aggressively?](#46-what-is-the-main-risk-of-quantizing-a-model-too-aggressively)
- [47: What does the int8 vs uint8 choice mean in Transformers.js?](#47-what-does-the-int8-vs-uint8-choice-mean-in-transformersjs)
- [48: What is the difference between a distilled model and a quantized model?](#48-what-is-the-difference-between-a-distilled-model-and-a-quantized-model)
- [49: Why do people say a quantized model has "lower precision"?](#49-why-do-people-say-a-quantized-model-has-lower-precision)
- [50: What is a GGUF Q4_K_M file likely to be used for?](#50-what-is-a-gguf-q4_k_m-file-likely-to-be-used-for)

### Moderate Questions (51-100)

- [51: How do you choose between Q4_K_M and Q5_K_M?](#51-how-do-you-choose-between-q4_k_m-and-q5_k_m)
- [52: How do you convert a Hugging Face model to GGUF and quantize it?](#52-how-do-you-convert-a-hugging-face-model-to-gguf-and-quantize-it)
- [53: Why should you quantize from an F16 GGUF instead of from another quantized GGUF?](#53-why-should-you-quantize-from-an-f16-gguf-instead-of-from-another-quantized-gguf)
- [54: What is per-tensor vs per-channel quantization?](#54-what-is-per-tensor-vs-per-channel-quantization)
- [55: What is group-wise quantization?](#55-what-is-group-wise-quantization)
- [56: How do you write a per-channel int8 quantizer in JavaScript?](#56-how-do-you-write-a-per-channel-int8-quantizer-in-javascript)
- [57: How do you build a distillation data set by calling a teacher model from Node.js?](#57-how-do-you-build-a-distillation-data-set-by-calling-a-teacher-model-from-nodejs)
- [58: What makes a good distillation data set?](#58-what-makes-a-good-distillation-data-set)
- [59: How do you choose a teacher model?](#59-how-do-you-choose-a-teacher-model)
- [60: What is the difference between sequence-level and logit-level distillation?](#60-what-is-the-difference-between-sequence-level-and-logit-level-distillation)
- [61: How do you write the distillation loss?](#61-how-do-you-write-the-distillation-loss)
- [62: How do you load a Transformers.js model with the q4 dtype on WebGPU and then fall back?](#62-how-do-you-load-a-transformersjs-model-with-the-q4-dtype-on-webgpu-and-then-fall-back)
- [63: What is the difference between the q4 and q4f16 dtypes in Transformers.js?](#63-what-is-the-difference-between-the-q4-and-q4f16-dtypes-in-transformersjs)
- [64: How do you set a different dtype for each part of a model in Transformers.js?](#64-how-do-you-set-a-different-dtype-for-each-part-of-a-model-in-transformersjs)
- [65: How does AWQ choose which weights to protect?](#65-how-does-awq-choose-which-weights-to-protect)
- [66: What is the Marlin kernel?](#66-what-is-the-marlin-kernel)
- [67: How do you serve an AWQ model with vLLM?](#67-how-do-you-serve-an-awq-model-with-vllm)
- [68: What is KV cache quantization, and when does it matter?](#68-what-is-kv-cache-quantization-and-when-does-it-matter)
- [69: Why does weight quantization speed up decoding?](#69-why-does-weight-quantization-speed-up-decoding)
- [70: How do you evaluate a quantized model before you ship it?](#70-how-do-you-evaluate-a-quantized-model-before-you-ship-it)
- [71: What is a regression set and why keep one?](#71-what-is-a-regression-set-and-why-keep-one)
- [72: What are the trade-offs between a distilled model and a quantized model?](#72-what-are-the-trade-offs-between-a-distilled-model-and-a-quantized-model)
- [73: In what order should you distill and quantize a model?](#73-in-what-order-should-you-distill-and-quantize-a-model)
- [74: Should you merge a LoRA adapter before quantizing?](#74-should-you-merge-a-lora-adapter-before-quantizing)
- [75: What does the -ngl flag do in llama.cpp?](#75-what-does-the--ngl-flag-do-in-llamacpp)
- [76: How does context length affect memory?](#76-how-does-context-length-affect-memory)
- [77: How do you check memory needs before loading a GGUF file?](#77-how-do-you-check-memory-needs-before-loading-a-gguf-file)
- [78: What is the difference between prefill and decode speed?](#78-what-is-the-difference-between-prefill-and-decode-speed)
- [79: How do you handle chat templates when you build distillation data?](#79-how-do-you-handle-chat-templates-when-you-build-distillation-data)
- [80: What should you check about the teacher's terms before you generate data?](#80-what-should-you-check-about-the-teachers-terms-before-you-generate-data)
- [81: How do you clean distillation data?](#81-how-do-you-clean-distillation-data)
- [82: What is a common mistake when calibrating AWQ or GPTQ?](#82-what-is-a-common-mistake-when-calibrating-awq-or-gptq)
- [83: Why can a small calibration set hurt quality?](#83-why-can-a-small-calibration-set-hurt-quality)
- [84: What is the difference between dynamic and static FP8 quantization?](#84-what-is-the-difference-between-dynamic-and-static-fp8-quantization)
- [85: What is NVFP4?](#85-what-is-nvfp4)
- [86: How do you choose between AWQ and GPTQ on an NVIDIA GPU?](#86-how-do-you-choose-between-awq-and-gptq-on-an-nvidia-gpu)
- [87: What is mixed-precision quantization?](#87-what-is-mixed-precision-quantization)
- [88: Why keep the first and last layers at higher precision?](#88-why-keep-the-first-and-last-layers-at-higher-precision)
- [89: How is pruning different from quantization?](#89-how-is-pruning-different-from-quantization)
- [90: How do you measure tokens per second in a Node.js app?](#90-how-do-you-measure-tokens-per-second-in-a-nodejs-app)
- [91: What is bitsandbytes used for?](#91-what-is-bitsandbytes-used-for)
- [92: Why must the student and teacher share a tokenizer for logit distillation?](#92-why-must-the-student-and-teacher-share-a-tokenizer-for-logit-distillation)
- [93: How much smaller is a typical student model?](#93-how-much-smaller-is-a-typical-student-model)
- [94: What does the metadata in a GGUF file contain?](#94-what-does-the-metadata-in-a-gguf-file-contain)
- [95: What is the difference between quantizing weights and quantizing the KV cache?](#95-what-is-the-difference-between-quantizing-weights-and-quantizing-the-kv-cache)
- [96: What are activation outliers, and why do they matter?](#96-what-are-activation-outliers-and-why-do-they-matter)
- [97: What is SmoothQuant?](#97-what-is-smoothquant)
- [98: How do you test whether a quantized model still follows a JSON output format?](#98-how-do-you-test-whether-a-quantized-model-still-follows-a-json-output-format)
- [99: What is the difference between a canary release and a full rollout for a quantized model?](#99-what-is-the-difference-between-a-canary-release-and-a-full-rollout-for-a-quantized-model)
- [100: How would you explain quantization to a product manager?](#100-how-would-you-explain-quantization-to-a-product-manager)

### Advanced Questions (101-150)

- [101: How do you combine the hard-label and soft-label losses in distillation?](#101-how-do-you-combine-the-hard-label-and-soft-label-losses-in-distillation)
- [102: How does temperature change the soft targets?](#102-how-does-temperature-change-the-soft-targets)
- [103: Why does logit distillation need the same vocabulary?](#103-why-does-logit-distillation-need-the-same-vocabulary)
- [104: What is on-policy distillation?](#104-what-is-on-policy-distillation)
- [105: What is exposure bias in sequence distillation?](#105-what-is-exposure-bias-in-sequence-distillation)
- [106: How do you build a teacher-calling pipeline that survives rate limits and errors?](#106-how-do-you-build-a-teacher-calling-pipeline-that-survives-rate-limits-and-errors)
- [107: How would you detect that a student copied the teacher's style without learning the skill?](#107-how-would-you-detect-that-a-student-copied-the-teachers-style-without-learning-the-skill)
- [108: How does GPTQ use second-order information?](#108-how-does-gptq-use-second-order-information)
- [109: What is AWQ's activation-aware scaling?](#109-what-is-awqs-activation-aware-scaling)
- [110: Why does an importance matrix help low-bit I-quants?](#110-why-does-an-importance-matrix-help-low-bit-i-quants)
- [111: How do you quantize a model with large weight or activation outliers?](#111-how-do-you-quantize-a-model-with-large-weight-or-activation-outliers)
- [112: How do K-quants use super-blocks and scales?](#112-how-do-k-quants-use-super-blocks-and-scales)
- [113: Why does weight quantization help even when the math is still in FP16?](#113-why-does-weight-quantization-help-even-when-the-math-is-still-in-fp16)
- [114: When does activation quantization pay off, compared with weight-only?](#114-when-does-activation-quantization-pay-off-compared-with-weight-only)
- [115: Why are there two FP8 formats, E4M3 and E5M2?](#115-why-are-there-two-fp8-formats-e4m3-and-e5m2)
- [116: What are the risks of FP4 compared with FP8?](#116-what-are-the-risks-of-fp4-compared-with-fp8)
- [117: How do you quantize a Mixture of Experts model?](#117-how-do-you-quantize-a-mixture-of-experts-model)
- [118: What is the quality cost of KV cache quantization on long context?](#118-what-is-the-quality-cost-of-kv-cache-quantization-on-long-context)
- [119: How do you analyze tail latency for a quantized model under batching?](#119-how-do-you-analyze-tail-latency-for-a-quantized-model-under-batching)
- [120: How would you design browser inference with a server fallback for a distilled and quantized model?](#120-how-would-you-design-browser-inference-with-a-server-fallback-for-a-distilled-and-quantized-model)
- [121: How do you calibrate a long-context model?](#121-how-do-you-calibrate-a-long-context-model)
- [122: How do you debug a quantized model that outputs garbage?](#122-how-do-you-debug-a-quantized-model-that-outputs-garbage)
- [123: How do you run a quality canary in CI for a new quant?](#123-how-do-you-run-a-quality-canary-in-ci-for-a-new-quant)
- [124: How do you estimate the cost of a distillation project?](#124-how-do-you-estimate-the-cost-of-a-distillation-project)
- [125: What is data-free distillation?](#125-what-is-data-free-distillation)
- [126: How do you keep a student from learning the teacher's mistakes?](#126-how-do-you-keep-a-student-from-learning-the-teachers-mistakes)
- [127: What is feature-based distillation, and what are its limits?](#127-what-is-feature-based-distillation-and-what-are-its-limits)
- [128: What is depth pruning as a distillation strategy?](#128-what-is-depth-pruning-as-a-distillation-strategy)
- [129: How do you check whether a quantized model is still well calibrated?](#129-how-do-you-check-whether-a-quantized-model-is-still-well-calibrated)
- [130: Why does quantization error grow through the layers?](#130-why-does-quantization-error-grow-through-the-layers)
- [131: How do you choose between PTQ and QAT for a launch with a limited budget?](#131-how-do-you-choose-between-ptq-and-qat-for-a-launch-with-a-limited-budget)
- [132: What does QLoRA do with optimizer memory?](#132-what-does-qlora-do-with-optimizer-memory)
- [133: How does QLoRA combine NF4, double quantization and LoRA?](#133-how-does-qlora-combine-nf4-double-quantization-and-lora)
- [134: How do you swap LoRA adapters on one quantized base model?](#134-how-do-you-swap-lora-adapters-on-one-quantized-base-model)
- [135: How would you load a 4-bit model in the browser with range requests and caching?](#135-how-would-you-load-a-4-bit-model-in-the-browser-with-range-requests-and-caching)
- [136: What license checks apply to a distilled student model?](#136-what-license-checks-apply-to-a-distilled-student-model)
- [137: How does memory mapping help GGUF loading?](#137-how-does-memory-mapping-help-gguf-loading)
- [138: How would you pick a quant level from a memory budget and a quality target?](#138-how-would-you-pick-a-quant-level-from-a-memory-budget-and-a-quality-target)
- [139: How does a distilled draft model help speculative decoding?](#139-how-does-a-distilled-draft-model-help-speculative-decoding)
- [140: How can distillation or quantization hurt safety behavior?](#140-how-can-distillation-or-quantization-hurt-safety-behavior)
- [141: How does Hessian-based quantization differ from simple rounding?](#141-how-does-hessian-based-quantization-differ-from-simple-rounding)
- [142: How do you find which layer breaks after quantization?](#142-how-do-you-find-which-layer-breaks-after-quantization)
- [143: How do you handle special tokens and chat formatting in distillation data?](#143-how-do-you-handle-special-tokens-and-chat-formatting-in-distillation-data)
- [144: How do scales and zero points add to the size of a block-quantized tensor?](#144-how-do-scales-and-zero-points-add-to-the-size-of-a-block-quantized-tensor)
- [145: A quantized model passes the public benchmarks but fails on a customer's domain. What do you do?](#145-a-quantized-model-passes-the-public-benchmarks-but-fails-on-a-customers-domain-what-do-you-do)
- [146: How would you ship a 7 billion parameter model to a laptop with 8 GB of RAM?](#146-how-would-you-ship-a-7-billion-parameter-model-to-a-laptop-with-8-gb-of-ram)
- [147: How do you update a distillation pipeline when the teacher's price or model version changes?](#147-how-do-you-update-a-distillation-pipeline-when-the-teachers-price-or-model-version-changes)
- [148: How do you version and roll back quantized model artifacts?](#148-how-do-you-version-and-roll-back-quantized-model-artifacts)
- [149: Why is native low-precision training different from post-training quantization?](#149-why-is-native-low-precision-training-different-from-post-training-quantization)
- [150: How would you design a full pipeline from teacher to shipped quant, including monitoring?](#150-how-would-you-design-a-full-pipeline-from-teacher-to-shipped-quant-including-monitoring)

---

# Easy Questions (1-50)

## 1: What is model quantization?

Quantization stores a model's numbers (weights, and sometimes activations) with fewer bits. A weight stored as a 16-bit float can be stored as an 8-bit or 4-bit integer plus a scale. The model gets smaller and often faster to load and run, at the cost of some accuracy.

## 2: What is model distillation?

Distillation trains a small model (the student) to copy the behavior of a larger model (the teacher). The student learns from the teacher's outputs, which are often richer than plain training labels. The goal is a smaller model that keeps most of the teacher's quality on the tasks you care about.

## 3: Why do teams quantize a model?

Teams quantize to fit a model into less memory, such as a laptop, a phone or a single GPU. Smaller weights also mean less data moves from memory on each token, so decoding is often faster. The cost is some quality loss, which teams measure before they ship.

## 4: What is the difference between a teacher model and a student model?

The teacher is the large, accurate model whose outputs or probabilities are used as the training signal. The student is the smaller model that gets trained to match the teacher. The student has fewer parameters, so it is cheaper to run.

## 5: What is numeric precision in a model?

Precision is the number format used to store a value. FP32 uses 32 bits per number, FP16 and BF16 use 16 bits, and INT8 and INT4 use 8 and 4 bits. Fewer bits means less memory and less precision per value.

## 6: What is the difference between FP16 and BF16?

Both use 16 bits. FP16 has more mantissa bits, so it is more precise for small values, but its range is small and large values can overflow. BF16 has the same exponent range as FP32 and fewer mantissa bits, so it rarely overflows during training.

## 7: What is INT8 quantization?

INT8 quantization maps each float weight to an integer from -128 to 127 (or -127 to 127 when symmetric) using a scale. A weight of 0.5 with a scale of 0.01 becomes the integer 50. Each stored weight takes 1 byte instead of 2 bytes for FP16.

## 8: What is INT4 quantization?

INT4 quantization stores each weight in 4 bits, so 16 possible values. It halves the memory of INT8 again. Because 16 levels is a coarse grid, INT4 methods use per-group scales, calibration or smarter rounding to keep quality.

## 9: What does a scale factor do in quantization?

The scale factor converts between the float range and the integer range. You divide each float by the scale, round it to an integer, and multiply back by the scale to get an approximate float again. A good scale keeps the largest values in range without wasting too many integer levels on empty space.

## 10: What is a zero point in quantization?

A zero point is an integer offset used in asymmetric quantization. It lets the integer grid cover a range that is not centered on zero, such as weights between -0.2 and 1.0. Symmetric quantization skips the zero point and is simpler and faster to compute.

## 11: How do you quantize and dequantize a list of numbers to int8 in JavaScript?

This uses symmetric per-tensor quantization. The scale is the largest absolute value divided by 127.

```js
function quantizeInt8(values) {
  let maxAbs = 0;
  for (const v of values) maxAbs = Math.max(maxAbs, Math.abs(v));
  const scale = maxAbs === 0 ? 1 : maxAbs / 127;
  const q = new Int8Array(values.length);
  for (let i = 0; i < values.length; i++) {
    q[i] = Math.max(-127, Math.min(127, Math.round(values[i] / scale)));
  }
  return { q, scale };
}

function dequantizeInt8(q, scale) {
  return Float32Array.from(q, (x) => x * scale);
}

const weights = [0.12, -0.5, 0.33, 0.9];
const { q, scale } = quantizeInt8(weights);
console.log(q, scale);
console.log(dequantizeInt8(q, scale)); // close to the original values
```

## 12: What is post-training quantization (PTQ)?

PTQ quantizes an already trained model without more training. It usually needs only a small calibration dataset to pick scales. It is quick and cheap, which is why most open model formats (GGUF, AWQ, GPTQ) are made this way.

## 13: What is quantization-aware training (QAT)?

QAT simulates the low-precision rounding during training, so the model learns weights that survive quantization. It costs a full training run or fine-tune, but it often gives better quality at very low bit widths than PTQ.

## 14: What are soft labels in distillation?

Soft labels are the teacher's full probability distribution over the vocabulary, not just the one correct answer. For example, the teacher might give "cat" 0.6, "kitten" 0.2 and "dog" 0.05. These extra probabilities show the student which wrong answers are close, which carries more information than a single hard label.

## 15: What is temperature in distillation?

Temperature is a number that divides the logits before softmax. A higher temperature (for example 2 or 4) flattens the distribution, so small probabilities become easier to learn from. A temperature of 1 gives the normal model output.

## 16: What is the GGUF format?

GGUF is a single-file binary format used by llama.cpp and related tools. It stores the model weights, the tokenizer data and metadata (architecture, context length, and so on) in one file. It is designed for fast loading with memory mapping on CPUs and Apple Silicon.

## 17: What is llama.cpp?

llama.cpp is an open source C/C++ inference engine for running LLMs on CPUs and many GPU backends. It reads GGUF files and provides tools such as llama-cli, llama-server and llama-quantize. Many local AI apps use it under the hood.

## 18: What does Q4_K_M mean in a GGUF file name?

Q4 means the weights are mostly 4-bit. K means it uses a "K-quant" scheme with small blocks and per-block scales. M means medium, a mix that keeps some sensitive tensors at higher precision. Q4_K_M is a common default for local use because it balances size and quality.

## 19: What does Q8_0 mean?

Q8_0 is an 8-bit legacy-style GGUF format with a scale stored for each block of 32 values. It is close to the original quality and is often used as a reference when checking quality loss. It is larger than the 4-bit and 5-bit K-quants.

## 20: What is the difference between a K-quant and a legacy quant in GGUF?

Legacy quants such as Q4_0 and Q5_1 use simple per-block scales. K-quants use a two-level scheme with super-blocks and extra scale data, which gives better quality for the same size. Most new GGUF files use K-quants.

## 21: What are I-quants (IQ) in llama.cpp?

I-quants such as IQ4_XS and IQ3_M use a non-linear codebook for the weights and are designed to keep quality at very small sizes. They work best with an importance matrix. They are often smaller than a K-quant of similar quality, but they can be slower on some hardware.

## 22: What is an importance matrix (imatrix)?

An importance matrix records how much each weight affects the output, measured on sample text. llama-quantize can use it to decide which weights to round more carefully. It matters most for low-bit quants, where the rounding error hurts quality the most.

## 23: What is Transformers.js?

Transformers.js is a JavaScript library from Hugging Face that runs pretrained models in the browser or in Node.js. It uses ONNX Runtime under the hood and can use WebGPU or WASM as the backend. You load models through a `pipeline` function, much like the Python library.

## 24: What does the dtype option do in Transformers.js?

The dtype option chooses which precision of the model file to load. Common values are "fp32", "fp16", "q8" and "q4", and some models also accept "int8", "uint8", "bnb4" and "q4f16". The value selects a different ONNX file from the model repo, so smaller dtypes download less data.

## 25: How do you load a model with 4-bit weights in Transformers.js?

Pass dtype "q4" in the pipeline options. Set device to "webgpu" if the browser supports it.

```js
import { pipeline } from "@huggingface/transformers";

const generator = await pipeline(
  "text-generation",
  "your-org/your-model-onnx",
  {
    dtype: "q4",
    device: "webgpu",
  },
);

const output = await generator("Write one sentence about quantization.", {
  max_new_tokens: 40,
});
console.log(output[0].generated_text);
```

The model ID above is a placeholder. Use a model that has ONNX files for the dtype you want.

## 26: What is ONNX and why does it matter for Transformers.js?

ONNX is an open format for neural network graphs. Transformers.js runs models converted to ONNX with ONNX Runtime. Each dtype is a separate ONNX file in the Hugging Face repo, so the conversion step decides which quantized variants exist.

## 27: Roughly how much memory do 7 billion weights take at FP16 and at 4-bit?

At FP16, each weight takes 2 bytes, so about 14 GB for 7 billion weights. At 4-bit, each weight takes about half a byte plus scale overhead, so roughly 4 GB. The real file is a bit bigger because of scales, the tokenizer and some tensors kept at higher precision.

## 28: What is the difference between distillation and fine-tuning?

Fine-tuning trains a model on labeled examples or instructions, and the target is usually the correct answer. Distillation trains a model to match another model's outputs or probabilities. You can use distillation as one step of a fine-tune, but they are not the same thing.

## 29: What is AWQ?

AWQ (Activation-aware Weight Quantization) is a 4-bit weight-only PTQ method for GPU serving. It finds the weight channels that matter most, judged by the activations they multiply, and scales them so they lose less precision. It is widely supported in vLLM and other GPU servers.

## 30: What is GPTQ?

GPTQ is a 4-bit (or 3-bit, 8-bit) weight-only PTQ method. It quantizes one layer at a time and uses second-order information (an approximate Hessian) to adjust the remaining weights after each rounding step. It is common for GPU inference, usually through kernels such as Marlin in vLLM.

## 31: What is FP8?

FP8 is an 8-bit floating point format with two common variants, E4M3 and E5M2. Unlike INT8, it keeps a floating point exponent, so it handles a wide range of values. Recent NVIDIA GPUs (Hopper and newer) run FP8 matrix math at high speed.

## 32: What is a calibration dataset?

A calibration dataset is a small set of representative inputs (often a few hundred to a few thousand samples) that PTQ methods run through the model. The activations seen on those inputs guide the choice of scales or rounding. It should look like the real traffic you expect in production.

## 33: What is the difference between weight-only and weight-and-activation quantization?

Weight-only quantization stores weights in low precision and computes with higher precision activations. Weight-and-activation quantization (for example W8A8) quantizes both, so the matrix math can use integer or FP8 kernels. Weight-only is simpler and is the usual choice for 4-bit LLM serving.

## 34: What is perplexity, and why is it used to compare quantized models?

Perplexity measures how well a model predicts a held-out text. Lower is better. Teams compare the perplexity of the original model and the quantized one on the same text. A small increase suggests little quality loss, but perplexity does not always match task performance, so teams also run task evals.

## 35: What is quality loss after quantization?

Quality loss is the drop in accuracy, perplexity or task score between the original model and the quantized model. It depends on the bit width, the method, the calibration data and the task. Low-bit quants of small models usually lose more than high-bit quants of large models.

## 36: What is QLoRA?

QLoRA fine-tunes a model whose base weights are stored in 4-bit (NF4), while training small LoRA adapters in higher precision. It lets you fine-tune a large model on one GPU. The base weights stay frozen and only the adapters are updated.

## 37: What is NF4?

NF4 (4-bit NormalFloat) is a 4-bit data type from the QLoRA paper. Its 16 levels are spaced to fit a normal distribution, which matches typical neural network weights. It is used by bitsandbytes for QLoRA training.

## 38: What is bits per weight (bpw)?

Bits per weight is the average number of bits used to store one weight in a quantized file. It includes the scale and metadata overhead, so a "4-bit" format often has about 4.5 to 5 bpw in practice. Teams use bpw to compare file sizes across formats.

## 39: What is the llama-quantize tool?

llama-quantize is the llama.cpp tool that converts a GGUF file to another quant type. You give it the input GGUF, the output path and the quant name.

```sh
./llama-quantize model-f16.gguf model-Q4_K_M.gguf Q4_K_M
```

## 40: How do you run a GGUF model with llama.cpp from the command line?

Use llama-cli with the model path and a prompt. The -ngl flag sets how many layers go to the GPU.

```sh
./llama-cli -m model-Q4_K_M.gguf -p "Explain quantization in one paragraph." -n 128 -ngl 99
```

## 41: What is the difference between file size on disk and memory used at runtime?

The file size is the bytes stored on disk. Runtime memory also includes the KV cache (which grows with context length), activations, the runtime itself and buffers. Memory-mapped files can make the OS count some of the weights as cache rather than process memory.

## 42: Does quantization change the model's architecture?

No. The layers, attention heads and parameter count stay the same. Quantization only changes how the numbers are stored and how the math is done. This is why a quantized model can often be loaded by the same code as the original.

## 43: What does it mean that a model is quantized to 4 bits?

It means most of its weight matrices are stored as 4-bit values with scales, instead of 16-bit floats. At runtime, the values are either dequantized on the fly or used directly by a kernel that understands the format. Some tensors, such as embeddings or norms, may stay at higher precision.

## 44: What is a hard label in training?

A hard label is the single correct answer for an example, such as the next token "dog" in a sentence. Standard training uses hard labels with cross-entropy loss. Distillation adds soft labels from the teacher to this loss.

## 45: Can a distilled student beat its teacher?

On a narrow task, yes, sometimes. The student is trained on a focused dataset and can match the teacher on that task at a fraction of the cost. On broad tasks, the teacher usually stays ahead because it has more capacity.

## 46: What is the main risk of quantizing a model too aggressively?

Quality drops in ways that a short benchmark can miss. The model may still look fluent but make more factual errors, lose long-context ability, or break on edge cases such as code, math, or non-English text. Teams test on their own tasks before they ship very low-bit quants.

## 47: What does the int8 vs uint8 choice mean in Transformers.js?

Both are 8-bit integer dtypes. int8 stores signed values, and uint8 stores unsigned values, which usually needs an offset. Model authors pick one when they export the model. As a user, you pick the dtype that the model repo provides, and you do not convert it yourself.

## 48: What is the difference between a distilled model and a quantized model?

A distilled model is a new, smaller network trained to behave like a bigger one, so its architecture and weight count change. A quantized model has the same architecture as the original, with the same parameters stored in fewer bits. You can do both, one after the other.

## 49: Why do people say a quantized model has "lower precision"?

Each weight can only take a limited set of values, so small differences in the original weights get rounded away. The model computes with slightly different numbers than it was trained with. This is the source of the quality loss.

## 50: What is a GGUF Q4_K_M file likely to be used for?

It is a common choice for running a 7B to 70B model on a laptop, desktop or small server with llama.cpp or an app built on it. It is a good default when you do not have a GPU with enough VRAM for FP16. You still check quality on your own prompts before you rely on it.

# Moderate Questions (51-100)

## 51: How do you choose between Q4_K_M and Q5_K_M?

Q5_K_M is larger and usually closer to the original quality. Q4_K_M is smaller and faster to load. Pick Q4_K_M when memory is tight, and Q5_K_M when the task is sensitive (code, math, extraction) and you have the RAM. Compare both on your own eval set, since the gap depends on the model.

## 52: How do you convert a Hugging Face model to GGUF and quantize it?

First convert the model to an F16 GGUF with the conversion script in the llama.cpp repo. Then run llama-quantize to make the smaller quant from that file.

```sh
python3 convert_hf_to_gguf.py ./my-model --outfile model-f16.gguf --outtype f16
./llama-quantize model-f16.gguf model-Q4_K_M.gguf Q4_K_M
```

## 53: Why should you quantize from an F16 GGUF instead of from another quantized GGUF?

Each requantization step adds rounding error on top of the last one. Going from Q8_0 to Q4_K_M loses more quality than going from F16 to Q4_K_M. Keep one high-precision GGUF as the source and make every smaller quant from it.

## 54: What is per-tensor vs per-channel quantization?

Per-tensor quantization uses one scale for the whole weight matrix. Per-channel uses one scale per output row (or column). Per-channel is more accurate, because a row with small values does not get squeezed by a scale set for a row with large values.

## 55: What is group-wise quantization?

Group-wise quantization splits each row into groups, such as 128 values, and gives each group its own scale (and sometimes a zero point). It keeps the scale close to the local values, which helps a lot at 4-bit. Most 4-bit GPU formats (AWQ, GPTQ) use a group size of 128 by default.

## 56: How do you write a per-channel int8 quantizer in JavaScript?

Each row gets its own scale. The function below works on a matrix stored as an array of rows.

```js
function quantizeRowsInt8(rows) {
  return rows.map((row) => {
    let maxAbs = 0;
    for (const v of row) maxAbs = Math.max(maxAbs, Math.abs(v));
    const scale = maxAbs === 0 ? 1 : maxAbs / 127;
    const q = Int8Array.from(row, (v) =>
      Math.max(-127, Math.min(127, Math.round(v / scale))),
    );
    return { q, scale };
  });
}

const matrix = [
  [0.02, -0.01, 0.03],
  [4.0, -2.5, 1.0],
];
console.log(quantizeRowsInt8(matrix));
```

Notice that the first row keeps its precision, because it gets its own small scale.

## 57: How do you build a distillation data set by calling a teacher model from Node.js?

Read prompts from a file, call the teacher through its HTTP API, and write each pair to a JSONL file. Use a small concurrency limit so you do not hit rate limits. The example below uses a generic chat endpoint and reads the URL, model name and key from environment variables.

```js
import { readFile, appendFile } from "node:fs/promises";

const prompts = (await readFile("prompts.txt", "utf8"))
  .split("\n")
  .filter(Boolean);

for (const prompt of prompts) {
  const answer = await askTeacher(prompt); // a fetch wrapper for your teacher endpoint, with retries (see Q106)
  const line = JSON.stringify({ prompt, completion: answer }) + "\n";
  await appendFile("distill-data.jsonl", line);
}
```

## 58: What makes a good distillation data set?

The prompts should match the real traffic the student will see, including edge cases and the output format you need. Remove duplicates and near duplicates, filter out bad teacher answers, and keep a separate held-out set for evaluation. Size matters less than coverage and clean labels.

## 59: How do you choose a teacher model?

Pick the strongest model you can afford and are allowed to use for this purpose. Check its license and terms of use, because some providers forbid using outputs to train other models. Also check that the teacher's tokenizer and output format match the student's needs.

## 60: What is the difference between sequence-level and logit-level distillation?

Sequence-level distillation trains the student on the teacher's generated text, like normal supervised fine-tuning. Logit-level distillation trains the student to match the teacher's probability distribution at each token. Logit-level gives richer signal but needs access to the teacher's logits, which many hosted APIs do not expose.

## 61: How do you write the distillation loss?

The usual loss mixes two terms. One is cross-entropy with the hard label. The other is KL divergence between the teacher's softened distribution and the student's. A weight alpha balances them, and the KL term is scaled by T squared so its gradients stay in range.

## 62: How do you load a Transformers.js model with the q4 dtype on WebGPU and then fall back?

Try WebGPU first and fall back to WASM if the browser cannot provide a WebGPU adapter. Keep the dtype as an option so you can change it per device.

```js
import { pipeline } from "@huggingface/transformers";

async function loadGenerator(modelId) {
  const hasWebGPU = typeof navigator !== "undefined" && "gpu" in navigator;
  try {
    return await pipeline("text-generation", modelId, {
      dtype: "q4",
      device: hasWebGPU ? "webgpu" : "wasm",
    });
  } catch (err) {
    console.warn("WebGPU load failed, retrying on WASM", err);
    return pipeline("text-generation", modelId, {
      dtype: "q4",
      device: "wasm",
    });
  }
}
```

## 63: What is the difference between the q4 and q4f16 dtypes in Transformers.js?

Both load 4-bit weight files. The q4f16 variant keeps some operations in FP16, which can give better output quality with similar speed on GPUs that support FP16. Check the model repo, because not every model ships every variant.

## 64: How do you set a different dtype for each part of a model in Transformers.js?

Some multimodal models accept a dtype object keyed by component name. Each component can have its own precision, for example a higher-precision vision encoder and a 4-bit decoder. The key names depend on the model, so read the model card or its config first.

```js
const model = await pipeline("image-to-text", "your-org/your-multimodal-onnx", {
  dtype: {
    embed_tokens: "fp16",
    vision_encoder: "fp16",
    decoder_model_merged: "q4",
  },
  device: "webgpu",
});
```

The component names above are examples. Replace them with the names from the model you use.

## 65: How does AWQ choose which weights to protect?

AWQ looks at activation magnitudes on calibration data. Weight channels that multiply large activations are "salient", because a rounding error there hurts more. AWQ scales those channels up before quantization, so they keep more precision, and it scales the activations down to match. The math stays the same, but the rounding error on important channels shrinks.

## 66: What is the Marlin kernel?

Marlin is a fast GPU kernel for matrix multiplication with 4-bit weights. It is used by vLLM for AWQ and GPTQ models, and it is much faster than some older default kernels. Checkpoints can be identical while the kernel choice changes throughput a lot.

## 67: How do you serve an AWQ model with vLLM?

Point vLLM at the quantized checkpoint. The quant method is read from the model config, so you usually do not need extra flags.

```sh
vllm serve your-org/your-model-AWQ --max-model-len 8192
```

## 68: What is KV cache quantization, and when does it matter?

KV cache quantization stores the attention keys and values in lower precision, usually FP8 or INT8. It matters for long contexts and large batches, where the cache can take more memory than the weights. It can reduce quality on long prompts, so test with long inputs.

## 69: Why does weight quantization speed up decoding?

Decoding a token reads almost all the weights from memory and does little math per weight. It is memory-bound, so reading 4-bit weights moves about a quarter of the bytes of FP16 weights. Faster memory reads usually mean faster tokens per second, if the kernel can unpack the weights efficiently.

## 70: How do you evaluate a quantized model before you ship it?

Run the same eval set on the original model and on each quant. Compare task scores, perplexity on held-out text, and output format checks. Also measure latency and memory on the target hardware, because a quant that is smaller can still be slower on some devices.

## 71: What is a regression set and why keep one?

A regression set is a fixed list of prompts with expected behavior, collected from real failures and key use cases. You run it on every new model or quant. It catches quality drops that averages hide, such as a broken JSON output for one customer format.

## 72: What are the trade-offs between a distilled model and a quantized model?

A distilled model costs training time and data, and it can lose capability outside the training distribution. A quantized model costs little work but keeps the original capabilities with some rounding loss. Use quantization first when you only need a smaller footprint, and distillation when you need a different size or speed profile.

## 73: In what order should you distill and quantize a model?

Usually distill first, then quantize the student. You want the final quant to be made from the trained weights, which you evaluate at the quant level you will ship. Quantizing the teacher and distilling from it is possible but rarely a good order.

## 74: Should you merge a LoRA adapter before quantizing?

Yes, most of the time. Merge the adapter into the base weights, save the merged model, then quantize it once. Quantizing the base and keeping the adapter in higher precision works too, but it adds runtime cost and more moving parts.

## 75: What does the -ngl flag do in llama.cpp?

The -ngl flag (--n-gpu-layers) sets how many transformer layers are offloaded to the GPU. Higher values use more VRAM and run faster. If you set it above the number of layers, the whole model goes to the GPU when it fits.

## 76: How does context length affect memory?

The KV cache grows with the number of tokens in the context, with the number of layers, and with the number of KV heads. A quantized model can still need many gigabytes for a long context. When memory is tight, lower the context size or quantize the KV cache.

## 77: How do you check memory needs before loading a GGUF file?

Compare the file size with the free RAM or VRAM, then add room for the KV cache at the context length you plan to use. llama.cpp prints the memory breakdown when it loads a model, which is the most reliable check. Memory mapping can make the process look smaller than it is, so check the system monitor too.

## 78: What is the difference between prefill and decode speed?

Prefill processes the prompt in parallel and is often compute-bound. Decode generates one token at a time and is often memory-bound. Quantization helps decode more than prefill in many setups, so a quant can show a big gain on output speed and a small gain on time to first token.

## 79: How do you handle chat templates when you build distillation data?

Format the prompts with the same chat template the student will use at inference. If the template differs, the student learns the wrong turn boundaries and special tokens. Apply the tokenizer's chat template instead of writing the tags by hand.

## 80: What should you check about the teacher's terms before you generate data?

Check whether the terms allow using outputs to train another model, whether there are limits on commercial use, and whether you must keep attribution. Keep a record of the terms you checked. Some providers ban this use outright, so a legal review is worth it before a launch.

## 81: How do you clean distillation data?

Remove exact and near duplicates, drop answers that are too short, too long or in the wrong language, and filter out refusals or errors from the teacher. Run a simple checker for the output format, such as valid JSON. Sample a few hundred rows by hand, since automatic filters miss subtle problems.

## 82: What is a common mistake when calibrating AWQ or GPTQ?

Using calibration data that does not look like production traffic is the most common one. For example, calibrating a chat model only on Wikipedia text can weaken its chat formatting. Use a mix that matches your real prompts, including the chat template.

## 83: Why can a small calibration set hurt quality?

With too few samples, the scales and rounding decisions fit the calibration data and not the wider distribution. Rare but important patterns, such as code blocks or long numbers, may get worse. Use enough samples to cover the main input types, and check quality on a separate set.

## 84: What is the difference between dynamic and static FP8 quantization?

Static FP8 uses scales computed ahead of time from calibration data. Dynamic FP8 computes activation scales at runtime for each batch or token group. Dynamic needs no calibration and adapts well to new inputs, while static can be a little faster because it skips the runtime scale work.

## 85: What is NVFP4?

NVFP4 is a 4-bit floating point format from NVIDIA for recent Blackwell-generation GPUs. It is used for quantized weights and activations with block scales. It needs newer hardware and software, so check the vendor support matrix before you plan around it.

## 86: How do you choose between AWQ and GPTQ on an NVIDIA GPU?

Start with AWQ, since it is widely used with vLLM and often gives good quality at 4 bits. Use GPTQ when a model only has a GPTQ checkpoint or when your serving stack already uses it. Test both on your task, because the result depends on the model, the kernel and the calibration data.

## 87: What is mixed-precision quantization?

Mixed-precision quantization uses different bit widths for different layers or tensors. Sensitive parts, such as the first and last layers or the embedding, keep higher precision, while the large middle layers get 4 bits. It gives a better size and quality balance than one bit width for the whole model.

## 88: Why keep the first and last layers at higher precision?

The first layers handle raw token embeddings, and the last layers feed the output logits. Errors there affect every token and can shift the probabilities a lot. Many quant recipes keep these tensors at 6 or 8 bits to protect quality.

## 89: How is pruning different from quantization?

Pruning removes weights or whole structures, so the number of parameters goes down. Quantization keeps every weight but stores each one with fewer bits. Pruning changes the architecture, and quantization does not. Both can be combined to reduce size further.

## 90: How do you measure tokens per second in a Node.js app?

Use performance.now() around the generation call and count the output tokens. Run a warm-up call first, so model loading does not affect the numbers. Report the median over several runs.

```js
import { performance } from "node:perf_hooks";

async function measureTokensPerSecond(generate, prompt, runs = 5) {
  await generate(prompt); // warm-up
  const rates = [];
  for (let i = 0; i < runs; i++) {
    const start = performance.now();
    const outputTokens = await generate(prompt); // returns the number of new tokens
    const seconds = (performance.now() - start) / 1000;
    rates.push(outputTokens / seconds);
  }
  rates.sort((a, b) => a - b);
  return rates[Math.floor(rates.length / 2)];
}
```

## 91: What is bitsandbytes used for?

bitsandbytes is a Python library that provides 8-bit and 4-bit (NF4) weight formats for PyTorch. It is the usual way to run QLoRA training and load 4-bit models with Hugging Face Transformers in Python. It is not a JavaScript tool, so Transformers.js uses ONNX dtypes instead.

## 92: Why must the student and teacher share a tokenizer for logit distillation?

Logit distillation compares probabilities for the same token IDs at each position. If the vocabularies differ, the two distributions cannot be lined up. Teams that need different tokenizers use sequence-level distillation or map the outputs through text.

## 93: How much smaller is a typical student model?

There is no fixed rule. Students are often several times smaller than the teacher, such as a 1B model trained from a 70B teacher. The right size depends on the latency and memory budget, and on how narrow the task is.

## 94: What does the metadata in a GGUF file contain?

The metadata includes the architecture name, context length, embedding size, number of layers, tokenizer details and the chat template. llama.cpp reads it on load to build the model graph. Wrong metadata is a common reason a converted model gives poor output.

## 95: What is the difference between quantizing weights and quantizing the KV cache?

Weight quantization changes how the fixed model parameters are stored. KV cache quantization changes the per-request memory that grows with each token. They solve different problems, and you can use one without the other.

## 96: What are activation outliers, and why do they matter?

Activation outliers are a few channels with values much larger than the rest. A single scale for the whole tensor would then waste most of the integer range. Methods such as SmoothQuant move this difficulty from activations to weights so both can be quantized to 8 bits.

## 97: What is SmoothQuant?

SmoothQuant is a PTQ method for 8-bit weight and activation quantization. It divides each activation channel by a factor and multiplies the matching weight channel by the same factor. The product stays the same, but the activations become easier to quantize.

## 98: How do you test whether a quantized model still follows a JSON output format?

Build a set of prompts that need a JSON answer and parse each output with JSON.parse. Count failures and compare the rate with the original model. Check failures by hand, because a near-valid JSON can still break a downstream parser.

## 99: What is the difference between a canary release and a full rollout for a quantized model?

A canary sends a small share of traffic to the new quant and compares quality and latency with the current model. A full rollout switches all traffic at once. Use a canary for quantized models, because offline evals can miss problems that real users find.

## 100: How would you explain quantization to a product manager?

Quantization makes a model smaller and cheaper to run by storing its numbers with fewer bits. It usually costs a little quality, and the amount depends on the task. We measure that loss on our own tests before we ship, and we pick the smallest version that still meets our quality bar.

# Advanced Questions (101-150)

## 101: How do you combine the hard-label and soft-label losses in distillation?

Use a weighted sum of two terms. The hard term is cross-entropy against the true token. The soft term is KL divergence between the teacher and student distributions at temperature T, scaled by T squared.

```js
function softmax(logits, T = 1) {
  const scaled = logits.map((x) => x / T);
  const max = Math.max(...scaled);
  const exps = scaled.map((x) => Math.exp(x - max));
  const sum = exps.reduce((a, b) => a + b, 0);
  return exps.map((x) => x / sum);
}

function distillLoss(
  studentLogits,
  teacherLogits,
  trueIndex,
  { T = 2, alpha = 0.5 } = {},
) {
  const pTeacher = softmax(teacherLogits, T);
  const pStudentT = softmax(studentLogits, T);
  let kl = 0;
  for (let i = 0; i < pTeacher.length; i++) {
    kl += pTeacher[i] * Math.log(pTeacher[i] / pStudentT[i]);
  }
  const pStudent = softmax(studentLogits, 1);
  const hard = -Math.log(pStudent[trueIndex]);
  return alpha * hard + (1 - alpha) * T * T * kl;
}
```

In training, the same math runs on tensors in a framework, not on plain arrays.

## 102: How does temperature change the soft targets?

Dividing the logits by a higher T flattens the softmax, so the teacher's second and third choices get more probability mass. The student then learns the teacher's ranking of wrong answers. At very high T, the distribution becomes almost uniform and the signal gets weak, so T is tuned on a validation set.

## 103: Why does logit distillation need the same vocabulary?

The loss compares two probability vectors position by position, and each index must mean the same token in both. A different tokenizer makes the indices point to different tokens. Teams that must change tokenizers use sequence-level data or project both outputs onto a shared representation, which is harder to get right.

## 104: What is on-policy distillation?

On-policy distillation trains the student on sequences that the student generated itself, and the teacher scores or corrects those sequences. Off-policy distillation trains on text written by the teacher or a fixed data set. On-policy data matches the student's own errors and helps reduce the gap between training and inference.

## 105: What is exposure bias in sequence distillation?

During training with teacher text, the student always sees correct previous tokens. At inference, it sees its own outputs, which may drift. Small errors can compound over a long answer. On-policy methods and mixing student outputs into training reduce this effect.

## 106: How do you build a teacher-calling pipeline that survives rate limits and errors?

Use bounded concurrency, retry only on transient errors (429 and 5xx), back off exponentially, and write results as you go so a crash does not lose work. Make each row idempotent with an ID, so a rerun skips finished rows.

```js
import { readFile, appendFile } from "node:fs/promises";

const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

async function askTeacher(prompt, { retries = 4 } = {}) {
  for (let attempt = 0; ; attempt++) {
    const res = await fetch(process.env.TEACHER_URL, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Authorization: `Bearer ${process.env.TEACHER_KEY}`,
      },
      body: JSON.stringify({
        model: process.env.TEACHER_MODEL,
        messages: [{ role: "user", content: prompt }],
      }),
    });
    if (res.ok) {
      const data = await res.json();
      return data.choices[0].message.content;
    }
    const transient = res.status === 429 || res.status >= 500;
    if (!transient || attempt >= retries) {
      throw new Error(`Teacher call failed with status ${res.status}`);
    }
    await sleep(2 ** attempt * 1000);
  }
}

async function run(promptFile, outFile, concurrency = 4) {
  const prompts = (await readFile(promptFile, "utf8"))
    .split("\n")
    .filter(Boolean);
  const queue = [...prompts];
  const worker = async () => {
    while (queue.length) {
      const prompt = queue.shift();
      const completion = await askTeacher(prompt);
      await appendFile(outFile, JSON.stringify({ prompt, completion }) + "\n");
    }
  };
  await Promise.all(Array.from({ length: concurrency }, worker));
}
```

For a real run, skip prompts already present in `outFile` before you start, so reruns do not pay twice.

## 107: How would you detect that a student copied the teacher's style without learning the skill?

Build a held-out test with answers that have a checkable result, such as code that must pass unit tests or math with a known answer. Compare student and teacher on that test, not on style or length. A student that sounds right but fails the checks has learned the surface only.

## 108: How does GPTQ use second-order information?

GPTQ approximates the Hessian of the layer's error with respect to the weights, using calibration inputs. After it rounds one weight, it updates the remaining weights to cancel the error in the output. This keeps the layer output close to the original even at 4 bits.

## 109: What is AWQ's activation-aware scaling?

AWQ chooses per-channel scale factors from activation statistics. It multiplies salient weight channels by a scale greater than one and divides the matching activations, so the rounding error on those channels is small relative to their values. It searches for the scale per layer using a small grid, which keeps the method fast.

## 110: Why does an importance matrix help low-bit I-quants?

At 2 or 3 bits, the rounding error on the most important weights dominates the output error. The importance matrix weights the rounding decisions toward those weights, so the codebook fits what the model actually uses. Without it, quality drops more at these bit widths.

## 111: How do you quantize a model with large weight or activation outliers?

Use a method that handles outliers, such as per-group scales, mixed precision for sensitive layers, or a rotation that spreads outliers across channels (for example Hadamard rotations used in some recent methods). Check the per-layer error to find which tensors need more bits before you pick the recipe.

## 112: How do K-quants use super-blocks and scales?

A K-quant splits a tensor into super-blocks, each holding several smaller blocks. The super-block has one high-precision scale, and each small block stores a lower-precision scale relative to that value. This two-level layout cuts the metadata cost while keeping per-block accuracy.

## 113: Why does weight quantization help even when the math is still in FP16?

Decoding is memory-bound. Each token reads the whole weight set from memory, so fewer bytes per weight means less time waiting on memory. The arithmetic can still run in FP16 after the weights are unpacked, and the kernel only needs to be fast at the unpack step.

## 114: When does activation quantization pay off, compared with weight-only?

Activation quantization pays off when the matrix multiply is compute-bound, such as large batches or prefill. Then INT8 or FP8 tensor cores run faster than FP16 ones. For single-user decoding, weight-only 4-bit is often just as fast and simpler to get right.

## 115: Why are there two FP8 formats, E4M3 and E5M2?

E4M3 has more mantissa bits and a smaller range, so it is used for weights and activations in the forward pass. E5M2 has more exponent bits and a wider range, which suits gradients that vary more in size. Inference mostly uses E4M3.

## 116: What are the risks of FP4 compared with FP8?

FP4 has only 16 values per number, so it depends heavily on block scales and calibration. Errors are larger, and a bad scale on one block can hurt a whole output. FP8 has more headroom and is more forgiving. Teams should measure FP4 on their own tasks before adopting it.

## 117: How do you quantize a Mixture of Experts model?

Quantize the expert weights with the same methods as dense layers, but calibrate each expert, since rarely used experts see few calibration tokens. Keep the router (the gating layer) at higher precision, because a small change in router scores can send tokens to different experts and change the output.

## 118: What is the quality cost of KV cache quantization on long context?

Long contexts put many keys and values through the cache, so a small per-value error can add up in attention. Quality loss often shows up on retrieval-style tasks, such as finding one fact deep in a long document. Test with long inputs at the context lengths you plan to serve.

## 119: How do you analyze tail latency for a quantized model under batching?

Measure p50, p95 and p99 latency at a fixed request rate with realistic prompt and output lengths. Quantization can change the batch size that fits in memory, which changes queueing. Compare the quant and the original at the same load, not at a single request.

## 120: How would you design browser inference with a server fallback for a distilled and quantized model?

Ship the small quantized model to the browser and load it with Transformers.js and WebGPU or WASM. Detect the device and memory first, then route hard or long requests to a server copy of a larger model. Log which path each request used, so you can see the quality and latency for both.

## 121: How do you calibrate a long-context model?

Include calibration samples at the lengths you serve, since activation ranges change with position. Short calibration text can miss the attention patterns seen far into a long prompt. Check the perplexity at the longest context, not only at a short one.

## 122: How do you debug a quantized model that outputs garbage?

Check the basics first: the chat template, the tokenizer and special tokens, and the context size. Then compare the original and quantized outputs on the same prompt at temperature 0. Dump per-layer activations and find the first layer where they diverge. Also check for overflow in FP16 and for a wrong scale or dtype in the converted file.

## 123: How do you run a quality canary in CI for a new quant?

Keep a small eval set with pass/fail checks, and a script that runs the model and writes a score file. Set a threshold based on the current production quant, and fail the build if the new quant drops below it. Store the score file next to the artifact, so you can compare builds later.

```js
import { readFile } from "node:fs/promises";

const results = JSON.parse(await readFile("eval-results.json", "utf8"));
const baseline = Number(process.env.BASELINE_SCORE ?? "0.82");
const score = results.passed / results.total;

console.log(`score=${score.toFixed(3)} baseline=${baseline}`);
if (score < baseline - 0.02) {
  console.error("Quality dropped more than 2 points. Blocking this quant.");
  process.exit(1);
}
```

## 124: How do you estimate the cost of a distillation project?

Add the teacher calls (number of prompts times tokens times price), the student training compute (tokens seen times the cost per token of the student), and the evaluation runs. Include reruns for failed filters and the time for human review of samples. The data generation is often the largest line item.

## 125: What is data-free distillation?

Data-free distillation trains the student without the original training data, using synthetic inputs or inputs generated from the teacher itself. It is used when data is private or unavailable. The synthetic inputs must cover the teacher's behavior well, or the student learns only a narrow slice.

## 126: How do you keep a student from learning the teacher's mistakes?

Filter the teacher's outputs with a checker or a stronger verifier, and drop answers that fail. Use a human-labeled set for part of the training, and compare the student against ground truth, not just the teacher. Accept that the student will inherit some errors, and measure how many.

## 127: What is feature-based distillation, and what are its limits?

Feature-based distillation matches intermediate hidden states of the teacher and student, not only the final output. It can transfer more structure. It needs the two models to have compatible hidden sizes, or a learned projection, and it is harder to set up across different architectures.

## 128: What is depth pruning as a distillation strategy?

Depth pruning removes whole layers from the teacher to make a smaller student, then trains the reduced model to recover quality. Choosing which layers to drop matters, because some layers carry more of the model's behavior. It is simpler to serve than an unstructured sparse model.

## 129: How do you check whether a quantized model is still well calibrated?

Compare predicted confidence with actual accuracy, for example with expected calibration error on a multiple-choice eval. Quantization can make a model more or less confident than before. If your app uses confidence scores for routing or refusals, this check matters more than raw accuracy.

## 130: Why does quantization error grow through the layers?

Each layer's output becomes the next layer's input, so a small error in one layer shifts the inputs to the next. The errors compound, especially in deep models and in attention. Calibration that uses the real layer inputs, rather than the original ones, helps reduce this drift.

## 131: How do you choose between PTQ and QAT for a launch with a limited budget?

Start with PTQ, since it takes hours and needs no training run. Measure the quality at the bit width you need. Use QAT only if PTQ misses the quality bar and you have the compute and training data to run it. This keeps the first launch cheap and leaves room for a later improvement.

## 132: What does QLoRA do with optimizer memory?

QLoRA trains only the LoRA adapters, so optimizer state is small. It can also use paged optimizers that move state between GPU and CPU memory when the GPU runs short. The base model stays in 4-bit, so the training cost is mostly the forward and backward passes.

## 133: How does QLoRA combine NF4, double quantization and LoRA?

The base weights are stored in NF4. Double quantization also quantizes the per-block scale constants, which saves a little more memory. The forward pass dequantizes the base weights to BF16 on the fly, and the LoRA adapters, which are kept in BF16, add their small update on top.

## 134: How do you swap LoRA adapters on one quantized base model?

Keep the base weights loaded once and load the adapter weights per task. Each request uses the adapter it needs, or you merge one adapter at a time if the server supports it. This saves memory compared with loading a full model for each task.

## 135: How would you load a 4-bit model in the browser with range requests and caching?

Split the model file into chunks, serve them with HTTP range support, and cache the chunks with the Cache API. The browser fetches only the bytes it needs and reuses cached chunks on the next visit. Verify each chunk with a hash, so a corrupt cache entry is caught before loading.

```js
const CACHE = "model-chunks-v1";

async function getChunk(url, start, end) {
  const cache = await caches.open(CACHE);
  const hit = await cache.match(url + `#${start}-${end}`);
  if (hit) return hit.arrayBuffer();

  const res = await fetch(url, { headers: { Range: `bytes=${start}-${end}` } });
  if (res.status !== 206)
    throw new Error(`Range request failed: ${res.status}`);
  await cache.put(url + `#${start}-${end}`, res.clone());
  return res.arrayBuffer();
}
```

Note that a cache key with a fragment may be ignored by some browsers, so use a dedicated URL path per chunk in production.

## 136: What license checks apply to a distilled student model?

Check the license of the base model, the teacher's terms, and the license of any data used. A student trained on outputs of a model may be bound by that model's terms. Record the checks and the decision, and have the legal owner sign off before shipping a public model.

## 137: How does memory mapping help GGUF loading?

Memory mapping lets the OS load weight pages on demand, so startup is fast and unused pages are not read. The process memory can look small because the pages are shared with the file cache. Under memory pressure, the OS can evict those pages and reload them from disk, which can make the first tokens slow.

## 138: How would you pick a quant level from a memory budget and a quality target?

Make a list of candidate quants with their file size and measured quality. Drop any that exceed the memory budget after adding the KV cache, then pick the highest-quality one that meets the speed target. Keep the rule in code, so the choice is repeatable.

```js
function pickQuant(candidates, memoryBudgetGB, minScore) {
  const fits = candidates.filter(
    (c) => c.fileGB + c.kvCacheGB <= memoryBudgetGB && c.score >= minScore,
  );
  if (fits.length === 0) return null;
  return fits.sort((a, b) => b.score - a.score || a.fileGB - b.fileGB)[0];
}

const quant = pickQuant(
  [
    { name: "Q4_K_M", fileGB: 4.6, kvCacheGB: 1.0, score: 0.78 },
    { name: "Q5_K_M", fileGB: 5.5, kvCacheGB: 1.0, score: 0.8 },
    { name: "Q8_0", fileGB: 8.1, kvCacheGB: 1.0, score: 0.81 },
  ],
  8,
  0.79,
);
console.log(quant?.name); // Q5_K_M
```

The sizes and scores are example numbers. Replace them with your measurements.

## 139: How does a distilled draft model help speculative decoding?

A small draft model proposes several tokens, and the large target model checks them in one forward pass. Accepted tokens are free, and rejected ones are regenerated by the target. A distilled draft that matches the target's behavior has a high acceptance rate, which speeds up decoding.

## 140: How can distillation or quantization hurt safety behavior?

Safety tuning is often a thin layer on the model, and the student or quant may not reproduce it. Refusals can weaken, and the model may follow harmful instructions more often. Add safety prompts to the regression set and test refusals on every new student or quant.

## 141: How does Hessian-based quantization differ from simple rounding?

Simple rounding picks the nearest integer for each weight and ignores the rest of the layer. Hessian-based methods such as GPTQ choose roundings that keep the layer output close to the original, using calibration data. They cost more time to run but give better quality at 4 bits.

## 142: How do you find which layer breaks after quantization?

Run the original and quantized models on the same inputs and record the output of each layer. Compute the error per layer, such as mean squared error or cosine similarity. The first layer where the error jumps is the suspect. Then try a higher bit width or a different scale for that layer only.

## 143: How do you handle special tokens and chat formatting in distillation data?

Use the tokenizer's chat template to build each example, including system, user and assistant turns. Make sure the end-of-turn token is part of the labels, so the student learns when to stop. Check a few examples by decoding the token IDs back to text.

## 144: How do scales and zero points add to the size of a block-quantized tensor?

Each block stores its quantized values plus one or two scale values, and maybe a minimum or zero point. For a block of 32 values at 4 bits, the values take 16 bytes, and a 16-bit scale adds 2 bytes. The overhead is small, but it is why "4-bit" files are often 4.5 to 5 bits per weight.

## 145: A quantized model passes the public benchmarks but fails on a customer's domain. What do you do?

Collect failing examples from the customer and add them to the regression set. Check whether the calibration data covered that domain, and recalibrate with domain samples if it did not. If the failure is a capability gap, use a higher bit width for the affected layers or a short domain fine-tune before the quant.

## 146: How would you ship a 7 billion parameter model to a laptop with 8 GB of RAM?

Choose a 4-bit GGUF or similar quant, keep the context short, and reserve memory for the OS and the app. Test the load on the least powerful target machine, and measure peak memory and time to first token. If it does not fit, consider a smaller distilled model, since it may be a better product than a tight quant.

## 147: How do you update a distillation pipeline when the teacher's price or model version changes?

Pin the teacher version in config, so the dataset is reproducible. When the version changes, regenerate a sample, compare it with the old outputs and rerun the eval before you rebuild the full set. Record the version in each dataset file's metadata.

## 148: How do you version and roll back quantized model artifacts?

Store each artifact with a content hash, the source model version, the quant name, the calibration set ID and the eval scores. Point production at a version through config, not by overwriting a file. Rollback is then a config change, and you can see which quant produced a given bad output.

## 149: Why is native low-precision training different from post-training quantization?

With native low-precision training (such as FP8 or FP4 training), the model learns the rounding from the start, so the weights fit the low-precision grid. PTQ adapts an already trained model after the fact. Native training costs more to run, but it can give better quality at the same bit width.

## 150: How would you design a full pipeline from teacher to shipped quant, including monitoring?

Pin the teacher and the data sources, generate and filter the distillation set, and train the student. Evaluate the student against the teacher and ground truth, then quantize from the trained student and run the regression and safety sets. Ship the quant behind a canary. In production, monitor quality samples, latency, memory, refusal rate and format errors, and roll back by config when a metric drops.
