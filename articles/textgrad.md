# TextGrad: Automatic differentiation via text

**Date**: June 2024  
**Institution**: Stanford University, Chan Zuckerberg Biohub  
**Original Paper**: [TextGrad: Automatic "Differentiation" via Text](https://arxiv.org/abs/2406.07496) [[PDF](../papers/2406.07496.pdf)]

## Algorithm

TextGrad pioneered backpropagation-like optimization for compound AI systems using textual feedback instead of numerical gradients. Implements textual gradients through LLM-generated natural language feedback with computation graphs connecting variables via text interfaces.

Revolutionary approach: First framework implementing "automatic differentiation" via text with PyTorch-like API for text-based optimization. Works with black-box components and API-only models, achieving 51% to 55% accuracy improvement on GPQA and 20% relative performance gain on LeetCode Hard problems.

Technical innovation: Propagation of textual criticism through system components, successfully optimizing molecules, radiotherapy plans, and prompts through unified text-based gradient framework.

## Comparison with Other Work

TextGrad differs from traditional gradient methods like AutoPrompt by implementing automatic differentiation in text space rather than embedding space. Unlike continuous methods like Prefix-Tuning and Prompt Tuning, it works with black-box components without gradient access. Compared to LLM-as-optimizer methods like OPRO, TextGrad uses gradient-like propagation rather than population-based search. Unlike reinforcement learning methods like RLPrompt and TEMPERA, it uses textual backpropagation rather than policy gradients. TextGrad extends APO's natural language gradient concept with a more systematic framework for gradient propagation. It's similar to programming-by-gradients approaches but applied to text rather than code. Unlike evolutionary methods like EvoPrompt, it uses gradient-based optimization rather than population-based search.