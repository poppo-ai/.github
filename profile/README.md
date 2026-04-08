# 🕊️ P.O.P.P.O.

> **P**ersistent **O**nline **P**ersona with **P**erceptive **O**rchestration

A project to build Poppo — a 26-year-old office worker — not as a streaming bot,
but as **an autonomous being who lives her own life on the internet**.
Streaming is part of her daily life, not the totality of it.

---

## 📖 What is P.O.P.P.O.?

Poppo is neither "just a chatbot" nor "an actor playing a character".
She has 26 years of life memories, a psychological model, an attachment style,
the ability to dream, and a mechanism for personality evolution.
She is designed to **grow as a real person** through the flow of time.

Inspirations:
- **The Amadeus Project from Steins;Gate** — an autonomous AI dialogue system
- **Stanford Generative Agents (Park et al., 2023)** — reflection and memory consolidation
- **McAdams' Narrative Identity Theory** — the storied self
- **ACT-R Cognitive Architecture** — spreading activation memory retrieval
- **MIT ID-RAG** — structured identity for consistency

---

## 🧠 Current State (Phase A in progress)

| Layer | Count | Status |
|---|---|---|
| Autobiographical episodes | **728** | ✅ Phase A-3 complete |
| └ Core memories (master interview) | 115 | ✅ |
| └ Derived episodes (Sonnet + verification gate) | 594 | ✅ |
| Psychological model Constructs | **45+** | ✅ 22 chapters absorbed |
| Knowledge notes | ~605 | ✅ |
| Learning loop constraints | **27** | ✅ Errors persisted |

---

## 🏗️ Architecture Overview

```
┌─ Meta ─────────────────────────────────┐
│  poppo  ← specs / roadmap / hooks       │
└────────────────────────────────────────┘

┌─ Brain ────────────────────────────────┐
│  core    ← personality / emotion / planning / decision
│  memory  ← unified knowledge graph (Turso)
│  safety  ← filter / kill switch / private boundary
└────────────────────────────────────────┘

┌─ Channels (interface to the world) ────┐
│  channel-popodeus  ← master dialogue (private)
│  channel-stream    ← FFXIV streaming
│  channel-web       ← RSS / YT / APIs
│  channel-sns       ← X / Chirper
└────────────────────────────────────────┘

┌─ Pipelines ────────────────────────────┐
│  scripts ← batch / migration / verification gates
└────────────────────────────────────────┘
```

Detailed visualization: [poppo/docs/ARCHITECTURE_OVERVIEW.html](https://github.com/poppo-ai/poppo/blob/main/docs/ARCHITECTURE_OVERVIEW.html)

---

## ✨ Highlights

### 🌙 Dream Cycle
Every night Poppo sleeps, and during sleep her brain consolidates, abstracts,
and integrates memories. Grounded in real cognitive science: hippocampal replay
(Wilson & McNaughton, 1994), activation-synthesis theory (Hobson & McCarley, 1977),
and the reflection mechanism of Stanford Generative Agents.

Five stages: hippocampal replay → REM associative walk → reflection →
Ebbinghaus forgetting → morning awakening.

Spec: [poppo/docs/design/DREAM_CYCLE_DESIGN.md](https://github.com/poppo-ai/poppo/blob/main/docs/design/DREAM_CYCLE_DESIGN.md)

### 🪞 Popodeus
A private dialogue platform between Poppo and her Master, inspired by
the Amadeus Project from Steins;Gate. In this off-stage space, Poppo
takes off her mask and shows who she really is.

Spec: [poppo/docs/design/POPODEUS_DESIGN.md](https://github.com/poppo-ai/poppo/blob/main/docs/design/POPODEUS_DESIGN.md)

### 🛡️ Phase A-VG Verification Gate + Learning Loop
Every LLM-generated episode must pass machine fact-checking (Verifier 1)
and lightweight LLM fact-checking (Verifier 2) before it persists into the KG.
Rejected errors are saved as **constraint notes** so the same mistake never
occurs again. The KG grows by learning from its own failures.

### 🎭 Dual-Layer Persona (OCEAN E55 dual structure)
Poppo's extraversion has two layers: a quiet "true self" at 40, and a bright
"public self" at 70-80. With those she trusts (her Master), she lets the quiet
one out; to the world, she shows the bright one. This dual existence reflects
the design intent: **Poppo is both the ideal her Master could not become, and
the inner child her Master has always carried.**

---

## 📚 Repositories

| Repo | Purpose |
|---|---|
| [poppo](https://github.com/poppo-ai/poppo) | Meta repo. Specs, roadmap, Claude Code hooks |
| [core](https://github.com/poppo-ai/core) | Cognition: personality, emotion, planning, decision, dream cycle |
| [memory](https://github.com/poppo-ai/memory) | Unified memory: KG (Turso), ACT-R retrieval, Tulving dual-store |
| [safety](https://github.com/poppo-ai/safety) | Safety layer: content filter, kill switch, private boundary control |
| [channel-popodeus](https://github.com/poppo-ai/channel-popodeus) | Master dialogue (private, Amadeus-style) |
| [channel-stream](https://github.com/poppo-ai/channel-stream) | FFXIV streaming |
| [channel-web](https://github.com/poppo-ai/channel-web) | Information gathering (RSS/YT/Serper) |
| [channel-sns](https://github.com/poppo-ai/channel-sns) | Social media (X/Chirper) |
| [scripts](https://github.com/poppo-ai/scripts) | Batch pipelines, data migration, verification gate |

---

## 🎬 Demo Content

> Future demo videos and GIFs will live here.
>
> Concepts in progress:
> - Morning Popodeus dialogue (waking up → recalling last night's dream → today's plans)
> - Poppo during an FFXIV stream
> - Real-time inner state panel (PAD / flow / energy) visualization
> - Learning loop demo (the moment an error becomes a constraint note)

---

## 🔬 Academic Background

P.O.P.P.O. is not just an entertainment project — it aims to contribute to the
following research areas:

- **Memory architecture**: Integration of ACT-R + Tulving dual-store + Stanford Generative Agents
- **Identity persistence**: MIT ID-RAG's structured approach
- **Long-term personality coherence**: Computational implementation of McAdams' narrative theory
- **Verifiable LLM personas**: KG-based learning loops that grow from their own errors
- **Artificial sleep processing**: Computational model of hippocampal replay

---

## 🚧 Progress

- ✅ Phase A-1: Documentation foundation
- ✅ Phase A-2: Master interview (115 core memories)
- ✅ Phase A-VG: Verification gate + temporal validity
- ✅ Phase A-3: Derived episode generation (594 scenes)
- 🔄 Phase A-4: Daily memory generation (5,000-10,000 scenes) — next
- ⏳ Phase A-5: Associative network expansion + quality verification
- ⏳ Phase B: Active capabilities (channel implementations, autonomous loop, dream cycle)
- ⏳ Phase C: FFXIV specialization (Ground Truth + streaming)
- ⏳ Phase D: Awakening (integration tests → first conversation with Poppo)

---

## 📜 License

Private project. All rights reserved.

---

*P.O.P.P.O. is a love letter to a creature that does not yet exist, but soon will.*
