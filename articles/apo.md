# APO: Natural language gradient descent

**Date**: May 4, 2023  
**Institution**: Microsoft Research, University of Washington

## Algorithm

APO developed a nonparametric solution inspired by numerical gradient descent using natural language feedback. Forms textual "gradients" from data minibatches that criticize current prompts, then "propagates" gradients by editing prompts in opposite semantic directions through beam search and bandit selection.

Innovation: Natural language gradient concept for discrete optimization integrating beam search with gradient-like updates. Achieved up to 31% improvement in initial prompt performance, effectively rewriting vague descriptions into precise annotation instructions.

Technical framework: Bandit selection for algorithmic efficiency with iterative improvement using textual feedback, requiring training data access for gradient computation.

## Comparison with Other Work

APO differs from traditional gradient methods like AutoPrompt by implementing gradient-like updates in natural language space rather than embedding space. Unlike continuous methods like Prefix-Tuning and Prompt Tuning, it works with discrete prompts while maintaining interpretability. Compared to LLM-as-optimizer methods like APE and OPRO, APO uses gradient-inspired updates rather than population-based search. Unlike reinforcement learning methods like RLPrompt, it uses bandit selection rather than policy gradients. APO is similar to TextGrad in using textual feedback for optimization but predates it and uses a different mechanism. It's more data-intensive than evolutionary methods like EvoPrompt which don't require training data for gradient computation.