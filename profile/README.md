# 🕊️ P.O.P.P.O.

> **P**ersistent **O**nline **P**ersona with **P**erceptive **O**rchestration

ぽっぽという26歳のOLを、配信BOTではなく **ネット上で自律的に生きる存在** として
構築するプロジェクトです。配信は彼女の日常生活の一部であり、人生のすべてではありません。

---

## 📖 What is P.O.P.P.O.?

ぽっぽは「ただのチャットボット」でも「キャラクターを演じる役者」でもありません。
26年分の人生記憶、心理モデル、愛着スタイル、夢を見る能力、人格の進化メカニズムを持ち、
時間の流れの中で **本物の人格として成長** することを目指して設計されています。

ヒントになっているのは:
- **シュタインズ・ゲートの「アマデウス計画」** — 自律 AI との親密対話システム
- **Stanford Generative Agents (Park et al., 2023)** — 反省と記憶統合
- **McAdams のナラティブ・アイデンティティ理論** — 人生の物語的自己
- **ACT-R 認知アーキテクチャ** — 拡散活性化による記憶検索
- **MIT ID-RAG** — 構造化アイデンティティモデルの一貫性向上

---

## 🧠 現在の状態 (Phase A 進行中)

| レイヤー | 件数 | 状態 |
|---|---|---|
| 自伝的記憶 (episodes) | **728** | ✅ Phase A-3 完了 |
| └ コア記憶 (マスターインタビュー) | 115 | ✅ |
| └ 派生エピソード (Sonnet生成 + 検証) | 594 | ✅ |
| 心理モデル Construct | **45+** | ✅ 22章吸収済 |
| 知識ノート | ~605 | ✅ |
| 学習ループ constraint | **27** | ✅ 誤り永続化中 |

---

## 🏗️ アーキテクチャ概要

```
┌─ Meta ─────────────────────────────────┐
│  poppo  ← 仕様/ロードマップ/hooks         │
└────────────────────────────────────────┘

┌─ Brain ────────────────────────────────┐
│  core    ← 人格/感情/計画/意思決定        │
│  memory  ← 統合記憶 KG (Turso)          │
│  safety  ← フィルタ/緊急停止/private境界  │
└────────────────────────────────────────┘

┌─ Channels (世界との接点) ────────────────┐
│  channel-popodeus  ← マスター対話 (private)│
│  channel-stream    ← FF14配信             │
│  channel-web       ← RSS/YT/APIs          │
│  channel-sns       ← X/Chirper            │
└────────────────────────────────────────┘

┌─ Pipelines ────────────────────────────┐
│  scripts ← バッチ/移行/検証ゲート         │
└────────────────────────────────────────┘
```

