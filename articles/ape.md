# Automatic Prompt Engineer (APE): The systematic breakthrough

**Date**: November 3, 2022  
**Institution**: University of Toronto, Vector Institute, University of Waterloo  
**Original Paper**: [Large Language Models Are Human-Level Prompt Engineers](https://arxiv.org/abs/2211.01910) [[PDF](../papers/2211.01910.pdf)]

## Algorithm

APE revolutionized the field by treating instruction optimization as black-box program synthesis, solving the time-intensive nature of manual prompt engineering. The two-phase framework uses instruction generation via LLMs followed by instruction selection through systematic scoring, employing separate LLMs for proposal and evaluation with iterative refinement.

Historic achievement: First comprehensive framework to demonstrate automatically generated prompts consistently outperform human-written ones, achieving superior performance on 19/24 Instruction Induction tasks and 17/21 BIG-Bench tasks. Discovered better chain-of-thought prompts improving MultiArith (78.7→82.0%) and GSM8K (40.7→43.0%).

Technical framework: Black-box optimization treating LLMs as program synthesizers with beam search and selection mechanisms, establishing evaluation frameworks that became standard for automated prompt engineering research.

## Comparison with Other Work

APE differs from earlier discrete optimization methods like AutoPrompt by using LLMs as optimizers rather than gradient-based techniques. Unlike continuous methods like Prefix-Tuning and Prompt Tuning, it works in natural language space rather than embedding space. It's more systematic than Instruction Induction which focuses specifically on instruction generation. Compared to reinforcement learning methods like RLPrompt, APE uses a proposal-and-selection approach rather than policy gradient optimization. APE is a precursor to OPRO which also uses LLMs as optimizers but with a more sophisticated meta-prompting approach. Unlike DSPy which uses a programming paradigm, APE focuses on optimizing individual prompts.