# Prompt Tuning: Scale-dependent soft prompting

**Date**: April 18, 2021  
**Institution**: Google Research  
**Original Paper**: [The Power of Scale for Parameter-Efficient Prompt Tuning](https://arxiv.org/abs/2104.08691) [[PDF](../papers/2104.08691.pdf)]

## Algorithm

Prompt Tuning addressed parameter-efficient adaptation of large frozen language models by learning "soft prompts" - continuous vectors prepended to input embeddings. This simplification of prefix-tuning applied only to input embeddings, using standard gradient descent on continuous prompt embeddings with scale-dependent effectiveness.

Key insight: Performance scales with model size - the gap to fine-tuning closes at billion+ parameter models. The method achieved matching fine-tuning performance on large models while tuning <0.01% of parameters, significantly outperforming GPT-3 few-shot learning.

Technical approach: Standard gradient descent optimization on continuous embedding space with robust prompt ensembling capabilities, though requiring very large models for competitive performance.

## Comparison with Other Work

Prompt Tuning simplifies Prefix-Tuning by applying continuous prompts only to input embeddings rather than all layers. Unlike discrete methods like AutoPrompt and PET, it works in continuous space and doesn't require discrete token optimization. Compared to APE and OPRO which use LLMs as optimizers, Prompt Tuning uses direct gradient-based optimization. It's more parameter-efficient than Prefix-Tuning and full fine-tuning but requires larger models to be effective. Unlike reinforcement learning methods like RLPrompt, it uses standard supervised learning rather than reward-based optimization. The scale-dependent effectiveness distinguishes it from methods that work well across all model sizes.