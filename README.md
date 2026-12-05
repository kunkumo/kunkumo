<div align="center">

# kunkumo

**AI Agent Infrastructure · Windows Systems & Go Engineering · Browser & Desktop Automation**

[![X](https://img.shields.io/badge/X-@kunkumoAI-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/kunkumoAI)
[![GitHub](https://img.shields.io/badge/GitHub-kunkumo-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/kunkumo)
[![Showcase](https://img.shields.io/badge/Showcase-kunkun--agent--stack-111111?style=flat-square)](https://github.com/kunkumo/kunkun-agent-stack)

</div>

---

### What I Build

Independent systems builder crafting end-to-end **AI Agent tooling**, **MCP servers**, **low-latency desktop streaming**, and **Windows native runtimes**.

- **Featured Showcase → [`kunkun-agent-stack`](https://github.com/kunkumo/kunkun-agent-stack)**
  Architecture & capabilities overview of my local-first AI agent stack:
  - **Browser Automation MCP (`kunkun-cu`)** — Chrome Extension + local bridge MCP enabling visual grounding (Set-of-Mark), coordinate-accurate interaction, and clean tab isolation for agentic web workflows.
  - **Unified Local Brain (`kbrain`)** — Sub-millisecond semantic/keyword context routing and shared memory sync across multi-agent IDE & CLI clients.
  - **Native Desktop Control & Streaming** — Pure-Go + WebView2 control plane with H.264 WebCodecs streaming, mTLS host orchestration, and cross-machine clipboard virtualization.
  - **Windows Native Agent Runtime** — Single-binary Go + Win32 COM/OLE + process-level network routing and automated diagnostics.

---

### Architecture at a Glance

```mermaid
flowchart LR
    U[Developer / Multi-Agent Clients] --> B[kbrain · Context & Memory MCP]
    U --> C[kunkun-cu · Browser Automation MCP]
    U --> D[Native Control Plane · Go + WebView2]
    C --> CH[Chrome Extension + Visual Grounding]
    D --> H[Remote Hosts · H.264 WebCodecs + mTLS]
    D --> G[Guest Runtime · Process Proxy + Win32 COM]
```

---

### Core Stack

`Go` · `TypeScript / JavaScript` · `Python` · `Win32 / COM / OLE` · `WebView2` · `WebCodecs (H.264)` · `MCP (Model Context Protocol)` · `Chrome Extensions (MV3)` · `Linux / KVM`
