[![Cartoon Ravindra with a laptop in front of a row of AI agent characters at sunrise. Ravindra Kupatkar, AI Engineer. You say “something with AI”. I hear an agentic system in production.](https://ravindra-portfolio-v1.web.app/og.png?v=2)](https://ravindra-portfolio-v1.web.app/)

## AI Engineer | Agentic AI Engineer | Gen AI Engineer

I turn vague requirements into agentic systems that run in production. I work at RHB Banking Group in Kuala Lumpur, where I lead a team of 3. Before that, I led a team of 4 at TCS.

## Selected work

| Work | What I did | Result |
|---|---|---|
| RHB chat banking assistant evaluation | Built a test harness in TypeScript. An LLM plays the customer against a mock bank, code checks every turn, and an LLM judge grades the finished chat. | Pass rate from 82% to 96% or higher in three weeks. 20+ verified product fixes. |
| CortexIQ, a pharmacy assistant (TCS) | Designed the LangGraph flow up to a final compliance gate. Moved short-term memory to Redis and added token and semantic caching. | Wait for an answer down from about 7 s to 3 s. |
| Bank product search (TCS) | Built RAG search with LangChain to replace a keyword search. | 10,000+ queries a month. About 40% better contextual accuracy. |
| Contract extraction and risk detection (TCS) | Pulled terms out of loan agreements and flagged risky clauses, on Vertex AI. | 60% less review time. 35% higher extraction accuracy. |

## How I work

- I test whole conversations, because every reply can look fine while the chat ends in the wrong payment.
- I check releases before they ship. At RHB, 8 release-acceptance checks on money safety, hallucination and judge reliability are the endorsed deployment gate.
- I set up monitoring for the pilot with real customers: hallucination, success and failure rates.

## Tools

- **Agents and models.** LangGraph, LangChain, Azure AI Foundry, Vertex AI, Gemini, Claude, A2A, Agent Lightning, fine-tuned Qwen2.5-14B
- **Evaluation and security.** LLM-as-Judge, LLM user simulation, scenario testing, prompt-injection testing, PentAGI, MITRE ATT&CK, CVSS, threat modeling, PII/PHI redaction
- **Data and platform.** Python, TypeScript, RAG, ChromaDB, Redis, AWS (Lambda, SQS, S3), Docker, Grafana

## Code to look at

- [Agentic RAG over financial reports](https://github.com/RavindraKupatkar/Agentic-RAG-with-OKF-support-with-observability-by-Grafana). My own project. One LangGraph graph indexes reports, and a second answers questions with a confidence score.

## Contact

[Portfolio](https://ravindra-portfolio-v1.web.app/) · [LinkedIn](https://www.linkedin.com/in/ravindragk/) · [ravindra.kupatkar@gmail.com](mailto:ravindra.kupatkar@gmail.com)

Open to relocation and remote.
