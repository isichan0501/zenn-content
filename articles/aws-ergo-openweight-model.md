---
title: "AWS Ergo - 1兆1000億パラメータのオープンウェイトAIモデル"
emoji: "🤖"
type: "tech"
topics: ["ai", "model", "aws"]
published: true
published_at: "2026-12-03 09:00"
---

## 概要

2026年12月1日、Amazon Web Services（AWS）は自社初のオープンウェイトAIモデル「Ergo」をBedrockサービスで公開した。1.1兆パラメータのMixture-of-Experts（MoE）モデルで、各トークンあたり550億パラメータがアクティブ化される。NvidiaのNemotronファミリーが早期2027年に発売予定であるのに対し、Ergoは即座に利用可能となっている。

## 主な特長

- **1.1兆パラメータMoEアーキテクチャ**: 合計1.1兆パラメータのうちトークンあたり55億パラメータがアクティブ化され、効率的な推論が可能。MoE設計により、フルモデルの負荷なしに大規模タスクを処理できる。
- **Bedrockでの提供**: Amazon Bedrock経由でアクセス可能。既存のAWSユーザーはクレジット申請なしで試すことができる。
- **価格体系**: 入力トークン$1/百万、出力トークン$3/百万（Turboモード時は出力$6/百万）。
- **Turboモード**: Trainium3とTrainium3SRをペアリングし、出力2,200トークン/秒を達成。Limited Preview状態。
- **ベンチマーク結果**: SWEbenchジェイソンでは14.3分/タスク、$1.41/タスクを記録し、Kimi K3.1 Pro比で50%高速、10%低コスト。

## 性能 benchmark

| ベンチマーク | Ergo | Kimi K3.1 Pro | レーティオ |
|---|---|---|---|
| AI SWE (分/タスク) | 14.3 | ~30.0 | 50%高速 |
| 1Mトークンあたりコスト | $1 / $3 | — | 10%安価 |

Artificial Analysisインデックス未掲載（2026年12月現在）だが、Amazon社内テストでは主要コーディングベンチマークで7位以内にランクインしているという。

## 利用開始方法

```bash
# AWSアカウントが必要。BedrockコンソールからErgoを有効化。
# リクエストはクレジット審査なしですぐに開始可能。

# 例: Bedrock SDK経由で推論
import boto3
client = boto3.client('bedrock-runtime')
resp = client.invoke_model(modelId='arn:aws:bedrock:us-east-1:000000000000:model-Ergo', body=json.dumps({"input": "Hello"}))
```

## 注記

- 本記事の数値はAWSの2026年12月1日公開プレスリリースおよびTechCrunchのレポートに基づいている。
- 他のワークロードや環境へのそのままの外挿は避け、自分の用途で計測して判断してほしい。
- TurboモードはLimited Previewであり、一般提供までには時間がかかる見込み。

## 一次情報

- [AWS Ergo announcement - About AWS](https://aboutamazon.com/blog/ai-cloud/aws-ergo-open-weight-model)
- [TechCrunch: AWS releases Ergo](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/)
- [re:Invent 2026 session: Ergo technical deep dive](https://reinvent.awsevents.com/sessions/2026/ergo-model)