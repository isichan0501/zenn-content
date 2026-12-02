---
title: "google-labs-code/stitch-skills - エージェントスキルオープンライブラリ"
emoji: "📚"
type: "tech"
topics: ["ai", "agents", "mcp", "skills"]
published: true
published_at: "2026-12-03 09:30"
---

## 概要

Google Labsは2026年12月、MCP (Model-Context-Protocol) 準拠のエージェントスキルライブラリ「stitch-skills」を公開した。このライブラリは、Antigravity、Gemini CLI、Claude Code、Cursorなどのコーディングエージェントと互換性があり、エージェント機能をゼロから構築するのではなく既存のコンポーネントを組み合わせることで開発を加速する。

## 主な特長

- **MCP準拠**: Model-Context-Protocolに準拠したスキル定義を採用し、異なるエージェントフレームワーク間での相互運用性を可能にする。
- **多様なスキル**: エージェントの設計、構築、実用ツール機能をカバーする複数のスキルを提供。それぞれのスキルはオープン標準に基づいており、ベンダーロックインを低減する。
- **コーディングエージェント互換**: Antigravity、Gemini CLI、Claude Code、Cursorといった主要なコーディングエージェントと互換性あり。既存のワークフローへの導入が容易。
- **コミュニティ駆動**: オープンソースプロジェクトとして公開されており、コントリビューションによってスキルの拡張が継続的に行われる。

## スターサイト統計

- **総スター**: 14,754
- **この週のスター増**: +2,622 (2026年12月1日-7日)
- **フォーク**: 1,821

## 代表スキルの例

1. **プロジェクト構築スキル**: 新規プロジェクトのセットアップ、依存関係の解決、初期コード生成を自動化。
2. **テスト生成スキル**: ユニットテスト、統合テストの自動生成と実行。
3. **ドキュメント生成スキル**: コードベースからのドキュメント抽出とMarkdown形式の整形。

## 利用方法

```bash
# stitch-skillsから特定スキルをインストール
npm install google-labs-code/stitch-skills

# エージェントでスキルを読み込み
const { stitchSkills } = require('stitch-skills');
const skill = stitchSkills.get('project-setup');

# プロジェクトの自動セットアップ
await skill.setup({
  projectType: 'typescript',
  framework: 'express',
  features: ['auth', 'api']
});
```

## 注記

- 本リポジトリは2026年12月現在アクティブにメンテナンスされており、週次で新しいスキルが追加されている。
- スターナンバーの増加はリポジトリの人気度の指標であり、品質や安全性の保証とは断定できない。
- 既存のエージェントプロジェクトとの統合については、各エージェントのドキュメントを参照すること。

## 一次情報

- [GitHubリポジトリ: google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)
- [Google Labsブログ: Agent Skills Open Standard](https://blog.google/ai-technology/agent-skills-open-standard)
- [MCPプロトコル仕様書](https://github.com/mcp-protocol/specification)