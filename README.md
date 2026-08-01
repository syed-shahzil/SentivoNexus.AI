<!-- ╔══════════════════════════════════════════════════════════════════════╗ -->
<!-- ║                          S E N T I V O N E X U S . A I                 ║ -->
<!-- ╚══════════════════════════════════════════════════════════════════════╝ -->

<div align="center">

<img src="images/logo.jpeg" alt="SentivoNexus.AI" width="100%" />

<h1>🧠 SentivoNexus.AI</h1>

### The open-source, deeply-optimized meeting intelligence platform
**Real-time video calls · Tone-aware speaker analytics · Hybrid-RAG meeting assistant**

<p>
  <em>"Let the flow of your business go."</em>
</p>

<p>
  <img alt="Open Source" src="https://img.shields.io/badge/Open%20Source-%E2%9D%A4-ff4d6d?style=for-the-badge" />
  <img alt="License" src="https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge" />
  <img alt="Agentic AI" src="https://img.shields.io/badge/Architecture-Agent--Ready-a855f7?style=for-the-badge" />
  <img alt="Status" src="https://img.shields.io/badge/Status-Active-06b6d4?style=for-the-badge" />
</p>

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white" />
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.11x-009688?logo=fastapi&logoColor=white" />
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white" />
  <img alt="WebRTC" src="https://img.shields.io/badge/WebRTC-Signaling-333333?logo=webrtc&logoColor=white" />
  <img alt="ChromaDB" src="https://img.shields.io/badge/ChromaDB-Vector-FFB000" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/Neon-PostgreSQL-4169E1?logo=postgresql&logoColor=white" />
</p>

<p>
  <a href="https://github.com/syed-shahzil"><img alt="GitHub" src="https://img.shields.io/badge/Built%20by-syed--shahzil-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
  <a href="https://www.linkedin.com/posts/syedshahzil_sentivonexusai-opensource-agenticai-ugcPost-7475094208899432448-IpNi/?utm_source=social_share_send&utm_medium=android_app&rcm=ACoAAE1jRpYBEgD-QM3WLS4ZOhvXMFSpsWZJZQo&utm_campaign=copy_link"><img alt="Watch the demo" src="https://img.shields.io/badge/▶%20Watch-Full%20Workflow%20Demo-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
</p>

</div>

---

## 🌟 Overview

**SentivoNexus.AI** is a specialized, end-to-end **business meeting intelligence tool** — and a genuinely
**open-source, production-grade implementation** of a category that is almost always locked behind closed
SaaS walls.

It doesn't just *record* meetings. It **understands** them. Every conversation is turned into structured,
searchable knowledge: who said what, what was decided, what's still open — and, uniquely, **how things were
actually said**. SentivoNexus reads the *tone* behind the words, not just the words themselves.

The whole system is built to be **transparent (no black boxes), highly optimized, and agent-ready** — a
foundation you can read, run, extend, and trust.

> 💡 **What makes it rare:** open meeting platforms usually stop at "transcribe + summarize." SentivoNexus
> goes further with **pre-computed semantic segments for metadata search**, **tone/sarcasm-aware speaker
> analytics**, an **explainable** speaker-summary engine, and a **hybrid-RAG assistant** — all open source.

---

## 🏭 Why It Matters

Modern teams live in meetings, yet the *intelligence* of those meetings evaporates the moment the call ends.
Transcripts pile up unread. Decisions get lost. And critically — **text alone hides intent.**

SentivoNexus closes that gap:

- 🗂️ **Institutional memory that's actually searchable** — ask questions across months of meetings.
- 🎭 **Tone-aware insight** — surfaces friction, dominance, hesitation and sarcasm that transcripts miss.
- 🤝 **Better collaboration** — understand *how* a teammate communicated, not just what they typed.
- 🔓 **Open & ownable** — self-hostable, inspectable, and free of vendor lock-in.

