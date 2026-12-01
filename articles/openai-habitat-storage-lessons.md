---
title: "OpenAI Habitatから学ぶ高負荷Pythonサービスの設計"
emoji: "🏗️"
type: "tech"
topics: ["python", "asyncio", "rust", "openai", "database"]
published: true
---

2026年9月11日、OpenAIはChatGPTなどのオンラインデータを支えるストレージ基盤「Habitat」の設計を公開しました。

Habitatは現在、週あたり10億人超が使う製品を支え、約40の地域で毎秒7,000万件超のリクエストと500PB超のデータを扱うと説明されています。注目したいのは規模だけではありません。2024年半ばのPythonライブラリから独立サービスへ移り、Python版で毎秒2,000万件超を処理した後、2026年第2四半期に2人のエンジニアとCodex、GPT-5.5でRustへ書き換えた、という意思決定の順序です。

この記事では、OpenAIの一次情報を基に、次の3点を一般的な高負荷I/Oサービスへ移植できる形で整理します。

1. CPU使用率だけでは見えない`asyncio`のスケジューリング遅延を測る
2. 接続再利用が遅いサーバーへ負荷を集中させる正帰還を検証する
3. 高機能なAPIより「処理量を予測できるAPI」を優先する

:::message
本記事の数値はOpenAIが2026年9月11日に公開したPart Iの記述です。OpenAI内部の結果を、別のワークロードや環境へそのまま外挿することはできません。自分のサービスでは計測して判断してください。
:::

## Habitatの公開情報を先に固定する

OpenAIの公開記事から確認できる状態は次のとおりです。

| 項目 | 公開された内容 |
| --- | --- |
| 開始時期 | 2024年半ば |
| 当初の形 | ChatGPTのメインサーバーから使うPythonクライアントライブラリ |
| 主な下位ストレージ | Azure Cosmos DB |
| 現在の処理量 | 7,000万リクエスト/秒超 |
| データ量 | 500PB超 |
| 地理的展開 | 約40地域 |
| Python版のピーク | 2,000万リクエスト/秒超 |
| Rust移行 | 2026年第2四半期、2人のエンジニアとCodex、GPT-5.5で実施 |
| Rust版の移行状況 | 公開時点で本番リクエストの95%を処理 |
| OpenAIによる比較 | Python版よりCPU効率6倍、メモリ効率15倍 |

最後の効率値はOpenAIのデータであり、言語一般のベンチマークではありません。処理内容、実装、コンパイラ設定、割り当てCPU、ネットワーク、観測期間が異なれば結果も変わります。

また、公開されたのは二部構成のPart Iです。マルチテナントの信頼性、読み取り最適化、Cosmos DB層の詳細は将来のPart IIで扱うとされています。まだ公開されていない設計を推測で補わないことも重要です。

## なぜライブラリからサービスへ移したのか

Habitatのクライアントライブラリは、スキーマ参照、ルーティング、認可、暗号化、シリアライズ、リクエスト整形、接続プールを製品開発者から隠していました。導入しやすい一方で、利用サービスが増えると更新の調整コストが問題になります。

OpenAIが紹介した例では、重要データを地域分散したCosmos DBアカウントへ移すため、次の変更が必要でした。

1. クライアントへ新しいルーティングを追加する
2. feature flagの後ろで無効化した状態で配る
3. 全クライアントへ展開する
4. shadow trafficを追加して正しさを確かめる
5. 修正を再展開する
6. flagを有効にする

ところが、あるチームが無関係な理由でサービスをrollbackし、以前の不具合を含むクライアントへ戻したことで、避けようとしていた障害が発生しました。

独立サービス化の価値は、単にコードを分離することではありません。展開、観測、ルーティング、アクセス制御、監査ログを一つの制御点へ集め、数十の利用側サービスを同時更新しなくても改善を反映できることです。

一方で、サービス化するとネットワークhop、CPU、メモリ、障害点が増えます。判断を一般化すると、次の比較になります。

| 選択 | 強み | 主な失敗モード |
| --- | --- | --- |
| client library | 追加hopがなく低遅延 | version分散、rollbackによる旧実装復活、観測の断片化 |
| central service | policyと展開を一元化 | 追加遅延、集中障害、運用・capacity管理の増加 |

「共通処理だからサービス化する」のではなく、互換性変更のfan-out、policy強制、rollback時の安全性が、追加hopの費用を上回るかで判断します。

## CPU使用率とは別にevent loop delayを測る

### I/O並行性はCPU並列性ではない

