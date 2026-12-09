---
title: "MiniCPM5-15B-A2.5B：IMOとCMOで金メダルを達成した初のオンデバイスモデル"
emoji: "🧠"
type: "tech"
topics: ["ai", "model", "on-device", "mathematics"]
published: true
---
## 概要

2026年12月4日、ModelBestとOpenBMBはMiniCPM5-15B-A2.5Bという、スマートフォンやPCでローカルに実行可能なオンデバイスエージェント基盤モデルをリリースした。このモデルは、国際数学オリンピック（IMO）と中国数学オリンピック（CMO）の2大会で金メダルに相当するスコアを達成した最初のオンデバイスモデルである。

## 主な成果

- **CMO 2026 ファイナル**: 126点中123点を獲得、公式ゴールド認定を受ける。桁別問題に対する厳密な論理的アプローチを示し、1問で問われていた stronger 結果を証明した。
- **IMO 2026 ペーパー**: 自己管理テストで42点中32点を獲得、29点のゴールドメダル閾値を上回る。コンペの公開された解答や問題事前露出なしで達成した。

## アーキテクチャと効率性

このモデルは**疎Mixture-of-Experts（MoE）アーキテクチャ**を採用しており、 total 150億パラメータのうち1回の推論で25億パラメータが活性化される。これにより、はるかに大規モデルの知識容量を再現しつつ、以下の効率性を実現している。

- **iPhone 18 Pro Max**: 記憶制約なしで52トークン/秒、メモリ約3GB
- **一般的なデバイス**: 30トークン/秒の速度を維持しながら3GBのメモリ占有

## エージェントとしての機能

MiniCPM5-15B-A2.5Bは単なる数学モデルではなく、以下の機能を持つネイティブエージェント基盤モデルである。

- CodeX、Claude Code、DeepSeek Harness、WorkBuddy、OpenCodeなどのフレームワークと連携
- ファイル操作、ツール使用、マルチステップワークフローのローカル実行
- データがデバイス外に出ないプライバシー保証

## 利用開始

 weightsはリリース日にHugging Faceで公開され、以下のフレームワークがサポートされる。

- vLLM、SGLang、llama.cpp、Ollama
- LLaMA-Factoryとms-swiftによるファインチューニング
- Day-0ハードウェア適応: AMD、Arm、Qualcomm、Intel、Houmo AI、Rockchip
- FlagOS統一AIシステムソフトウェアスタック経由でのネイティブ実行: CIX Technology、Huawei Ascend、Kunlunxin、Moore Threads、MetaX、T-Head、Iluvatar CoreX

## 主要情報源

- [ModelBest and OpenBMB Release MiniCPM5-15B-A2.5B (PRNewswire, Dec 8, 2026)](https://prnewswire.com/news-releases/modelbest-and-openbmb-release-minicpm5-15b-a2-5b-the-first-on-device-model-to-reach-gold-medal-level-at-both-the-imo-and-the-cmo-302961386.html)
- [MiniCPM5-15B-A2.5B on Hugging Face](https://huggingface.co/models?search=MiniCPM5-15B-A2.5B)