This is meeting intelligence built for the next era of work — **explainable, tone-aware, and agent-ready.**

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🎥 WebSocket-Based Video Calling
Low-latency **WebRTC** calls with a dedicated signaling layer — room creation, a host-controlled
**join request / accept** flow, and peer-to-peer media. No third-party meeting SDK in the loop.

</td>
<td width="50%" valign="top">

### 🧩 Pre-Computed Semantic Segments
Instead of dumping a raw transcript, every meeting is distilled into **5 structured segments**
(overview, tasks, decisions, open issues, notable moments) **and** retrieval-optimized chunks —
purpose-built for **metadata search**, not generic transcription.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎭 Tone-Aware Speaker Analytics
This is the headline. SentivoNexus measures **how words are actually spoken** — confidence, dominance,
stress, engagement, hesitation, emotion and **sarcasm probability** — from the real audio signal.

> **Example:** a transcript line reads *"Oh wow, great job finishing it a month late."* On paper it looks
> polite. The tone analysis flags **high sarcasm + frustration** — the meaning text alone would miss.
> Invaluable for future business collaboration where *intent* matters as much as words.

</td>
<td width="50%" valign="top">

### 🔍 Explainable Speaker Summary — No Black Box
Every behavioural label is **traceable to the exact sentences** that produced it. You don't just get a
score; you see **which lines** fell into each class. Full transparency, zero hand-waving.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 Hybrid-RAG Chatbot
One assistant, two retrieval brains, chosen automatically:
- **Vectorless RAG** → structured DB tools for exact facts, counts, lists.
- **Vector RAG** → semantic search over meeting chunks for fuzzy, conceptual questions.

Token-streamed responses, tool-aware, with a transparent "glass-box" view of every step.

</td>
<td width="50%" valign="top">

### 📧 Email Support for Events
Built-in transactional email for verification and key account/meeting events — onboarding and
notifications handled out of the box.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

### 🧬 Future Agent-Ready Architecture
The tool layer, memory model, and streaming pipeline are designed so the assistant can grow from
*answering* to *acting* — scheduling, follow-ups, and autonomous meeting workflows — without re-architecting.

</td>
</tr>
</table>

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technologies |
|------|--------------|
| **Frontend** | React 18 · Vite · TailwindCSS · Framer Motion · WebRTC · Axios |
| **Signaling** | FastAPI · WebSockets · Redis · Metered TURN |
| **Backend / AI** | FastAPI · SQLAlchemy · Redis · Server-Sent Events |
| **AI & ML** | OpenAI · OpenRouter (Qwen, Llama-3.3-70B) · HF Whisper · librosa · SentenceTransformers (E5) |
| **Data** | Neon PostgreSQL · ChromaDB Cloud (vectors) · Redis (live state) |
| **Tooling** | `uv` (Python) · ESLint · Gradio (transparent test harness) |

</div>

### 🔄 The Intelligence Pipelines

```mermaid
flowchart LR
    A[🎙️ Live Audio Chunks] --> B[Whisper Transcription]
    A --> C[librosa Acoustic Analysis]
    C --> D[Behavioural Scores + Emotion + Sarcasm]
    B --> E[(Redis: merged chunks)]
    D --> E
    E --> F["GPT Segmentation<br/>5 structured segments"]
    E --> G["Semantic Chunking<br/>→ ChromaDB vectors"]
    E --> H["Speaker Aggregation<br/>→ LLM profiles + meeting intelligence"]
    F --> I[(Neon PostgreSQL)]
    H --> I
```

```mermaid
flowchart LR
    Q[💬 User Question] --> R{Hybrid RAG Router}
    R -->|facts / counts / lists| S["Vectorless RAG<br/>Structured SQL tools"]
    R -->|concepts / search| T["Vector RAG<br/>ChromaDB semantic search"]
    S --> U[LLM Compose + Stream]
    T --> U
    U --> V[🪄 Streamed Answer]
```

---

## 🧭 How It Works — Step by Step

