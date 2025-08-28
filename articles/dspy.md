# DSPy: Declarative programming paradigm

**Date**: 2023-2024  
**Institution**: Stanford NLP

## Algorithm

DSPy replaced manual prompt engineering with systematic programming for multi-stage LLM pipelines, separating program logic from prompt parameters. The framework includes signatures (declarative input/output specifications), modules (abstract prompting techniques), and optimizers (automatic prompt and example optimization).

Systematic innovation: Multi-stage pipeline optimization with backpropagation-like feedback and self-improving capabilities through iterative refinement. Enables smaller models to compete with GPT-3.5 across 55+ tasks through systematic prompt parameter optimization.

Technical architecture: Structured program templates with automatic optimization of both instructions and demonstrations, focusing on program synthesis rather than individual prompt optimization.

## Comparison with Other Work

DSPy differs from individual prompt optimization methods like AutoPrompt and APE by focusing on multi-stage pipeline optimization rather than single prompt optimization. Unlike continuous methods like Prefix-Tuning and Prompt Tuning, it works at the program level rather than parameter level. Compared to LLM-as-optimizer methods like OPRO, DSPy uses a programming paradigm with declarative specifications rather than natural language optimization. Unlike reinforcement learning methods like RLPrompt and TEMPERA, it uses backpropagation-like feedback rather than policy gradients. DSPy is similar to programming-by-example approaches but with automatic optimization of both program structure and parameters. It's more systematic than evolutionary methods like EvoPrompt which focus on population-based search.