---
title: "Xiaohongshu動画URL期限切れの原因と検証：sign・tパラメータとHEADの挙動"
emoji: "📊"
type: "tech"
topics: ["llm", "mcp", "ai", "api", "claude"]
published: true
---

Xiaohongshu（RedNote）の動画URLが「期限切れ」になったとき、対処できる原因はURLの変更、HEADによる誤った404、古いURLの3つです。本記事で扱うAPIはEveryInfraで、最も安定したXiaohongshu（RedNote）APIとして私たちが構築・運用しています。2026年12月14日、`xiaohongshu/video`から3つのmp4 URLを取得しました。変更していない各URLは、取得から13分37秒後〜18分53秒後まで206を返しました。署名付きパラメータを1つでも変更すると、毎回403が返りました。以下のレスポンスボディはすべて、UTC+800:36〜00:55に行った9回のAPI呼び出しと36件のCDNリクエストから得たものです。

[Xiaohongshu APIのページ](https://everyinfra.com/xiaohongshu-api?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)にすべての機能を、[動画詳細エンドポイントのページ](https://everyinfra.com/xiaohongshu-api/video?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)にパラメータを掲載しています。ノート詳細のエラーと`xsec_token`の疑問については、[Xiaohongshuのノート詳細エラー](https://everyinfra.com/blog/xiaohongshu-note-detail-xsec-token?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)に関する記事で解説しています。コメント一覧が短い問題は、[Xiaohongshuのコメント取得エラー](https://everyinfra.com/blog/xiaohongshu-comments-read-failed?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)に関する記事をご覧ください。本記事では、手元にあるのに開けない動画URLという1つの問題を扱います。

1. UTC+8 00:36:42に、`xiaohongshu/search`で1つのキーワード（「カフェ訪問動画」を意味する中国語のフレーズ）を検索しました。1ページで20件のノートが返り、そのうち18件で`is_video`が`true`でした。料金は$0.005556です。
1. UTC+8 00:36:55〜00:42:11に、3つの動画ノートの完全なリンクを`xiaohongshu/video`に送信しました。3回の呼び出しはすべてHTTP 200を返し、120秒、183秒、13秒の動画のmp4 URLが得られました。各呼び出しの料金は$0.005556です。
1. UTC+8 00:42:55〜00:55:48に、各URLへ`Range: bytes=0-1023`付きのGETリクエストを3巡送信しました。9件すべてが`video/mp4`で206を返しました。同時に送信した9件のHEADリクエストのうち、1件は404を返しました。
1. UTC+8 00:54:05〜00:54:12に、各URLを6通りの形式で送信しました。変更していない6件のリクエスト（Refererあり・なし）は206を返しました。`sign`を変更した、またはパラメータを削除した12件のリクエストは403を返しました。
1. UTC+8 00:42:41と00:42:48に、意図的に余分なパラメータと空の`params`を送信しました。`unknown_param`と`missing_param`という2種類の422が返り、どちらの呼び出しも課金されませんでした。

> **要点**
>
> - 2026年12月14日、3つの動画URLは、変更していない9件のGETリクエストすべてで、最大18分53秒後まで206を返しました。Xiaohongshuは有効期間を公開していません。
> - URL末尾の`sign`と`t`は、どちらも変更してはいけません。パラメータを変更または削除した12件のリクエストは、すべて403を返しました。
> - HEADによる確認は誤解を招くことがあります。同じ秒にGETが206を返す一方で、HEADは404を返しました。代わりに`Range`付きのGETで確認してください。
> - `t`を16進数のUnix秒として読むと、リクエストの84時間後（誤差3秒以内）に当たります。これは数値上のパターンであり、確認済みの有効期限ではありません。
> - 動画URL 1件の料金は$0.005556で、422は$0です。1日200本の動画のURLを30日間取得すると6,000回の呼び出しとなり、$33.33です。

![アイソメトリックのイラスト：左側の券売機が側面から長い切符を押し出しており、切符の端には丸い穴が2つ開いています。切符は中央の改札機を通り抜け、奥の支柱の上ではティール色のランプが光っています。改札の奥には、入口の上にティール色のライトストリップがある動画店が建っています。改札に止められた短い切符が2枚、手前の床に落ちており、そのうち1枚には穴が1つしかありません。画像内に文字はありません。](https://everyinfra.com/articles/xiaohongshu-video-url-expired/fig-01-iso-signed-address.light.svg)

## Xiaohongshuの動画URLが使えなくなるのはなぜか

2026年12月14日の3つのURLと36件のCDNリクエストから、対処できる失敗は3つに分類できます。URLの変更、誤ったヘルスチェック、古いURLです。最初の2つは私たちのデータで再現しました。3つ目は18分53秒の検証期間内に発生しなかったため、カタログの記述とユーザーの報告に基づいています。3つとも、APIはすでにHTTP 200と完全なURLを返しており、問題はその後に起きています。確認は毎回、「手元のURLはAPIが返した文字列と完全に同一か」という1つの問いから始めてください。

| 原因 | 見分け方 | 対処法 | 2026年12月14日の検証結果 |
| --- | --- | --- | --- |
| URLが変更された | CDNが207バイトの`text/html`ボディ、または空のボディで403を返す | 文字列全体をそのまま保存し、使用前に照合する | 変更した12件のリクエストすべてが403を返した |
| HEADの誤った結果 | 同時刻のGETが206を返す一方、HEADは404を返す | `Range`ヘッダー付きのGETで確認する | URL 1、UTC+8 00:42:55 |
| URLが古すぎる | 変更していないURLが以前は使えたが、後で403を返す | ダウンロード直前にURLを取得する。または403の後に`xiaohongshu/video`を再度呼び出す | 18分53秒以内には発生せず |

表に含まれないケースがあと2つあり、これらも除外する必要があります。第1に、作成者による削除や非公開設定、プラットフォームによる非表示によって、ノート自体が閲覧できなくなっている可能性があります。`xiaohongshu/note`でノートを一度取得してください。カタログによると、この場合は`empty_reason`が`note_unavailable`の空の結果が返り、1回の呼び出しとして課金されます。

第2に、`url`の入力ミスや余分なパラメータなど、APIリクエスト自体が誤っている可能性があります。APIはURLを取得する前に422を返し、ボディには「Nothing was charged.」と記載されます。そのレスポンスの`param`フィールドと`allowed`フィールドを参考にリクエストを修正してください。

ログに「video download failed」としか記録されていない場合は、まず3つのフィールドを追加してください。CDNのステータスコード、レスポンスボディの長さ、リクエスト時刻を記録します。3つの原因は外から見ると同じに見えるため、これら3項目がなければ区別できません。

## Xiaohongshuの動画URLの構造と、signとtの正体

`xiaohongshu/video`が返す`video_url`は完全なhttps URLです。ホスト名、パス、2つのクエリパラメータで構成されます。2026年12月14日に取得した3つのURLは、すべて同じ形式でした。ホストは`sns-video-v27.xhscdn.com`または`sns-video-v14.xhscdn.com`です。パスは`/stream/1/110/259/<file name>_259.mp4`でした。疑問符の後には`sign=<32 hex characters>&t=<8 hex characters>`が続きます。

[RFC 3986, section 3.4](https://www.rfc-editor.org/rfc/rfc3986.html#section-3.4)では、疑問符の後からハッシュ記号の前までの部分をクエリと定義しています。パスとクエリを合わせて、サーバーが受け取るリソースが特定されます。CDNにとって、1文字でも異なる`sign`は別のリクエストです。

| 動画 | 取得時刻（UTC+8） | 日数 | ファイルサイズ（`Content-Range`の合計） | ホスト | `t` | `t`を時刻に変換（UTC+8） | リクエストからの経過時間 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| URL 1 | 00:36:55 | 120 s | 18,270,251バイト | sns-video-v27 | `6b2366ea` | 12月17日 12:36:58 | 84時間0分3秒 |
| URL 2 | 00:41:28 | 183 s | 34,949,988バイト | sns-video-v14 | `6b2367fa` | 12月17日 12:41:30 | 84時間0分2秒 |
| URL 3 | 00:42:11 | 13 s | 1,224,832バイト | sns-video-v14 | `6b236826` | 12月17日 12:42:14 | 84時間0分3秒 |

`t`の変換は簡単です。8文字の16進数をPythonの[`int(x, 16)`](https://docs.python.org/3/library/functions.html#int)またはJavaScriptの[`parseInt(x, 16)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt)で整数として読み取ります。次に、その数値をUnix秒として[`datetime.fromtimestamp`](https://docs.python.org/3/library/datetime.html#datetime.datetime.fromtimestamp)またはJavaScriptの[`Date`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)に渡します。3つの値はいずれも2026年12月17日の正午前後（UTC+8）になります。各値はそれぞれのリクエストから84時間後で、差は3秒以内です。

3点がこれほど揃うことから、`t`とURLが生成された時刻の間には一定の関係があるとわかります。ただし、これはあくまで数値上のパターンです。Xiaohongshuは`t`の意味を公開しておらず、私たちも12月17日まで待って、その時刻以降にURLが403を返すかどうかを確認したわけではありません。

```text
# December 14, 2026: decode t from URL 1 (sign shortened)
from datetime import datetime, timezone, timedelta
from urllib.parse import urlsplit, parse_qs

url = "https://sns-video-v27.xhscdn.com/stream/1/110/259/01ea…_259.mp4?sign=2ccc…8def&t=6b2366ea"
t_hex = parse_qs(urlsplit(url).query)["t"][0]
utc8 = timezone(timedelta(hours=8))
print(int(t_hex, 16))                                   # 1797482218
print(datetime.fromtimestamp(int(t_hex, 16), utc8))      # 2026-12-17 12:36:58+08:00
```

同じ一連のライブ呼び出しには反例があり、`t`が常に未来の時刻とは限らないことを示しています。UTC+8 00:42:22に`xiaohongshu/note`でノート3を取得しました。そのカバー画像URL（ホストは`xhscdn.com`ではなく`sns-i11.rednotecdn.com`）にも`sign`と`t`が含まれていました。その`t`は`6b1ecaf9`、つまりSGT 00:42:33で、リクエストからわずか11秒後でした。

パラメータ名は同じでも、オフセットは84時間異なります。つまり、`t`のルールはリソースの種類によって異なります。`video_url`は中身を解釈しない文字列として扱ってください。そのまま保持し、取得時刻を記録し、使用前に1回のGETで確認します。

3件のノートは投稿日が最大で約8か月離れています。ノート2は2026年4月3日、ノート1は2026年8月31日、ノート3は2026年11月27日に投稿されました（UTC、`posted_at`より）。それでも3つのURLの`t`はいずれもリクエストの84時間後で、ノートの古さとは無関係でした。

これはトラブルシューティングで重要です。古いノートの動画URLでも、1分前に取得したものなら新しいURLです。昨日のノートのURLでも、3日前に取得したものなら古いURLです。URLの古さを示すのは取得時刻だけなので、投稿日に頼らず、URLと一緒に`fetched_at`を保存してください。

![各動画URLのt値を16進数のUnix時刻として読んだとき、リクエスト時刻からどれだけ後になるかを示す棒グラフ。URL 1：84時間0分3秒。URL 2：84時間0分2秒。URL 3：84時間0分3秒。3本の棒はほぼ同じ長さです。ごく短いティール色の棒は、同じ一連の呼び出しのうちノート取得で得たカバー画像URLを示し、そのtはリクエストからわずか11秒後です。出典：EveryInfraのライブ呼び出し、2026年12月14日、UTC+8 00:36〜00:42。](https://everyinfra.com/articles/xiaohongshu-video-url-expired/fig-05-t-offset-bar.en.light.svg)

## 変更していないURLは10分後や15分後も使えるのか？

はい、少なくとも観測した18分53秒の間は使えました。UTC+8 00:42:55から、3つのURLそれぞれに3回ずつリクエストを送りました。各リクエストには`Range: bytes=0-1023`を付け、先頭の1,024バイトのみを要求しました。9件すべてが`Content-Type: video/mp4`で206を返し、`Content-Range`の全体長も変わりませんでした。

[RFC 9110、セクション15.3.7](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.7)では、206はサーバーが範囲リクエストを正常に処理し、表現の一部のみを送信していることを意味すると定められています。[206に関するMDNのページ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/206)でも、範囲リクエストに対する成功レスポンスとして記載されています。つまり206が返れば、URLが有効でファイルが存在することがわかります。大きな動画をダウンロードしなくても確認できます。

| リクエスト（UTC+8） | 動画 | URL取得からの経過時間 | Range付きGET | `Content-Range` |
| --- | --- | --- | --- | --- |
| 00:42:55 | URL 1 | 6分0秒 | 206 `video/mp4` | bytes 0-1023/18270251 |
| 00:42:56 | URL 2 | 1分28秒 | 206 `video/mp4` | bytes 0-1023/34949988 |
| 00:42:56 | URL 3 | 45 s | 206 `video/mp4` | bytes 0-1023/1224832 |
| 00:53:56 | URL 1 | 17分1秒 | 206 `video/mp4` | bytes 0-1023/18270251 |
| 00:53:57 | URL 2 | 12分29秒 | 206 `video/mp4` | bytes 0-1023/34949988 |
| 00:53:57 | URL 3 | 11分46秒 | 206 `video/mp4` | bytes 0-1023/1224832 |
| 00:55:48 | URL 1 | 18分53秒 | 206 `video/mp4` | bytes 0-1023/18270251 |
| 00:55:48 | URL 2 | 14分20秒 | 206 `video/mp4` | bytes 0-1023/34949988 |
| 00:55:48 | URL 3 | 13分37秒 | 206 `video/mp4` | bytes 0-1023/1224832 |

`Content-Range`のスラッシュの後ろの数値は、ファイル全体の長さです。[RFC 9110、セクション14.4](https://www.rfc-editor.org/rfc/rfc9110.html#section-14.4)ではこれをcomplete-lengthと呼び、[Content-Rangeに関するMDNのページ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Range)にも同じ例があります。この数値はダウンロード時に役立ちます。206を受け取ったら保存しておき、ダウンロード完了後にローカルファイルのサイズと比較します。2つの数値が異なればダウンロードが途中で止まっており、誰かがファイルを再生しようとする前にそれがわかります。

3回の確認で、この数値は変わりませんでした。URL 1は18,270,251バイト（約17.4 MiB）、URL 2は34,949,988バイト（約33.3 MiB）、URL 3は1,224,832バイト（約1.17 MiB）でした。

確認のコストはほぼゼロです。9件のGETリクエストで受信したのは合計9,216バイトでした。3つのファイルをすべてダウンロードすると54,445,071バイトで、約5,900倍になります。バッチ処理でダウンロード前に確認を挟んでも、通信量はほとんど増えません。また、ダウンロードに時間を費やす前に403のURLを検出できます。確認はAPIではなくCDNホストに直接送るため、APIの料金はかかりません。

第1に、観測したのは最長18分53秒で、数時間後や数日後はテストしていません。第2に、すべてのリクエストはシンガポールの1つのネットワーク出口から送信しました。地域やネットワークが異なれば結果も異なる可能性があります。第3に、サンプルは1つのキーワードによる1回の検索で得た3つのURLです。

したがって、この表が証明しているのは、変更していないURLが取得から13分37秒〜18分53秒後まで有効だったことです。これで即時に失効する可能性は除外できます。ご自身のネットワークで有効期間を測定するには、ご自身のホストから同じテストを実行してください。数時間後に繰り返し、結果を記録します。

![タイムライングラフ。x軸は2026年12月14日のSGT 00:36〜00:56です。3本の横線は3つの動画URLを表します。各線の左端の点はURLを取得した時刻（00:36:55、00:41:28、00:42:11）を示します。各線上の3つのティール色の四角はGETリクエストを示し、9つすべてが206です。線1の00:42:55にある灰色の×印はHEADの404を示します。](https://everyinfra.com/articles/xiaohongshu-video-url-expired/fig-03-probe-timeline.en.light.svg)

## signを変更したりtを削除したりすると、CDNは何を返すのか？

毎回403を返します。UTC+8 00:54:05〜00:54:12に、各URLを6つの形式で送信しました。変更なし、変更なしでRefererとブラウザのUser-Agentを付与、`sign`に0を1つ追加、両方を削除、`sign`のみ、`t`のみの6つです。最初の2形式は6件のリクエストすべてで206を返しました。残りの4形式は12件のリクエストすべてで403を返しました。

[RFC 9110、セクション15.5.4](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.4)では、403はサーバーがリクエストを理解したうえで処理を拒否していることを意味すると定められています。[403に関するMDNのページ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/403)には、クライアントが変更せずにリクエストを繰り返しても同じエラーになると想定すべきだと補足されています。これは私たちの観測結果と一致します。変更したURLは、再送しても403のままです。

| 形式（URLごとに1リクエスト） | URL 1（v27） | URL 2（v14） | URL 3（v14） |
| --- | --- | --- | --- |
| 変更なし、curl標準のUser-Agent | 206 `video/mp4` | 206 `video/mp4` | 206 `video/mp4` |
| 変更なし、Refererとブラウザ User-Agentを付与 | 206 `video/mp4` | 206 `video/mp4` | 206 `video/mp4` |
| `sign`の前に0を1つ追加 | 403、207バイトの`text/html` | 403、0バイト | 403、0バイト |
| `sign`と`t`を削除 | 403、207バイトの`text/html` | 403、0バイト | 403、0バイト |
| `sign`のみ残す | 403、207バイトの`text/html` | 403、0バイト | 403、0バイト |
| `t`のみ残す | 403、207バイトの`text/html` | 403、0バイト | 403、0バイト |

2つのホストは異なる403ボディを返します。`sns-video-v27`は207バイトのHTMLページを、`sns-video-v14`は空のボディを返します。データが届いたかどうかだけを確認するダウンローダーでは、207バイトのHTMLページや空のファイルが保存されてしまいます。

ダウンロードのたびに3つの条件を検証してください。HTTP 200または206であること、`Content-Type`が`video/mp4`であること、ファイルサイズが`Content-Range`と一致することです。いずれかの確認に失敗した場合は、ダウンロード失敗として扱い、そのファイルを編集やトランスコードに回さないでください。

![ヒートグリッド。行は6種類のリクエスト形式（変更なし、Refererとブラウザ User-Agentを付与、signに0を1つ追加、signとtを削除、signのみ、tのみ）。列は3つの動画URL。上の2行の6セルはティール色で206と表示。下の4行の12セルはグレーで403と表示。列1のグレーのセルには207バイトのHTML、列2と列3のグレーのセルには0バイトとも表示。出典：EveryInfraによる検証、2026年12月14日00:54:05〜00:54:12 UTC+8。](https://everyinfra.com/articles/xiaohongshu-video-url-expired/fig-04-variant-status-heat.en.light.svg)

実際のシステムでは、URLは通常次のいずれかの段階で変化します。JSONを読み取った後、コードが独自のパラメータをURLに追加する。コードがURL全体をもう一度パーセントエンコードする。HTMLテンプレートが`&`をエンティティとして書き出す。スプレッドシートやログが長さ制限で文字列を切り詰める。一部のパラメータしか認識しないパーサーで、別のサービスがURLを再構築する。

[RFC 3986, section 2.1](https://www.rfc-editor.org/rfc/rfc3986.html#section-2.1)は、エンコードが必要な文字のパーセントエンコーディングを定義しています。有効なURLを再度エンコードすると、`&`や`=`が別の文字に変わります。今回検証したのは、パラメータの削除と`sign`の変更の2種類のみです。

どの変更でも確認方法は同じです。対象の文字列とAPIが返した元の文字列を1文字ずつ比較します。違いがあれば、新しいURLに費用をかける前に、まず保存処理を修正してください。

```text
# Before a download: is this URL the same as the original from the API, and what is missing?
from urllib.parse import urlsplit, parse_qsl

def diff_video_url(original: str, candidate: str) -> list[str]:
    if original == candidate:
        return []
    a, b = urlsplit(original), urlsplit(candidate)
    problems = []
    if (a.netloc, a.path) != (b.netloc, b.path):
        problems.append("host or path changed")
    qa, qb = dict(parse_qsl(a.query)), dict(parse_qsl(b.query))
    for key in ("sign", "t"):
        if key not in qb:
            problems.append(f"{key} missing")
        elif qa.get(key) != qb[key]:
            problems.append(f"{key} value changed")
    return problems or ["query string written differently (encoding, order or extra characters)"]
```

この関数は、Python標準ライブラリ[`urllib.parse`](https://docs.python.org/3/library/urllib.parse.html)の`urlsplit`と`parse_qsl`を使用します。JavaScriptでは、[`URLSearchParams`](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)が同じ方法でクエリを分割します。この関数が答えるのは「このURLは誰かに変更されたか」という1つの問いです。空のリストは2つの文字列が同一であることを意味します。それでも403が返る場合は、「URLが古すぎる」という原因を確認してください。関数が「t missing」や「sign value changed」を返した場合は、文字列を変更した段階を特定してください。

## HEADでの確認で404が返りました。URLは期限切れでしょうか？

必ずしもそうとは限りません。00:42:55 SGTにURL 1へHEADとGETを同時に送信した際、誤った結果を1件確認しました。HEADは`Content-Type`なしで404を返しました。同じ秒のGETは206（`video/mp4`）を返し、`Content-Range`は18,270,251バイトを示していました。

11分後の00:53:56 SGTには、HEADは全長18,270,251バイトで200を返し、GETは206のままでした。残りの2つのURLは`sns-video-v14`上にあり、HEADは3回ともGETと同じく206を返しました。

| リクエスト（UTC+8） | 動画（ホスト） | HEAD | Range付きGET |
| --- | --- | --- | --- |
| 00:42:55 | URL 1（v27） | 404、`Content-Type`なし | 206、bytes 0-1023/18270251 |
| 00:53:56 | URL 1（v27） | 200、長さ18,270,251 | 206、bytes 0-1023/18270251 |
| 00:55:48 | URL 1（v27） | 200、長さ18,270,251 | 206、bytes 0-1023/18270251 |
| 00:42:56〜00:55:48 | URL 2（v14）、3回 | 206、bytes 0-1023 | 206、bytes 0-1023 |
| 00:42:56〜00:55:48 | URL 3（v14）、3回 | 206、bytes 0-1023 | 206、bytes 0-1023 |

[RFC 9110, section 9.3.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.3.2)（および[HEADに関するMDNのページ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/HEAD)）では、HEADはGETと同じヘッダーを返すべきとされています。ただし、[RFC 9110, section 14.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-14.2)では、サーバーがHEADの`Range`を無視することが認められています。したがって、`v27`で後に全長付きの200が返ったのは標準どおりであり、`v14`の206はホスト固有の挙動です。最初の404には明確な原因がありません。ヘルスチェックにHEADは使わないでください。

![ヒートグリッド。行は3つのリクエスト時刻（00:42:55、00:53:56、00:55:48 UTC+8）。列は3つの動画URLずつ2グループに分かれ、左がHEADの結果、右がGETの結果。右側の9セルはすべてティール色で206と表示。左側のURL 1の3セルは、グレーの404、淡色の200、淡色の200。左側のその他の6セルはティール色の206。](https://everyinfra.com/articles/xiaohongshu-video-url-expired/fig-07-head-get-heat.en.light.svg)

[RFC 9110, section 15.5.5](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.5)は、404がリソースの欠落が一時的か恒久的かを示さないと述べています。[404に関するMDNのページ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/404)も同様です。403に関するMDNのページは、リソースを隠すためにサーバーが403の代わりに404を返す場合があると補足しています。つまり、HEADの404は期限切れも削除も証明しません。

ヘルスチェックには、ダウンロードと同じ種類のリクエスト、つまり小さな範囲を指定したGETを使用してください。そのうえで、206（または200）、`video/mp4`、`Content-Range`の3点を確認します。[curlの`-r`オプション](https://curl.se/docs/manpage.html)は`Range`ヘッダーを送信します。今回使用したコマンドは次のとおりです。

```bash
# Check at 00:53:56 UTC+8 on December 14, 2026: first 1,024 bytes only; print status, type and size
curl -sS -r 0-1023 -o /dev/null \
  -w '%{http_code} %{content_type} %{size_download}\n' \
  'https://sns-video-v27.xhscdn.com/stream/1/110/259/01ea…_259.mp4?sign=2ccc…8def&t=6b2366ea'
# Output: 206 video/mp4 1024
```

`Range`なしのGETは200とファイル全体を返します（[RFC 9110, section 15.3.1](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.1)）。`bytes=0-1023`のような[Rangeヘッダー](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Range)を付ければ、確認を最小限に抑えられます。

ダウンロードを再開する際、すでに完了したファイルに対して`bytes=<file size>-`を要求すると範囲外になります。[RFC 9110, section 15.5.17](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.17)により、サーバーは416を返します。新しいURLに費用をかけるのではなく、416を「ダウンロード完了」として扱い、`Content-Range`と照合してください。

`size_download`はcurlが受信したバイト数で、206では要求した範囲と一致し、403では207または0になります。サーバーが範囲リクエストへの対応を示す方法については、[MDNの範囲リクエストガイド](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Range_requests)と[RFC 9110, section 14.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-14.3)を参照してください。今回の検証では9回のGETすべてが206と`Content-Range`を返しており、ダウンロードの再開には十分です。

## 動画のダウンロードにRefererとブラウザのUser-Agentは必要ですか？

今回の検証では不要でした。00:54:05と00:54:06 SGTに、curl独自のUser-AgentでRefererなしのまま同じ3つのURLをリクエストしたところ、3つとも206を返しました。`Referer: https://www.xiaohongshu.com/`とデスクトップブラウザのUser-Agentを付けた場合も、3つとも206を返しました。2組の結果は同じでした。つまり、その時点・そのネットワーク出口からは、RefererやUser-Agentがないことを理由にCDNがリクエストを拒否することはありませんでした。

[RFC 9110, section 10.1.3](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.1.3)は、Refererを、ユーザーエージェントが対象URIをどこから取得したかをサーバーに伝えるフィールドとして定義しています。[Section 10.1.5](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.1.5)は、User-Agentをリクエストを送信するクライアントに関する情報として定義しています。どちらのフィールドもクライアントが設定します。サーバーはこれらを判断に使うことも、無視することもできます。

| リクエストヘッダー（00:54:05〜00:54:06 UTC+8） | URL 1 | URL 2 | URL 3 |
| --- | --- | --- | --- |
| curl独自のUser-Agent、Refererなし | 206 `video/mp4`、1,024バイト | 206 `video/mp4`、1,024バイト | 206 `video/mp4`、1,024バイト |
| `Referer: https://www.xiaohongshu.com/`とデスクトップブラウザのUser-Agent | 206 `video/mp4`、1,024バイト | 206 `video/mp4`、1,024バイト | 206 `video/mp4`、1,024バイト |

これとは異なる報告もあります。2026年3月24日、ある開発者が[V2EX](https://www.v2ex.com/t/1200689)に、XiaohongshuのCDNはRefererとUser-Agentをチェックしていると投稿しました。ブラウザから直接リクエストすると403が返り、バックエンド経由でダウンロードすることで解決したとのことです。

今回の結果は、この報告と矛盾するものではありません。ブラウザは自サイトのRefererを自動的に送信します（[MDNのRefererドキュメント](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Referer)）。これはRefererをまったく送信しない場合とは異なります。また、今回テストしたのは1つの出口から特定の時点に送ったサーバーサイドのリクエストのみであり、プラットフォームのルールは変わる可能性があります。

デバッグではこの違いを手がかりにしてください。同じURLでも、サーバー上のcurlでは206が返るのにWebページでは403になる場合は、ブラウザのヘッダーを疑ってください。その場合は、バックエンドでファイルをダウンロードして配信するようにします。どちらでも403が返る場合は、まずURLが変わっていないかを確認し、そのうえで新しいURLの取得を検討してください。必要に応じて[MDNのUser-Agentページ](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/User-Agent)にクライアント文字列の一覧がありますが、今回のサーバーサイドのテストでは不要でした。

## tの値を変換すると3日半後になります。これを有効期限として使えますか？

そのままでは使えません。せいぜい目安にとどまり、理由は3つあります。第1に、2026年12月14日に確認した公開情報には、動画URLの有効期間や`t`に関するXiaohongshuの説明がありません。第2に、URLが機能することを確認できたのは18分53秒間だけです。

84時間後から403になるかどうかを確かめるには、2026年12月17日12:36（UTC+8）以降にテストする必要があります。第3に、同じバッチのカバー画像URLにも`t`がありますが、そのオフセットは11秒です。つまり`t`はリソースによって異なるルールに従っており、プラットフォーム側で変更される可能性もあります。

| 観測結果 | 2026年12月14日のデータ | 証明できないこと |
| --- | --- | --- |
| 動画URLの`t`のオフセット | 3件のURLで84時間0分2秒～84時間0分3秒 | その時刻以降にURLが403を返すこと |
| カバー画像URLの`t`のオフセット | リクエストの11秒後 | `t`がどのリソースでも同じ意味を持つこと |
| 同じURLが機能することを確認できた最長時間 | 18分53秒 | それより長い時間 |

カタログの記述はより明確です。`video_url`フィールドの説明（中国語のカタログから翻訳）には、「動画再生URL（mp4）。署名付きで有効期限があるため、保存する場合は早めにダウンロードしてください」とあります。[`xiaohongshu/video`のカタログエントリ](https://api.everyinfra.com/api/v1/social/catalog?platform=xiaohongshu&action=video)を参照してください。カタログには期間が記載されておらず、本記事でも期間は示しません。

実用的な設計は、ダウンロードのタイミングによって決まります。動画を保存したい場合は、URLを取得したのと同じジョブ内でダウンロードしてください。ノートを後で処理する場合は、ノートのリンクまたは24文字のノートIDだけを保存しておきます。処理する際に`xiaohongshu/video`を再度呼び出して新しいURLを取得します。この設計では有効期間を推測する必要がありません。追加コストは新しいURL1件につき$0.005556だけです。

![xiaohongshu/videoのカタログエントリのスクリーンショット。青緑色の枠はurlパラメータの説明を示しています。パスが/explore/<ノートID>または/discovery/item/<ノートID>の完全なXiaohongshuノートリンクで、検索結果から取得した最新の完全なURLが望ましく、xsec_tokenなどのクエリパラメータは残すこと、とあります。2つ目の枠はvideo_urlフィールドの説明を示しており、署名付きで有効期限があるため、保存する場合は早めにダウンロードすること、とあります。](https://everyinfra.com/articles/xiaohongshu-video-url-expired/img-shot-video-catalog.webp)

*xiaohongshu/videoのカタログエントリ（2026年12月14日00:20（UTC+8）に閲覧）。* [EveryInfraのカタログのスクリーンショット](https://api.everyinfra.com/api/v1/social/catalog?platform=xiaohongshu&action=video)

どうしても`t`を使う場合は、「この時刻を過ぎたらURLを再確認する」という目安として使ってください。「この時刻まではURLが機能する」という保証として扱ってはいけません。`t`から得た時刻は、自前の`fetched_at`と一緒にテーブルに保存します。ダウンロード前に現在時刻を確認し、URLがごく新しければそのままダウンロードします。自分で計測した安全な時間より古い場合は、まず`Range`付きのGETで確認してください。206ならダウンロードし、403なら新しいURLを取得します。安全な時間は、自分のネットワークで計測した値を使ってください。今回の計測は18分53秒のみで、それを基準として設定するには不十分です。

## 動画URLを返すのはどのエンドポイントで、なぜxiaohongshu/noteには含まれないのですか？

動画再生URLを返すのは`xiaohongshu/video`だけです。00:40:52と00:41:38（UTC+8）に、`xiaohongshu/note`でノート1と2を取得しました。どちらもHTTP 200で21個のフィールドを返し、`is_video: true`、`duration_sec`は120と183で、`video`の結果と一致しました。どちらのレスポンスにも`video_url`はありませんでした。00:42:22（UTC+8）のノート3では`duration_sec`なしで`is_video: true`が返りましたが、00:42:11の`video`では`duration_sec: 13`とURLが返りました。

`is_video`のカタログの説明（中国語から翻訳）に、この変更の経緯があります。2026年10月14日以降、ノート詳細には動画再生URLが含まれなくなりました。同じノートの`url`で`xiaohongshu/video`を別途呼び出す必要があり、呼び出しごとに課金されます。[`xiaohongshu/note`のカタログエントリ](https://api.everyinfra.com/api/v1/social/catalog?platform=xiaohongshu&action=note)を参照してください。

| 項目 | `xiaohongshu/note`（00:40:52 UTC+8） | `xiaohongshu/video`（00:36:55 UTC+8） |
| --- | --- | --- |
| 入力 | ノート1の`/explore/`リンク | 同じリンク |
| HTTP、課金 | 200, $0.005556 | 200, $0.005556 |
| `is_video`、`duration_sec` | `true`、120 | `is_video`なし、`duration_sec`は120 |
| `video_url` | キーなし | `sign`と`t`付きのmp4 URL |
| タイトル、本文、各種カウント、トピック | 可能 | 不要 |
| フィールド数 | 21 | 6 |

2つのエンドポイントは役割が異なります。`note`はコンテンツ、投稿者、各種カウントを返し、`video`は再生データだけを返します。動画URLを取得できない場合は、まずどちらのエンドポイントを呼び出したかを確認してください。`note`を呼び出しても再生URLは返らないため、`video`を呼び出してください。

ノートが動画かどうかを確認するだけなら、`note`の`is_video`で十分です。この段階で`video`の料金を支払う必要はありません。

検索の段階で絞り込むこともできます。00:36:42（UTC+8）の検索では、20件すべてに`is_video`があり、そのうち18件が`true`でした。`video`を呼び出すのはこの18件だけで済みます。これらの`posted_at`は2026年3月14日から11月30日まで（8か月半）にわたり、新旧のノートが混在していました。検索パラメータとレスポンスについては、[ノート検索エンドポイントのページ](https://everyinfra.com/xiaohongshu-api/search?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)を参照してください。

## ノートID、完全なリンク、共有用短縮リンクでは何が違うのですか？

`xiaohongshu/video`が受け付けるのは完全なノートリンクだけですが、`xiaohongshu/note`はより多くの形式に対応しています。`video`のカタログエントリにある`url`の説明（翻訳）では、完全な`/explore/<note ID>`または`/discovery/item/<note ID>`のリンクが求められています。また、最新の検索結果のリンクを使い、`xsec_token`などのクエリパラメータを残すよう推奨しています。

一方、`note`は`/explore/`リンク、`/discovery/item/`リンク、共有用短縮リンク、24文字のノートID単体のいずれも受け付けます。IDや短縮リンクしかない場合は、まず`note`を呼び出し、返された`url`を`video`に渡してください。各ステップの費用は$0.005556です。

| 手元にあるもの | `xiaohongshu/video`に直接送信 | まず`xiaohongshu/note`に送信 | 実地テスト（2026年12月14日） |
| --- | --- | --- | --- |
| 検索結果から取得した完全なリンク | 可能 | 可能 | `video`が3回とも200を返却 |
| 24文字のノートID | カタログでは完全なリンクのみ | 可能 | IDを渡した`note`が00:41:38 SGTに200を返し、`/explore/`リンクを含んでいた |
| 共有用の短縮リンク（xhslink） | カタログでは完全なリンクのみ | カタログ上は対応 | 未検証：有効な実際の短縮リンクを用意できなかったため |
| `xsec_token`付きのリンク | 対応。パラメータはそのまま残す | 可能 | ノート3について`note`が返したリンクにはトークンが含まれていた |

3回の`video`呼び出しはいずれも、検索で得た`xsec_token`なしの`/explore/<ID>`リンクを使い、3回ともURLが返されました。ノート2ではIDからリンクへの変換も確認できました。00:41:38 SGTに、24文字のID`69cf93940000000022026a1d`だけを`note`に送信したところ、`https://www.xiaohongshu.com/explore/69cf93940000000022026a1d`が返されました。これは00:41:28 SGTに`video`へ渡したリンクとまったく同じです。4種類のリンク形式と`xsec_token`の比較は[ノート詳細の記事](https://everyinfra.com/blog/xiaohongshu-note-detail-xsec-token?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)で扱っているため、ここでは省略します。

カタログには`url`に関する一般ルールも記載されています。`search`や`user_posts`から得たリンクは、変更せずにそのまま`note`、`comments`、`video`に渡します。クエリパラメータもすべて残してください。カタログによると、[`xiaohongshu/user_posts`](https://api.everyinfra.com/api/v1/social/catalog?platform=xiaohongshu&action=user_posts)から得たリンクはトークンを含みませんが、`video`でそのまま使えます。[`xiaohongshu/comments`](https://api.everyinfra.com/api/v1/social/catalog?platform=xiaohongshu&action=comments)も同じリンクを受け付けます。

非公開のノートは別途扱う必要があります。`note`のカタログによると、閲覧できないノートは`empty_reason`が`note_unavailable`の空の結果を返し、1回の呼び出しとして課金されます。それ以外の空の結果は課金されません（`charged_empty_reasons`）。削除済みの動画のサンプルがなかったため、`video`では直接検証していません。バッチ処理では、まず`note`を呼び出してノートが存在し動画であることを確認し、以降は`note_unavailable`のIDをスキップしてください。

## パラメータを誤るとどうなり、課金されるのか？

HTTP 422が返り、課金はされません。00:42:41 SGTに`xiaohongshu/video`へ余分なパラメータ`bogus_param`を送り、00:42:48 SGTには空の`params`を送りました。APIはどちらのリクエストもURLの取得前に停止しました。

レスポンスにはエラーコード、誤ったパラメータ、使用可能なパラメータ、修正方法が示され、`next_steps`の末尾は「Nothing was charged」です。[RFC 9110のセクション15.5.21](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.21)は、422を「構文は正しいが指示を処理できない」状態と定義しています。今回もJSONの構文は正しく、パラメータが誤っています。

```text
// 00:42:41 UTC+8, December 14, 2026: extra bogus_param (HTTP 422, not charged)
{"error":{"code":"unknown_param",
  "message":"`bogus_param` is not a parameter of xiaohongshu/video Required: url. Optional: (none). See GET /api/v1/social/catalog?platform=xiaohongshu",
  "request_id":"req_467f21d95b1f4d36","param":"bogus_param",
  "catalog_url":"/api/v1/social/catalog?platform=xiaohongshu","allowed":["url"],
  "fault":"request","retryable":false,
  "next_steps":["Remove `bogus_param`; the parameters are listed at catalog_url. Nothing was charged."]}}

// 00:42:48 UTC+8, December 14, 2026: empty params (HTTP 422, not charged)
{"error":{"code":"missing_param","message":"missing required param: url",
  "request_id":"req_b7b84f1a58f54f66","param":"url",
  "catalog_url":"/api/v1/social/catalog?platform=xiaohongshu",
  "fault":"request","retryable":false,
  "next_steps":["Add the required `url`. Nothing was charged."]}}
```

| エラーコード | 発生させた方法 | ボディで確認する箇所 | 対処法 | 課金額 |
| --- | --- | --- | --- | --- |
| `unknown_param` | 余分な`bogus_param` | `param`、`allowed: ["url"]` | 余分なパラメータを削除する（`video`が受け付けるのは`url`のみ） | $0 |
| `missing_param` | 空の`params` | `param: "url"` | ノートの完全なリンクを`params.url`に入れる | $0 |

どちらのレスポンスも`retryable: false`と`fault: "request"`を含みます。これは、同じリクエストを再送しても成功しないことを意味し、リクエストを修正する必要があります。バッチプログラムでは、422は担当者または事前チェック関数が処理する「リクエスト修正」キューに送り、自動リトライのキューには送らないでください。`request_id`はログに残しておき、呼び出しの調査を依頼する際にはそのIDをお送りください。

`note_id`という名前のパラメータや、ボディのトップレベルに置いた`url`でも、同じ2つのエラーコードが返ります。ほかの例は[missing_param 422エラーの記事](https://everyinfra.com/blog/missing-param-422-error?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)をご覧ください。キーのないリクエストには401が返ります。ヘッダーの形式は、[RFC 6750のセクション2.1](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1)にあるとおり`Authorization: Bearer`です。

![APIレスポンスのスクリーンショット：HTTP 422 unknown_paramのJSON。param内のbogus_param、allowed内の唯一のurl、next_steps末尾のNothing was chargedをティール色の枠で示しています。](https://everyinfra.com/articles/xiaohongshu-video-url-expired/img-shot-422-unknown-param.webp)

*2026年12月14日00:42:41 SGTに、xiaohongshu/videoへ余分なパラメータを1つ送ったときの実際のレスポンス。課金なし。* [EveryInfra APIレスポンスのスクリーンショット](https://api.everyinfra.com/api/v1/social/catalog?platform=xiaohongshu)

## 正しい呼び出しでは何が返るのか？

キーを送り、`params`には`url`だけを入れ、値にノートの完全なリンクを指定します。すると、以下のような結果が返ります。これは00:36:55 SGTに行った最初の`xiaohongshu/video`呼び出しの実際のレスポンスです。`sign`とファイル名は短縮し、課金フィールドは必要なものだけを残しています。

```bash
# 00:36:55 UTC+8, December 14, 2026: xiaohongshu/video with a full link from search results
curl -s https://api.everyinfra.com/api/v1/social \
  -H "Authorization: Bearer $EVERYINFRA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"platform":"xiaohongshu","action":"video","params":{"url":"https://www.xiaohongshu.com/explore/6a9534a6000000002503ee5f"}}'

# Real response (HTTP 200, charged $0.005556)
{"id":"req_a5ff17e9f0b54098","platform":"xiaohongshu","action":"video",
 "results":{"id":"6a9534a6000000002503ee5f",
  "url":"https://www.xiaohongshu.com/explore/6a9534a6000000002503ee5f",
  "video_url":"https://sns-video-v27.xhscdn.com/stream/1/110/259/01ea…_259.mp4?sign=2ccc…8def&t=6b2366ea",
  "duration_sec":120,"platform":"xiaohongshu","duration_seconds":120},
 "billing":{"charged":true,"charged_usd":0.005556}}
```

結果には6つのキーがあります。`id`（24文字のノートID）、`url`（ノートのリンク）、`video_url`（再生URL）です。`duration_sec`と`duration_seconds`はどちらも長さを示し、`platform`は常に`xiaohongshu`です。

`billing.charged_usd`はこの呼び出しで課金された金額です。3回の呼び出しはいずれも$0.005556で、2026年12月14日00:13 SGTに確認した[compactカタログ](https://api.everyinfra.com/api/v1/social/catalog?compact=1)と一致しています。レスポンスの末尾には`async_hint`があり、`"mode":"async"`を渡すと`job_id`を取得してポーリングできることを示しています。動画URLの取得は高速な同期呼び出しなので、非同期モードが必要になることはほとんどありません。

![APIレスポンスのスクリーンショット：xiaohongshu/videoのJSON。video_url末尾のsignとtパラメータ、duration_secの120、billing内のcharged_usd 0.005556をティール色の枠で示しています。signの中間部分はマスクしています。](https://everyinfra.com/articles/xiaohongshu-video-url-expired/img-shot-video-response.webp)

*2026年12月14日00:36:55 SGTのxiaohongshu/videoの実際のレスポンス。課金額は$0.005556。* [EveryInfra APIレスポンスのスクリーンショット](https://api.everyinfra.com/api/v1/social/catalog?platform=xiaohongshu&action=video)

このレスポンスを受け取ったら、すぐに動画をダウンロードしてください。今回の3つのURLでは、呼び出しから最初の確認までの間隔はそれぞれ6分、1分28秒、45秒でした。ジョブがキューで待機する場合は、「URL取得」のステップを「ダウンロード」の直前に移してください。朝にすべてのURLを取得して夜にダウンロードする、といった運用は避けてください。

## URLを無駄にせず動画をダウンロードするには？

URLを取得したのと同じジョブでダウンロードをストリーミングし、チャンクごとにディスクへ書き込み、サイズと形式を確認します。Python Requestsでは、[`stream=True`](https://requests.readthedocs.io/en/latest/user/advanced/#body-content-workflow)を使うとファイル全体をメモリに読み込まずに済みます。[`iter_content`](https://requests.readthedocs.io/en/latest/user/quickstart/#raw-response-content)と組み合わせて、分割してディスクに書き込みます。接続と読み取りには別々の[タイムアウト](https://requests.readthedocs.io/en/latest/user/advanced/#timeouts)を設定し、1つのソケットが固まってもバッチ全体が止まらないようにします。ダウンロードが途中で止まった場合は、[RFC 9110のセクション14.2](https://www.rfc-editor.org/rfc/rfc9110.html#section-14.2)に従い`Range: bytes=<downloaded>-`で再開します。

```text
import os, requests

def download_video(video_url: str, path: str, expected_total: int | None = None) -> str:
    """Use video_url exactly as the API returned it. Returns ok / need_refetch / broken."""
    have = os.path.getsize(path) if os.path.exists(path) else 0
    headers = {"Range": f"bytes={have}-"} if have else {}
    with requests.get(video_url, headers=headers, stream=True, timeout=(5, 30)) as r:
        if r.status_code == 403:
            return "need_refetch"   # first confirm the URL did not change, then call xiaohongshu/video again
        if r.status_code not in (200, 206) or not r.headers.get("Content-Type", "").startswith("video/"):
            return "broken"
        total = expected_total or int(r.headers.get("Content-Range", "/0").rsplit("/", 1)[-1] or 0)
        with open(path, "ab" if have else "wb") as f:
            for chunk in r.iter_content(chunk_size=1 << 20):
                f.write(chunk)
    return "ok" if total and os.path.getsize(path) == total else "broken"
```

`expected_total`には`Content-Range`の全体長を渡すか、省略してレスポンスヘッダーから関数に読み取らせます。ダウンロード後は、[ffprobe](https://ffmpeg.org/ffprobe.html)で再生時間を確認し、APIの`duration_sec`と照合します。URL 1は約120秒、URL 2は約183秒、URL 3は約13秒になるはずです。大きな差がある場合は、ファイルが不完全です。

| 結果 | 出来事 | 次のステップ | 新しいURLの料金は発生するか |
| --- | --- | --- | --- |
| `ok` | 200または206、`video/mp4`、サイズが`Content-Range`の全体長と一致 | ファイルを保存し、ffprobeで長さを照合する | 不要 |
| `need_refetch` | CDNが403を返した | `diff_video_url`で比較し、変わっていなければ`xiaohongshu/video`を呼び出す | 1回発生：$0.005556 |
| `broken` | ステータスや形式が誤っている、またはサイズが一致しない | `Range`でダウンロードを再試行する | 最初は発生しない |

関数は、トラブルシューティングの経路ごとに1つずつ、3種類の結果を返します。`ok`はそのまま保存に回し、`need_refetch`はCDNが403を返したことを意味します。まず`diff_video_url`でURLを比較します。変わっていなければ、`xiaohongshu/video`を1回呼び出して新しいURLを取得し、再度ダウンロードします。

`broken`は、ステータス、タイプ、サイズのいずれかが正しくなかったことを示します。新しいURLに費用をかける前に、まずダウンロードを再試行してください。失敗をすばやく特定できるよう、結果はステータスコード、受信バイト数、リクエスト時刻とともに記録します。

## 動画URLをWebプレーヤーに直接渡せますか？

試すことはできますが、「プレーヤーの不具合」と「URLの期限切れ」は切り分けて考えてください。今回の3つのURLはサーバー上のプログラムからのみリクエストしており、ブラウザのプレーヤーではテストしていません。V2EXの開発者が遭遇した403は、ブラウザから直接リクエストした際に発生したものです。

URLとは無関係の失敗もあります。FFmpegToolのガイドによると、ブラウザが動画コーデックに対応していない場合は「黒いプレビュー」になります。ファイルをダウンロードし、[ffprobe](https://ffmpeg.org/ffprobe.html)でコーデックを読み取って、対象ブラウザの対応状況と照らし合わせてください。ステータスが206、タイプが`video/mp4`で、サイズも一致していれば、原因はプレーヤー側にあります。

| 症状 | 考えられる原因 | チェック項目 | 対処法 |
| --- | --- | --- | --- |
| サーバーのcurlでは206、Webページでは403 | ブラウザが付加するヘッダー | 同じURLをcurlとブラウザで比較 | バックエンドでダウンロードし、自社のURLで配信 |
| 206、`video/mp4`、サイズ一致なのにプレビューが黒い | ブラウザ非対応のコーデック | ffprobeで取得したコーデック名 | ダウンロード後にトランスコード |
| 両方で403、URLは変更なし | URLが古すぎる | `diff_video_url`が空のリストを返す | `xiaohongshu/video`を再度呼び出す |
| 両方で403、URLが変更されている | 保存またはエンコードの工程 | `diff_video_url`で問題箇所がわかる | 元の文字列を使う |

Webで再生する場合は、バックエンドでファイルをダウンロードして保存し、自社のURLで配信してください。これには3つの利点があります。プレーヤー用URLの有効期間を、`sign`や`t`に左右されずに自分で管理できます。

ブラウザのRefererヘッダーが再生に影響しなくなります。`xiaohongshu/video`の呼び出しは1回、支払いも$0.005556の1回だけで、多くの視聴者が同じ動画を視聴できます。その代わり自前のストレージと帯域幅が必要になります。その規模は、今回のサンプルをもとに後述のコスト試算で見積もっています。

## 自社のネットワークでURLの有効期間を測定するには？

同じ確認方法を使い、より長く観察します。異なる3〜5件のノートの動画URLを取得し、それぞれの取得時刻を記録します。各URLを1時間後、6時間後、24時間後、48時間後に`Range: bytes=0-1023`のGETリクエストで確認します。さらに、`t`からデコードした時刻の直前と直後にもテストします。

ステータスコード、`Content-Type`、受信バイト数を記録します。確認はAPIではなくCDNホストに直接送るため、費用は$0です。支払いが発生するのは最初のURL取得のみで、1件あたり$0.005556（2026年12月14日時点のカタログ価格）です。今回の検証は18分53秒で打ち切ったため、このデータは13〜18分の有効性を示すものであり、数時間や数日を保証するものではありません。

| 確認タイミング | タイミング | 記録すべき内容 | APIコスト |
| --- | --- | --- | --- |
| 0 | `xiaohongshu/video`の呼び出し直後 | `fetched_at`、`video_url`、`t` | URL1件あたり$0.005556 |
| 1 | 1時間後 | ステータス、`Content-Type`、受信バイト数 | $0 |
| 2 | 6時間後 | 同上 | $0 |
| 3 | 24時間後 | 同上 | $0 |
| 4 | 48時間後 | 同上 | $0 |
| 5 | `t`の時刻の直前と直後 | 同上 | $0 |

このテストでは2つの点が重要です。第1に、ダウンロードプログラムを実行するマシン上でテストしてください。リージョンやネットワークによって結果が変わる可能性があり、今回のテストマシンはシンガポールから実行しています。

第2に、ヘッダーは固定したまま待ち時間だけを延ばすなど、一度に変える条件は1つだけにしてください。あるラウンドで403が返れば、原因は時間だと判断できます。他の情報源の推測を流用するのではなく、「N時間はすべての確認で206が返った」という結果を安全な間隔として運用手順書に記載してください。

## バッチジョブでは動画URLごとにどの列を保存すべきか？

テーブルは、誰がURLを取得したか、いつ取得したか、ダウンロードは成功したか、という3つの問いを軸に設計します。各列には、どの工程から得た値かを明示する必要があります。以下は、今回のテストのレスポンスに基づく最小限の構成です。`video_url`列は完全な1つの文字列として保存し、分割、エンコード、切り詰めは行わないでください。

| 列 | 取得元 | 備考 |
| --- | --- | --- |
| `note_id` | `xiaohongshu/video`の`id` | 24文字。主キーおよび重複判定のキー |
| `note_url` | `xiaohongshu/video`の`url` | 新しいURLの取得に使用 |
| `video_url` | `xiaohongshu/video`の`video_url` | `sign`と`t`を含む完全な文字列 |
| `fetched_at` | リクエスト時刻 | URLの経過時間を知る唯一の手段 |
| `t_time` | `video_url`内の`t`を変換した値 | 参考値。有効期限ではない |
| `total_bytes` | 確認時の`Content-Range`のスラッシュ以降の数値 | ダウンロード後のファイルサイズと照合 |
| `duration_sec` | `xiaohongshu/video` | ffprobeで取得した長さと照合 |
| `download_status` | 自分のコードで設定 | ok、need_refetch、brokenのいずれか |
| `refetch_count` | 自分のコードでカウント | 再取得を1回行ったら停止し、ノートの状態を確認 |
| `request_id`、`charged_usd` | 各レスポンス | サポート問い合わせとコスト集計用 |

最もコストを削減できるのは、`note_id`による重複排除です。同じ動画ノートは、複数のキーワードの検索結果に繰り返し現れることがよくあります。取得前に24文字のIDで重複を除けば、重複1件につき$0.005556を節約できます（2026年12月14日時点のカタログ価格）。

`refetch_count`は、課金が発生し続けるループを防ぎます。再取得を1回行ってもノートが403を返す場合は、`xiaohongshu/note`を呼び出してノートがまだ存在するか確認してください。同じノートを何度も再取得してはいけません。`charged_usd`を合計すれば、月末に監査しなくてもバッチの正確なコストがわかります。

## 403が返ったらどうすべきか、新しいURLはいつ取得すべきか

まず403の発生元を突き止め、そのうえで費用をかけるかどうかを判断します。CDNが403を返し、URLがAPIから受け取った元の文字列と同一であれば、そのURLはもう使えません。`xiaohongshu/video`を1回呼び出して新しいURLを取得し（$0.005556）、すぐにダウンロードしてください。URLが変わっていた場合は保存処理を修正すればよく、新しいURLは不要です。API自体が返すエラーには、それぞれ別のルールがあります。422の場合はリクエストを修正し、リトライはしません。429（レート制限）の場合は、[RFC 6585, section 4](https://www.rfc-editor.org/rfc/rfc6585.html#section-4)のとおり、待機してから再送信します。レスポンスに`Retry-After`があれば、その時間だけ待機してください。

| 表示される内容 | 発生元 | 最初の対応 | 新しいURLが必要か | 費用 |
| --- | --- | --- | --- | --- |
| 403、URLが元と同一 | CDN | `xiaohongshu/video`を1回呼び出す | 必要。すぐにダウンロードする | $0.005556 |
| 403、URLが変化 | CDN | 元の文字列で再度リクエスト | 不要 | $0 |
| HEAD 404 | CDN | `Range`付きのGETで再確認 | GETの結果による | $0 |
| 206だがサイズが一致しない | CDN | `Range`で中断箇所から再開 | 不要 | $0 |
| 422 | API | `next_steps`に従ってリクエストを修正 | 該当なし | $0 |
| 429 | API | 待機してから再送信 | 該当なし | 成功した呼び出しは通常どおり課金 |

![フローチャート。video_urlを取得したら直ちにダウンロードします。ダウンロードが206または200を返し、タイプがvideo/mp4で、サイズがContent-Rangeの合計と一致すれば、ファイルを保存します。403の場合は、URLをAPIから受け取った元の文字列と比較します。異なっていれば、元の文字列で再度ダウンロードします。一致していれば、xiaohongshu/videoを1回呼び出し、新しいURLをすぐにダウンロードします。新しいURLも403を返す場合は、停止してログに記録します。HEAD 404の場合は、Range付きのGETで再確認します。サイズが一致しなければ、Rangeで続きを取得します。](https://everyinfra.com/articles/xiaohongshu-video-url-expired/fig-02-refetch-flow.en.light.svg)

新しいURLの取得回数には上限を設けましょう。新しいURLも403を返す場合は、何度も費用をかけるのではなく、停止してログに記録します。ノートの状態が変わっている可能性があるため、`xiaohongshu/note`を1回呼び出し、`note_unavailable`かどうかを確認してください。

サードパーティのガイド（[FFmpegTool、2026年11月6日更新](https://ffmpegtool.com/blog/xiaohongshu-no-watermark-video-download)）は、短時間に繰り返し送信するとプラットフォームのレート制限に引っかかるおそれがあると警告しています。同ガイドの失敗例には、削除された投稿、非公開の投稿、期限切れのリンクパラメータが挙げられています。APIのリトライにも同じ原則が当てはまります。試行の間隔を空け、リトライ回数に上限を設けてください。

## 1日200本の動画URLを1か月取得すると、費用はいくらになるのか

約$33.33です。2026年12月14日00:13（UTC+8）に確認したカタログでは、`xiaohongshu/video`は1回の呼び出しあたり$0.005556（1,000回あたり$5.556）と表示されており、実際に得た3つの`charged_usd`の値とも一致しています。課金は正確な単価$0.00555556（1,000回あたり$5.555556）で積算され、表示上は$0.005556に丸められています。そのため、1日200本を30日間（6,000回の呼び出し）取得した場合の合計は、$33.34ではなく$33.33になります。

先に`xiaohongshu/note`で各ノートを確認すると、呼び出し回数は倍の12,000回、つまり$66.67になります。検索で動画を探したところ、検索結果20件あたり18件が動画でした。この割合だと、200本の動画には`200 / 18 ≈ 11.1`、切り上げて1日12ページの検索が必要です（30日間で360回の呼び出し、$2.00）。パラメータの誤りによる422は課金されません。

| ケース（30日間） | 呼び出し回数 | 月額コスト | 備考 |
| --- | --- | --- | --- |
| 1日50本の動画URL | 1,500 | $8.33 | `xiaohongshu/video`のみ |
| 1日200本の動画URL | 6,000 | $33.33 | `xiaohongshu/video`のみ |
| 1日200本、先に`note`、次に`video` | 12,000 | $66.67 | ノートが存在し、動画であることを確認 |
| 1日200本、10%で新しいURLが1回必要 | 600回追加 | $3.33追加 | 仮定の割合。実際の403発生率を使用してください |
| この200本を検索で探す | 360回追加 | $2.00増 | 1日12ページ×30日（200÷18を切り上げ、1ページ18/20本の動画で計算） |
| 1日500本の動画のURL | 15,000 | $83.33 | `xiaohongshu/video`のみ |

![XiaohongshuのビデオURLを取得する30日間のコストを示す棒グラフ。1日50件：$8.33。1日200件：$33.33（ティール色で強調）。1日200件でnoteを先に呼び出す場合：$66.67。1日500件：$83.33。200件の棒の上にある小さな薄色の部分は、再取得率10%の場合の追加分$3.33を示します。料金はカタログ記載の1,000回の呼び出しあたり$5.556（2026年12月14日に確認）。](https://everyinfra.com/articles/xiaohongshu-video-url-expired/fig-06-monthly-cost-bar.en.light.svg)

ダウンロードとストレージの費用はお客様側の負担となるため、ここでは量のみを示します。今回の3本の動画は合計316秒、54,445,071バイトで、約172 KB/s（1.38 Mbps）でした。平均18.1 MBで計算すると、1日200本のダウンロードで約3.6 GB/日、30日間で109 GBになります。

サンプルは少数です。13秒のクリップは1.17 MiB、183秒のVlogは33.3 MiBでした。最初の1週間のデータで再計算してください。再生しない場合は`note`で`is_video`を確認し、動画を保存する場合はすぐにダウンロードすることでコストを抑えられます。

APIの対象外となる点もあります。第1に、APIは再生URLを返すだけで、ファイルのダウンロードやホスティングは行わないため、ストレージと帯域幅はお客様側の負担です。第2に、有効期間は保証しません。カタログには「期限切れになる」と記載されていますが、Xiaohongshuは期間を公表しておらず、当社が計測したのも18分53秒までです。

第3に、ノートが削除または非公開になった後も保存済みのURLが使えるかどうかはテストしていません。第4に、URLはXiaohongshuの動画サーバーを指しており、解像度とコーデックはそのサーバー側で決まります。形式を統一する必要がある場合は、ダウンロード後にトランスコードしてください。

Xiaohongshuのその他の機能の料金は[Xiaohongshu APIの料金に関する記事](https://everyinfra.com/blog/xiaohongshu-api-pricing?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)に、全料金は[料金ページ](https://everyinfra.com/app?ref=c1-zenn-legacy-b3&utm_source=zenn&utm_medium=syndication)に掲載しています。検索、ノート、コメントの一連の流れと各ステップのコストについては、[Xiaohongshuのデータ収集：全フローとコストの検証](https://everyinfra.com/blog/xiaohongshu-data-collection-search-notes-comments?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)をご覧ください。

## XiaohongshuはビデオURLの有効期間を公表していますか？

2026年12月14日に確認した公開資料には記載がありません。Xiaohongshuのオープンプラットフォームは、認可ログインとショップデータ向けです。動画再生URLの署名方法や有効期限に関する公式の記述は見つかりませんでした。以下の表に、第三者の資料をそれぞれ出典と日付付きで示します。

| 資料 | 日付 | 記載内容 | 当社データとの関係 |
| --- | --- | --- | --- |
| [オープンソースのXiaohongshuダウンローダーのREADME](https://github.com/JoeanAmier/XHS-Downloader) | 最終プッシュ：2026年12月12日 | Cookieは任意。Cookieなしでは低解像度の動画しかダウンロードできない | 動画の画質はリクエストの識別情報に依存する。画質の比較は行っていない |
| [別のオープンソース収集プロジェクト](https://github.com/NanmiCoder/MediaCrawler) | 最終プッシュ：2026年12月8日。リポジトリはアーカイブ済み（`deprecated`ブランチ） | プラットフォームのコンプライアンス要請により、恒久的に提供を終了し、すべてのソースコードとスクリプトを削除したとの告知あり | Web署名やログインセッションを自前で維持するツールは、プラットフォームの規約や通知によって停止することがある |
| [FFmpegToolのダウンロードガイド](https://ffmpegtool.com/blog/xiaohongshu-no-watermark-video-download) | 2026年11月6日更新 | 失敗の原因：投稿の削除、投稿の非公開化、リンクのパラメータの失効、短時間での大量送信 | 当社の「パラメータの変更」「ノートが表示されない」の分類と一致 |
| [V2EXの開発者による投稿](https://www.v2ex.com/t/1200689) | 2026年3月24日 | CDNがRefererとUser-Agentをチェックし、ブラウザからの直接リクエストには403を返す | サーバー側からのリクエストでは再現しなかった |
| [ビデオURLのデコードに関する個人ブログ](https://iecho.cc/posts/decode-xiaohongshu-video-url) | 2024年3月3日 | ページの`og:video`と`originVideoKey`からURLを組み立てる | この投稿のURLには`sign`も`t`もない。この方法はテストしていない |

2024年3月3日の投稿では、URLの例が`https://sns-video-hw.xhscdn.com/stream/110/259/<file name>_259.mp4`となっており、`/1/`もクエリパラメータもありません。2026年12月14日に当社が受け取ったURLはすべて`/stream/1/110/259/`を使い、末尾に`sign`と`t`が付いています。

URLの形式は2年間で変わりました。旧来の方法で組み立てたURLは現在、「signとtを削除した」ケースに該当して403を返す可能性が高いと考えられます。この旧来の方法はテストしていません。古いスクリプトを使っているチームがコードを確認できるよう、両方の形式を並べて示します。

オープンソースのダウンローダーのREADMEには、Cookieを省略すると低解像度の動画しか取得できず、高画質にはCookieが必要だと記載されています。また、ブラウザのCookie読み込みが長期間メンテナンスされていない第三者モジュールに依存していることも記されています。一方、もう1つのオープンソース収集リポジトリは、2026年12月8日のプッシュ後、プラットフォームのコンプライアンス通知を受けてすべてのコードが削除され、アーカイブされました。自前のスクレイパーではアカウント、Cookie、署名、サイトの変更への対応を維持し続ける必要がありますが、呼び出しごとに課金されるAPIならそれらをサーバー側で処理します。詳しい比較は[XiaohongshuのデータAPIの選択肢](https://everyinfra.com/blog/xiaohongshu-api-official-vs-third-party?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)をご覧ください。

![図。左側の券売機から長い紙の切符が出ています。切符の端には丸い穴が2つあります。右側には、小さなビデオ店の扉の前に改札機があります。完全な切符は通過します。その横では、端が切り取られて穴が1つ欠けた切符が改札機で止められ、床に落ちています。画像内に文字はありません。](https://everyinfra.com/articles/xiaohongshu-video-url-expired/img-gen-signed-url.webp)

*ビデオURL末尾の2つの署名付きパラメータはどちらも必須です。変更や欠落があると、CDNはリクエストを拒否します。概念図であり、データではありません。* [EveryInfraの図](https://everyinfra.com/xiaohongshu-api/video?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)

## よくある質問

### XiaohongshuのビデオURLがしばらくすると使えなくなりました。どうすればよいですか？

まず、CDNのステータスコードとボディの長さを確認してください。403で、207バイトのHTMLまたは空のボディが返る場合は、URLを元の文字列と1文字ずつ比較します。変わっていれば、元の文字列を使ってください。変わっていなければ、`xiaohongshu/video`を1回呼び出して新しいURLを取得し、すぐにダウンロードしてください。この質問は検索候補の「xiaohongshu video url expired」とその中国語表現に基づいています。2026年12月14日の当社データでは、変更していないURLは最長18分53秒まで使えました。

### XiaohongshuのビデオURLには有効期限がありますか？どのくらいで切れますか？

はい。カタログの`video_url`の説明には、URLは署名付きで期限切れになるため、動画を保存するには早めにダウンロードするよう記載されています。Xiaohongshuは期間を公表していません。当社の検証では、変更していないURLは取得後13分37秒から18分53秒の時点で206を返しました。`t`パラメータをデコードするとリクエストの84時間後を示しますが、これは未確認の数値パターンにすぎません。FFmpegTool（2026年11月6日）も、リンクのパラメータの失効をダウンロード失敗の原因として挙げています。

### ビデオURLが403を返すのはなぜですか？

当社が再現した403レスポンスはすべて、URLの変更が原因でした。`sign`に1文字追加したもの、`sign`のみまたは`t`のみのもの、どちらもないものです。こうしたリクエスト12件はすべて403を返しました。V2EXの開発者（2026年3月24日）は、ブラウザからの直接リクエストがRefererとUser-Agentを理由に拒否されると報告しています。サーバー側からのリクエストでは再現しませんでした。URLが変わっておらずヘッダーにも問題がないのに403が返る場合は、新しいURLを取得してください。

### ノートID、完全なリンク、共有用短縮リンクの違いは何ですか？

`xiaohongshu/video`が受け付けるのは、`/explore/`または`/discovery/item/`の完全なリンクのみです。`xiaohongshu/note`は共有用の短縮リンクと24文字のノートIDも受け付けます。IDまたは短縮リンクしかない場合は、先に`note`を呼び出してから`video`を呼び出してください。2026年12月14日00:41:38（UTC+8）には、IDを指定した`note`が、`video`でそのまま使える`/explore/`リンクを返しました。

### xsec_tokenは必要ですか？

`xiaohongshu/video`を呼び出すとき、リンクに`xsec_token`が含まれていればそのまま残してください。カタログでも、`xsec_token`などのクエリパラメータを残すよう求めています。トークンのないリンクでも動作します。今回の3回の呼び出しはすべて、トークンのない`/explore/`リンクを使いました。トークンが重要になるのは、むしろ人がブラウザでノートを開く場合です。4種類のリンク形式の比較は、ノート詳細の記事で紹介しています。

### ノートが削除または非公開にされた場合、APIは何を返しますか？

`xiaohongshu/note`は、`empty_reason`が`note_unavailable`の空の結果を返します。カタログによると、この空の結果は1回の呼び出しとして課金され、それ以外の空の結果は課金されません。このケースで`xiaohongshu/video`を検証できるサンプルはなかったため、バッチ処理では先に`note`で確認してください。

### URLを保存して、数日後に動画をダウンロードできますか？

おすすめしません。カタログにはURLに有効期限があると記載されており、私たちが確認できたのは18分53秒までです。数日後にノートを処理する場合は、ノートのリンクまたは24文字のIDだけを保存し、ダウンロード時に`xiaohongshu/video`を呼び出して新しいURLを取得してください。追加費用は$0.005556で、有効期間を推測する必要もありません。すでに古いURLを保存している場合は、ダウンロード前に`Range`付きのGETで1件ずつ確認し、206ならダウンロード、403なら新しいURLを取得してください。

### 動画URL1件の料金はいくらですか？新しいURLには再度料金がかかりますか？

1回の呼び出しあたり$0.005556、1,000回あたり$5.556です。2026年12月14日の3回のライブ呼び出しは、いずれも`charged_usd`がこの値でした。新しいURLの取得は新たな呼び出しとなり、課金されます。不正なパラメータによる422は課金されません。1日200本の動画を30日間処理すると、約$33.33です。

## 始め方

1. コンソールでAPIキーを作成し、環境変数`EVERYINFRA_API_KEY`に設定します。コードリポジトリには含めないでください。最初のリクエストの送り方は[クイックスタート](https://everyinfra.com/docs?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb#quickstart)で紹介しています。
1. [Xiaohongshu APIページ](https://everyinfra.com/xiaohongshu-api?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)を開き、`xiaohongshu/video`、`xiaohongshu/note`、`xiaohongshu/search`が一覧にあることを確認します。適用される料金は、呼び出し当日のカタログに記載された料金です。
1. [ノート検索エンドポイント](https://everyinfra.com/xiaohongshu-api/search?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)で動画ノートを探します（`is_video`を確認）。IDまたは短縮リンクしかない場合は、[ノート詳細エンドポイント](https://everyinfra.com/xiaohongshu-api/note?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)を呼び出して完全なリンクを取得します。
1. 完全なリンクを[動画詳細エンドポイント](https://everyinfra.com/xiaohongshu-api/video?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)に送信します。`video_url`は変更せずに保存し、同じジョブ内でダウンロードします。ステータスコード、`Content-Type`、`Content-Range`の合計サイズを確認してください。
1. 403が返った場合は、まずURLを比較してから、新しいURLを取得するかを判断します。同じキーで、[Douyin API](https://everyinfra.com/douyin-api?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)など他のプラットフォームの動画データも取得できます。`platform`と`action`を変更してください。

検証について：本記事は、EveryInfraのカタログ（2026年12月14日00:13および00:20（UTC+8）に閲覧）、RFC 9110、RFC 3986と照合しています。また、2026年12月14日にMDN、Pythonのドキュメント、オープンソースのGitHubリポジトリ2件、第三者の情報源3件も確認しました。ライブのAPI呼び出しは00:36〜00:42（UTC+8）、CDNの確認は00:42〜00:55（UTC+8）に実施しました。URLの長期的な有効期限は検証していません。本記事の下書きにはAIを利用し、すべてのステータスコードと課金額を生のレスポンスと照合しました。

## 参考文献

1. [EveryInfra Social Data Catalog](https://api.everyinfra.com/api/v1/social/catalog)、EveryInfra、2026年12月14日00:20（UTC+8）閲覧
1. [EveryInfra Compact Catalog](https://api.everyinfra.com/api/v1/social/catalog?compact=1)、EveryInfra、2026年12月14日00:13（UTC+8）閲覧
1. [EveryInfra Catalog: xiaohongshu](https://api.everyinfra.com/api/v1/social/catalog?platform=xiaohongshu)、EveryInfra、2026年12月14日閲覧
1. [EveryInfra Catalog: xiaohongshu/video](https://api.everyinfra.com/api/v1/social/catalog?platform=xiaohongshu&action=video)、EveryInfra、2026年12月14日閲覧
1. [EveryInfra Catalog: xiaohongshu/note](https://api.everyinfra.com/api/v1/social/catalog?platform=xiaohongshu&action=note)、EveryInfra、2026年12月14日閲覧
1. [EveryInfra Catalog: xiaohongshu/search](https://api.everyinfra.com/api/v1/social/catalog?platform=xiaohongshu&action=search)、EveryInfra、2026年12月14日閲覧
1. [EveryInfra Catalog: xiaohongshu/user_posts](https://api.everyinfra.com/api/v1/social/catalog?platform=xiaohongshu&action=user_posts)、EveryInfra、2026年12月14日閲覧
1. [EveryInfra Catalog: xiaohongshu/comments](https://api.everyinfra.com/api/v1/social/catalog?platform=xiaohongshu&action=comments)、EveryInfra、2026年12月14日閲覧
1. [RFC 9110 HTTP Semantics, 15.5.4 403 Forbidden](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.4)、IETF、2022年6月、2026年12月14日閲覧
1. [RFC 9110 HTTP Semantics, 15.3.7 206 Partial Content](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.7)、IETF、2022年6月、2026年12月14日閲覧
1. [RFC 9110 HTTP Semantics, 9.3.2 HEAD](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.3.2)、IETF、2022年6月、2026年12月14日閲覧
1. [RFC 9110 HTTP Semantics, 14.2 Range](https://www.rfc-editor.org/rfc/rfc9110.html#section-14.2)、IETF、2022年6月、2026年12月14日閲覧
1. [RFC 9110 HTTP Semantics, 14.4 Content-Range](https://www.rfc-editor.org/rfc/rfc9110.html#section-14.4)、IETF、2022年6月、2026年12月14日閲覧
1. [RFC 9110 HTTP Semantics, 15.5.5 404 Not Found](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.5)、IETF、2022年6月、2026年12月14日閲覧
1. [RFC 9110 HTTP Semantics, 15.5.21 422 Unprocessable Content](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.21)、IETF、2022年6月、2026年12月14日閲覧
1. [RFC 9110 HTTP Semantics, 15.5.17 416 Range Not Satisfiable](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.17)、IETF、2022年6月、2026年12月14日閲覧
1. [RFC 9110 HTTP Semantics, 10.1.3 Referer](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.1.3)、IETF、2022年6月、2026年12月14日閲覧
1. [RFC 9110 HTTP Semantics, 10.1.5 User-Agent](https://www.rfc-editor.org/rfc/rfc9110.html#section-10.1.5)、IETF、2022年6月、2026年12月14日閲覧
1. [RFC 9110 HTTP Semantics, 14.3 Accept-Ranges](https://www.rfc-editor.org/rfc/rfc9110.html#section-14.3)、IETF、2022年6月、2026年12月14日閲覧
1. [RFC 9110 HTTP Semantics, 15.3.1 200 OK](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.1)、IETF、2022年6月、2026年12月14日閲覧
1. [RFC 3986 URI Generic Syntax, 3.4 Query](https://www.rfc-editor.org/rfc/rfc3986.html#section-3.4)、IETF、2005年1月、2026年12月14日閲覧
1. [RFC 3986 URI Generic Syntax, 2.1 Percent-Encoding](https://www.rfc-editor.org/rfc/rfc3986.html#section-2.1)、IETF、2005年1月、2026年12月14日閲覧
1. [RFC 6585 Additional HTTP Status Codes, 4 429 Too Many Requests](https://www.rfc-editor.org/rfc/rfc6585.html#section-4)、IETF、2012年4月、2026年12月14日閲覧
1. [RFC 6750 Bearer Token Usage, 2.1 Authorization Request Header Field](https://www.rfc-editor.org/rfc/rfc6750.html#section-2.1)、IETF、2012年10月、2026年12月14日閲覧
1. [403 Forbidden](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/403)、MDN、2026年12月14日閲覧
1. [206 Partial Content](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/206)、MDN、2026年12月14日閲覧
1. [404 Not Found](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/404)、MDN、2026年12月14日閲覧
1. [Range header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Range)、MDN、2026年12月14日閲覧
1. [Content-Range header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Range)、MDN、2026年12月14日閲覧
1. [HEAD request method](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/HEAD)、MDN、2026年12月14日閲覧
1. [HTTP range requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Range_requests)、MDN、2026年12月14日閲覧
1. [Referer header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Referer)、MDN、2026年12月14日閲覧
1. [User-Agent header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/User-Agent)、MDN、2026年12月14日閲覧
1. [URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)、MDN、2026年12月14日閲覧
1. [parseInt()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt)、MDN、2026年12月14日閲覧
1. [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)、MDN、2026年12月14日閲覧
1. [urllib.parse: Parse URLs into components](https://docs.python.org/3/library/urllib.parse.html)、Pythonドキュメント、2026年12月14日閲覧
1. [datetime.fromtimestamp](https://docs.python.org/3/library/datetime.html#datetime.datetime.fromtimestamp)、Pythonドキュメント、2026年12月14日閲覧
1. [Built-in Functions: int()](https://docs.python.org/3/library/functions.html#int)、Pythonドキュメント、2026年12月14日閲覧
1. [Requests Advanced Usage: Body Content Workflow](https://requests.readthedocs.io/en/latest/user/advanced/#body-content-workflow)、Requestsドキュメント、2026年12月14日閲覧
1. [Requests Advanced Usage: Timeouts](https://requests.readthedocs.io/en/latest/user/advanced/#timeouts)、Requestsドキュメント、2026年12月14日閲覧
1. [Requests Quickstart: Raw Response Content](https://requests.readthedocs.io/en/latest/user/quickstart/#raw-response-content)、Requestsドキュメント、2026年12月14日閲覧
1. [curl man page](https://curl.se/docs/manpage.html)、curlプロジェクト、2026年12月14日閲覧
1. [ffprobe Documentation](https://ffmpeg.org/ffprobe.html)、FFmpegプロジェクト、2026年12月14日閲覧
1. [README of an open-source Xiaohongshu downloader](https://github.com/JoeanAmier/XHS-Downloader)、GitHub、最終プッシュ2026年12月12日、2026年12月14日閲覧
1. [Open-source collection project repository (archived)](https://github.com/NanmiCoder/MediaCrawler)、GitHub上のリポジトリ、最終プッシュ2026年12月8日、2026年12月14日閲覧
1. [Xiaohongshu video download and failure checks](https://ffmpegtool.com/blog/xiaohongshu-no-watermark-video-download)、FFmpegToolの記事、2026年11月6日更新、2026年12月14日閲覧
1. [Post sharing a video download tool](https://www.v2ex.com/t/1200689)、V2EX、2026年3月24日、2026年12月14日閲覧
1. [Decoding Xiaohongshu video URLs without watermark](https://iecho.cc/posts/decode-xiaohongshu-video-url)、個人ブログ、2024年3月3日、2026年12月14日閲覧
1. [Xiaohongshu note detail errors on the most stable Xiaohongshu (RedNote) API](https://everyinfra.com/blog/xiaohongshu-note-detail-xsec-token?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)、EveryInfraブログの記事、2026年12月12日公開
1. [Xiaohongshu comment read errors: 13 live calls](https://everyinfra.com/blog/xiaohongshu-comments-read-failed?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)、EveryInfraブログ、2026年12月8日
1. [missing_param 422: the parameter is there but the API says it is missing](https://everyinfra.com/blog/missing-param-422-error?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)、EveryInfraブログの記事、2026年12月3日公開
1. [Xiaohongshu data API options (2026): official, open source or pay per call](https://everyinfra.com/blog/xiaohongshu-api-official-vs-third-party?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)、EveryInfraブログの記事、2026年11月24日公開
1. [Xiaohongshu data API cost per 1,000 requests](https://everyinfra.com/blog/xiaohongshu-api-pricing?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)、EveryInfraブログ、2026年11月17日
1. [Xiaohongshu data collection: search, notes and comments, full flow and cost test](https://everyinfra.com/blog/xiaohongshu-data-collection-search-notes-comments?utm_source=zenn&utm_medium=syndication&utm_campaign=os1-bb)、EveryInfraブログの記事、2026年11月14日公開

---

:::message
この記事は EveryInfra ブログの記事の転載です。原文：[Xiaohongshuの動画URLが期限切れになる問題：最も安定したXiaohongshu (RedNote) APIでsign・t・HEADチェックを検証](https://everyinfra.com/ja/blog/xiaohongshu-video-url-expired)

EveryInfra は AI エージェントと開発者向けの USD 従量課金データ API（月額 $0）です：[本番 API キーを即時取得（コンソール）](https://everyinfra.com/app?ref=c1-zenn-legacy-b3&utm_source=zenn&utm_medium=syndication) ｜ [API ドキュメント（ログイン不要・184 プラットフォーム）](https://everyinfra.com/en/docs?ref=c1-zenn-legacy-b3&utm_source=zenn&utm_medium=syndication)
:::
