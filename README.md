<!-- ═══════════════════════ BANNER ═══════════════════════ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,40:203A43,100:2C5364&height=210&section=header&text=Ravindra%20Kupatkar&fontSize=54&fontColor=ffffff&animation=fadeIn&fontAlignY=34&desc=Agentic%20AI%20Engineer%20·%20LLM%20Systems%20·%20AI%20Security&descAlignY=55&descSize=17" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=2800&pause=700&color=22D3EE&center=true&vCenter=true&width=720&lines=Multi-agent+systems+running+in+production+banking;LangGraph+·+Azure+OpenAI+·+RAG+·+Agent+Evaluation;Red-teaming+AI+applications+with+agent+swarms;If+it+can't+be+evaluated%2C+it+doesn't+ship" alt="typing" />

<br/><br/>

<a href="https://www.linkedin.com/in/ravindragk/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://ravindra-portfolio-v1.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" /></a>
<a href="mailto:ravindra.kupatkar@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<img src="https://img.shields.io/badge/Kuala_Lumpur-UTC+8-2C5364?style=for-the-badge" />
<img src="https://komarev.com/ghpvc/?username=RavindraKupatkar&style=for-the-badge&color=22D3EE&label=VIEWS" />

</div>

<br/>

<!-- ═══════════════════════ SNAPSHOT ═══════════════════════ -->
<table>
<tr>
<td width="56%" valign="top">

### 🧭 &nbsp;Where I am

**Agentic AI Engineer** — RHB Banking Group, Digital Division
<sub>Kuala Lumpur, Malaysia · via Accord Innovations</sub>

I build multi-agent LLM systems for regulated environments, and I own
the part most teams skip: **proving the agent behaves before it ships.**

Three years before this at **Tata Consultancy Services**, delivering
production GenAI across banking, pharmaceutical, and automotive
clients — first architecture sketch through production handover.

Off-hours I point agent swarms at AI applications to find out what
breaks: CVE identification, CVSS scoring, MITRE ATT&CK threat models.

</td>
<td width="44%" valign="top">

### ⚡ &nbsp;Track record

| | |
|:--|:--|
| 🏭 | **3.5+ yrs** production GenAI |
| 🏦 | **3 regulated domains** shipped |
| 📉 | **7s → 3s** agent latency cut |
| 🎯 | **90%+** classification accuracy |
| 📊 | **100k+** records/month pipelines |
| 🔍 | **40%** better retrieval accuracy |
| 🛡️ | **Zero** PII/PHI exposure incidents |

</td>
</tr>
</table>

<br/>

<!-- ═══════════════════════ PIPELINE ═══════════════════════ -->
### 🧱 &nbsp;How I build agentic systems

<div align="center">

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

    D -.retrieve.-> V[(Vector Store<br/>pgvector · FAISS)]
    E -.state.-> R[(Redis<br/>Agent Memory)]
    F -.trace.-> O[(OpenTelemetry<br/>→ Langfuse)]

    classDef stage fill:#203A43,stroke:#22D3EE,stroke-width:2px,color:#fff
    classDef gate fill:#7C3AED,stroke:#C4B5FD,stroke-width:2px,color:#fff
    classDef store fill:#0F2027,stroke:#64748B,stroke-width:1px,color:#94A3B8
    classDef io fill:#22D3EE,stroke:#0891B2,color:#0F2027
    class B,C,D,E,H stage
    class F gate
    class V,R,O store
    class A,G io
```

<sub>Every stage auditable · guardrails before release · evaluation gates on every deploy</sub>

</div>

<br/>

<!-- ═══════════════════════ SAFETY ═══════════════════════ -->
### 🛡️ &nbsp;Defense-in-depth, because banking

<div align="center">

```mermaid
flowchart TD
    I([Raw Input]) --> P1[Deterministic<br/>PII/PHI Detection]
    P1 --> P2[Fine-tuned SLM<br/>Redaction Layer]
    P2 --> M[[Masked Payload]]
    M --> L[LLM Inference]
    L --> P3[Policy-based<br/>Validation]
    P3 --> P4[Response-level<br/>Compliance Check]
    P4 --> U{{Controlled<br/>Unmask}}
    U --> OUT([Safe Response])

    classDef guard fill:#7C3AED,stroke:#C4B5FD,stroke-width:2px,color:#fff
    classDef core fill:#203A43,stroke:#22D3EE,stroke-width:2px,color:#fff
    classDef term fill:#22D3EE,stroke:#0891B2,color:#0F2027
    class P1,P2,P3,P4,U guard
    class L,M core
    class I,OUT term
