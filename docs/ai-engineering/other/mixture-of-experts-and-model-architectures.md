# Mixture of Experts and Model Architectures Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers on Mixture of Experts (MoE) and other model architectures: 50 easy, 50 moderate and 50 advanced. Model facts (expert counts, total and active parameters) come from public model cards and papers for Mixtral, DeepSeek-V3, Qwen3, gpt-oss, Llama 4 and Jamba, and are noted where they vary by source. The sibling file on transformer basics covers attention, positional encoding and layer norm, so this file focuses on what changes in the architecture.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a Mixture of Experts layer?](#1-what-is-a-mixture-of-experts-layer)
- [2: What is the difference between a dense model and a sparse model?](#2-what-is-the-difference-between-a-dense-model-and-a-sparse-model)
- [3: What is an expert in an MoE model?](#3-what-is-an-expert-in-an-moe-model)
- [4: What is a router in an MoE model?](#4-what-is-a-router-in-an-moe-model)
- [5: What does top-k routing mean?](#5-what-does-top-k-routing-mean)
- [6: Why does an MoE model have more total parameters than active parameters?](#6-why-does-an-moe-model-have-more-total-parameters-than-active-parameters)
- [7: What are active parameters per token?](#7-what-are-active-parameters-per-token)
- [8: How does compute scale with parameters in a dense model?](#8-how-does-compute-scale-with-parameters-in-a-dense-model)
- [9: What are the three main transformer layouts?](#9-what-are-the-three-main-transformer-layouts)
- [10: Why are most chat LLMs decoder-only today?](#10-why-are-most-chat-llms-decoder-only-today)
- [11: What is a state space model?](#11-what-is-a-state-space-model)
- [12: What is Mamba?](#12-what-is-mamba)
- [13: What does it mean that a model is a hybrid architecture?](#13-what-does-it-mean-that-a-model-is-a-hybrid-architecture)
- [14: What is a diffusion language model?](#14-what-is-a-diffusion-language-model)
- [15: What is a multimodal model?](#15-what-is-a-multimodal-model)
- [16: What is a vision encoder and a projector in a vision-language model?](#16-what-is-a-vision-encoder-and-a-projector-in-a-vision-language-model)
- [17: Why does the context window matter for architecture choices?](#17-why-does-the-context-window-matter-for-architecture-choices)
- [18: What is the KV cache?](#18-what-is-the-kv-cache)
- [19: What is sliding window attention?](#19-what-is-sliding-window-attention)
- [20: What is the main cost of full attention as sequence length grows?](#20-what-is-the-main-cost-of-full-attention-as-sequence-length-grows)
- [21: What is Mixtral 8x7B?](#21-what-is-mixtral-8x7b)
- [22: How many experts does Mixtral use per token?](#22-how-many-experts-does-mixtral-use-per-token)
- [23: What is a shared expert?](#23-what-is-a-shared-expert)
- [24: What are the main numbers for DeepSeek-V3?](#24-what-are-the-main-numbers-for-deepseek-v3)
- [25: What is the expert setup of Qwen3-235B-A22B?](#25-what-is-the-expert-setup-of-qwen3-235b-a22b)
- [26: What is gpt-oss?](#26-what-is-gpt-oss)
- [27: What does the A22B part of a model name mean?](#27-what-does-the-a22b-part-of-a-model-name-mean)
- [28: Can an MoE model be cheaper to run than a dense model of the same total size?](#28-can-an-moe-model-be-cheaper-to-run-than-a-dense-model-of-the-same-total-size)
- [29: What is top-1 routing?](#29-what-is-top-1-routing)
- [30: What is the router weight used for?](#30-what-is-the-router-weight-used-for)
- [31: What is expert capacity?](#31-what-is-expert-capacity)
- [32: What is token dropping in MoE?](#32-what-is-token-dropping-in-moe)
- [33: What is a load balancing loss?](#33-what-is-a-load-balancing-loss)
- [34: What is routing collapse?](#34-what-is-routing-collapse)
- [35: What is the memory cost of an MoE model at inference?](#35-what-is-the-memory-cost-of-an-moe-model-at-inference)
- [36: Why do all experts need to be in memory even if only some run?](#36-why-do-all-experts-need-to-be-in-memory-even-if-only-some-run)
- [37: What is an encoder-decoder model?](#37-what-is-an-encoder-decoder-model)
- [38: What is cross-attention?](#38-what-is-cross-attention)
- [39: What is causal masking?](#39-what-is-causal-masking)
- [40: What is a masked language model?](#40-what-is-a-masked-language-model)
- [41: How does a state space model differ from a transformer at inference?](#41-how-does-a-state-space-model-differ-from-a-transformer-at-inference)
- [42: Why are recurrent networks hard to train in parallel?](#42-why-are-recurrent-networks-hard-to-train-in-parallel)
- [43: What is autoregressive generation?](#43-what-is-autoregressive-generation)
- [44: How does diffusion text generation differ from autoregressive generation?](#44-how-does-diffusion-text-generation-differ-from-autoregressive-generation)
- [45: What is a vision-language model?](#45-what-is-a-vision-language-model)
- [46: What is early fusion versus late fusion in multimodal models?](#46-what-is-early-fusion-versus-late-fusion-in-multimodal-models)
- [47: What is multi-query attention?](#47-what-is-multi-query-attention)
- [48: What is grouped-query attention?](#48-what-is-grouped-query-attention)
- [49: What is the quick benefit of sparsity?](#49-what-is-the-quick-benefit-of-sparsity)
- [50: How does MoE sparsity relate to attention sparsity?](#50-how-does-moe-sparsity-relate-to-attention-sparsity)

### Moderate Questions (51-100)

- [51: How does the number of active experts trade off quality and compute?](#51-how-does-the-number-of-active-experts-trade-off-quality-and-compute)
- [52: Why do many MoE models apply softmax only over the selected experts?](#52-why-do-many-moe-models-apply-softmax-only-over-the-selected-experts)
- [53: What is noisy top-k gating?](#53-what-is-noisy-top-k-gating)
- [54: What is expert choice routing?](#54-what-is-expert-choice-routing)
- [55: What is hash routing?](#55-what-is-hash-routing)
- [56: How does DeepSeek-V3 balance load without an auxiliary loss?](#56-how-does-deepseek-v3-balance-load-without-an-auxiliary-loss)
- [57: What is router z-loss?](#57-what-is-router-z-loss)
- [58: What is the capacity factor and how do you choose it?](#58-what-is-the-capacity-factor-and-how-do-you-choose-it)
- [59: What is expert parallelism?](#59-what-is-expert-parallelism)
- [60: Why does expert parallelism need all-to-all communication?](#60-why-does-expert-parallelism-need-all-to-all-communication)
- [61: How does expert parallelism differ from tensor and data parallelism?](#61-how-does-expert-parallelism-differ-from-tensor-and-data-parallelism)
- [62: What is upcycling a dense model into an MoE?](#62-what-is-upcycling-a-dense-model-into-an-moe)
- [63: What is fine-grained expert segmentation?](#63-what-is-fine-grained-expert-segmentation)
- [64: Why can MoE models be slow at small batch sizes during inference?](#64-why-can-moe-models-be-slow-at-small-batch-sizes-during-inference)
- [65: What should you watch for when fine-tuning an MoE model?](#65-what-should-you-watch-for-when-fine-tuning-an-moe-model)
- [66: How do serving frameworks run many experts efficiently?](#66-how-do-serving-frameworks-run-many-experts-efficiently)
- [67: Why do some models use MoE only in every other layer?](#67-why-do-some-models-use-moe-only-in-every-other-layer)
- [68: How does Llama 4 combine a shared expert with routed experts?](#68-how-does-llama-4-combine-a-shared-expert-with-routed-experts)
- [69: What is attention sink, and why does gpt-oss use it?](#69-what-is-attention-sink-and-why-does-gpt-oss-use-it)
- [70: What is multi-token prediction in DeepSeek-V3?](#70-what-is-multi-token-prediction-in-deepseek-v3)
- [71: What is multi-head latent attention?](#71-what-is-multi-head-latent-attention)
- [72: How does MLA compare with grouped-query attention for the KV cache?](#72-how-does-mla-compare-with-grouped-query-attention-for-the-kv-cache)
- [73: How do models extend RoPE for longer context?](#73-how-do-models-extend-rope-for-longer-context)
- [74: What is the structure of Jamba?](#74-what-is-the-structure-of-jamba)
- [75: What is Mamba-2?](#75-what-is-mamba-2)
- [76: What is the difference between a time-invariant and a selective state space model?](#76-what-is-the-difference-between-a-time-invariant-and-a-selective-state-space-model)
- [77: Why do hybrid models add attention to an SSM?](#77-why-do-hybrid-models-add-attention-to-an-ssm)
- [78: How much smaller is the KV cache in Jamba?](#78-how-much-smaller-is-the-kv-cache-in-jamba)
- [79: What are RWKV and RetNet?](#79-what-are-rwkv-and-retnet)
- [80: What is the trade-off of linear attention?](#80-what-is-the-trade-off-of-linear-attention)
- [81: Why are encoder-decoder models still used for speech and translation?](#81-why-are-encoder-decoder-models-still-used-for-speech-and-translation)
- [82: Why are encoder-decoder models less common for general chat LLMs?](#82-why-are-encoder-decoder-models-less-common-for-general-chat-llms)
- [83: What is a prefix language model?](#83-what-is-a-prefix-language-model)
- [84: What is a practical advantage of diffusion language models?](#84-what-is-a-practical-advantage-of-diffusion-language-models)
- [85: How is a masked diffusion language model trained?](#85-how-is-a-masked-diffusion-language-model-trained)
- [86: How does KV caching work with diffusion language models?](#86-how-does-kv-caching-work-with-diffusion-language-models)
- [87: What is a token budget for images in a vision-language model?](#87-what-is-a-token-budget-for-images-in-a-vision-language-model)
- [88: What is dynamic resolution in vision-language models?](#88-what-is-dynamic-resolution-in-vision-language-models)
- [89: What is Flamingo's approach to images?](#89-what-is-flamingos-approach-to-images)
- [90: How are audio tokens added to a language model?](#90-how-are-audio-tokens-added-to-a-language-model)
- [91: What is the difference between adapter-based and native multimodal training?](#91-what-is-the-difference-between-adapter-based-and-native-multimodal-training)
- [92: How does MoE routing affect expert specialization?](#92-how-does-moe-routing-affect-expert-specialization)
- [93: Should MoE routing be decided per token or per sequence?](#93-should-moe-routing-be-decided-per-token-or-per-sequence)
- [94: What is ring attention?](#94-what-is-ring-attention)
- [95: What is FlashAttention's role in architecture design?](#95-what-is-flashattentions-role-in-architecture-design)
- [96: What are sparse attention patterns in Longformer and BigBird?](#96-what-are-sparse-attention-patterns-in-longformer-and-bigbird)
- [97: What are attention sinks in streaming inference?](#97-what-are-attention-sinks-in-streaming-inference)
- [98: How do global and local attention layers mix in long-context models?](#98-how-do-global-and-local-attention-layers-mix-in-long-context-models)
- [99: What is a hybrid long-context design in practice?](#99-what-is-a-hybrid-long-context-design-in-practice)
- [100: How do you choose between a dense model and an MoE model for a product?](#100-how-do-you-choose-between-a-dense-model-and-an-moe-model-for-a-product)

### Advanced Questions (101-150)

- [101: How do you estimate compute per token for an MoE model?](#101-how-do-you-estimate-compute-per-token-for-an-moe-model)
- [102: How do you estimate memory for serving an MoE model?](#102-how-do-you-estimate-memory-for-serving-an-moe-model)
- [103: What limits throughput in expert-parallel serving?](#103-what-limits-throughput-in-expert-parallel-serving)
- [104: How does load imbalance cause stragglers in expert-parallel training?](#104-how-does-load-imbalance-cause-stragglers-in-expert-parallel-training)
- [105: What is the DeepSeekMoE idea of isolating shared experts?](#105-what-is-the-deepseekmoe-idea-of-isolating-shared-experts)
- [106: What makes MoE training less stable than dense training?](#106-what-makes-moe-training-less-stable-than-dense-training)
- [107: How do you measure whether an MoE router is healthy?](#107-how-do-you-measure-whether-an-moe-router-is-healthy)
- [108: How would you design expert offloading for a memory-limited server?](#108-how-would-you-design-expert-offloading-for-a-memory-limited-server)
- [109: What makes quantizing MoE models harder?](#109-what-makes-quantizing-moe-models-harder)
- [110: How does speculative decoding work with MoE models?](#110-how-does-speculative-decoding-work-with-moe-models)
- [111: How does Mamba get good hardware efficiency?](#111-how-does-mamba-get-good-hardware-efficiency)
- [112: How does the ratio of attention to SSM layers affect a hybrid model?](#112-how-does-the-ratio-of-attention-to-ssm-layers-affect-a-hybrid-model)
- [113: What is the state size trade-off in state space models?](#113-what-is-the-state-size-trade-off-in-state-space-models)
- [114: Why do linear attention models struggle with exact recall?](#114-why-do-linear-attention-models-struggle-with-exact-recall)
- [115: How does ring attention scale to very long contexts?](#115-how-does-ring-attention-scale-to-very-long-contexts)
- [116: What is context parallelism compared with sequence parallelism?](#116-what-is-context-parallelism-compared-with-sequence-parallelism)
- [117: How does multi-head latent attention work in detail?](#117-how-does-multi-head-latent-attention-work-in-detail)
- [118: What is YaRN's attention temperature change?](#118-what-is-yarns-attention-temperature-change)
- [119: What are the limits of needle-in-a-haystack tests?](#119-what-are-the-limits-of-needle-in-a-haystack-tests)
- [120: What trade-offs come with a one million token context?](#120-what-trade-offs-come-with-a-one-million-token-context)
- [121: Why is KV cache reuse harder for diffusion language models?](#121-why-is-kv-cache-reuse-harder-for-diffusion-language-models)
- [122: What is the training objective of a masked diffusion language model?](#122-what-is-the-training-objective-of-a-masked-diffusion-language-model)
- [123: How do you trade quality and speed in diffusion decoding?](#123-how-do-you-trade-quality-and-speed-in-diffusion-decoding)
- [124: How do you balance modalities during multimodal pretraining?](#124-how-do-you-balance-modalities-during-multimodal-pretraining)
- [125: How do you choose a projector for a vision-language model?](#125-how-do-you-choose-a-projector-for-a-vision-language-model)
- [126: How are video tokens reduced in multimodal models?](#126-how-are-video-tokens-reduced-in-multimodal-models)
- [127: How does cross-attention cache work in encoder-decoder models?](#127-how-does-cross-attention-cache-work-in-encoder-decoder-models)
- [128: Scenario: how would you serve an MoE model on eight GPUs under a latency target?](#128-scenario-how-would-you-serve-an-moe-model-on-eight-gpus-under-a-latency-target)
- [129: Scenario: which architecture would you pick for long-document summarization?](#129-scenario-which-architecture-would-you-pick-for-long-document-summarization)
- [130: Scenario: one expert gets 40 percent of the tokens in a layer. What do you do?](#130-scenario-one-expert-gets-40-percent-of-the-tokens-in-a-layer-what-do-you-do)
- [131: Scenario: Mamba or attention for genomics-scale sequences?](#131-scenario-mamba-or-attention-for-genomics-scale-sequences)
- [132: Scenario: an MoE model overfits during fine-tuning. What can you change?](#132-scenario-an-moe-model-overfits-during-fine-tuning-what-can-you-change)
- [133: Scenario: how would you run MoE training in FP8?](#133-scenario-how-would-you-run-moe-training-in-fp8)
- [134: How would you design routing that accounts for expert latency?](#134-how-would-you-design-routing-that-accounts-for-expert-latency)
- [135: How would you replicate hot experts?](#135-how-would-you-replicate-hot-experts)
- [136: How do you compare two architectures fairly?](#136-how-do-you-compare-two-architectures-fairly)
- [137: How do you simulate routing and capacity drops in JavaScript?](#137-how-do-you-simulate-routing-and-capacity-drops-in-javascript)
- [138: How do you compute active parameters from a model config in JavaScript?](#138-how-do-you-compute-active-parameters-from-a-model-config-in-javascript)
- [139: How does the Switch Transformer load loss differ from the GShard random routing approach?](#139-how-does-the-switch-transformer-load-loss-differ-from-the-gshard-random-routing-approach)
- [140: What are the risks of expert choice routing for language models?](#140-what-are-the-risks-of-expert-choice-routing-for-language-models)
- [141: How do Mixtral and DeepSeek-V3 differ in MoE design?](#141-how-do-mixtral-and-deepseek-v3-differ-in-moe-design)
- [142: What does MXFP4 storage in gpt-oss imply for serving?](#142-what-does-mxfp4-storage-in-gpt-oss-imply-for-serving)
- [143: How do Gemma-style local and global layers reduce long-context cost?](#143-how-do-gemma-style-local-and-global-layers-reduce-long-context-cost)
- [144: How does discretization work in a state space model?](#144-how-does-discretization-work-in-a-state-space-model)
- [145: Why do SSMs struggle with copy tasks, and how do hybrids help?](#145-why-do-ssms-struggle-with-copy-tasks-and-how-do-hybrids-help)
- [146: How do SSMs know token order without positional encodings?](#146-how-do-ssms-know-token-order-without-positional-encodings)
- [147: When is an MoE model a poor choice for on-device inference?](#147-when-is-an-moe-model-a-poor-choice-for-on-device-inference)
- [148: How does multi-token prediction change training and inference?](#148-how-does-multi-token-prediction-change-training-and-inference)
- [149: What should you check before trusting a hybrid architecture's long-context claims?](#149-what-should-you-check-before-trusting-a-hybrid-architectures-long-context-claims)
- [150: How do you decide on the architecture for a new LLM product?](#150-how-do-you-decide-on-the-architecture-for-a-new-llm-product)

---

# Easy Questions (1-50)

## 1: What is a Mixture of Experts layer?

A Mixture of Experts (MoE) layer replaces one large feed-forward block in a transformer with several smaller feed-forward blocks called experts. A small router network looks at each token and picks a few experts to run on it. The outputs of the chosen experts are combined using the router's weights. The rest of the model, such as attention, stays the same.

## 2: What is the difference between a dense model and a sparse model?

In a dense model, every parameter runs for every token. In a sparse model, only a subset of the parameters runs for each token. A sparse MoE model can have a very large total parameter count while the compute per token stays close to that of a much smaller dense model.

## 3: What is an expert in an MoE model?

An expert is a feed-forward network inside an MoE layer. Each expert has its own weights. In most modern LLMs, all experts have the same shape, and the router decides which ones see each token. Experts do not have to be specialists by topic, but in practice they often end up favoring certain kinds of tokens or patterns.

## 4: What is a router in an MoE model?

The router, also called the gate, is a small linear layer that takes a token's hidden state and produces one score per expert. Those scores decide which experts the token goes to. The router is trained together with the rest of the model.

## 5: What does top-k routing mean?

Top-k routing means each token is sent to the k experts with the highest router scores. Mixtral uses k = 2 out of 8 experts. Here is a small top-k gating function in JavaScript:

```javascript
// scores: array of router logits, one per expert
function topKGate(scores, k) {
  const indexed = scores.map((score, expert) => ({ expert, score }));
  indexed.sort((a, b) => b.score - a.score);
  const chosen = indexed.slice(0, k);

  // softmax over only the chosen experts, so the weights add up to 1
  const maxScore = chosen[0].score;
  const exps = chosen.map((c) => Math.exp(c.score - maxScore));
  const total = exps.reduce((a, b) => a + b, 0);

  return chosen.map((c, i) => ({ expert: c.expert, weight: exps[i] / total }));
}

console.log(topKGate([0.1, 2.3, -0.5, 1.7, 0.0, -1.2, 0.8, 0.4], 2));
// [ { expert: 1, weight: ~0.65 }, { expert: 3, weight: ~0.35 } ]
```

## 6: Why does an MoE model have more total parameters than active parameters?

Every expert holds its own weights, so the total count includes all experts, even the ones a given token never uses. The active parameter count is the number of weights that actually run for one token. For example, Qwen3-235B-A22B has 235B total parameters and about 22B active per token.

## 7: What are active parameters per token?

Active parameters per token are the weights used in one forward pass for a single token. In an MoE model this is the shared parts of the network (attention, embeddings, the router) plus the chosen experts. It is the best guide to per-token compute, while total parameters mostly drive memory use.

## 8: How does compute scale with parameters in a dense model?

In a dense model, each token goes through every weight once, so compute per token is roughly proportional to the parameter count. Training and inference cost grow in step with model size. An MoE model breaks this link: it can add experts, and so add total parameters, without adding much compute per token.

## 9: What are the three main transformer layouts?

Encoder-only models (such as BERT) read the full input and produce representations, mostly used for classification and search. Encoder-decoder models (such as T5) have an encoder that reads the input and a decoder that writes the output. Decoder-only models (such as GPT and Llama) use a single stack with causal masking to predict the next token.

## 10: Why are most chat LLMs decoder-only today?

A decoder-only model has one simple training objective, next-token prediction, that works on any text. It scales well with data and parameters and handles prompts and answers in one sequence. Chat, code and tool use all fit the same format, so the field has mostly settled on this design.

## 11: What is a state space model?

A state space model (SSM) is a sequence model that keeps a fixed-size hidden state. For each new input token, it updates the state and produces an output. Because the state has a fixed size, the cost of processing one more token does not grow with the length of the history. Recent SSMs such as Mamba add input-dependent parameters, so the model can choose what to keep in its state.

## 12: What is Mamba?

Mamba is a sequence model built on a selective state space layer. Its parameters for the state update depend on the input, so it can decide which information to keep or drop. It runs in time linear in sequence length during training, and during generation it needs only a fixed-size state instead of a growing KV cache.

## 13: What does it mean that a model is a hybrid architecture?

A hybrid model mixes different kinds of layers in one network. For example, Jamba interleaves Transformer attention layers with Mamba layers, and some of its feed-forward layers are MoE. The goal is to keep the quality of attention while cutting the memory and compute that attention needs over long sequences.

## 14: What is a diffusion language model?

A diffusion language model generates text by starting from a sequence of masked or noisy tokens and refining all positions over several steps. Instead of writing one token at a time from left to right, it predicts many tokens in parallel at each step. Examples in 2025 include LLaDA and Google's Gemini Diffusion research preview.

## 15: What is a multimodal model?

A multimodal model handles more than one kind of input or output, such as text, images, audio and video. It needs a way to turn each kind of data into tokens or vectors that the language model can process. The text part usually works like any other LLM, and the other inputs are added through encoders or tokenizers.

## 16: What is a vision encoder and a projector in a vision-language model?

The vision encoder, often a Vision Transformer (ViT), turns an image into a set of patch embeddings. A projector, often a small MLP or a cross-attention module, maps those embeddings into the same space as the language model's token embeddings. The language model then reads image tokens and text tokens in one sequence, as in LLaVA.

## 17: Why does the context window matter for architecture choices?

The context window sets how many tokens the model can attend to at once. Standard attention cost grows with the square of the sequence length, and the KV cache grows linearly with it. Long context pushes designers toward attention variants, sliding windows, latent KV compression or hybrid layers.

## 18: What is the KV cache?

The KV cache stores the key and value vectors of past tokens for each attention layer, so the model does not recompute them at every decoding step. It speeds up generation but takes memory that grows with the sequence length, the number of layers, and the number of KV heads. Many architecture changes exist to shrink it.

## 19: What is sliding window attention?

In sliding window attention, each token attends only to the most recent W tokens instead of the full history. Mistral 7B used a window of 4096 tokens. Information can still travel further through stacked layers, because each layer passes information forward by one window. The per-layer attention cost becomes linear in the sequence length.

## 20: What is the main cost of full attention as sequence length grows?

Full attention computes a score between every pair of tokens, so the compute grows with the square of the sequence length. The KV cache also grows linearly with the length. Doubling the context roughly quadruples the attention compute, which is why long-context designs focus on attention cost.

## 21: What is Mixtral 8x7B?

Mixtral 8x7B is a sparse MoE decoder-only model from Mistral AI, released in December 2023 under the Apache 2.0 license. Each MoE layer has 8 experts, and the router sends each token to 2 of them. Public figures put it at about 47B total parameters and about 13B active per token.

## 22: How many experts does Mixtral use per token?

Mixtral uses two experts per token out of eight in each MoE layer. The two chosen experts' outputs are weighted by router scores and summed. Because the choice is made separately at every layer, different tokens in the same sentence can use different experts.

## 23: What is a shared expert?

A shared expert is an expert that runs for every token, in addition to the routed experts the router picks. It handles common patterns, so the routed experts can focus on more specific ones. DeepSeek-V3 and Llama 4 both use a shared expert in their MoE layers. Qwen3-235B-A22B does not use one.

## 24: What are the main numbers for DeepSeek-V3?

DeepSeek-V3 has 671B total parameters and 37B activated for each token. It uses Mixture of Experts layers with many routed experts plus a shared expert, and it uses multi-head latent attention to shrink its KV cache. The technical report was released in December 2024.

## 25: What is the expert setup of Qwen3-235B-A22B?

Qwen3-235B-A22B has 94 layers, 128 experts in each MoE layer, and 8 experts activated per token. It has 235B total parameters and about 22B active. It is a sparse MoE with no shared expert.

## 26: What is gpt-oss?

gpt-oss is OpenAI's family of open-weight models released in August 2025. The 120B model has about 116.8B total parameters and about 5.1B active per token. It has 128 experts per MoE block with top-4 routing, and the MoE weights are stored in MXFP4 format.

## 27: What does the A22B part of a model name mean?

In names like Qwen3-235B-A22B, the first number is the total parameter count, and the A number is the active parameter count per token. So A22B means about 22 billion parameters are used for each token. The number helps you compare the model's compute cost with its total size.

## 28: Can an MoE model be cheaper to run than a dense model of the same total size?

Yes. A dense model with the same total parameter count would run all of them for every token, while the MoE model runs only the active subset. Per-token compute is closer to the active size. Memory is still set by the total size, so the MoE model is cheaper to compute but not cheaper to store.

## 29: What is top-1 routing?

Top-1 routing sends each token to exactly one expert. Switch Transformer, from Google in 2021, used top-1 routing to keep compute and communication low. Top-2 routing, as in GShard and Mixtral, gives more capacity and smoother gradients at the cost of more compute.

## 30: What is the router weight used for?

The router weight, after softmax over the chosen experts, decides how much each selected expert's output counts in the final result. Experts with higher scores contribute more. The weights are part of the forward pass, so gradients flow back into the router during training.

## 31: What is expert capacity?

Expert capacity is the maximum number of tokens an expert can process in one batch. Systems set it to a capacity factor times the average load per expert. Without a cap, a popular expert could receive too many tokens, which breaks parallel execution.

## 32: What is token dropping in MoE?

When an expert is over its capacity, extra tokens sent to it are dropped. A dropped token skips the MoE layer and passes through only the residual connection. Token dropping keeps batch shapes fixed, but it can hurt quality, so many modern systems try to avoid it.

## 33: What is a load balancing loss?

A load balancing loss is an extra training term that pushes the router to spread tokens evenly across experts. Without it, a few experts can get most of the traffic. The usual form multiplies each expert's fraction of tokens by the average router probability for that expert, and sums over experts. Here is a simple version in JavaScript:

```javascript
// routes: for each token, the array of chosen expert indexes
// probs: for each token, the router probability for every expert
function loadBalancingLoss(routes, probs, numExperts) {
  const tokens = routes.length;
  const fraction = new Array(numExperts).fill(0); // share of tokens sent to each expert
  const avgProb = new Array(numExperts).fill(0); // mean router probability per expert

  for (let t = 0; t < tokens; t++) {
    for (const e of routes[t]) fraction[e] += 1 / tokens;
    for (let e = 0; e < numExperts; e++) avgProb[e] += probs[t][e] / tokens;
  }

  // minimized when load is uniform
  let loss = 0;
  for (let e = 0; e < numExperts; e++) loss += fraction[e] * avgProb[e];
  return loss * numExperts;
}
```

## 34: What is routing collapse?

Routing collapse happens when the router sends most tokens to a few experts, so the others barely train. The model then acts like a much smaller model. Load balancing losses, noise in the router, and capacity limits are the usual fixes.

## 35: What is the memory cost of an MoE model at inference?

All experts must be stored in memory, even though only a few run per token. So an MoE model needs memory for its total parameters, while its speed depends on the active parameters. This is why large MoE models often need several GPUs even when they are fast per token.

## 36: Why do all experts need to be in memory even if only some run?

The router can pick any expert for any token, and the choice changes from token to token. The system cannot know ahead of time which weights a request will need, so all expert weights must stay loaded. Offloading experts to CPU or disk is possible but slow, because each step may need a different set.

## 37: What is an encoder-decoder model?

An encoder-decoder model has two stacks. The encoder reads the full input and builds contextual representations, and the decoder generates output tokens while attending to the encoder's output. T5 and BART are classic examples. Whisper, the speech recognition model from OpenAI, is also an encoder-decoder design.

## 38: What is cross-attention?

Cross-attention lets one sequence attend to another. In an encoder-decoder model, the decoder's queries attend to the encoder's keys and values. Some vision-language models, such as Flamingo, use cross-attention to let text tokens read image features.

## 39: What is causal masking?

Causal masking stops a token from attending to tokens that come after it. The mask sets scores for future positions to negative infinity before the softmax. This lets a decoder-only model train on all positions at once while still predicting each token from its past only.

## 40: What is a masked language model?

A masked language model, such as BERT, hides some input tokens and trains the model to predict them using context from both sides. It reads the whole input at once. It is good for understanding tasks but is not used directly for open-ended generation.

## 41: How does a state space model differ from a transformer at inference?

A transformer keeps a KV cache that grows with every token and attends to all of it. A state space model keeps a fixed-size state that it updates at each step. So an SSM uses constant memory and constant time per new token during generation, while a transformer's per-token cost rises with context length.

## 42: Why are recurrent networks hard to train in parallel?

A recurrent network computes each hidden state from the previous one, so step t cannot start until step t-1 finishes. This makes training slow on GPUs, which like many operations at once. Transformers solved this by letting all positions compute at the same time. Modern SSMs get around the problem with parallel scan algorithms or convolution-style computation during training.

## 43: What is autoregressive generation?

Autoregressive generation produces one token at a time, and each new token is conditioned on all earlier ones. Decoder-only LLMs work this way. It is simple and works well for text, but it needs one forward pass per output token, which limits speed.

## 44: How does diffusion text generation differ from autoregressive generation?

Autoregressive models predict one token at a time from left to right. Diffusion language models start with a fully masked or noisy sequence and fill in many positions over several denoising steps. They can revise tokens during generation, and they can produce several tokens per step, but they need multiple passes over the sequence.

## 45: What is a vision-language model?

A vision-language model accepts images and text and produces text. It usually pairs a vision encoder with a language model through a projector or cross-attention layers. Examples include LLaVA, Qwen2.5-VL and Llama 3.2 Vision.

## 46: What is early fusion versus late fusion in multimodal models?

Early fusion puts all modalities into one token sequence from the start, and the same transformer processes them together. Chameleon from Meta uses this approach with discrete image tokens. Late fusion encodes each modality separately and combines the results later, for example through a projector in LLaVA. Early fusion lets the model mix modalities deeply, while late fusion lets you reuse strong pretrained encoders.

## 47: What is multi-query attention?

Multi-query attention (MQA) uses many query heads but only one shared key head and one shared value head. The KV cache becomes much smaller, which speeds up decoding. The trade-off is a small loss in quality compared with full multi-head attention.

## 48: What is grouped-query attention?

Grouped-query attention (GQA) splits the query heads into groups, and each group shares one key and value head. It sits between multi-head attention and multi-query attention. Llama 3 and many recent models use GQA because it keeps most of the quality while cutting the KV cache.

## 49: What is the quick benefit of sparsity?

Sparsity lets a model hold more parameters, and so more stored knowledge, without a matching increase in compute. The benefit is most visible in training cost and in per-token inference speed. The cost is extra memory for the unused weights and more complex serving infrastructure.

## 50: How does MoE sparsity relate to attention sparsity?

They are different ideas that share the word sparse. MoE sparsity chooses which feed-forward experts run for each token. Attention sparsity limits which other tokens each token can look at, such as in sliding window or sparse attention patterns. A model can use both at once.

# Moderate Questions (51-100)

## 51: How does the number of active experts trade off quality and compute?

Activating more experts per token gives each token a richer mix of computation, which usually improves quality, but it adds compute and communication in proportion to k. Going from top-1 to top-2 roughly doubles the expert compute per MoE layer. Model designers pick k based on the quality target and the serving budget. Qwen3 uses 8 of 128 experts, and gpt-oss uses 4 of 128 experts in its 120B model.

## 52: Why do many MoE models apply softmax only over the selected experts?

If the softmax runs over all experts and then the top k are kept, the selected weights may not add up to 1. Softmax after top-k gives weights that sum to 1 over the chosen experts, so the layer output has a stable scale. gpt-oss describes its routing this way: the top-4 scores are passed through a softmax over only those four.

## 53: What is noisy top-k gating?

Noisy top-k gating, from Shazeer and colleagues in 2017, adds random noise to the router logits during training before the top-k selection. The noise lets tokens reach experts that would otherwise get few tokens, which helps spread load. It is usually removed at inference time.

## 54: What is expert choice routing?

In expert choice routing, each expert picks its top tokens instead of each token picking its top experts. This gives every expert an exact, fixed number of tokens, so load balancing is built in. The downside is that the choice depends on other tokens in the batch, which is hard to use for autoregressive decoding, where future tokens are not known.

## 55: What is hash routing?

Hash routing assigns tokens to experts with a fixed hash function, such as one based on the token ID, instead of a learned router. It needs no load balancing loss and has no routing collapse. The trade-off is that the assignment does not adapt to the content, so quality is usually lower than with learned routing.

## 56: How does DeepSeek-V3 balance load without an auxiliary loss?

DeepSeek-V3 adds a bias term to each expert's routing score. After each training step, the bias of an overloaded expert goes down and the bias of an underloaded expert goes up. The bias only changes which experts are selected, while the gate weights used to combine outputs come from the unbiased scores. This keeps load balanced without a loss term that could hurt the main objective. DeepSeek-V3 still uses a small sequence-wise balance loss as a backstop against extreme imbalance inside a single sequence.

## 57: What is router z-loss?

Router z-loss, from the ST-MoE paper, penalizes large values in the router's logits before softmax, using the log of the sum of exponentials squared. Large logits can make the softmax unstable in low precision. The term keeps the router's outputs in a safe range without changing which experts are chosen.

## 58: What is the capacity factor and how do you choose it?

The capacity factor multiplies the average number of tokens per expert to set each expert's capacity. A factor of 1.0 gives no slack, so any imbalance causes drops. A factor of 1.25 or more is common in training. The right value depends on how balanced the router is, since a better balanced router needs less slack.

## 59: What is expert parallelism?

Expert parallelism places different experts on different devices. Each device stores and runs only its own experts. Tokens are sent to the devices holding their chosen experts, processed there, and sent back. This lets one model hold far more experts than one device can store.

## 60: Why does expert parallelism need all-to-all communication?

Every device may send tokens to every other device, because each token's experts can live anywhere. The two steps are a dispatch all-to-all, where tokens move to their experts, and a combine all-to-all, where outputs move back. Communication time often becomes the bottleneck, so systems overlap it with computation and use fast interconnects.

## 61: How does expert parallelism differ from tensor and data parallelism?

Data parallelism replicates the model and splits the batch. Tensor parallelism splits each weight matrix across devices. Expert parallelism splits the set of experts across devices and routes tokens to them. Large MoE training usually combines expert parallelism with data and tensor or pipeline parallelism.

## 62: What is upcycling a dense model into an MoE?

Upcycling starts from a trained dense model and copies its feed-forward weights into several experts, then adds a router and trains the result further. The experts start identical, and the router and training break the symmetry. It is cheaper than training an MoE from scratch, but the copies need time to specialize.

## 63: What is fine-grained expert segmentation?

DeepSeekMoE splits each expert into smaller experts and routes each token to more of them, keeping the total compute the same. Smaller experts can specialize more narrowly, and the combinations of chosen experts are more varied. DeepSeek-V3 uses this approach with 256 routed experts and a shared expert.

## 64: Why can MoE models be slow at small batch sizes during inference?

At small batch sizes, each step touches only a few tokens, so each expert gets few or none, and the GPU reads weights for many experts that do little work. Inference is then limited by memory bandwidth, not compute. With larger batches, more experts are active per step and the weights are reused better, so the model's efficiency improves.

## 65: What should you watch for when fine-tuning an MoE model?

The router can drift and cause imbalance, especially on a small or narrow dataset. Fine-tuning all experts on little data can overfit. Common choices are to keep the router frozen or train it with a balance loss, use a lower learning rate, and apply adapters such as LoRA to the attention layers or to selected experts.

## 66: How do serving frameworks run many experts efficiently?

Serving stacks group tokens by expert and run one batched matrix multiply per expert, often called a grouped GEMM. This avoids a separate small kernel launch for each expert. Expert weights are sharded across GPUs, and the dispatch and combine steps are fused with communication.

## 67: Why do some models use MoE only in every other layer?

Models like Llama 4 alternate dense and MoE layers, and Jamba puts MoE on every other layer. Mixing the two gives a good balance of capacity and speed. Dense layers keep a shared path for every token, and MoE layers add capacity for specific kinds of tokens. Fewer MoE layers also mean fewer all-to-all steps.

## 68: How does Llama 4 combine a shared expert with routed experts?

In Llama 4 Maverick's MoE layers, each token goes through a shared expert and one routed expert chosen from 128. The shared expert keeps the common computation for all tokens, and the routed expert adds specialized capacity. Scout uses 16 routed experts in the same style.

## 69: What is attention sink, and why does gpt-oss use it?

Attention sink is the pattern where many heads put a large share of attention on the first token, even when that token is not useful. gpt-oss includes a learned sink term in its attention so that the softmax has a place to put excess weight. This makes attention behave better with sliding windows and long contexts.

## 70: What is multi-token prediction in DeepSeek-V3?

Multi-token prediction trains the model to predict more than one future token at each position, using extra small modules that look further ahead. It gives a denser training signal and can support speculative decoding. DeepSeek-V3 uses it during training, and the extra heads can also be reused for faster decoding.

## 71: What is multi-head latent attention?

Multi-head latent attention (MLA), used in DeepSeek-V2 and DeepSeek-V3, compresses the keys and values into a small latent vector per token. Only the latent vector is cached, and the full keys and values are rebuilt from it when needed. The KV cache is much smaller than in standard multi-head attention.

## 72: How does MLA compare with grouped-query attention for the KV cache?

GQA cuts the KV cache by sharing key and value heads across query heads. MLA cuts it by storing a low-dimensional latent instead of full heads. At similar cache sizes, the DeepSeek-V2 paper reports that MLA can keep quality closer to full multi-head attention than GQA does. The cost is extra computation to expand the latent.

## 73: How do models extend RoPE for longer context?

RoPE scaling methods change the rotation frequencies so positions beyond the training length stay in a range the model has seen. Position interpolation squeezes positions into the trained range. YaRN mixes interpolation and extrapolation across frequency bands and adds a temperature change to the attention logits. Most methods are followed by a short fine-tune on long data.

## 74: What is the structure of Jamba?

Jamba is a hybrid model from AI21 Labs that mixes Transformer attention layers with Mamba layers. The main configuration uses 8-layer blocks with a 1:7 ratio of attention to Mamba layers. MoE is applied on every other layer with 16 experts and top-2 routing. Jamba-1.5 Large has about 94B active parameters.

## 75: What is Mamba-2?

Mamba-2 is a follow-up to Mamba that restricts the state matrix to a simpler form. This makes the state space model connect to a form of attention through a framework called state space duality (SSD). It allows faster matrix-multiply based kernels and larger state sizes at similar cost.

## 76: What is the difference between a time-invariant and a selective state space model?

A time-invariant SSM uses the same parameters for every input, so it acts as a fixed linear filter. A selective SSM, as in Mamba, computes some of its parameters from the current input. The model can then choose to store or forget information per token. The price is that the computation can no longer be done with a single convolution.

## 77: Why do hybrid models add attention to an SSM?

SSMs compress the whole history into a fixed-size state, so they can struggle with exact recall, such as copying a phrase from far back in the context. Attention keeps every token available and retrieves exact details well. A few attention layers in a hybrid restore that ability while most of the layers stay cheap.

## 78: How much smaller is the KV cache in Jamba?

The Jamba paper reports that the hybrid design gives about an eight times smaller KV cache than a vanilla Transformer of similar size. The saving comes from having attention in only 1 of every 8 layers. The exact saving depends on the sequence length and the model's configuration.

## 79: What are RWKV and RetNet?

RWKV is a recurrent model that can be trained in parallel like a transformer and run as an RNN at inference, with a fixed-size state. RetNet uses a retention mechanism with a decay term that can be computed in parallel, recurrently or in chunks. Both aim for transformer-like quality with lower inference memory.

## 80: What is the trade-off of linear attention?

Linear attention replaces the softmax with a kernel feature map, so the attention can be written as a running sum. Cost becomes linear in sequence length and the state has a fixed size. The model usually loses some sharpness in retrieval because the softmax is not applied to the full set of scores.

## 81: Why are encoder-decoder models still used for speech and translation?

Speech and translation have a clear input that is read once, such as an audio clip or a source sentence, and an output that is generated from it. An encoder can process the full input with bidirectional attention, which suits this job. Whisper and many machine translation systems keep this shape because it fits the task well.

## 82: Why are encoder-decoder models less common for general chat LLMs?

Decoder-only models handle prompts and answers in one sequence with one training objective, and they scale well with data. Encoder-decoder models need a separate encoder and cross-attention, which adds complexity without clear gains for chat. Their advantage is mostly on tasks with a fixed input and output split.

## 83: What is a prefix language model?

A prefix language model uses bidirectional attention over a prefix, such as a prompt, and causal attention over the rest of the sequence. It acts like an encoder for the prefix and a decoder for the output, all in one stack. It was used in T5-style and some early instruction models.

## 84: What is a practical advantage of diffusion language models?

Diffusion language models can predict many tokens per step and revise them over several steps. This can make generation faster on hardware that handles parallel work well, and it allows edits in the middle of a draft. Quality and speed depend on the number of steps and the scheduling method.

## 85: How is a masked diffusion language model trained?

The model takes a sequence, masks a random fraction of tokens with a noise level chosen at random, and is trained to predict the original tokens at the masked positions. The loss is a weighted version of the cross-entropy on masked tokens. LLaDA follows this kind of masked diffusion training at the scale of several billion parameters.

## 86: How does KV caching work with diffusion language models?

Standard KV caching assumes past tokens are fixed, but diffusion models revise masked positions across steps, so cached values can go stale. Block-wise approaches generate chunks with diffusion and reuse caches across blocks. This is an active area, and the exact trade-offs depend on the model.

## 87: What is a token budget for images in a vision-language model?

Each image becomes many visual tokens, so high-resolution images can use a large part of the context. Models limit this with a fixed number of tokens per image, a maximum resolution, or tiling. The budget decides how much detail the model can see and how much room is left for text.

## 88: What is dynamic resolution in vision-language models?

Dynamic resolution lets the model keep the image's aspect ratio and process it at a resolution closer to the original. The number of visual tokens grows with the image size. Qwen2-VL introduced this kind of native resolution input. It improves text reading in images, at the cost of more tokens.

## 89: What is Flamingo's approach to images?

Flamingo, from DeepMind, freezes a pretrained language model and inserts gated cross-attention layers. The text tokens attend to visual features from a vision encoder through these layers. The gates start at zero, so the language model's behavior is unchanged at the start of training.

## 90: How are audio tokens added to a language model?

Audio is turned into tokens using a speech encoder or a neural audio codec that maps waveforms to discrete codes. The language model reads these tokens along with text, and a decoder turns the output codes back into audio. Speech-to-speech models use this approach, sometimes with separate text and audio output streams.

## 91: What is the difference between adapter-based and native multimodal training?

Adapter-based models attach a pretrained vision or audio encoder to a language model through a projector and train the adapter first. Native multimodal training mixes the modalities during pretraining from the start. Native training often gives tighter integration, but it needs much more data and compute.

## 92: How does MoE routing affect expert specialization?

Experts specialize by the tokens the router sends them, so routing shapes what each expert learns. Specialization can be by token type, language, or syntax, and it is not always clean or easy to read. Analysis tools check which tokens each expert handles to see how much specialization occurred.

## 93: Should MoE routing be decided per token or per sequence?

Standard MoE routing is per token, so each token chooses its experts. Sequence-level routing picks experts once for a whole sequence, which can help caching and some hardware layouts but gives less flexibility. Most LLMs use per-token routing, and sequence-level balance losses are a backstop.

## 94: What is ring attention?

Ring attention splits a long sequence across devices and passes key and value blocks around a ring while each device computes attention for its local queries. The communication is overlapped with computation. It lets a model train or serve sequences longer than one device's memory.

## 95: What is FlashAttention's role in architecture design?

FlashAttention computes exact attention with less memory traffic by tiling the computation and recomputing parts in the backward pass. It does not change the model's math or architecture. It makes full attention cheaper in practice, which lets teams keep full attention in more layers.

## 96: What are sparse attention patterns in Longformer and BigBird?

Longformer combines a sliding window with a few global tokens. BigBird adds random connections and global tokens to the window pattern. These patterns reduce attention cost to linear in sequence length, while still letting information reach distant tokens through a few paths.

## 97: What are attention sinks in streaming inference?

StreamingLLM found that keeping the key and value cache of the first few tokens, along with a sliding window of recent tokens, keeps generation stable for very long streams. The first tokens act as sinks that absorb attention mass. Dropping them can make output quality collapse even when the recent window is fine.

## 98: How do global and local attention layers mix in long-context models?

Some models alternate local sliding window layers with occasional global attention layers. Local layers keep the KV cache and compute low, and global layers carry information across the full context. Gemma 3 and gpt-oss both use mixed local and global attention patterns in some form.

## 99: What is a hybrid long-context design in practice?

A hybrid long-context design might use mostly SSM or sliding window layers with a few full attention layers. The full attention layers handle exact retrieval, and the cheap layers handle local context. This keeps the KV cache small and still allows strong retrieval across long documents.

## 100: How do you choose between a dense model and an MoE model for a product?

Dense models are simpler to serve and fine-tune, and they are often better for small batch sizes or edge devices. MoE models give more total capacity for the same per-token compute, which suits high-throughput serving with many concurrent users. Measure cost per token at your real batch size and memory budget before deciding.

# Advanced Questions (101-150)

## 101: How do you estimate compute per token for an MoE model?

A common rule of thumb is about 2 FLOPs per active parameter per token for a forward pass, with roughly three times that for training once the backward pass is counted. The active count includes shared layers and the chosen experts, not the total. Attention adds a term that depends on the context length, so the estimate is most accurate at short contexts.

## 102: How do you estimate memory for serving an MoE model?

Weight memory is the total parameter count times bytes per parameter, so FP8 uses 1 byte and BF16 uses 2 bytes. The KV cache adds memory per token, equal to layers times KV heads times head size times 2 for keys and values, times bytes per value. Batch size and context length multiply the cache, and activations and framework overhead add more.

## 103: What limits throughput in expert-parallel serving?

Throughput is often limited by the all-to-all dispatch and combine steps, the load of the busiest expert, and memory bandwidth for weights that are read at small batch sizes. Hot experts create stragglers, because a layer finishes only when its slowest device finishes. Teams overlap communication with compute and replicate hot experts to reduce the wait.

## 104: How does load imbalance cause stragglers in expert-parallel training?

Each MoE layer waits for all devices to finish their experts before the next layer. If one device gets more tokens than the rest, every other device sits idle. The effect builds up across layers, so even a small per-layer imbalance can waste a lot of hardware. Balance losses and capacity limits reduce this waste.

## 105: What is the DeepSeekMoE idea of isolating shared experts?

DeepSeekMoE separates experts into shared ones that always run and routed ones that the router chooses. Shared experts capture general knowledge that many tokens need. This reduces redundancy in the routed experts, so they can specialize more. The paper reports better expert specialization at a given compute budget.

## 106: What makes MoE training less stable than dense training?

The router's choices are discrete, so small changes in logits can move tokens to different experts and cause loss spikes. Router logits can grow large, which hurts precision in low-precision formats. Teams use router z-loss, keep the router in FP32, lower learning rates for the router, and monitor per-expert load during training.

## 107: How do you measure whether an MoE router is healthy?

Track the fraction of tokens sent to each expert, the fraction of capacity used, the dropped-token rate, and the entropy of the routing distribution. Look at how these change over training and across layers. A healthy router shows balanced loads that vary slowly and no long periods of dead experts.

```javascript
// utilization: array of token counts per expert in one batch
// returns normalized entropy in [0, 1]; 1 means perfectly balanced
function normalizedRoutingEntropy(utilization) {
  const total = utilization.reduce((a, b) => a + b, 0);
  if (total === 0) return 0;
  let h = 0;
  for (const count of utilization) {
    if (count === 0) continue;
    const p = count / total;
    h -= p * Math.log(p);
  }
  return h / Math.log(utilization.length);
}

console.log(normalizedRoutingEntropy([100, 100, 100, 100])); // 1
console.log(normalizedRoutingEntropy([370, 10, 10, 10])); // low, one expert dominates
```

## 108: How would you design expert offloading for a memory-limited server?

Keep the shared layers and the most frequently used experts on the GPU, and store the rest in CPU memory or on fast storage. Prefetch experts that the router is likely to need for the next layer, and cache recently used ones. The design depends on how skewed routing is and on the latency budget, since a cache miss costs a transfer.

## 109: What makes quantizing MoE models harder?

Each expert sees a different subset of tokens, so its activation statistics differ, and calibration data may cover some experts poorly. Rarely used experts can have unusual weight distributions that a single scale handles badly. Teams calibrate per expert, use enough calibration data for every expert, and check quality on tokens routed to each expert.

## 110: How does speculative decoding work with MoE models?

A small draft model proposes several tokens, and the large MoE model checks them in one pass. MoE targets are costly to verify when many tokens hit different experts, because the verification touches many experts at once. Dense draft models or draft heads trained with multi-token prediction are common choices.

## 111: How does Mamba get good hardware efficiency?

Mamba's selective scan is computed in a fused kernel that keeps the state in fast on-chip memory and avoids writing intermediate states to slow memory. During training, the backward pass recomputes some states instead of storing them. These tricks keep the scan close to the speed of matrix operations on GPUs.

## 112: How does the ratio of attention to SSM layers affect a hybrid model?

More attention layers help exact retrieval and in-context copying, but they increase the KV cache and compute at long context. More SSM layers reduce cost but weaken recall. Jamba's study found a 1:3 or 1:7 ratio gave similar results in their small experiments, and the best ratio depends on the task and the budget.

## 113: What is the state size trade-off in state space models?

A larger state can store more information and often improves recall, but it costs more memory and compute per step. A small state is fast but forgets faster. Designers tune the state dimension against the target context length and the quality needs of the task.

## 114: Why do linear attention models struggle with exact recall?

A linear attention model compresses the past into a fixed-size matrix of key-value sums. As the sequence grows, old pairs overlap in that matrix and interfere with each other. Retrieving one exact pair then gets noisy. This is the same capacity limit that a fixed-size SSM state has, which is why hybrids add full attention.

## 115: How does ring attention scale to very long contexts?

Each device holds a slice of the sequence and passes key and value blocks around a ring, so after a full cycle every query has seen every key. The cost of attention per device stays about the same as the slice size, while total context grows with the number of devices. Overlap of compute and communication keeps the ring efficient when blocks are large enough.

## 116: What is context parallelism compared with sequence parallelism?

Context parallelism splits the sequence across devices for attention and other layers, often with ring or all-gather communication. Sequence parallelism, as in Megatron-LM, splits non-tensor-parallel regions like layer norm and dropout along the sequence dimension. Both reduce per-device memory for long sequences, but they serve different parts of the model.

## 117: How does multi-head latent attention work in detail?

MLA projects each token's hidden state into a low-dimensional latent vector and caches only that vector. At attention time, keys and values are rebuilt from the latent using learned up-projections. A separate small rotary key is kept so position information still works. This decoupled RoPE handling is needed because RoPE does not commute with the low-rank projection.

## 118: What is YaRN's attention temperature change?

YaRN scales the attention logits by a factor that depends on the context extension ratio. This compensates for the flatter softmax that appears when positions are interpolated over a longer range. The scale is applied together with the frequency changes, and the authors report it improves perplexity at long lengths after a short fine-tune.

## 119: What are the limits of needle-in-a-haystack tests?

The test hides one fact in a long filler text and asks the model to retrieve it. It checks only one kind of retrieval, usually with a single target and easy distractors. A model can pass it and still fail on multi-hop reasoning, aggregation, or long outputs. Use it as one signal among several long-context evaluations.

## 120: What trade-offs come with a one million token context?

Full attention at that length needs huge KV caches, so systems use GQA or MLA, sparse or sliding layers, quantized caches, or offloading. Retrieval accuracy may fall in the middle of the context, and cost per request rises. Teams often combine retrieval with a shorter working context instead of pushing the full window.

## 121: Why is KV cache reuse harder for diffusion language models?

In diffusion models, positions are masked and revised across denoising steps, so the key and value of a position can change from step to step. An autoregressive cache assumes past tokens are final. Block-wise decoding, where finished blocks are fixed and cached, is one way to get some reuse.

## 122: What is the training objective of a masked diffusion language model?

The model minimizes a bound on the negative log likelihood, which is a weighted sum of cross-entropy losses over masked positions at different noise levels. The weight depends on the masking schedule. Because each example needs many noise levels to be useful, training can cost more compute per token than autoregressive training.

## 123: How do you trade quality and speed in diffusion decoding?

More denoising steps usually give better output but cost more forward passes. Fewer steps are faster but may produce repeated or inconsistent tokens. Schedulers decide which positions to reveal at each step, and confidence-based strategies reveal the most certain tokens first. The best setting depends on the task and the latency target.

## 124: How do you balance modalities during multimodal pretraining?

If text data dominates, the model may forget visual skills, and if images dominate, text quality may drop. Teams set mixture ratios, use curriculum schedules, and freeze parts of the language model at first. They check both text benchmarks and vision benchmarks to catch forgetting early.

## 125: How do you choose a projector for a vision-language model?

A simple MLP projector is cheap and keeps all visual tokens, so it works well with enough data. A Q-Former or resampler compresses many patch tokens into a fixed small set, which cuts context cost but can lose fine detail. Cross-attention projectors avoid adding tokens to the sequence but add layers and training complexity.

## 126: How are video tokens reduced in multimodal models?

A video can produce a huge number of tokens if every frame is encoded fully. Models sample frames at a lower rate, merge tokens across neighboring frames, or compress spatial tokens. The choice trades temporal detail against context length, and the best setting depends on whether the task needs motion or only scene content.

## 127: How does cross-attention cache work in encoder-decoder models?

The encoder runs once per input, and its output keys and values for each decoder layer can be cached and reused for every output step. Only the decoder's self-attention cache grows as tokens are generated. This makes encoder-decoder models efficient for long inputs with short outputs.

## 128: Scenario: how would you serve an MoE model on eight GPUs under a latency target?

First decide whether the model fits on the node with its KV cache at the target context and batch size. Use expert parallelism across the GPUs, with tensor parallelism for dense layers if needed, and check that interconnect bandwidth covers the all-to-all traffic. Measure time to first token and tokens per second at realistic batch sizes, then tune the number of GPUs and the batch limit against the target.

## 129: Scenario: which architecture would you pick for long-document summarization?

A summarizer reads a long input once and writes a shorter output, which suits a model with efficient long-context processing. A hybrid or a model with sliding window and a few global layers keeps the cache small. An encoder-decoder with a long-input encoder is another option. Test on real documents for recall of key facts, since summary quality can hide missed details.

## 130: Scenario: one expert gets 40 percent of the tokens in a layer. What do you do?

First confirm the imbalance is real and not a batch artifact by checking several batches and layers. Check whether the balance loss weight is too low, whether the router learning rate is too high, and whether capacity limits are dropping tokens. Options include raising the balance weight, adding noise during training, adding bias-based balancing, or replicating the hot expert.

## 131: Scenario: Mamba or attention for genomics-scale sequences?

Genomic sequences can reach millions of tokens, so cost grows fast with full attention. An SSM or hybrid keeps cost near linear, but the task may need exact recall of distant motifs, which attention does well. A hybrid with a few attention layers is a reasonable first test. Compare recall on synthetic copy tasks and on real downstream metrics before choosing.

## 132: Scenario: an MoE model overfits during fine-tuning. What can you change?

Lower the learning rate and use fewer steps, or stop earlier based on a validation set. Freeze the router so the expert assignment stays as pretrained. Train adapters on the attention layers or on a few experts instead of all weights. Mix in general data to prevent drift.

## 133: Scenario: how would you run MoE training in FP8?

Keep the router, the softmax and the balance loss in higher precision, since the discrete choices and small probabilities are sensitive to rounding. Use scaling per tensor or per block for expert matrices and check that the loss curve matches a BF16 run. Watch for expert-specific overflow, and log per-expert statistics during the run.

## 134: How would you design routing that accounts for expert latency?

Heterogeneous experts, such as experts on different devices or with different sizes, have different costs. The router can add a cost term to its scores so that fast or nearby experts are preferred when quality is similar. The cost must be balanced against quality, so tune the penalty on held-out metrics and watch for collapse toward cheap experts.

## 135: How would you replicate hot experts?

Track per-expert load over a window of requests, and copy the busiest experts to more devices. The router then sends their tokens to the least loaded copy. Replicas use extra memory and must be kept in sync during training, so replication is usually used at inference or with a fixed schedule.

## 136: How do you compare two architectures fairly?

Compare at equal training compute, or equal inference cost, and report both total and active parameters. Use the same data, tokenizer and training steps. Measure quality on tasks that matter for the product, not only on one benchmark. Fair comparisons also report latency and memory at the target batch size.

## 137: How do you simulate routing and capacity drops in JavaScript?

A simple simulation draws router scores for many tokens, picks the top k for each, and counts how many tokens each expert receives. Tokens beyond an expert's capacity are marked as dropped. The result shows how the capacity factor and the score distribution affect drop rate.

```javascript
function simulateRouting({ tokens, experts, k, capacityFactor }) {
  const capacity = Math.ceil(((tokens * k) / experts) * capacityFactor);
  const load = new Array(experts).fill(0);
  let dropped = 0;

  for (let t = 0; t < tokens; t++) {
    // random scores stand in for router logits
    const scores = Array.from({ length: experts }, () => Math.random());
    const chosen = scores
      .map((score, e) => ({ e, score }))
      .sort((a, b) => b.score - a.score)
      .slice(0, k);

    for (const { e } of chosen) {
      if (load[e] < capacity) load[e] += 1;
      else dropped += 1;
    }
  }

  return { capacity, load, dropRate: dropped / (tokens * k) };
}

console.log(
  simulateRouting({ tokens: 4096, experts: 8, k: 2, capacityFactor: 1.25 }),
);
```

## 138: How do you compute active parameters from a model config in JavaScript?

Active parameters are the shared weights plus the expert weights times the number of active experts, times the number of MoE layers. This simple helper shows the idea. Real configs also count embeddings and the router, so use the numbers from the model card when you have them.

```javascript
function activeParams({
  shared,
  expertSize,
  numExperts,
  activeExperts,
  moeLayers,
  sharedExpertSize = 0,
}) {
  const perLayerRouted = expertSize * numExperts;
  const perLayerActive = expertSize * activeExperts + sharedExpertSize;
  return {
    total: shared + moeLayers * (perLayerRouted + sharedExpertSize),
    active: shared + moeLayers * perLayerActive,
  };
}

// Illustrative numbers only, not a real model
console.log(
  activeParams({
    shared: 5e9,
    expertSize: 0.1e9,
    numExperts: 64,
    activeExperts: 8,
    moeLayers: 40,
  }),
);
```

## 139: How does the Switch Transformer load loss differ from the GShard random routing approach?

Switch Transformer uses a loss that multiplies each expert's token fraction by its mean router probability, which pushes both quantities toward uniform. GShard uses top-2 routing and a similar auxiliary loss, and it adds random routing for the second expert to reduce communication. Both aim for balance, but they differ in how many experts each token uses and how the randomness is applied.

## 140: What are the risks of expert choice routing for language models?

Because expert choice depends on the other tokens in the batch, a token's expert set can depend on future tokens. That breaks causal generation if the model is trained this way and deployed token by token. It works well for encoder-style tasks or for training setups where the batch is fixed, but it needs care for autoregressive decoding.

## 141: How do Mixtral and DeepSeek-V3 differ in MoE design?

Mixtral uses 8 large experts with top-2 routing and no shared expert. DeepSeek-V3 uses many smaller routed experts with top-8 routing and a shared expert, plus a bias-based balancing scheme. DeepSeek's design gives more combinations of experts per token, while Mixtral's design is simpler to serve.

## 142: What does MXFP4 storage in gpt-oss imply for serving?

MXFP4 stores the MoE weights in about 4.25 bits per parameter, which shrinks weight memory a lot. The 120B model fits on one 80GB GPU with this format. Kernels must dequantize or compute in low precision efficiently, so the serving stack needs support for the format, and quality checks should follow any change in precision.

## 143: How do Gemma-style local and global layers reduce long-context cost?

Most layers use sliding window attention with a short window, and a smaller set of layers use full global attention. The local layers keep the KV cache for those layers to the window size, and the global layers carry information across the context. The cache is then mostly small, with a few full-length caches.

## 144: How does discretization work in a state space model?

A continuous-time state space model is converted to a discrete one by a step size, often using zero-order hold. The step size controls how quickly the state updates. In Mamba, the step size depends on the input, which is part of how the model selects information.

## 145: Why do SSMs struggle with copy tasks, and how do hybrids help?

A fixed-size state must compress the full input, so copying an arbitrary long sequence exactly is hard. Attention keeps every token and can copy it directly. A hybrid can use an attention layer for copy-like behavior and SSM layers for everything else.

## 146: How do SSMs know token order without positional encodings?

The recurrence processes tokens one after another, so the state depends on order. Each update mixes the new input with the old state, which carries position implicitly. Some hybrids still add positional information to attention layers, but a pure SSM does not need a separate positional encoding.

## 147: When is an MoE model a poor choice for on-device inference?

On-device memory must hold all experts, which can be too large for a laptop or phone even when the active size is small. Routing also adds overhead that is hard to hide on small hardware. A dense model of the right size, or a quantized small model, is often a better fit for devices.

## 148: How does multi-token prediction change training and inference?

During training, extra heads predict tokens further ahead, which adds more signal per step and can improve sample efficiency. At inference, the extra heads can draft several tokens that the main model verifies, which can speed up decoding. The design must keep the extra heads cheap, since they add compute during training.

## 149: What should you check before trusting a hybrid architecture's long-context claims?

Check retrieval and multi-hop tasks at the full target length, not only perplexity. Test the model on inputs that are longer than the training length, and look at how quality changes with position in the context. Verify the speed and memory numbers on your own hardware with your batch sizes.

## 150: How do you decide on the architecture for a new LLM product?

Start from the product's constraints: context length, latency, memory, throughput, and whether inputs are text, images or audio. Pick the simplest architecture that meets those constraints, such as a dense decoder-only model for small deployments or an MoE for high-throughput serving. Build a small benchmark on real traffic, measure cost per answer, and revisit the choice as the workload changes.