> 🎬 A complete walkthrough — from sign-up to AI-powered meeting intelligence.

### 1️⃣ Sign Up — Real-Time Validation
Registration gives instant, live feedback as you type — no dead-end errors, no guesswork.

<p align="center"><img src="images/runTimeFeedbackDuringRegistration.png" alt="Real-time registration feedback" width="85%" /></p>

### 2️⃣ Welcome & Login
The landing experience and authentication flow, end-to-end.

<p align="center">
  <a href="Videos/welcomeAndLoginScreens.mp4">
    <img alt="Watch: Welcome & Login" src="https://img.shields.io/badge/▶%20Watch-Welcome%20%26%20Login-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white" />
  </a>
  <br/>
  <sub>Opens GitHub's built-in video player — full quality, sound on.</sub>
</p>

### 3️⃣ Dashboard Overview
A guided look at the homepage — the command center for rooms, history, and analytics.

<p align="center">
  <a href="Videos/homeScreenOverview.mp4">
    <img alt="Watch: Dashboard Overview" src="https://img.shields.io/badge/▶%20Watch-Dashboard%20Overview-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white" />
  </a>
  <br/>
  <sub>Opens GitHub's built-in video player — full quality, sound on.</sub>
</p>

### 4️⃣ Create a Room
Spin up a meeting room from the dashboard in one click.

<p align="center"><img src="images/createRoomInterfaceForm.png" alt="Create a room" width="85%" /></p>

### 5️⃣ Pre-Join / Device Check
Preview your camera and mic before entering — no surprises on the call.

<p align="center"><img src="images/prejoinMeetingScreen.png" alt="Pre-join screen" width="85%" /></p>

### 6️⃣ Admit Participants
Guests knock; the host sees who's requesting and **accepts or rejects** each join.

<p align="center"><img src="images/addParticipentsToMeeting.png" alt="Add participants" width="85%" /></p>

### 7️⃣ Run the Live Call
Crystal video, in-call controls, and silent **speaker-aware audio capture** powering the analytics later.

<p align="center"><img src="images/mainMeetingScreen.png" alt="Live video call" width="85%" /></p>

### 8️⃣ Explore Analytics
*(Screenshot coming soon — the module is fully built and shipping.)*

After the meeting ends, the Analytics module turns raw audio and transcript into structured intelligence:

- 🗣️ **Speaker Analysis** — talk-time, dominance, and engagement per participant
- 🎭 **Sentiment Analysis** — tone, emotion, and sarcasm probability, not just the words
- 🔍 **Explainable AI (XAI)** — every score traces back to the exact sentences that produced it
- 🧠 **Meeting Intelligence** — auto-segmented overview, decisions, tasks, and open issues
- 💬 **Conversation Insights** — friction, hesitation, and collaboration patterns, surfaced automatically

> 🧬 **Agent-Ready:** every meeting transcript feeds the **Vectorless RAG** pipeline, giving future autonomous
> agents structured, queryable memory to reason and retrieve over — not just a wall of text.

### 9️⃣ Chat With Your Meetings
*(Screenshot coming soon — the module is fully built and shipping.)*

The chatbot doesn't lean on a single retrieval strategy — it runs **three AI pipelines simultaneously**,
one of the platform's core architectural strengths:

- 🧮 **Vector RAG** — semantic search over meeting chunks for fuzzy, conceptual questions
- 🗄️ **Vectorless RAG** — structured DB tools for exact facts, counts, and lists
- 🛡️ **Safety-Aware RAG** — guards every response against unsafe, out-of-scope, or hallucinated answers

Together they let you ask anything — from *"what did we decide about pricing?"* to *"who sounded frustrated
in yesterday's call?"* — and get a fast, accurate, streamed answer you can trust.

<div align="center">

### 🎬 Prefer to watch it in action?

