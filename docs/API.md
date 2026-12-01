# Japan Holiday Data API v1

日本の祝日・休日を日付から引くための、認証不要の静的JSON APIです。JSONはUTF-8（BOMなし）、メディアタイプは `application/json` です。本番の基本URLは **`https://gomadaifuku.github.io/japan-holiday-data/`** です。すべてのパスは末尾の `/` を含むこのURLからの相対パスです。受入時には認証なしのHTTPS GETで確認しました。[本番の受入結果](TEST_RESULTS.md)

| HTTPS GET | 取得内容 | サイズ設計目標 |
| --- | --- | --- |
| [manifest.json](https://gomadaifuku.github.io/japan-holiday-data/manifest.json) | 収録期間、確認時刻、全体・年別のバージョン | 16 KiB以内 |
| [holidays/2026.json](https://gomadaifuku.github.io/japan-holiday-data/holidays/2026.json) | 例として2026年の祝日のみ | 1年あたり8 KiB以内 |
| [holidays/2027.json](https://gomadaifuku.github.io/japan-holiday-data/holidays/2027.json) | 例として2027年の祝日のみ | 同上 |
| [data-license.json](https://gomadaifuku.github.io/japan-holiday-data/data-license.json) | 出典、公式CSVのURL、加工者、データの利用条件 | — |
| [トップページ](https://gomadaifuku.github.io/japan-holiday-data/) | 日本語の配信状況と年選択画面（HTML） | — |

収録年ごとのURLは `holidays/YYYY.json` です。年はManifestの `yearVersions` にある4桁のキーから選んでください。配信単位は1年で、全期間一括JSON、ページング、検索用クエリは提供していません。

月間カレンダーでは表示する月の年だけを取得できます。日付は日本の暦日です。たとえば2026年11月23日なら、2026年のファイルの `holidays["11-23"]` で名称を引きます。端末のタイムゾーンで深夜の時刻をUTCに変換すると別日になるため、カレンダーに表示する年・月・日でキーを組み立ててください。

## JSONを再利用するときの出典・利用条件

データ提供元は内閣府です。gomadaifukuが、内閣府ホームページ「国民の祝日について」の公式CSVを年別JSONに加工して配信しています。本サービスは内閣府が運営する公式サービスではありません。[内閣府ホームページの取得元CSV](https://www8.cao.go.jp/chosei/shukujitsu/syukujitsu.csv) · [内閣府ホームページの掲載ページ](https://www8.cao.go.jp/chosei/shukujitsu/gaiyou.html)

内閣府由来の祝日データは公共データ利用規約（第1.0版、PDL1.0）に基づいて利用しています。プログラムのライセンスはMITです。[内閣府ホームページ利用規約](https://www.cao.go.jp/notice/rule.html) · [公共データ利用規約（第1.0版）原文](https://www.digital.go.jp/resources/open_data/public_data_license_v1.0) · [プログラムのMIT License](../LICENSE)

アプリからは基本URLを起点に `GET data-license.json` で出典・加工者・利用条件を取得できます。祝日データを再配布するときは、出典と規約のリンク、gomadaifukuによるCSVからJSONへの加工をアプリの情報画面や同梱文書に記載してください。さらに編集した場合はその内容と主体も明記してください。この情報は独立したファイルで提供するため、Manifest・年別JSONの既存スキーマとバージョン計算はそのまま利用できます。

`data-license.json` の `sourceUrl` は元のCSV、`dataLicenseUrl` は規約本文、`modifiedBy` と `modification` は加工者と加工内容を示します。`softwareLicense` はプログラムに適用するライセンスです。利用条件の案内は祝日データとは別に更新されるため、再配布時には最新の案内を確認してください。

## Manifest

| キー | JSON型 | 定義 |
| --- | --- | --- |
| schemaVersion | number（整数） | この契約は `1`。利用側の対応範囲を判定する |
| dataVersion | string | 全日付・名称のSHA-256、小文字16進数64桁 |
| minYear / maxYear | number（整数） | 最初・最後の収録年。両端を含む |
| recordCount | number（整数） | 全収録年の祝日・休日の日付数 |
| updatedAt | string | データ内容の最終変更を検知した時刻 |
| checkedAt | string | 公式CSVを正常に取得・検証した時刻 |
| source | string | `内閣府` |
| sourceUrl | string | データ元の公式CSVのHTTPS URL |
| yearVersions | object | すべての収録年をキー、各年のSHA-256を値とする辞書 |

時刻はISO 8601で、オフセットは `+09:00`（日本時間）です。公式CSVの内容が同一なら、通常更新で `checkedAt` だけが進みます。この時刻は配信元が公式CSVを確認した時刻です。端末自身の最終同期日時は別に記録してください。スキーマの変更は `schemaVersion` で識別します。[Manifestスキーマ](../schemas/manifest.schema.json)

## 年別JSON

| キー | JSON型 | 定義 |
| --- | --- | --- |
| schemaVersion | number（整数） | Manifestと同じスキーマバージョン |
| year | number（整数） | 要求したファイルの年 |
| dataVersion | string | Manifestの `yearVersions["YYYY"]` に対応するSHA-256 |
| holidays | object | ゼロ埋めした `MM-DD` → 公式CSVの日本語名称 |

構造とハッシュの**架空のテスト例**を示します。1件のみを収録したこの例では、名称に含まれる文字もハッシュの入力です。

```json
{"schemaVersion":1,"year":2030,"dataVersion":"90a4740107b9b7761b8be6024ad49dab60ea9410775c581b2b12e16f2ae1216a","holidays":{"01-01":"テスト休日"}}
```

該当年のファイルを正常に取得したうえで `holidays` に日付がなければ「この公式CSVに掲載されていない日」です。年が未収録、ファイルが取得できない、またはバージョン不一致なら、その年の祝日の有無は判定できません。提供元が「休日」とする名称もそのまま返します。[年別スキーマ](../schemas/holidays.schema.json)

## バージョンの計算

全体・年別とも、対象日の完全な日付 `YYYY-MM-DD` と名称をペアにして日付の昇順に並べます。この二次元配列を、日本語をエスケープせず、区切りに空白を入れないJSONとしてUTF-8に変換し、BOMや末尾の改行を加えずSHA-256を計算します。上記テスト例のハッシュ入力は `[["2030-01-01","テスト休日"]]` です。

日付順やCSVの文字コードの違い、CSVのHTTPヘッダー、ファイルの整形、取得日時はハッシュ値に影響しません。年別ハッシュを再計算するときはキーにファイルの年とハイフンを付け、完全な日付に戻してください。実装例は [version_manager.py](../scripts/version_manager.py) にあります。

## Garminアプリ側での同期と保存

1. **起動・月移動**　対象年の検証済みキャッシュがあれば先に表示します。カレンダーの再描画ごとの通信を避け、最終同期から時間がたった場合や未取得年を表示する場合にManifestを確認します。配信側の定期確認は月曜06:15（日本時間）で、手動更新もあります。
2. **Manifestを取得**　HTTPS GETの成功、JSON形式、対応する整数の `schemaVersion`、`yearVersions` の構造を確認します。対象年のキーがなければ「未収録」です。古い年別キャッシュが残っていても現在の公式データとして表示しないようにします。
3. **必要な年だけ取得**　`yearVersions["YYYY"]` が保存済みの同じ年のバージョンと一致し、その年のデータも揃っていれば年別GETは不要です。未取得または不一致なら `holidays/YYYY.json` をGETします。別の年だけが変更されたときに、表示中の年を取り直す必要はありません。
4. **検証してから置換**　取得したJSONの `year` が要求年、`schemaVersion` がManifestと同じ対応版、`dataVersion` が手順2で得た当該年の値であることを確認します。`holidays` はその年に実在するゼロ埋め日付をキー、空でない日本語名称を値とする辞書です。年の全件を検証してから、データとその年のバージョンを一組で永続化します。名称変更・削除も反映されるよう、その年は丸ごと置き換えます。
5. **表示**　保存済みの年から日付を検索し、日本語の名称をそのまま表示します。オフラインなら利用できるキャッシュと最終同期日時を示し、データがない年には「未取得」または「未収録」と表示します。出典・加工者・規約はアプリの情報画面または同梱文書から参照できるようにします。

| 取得時の状態 | アプリ側の扱い |
| --- | --- |
| Manifestの取得失敗、タイムアウト、一時的なサーバーエラー | 検証済みキャッシュを保持し、間隔を空けてManifestから再試行する。直前の失敗で最終成功日時を進めない |
| Manifestにある年のファイルが404、または年別バージョンが不一致 | Pagesのキャッシュ反映ずれや障害の可能性がある。空データとして保存せず、後でManifestと対象年を読み直す |
| 未対応スキーマ、壊れたJSON、不正な年・日付・名称 | 新データの保存を中止する。対応版の確認または次回の正常な応答まで、直前の検証済みデータを使う |
| 通信中断・端末の保存容量不足 | データ保存の完了前に新バージョンを書き込まない。年別データとバージョンのどちらかだけが残った場合は次回同期で再取得する |

**実機検証に引き継ぐ項目**　2026年11月26日の本番取得時のサイズはManifestが5,739バイト、2026年の年別JSONが545バイトでした。これは実測例で、最大サイズの保証ではありません。Venu 4でConnect IQのHTTPS通信・JSON受信、展開後のメモリ使用量、端末再起動後のキャッシュ、年越し・通信断・復帰時の表示、再試行間隔と電池への影響を確認してください。Garmin実機による動作確認は後続のアプリ開発工程で行います。[Garmin Connect IQ Communications API](https://developer.garmin.com/connect-iq/api-docs/Toybox/Communications.html)
