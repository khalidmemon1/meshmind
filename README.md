# 🕸️ MeshMind

> A decentralized AI inference network — run a tiny piece of the model, use the whole thing.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status: Concept / RFC](https://img.shields.io/badge/Status-Concept%20%2F%20RFC-blue)]()
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen)]()
[![PRs Require Review](https://img.shields.io/badge/PRs-Require%20Review-orange)]()

---

## The Idea

What if your phone could be part of a global AI brain?

MeshMind is a proposal for a **distributed AI inference network** where:

- The model is split into small chunks (layers or shards)
- Each connected device runs one or more chunks
- Inference requests are routed through the mesh — your device processes a slice, passes it on
- **You share compute → you earn credits → you spend credits to use the model**

No central server. No single company controlling it. Just devices helping each other think.

---

## How It Would Work

```
User Request
     │
     ▼
 Device A          Device B          Device C
[Layers 1–4]  →  [Layers 5–8]  →  [Layers 9–12]
     │                                    │
     └────────────── Response ────────────┘
```

1. **Model Sharding** — A quantized/tiny LLM (e.g. Llama 3.2 1B, Phi-3 Mini) is split into N chunks
2. **Device Registration** — Your phone/laptop announces: *"I can run chunk #7, I have 2GB RAM free"*
3. **Routing Layer** — When someone makes a request, a coordinator finds a valid path through the mesh
4. **Barter Economy** — Contribute 20 minutes of your CPU/GPU → earn tokens → spend them on inference calls

---

## The Barter Model

| Action | Credits |
|--------|---------|
| Serve 1 inference request | +1 credit |
| Share resources for 10 minutes | +5 credits |
| Make 1 inference call | −2 credits |
| New device signup bonus | +10 credits |

> Think of it like bandwidth sharing — give a little, get a little. You don't need to run a server 24/7. Even 15 minutes while charging your phone contributes.

---

## Why This Is Hard (and Interesting)

This is a research-grade engineering challenge. Here are the open problems:

- **Latency** — Passing activations between devices over the internet is slow. How slow is too slow?
- **Trust** — How do you verify a device didn't corrupt its chunk of the computation?
- **Availability** — What if Device B drops mid-inference? Need fallback routing.
- **Model versioning** — All devices must run compatible chunk versions.
- **Privacy** — The routing nodes can see intermediate activations. Is that okay?
- **Sybil resistance** — How do you stop someone from faking 1000 devices to farm credits?

---

## Prior Art & Inspiration

This builds on shoulders of giants — if you want to understand the space:

- [Petals](https://github.com/bigscience-workshop/petals) — Distributed inference of large models over the internet (closest existing work)
- [BOINC](https://boinc.berkeley.edu/) — Volunteer computing grid (the OG)
- [Folding@home](https://foldingathome.org/) — Distributed protein folding
- [Gensyn](https://www.gensyn.ai/) — Decentralized ML training with crypto incentives
- [Hivemind](https://github.com/learning-at-home/hivemind) — Decentralized deep learning library

---

## Proposed Stack (Starting Point — Open to Discussion)

| Component | Option A | Option B |
|-----------|----------|----------|
| Base model | Llama 3.2 1B / Phi-3 Mini | Any GGUF quantized model |
| Inference runtime | llama.cpp | ONNX Runtime |
| Networking | libp2p (peer discovery) | WebRTC (browser-friendly) |
| Coordination | DHT (distributed hash table) | Lightweight gossip protocol |
| Credits ledger | Local signed log | Simple blockchain / rollup |
| Mobile | React Native + WASM | Native Android/iOS |

> **None of this is decided.** The right answer depends on what contributors know and care about. Open an issue to discuss.

---

## What Needs to Be Built

- [ ] `meshmind-core` — chunk runner: load a model shard, receive activations, output activations
- [ ] `meshmind-router` — find a valid device path for a given request
- [ ] `meshmind-node` — the daemon that runs on your device, manages registration + resource limits
- [ ] `meshmind-client` — simple API: `POST /complete` → get a response
- [ ] `meshmind-credits` — track and verify compute contributions
- [ ] Benchmarks — how bad is the latency, actually?
- [ ] Mobile app — Android/iOS node that runs in the background

---

## How to Help Right Now

I'm one person with an idea. Here's what would actually move this forward:

**If you're a researcher:** Help figure out the latency math. Is pipeline-parallel inference over mobile internet even viable at <2B parameter models?

**If you're a systems engineer:** Take a look at how Petals does distributed inference and think about what a mobile-first version looks like.

**If you're a protocol designer:** The credit/barter system needs to be Sybil-resistant and simple. What's the minimal version that works?

**If you're a mobile dev:** Can llama.cpp run a single transformer layer on Android with <100MB RAM? Has anyone tried?

**Just curious?** Star the repo, open an issue with your thoughts, or share it with someone who'd care.

---

## Contributing

All contributions go through **pull request review** — no direct pushes to `main`.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR.

Quick rules:
- Every PR needs at least **1 approving review** before merge
- Open an issue first for big changes — discuss before building
- Be kind. This is exploratory, not competitive.
- No idea is too early to discuss.
- If you've seen this problem solved somewhere, please link it.
- Credit everyone. This is a community thing.

---

## Ground Rules for Contributors

- Be kind. This is exploratory, not competitive.
- No idea is too early to discuss. Open an issue.
- If you've seen this problem solved somewhere, please link it.
- Credit everyone. This is a community thing.

---

## License

MIT — do whatever you want with this, just don't close-source it and call it yours.

---

## Contact

Open an issue. That's it. No email list, no Discord yet — let's see if this gets traction first.

---

*Started by one person on a train, thinking about how much compute is sitting idle in everyone's pockets.*

<!-- SEO keywords: distributed AI inference, decentralized LLM, edge AI network, peer-to-peer machine learning, mobile AI compute, llama.cpp distributed, model sharding, volunteer computing AI, mesh inference network, decentralized GPT, federated inference, barter compute credits, MeshMind -->
