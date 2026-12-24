# Hi, I'm YangRQ 👋

**Android × on-device AI × NPU.** I build things that run locally on Snapdragon phones — LLM agents on the Hexagon NPU, and NPU-accelerated graphics on rooted Android.

<p align="center">
  <img src="https://raw.githubusercontent.com/YangRQ-2006/Weixuan/main/docs/Screenshots/weixuan-demo-tools.gif" width="300" alt="WeiXuan: a local LLM agent operating the phone">
</p>

## Projects

| Project | What it is | Stack |
|---|---|---|
| **[微玄 WeiXuan](https://github.com/YangRQ-2006/Weixuan)** | Offline LLM agent on Android. No root, no network: Qwen3 / Spark 4B on Hexagon NPU, ~60 built-in tools (screen reading, taps, terminal, on-device image generation), OpenAI-compatible local server. 14–18 tok/s on Snapdragon 8 Elite Gen 5. | Kotlin · Compose · llama.cpp · QNN / HTP |
| **[FlowScale](https://github.com/YangRQ-2006/flowscale)** | NPU-accelerated frame generation & super-resolution framework for rooted Android (KernelSU / Magisk). Lightweight FlowNet + ESPCN on Hexagon HTP: ~1.1 ms/frame flow, ~3.4 ms/tile SR x2. Per-app plugins, rollback-safe module lifecycle. | C · QNN / HTP · GLES · Shell |
| **[winbridge-store](https://github.com/YangRQ-2006/winbridge-store)** | Asset & manifest store for WinBridge: Wine runtime bundles, Windows app catalog, browser extensions. | JSON · Release assets |

## What I'm working on

- Bringing backends to more Hexagon HTP generations (v73 / v75 / v79 / v81) and lowering first-token latency for small on-device agents
- Building the system-level capture / overlay pipeline for FlowScale (P2)
- Upstreaming agent runtime improvements to the community

## Find me

- GitHub issues & discussions on the repos above are the best way to reach me
- Releases: [WeiXuan](https://github.com/YangRQ-2006/Weixuan/releases) · [winbridge-store](https://github.com/YangRQ-2006/winbridge-store/releases)

<p align="center">
  <a href="https://github.com/YangRQ-2006/Weixuan"><img src="https://img.shields.io/github/stars/YangRQ-2006/Weixuan?style=flat&label=WeiXuan%20stars" alt="WeiXuan stars"></a>
  <a href="https://github.com/YangRQ-2006/flowscale"><img src="https://img.shields.io/github/stars/YangRQ-2006/flowscale?style=flat&label=FlowScale%20stars" alt="FlowScale stars"></a>
  <a href="https://github.com/YangRQ-2006/Weixuan/releases"><img src="https://img.shields.io/github/v/release/YangRQ-2006/Weixuan?style=flat&label=latest%20release" alt="latest release"></a>
</p>
