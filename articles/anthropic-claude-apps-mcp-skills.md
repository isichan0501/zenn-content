---
title: "AnthropicがClaude AppsとMCPスキルを発表、AIエージェントの可能性が拡張"
emoji: "📦"
type: "tech"
topics: ["ai", "anthropic", "mcp"]
published: true
---

## 発表の概要

2026年11月24日から28日にかけて、Anthropicは複数の重要な機能を発表し、AIエージェントのエコシステムを拡張した。

### Claude Desktopアプリとしての公開

AnthropicはClaude Desktopアプリとして「Claude Apps」の一般提供を開始した。ユーザーは任意のアーティファクトをMacまたはWindowsアプリケーションとしてインストールできる。各アプリは独自のウィンドウ、アイコン、通知を持ち、ファイルやプログラムへのアクセス権限はartifactの更新ごとに自動的にリセットされる。サブスクリプションTierごとに利用可能だが、Linuxとモバイルデバイスは対象外となっている。この機能は単なるvibe-codeによるアプリ作成とは異なり、各アプリはClaudeとそのコンNECTORSを利用できる点が特徴だ。

### Skills over MCPのパブリックベータ

AnthropicはMCPサーバーが標準化されたワークフロー指示を届けられるように「Skills over MCP」のパブリックベータを開始した。これによりClaudeはMCPサーバーを学習、 delegating、inputとファイルの交換が可能になる。一般的に利用可能な機能としてTasksとElicitationが含まれており、Enterpriseは間もなく対応予定だ。skill単体では不十分だった「使い方」のガイダンスが統合され、ShopifyやHubSpotなどの組織的なプレイブックへの自動アクセスが可能となる。

### Claude ShipによるPR自動化

Anthropicは「Claude Ship」をリリースし、Code Review、PR Steward（beta）、Claude Approvals（beta）の3つのエージェントを統合した。これによりPull Requestのレビュー、失敗したCIの修復、マージコメントの処理が自動で行われ、人間の監督は設定で制御可能だ。ClawHubスキルの調査ではYAML frontmatterの欠陥が26%で検出されるなど、権限面での注意が必要である。

### Messages APIのRustへの移行

Anthropicのエンジニアリングチームは核心的なMessages APIをPythonからRustへ書き換えた。パブリックトラフィックは9月にRust版へ切り替わってから、1リクエストあたりのCPU使用量は約70%、メモリは80%超減少。median time to first tokenは約20%短縮され、信頼性の検証において99.6%の出力一致が確認された。この「検証に生成以上に課題があった」という事実は、AIエージェントのコード移植における体験則を裏付ける。

## 実務的インパクト

- **デプロイの容易さ**: Claude AppsはLinux非対応だが、Mac/Windowsユーザーにとってデスクトップワークフローの統合が容易になる。
- **スキルの再利用**: Skills over MCPにより、組織はMCPサーバー上で共有スキルを定義し、複数のエージェントで自動的に活用できる。
- **レビューオートメーション**: Claude Shipはレビューのボトルネックを軽減するが、テキストがレビュー方向性に影響を与える可能性があるため、機密パスには例外設定が推奨される。
- **リソース効率**: Messages APIのRust移行は、同等の出力品質を維持しながらサーバーコストの大幅削減につながっている。

## 主要ソース

- Anthropic engineering blog, "Claude Apps" announcement (Nov 24, 2026)
- Anthropic engineering blog, "Skills over MCP" public beta (Nov 24, 2026)
- Anthropic engineering blog, "Claude Ship" release (Nov 23, 2026)
- Anthropic engineering blog, "Messages API rewrite in Rust" (Nov 25, 2026)

---