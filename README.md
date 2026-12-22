# Automated Prompt Optimization: Technical Survey

[![License: CC BY 4.0](https://img.shields.io/badge/license-CC--BY--4.0-blue)](LICENSE)

## TL;DR

This repository is a comprehensive knowledgebase of prompt optimization techniques for large language models, organized chronologically from 2020 to 2025. It covers 20+ key methods spanning gradient-based approaches, reinforcement learning, evolutionary algorithms, and LLM-as-optimizer paradigms. Each technique includes algorithmic details, key innovations, and comparisons with other approaches. Original research papers are included for reference.

For a complete overview, see our [Comprehensive Chronological Survey](./report.md) (report.md).

## Introduction

This knowledgebase serves as a structured resource for understanding the evolution of automated prompt optimization techniques for large language models. From the foundational AutoPrompt method in 2020 to cutting-edge frameworks like TextGrad in 2024, this repository documents how the field has matured from experimental discrete optimization to sophisticated neural frameworks capable of multimodal reasoning and domain-specific adaptation.

The collection includes:
- Detailed articles on 20+ prompt optimization techniques
- Original research papers for key methods
- Chronological organization showing the field's evolution
- Comparisons between different approaches
- Links to resources and implementations

## Table of Contents

### Foundational Era: Discrete Gradient Optimization (2020-2021)
- [AutoPrompt: The pioneering breakthrough](./articles/autoprompt.md) (Oct 29, 2020) [[Paper](https://arxiv.org/abs/2010.15980)] [[PDF](./papers/2010.15980.pdf)]
- [Pattern-Exploiting Training: Template-based foundations](./articles/pet.md) (Jan 21, 2020) [[Paper](https://arxiv.org/abs/2001.07676)] [[PDF](./papers/2001.07676.pdf)]
- [Prefix-Tuning: Continuous optimization emergence](./articles/prefix_tuning.md) (Jan 1, 2021) [[Paper](https://arxiv.org/abs/2101.00190)] [[PDF](./papers/2101.00190.pdf)]
- [Prompt Tuning: Scale-dependent soft prompting](./articles/prompt_tuning.md) (Apr 18, 2021) [[Paper](https://arxiv.org/abs/2104.08691)] [[PDF](./papers/2104.08691.pdf)]

### LLM-as-Optimizer Era: Foundation Model Breakthroughs (2022-2023)
- [Instruction Induction: Natural language hypothesis optimization](./articles/instruction_induction.md) (May 22, 2022)
- [Automatic Prompt Engineer: The systematic breakthrough](./articles/ape.md) (Nov 3, 2022) [[Paper](https://arxiv.org/abs/2211.01910)] [[PDF](./papers/2211.01910.pdf)]
- [RLPrompt: Reinforcement learning optimization](./articles/rlprompt.md) (May 25, 2022)
- [OPRO: Large language models as optimizers](./articles/opro.md) (Sep 7, 2023)

### Advanced Algorithmic Sophistication Era (2023-2024)
- [EvoPrompt: Evolutionary algorithm integration](./articles/evoprompt.md) (Sep 15, 2023)
- [APO: Natural language gradient descent](./articles/apo.md) (May 4, 2023)
- [TEMPERA: Test-time reinforcement learning](./articles/tempera.md) (Nov 21, 2022)
- [DSPy: Declarative programming paradigm](./articles/dspy.md) (2023-2024)

### Cutting-Edge Neural and Multimodal Methods (2024-2025)
- [TextGrad: Automatic differentiation via text](./articles/textgrad.md) (Jun 2024) [[Paper](https://arxiv.org/abs/2406.07496)] [[PDF](./papers/2406.07496.pdf)]
- [PromptAgent: Strategic planning optimization](./articles/promptagent.md) (2024)
- [MoP: Mixture-of-expert prompts](./articles/mop.md) (2024)
- [Hard Prompts Made Easy: Gradient-based discrete optimization](./articles/hard_prompts_made_easy.md) (2023)

### Multimodal and Domain-Specific Specialization
- [Evolutionary prompt optimization for vision-language models](./articles/evolutionary_vlm.md) (Mar 30, 2025)
- [Acoustic Prompt Tuning for audio-language models](./articles/acoustic_prompt_tuning.md) (Nov 30, 2023)
- [Prochemy: Automated code generation optimization](./articles/prochemy.md) (Mar 2025)
- [MathPrompter: Mathematical reasoning unification](./articles/mathprompter.md) (2023)

## Complete Survey

For a comprehensive overview of the field's evolution, see our detailed chronological survey: [Automated Prompt Optimization: A Comprehensive Chronological Survey](./report.md)

## Contribution & Corrections

We welcome contributions and corrections to improve this knowledgebase. If you find any inaccuracies, have suggestions for improvements, or would like to add new techniques, please:

1. Fork the repository
2. Make your changes
3. Submit a pull request with a clear description of your modifications

For significant changes, please open an issue first to discuss the proposed modifications.

## How to Cite

If you use this knowledgebase in your research or work, please cite our comprehensive survey:

```
@misc{prompt-optimization-survey-2025,
  author = {Dipankar Sarkar},
  title = {Automated Prompt Optimization: A Comprehensive Chronological Survey},
  year = {2025},
  howpublished = {\url{https://github.com/terraprompt/llm-prompt-optimisation}},
  note = {Accessed: 2025-08-28}
}
```

## Releasing

1. Update `CHANGELOG.md`: move the `[Unreleased]` entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading.
2. Tag the release commit `vX.Y.Z` and push the tag (`git tag vX.Y.Z && git push origin vX.Y.Z`).
3. The Release workflow publishes a GitHub Release with that changelog section as its notes. It fails if the section is missing.

## License

The survey text and articles are licensed under [CC BY 4.0](LICENSE) (Creative Commons Attribution 4.0 International).
The papers in `papers/` are copies of third-party work and keep their authors' terms.
