---
title: "プロキシ障害（NodeMaven/IPRoyal）に備えるREST API切替とWeibo 65・Wildberries 6同期設計"
emoji: "📡"
type: "tech"
topics: ["python", "api", "webscraping", "mcp", "ecommerce"]
published: true
---

プロキシプール経由のデータ取得パイプラインでは、単一プロバイダーの特定リージョンや静的IPプールに障害が発生すると、リトライのたびに通信量とタイムアウト待機時間だけが増え続けます。

**2026年12月29日〜30日**にかけての公開ステータスページの観測では、NodeMavenの静的プロキシ障害とIPRoyalの主要リージョン（US・香港・日本）ISPプロキシ障害が同時に発生しました。本記事では、この実事例をベースに**Pythonによるサーキットブレーカー切替**と、**構造化JSON REST API（Weibo 65同期エンドポイント・Wildberries 6同期エンドポイント）へのフォールバック設計**を解説します。

---

## 1. 公開ステータスページで観測された同時障害タイムライン（2026-12-30 08:19 UTC+8 確認）

| サービス | 公開ステータスAPI（`HTTP 200`） | 発生日時（UTC） | ステータス | 影響範囲 |
|---|---|---|---|---|
| **NodeMaven** | `status.nodemaven.com/api/v2/incidents.json` | `2026-12-29T13:37:08Z` | `major / investigating` | Static proxies Partial Downtime（10時間以上継続） |
| **IPRoyal** | `status.iproyal.com/api/v2/incidents.json` | `2026-12-29T00:53:56Z` | `major / monitoring` | 米国 ISP プロキシ一部利用不可 |
| **IPRoyal** | `status.iproyal.com/api/v2/incidents.json` | `2026-12-28T06:51:16Z` | `major / investigating` | 香港 ISP プロキシ一部利用不可 |
| **IPRoyal** | `status.iproyal.com/api/v2/incidents.json` | `2026-12-27T15:19:26Z` | `major / monitoring` | 日本 ISP プロキシ一部利用不可 |

米国・香港・日本のISPプールが連鎖的に不安定な状態では、同じHTMLスクレイピング経路のままローテーション間隔を縮めても成功率は改善しません。**ブラウザ描画・プロキシ管理・HTMLパースをクライアント側から切り離し、同期JSON返却エンドポイントへ逃がすフェイルオーバー境界**が必要です。

---

## 2. Weibo（65同期API）と Wildberries（6同期API）のカタログ実測（184プラットフォーム対応）

EveryInfra の公開カタログ（`https://api.everyinfra.com/api/v1/social/catalog?compact=1`、`184` プラットフォーム・`1,913` データ機能 + `17` AI検索ツール）では、Weibo 全 `65` エンドポイントおよび Wildberries 全 `6` エンドポイントがすべて **同期（`sync`）モード** で提供されています。

2026年12月30日 08:19 UTC+8 に実行した実機リクエスト結果は以下の通りです。

| 呼び出し対象 | 必須 `params` | ステータス・応答時間 | 返却サイズ / 件数 | `request_id` | 課金仕様 |
|---|---|---|---|---|---|
| `weibo.trending` | `{}` | `HTTP 200` / `814.6 ms`（初回 `2,061.7 ms`） | `8,035 B` / `20` 件 | `req_3256f66815df4b9c` | `$0.000556` / 回 |
| `weibo.search` | `{"keyword": "AI"}` | `HTTP 200` / `1,740.5 ms` | `6,944 B` / `8` 件 | `req_38814c4d44a7424a` | `$0.000806` / 回 |
| `wildberries.product_detail` | `{"product_id": "243251091"}` | `HTTP 200` / `1,496.9 ms` | `6,311 B` / 商品詳細 | `req_1193580e25374cda` | `$0.000833` / 回 |
| `wildberries.reviews` | `{"product_id": "243251091"}` | `HTTP 200` / `2,274.5 ms` | `10,812 B` / `20` 件 | `req_f4ce1c72ef4b4d8c` | `$0.004833` / 回 |
| `weibo.search`（パラメータ欠落） | `{}` | **`HTTP 422`** / `474.8 ms` | `missing_param` | `req_934ff866221f4548` | **`$0.00`（`retryable: false`）** |

