---
title: "Google Gemini 4 LiveとGemini 4 Live Translateのリリース"
emoji: "🚀"
type: "tech"
topics: ["ai", "google", "gemini", "api"]
published: true
---

## 概要

Googleは2026年12月、Gemini 4モデルファミリーのオーディオモデルであるGemini 4 LiveとGemini 4 Live Translateの提供を開始した。両モデルはGemini 3.8 Liveおよび3.5 Live Translateの後継となり、音声エージェントの速度と正確性のトレードオフを大幅に改善する。

## Gemini 4 Liveの特長

Googleによると、Gemini 4 Liveは以下の主要な改善を実現している。

- **応答速度の大幅向上**: 最初の応答までの遅延（first reply latency）が0.39秒まで低減し、前世代のGemini 3.8 Liveより3倍以上高速化された。これは人間の会話リズムに近い水準だ。

- **並列処理による待機時間の短縮**: リクエストが複数のツール呼び出しや思考を必要とする場合、モデルは即座にユーザーに応答して待機時間を埋め、裏で並列処理が完了するのを待つ。開発者はリアルタイムで思考レベルを調整できる。

- **強化されたビジョン処理**: 画面の変化を積極的に発言できるようになり、視覚的な変化を検知してユーザーに通知する。これはスマートグラスなどのウェアラブルデバイスでの利用に向いている。

- **地域対応のローカルアクセント**: アメリカ、英国、インド、インドネシア、韓国、ブラジルなどでのローカルアクセントオプションが利用可能。ユーザーは自分の言語変種に合わせて音声をカスタマイズできる。

## Gemini 4 Live Translateの特長

- **70言語対応**: より than 70 languagesで翻訳が可能。前世代のGemini 3.5 Live Translateよりほぼ2倍の速さで応答し、初期待機時間を3.2秒から1.83秒に短縮した。

- **翻訳品質の向上**: S2S AutoMQMベンチマークでスコア0.64（0〜1尺度）を達成し、Gemini 3.5の0.54から改善。Qwen 3.8にはわずかに及びつつも、ほぼ同じラティパレオの前沿に位置する。

- **Google Workspaceとの統合**: Google Translateアプリ、AI Studio、API、Google Meet（AIサブスクリプション必要）で利用可能。12月10日から発売されるGemini搭載スマートグラスでも利用できる。

## 利用可能な環境

- **Geminiアプリ**: Gemini 4 LiveはGeminiアプリで利用可能
- **Antigravity**: モデルが搭載された新しいインターフェース
- **Google Search**: 検索内での利用
- **AI StudioとAPI**: 開発者向けにGoogle AI StudioとGemini Live APIでアクセス可能
- **音声preset**: 2,000以上の音声プリセットが用意されており、より自然な音声インタラクションが可能

## 開発者向け情報

Google AI StudioとGemini Live APIでの利用が開始されており、より高いレートリミットを支払うチームはカスタムボイスの再現も可能。このモデルはGoogleの音声エコシステム全体で展開されており、今後スマートグラスやその他のデバイスでの利用が拡大予定だ。

## 参照情報

- [Google announces Gemini 4 Live](https://arstechnica.com/ai/2026/12/google-reveals-gemini-4-live-and-gemini-4-live-translate-with-a-major-speed-boost)
- [Google Gemini 4 announcement](https://arstechnica.com/google/2026/09/google-announces-gemini-4-argon-ai-model-but-you-cant-use-it-yet/)

## まとめ

Google Gemini 4 LiveとGemini 4 Live Translateは、音声ベースのAIエージェントの速度と実用性に実質的なブレイクスルーをもたらす。特に0.39秒という応答速度は、実時間の会話体験に近く、今後のAI音声インターフェースの標準となる可能性がある。一方で、日本語やその他の言語でのローカルアクセント対応の拡充や、より広範な言語カバーが今後の課題となる。