[![Watch the full workflow](https://img.shields.io/badge/▶%20Watch%20the%20Full%20Workflow%20on%20LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/posts/syedshahzil_sentivonexusai-opensource-agenticai-ugcPost-7475094208899432448-IpNi/?utm_source=social_share_send&utm_medium=android_app&rcm=ACoAAE1jRpYBEgD-QM3WLS4ZOhvXMFSpsWZJZQo&utm_campaign=copy_link)

</div>

---

## 🗂️ Project Structure

A three-service architecture — each part does one job well.

```mermaid
flowchart TD
    subgraph Client
        FE["🖥️ SN-Frontend<br/>React + Vite SPA"]
    end
    subgraph Realtime
        SS["📡 SentivoServer<br/>WebRTC Signaling 🔒 private"]
    end
    subgraph Intelligence
        BE["⚙️ SN-Backend<br/>FastAPI · AI Pipelines"]
    end

    FE -->|WSS signaling| SS
    FE -->|REST + SSE| BE
    FE <-->|P2P media| FE
    BE --> DB[("🐘 Neon PostgreSQL")]
    BE --> VDB[("🧮 ChromaDB Cloud")]
    BE --> RDS[("⚡ Redis")]
    BE --> AI[("🧠 OpenAI · OpenRouter · HF")]
```

```
SentivoNexus/
├── 🖥️  SN-Frontend/      → React + Vite client (UI, WebRTC, dashboards)   → see its README
├── ⚙️  SN-Backend/       → FastAPI AI backend (pipelines, RAG, analytics) → see its README
├── 📡  SentivoServer/    → WebRTC signaling server  🔒 kept private
├── 🖼️  images/           → README screenshots & brand assets
├── 🎬  Videos/            → README walkthrough videos
└── 📄  README.md         → you are here
```

> 🔒 **SentivoServer is intentionally kept private** for security reasons (signaling, TURN credentials,
> presence). The **frontend and backend are fully open** — explore their detailed architecture in
> [`SN-Frontend/README`](SN-Frontend/sn-frontend/README.md) and [`SN-Backend/README`](SN-Backend/README.md).

---

## 👨‍💻 Developer

<div align="center">

**Syed Shahzil Abbas** — *AI Engineer*

Designing explainable, tone-aware, agent-ready AI systems.

<a href="https://github.com/syed-shahzil">
  <img alt="GitHub @syed-shahzil" src="https://img.shields.io/badge/GitHub-@syed--shahzil-181717?style=for-the-badge&logo=github&logoColor=white" />
</a>

</div>

---

## 🧭 Explore the Codebase

<div align="center">

The platform is split into two open-source services — click through to explore either one in depth.

<table>
<tr>
<td width="50%" align="center" valign="top">

<h3>⚙️ Backend</h3>

**FastAPI · AI Pipelines · Hybrid-RAG · Analytics Engine**

The intelligence core — transcription, tone analysis, segmentation, and the multi-pipeline RAG engine all live here.

<a href="https://github.com/SentivoNexus/Backend">
  <img alt="Explore the Backend" src="https://img.shields.io/badge/Explore-Backend-06b6d4?style=for-the-badge&logo=fastapi&logoColor=white" />
</a>

</td>
<td width="50%" align="center" valign="top">

<h3>🖥️ Frontend</h3>

**React 18 · Vite · WebRTC · TailwindCSS**

The experience layer — real-time video calls, live dashboards, analytics views, and the chat interface.

<a href="https://github.com/SentivoNexus/Frontend">
  <img alt="Explore the Frontend" src="https://img.shields.io/badge/Explore-Frontend-a855f7?style=for-the-badge&logo=react&logoColor=white" />
</a>

</td>
</tr>
</table>

</div>

---

<div align="center">

### ⭐ If SentivoNexus.AI resonates with you, give it a star and follow the journey.

Built with precision, transparency, and a belief that **meeting intelligence should be open.**

<sub>SentivoNexus.AI — Let the flow of your business go. 🌊</sub>

<sub>© 2026 Syed Shahzil Abbas · Released under the MIT License.</sub>

</div>
