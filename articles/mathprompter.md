# MathPrompter: Mathematical reasoning unification

**Date**: 2023  
**Institution**: Multiple authors

## Algorithm

Unified multiple prompt engineering methods for mathematical reasoning by combining Chain-of-Thought with Python code generation. Four-step methodology includes algebraic template generation, math prompt creation, answer generation through code execution, and self-consistency application.

Mathematical achievement: 92.5% accuracy on MultiArith dataset combining strengths of linguistic reasoning and programmatic execution. Demonstrates dual verification through both natural language reasoning and computational validation.

Integration approach: Template mapping with automatic variable substitution and multi-path reasoning using ~5 iterations with majority voting for final answer selection.

## Comparison with Other Work

MathPrompter differs from general prompt optimization methods by focusing specifically on mathematical reasoning with dual verification. Unlike continuous methods like Prefix-Tuning and Prompt Tuning, it combines natural language and code generation approaches. Compared to LLM-as-optimizer methods like OPRO, it uses domain-specific templates rather than general optimization. Unlike reinforcement learning methods like RLPrompt and TEMPERA, it uses self-consistency rather than policy gradients. It's similar to Prochemy in using code execution but focuses on mathematical reasoning rather than general code generation. Unlike pure language methods, it requires integration with programmatic execution environments.