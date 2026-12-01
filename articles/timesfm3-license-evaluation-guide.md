---
title: "TimesFM 3.0を試す前に確認するライセンスと評価手順"
emoji: "📈"
type: "tech"
topics: ["ai", "timeseries", "python", "google", "github"]
published: true
---

2026年8月29日（JST）、Google Researchは時系列基盤モデル[TimesFM 3.0](https://github.com/google-research/timesfm/releases/tag/v3.0.0)を公開しました。単変量予測だけでなく、多変量系列と、過去だけ分かる共変量・将来まで分かる共変量を同じAPIで扱えるようになっています。

一方、導入時に最初に見るべきなのはランキングではありません。3.0では**ソースコードと学習済み重みのライセンスが異なり、既定の重みは商用・本番利用を認めていません**。さらに、PyPIの最新版とGitHubの最新Releaseには版のずれがあります。

この記事では、公式README、v3.0.0の固定tag、PyPI、Hugging Faceのモデルカードと実装を基に、次を整理します。

- 3.0で変わった入力と出力
- コードと重みのライセンスを分けて確認する方法
- 版とcheckpointを固定した最小推論
- 共変量を未来情報リークなしで渡す考え方
- 自分のデータで既存手法と比較する評価手順

:::message
2026年9月3日7時台（JST）のGitHub Daily Trendingでは、`google-research/timesfm`は29,607 stars、326 stars todayと表示されていました。数値は取得中にも変動します。Trending入りは注目度の参考であり、予測精度、品質、安全性、本番適合性の保証ではありません。
:::

## まず公開状況を固定する

調査時点の公式配布物は次の状態でした。

| 項目 | 確認結果 |
| --- | --- |
| repository | [`google-research/timesfm`](https://github.com/google-research/timesfm) |
| 最新GitHub Release | v3.0.0 |
| Release公開日時 | 2026年8月29日8時42分（JST） |
| v3.0.0 commit | `331c6d33cb1ac2611de3056d0ac7164aab6301eb` |
| PyPI最新版 | 3.0.1、2026年9月2日公開 |
| Python要件 | 3.10以上 |
| source code | Apache-2.0 |
| 3.0 pretrained weights | TimesFM Non-Commercial License v1.0 |
| checkpoint | `google/timesfm-3.0-pytorch` |
| checkpoint revision | `43046b85ec22d584a13f8098c2ed39c889e129c2` |
| checkpoint本体 | `model.safetensors`、1,322,898,824 bytes |
| 公式サポート | open versionは公式Google製品ではない |

ここには3つの「版」があります。

1. GitHubで変更点を示すRelease/tagの`v3.0.0`
2. Python実行環境へ入れるpackageの`timesfm==3.0.1`
3. Hugging Faceから取得するconfigとweightsのrevision

`latest`だけで記録すると、後日packageまたは重みだけが変わる可能性があります。評価記録には3つを別々に残します。

また、調査時点のmain branchはRelease後も更新され、PyPI 3.0.1に対応していました。再現時はmain branchではなく、用途に応じてtagまたは40桁のcommit SHAを指定します。

## 3.0で変わったこと

従来のTimesFMは主にunivariate forecastingを中心に利用されていました。3.0は次を同じモデルへ統合しています。

- 長さの異なる単変量系列をbatchで予測
- 複数targetを同時に扱うmultivariate forecasting
- 過去区間だけ存在するdynamic covariates
- 予測区間まで既知のdynamic covariates
- point forecastと0.1〜0.9のquantile forecast

構造を単純化すると次のとおりです。

```text
過去のtarget系列
  + 過去だけ分かる共変量
  + 予測期間まで分かる共変量
          ↓
patch化（input 32、output 64）
          ↓
20層 Stacked Mixing Transformer
  + Variate Attention
  + CPM Iterative RevIN
          ↓
各targetの予測値
  + 0.1〜0.9 quantile
```

Hugging Faceの固定configでは、model dimensionは1,280、attention headは16、`max_variates`は32です。公式model cardはアーキテクチャを「Stacked Mixing Transformer with Variate Attention and CPM Iterative RevIN」と説明しています。

公開実装の最大contextは15,360点です。実際のbatch処理では、同じbatch内の最大長を32の倍数へ切り上げ、上限を超える古い値を切り捨てます。したがって、長い系列を渡しただけで全履歴が使われるとは限りません。

## コードがApache-2.0でも重みは本番利用できない

最も重要な変更は利用条件です。

repositoryのソースコードはApache-2.0です。2.5までのweightsも公式READMEではApache-2.0と説明されています。しかし3.0の既定weightsには、別の[TimesFM Non-Commercial License v1.0](https://huggingface.co/google/timesfm-3.0-pytorch/blob/main/LICENSE)が適用されます。

ライセンス本文は、Non-Commercial Purposeを、商業的利益・本番配置・収益生成に結び付かないtesting、evaluation、researchと定義しています。さらに次の利用をNon-Commercial Purposeから除外しています。

- 収益を生む活動
- end userまたはproduction systemとの直接・間接のやり取り
- commercial decision-makingやclient deliverableへの結果利用
- 商用利用する別modelのtraining、fine-tuning、distillation

つまり、社内PoCだから自動的に許可されるとは限りません。売上予測を発注判断へ接続する、顧客向けレポートへ出力する、サービスの裏側で推論する、といった用途は「外部公開していないから研究用」とは扱えません。

実務では次の4点を分けて台帳へ残します。

| 対象 | 記録するもの |
| --- | --- |
| code | repository、commit、code license |
| package | package名、version、hash |
| weights | model ID、revision、weight license |
| output use | 誰が何の判断に使うか、本番系へ接続するか |

3.0を商用または本番で使う場合は、推測で進めず、権利者から別途許諾を得る必要があります。ライセンス解釈が重要な案件では法務担当者にも確認してください。

## インストール時は`[torch]`を省略しない

PyPI 3.0.1の必須dependenciesには、NumPy、Hugging Face Hub、safetensorsが含まれます。PyTorchはoptional dependencyです。

このため、次だけでは不十分です。

```bash
uv run --isolated --python 3.11 \
  --with 'timesfm==3.0.1' \
  python -c 'import timesfm3'
```

筆者環境では`ModuleNotFoundError: No module named 'torch'`になりました。PyTorch版を使う場合はextraを明示します。

```bash
uv run --isolated --python 3.11 \
  --with 'timesfm[torch]==3.0.1' \
  python forecast.py
```

`uv run --isolated`を使うと、既存projectの仮想環境へ依存を混ぜずに確認できます。packageのwheelだけでなく、初回は約1.32 GBのcheckpoint取得が発生する点にも注意してください。

## 固定revisionで最小推論する

次の例は、12点の単変量系列から4点先を予測します。値はAPIとshapeを確認するための人工データであり、精度評価用データではありません。

```python
import json

import numpy as np
from timesfm3 import TimesFM3Forecaster

MODEL_ID = "google/timesfm-3.0-pytorch"
MODEL_REVISION = "43046b85ec22d584a13f8098c2ed39c889e129c2"

model = TimesFM3Forecaster.from_pretrained(
    MODEL_ID,
    device="cpu",
    revision=MODEL_REVISION,
)

context = np.array(
    [10, 12, 11, 14, 15, 16, 18, 17, 19, 21, 20, 23],
    dtype=np.float32,
)

out = model.predict(
    context=context,
    horizon=4,
    return_quantiles=True,
)

assert out.forecast.shape == (4,)
assert out.quantiles.shape == (4, 9)
assert np.allclose(out.forecast, out.quantiles[:, 4])

print(json.dumps({
    "forecast": out.forecast.tolist(),
    "quantile_shape": list(out.quantiles.shape),
}, indent=2))
```

固定revisionをCPUで実行すると、shape検査とmedian一致のassertはすべて通り、point forecastは次の値になりました。

```text
[23.628183, 24.756975, 25.841114, 26.949602]
```

これは人工系列に対するAPIの動作確認結果で、精度や将来の値動きを示すbenchmarkではありません。

固定model cardではquantileが0.1から0.9まで0.1刻みで並び、index 4がmedianです。公開実装もpoint forecastとしてこの列を返します。

`device="cpu"`は互換性確認には使えますが、処理速度やmemory使用量の採用評価には不十分です。本番候補のhardwareで、series数、context長、horizon、variate数を固定して測定してください。

## 多変量入力と共変量のshapeを決める

TimesFM 3.0の多変量APIでは、軸の意味を曖昧にしないことが重要です。

```python
context_len = 128
horizon = 24

# 予測対象3系列: (num_targets, context_len)
target = np.random.default_rng(42).normal(
    size=(3, context_len)
).astype(np.float32)

# 過去だけ分かる1系列: (num_covariates, context_len)
past_only = np.random.default_rng(43).normal(
    size=(1, context_len)
).astype(np.float32)

# 未来まで既知の2系列: (num_covariates, context_len + horizon)
past_future = np.random.default_rng(44).normal(
    size=(2, context_len + horizon)
).astype(np.float32)

out = model.predict(
    context=target,
    horizon=horizon,
    past_only_covariates=past_only,
    past_future_covariates=past_future,
    return_quantiles=True,
)

assert out.forecast.shape == (3, 24)
assert out.quantiles.shape == (3, 24, 9)
```

### past-onlyとpast-and-futureを業務上の可用性で分ける

分類はデータ列の名前ではなく、**予測を実行する時点で未来値を知っているか**で決めます。

| 変数 | 通常の扱い | 理由 |
| --- | --- | --- |
| 曜日、祝日、契約済み価格 | past-and-future候補 | 予測時点で将来値を確定できる |
| 実績売上、実測気温、障害件数 | past-only | 将来の実測値はまだ存在しない |
| 天気予報 | 条件付きpast-and-future | 当時利用可能だった予報値だけを使う |
| 販促計画 | 条件付きpast-and-future | 評価時点で承認済みだった版を使う |

たとえば過去の天気を再取得し、後から確定した観測値を将来共変量へ入れると、実運用では得られない情報が混ざります。offline evaluationでは、各cutoff時点のforecast vintageを保存して使います。

## 欠損値の扱いを暗黙にしない

公開実装は、先頭側ですべてのtargetがNaNの区間を取り除き、内部のNaNを線形補間します。系列全体がNaNならゼロへ置き換える経路もあります。

これは推論を止めにくくする一方、データ品質問題を見えなくする可能性があります。モデルへ渡す前に、少なくとも次を記録します。

- seriesごとの欠損率
- 先頭・末尾・内部のどこに欠損があるか
- 補間した点数と方法
- 全欠損seriesを除外したか
- 異常値のclipや単位変換を行ったか

「modelが受け付けた」と「入力が業務上正しい」は別です。

## 評価はランダム分割ではなく時系列順で行う

時系列をランダムにtrain/testへ分けると、未来の分布が過去側へ混ざります。zero-shot modelでも、採用評価は時間順に複数cutoffを作るrolling-origin evaluationで行います。

```text
cutoff 1: [context.........] [評価horizon]
cutoff 2:      [context.........] [評価horizon]
cutoff 3:           [context.........] [評価horizon]
```

各cutoffで次を固定します。

1. その日時までに利用可能だったtargetとcovariatesだけを作る
2. TimesFMへ同じcontext長とhorizonを渡す
3. naive seasonal、移動平均、既存本番modelも同じ区間で予測する
4. series別・horizon別に誤差を保存する
5. 欠損、品切れ、制度変更、異常期間をsliceとして分ける

最低限のbaselineには、直前値を返すnaive forecastと、周期がある場合のseasonal naiveを含めます。Foundation Modelが複雑でも、単純baselineを安定して上回れなければ置換理由は弱いままです。

## point forecastとquantileを別々に評価する

point forecastだけを見るならMAEやWAPEを使えます。ただし、在庫や人員計画では「外れ幅」も重要です。

TimesFM 3.0は9本のquantileを返します。たとえば0.1と0.9の間を80% prediction intervalとして使う場合、次を別々に測ります。

- coverage: 実測値が区間内へ入った割合
- width: 区間がどれだけ広いか
- pinball loss: 各quantileの過小・過大予測
- calibration by horizon: 遠い未来ほど崩れていないか

coverageだけを高くするなら、区間を広げればよいため、widthと同時に評価します。また、公開実装の`sort_quantiles=True`は出力quantileを並べ替えます。quantile crossingを後処理で解消した結果と、元のcalibrationを混同しないよう、設定も記録します。

## 公式benchmarkの首位を自社精度へ読み替えない

公式READMEは、TimesFM 3.0がfev-bench、TIME Benchmark、GIFT-Evalで高い結果を得たと説明し、再現用scriptやCSVもrepositoryへ置いています。これは比較の重要な一次情報ですが、次を自動的には保証しません。

- 自社系列がpretraining dataと同じ分布である
- 自社の欠損、価格改定、品切れを扱える
- 使用するmetricで既存modelを上回る
- 推論費用と遅延が許容範囲である
- 商用・本番でweightsを使える

特に3.0のmodel cardは、pretraining dataとしてGIFT-Eval Pretrainの一部、2023年11月までのWikipedia Pageviews、2022年末までのGoogle Trends上位query、synthetic・augmented dataを挙げています。自分の評価datasetとの重複可能性や時点も確認すべきです。

## 導入判定のチェックリスト

### Artifact

- [ ] Git tagまたはcode commitを固定した
- [ ] PyPI package versionとlockfileを保存した
- [ ] model IDと40桁revisionを固定した
- [ ] checkpointのhashまたは配布metadataを保存した

### License

- [ ] code licenseとweight licenseを別に確認した
- [ ] outputを使う意思決定と利用者を記録した
- [ ] 商用・本番用途なら3.0既定weightsを無断で使っていない

### Data

- [ ] cutoff時点で得られない未来情報を除いた
- [ ] covariateをpast-only / past-and-futureへ分類した
- [ ] 欠損、異常値、単位、timezoneを記録した
- [ ] 予測対象ごとの粒度とhorizonを固定した

### Evaluation

- [ ] rolling-originで複数期間を評価した
- [ ] naive / seasonal naive / 現行modelと比較した
- [ ] 平均値だけでなくseries・horizon・slice別に確認した
- [ ] point accuracyとquantile calibrationを分けた
- [ ] 対象hardwareで遅延・memory・費用を測った

## まとめ

TimesFM 3.0の価値は、単変量・多変量・共変量・quantileを、追加学習なしの共通APIで試せることです。しかし採用判断は、GitHub Trendingや公式benchmarkの順位だけではできません。

最初に行うべきことは次の3つです。

1. code、package、weightsの版を別々に固定する
2. Apache-2.0のcodeと非商用・非本番の3.0 weightsを混同しない
3. 未来情報を遮断したrolling-origin評価で単純baselineと比較する

まず非商用の隔離された評価環境で、自分の系列に対する誤差とcalibrationを測ります。精度が高くても、ライセンス、data provenance、運用費用のgateを通るまでは本番へ接続しない、という順序が安全です。

## 参照した一次情報

- [Google Research: TimesFM repository](https://github.com/google-research/timesfm)
- [GitHub Release: TimesFM-3.0](https://github.com/google-research/timesfm/releases/tag/v3.0.0)
- [Hugging Face: TimesFM 3.0 PyTorch](https://huggingface.co/google/timesfm-3.0-pytorch)
- [TimesFM Non-Commercial License v1.0](https://huggingface.co/google/timesfm-3.0-pytorch/blob/main/LICENSE)
- [PyPI: timesfm 3.0.1](https://pypi.org/project/timesfm/3.0.1/)
- [論文: A decoder-only foundation model for time-series forecasting](https://arxiv.org/abs/2310.10688)
