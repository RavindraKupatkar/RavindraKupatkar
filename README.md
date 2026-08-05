<div align="center">

# $\color{#22d3ee}{\textsf{RAVINDRA KUPATKAR}}$

### $\color{#a78bfa}{\textsf{Agentic AI Engineer}}$ · $\color{#34d399}{\textsf{LLM Systems}}$ · $\color{#f87171}{\textsf{AI Security}}$

$\color{#94a3b8}{\textsf{Kuala Lumpur, Malaysia · UTC+8}}$

**[LinkedIn](https://www.linkedin.com/in/ravindragk/)** · **[Portfolio](https://ravindra-portfolio-v1.vercel.app/)** · **[Email](mailto:ravindra.kupatkar@gmail.com)**

</div>

```mermaid
flowchart LR
    R["<b>Multi-agent systems for regulated environments</b><br/><br/>I own the part most teams skip:<br/><b>proving the agent behaves before it ships</b>"]
    classDef hero fill:#0f172a,stroke:#22d3ee,stroke-width:3px,color:#e2e8f0,font-size:15px
    class R hero
```

---

### $\color{#22d3ee}{\textsf{Contents}}$

[Currently](#currently) · [Track record](#track-record) · [Agent pipeline](#how-i-build-agentic-systems) · [Attack surface](#attack-surface-of-an-agent) · [Retrieval](#retrieval-architecture) · [Evaluation](#how-a-change-earns-its-way-to-production) · [Domains](#domains) · [Stack](#stack) · [Timeline](#timeline) · [Learning now](#learning-now) · [Certifications](#certifications) · [Open to](#open-to)

---

## $\color{#22d3ee}{\textsf{Currently}}$

**Agentic AI Engineer** — RHB Banking Group, Digital Division *(via Accord Innovations)*

Building agentic AI on **Azure OpenAI** and **Azure AI Foundry** inside a regulated banking
environment. I own evaluation strategy for the division's LLM applications: which metrics
matter, what the test frameworks look like, and what has to pass before anything ships.

Three years before this at **Tata Consultancy Services**, delivering production GenAI for
banking, pharmaceutical, and automotive clients — first architecture sketch through
production handover.

Off-hours I point agent swarms at AI applications to find out what breaks: CVE
identification, CVSS scoring, threat models mapped to MITRE ATT&CK.

```diff
+ what I actually do
+   design multi-agent architectures that survive audit
+   build the evaluation gates that decide what ships
+   red-team AI systems before someone else does
- what I don't do
-   demos that work once on a happy path
-   "the model decided" as an explanation
```

> [!NOTE]
> Most production work is client-side and closed-source. What's public is the research and
> tooling side. The architecture below is how I actually build these systems — that's the
> part worth reading.

---

## $\color{#22d3ee}{\textsf{Track record}}$

| | | |
|:--|:--|:--|
| $\color{#34d399}{\textsf{3.5+ yrs}}$ | production Generative AI | banking · pharma · automotive |
| $\color{#34d399}{\textsf{7s → 3s}}$ | agent response latency | moved agent memory to Redis |
| $\color{#34d399}{\textsf{90\\%+}}$ | classification accuracy | 30+ issue domains, 100k+ records |
| $\color{#34d399}{\textsf{60\\% / 35\\%}}$ | review time cut / accuracy gained | LLM contract extraction |
| $\color{#34d399}{\textsf{40\\%}}$ | retrieval accuracy gained | over the keyword search it replaced |
| $\color{#34d399}{\textsf{100k+}}$ | records per month | production cloud pipelines |
| $\color{#f87171}{\textsf{Zero}}$ | PII/PHI exposure incidents | across regulated deployments |

---

## $\color{#22d3ee}{\textsf{How I build agentic systems}}$

Every stage is a separate node with its own contract. Nothing reaches the user without
passing a compliance gate, and every hop is traceable after the fact.

```mermaid
flowchart LR
    A([Query]) --> B[Intent<br/>Classification]
    B --> C[Clarification]
    C --> D[Contextual<br/>Grounding]
    D --> E[Response<br/>Generation]
    E --> F{Compliance<br/>Gate}
    F -->|pass| G([Response])
    F -->|fail| H[Redact / Retry]
    H --> E

    D -.retrieve.-> V[(Vector Store)]
    E -.state.-> R[(Redis<br/>Agent Memory)]
    F -.trace.-> O[(OpenTelemetry<br/>Langfuse)]

    classDef stage fill:#1e3a5f,stroke:#22d3ee,stroke-width:2px,color:#fff
    classDef gate fill:#5b21b6,stroke:#c4b5fd,stroke-width:2px,color:#fff
    classDef store fill:#0f172a,stroke:#64748b,color:#94a3b8
    classDef io fill:#22d3ee,stroke:#0891b2,color:#0f172a
    class B,C,D,E,H stage
    class F gate
    class V,R,O store
    class A,G io
```

<details>
<summary><b>▸ Why it's shaped this way</b></summary>

<br/>

**Separate nodes, not one mega-prompt.** A single prompt doing intent detection, retrieval,
generation and safety checking is untestable — when it fails you cannot say which part
failed. Discrete stages mean each one gets its own eval set.

**The compliance gate is terminal, not advisory.** It sits between generation and the user,
and it can reject. Systems where the safety check is a suggestion the model may ignore are
not safe systems.

**Agent memory in Redis, not the document store.** State reads happen every turn. Keeping
them in MongoDB alongside documents cost ~7s per query; Redis took it to ~3s. Different
access patterns want different stores.

**Trace everything.** In a regulated domain, "the model decided" is not an answer.
OpenTelemetry spans across every node mean any response can be reconstructed months later.

</details>

---

## $\color{#f87171}{\textsf{Attack surface of an agent}}$

Agentic systems fail in ways classic appsec doesn't cover. This is the map I threat-model
against, aligned to MITRE ATT&CK where techniques correspond.

```mermaid
flowchart TD
    U([Untrusted Input]) --> PI[Prompt Injection]
    PI --> A[Agent Reasoning Loop]

    A --> T1[Tool Invocation]
    A --> M[(Agent Memory)]
    A --> S[(Secrets / Creds)]

    T1 --> TA[Tool Abuse<br/>unintended calls]
    M --> MP[Memory Poisoning<br/>persisted injection]
    S --> CT[Credential Theft<br/>through agent chain]
    TA --> LM[Lateral Movement<br/>agent to agent]

    TA --> D{{Zero-Trust Controls}}
    MP --> D
    CT --> D
    LM --> D

    D --> C1[Least-privilege<br/>tool scoping]
    D --> C2[Sandboxed<br/>execution]
    D --> C3[TEE key custody<br/>SGX · Nitro Enclaves]
    D --> C4[Output<br/>validation]

    classDef threat fill:#7f1d1d,stroke:#f87171,stroke-width:2px,color:#fff
    classDef core fill:#1e3a5f,stroke:#22d3ee,stroke-width:2px,color:#fff
    classDef ctrl fill:#065f46,stroke:#34d399,stroke-width:2px,color:#fff
    classDef gate fill:#5b21b6,stroke:#c4b5fd,stroke-width:2px,color:#fff
    class U,PI,TA,MP,CT,LM threat
    class A,T1,M,S core
    class C1,C2,C3,C4 ctrl
    class D gate
```

> [!WARNING]
> The dangerous assumption in most agent deployments: that the tool layer inherits the
> trust level of the user who started the conversation. It doesn't. An injected instruction
> three hops deep runs with the agent's credentials, not the attacker's.

<details>
<summary><b>▸ The defense-in-depth stack I ship with</b></summary>

<br/>

```mermaid
flowchart TD
    I([Raw Input]) --> P1[Deterministic<br/>PII/PHI Detection]
    P1 --> P2[Fine-tuned SLM<br/>Redaction Layer]
    P2 --> M[[Masked Payload]]
    M --> L[LLM Inference]
    L --> P3[Policy-based<br/>Validation]
    P3 --> P4[Response-level<br/>Compliance Check]
    P4 --> U{{Controlled Unmask}}
    U --> OUT([Safe Response])

    classDef guard fill:#5b21b6,stroke:#c4b5fd,stroke-width:2px,color:#fff
    classDef core fill:#1e3a5f,stroke:#22d3ee,stroke-width:2px,color:#fff
    classDef term fill:#22d3ee,stroke:#0891b2,color:#0f172a
    class P1,P2,P3,P4,U guard
    class L,M core
    class I,OUT term
```

```diff
+ unmask AFTER compliance verification
- unmask BEFORE, and hope the check catches it
```

Nothing reaches the model unmasked. Nothing reaches the user unverified. I've run this two
ways: Microsoft Presidio for deterministic detection, then later a fine-tuned Qwen2.5-14B
SLM that removed the external dependency without loosening the policy checks.

</details>

---

## $\color{#22d3ee}{\textsf{Retrieval architecture}}$

RAG is easy to demo and hard to make accurate. Most of the work sits upstream of the model.

```mermaid
flowchart LR
    D([Documents]) --> CH[Chunking<br/>semantic + overlap]
    CH --> EM[Embedding<br/>pipeline]
    EM --> VS[(Vector Store<br/>pgvector · FAISS · Pinecone)]

    Q([Query]) --> QR[Query<br/>rewriting]
    QR --> HY[Hybrid Search<br/>dense + keyword]
    VS --> HY
    HY --> RR[Rerank]
    RR --> CX[Context<br/>assembly]
    CX --> G[Generation]
    G --> AN([Grounded Answer])

    CX -.budget.-> LC[Long-context<br/>optimization]
    G -.cache.-> SC[(Semantic Cache)]

    classDef ing fill:#1e3a5f,stroke:#22d3ee,stroke-width:2px,color:#fff
    classDef ret fill:#0f766e,stroke:#5eead4,stroke-width:2px,color:#fff
    classDef store fill:#0f172a,stroke:#64748b,color:#94a3b8
    classDef io fill:#22d3ee,stroke:#0891b2,color:#0f172a
    class CH,EM,CX,G,LC ing
    class QR,HY,RR ret
    class VS,SC store
    class D,Q,AN io
```

<details>
<summary><b>▸ Where retrieval accuracy actually comes from</b></summary>

<br/>

| Lever | Impact | Note |
|:--|:--|:--|
| Chunking strategy | $\color{#34d399}{\textsf{High}}$ | Semantic boundaries beat fixed windows almost always |
| Query rewriting | $\color{#34d399}{\textsf{High}}$ | Users don't phrase queries like documents are written |
| Hybrid search | $\color{#34d399}{\textsf{High}}$ | Dense alone misses exact identifiers, codes, product names |
| Reranking | $\color{#fbbf24}{\textsf{Medium-high}}$ | Cheap accuracy win, most teams skip it |
| Bigger model | $\color{#f87171}{\textsf{Low}}$ | Rarely the bottleneck when retrieval is the problem |

The 40% contextual accuracy gain on a bank product search pipeline came from the top three
rows, not from changing models.

</details>

---

## $\color{#a78bfa}{\textsf{How a change earns its way to production}}$

This is the part I own now, and the part most teams treat as optional.

```mermaid
flowchart LR
    C([Prompt / Agent<br/>Change]) --> DS[Eval Dataset<br/>golden + adversarial]
    DS --> R1[Ragas<br/>faithfulness · relevance]
    DS --> R2[DeepEval<br/>assertions]
    DS --> R3[Promptfoo<br/>matrix comparison]
    DS --> R4[LLM-as-Judge]

    R1 --> AG{Quality Gates}
    R2 --> AG
    R3 --> AG
    R4 --> AG

    AG -->|regression| RJ[Reject<br/>+ diff report]
    AG -->|pass| HR[Human Review<br/>edge cases]
    HR --> SH([Ship])
    SH --> PR[Production Traces]
    PR -.feed back.-> DS

    classDef ev fill:#1e3a5f,stroke:#22d3ee,stroke-width:2px,color:#fff
    classDef gate fill:#5b21b6,stroke:#c4b5fd,stroke-width:2px,color:#fff
    classDef bad fill:#7f1d1d,stroke:#f87171,color:#fff
    classDef io fill:#22d3ee,stroke:#0891b2,color:#0f172a
    class DS,R1,R2,R3,R4,HR,PR ev
    class AG gate
    class RJ bad
    class C,SH io
```

> [!IMPORTANT]
> The loop back from production traces into the eval dataset is the whole point. An eval set
> that never grows stops catching anything after the second month.

---

## $\color{#22d3ee}{\textsf{Domains}}$

<table>
<tr><td width="33%" valign="top">

**🏦 Banking**

Contract extraction · risk detection · intelligent product search · RAG over financial documents · agent evaluation strategy

`regulated environment`

</td><td width="33%" valign="top">

**💊 Pharmaceutical**

Pharmacy-safe dialogue orchestration · PHI redaction · hallucination constraints · compliance gating

`zero-tolerance domain`

</td><td width="33%" valign="top">

**🚗 Automotive**

Regulatory-grade narrative classification · 30+ issue domains · 100k+ records

`NHTSA compliance`

</td></tr>
</table>

---

## $\color{#22d3ee}{\textsf{Stack}}$

<details open>
<summary><b>▸ LLMs, agents & orchestration</b></summary>

<br/>

```yaml
models:        Azure OpenAI · Azure AI Foundry · Anthropic Claude · GPT-4 · Gemini · Llama
orchestration: LangGraph · LangChain · CrewAI · AutoGen · Microsoft Agent Lightning
patterns:      multi-agent systems · autonomous agents · tool & function calling
               structured outputs (JSON Schema) · agent memory · context engineering
               long-context optimization
protocols:     MCP (Model Context Protocol) · A2A (Agent-to-Agent)
optimization:  DSPy · prompt engineering · token & semantic caching · cost optimization
automation:    n8n
```

</details>

<details open>
<summary><b>▸ Evaluation, observability & safety</b></summary>

<br/>

```yaml
evaluation:    Ragas · DeepEval · Promptfoo · LangSmith · LLM-as-Judge
               human feedback evaluation · RLHF · benchmarking
observability: OpenTelemetry · Langfuse · Grafana · production tracing
               Harness Engineering practices
safety:        guardrails · responsible AI · policy-based validation
               PII/PHI redaction (Microsoft Presidio · fine-tuned SLM)
               regulatory compliance · AI governance
```

</details>

<details open>
<summary><b>▸ Serving, fine-tuning & retrieval</b></summary>

<br/>

```yaml
serving:       vLLM · Ollama · LiteLLM
fine-tuning:   PEFT · LoRA · Qwen2.5-14B-Instruct · Hugging Face · PyTorch · TensorFlow
retrieval:     RAG · semantic search · embedding pipelines · chunking strategies
vector stores: pgvector · FAISS · Pinecone · ChromaDB
graph:         Neo4j
compute:       GPU / vCPU optimization
```

</details>

<details open>
<summary><b>▸ Cloud, data & engineering</b></summary>

<br/>

```yaml
azure:    Azure OpenAI · Azure AI Foundry · Azure AI Services
aws:      Bedrock · SageMaker · Lambda · SQS · S3 · Nitro Enclaves
gcp:      Vertex AI · Model Armor
data:     PostgreSQL (pgvector) · MongoDB · Redis · Neo4j
backend:  Python · FastAPI · REST · GraphQL · microservices
platform: Docker · CI/CD · Git · MLOps · LLMOps
```

</details>

<details open>
<summary><b>▸ Offensive security & AI red-teaming</b></summary>

<br/>

```yaml
frameworks: MITRE ATT&CK · threat modeling · zero-trust architecture
practice:   penetration testing · red teaming · vulnerability assessment
            CVE identification · CVSS scoring
tooling:    nmap · metasploit · sqlmap · sandboxed container execution
research:   TEE key custody (Intel SGX · AWS Nitro Enclaves)
            agentic attack surface: prompt injection · tool abuse
            credential theft through agent chains · lateral movement
```

</details>

---

## $\color{#22d3ee}{\textsf{Timeline}}$

```mermaid
timeline
    title From ML notebooks to production agent systems
    2023 : B.Tech Computer Science
         : Joined Tata Consultancy Services
    2024 : LLM contract extraction and risk detection on GCP Vertex AI
         : LangChain RAG pipelines for banking product search
    2025 : NHTSA narrative classification at regulatory grade
         : QA scenario generation on AWS with Claude
         : Started CortexIQ multi-agent pharmacy-safe orchestration
    2026 : Presidio to fine-tuned SLM safety stack
         : Agent Lightning RL from production traffic
         : Moved to Kuala Lumpur, RHB Banking Group digital division
         : Agentic penetration testing and AI red-teaming research
```

---

## $\color{#34d399}{\textsf{Learning now}}$

```yaml
deep:      Azure AI Foundry - evaluation tooling and agent deployment surface
expanding: SOC automation - where agentic workflows fit in security operations
           MITRE ATT&CK beyond threat modeling into detection engineering
reading:   agent security literature, prompt injection defenses that actually hold

open questions I'm chewing on:
  - how do you prove an agent is safe, not merely that it answered well?
  - what belongs inside an autonomous loop, and what needs a human in it?
  - the gap between a demo that works and a system a regulator accepts
```

---

## $\color{#22d3ee}{\textsf{Certifications}}$

| Credential | Issuer | |
|:--|:--|:--|
| Applying AI Principles with Google Cloud | Google | [verify ↗](https://www.skills.google/public_profiles/2bc5198c-4684-4aa5-9b0c-5ff8ca65e9e7/badges/8497888) |
| Agentic AI with LangChain and LangGraph | IBM · Coursera | [verify ↗](https://www.coursera.org/account/accomplishments/verify/2O71H4OD27TL) |
| Agentic AI with LangGraph, CrewAI and AutoGen | IBM · Coursera | [verify ↗](https://www.coursera.org/account/accomplishments/verify/A407SG3HSH6R) |
| Advanced RAG with Vector Databases and Retrievers | IBM · Coursera | [verify ↗](https://www.coursera.org/account/accomplishments/verify/S364X4BHADFM) |

**Education** — B.Tech, Computer Science and Engineering · Annasaheb Dange College of Engineering and Technology, Sangli · 2019–2023

---

## $\color{#34d399}{\textsf{Open to}}$

> [!TIP]
> **Open to Senior / Lead Agentic AI Engineer roles.**
> Interested in teams building agent systems that have to survive real constraints —
> regulation, adversaries, latency budgets, auditors.
> Malaysia · Singapore · Europe · Australia & New Zealand · Remote

Talk to me about agentic architectures, LLM evaluation, or AI security.

<div align="center">

**[LinkedIn](https://www.linkedin.com/in/ravindragk/)** · **[Portfolio](https://ravindra-portfolio-v1.vercel.app/)** · **[Email](mailto:ravindra.kupatkar@gmail.com)**

$\color{#64748b}{\textsf{Built without a single external image. Everything here renders natively on GitHub.}}$

</div>
