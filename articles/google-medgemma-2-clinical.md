---
title: "Google MedGemma 2: オープン医療AIモデルで臨床ワークフローを実現"
emoji: "🏥"
type: "tech"
topics: ["ai", "healthcare", "medical", "gemma", "model"]
published: true
---

## GoogleがMedGemma 2をリリース、医療AIのオープンモデルが質問応答からツール使用へ

2026年12月3日、GoogleはGemma 4アーキテクチャに基づくオープン医療AIモデルMedGemma 2を一般公開した。前世代の質問応答機能に加え、承認された医療ツールを呼び出して臨床ワークフローを実行できるネイティブなツール使用機能を備えているのが特徴だ。

### MedGemma 2の2つの構成変種

Googleはターゲット環境に応じて使い分け可能な2つのチェックポイントを公開した。

| バリアント | アーキテクチャ | パラメータ | ターゲットハードウェア | コンテキストウィンドウ |
|---|---|---|---|---|
| **MedGemma 2 26B MoE (A4B)** | Mixture-of-Experts | 26B total, 3.8B active/token | ホンピキューサーバー、パブリック/プライベートクラウド、ローカル compute (A100 80GB または H100 GPU) | 最大 256K トークン |
| **MedGemma 2 E4B** | Dense | 約4B total, 4.5B effective | シングル GPU (24 GB 以上、例: L4 または RTX 4090) または PC/Mac ワークステーション；オフラインでの携帯機動も可能 | 最大 128K トークン |

###  nexusできること：ネイティブな医療ツール使用

MedGemma 2の目新しさは、単なる質問応答から一歩踏み込んだ機能にある。

- **承認済み医療ツールの呼び出し**: モデルが電子健康記録 (FHIR)、臨床スコア計算ツール、ガイドライン検索などのツールを構造化された方法で呼び出せる。モデルはツールの結果を次の推論ステップで再利用できる。
- **疎検索と文献参照**: PubMed や病院プロトコルから関連文献を検索し、その結果を回答に引用できる。
- **コード生成**: 臨床ガイドラインから臨床スコアを計算する Python コードを生成し、開発者は自分のサンドボックスで実行できる。

Googleは「開発者は臨床現場での監督のもとでツールを適応・検証できる」と強調しており、モデル単独で診断・治療を決定するものではない。

### 入手可能なプラットフォームとデプロイ先

- **Hugging Face**: `google/medgemma-2-26B-A4B-it` と `google/medgemma-2-E4B-it` の2つのモデルカードが公開 gated (Health AI Developer Foundations 利用条件の受諾が必要)
- **Ollama / llama.cpp**: オフラインでのローカルデプロイに対応
- **LiteRT-LM**: エッジデバイス向け最適化
- **Unsloth**: 微調整と推論の高速化
- **Google Cloud Gemini platform**: モデルガーデン経由でデプロイ可能

### 注意事項

- 重みは Googleの Health AI Developer Foundations 利用条件の下で配布され、調製された医療機器として regulator によって扱われることを防ぐためのガードレイルが設けられている
- アプリケーションは「臨床監督のもとで設計されている」ことが推奨され、モデル出力を直接の診療依存としないこと
- 26B MoE バリアントは約 58 GB (BF16) のメモリを必要とし、E4B バリアントはシングル GPU (24 GB 以上) でも動作可能

### 主要ソース

- Google AI Blog, "Introducing MedGemma 2: our most advanced open model for healthcare" (Dec 3, 2026)
- Google Research blog, "Introducing MedGemma 2: Our most capable open model for health AI developers" (Dec 3, 2026)
- Hugging Face collection: google/medgemma-2
- Google Developers: MedGemma 2 Getting Started page

### 検証済みベンチマーク（自己報告値）

| ベンチマーク | MedGemma 2 26B MoE | ベースライン (Gemma 4 26B) |
|---|---|---|
| MedAgentBench | 86.3% | 81.3% |
| MedCalc-Bench Verified | 72.8% | 66.2% |

| ベンチマーク | MedGemma 2 E4B | ベースライン (Gemma 4 E4B) |
|---|---|---|
| MedQA | 82.3% | 69.1% (MedGemma 1.5 4B) |

※ベンチマーク値はGoogleが自己報告した数値であり、独立した再現検証を保証するものではありません。