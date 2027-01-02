---
title: "Apify Zillow代替API比較：820件上限と16回実測（2026年）"
emoji: "📊"
type: "tech"
topics: ["webscraping", "api", "ai", "datascience"]
published: true
---

:::message
この記事は [EveryInfra ブログ](https://everyinfra.com/ja/blog/apify-zillow-scraper-alternative) からの転載です（原文が正本です）。
:::

Apify の Zillow スクレイパー代替を検討するエンジニアリングチームが検証すべき制約は2つあります。各プラン階層における1,000件あたりの実質イベントコストと、Zillow の検索画面における820件の上限（ビューポート上限）の突破方法です。私たちはEveryInfra ゲートウェイを開発・運用しており、料金ページで固定 USD 料金を公開しています。2026年12月18日 UTC+8に、Apify Store の6つの Zillow Actor の料金プランに加え、Bridge Interactive の規約および Python ライブラリを調査しました。

2026年12月18日の `14:01` 〜 `14:21` UTC+8 にかけて、EveryInfra に対して本番環境で16回の Zillow リクエストを実行しました。検索および ZIP リスト取得の呼び出しは20件/ページあたり `$0.001389`（1,000物件あたり `$0.0695`）、個別物件の詳細取得は1件あたり `$0.001389` です。最低チャージ額は `$10` USD からで、月額サブスクリプションによる残高リセットはありません。Apify の数値は2026年12月18日時点で公開されている Store メタデータに基づくものであり、有料の Actor 実行は行っていません。予算を割り当てる前に、必ず各ベンダーの公式サイトで最新料金を確認してください。

1. `zillow/search`、`zillow/zip_search`、`zillow/property_detail`、`zillow/agents` に対する計12回の正常な HTTP 200 リクエストの合計コストは `$0.016668` でした。
1. 実測のフィールド検証では、オースティン、シアトル、マイアミ、サウスカロライナ州グリーンビル、テキサス州、フロリダ州を対象に返却された164行のデータを確認しました。
1. 意図的なエラーテスト4回（`14:01`、`14:02`、`14:10`、`14:18` UTC+8）では、Bearer トークンの欠落と `zipcode` パラメータの誤指定を `$0` で検証しました。
1. Store API の監査により、`FREE`、`BRONZE`、`SILVER`、`GOLD` の各レートと、過去30日間のオープンソースのリリース日時を確認しました。

> **要点**
>
> - **Store の表示価格は実際の Free・Starter 料金を覆い隠しています**: 2026年12月18日時点の Apify Actor メタデータを確認すると、`$1.30/1K` の単価には Gold（`$999/mo`）が必須です。Free および Starter（`$19/mo` の Bronze）では、`maxcopell/zillow-scraper` で `$2.30/1K` と `$2.00/1K`、`zillow-detail-scraper` では `$3.60/1K` と `$3.00/1K` が課金されます。
> - **リスト取得は、物件発見と詳細評価を意図的に分離しています**: `zillow/search` は60行すべてで `zpid`、`url`、`address` を `100%` 返却しましたが、Zestimate は含みません。`zillow/zip_search` はインラインの Zestimate を `45.0%`（`27/60`）含んでおり、有望な候補だけを `$0.001389` の `zillow/property_detail` に選択的にルーティングできます。
> - **ZIP 分割により Zillow の820件上限をスマートに回避できます**: Zillow の Web 検索ページは、地図のビューポートあたり約820件で結果が打ち切られます。`zillow/zip_search` で5桁の ZIP コードをループ処理すれば、壊れやすい `searchQueryState` の地図範囲 URL を避けつつ、`$0.0695/1K` の単価でデータを取得できます。
> - **月間10万件の検索＋1万件の詳細＋1万件のエージェント取得でコストを1/5.0〜1/10.7に削減**: EveryInfra の REST API を直接利用する場合、月額合計は **`$21.53`** でサブスクリプションの縛りもありません。同等の Apify の組み合わせでは、`$107.00`（Gold の下限）から `$199/mo` の Scale プラン、さらには Bronze 試算の `$230.00` までコストがかかります。
> - **Bridge Interactive や Apify Store を使い続ける明確な理由**: 貴社が不動産仲介の IDX 承認を取得している場合は[Bridge Interactive](https://bridgedataoutput.com/)を利用すべきです。地図上に手描きしたポリゴン範囲によるフィルタリングが必要な場合は、Apify Store のテンプレートを残すのが適切です。

![テキストなしのアイソメトリック・アーキテクチャ図：複雑な searchQueryState URL、820件の上限、失効する月額プランという3本のグレーの入力トラックが、赤い検証シールドゲートを通過してティール色の EveryInfra ゲートウェイブロックに入り、クリーンな REST 検索、ZIP 検索、物件詳細、エージェント情報のペイロードとして出力される様子を示しています。](https://everyinfra.com/articles/apify-zillow-scraper-alternative/fig-01-iso-zillow-pipeline.light.svg)

## Apify の Zillow Actor 料金プランとプラットフォーム制限は月額コストにどう影響するのか？

[Apify Zillow Scraper](https://apify.com/maxcopell/zillow-scraper) の予算を評価するには、Store に表示されている見出しのバッジだけでなく、プラン階層ごとのイベント料金表まで確認する必要があります。2026年12月18日に `apify.com` の Store スキーマと公開 Actor メタデータを調査したところ、稼働中の6つのツールが `PAY_PER_EVENT` 課金へ移行していました。Store のバッジには、`$999/mo` のエンタープライズ契約者向けの最安 `GOLD` 階層の価格が強調表示されます。一方で、`FREE`（`$5/mo`）や `BRONZE`（`$19/mo` の Starter）アカウントの開発チームは、1,000件あたりほぼ2倍の料金を支払うことになります。[Apify の料金ページ](https://apify.com/pricing)によると、未使用の月額サブスクリプション枠は各請求サイクル日に失効します。

6つの公開 Zillow Actor を並べて比較すると、プラン階層間および複数イベント発生時の大きな料金差が浮き彫りになります。2026年12月11日に更新され、`8,922` ユーザー・`796,884` 回の実行実績を持つ `maxcopell/zillow-scraper` には、`from $1.30 / 1,000 results` と表記されています。しかし実際の `PAY_PER_EVENT` 体系では、Free で `$2.30/1K`、Bronze で `$2.00/1K`、Silver（`$199/mo` の Scale）で `$1.70/1K`、Gold で `$1.30/1K` が課金されます。同様に、[Zillow Detail Scraper](https://apify.com/maxcopell/zillow-detail-scraper)（`10,989` ユーザー、`6.65M` 回実行、2026年12月11日ビルド）も、Gold の `$1.70/1K` から Bronze の `$3.00/1K`、Free の `$3.60/1K` へと単価が跳ね上がります。

メモリの起動課金やネストされたエージェント情報の取得を組み合わせると、追加の Actor イベント料金によって請求総額がさらに膨らみます。[datasmithlab property scraper](https://apify.com/datasmithlab/zillow-property-scraper) では、物件一覧が Gold で `$0.90/1K`、Free で `$1.50/1K` であるのに加え、実行開始ごとに 1GB あたり `$0.001`（`apify-actor-start`）が加算されます。一方、[memo23 cheerio scraper](https://apify.com/memo23/zillow-cheerio-scraper) は2026年11月28日にイベント課金を導入し、2026年12月15日に最新ビルドを公開しました。基本のリスト取得が Free/Bronze で `$1.90/1K`（Gold で `$1.52/1K`）かかり、さらに `property-details` や `agent-details` イベントごとに `$1.70/1K` が課金されます。[afanasenko agent scraper](https://apify.com/afanasenko/zillow-property-agent-data-scraper) のような特化型のエンリッチメントツールでは、補完対象1,000物件あたり Gold で `$50.00/1K`、Free で `$80.00/1K` の料金が発生します。

| Apify / Zillow 選択肢（2026年12月18日時点） | 利用実績と最新ビルド | Store 表示価格（Gold） | 実際の Free / Starter（Bronze）料金 | 技術面・課金面の主なトレードオフ |
| --- | --- | --- | --- | --- |
| **EveryInfra `/v1/social` (Zillow)** | 統合 REST + ホスト型 MCP | 一律 **`$0.001389/call`** | 一律 **`$0.0695/1K`**（一覧・エージェント）、`$1.3889/1K`（詳細） | 有効期限なしの `$10` 残高、シンプルな JSON パラメータ、`422` エラーは `$0` |
| [`maxcopell/zillow-scraper`](https://apify.com/maxcopell/zillow-scraper) | 8,922 ユーザー / 796K 実行（12月11日） | `$1.30 / 1,000` 件 | Free **`$2.30/1K`** · Bronze **`$2.00/1K`** | 長大な `searchQueryState` URL が必要、820件のビューポート上限 |
| [`maxcopell/zillow-detail-scraper`](https://apify.com/maxcopell/zillow-detail-scraper) | 10,989 ユーザー / 6.65M 実行（12月11日） | `$1.70 / 1,000` 件 | Free **`$3.60/1K`** · Bronze **`$3.00/1K`** | 通常は URL 検索の後に第2の非同期キューとして連結 |
| [`datasmithlab/zillow-property-scraper`](https://apify.com/datasmithlab/zillow-property-scraper) | 2 ユーザー / 80 実行 | `$0.90 / 1,000` 件 | Free `$1.50/1K` · Bronze `$1.35/1K` | タスク起動ごとに `$0.001/GB` の `apify-actor-start` 料金を加算 |
| [`igolaizola/zillow-scraper`](https://apify.com/igolaizola/zillow-scraper) | 45 ユーザー / 2.7K 実行（11月27日） | `$0.90 / 1,000` 件 | 検索 `$0.90/1K` + `fetchDetails` `$1.70–$2.00/1K` | 完全な詳細取得を有効化すると総支出がそのまま3倍に増加 |
| [`memo23/zillow-cheerio-scraper`](https://apify.com/memo23/zillow-cheerio-scraper) | 395 ユーザー / 20.4K 実行（12月15日） | `$1.52 / 1,000` 件 | Free/Bronze **`$1.90/1K`** + イベント `$1.70/1K` | 2026年11月28日施行のイベント課金、多層サブイベント構造 |
| [`afanasenko` 詳細・エージェント Actor](https://apify.com/afanasenko/zillow-property-agent-data-scraper) | 847 ユーザー / 9.3K 実行 | **`$50.00 / 1,000`** 件 | Free **`$80.00/1K`** · Bronze **`$70.00/1K`** | 全物件履歴 + Zestimate + エージェント情報を一括取得 |

階層別の単価体系に加えて、`PAY_PER_EVENT` 課金では [`ChargeResult`](https://docs.apify.com/sdk/python/reference/class/ChargeResult) ガイドに記載されている実行メモリの変動も考慮する必要があります。`4096 MB` の RAM クォータでタスクを起動すると、多数のマイクロ実行全体で actor-start 料金が4倍に膨らみます。また、企業の契約プラン（クレジットカード決済階層）を Bronze から Free へ下げただけでも、同じ Actor 入力に対して単価が一夜にして跳ね上がります。一方、レスポンス単位の一律課金であればメモリ計算の当て推量が不要になり、プロトタイピング時の予算感覚を本番コストと一致させることができます。

Apify の課金モデルでは複数のイベントが組み合わさるため、複数のスクレイパーを並列稼働させるチームにとって監視が複雑になります。各 Actor の実行では、バックグラウンドのコンピュート料金を差し引きながら [`ChargeResult`](https://docs.apify.com/sdk/python/reference/class/ChargeResult) コールバック内で個別の課金上限を追跡します。市場アナリストが週の途中で入力パラメータを変更し、売買物件に加えて賃貸の推定家賃も取得しようとすると、実行ごとのイベント予算が想定外に変動してしまいます。統合された REST エンドポイントなら、どのようなクエリ条件の変更があっても、返却ページあたり `$0.001389` の単価を一定に保てます。

毎月の利用枠の失効も、季節変動のある住宅市場分析チームにとって実質的な年間ソフトウェア支出を歪める要因になります。多くの不動産テック（PropTech）のデータパイプラインは、第1週に大規模なバックフィルを実行し、残りの週はアイドル状態になります。月額サブスクリプション型では、次の調査四半期が始まる前に未使用クレジットがゼロにリセットされてしまいます。有効期限のないアカウントウォレットであれば、強制的な契約更新なしに、閑散期をまたいで未使用のプロトタイピング資金を保持できます。

この「使われない残高」は、春と秋の物件流通の波を追跡する地域特化型の投資チームにとって特に重要です。たとえば4月と10月に集中的な市場スキャンを行う不動産ファンドでは、冬季にクレジットが休眠状態になります。サブスクリプション型アカウントでは30日ごとに前払いの利用枠がリセットされるため、需要に波があるチームほど不利になります。有効期限のないドル建て残高なら、4月に余ったデポジットをペナルティなしでそのまま秋の調査キャンペーンへ繰り越せます。

2つ目の構造的な障壁は、壊れやすい `searchQueryState` URL の組み立てと Zillow の820件上限です。Store の標準テンプレートでは、`mapBounds`、`mapZoom`、`filterState`、ページネーションキーを含む JSON オブジェクトを [`urllib.parse`](https://docs.python.org/3/library/urllib.parse.html) でエンコードする必要があります。長い座標ボックス内のわずかなクォート記述ミスだけでも、エラーを出さずに失敗したり、古いエリアのデータを取得したりします。さらに、Zillow は通常の Web ページネーションを約41件×20ページに制限しており、検索結果は `820` 件前後で切り捨てられます。2026年11月30日付の [`maxcopell/zillow-scraper/issues`](https://apify.com/maxcopell/zillow-scraper/issues) の議論でも、人口密集都市圏におけるこの820件の切り捨て境界が依然として課題として挙げられています。

座標ボックスの分割は、地図上のクラスタリングや不規則な市境によって予期せぬ歪みを引き起こします。都市圏レベルのズーム倍率では、Zillow は密集したコンドミニアムを地図クラスターにまとめ、座標が少しずれるだけで表示順位が入れ替わります。マイアミビーチのように入り組んだ海岸線に対して四分木（Quadtree）による座標再帰分割を行うと、海上の空白エリアや重複する郡境を何度もスキャンすることになります。都市圏を `5` 桁の USPS ZIP コードで分割しておけば、毎週の定期実行でも地理的シャードを決定論的に保てます。シアトルの `98101` やオースティンの `78701` といった高密度な都市中心部でも、20行単位の整った JSON 配列を安定して取得できます。

同期 HTTP のタイムアウト規約により、クライアント側にはさらに第3のステートマシン実装が必要になります。[Apify API v2 ドキュメント](https://docs.apify.com/api/v2)および [`act-run-sync-get-dataset-items` リファレンス](https://docs.apify.com/api/v2/act-run-sync-get-dataset-items-post)によると、同期エンドポイントには厳格な `300` 秒の上限が設けられています。5分を超える大規模な複数ページのスクレイピングは、`/runs/{id}` のポーリングと `/datasets/{id}/items` からのデータ取得へ書き換えない限り切断されます。本番パイプラインでは、軽量な `httpx` リクエストの代わりに重量級の[Apify Python クライアント](https://docs.apify.com/sdk/python/docs/overview)や[Playwright ランタイム](https://docs.apify.com/sdk/python/docs/guides/playwright)のラッパーを組み込まなければなりません。EveryInfra は2026年11月30日の一律料金への改定以降、`{ "keyword": "Austin, TX" }` や `{ "zip": "78701" }` を1ページあたり `$0.001389` で同期処理します。

![各ツールにおける Zillow データ1,000件あたりの USD コストを比較した横棒グラフ：EveryInfra の search、zip_search、agents が最安の $0.0695 に位置し、続いて datasmithlab Gold と igolaizola が $0.90、maxcopell search Gold が $1.30、EveryInfra property_detail が $1.3889、maxcopell detail Gold が $1.70、maxcopell Bronze 料金が $2.00 と $3.00 となっています。](https://everyinfra.com/articles/apify-zillow-scraper-alternative/fig-03-zillow-per1k-cost-bar.en.light.svg)

*2026年12月18日時点で検証した、Apify Actor の各プラン階層と EveryInfra エンドポイントにおける Zillow データ1,000件あたりの USD 単価。*

## Bridge Interactive の公式 API とオープンソースの Zillow スクレイパーはどこで限界を迎えるのか？

サードパーティ製ゲートウェイを導入する前に、エンジニアリングリーダーは公式のライセンス取得ルートと自作のオープンソースライブラリも評価しておくべきです。[Zillow Group Developers](https://www.zillowgroup.com/developers/)とその子会社である[Bridge Interactive](https://bridgedataoutput.com/)は、[Zillow Group Data](https://bridgedataoutput.com/zgdata)や公的記録（Public Records）などの認可データセットを運用しています。北米の不動産仲介ソフトウェアでは、[RESO Web API](https://www.reso.org/reso-web-api/)、[RESO 認証基準](https://www.reso.org/certification/)、および [Data Dictionary 2.0](https://dd.reso.org/DD2.0/)（[トランスポート仕様リファレンス](https://github.com/RESOStandards/transport)）によって物件データの交換形式が標準化されています。長期的な一般向けポータルを構築する認可済みの不動産仲介事業者は、Bridge Interactive 経由でオンボーディングすることで、卓越したスキーマ安定性と MLS への直接的なコンプライアンス準拠を得られます。

しかし、独立系スタートアップや AI エージェント開発者は、公式チャネルの導入にあたって高いハードルに直面します。[Zillow Group 開発者規約](https://www.zillowgroup.com/developers/terms/)、[Bridge の Zillow 規約](https://bridgedataoutput.com/zillowterms)、および[Bridge プラットフォームサポート](https://bridgedataoutput.com/docs/platform/Introduction/Support)によると、物件データや Zestimate フィードへのアクセスは承認されたユースケースに限定されています。利用申請にはセルフサービス型の即時課金ではなく、正式な事業審査とライセンス審査が必要です。さらに商用契約では、認可された IDX 表示枠外でのキャッシュ、再配布、派生モデルの学習も厳格に制限されています。ライセンスを持たない不動産テックチームが公開物件を調査したい場合、通常はその日の午後にすぐ本番キーを発行してもらうことはできません。

それでも、REST スクレイパーから始める段階で内部スキーマを RESO の命名規則に合わせておけば、将来のリファクタリングコストを抑えられます。RESO Data Dictionary 2.0 では、`LivingArea`、`BedroomsTotal`、`PostalCode` のようにキャメルケースのプロパティ名が標準化されています。`area_sqft`、`beds`、`baths`、`postal_code` のように正規化された REST JSON フィールドは、薄いディクショナリアダプターを介してきれいにマッピングできます。将来的に商用の[Bridge Interactive](https://bridgedataoutput.com/) MLS フィードへアップグレードする場合でも、そのマッピングファイル1つを差し替えるだけで済みます。

データ取り込み用スキーマと分析ダッシュボードを明確に分離しておけば、複数年にわたるデータセットの監査コンプライアンス対応も容易になります。アナリストは、Zillow の公開物件データから収集した過去の掲載トレンドと補助的な Realtor レコードをよく比較します。データソースのタイムスタンプ列とあわせて一貫した整数型の主キーを維持することで、四半期ごとのスナップショット間でも行データの来歴を保持できます。スキーマを正規化しておけば、公開フィードとライセンス済みフィードのどちらを使っても、平方フィートあたりの物件価格の計算結果が常に一致します。

また、すべてのストレージテーブルで日付を明示的な ISO 形式に正規化することで、地域別の住宅価格指数の精度も向上します。API 台帳の生コストとあわせて UTC の取得タイムスタンプを保存しておけば、ZIP クラスター単位での正確な単価バックテストが可能になります。アナリストは、物件詳細のエンリッチメント頻度が高いせいで1件のクリーンな評価あたりにコストがかさむ都市圏を即座に特定できます。生のスクレイプログとプレゼンテーション用テーブルを分離しておけば、ベンダーを切り替える際にもクリーンな過去のベースラインを維持できます。

| アプローチ（2026年12月18日確認） | 対象チームと利用条件 | 実質コストとインフラ要件 | 運用上の主な制約 |
| --- | --- | --- | --- |
| **EveryInfra `/v1/social` (Zillow)** | 公開データ調査、不動産テック分析、AI エージェント | 検索・エージェント `$0.0695/1K`、詳細 `$1.3889/1K`（最低 `$10`） | 公開データの読み取り専用。非公開 MLS キーの代替にはならない |
| **Bridge Interactive / RESO Web API** | 認可済み不動産仲介業者、MLS 加盟事業者、認定パートナー | 個別契約に基づく公式の商用ライセンス料金 | 手動の事業審査が必須。キャッシュおよび AI 学習を制限 |
| **セルフホスト型ヘッドレスブラウザ + レジデンシャル IP** | プロキシローテータやステルスイメージを運用できる開発チーム | ライセンス `$0` + 大量のレジデンシャル帯域（GB）と Chromium 用 RAM | [JA3/JA4 TLS](https://developers.cloudflare.com/bots/additional-configurations/ja3-ja4-fingerprint/) や [HUMAN Security](https://docs.humansecurity.com/applications/customize-challenge-page) により即座にブロック |
| **オープンソースの Python パッケージ** | 補助的な Realtor フィードを照会する調査スクリプト | `$0`（MIT / オープンソースライセンス） | [`HomeHarvest`](https://github.com/ZacharyHampton/HomeHarvest) は Realtor 向け。古い Zillow 系ライブラリは頻繁に破損 |

自作のオープンソースパイプラインは、ボット対策の保守コストという観点では正反対の極端に位置します。2026年12月18日時点で最新のオープンソース不動産ライブラリと Python HTTP ライブラリを調査しました。[HomeHarvest](https://github.com/ZacharyHampton/HomeHarvest)は2026年11月24日に PyPI で [`2.1.0`](https://pypi.org/project/homeharvest/) を公開しており、EveryInfra Realtor APIと併用した補助的な Realtor データの確認に有効です。一方、[ZeroPointRepo/zillow-api](https://github.com/ZeroPointRepo/zillow-api)や[ChrisMuir/Zillow](https://github.com/ChrisMuir/Zillow)のような古い Zillow 専用パッケージは、レガシーな XML や壊れやすいマークアップ用エンドポイントに依存しています。

モダンな Python クライアントライブラリは TLS 偽装機能のアップデートが迅速ですが、データセンター IP だけではエンタープライズ WAF のチャレンジを突破できません。[`curl-cffi`](https://pypi.org/project/curl-cffi/) は2026年12月9日に `0.17.1` を、[Playwright Python](https://playwright.dev/python/docs/intro)は2026年12月10日に `1.66.0` をリリースしています。開発チームはこれらのクライアントを[Crawl4AI](https://docs.crawl4ai.com/)、[HTTPX async](https://www.python-httpx.org/async/)、[Requests sessions](https://requests.readthedocs.io/en/latest/user/advanced/)と組み合わせて運用しています。しかし、2026年12月16日に実施した30サイト・348回の実測プローブによる直接接続とプロキシ接続のベンチマークでは、不動産ポータルサイトはデータセンターの出口 IP に対して Cloudflare の[JA3/JA4 チェック](https://developers.cloudflare.com/bots/additional-configurations/ja3-ja4-fingerprint/)や[HUMAN Security のチャレンジページ](https://docs.humansecurity.com/applications/customize-challenge-page)によって即座に HTTP 403 チャレンジを返しました。

セルフホスト型のブラウザクラスターには、ソフトウェア比較では見落とされがちな重いコンピュート負荷が伴います。インタラクティブな物件マップ上でヘッドレス Chromium インスタンスを起動すると、通常1ワーカーあたり `400–800 MB` の RAM を消費します。さらにページを読み込むたびに地図タイルや住宅写真のダウンロードで帯域も消費します。対象サイトがクライアント側のチャレンジトークンを更新するたびに、エンジニアは毎週のようにステルス用タイミングスクリプトを修正しなければなりません。公開データの読み取りクエリを1回 `$0.001389` の一律料金の REST 呼び出しへ移行すれば、コンテナメモリとエンジニアの開発工数を大幅に解放できます。

![入力コントラクト比較カード：左パネルには Apify のエンコード済み searchQueryState mapBounds URL、820件上限、非同期キューポーリング、失効するプランが示され、右側のティール色パネルには EveryInfra のクリーンな都市・ZIP 指定 JSON キー、課金前 422 ブロック、1K 検索あたり $0.0695 の料金が記載されています。](https://everyinfra.com/articles/apify-zillow-scraper-alternative/img-03-searchquerystate-vs-clean-json.webp)

*2026年12月18日に検証した、URL エンコード型の Actor キューとクリーンな同期型 REST クエリの構造的な違い。*

## 2026年12月18日に実施した EveryInfra Zillow API 16回の実測テストで何が明らかになったか？

2026年12月18日の `14:01:37` 〜 `14:21:03` UTC+8 にかけて、EveryInfra の Zillow エンドポイントを対象に時間計測付きの4つのバッチを実行しました。テストスイートは課金対象となった12回の HTTP 200 リクエストと意図的な4回のエラープローブで構成され、合計コストは `$0.016668` USD でした。レスポンスでは、オースティン、シアトル、マイアミ、サウスカロライナ州グリーンビル、テキサス州、フロリダ州を網羅する164行の構造化データが得られました。すべての呼び出しでエンドツーエンドのレイテンシを計測し、全 JSON キーの非空フィールド率を監査しました。

| Zillow アクションとテストバッチ | 成功 / 総回数 | 実行時刻（2026年12月18日 UTC+8） | 実測フィールド充足率 | レイテンシ（最小 / 平均 / 最大） | 単価（USD） |
| --- | --- | --- | --- | --- | --- |
| `zillow/search`（オースティン / シアトル / マイアミ） | 3 / 3 | `14:01:37`, `14:10:22`, `14:16:11` | 60件：`zpid`/`url`/`address` `100%`、`baths`/`sqft` `98.3%`、`beds` `96.7%` | `8.96s / 12.36s / 15.14s` | `$0.001389` / ページ |
| `zillow/zip_search`（78701 / 98101 / 33139） | 3 / 3 | `14:04:07`, `14:10:51`, `14:16:40` | 60件：`beds`/`sqft`/`3d`/`video` `100%`、インライン `zestimate` `45.0%`（`27/60`） | `14.38s / 24.01s / 29.00s` | `$0.001389` / ページ |
| `zillow/property_detail`（SC / TX / WA） | 4 / 4 | `14:01:53`, `14:16:49`, `14:20:46`, `14:21:03` | SC `$406,200`・WA `$785,700`（Zestimate）、TX `tax_assessed_value` `$647,558` | `9.17s / 14.30s / 16.49s` | `$0.001389` / 件 |
| `zillow/agents`（TX / FL ブローカー） | 2 / 2 | `14:04:16`, `14:16:55` | 40件：`name`、`phone`、`business_name`、`rating`、`review_count` `100%` | `6.01s / 7.41s / 8.81s` | `$0.001389` / ページ |
| `401`・`422` 異常系テスト | 4 / 4 | `14:01:38`, `14:02:27`, `14:10:52`, `14:18:01` | 構造化エラー（`missing_param`、`missing_key`）+ 有効な `example` ボディ | `0.11s / 0.40s / 1.09s` | **`$0.000000`** |

4つのエンドポイント間におけるフィールド単位のスキーマの違いを踏まえて、本番データベースで物件発見と詳細補完をどのように連結すべきかが決まります。以下は、実測164件のレコードから確認した正確な JSON スキーママップです。

| Zillow エンドポイント | `100%` 返却保証フィールド | 部分的・条件付きフィールド | 平均レイテンシ | パイプライン上の推奨ロール |
| --- | --- | --- | --- | --- |
| `zillow/search` | `zpid`, `url`, `address`, `platform` | `baths`・`area_sqft` `98.3%`（`59/60`）、`beds` `96.7%`（`58/60`）、`zestimate` なし | `12.36s` | 都市圏の高速スイープ、正規 URL 収集、主キー同期 |
| `zillow/zip_search` | `zpid`, `beds`, `baths`, `area_sqft`, `is_zillow_owned`, `has_3d_model`, `has_video` | インライン `zestimate` `45.0%`（`78701` `3/20`、`98101` `17/20`、`33139` `7/20`）、URL は `/homedetails/{zpid}_zpid/` で組み立て | `24.01s` | 5桁 ZIP グリッドによる820件上限の回避 |
| `zillow/property_detail` | `id`, `home_type`, `bedrooms`, `bathrooms`, `area_sqft`, `year_built` | 開示義務州では `zestimate` + `rent_zestimate`（テスト対象 `2/3`）、非開示州では `tax_assessed_value` を返却 | `14.30s` | ステージ2での選択的な評価額・想定家賃利回り・敷地面積の補完 |
| `zillow/agents` | `id`, `url`, `name`, `business_name`, `address`, `phone`, `rating`, `review_count`, `is_top_agent` | テキサス・フロリダ州の全40名のエージェントで `100%` 非空 | `7.41s` | ブローカーへの直接アプローチおよびトップエージェントのリードスコアリング |

生のフィールド数を精査する中で、実務上重要な3つの知見が直接見えてきました。第1に、`zillow/zip_search` はオースティン `78701`、シアトル `98101`、マイアミビーチ `33139` といった都市中心部において、豊富な物件真偽値フラグ（`has_3d_model`、`is_zillow_owned`）を返却します。なお、`zip_search` の配列要素内には明示的な `url` キーが含まれません。パイプライン側では、決定論的なテンプレート `https://www.zillow.com/homedetails/{zpid}_zpid/` を用いることで、有効な詳細ページ URL を問題なく構築できます。インラインの `zestimate` はオースティン `78701` の `3/20` 件に対してシアトル `98101` では `17/20` 件に含まれており、都市ごとのばらつきが確認されました。

第2に、州ごとの不動産売買価格の開示規制が `zillow/property_detail` の出力に直接反映されます。サウスカロライナ州グリーンビルの `11026045` を取得したところ、`zestimate: 406200`、`rent_zestimate: 2164`、`lot_size: 0.37 Acres`、掲載日数 `4103` 日が返却されました。シアトルの `48995347`（`14:21:03` UTC+8 テスト）では、`zestimate: 785700`、`rent_zestimate: 3731`、`tax_assessed_value: 716000` が返却されました。一方、テキサス州では登記簿上の売買価格の義務的開示が制限されています。`14:20:46` UTC+8 にオースティンの物件 `305429065` を呼び出した際には、`zestimate` は省略され、ベッド数・バスルーム数・延床面積・築年とともに **`tax_assessed_value: 647558`** が格納されました。下流のデータモデルでは、非開示州のレコードを除外するのではなく、常に `zestimate or tax_assessed_value` としてフォールバック参照する設計にすべきです。

第3に、課金前のバリデーションにより、移行時のパラメータミスをウォレット消費ゼロで検知できました。`14:01:38` UTC+8 に `zip` ではなく旧来の `zipcode` を送信したところ、`1.09s` で [HTTP 422](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/422) が返されました。JSON レスポンスには `"Nothing was charged."` のメッセージとともに、そのままコピーして実行できる `example` リクエストブロックが記載されていました。`14:02:27` UTC+8 に Bearer トークンを省略して送信したリクエストも、課金ゼロのまま `0.11s` で [HTTP 401](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/401) となりました。一方、`zillow/agents` はテキサス州・フロリダ州のエージェント40名のデータを、`100%` の電話番号・レビュー付きで `6.01s–8.81s` で返却しました。

これら40名のエージェントプロファイルを直接監査した結果、仲介業者へのアウトリーチパイプラインに即座に活用できる品質であることが分かりました。テキサス（TX）およびフロリダ（FL）のすべてのレコードに、空でない `phone`、`business_name`、`address`、`city`、`state`、`postal_code` が含まれていました。さらに、二次的なプロファイル取得リクエストを追加することなく、数値型の `rating`、正確な `review_count`、明示的な `is_top_agent` フラグも返却されます。B2B の営業リスト作成チームは、`$50–$80/1K` のエンリッチメント料金を支払う代わりに、`$0.0695/1K` の単価で `review_count >= 10` の条件を直接フィルタリングできます。

PostgreSQL のデータウェアハウステーブルは、定期バッチのスナップショットを取り込む前に、実測の NULL 許容率を正確に反映した設計にしておくべきです。整数型の `zpid` は、`zillow/search` と `zip_search` の全120レコードにおいて `100%` の一意性と非 NULL カバレッジを維持していました。パイプラインでは、`INSERT ... ON CONFLICT (zpid) DO UPDATE` パターンを用いて `zpid` を主キーとして素直にマッピングするのが適切です。`beds`（`96.7%`）、`baths`（`98.3%`）、インライン `zestimate`（`45.0%`）は、`valuation_source` や `tax_assessed_value` とあわせて NULL 許容カラムに格納します。後続のステージ2における `property_detail` の実行では、重複する物件行を作成することなく、既存のキーに対してべき等に評価額を上書き更新できます。

![2ペインのターミナルスクリーンショット：左パネルにはテキサス州オースティンを対象とした HTTP 200 の zillow/search レスポンス（20件および $0.001389 の課金オブジェクト）が表示され、右パネルには mapBounds のエンコードなしで 78701 の構造化物件データ20件を返す zillow/zip_search が表示されています。](https://everyinfra.com/articles/apify-zillow-scraper-alternative/img-01-zillow-search-and-zip-response.webp)

*2026年12月18日 14:01 および 14:04 UTC+8 に取得した zillow/search と zillow/zip_search のライブ JSON レスポンス画面（残高表示はマスク済み）。* EveryInfra ライブ Zillow レスポンスのスクリーンショット

![左右分割のレスポンス比較スクリーンショット：左パネルには $0.001389 で取得した zillow/property_detail 11026045 の評価額 $406,200 と rent_zestimate $2,164 が表示され、右パネルには課金前に zipcode をブロックしてコピー可能な example ペイロードを返す HTTP 422 エラーが表示されています。](https://everyinfra.com/articles/apify-zillow-scraper-alternative/img-02-zillow-detail-and-422-response.webp)

*2026年12月18日に取得した個別物件の評価額詳細レスポンスと課金ゼロの HTTP 422 パラメータ検証の比較（残高表示はマスク済み）。* EveryInfra ライブ Zillow レスポンスのスクリーンショット

![2026年12月18日 UTC+8 のテストで計測したクライアント実行時間の最小値と最大値を比較するペア横棒グラフ：401/422 ゲートが 0.11s〜1.09s、zillow/agents が 6.01s〜8.81s、zillow/search が 8.96s〜15.14s、property_detail が 9.17s〜16.49s、zip_search が 14.38s〜29.00s となっています。](https://everyinfra.com/articles/apify-zillow-scraper-alternative/fig-05-zillow-3round-latency.en.light.svg)

*4つの Zillow ライブアクションと異常系テストにおけるクライアントレイテンシ実測範囲（2026年12月18日 14:01–14:21 UTC+8）。*

![Zillow 実測164行におけるフィールド充足率を示す横棒グラフ：agents の phone と rating が 100%、search の zpid と address が 100%、beds が最低の 96.7%、zip_search の物件フラグが 100%、property_detail の zestimate が 66.7%、zip_search のインライン zestimate が 45.0% となっています。](https://everyinfra.com/articles/apify-zillow-scraper-alternative/fig-06-zillow-field-coverage.en.light.svg)

*2026年12月18日に返却された164件の JSON 行から直接監査したフィールド充足率。*

## 10万件の検索＋1万件の詳細＋1万件のエージェント取得パイプラインを30日間回すといくらかかるのか？

Zillow関連ツール間のコスト差は、実運用レベルのPropTech（不動産テック）ワークロードになると急激に広がります。ここでは、30日ごとに**10万件の一覧データ、1万件の絞り込み済み物件詳細、および1万件の仲介エージェントプロフィール**を更新するアクティブな分析パイプラインを想定します。EveryInfraの実測レートであるページあたり・詳細あたり `$0.001389` の従量課金と、Apify StoreのActorプラン別単価を直接比較しました。なお、この試算にはApifyのActor起動イベント課金（`datasmithlab`）や、高額なエージェント抽出Actor（Goldティア最安でも `$50/1K`）の料金は含まれていません。

| 30日間のZillowパイプライン（検索10万件＋詳細1万件＋エージェント1万件） | 単価計算の内訳（2026年12月18日検証済み） | 30日間の請求額（USD） | EveryInfra比のコスト倍率 | 更新・ロックイン条件 |
| --- | --- | --- | --- | --- |
| **EveryInfra REST（月額プランなし）** | 検索5,000回（`$6.945`）＋詳細10,000回（`$13.89`）＋エージェント500ページ（`$0.695`） | **`$21.53`** | **1.0倍**（基準） | 有効期限なしの `$10+` チャージ制、一覧取得は一律 `$0.0695/1K` |
| **Apify Gold 最安構成（`datasmithlab` ＋ `detail`）** | 100 × `$0.90`（Gold）＋ 10 × `$1.70`（Gold）（エージェント取得を除く） | `$107.00` | **5.0倍** | 月額 `$999/mo` のGoldプラン契約が必須、Actor起動課金は別途 |
| **Apify 主力Actor・Goldプラン（`maxcopell` 最安単価）** | 100 × `$1.30`（Gold）＋ 10 × `$1.70`（Gold）（エージェント取得を除く） | `$147.00` | **6.8倍** | 最上位のEnterprise層でもREST計算の6倍超 |
| **Apify Scale 月額プラン** | [apify.com/pricing](https://apify.com/pricing) の基本Scaleサブスクリプション | `$199.00` / 月 | **9.2倍** | 月次の前払いクレジットは請求サイクル終了時に失効 |
| **Apify 主力Actor・Bronzeプラン（Starter `$19/mo` 層）** | 100 × `$2.00`（Bronze）＋ 10 × `$3.00`（Bronze）（エージェント取得を除く） | **`$230.00`** | **10.7倍** | 一般的な `$19/mo` Bronzeティアのイベント単価を反映 |

2段階エンリッチメントを採用し、全件に対する一括の詳細取得をやめることで、パイプライン全体の支出をさらに大幅に削減できます。単一段階のActor（[`igolaizola/zillow-scraper`](https://apify.com/igolaizola/zillow-scraper) など）で `fetchDetails: true` を有効にして10万件を取得すると、合計コストは `$260–$290` 規模に膨らみます。これに対し、まず `$0.0695/1K` の `zillow/search` や `zillow/zip_search` で寝室数・バスルーム数・床面積・郵便番号（ZIP）による一次フィルタリングを行い、上位10%の有望候補だけを `zillow/property_detail` へ回せば、10万件の検索＋1万件の詳細取得コストを **`$20.83`** まで圧縮できます。さらに `zillow/agents` 経由で1万件のエージェント連絡先を追加しても増分はわずか `$0.695` であり、Store上のエージェント系Actor（`$50–$80/1K`）と比べて圧倒的に低コストです。

日次の差分検出（インクリメンタル・ディフィング）を組み合わせると、90日スパンの継続的な物件モニタリング予算をさらに80%圧縮できます。建築年（`year_built`）、敷地面積（`lot_size`）、住宅種別（`home_type`）といった静的スペックは、一度PostgreSQLへ保存すれば四半期単位で変化することはほとんどありません。日次バッチでは安価な一覧スイープで都市部ZIPを巡回し、新規 `zpid` の出現・値下げシグナル・掲載日数（`days_on_market`）の変動だけを検知します（10万行あたり `$6.95`）。詳細エンドポイントは新規掲載や変更があった物件に対してのみトリガーし、変化のない在庫を毎晩取り直す無駄をなくせます。

ZIPスイープのログと併せて軽量な重複排除インデックスを維持しておけば、複数チームでパイプラインを共有している場合でも詳細エンドポイントへの重複課金を防げます。実務では、複数のアナリストが重複した検索キーワードや郵便番号リストで隣接エリアを同時監視するケースがよくあります。対象 `zpid` が過去7日以内にすでに `property_detail` を通過済みかを事前チェックするだけで、意図しない二重取得をブロックできます。ローカルのSQLiteやPostgresにシンプルな鮮度管理カラムを追加するだけで、本番運用規模では年間数百ドル単位の節約につながります。

週次での具体的な削減効果を試算すると、予算が限られた環境でなぜ2段階の差分フィルタリングが全件詳細取得に勝るかが明確になります。たとえば、米国サンベルト地域の10都市で毎週 `50,000` 件の売り出し中物件を追跡する分析アプリを想定します。全 `50,000` 件の物件詳細を毎回フルで再取得すれば、月間で `200,000` 回の詳細コールを消費し、大きなコスト負担になります。一方、`$0.0695/1K` と低単価なZIP一覧取得で差分のみを抽出すれば、月間の詳細コール数を新規・変動のあった `15,000` 件だけに無理なく絞り込めます。

四半期ごとの過去データ補完（バックフィル）を行うチームや、複数プロジェクトを抱える企業では、EveryInfraの残高効率をさらに引き出せます。ワークロードを10倍（検索 `1M` 件＋詳細 `100K` 件＋エージェント `100K` 件）にスケールしても、通常単価ベースで `$215.30` に収まります。1回のチャージ金額に応じた常設のチャージボーナス制度があり、`$100` で `+$10`・`$500` で `+$75`・`$1,000` で `+$200`・`$3,000` で `+$750`・`$5,000` で `+$1,500` が無期限残高として付与されます（API呼び出しは定価のUSD従量で課金されます）。稼働の少ない閑散期やスプリント待機中に月額固定費を無駄に支払う必要もありません。他サービスとの比較については、Apify代替サービスガイド、Amazonスクレイパー代替記事、および Oxylabs代替レビュー もあわせてご参照ください。

四半期ごとの大規模データ取り込みに合わせてまとめてチャージすることも、調達コストを最適化する有効な手段です。EveryInfraでは1回のチャージ額に応じて `$100`（`+$10`）から `$5,000`（`+$1,500`）までの常設ボーナスが付与され、残高・ボーナスともに有効期限はありません（各APIリクエストは通常の定価レートで消費されます）。住宅売買履歴、賃貸履歴、周辺店舗のレーティング取得といった各種バックフィル完了後に日次の保守運用へ縮小しても、余ったUSD残高が期限切れで消滅することはありません。

ステージング環境の検証ボットとバリュエーション担当のアナリストが1つの無期限残高プールを共有できるため、複数チームにまたがる予算ガバナンスも同時に向上します。従来の月額プラン制では、開発テストチームが共有クオータを使い切る一方で、別部署では使い切れないクレジットが月末に失効するといった不均衡が起きがちでした。EveryInfraでは、1つの統合USDウォレットに紐づく用途別のサブキーを発行し、部門単位でコストを追跡できます。経理・管理チームは `GET /api/v1/account` からキーごとの利用比率を確認し、キー単位のRPM上限を一元的に調整可能です。不動産・EC・ローカル地図データの調達を1つのAPI台帳へ統合することで、毎月のスプレッドシート突合作業の煩雑さからも解放されます。

Zillowの物件フィードに地域商業施設の集客・人気シグナルを直接組み合わせることで、ドメイン横断型の周辺環境分析も強化できます。隣接する郵便番号ブロックであっても、カフェの充実度や交通結節点、小売店の評価によって住宅価格が大きく異なることは珍しくありません。まったく同じ `/api/v1/social` ゲートウェイから Google Mapsのローカル店舗レビュー を呼び出せば、スコアリングパイプライン内で周辺利便施設との自動マッチングが可能です。認証基盤が統一されているため、住宅価格査定モデルと商業施設インデックスを単一のコードベースで運用できます。

![Zillow検索10万件・物件詳細1万件・エージェントプロフィール1万件の30日間コストを比較した縦棒グラフ。EveryInfraの $21.53 に対し、Apify Gold最安構成 $107、主力Actor Gold $147、Apify Scale $199、主力Actor Bronze $230 となっている。](https://everyinfra.com/articles/apify-zillow-scraper-alternative/fig-04-30day-zillow-monitoring-bill.en.light.svg)

*2026年12月18日時点のライブREST料金とApify Storeのプラン別単価表をもとに試算した30日間の月額請求比較。*

## 820件の上限を回避してPython・TypeScript製クローラーを移行するにはどうすればよいか？

本番ジョブを `apify-client`（2026年12月2日にPyPIで `3.6.0` リリース）から移行するには、コード上で3つのポイントに絞ったリファクタリングが必要です。まず、URLエンコードされた `searchQueryState` ベースの地図範囲指定ヘルパーを廃止し、`https://api.everyinfra.com/api/v1/social` へのシンプルなJSON POSTボディへ置き換えます。次に、人口密集都市圏のクエリを5桁のZIPコード配列に分割し、`zillow/zip_search` と `next_page_token` カーソルページネーションを組み合わせてシャード処理します。最後に、300秒待機するポーリングループを廃止し、`422` バリデーションエラーの検知と `Retry-After` に従うバックオフを備えた同時実行数制御付き非同期 `httpx` ワーカーへ切り替えます（OpenAPI仕様、Socialカタログ）。

| 従来のApifyパターン | EveryInfraでの移行後実装 | 運用上のメリット |
| --- | --- | --- |
| URL文字列 `?searchQueryState={mapBounds...}` を組み立てる | `{"platform": "zillow", "action": "zip_search", "params": {"zip": "78701"}}` | 壊れやすいパーセントエンコーディングや地図座標のズレを解消 |
| 単一の都市クエリでは820件で打ち切られる | 非同期セマフォ制御のもと5桁のUSPS ZIP配列を反復処理 | 密集エリアを含め大都市圏全体を網羅的にカバー可能 |
| Run開始 ＋ `/runs/{id}` ポーリング ＋ データセット取得 | 単一の同期 `POST /api/v1/social` リクエスト | `agents`（`6–9s`）・`search`（`9–15s`）で簡潔にレスポンス返却 |
| 全件スキャン時に `fetchDetails: true` を有効化 | 第1段階で絞り込み → `/homedetails/{zpid}_zpid/` を生成 → 第2段階で詳細取得 | 後段のエンリッチメントコストを約80%削減 |
| 不正入力でもCompute Unitを消費する | 実行前にHTTP `422`（`Nothing was charged.`）を捕捉 | 誤ったパラメータキーを即座に検知し、無駄課金をゼロ化 |

バウンディングボックスの四分木（Quadtree）分割ではなく5桁のUSPS ZIPグリッドを採用することで、沿岸部の大都市圏における境界付近の重複取得を防げます。Webマップの矩形による四分木分割では、マイアミビーチのように海岸線が湾曲した地域で矩形が何度も細分化され、海域ブロックや境界線上の物件を繰り返し再取得してしまいます。これに対しZIPグリッドなら、主要な住所属性をすべて保持したまま郵便番号エリア単位できれいに物件を分割できます。さらにバッチ保存時に整数型の `zpid` をキーにしてUpsert（`INSERT ... ON CONFLICT (zpid) DO UPDATE`）を実行すれば、境界重複を確実に排除できます。

![6ステップのアニメーション構成エンジニアリングフロー図。都市名・ZIP入力の正規化、課金ゼロの422 zipcodeバリデーションガード、820件上限を超えるマルチZIPシャーディング、選択的zillow/property_detail査定取得、電話番号100%取得のエージェント補完、一律$0.001389 USD課金の流れを示している。](https://everyinfra.com/articles/apify-zillow-scraper-alternative/fig-02-zillow-pipeline-flow.en.light.svg)

*2026年12月18日（UTC+8）検証済みの2段階Zillow ZIPシャーディングおよび選択的査定取得パイプライン。*

```text
# === Python migration adapter: 5-digit ZIP sharding + stage-2 detail enrichment ===
import asyncio
import os
import httpx  # Docs: https://www.python-httpx.org/async/

API_URL = "https://api.everyinfra.com/api/v1/social"
HEADERS = {
    "Authorization": f"Bearer {os.environ['EVERYINFRA_API_KEY']}",
    "Content-Type": "application/json",
}

async def call_zillow(client: httpx.AsyncClient, sem: asyncio.Semaphore, action: str, params: dict) -> dict:
    async with sem:
        for attempt in range(3):
            resp = await client.post(
                API_URL,
                headers=HEADERS,
                json={"platform": "zillow", "action": action, "params": params},
                timeout=45.0,
            )
            if resp.status_code == 422:
                err = resp.json().get("error", {})
                raise ValueError(f"Zero-charge validation error: {err.get('message')} | example={err.get('example')}")
            if resp.status_code == 429:
                await asyncio.sleep(int(resp.headers.get("Retry-After", "4")) + attempt)
                continue
            resp.raise_for_status()
            return resp.json()
        raise RuntimeError(f"Exceeded retries for zillow/{action}")

async def enrich_by_zip_shards(zip_codes: list[str], min_sqft: int = 1800) -> list[dict]:
    sem = asyncio.Semaphore(4)
    async with httpx.AsyncClient() as client:
        # Stage 1: shard by ZIP ($0.001389 per 20-row page) past the 820-listing cap
        zip_pages = await asyncio.gather(*(call_zillow(client, sem, "zip_search", {"zip": z}) for z in zip_codes))
        candidates = []
        for page in zip_pages:
            for item in page.get("results", []):
                if (item.get("area_sqft") or 0) >= min_sqft and item.get("zpid"):
                    candidates.append(item)

        # Stage 2: enrich filtered targets via deterministic URLs ($0.001389 per home)
        detail_tasks = [
            call_zillow(client, sem, "property_detail", {"url": f"https://www.zillow.com/homedetails/{c['zpid']}_zpid/"})
            for c in candidates[:10]
        ]
        details = await asyncio.gather(*detail_tasks)
        enriched = []
        for base, det in zip(candidates[:10], details):
            info = det.get("results") or {}
            # Texas non-disclosure properties omit Zestimate; fall back cleanly to tax_assessed_value
            valuation = info.get("zestimate") or info.get("tax_assessed_value")
            enriched.append({
                "zpid": base["zpid"],
                "valuation_usd": valuation,
                "rent_zestimate": info.get("rent_zestimate"),
                "list_usd": det["billing"]["charged_usd"],
            })
        return enriched

if __name__ == "__main__":
    rows = asyncio.run(enrich_by_zip_shards(["78701", "98101", "33139"], min_sqft=1500))
    print("Enriched properties:", rows[:3])
```

Node.js製のフルスタックダッシュボードやAIリサーチ用ワークフローでも、標準の `fetch` だけでまったく同じページネーションループを簡潔に実装できます。同一の `/api/v1/social` 契約内でZillowエンドポイントと Google Mapsのローカル店舗レビュー を組み合わせれば、周辺エリアの徒歩利便性評価をさらに補強できます。また、Claude CodeやCursor上のコーディングエージェントからは、EveryInfraの ホスト型MCPサーバー へ直接接続可能です。リファレンススキーマは [`everyinfra-agent-plugins`](https://github.com/everyinfra/everyinfra-agent-plugins) に公開されており、Apify Google Searchスクレイパー代替ガイド で紹介している実装パターンとも一致します。

```text
// === TypeScript wrapper: Zillow pagination + zero-charge HTTP 422 guard ===
type ZillowItem = { zpid?: number; url?: string; address?: string; zestimate?: number | null };
type ZillowResponse = {
  results: ZillowItem[];
  next_page_token?: string;
  billing: { charged: boolean; charged_usd: number };
};

export async function fetchZillowSearch(keyword: string, nextPageToken?: string): Promise<ZillowResponse> {
  const res = await fetch("https://api.everyinfra.com/api/v1/social", {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.EVERYINFRA_API_KEY}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      platform: "zillow",
      action: "search",
      params: nextPageToken ? { keyword, next_page_token: nextPageToken } : { keyword },
    }),
  });
  if (res.status === 401 || res.status === 422) {
    const err = await res.json();
    throw new Error(`HTTP ${res.status} (zero charge): ${err?.error?.message}`);
  }
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return (await res.json()) as ZillowResponse;
}
```

リモートMCPを経由することで、不動産向けAIアシスタントがエージェントのランタイム内に肥大なブラウザコンテナを起動する必要もなくなります。`zillow/zip_search` と `zillow/property_detail` を標準化されたJSONツール呼び出しとして実行すれば、Chromiumイメージを同梱することなく数秒で応答を得られます。エージェント実行ごとのライブ課金額 `billing.charged_usd` は統合会計テーブルでプロンプト単位に記録でき、開発用のサブキーを分けることで夜間実行の本番データウェアハウス用ジョブとクオータをきれいに分離できます。

変動の少ない静的物件データのキャッシュ寿命を、値動きの激しい価格情報の更新サイクルから切り離すことで、長期運用コストをさらに抑えられます。`year_built`・`lot_size`・`home_type` といった物理的な建物属性は、数か月にわたる監視期間中も原則変化しません。これらの不変属性は初回の `zillow/property_detail` 取得時に地域別テーブルへ永続化しておき、日次バッチでは `$0.0695/1K` の `zillow/zip_search` スイープのみを実行して新規掲載や `days_on_market` の変化を検知します。この設計なら、`50` の主要大都市圏の住宅市場を年間通して監視する場合でも、API予算を見通しやすく一定範囲内に収められます。

![2段階Zillowエンリッチメント構成図。第1段階では1,000行あたり$0.0695で zillow/search・zip_search・agents を集約し、第2段階では /homedetails/{zpid}_zpid/ 経由で property_detail を呼び出して Zestimate・想定賃料・tax_assessed_value を取得し、合計12万行パイプラインあたり$21.53で処理する構成を示す。](https://everyinfra.com/articles/apify-zillow-scraper-alternative/img-04-820-cap-enrichment-pipeline.webp)

*2026年12月18日の実地検証にもとづく本番向け2段階Zillowルーティングフロー。*

## 非開示州の評価額を取りこぼさずにZillowパイプラインを安全に移行する4ステップとは？

本番稼働中の不動産データパイプラインであっても、以下の4段階の検証ステップを順に踏むことでゼロダウンタイムで移行できます。ステップ1では、クイックスタートガイド に沿ってAPIキーを発行し、最新の料金表 を確認します。ステップ2では、5つの都市キーワード・5つの高密度ZIPコード・3件の `zpid` 物件を対象にベースラインデータを試験取得します。ステップ3では、スキーマのNULLガード（ZIP検索行における `url` 補完と、非開示州向けの `tax_assessed_value` フォールバック）を実装します。ステップ4では、旧サブスクリプションを解約する前に72時間のシャドートラフィックを流し、レコード網羅率と `billing.charged_usd` を既存環境と比較検証します。

高スループット帯で長時間のZIPスイープを安定稼働させるには、クライアント側の同時実行数とタイムアウト設定の管理が重要です。検証テレメトリ上、初期発行キーの上限はキーあたり `10 RPM`（アカウント全体で `60 RPM` ベースライン）がデフォルトとなっています。累計チャージ額が `$50`・`$150`・`$750` に達すると、サポートチケット不要で自動的に `180`・`600`・`1,800 RPM` の上限が解放されます。なお、`zillow/zip_search` の応答時間は最大 `29.00s`（平均 `24.01s`）に達したため、本番用HTTPクライアントでは同時実行数を制限するセマフォとあわせて、ソケットタイムアウトを常に `45–60s` に設定しておくことを推奨します。

HTTP `429` のレート制限境界を適切にハンドリングすることで、分散クラウドクローラーのワーカープール全体でリトライストームが連鎖するのを防げます。複数のECSタスクが異なるZIPブロックを並列スクレイピングする際は、`Retry-After` ヘッダーを遵守することでリクエストレートを平滑化できます。リトライ待機時間に `0.5s` 〜 `1.5s` のジッター（揺らぎ）を加えれば、全バックグラウンドワーカーが一斉に再起動してスパイクを起こす事態を回避できます。さらにリトライ状況を構造化ログとして記録しておけば、物件登録のピーク時にどのZIP帯でより長めのソケットタイムアウト余裕が必要かを特定しやすくなります。

予算消化ペースとあわせてエンドポイントの安定性を週次で追跡することで、後段の不動産仲介バイヤー向け本番ダッシュボードの信頼性を保てます。バッチジョブごとに `zillow/search`（`12.36s`）、`zip_search`（`24.01s`）、`agents`（`7.41s`）の平均レイテンシ分布をログに記録してください。あわせて各フィールドの充足率を監視しておけば、ポータル側のレイアウト変更で `beds` や `zestimate` などの任意属性が欠落した際にも即座にアラートを上げられます。こうした明確な運用テレメトリを維持することで、月額制スクレイパー契約を解約した後も安定した信頼性を長期的に確保できます。

用途別のAPIサブキーを活用すれば、ステージング環境へのデプロイ時に誤って同時実行枠を使い切り、本番ダッシュボードへ影響が波及する事態も防げます。開発用ノートブック向けに分離されたBearerトークンを発行しつつ、有効期限なしの `$10+` 共有残高はそのままプールとして維持できます。ステージング実行時にキー単位の消費量を確認することで、本番マージ前に非効率なクエリループを発見できます。クリーンなキー分離により、フロントエンドエンジニアとMLリサーチャーがクオータの奪い合いをすることなくデプロイ速度を高められます。

日次の課金ログを自動化しておけば、すべてのサブプロジェクトがAPIコストを都市・市場単位で正確に按分・帰属できるようになります。データベースへのレコード挿入タイムスタンプと並べてリクエストトレース番号を保存しておけば、四半期単位の監視期間においてもデータの来歴（プロベナンス）を円滑に追跡可能です。フィールド充足率のトレンドを週次で確認することで、ETLジョブが壊れて査定精度が知らぬ間に劣化する前に、ポータル側の構造変更を検知できます。都市ごとのコスト可視化が一貫していれば、プロダクトチームは検証済みの粗利水準を保ちつつ安全に対象エリアを拡大できます。さらに台帳レポートの自動化により、四半期ごとの財務レビューにおける手作業でのスプレッドシート突合の手間も解消されます。

価格査定モデルと賃貸キャッシュフローモデルを組み合わせる分析チームにとっては、DB挿入前のデータ契約前提を早い段階で検証しておくことが有効です。実測値では、表面年間賃貸利回り（`12 × rent_zestimate / zestimate`）はサウスカロライナ州グリーンビルの `11026045` で `6.39%`、シアトルの `48995347` で `5.70%` となりました。NULL許容のSQLカラムとあわせて明示的な `valuation_source` タグを保存しておけば、テキサス州の `305429065` のような非開示州レコード（`tax_assessed_value: $647,558`）がエラーで黙って欠落する事態を防げます。さらにCIチェック内で `GET /api/v1/social/catalog?platform=zillow` を実行しておけば、本番キューへデプロイする前にパラメータ名の妥当性を事前検証できます。

デプロイ前のテレメトリによるアラートを整備しておけば、本番の分析モデルが歪んだ物件数値を取り込む前に仕様退行を即座に可視化できます。日次で項目別の取得件数（`zillow/search` での `20/20` 件取得、`zillow/agents` での電話番号 `100%` 取得など）を追跡することで、上流ポータルのフォーマット変更を数時間以内に察知できます。また、課金ゼロのHTTP `422` バリデーションエラーを個別にアラート検知すれば、ウォレット残高を消費することなくデプロイ時のタイプミスを検出可能です。厳格なスキーマガードと有効期限のないページ単価課金を組み合わせることで、壊れやすいWebスクレイピングを予測可能なクラウドデータ基盤へと変えられます。

## よくある質問（FAQ）

### 大都市圏でZillowの820件上限を超えて物件一覧を取得するにはどうすればよいですか？

ZillowのWeb検索クエリでは、地図ビューポートごとにページネーション結果が約820件で打ち切られます。そのため、広域の地図矩形ボックスではなく、5桁のUSPS郵便番号（ZIPコード）リスト単位で対象都市を分割して取得するのが有効です。`zillow/zip_search` を `next_page_token` カーソルで巡回し、整数型の `zpid` で重複排除を行うことで、1ページあたり `$0.001389` の単価で網羅的に収集できます（料金ページを確認）。

### なぜ `zillow/search` の検索行ではZestimate評価額や掲載価格が省略されているのですか？

2026年12月18日にサンプリングした `zillow/search` の60件では、`100%` のレコードで `zpid`・`url`・`address` が返却された一方、Zestimate評価額は含まれていませんでした。これに対し、`zillow/zip_search` ではテストしたZIP検索行の `45.0%`（`27/60`）にインラインのZestimateが含まれていました。まずは `$0.0695/1K` の一覧取得エンドポイントで対象候補を効率よく絞り込み、優先度の高い物件に対してのみ `/homedetails/{zpid}_zpid/` 経由で `zillow/property_detail` を呼び出す構成が最適です。

### テキサス州のような非開示州でZestimateが空になる場合、ETLコードではどう処理すべきですか？

2026年12月18日 `14:20:46` SGTにテキサス州オースティンの物件 `305429065` を検証したところ、州の情報開示制限により `zestimate` は出力されませんでした。しかしレスポンスペイロードには、寝室数・バスルーム数・延床面積・建築年（`2017`）、および **`tax_assessed_value`（`$647,558`）** が完全な状態で含まれていました。非開示州の有効な物件データを誤って破棄しないよう、データベースのマッパー側では `zestimate or tax_assessed_value` のフォールバックを設定しておいてください。

### `zipcode` のような旧パラメータ名の指定やAPIキー未設定のリクエストでもクレジットは消費されますか？

いいえ、消費されません。2026年12月18日（`14:01`、`14:02`、`14:10`、`14:18` UTC+8）に実施した4件の意図的なネガティブ検証では、いずれも `0.11s–1.09s` で [HTTP 401](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/401) または [HTTP 422](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/422) が返却されました。レスポンスにはそのままコピーして使える `example` リクエスト例とともに `"Nothing was charged."` が含まれ、ウォレット消費額は `$0.000000` でした。

### Apify Storeに表示されている最安単価（`$1.30/1K`）とStarterプランの実際の請求額が異なるのはなぜですか？

2026年12月18日に確認したApify Actorのメタデータによると、ストア上のカード表示では最上位の `GOLD`（`$999/mo`）プラン適用時の単価（一覧 `$1.30/1K`、詳細 `$1.70/1K`）が前面に掲出されています。これに対し、Starterの `$19/mo`（`BRONZE`）や `FREE` アカウントでは、実際には検索に `$2.00–$2.30/1K`、詳細取得に `$3.00–$3.60/1K` が課金されます。月額契約を結ぶ前に、ご自身の想定プラン帯での実質単価を一律料金の EveryInfraの料金体系 と直接比較しておくことをおすすめします。

検証注記：競合他社の料金、プラン別イベント単価表、およびオープンソースのメタデータは、2026年12月18日時点で公開ページを確認した内容にもとづいています。ベンダーの最新料金は必ず事前に公式サイトでご確認ください。EveryInfraのZillow実測テレメトリは、2026年12月18日 UTC+8に実施した16回の実API検証結果にもとづいています。本記事はAIの支援を受けて下書きを作成し、当社チームによるレビューを経て公開しています。

## 参考資料

1. Zillow公式サイト、Zillow Group、2026年12月18日確認、https://www.zillow.com/
1. Zillow Group開発者ポータル（Developers Portal）、Zillow Group、2026年12月18日確認、https://www.zillowgroup.com/developers/
1. Zillow Group開発者利用規約（Developers Terms of Use）、Zillow Group、2026年12月18日確認、https://www.zillowgroup.com/developers/terms/
1. Bridge Interactive公式プラットフォーム、Bridge Interactive / Zillow Group、2026年12月18日確認、https://bridgedataoutput.com/
1. Bridge Zillow API利用規約・ポリシー（Terms & Policies）、Bridge Interactive、2026年12月18日確認、https://bridgedataoutput.com/zillowterms
1. Zillow Group Data（ZGData）概要、Bridge Interactive、2026年12月18日確認、https://bridgedataoutput.com/zgdata
1. Bridgeプラットフォーム概要・サポートドキュメント、Bridge Interactive、2026年12月18日確認、https://bridgedataoutput.com/docs/platform/Introduction/Support
1. RESO Web API標準概要、Real Estate Standards Organization（RESO）、2026年12月18日確認、https://www.reso.org/reso-web-api/
1. RESO Data Dictionary認定制度、RESO、2026年12月18日確認、https://www.reso.org/certification/
1. RESO Data Dictionary v2.0仕様書、RESO、2026年12月18日確認、https://dd.reso.org/DD2.0/
1. RESO Transport Workgroup & Web APIリポジトリ、GitHub / RESOStandards、2026年12月18日確認、https://github.com/RESOStandards/transport
1. Apifyプラットフォーム料金表・サブスクリプション階層、Apify、2026年12月18日確認、https://apify.com/pricing
1. maxcopell/zillow-scraper ストアページおよび料金、Apify Store、2026年12月11日ビルド、https://apify.com/maxcopell/zillow-scraper
1. maxcopell/zillow-detail-scraper ストアページおよび料金、Apify Store、2026年12月11日ビルド、https://apify.com/maxcopell/zillow-detail-scraper
1. maxcopell/zillow-scraper 公開Issue（820件上限に関する議論）、Apify Store、2026年11月30日記録、https://apify.com/maxcopell/zillow-scraper/issues
1. datasmithlab/zillow-property-scraper ストアページ、Apify Store、2026年12月18日確認、https://apify.com/datasmithlab/zillow-property-scraper
1. igolaizola/zillow-scraper ストアページ、Apify Store、2026年11月27日ビルド、https://apify.com/igolaizola/zillow-scraper
1. memo23/zillow-cheerio-scraper ストアページ、Apify Store、2026年11月28日料金設定・2026年12月15日ビルド、https://apify.com/memo23/zillow-cheerio-scraper
1. afanasenko/zillow-property-agent-data-scraper ストアページ、Apify Store、2026年12月18日確認、https://apify.com/afanasenko/zillow-property-agent-data-scraper
1. Apify API v2 リファレンスドキュメント、Apify Docs、2026年12月18日確認、https://docs.apify.com/api/v2
1. Run Actor Synchronously & Get Dataset Items エンドポイントドキュメント、Apify Docs、2026年12月18日確認、https://docs.apify.com/api/v2/act-run-sync-get-dataset-items-post
1. Apify SDK for Python 概要、Apify Docs、2026年12月18日確認、https://docs.apify.com/sdk/python/docs/overview
1. Apify Playwright Scraper ガイド、Apify Docs、2026年12月18日確認、https://docs.apify.com/sdk/python/docs/guides/playwright
1. ChargeResult Pay-Per-Event SDK リファレンス、Apify Docs、2026年12月18日確認、https://docs.apify.com/sdk/python/reference/class/ChargeResult
1. 公式 `apify-client-python` GitHubリポジトリ、GitHub / Apify、2026年12月18日確認、https://github.com/apify/apify-client-python
1. `apify-client` パッケージ リリース3.6.0、PyPI、2026年12月2日公開、https://pypi.org/project/apify-client/
1. HomeHarvest オープンソース不動産スクレイパー、GitHub / ZacharyHampton、2026年12月18日確認、https://github.com/ZacharyHampton/HomeHarvest
1. `homeharvest` パッケージ リリース2.1.0、PyPI、2026年11月24日公開、https://pypi.org/project/homeharvest/
1. ZeroPointRepo Zillowスクレイパーアーカイブ、GitHub、2026年12月18日確認、https://github.com/ZeroPointRepo/zillow-api
1. ChrisMuir Zillow Rクライアントリポジトリ、GitHub、2026年12月18日確認、https://github.com/ChrisMuir/Zillow
1. Crawl4AI オープンソースクローラー ドキュメント、Crawl4AI、2026年12月18日確認、https://docs.crawl4ai.com/
1. Playwright Python ドキュメント（v1.66.0）、Playwright、2026年12月10日公開、https://playwright.dev/python/docs/intro
1. Cloudflare JA3/JA4 TLSフィンガープリンティング ドキュメント、Cloudflare Docs、2026年12月18日確認、https://developers.cloudflare.com/bots/additional-configurations/ja3-ja4-fingerprint/
1. HUMAN Security チャレンジページ ドキュメント、HUMAN Security Docs、2026年12月18日確認、https://docs.humansecurity.com/applications/customize-challenge-page
1. Python標準ライブラリ `urllib.parse` ドキュメント、Python Docs、2026年12月18日確認、https://docs.python.org/3/library/urllib.parse.html
1. Requests 高度なセッション・トランスポートリトライ ドキュメント、Requests Docs、2026年12月18日確認、https://requests.readthedocs.io/en/latest/user/advanced/
1. HTTPX 非同期サポート ドキュメント、Encode / HTTPX、2026年12月18日確認、https://www.python-httpx.org/async/
1. `curl-cffi` パッケージ リリース0.17.1、PyPI、2026年12月9日公開、https://pypi.org/project/curl-cffi/
1. HTTP ステータス 422 Unprocessable Content リファレンス、MDN Web Docs、2026年12月18日確認、https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/422
1. HTTP ステータス 401 Unauthorized リファレンス、MDN Web Docs、2026年12月18日確認、https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/401
1. RFC 9110: HTTP Semantics、IETF、2022年6月、https://www.rfc-editor.org/rfc/rfc9110.html
1. EveryInfra ソーシャルデータ機能カタログ（Social Data Capability Catalog）、EveryInfra、2026年12月18日確認、https://api.everyinfra.com/api/v1/social/catalog
1. EveryInfra OpenAPI 3 仕様書、EveryInfra、2026年12月18日確認、https://api.everyinfra.com/openapi.json
1. EveryInfra Agent Plugins リポジトリ、GitHub / EveryInfra、2026年12月18日確認、https://github.com/everyinfra/everyinfra-agent-plugins

---

:::message
この記事は EveryInfra ブログの記事の転載です。原文：[Apify Zillow代替API比較：820件上限と16回実測（2026年）](https://everyinfra.com/ja/blog/apify-zillow-scraper-alternative)

EveryInfra は AI エージェントと開発者向けの USD 従量課金データ API（月額 $0）です：[本番 API キーを即時取得（コンソール）](https://everyinfra.com/app?ref=c1-zenn-a-b2&utm_source=zenn&utm_medium=syndication) ｜ [API ドキュメント（ログイン不要・184 プラットフォーム）](https://everyinfra.com/en/docs?ref=c1-zenn-a-b2&utm_source=zenn&utm_medium=syndication)
:::
