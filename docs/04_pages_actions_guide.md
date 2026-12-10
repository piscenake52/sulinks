# SARD UNDERLINKS 資料 04: 公開と自動処理の仕組み（GitHub Pages / Actions）

2026年12月10日更新（12/9 の main `8594c46` で確認。旧「指示書」を、sulinks 用に圧縮したもの）。コードは、リポジトリが正（`scripts/` `.github/workflows/` `tests/`）。作業の前に、最新版を取得する。

## 1. 役割と流れ

| 役割 | 担当 |
|---|---|
| 公開アドレス・検索用の情報 | Blogger（アドレスは変えない。`loader.txt` を貼る） |
| 閲覧ページ本体（`viewer.js`） | GitHub Pages `/viewer/`（本番）、`/viewer/preview/`（テスト用） |
| helper（入力画面） | GitHub Pages `/`（検索に出さない） |
| データ（JSON: logs・songs・setlist・videos・albums） | リポジトリの `data/` |
| テスト・公開・データ反映 | GitHub Actions |

- 閲覧ページ: `index.html` を置く → テスト → テスト用に自動反映 → 確認 → `Release viewer` を実行 → 本番。
- helper: `adminhelper.html` を置く → テスト → 自動公開。
- データ: helper で入力 → `queue/` に書き込み → Actions が反映（結果を `data/results/` に書く）→ 閲覧ページが `version.json` で更新を知って読む。

## 2. 閲覧ページの公開の仕様

- `scripts/build_viewer.py` が、`index.html` を `viewer.js`（style・本文・スクリプト）と `loader.txt`（`<style>` 以外の `<head>` と読み込み）に分ける。`viewer.js` は直接編集しない。
- 条件（違反すると公開が失敗する）: `<head>` と `<body>` の形を保つ / `<body>` に属性を付けない / 本文に外部スクリプト（src）を置かない / スクリプトを要素の内側に置かない。
- 本番は、`viewer_release.txt` が指す版。テストが失敗している間は、本番の公開も戻す操作もできない。
- **Blogger の貼り直しが必要なのは、`<head>`（style 以外）か読み込みの部分を変えたときだけ。** `Release viewer` の実行結果に警告が出る。反映まで、10分ほどかかることがある。
- `loader.txt` の作り方: `python3 scripts/build_viewer.py index.html 出力先 --url https://piscenake52.github.io/sulinks/viewer`（本番の版の `index.html` から作る）。説明文の「。」「、」は、文字参照（`&#12290;` `&#12289;`）にして渡す。
- 戻し方: `Release viewer` の `ref` に、前の版のコミット ID。Blogger は、控えた内容を貼り直す。
- 相対パス `/feeds/...` は、Blogger 上だけで動く。テスト用ページでは取得できない。
- localStorage は、閲覧するアドレス（Blogger）のまま。テスト用ページとは、保存内容が別。

## 3. データ反映の仕組み

- 入力は、直接データを書き換えず、`queue/` に1件ずつ置き、Actions（`process-queue.yml`）がまとめて反映する。同時には、1つだけ動く（`concurrency`）。
- 失敗した依頼は `failed/` に残し、理由を `data/results/` に書く（黙って捨てない）。
- Issue 経由（「ISSUEで送信」）は、持ち主・メンバー・共同作業者の、`[QUEUE]` の Issue だけ処理する。
- `GITHUB_TOKEN` のコミットは、ほかのワークフローを起動しない。
- 閲覧ページは、小さい `version.json` で更新を確認し、変わったデータだけを読み、ブラウザに保存する。

## 4. helper の仕組み

