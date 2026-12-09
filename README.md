# AURA — Electron + Spring Boot + React Desktop & Web Workspace

[![Electron](https://img.shields.io/badge/Desktop-Electron_31-47848F?style=flat-square&logo=electron&logoColor=white)](https://www.electronjs.org/)
[![Spring Boot](https://img.shields.io/badge/Backend-Java_Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/Frontend-React_%2B_Vite_%2B_Tailwind_v4-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)

An **Electron (`^31.0.0`)** desktop app (`desktop/`) and **Vite + React + Tailwind CSS v4** web app (`web/`) backed by a **Java Spring Boot** backend (`desktop/src/backend`).

---

## ⚙️ Technical Approach & System Architecture

```mermaid
graph TD
    Desktop["Electron 31 Desktop (desktop/)"] --> Backend["Java Spring Boot Backend"]
    Web["Vite + React + Tailwind v4 (web/)"] --> Backend
```

---

## 🔒 License

Governed by [LICENSE.md](LICENSE.md). • [Technical Report](REPORT.pdf)
