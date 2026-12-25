# Arka Garai

Co-founder and CEO of [Yomi](https://getyomi.in). CS student at NSEC, Kolkata.

I build personal AI agents: how they remember, how they ask before acting, and how they use a browser and a computer.

## What I've built

**[Yomi](https://getyomi.in)** is a free personal AI agent that works across your apps and asks before it acts. It runs in iMessage, WhatsApp, Telegram, Slack, Discord, RCS, SMS, on Android and on the web. The [Android app is on Google Play](https://play.google.com/store/apps/details?id=in.getyomi.app). The product code is private.

**[qn](https://github.com/arka6fx/qn)** is a coding agent harness for the terminal that works with any model: a local GGUF on llama.cpp, Ollama or LM Studio, or a cloud model. The launcher is Rust and starts, supervises and stops the model server itself. Measured on a 24 GB laptop with a 27B model: speculative decoding took code edits from 15 to 92 tokens a second, and the agent built and browser-checked a one-page website in 13 minutes. The README lists what is measured, what is only checked and what is untested.

Three small TypeScript libraries for tool-using agents, each with no runtime dependencies, tests and a changelog:

| Library | What it does |
| --- | --- |
| [agent-approvals](https://github.com/arka6fx/agent-approvals) | Ask before acting: approval cards that run once, run what was shown, expire and can be undone, with markers for untrusted content |
| [d1-memory](https://github.com/arka6fx/d1-memory) | Long-term memory on Cloudflare D1 and Vectorize: vector, keyword and exact search fused with reciprocal rank fusion |
| [agent-tool-errors](https://github.com/arka6fx/agent-tool-errors) | Sorts tool failures into kinds an agent can act on: reconnect, retry, wait, fix its arguments or tell the person |

## Find me

[getyomi.in](https://getyomi.in) · [X](https://x.com/arka6ffx) · [LinkedIn](https://www.linkedin.com/in/arka-garai/)
