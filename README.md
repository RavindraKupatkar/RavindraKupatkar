[![Opening of Ravindra Kupatkar's portfolio. Small cartoon characters jump on a keyboard to type the name, fix a wrong letter and press Enter. The first screen appears with four words: Precision, Judgement, Ownership, Leadership.](./opening.gif)](https://ravindra-portfolio-v1.web.app/)

## AI Engineer | Agentic AI Engineer | Gen AI Engineer

**You say “something with AI”. I hear an agentic system in production.**

Hi, I'm Ravindra. A demo only has to work once. A product has to work when the customer changes their mind halfway, and that second part is my job.

I work at RHB Banking Group in Kuala Lumpur (via Accord Innovations). Before that I spent three years at TCS in Pune, on work for banking, automotive and pharmaceutical clients.

## Typical wishes, and what I build

| You say | I hear | What came out |
|---|---|---|
| "Just test the bot." | Every reply can pass while the payment is wrong. Test the whole chat. | An evaluation harness at RHB. Pass rate **82%** to **96% or higher** in three weeks. |
| "Search should just get me." | Matching words is easy. Matching what you meant is the job. | Bank product search with RAG. **About 40%** better contextual accuracy than keyword search, **10,000+** queries a month. |
| "Somebody read these contracts." | Reading is half of it. Somebody has to spot the clause that can hurt. | Term extraction and risk flags for loan agreements. **60%** less review time, **35%** higher extraction accuracy. |
| "A chatbot for the pharmacy." | Near medicine, a confident guess is the last thing you want. | CortexIQ. It asks when it is not sure. Wait for an answer: **about 7 s** down to **3 s**. |
| "We have so many complaints." | Sort them first. Then you know what to fix. | Vehicle complaint classification. **90%+** accuracy, **30+** issue types, **100,000+** records, **70%** less manual sorting. |
| "Nobody wants to write test cases." | Fair. User story in, test cases out. | A QA scenario generator. **10 to 15** test cases per story, **65%** less manual writing time. |

## Story 1: A chat can end in the wrong payment while every reply looks fine

At RHB, a chat assistant sends transfers and pays bills. It is in pilot with real customers. My part is the system that tests and watches it, because checking one reply at a time cannot catch this problem.

```mermaid
flowchart TD
    A[An LLM plays the customer<br>against a mock bank] --> B[Code checks every turn]
    B --> C[An LLM judge grades<br>the whole chat]
    C --> D[Release gate: 8 checks]
    D --> E[Pilot with real customers]
    E --> F[Failed chats become<br>new tests]
    F --> A
```

**What I did**

- Built the Scenario Eval Harness in TypeScript. When the judge criticizes a chat, it has to quote a turn, and code checks the quote.
- Attacked it with 100 jailbreak and prompt-injection scenarios in 5 languages, including Malay, Manglish and Tamil.
- Set up monitoring and evals on real pilot chats. Code compares the payment with what the customer asked for, an LLM judge looks for invented facts and unsafe replies, and people review flagged chats.

**What came out**

- **20+** verified product fixes, several for defects that could have moved money wrongly.
- **No safety-rule breach** in 51 full rounds.
- A round of 57 core scenarios runs unattended in **about 7 minutes**. By hand it would take an estimated 9 to 19 hours.
- **905** passing unit tests.
- An uncomfortable finding: two LLM judges agreed on **97.5%** of chats, but on only **26%** of the chats that either one failed. So a code-based outcome check and a blind gold set now run in shadow. Judges need judging too.

## Story 2: A pharmacy assistant that asks before it guesses

"Can I get the other one instead?" Which one? That is a made-up question, but the problem is real: patients and pharmacy staff need answers about medicines that are quick and also safe. This was CortexIQ, at TCS.

```mermaid
flowchart TD
    Q[Your question] --> S[Safety precheck]
    S --> I{Sure what<br>you mean?}
    I -->|not sure| J[An LLM judge<br>tries again]
    J --> I
    I -->|still not sure| F[Ask a follow-up<br>question]
    I -->|sure| C[Gather and check<br>the facts]
    F --> C
    C --> A[Write the reply or<br>the question]
    A --> G[Compliance gate,<br>then send]
```

**What I did**

- Designed the LangGraph flow, from the first safety check to the final compliance gate. A rejected answer becomes a safe standard reply.
- Moved short-term memory from MongoDB to Redis, then added token and semantic caching.
- Fine-tuned Qwen2.5-14B to find personal data, in place of Presidio.
- Led a team of 4.

**What came out**

The wait went from **about 7 s to 3 s**, and every step is traced. Sometimes the best answer in AI is "Which medicine do you mean?"

## What you get when you hire me

**Precision.** *"Almost right is just wrong with good manners."*\
At work: code checks every turn, and it checks the judge's quotes too.

**Judgement.** *"Knowing the answer is nice. Knowing when to stop looking is better."*\
At work: I compared two models over 684 chats. The larger one added no pass-rate gain at several times the cost, so the assistant stayed on the small one.

**Ownership.** *"I hand things back in better shape than I got them. Problems included."*\
At work: the testing goes on in the pilot. A failed real chat becomes a new test.

**Leadership.** *"Credit gets passed around. Blame stops at my desk."*\
At work: I lead a team of 3 at RHB Banking Group. Before that, I led a team of 4 at TCS.

## Tools I reach for

- **Agents:** LangGraph, LangChain, Azure AI Foundry, Vertex AI, Gemini, Claude, A2A, Agent Lightning
- **Testing and safety:** LLM-as-Judge, LLM user simulation, scenario testing, prompt-injection testing, PentAGI, MITRE ATT&CK, CVSS, threat modeling, PII/PHI redaction, fine-tuned Qwen2.5-14B
- **Data and platform:** Python, TypeScript, RAG, ChromaDB, Redis, AWS (Lambda, SQS, S3), Docker, Grafana

## Try it, read it

- [Two small demos](https://ravindra-portfolio-v1.web.app/#samples) with made-up data. Run a test customer and see why the chat passes or fails, or follow a request through CortexIQ.
- [Agentic RAG over financial reports](https://github.com/RavindraKupatkar/Agentic-RAG-with-OKF-support-with-observability-by-Grafana), my own project. One LangGraph graph indexes reports, a second answers with a confidence score.

## Say hello

[Portfolio](https://ravindra-portfolio-v1.web.app/) · [LinkedIn](https://www.linkedin.com/in/ravindragk/) · [ravindra.kupatkar@gmail.com](mailto:ravindra.kupatkar@gmail.com)

Kuala Lumpur. Open to relocation and remote. One month notice.

Is your brief still "something with AI"? Good. Bring it, I have questions.