```

<sub>Nothing reaches the model unmasked · nothing reaches the user unverified</sub>

</div>

<br/>

<!-- ═══════════════════════ DOMAINS ═══════════════════════ -->
### 🌐 &nbsp;Domains I've shipped into

<table>
<tr>
<td width="33%" valign="top" align="center">

**🏦 Banking**

Contract extraction · risk detection · intelligent product search · RAG over financial documents · agent evaluation strategy

<sub>`regulated environment`</sub>

</td>
<td width="33%" valign="top" align="center">

**💊 Pharmaceutical**

Pharmacy-safe dialogue orchestration · PHI redaction · hallucination constraints · compliance gating

<sub>`zero-tolerance domain`</sub>

</td>
<td width="33%" valign="top" align="center">

**🚗 Automotive**

Regulatory-grade narrative classification · 30+ issue domains · 100k+ records

<sub>`NHTSA compliance`</sub>

</td>
</tr>
</table>

<br/>

<!-- ═══════════════════════ STACK ═══════════════════════ -->
### 🛠️ &nbsp;Stack

<details open>
<summary><b>🤖 &nbsp;LLMs, Agents & Orchestration</b></summary>
<br/>

![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Azure AI Foundry](https://img.shields.io/badge/AI_Foundry-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/GPT--4-412991?style=for-the-badge&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![Llama](https://img.shields.io/badge/Llama-0866FF?style=for-the-badge&logo=meta&logoColor=white)
<br/>
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-FF5A5F?style=for-the-badge)
![AutoGen](https://img.shields.io/badge/AutoGen-2F6FED?style=for-the-badge)
![Agent Lightning](https://img.shields.io/badge/Agent_Lightning-FFB900?style=for-the-badge&logo=microsoft&logoColor=white)
![DSPy](https://img.shields.io/badge/DSPy-0B5FFF?style=for-the-badge)
<br/>
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
![A2A](https://img.shields.io/badge/A2A_Protocol-4B5563?style=for-the-badge)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Tool Calling](https://img.shields.io/badge/Tool_·_Function_Calling-334155?style=for-the-badge)
![Agent Memory](https://img.shields.io/badge/Agent_Memory-334155?style=for-the-badge)
![Context Eng](https://img.shields.io/badge/Context_Engineering-334155?style=for-the-badge)

</details>

<details open>
<summary><b>📏 &nbsp;Evaluation, Observability & Safety</b></summary>
<br/>

![Ragas](https://img.shields.io/badge/Ragas-6F42C1?style=for-the-badge)
![DeepEval](https://img.shields.io/badge/DeepEval-8A2BE2?style=for-the-badge)
![Promptfoo](https://img.shields.io/badge/Promptfoo-FF6B35?style=for-the-badge)
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LLM-as-Judge](https://img.shields.io/badge/LLM--as--Judge-6F42C1?style=for-the-badge)
<br/>
![Langfuse](https://img.shields.io/badge/Langfuse-0A0A0A?style=for-the-badge)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-425CC7?style=for-the-badge&logo=opentelemetry&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Presidio](https://img.shields.io/badge/Presidio-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Guardrails](https://img.shields.io/badge/Guardrails-16A34A?style=for-the-badge)
![RLHF](https://img.shields.io/badge/RLHF-DB2777?style=for-the-badge)

</details>

<details open>
<summary><b>🔬 &nbsp;Serving, Fine-Tuning & Retrieval</b></summary>
<br/>

![vLLM](https://img.shields.io/badge/vLLM-FDBA74?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![LiteLLM](https://img.shields.io/badge/LiteLLM-4B5563?style=for-the-badge)
![PEFT](https://img.shields.io/badge/PEFT_·_LoRA-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
<br/>
![RAG](https://img.shields.io/badge/RAG-0F766E?style=for-the-badge)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6B6B?style=for-the-badge)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)

</details>

<details open>
<summary><b>☁️ &nbsp;Cloud, Data & Engineering</b></summary>
<br/>

![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Vertex AI](https://img.shields.io/badge/Vertex_AI-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Bedrock](https://img.shields.io/badge/Bedrock-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white)
<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
<br/>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![MLOps](https://img.shields.io/badge/MLOps_·_LLMOps-0EA5E9?style=for-the-badge)

</details>

<details open>
<summary><b>🔐 &nbsp;Offensive Security & AI Red-Teaming</b></summary>
<br/>

![MITRE](https://img.shields.io/badge/MITRE_ATT%26CK-C7002E?style=for-the-badge)
![CVSS](https://img.shields.io/badge/CVE_·_CVSS-B91C1C?style=for-the-badge)
![PenTest](https://img.shields.io/badge/Penetration_Testing-1F2937?style=for-the-badge&logo=kalilinux&logoColor=white)
![Red Team](https://img.shields.io/badge/Red_Teaming-991B1B?style=for-the-badge)
<br/>
![nmap](https://img.shields.io/badge/nmap-4682B4?style=for-the-badge)
![Metasploit](https://img.shields.io/badge/Metasploit-2596CD?style=for-the-badge&logo=metasploit&logoColor=white)
![sqlmap](https://img.shields.io/badge/sqlmap-DC2626?style=for-the-badge)
![Zero Trust](https://img.shields.io/badge/Zero_Trust_·_TEE-0F172A?style=for-the-badge)

</details>

<br/>

<!-- ═══════════════════════ CURRENT ═══════════════════════ -->
### 🔭 &nbsp;What's on my desk

```yaml
building:    agentic AI for a bank's digital division on Azure OpenAI
owning:      evaluation strategy — metrics, test frameworks, quality gates
researching: zero-trust runtime security for agent systems (TEE key custody)
learning:    Azure AI Foundry · SOC automation · deeper MITRE ATT&CK

