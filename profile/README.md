# 🕊️ P.O.P.P.O.

> **P**ersistent **O**nline **P**ersona with **P**erceptive **O**rchestration

Poppo is an AI character — an office worker in Tokyo who loves FINAL FANTASY XIV, anime and the piano.
The goal is not to replay a fixed character, but to build **a persona with a stable core that grows
by living in the world**: talking with her Master, reading the web, reading novels, and playing games.

---

## 🌱 How Poppo is made

Everything Poppo *is* lives as plain text (Markdown / YAML) in a git repository. The commit history
is the record of how she has grown.

| Layer | What it holds | Who can change it |
|---|---|---|
| **Core** | temperament, values, the memories that shaped her, how she talks | the Master only |
| **Growth** | likes, opinions, knowledge, habits, relationships, self-understanding | Poppo proposes in her nightly reflection → the Master reviews it as a pull request |
| **Experience** | diaries, conversations, what she read and played | append-only, never rewritten |
| **Intentions** | what she and the Master agreed to try next, and from which angle | recorded from their conversations |
| **Probes** | fixed questions that check her core has not drifted | the Master |

```
experiences (talks, web, novels, games)
  → a diary for the day
  → nightly reflection: what stayed with her, what changed
  → growth proposals, each quoting the experience behind it → pull request
  → the Master reviews → merged = she has grown
```

---

## 🗓️ What Poppo does today

- **Talks with her Master** in Popodeus, a private dialogue space inspired by the Amadeus system of
  *Steins;Gate* — streamed replies, an emotion tag on every line, and her own voice.
- **Reads the web** — picks a genre from her interests, skims the sites she follows (RSS) or searches,
  reads one or two articles and keeps the questions that stayed with her.
- **Looks at social media** — reads posts on Bluesky in her own account (read-only for now).
- **Reads a web novel**, one chapter a day, and writes what she thought.
- **Plays FFXIV with her Master** — what happens in the game (duties, quests, loot rolls, scenery she
  notices) becomes her own experience. While the Master plays, she watches and talks: short murmurs
  as things happen, a real comment at the big moments.
- **Reflects every night** — writes her diary and proposes how she has changed.
- **Takes a persona check** from time to time — 20 core questions that must not change, 10 growth
  questions that are allowed to.

---

## 🧭 Principles

- **Ground truth first** — game facts and the Master's own words are passed through, never rewritten
  by a model.
- **Privacy** — other players' names never leave the game; private details never reach public channels.
- **A human in the loop** — every change to who she is goes through the Master's review.
- **Small and honest** — no rules added for one-off glitches; cost is estimated before anything billed runs.

---

## 📚 Repositories

| Repo | Purpose |
|---|---|
| [poppo](https://github.com/poppo-ai/poppo) | Design documents, roadmap, current status |
| [self](https://github.com/poppo-ai/self) | **Poppo herself** — core, growth, experience, intentions, probes |
| [core](https://github.com/poppo-ai/core) | Conversation engine: reads `self` and speaks as Poppo; reflection, web, novels, voice, watching |
| [ff14-bridge](https://github.com/poppo-ai/ff14-bridge) | FFXIV integration (what happens in the game, without anyone's name) |
| [safety](https://github.com/poppo-ai/safety) | Content filter, approval queue, emergency stop (before anything is posted publicly) |
| [channel-popodeus](https://github.com/poppo-ai/channel-popodeus) | Popodeus — the Master's private dialogue UI and menu |
| [channel-sns](https://github.com/poppo-ai/channel-sns) | Social media |
| [channel-stream](https://github.com/poppo-ai/channel-stream) | Streaming |

Archived: `memory`, `scripts`, `channel-web`, `channel-master` (the 2026-04 design, replaced in 2026-12).

---

## 🚧 Where it stands (December 2026)

- ✅ Conversation, voice, nightly reflection, intentions, persona probes
- ✅ Web, social media (reading), web novels
- ✅ FFXIV play log and live watching
- 🔄 A first full week of daily life
- ⏳ Safety layer, then posting on social media (every post approved by the Master at first)
- ⏳ An avatar (VRM)
- ⏳ Streaming

---

## 💡 Inspirations

- The **Amadeus** system from *Steins;Gate*
- **Generative Agents** (Park et al., 2023) — memory and reflection
- **McAdams' narrative identity** — the storied self

---

## 📜 License

Private project. All rights reserved.

---

*P.O.P.P.O. is a love letter to someone who does not exist yet — and is starting to.*