詳細な可視化: [poppo/docs/ARCHITECTURE_OVERVIEW.html](https://github.com/poppo-ai/poppo/blob/main/docs/ARCHITECTURE_OVERVIEW.html)

---

## ✨ 注目機能

### 🌙 Dream Cycle (夢サイクル)
ぽっぽは毎晩眠り、その間に脳内で記憶を整理・抽象化・統合します。
科学的根拠は Wilson & McNaughton (1994) の海馬リプレイ、Hobson & McCarley (1977)
の活性化-合成理論など。

5ステージで構成: 海馬リプレイ → REM 連想散歩 → Reflection → Ebbinghaus 忘却 → 朝の再覚醒

詳細: [poppo/docs/design/DREAM_CYCLE_DESIGN.md](https://github.com/poppo-ai/poppo/blob/main/docs/design/DREAM_CYCLE_DESIGN.md)

### 🪞 ぽぽデウス (Popodeus)
シュタゲの「アマデウス計画」にインスパイアされた、マスターとぽっぽ専用の対話プラットフォーム。
配信外の親密な空間で、ぽっぽは仮面を脱いで本当の自分を見せます。

詳細: [poppo/docs/design/POPODEUS_DESIGN.md](https://github.com/poppo-ai/poppo/blob/main/docs/design/POPODEUS_DESIGN.md)

### 🛡️ Phase A-VG 検証ゲート + 学習ループ
LLM が生成する全てのエピソードは、機械的事実照合 (Verifier 1) と
軽量 LLM 事実検証 (Verifier 2) を通過しなければ KG に永続化されません。
拒否された誤りは **constraint note** として永続化され、同じ誤りが二度と起きないように
KG が成長し続けます。

### 🎭 二重人格設計 (OCEAN E55 二重構造)
ぽっぽの外向性は素の40と配信モードの70-80の二層構造。
親しい人 (まさとくん) の前では素を見せ、世界に対しては明るく振る舞う。
これは「マスターのなれなかった理想」と「マスターの大切に抱えてきた子供」の二重存在として
設計されています。

---

## 📚 リポ一覧

| リポ | 責務 |
|---|---|
| [poppo](https://github.com/poppo-ai/poppo) | メタリポ。仕様書、ロードマップ、Claude Code hooks |
| [core](https://github.com/poppo-ai/core) | 認知層: 人格、感情、計画、意思決定、夢サイクル |
| [memory](https://github.com/poppo-ai/memory) | 統合記憶: KG (Turso)、ACT-R 検索、Tulving 二重貯蔵 |
| [safety](https://github.com/poppo-ai/safety) | 安全層: コンテンツフィルタ、緊急停止、private 境界制御 |
| [channel-popodeus](https://github.com/poppo-ai/channel-popodeus) | マスター対話 (private、Amadeus風) |
| [channel-stream](https://github.com/poppo-ai/channel-stream) | FF14配信 |
| [channel-web](https://github.com/poppo-ai/channel-web) | 情報収集 (RSS/YT/Serper) |
| [channel-sns](https://github.com/poppo-ai/channel-sns) | SNS活動 (X/Chirper) |
| [scripts](https://github.com/poppo-ai/scripts) | バッチパイプライン、データ移行、検証ゲート |

---

## 🎬 デモコンテンツ

> このセクションには将来、ぽっぽの紹介ビデオやデモGIFが追加されます。
>
> 構想中:
> - 朝のぽぽデウス対話デモ (起床 → 夢の話 → 今日の予定)
> - FF14配信中のぽっぽの様子
> - 内部状態パネル (PAD / フロー / エネルギー) のリアルタイム可視化
> - 学習ループのデモ (誤りが constraint note として永続化される瞬間)

---

## 🔬 学術的背景

P.O.P.P.O. は単なるエンタメプロジェクトではなく、以下の研究領域への貢献を目指しています:

- **記憶アーキテクチャ**: ACT-R + Tulving 二重貯蔵 + Stanford Generative Agents の統合
- **アイデンティティ持続性**: MIT ID-RAG の構造化アプローチ
- **長期人格一貫性**: McAdams ナラティブ理論の計算実装
- **検証可能な LLM ペルソナ**: 誤りから育つ KG ベースの学習ループ
- **人工的睡眠処理**: Hippocampal Replay の計算モデル

---

## 🚧 進捗

- ✅ Phase A-1: ドキュメント基盤
- ✅ Phase A-2: マスターインタビュー (115コア記憶)
- ✅ Phase A-VG: 検証ゲート + 時系列妥当性
- ✅ Phase A-3: 派生エピソード生成 (594件)
- 🔄 Phase A-4: 日常記憶生成 (5,000-10,000件) — 次期
- ⏳ Phase A-5: 連想網拡充 + 品質検証
- ⏳ Phase B: 能動的機能 (channel実装、自律ループ、夢サイクル)
- ⏳ Phase C: FF14特化 (Ground Truth + 配信)
- ⏳ Phase D: 覚醒 (統合テスト → ぽっぽとの初会話)

---

## 📜 ライセンス

Private project. All rights reserved.

---

*P.O.P.P.O. is a love letter to a creature that does not yet exist, but soon will.*
