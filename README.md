<div align="center">

# 🧠 AURA — AI Unified Retrieval Assistant

**100% Air-Gapped Local Multimodal RAG Assistant & Sovereign AI with Zero-Cloud Egress**

[![Live Demo](https://img.shields.io/badge/Showcase_&_Portfolio-10B981?style=for-the-badge&logo=vercel&logoColor=white)](https://tharunkumark4743.netlify.app)
[![Electron](https://img.shields.io/badge/Electron-31-47848F?style=for-the-badge&logo=electron&logoColor=white)](https://www.electronjs.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![License](https://img.shields.io/badge/License-Proprietary-DC2626?style=for-the-badge)](LICENSE.md)

</div>

---

## 🖼️ Visual Preview & System Architecture

AURA unifies an **Electron 31** desktop shell and a **React 19 + Tailwind CSS v4** web interface over a **Java 21 / Spring Boot 3.3** backend, executing all document parsing, vector indexing, audio transcription, vision embedding, and LLM inference strictly on-device.

```mermaid
flowchart LR
    UI["Desktop (Electron 31) & Web UI (React 19 + Vite)"] -->|REST / WebSocket /ws/chat| API["Spring Boot 3.3 Core (Java 21)"]
    API -->|Apache PDFBox 3.0| Chunk["Async Chunker (500 / 100 overlap)"]
    API -->|Localhost Guard| Ollama["Ollama (llama3 & nomic-embed-text)"]
    API -->|In-Memory Cosine Index| SQLite[("SQLite aura.db (Vectors, Chats, Logs)")]
    API -->|Offline Sidecars| Py["Python Sidecars (faster-whisper & CLIP)"]
```

> **Architecture & Technical Documentation:** [System Architecture](docs/ARCHITECTURE.md) · [RAG Pipeline](docs/RAG_PIPELINE.md) · [Benchmarks](docs/BENCHMARKS.md) · [Technical Report (PDF)](REPORT.pdf)

---

## Existing Solutions & Critical Gaps

- **Cloud-Dependent AI Assistants**: Most RAG and multimodal assistants transmit sensitive documents, audio recordings, and images to external APIs, violating air-gapped, institutional, or privacy-strict environments.
- **Fragmented Multimodal Tooling**: Existing local setups often require separate tools for PDF parsing, speech-to-text, image indexing, and chat, lacking a unified interface and shared provenance.
- **Heavy Infrastructure Overhead**: Many self-hosted RAG stacks depend on external vector databases, Dockerized services, or complex multi-container orchestration rather than a single embedded runtime.
- **Unverified Outbound Egress**: Standard LLM clients rarely enforce network-level localhost guards, leaving room for accidental telemetry or external model calls.

---

## Proposed Solution

AURA provides a **100% air-gapped, single-runtime multimodal RAG workspace** that runs document ingestion, vector search, audio transcription, vision indexing, and LLM streaming entirely on-device:

- **Zero-Cloud Egress Enforcement**: OllamaInterceptor blocks any non-localhost/127.0.0.1 outbound requests, while Python sidecars run with TRANSFORMERS_OFFLINE=1 and HF_DATASETS_OFFLINE=1.
- **Unified Embedded Persistence**: Stores document chunks, embeddings, chat sessions, settings, and audit logs in a single local SQLite database (ura.db) with an in-memory cosine-similarity index.
- **Integrated Multimodal Sidecars**: Combines Apache PDFBox 3.0.2 for PDFs, `faster-whisper` (`whisper_sidecar.py`) for local audio transcription, and CLIP (`clip_sidecar.py`) for visual asset indexing.
- **Dual Desktop & Web Delivery**: Packages as a sandboxed Electron 31 desktop app (contextIsolation: true, sandbox: true) alongside a proxied React 19 + Vite web interface.

---

## Technical Approach & System Architecture

AURA coordinates a sandboxed **Electron 31** / **React 19** frontend with a **Java 21 / Spring Boot 3.3.0** core over REST and WebSockets (/ws/chat), delegating inference to local **Ollama** (`llama3`, `nomic-embed-text`) and offline Python sidecars.

```mermaid
flowchart TD
    Client["Client UI (Electron 31 / React 19 + Vite)"] -->|REST & WebSocket /ws/chat| Core["Spring Boot 3.3 Core (Java 21)"]
    Core -->|Async Worker| PDF["Apache PDFBox 3.0.2 Chunker (500 / 100 overlap)"]
    Core -->|OllamaInterceptor Localhost Guard| Ollama["Local Ollama (llama3 & nomic-embed-text)"]
    Core -->|Offline Env Guards| Whisper["faster-whisper Sidecar (whisper_sidecar.py)"]
    Core -->|Offline Env Guards| CLIP["CLIP Sidecar (clip_sidecar.py)"]
    PDF --> Store["In-Memory Cosine Index & SQLite (aura.db)"]
    Ollama --> Store
    Whisper --> Store
    CLIP --> Store
```

---

## Impact

- **Sovereign Data Privacy**: Enables teams and individuals to query sensitive PDFs, voice notes, and images with zero external network egress.
- **Zero-Database-Server Footprint**: Eliminates external vector DB setup by unifying vectors, metadata, chat history, and audit logs inside `aura.db`.
- **Verifiable Grounding**: Returns document- and page-level source citations with real-time token streaming and scoped Files Brain filtering.

---

## ✨ Key Features

- **Strict Zero-Cloud Egress**: Enforces localhost-only network boundaries via `OllamaInterceptor` (blocking any non-`localhost`/`127.0.0.1` outbound requests) and offline Python execution (`TRANSFORMERS_OFFLINE=1`, `HF_DATASETS_OFFLINE=1`).
- **Asynchronous Document Ingestion & Provenance**: Parses PDFs in background worker threads with Apache PDFBox 3.0.2 and sliding-window chunking, returning grounded source citations by document and page.
- **Multimodal Audio & Vision Sidecars**: Transcribes local voice recordings using `faster-whisper` (`whisper_sidecar.py`) and indexes visual assets using `CLIP` (`clip_sidecar.py`) with `nomic-embed-text` fallback.
- **Unified Embedded SQLite Vector Store**: Persists embeddings, document metadata, chat sessions, settings, and audit logs inside `aura.db` with an in-memory cosine-similarity search index—requiring no external database server.
- **Real-Time Streaming & Scoped RAG**: Streams token-by-token responses over WebSockets (`/ws/chat`) with a `Files Brain` toggle, single-document filtering, dark/light theme support, and local audit trails.
- **Cross-Platform Desktop & Web Modes**: Ships as a sandboxed Electron 31 desktop application (`contextIsolation: true`, `sandbox: true`, Windows Appx/NSIS packaging) alongside a proxied Vite web workspace.

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Desktop Shell** | Electron 31, Electron Builder (Windows Appx & NSIS), ContextBridge |
| **Frontend UI** | React 19, TypeScript 5.8, Vite 6, Tailwind CSS v4, Lucide Icons |
| **Backend API & Streaming** | Java 21, Spring Boot 3.3.0 (Web, WebSocket, Data JPA, Validation), SpringDoc OpenAPI |
| **Local LLM & Embeddings** | Ollama (`llama3`, `nomic-embed-text`) |
| **Multimodal Sidecars** | Python, `faster-whisper`, Hugging Face `CLIP` (`clip-vit-base-patch32`), PyTorch, Pillow |
| **Parsing & Persistence** | Apache PDFBox 3.0.2, SQLite (`sqlite-jdbc` + Hibernate Community Dialects) |

---

## 👤 Author & Links

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## 🔒 License

Copyright © 2024–2026 **Tharunkumar K**. All Rights Reserved. Governed by the proprietary terms in [LICENSE.md](LICENSE.md).

<!--
SEO & Recruiter Metadata:
Project: AURA (AI Unified Retrieval Assistant)
Author: Tharunkumar K (Tharun4743) — B.Tech IT, V.S.B. Engineering College (VSBEC), Karur
Role Keywords: Full-Stack Systems Engineer, AI/ML Developer, Java Spring Boot Developer, Electron Desktop Engineer, Local RAG Systems Architect
Tech Keywords: Air-Gapped RAG, Sovereign AI, Zero-Cloud Egress, Electron 31, Java 21, Spring Boot 3, React 19, Vite, Tailwind CSS v4, Ollama, LLaMA 3, nomic-embed-text, SQLite Vector Search, Apache PDFBox, faster-whisper, CLIP, WebSocket Streaming
Repository: https://github.com/Tharun4743/AURA
Portfolio: https://tharunkumark4743.netlify.app
-->