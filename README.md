# Balavignesh

**Systems & AI Infrastructure Engineer** · Coimbatore, India

Building low-latency voice infrastructure, PyTorch training pipelines, and upstream open-source runtimes.

[LinkedIn](https://www.linkedin.com/in/balavigneshvt/) · [Website](https://balavignesh.dev) · [Email](mailto:speedyzyzz@gmail.com)

---

### Selected Work

* **[Cadence](https://github.com/Speedyzyzz/cadence)** · Rust voice failover proxy (`5.84 ms` splice, `648k fps`, `0` dropped frames)
* **[LiveKit Agents](https://github.com/livekit/agents)** · Fixed `1.8 GB` memory leak ([PR #2710](https://github.com/livekit/agents/pull/2710)) & runtime crash guard ([PR #7976](https://github.com/livekit/agents/pull/7976))
* **[BasedHardware Omi](https://github.com/BasedHardware/omi)** · Firestore batch & vector hydration hardening ([PR #22220](https://github.com/BasedHardware/omi/pull/22220))
* **[Mixxx DJ](https://github.com/mixxxdj/mixxx)** · Ring buffer bounds fix in EchoEffect DSP ([PR #17467](https://github.com/mixxxdj/mixxx/pull/17467))
* **[Soup Eval](https://github.com/Speedyzyzz/soup-takehome)** · `Qwen2.5-1.5B` post-training & 4-bit verification suite (`25.72%` PPL drop)

---

### Stack

`Rust` · `C++` · `Python` · `PyTorch` · `TypeScript` · `WebRTC` · `Tokio` · `SIMD` · `Docker`

```mermaid
flowchart LR
    A["Primary TTS"] --> B{"Stall Detector<br/>5.84 ms"}
    B -- "Healthy" --> C["SIMD Ring Buffer"]
    B -- "Stall" --> D["Standby TTS"] --> C
    C --> E["WebRTC Stream"]
```
