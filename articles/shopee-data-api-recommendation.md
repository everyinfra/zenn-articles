---
title: "Shopee APIの選択肢（2026年）：3つのルートと6件の実地テスト"
emoji: "📊"
type: "tech"
topics: ["ecommerce", "api", "ai", "webscraping", "datascience"]
published: true
---

2026年にShopee APIを探すチームには、公式Shopee API、GitHubのオープンソーススクリプト、従量課金のデータAPIという3つのルートがあります。本ガイドはEveryInfraが執筆しており、3つ目のカテゴリでテストした従量課金エンドポイントもEveryInfraが運営しています。検索は$0.006403、詳細取得の呼び出しは$0.001389です。公式およびオープンソースに関する情報は、2026年12月14日に確認した公開ドキュメントとリポジトリに基づいています。

Shopee Open Platformは、承認済みストアの商品、注文、在庫を管理するセラーやソフトウェアベンダー向けです。Affiliate APIは、アフィリエイトリンクを作成する承認済みパブリッシャー向けです。従量課金APIは、ストアの同意やログインCookieなしで、競合の公開価格、評価、ショップ指標、レビューを返します。全10エンドポイントは[ShopeeスクレイピングAPI](https://everyinfra.com/ja/shopee-api?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)のページで確認できます。[ChatGPTによるShopeeと1688のリサーチ](https://everyinfra.com/ja/blog/chatgpt-agent-shopee-weekly-product-research?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)や[9か国の価格差テスト](https://everyinfra.com/ja/blog/cross-market-price-gap?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)もご覧ください。

2026年12月14日00:20〜00:27（UTC+8）に、3つのルートすべてを次のとおり検証しました。

1. Shopee Open Platformのガイド6本、商品・注文のリファレンス、ポリシー通知、2026年9月30日の認可期限切れに関する通知を確認しました。
1. ShopeeのGitHubリポジトリ4件について、コミット、READMEのルール、ライセンスを調査しました。スクレイパー3件のうち2件にはライセンスファイルがなく、1件はSMSログインのCookieが必要です。
1. 00:20〜00:21（UTC+8）に、EveryInfraに対して有料のShopee呼び出しを6回と、HTTP 422のテストを1回実行しました。合計費用は$0.028376で、422エラーの課金は$0でした。
1. 00:24〜00:26（UTC+8）に`youtube/search`を2回、`youtube/transcript`を6回呼び出しました（$0.002668）。対象は、Affiliate APIのチケットやCookieを扱った実際のチュートリアルです。
1. カタログ料金を用いて、東南アジアのセラーのワークフローを30日あたり$13.24でモデル化しました。従量課金APIでは実行できないタスクも挙げています。

> **要点**
>
> - Shopee Open Platformにはアカウント承認と365日間の同意が必要です。購入者の個人情報を読み取るISVには、ペネトレーションテスト報告書とサーバーIPリストも求められます。
> - 2026年12月14日、同じシンガポールの出品が`shopee/search`と`shopee/shop_info`ではSGD 59.99、`shopee/product_detail`ではSGD 59.89を返し、販売数は`shopee/shop_info`にのみ含まれていました。
> - `shopee/reviews`の1ページ目では星5のレビューが20件返りましたが、テキスト付きは1件（5%）のみでした。一方、`variant`ではiPhone 18の需要が40%を占め、ランキング1位と一致しました。
> - `shopee/search`は20件のブロックごとに$0.006403を課金するため（`rows_per_unit: 20`）、`limit: 20`を指定すると実質コストは1,000件あたり$1.2806から$0.3202に下がります。
> - 20キーワードと100件の詳細を毎日、100件のレビューフィードを毎週追跡する場合、EveryInfraでは月額$13.24です。一方、自社ストアの注文管理にはOpen Platformが必要です。

![アイソメトリック図。左上の棚から3本のティール色の道が分かれています。1本はカードゲートと丸い認可スタンプのあるセラー向けバックオフィスの建物へ続き、Shopee Open Platformを表します。1本はノートパソコン、散らばったケーブル、ガラスのクッキージャーが置かれた作業台へ続き、オープンソースプロジェクトを表します。1本は整った構造化カードを出すコイン式の機械へ続き、従量課金APIを表します。](https://everyinfra.com/articles/shopee-data-api-recommendation/img-three-paths.webp)

*Shopeeデータへの3つのルート。Open Platformは承認済みストアの運用向け、オープンソーススクリプトはローカルセッションと保守に依存し、従量課金APIは構造化された公開JSONを返します。* [Shopee Open Platform Developer Guideに基づくEveryInfra作成の概略図](https://open.shopee.com/developer-guide/4)

## あなたのプロジェクトに合うShopeeスクレイピングAPIのルートは？

ShopeeスクレイピングAPI選びは、1つの問いから始まります。必要なのは自社ストアの非公開データか、それとも競合の公開データかです。2026年12月14日（00:14〜00:27 UTC+8）に、Shopeeの公式ガイド、GitHubリポジトリ4件、開発者向けチュートリアル、EveryInfraのライブ[`catalog?compact=1`](https://api.everyinfra.com/api/v1/social/catalog?compact=1)出力を確認しました。

| 評価基準 | Shopee Open Platform（公式） | Shopee Affiliate Open API（公式） | GitHubのオープンソースプロジェクト | 他社の従量課金サービス | EveryInfra |
| --- | --- | --- | --- | --- | --- |
| 想定ユーザー | 開発チームを持つセラー、承認済みISV | 承認済みのShopeeアフィリエイトパブリッシャー | 個人開発者、研究者、社内チーム | 有料APIの利用者 | 有料APIの利用者 |
| 主なデータ範囲 | 承認済みショップの商品、注文、物流、在庫 | アフィリエイトオファー、トラッキングリンク、コンバージョンレポート | リポジトリにより異なる：ストアフロントのスクレイピングまたはブラウザでの取得 | 場合により異なる。各公式料金ページを確認 | 10の公開エンドポイント：検索、詳細、レビュー、ショップ情報、トレンド、仕様、カテゴリ |
| 競合の出品と公開レビュー | 2026-12-14時点で確認した公開ガイドには記載なし | 確認したドキュメントには公開レビュー用のエンドポイントの記載なし | ストアフロントの変更に合わせて保守すれば可能 | 各プロバイダーのドキュメントを確認 | Shopeeの11市場に対応 |
| 利用開始と審査 | メールでの新規登録、プロフィール審査、セラーによる認可（最長365日） | アフィリエイトプログラムに参加し、APIの有効化を申請 | リポジトリをクローンし、ライセンスとブラウザ／プロキシ構成を確認 | アカウントの新規登録と支払い設定 | アカウントの新規登録、APIキー、ウォレットへのチャージ。Shopeeへのログインは不要 |
| 課金単位と1,000件あたりのUSD価格 | 確認したガイドに呼び出しごとの料金表は見当たらず。公式サイトを確認 | 呼び出しごとの料金表は見当たらず。公式サイトを確認 | API利用料は$0。コンピューティング、プロキシ、エンジニアの工数はチームが負担 | プロバイダーにより異なる。各社の公式料金ページを確認 | 呼び出しまたはブロック単位：検索$6.403/1,000回、詳細$1.389/1,000回、レビュー$13.069/1,000回、ショップ／ランキング$0.556/1,000回 |
| エラーや空の結果にも課金 | 該当なし | 該当なし | リトライと失敗のコストは呼び出し側が負担 | 各プロバイダーの規約を確認 | 422バリデーションエラーと失敗時は$0。空の結果は`charge_id`により返金 |
| Shopeeアカウントまたはcookieが必要 | 開発者アカウント、ショップの認可、有効期限4時間のアクセストークン | アフィリエイトの`app_id`と`secret_key`（cookieをコピーするガイドもあり） | SMSログインとローカルのcookieファイルが必要な場合が多い | 各プロバイダーのドキュメントを確認 | 不要 |
| AIツール向けにリモートMCPに対応 | 公開ドキュメントに記載なし | 公開ドキュメントに記載なし | 確認した4つのリポジトリには該当なし | 各プロバイダーのドキュメントを確認 | `https://api.everyinfra.com/mcp`で対応 |

この表の「2026-12-14に確認した公開ガイドでは見当たらず」は、当日に参照したガイドとサンプルに限った結果です。今後Shopeeが新たな公開スコープを追加した場合は、Open Platformのコンソールで確認してください。その他の従量課金サービスについては、ここでは名称も料金も挙げていません。料金、ページサイズ、返金ルールはベンダーごとに異なるため、各ベンダーの公式料金ページを確認してください。その他のアジアのマーケットプレイスについては、[TaobaoのデータAPI](https://everyinfra.com/ja/blog/taobao-data-api-recommendation?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)と[JD.comのデータAPI](https://everyinfra.com/ja/blog/jd-data-api-recommendation?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)のガイドをご覧ください。

Shopeeのデータ収集に関する検索結果では、公式のセラー向けAPIとサードパーティのゲートウェイが混同されがちです。[Alibaba Cloud Developer Community（中国語）](https://developer.aliyun.com/article/1444907)のある記事は、まずShopee Open Platformに登録するよう案内しています。ところが、そのリクエストのサンプルは`apiKey`と`secret`を使って外部ゲートウェイを呼び出しています。2023年5月9日の[Juejinに掲載されたPythonチュートリアル（中国語）](https://juejin.cn/post/7231106434833514557)も、同様に公式の用語から外部のエンドポイントへと話が飛びます。ストアの認可が必要なバックオフィス向けAPIと、公開ストアフロント向けAPIを切り分けておけば、無駄な登録手続きを避けられます。

![横軸にShopeeデータの5つの取得手段（Shopee Open Platform、Shopee Affiliate Open API、GitHubのオープンソースプロジェクト、その他の従量課金サービス、EveryInfra）、縦軸に7つのデータタスク（自社ショップの注文と在庫、競合のキーワード検索、競合の商品詳細、購入者レビュー一覧、ショップのプロフィール指標、地域別の検索ランキング、アフィリエイトリンクとコンバージョン）を配置した対応状況のヒートマップ。ティール色のセルは、2026年12月14日時点のドキュメントまたは実地テストで対応を確認したことを示します。Open Platformは自社ショップの注文と在庫、Affiliate APIはアフィリエイトリンクとコンバージョンに対応し、EveryInfraは公開情報を使う市場調査の5項目に対応し、自社ショップの注文とアフィリエイトのコンバージョンは薄いグレーです。GitHubのオープンソースとその他の従量課金サービスの列は疑問符で、個々のリポジトリやベンダーのサイト次第であることを示します。](https://everyinfra.com/articles/shopee-data-api-recommendation/fig-01-three-paths-coverage-heat.en.light.svg)

## Shopeeに公式APIはある？対応範囲は？

あります。Shopeeは2つの独立した公式APIチャネルを運営しています。セラーとISV向けの[Shopee Open Platform](https://open.shopee.com/)と、パブリッシャー向けの[Shopee Affiliate Open API](https://affiliate.shopee.sg/open_api)です。いずれもShopeeの業務フロー内で動く商用パートナー向けで、匿名での競合調査を想定したものではありません。

### Shopee Open Platform：セラーによる認可、4時間のトークン、ISVのセキュリティ監査

[Shopee Open Platform Introduction](https://open.shopee.com/developer-guide/4)（2024年11月11日更新、2026年12月14日閲覧）には、対象範囲が明記されています。「Created to support developers serving Shopee sellers」、「Shopee Open API provides sellers with quick and easy access to important shop data for selling on Shopee.」とあります。このプラットフォームの対象は、ERP、OMS、WMSツールを開発するソフトウェアベンダーと、社内に開発チームを持つセラーです。

アカウントの区分は[Developer Account Registration Guide](https://open.shopee.com/developer-guide/12)（2026年9月10日更新）に記載されています。メールで新規登録した後、申請者は本人確認情報を提出し、Individual Seller、Registered Business Seller、Third-party Partner Platform（ISV）の3区分のいずれかで審査を受けます。Registered Business Sellerのアカウントには「You can only provide software services to your own Shopee shop」という厳しい制約があります。[singaporeapi.com](https://singaporeapi.com/apis/shopee-open-platform)のサードパーティの掲載情報では本番カテゴリーの承認にも触れていますが、このルールは公式ドキュメントでは確認できていません。

アカウントが承認されただけでは、ストアのデータにはアクセスできません。[Authorization and Authentication Guide](https://open.shopee.com/developer-guide/20)には「You need to be authorized by the seller in order for your App to call non-public APIs」とあり、さらに「The maximum validity period for each authorization is 365 days」と続きます。2026年9月30日、Shopee Singaporeは[Shopee Open API Authorisation Expiry](https://seller.shopee.sg/edu/article/12579)を公開し、サードパーティへの認可には期限があることを出店者に周知しました。非公開APIの呼び出しにはすべて出店者の同意が必要なため、ブランドがOpen Platformを使って、認可を得ていない競合ショップを調べることはできません。

![Shopee Open Platformの認可と認証に関する開発者ガイドのスクリーンショット。ティール色の枠で公式の2つの文言を強調しています：アプリが非公開APIを呼び出すには出品者による認可が必要であること、そして各認可の有効期間は最大365日であること。](https://everyinfra.com/articles/shopee-data-api-recommendation/img-doc-shopee-auth-screenshot.webp)

*Shopee Open Platformの認可ルールでは、ショップごとにセラーの同意が必要で、有効期間は最長365日です（2026年12月14日取得）。* [Shopee Open Platform開発者ガイドのスクリーンショット](https://open.shopee.com/developer-guide/20)

技術的な要件も同様に厳格です。[API Calls Guide](https://open.shopee.com/developer-guide/16)によると、各リクエストには`partner_id`、有効期間5分のUnix `timestamp`、SHA256の`sign`が必要です。この署名方式は[IETF RFC 2104](https://datatracker.ietf.org/doc/html/rfc2104)に準拠しており、Pythonの[`hmac`ライブラリ](https://docs.python.org/3/library/hmac.html)で実装されることが多くあります。本番トラフィックは`partner.shopeemobile.com`などの地域別ホストに送られます。ショップごとの`access_token`は4時間で失効するため、[IETF RFC 6749 (OAuth 2.0)](https://datatracker.ietf.org/doc/html/rfc6749)と同様の自動更新フローが必要です。

アプリが購入者データを読み取る場合、セキュリティ要件はさらに厳しくなります。[Requesting Access to Sensitive Data](https://open.shopee.com/developer-guide/718)によると、Shopeeは購入者の氏名、電話番号、メールアドレス、住所をデフォルトでマスクします。タイ、マレーシア、シンガポール、ベトナム、フィリピン、または中国・香港の越境セラーを対象とするISVには、追加の審査があります。ペネトレーションテストレポートの提出（審査は約10営業日、有効期間は2年）、PII Necessity Declarationの有効化、送信元サーバーIPの登録が必要です。

PIIアクセスを申告すると、ShopeeはOpenAPIのトラフィックを登録済みのIPに限定します。2021年10月11日には、[Open Platform Policy Reminder](https://open.shopee.com/announcements/503)で開発者に規約違反について注意喚起が行われました。[Data Protection Policy](https://open.shopee.com/policy)に同意しない場合や、サーバーのIPとドメインを申告しない場合、アプリが制限されることがあります。

| Shopeeの公式チャネル | 対象となるアカウント種別 | 認可とセキュリティ要件 | ドキュメント記載のエンドポイント例 | 利用範囲 |
| --- | --- | --- | --- | --- |
| Open Platform（自社セラー） | 個人セラー、法人登録セラー | 自社ショップのみ。`partner_id`＋HMAC-SHA256の`sign`。`access_token`の有効期間は4時間 | [`v2.product.get_item_base_info`](https://open.shopee.com/documents/v2/v2.product.get_item_base_info?module=89&type=1)、[`v2.order.get_order_list`](https://open.shopee.com/documents/v2/v2.order.get_order_list?module=94&type=1) | 社内ERP連携、出品情報の更新、在庫管理と出荷 |
| Open Platform（ISVベンダー） | サードパーティパートナープラットフォーム（ISV） | ショップごとのセラー同意（最長365日）。購入者PIIには有効期間2年のペネトレーションテストレポートとIP許可リストが必要 | [`v2.order.get_order_detail`](https://open.shopee.com/documents/v2/v2.order.get_order_detail?module=94&type=1)、[`v2.order.split_order`](https://open.shopee.com/documents/v2/v2.order.split_order?module=94&type=1) | 複数セラー向けSaaS、OMS/WMSの出荷と注文分割 |
| Affiliate Open API | 承認済みのShopeeアフィリエイトパブリッシャー | アフィリエイト会員登録と地域ごとのAPI有効化。コミュニティのドキュメントでは`app_id`と`secret_key`を使うGraphQLと説明 | コミュニティのドキュメントでは`productOfferV2`、リンク生成、コンバージョンレポートに言及 | キャッシュバックアプリ、セール情報サイト、クリエイターの収益化 |

[Open Platform API Reference Portal](https://open.shopee.com/documents)を確認すると、セラー中心の範囲であることがわかります。商品エンドポイント[`v2.product.get_item_base_info`](https://open.shopee.com/documents/v2/v2.product.get_item_base_info?module=89&type=1)が返すのは、マーチャント自身の商品属性、SKUモデル、物流情報、在庫です。[Order Management Developer Guide](https://open.shopee.com/developer-guide/229)では、`Order`、`Package`、`Item`のフローを`v2.order.get_order_list`、`v2.order.get_order_detail`、キャンセル、`v2.order.split_order`（ビジネスマネージャーの承認が必要）にわたって整理しています。

2019年7月23日の[Significant OpenAPI Updates](https://open.shopee.com/announcements/400)などの過去の告知は、画像チェック、物流フィールド、注文プッシュが中心です。2026年12月14日に確認した公開ガイドには、競合の検索や競合のレビューを取得するエンドポイントは見当たりませんでした。呼び出しごとの料金表もなかったため、最新の条件はOpen Platformのコンソールで確認してください。

![機密データへのアクセス申請に関するShopee Open Platform開発者ガイドのスクリーンショット。ティール色の枠は、有効なペネトレーションテストレポートの提出要件、サーバーIPアドレスを申告するPII Necessity Declaration、承認されたアクセスがレポート発行日から2年間有効であるという注記を示しています。](https://everyinfra.com/articles/shopee-data-api-recommendation/img-doc-shopee-pii-screenshot.webp)

*Shopee Open Platformの機密データアクセス規定では、東南アジアの主要市場や越境市場を対象とするISVに、ペネトレーションテストの合格とサーバーIPの登録を求めています（2026年12月14日取得）。* [Shopee Open Platform開発者ガイドのスクリーンショット](https://open.shopee.com/developer-guide/718)

### 混同されやすいもう1つの公式手段：Shopee Affiliate Open API

Shopeeの商品フィードを探す開発者の多くは、[Shopee Affiliate Open API](https://affiliate.shopee.sg/open_api)にたどり着きます。2026年12月14日にシンガポールのAffiliate URLを取得したところ、HTTP 200で85 KBのクライアントサイドのシェルが返されました。エンドポイントの詳しいドキュメントはログインが必要なため、以下の技術的な詳細はあくまで第三者の報告と動画の書き起こしに基づくものとして扱います。

コミュニティによる[Affiliate APIドキュメントプロジェクト](https://github.com/bcat95/shopee-aff)（スター数120、最終プッシュは2026年9月24日）は、2026年3月から9月にわたる[コミット履歴](https://github.com/bcat95/shopee-aff/commits)とともにこのサービスを解説しています。`app_id`と`secret_key`を使い、`productOfferV2`のオファー、トラッキング用短縮リンク、コンバージョンレポートを扱うGraphQL APIだと説明しています。StackOverflowのスレッドShopee affiliate open API return Invalid Signature（[リンク](https://stackoverflow.com/questions/74877130/shopee-affiliate-open-api-return-invalid-signature)）からは、ペイロードの厳密な書式が原因で署名がよく失敗することがわかります。

00:26 SGTに行ったYouTubeの書き起こし確認で、利用開始までの手順が明確になりました。[ポルトガル語の解説動画](https://www.youtube.com/watch?v=NkUg9L5SSSY)（再生回数3,404回）では、申請者がアフィリエイトプログラムに参加し、Affiliate IDをコピーする様子が紹介されています。その後、ヘルプセンターでAPI有効化のチケットを作成し、最大5営業日待つと説明されています（公式のSLAではありません）。[ベトナム語のコーディング動画](https://www.youtube.com/watch?v=MLm_xPI0zws)（再生回数2,614回）では、ブラウザのDevToolsからセッションCookieをコピーしていますが、Cookieの有効期限には触れていません。キャッシュバックサイトにとってはアトリビューションリンクを利用できるチャネルですが、アフィリエイト以外の競合追跡やレビュー分析には不十分です。

## GitHubのオープンソースShopeeスクレイパーは2026年も使えるのか？

GitHubには公開リポジトリがありますが、2026年12月14日に4つのShopeeリポジトリを調査したところ、3つのボトルネックが見つかりました。メンテナンスの停滞、ブラウザのログインCookieへの依存、オープンソースライセンスの欠如です。以下のプロジェクトAからDには、各リポジトリとコミットログへの直接リンクを掲載しているので、ご自身で確認できます。

| プロジェクト | READMEに記載された手法 | GitHubスター数（12月14日時点） | 最終プッシュ | ライセンス | ログイン状態と制約 |
| --- | --- | --- | --- | --- | --- |
| [オープンソースプロジェクトA](https://github.com/charlie0227/crawler_shopee) | Seleniumによるブラウザ自動化 | 54 | 2026-11-24 | ライセンスの記載なし | READMEによると、初回ログインはパスワードとSMS認証で行い、セッションを`cookie.pkl`に保存 |
| [オープンソースプロジェクトB](https://github.com/warifp/Shopee-Scrape) | スクリプトによるストアフロントのスクレイパー | 109 | 2021-08-24 | ライセンスの記載なし | READMEに免責事項セクションあり。5年以上コードのプッシュなし |
| [オープンソースプロジェクトC](https://github.com/paulodarosa/shopee-scraper) | Shopeeの公開JSONエンドポイントを呼び出し | 49 | 2023-10-15 | MIT | 最終更新から3年以上経過。最近のストアフロントのボット対策変更より前のもの |
| [オープンソースプロジェクトD（アフィリエイトのドキュメント）](https://github.com/bcat95/shopee-aff) | Affiliate GraphQLのドキュメントとサンプル | 120 | 2026-09-24 | リポジトリのルートを参照 | 公開ページのスクレイピングではなく、Shopee AffiliateのGraphQLエンドポイントが対象 |

[プロジェクトA](https://github.com/charlie0227/crawler_shopee/commits)、[プロジェクトB](https://github.com/warifp/Shopee-Scrape/commits)、[プロジェクトC](https://github.com/paulodarosa/shopee-scraper/commits)、[プロジェクトD](https://github.com/bcat95/shopee-aff/commits)のコミットログからは、3つの隠れたコストが見えてきます。

第1に、セッションの脆さです。プロジェクトAは2026年11月24日にプッシュがあったものの、mainブランチの履歴は2018年から2022年にかけてのSeleniumの修正に集中しています。READMEでは、初回実行時に対話式のパスワードログインとSMS認証が必要で、セッションは`cookie.pkl`に保存されます。30件の商品を一度だけ取得する用途なら問題ありません。しかし、無人で複数の国を対象に実行するcronジョブは、Cookieの期限切れ、ブラウザドライバーのバージョンのずれ、認証プロンプトの再表示によって停止します。UTC+800:24に行ったYouTube検索でも、ヘッドレスサーバーではなく手動のブラウザツールに頼る[中国語のShopee解説動画](https://www.youtube.com/watch?v=2HbmbnsAVxo)が見つかりました。

第2に、コードの陳腐化です。プロジェクトBは2021年8月24日以降コードがプッシュされておらず、プロジェクトCも2023年10月15日で更新が止まっています。ShopeeのストアフロントのJSONエンドポイントやDOMセレクタは、地域ごとに繰り返し変更されます。今回、これらのリポジトリをデプロイしたり、リクエスト成功率を計測したりはしていません。オープンソースのスクリプトを検討するチームは、まず本番以外の商品1件で現在の互換性をテストすべきです。

第3に、著作権と商用ライセンスです。[GitHubのライセンスに関するドキュメント](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository)と[RESTのリポジトリドキュメント](https://docs.github.com/en/rest/repos/repos)によると、ライセンスファイルのない公開コードには、デフォルトの著作権法が適用されます。作者がすべての権利を保持し、他者は明示的な許可なくコピー、改変、再配布できません。3つのスクレイピングプロジェクトのうち2つはライセンスを宣言しておらず、商用での再利用条件が明確なのは、2023年のMITライセンスのプロジェクトCだけです。

オープンソースツールのリクエストあたりの費用は$0でも、総コストの大半を占めるのは保守の工数です。仮にエンジニアが毎月6時間をセレクタの修正、プロキシのローテーション、Cookieの更新に費やし、時給を例として$35とすると、月$210になります。これは後述の試算による月額API料金$13.24の約16倍です（6時間と時給$35を自社の実際のエンジニア単価に置き換えれば、自社の損益分岐点を計算できます）。

## 既製のShopee APIはあるのか、従量課金プランはどう比較できるのか？

あります。従量課金のAPIなら、Shopeeアカウントやブラウザ Cookieなしで、認証済みの単一HTTPエンドポイントから正規化された公開JSONを取得できます。

### EveryInfra：呼び出しごとの料金を公開した利用可能なShopee機能10種

UTC+82026年12月14日に確認したEveryInfraの[完全カタログ](https://api.everyinfra.com/api/v1/social/catalog)と[簡易カタログ](https://api.everyinfra.com/api/v1/social/catalog?compact=1)では、Shopeeに`available=true`の機能が10種掲載されています。パラメータの詳細な仕様は、[Shopee Scraper API](https://everyinfra.com/ja/shopee-api?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)と[料金](https://everyinfra.com/app?ref=c1-zenn-legacy-b3&utm_source=zenn&utm_medium=syndication)のページに記載されています。

| 機能 | 用途 | 主なパラメータ | 呼び出しあたり（USD） | 1,000呼び出しあたり（USD） | 課金単位と備考 | 実地テスト結果（12月14日） |
| --- | --- | --- | --- | --- | --- | --- |
| [`shopee/search`](https://everyinfra.com/ja/shopee-api/search?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab) | キーワードによる商品検索 | `keyword`、`country`、`limit` | $0.006403 | $6.403 | 1課金ブロック＝20件（`rows_per_unit=20`） | 2回成功（`sg`、`id`）＋1回422 |
| [`shopee/product_detail`](https://everyinfra.com/ja/shopee-api/product_detail?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab) | 商品詳細ページ | `url` | $0.001389 | $1.389 | 商品1件の取得ごと | 1回成功（`sg`） |
| [`shopee/reviews`](https://everyinfra.com/ja/shopee-api/reviews?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab) | 購入者レビュー一覧 | `url` | $0.013069 | $13.069 | 1ページごと（1ページ目は約20件のレビュー＋`next_page_token`） | 1回成功（`sg`、レビュー20件） |
| [`shopee/shop_info`](https://everyinfra.com/ja/shopee-api/shop_info?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab) | ショップのプロフィールと注目商品 | `shop`、`country` | $0.000556 | $0.556 | ショップ1件の取得ごと。返信率と注目商品の販売数を含む | 1回成功（`sg`） |
| [`shopee/trending_searches`](https://everyinfra.com/ja/shopee-api/trending_searches?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab) | 地域別のトレンドキーワード | `country`、`limit` | $0.000556 | $0.556 | 順位、画像URL、タイムスタンプ。検索ボリュームは含まない | 1回成功（`sg`、10キーワード） |
| `shopee/profile` | 商品とショップのプロフィール | `url`、任意で`country` | $0.005597 | $5.597 | `available=true`。在庫、価格帯、ショップオブジェクト | 実地テスト未実施 |
| `shopee/shop` | ショップの商品一覧 | `shop`、任意で`country`、`page_token` | $0.001389 | $1.389 | `available=true`。1ページ20件、最大100件 | 実地テスト未実施 |
| `shopee/product_specs` | 商品の詳細仕様 | `url`、任意で`country` | $0.000556 | $0.556 | `available=true`。仕様、属性、SKU一覧 | 実地テスト未実施 |
| `shopee/categories` | マーケットプレイスのカテゴリツリー | 任意で`country`（`sg`のみ）、`limit` | $0.000556 | $0.556 | `available=true`。シンガポール（`sg`）のみ | 実地テスト未実施 |
| `shopee/search_suggest` | 検索オートコンプリート候補を取得 | `keyword`、任意で`country`（`sg`のみ）、`limit` | $0.000556 | $0.556 | `available=true`。シンガポール（`sg`）のみ | 実地テスト未実施 |

呼び出し単位の料金を、返却されたレコード1,000件あたりのコストに換算すると、ユニットエコノミクスは大きく変わります。`shopee/search`は20件単位で課金されるため（`rows_per_unit: 20`）、`limit: 20`を指定すると商品検索結果1,000件あたり`$0.006403 ÷ 20 × 1000 = $0.3202`になります。テスト中に`limit: 5`を指定しても20件分の1ブロック（$0.006403）が丸ごと課金されるため、実質コストは4倍の1,000件あたり$1.2806に上がります。`shopee/reviews`では、20件のレビューを含む最初のページが$0.013069なので、レビュー1,000件あたり$0.6535になります。本番の検索クエリで`limit: 20`を指定することが、1件あたりのコストを抑える最も簡単な方法です。

![実際に呼び出してテストしたShopeeの5つの機能について、EveryInfraのカタログ上の1,000呼び出しあたり料金と、1,000件あたりの実質料金をUSDで比較した横棒グラフ。1,000呼び出しあたり：shopee/reviews $13.069、shopee/search $6.403、shopee/product_detail $1.389、shopee/shop_info $0.556、shopee/trending_searches $0.556。1,000件あたりの実質料金：shopee/search（limit 20）は$0.3202（ティール色で強調）、shopee/search（limit 5）は$1.2806、shopee/reviews（1ページ20件）は$0.6535。2026年12月14日時点のEveryInfraカタログと実際の呼び出しに基づく。](https://everyinfra.com/articles/shopee-data-api-recommendation/fig-03-per-1k-cost-bar.en.light.svg)

### 呼び出し課金型のShopee APIを購入する前に確認すべき5つのポイント

複数の商用データベンダーがShopeeのエンドポイントを提供しており、料金体系、月額最低利用料、スキーマの保証内容はそれぞれ異なります。契約前に必ず各ベンダーの公式料金ページで最新の料金を確認し、次の5つの運用上のポイントをテストしてください。

第1に、対応マーケットと統一料金を確認します。Shopeeは東南アジアの6マーケット（`id`、`my`、`ph`、`sg`、`th`、`vn`）、台湾（`tw`）、中南米の4マーケット（`br`、`cl`、`co`、`mx`）で展開しています。1つのエンドポイントで、地域ごとの追加料金なしに`country`でサイトを切り替えられるかを確認してください。第2に、課金ブロックとページネーションを確認します。ページごとに個別に課金されるか、指定したlimitが少なくてもブロック全体が消費されるかをチェックしてください。

第3に、エラー時と結果が空の場合の課金をテストします。バッチ処理では、国コードの入力ミスや出品の削除が頻繁に起こります。EveryInfraでは、HTTP 422エラーとHTTP 429のレート制限は$0で、結果が空であることが確認された場合は`charge_id`で返金されます。第4に、識別子の一貫性を確認します。Shopeeの出品データでエンドポイントをスムーズに連携させるには、`shop_id`と`item_id`の両方（または`https://shopee.<tld>/product/<shop_id>/<item_id>`）が必要です。第5に、スクリプト向けのRESTエンドポイントとAIツール向けのリモートMCPの両方が提供されているかを確認します。

## Shopee APIを6回実際に呼び出したら何が返ってきたのか

2026年12月14日00:20:07〜00:21:43（UTC+8）に、環境変数で渡したAPIキーを使い、`https://api.everyinfra.com/api/v1/social`へ7件の同期リクエストを送信しました。内訳は、有効なShopeeの呼び出し6件と、無効な国コードによる422エラーのテスト1件です。また00:24:16〜00:26:21（UTC+8）には、調査用に`youtube/search`を2件、`youtube/transcript`を6件呼び出しました。15件の呼び出し全体の費用は$0.031044（Shopeeが$0.028376、YouTubeが$0.002668で、字幕のない動画4件は$0）でした。

```bash
# Example 1: Search Singapore storefront (use limit=20 in production to fill the billing block)
curl -s https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"shopee","action":"search","params":{"keyword":"phone case","country":"sg","limit":5}}'

# Example 2: Fetch product detail using canonical shop_id/item_id URL
curl -s https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"shopee","action":"product_detail","params":{"url":"https://shopee.sg/product/1628256721/56357710696"}}'
```

次の表は、Shopeeへのすべてのリクエストについて、正確なUTC+8、パラメータ、HTTPステータス、ペイロードサイズ、課金額（USD）を記録したものです。

| タイムスタンプ（UTC+8） | 機能 | 主なパラメータ | HTTP | 返却されたペイロード | charged_usd |
| --- | --- | --- | --- | --- | --- |
| 2026-12-14 00:20:07 | `shopee/search` | `keyword="phone case"`、`country="sg"`、`limit=5` | 200 | シンガポールの商品5件（SGD） | $0.006403 |
| 2026-12-14 00:20:21 | `shopee/search` | `keyword="kemeja pria"`、`country="id"`、`limit=5` | 200 | インドネシアの商品5件（IDR） | $0.006403 |
| 2026-12-14 00:20:34 | `shopee/product_detail` | `url="https://shopee.sg/product/1628256721/56357710696"` | 200 | 商品オブジェクト1件（SGD 59.89、評価4.96、レビュー56件） | $0.001389 |
| 2026-12-14 00:21:15 | `shopee/reviews` | `url="https://shopee.sg/product/1628256721/56357710696"` | 200 | レビュー20件（1ページ目）＋`next_page_token` | $0.013069 |
| 2026-12-14 00:21:27 | `shopee/shop_info` | `shop="1628256721"`、`country="sg"` | 200 | ショップオブジェクト1件（商品163点、フォロワー400人）＋注目商品 | $0.000556 |
| 2026-12-14 00:21:34 | `shopee/trending_searches` | `country="sg"`、`limit=10` | 200 | ランキング上位の検索語10件（1位は`iPhone 18 Pro Max`） | $0.000556 |
| 2026-12-14 00:21:43 | `shopee/search` | `keyword="phone case"`、`country="xx"` | 422 | 有効な国コード11件を列挙した`invalid_value` | $0 |

![「Shopee競合モニタリングパイプライン」と題した5段階のワークフロー図。ステップ1：shopee/trending_searchesで上位キーワードを把握（$0.000556）。ステップ2：shopee/searchでshop_id、item_id、商品URLを取得（$0.006403）。ステップ3：shopee/product_detailで詳細価格とレビュー数を記録（$0.001389）。ステップ4：shopee/shop_infoで返信率と注目商品の販売数を補完（$0.000556）。ステップ5：shopee/reviewsで毎週1ページ目のレビューとSKUバリエーションの構成を取得（$0.013069）。分岐として、無効な入力はHTTP 422で停止し、課金は$0となることを示している。](https://everyinfra.com/articles/shopee-data-api-recommendation/fig-02-shopee-live-flow.en.light.svg)

### 発見1：マーケットによって通貨の桁数とlocationフィールドが異なる

00:20:07（UTC+8）に[Shopee Singapore](https://shopee.sg/)（`country: "sg"`）で`"phone case"`を検索すると、小数点付きのシンガポールドル（SGD）建ての商品が5件返されました。価格はSGD 4.07、4.25、5.88から59.99、72.49までで、17.8倍の開きがあります。5件中3件には`location: "Overseas"`が含まれていましたが、2件（SGD 59.99のQuad Lockのケースと、SGD 4.25のケース）には`location`がありませんでした。

その14秒後の00:20:21（UTC+8）にShopee Indonesia（`country: "id"`）で`"kemeja pria"`（メンズシャツ）を検索すると、整数のルピア（IDR）建ての商品が5件返されました。価格はRp 39,500、Rp 57,620、Rp 145,000からRp 200,000、Rp 219,000までで、5.5倍の開きがあります。こちらでは5件中3件で`location`がインドネシアの具体的な都市名（`KOTA PEKALONGAN`、`KOTA SURAKARTA (SOLO)`、`KOTA JAKARTA PUSAT`）となり、2件では欠落していました。複数マーケットのデータを扱うデータウェアハウスでは、元の価格と併せて通貨コードを保存し、小数と整数の表記を区別したうえで、`location`列にnullを許容する必要があります。

| 検索呼び出し（2026-12-14 UTC+8） | 市場 | 通貨 | 最低／最高価格 | 価格差 | `location`の有無 |
| --- | --- | --- | --- | --- | --- |
| `phone case`（`00:20:07`） | `sg` | SGD（小数点以下2桁） | 4.07 / 72.49 | 17.8× | 3/5（`Overseas`） |
| `kemeja pria`（`00:20:21`） | `id` | IDR（整数） | 39,500 / 219,000 | 5.5× | 3/5（都市名） |

![2026年12月14日00:20（UTC+8）に実際にshopee/searchを呼び出して得た上位5件の価格を並べた横棒グラフ。左のパネルはシンガポールのphone caseの価格（SGD）：4.07、4.25、5.88、59.99（追跡対象のQuad Lock商品をティール色で強調）、72.49で、17.8倍の幅。右のパネルはインドネシアのkemeja priaの価格（IDR）：39,500、57,620、145,000、200,000、219,000で、5.5倍の幅。各パネルはそれぞれの通貨の軸を使用している。](https://everyinfra.com/articles/shopee-data-api-recommendation/fig-04-search-price-dist-bar.en.light.svg)

### 発見2：エンドポイント間でSGD 0.10の価格差と表示されない販売数

シンガポールの最初の商品（`https://shopee.sg/product/1628256721/56357710696`）を使い、`shopee/product_detail`、`shopee/reviews`、`shopee/shop_info`を53秒以内（00:20:34〜00:21:27 UTC+8）に連続して呼び出しました。4つのレスポンスを並べて比較すると、自動価格改定や商品スコアリングに直接影響する2つの癖が見えてきます。

| フィールド／指標 | `shopee/search`（00:20:07） | `shopee/product_detail`（00:20:34） | `shopee/shop_info`の注目商品（00:21:27） | `shopee/reviews`（00:21:15） |
| --- | --- | --- | --- | --- |
| 表示価格 | `59.99` SGD | `59.89` SGD（SGD 0.10安い） | `59.99` SGD（`original_price`：`59.99`） | — |
| 評価と評価件数 | 返されない | `rating`：`4.96`、`review_count`：`56` | `rating`：`4.96`、`rating_count`：`56` | 星5つが20件、うち18件に詳細評価あり |
| 販売数といいね数 | 返されない | 返されない | `sold_count`：`201`、`recent_sold_count`：`58`、`liked_count`：`62` | — |
| ストアの運営指標 | `shop_id`：`1628256721`のみ | `shop_name`：`Quad Lock Store` | フォロワー400人、商品163点、評価4.89、応答率82%、応答時間10,779秒、`is_official_shop: false` | — |
| SKUバリエーションの詳細 | なし | 箇条書き5項目の商品説明 | なし | iPhoneの`variant`文字列と`sku_id`値がそれぞれ11種類 |

第1に、検索カードと商品ページの間で価格がわずかに異なる場合があります。Quad Lock MAG Phone Caseについて、`shopee/search`と`shopee/shop_info`はいずれもSGD 59.99を返しましたが、`shopee/product_detail`はSGD 59.89を返しました。カタログのフィールド注記にも、ストアの表示価格は検索カードの価格とわずかに異なる場合があると記載されています。値下げアラートでは、前日の`search`の価格と当日の`product_detail`の価格を比較してはいけません。時系列データはすべて1つのエンドポイントに固定してください。

第2に、累計販売数は`shopee/search`にも`shopee/product_detail`にも含まれていませんでした。ショップ`1628256721`に対して`shopee/shop_info`（$0.000556）を呼び出すと、同じケースが`featured_product`として返され、`sold_count: 201`、`recent_sold_count: 58`、`liked_count: 62`が含まれていました。この$0.000556の呼び出しでは、ストアの開設日（`2025-09-09T06:31:45+00:00`）と最終アクティビティ（`2026-12-13T16:11:43+00:00`）も取得できました。さらに、高評価256件に対し低評価6件（好評率97.7%）、応答率82%（平均応答時間10,779秒、約3.0時間）、キャンセル率0%という情報も得られました。週1回の`shopee/shop_info`の取得を加えれば、競合ストアの健全性を最小限のコストで確認できます。

![2026年12月14日00:20:34および00:21:27（UTC+8）に取得したEveryInfraのライブJSONレスポンスのスクリーンショット。shopee/product_detailとshopee/shop_infoを比較し、価格59.89 SGDと59.99 SGD、sold_count 201、recent_sold_count 58、billing.charged_usdをティール色の枠で強調し、アカウント残高フィールドはマスクしています。](https://everyinfra.com/articles/shopee-data-api-recommendation/img-api-response-screenshot.webp)

*シンガポールの同一出品に対するshopee/product_detail（SGD 59.89）とshopee/shop_info（SGD 59.99、sold_count 201）のライブJSONの比較。* [EveryInfra APIレスポンスのスクリーンショット](https://api.everyinfra.com/api/v1/social/catalog)

以下は、`shopee/product_detail`のライブレスポンスの抜粋です（長い商品説明の箇条書きとアカウント残高フィールドは省略し、それ以外の値はすべてそのまま掲載しています）。

```text
{
  "id": "req_1ceab51910244e05",
  "platform": "shopee",
  "action": "product_detail",
  "results": {
    "id": 56357710696,
    "url": "https://shopee.sg/product/1628256721/56357710696",
    "name": "Quad Lock MAG Phone Case for iPhone - All Devices",
    "price": 59.89,
    "currency": "SGD",
    "rating": 4.96,
    "review_count": 56,
    "shop_name": "Quad Lock Store",
    "platform": "shopee",
    "rating_scale": 5
  },
  "billing": { "charged": true, "charged_usd": 0.001389 }
}
```

### 検証結果3：レビュー本文は20件中1件と少ないが、SKUバリエーションから実需が見える

00:21:15（UTC+8）に、`shopee/reviews`は1ページ目で20件のレビューを返しました（`has_more: true`、全56件のうち2ページ目を取得するための`next_page_token`付き）。この20件の全フィールドを確認すると、東南アジアのマーケットプレイスにおけるレビューの重要な構造上の特徴が見えてきます。

| レビューサンプルの属性（20件、2026-10-28〜2026-12-13） | 件数 | 割合 | 分析における実務上のポイント |
| --- | --- | --- | --- |
| 星5つ評価＋`is_verified_purchase: true` | 20 / 20 | 100% | 全件が購入確認済みの注文によるもの |
| `text`の本文あり（画像3枚、動画1本、購入者タグ3つも付属） | 1 / 20 | 5% | 95%は星評価のみ。NLPパイプラインには複数ページの取得が必要 |
| 3つの詳細評価（商品品質、販売者の対応、配送）をすべて含む | 18 / 20 | 90% | 2件（2026-12-10と2026-11-01）は詳細評価のキーが欠落 |
| 匿名購入者フラグ（`is_anonymous: true`） | 6 / 20 | 30% | 残る14件は匿名でない購入者ハンドルを含むため、レポートでは削除すること |
| iPhone 18シリーズのバリエーション（`iPhone 18 Pro Max` 6件＋`iPhone 18 Pro` 2件） | 8 / 20 | 40% | レビュー本文がなくても売れ筋SKUの構成がわかる |
| iPhone 15シリーズのバリエーション（`Pro Max` 2件＋`Plus` 1件＋`Pro` 1件） | 4 / 20 | 20% | 旧モデルにも安定したロングテール需要がある |
| iPhone 17／16／14／11シリーズのバリエーション（3件、2件、2件、1件） | 8 / 20 | 40% | 4シリーズにまたがる（20件全体で6シリーズ、11種類の`sku_id`値） |

20件のサンプルのうち、`text`フィールドを含むレビューは、2026-10-29に写真3枚と動画1本付きで投稿された1件だけでした。残る19件には本文がなかったため、テキスト分析には複数ページの取得が必要です。`variant`、`sku_id`、`posted_at`を追跡すると、2026-11-20から2026-12-13まで毎週新しいレビューが投稿されていることがわかります。2026-12-02から2026-12-13の間には10件のレビューが投稿され（2026-12-03に2件、2026-12-09に2件）、iPhone 18モデルが40%を占めました。

これらの数値を、19秒後（00:21:34 UTC+8、$0.000556）に呼び出した`shopee/trending_searches`と照合しました。シンガポールの1位は`iPhone 18 Pro Max`で、`Apple Airpods Pro 3`（2位）、`Owala Water Bottle 24oz`（3位）、`Kodak Slidetag`（4位）が続きました。5位から10位は`iPhone Duo`、`Apple Flagship`、`Clothes For Women`、`Suede Shoes`、`16 Pro Max Phone`、`Baggy Pants`でした。上位10語のうち6語が電子機器とApple製品です。ランキングの順位とレビューの`variant`の比率を組み合わせれば仕入れの参考指標になりますが、このサンプルはレビュー20件のみが対象です。

| 順位 | トレンドキーワード（`sg`、00:21:34 UTC+8） | カテゴリ分類 |
| --- | --- | --- |
| 1 | `iPhone 18 Pro Max` | 電子機器／Apple |
| 2 | `Apple Airpods Pro 3` | 電子機器／Apple |
| 3 | `Owala Water Bottle 24oz` | ライフスタイル |
| 4 | `Kodak Slidetag` | 家電 |
| 5 | `iPhone Duo` | 電子機器／Apple |
| 6 | `Apple Flagship` | 電子機器／Apple |
| 7 | `Clothes For Women` | ファッション |
| 8 | `Suede Shoes` | ファッション |
| 9 | `16 Pro Max Phone` | 電子機器／Apple |
| 10 | `Baggy Pants` | ファッション |

![2026年12月14日00:21:15（UTC+8）に取得したshopee/reviewsのライブデータ20件における、SKUバリエーションのシリーズ別横棒グラフ。iPhone 18シリーズが8件（40%、ティールで強調：6 Pro Maxが6件、Proが2件）で最多、続いてiPhone 15シリーズが4件（20%）、iPhone 17シリーズが3件（15%）、iPhone 16シリーズが2件（10%）、iPhone 14シリーズが2件（10%）、iPhone 11シリーズが1件（5%）。サブタイトルには、レビュー本文を含むのは20件中1件のみと注記されています。](https://everyinfra.com/articles/shopee-data-api-recommendation/fig-05-reviews-variant-share-bar.en.light.svg)

### 発見4：無効なcountryの入力はHTTP 422で停止し、課金は$0

00:21:43（UTC+8）に`shopee/search`へ`"country": "xx"`を送信したところ、[IETF RFC 9110](https://datatracker.ietf.org/doc/html/rfc9110)に従ってHTTP 422が返されました。レスポンスは`invalid_value`で、課金は$0、さらに`allowed`配列が含まれていました。メッセージは`` `country` must be one of: br, cl, co, id, mx, my, ph, sg, th, tw, vn (got 'xx') ``です。この11コードは、東南アジアの6市場（`id`、`my`、`ph`、`sg`、`th`、`vn`）、台湾（`tw`）、中南米の4市場（`br`、`cl`、`co`、`mx`）をカバーしています。本番環境のワーカーはHTTP 422をリトライ不可のクライアント側バグとして扱い、バックオフ付きリトライはHTTP 429のレート制限に限定してください。

| HTTPステータス | トリガー | 課金結果 | 推奨されるクライアント側の対応 |
| --- | --- | --- | --- |
| 200（データあり） | 有効なリクエストでデータを返却 | カタログ単価で課金 | データを保存し、`charged_usd`を記録 |
| 200（結果が空） | 対象に公開データがない | `charge_id`で返金 | リトライせず、商品のステータスを確認 |
| 401 | APIキーがない、または無効 | $0 | `Authorization`ヘッダーを確認 |
| 422 | 無効なenumまたはパラメータ（`country: "xx"`） | $0 | `allowed`リストに沿ってペイロードを修正 |
| 429 | レート制限の超過 | $0 | `retry_after`だけ待ってからリトライ |

## Shopee APIの月額費用はいくら？

EveryInfraの2026年12月14日時点のカタログ価格では、東南アジアの基本的なモニタリングワークフローの費用は**30日間（4週間）で$13.24**です。この予算には、1日20回のキーワード検索、1日100件の競合商品詳細、週100回の1ページ目のレビュー取得が含まれます。以下の金額はすべて、カタログ単価から算出したUSDの見積もりです。実際の請求額は、実際のリクエスト数とページネーションの深さに応じて決まります。

| モニタリングの規模 | 月間リクエストの内訳（30日／4週間） | 計算式（2026-12-14時点のカタログ単価） | 月額見積もり（USD） |
| --- | --- | --- | --- |
| **基本シナリオ：東南アジアの競合トラッカー** | 検索20回/日（600）＋詳細100件/日（3,000）＋レビュー100回/週（400） | `600×$0.006403 + 3000×$0.001389 + 400×$0.013069` = `$3.84 + $4.17 + $5.23` | **$13.24** |
| 軽量な探索：3市場の商品リサーチ | ランキング取得3回/週（12）＋検索10回/日（300）＋詳細20件/日（600） | `12×$0.000556 + 300×$0.006403 + 600×$0.001389` | **$2.76** |
| ストア健全性監査：競合200店舗を毎週 | `shop_info` 200回/週（800）＋新着商品の詳細50件/週（200） | `800×$0.000556 + 200×$0.001389` | **$0.72** |
| 複数市場のピーク時キャンペーン（4サイト×300 SKU） | 検索80回/日（2,400）＋詳細300件/日（9,000）＋レビュー300回/週（1,200） | `2400×$0.006403 + 9000×$0.001389 + 1200×$0.013069` | **$43.55** |

$13.24の基本シナリオでは、支出の39.5%（$5.23）をレビュー、31.5%（$4.17）を商品詳細、29.0%（$3.84）をキーワード検索が占めます。月々の支出を予測可能に保つ手段は3つあります。第1に、すべての検索呼び出しで`limit: 20`を指定し、$0.006403の1ブロックあたり20件を取得します。`limit: 5`では75%が無駄になります。第2に、`shopee/reviews`（1ページあたり$0.013069）の前に毎日の`shopee/product_detail`チェック（1回あたり$0.001389）を挟み、`review_count`が増えたときだけレビューを取得します。第3に、競合100店舗すべてに週1回の`shopee/shop_info`チェック（月400回の呼び出し）を追加しても、増えるのは月$0.22だけです。

![Shopeeモニタリングの4つの規模における30日間のAPI費用を比較した、USD建ての積み上げ横棒グラフ。ストア健全性監査$0.72、軽量な探索$2.76、東南アジアの競合トラッカー（基本）$13.24（ティールで強調：レビュー$5.23、商品詳細$4.17、検索$3.84）、複数市場のピーク時キャンペーン$43.55。2026年12月14日時点のEveryInfraのカタログ単価から算出。](https://everyinfra.com/articles/shopee-data-api-recommendation/fig-06-monthly-budget-chart.en.light.svg)

**EveryInfraのShopee APIでできない4つのこと**

第1に、非公開のストア記録の読み取りや書き込みアクションは実行できません。注文詳細、購入者の配送先住所、入金明細、在庫の編集、価格の更新、出品の作成は、Shopee Open Platformに限られます。第2に、`shopee/trending_searches`は検索ボリュームやクリック数を返しません。返すのは順位、サムネイルURL、収集時刻のみです。

第3に、`shopee/search`と`shopee/product_detail`では`sold_count`フィールドが保証されません。今回のライブテストでは、販売数は`shopee/shop_info.featured_product`の中にしか現れませんでした。通常の商品をランク付けするには、検索順位と`review_count`の増減を組み合わせる必要があります。第4に、`shopee/reviews`はすべての件にレビュー本文が含まれることを保証しません。20件のサンプルのうち19件に`text`フィールドがなかったため、テキスト分析には複数ページの取得が必要です。

## 別のShopeeデータ取得手段が適しているのはどんなとき？

手段を決める基準は4つです。ストアの所有の有無、書き込み権限、週あたりの取得件数、Cookieやドライバーを保守するチームの余力です。自店舗の注文処理、在庫の編集、公式アフィリエイトの成果計測には、呼び出しごとに課金されるAPIではなくShopeeの公式チャネルが必要です。20件の出品を一度だけ調査する程度なら、ライセンスを確認したうえでオープンソースのスクリプトを使えます。

| ユースケース | 推奨ルート | 理由と適用範囲 |
| --- | --- | --- |
| 注文の同期、ラベル印刷、荷物の分割、ERP／WMSの在庫更新 | Shopee Open Platform | 非公開の注文データへのアクセス権と書き込み権限を得られる唯一の手段。365日間のショップ認可とISVのセキュリティ審査が必要 |
| キャッシュバックポータル、セール情報フィード、コミッション帰属付きのクリエイターリンクの運営 | Shopee Affiliate Open API | 公式のアフィリエイトトラッキングリンクとコンバージョンレポートを発行できる唯一の手段 |
| 授業の課題や、学習用に商品20件を1回だけ取得するサンプル | GitHubのオープンソースプロジェクト | API料金は$0。商用で再利用する前に、MITライセンスか作者の明示的な許可を確認 |
| 複数国にわたる競合の価格、順位、ショップの健全性、SKU別レビューを毎日追跡 | 呼び出し課金型API（EveryInfraなど） | Shopeeアカウントも出店者の同意も不要。1つのパラメータで11市場に対応。主要シナリオで月額$13.24 |
| 社内の利益率と競合価格を組み合わせた越境ブランド分析 | 併用：Open Platform＋従量課金API | 社内の売上と純入金額はOpen Platformから、公開されている競合価格とレビューのバリエーションは従量課金APIから取得し、`item_id`と日付で結合 |

## Shopee APIをPythonスクリプトやAIツールとつなぐには？

EveryInfraのAPIキー1つで、従来のPythonバッチ処理にも、リモートMCP経由の最新AIコーディングアシスタントにも対応できます。

### 方法1：Pythonで価格とレビュー数を毎日監視する（`requests`）

SeleniumスクリプトからREST APIに移行すると、WebDriverのバイナリ、Cookieの管理、プロキシのローテーション処理が不要になります。以下のコードは[Python Requests docs](https://requests.readthedocs.io/en/latest/)に沿っており、2026年12月14日時点の実際のペイロードのキーを反映しています。ローカル用のテンプレートとしてご利用ください（基盤となるエンドポイントは直接検証済みですが、このファイル全体は実行していません）。

```text
import csv
import datetime
import os
import requests

API = "https://api.everyinfra.com/api/v1/social"
HEADERS = {"Authorization": f"Bearer {os.environ['EVERYINFRA_API_KEY']}"}
URLS = ["https://shopee.sg/product/1628256721/56357710696"]

today = datetime.date.today().isoformat()
with open("shopee_daily.csv", "a", newline="", encoding="utf-8") as f:
    writer = csv.writer(f)
    for product_url in URLS:
        resp = requests.post(
            API,
            headers=HEADERS,
            timeout=60,
            json={"platform": "shopee", "action": "product_detail", "params": {"url": product_url}},
        )
        if resp.status_code == 422:
            raise ValueError(resp.json())
        resp.raise_for_status()
        payload = resp.json()
        item = payload["results"]
        writer.writerow([
            today,
            item["id"],
            item["name"],
            item["price"],
            item["currency"],
            item.get("rating"),
            item.get("review_count"),
            payload["billing"]["charged_usd"],
        ])
```

`URLS`に競合のURLを100件登録した場合、1日1回の実行で$0.1389（30日で$4.17）かかります。HTTP 422ですぐに例外を送出すれば、不正なURLでリトライを繰り返して無駄にコストを消費することを防げます。

### 方法2：Claude CodeとAIエージェント向けのリモートMCP設定

AIアシスタント上で随時リサーチを行う場合は、MCP対応クライアントの接続先を`https://api.everyinfra.com/mcp`に設定します。このリモートサーバーは、2025-06-18版MCP仕様の[Streamable HTTP](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)、[OAuth 2.1](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization)、[MCP Tools](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)に準拠しています。[Claude Code MCP docs](https://code.claude.com/docs/en/mcp)に従い、設定例として以下のJSONブロックを`.mcp.json`に追加してください（ここでは対話的には実行していません）。OAuthやスケジュール実行を含む完全な設定方法は、[リモートMCP設定ガイド](https://everyinfra.com/ja/guides/remote-mcp-setup?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)と[ChatGPTによるShopeeの週次リサーチ](https://everyinfra.com/ja/blog/chatgpt-agent-shopee-weekly-product-research?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)をご覧ください。

```text
{
  "mcpServers": {
    "everyinfra": {
      "type": "http",
      "url": "https://api.everyinfra.com/mcp",
      "headers": {
        "Authorization": "Bearer ${EVERYINFRA_API_KEY}"
      }
    }
  }
}
```

接続後は、シンガポールやブラジルのトレンド検索を調べ、`everyinfra_call_api`で検索上位の商品を取得するようアシスタントに指示できます。対応プラットフォームの一覧は[MCPサーバー](https://everyinfra.com/ja/mcp-server?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)のページをご覧ください。

## Shopeeのデータ収集にはどのようなコンプライアンスとプライバシーの制約があるのか？

どの手段にも、プラットフォーム上および法令上の義務が伴います。以下は2026年12月14日に確認した一次資料のポリシーと法令をまとめたもので、技術的な参考情報であり、法的助言ではありません。

第1に、プラットフォームの規約と購入者の個人データを尊重してください。Shopee Open Platform上のアプリは、[Data Protection Policy](https://open.shopee.com/policy)と[Sensitive Data Access Guide](https://open.shopee.com/developer-guide/718)に従う必要があります。これらのルールでは、購入者の氏名、電話番号、メールアドレス、住所がデフォルトでマスクされ、承認済みISVアプリにはIP許可リストが適用されます。公開レビューであっても、匿名化されていない`author_name`の文字列から個人を特定できる場合があります。当社の分析では、購入者個人のハンドル名をすべて除外し、評価、タイムスタンプ、SKUバリエーションのみを集計しました。

第2に、各地域のデータ保護法令を確認してください。シンガポールでは個人データ保護法（PDPA）が施行されており、詳細は[PDPC overview](https://www.pdpc.gov.sg/overview-of-pdpa/the-legislation/personal-data-protection-act)と[Singapore Statutes Online (PDPA 2012)](https://sso.agc.gov.sg/Act/PDPA2012)に記載されています。これらの法令は、個人を特定できるデータを規制する一方で、業務上の連絡先情報とは区別しています。

中国本土から運用するチームは、さらに4つの一次資料も確認してください。2024年9月30日の[网络数据安全管理条例（中国語）](https://www.cac.gov.cn/2024-09/30/c_1729384452307680.htm)第18条は、自動収集における影響評価と運営妨害の禁止を定めています。2021年8月20日の[个人信息保护法（中国語）](https://www.cac.gov.cn/2021-08/20/c_1631050028355286.htm)第6条は、個人データの処理を必要最小限の範囲に限定しています。2025年の[反不正当竞争法（中国語）](https://www.cnipa.gov.cn/art/2026/5/20/art_104_206437.html)第13条第3項は、技術的な管理措置を回避して他の事業者のデータを取得することを禁じています。最高人民法院の[指導性案例第262号（2025年8月28日、中国語）](https://www.court.gov.cn/shenpan/xiangqing/474451.html)は、元のプラットフォームのサービスを代替する大量スクレイピングを扱っています。このセクションは公開データの収集方法とその範囲のみを扱うもので、法的助言ではありません。

## 業界動向：2026年後半、Shopeeのエコシステムで何が変わったのか？

2026年12月14日に確認した、日付が明確な5つの動きは、2027年に向けて出店者や開発者がShopeeをどう監視するかに影響します。

- **2026-12-12（12.12大型キャンペーン終了）**：[ShopBack Singapore's October 8, 2026 guide](https://www.shopback.sg/blog/savings/shopee-10-10-11-11-12-12-sale)によると、2026年のShopeeの11.11は11月11日、12.12は12月12日に開催されました。1件の注文で併用できるバウチャーは3枚（プラットフォーム、送料無料、ショップ）までです。**読者にとっての意味**：大型キャンペーンの前後でサンプリング用エンドポイントを1つに固定し、毎回の実行で通貨とタイムスタンプを記録しましょう。
- **2026-12-01（インドネシアでGratis Ongkir XTRAの手数料引き上げ）**：[SellerFee's 2026 Indonesia guide](https://sellerfee.app/en/guides/shopee-indonesia-fees-2026)によると、Mall以外のショップは12月1日に（Mallは2027年1月1日に）引き上げられました。料率は3～3.5ポイント上昇し、商品あたりの上限額はRp 40,000からRp 60,000（特殊サイズはRp 80,000）に引き上げられ、さらに完了した注文1件ごとにRp 1,250が加算されます。シンガポールについては、[OneCart's 2026 fee guide](https://www.getonecart.com/shopee-seller-fees)によると、2026年1月1日時点で取引手数料は3.27%、Mall以外の販売手数料は7.6%～12%（Mallは15.26%）です。**読者にとっての意味**：プラットフォームの手数料率が上がると出店者はカタログ価格の見直しを迫られるため、12月の価格追跡は利益率の確保に直結します。
- **2026-11-10（Sea Limited 2026年第3四半期決算）**：Seaの[Q3 2026 Results PDF](https://cdn.sea.com/investor/3Q2026/VZJl6wXWX76O8otphvf6/2026.11.10+Sea+Third+Quarter+2026+Results.pdf)（[Sea Investor Relations](https://www.sea.com/investor)より）によると、Shopeeの注文数は4.5 billion件（前年比+25.5%）、GMVはUS$39.7 billion（+23.3%）でした。GAAPベースの売上高はUS$6.1 billion（+41.3%）、コアマーケットプレイス売上高は50.6%増のUS$4.6 billion、調整後EBITDAはUS$269.2 million（+44.7%）に達しました。**読者にとっての意味**：広告の成長が加速すると、検索上位枠の入れ替わりが激しくなります。検索ランキング上位20件を毎週追跡すれば、有料・オーガニック双方の変動を捉えられます。
- **2026-09-30および2026-09-10（Open Platformの更新）**：Shopee Singaporeは2026年9月30日に[Shopee Open API Authorisation Expiry](https://seller.shopee.sg/edu/article/12579)を公開しました。それに先立つ2026年9月10日には、Shopeeが[Developer Account Registration](https://open.shopee.com/developer-guide/12)を更新しています。**読者にとっての意味**：ショップの認可を受けたアプリは毎年の更新が必要です。公開市場のモニタリングをERPの認証情報と切り離しておけば、ショップのトークンが失効しても分析が止まりません。
- **2026-06-22（SeaとOpenAIがChatGPT内でShopee Appを提供開始）**：[2026年6月22日のプレスリリース](https://www.sea.com/news/406)で、SeaとOpenAIはChatGPT内のShopee Appを8市場で提供開始しました。あわせて、Shopeeの販売者向けにChatGPT for Businessのトライアルも開放されました。**読者にとっての意味**：会話型ショッピングが東南アジアのEコマースに広がりつつあります。MCP経由で構造化されたShopeeデータをAIアシスタントに接続すれば、競合の価格や評価をベンチマークしやすくなります。

| 市場 | 検証済みの2026年手数料ベンチマーク | 適用日／記載日 | 出典 |
| --- | --- | --- | --- |
| インドネシア（`id`） | Gratis Ongkir XTRA +3〜3.5ポイント、上限Rp 40,000→Rp 60,000、1注文あたりRp 1,250 | 2026-12-01（Mall以外） | SellerFee |
| シンガポール（`sg`） | 取引手数料3.27%、Mall以外7.6%〜12%、Mallは最大15.26% | 2026-01-01 | OneCart |

## よくある質問

### Shopeeには商品データ用の公式APIがありますか？

はい。Shopeeには公式チャネルが2つあります。販売者とISV向けの[Shopee Open Platform](https://open.shopee.com/)と、承認済みパブリッシャー向けの[Shopee Affiliate Open API](https://affiliate.shopee.sg/open_api)です。Open Platformは認可されたショップの商品、注文、在庫、物流を扱い、Affiliateはコミッション対象のオファーを照会します。2026年12月14日に確認したOpen Platformの公開ガイドには、認可されていない競合ストアの検索や競合レビューのダウンロードに使えるエンドポイントは記載されていません。

### ShopeeのAPIキーはどう申請すればよいですか？

Shopee Open Platformの場合は、`open.shopee.com`でアカウントを作成し、Individual Seller、Registered Business Seller、ISVのいずれかを選択して本人確認情報を提出します（[Registration Guide](https://open.shopee.com/developer-guide/12)）。その後、非公開APIの呼び出しにはショップの認可が必要です。東南アジアの主要市場や越境市場でマスクされていない購入者の個人情報を求めるISVは、ペネトレーションテストのレポートとサーバーIPの申告も必要です。Affiliate APIの場合は、まずShopee Affiliateに参加し、有効化のチケットを起票します。EveryInfraではShopeeの承認は不要です。[クイックスタートガイド](https://everyinfra.com/ja/docs?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab#quickstart)からキーを作成してください。

### ShopeeのAPIの料金はいくらですか？

2026年12月14日に確認したShopee Open PlatformとAffiliateの公開ドキュメントには、呼び出しごとの料金表は記載されていません。商用の手数料はShopeeの公式ポータルで直接ご確認ください。EveryInfraでは、`shopee/search`は20件ブロックあたり$0.006403（`limit=20`の場合1,000件あたり$0.3202）、`shopee/product_detail`は$0.001389です。`shopee/reviews`は1ページ（約20件のレビュー）あたり$0.013069、`shopee/shop_info`と`shopee/trending_searches`はそれぞれ$0.000556です。販売者向けの基本ワークフローは月額$13.24（30日、4週間）です。

### Shopeeの公式APIで競合の商品やレビューを取得できますか？

2026年12月14日に確認したShopee Open Platformのガイドでは、非公開APIにはショップオーナーによる明示的な認可が必要です（[Authorization Guide](https://open.shopee.com/developer-guide/20)）。Registered Business Sellerアカウントは自社ショップの運用に限定されます。これらのガイドには、競合検索や競合レビュー向けの公開エンドポイントは見当たりませんでした。ショップの同意なしに11市場の競合の公開価格、ショップ指標、レビューを取得するには、呼び出し単位課金のデータAPIを使用してください。

### Shopee Open APIの認可はいつ失効しますか？

[Developer Guide 20](https://open.shopee.com/developer-guide/20)によると、販売者の認可は最長365日で、失効前に更新が必要です。Shopee Singaporeも2026年9月30日の[認可失効に関するお知らせ](https://seller.shopee.sg/edu/article/12579)でこのルールを改めて示しています。また、各ショップの`access_token`認証情報は4時間ごとに失効するため（[Developer Guide 16](https://open.shopee.com/developer-guide/16)）、プログラムで更新する必要があります。

### オープンソースのShopeeスクレイパーがCookieやSMSログインを求めることが多いのはなぜですか？

最近のEコマースのストアフロントは、検索のページ送りやセッション状態をブラウザのトークンで保護しています。2026年12月14日の調査では、[オープンソースプロジェクトA](https://github.com/charlie0227/crawler_shopee)はパスワードとSMSによるログイン情報を`cookie.pkl`に保存する方式を記載していました。また、[プロジェクトB](https://github.com/warifp/Shopee-Scrape)と[プロジェクトC](https://github.com/paulodarosa/shopee-scraper)の最終コード更新はそれぞれ2021年と2023年です。公開されているREADMEには、検証済みのBAN率は記載されていません。Shopeeアカウントを管理せずに無人のサーバージョブを動かすなら、ステートレスで呼び出し単位課金のエンドポイントを使用してください。

### `shopee/reviews`の呼び出しで、テキストフィールドがほとんど空になるのはなぜですか？

2026年12月14日にシンガポールのレビュー20件でテストしたところ、19件（95%）に`text`がなく、本文があったのは1件（5%）のみでした。そのため、テキスト分析のパイプラインでは複数ページを取得する必要があります。ただし、20件すべてで`rating`、`posted_at`、`sku_id`、`variant`が返されました。これらのフィールドを使えば、テキストの感情分析だけに頼らずにSKU別の需要シェア（iPhone 18シリーズが40%など）を測定できます。

### 誤ったパラメータや空のShopeeクエリに料金を払わないようにするには？

バッチ処理のループを開始する前に、HTTPステータスと課金ルールを確認してください。EveryInfraでは、`"xx"`のような無効な国コードはHTTP 422で停止し、課金は$0です。エラーには有効な11のコード（`br`、`cl`、`co`、`id`、`mx`、`my`、`ph`、`sg`、`th`、`tw`、`vn`）がすべて表示されます。レート制限による429レスポンスも課金は$0で、結果が空と確認された場合は`charge_id`単位で自動的に返金されます。課金ブロックあたりの件数を最大化するため、`shopee/search`では必ず`limit: 20`を指定してください。

## クイックスタート

1. [クイックスタートガイド](https://everyinfra.com/ja/docs?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab#quickstart)を開いてEveryInfraのアカウントを作成し、キーを発行してクレジットをチャージします。シェルで`EVERYINFRA_API_KEY`をエクスポートします。
1. `GET https://api.everyinfra.com/api/v1/social/catalog?compact=1`を呼び出し、`platform == "shopee"`で絞り込みます。全10エンドポイントの最新の`price_usd`と`required_params`を確認します。
1. 上記の`curl`による検索例を、対象市場（`sg`、`id`、`my`、`mx`、`br`）で`limit: 20`を指定して実行します。`shop_id`、`item_id`、URLを保存します。
1. `shopee/product_detail`を毎日呼び出して価格と`review_count`を追跡し、`shopee/shop_info`は毎週実行します。レビュー数が増えたら`shopee/reviews`を呼び出します。
1. Pythonスクリプトをcronで毎日実行するか、MCPのJSONブロックをお使いのAIツールに追加します。HTTP 422は再試行不可として扱い、バックオフはHTTP 429の場合のみ行います。

完全なスキーマは[ShopeeスクレイピングAPI](https://everyinfra.com/ja/shopee-api?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)で確認でき、料金は[料金](https://everyinfra.com/app?ref=c1-zenn-legacy-b3&utm_source=zenn&utm_medium=syndication)で比較できます。[APIマーケット](https://everyinfra.com/ja/market?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)では126のプラットフォームを一覧でき、AIでの構成は[MCPサーバー](https://everyinfra.com/ja/mcp-server?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)で確認できます。越境ECの販売者は[1688スクレイピングAPI](https://everyinfra.com/ja/alibaba1688-api?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)、[TaobaoスクレイピングAPI](https://everyinfra.com/ja/taobao-api?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)、[JDスクレイピングAPI](https://everyinfra.com/ja/jd-api?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)もあわせてご覧ください。エンドツーエンドのワークフローについては、[ChatGPTによるShopeeの週次商品リサーチ](https://everyinfra.com/ja/blog/chatgpt-agent-shopee-weekly-product-research?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)と[マーケット間の価格差検証](https://everyinfra.com/ja/blog/cross-market-price-gap?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-ab)をご覧ください。

検証について：Shopee Open Platformのガイド（4、12、16、20、229、718）、APIドキュメント、ポリシーに関するお知らせ、Seller Education Hub、Affiliateポータルを確認しました。あわせて、Seaの2026年第3四半期の開示資料、4つのGitHubリポジトリ、GitHubのライセンス関連ドキュメント、MCPおよびIETFの仕様、シンガポールのPDPA、中国の法令、EveryInfraのカタログも確認しています。Shopeeへの実際の呼び出し7件とYouTubeの調査用呼び出し8件は、すべて2026年12月14日（00:20〜00:26 UTC+8）に実行しました。本記事はAIの支援を受けて執筆し、一次情報と生のペイロードをもとに当社チームがファクトチェックを行っています。

## 参考文献

1. Shopee Open Platform Home、Shopee、2026-12-14閲覧、https://open.shopee.com/
1. Developer Guide: Introduction、Shopee Open Platform、2024-11-11更新、2026-12-14閲覧、https://open.shopee.com/developer-guide/4
1. Developer Guide: Developer account registration、Shopee Open Platform、2026-09-10更新、2026-12-14閲覧、https://open.shopee.com/developer-guide/12
1. Developer Guide: API calls、Shopee Open Platform、2026-12-14閲覧、https://open.shopee.com/developer-guide/16
1. Developer Guide: Authorization and Authentication、Shopee Open Platform、2026-12-14閲覧、https://open.shopee.com/developer-guide/20
1. Developer Guide: Order Management、Shopee Open Platform、2026-12-14閲覧、https://open.shopee.com/developer-guide/229
1. Developer Guide: Requesting Access to Sensitive Data、Shopee Open Platform、2026-12-14閲覧、https://open.shopee.com/developer-guide/718
1. API Reference Portal、Shopee Open Platform、2026-12-14閲覧、https://open.shopee.com/documents
1. v2.product.get_item_base_info API Reference、Shopee Open Platform、2026-12-14閲覧、https://open.shopee.com/documents/v2/v2.product.get_item_base_info?module=89&type=1
1. v2.order.get_order_list API Reference、Shopee Open Platform、2026-12-14閲覧、https://open.shopee.com/documents/v2/v2.order.get_order_list?module=94&type=1
1. v2.order.get_order_detail API Reference、Shopee Open Platform、2026-12-14閲覧、https://open.shopee.com/documents/v2/v2.order.get_order_detail?module=94&type=1
1. v2.order.split_order API Reference、Shopee Open Platform、2026-12-14閲覧、https://open.shopee.com/documents/v2/v2.order.split_order?module=94&type=1
1. Important reminder for Open Platform policies、Shopee Open Platform、2021-10-11、2026-12-14閲覧、https://open.shopee.com/announcements/503
1. Significant OpenAPI Updates、Shopee Open Platform、2019-07-23、2026-12-14閲覧、https://open.shopee.com/announcements/400
1. Shopee Open Platform Data Protection Policy、Shopee Open Platform、2026-12-14閲覧、https://open.shopee.com/policy
1. Shopee Open API Authorisation Expiry、Shopee Singapore Seller Education Hub、2026-09-30、2026-12-14閲覧、https://seller.shopee.sg/edu/article/12579
1. Shopee Affiliate Open API Portal（ログインなしのクライアントシェル）、Shopee Singapore、2026-12-14閲覧、https://affiliate.shopee.sg/open_api
1. Shopee Singapore Storefront、Shopee、2026-12-14閲覧、https://shopee.sg/
1. Sea Limited Reports Third Quarter 2026 Results、Sea Limited、2026-11-10、2026-12-14閲覧、https://cdn.sea.com/investor/3Q2026/VZJl6wXWX76O8otphvf6/2026.11.10+Sea+Third+Quarter+2026+Results.pdf
1. Sea Limited Investor Relations、Sea Limited、2026-12-14閲覧、https://www.sea.com/investor
1. Sea and OpenAI Deepen Strategic Partnership to Drive AI Adoption and Innovation Across Southeast Asia and Brazil、Sea Limited、2026-06-22、2026-12-14閲覧、https://www.sea.com/news/406
1. オープンソースプロジェクトA（ShopeeのSeleniumスクレイパーのリポジトリ）、GitHub、最終プッシュ2026-11-24、2026-12-14閲覧、https://github.com/charlie0227/crawler_shopee
1. オープンソースプロジェクトAのコミット履歴、GitHub、2026-12-14閲覧、https://github.com/charlie0227/crawler_shopee/commits
1. オープンソースプロジェクトB（Shopeeスクレイピングのリポジトリ）、GitHub、最終プッシュ2021-08-24、2026-12-14閲覧、https://github.com/warifp/Shopee-Scrape
1. オープンソースプロジェクトBのコミット履歴、GitHub、2026-12-14閲覧、https://github.com/warifp/Shopee-Scrape/commits
1. オープンソースプロジェクトC（ShopeeのJSONスクレイパーのリポジトリ）、GitHub、最終プッシュ2023-10-15、2026-12-14閲覧、https://github.com/paulodarosa/shopee-scraper
1. オープンソースプロジェクトCのコミット履歴、GitHub、2026-12-14閲覧、https://github.com/paulodarosa/shopee-scraper/commits
1. オープンソースプロジェクトD（Shopee Affiliate APIのコミュニティドキュメントのリポジトリ）、GitHub、最終プッシュ2026-09-24、2026-12-14閲覧、https://github.com/bcat95/shopee-aff
1. オープンソースプロジェクトDのコミット履歴、GitHub、2026-12-14閲覧、https://github.com/bcat95/shopee-aff/commits
1. Licensing a repository、GitHub Docs、2026-12-14閲覧、https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository
1. REST API endpoints for repositories、GitHub Docs、2026-12-14閲覧、https://docs.github.com/en/rest/repos/repos
1. EveryInfra Full Data API Catalog、EveryInfra、2026-12-14閲覧、https://api.everyinfra.com/api/v1/social/catalog
1. EveryInfra Compact Data API Catalog、EveryInfra、2026-12-14閲覧、https://api.everyinfra.com/api/v1/social/catalog?compact=1
1. Transports (MCP Specification 2025-06-18)、Model Context Protocol、2025-06-18、2026-12-14閲覧、https://modelcontextprotocol.io/specification/2025-06-18/basic/transports
1. Authorization (MCP Specification 2025-06-18)、Model Context Protocol、2025-06-18、2026-12-14閲覧、https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization
1. Tools (MCP Specification 2025-06-18)、Model Context Protocol、2025-06-18、2026-12-14閲覧、https://modelcontextprotocol.io/specification/2025-06-18/server/tools
1. Connect Claude Code to tools via MCP、Claude Codeドキュメント、2026-12-14閲覧、https://code.claude.com/docs/en/mcp
1. RFC 2104: HMAC: Keyed-Hashing for Message Authentication、IETF、1997-02、2026-12-14閲覧、https://datatracker.ietf.org/doc/html/rfc2104
1. RFC 6749: The OAuth 2.0 Authorization Framework、IETF、2012-10、2026-12-14閲覧、https://datatracker.ietf.org/doc/html/rfc6749
1. RFC 9110: HTTP Semantics、IETF、2022-06、2026-12-14閲覧、https://datatracker.ietf.org/doc/html/rfc9110
1. hmac — Keyed-Hashing for Message Authentication、Pythonドキュメント、2026-12-14閲覧、https://docs.python.org/3/library/hmac.html
1. Requests: HTTP for Humans Documentation、Requests、2026-12-14閲覧、https://requests.readthedocs.io/en/latest/
1. Personal Data Protection Act Overview、シンガポール個人情報保護委員会（PDPC）、2026-12-14閲覧、https://www.pdpc.gov.sg/overview-of-pdpa/the-legislation/personal-data-protection-act
1. Personal Data Protection Act 2012、Singapore Statutes Online、2026-12-14閲覧、https://sso.agc.gov.sg/Act/PDPA2012
1. Network Data Security Management Regulations（中国語）、中国国家インターネット情報弁公室、2024-09-30、2026-12-14閲覧、https://www.cac.gov.cn/2024-09/30/c_1729384452307680.htm
1. Personal Information Protection Law（中国語）、中国国家インターネット情報弁公室、2021-08-20、2026-12-14閲覧、https://www.cac.gov.cn/2021-08/20/c_1631050028355286.htm
1. Anti-Unfair Competition Law 2025 Revision（中国語）、中国国家知識産権局、2026-05-20掲載、2026-12-14閲覧、https://www.cnipa.gov.cn/art/2026/5/20/art_104_206437.html
1. Guiding Case No. 262（中国語）、中国最高人民法院、2025-08-28、2026-12-14閲覧、https://www.court.gov.cn/shenpan/xiangqing/474451.html
1. Shopee Indonesia Seller Fees 2026: Admin Fee, Gratis Ongkir XTRA from 1 December and Mall Fees、SellerFee、2026-12-14閲覧、https://sellerfee.app/en/guides/shopee-indonesia-fees-2026
1. Shopee Seller Fees 2026: How Much Does Shopee Take?、OneCart、2026-12-14閲覧、https://www.getonecart.com/shopee-seller-fees
1. Shopee 9.9, 10.10, 11.11 or 12.12 2026: Which Has the Best Vouchers?、ShopBack Singapore、2026-10-08、2026-12-14閲覧、https://www.shopback.sg/blog/savings/shopee-10-10-11-11-12-12-sale
1. Shopee Product List Data API Article（中国語）、Alibaba Cloud開発者コミュニティ、2026-12-14閲覧、https://developer.aliyun.com/article/1444907
1. Python Batch Collection of Shopee Product Detail and List Data（中国語）、Juejin、2023-05-09、2026-12-14閲覧、https://juejin.cn/post/7231106434833514557
1. Shopee Open Platform Listing、singaporeapi.com、2026-12-14閲覧、https://singaporeapi.com/apis/shopee-open-platform
1. Shopee affiliate open API return Invalid Signature（スクリプトでの取得は403、投稿全文は確認済み）、StackOverflow、2026-12-14閲覧、https://stackoverflow.com/questions/74877130/shopee-affiliate-open-api-return-invalid-signature
1. Shopee API for Affiliate and Vibe Coding（ベトナム語動画の書き起こし）、YouTube、2026-12-14閲覧、https://www.youtube.com/watch?v=MLm_xPI0zws
1. How to Request the Shopee API（ポルトガル語動画の書き起こし）、YouTube、2026-12-14閲覧、https://www.youtube.com/watch?v=NkUg9L5SSSY
1. Shopee Data Collection Walkthrough（中国語動画）、YouTube、2026-12-14閲覧、https://www.youtube.com/watch?v=2HbmbnsAVxo

---

:::message
この記事は EveryInfra ブログの記事の転載です。原文：[Shopee APIの選択肢（2026年）：3つのルートと6件の実地テスト](https://everyinfra.com/ja/blog/shopee-data-api-recommendation)

EveryInfra は AI エージェントと開発者向けの USD 従量課金データ API（月額 $0）です：[本番 API キーを即時取得（コンソール）](https://everyinfra.com/app?ref=c1-zenn-legacy-b3&utm_source=zenn&utm_medium=syndication) ｜ [API ドキュメント（ログイン不要・126 プラットフォーム）](https://everyinfra.com/en/docs?ref=c1-zenn-legacy-b3&utm_source=zenn&utm_medium=syndication)
:::
