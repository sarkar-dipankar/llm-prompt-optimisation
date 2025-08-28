# MoP: Mixture-of-expert prompts

**Date**: 2024  
**Institution**: UCLA, UMD, PSU, KAIST

## Algorithm

MoP overcame single-prompt limitations by creating specialized expert prompts for different problem regions using mixture-of-experts paradigm. Implements semantic similarity-based clustering using kernel regression theory with Region-Based Joint Search (RBJS) for joint instruction and demonstration optimization.

Performance excellence: 81% average win rate over baselines across 55 tasks on three major benchmarks. First prompt optimization framework extending MoE to prompts with automatic problem space partitioning and expert specialization.

Technical methodology: Joint optimization of instructions and in-context demonstrations per expert with automatic routing based on input similarity, though complexity increases with expert count.

## Comparison with Other Work

MoP differs from single-prompt methods like AutoPrompt and APE by using multiple specialized prompts rather than a single general prompt. Unlike continuous methods like Prefix-Tuning and Prompt Tuning, it uses discrete prompt selection with routing mechanisms. Compared to LLM-as-optimizer methods like OPRO, MoP uses expert specialization rather than general optimization. Unlike reinforcement learning methods like RLPrompt and TEMPERA, it uses clustering-based routing rather than policy gradients. MoP is similar to ensemble methods but with automatic expert specialization rather than manual ensemble creation. It's more complex than evolutionary methods like EvoPrompt but can achieve better performance through specialization.