# Prochemy: Automated code generation optimization

**Date**: March 2025  
**Institution**: Multiple research team

## Algorithm

Tackled automated prompt optimization for code generation through execution-driven optimization with iterative refinement based on code execution performance. Two-phase process combines training set generation with mutation-evaluation-selection optimization loops.

Code generation excellence: 5.0-1.9% improvements on HumanEval with 12.9-17.1% improvements on code translation tasks. Achieved 96.3% accuracy on HumanEval when integrated with LDB framework, representing state-of-the-art performance.

Technical framework: Weighted scoring mechanism prioritizing complex tasks with plug-and-play design enabling seamless integration with existing frameworks (CoT, multi-agent systems).

## Comparison with Other Work

Prochemy differs from general prompt optimization methods by focusing specifically on code generation with execution-based evaluation. Unlike continuous methods like Prefix-Tuning and Prompt Tuning, it uses execution feedback rather than task performance gradients. Compared to LLM-as-optimizer methods like OPRO, it uses code execution rather than natural language evaluation. Unlike reinforcement learning methods like RLPrompt and TEMPERA, it uses execution-based rewards rather than task performance rewards. It's similar to evolutionary methods like EvoPrompt but with execution-based selection rather than natural language evaluation. Unlike text-focused methods, it requires handling programming language syntax and execution environments.