> 実装上の重要ポイント：すべての入力引数は JSON トップレベルではなく **`"params": {...}`** の内側にネストして渡します（トップレベル指定時は `HTTP 422 unknown_param` で即時エラーになり、失敗した同期呼び出しは非課金 `Failed synchronous calls are not charged` となります）。

---

## 3. Python 実装：サーキットブレーカー ＋ スキーマ正規化コード

```python
from __future__ import annotations

import os
import time
from typing import Any
import httpx

ENDPOINT = "https://api.everyinfra.com/api/v1/social"


class FailoverRouter:
    """プロキシ連続失敗時に同期REST APIへ安全に切り替えるルーター。"""

    def __init__(self, api_key: str, threshold: int = 2, cooldown_sec: int = 300) -> None:
        self.api_key = api_key
        self.threshold = threshold
        self.cooldown_sec = cooldown_sec
        self.failures = 0
        self.open_until = 0.0

    def is_open(self) -> bool:
        return time.monotonic() < self.open_until

    def trip_on_proxy_error(self) -> None:
        self.failures += 1
        if self.failures >= self.threshold:
            self.open_until = time.monotonic() + self.cooldown_sec

    def fetch_sync_json(self, platform: str, action: str, params: dict[str, Any]) -> dict[str, Any]:
        payload = {"platform": platform, "action": action, "params": params}
        with httpx.Client(timeout=25.0) as client:
            resp = client.post(
                ENDPOINT,
                headers={
                    "Authorization": f"Bearer {self.api_key}",
                    "Content-Type": "application/json",
                },
                json=payload,
            )
            data = resp.json()
            if resp.status_code == 422:
                # 入力不備は非リトライかつ非課金
                raise ValueError(f"Invalid params for {platform}.{action}: {data}")
            resp.raise_for_status()
            return data


def normalize_wb_and_weibo(keyword: str, wb_product_id: str) -> dict[str, Any]:
    router = FailoverRouter(api_key=os.environ["EVERYINFRA_API_KEY"])
    # プロキシ側の連続 403/503 でブレーカーが開いた想定
    router.trip_on_proxy_error()
    router.trip_on_proxy_error()

    if router.is_open():
        wb_item = router.fetch_sync_json("wildberries", "product_detail", {"product_id": wb_product_id})
        wb_revs = router.fetch_sync_json("wildberries", "reviews", {"product_id": wb_product_id})
        wb_trending = router.fetch_sync_json("weibo", "trending", {})
        return {
            "sku_brand": (wb_item.get("results") or {}).get("brand"),
            "review_sample": len(wb_revs.get("results") or []),
            "weibo_hot_top3": [x.get("title") for x in (wb_trending.get("results") or [])[:3]],
        }
    return {}
```

---

## 4. 運用設計のポイント

1. **`422` と `429/503` を明確に分離する**：スキーマ検証エラー（`HTTP 422`）はリトライしても通らないため即座に例外化し、ネットワーク系一時障害のみ指数バックオフで再送します。
2. **失敗時の無駄課金ゼロを前提に監査ログを残す**：同期呼び出しの失敗時は非課金となるため、レスポンス内の `request_id` と `billing.charged_usd` をそのまま台帳へ保存しておくとコスト追跡が容易になります。

---

### 関連リファレンス・OSSツール

- [API ドキュメント（184 プラットフォーム・1,913 機能対応）](https://everyinfra.com/ja/docs?ref=c1-zenn-proxy1230-b3)
- [everyinfra-cli (OSS GitHub リポジトリ)](https://github.com/everyinfra/everyinfra-cli)