HabitatのPython版は、I/Oの中継だけでなく、ルーティング、圧縮、暗号化、checksum、下流health check、shadowing、hedgingも行っていました。

`asyncio`はI/O待ちを重ねられますが、PythonコードのCPU処理を自動的に並列化するものではありません。下位ストレージが早く応答しても、event loopが別のCPU処理を続けていれば、応答をparseするcoroutineの再開が遅れます。その待ち時間は下流のレイテンシだけを見ても説明できません。

OpenAIは、予定した時刻と実際にbackground taskが再開した時刻の差を記録し、event loopのスケジューリング遅延をリアルタイムに測ったと説明しています。高負荷時には数百ミリ秒、edge caseでは数秒のjitterが生じたとされています。

### 最小のloop-lag probe

次は標準ライブラリだけで動く最小例です。

```python
import asyncio
import statistics


async def measure_loop_delay(
    samples: int = 300,
    interval_seconds: float = 0.1,
) -> dict[str, float]:
    loop = asyncio.get_running_loop()
    delays = []
    target = loop.time() + interval_seconds

    for _ in range(samples):
        await asyncio.sleep(max(0.0, target - loop.time()))
        now = loop.time()
        delays.append(max(0.0, now - target))
        target += interval_seconds

    ordered = sorted(delays)
    p99_index = min(len(ordered) - 1, int(len(ordered) * 0.99))

    return {
        "samples": float(len(ordered)),
        "p50_ms": statistics.median(ordered) * 1000,
        "p99_ms": ordered[p99_index] * 1000,
        "max_ms": max(ordered) * 1000,
    }


async def main() -> None:
    result = await measure_loop_delay()
    print(result)


if __name__ == "__main__":
    asyncio.run(main())
```

これは専用monitoring agentの代わりではありません。実サービスへ入れる場合は、次を守ります。

- high-cardinalityなrequest IDをmetric labelへ入れない
- processごとにhistogramとして集計する
- monotonic clockで測る
- probe自身の頻度と処理量を小さくする
- container単位のCPU throttlingと同じ時間軸で見る
- request latency、下流latency、queue長と相関させる

OpenAIが行ったように「少数の同時requestだけを各processへ持たせ、process数を増やす」方法は一つの選択肢です。ただしprocessを増やすと、接続数、メモリ、deployment時の再接続が増えます。loop lagだけを改善して下流を壊さないよう、後述のconnection budgetと同時に設計します。

## 周期処理にはjitterを入れる

Habitatでは、feature flag管理に使うStatsigの大きなJSON設定を毎分parseしていました。refreshにjitterがなく、一つのpodで最大8個のPython processを動かしていたため、同じ時刻に全workerが設定parseへCPUを使い、処理中requestが止まる瞬間ができました。

原因をCPU profileで確認した後、OpenAIは次の修正を行いました。

- 全production ruleではなく対象を絞った小さい設定を配る
- refresh間隔を長くする
- background taskへjitterを加える

jitterは平均CPUを減らしません。しかし、同じ周期で動くprocessの位相をずらし、瞬間的な集中を避けられます。

```python
import asyncio
import random
from collections.abc import Awaitable, Callable


async def periodic_refresh(
    refresh: Callable[[], Awaitable[None]],
    base_seconds: float = 60.0,
    jitter_seconds: float = 10.0,
) -> None:
    while True:
        delay = base_seconds + random.uniform(
            -jitter_seconds,
            jitter_seconds,
        )
        await asyncio.sleep(max(1.0, delay))
        await refresh()
```

運用では、各processが独立して同じ重い設定をparseする必要があるかも見直します。sidecarや共有snapshotを使う場合は、更新のatomicity、古いsnapshotの期限、破損時のfallbackが新しい設計課題になります。

## LIFO接続再利用が遅いprocessをさらに遅くした

### 問題は平均ではなく偏りだった

OpenAIは、process間の同時request数に大きなばらつきがあり、一部が平均の5〜10倍を処理していたと説明しています。過負荷のclientを止めた後も一部processの状態が悪化し続け、restartまで回復しない事象が調査のきっかけでした。

原因候補になったのが、Python `aiohttp`の`TCPConnector`によるLIFO（後入れ先出し）の接続再利用です。

burstの後、遅いserverへのrequestは遅く返ります。するとその接続はpoolへ最後に戻ります。LIFOでは、最後に戻った接続が次のrequestで最初に選ばれるため、すでに遅いserverへさらに仕事が集まります。

