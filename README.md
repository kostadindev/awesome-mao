# Awesome MAO

A curated list of resources for learning about Multi-Agent Orchestration (MAO) and Self-Evolving AI Agents.

> Based on the comprehensive survey: [A Comprehensive Survey of Self-Evolving AI Agents](https://arxiv.org/abs/2508.07407) by Fang et al. (2025)

## Contents

- [Introduction](#introduction)
- [The Four Paradigms](#the-four-paradigms)
- [Three Laws of Self-Evolving AI Agents](#three-laws-of-self-evolving-ai-agents)
- [Single-Agent Optimisation](#single-agent-optimisation)
- [Multi-Agent Optimisation](#multi-agent-optimisation)
- [Domain-Specific Optimisation](#domain-specific-optimisation)
- [Frameworks](#frameworks)
- [Evaluation Benchmarks](#evaluation-benchmarks)
- [Courses and Tutorials](#courses-and-tutorials)
- [Communities](#communities)

## Introduction

Multi-Agent Orchestration (MAO) represents a paradigm shift in AI systems, moving from static, manually configured architectures to adaptive, collaborative systems where multiple LLM agents communicate and work together to solve complex tasks.

## The Four Paradigms

The evolution of LLM-centric learning progresses through four stages:

| Paradigm | Description | Key Techniques |
|----------|-------------|----------------|
| **MOP** (Model Offline Pretraining) | Static data training, frozen deployment | Transformer Pretraining, BPE, MoE |
| **MOA** (Model Online Adaptation) | Post-deployment adaptation | Fine-tuning, LoRA, RLHF, DPO |
| **MAO** (Multi-Agent Orchestration) | Multiple agents collaborate via message exchange | Multi-Agent Systems, Self-Reflection, Tool Calling |
| **MASE** (Multi-Agent Self-Evolving) | Lifelong, autonomous self-improvement | Behaviour/Prompt/Memory/Tool/Workflow Optimisation |

## Three Laws of Self-Evolving AI Agents

Inspired by Asimov's Three Laws of Robotics:

1. **Endure (Safety Adaptation)** - Self-evolving AI agents must maintain safety and stability during any modification
2. **Excel (Performance Preservation)** - Subject to the First Law, agents must preserve or enhance existing task performance
3. **Evolve (Autonomous Evolution)** - Subject to the First and Second Laws, agents must autonomously optimise their internal components

## Single-Agent Optimisation

### LLM Behaviour Optimisation

#### Supervised Fine-Tuning
- [STaR](https://arxiv.org/abs/2203.14465) - Self-Taught Reasoner: Bootstrapping reasoning with reasoning
- [ToRA](https://arxiv.org/abs/2309.17452) - Tool-integrated reasoning agent for mathematical problem solving
- [NExT](https://arxiv.org/abs/2405.14965) - Self-generated trajectories for program repair

#### Reinforcement Learning
- [Self-Rewarding LMs](https://arxiv.org/abs/2401.10020) - Language models as self-rewarding systems
- [DeepSeek-Prover-v1.5](https://arxiv.org/abs/2408.08152) - Proof assistant feedback for RL
- [Absolute Zero](https://arxiv.org/abs/2505.03335) - Self-evolving without external data

#### Test-Time Scaling
- [CoT-SC](https://arxiv.org/abs/2203.11171) - Chain-of-Thought Self-Consistency
- [Tree-of-Thoughts](https://arxiv.org/abs/2305.10601) - Deliberate problem solving with LLMs
- [Graph-of-Thoughts](https://arxiv.org/abs/2308.09687) - Graph-based reasoning structures

### Prompt Optimisation

#### Edit-Based
- [GrIPS](https://arxiv.org/abs/2203.07281) - Gradient-free instruction prompt search
- [TEMPERA](https://arxiv.org/abs/2211.11890) - Test-time prompt editing via RL

#### Generative
- [APE](https://arxiv.org/abs/2211.01910) - Automatic Prompt Engineer
- [OPRO](https://arxiv.org/abs/2309.03409) - Optimisation by PROmpting
- [PromptAgent](https://arxiv.org/abs/2310.16427) - Strategic planning with MCTS for prompt optimisation
- [MIPRO](https://arxiv.org/abs/2406.11695) - Multi-stage Instruction Prompt optimisation
- [SPO](https://arxiv.org/abs/2502.06855) - Self-supervised Prompt Optimisation

#### Text Gradient-Based
- [ProTeGi](https://arxiv.org/abs/2305.03495) - Automatic prompt optimisation with gradient descent
- [TextGrad](https://arxiv.org/abs/2406.07496) - Automatic differentiation via text

#### Evolutionary
- [EvoPrompt](https://arxiv.org/abs/2309.08532) - LLMs with evolutionary algorithms for prompt optimisation
- [Promptbreeder](https://arxiv.org/abs/2309.16797) - Self-referential self-improvement via prompt evolution

### Memory Optimisation

#### Short-term Memory
- [COMEDY](https://arxiv.org/abs/2402.17753) - Compressive memory for conversations
- [ReadAgent](https://arxiv.org/abs/2402.09727) - Gist memory for long contexts
- [MoT](https://arxiv.org/abs/2305.05181) - Memory-of-Thought for self-improvement
- [MemoryBank](https://arxiv.org/abs/2305.10250) - Ebbinghaus-inspired memory for LLMs

#### Long-term Memory
- [A-MEM](https://arxiv.org/abs/2502.12110) - Agentic Memory for LLM agents
- [Mem0](https://arxiv.org/abs/2504.19413) - Production-ready memory-centric architecture
- [HippoRAG](https://arxiv.org/abs/2405.14831) - Hippocampus-inspired long-term memory
- [GraphReader](https://arxiv.org/abs/2406.14550) - Graph-based agent for long-context abilities
- [MemGPT](https://arxiv.org/abs/2310.08560) - LLMs as operating systems with memory management
- [MixUA](https://arxiv.org/abs/2611.10439) - Scoped memory extraction for multi-user, multi-agent interaction

### Tool Optimisation

#### Training-Based
- [ToolLLM](https://arxiv.org/abs/2307.16789) - Facilitating LLMs to master 16000+ APIs
- [ReTool](https://arxiv.org/abs/2504.11536) - Reinforcement learning for strategic tool use
- [ToolRL](https://arxiv.org/abs/2504.13958) - Reward is all tool learning needs
- [Gorilla](https://arxiv.org/abs/2305.15334) - Large language model connected with massive APIs

#### Prompt-Based
- [EASYTOOL](https://arxiv.org/abs/2401.06201) - Enhancing LLM-based agents with concise tool instructions
- [DRAFT](https://arxiv.org/abs/2502.04377) - Self-driven tool documentation refinement

#### Tool Creation
- [CREATOR](https://arxiv.org/abs/2305.14318) - Tool creation for disentangling reasoning
- [LATM](https://arxiv.org/abs/2305.17126) - Large Language Models as Tool Makers
- [CRAFT](https://arxiv.org/abs/2309.17428) - Customizing LLMs by creating and retrieving toolsets
- [Alita](https://arxiv.org/abs/2505.20286) - Generalist agent with MCP-format tool creation

## Multi-Agent Optimisation

### Multi-Agent Architectures

#### Hierarchical
- [MetaGPT](https://arxiv.org/abs/2308.00352) - Meta programming for multi-agent collaborative framework
- [ChatDev](https://arxiv.org/abs/2307.07924) - Communicative agents for software development

#### Centralised
- [AutoGen](https://arxiv.org/abs/2308.08155) - Enabling next-gen LLM applications via multi-agent conversation
- [Magentic-One](https://arxiv.org/abs/2411.04468) - Generalist multi-agent system for complex tasks

#### Decentralised
- [CAMEL](https://arxiv.org/abs/2303.17760) - Communicative agents for mind exploration
- [AgentVerse](https://arxiv.org/abs/2308.10848) - Multi-agent collaboration and emergent behaviours

### Topology Optimisation

#### Code-level Workflows
- [AutoFlow](https://arxiv.org/abs/2407.12821) - Automated workflow generation for LLM agents
- [AFlow](https://arxiv.org/abs/2410.10762) - Automating agentic workflow generation
- [ScoreFlow](https://arxiv.org/abs/2502.04306) - Score-based preference optimisation for workflows
- [MAS-GPT](https://arxiv.org/abs/2503.03686) - Training LLMs to build multi-agent systems

#### Communication Graphs
- [GPTSwarm](https://arxiv.org/abs/2402.16823) - Language agents as optimisable graphs
- [G-Designer](https://arxiv.org/abs/2410.11782) - Architecting multi-agent topologies via GNNs
- [AgentPrune](https://arxiv.org/abs/2410.05397) - Economical communication for LLM-based MAS
- [DyLAN](https://arxiv.org/abs/2310.02170) - Dynamic LLM-agent network

### Unified Optimisation

#### Code-Based
- [ADAS](https://arxiv.org/abs/2408.08435) - Automated Design of Agentic Systems
- [FlowReasoner](https://arxiv.org/abs/2504.15257) - Reinforcing query-level meta-agents

#### Search-Based
- [EvoAgent](https://arxiv.org/abs/2406.14228) - Automatic multi-agent generation via evolutionary algorithms
- [MASS](https://arxiv.org/abs/2502.02533) - Multi-Agent Design with better prompts and topologies
- [EvoFlow](https://arxiv.org/abs/2504.15257) - Evolutionary workflow optimisation
- [MAS-ZERO](https://arxiv.org/abs/2505.14996) - Designing MAS with zero supervision

#### Learning-Based
- [MaAS](https://arxiv.org/abs/2410.14735) - Multi-agent Architecture Search via agentic supernet

### LLM Backbone Optimisation

#### Reasoning-Oriented
- [MALT](https://arxiv.org/abs/2412.01928) - Multi-Agent LLM Training
- [Sirius](https://arxiv.org/abs/2502.04780) - Self-improving multi-agent systems via bootstrapped reasoning

#### Collaboration-Oriented
- [COPPER](https://arxiv.org/abs/2408.03889) - Reflective multi-agent collaboration
- [OPTIMA](https://arxiv.org/abs/2410.06089) - Optimising effectiveness and efficiency for LLM-based MAS
- [MaPoRL](https://arxiv.org/abs/2503.12533) - Multi-agent post-co-training with reinforcement learning

## Domain-Specific Optimisation

### Biomedicine

#### Medical Diagnosis
- [MedAgentSim](https://arxiv.org/abs/2503.22678) - Self-evolving multi-agent clinical simulations
- [MDAgents](https://arxiv.org/abs/2404.15247) - Adaptive collaboration for medical decision-making
- [MMedAgent](https://arxiv.org/abs/2407.02483) - Multi-modal medical agent

#### Molecular Discovery
- [ChemAgent](https://arxiv.org/abs/2501.02729) - Self-updating memories for chemical reasoning
- [DrugAgent](https://arxiv.org/abs/2502.05694) - Multi-agent for drug-target interaction prediction

### Programming

#### Code Generation & Refinement
- [Self-Refine](https://arxiv.org/abs/2303.17651) - Iterative refinement with self-feedback
- [AgentCoder](https://arxiv.org/abs/2312.13010) - Multi-agent code generation with testing
- [OpenHands](https://arxiv.org/abs/2407.16741) - Open platform for AI software developers

#### Code Debugging
- [Self-Debugging](https://arxiv.org/abs/2304.05128) - Teaching LLMs to self-debug
- [FixAgent](https://arxiv.org/abs/2404.17153) - Unified debugging via LLM-based multi-agent synergy

### Finance & Legal

#### Financial Decision-Making
- [FinCon](https://arxiv.org/abs/2407.06567) - Synthesised multi-agent for financial decisions
- [FinRobot](https://arxiv.org/abs/2405.14767) - AI agent platform for financial applications

#### Legal Reasoning
- [AgentCourt](https://arxiv.org/abs/2408.11032) - Simulating court with adversarial evolvable agents
- [LawLuo](https://arxiv.org/abs/2407.16252) - Chinese law firm co-run by LLM agents

## Frameworks

### General Purpose
- [AutoGen](https://github.com/microsoft/autogen) - Microsoft's multi-agent conversation framework
- [CrewAI](https://github.com/joaomdmoura/crewAI) - Role-playing autonomous AI agents
- [LangGraph](https://github.com/langchain-ai/langgraph) - Stateful multi-actor applications
- [Swarm](https://github.com/openai/swarm) - OpenAI's educational multi-agent framework
- [smolagents](https://github.com/huggingface/smolagents) - HuggingFace's lightweight agent library

### Protocols & Standards
- [MCP](https://modelcontextprotocol.io/) - Model Context Protocol for tool integration
- [A2A](https://github.com/a2aproject/A2A) - Agent-to-Agent Protocol
- [ANP](https://github.com/agent-network-protocol/AgentNetworkProtocol) - Agent Network Protocol

### Self-Evolving Frameworks
- [EvoAgentX](https://github.com/EvoAgentX/EvoAgentX) - Automated framework for evolving agentic workflows
- [Awesome-Self-Evolving-Agents](https://github.com/EvoAgentX/Awesome-Self-Evolving-Agents) - Survey companion repository

## Evaluation Benchmarks

### Tool & API Agents
- [ToolBench](https://github.com/OpenBMB/ToolBench) - Tool-augmented LLM benchmark
- [API-Bank](https://arxiv.org/abs/2304.08244) - Comprehensive benchmark for tool-augmented LLMs

### Web Navigation
- [WebArena](https://arxiv.org/abs/2307.13854) - Realistic web environment for autonomous agents
- [BrowseComp](https://arxiv.org/abs/2504.12516) - Benchmark for browsing agents

### Multi-Agent
- [AgentBench](https://arxiv.org/abs/2308.03688) - Evaluating LLMs as agents
- [MultiAgentBench](https://arxiv.org/abs/2503.01935) - Evaluating collaboration and competition

### Code & Software
- [SWE-bench](https://arxiv.org/abs/2310.06770) - Can language models resolve real-world GitHub issues?

### Safety
- [AgentHarm](https://arxiv.org/abs/2410.09024) - Measuring harmfulness of LLM agents
- [R-Judge](https://arxiv.org/abs/2401.10019) - Benchmarking safety risk awareness

## Courses and Tutorials

- [Multi AI Agent Systems with CrewAI](https://www.deeplearning.ai/short-courses/multi-ai-agent-systems-with-crewai/) - DeepLearning.AI
- [AI Agentic Design Patterns with AutoGen](https://www.deeplearning.ai/short-courses/ai-agentic-design-patterns-with-autogen/) - DeepLearning.AI
- [AI Agents in LangGraph](https://www.deeplearning.ai/short-courses/ai-agents-in-langgraph/) - DeepLearning.AI
- [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) - Anthropic's guide

## Communities

- [AutoGen Discord](https://discord.gg/pAbnFJrkgZ)
- [LangChain Discord](https://discord.gg/langchain)
- [CrewAI Discord](https://discord.gg/crewai)
- [r/LocalLLaMA](https://reddit.com/r/LocalLLaMA)

## Contributing

**Your contributions are welcome and encouraged!**

Found a great paper, framework, or tutorial? Please share it! See [CONTRIBUTING.md](CONTRIBUTING.md) for simple instructions.

The easiest way: [open an issue](../../issues/new) with a link and we'll add it.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

## Citation

If you find this resource helpful, please cite the foundational survey:

```bibtex
@article{fang2025selfevolving,
  title={A Comprehensive Survey of Self-Evolving AI Agents: A New Paradigm Bridging Foundation Models and Lifelong Agentic Systems},
  author={Fang, Jinyuan and Peng, Yanwen and Zhang, Xi and Wang, Yingxu and Yi, Xinhao and Zhang, Guibin and Xu, Yi and Wu, Bin and Liu, Siwei and Li, Zihao and Ren, Zhaochun and Aletras, Nikos and Wang, Xi and Zhou, Han and Meng, Zaiqiao},
  journal={arXiv preprint arXiv:2508.07407},
  year={2025}
}
```
