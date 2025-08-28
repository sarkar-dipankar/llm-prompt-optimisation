# TEMPERA: Test-time reinforcement learning

**Date**: November 21, 2022  
**Institution**: UC Berkeley, Google Research

## Algorithm

TEMPERA enabled query-dependent discrete prompt optimization at test time through reinforcement learning, allowing adaptive prompting for different inputs while maintaining interpretability. Designed novel action spaces for editing prompts including instructions, few-shot exemplars, and verbalizers.

Core methodology: Attention-based policy architecture over graph of possible candidates with sequential editing through MDP formulation. Achieved 5.33x improvement in sample efficiency compared to traditional fine-tuning with significant gains over prompt tuning and AutoPrompt baselines.

Technical innovation: Test-time adaptation capability for query-specific prompts with flexible action space covering multiple prompt components, though limited by predefined editing operations.

## Comparison with Other Work

TEMPERA differs from training-time optimization methods like AutoPrompt and Prefix-Tuning by performing optimization at test time rather than training time. Unlike continuous methods like Prompt Tuning, it optimizes discrete prompt components. Compared to LLM-as-optimizer methods like APE and OPRO, TEMPERA uses reinforcement learning rather than generation-based optimization. Unlike population-based methods like EvoPrompt, it uses sequential decision making rather than evolutionary search. TEMPERA is similar to RLPrompt in using reinforcement learning but focuses on test-time adaptation rather than training-time optimization. It's more sample-efficient than traditional fine-tuning but requires predefined action spaces.