```text
burst発生
  ↓
一部serverが遅くなる
  ↓
遅いserverの接続がpoolへ最後に戻る
  ↓
LIFOでその接続を次に再利用する
  ↓
遅いserverへさらに負荷が集まる
  └─────────────── 正帰還
```

OpenAIは接続の最大再利用時間を制限して仮説を確かめ、最終的にFIFO（先入れ先出し）へ変更してfeedback loopを断ちました。現在は主にIstioとEnvoyのserver-load-awareなbalancingとconnection poolingへ依存しているとしています。

ここから得られる教訓は「常にFIFOを使う」ではありません。LIFOには、burstで増えた古い接続を自然にidle timeoutさせ、維持コストを抑える利点があります。問題は、接続が特定serverへ固定される構成と、serverの遅延が再利用順へ影響する条件が重なったことです。

### 再現試験で見る項目

stagingで負荷分散を調べるときは、fleet全体の平均だけでなくprocess単位で次を記録します。

```text
request_in_flight{pod,process}
request_latency_seconds{pod,process}
event_loop_delay_seconds{pod,process}
connection_reuse_count{upstream,pod}
connection_age_seconds{upstream,pod}
upstream_connect_errors_total{reason}
```

次の順でfault injectionすると、正帰還の有無を判別しやすくなります。

1. 全serverを同じ遅延でwarm upする
2. 一つのserverだけ応答を段階的に遅くする
3. 短いburstを加える
4. burstを止める
5. 遅いserverへのrequest比率が自然に戻るか観測する
6. connection lifetime制限、FIFO、load-aware balancingを個別に比較する

成功条件は「error率が低い」だけでは不十分です。burst終了後に偏りが収束し、介入なしに定常状態へ戻ることを確認します。

## processを増やすと接続のthundering herdが起きる

event loop delayを抑えるためPython processを大量に増やすと、下流から見た接続数も増えます。通常deploymentでも再接続によるCPU churnが起き、connection leakならNAT gatewayを飽和させる可能性があります。

OpenAIはEnvoyを使い、Python側のHTTP/1接続をHTTP/2へupgradeしてmultiplexし、poolと接続寿命を集約しています。さらにrate limitとcircuit breakerを、個々のPython processではなく中央で適用しています。

connection budgetはthroughputだけから決めず、次を含めて見積もります。

```text
最大接続数 ≈
  pod数
  × process数/pod
  × pool内接続数/process
  × downstream数
  × rollout中の重複係数
```

rolling deploymentでは新旧replicaが同時に存在します。通常時に上限内でも、起動時の全processによる接続、health check、TLS handshake、cache warmupが重なると下流を超えることがあります。

検証項目は次のとおりです。

- deployment速度を上げたときの新規接続/秒
- 新旧replicaが重なる時間帯の総接続数
- downstreamのconnection上限とNAT port使用量
- retryとhedgingが障害時に増幅する倍率
- HTTP/2 stream上限とhead-of-line blocking
- circuit breaker作動時のclient側backpressure

## APIを弱くしてrequest costを予測可能にする

Habitatは任意SQLを許さず、clientが定義したobjectとedgeを扱う単純なNoSQL APIを公開しています。関係はgraphに似ていますが、任意のgraph traversalは提供せず、特定objectの直接edgeを調べる範囲に制限しています。

この制約には理由があります。

- table scanや巨大joinをhot pathへ入れにくい
- requestごとのfan-out上限を予測しやすい
- tenant isolationとcapacity planningが単純になる
- 高価な処理がclient側の設計として見える

OpenAIは以前、多くのオンラインデータをPostgresへ置いていました。組織が小さい間はqueryとschema変更をreviewできましたが、製品とチームが増えると、一つの高価なqueryがdatabaseを停止させる障害が起きたと説明しています。

Habitatではobjectと対応するedgeを同じstorage partitionへ配置する一方、edgeが指す別objectまで同じpartitionへ置くことは保証しません。水平分割はしやすいものの、複数hopのgraph traversalは非効率になります。

複雑な検索や分析をonline pathへ戻さず、CDCで変更をRocksetへ流し、隔離されたsecondary viewとして提供している点も重要です。

```text
予測可能なpoint read / direct edge
            ↓
        Habitat
            ↓ CDC
複雑な検索・分析用secondary view
          Rockset
```

ここではデータの鮮度と可用性を分離します。secondary viewはnear-real-timeでも、online storeと完全に同じ瞬間の状態とは限りません。利用側は次を決める必要があります。

