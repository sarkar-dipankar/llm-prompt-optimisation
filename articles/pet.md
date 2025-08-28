# Pattern-Exploiting Training (PET): Template-based foundations

**Date**: January 21, 2020 (arXiv), April 2021 (EACL)  
**Institution**: LMU Munich  
**Original Paper**: [Exploiting Cloze Questions for Few Shot Text Classification and Natural Language Inference](https://arxiv.org/abs/2001.07676) [[PDF](../papers/2001.07676.pdf)]

## Algorithm

PET addressed the challenge of effective few-shot learning combination of task descriptions with limited labeled examples. The semi-supervised approach used cloze-style reformulation through pattern-verbalizer pairs (PVPs), converting classification tasks into masked language modeling with three-stage optimization: pattern-based fine-tuning, soft labeling of unlabeled data, and final classifier training.

Core innovation: Bridged unsupervised task descriptions with supervised learning, establishing systematic pattern and verbalizer design methodology. PET demonstrated large margin improvements over GPT-3 with 99.9% fewer parameters, creating the template-based approach foundation for automated prompt construction.

Algorithmic approach: Multi-stage ensemble training with iterative variant (iPET) generating multiple model generations, each refined through pattern optimization and soft pseudo-labeling.

## Comparison with Other Work

PET differs from AutoPrompt in that it focuses on template-based approaches rather than gradient-based token optimization. While AutoPrompt optimizes trigger tokens directly, PET uses cloze-style templates with verbalizers. Compared to continuous methods like Prefix-Tuning and Prompt Tuning, PET works with discrete templates and doesn't optimize continuous embeddings. PET is more similar to later template-based approaches in DSPy but predates the formal programming paradigm by several years. Unlike reinforcement learning methods like RLPrompt, PET uses a supervised learning approach with pseudo-labeling rather than reward-based optimization.