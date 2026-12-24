# Supratik Sarkar

AI research engineer, with a PhD in theoretical physics. I build AI systems that you can check, and I measure where they fail.

**The question I work on: how do you know that an AI system's answer is right?**

## Try this first

An agent is killed in the middle of a task. A new process carries on from where it stopped and saves one note, not two. It runs on a laptop, offline, in under a minute.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/demo-dark.gif">
  <img src="images/demo-light.gif" alt="Terminal recording. The agent searches, reads a document and saves a note, then its process is killed. A new process resumes, reuses the saved step, and finishes with one note." width="620">
</picture>

```bash
git clone https://github.com/supratik-sarkar/agentic-ai-systems.git
cd agentic-ai-systems
make demo
```

## Projects

- **[Agentic AI Systems](https://github.com/supratik-sarkar/agentic-ai-systems)**: an agent that survives being killed. 40 of 40 killed runs finished with exactly one note.
- **[StART](https://github.com/supratik-sarkar/StART)**: checks a machine-learning model and keeps a record that shows later edits. It says how strong a data leak must be before it is noticed, and which ones it misses.
- **[Training and Inference Systems](https://github.com/supratik-sarkar/training-inference-systems)**: trains a small language model on several processes. 20 of 20 killed runs ended with the same weights, to the last bit.
- **[Multimodal Context Systems](https://github.com/supratik-sarkar/multimodal-context-systems)**: searches by words, meaning, pictures and links, and measures what each one adds. Together they put the right page first for 85% of the questions. Words alone reach 28%.

## Next to standard tools

| Project | Compared with | Result |
|---|---|---|
| Agent runtime | LangGraph | [A draw on correctness](https://github.com/supratik-sarkar/agentic-ai-systems#compared-with-langgraph) with its safest mode: all 35 killed runs finished in both |
| Training and cache | PyTorch, Transformers | [The same scores and text](https://github.com/supratik-sarkar/training-inference-systems#compared-with-pytorch-and-transformers). PyTorch adds up large tensors faster |
| Search | bm25s, on the public SciFact questions | [bm25s beats my word search](https://github.com/supratik-sarkar/multimodal-context-systems#compared-with-common-tools), 0.686 to 0.668 |

## Skills, with the proof

| Skill | Code | Test or result |
|---|---|---|
| Agent runtimes | [durable runtime](https://github.com/supratik-sarkar/agentic-ai-systems/tree/main/components/runtime) | [40 of 40 kills recovered](https://github.com/supratik-sarkar/agentic-ai-systems/blob/main/docs/results/kill-test.json) |
| MCP and A2A | [policy gateway](https://github.com/supratik-sarkar/agentic-ai-systems/tree/main/components/protocol-gateway) | [MCP tests](https://github.com/supratik-sarkar/agentic-ai-systems/blob/main/components/protocol-gateway/tests/test_gateway_mcp.py), [A2A tests](https://github.com/supratik-sarkar/agentic-ai-systems/blob/main/components/protocol-gateway/tests/test_a2a.py) |
| Evaluation | [leak and edit demo](https://github.com/supratik-sarkar/StART/blob/main/src/start/demo.py) | [what is caught and missed](https://github.com/supratik-sarkar/StART/blob/main/docs/results/detection.json) |
| Retrieval and graphs | [four ways to search](https://github.com/supratik-sarkar/multimodal-context-systems/blob/main/app/src/mmsearch/search.py) | [3,200 questions, 10 setups](https://github.com/supratik-sarkar/multimodal-context-systems/blob/main/docs/results/ablation.json) |
| Multimodal | [picture and word model](https://github.com/supratik-sarkar/multimodal-context-systems/blob/main/app/src/mmsearch/learn.py) | [87% on unseen combinations, chance 2%](https://github.com/supratik-sarkar/multimodal-context-systems/blob/main/docs/results/ablation.json) |
| Fine-tuning | [LoRA from scratch](https://github.com/supratik-sarkar/training-inference-systems/blob/main/app/src/tinytrain/lora.py) | [merges with the same output](https://github.com/supratik-sarkar/training-inference-systems/blob/main/app/tests/test_tinytrain.py) |
| Inference | [key-value cache](https://github.com/supratik-sarkar/training-inference-systems/blob/main/app/src/tinytrain/model.py) | [5.2 times faster, same text](https://github.com/supratik-sarkar/training-inference-systems/blob/main/docs/results/measurements.json) |
| Distributed training | [ring all-reduce](https://github.com/supratik-sarkar/training-inference-systems/blob/main/app/src/tinytrain/ring.py) | [bytes, speed and 20 kills](https://github.com/supratik-sarkar/training-inference-systems/blob/main/docs/results/measurements.json) |
| Deployment and operations | [container setup](https://github.com/supratik-sarkar/agentic-ai-systems/blob/main/compose.yaml), [runbook](https://github.com/supratik-sarkar/agentic-ai-systems/blob/main/docs/runbook.md) | [kills the container and restarts it](https://github.com/supratik-sarkar/agentic-ai-systems/blob/main/scripts/smoke.sh) |

The weak results are in the same files as the good ones.

## Before this

My PhD was on black holes and holography, at IISER Pune. Physics taught me to ask what a measurement can really show, and to say how wrong it might be.

[Website](https://supratik-sarkar.github.io) · [LinkedIn](https://www.linkedin.com/in/supratik-sarkar-ai) · [X](https://x.com/SupratikSarkar_)
