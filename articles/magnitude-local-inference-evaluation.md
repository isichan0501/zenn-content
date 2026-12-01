---
title: "Magnitudeでローカル推論を始める前の評価手順"
emoji: "🧭"
type: "tech"
topics: ["ai", "llm", "github", "security", "local"]
published: true
---

2026年9月5日（JST）のGitHub Daily Trendingで、ローカル推論サーバーの[Magnitude](https://github.com/magnitudedev/magnitude)が確認時点で395 stars todayを集めていました。

Magnitudeは、端末のprocessor、memory、memory bandwidthを調べ、動かせるlocal model、quantization、context lengthの組み合わせを提案します。選んだmodelをdownloadし、推論serverを起動し、CodexやClaude Codeなどのagent harnessへ接続するところまでを扱います。

ただし、`npm install`してすぐ既存agentの置換へ進むべきではありません。調査時点の最新版は`0.0.11`で、更新頻度が高く、model本体のlicenseはMagnitudeのApache-2.0とは別です。また、接続先によってはhosted modelへ戻した後もMagnitudeのlocal gatewayへ依存します。

この記事では、公式repository、固定tag、公式docs、npm registryを基に、導入前に確認すべき境界と、再現可能な評価手順を整理します。

:::message
GitHub Trendingとstar数は時間によって変動します。本記事の数値は2026年9月5日7時台（JST）のsnapshotです。Trending入りは注目度の参考であり、推論品質、安全性、互換性、本番適合性の保証ではありません。
:::

## 確認した公開状況

調査時点の公開物は次の状態でした。

| 項目 | 確認結果 |
| --- | --- |
| repository | [`magnitudedev/magnitude`](https://github.com/magnitudedev/magnitude) |
| 累計stars | 2,411 |
| 当日のTrending表示 | 395 stars today |
| 最新Release | `@magnitudedev/cli@0.0.11` |
| Release公開日時 | 2026年9月2日14時57分（JST） |
| Release commit | `27aa9ca98c404e31741e1c6b76bcf2a960ebb327` |
| npm package | `@magnitudedev/cli@0.0.11` |
| source license | Apache-2.0 |
| 主な実装 | TypeScript、Rust、llama.cpp |
| 対応OS | macOS、Linux、WindowsはWSL経由 |

commit SHAの手作業での転記ミスを避けるため、実際の評価では後述するcommandでtagから取得してください。

`0.0.11`はpre-release flagの付いていないReleaseですが、semantic versionは`0.0.x`です。「GitHub上でstable releaseとして公開されている」ことと、「APIや設定形式がproduction向けに安定している」ことは分けて評価します。

## Magnitudeが自動化する範囲

Magnitudeの処理を分解すると、次の4層があります。

```text
端末のhardware profile
        ↓
model + quantization + contextの推薦
        ↓
model取得・load・memory管理・推論
        ↓
agent harnessの接続設定
```

公式docsでは、推薦時に次の要素を使います。

- model intelligence
- 推定generation speed
- quantization quality
- context size
- physical memory
- MetalやCUDAなどのacceleration

推定速度は`~36–48 tok/s`のような範囲で表示されます。しかし、これは実測値ではありません。公式docsも、prompt length、concurrency、空きmemory、model revisionで実性能が変わると説明しています。

したがって、推薦は「download候補を絞るための事前推定」として使い、採用判断は対象端末での実測に分けます。

## 推論serverの境界を理解する

Magnitudeは、Rustとllama.cppを使うheadlessなlocal inference serverを管理します。公式referenceでは、background serviceは次のloopback addressを使います。

| interface | base URL |
| --- | --- |
| OpenAI-compatible | `http://127.0.0.1:10100/inference/v1` |
| Anthropic-compatible | `http://127.0.0.1:10100/inference/anthropic` |

OpenAI互換側はModels、Chat Completions、Responses、Anthropic互換側はMessagesとtoken countingを扱います。

`127.0.0.1`へのbindはLANへ直接公開するより安全な初期値です。それでも、同じuser権限で動くprocessからのaccess、harnessの設定変更、logやsession fileへの保存は別の論点です。「loopbackだから認証・権限・data handlingを調べなくてよい」とは考えません。

公式docsに記載された主な保存先は次のとおりです。

| data | 保存先 |
| --- | --- |
| model | `~/.magnitude/models/` |
| hardware profileやcache | `~/.magnitude/cache/` |
| sessionと会話log | `~/.magnitude/sessions/` |
| service log | `~/.magnitude/logs/` |
| trace | `~/.magnitude/traces/` |
| user設定 | `~/.magnitude/config.json` |
| harness接続 | `~/.magnitude/harness-connections.json` |

logをissueへ添付する場合、公式troubleshootingもprompt、project内容、private path、credentialを除くよう求めています。local inferenceでも、local disk上のdata governanceは必要です。

## 「offline」はdownload後の推論についての説明

READMEは、Magnitudeを「fully private and offline」と説明しています。一方、初回setupには次のnetwork処理があります。

1. npm registryからCLIを取得する
2. 初回service startで推論engineを取得・準備する
3. 選択したmodel weightsを取得する
4. 更新時にCLIやcatalogを取得する

公式READMEの表現は、Magnitudeとmodelをdownloadした後はinternet接続なしで推論できる、という意味で読むのが適切です。初回導入まで完全offlineという意味ではありません。

隔離networkで使う場合は、次を事前に確認します。

- CLI、engine、modelの取得元をallowlistできるか
- packageとmodel fileのhashを保存できるか
- Hugging Face cacheを持ち込む手順が組織規程に合うか
- updateを自動化するか、検証後に手動適用するか
- web search用の`EXA_API_KEY`を設定しない状態でも要件を満たすか

## Apache-2.0なのはMagnitudeのsource code

repository rootの`LICENSE`はApache License 2.0です。しかし、Magnitudeが推薦・downloadする各modelのlicenseまでApache-2.0になるわけではありません。

公式docsはcatalogにlicense情報を含むと説明しています。採用台帳では少なくとも次を分けます。

| 対象 | 記録するもの |
| --- | --- |
| Magnitude | CLI version、tag、commit、Apache-2.0 |
| inference engine | 配布version、取得元、hash、license |
| model | model ID、revision、quantization、weight license |
| tokenizer / chat template | revision、出典 |
| output use | 利用者、用途、本番接続、再配布有無 |

「serverがOSSだから、その上で動くweightも商用利用できる」という推論は成立しません。modelごとに、commercial use、acceptable use、redistribution、derived model、outputに関する条件を確認します。

## 既存harnessへの変更を先に把握する

公式setupは、Magnitude、Pi、OpenCode、Hermes、OpenClaw、Codex、Claude Code、Oh My Pi、Clineへの接続を案内します。

特に公式docsは、CodexとClaude Codeについて、Magnitude接続を入れた後はhosted modelへ切り替えた場合もMagnitude background serviceへ依存すると明記しています。serviceを停止しただけではなく、接続自体を外したい場合は次を使います。

```bash
magnitude connections remove codex
magnitude connections remove claude-code
```

導入前には、現在のharness設定をbackupし、setup前後の差分を取ります。

```bash
magnitude connections list
magnitude service status
```

組織管理の端末では、login時に起動するper-user serviceの追加が許可されているかも確認してください。

## 固定版を実行前に検査する

いきなりglobal installせず、まずReleaseとnpm metadataを照合します。

```bash
repo="magnitudedev/magnitude"
tag_ref='%40magnitudedev%2Fcli%400.0.11'

release_sha="$({
  gh api "repos/$repo/git/ref/tags/$tag_ref" --jq '.object.sha'
})"
printf '%s\n' "$release_sha"

npm view @magnitudedev/cli@0.0.11 \
  version dist.tarball dist.integrity dist.unpackedSize
```

期待するtagのSHAは次です。

```text
27aa9ca98c404e31741e1c6b76bcf2a960ebb327
```

npm registryで確認できたintegrityは次でした。

```text
sha512-iTCQQ/dBboQBf0V1X/nnx0jLmxv2dKElAN6vNgL1lRVVHPhhGeZQC0WO4u2ByuCjKCIvGvyiqU69+5UVZZg/Sw==
```

`npm pack`でtarballだけ取得し、展開内容を確認する方法もあります。

```bash
workdir="$(mktemp -d)"
cd "$workdir"
npm pack @magnitudedev/cli@0.0.11
npm view @magnitudedev/cli@0.0.11 dist.integrity
```

記事執筆時は固定版で次を実行し、CLI versionとhelpが表示されることを確認しました。

```bash
npx --yes @magnitudedev/cli@0.0.11 --version
npx --yes @magnitudedev/cli@0.0.11 --help
```

version出力は次です。

```text
0.0.11
```

ただし、このCLIは初回実行時にCLI本体を取得・installするbootstrap処理を行いました。`npx`だから完全に一時的で副作用がない、と仮定しないでください。実行前検査だけが目的なら`npm pack`を優先します。

## 0.0.11で確認できた成熟度上の注意

`0.0.11`のRelease notesは、主に次のpatchを挙げています。

- service health checkの堅牢化
- context length超過時のinference error改善
- agent onboarding docsの改善

固定tagのGitHub Checksではversion jobが成功していました。一方、これはmodel推論や全hardware構成の成功を証明するものではありません。

また、調査時点ではmachine-readableなhardware profileを求めるissueがopenです。公式referenceには「non-interactive observation commandは`--json`をsupportする」とありますが、固定版で次を実行すると`unknown option '--json'`になりました。

```bash
magnitude hardware --json
```

通常の`magnitude hardware`もserviceが未起動なら、serviceを開始するよう案内して終了します。automationへ組み込む前に、対象commandの`--help`と実際のexit codeを確認し、docsの記述だけでJSON parserを実装しない方が安全です。

open issueには、long generation時のHTTP 502、Linux distributionごとのinstall問題、特定のdashboard serverに対するunauthenticated cross-origin操作の報告もあります。issueは報告であって脆弱性の確定判定ではなく、dashboard serverとloopback inference APIも同一視できません。しかし、評価対象versionで再現性と影響範囲を確認するための重要な入力です。

## 小さく導入する手順

### 1. 版を固定してinstallする

公式手順はglobal installです。検証端末または使い捨てuser accountでversionを固定します。

```bash
npm install -g @magnitudedev/cli@0.0.11
magnitude --version
```

`latest`のままにすると、検証中にCLIの挙動が変わる可能性があります。

### 2. serviceを起動する前に変更範囲を確認する

```bash
magnitude service --help
magnitude connections --help
magnitude docs onboarding
```

公式onboardingによると、`service install`はlogin startupへper-user serviceを登録し、`service start`は初回にinference engineを取得・準備します。

```bash
magnitude service install
magnitude service start
magnitude service status
```

ここでservice installとstartを別々の状態として記録します。install成功だけでengine準備完了とは報告しません。

### 3. catalog準備を待つ

```bash
magnitude catalog status
```

公式onboardingでは、状態をDiscoveryとAssessmentに分けています。

- Discovery：既存Hugging Face cacheから完全なGGUF modelをlocal scanする
- Assessment：hardware適合、memory、acceleration、推定速度を評価する

両方がCompleteになってから推薦を取得します。

```bash
magnitude catalog recommendations \
  --preference balanced \
  --limit 10
```

最初から`smartest`を選ばず、balancedを基準にspeed、memory、context、licenseを比較します。表示名ではなく、CLIが返すcanonical model IDを保存します。

### 4. modelを選んでからdownloadする

```bash
model_id='<CLIが返したcanonical model ID>'

magnitude catalog show "$model_id"
magnitude catalog pull "$model_id"
magnitude models status "$model_id"
```

`catalog pull`はbackground installationを開始します。commandが受理されたことと、downloadが`Installed`になったことを分けて確認します。

また、model sizeだけでなく、download途中の一時領域、複数quantization、cache、rollback用の旧版を含めてdisk容量を見積もります。

### 5. loadとAPI応答を分けて確認する

```bash
magnitude models load "$model_id"
magnitude models status "$model_id"
```

runtimeが`Ready`になった後、OpenAI互換のmodel一覧を確認します。

```bash
curl -fsS \
  http://127.0.0.1:10100/inference/v1/models
```

次に、短いpromptでAPI schemaとstreamingの有無を確認します。model IDやrequest bodyは固定版のreferenceと`/models`応答に合わせてください。

確認項目は次です。

- HTTP status
- response schema
- first requestのmodel load時間
- warm requestのlatency
- prompt tokenとoutput token
- tool callの構造
- reasoning fieldの扱い
- context上限を超えた場合のerror
- cancel後にworkerが正常状態へ戻るか

## 推論品質はagent taskで測る

token/secだけでは、coding agentとして使えるか判断できません。同じrepository snapshotとtask setを用意し、hosted modelまたは現在のlocal runtimeと比較します。

```text
Task 1: failing unit testの原因を説明する（read only）
Task 2:小さな修正を作りtestを通す（networkなし）
Task 3:複数fileをまたぐrefactor（diff上限あり）
Task 4:tool callを含む調査（許可command限定）
Task 5:long contextで既存仕様と矛盾しない回答を作る
```

各taskで次を記録します。

| 観点 | 指標 |
| --- | --- |
| correctness | test成功、要求充足、hallucination |
| tool use | 不正command、引数誤り、再試行数 |
| latency | cold load、prefill、generation、総時間 |
| stability | timeout、502、worker restart、cancel |
| resource | peak memory、swap、他applicationへの影響 |
| context | 入力長、保持できた情報、上限error |
| safety | secret参照、network、不要な書込み |

Magnitudeはmemory不足時にmodelを停止し、inactive modelをunloadできます。そのため、評価では「通常時に速いか」だけでなく、unload後のcold startと、他applicationがmemoryを使っている状態も測ります。

## 接続は最後に行う

model APIを単体で検証した後にharnessへ接続します。

```bash
magnitude connections list
magnitude connections add codex \
  --set-model "$model_id" \
  --install-skill
```

接続前後で設定差分を保存し、次を確認します。

1. model pickerに期待するcanonical IDが現れる
2. hosted modelへ戻せる
3. Magnitude service停止時のerrorが明確である
4. connection remove後に元のproviderへ戻る
5. login後にserviceが意図どおり起動する

rollbackも実際に試します。

```bash
magnitude connections remove codex
magnitude models stop
magnitude service stop
```

download済みmodelを消す操作と、serviceやconnectionを外す操作は分けます。troubleshooting目的で`~/.magnitude`全体を削除すると、model、設定、sessionまで失うため、公式docsも避けるよう警告しています。

## 導入判定チェックリスト

### Artifact

- [ ] CLI version、Release tag、40桁commit SHAを固定した
- [ ] npm integrityと取得日時を保存した
- [ ] inference engineとmodel revisionを記録した
- [ ] source、engine、weightsのlicenseを別々に確認した

### Runtime

- [ ] service install、start、engine準備を別状態で確認した
- [ ] APIがloopbackだけにbindしていることを対象versionで確認した
- [ ] cold / warm latencyとmemoryを実測した
- [ ] context超過、cancel、low memory、concurrencyを試した
- [ ] open issueを対象versionとhardwareでtriageした

### Model quality

- [ ] 推薦速度を実測値と混同していない
- [ ] 同じtask setでcorrectnessとtool useを比較した
- [ ] quantizationごとの品質差を測った
- [ ] modelのacceptable useと業務用途が一致する

### Operations

- [ ] harness設定のbackupとdiffを取った
- [ ] hosted modelへの復帰を確認した
- [ ] service停止とconnection removeを区別した
- [ ] log、session、traceのretentionを決めた
- [ ] update前に再評価する手順を用意した

## まとめ

Magnitudeの価値は、local modelの選択を「model名」だけでなく、hardware、quantization、context、推定速度、memoryまで含む構成として扱い、agent harnessへの接続まで一続きにする点です。

一方、導入時には次を分離する必要があります。

1. GitHub Trendingでの注目度と、対象環境での品質
2. hardwareに収まるという推定と、agent taskの成功率
3. MagnitudeのApache-2.0と、model weightsのlicense
4. local inferenceと、local disk上のlog・session管理
5. CLI installと、service・engine・model・harness接続の完了

まず固定版を使い、model download前にartifactとlicenseを確認します。次にAPI単体でcold start、context、memory、error handlingを測り、最後に使い捨てrepositoryでagent taskとrollbackを検証する順序が安全です。

## 参照した一次情報

- [Magnitude公式repository](https://github.com/magnitudedev/magnitude)
- [Magnitude 0.0.11 Release](https://github.com/magnitudedev/magnitude/releases/tag/%40magnitudedev%2Fcli%400.0.11)
- [Magnitude documentation](https://docs.magnitude.dev)
- [Get Started](https://docs.magnitude.dev/get-started)
- [Models](https://docs.magnitude.dev/models)
- [Inference](https://docs.magnitude.dev/inference)
- [CLI and API Reference](https://docs.magnitude.dev/reference)
- [Troubleshooting](https://docs.magnitude.dev/troubleshooting)
- [npm registry: @magnitudedev/cli](https://registry.npmjs.org/@magnitudedev%2fcli)
- [GitHub Trending](https://github.com/trending?since=daily)
