# Japan Holiday Data 運用手順（Ver.0.01）

本番は2026年11月26日に初回公開し、`build`、`deploy`、`verify` がすべて成功した。次回以降は「通常の手動更新」を使う。[公開サイト](https://gomadaifuku.github.io/japan-holiday-data/) · [初回公開の実行記録](https://github.com/gomadaifuku/japan-holiday-data/actions/runs/45746725797)

## 通常の手動更新

1. 本番の [manifest.json](https://gomadaifuku.github.io/japan-holiday-data/manifest.json) を取得し、実行前の内容を保存する。特に `checkedAt`、`updatedAt`、`dataVersion`、`yearVersions` を残す。
2. [Actions → Update holiday data](https://github.com/gomadaifuku/japan-holiday-data/actions/workflows/update-holidays.yml) で **Run workflow → main** を選んで1回実行する。`initial` と `restore_from_release` はオフ、`approve_removals` と `restore_run_id` は空欄とする。
3. 対象の手動実行（`workflow_dispatch`）のRun IDを記録する。SummaryでCSV取得、件数、前回・今回のハッシュ、差分を確認し、`build` → `deploy` → `verify` がそれぞれ成功したことを確認する。mainへのpushも更新を起動するため、同じ時刻帯に複数の実行がある場合はイベントとブランチで識別する。
4. 同じ公開URLからManifestを再取得し、実行前のものと比較する。公式データに変更がなければ `dataVersion`、全件の `yearVersions`、`updatedAt` は一致し、`checkedAt` が進む。ETagとLast-Modifiedは取得の記録に利用する。公式CSVに変更があった場合は、差分と対象年のバージョンを照合する。削除が含まれる場合は下記の承認手順を使用する。

2026年11月26日の通常更新では、次のコマンドで入力を省略して1回実行し、3ジョブの成功を確認した。公開後、`checkedAt` が12:06:34から17:39:42（日本時間）に進み、`updatedAt`、全体と各年のハッシュを維持した。[通常更新の実行記録](https://github.com/gomadaifuku/japan-holiday-data/actions/runs/45785006080)

```sh
gh workflow run update-holidays.yml -R gomadaifuku/japan-holiday-data --ref main
```

受入確認を再現するときは、対象RunのSummaryから `holiday-backup-<試行番号>` を取得し、元のZIPのSHA-256を成功した `verify` の記録と照合してから空の作業ディレクトリに展開する。展開先の `public/manifest.json` がこのRunの期待値となる。リポジトリのルートから次を実行する（`/path/to/extracted` は実際の展開先に置き換える）。

```sh
python -m scripts.check_official --csv /path/to/extracted/data/raw/syukujitsu.csv --public /path/to/extracted/public
python -m scripts.published --base-url https://gomadaifuku.github.io/japan-holiday-data/ --expected-manifest /path/to/extracted/public/manifest.json
```

前者は保存された公式CSVと年別JSONを全件突合する。後者は公開ManifestをそのRunの期待値と比較し、全収録年の内容・ハッシュ整合性、出典ファイル、トップページとアセット、未収録年の404を匿名HTTPSで確認する。Pagesのキャッシュ反映を考慮した再試行を含む。実行後に別の更新が公開された場合は、検証対象に最新の正常Runを使う。[本番受入テスト結果](TEST_RESULTS.md)

## 初回構築時の設定と公開（再構築用）

1. リポジトリ管理者が `gomadaifuku/japan-holiday-data` の公開範囲が **Public**、既定ブランチが **main** であることを確認する。Visibility の変更は既存リポジトリの内容を公開する操作なので、必要な場合は所有者が判断する。
2. **Settings → Actions → General** で Actions と GitHub公式の `actions/*` の使用を許可する。Workflow permissionsの既定は読み取りでよい。ワークフロー内で権限をジョブ別に指定しており、個人用トークンやSecretsの登録は不要。
3. **Settings → Pages → Build and deployment → Source → GitHub Actions** を選ぶ。カスタムドメインは空欄とし、標準のHTTPS URLを使用する。**Settings → Environments → github-pages** のデプロイ許可ブランチを `main` に設定する。無人の定期更新を行う場合は、毎回の手動承認が必要な保護ルールを設定しない。
4. PRの **Checks → Check holiday data** で単体テスト、Runnerからの内閣府CSV取得、全件突合が成功したことを確認してレビュー・マージする。この検証は開発ブランチへのpushでも実行される。
5. 初回マージ直後の通常の更新は、まだ存在しないManifestの404で停止する。**Actions → Update holiday data → Run workflow** でブランチに `main` を選び、`initial` のみにチェックして実行する。初回フラグはManifest自体の404だけを許容する。既に存在するManifestは初回でも比較対象となる。
6. `build → deploy → verify` の3ジョブと最終検証の成功を確認する。**deployのSummaryに表示されたURL** を記録し、そのURLからトップページ、`manifest.json`、`holidays/YYYY.json` を開く。実端末で年を選択し、該当年のJSONを取得する。未収録年へのGETは404となる。
7. 初回公開後、リンクを設置したURL `https://gomadaifuku.github.io/japan-holiday-data/` を管理者から内閣府大臣官房政策評価広報課へ連絡する。連絡の有無は管理者が確認し、案内ページのフォームを使用する。[内閣府ホームページへのリンクについて](https://www.cao.go.jp/notice/aboutlink.html)

ブランチルールを利用する場合は、PRでの `Check holiday data` を必須チェックに指定できる。[GitHub Pagesのカスタムワークフロー](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)

## 定期実行の確認と停止からの再開

`main` の [update-holidays.yml](../.github/workflows/update-holidays.yml) にある `15 21 * * 0` は、UTC日曜21:15、日本時間の毎週月曜06:15に対応する。GitHubのキュー状況で開始が遅れることがある。同じ公開先への更新は取得・比較から公開検証まで直列化される。

初回の定期実行は **2026年11月30日（月）06:58:25 JST** に `main` で自動起動した。予定から約43分後の起動で、`build`、`deploy`、`verify` はすべて成功した。公開Manifestの `checkedAt` は同日06:58:43 JSTとなった。12月2日の再確認時にもワークフローは `active` だった。[初回の定期実行](https://github.com/gomadaifuku/japan-holiday-data/actions/runs/46315097726)

以降の定期確認では、最新Runのイベントが `schedule`、対象が `main` であることを確かめ、3ジョブの結果と公開Manifestの `checkedAt` を照合する。GitHub CLIでは次のコマンドで状態と実行履歴を確認できる。[scheduleイベントの実行一覧](https://github.com/gomadaifuku/japan-holiday-data/actions/workflows/update-holidays.yml?query=event%3Aschedule)

```sh
gh api repos/gomadaifuku/japan-holiday-data/actions/workflows/update-holidays.yml --jq .state
gh run list -R gomadaifuku/japan-holiday-data --workflow update-holidays.yml --branch main --event schedule --limit 5
```

月1回および翌年分の追加が見込まれる2月頃に、Actionsの直近の成功日時、公式CSVの最終収録年、Pagesの表示、無料枠・利用条件を確認する。ページに最終確認から14日を超えた注意が出た場合は `checkedAt` と最後のRunのログを照合する。公開リポジトリで60日間アクティビティがないと定期ワークフローが無効化される場合がある。**Actions → Update holiday data** で無効化の表示を確認し、**Enable workflow** を選んでから通常の手動更新を実行する。その後、次の月曜のschedule実行を確認する。[GitHubの再有効化手順](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/disabling-and-enabling-a-workflow)

公表元の規約やリンク先が変わった場合は、[内閣府の利用規約](https://www.cao.go.jp/notice/rule.html) と [公共データ利用規約（第1.0版）](https://www.digital.go.jp/resources/open_data/public_data_license_v1.0) を確認する。出典・加工者・利用条件の変更はREADME、API仕様、配信ページ、`templates/data-license.json` に反映し、PRでレビューする。

## 既存の日付が削除された場合

1. 通常更新の失敗ログで削除された日付と名称、名称変更、追加、収録範囲、今回の `dataVersion` を確認する。名称のみの変更や連続した新しい年の追加は自動処理される。
2. 内閣府の案内ページと実際のCSVを照合する。一時的な欠損や配布元の障害なら公開済みデータを維持し、公式データが回復してから再実行する。
3. 正当な削除と判断した管理者は、**Run workflow** の `approve_removals` に、レビューした候補全体のSHA-256（小文字16進64桁）を入力する。初回・復旧の入力は使用しない。実行時にCSVが変わって候補ハッシュが異なる場合は再び停止する。全日付削除・年の途中欠落・不正な日付など、品質検証の失敗はこの承認でも公開できない。

## 失敗箇所ごとの対応

| 段階 | 確認と操作 |
|---|---|
| CSVの通信 | 取得元URL、HTTPステータス、通信エラーを調べる。一時的な失敗は最大3回の試行後に停止する。解消後に手動更新する。 |
| CSVの形式・件数・前回データの取得 | ヘッダー、名称、欠損年、公開先URL・各年別JSONを確認する。既存Manifestを取得できないときはアクセスやPagesの配信状態を回復してから再試行する。 |
| build・テスト | Summaryと失敗ステップを読み、ローカルでテストとプレビューを実行する。更新失敗時も公開中のPagesを参照できる。 |
| deploy | Settings → Pages のSource、github-pages環境の許可ブランチ、デプロイ権限、Artifactの有効期限を確認する。サイトと現在のManifestを照合してから再実行する。 |
| verify | 公開先のURL、HTTP・Content-Type、日付件数、`checkedAt`・バージョンの不一致を調べる。検証はキャッシュ反映を待って再試行する。反映後に失敗したverifyジョブを再実行し、それでも不整合が続く場合は確認済みのバックアップを選ぶ。 |

## バックアップの取得と復旧

`build` は `holiday-backup-<実行試行番号>` Artifact（`public/` 全体と `data/raw/syukujitsu.csv`）と、公開用のPages Artifactを別々に作る。バックアップの保持設定は90日で、リポジトリ・組織側の上限にも従う。復旧元には**公開後のverifyまで成功したmainのUpdate holiday data** を使用する。Actionsのrun URL末尾の数値がRun ID。保存対象のRunとverifyジョブを削除すると復旧元の検証情報も失われる。

- **有効期間内の復旧**：手動実行で `restore_run_id` に正常時のRun IDを入力し、他の入力は初期値のまま実行する。同じRunで再実行した場合も以前のバックアップを保持する。ワークフローは、そのRunで直近に成功したverifyに記録されたZIPのSHA-256でArtifactを選択・検証し、元のCSVと保存済みJSONを全件突合して同じサイトを公開する。復旧後のverifyも実際の公開先に対して行う。
- **長期保存**：正常なRunのSummaryから、成功した検証に対応する `holiday-backup-<実行試行番号>` の元のZIPをダウンロードする。ZIPを展開・再圧縮せず、`holiday-backup.zip`、Run ID、公開された `dataVersion`、verifyの `Verified backup SHA-256` の値を保管する。Linuxでは `sha256sum holiday-backup.zip`、PowerShellでは `Get-FileHash holiday-backup.zip -Algorithm SHA256` で元のSHA-256と照合できる。このZIPのSHA-256は祝日データの `dataVersion` とは別の値である。
- **Artifact期限後の復旧**：管理者が、元のRunと同じリポジトリにタグ名 `pages-backup-<Run ID>` のGitHub Releaseを作成し、保存した元のZIPをファイル名 `holiday-backup.zip` で添付する。タグの対象には元Runのコミットを選ぶ。手動実行で `restore_run_id` を指定し、`restore_from_release` を有効にする。ワークフローはReleaseのZIPを元Runの成功したverifyステップに記録されたSHA-256で照合してから展開する。元のRun・ジョブ履歴または正しいZIPを失った場合はこの自動復旧は停止する。
- **復旧後**：元の正常時の日時・ハッシュが戻る。公開URL、年別JSON、トップページの表示を確認し、障害原因を取り除いて通常更新する。次のscheduleやmainへのpushも通常更新を実行するので、再発が予想される場合は原因の修正までワークフローを一時停止する。

現行の `data-license.json` と内容が異なるバックアップや、このファイルを欠く旧版は、復旧時の配信物検証で停止する。この場合は現行の利用条件に対応した正常版を選ぶ。該当版がなければ、保管した公式CSVから現行の出典・加工・利用条件表示を含む配信物を再構築し、全件突合とレビューを経て公開する。

有効なバックアップがない場合は、配信中のファイル一式の保存、公式CSVからの再生成と全件照合、PRでの修正レビューを行い、正常な内容を確認してから公開を再開する。

## アクションと公開範囲

PR・開発ブランチのワークフローは読み取り権限で検証する。本番ではbuildがcheckout、Pagesの基本URL解決、必要時の過去Run読み取りを行い、deployに `pages: write` と `id-token: write` を付与する。Pagesにアップロードする対象は検証済みの `public/` だけである。

実装時に各公式Actionのメタデータ・リリースを確認し、ワークフローの `uses` を完全なコミットSHAに固定した。更新時は対象リリースの入力・出力（特にArtifactの取得とハッシュ）、ランナー要件、リリースノートを確認し、PRのチェックを通す。

| 用途 | 公式Action |
|---|---|
| チェックアウト・Python | [checkout](https://github.com/actions/checkout)、[setup-python](https://github.com/actions/setup-python) |
| Pages URL取得・公開 | [configure-pages](https://github.com/actions/configure-pages)、[upload-pages-artifact](https://github.com/actions/upload-pages-artifact)、[deploy-pages](https://github.com/actions/deploy-pages) |
| バックアップ | [upload-artifact](https://github.com/actions/upload-artifact)、[download-artifact](https://github.com/actions/download-artifact) |

[README](../README.md) · [API仕様](API.md) · [実施済みテスト](TEST_RESULTS.md)
