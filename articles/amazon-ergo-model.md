---
title: "AmazonがErgo AIモデルを発表、ビジネスファーストアプローチ"
emoji: "📦"
type: "tech"
topics: ["ai", "amazon", "model"]
published: true
---

## AmazonがErgo AIモデルを発表

2026年12月2日、Amazonはビジネスとソフトウェア開発タスクに特化した1兆1000億パラメータのAIモデル「Ergo」を発表し、ビジネスファーストの戦略転換を表明した。

### モデル概要

- **パラメータ数**: 1.1兆
- **専門領域**: ビジネスとソフトウェア開発タスク
- **ライセンス**: オープン weights、Hugging Faceで商用ライセンス公開
- **ホスティング**: Amazon Bedrock上で稼働、zero data retention claim

### 性能 benchmarks

- **Everyday tasks**: GPT-6.2 Solの約1/7のコストで同等以上の性能
- **Intelligence Index Tasks**: 8.4分で完了（平均13.5分）。GPT-6、Mistral Large 4、Grok 4.7、Muse Wonderを上回る
- **Throughput**: 400+ output tokens/sec (AWS Trainium 3併用)
- **Agentic benchmarks**: DeepSWE（ソフトウェアエンジニアリング）、AutomationBench-AA（オフィス・ビジネスワークフロー）、Terminal-Bench Science 0.1（科学研究）

### 価格体系

- **プロンプト**: $1.00 (€0.92) / 百万トークン
- **回答**: $3.00 (€2.67) / 百万トークン

### 実務的インパクト

- **コンプライアンス**: US中止のChinese techへの依存回避。地政学的リスクのないモデルを求める企業にとって選択肢に。
- **プライバシー**: Amazon Bedrock上で実行。利用データは保持されないと主張。
- **エッジ展開**: Alexa+への統合は継続予定。消費者直接利用はサードパーティツール経由のみ。

### 主要ソース

- Amazon blog, "Announcing Ergo" (Dec 2, 2026)
- Amazon AI Security Institute report
- Hugging Face Ergo model page