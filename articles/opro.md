# OPRO: Large language models as optimizers

**Date**: September 7, 2023  
**Institution**: Google DeepMind

## Algorithm

OPRO introduced the paradigm of leveraging LLMs as direct optimizers for tasks described in natural language, particularly prompt optimization. The framework generates new solutions based on meta-prompts containing previous solutions with their scores, using iterative optimization where solutions are evaluated and incorporated into subsequent optimization steps.

Breakthrough results: Achieved up to 8% improvement on GSM8K over human-designed prompts and up to 50% improvement on Big-Bench Hard tasks. Demonstrated effectiveness across multiple LLM families (PaLM, GPT) with natural language task specification and derivative-free optimization.

Technical methodology: Meta-prompt design incorporating optimization trajectory with temperature-based exploration-exploitation control, treating entire optimization as natural language description without requiring gradient access.

## Comparison with Other Work

OPRO extends the LLM-as-optimizer paradigm pioneered by APE with a more sophisticated meta-prompting approach that incorporates optimization trajectories. Unlike discrete gradient methods like AutoPrompt, it doesn't require gradient access to the model. Compared to continuous methods like Prefix-Tuning and Prompt Tuning, it works in natural language space rather than embedding space. Unlike reinforcement learning methods like RLPrompt, it uses a population-based approach with natural language evaluation rather than policy gradients. OPRO differs from evolutionary methods like EvoPrompt by using LLMs as both generators and evaluators rather than just generators. It's a precursor to more advanced methods like TextGrad which implement automatic differentiation via text.