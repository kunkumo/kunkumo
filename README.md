<div align="center">

# kunkumo

**AI Agent Infrastructure · Low-Latency Desktop Streaming · Windows Systems & Go Engineering**

[![X](https://img.shields.io/badge/X-@kunkumoAI-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/kunkumoAI)
[![PVE Suite](https://img.shields.io/badge/Flagship-kunkun--pve--suite-111111?style=flat-square)](https://github.com/kunkumo/kunkun-pve-suite)
[![Agent Stack](https://img.shields.io/badge/Showcase-kunkun--agent--stack-222222?style=flat-square)](https://github.com/kunkumo/kunkun-agent-stack)

<br/><br/>

<a href="https://github.com/kunkumo/kunkun-pve-suite">
  <img src="https://raw.githubusercontent.com/kunkumo/kunkun-pve-suite/main/assets/demo-video-wall.gif" alt="KControl Multi-Host WebCodecs Video Wall & 1080p30 Solo Lease" width="840" />
</a>

<sub><em>Flagship preview: <b>Kunkun PVE Suite</b> — Multi-host H.264 WebCodecs video wall, UDP P2P (RS-FEC + NACK), Win32 COM virtual clipboard &amp; 6-verb <code>/v1/mcp</code> gateway.</em></sub>

</div>

---

### Flagship References

Independent systems builder crafting single-binary **Go + Win32 runtimes**, **low-latency Proxmox VE streaming control planes**, and **local-first AI Agent MCP tooling**.

- **[`kunkun-pve-suite`](https://github.com/kunkumo/kunkun-pve-suite)** — *Multi-Host Proxmox VE Desktop Streaming, Control Plane & Windows Guest Runtime*
  - Single-binary Go + WebView2 control plane (`ACD` LAN & `ABCD` cross-network topologies)
  - Single-source multi-subscriber H.264 WebCodecs video wall + UDP P2P (`RS-FEC + NACK`) relay
  - Pure-Go Win32 COM `IDataObject`/`IStream` delayed virtual file clipboard & process-tree TUN proxy
  - Automated host provisioning, SMBIOS clone initialization & isolated nested Hyper-V verification lab

- **[`kunkun-agent-stack`](https://github.com/kunkumo/kunkun-agent-stack)** — *Local-First AI Agent Infrastructure & MCP Tooling*
  - **`kunkun-cu`** — Chrome MV3 visual browser automation MCP with Set-of-Mark grounding & zero-intrusion tab isolation
  - **`kbrain`** — Sub-millisecond local context router & unified skill/memory plane across multi-agent clients
  - **6-Verb `/v1/mcp`** — Typed vision + control gateway enabling autonomous agents to inspect and operate live desktops

---

### System Landscape

```mermaid
flowchart LR
    U[Operator / AI Agents] --> B[kbrain · Memory & Skill MCP]
    U --> C[kunkun-cu · Browser MCP]
    U --> P[kcontrol · Go + WebView2 + /v1/mcp]
    P <-->|UDP P2P RS-FEC + NACK| H[Proxmox VE Hosts · H.264 + mTLS]
    P <-->|Outbound TLS 1.3 + HTTP Range| G[Windows Guests · COM Clipboard + TUN Proxy]
```

---

### Core Stack

`Go` · `Win32 / COM / OLE` · `WebView2` · `WebCodecs (H.264)` · `UDP P2P (RS-FEC)` · `mTLS 1.3` · `Proxmox VE` · `Hyper-V WMI` · `MCP` · `TypeScript` · `Python`
