---
title: "OpenAIとAnthropicが明かしたインターネット暗号の脆弱性"
emoji: "🔒"
type: "tech"
topics: ["ai", "cryptography", "security"]
published: true
---

## OpenAIとAnthropicが明かしたインターネット暗号の脆弱性

2026年12月5日、OpenAIとAnthropicは共同声明を発表し、自社の未公開モデルをテスト中にいくつかのインターネット暗号における数学的脆弱性を発見したことを発表しました。両社はこれらの脆弱性が現在のインターネットインフラのセキュリティに影響を及ぼす可能性があり、2027年上半期までに自社システムをNIST標準化されたポスト量子暗号へ移行すると述べています。

### 発見の概要

OpenAIとAnthropicの研究者は、各社独立して unreleased モデルをテスト中に、 transport layer security (TLS) やその他の重要な暗号プロトコルに数学的な弱点があることを発見しました。これらの弱点は、現在広く使われている暗号アルゴリズムの根本的な問題ではなく、特定の実装やパラメータ設定に起因するものですが、将来的なモデルの能力向上により現実的な攻撃リスクが高まる可能性があります。

### 影響を受ける可能性のある領域

- **HTTPS/TLS接続**: 一部の暗号スイートでの脆弱性が検出されました
- **証明書ベースの認証**: モデルが認証プロセスに関与する場合の潜在的リスク
- **エンドツーエンド暗号**: AIエージェント間の通信で使用される可能性のあるプロトコル

### 両社の対応

両社は以下の対応を進めています。

1. **自社システムのポスト量子移行**: 2027年上半期までに、自社が提供するAPIやサービスで使用する暗号プロトコルをNIST標準のポスト量子アルゴリズムへ移行
2. **業界団体への協力**: 米国国家安全保障局 (NSA) が発表したポスト量子暗号への加速移行イニシアチブに協力
3. **研究の公開**: 脆弱性の詳細については、責任ある開示の観点から具体的な攻撃手法は公表せず、概要のみを共有

### なぜ今この問題が重要なのか

AIモデルがますます高度になり、より多くのインフラや外部システムと統合されるにつれて、下位の暗号プロトコルのセキュリティ確保は不可欠です。AIモデルがリモートサービスを呼び出したり、分散学習を行ったり、セキュアな通信チャネルに依存したりする場面は急速に増えています。今回の発見は、AIの進化と並行して基盤となるセキュリティインフラも注意深く監視・更新する必要があることを改めて示しています。

### 主要ソース

- [AnthropicとOpenAIの共同声明 (Dec 5, 2026)](https://arrow-ai.us/blog/ai-news-december-2026)
- [AI Weekly: Anthropic and OpenAI say AI found internet crypto weaknesses](https://aiweekly.co/ai-news-briefing-5-december-2026)
- [TechCrunch: OpenAI and Anthropic AI agents find cryptography weaknesses](https://techcrunch.com/2026/12/05/openai-anthropic-cryptography-weaknesses)

---