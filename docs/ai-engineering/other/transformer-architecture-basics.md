# Transformer Architecture Basics Interview Questions and Answers

_Last updated: December 9, 2026_

This file covers the core transformer architecture: self-attention, multi-head attention, positional information, residual connections, normalization, feed-forward blocks, masks, and the KV cache used during generation. It has 150 questions, split into 50 easy, 50 moderate and 50 advanced. The answers describe the original 2017 design and the changes that current decoder-only language models (such as the Llama family) use, and code examples are in plain JavaScript.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a transformer?](#1-what-is-a-transformer)
- [2: Who introduced the transformer and where was it described?](#2-who-introduced-the-transformer-and-where-was-it-described)
- [3: What problem did transformers solve that recurrent networks had?](#3-what-problem-did-transformers-solve-that-recurrent-networks-had)
- [4: What are the main building blocks of a transformer?](#4-what-are-the-main-building-blocks-of-a-transformer)
- [5: What is self-attention?](#5-what-is-self-attention)
- [6: What are queries, keys and values?](#6-what-are-queries-keys-and-values)
- [7: Why are attention scores divided by the square root of the key dimension?](#7-why-are-attention-scores-divided-by-the-square-root-of-the-key-dimension)
- [8: What does softmax do in attention?](#8-what-does-softmax-do-in-attention)
- [9: What is the output of one attention layer?](#9-what-is-the-output-of-one-attention-layer)
- [10: What does the input to the first transformer layer look like?](#10-what-does-the-input-to-the-first-transformer-layer-look-like)
- [11: Why does a transformer need positional information?](#11-why-does-a-transformer-need-positional-information)
- [12: What is positional encoding?](#12-what-is-positional-encoding)
- [13: What is multi-head attention?](#13-what-is-multi-head-attention)
- [14: Why use multiple attention heads instead of one big head?](#14-why-use-multiple-attention-heads-instead-of-one-big-head)
- [15: What is the feed-forward network in a transformer block?](#15-what-is-the-feed-forward-network-in-a-transformer-block)
- [16: What is a residual connection and why is it used?](#16-what-is-a-residual-connection-and-why-is-it-used)
- [17: What is layer normalization?](#17-what-is-layer-normalization)
- [18: What is the difference between an encoder block and a decoder block?](#18-what-is-the-difference-between-an-encoder-block-and-a-decoder-block)
- [19: What is an encoder-only model? Give an example.](#19-what-is-an-encoder-only-model-give-an-example)
- [20: What is a decoder-only model? Give an example.](#20-what-is-a-decoder-only-model-give-an-example)
- [21: What is an encoder-decoder model? Give an example.](#21-what-is-an-encoder-decoder-model-give-an-example)
- [22: What is a causal mask?](#22-what-is-a-causal-mask)
- [23: What is autoregressive generation?](#23-what-is-autoregressive-generation)
- [24: What is the context window?](#24-what-is-the-context-window)
- [25: What is the model dimension (d_model)?](#25-what-is-the-model-dimension-d_model)
- [26: What is the head dimension?](#26-what-is-the-head-dimension)
- [27: What is cross-attention?](#27-what-is-cross-attention)
- [28: What is the difference between self-attention and cross-attention?](#28-what-is-the-difference-between-self-attention-and-cross-attention)
- [29: Why are transformers faster to train than RNNs?](#29-why-are-transformers-faster-to-train-than-rnns)
- [30: What is dropout in a transformer?](#30-what-is-dropout-in-a-transformer)
- [31: What is next-token prediction?](#31-what-is-next-token-prediction)
- [32: What is a logit?](#32-what-is-a-logit)
- [33: How does the output layer produce a prediction?](#33-how-does-the-output-layer-produce-a-prediction)
- [34: What is weight tying?](#34-what-is-weight-tying)
- [35: What is a transformer block?](#35-what-is-a-transformer-block)
- [36: What does depth mean for a transformer?](#36-what-does-depth-mean-for-a-transformer)
- [37: Which activation function is commonly used in the feed-forward network?](#37-which-activation-function-is-commonly-used-in-the-feed-forward-network)
- [38: How are the parameters of a transformer counted?](#38-how-are-the-parameters-of-a-transformer-counted)
- [39: What is a padding mask?](#39-what-is-a-padding-mask)
- [40: What is the time complexity of self-attention?](#40-what-is-the-time-complexity-of-self-attention)
- [41: Why is the attention matrix a memory problem?](#41-why-is-the-attention-matrix-a-memory-problem)
- [42: What does a sinusoidal positional encoding look like?](#42-what-does-a-sinusoidal-positional-encoding-look-like)
- [43: What is teacher forcing?](#43-what-is-teacher-forcing)
- [44: What is the loss function for a language model?](#44-what-is-the-loss-function-for-a-language-model)
- [45: What is perplexity?](#45-what-is-perplexity)
- [46: What is the difference between training and inference in a transformer?](#46-what-is-the-difference-between-training-and-inference-in-a-transformer)
- [47: What is pre-training and fine-tuning?](#47-what-is-pre-training-and-fine-tuning)
- [48: What is a hidden state?](#48-what-is-a-hidden-state)
- [49: What is an attention score matrix?](#49-what-is-an-attention-score-matrix)
- [50: What is an attention head's output?](#50-what-is-an-attention-heads-output)

### Moderate Questions (51-100)

- [51: How would you write scaled dot-product attention in JavaScript?](#51-how-would-you-write-scaled-dot-product-attention-in-javascript)
- [52: Why do we need a causal mask during training when the full target is known?](#52-why-do-we-need-a-causal-mask-during-training-when-the-full-target-is-known)
- [53: How do you apply a causal mask in the attention function?](#53-how-do-you-apply-a-causal-mask-in-the-attention-function)
- [54: How would you compute sinusoidal positional encodings?](#54-how-would-you-compute-sinusoidal-positional-encodings)
- [55: How does layer normalization differ from batch normalization?](#55-how-does-layer-normalization-differ-from-batch-normalization)
- [56: How does RMSNorm differ from LayerNorm?](#56-how-does-rmsnorm-differ-from-layernorm)
- [57: What is the difference between pre-norm and post-norm?](#57-what-is-the-difference-between-pre-norm-and-post-norm)
- [58: Why is pre-norm easier to train than post-norm?](#58-why-is-pre-norm-easier-to-train-than-post-norm)
- [59: What is GELU and why is it used?](#59-what-is-gelu-and-why-is-it-used)
- [60: What is SwiGLU?](#60-what-is-swiglu)
- [61: Why do feed-forward blocks usually expand the width by four times?](#61-why-do-feed-forward-blocks-usually-expand-the-width-by-four-times)
- [62: How does multi-head attention split the model dimension?](#62-how-does-multi-head-attention-split-the-model-dimension)
- [63: What is the output projection in multi-head attention?](#63-what-is-the-output-projection-in-multi-head-attention)
- [64: Why do batches need padding masks?](#64-why-do-batches-need-padding-masks)
- [65: How does the causal mask behave in training and in generation?](#65-how-does-the-causal-mask-behave-in-training-and-in-generation)
- [66: What is the residual stream?](#66-what-is-the-residual-stream)
- [67: How many parameters does a self-attention layer have?](#67-how-many-parameters-does-a-self-attention-layer-have)
- [68: What is the difference between absolute and relative position encodings?](#68-what-is-the-difference-between-absolute-and-relative-position-encodings)
- [69: What is a learned positional embedding and what is its limit?](#69-what-is-a-learned-positional-embedding-and-what-is-its-limit)
- [70: What is ALiBi?](#70-what-is-alibi)
- [71: How does RoPE encode position?](#71-how-does-rope-encode-position)
- [72: Why does RoPE make attention depend on relative distance?](#72-why-does-rope-make-attention-depend-on-relative-distance)
- [73: How do models extend the context length beyond what they were trained on?](#73-how-do-models-extend-the-context-length-beyond-what-they-were-trained-on)
- [74: What is the KV cache?](#74-what-is-the-kv-cache)
- [75: How much memory does a KV cache use?](#75-how-much-memory-does-a-kv-cache-use)
- [76: What is multi-query attention (MQA)?](#76-what-is-multi-query-attention-mqa)
- [77: What is grouped-query attention (GQA)?](#77-what-is-grouped-query-attention-gqa)
- [78: What is the trade-off of MQA and GQA?](#78-what-is-the-trade-off-of-mqa-and-gqa)
- [79: What is sliding window attention?](#79-what-is-sliding-window-attention)
- [80: What are the prefill and decode phases of inference?](#80-what-are-the-prefill-and-decode-phases-of-inference)
- [81: Why is the decode phase usually memory bound?](#81-why-is-the-decode-phase-usually-memory-bound)
- [82: What is the difference between greedy decoding and sampling?](#82-what-is-the-difference-between-greedy-decoding-and-sampling)
- [83: What does temperature do to the output distribution?](#83-what-does-temperature-do-to-the-output-distribution)
- [84: What are top-k and top-p sampling?](#84-what-are-top-k-and-top-p-sampling)
- [85: Why do transformers use a learning rate warmup?](#85-why-do-transformers-use-a-learning-rate-warmup)
- [86: What is mixed precision training and why is it used for transformers?](#86-what-is-mixed-precision-training-and-why-is-it-used-for-transformers)
- [87: Where is attention dropout applied?](#87-where-is-attention-dropout-applied)
- [88: What is sequence packing?](#88-what-is-sequence-packing)
- [89: What is cached in an encoder-decoder model during generation?](#89-what-is-cached-in-an-encoder-decoder-model-during-generation)
- [90: What causes NaN values in attention, and how do you fix them?](#90-what-causes-nan-values-in-attention-and-how-do-you-fix-them)
- [91: What is an attention sink?](#91-what-is-an-attention-sink)
- [92: Why are biases often removed from transformer linear layers?](#92-why-are-biases-often-removed-from-transformer-linear-layers)
- [93: How do you measure transformer inference speed?](#93-how-do-you-measure-transformer-inference-speed)
- [94: Why are the output projections of residual blocks scaled down at initialization?](#94-why-are-the-output-projections-of-residual-blocks-scaled-down-at-initialization)
- [95: How does depth compare with width for a fixed parameter budget?](#95-how-does-depth-compare-with-width-for-a-fixed-parameter-budget)
- [96: How would you test that your own attention implementation is correct?](#96-how-would-you-test-that-your-own-attention-implementation-is-correct)
- [97: When would you choose an encoder-decoder model over a decoder-only model?](#97-when-would-you-choose-an-encoder-decoder-model-over-a-decoder-only-model)
- [98: How does a classifier get a single vector from a transformer?](#98-how-does-a-classifier-get-a-single-vector-from-a-transformer)
- [99: What is label smoothing and is it used for language models?](#99-what-is-label-smoothing-and-is-it-used-for-language-models)
- [100: What does the final layer normalization do before the output layer?](#100-what-does-the-final-layer-normalization-do-before-the-output-layer)

### Advanced Questions (101-150)

- [101: What is the memory cost of standard attention compared with FlashAttention?](#101-what-is-the-memory-cost-of-standard-attention-compared-with-flashattention)
- [102: How does FlashAttention compute exact attention without the full matrix?](#102-how-does-flashattention-compute-exact-attention-without-the-full-matrix)
- [103: What changed in FlashAttention-2 and FlashAttention-3?](#103-what-changed-in-flashattention-2-and-flashattention-3)
- [104: How does the online softmax work? Show a one-pass version.](#104-how-does-the-online-softmax-work-show-a-one-pass-version)
- [105: Why does FlashAttention recompute attention in the backward pass?](#105-why-does-flashattention-recompute-attention-in-the-backward-pass)
- [106: What is PagedAttention?](#106-what-is-pagedattention)
- [107: How does continuous batching interact with the KV cache?](#107-how-does-continuous-batching-interact-with-the-kv-cache)
- [108: What is speculative decoding?](#108-what-is-speculative-decoding)
- [109: What are neural scaling laws?](#109-what-are-neural-scaling-laws)
- [110: What did the Chinchilla paper change about scaling?](#110-what-did-the-chinchilla-paper-change-about-scaling)
- [111: How do you estimate the compute for training and inference?](#111-how-do-you-estimate-the-compute-for-training-and-inference)
- [112: What is attention logit soft-capping?](#112-what-is-attention-logit-soft-capping)
- [113: What is QK-norm and why do some models use it?](#113-what-is-qk-norm-and-why-do-some-models-use-it)
- [114: What causes loss spikes in transformer training and how do teams reduce them?](#114-what-causes-loss-spikes-in-transformer-training-and-how-do-teams-reduce-them)
- [115: Why do ALiBi-style biases extrapolate to longer sequences?](#115-why-do-alibi-style-biases-extrapolate-to-longer-sequences)
- [116: Why is int8 quantization of activations hard in large transformers?](#116-why-is-int8-quantization-of-activations-hard-in-large-transformers)
- [117: What is weight-only quantization for serving?](#117-what-is-weight-only-quantization-for-serving)
- [118: How does tensor parallelism split a transformer block?](#118-how-does-tensor-parallelism-split-a-transformer-block)
- [119: What is the pipeline bubble in pipeline parallelism?](#119-what-is-the-pipeline-bubble-in-pipeline-parallelism)
- [120: How does context parallelism or Ring Attention handle very long sequences?](#120-how-does-context-parallelism-or-ring-attention-handle-very-long-sequences)
- [121: What is activation checkpointing?](#121-what-is-activation-checkpointing)
- [122: Why is post-norm harder to train at depth?](#122-why-is-post-norm-harder-to-train-at-depth)
- [123: What is multi-head latent attention (MLA)?](#123-what-is-multi-head-latent-attention-mla)
- [124: What sparse attention patterns do Longformer and BigBird use?](#124-what-sparse-attention-patterns-do-longformer-and-bigbird-use)
- [125: Why is linear attention not the default in large language models?](#125-why-is-linear-attention-not-the-default-in-large-language-models)
- [126: How would you plan memory for serving a 70B model with a 128k context on eight 80 GB GPUs?](#126-how-would-you-plan-memory-for-serving-a-70b-model-with-a-128k-context-on-eight-80-gb-gpus)
- [127: What is the "lost in the middle" effect?](#127-what-is-the-lost-in-the-middle-effect)
- [128: Can you use attention weights to explain a model's decision?](#128-can-you-use-attention-weights-to-explain-a-models-decision)
- [129: What can a transformer not do well, based on theory?](#129-what-can-a-transformer-not-do-well-based-on-theory)
- [130: How does the KV cache compare between multi-head attention and GQA?](#130-how-does-the-kv-cache-compare-between-multi-head-attention-and-gqa)
- [131: How would you choose the number of heads and the head dimension?](#131-how-would-you-choose-the-number-of-heads-and-the-head-dimension)
- [132: A model repeats the same phrase in long outputs. How do you diagnose it?](#132-a-model-repeats-the-same-phrase-in-long-outputs-how-do-you-diagnose-it)
- [133: What is chunked prefill and why does it help?](#133-what-is-chunked-prefill-and-why-does-it-help)
- [134: What are induction heads?](#134-what-are-induction-heads)
- [135: What is prefix caching?](#135-what-is-prefix-caching)
- [136: Why can attention overflow in fp16, and how do you prevent it?](#136-why-can-attention-overflow-in-fp16-and-how-do-you-prevent-it)
- [137: How does a causal attention kernel avoid wasted work?](#137-how-does-a-causal-attention-kernel-avoid-wasted-work)
- [138: How do hybrid models that mix attention with state space layers work?](#138-how-do-hybrid-models-that-mix-attention-with-state-space-layers-work)
- [139: Why did the original transformer multiply the embeddings by the square root of d_model?](#139-why-did-the-original-transformer-multiply-the-embeddings-by-the-square-root-of-d_model)
- [140: How does vocabulary size affect the cost of a transformer?](#140-how-does-vocabulary-size-affect-the-cost-of-a-transformer)
- [141: A model seems to ignore its context. How would you debug it?](#141-a-model-seems-to-ignore-its-context-how-would-you-debug-it)
- [142: What are the trade-offs between bf16 and fp8 for transformer training and serving?](#142-what-are-the-trade-offs-between-bf16-and-fp8-for-transformer-training-and-serving)
- [143: How do you mask the loss on the prompt during instruction fine-tuning?](#143-how-do-you-mask-the-loss-on-the-prompt-during-instruction-fine-tuning)
- [144: How does attention work when several documents are packed into one row?](#144-how-does-attention-work-when-several-documents-are-packed-into-one-row)
- [145: How does a vision transformer use the same blocks as a language model?](#145-how-does-a-vision-transformer-use-the-same-blocks-as-a-language-model)
- [146: Why do transformers scale better than RNNs with data and compute?](#146-why-do-transformers-scale-better-than-rnns-with-data-and-compute)
- [147: What is KV cache eviction and when is it used?](#147-what-is-kv-cache-eviction-and-when-is-it-used)
- [148: How would you evaluate a model's long-context ability?](#148-how-would-you-evaluate-a-models-long-context-ability)
- [149: When would you not use a transformer?](#149-when-would-you-not-use-a-transformer)
- [150: What are the main limitations of the transformer architecture and what alternatives are being studied?](#150-what-are-the-main-limitations-of-the-transformer-architecture-and-what-alternatives-are-being-studied)

---

# Easy Questions (1-50)

## 1: What is a transformer?

A transformer is a neural network architecture for sequence data. It processes all tokens of an input at once and uses attention to decide how much each token should look at the others. Most modern large language models are built from transformer blocks, and the same design is also used for images, audio and code.

## 2: Who introduced the transformer and where was it described?

The transformer was introduced in the 2017 paper "Attention Is All You Need" by Vaswani and colleagues at Google. The paper proposed an encoder-decoder model for machine translation that used no recurrence and no convolution. It relied only on attention and feed-forward layers.

## 3: What problem did transformers solve that recurrent networks had?

Recurrent networks such as RNNs and LSTMs read a sequence one step at a time, so each step waits for the previous one. This makes training hard to parallelize on GPUs. Long-range information also has to travel through many steps, which makes it easy to lose. A transformer connects any two positions in one step and processes the whole sequence in parallel during training.

## 4: What are the main building blocks of a transformer?

A transformer is a stack of identical blocks. Each block has a multi-head self-attention sub-layer and a position-wise feed-forward network. Both sub-layers are wrapped with a residual connection and a normalization step. Around the stack there is an input embedding layer, positional information, and an output layer that turns the final vectors into predictions.

## 5: What is self-attention?

Self-attention is an operation where every token in a sequence computes a weighted mix of the values of all the tokens in the same sequence. The weights come from how well each token's query matches the other tokens' keys. The result is a new vector for each token that contains context from the whole sequence.

## 6: What are queries, keys and values?

For each token, the model creates three vectors by multiplying its hidden state with three learned weight matrices. The query asks what the token is looking for. The key describes what the token offers. The value holds the information that gets copied into the output when the token is attended to. A query and a key are compared with a dot product to get an attention score.

## 7: Why are attention scores divided by the square root of the key dimension?

If the query and key vectors have many dimensions, their dot products grow in size. Large values push softmax into a region where almost all the weight goes to one token and the gradients become very small. Dividing by the square root of the key dimension (written as sqrt(d_k)) keeps the variance of the scores near one, which keeps the softmax in a useful range.

## 8: What does softmax do in attention?

Softmax turns the raw scores for one query into weights that are positive and add up to one. Larger scores get larger weights. The weights are then used to take a weighted average of the value vectors. Here is a numerically stable version in JavaScript:

```js
function softmax(values) {
  // Subtract the largest value first so Math.exp never overflows.
  const max = Math.max(...values);
  const exps = values.map((v) => Math.exp(v - max));
  const sum = exps.reduce((a, b) => a + b, 0);
  return exps.map((e) => e / sum);
}

console.log(softmax([1, 2, 3]).map((w) => w.toFixed(4)));
// [ '0.0900', '0.2447', '0.6652' ]
```

## 9: What is the output of one attention layer?

For each token, the output is the weighted sum of all value vectors, where the weights come from softmax over the scaled query-key scores. The output for the whole sequence has the same number of rows as the input. Each row now holds information gathered from other tokens. The layer then passes this result through an output projection matrix.

## 10: What does the input to the first transformer layer look like?

Each token is first mapped to a vector using a lookup table called the embedding matrix. Positional information is then added to these vectors, so the model knows the order of the tokens. The result is a matrix with one row per token and one column per model dimension. The tokenizer and the embedding matrix are covered in more detail in their own topics.

## 11: Why does a transformer need positional information?

Self-attention treats its input as a set. If you shuffle the tokens, the attention computation gives the same results in a different order, so it has no built-in sense of order. Positional information is added to the input (or injected into attention) so that the model can tell "dog bites man" from "man bites dog".

## 12: What is positional encoding?

Positional encoding is a vector that represents the position of a token in the sequence. It is added to, or otherwise combined with, the token embedding. The original transformer used fixed sine and cosine functions. Later models learn positional embeddings or use rotary embeddings (RoPE) that are applied inside attention.

## 13: What is multi-head attention?

Multi-head attention runs several attention operations in parallel. Each head has its own query, key and value projections, so it can learn to look for a different kind of relationship, such as subject-verb agreement or nearby words. The outputs of all heads are concatenated and projected back to the model dimension.

## 14: Why use multiple attention heads instead of one big head?

Several smaller heads let the model attend to different positions and features at the same time. A single head would have to average all these patterns into one set of weights. The total compute cost is about the same because each head works on a smaller slice of the model dimension.

## 15: What is the feed-forward network in a transformer block?

The feed-forward network (FFN) is a small two-layer neural network applied to each token separately. It expands the vector to a larger size (usually four times the model dimension in the original design), applies a non-linear activation, and projects it back down. Attention mixes information between tokens, and the feed-forward network processes each token's information on its own.

## 16: What is a residual connection and why is it used?

A residual connection adds the input of a sub-layer to its output, so the block computes x + sublayer(x). This gives gradients a short path back through the network and lets the model learn small corrections on top of the input. Without residual connections, very deep transformers are hard to train.

## 17: What is layer normalization?

Layer normalization rescales each token's vector so that its values have zero mean and unit variance across the feature dimension. It then applies a learned scale (gamma) and shift (beta). It does not depend on the batch, which makes it work well for sequences of different lengths.

```js
function layerNorm(x, gamma, beta, eps = 1e-5) {
  const n = x.length;
  const mean = x.reduce((a, b) => a + b, 0) / n;
  const variance = x.reduce((a, b) => a + (b - mean) ** 2, 0) / n;
  return x.map(
    (v, i) => gamma[i] * ((v - mean) / Math.sqrt(variance + eps)) + beta[i],
  );
}

console.log(
  layerNorm([1, 2, 3, 4], [1, 1, 1, 1], [0, 0, 0, 0]).map((v) => v.toFixed(3)),
);
// [ '-1.342', '-0.447', '0.447', '1.342' ]
```

## 18: What is the difference between an encoder block and a decoder block?

An encoder block has one self-attention sub-layer that can look at all tokens in both directions. A decoder block has a masked self-attention sub-layer that can only look at earlier tokens, and in the original encoder-decoder design it also has a cross-attention sub-layer that reads the encoder output. The rest of the block, the feed-forward network and the residual connections, is the same.

## 19: What is an encoder-only model? Give an example.

An encoder-only model stacks encoder blocks and reads the full input in both directions. It is good for understanding tasks such as classification, search ranking and token labeling. BERT is the best-known example. Its output is a set of contextual vectors, not generated text.

## 20: What is a decoder-only model? Give an example.

A decoder-only model stacks blocks with causal (masked) self-attention, so each token can only see itself and earlier tokens. It is trained to predict the next token, which makes it a natural fit for text generation. The GPT family and the Llama family are decoder-only models.

## 21: What is an encoder-decoder model? Give an example.

An encoder-decoder model has an encoder that reads the input and a decoder that generates the output. The decoder uses cross-attention to look at the encoder output at each step. It is common for translation and summarization. The original transformer and T5 use this design.

## 22: What is a causal mask?

A causal mask stops a token from attending to tokens that come after it. For a sequence of length n, it is a lower-triangular pattern: position i can see positions 0 through i. Before softmax, the scores for future positions are set to negative infinity, so their weights become zero.

```js
// Returns an n x n matrix where true means "allowed to attend".
function causalMask(n) {
  return Array.from({ length: n }, (_, i) =>
    Array.from({ length: n }, (_, j) => j <= i),
  );
}

console.log(causalMask(3));
// [ [ true, false, false ], [ true, true, false ], [ true, true, true ] ]
```

## 23: What is autoregressive generation?

Autoregressive generation means the model produces output one token at a time. Each new token is chosen from the model's prediction for the next position, given all the tokens so far. The chosen token is appended to the input, and the process repeats until a stop condition is met.

## 24: What is the context window?

The context window is the maximum number of tokens the model can read at once, including the prompt and the generated output. Attention cost grows with the square of the sequence length, so context windows are limited by compute and memory. Modern models support windows from a few thousand to over a million tokens.

## 25: What is the model dimension (d_model)?

The model dimension, usually written d_model, is the size of the vector that each token has as it moves through the stack. Residual connections keep this size the same in every block. Parameter counts depend heavily on d_model, because most weight matrices are d_model by something.

## 26: What is the head dimension?

The head dimension is the size of the query, key and value vectors inside one attention head. In the standard design it is d_model divided by the number of heads. For example, a model with d_model 512 and 8 heads has a head dimension of 64.

## 27: What is cross-attention?

Cross-attention is attention where the queries come from one sequence and the keys and values come from another. In an encoder-decoder model, the decoder's queries attend to the encoder's outputs. This lets the decoder pick the parts of the input that matter for the token it is about to produce.

## 28: What is the difference between self-attention and cross-attention?

In self-attention, queries, keys and values all come from the same sequence. In cross-attention, queries come from one sequence (usually the decoder) and keys and values come from another (usually the encoder). The math is the same. Only the source of the inputs changes.

## 29: Why are transformers faster to train than RNNs?

During training, the full target sequence is known in advance, so the model can compute attention for all positions in one large matrix operation. This uses GPU parallelism well. An RNN has to compute step t before step t+1, so it cannot use the same parallelism along the sequence axis.

## 30: What is dropout in a transformer?

Dropout randomly sets some activations to zero during training. It is a regularization method that reduces overfitting. Transformers usually apply dropout to the attention weights, to the output of each sub-layer, and sometimes to the embeddings. Dropout is turned off at inference time.

## 31: What is next-token prediction?

Next-token prediction is the training task for decoder-only language models. At each position, the model outputs a probability distribution over the vocabulary for the token that comes next. The training loss is the cross-entropy between that distribution and the true next token. The task needs no labels beyond the text itself.

## 32: What is a logit?

A logit is a raw, unnormalized score that the model outputs for each option. In a language model, the output layer produces one logit per vocabulary token. Softmax converts these logits into probabilities. Logits can be any real number, positive or negative.

## 33: How does the output layer produce a prediction?

The final hidden vector for each position is multiplied by an output matrix with one row per vocabulary item. This gives one logit per token. Softmax turns the logits into probabilities. Many models reuse the input embedding matrix for this step, which is called weight tying.

## 34: What is weight tying?

Weight tying means the output projection uses the same matrix as the input embedding table. It saves parameters, since the vocabulary matrix is often one of the largest in the model. It is common in smaller language models and in many encoder-decoder models.

## 35: What is a transformer block?

A transformer block is one repeated unit of the model. In a pre-norm decoder block, it normalizes the input, runs masked self-attention, adds the result back to the input, then normalizes again, runs the feed-forward network, and adds that result back. The model stacks many of these blocks, and the number of blocks is called the depth.

## 36: What does depth mean for a transformer?

Depth is the number of transformer blocks stacked in the model. More blocks let the model build more complex representations, but they also add parameters and make each forward pass slower. Models are often described by their depth, width (d_model) and number of heads.

## 37: Which activation function is commonly used in the feed-forward network?

The original transformer used ReLU. Many later models, including BERT and GPT-2, use GELU, which is a smooth version of ReLU. Newer decoder models often use SwiGLU, which combines a gated design with a sigmoid-weighted linear unit. The activation choice changes quality and parameter count a little, but the overall block stays the same.

## 38: How are the parameters of a transformer counted?

Most parameters are in the attention projections (query, key, value and output matrices) and the feed-forward matrices. The embedding table adds vocabulary size times d_model. As a rough rule, each block has about 12 times d_model squared parameters in the original design, since attention uses about 4 times d_model squared and the feed-forward network uses about 8 times d_model squared.

## 39: What is a padding mask?

A padding mask hides the extra tokens that were added to make all sequences in a batch the same length. Attention scores for padded positions are set to negative infinity, so real tokens never attend to padding. The loss is also usually ignored at padded positions.

## 40: What is the time complexity of self-attention?

For a sequence of length n and model dimension d, self-attention computes an n by n score matrix. Its time cost is about O(n squared times d), and its memory for the score matrix is O(n squared). The feed-forward network grows linearly with n. For long sequences, the attention term dominates.

## 41: Why is the attention matrix a memory problem?

The attention score matrix has one entry for each pair of tokens, so it has n squared entries for each head and each sequence in a batch. For a sequence of 32,000 tokens, that is over a billion entries per head per layer. Storing it for the backward pass is the main reason long-context training needs special kernels.

## 42: What does a sinusoidal positional encoding look like?

Each position gets a vector made of sine and cosine waves. The even dimensions use sine and the odd dimensions use cosine, and each pair of dimensions uses a different wavelength. Low dimensions change quickly with position and high dimensions change slowly. The pattern lets the model reason about relative offsets.

## 43: What is teacher forcing?

Teacher forcing is a training method where the decoder receives the true previous tokens as input, not its own predictions. It lets all positions be trained in parallel in one pass. At inference time the model must use its own outputs, so there can be a gap between training and generation behavior, which is called exposure bias.

## 44: What is the loss function for a language model?

The standard loss is cross-entropy over the vocabulary, averaged over all non-padded positions. For each position, it takes the negative log of the probability the model gave to the correct token. Lower loss means the model assigns higher probability to the true text.

## 45: What is perplexity?

Perplexity is the exponential of the average cross-entropy loss. It can be read as the average number of choices the model is unsure between at each position. Lower perplexity means the model predicts the text better. It is a common metric for comparing language models on the same test data.

## 46: What is the difference between training and inference in a transformer?

During training, the whole target sequence is processed in one parallel pass with a causal mask, and the weights are updated by backpropagation. During inference, the weights are fixed, and tokens are generated one at a time. Each step reuses cached keys and values from earlier steps so the work is not repeated.

## 47: What is pre-training and fine-tuning?

Pre-training trains a transformer on large amounts of unlabeled text, usually with next-token prediction or masked-token prediction. Fine-tuning then continues training on a smaller, task-specific dataset. The architecture does not change between the two stages. Only the data and the objective change.

## 48: What is a hidden state?

A hidden state is the vector that a token has after passing through a layer. In a transformer, each token has one hidden state per layer, and each layer refines it using attention and the feed-forward network. The final hidden state is the one used by the output layer.

## 49: What is an attention score matrix?

The attention score matrix holds the scores between every query and every key before softmax. Its rows index queries and its columns index keys. After scaling, masking and softmax it becomes the attention weight matrix. Each row sums to one.

## 50: What is an attention head's output?

Each head outputs a matrix with one row per token. Each row is the weighted sum of value vectors for that token in that head. The outputs of all heads are concatenated along the feature axis and projected by the output matrix, so the result has the model dimension again.

# Moderate Questions (51-100)

## 51: How would you write scaled dot-product attention in JavaScript?

The function computes Q times K transposed, divides by the square root of the head dimension, optionally applies a mask, runs softmax over each row, and multiplies the weights by V. Plain arrays are enough to show the idea. Real code uses tensors on a GPU.

```js
function matMul(a, b) {
  const cols = b[0].length;
  return a.map((row) => {
    const out = new Array(cols).fill(0);
    row.forEach((aik, k) => {
      for (let j = 0; j < cols; j++) out[j] += aik * b[k][j];
    });
    return out;
  });
}

function transpose(m) {
  return m[0].map((_, j) => m.map((row) => row[j]));
}

function softmax(values) {
  const max = Math.max(...values);
  const exps = values.map((v) => Math.exp(v - max));
  const sum = exps.reduce((a, b) => a + b, 0);
  return exps.map((e) => e / sum);
}

// mask[i][j] === true means query i may attend to key j.
function scaledDotProductAttention(Q, K, V, mask = null) {
  const dk = Q[0].length;
  const scores = matMul(Q, transpose(K)).map((row) =>
    row.map((s) => s / Math.sqrt(dk)),
  );
  const masked = mask
    ? scores.map((row, i) => row.map((s, j) => (mask[i][j] ? s : -Infinity)))
    : scores;
  const weights = masked.map(softmax);
  return matMul(weights, V);
}

const Q = [
  [1, 0],
  [0, 1],
];
const K = [
  [1, 0],
  [0, 1],
  [1, 1],
];
const V = [
  [1, 2],
  [3, 4],
  [5, 6],
];
console.log(
  scaledDotProductAttention(Q, K, V).map((r) => r.map((v) => v.toFixed(3))),
);
// [ [ '3.000', '4.000' ], [ '3.407', '4.407' ] ]
```

## 52: Why do we need a causal mask during training when the full target is known?

Without a mask, position 3 could read the token at position 4 while predicting position 4, which is cheating. The model would learn to copy the answer and would fail at generation time, when future tokens do not exist. The causal mask lets training run in parallel and still keeps each prediction honest.

## 53: How do you apply a causal mask in the attention function?

Build a lower-triangular boolean matrix and pass it to the attention function. Scores at masked positions become negative infinity before softmax, so their weights are exactly zero. In a real implementation, the mask is usually added to the scores as a large negative bias instead of a branch.

```js
function causalMask(n) {
  return Array.from({ length: n }, (_, i) =>
    Array.from({ length: n }, (_, j) => j <= i),
  );
}

// Uses scaledDotProductAttention from the answer to question 51.
const X = [
  [1, 0],
  [0, 1],
  [1, 1],
];
const out = scaledDotProductAttention(X, X, X, causalMask(3));
// The first row can only see itself, so it equals X[0].
console.log(out[0]); // [ 1, 0 ]
```

## 54: How would you compute sinusoidal positional encodings?

For position pos and dimension i, the even index uses sin(pos / 10000^(2k/d)) and the odd index uses cos with the same angle, where k is the pair index. The result is a matrix with one row per position. The values are fixed, so the function has no learned parameters.

```js
function sinusoidalPositionalEncoding(seqLen, dModel) {
  const table = [];
  for (let pos = 0; pos < seqLen; pos++) {
    const row = [];
    for (let i = 0; i < dModel; i++) {
      const pairIndex = Math.floor(i / 2);
      const angle = pos / Math.pow(10000, (2 * pairIndex) / dModel);
      row.push(i % 2 === 0 ? Math.sin(angle) : Math.cos(angle));
    }
    table.push(row);
  }
  return table;
}

const pe = sinusoidalPositionalEncoding(4, 8);
console.log(pe[0]); // position 0: sin(0) = 0 and cos(0) = 1 alternate
```

## 55: How does layer normalization differ from batch normalization?

Layer normalization computes mean and variance across the features of one token. Batch normalization computes them across the batch for each feature. Layer normalization does not depend on batch size and works the same for one sequence at inference time, which is why transformers use it.

## 56: How does RMSNorm differ from LayerNorm?

RMSNorm skips the mean subtraction and only divides each vector by its root mean square, then applies a gain. It has no bias term. This cuts a little compute and works about as well in practice. Many current decoder models such as Llama use RMSNorm.

```js
function rmsNorm(x, gain, eps = 1e-5) {
  const meanSquare = x.reduce((a, v) => a + v * v, 0) / x.length;
  return x.map((v, i) => (gain[i] * v) / Math.sqrt(meanSquare + eps));
}

console.log(rmsNorm([1, 2, 3, 4], [1, 1, 1, 1]).map((v) => v.toFixed(3)));
// [ '0.365', '0.730', '1.095', '1.461' ]
```

## 57: What is the difference between pre-norm and post-norm?

In post-norm, as in the original transformer, normalization runs after the residual addition: x = LN(x + sublayer(x)). In pre-norm, normalization runs on the input of the sub-layer: x = x + sublayer(LN(x)). Most modern models use pre-norm. The residual path stays unnormalized, which changes how gradients flow.

## 58: Why is pre-norm easier to train than post-norm?

With pre-norm, the residual stream is a clean sum of sub-layer outputs, so gradients reach early layers without passing through a normalization at every block. Post-norm can need a learning rate warmup and careful tuning to avoid unstable early training. Pre-norm can be less stable at the very end of the stack, so some models add a final normalization.

## 59: What is GELU and why is it used?

GELU is the Gaussian Error Linear Unit. It multiplies the input by the probability that a standard normal variable is less than the input. It is smooth, unlike ReLU, and gives small negative outputs for negative inputs. Many models use the tanh approximation below.

```js
function gelu(x) {
  return (
    0.5 * x * (1 + Math.tanh(Math.sqrt(2 / Math.PI) * (x + 0.044715 * x ** 3)))
  );
}
```

## 60: What is SwiGLU?

SwiGLU is a gated feed-forward activation. The input is projected twice, once to a gate and once to a plain "up" vector. The gate is passed through SiLU (also called Swish), then multiplied by the up vector, and a final matrix projects back down. It usually gives better quality than GELU at the same compute budget.

```js
const silu = (x) => x / (1 + Math.exp(-x));

// gate and up are the two projected vectors for one token.
function swiglu(gate, up) {
  return gate.map((g, i) => silu(g) * up[i]);
}

console.log(swiglu([1, -1], [2, 3]).map((v) => v.toFixed(3)));
// [ '1.462', '-0.807' ]
```

## 61: Why do feed-forward blocks usually expand the width by four times?

The classic design uses a hidden size four times d_model, which gives the feed-forward block most of the model's parameters. The expansion gives the model room to compute non-linear features for each token. Gated designs such as SwiGLU use a smaller hidden size (often around 8/3 of d_model) to keep the parameter count similar, because the gate adds a third matrix.

## 62: How does multi-head attention split the model dimension?

The model dimension is divided evenly among the heads. Each head works on a slice of the features, with its own projections. The split is a reshape: a sequence of length n and width d becomes h heads of length n and width d/h.

```js
// x is a sequence: an array of rows, each row has dModel values.
function splitHeads(x, numHeads) {
  const headDim = x[0].length / numHeads;
  return Array.from({ length: numHeads }, (_, h) =>
    x.map((row) => row.slice(h * headDim, (h + 1) * headDim)),
  );
}

const x = [
  [1, 2, 3, 4],
  [5, 6, 7, 8],
];
console.log(splitHeads(x, 2));
// [ [ [ 1, 2 ], [ 5, 6 ] ], [ [ 3, 4 ], [ 7, 8 ] ] ]
```

## 63: What is the output projection in multi-head attention?

After the heads are concatenated, a final matrix W_O mixes the information from all heads and maps the result back to the model dimension. Without this step, each head's output would stay in its own slice of features, and the heads could not combine their findings.

## 64: Why do batches need padding masks?

Sequences in a batch have different lengths, so shorter ones are padded to the longest length. The padding positions carry no meaning. A padding mask stops real tokens from attending to them, and the loss ignores their targets. Without the mask, the model would learn from fake tokens and outputs would change depending on what else is in the batch.

## 65: How does the causal mask behave in training and in generation?

In training, the mask is a full lower-triangular matrix applied to all positions at once. In generation, there is only one new query per step. That query can see all cached keys, which are all in the past, so the explicit mask is often unnecessary. The rule is the same in both cases: a position never reads the future.

## 66: What is the residual stream?

The residual stream is the running vector for each token that flows through the whole model. Each attention and feed-forward sub-layer reads from the stream and writes its result back by adding to it. Many interpretability methods view the model as many small reads and writes on this shared stream.

## 67: How many parameters does a self-attention layer have?

With d_model d and no biases, the query, key, value and output matrices each have d times d weights, so the total is about 4 times d squared. If the key and value projections use fewer heads (as in grouped-query attention), the key and value matrices are smaller. Biases add a little more.

## 68: What is the difference between absolute and relative position encodings?

Absolute encodings give each position its own vector, so the model learns what position 5 means. Relative encodings describe how far apart two tokens are, for example "3 tokens before". Relative methods often generalize better to lengths not seen in training, because the distances are reused across the sequence.

## 69: What is a learned positional embedding and what is its limit?

A learned positional embedding is a table with one trainable vector per position, up to a maximum length. It works well within the training length. It has no values for positions beyond that maximum, so the model cannot read longer inputs without changes. BERT and GPT-2 use this approach.

## 70: What is ALiBi?

ALiBi (Attention with Linear Biases) adds a penalty to attention scores that grows with the distance between the query and the key. Each head has its own slope. It does not add position vectors to the input. ALiBi was designed to let models run on longer sequences than they were trained on.

## 71: How does RoPE encode position?

Rotary position embedding (RoPE) rotates pairs of dimensions in the query and key vectors by an angle that depends on the token's position. Different pairs rotate at different speeds. Because the rotation is applied before the dot product, the score depends on the relative position of the two tokens. Here is a small function that rotates one vector:

```js
// vec has an even length. Each pair (vec[i], vec[i + 1]) is rotated by an angle.
function applyRope(vec, pos, base = 10000) {
  const out = new Array(vec.length);
  for (let i = 0; i < vec.length; i += 2) {
    const theta = pos / Math.pow(base, i / vec.length);
    const c = Math.cos(theta);
    const s = Math.sin(theta);
    out[i] = vec[i] * c - vec[i + 1] * s;
    out[i + 1] = vec[i] * s + vec[i + 1] * c;
  }
  return out;
}

const q = applyRope([1, 0, 1, 0], 3);
console.log(q.map((v) => v.toFixed(3)));
```

## 72: Why does RoPE make attention depend on relative distance?

A rotation by angle a at position m and a rotation by angle b at position n have a dot product that depends only on the difference (m minus n). So if you rotate the query by its position and the key by its position, the score is a function of the distance between them. The absolute positions cancel out.

## 73: How do models extend the context length beyond what they were trained on?

Common methods rescale the RoPE positions so that new positions fall inside the trained range, which is called position interpolation. NTK-aware scaling changes the base frequency so that the high-frequency dimensions keep their detail. YaRN combines these ideas with a temperature change in attention. In each case, the model usually needs a short extra fine-tuning phase to recover quality.

## 74: What is the KV cache?

The KV cache stores the keys and values of all earlier tokens for each layer and head. When a new token is generated, the model computes only its query, key and value, appends the key and value to the cache, and attends to the cache. This avoids recomputing the whole prefix at each step, so the work per new token is roughly linear in the length so far.

## 75: How much memory does a KV cache use?

For each token, the cache stores two vectors (keys and values) per layer, per key-value head. The formula is 2 times layers times kv heads times head dimension times bytes per value, multiplied by the sequence length and the batch size. For a model with 32 layers, 32 KV heads, head dimension 128 and fp16 values, one token needs 512 KiB, and a 4,096-token sequence needs 2 GiB.

## 76: What is multi-query attention (MQA)?

Multi-query attention keeps many query heads but uses a single key head and a single value head shared by all of them. The main benefit is a much smaller KV cache, since only one key and value set is stored per layer. The model quality drops a little compared with full multi-head attention, and training needs care.

## 77: What is grouped-query attention (GQA)?

Grouped-query attention sits between multi-head and multi-query attention. The query heads are split into groups, and each group shares one key head and one value head. Llama 2 70B and Llama 3 use GQA. It keeps most of the quality of multi-head attention while cutting the KV cache by the group factor.

## 78: What is the trade-off of MQA and GQA?

Both reduce memory use in the KV cache, which speeds up decoding and allows larger batches or longer contexts. The cost is less capacity for different attention patterns per head. GQA is usually the better choice because it keeps more heads, and it can be made from an existing multi-head checkpoint with a short extra training phase.

## 79: What is sliding window attention?

Sliding window attention lets each token attend only to a fixed number of recent tokens. This makes the cost per token constant instead of growing with the full length. Information still flows across longer distances because each layer passes information forward, so after several layers a token can indirectly see far back. Mistral 7B used this design.

## 80: What are the prefill and decode phases of inference?

During prefill, the model processes the whole prompt at once, computes the keys and values for every prompt token, and stores them in the KV cache. This phase is compute heavy and runs in parallel. During decode, the model generates one token at a time, reads the cache, and appends one new key and value per step. This phase is sequential.

## 81: Why is the decode phase usually memory bound?

Each decode step does little arithmetic for each weight and cache entry it reads. The GPU spends most of its time moving the model weights and the KV cache from memory. The arithmetic units sit idle. This is why batching many requests together improves throughput, since the same weights serve many tokens at once.

## 82: What is the difference between greedy decoding and sampling?

Greedy decoding always picks the token with the highest probability. It is deterministic but can produce repetitive text. Sampling picks a token at random according to the probabilities, which adds variety. Most chat systems use sampling with some control such as temperature, top-k or top-p.

## 83: What does temperature do to the output distribution?

Temperature divides the logits before softmax. A temperature below one makes the distribution sharper, so the top tokens get more weight. A temperature above one flattens it. A temperature of zero is treated as greedy decoding in most APIs.

```js
function softmax(values) {
  const max = Math.max(...values);
  const exps = values.map((v) => Math.exp(v - max));
  const sum = exps.reduce((a, b) => a + b, 0);
  return exps.map((e) => e / sum);
}

function softmaxWithTemperature(logits, temperature) {
  return softmax(logits.map((l) => l / temperature));
}

const logits = [2, 1, 0];
console.log(softmaxWithTemperature(logits, 1).map((p) => p.toFixed(3)));
// [ '0.665', '0.245', '0.090' ]
console.log(softmaxWithTemperature(logits, 0.5).map((p) => p.toFixed(3)));
// [ '0.867', '0.117', '0.016' ]
```

## 84: What are top-k and top-p sampling?

Top-k keeps only the k most likely tokens, sets the rest to zero probability, renormalizes and samples. Top-p (also called nucleus sampling) keeps the smallest set of tokens whose probabilities add up to at least p. Top-p adapts to how confident the model is at each step, while top-k uses a fixed size.

## 85: Why do transformers use a learning rate warmup?

At the start of training, the weights are random, and the gradients can be large and noisy. Using a full learning rate right away can make training diverge, especially with post-norm blocks and Adam. Warmup increases the learning rate linearly over the first few thousand steps, then a decay schedule takes over.

## 86: What is mixed precision training and why is it used for transformers?

Mixed precision stores weights and computes matrix multiplications in a lower precision such as bf16 or fp16, while keeping a master copy of the weights and some reductions in fp32. It halves memory for activations and uses faster tensor cores. bf16 has the same exponent range as fp32, so it usually avoids the overflow that fp16 can hit in attention.

## 87: Where is attention dropout applied?

Attention dropout is applied to the softmax weights, before they multiply the values. It randomly removes some attention links during training. Many large models skip it because the training data is so large that overfitting is not the main problem. It is still common in smaller models.

## 88: What is sequence packing?

Sequence packing puts several short sequences end to end into one long row, instead of padding each one to the same length. A mask keeps attention inside each original sequence. This wastes less compute on padding tokens and speeds up training on datasets with uneven lengths.

## 89: What is cached in an encoder-decoder model during generation?

The encoder runs once on the input, and its output is reused for every decoding step. The cross-attention keys and values are computed from the encoder output once and cached. The decoder also keeps its own self-attention KV cache for the tokens it has generated so far.

## 90: What causes NaN values in attention, and how do you fix them?

NaN appears when a row of scores is entirely masked, for example a padded query with no allowed keys. Softmax then computes negative infinity minus negative infinity, which is NaN. Fix it by allowing at least one key per row, or by replacing the output of fully masked rows with zeros after the softmax.

```js
const scores = [-Infinity, -Infinity];
const max = Math.max(...scores); // -Infinity
console.log(scores.map((s) => s - max)); // [ NaN, NaN ]
```

## 91: What is an attention sink?

An attention sink is the pattern where many heads put a large share of their attention on the first few tokens of a sequence, even when those tokens carry little meaning. The model uses them as a place to park attention weight. StreamingLLM keeps the key and value entries of these first tokens plus a recent window, which lets the model run on very long streams.

## 92: Why are biases often removed from transformer linear layers?

Removing biases from the attention and feed-forward projections saves a small number of parameters and simplifies the model. Recent models such as Llama use bias-free linear layers. Results are similar in practice, because the layer norms and the residual stream already provide offsets.

## 93: How do you measure transformer inference speed?

The common metrics are time to first token (TTFT), which is the prefill latency, and time per output token (TPOT), which is the decode latency per generated token. Throughput is measured in tokens per second across all requests. Measure them separately, because prefill and decode have different bottlenecks.

## 94: Why are the output projections of residual blocks scaled down at initialization?

Each residual block adds its output to the stream, so the variance of the stream grows with depth. GPT-2 scaled the weights of the residual output projections by 1 over the square root of the number of residual layers at initialization. This keeps the stream variance from growing too much at the start of training.

## 95: How does depth compare with width for a fixed parameter budget?

Deeper models can compose more steps of computation, while wider models have more features per token and can run more efficiently on GPUs. Scaling studies suggest a broad range of depth and width works well. Very shallow models struggle with multi-step reasoning, and very narrow ones lose capacity.

## 96: How would you test that your own attention implementation is correct?

Write a naive version with plain loops and compare it with the optimized version on random small inputs, using a tolerance for floating point error. Test with and without masks, with different head counts and with padded rows. Check that the output rows sum to the expected attention weights, and check a case where the answer is known, such as a single token.

## 97: When would you choose an encoder-decoder model over a decoder-only model?

Encoder-decoder models are a good fit when the input and output are clearly separate, such as translation or summarization of long documents, and when the input can be encoded once and reused. Decoder-only models are simpler, scale well with data, and handle many tasks through prompting. Today most large general models are decoder-only.

## 98: How does a classifier get a single vector from a transformer?

The common options are mean pooling over the token outputs, using the output of a special first token (such as the [CLS] token in BERT), or using the last token's output in a decoder-only model. A linear layer then maps that vector to the class scores. Mean pooling often works well when the input has no clear summary token.

## 99: What is label smoothing and is it used for language models?

Label smoothing replaces the one-hot target with a mix of the true token and a small uniform probability over the vocabulary. It stops the model from becoming too confident. It is common in machine translation and some encoder models. Many large language models train without it.

## 100: What does the final layer normalization do before the output layer?

Most pre-norm transformers apply one more normalization to the residual stream after the last block. Without it, the stream's scale can grow with depth, which makes the logits large and unstable. The final normalization gives the output layer inputs with a consistent scale.

# Advanced Questions (101-150)

## 101: What is the memory cost of standard attention compared with FlashAttention?

Standard attention materializes the full n by n score matrix and the weights in GPU high-bandwidth memory (HBM), so the extra memory grows with n squared per head. FlashAttention never writes that matrix to HBM. Its extra memory is linear in n, and the total number of reads and writes to HBM is much lower. The arithmetic is still about the same, but the wall-clock time improves because the kernel is limited by memory traffic.

## 102: How does FlashAttention compute exact attention without the full matrix?

It splits Q, K and V into blocks that fit in fast on-chip SRAM. For each block of queries, it loops over blocks of keys and values, computes partial scores, and updates a running output. Because softmax needs the row maximum and sum, it uses the online softmax trick to correct earlier partial results when a new block raises the maximum. The result is exact, not an approximation.

## 103: What changed in FlashAttention-2 and FlashAttention-3?

FlashAttention-2 reduced non-matmul work, parallelized across the sequence dimension as well as batch and heads, and split work between warps better. It reached a large part of the peak throughput on Ampere GPUs. FlashAttention-3 targets Hopper GPUs and uses asynchronous data movement, overlaps matrix multiplies with softmax, and supports low-precision formats such as FP8. Both keep the same exact-attention results.

## 104: How does the online softmax work? Show a one-pass version.

The algorithm keeps a running maximum and a running sum of exponentials. When a new value is larger than the current maximum, the old sum is scaled down by the difference of the two maxima. At the end, one pass gives the same result as the two-pass softmax.

```js
function onlineSoftmax(values) {
  let max = -Infinity;
  let sum = 0;
  for (const v of values) {
    const newMax = Math.max(max, v);
    sum = sum * Math.exp(max - newMax) + Math.exp(v - newMax);
    max = newMax;
  }
  return values.map((v) => Math.exp(v - max) / sum);
}

console.log(onlineSoftmax([1, 2, 3]).map((p) => p.toFixed(4)));
// [ '0.0900', '0.2447', '0.6652' ]
```

## 105: Why does FlashAttention recompute attention in the backward pass?

Storing the attention matrix for backpropagation would bring back the memory problem. FlashAttention saves only the output and a small per-row statistic (the log-sum-exp). During the backward pass it recomputes the blocks of scores it needs. The extra arithmetic is cheap compared with the cost of moving the matrix in and out of HBM.

## 106: What is PagedAttention?

PagedAttention is the memory manager used by vLLM. It splits the KV cache into fixed-size blocks, similar to virtual memory pages, and keeps a block table for each request. Blocks do not need to be contiguous, so memory is not wasted on reserved space for sequences that have not grown yet. Blocks can also be shared between requests with the same prefix.

## 107: How does continuous batching interact with the KV cache?

Continuous batching adds new requests into the running batch at each decoding step, instead of waiting for the whole batch to finish. Finished requests free their KV blocks at once. The scheduler must track memory for every running request, and it may preempt or swap a request when the cache is full. This raises GPU utilization for serving.

## 108: What is speculative decoding?

A small, fast draft model proposes several tokens ahead. The large target model checks all of them in one parallel forward pass. Tokens that match what the target would have produced are accepted, and the first mismatch is replaced with the target's own token. The output distribution stays the same as sampling from the target alone, and latency drops when many draft tokens are accepted.

## 109: What are neural scaling laws?

Scaling laws describe how loss falls as a power law with more parameters, more training tokens and more compute. The 2020 work by Kaplan and colleagues found smooth trends across several orders of magnitude. These laws help plan training budgets and predict results before a large run.

## 110: What did the Chinchilla paper change about scaling?

The 2022 Chinchilla study by Hoffmann and colleagues found that many large models were undertrained. For a fixed compute budget, the number of training tokens should grow about as fast as the number of parameters. A common rule of thumb from that work is about 20 training tokens per parameter.

## 111: How do you estimate the compute for training and inference?

A forward pass costs about 2 FLOPs per parameter per token, and training (forward plus backward) costs about 6 FLOPs per parameter per token. These are rough estimates that ignore attention cost at long lengths and the embedding details.

```js
// Rough dense-transformer training compute: about 6 FLOPs per parameter per token.
function trainingFlops(params, tokens) {
  return 6 * params * tokens;
}

function inferenceFlopsPerToken(params) {
  return 2 * params;
}

console.log(trainingFlops(7e9, 1e12).toExponential(2)); // 4.20e+22
console.log(inferenceFlopsPerToken(7e9)); // 14000000000
```

## 112: What is attention logit soft-capping?

Soft-capping passes the attention logits through a smooth function such as cap times tanh(logit divided by cap). Large scores are bounded, which keeps the softmax stable during training and at long contexts. Gemma 2 used this technique together with a cap on the final output logits.

## 113: What is QK-norm and why do some models use it?

QK-norm applies a normalization (usually RMSNorm) to the query and key vectors of each head before the dot product. This bounds the size of the attention logits and prevents the attention entropy from collapsing. Models trained at large scale use it to reduce loss spikes, especially with high learning rates. Vision transformers and several recent language models use it.

## 114: What causes loss spikes in transformer training and how do teams reduce them?

Spikes often come from attention logits or output logits growing too large, from bad batches or from high learning rates. Common mitigations are QK-norm, logit caps, a z-loss term that penalizes the log of the softmax normalizer, lower learning rates, gradient clipping and skipping bad batches. Monitoring the maximum attention logit helps find the cause early.

## 115: Why do ALiBi-style biases extrapolate to longer sequences?

ALiBi adds a penalty that is linear in the distance, so the bias for any distance follows the same rule, even if that distance never appeared in training. The model learns how to weigh recent tokens against older ones from the slopes. Position embeddings have no such rule, because their values for unseen positions are undefined.

## 116: Why is int8 quantization of activations hard in large transformers?

Above a certain size, some hidden dimensions have very large values in every token, called outlier features. A single per-tensor scale then wastes the precision of all other values. LLM.int8() handles this by keeping the outlier dimensions in fp16 and running the rest in int8. Other methods rotate or smooth the activations first.

## 117: What is weight-only quantization for serving?

Weight-only quantization stores the weights in 4-bit or 8-bit form and dequantizes them on the fly, while activations stay in fp16 or bf16. Decode is memory bound, so reading smaller weights speeds up each step. It is a common choice for local and cloud inference when quality needs to stay close to the original.

## 118: How does tensor parallelism split a transformer block?

Megatron-style tensor parallelism splits the query, key and value projections by heads, so each GPU computes some heads. The output projection then combines partial results with an all-reduce. The feed-forward block splits the first matrix by columns and the second by rows, so only one all-reduce is needed per sub-layer. This requires fast links between GPUs.

## 119: What is the pipeline bubble in pipeline parallelism?

Pipeline parallelism assigns groups of layers to different devices. With p stages and m micro-batches, the first and last stages sit idle while the pipeline fills and drains. The idle fraction is roughly (p minus 1) divided by (m plus p minus 1), so more micro-batches reduce the bubble.

## 120: How does context parallelism or Ring Attention handle very long sequences?

The sequence is split into chunks, and each device holds the queries and the keys and values for its chunk. Devices pass key and value blocks around a ring, and each device computes its partial attention with the online softmax. The total memory per device drops with the number of devices, and communication overlaps with computation.

## 121: What is activation checkpointing?

Activation checkpointing stores only some layer inputs during the forward pass and recomputes the other activations during the backward pass. It trades extra compute, usually about one more forward pass, for a large cut in activation memory. It is often combined with FlashAttention, which already recomputes attention blocks.

## 122: Why is post-norm harder to train at depth?

Xiong and colleagues showed that in post-norm transformers, the gradients near the output layers at initialization are large, and the gradient scale depends on the layer position. A warmup phase is needed to keep training stable. With pre-norm, the gradient norms stay more uniform across layers, so warmup can be shorter.

## 123: What is multi-head latent attention (MLA)?

MLA, introduced in DeepSeek-V2, compresses the keys and values of each token into a small latent vector and stores only that vector in the cache. The full keys and values are rebuilt from the latent when needed. This gives a KV cache much smaller than GQA at a similar quality level, at the cost of some extra compute per step.

## 124: What sparse attention patterns do Longformer and BigBird use?

Longformer combines a sliding window with a few global tokens that attend to the whole sequence. BigBird adds random connections to the window and global pattern. Both reduce the cost from n squared to about linear in n. They are useful for long documents, but most recent large models still use dense attention with efficient kernels.

## 125: Why is linear attention not the default in large language models?

Linear attention replaces the softmax with a kernel feature map, so the cost is linear in sequence length, and the state can be updated like an RNN. It loses the sharp, content-based recall that softmax gives. On many language tasks, especially those that need exact recall of earlier tokens, softmax attention still has better quality for the same compute.

## 126: How would you plan memory for serving a 70B model with a 128k context on eight 80 GB GPUs?

First, the weights. A 70B model in fp16 needs about 140 GB, so it is split across the GPUs with tensor parallelism. For the cache, a Llama-style 70B model has 80 layers, 8 KV heads (GQA) and head dimension 128. That is about 320 KiB per token in fp16, so one 128k-token sequence needs about 40 GiB. The memory left after weights and activations is only enough for roughly ten full-length sequences, so the design would use KV quantization, paged blocks, or a shorter maximum length per request.

## 127: What is the "lost in the middle" effect?

Studies found that many models use information at the start and end of a long context better than information in the middle. Accuracy on a question can drop when the answer sits in the middle of a long prompt. Attention capacity is spread over many tokens, and training data may favor the beginning and end of documents. Retrieval ordering and shorter contexts help in practice.

## 128: Can you use attention weights to explain a model's decision?

Attention weights show where information flows, but they do not fully explain the output. The value vectors, the feed-forward layers and the residual stream all change the result. High attention to a token does not prove that the token caused the prediction. Methods such as attribution, probing and activation patching give stronger evidence, though each has limits.

## 129: What can a transformer not do well, based on theory?

Research with simplified models shows limits. With fixed depth and no intermediate steps, a transformer finds some tasks hard, such as parity over long inputs or tasks that need many serial steps. Chain-of-thought gives the model more sequential computation, which is one reason it helps on multi-step problems. These results depend on assumptions about precision and model size, so they are a guide, not a proof about real systems.

## 130: How does the KV cache compare between multi-head attention and GQA?

Suppose the model has 32 query heads, 128 head dimension and 32 layers. Multi-head attention stores 32 key heads and 32 value heads per layer. With 8 KV heads in GQA, the cache is four times smaller for the same context length. The query side is unchanged, so the compute of the attention scores is nearly the same.

## 131: How would you choose the number of heads and the head dimension?

A common choice keeps the head dimension at 64 or 128, which suits GPU kernels, and sets the head count as d_model divided by that size. For inference cost, the number of KV heads matters more than the query head count, so GQA is often chosen with a group size of 4 or 8. The choice should be tested on the target tasks, because small models can be sensitive to very few heads.

## 132: A model repeats the same phrase in long outputs. How do you diagnose it?

First check the decoding settings: greedy decoding and a low temperature often cause loops, so try sampling or a repetition penalty. Then check the prompt for patterns the model copies. If the problem stays, check the training data for repeated text, and check the model's logits for very flat or very peaked distributions. Finally, test with the same prompts on a reference implementation to rule out bugs in the serving code.

## 133: What is chunked prefill and why does it help?

Chunked prefill splits a long prompt into chunks and mixes them with decode steps of other requests. Without it, one very long prompt can block all other requests for a long time. The total work is the same, but time to first token and inter-token latency for other users become more stable.

## 134: What are induction heads?

Induction heads are a pair of attention heads found in trained models. The first head copies information about the previous token into each position. The second head looks for an earlier occurrence of the current token and attends to the token that followed it. Together they let the model continue repeated patterns, such as copying a name seen earlier. Researchers see them as a core mechanism for in-context learning.

## 135: What is prefix caching?

Prefix caching reuses the KV cache of a shared prompt prefix across requests, such as a long system prompt or a document that many users query. The server hashes blocks of token ids and looks up matching blocks before running prefill. Only the new suffix is computed. This cuts latency and compute when many requests share the same beginning.

## 136: Why can attention overflow in fp16, and how do you prevent it?

The score matrix can contain values larger than the fp16 range, especially with large activations or long sequences. Scaling the queries before the dot product keeps values smaller. Kernels usually accumulate the dot products and the softmax in fp32 and only store the result in fp16 or bf16. Monitoring the maximum logit during training helps catch the problem early.

## 137: How does a causal attention kernel avoid wasted work?

With a causal mask, roughly half of the score blocks lie entirely above the diagonal and are always zero. An efficient kernel skips these blocks instead of computing and masking them. Only the blocks on and below the diagonal are processed, and only the diagonal blocks need the element-level mask. This saves about half the work for long sequences.

## 138: How do hybrid models that mix attention with state space layers work?

State space models such as Mamba process a sequence with a recurrent state whose cost is linear in length and whose memory does not grow with context. Hybrid models such as Jamba interleave a few attention layers with many state space layers. The attention layers handle precise recall, and the state space layers keep the cost low. The trade-off depends on the mix ratio and on how much exact recall the task needs.

## 139: Why did the original transformer multiply the embeddings by the square root of d_model?

The embedding values are initialized with a small variance, which makes them much smaller than the positional encodings. Multiplying by sqrt(d_model) brings the token signal up to a similar scale as the positional signal. Modern models often handle this scaling through initialization and normalization, so the factor is not always needed.

## 140: How does vocabulary size affect the cost of a transformer?

The output layer computes one logit for each vocabulary item, so its cost per token is d_model times the vocabulary size. For large vocabularies, this output projection can be a noticeable share of the compute and memory, especially for small models. Large vocabularies also make the softmax and the loss more expensive. Tokenizer choice therefore affects both compute and quality.

## 141: A model seems to ignore its context. How would you debug it?

Start by checking the input the model actually receives, including the chat template, truncation and any special tokens that the prompt builder may have dropped. Then check the attention mask and the position ids, since a wrong mask can hide the context. Test with a simple needle-in-a-haystack prompt to see at what length it fails. Finally compare outputs with and without the context to measure how much it changes the answer.

## 142: What are the trade-offs between bf16 and fp8 for transformer training and serving?

fp8 halves the memory and can double matrix throughput on supported GPUs, compared with bf16. It has much less precision, so it needs per-tensor or per-block scaling and careful handling of outliers. bf16 is simpler and more stable for training. Many teams train in bf16 and use fp8 for matrix multiplies or for serving once quality is confirmed on their tasks.

## 143: How do you mask the loss on the prompt during instruction fine-tuning?

Set the labels of the prompt tokens to an ignore value, so the loss is computed only on the response tokens. The model still reads the prompt through attention, but it is not trained to predict the user's text. The common ignore value in PyTorch-style training code is -100.

```js
// inputIds: token ids for prompt followed by response.
// promptLength: how many leading tokens belong to the prompt.
function buildLabels(inputIds, promptLength) {
  const IGNORE_INDEX = -100;
  return inputIds.map((id, i) => (i < promptLength ? IGNORE_INDEX : id));
}

console.log(buildLabels([11, 12, 13, 14], 2)); // [ -100, -100, 13, 14 ]
```

## 144: How does attention work when several documents are packed into one row?

Each document must not attend to the others. A block-diagonal mask (or a variable-length attention kernel that takes sequence boundaries) keeps attention inside each document. Position ids are reset at each document start, so each document sees positions from zero. Without these steps, the model would learn cross-document links that do not exist at inference time.

## 145: How does a vision transformer use the same blocks as a language model?

A vision transformer splits an image into fixed-size patches, flattens each patch and projects it to d_model with a linear layer. The patches then act like tokens, with positional information added, and go through the same encoder blocks. A class token or pooling gives an image-level output. The attention is usually bidirectional, since the whole image is available at once.

## 146: Why do transformers scale better than RNNs with data and compute?

Training is parallel over the sequence, so the hardware is well used. The path length between any two tokens is one attention step, so information and gradients do not decay across long distances. Attention and matrix multiplies map well to GPUs and accelerators. These properties made it practical to train very large models on very large datasets.

## 147: What is KV cache eviction and when is it used?

When the cache is too large, eviction removes some entries and keeps the rest. Methods such as H2O keep tokens with high accumulated attention, along with recent tokens and the attention sink. Eviction saves memory and keeps decoding fast, but it can drop facts the model later needs. It is a trade-off between memory and quality that should be measured on long-context tasks.

## 148: How would you evaluate a model's long-context ability?

Simple needle-in-a-haystack tests check whether the model can find one fact at different depths and lengths. Multi-document question answering and long summarization test more realistic use. Evaluate at several lengths, at several depths in the context, and with the answer placed in different positions. Scores can look good on synthetic tests but drop on real tasks, so both kinds of test are useful.

## 149: When would you not use a transformer?

Transformers are a poor fit when the input is extremely long and must be processed at a fixed cost, such as streaming audio or sensor data on small devices. They can also be too heavy for tiny models on limited hardware. For simple tabular data or small datasets, classical models often work better and are cheaper. A transformer is a strong default for text, code and mixed sequence tasks with enough data and compute.

## 150: What are the main limitations of the transformer architecture and what alternatives are being studied?

The main limits are quadratic attention cost, the growing KV cache during generation, and weaker recall of details in very long contexts. Research directions include sparse and sliding attention, linear attention and state space models, hybrid stacks that mix both, memory compression such as MLA, and retrieval that keeps the context short. Most production systems still use dense transformers with efficient kernels and caching, because the combination is proven and well supported.
