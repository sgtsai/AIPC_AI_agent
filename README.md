# AMD AIPC Multimodal Personal Execution Agent

Prototype for an AI contest MVP: a personal execution agent that plans a day, detects schedule drift, replans, and explains its decisions.

This first version is intentionally hardware-independent. It proves the agent loop before adding voice, camera, local LLMs, Lemonade Server, or AMD acceleration benchmarks.

## Run

Open `index.html` in a browser.

## MVP Loop

1. Enter today's fixed events and goals.
2. Generate a schedule.
3. Simulate an interruption or delay.
4. Replan and inspect the decision log.

## Next Milestones

- Add browser speech input for goal capture.
- Add webcam status detection with a placeholder provider first.
- Replace the rule-based planner with an LLM provider interface.
- Add AMD-related backends, such as Lemonade Server or AMD cloud resources.
- Benchmark CPU vs AMD-backed inference latency.
