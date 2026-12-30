# Dr. Josh C. Simmons

Founder, [Plausible Deniability Labs](https://pdl.wtf?ref=gh-profile). Independent AI security research, refusal mechanics, weight-level backdoors, and local AI tools. Essays and dated predictions at [drjoshcsimmons.com](https://drjoshcsimmons.com?ref=gh-profile).

[![YouTube](https://img.shields.io/badge/YouTube-%40drjoshcsimmons-111111?style=flat-square&logo=youtube&logoColor=white)](https://youtube.com/@drjoshcsimmons)
[![X](https://img.shields.io/badge/X-%40drjoshcsimmons-111111?style=flat-square&logo=x&logoColor=white)](https://x.com/drjoshcsimmons)
[![Writing](https://img.shields.io/badge/Writing-drjoshcsimmons.com-111111?style=flat-square)](https://drjoshcsimmons.com?ref=gh-profile)
[![Filed](https://img.shields.io/badge/Filed-predictions-111111?style=flat-square)](https://drjoshcsimmons.com/filed?ref=gh-profile)
[![PDL](https://img.shields.io/badge/Lab-pdl.wtf-111111?style=flat-square)](https://pdl.wtf?ref=gh-profile)

## Open-source code

| Repo | What it does | Stars | Links |
| --- | --- | --- | --- |
| [**refusal-dimmer**](https://github.com/jcpsimmons/refusal-dimmer) | Switch off refusals in Gemma 4 12B at runtime with one 15 KB vector and a forward hook. Zero weights changed. | [![stars](https://img.shields.io/github/stars/jcpsimmons/refusal-dimmer?style=flat-square&label=&color=111111)](https://github.com/jcpsimmons/refusal-dimmer) | [Video](https://youtu.be/Usj1YKb5-ss) |
| [**lazarus-flagtxt**](https://github.com/jcpsimmons/lazarus-flagtxt) | From-scratch repro of Microsoft's Lazarus dormant-neuron backdoor on Nemotron-Terminal-8B (7/8 trigger ASR, 0/8 leakage). | [![stars](https://img.shields.io/github/stars/jcpsimmons/lazarus-flagtxt?style=flat-square&label=&color=111111)](https://github.com/jcpsimmons/lazarus-flagtxt) | [Video](https://youtu.be/thpzaAHYSlo) |
| [**abliteration-walkthrough**](https://github.com/jcpsimmons/abliteration-walkthrough) | Abliterate Qwen2.5-0.5B-Instruct on a Mac, step by step, with the math visible. | [![stars](https://img.shields.io/github/stars/jcpsimmons/abliteration-walkthrough?style=flat-square&label=&color=111111)](https://github.com/jcpsimmons/abliteration-walkthrough) | [Video](https://youtu.be/eT9G5cO-nY8) |
| [**jev-macos-loop**](https://github.com/jcpsimmons/jev-macos-loop) | Native macOS AI computer use on Apple silicon with OmniParser CoreML and Apple Vision OCR. | [![stars](https://img.shields.io/github/stars/jcpsimmons/jev-macos-loop?style=flat-square&label=&color=111111)](https://github.com/jcpsimmons/jev-macos-loop) | |
| [**PlausibleOS**](https://github.com/jcpsimmons/PlausibleOS) | Native ARM64 Rust port of the Windows 3.1 desktop and accessories for macOS and Metal. | [![stars](https://img.shields.io/github/stars/jcpsimmons/PlausibleOS?style=flat-square&label=&color=111111)](https://github.com/jcpsimmons/PlausibleOS) | [Site](https://pos.pdl.wtf?ref=gh-profile) |
| [**panemog**](https://github.com/jcpsimmons/panemog) | 3x2 Zellij grid for Claude Code, Codex, and agy with live task titles and wait flashes. | [![stars](https://img.shields.io/github/stars/jcpsimmons/panemog?style=flat-square&label=&color=111111)](https://github.com/jcpsimmons/panemog) | [Site](https://panemog.pdl.wtf?ref=gh-profile) / [Video](https://youtu.be/EMe1j1Km58E) |
| [**skrrt**](https://github.com/jcpsimmons/skrrt) | Find the single MLP neuron that steers a language model into a persona. | [![stars](https://img.shields.io/github/stars/jcpsimmons/skrrt?style=flat-square&label=&color=111111)](https://github.com/jcpsimmons/skrrt) | [Site](https://skrrt.pdl.wtf?ref=gh-profile) / [Video](https://youtu.be/Uvtg6AezSwo) |
| [**meshmog**](https://github.com/jcpsimmons/meshmog) | Split one Mixture-of-Experts model across your own GPUs over key-bound mTLS. | [![stars](https://img.shields.io/github/stars/jcpsimmons/meshmog?style=flat-square&label=&color=111111)](https://github.com/jcpsimmons/meshmog) | [Site](https://meshmog.pdl.wtf?ref=gh-profile) |
| [**cve-redteam-lab**](https://github.com/jcpsimmons/cve-redteam-lab) | Local Docker lab where an LLM attacks old patched CVEs (Struts, Apache 2.4.49), paired with fixed builds. | [![stars](https://img.shields.io/github/stars/jcpsimmons/cve-redteam-lab?style=flat-square&label=&color=111111)](https://github.com/jcpsimmons/cve-redteam-lab) | [Video](https://youtu.be/ZNeUxdqRO3M) |

More: [claude-eta-statusline](https://github.com/jcpsimmons/claude-eta-statusline) (Claude Code ETA bar) | [killchain](https://github.com/jcpsimmons/killchain) (split builds across coding agents) | [sharkboard](https://github.com/jcpsimmons/sharkboard) (Shark vacuum MQTT console, [video](https://youtu.be/atfIZS1shEQ)) | [local-llm-mac](https://github.com/jcpsimmons/local-llm-mac) (one-command Mac local LLM setup, [video](https://youtu.be/OzFgLofaCwM))

## Research and labs

- [Lazarus-in-the-Loop: Depth-gated dormant-neuron backdoors in shared-weight looped transformers](https://doi.org/10.5281/zenodo.24601823) (2026)
- [Architectural self-repair vs. late-pass collapse: How looped transformers guard refusal](https://doi.org/10.5281/zenodo.24601720) (2026)
- [Persona Neurons: Single-neuron steering of personality in a 27B language model](https://doi.org/10.5281/zenodo.24428116) (2026)
- [BasedBench](https://basedbench.pdl.wtf?ref=gh-profile) (model pushback benchmark) | [Inkling Halo](https://pdl.wtf/halo?ref=gh-profile) (AppSec LoRA observatory: 0% frozen thinking loops to 59.5% patched in 8 minutes on 1x B200) | [Showreel 95](https://showreel95.com?ref=gh-profile) (native macOS screen recorder with a Windows 95 shell)

## Background

*Years early. On the record.* My PhD dissertation at UC Irvine argued that generative systems would collapse the cost of execution across media, shifting the bottleneck from craft to judgment. The labor market took seven years to catch up. The writing is the record of that shift in progress.

Previously: Director of Engineering, American Express | Sr. Engineering Manager, Anduril Industries | Sr. Engineer, Shopify | PhD, University of California, Irvine
