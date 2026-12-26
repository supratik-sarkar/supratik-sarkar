# Supratik Sarkar

I am an AI engineer with a PhD in theoretical physics. I build agents and small AI services that work with untidy systems, and I measure how often they are wrong.

## Try this first

A message comes in: "Pump 7 at the north site is leaking again." An agent looks it up in three old systems and proposes a visit with the right part. A person approves. When workers were killed on the way in the tests, no visit was booked twice.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/desk-dark.webp">
  <img src="images/desk-light.webp" alt="Screen recording. A message about a leaking pump comes in. The agent finds the machine, reads its history and the manual, and checks the stock. It proposes a day and a part with the manual page. A person approves and the visit is booked." width="720">
</picture>

```bash
git clone https://github.com/supratik-sarkar/agentic-ai-systems.git
cd agentic-ai-systems
make serve        # on http://127.0.0.1:8080, offline, no key
```

## What I can do for a team

**Put an agent to work in systems that nobody cleaned up.** On 87 tasks it had never seen, the agent above solved 86% with 2 wrong actions. Rules without a model solved 56% with 13. The company in it is invented. The repository has the [evaluation](https://github.com/supratik-sarkar/agentic-ai-systems/blob/main/docs/evaluation.md), and the [notes for the customer](https://github.com/supratik-sarkar/agentic-ai-systems/blob/main/docs/field/README.md): scope, security, rollout and a runbook.

**Make it show its source, or say that it does not know.** On 1,049 pages of real scanned manuals, the [document search](https://github.com/supratik-sarkar/multimodal-context-systems) refused 78% of the questions that the pages can not answer. For the others it named a right page about half of the time, and then the marked place was right 9 times in 10. [The measurements](https://github.com/supratik-sarkar/multimodal-context-systems/blob/main/docs/measurements.md)

**Get more out of a small open model.** An adapter trained in 19 minutes on a laptop filled [123 of 150 forms](https://github.com/supratik-sarkar/training-inference-systems/blob/main/docs/intake.md) without a mistake. The best long prompt managed 69. The [server](https://github.com/supratik-sarkar/training-inference-systems) around it is mine too: batching takes it from 0.5 to 4 requests per second. llama-server reaches 6.

## Also here

- **[StART](https://github.com/supratik-sarkar/StART)** checks a machine-learning model for data leakage before it is handed over, and says which leaks it misses.
- **[Push-pull graph networks](https://github.com/supratik-sarkar/gnn-push-pull-batching)** keep predictions on a changing graph up to date: 5 ms at 1,000 changes a second, against 222 ms.
- **[Classical ML](https://github.com/supratik-sarkar/ML_algos)**: six methods written from scratch, and an honest look at how sure they may be.

My PhD was on black holes and holography, at IISER Pune. Physics taught me to ask what a measurement can really show.

[Website](https://supratik-sarkar.github.io) · [LinkedIn](https://www.linkedin.com/in/supratik-sarkar-ai) · [X](https://x.com/SupratikSarkar_)