- 許容するCDC lag
- deleteやtombstoneの伝播
- replay時の重複排除
- schema変更の互換性
- secondary側停止時のfallback
- online pathへ分析queryを戻さない仕組み

## PythonからRustへの移行を最初の目標にしなかった

OpenAIはPythonサービスが100倍の規模では非効率になると認識しつつ、すぐには書き換えませんでした。まず製品開発を止めず、platformを安定させ、core APIを固めることを優先しています。これは記事内で「strategic incursion of technical debt」と表現されています。

一年間rewriteを遅らせた後、APIと運用境界が成熟した段階でRustへ移行しました。公開値では、Rust版は本番trafficの95%を処理し、Python版に比べCPU効率6倍、memory効率15倍です。

移行順序を一般化すると、次のようになります。

1. libraryの責務と呼び出しpatternを観測する
2. service境界を作り、protocolを安定させる
3. shadow trafficで新旧実装を比較する
4. request/responseのsemantic parityを検証する
5. 少量trafficから段階的に切り替える
6. error、tail latency、resource効率を同時に比較する
7. rollback経路を維持したまま比率を上げる
8. 旧実装を廃止する

AIを使ってrewrite時間を短縮できても、正しさの証明は別です。特にstorage gatewayでは、次を差分検証します。

- authorization結果
- encryptionとkey selection
- serializationのbyte-level互換性
- timeoutとcancellation
- retry時のidempotency
- error codeとclient retryability
- paginationとordering
- shadow requestが書き込みを発生させないこと

「コード生成が速い」と「移行riskが低い」を同じ指標にしないことが大切です。

## 自分のサービスへ適用する確認手順

### 1. 観測を追加する

最低限、process単位のevent loop delay、in-flight、CPU throttling、下流latency、接続数を同じdashboardへ置きます。平均値だけでなくp95、p99、最大値とprocess間の分散を見ます。

### 2. 周期処理を棚卸しする

feature flag、credential refresh、service discovery、metrics flush、cache evictionなどを列挙し、全replicaが同時刻に動かないか確認します。jitterを入れる前後で、平均ではなく瞬間peakを比較します。

### 3. 接続再利用の戦略を確認する

利用libraryの既定値をversion固定で調べます。LIFO/FIFO、DNS更新、最大接続寿命、idle timeout、HTTP/2 multiplexing、load balancerの選択単位を記録します。

### 4. 回復性を負荷試験する

一つのserverを遅くしてburstを加え、burst終了後にrequest分布が戻るかを確認します。悪化し続けるなら、平均的には成功していてもmetastableな状態です。

### 5. online APIの最大仕事量を定義する

各endpointについて、最大fan-out、最大response size、最大page size、許可するfilter、timeoutを明文化します。上限を説明できないqueryはsecondary systemへ分離します。

### 6. rewriteの終了条件を先に決める

言語変更の前に、semantic parity、tail latency、CPU、memory、error budget、rollback時間を定義します。新実装の速さだけで旧実装を停止しません。

## まとめ

Habitatの事例から学べるのは、「Pythonでは大規模サービスを作れない」でも「Rustへ書き換えれば解決する」でもありません。

重要なのは意思決定の順序です。

1. client libraryの更新fan-outを独立サービスで制御する
2. CPU使用率とは別にevent loopの再開遅延を測る
3. 周期処理へjitterを入れ、process間の同期を崩す
4. 接続再利用と遅延が作る正帰還をfault injectionで確かめる
5. proxyとHTTP/2で下流への接続fan-outを抑える
6. online APIの仕事量を制限し、複雑な検索をCDC先へ隔離する
7. APIと運用境界が成熟してから、計測可能な条件でrewriteする

毎秒7,000万件という最終数字より、自分のシステムが遅くなったときに「下流が遅い」「CPUが高い」より一段具体的な仮説を持てることの方が実務では有用です。まずloop delayとprocess間の偏りを可視化し、burst後に自然回復できるかを確認するところから始められます。

## 参照した一次情報

- [OpenAI: Rapidly scaling online storage to serve over 1 billion ChatGPT users](https://openai.com/index/scaling-storage-one-billion-users-part-one/)
- [Python documentation: asyncio event loop](https://docs.python.org/3/library/asyncio-eventloop.html)
- [aiohttp documentation: Advanced Client Usage](https://docs.aiohttp.org/en/stable/client_advanced.html)
- [Envoy documentation: Connection pooling](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/connection_pooling)
- [Microsoft Learn: Azure Cosmos DB overview](https://learn.microsoft.com/en-us/azure/cosmos-db/overview)
