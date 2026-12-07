<div align="center">

<img src="assets/hero.svg" alt="Mohammed Zufishan: animated banner" width="100%">

<p>
  <a href="https://www.linkedin.com/in/mohammed-zufishan-a7851b198"><img src="https://img.shields.io/badge/LinkedIn-connect-0a66c2?style=for-the-badge&logo=linkedin&labelColor=0b1020" alt="LinkedIn"></a>
  <a href="mailto:mohammedzufishan@gmail.com"><img src="https://img.shields.io/badge/Email-say%20hi-f472b6?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0b1020" alt="Email"></a>
  <img src="https://img.shields.io/badge/Bengaluru-India-22d3ee?style=for-the-badge&labelColor=0b1020" alt="Bengaluru">
  <img src="https://komarev.com/ghpvc/?username=Zufishan14&style=for-the-badge&color=a78bfa&label=PROFILE+VIEWS" alt="Profile views">
</p>

**[🧭 Pick your path](#-pick-your-path)** · **[🛠️ Stack](#%EF%B8%8F-stack-click-to-explore)** · **[💼 Experience](#-experience)** · **[🚀 Projects](#-projects)** · **[🏆 Wins](#-wins)** · **[📊 Stats](#-stats)**

</div>

---

## 🎬 Hi, I'm Zufishan

<div align="center">
  <img src="assets/terminal.svg" alt="Animated terminal introduction" width="90%">
</div>

I build **data-heavy, AI-powered enterprise software from the database up**: multi-tenant PostgreSQL data models, ingestion pipelines that turn email, chat and webhooks into structured records, and LLM features that ship to production. I do my best work on **0 → 1** products where I own the problem end to end.

---

## 🧭 Pick your path

Click whichever sounds like you.

<details>
<summary><b>👔 I'm hiring</b> &nbsp;<sub>(the 20-second version)</sub></summary>

<br>

| | |
|---|---|
| **Role** | Software Engineer, full-stack with a strong backend and data lean |
| **Now** | G Five Mart, building *G5 Map* as a custom Odoo module |
| **Before** | Kroolo, built most of a multi-tenant BSM/ITSM platform and the Slack and Teams AI bots |
| **Superpower** | Schema design, integrations, shipping LLM features reliably |
| **Education** | B.Tech CS (AI & ML), Dayananda Sagar University, 2025 |
| **Reach me** | [LinkedIn](https://www.linkedin.com/in/mohammed-zufishan-a7851b198) · [Email](mailto:mohammedzufishan@gmail.com) |

</details>

<details>
<summary><b>🧑‍💻 I'm an engineer</b> &nbsp;<sub>(show me the hard parts)</sub></summary>

<br>

- **Tenant isolation:** a multi-tenant PostgreSQL schema designed from scratch with strict org-level isolation, indexing, full-text search and PL/pgSQL logic.
- **Idempotent ingestion:** Gmail (Pub/Sub push), Outlook (Graph notifications), Slack, Teams, portal and bulk imports all become tickets, with replies threaded onto the right record.
- **SLA engine:** response and resolution timers computed from each ticket's event history, with timezone-aware business hours, pause/resume and breach detection.
- **High-volume bots:** one multi-tenant FastAPI service for Slack and Teams with signature verification, Redis dedup, rate limits and async Celery processing.

</details>

<details>
<summary><b>🤝 I want to build something together</b></summary>

<br>

I enjoy early-stage product work, hackathons and AI agent tooling. If you have a messy problem and a blank repo, [email me](mailto:mohammedzufishan@gmail.com).

</details>

---

## 🧠 How I think about data

The shape of the ticket-ingestion pipeline I built at Kroolo:

```mermaid
flowchart LR
    G([📧 Gmail<br/>Pub/Sub]) --> I
    O([📨 Outlook<br/>Graph]) --> I
    S([💬 Slack / Teams]) --> I
    P([🌐 Portal / Bulk import]) --> I
    I{{🔁 Idempotent<br/>ingestion}} --> T[(🗄️ Multi-tenant<br/>PostgreSQL)]
    T --> SLA[⏱️ SLA engine]
    T --> AI[🤖 LLM features]
    SLA --> D([📊 Dashboards])
    AI --> D
    classDef hot fill:#f472b6,stroke:#be185d,color:#111;
    classDef cool fill:#22d3ee,stroke:#0e7490,color:#111;
    class I hot
    class T cool
```

---

## 🛠️ Stack (click to explore)

<details>
<summary><b>🐍 Languages</b></summary>

<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

</details>

<details>
<summary><b>⚙️ Backend and integrations</b></summary>

<br>

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white)
![Odoo](https://img.shields.io/badge/Odoo-714B67?style=flat-square&logo=odoo&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white)

Slack API · Microsoft Bot Framework · Adaptive Cards · Microsoft Graph · Gmail API · Google Pub/Sub · Webhooks · OAuth 2.0

</details>

<details>
<summary><b>🗄️ Data</b></summary>

<br>

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

Schema design · PL/pgSQL · full-text search · event ingestion · idempotent processing

</details>

<details>
<summary><b>🤖 AI and LLM</b></summary>

<br>

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)

LangGraph · RAG · embeddings · tool calling · agent orchestration · MCP · Portkey · SSE streaming

</details>

<details>
<summary><b>🎨 Frontend and cloud</b></summary>

<br>

![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

TanStack Query · Zustand · shadcn/ui · AWS (EC2, S3, Lambda) · CI/CD

</details>

---

## 💼 Experience

<details open>
<summary><b>G Five Mart</b> · Software Engineer · <sub>Oct 2026 – Present</sub></summary>

<br>

- Developed **G5 Map** as a custom Odoo module (Python, PostgreSQL), end to end from data model to deployment.
- Building new platform features across backend services, APIs and frontend.

</details>

<details>
<summary><b>Kroolo</b> · Associate Software Engineer · <sub>Jul 2025 – Sep 2026</sub></summary>

<br>

**Business Service Management platform** · TypeScript, Next.js, PostgreSQL/Supabase
- Built most of the BSM/ITSM platform: ticketing, portals, knowledge base and analytics.
- Owned the data architecture, a multi-tenant schema designed from scratch.
- Built ingestion pipelines from Gmail, Outlook, Slack, Teams, the portal and bulk imports.
- Built the SLA engine and shipped LLM features: an AI assistant, ticket chat, auto-generated knowledge articles and PDF/DOCX/web-page to Markdown conversion.

**AI Enterprise Search** · Python, FastAPI, Celery, MongoDB, Redis
- Built the Slack and Microsoft Teams bots that bring the AI agent into chat for every customer org.
- Built the Skills section of the AI chat (160+ skill catalog, spec validation) and worked on the integrations frontend for 15+ data sources.

</details>

<details>
<summary><b>NTT DATA</b> · Software Engineering Intern · <sub>Feb – May 2025</sub></summary>

<br>

- Built a Django MIS reporting portal with role-based access and real-time dashboards.
- Cut report generation time by **60%** by optimizing PostgreSQL queries and backend workflows.

</details>

---

## 🚀 Projects

<table>
<tr>
<td valign="top" width="50%">

### 🧩 AgentFlow
🥉 *3rd place, MicroLabs Hackathon 2025*

A drag-and-drop builder for multi-step AI agents.

<details><summary>Under the hood</summary>

- LangGraph for planning, tool calling and memory
- End-to-end RAG pipeline
- MCP-style tool layer for Jira, Google Drive and Slack
- Guardrails run before any automated action

</details>

</td>
<td valign="top" width="50%">

### 🎥 Intelligent Video Surveillance
*Computer vision, 2024–2025*

Real-time surveillance with a modular, cloud-ready design.

<details><summary>Under the hood</summary>

- YOLOv8, FaceNet, LSTM and OpenCV
- 92%+ accuracy
- Built for cloud deployment and IoT integration

</details>

</td>
</tr>
</table>

---

## 🏆 Wins

- 🥉 **3rd place**, MicroLabs Hackathon 2025, for AgentFlow
- 📄 Presented a research paper at **IconDeepCOM 2025**
- 🎤 Co-organized the **Future of Work Hackathon** (140+ participants) and Hacker Ring 2025
- 🤝 Represented Kroolo at DevHacks 2.0

---

## 📊 Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Zufishan14&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats">
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Zufishan14&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages">

<details>
<summary>🥚 <sub>psst… there's a secret here</sub></summary>

<br>

`↑ ↑ ↓ ↓ ← → ← → B A`: nothing happens, but you tried. Thanks for scrolling all the way down. 💜

</details>

<sub>Built with ☕ in Bengaluru</sub>

</div>