| 項目 | 状態 |
|---|---|
| 公開 | Pages（`/`）。検索に出さない。Blogger には貼らない |
| 設定画面 | repo / branch / token / パスフレーズ。「test」で書き込み権限を確認、「unlock」「clear token」 |
| token | Fine-grained（対象は `sulinks` だけ、Contents の Read and write だけ、期限つき）。`api.github.com` 以外に送らない。パスフレーズを入れて保存すると、暗号化（PBKDF2-SHA256 250000回 → AES-GCM）。開くたびに unlock |
| 送信 | Contents API で、一意な名前のファイルを PUT。通信エラー・409・429・5xx は再試行。401 / 403 / 404 / 422 は原因を表示 |
| タブ | LOGS / SONGS / SETLIST / VIDEOS / ALBUMS / SETTINGS（ブラウザのタブ名は SU helper） |
| 結果表示 | `data/results/<queue のファイル名>` を、4秒ごと・最大約3分確認し、RESULTS に表示（実機で確認済み） |
| 未実装 | 重複の警告、点検（未登録の参照の一覧） |

- 公開アドレスが変わると、localStorage（token・未送信キュー）は、引き継がれない。
- **同じユーザーの GitHub Pages は、全リポジトリが同じドメイン（`piscenake52.github.io`）になる。** ほかのページと保存領域を共有し、token を読まれうる。信頼できないスクリプトを置かない。暗号化保存を推奨する。

## 5. テストと確認

- Actions（`tests.yml`）が、公開前にテストを行う（失敗したら公開しない）。`tests/test_smoke.py`（閲覧ページが開ける・エラーがない）、`tests/test_helper.py`（helper が開ける・タブが切り替わる）。
- 機能を足したときは、その動きのテストを足す。ただし、この作業環境にはブラウザがないので、新しいテストは実行できない。失敗すると公開が止まるため、実行できる環境で確認してから足す。
- 反映処理は、`process-queue.yml` の中の Python。手元では、中身を取り出して、サンプルのキューで動かして確認できる。
- 画面の変更は、jsdom での読み込みと、ユーザーによる実機の確認で行う。確認していないことは、「未確認」と書く。

## 6. 運用上の注意

- Claude の環境からは、公開ページ（`github.io`）や Blogger の編集画面を開けない。ユーザーに確認を依頼する。
- この環境から、`git clone https://github.com/piscenake52/sulinks.git` で最新版を取得できる（12/10 に確認。push はできない）。
- Blogger は、貼り付け時に、記号を崩すことがある。貼る部分の日本語の記号は、文字参照にする。
- main の保護に「Pull request 必須」などを付けない（Actions と helper の書き込みが止まる）。
- GitHub の API・取得は、回数制限に当たることがある（Actions の結果を、この環境から確認できない場合がある）。
- 取得できないときは、ユーザーに最新版のアップロードを依頼する（会話に入っている資料のファイルは、古いことがある）。
- アップロード先: リポジトリ直下（index.html など）は https://github.com/piscenake52/sulinks/upload/main 、データは `/upload/main/data/<種類>`。置いたあとの確認は、Actions（Tests・Publish pages）→ テスト用ページ → Release viewer。

## 7. 現状（2026年12月10日）

- Pages 公開、テスト・本番の公開、Blogger の `loader.txt` への切り替え、helper の Pages 移行（結果表示・token の暗号化保存）、main の保護は、完了・確認済み。
- 12/9: index.html・adminhelper.html・albums.json・logs.json・songs.json・process-queue.yml・version.yml・add_queue.yml を GitHub に置き、Release viewer を実行した。main の本番の版は `da852549d6560b329db3f47d534d6a7ee4e2b980`（`viewer_release.txt`）。`version.json` の files に albums が入っている。`loader.txt` は変わらず、Blogger の貼り直しは不要。
- 12/10 時点の main（`8594c46`）の件数: logs 306 / songs 120 / setlist 92（曲目あり 61）/ videos 187 / albums 29作品（50形態）。
- 未確認: 12/9 以降の、本番の実機の見た目（進捗カード・RELEASE カードの SONGS・BACKUP など）、Actions の最新の実行結果の確認記録。
- 未確認: Blogger の投稿の編集画面の URL、確認に使う端末の種類（スマホ / PC）。