thinking about:
  - how you prove an agent is safe, not just that it answered well
  - where agentic automation actually belongs in a security operations centre
  - the gap between a demo that works and a system a regulator accepts
```

<br/>

<!-- ═══════════════════════ STATS ═══════════════════════ -->
### 📊 &nbsp;Activity

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=RavindraKupatkar&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=22D3EE&icon_color=22D3EE&include_all_commits=true&count_private=true&rank_icon=github" />
<img width="41%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=RavindraKupatkar&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=22D3EE&langs_count=8" />

<br/><br/>

<img width="90%" src="https://streak-stats.demolab.com/?user=RavindraKupatkar&theme=tokyonight&hide_border=true&background=0D1117&ring=22D3EE&fire=22D3EE&currStreakLabel=22D3EE" />

<br/><br/>

<img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=RavindraKupatkar&theme=tokyo-night&hide_border=true&bg_color=0D1117&color=22D3EE&line=22D3EE&point=FFFFFF&area=true&radius=8" />

<br/><br/>

<img width="95%" src="https://github-profile-trophy.vercel.app/?username=RavindraKupatkar&theme=tokyonight&no-frame=true&no-bg=true&column=7&margin-w=6&margin-h=6" />

<br/><br/>

<!-- rendered by .github/workflows/snake.yml -->
<img width="95%" src="https://raw.githubusercontent.com/RavindraKupatkar/RavindraKupatkar/output/snake-dark.svg" alt="contribution snake" />

</div>

<br/>

<!-- ═══════════════════════ CERTS ═══════════════════════ -->
### 🎓 &nbsp;Certifications

<div align="center">

<a href="https://www.skills.google/public_profiles/2bc5198c-4684-4aa5-9b0c-5ff8ca65e9e7/badges/8497888"><img src="https://img.shields.io/badge/Google_Cloud-Applying_AI_Principles-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" /></a>
<a href="https://www.coursera.org/account/accomplishments/verify/2O71H4OD27TL"><img src="https://img.shields.io/badge/IBM-LangChain_%26_LangGraph-052FAD?style=for-the-badge&logo=ibm&logoColor=white" /></a>
<br/>
<a href="https://www.coursera.org/account/accomplishments/verify/A407SG3HSH6R"><img src="https://img.shields.io/badge/IBM-LangGraph_CrewAI_AutoGen-052FAD?style=for-the-badge&logo=ibm&logoColor=white" /></a>
<a href="https://www.coursera.org/account/accomplishments/verify/S364X4BHADFM"><img src="https://img.shields.io/badge/IBM-Advanced_RAG_%26_Vector_DBs-052FAD?style=for-the-badge&logo=ibm&logoColor=white" /></a>

</div>

<br/>

<div align="center">

### 💬 Talk to me about agentic architectures, LLM evaluation, or AI security

<a href="https://www.linkedin.com/in/ravindragk/"><img src="https://img.shields.io/badge/Let's_connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://ravindra-portfolio-v1.vercel.app/"><img src="https://img.shields.io/badge/See_my_work-000000?style=for-the-badge&logo=vercel&logoColor=white" /></a>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,60:203A43,100:0F2027&height=120&section=footer" width="100%" />

</div>
