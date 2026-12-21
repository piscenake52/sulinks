# SARD UNDERLINKS 資料 01: 概要・ファイル構成・決まったこと・作業の進め方

作業ルールは、プロジェクトの「指示」に従う。

## 1. 概要

- **サイト**: SARD UNDERLINKS（https://sard-under-links.blogspot.com/）。公開予定は2027年1月1日。
- **目的**: ネット上に散らばっている SARD UNDERGROUND の情報（SNS・Web・動画・リリース・ライブ・メディア出演など）を1か所にまとめ、日付・曲名・歌詞のキーワードなどで検索できるようにする。
- **リポジトリ**: https://github.com/piscenake52/sulinks（データの JSON、自動処理、公開用の仕組みを置く）。
- **メンバーのコード**: YUA（神野友亜 / しんの ゆうあ）、IZM（杉岡泉美 / すぎおか いずみ）、HRM（坂本ひろ美 / さかもと ひろみ）、MIU（赤坂美羽 / あかさか みゆう）、OFFICIAL（公式。`members` に入れると、カードに OFFICIAL のチップが出る）。
- **画面は2つ**: LINKS（ログの一覧と検索）と LIVES（ライブとセットリスト）。ヘッダーのスイッチ、余白の長押しで切り替える。
- **公開の形**: 閲覧ページ本体は GitHub Pages から配信し、Blogger には、読み込み用の `loader.txt` だけを貼る（資料 04）。helper（登録画面）も、GitHub Pages で公開している。

## 2. ファイル構成

```
sulinks/
  index.html              閲覧ページ本体（1ファイルで編集する。viewer.js は自動生成）
  adminhelper.html        helper（データ入力画面。タブ名は SU helper）。Pages のルートで公開
  version.json            各データのハッシュ（自動更新。logs・songs・setlist・videos・albums）
  viewer_release.txt      本番の版のコミット ID（Release viewer が記録）
  .github/workflows/      process-queue / version / pages / release_viewer / tests
  .github/ISSUE_TEMPLATE/ add_queue.yml（「ISSUEで送信」用）/ config.yml
  scripts/build_viewer.py index.html を viewer.js と loader.txt に分ける
  tests/                  test_smoke.py / test_helper.py
  data/<種類>/<種類>.json メインのデータ（logs / songs / setlist / videos / albums）
  data/<種類>/queue/      処理待ち（processed/ 処理済み、failed/ 失敗）
  data/results/           1件ごとの処理結果（新しい200件）。helper が読む
```

- Pages のアドレス: helper は `/`、閲覧ページのテスト用は `/viewer/preview/`、本番は `/viewer/`。
- `viewer.js` と `loader.txt` は、リポジトリには置かれない（Pages 上にだけ作られる）。

## 4. 決まったこと

**基本**
- データは、作り直す前提。データ間の食い違いは、無視してよい。
- **登録は、logs を起点にする**（ライブ・動画の登録で setlist・videos も同時に作る。リリースは albums を先に登録し、logs から紐づける）。
- `cat` は大分類（live / tour / event ほか）。`kind` は `cat` の中の区分で、helper に `cat` ごとの候補が出る（自由入力も可）。
- COLLECTION の対象は実物（cd・bd・dvd・musiccard・goods・book・magazine・newspaper）。`release` は対象外。
- ログの `official` は廃止。**出典 `src` も廃止**（logs・index.html・helper から削除済み）。メンバーのコード OFFICIAL は残す。
- 歌詞は本文を持たず、曲ごとのキーワードと `lyric`（一部）で検索する。歌ネットの曲番号は `lyricsid`。
- 曲・動画・作品の `id` は、5桁の連番（`s00001` / `v00001` / `a00001`）。
- 初回のちらつき対策として、LINKS の最初の描画は、logs・setlist・songs がそろうまで待つ（2秒で時間切れ）。表示前に Blogger のタイトルが見えないよう、`<head>` の最初のスクリプトで画面を隠す。
- リンク切れの自動チェックと、カレンダーへの追加は、取りやめた。曲×ライブの一覧表、セットリストの比較・画像、ランキングは、あとで再検討する。
- main は、Rulesets で保護している（「Restrict deletions」と「Block force pushes」だけ）。「Pull request 必須」などは付けない（Actions と helper の書き込みが止まる）。
- JSON は、すべて1件1行。process-queue.yml も、登録で書式を変えない書き出し方にする。

**UI（詳細は資料03）**
- 進捗のカードは、PLAN・COLLECTION・HEARD・ATTENDED の4タブを1枚にまとめる（LINKS と LIVES 共通）。設定は4つ個別に SHOW / HIDE。
- 見出しを押すたびに、「日付を小さく開く → カードを全部開く → 見出しだけ → 最初」の順に切り替わる。LIVES のタイトル枠・年月の小見出しも、枠ごとに同じ順。
- Next は、Next と「その次のSARD UNDERGROUND」を合わせて最大3日。その先は「つづきのSARD UNDERGROUND」から AFTER へ。
- カードのカテゴリの枠とカレンダーのマークは、種別ごとの固定色。月ごとの色の切り替えはやめ、毎月11月の色に固定（`MONTH_FIXED = 10`）。
- 中止・延期のライブは、破線の枠と控えめな文字色。ATTEND ボタンなし。
- 設定の BACKUP（書き出し・読み込み）を追加。初期化の機能は作らない。
- **編集機能**: 閲覧画面の LINKS のログのカードを1秒長押しすると、helper の編集画面が開く（LIVES のカードは対象外）。設定の EDIT が SHOW の端末だけで動作する。EDIT の行は、既定で非表示で、設定の見出しを7回続けて押したときだけ現れる。保護の本体は helper の token。 編集画面から、ログの削除もできる（確認のダイアログつき）。

**データ（詳細は資料02）**
- albums（作品・形態・曲順）を新設。RELEASE カードの収録曲は albums から出す。
- songs に作詞・作曲・編曲（lyricist・composer・arranger）を持つ。videos は動画ごとに `lyric` を持つ。
- 後片付け（完了）: logs の `release`、songs の `release`・`date` は廃止（削除済み）。songs の発売日は、albums から求める（収録作品の最も早い発売日。index.html が計算する）。

**作業の標準ルール（どのセッションでも守る）**
- ファイルを修正するときは、先に GitHub から最新版を取得してから直す。取得できないときは、最新版のアップロードを依頼し、古い版を直さない（会話に入っている資料のファイルは、古いことがある）。
- 完了後は、必ず、アップロード先のリンクを表示する。あわせて、Release viewer の要否と、Blogger の貼り直しの要否も示す。
- 確認できなかった情報は、推測で埋めずに暫定と明記し、不明点として報告する。
- `index.html` を変更したときは、静的検査（eslint の `no-undef`）をかけて、未定義の変数がないことを確認する。

## 5. 実機・実ブラウザでの確認が必要なこと

作業環境には、ブラウザがない。構文チェックと、データの検証までで、実機での確認は終わっていない（実機確認の記録がないものは未確認）。

- トラックパッドの二本指の横なぞり、余白の長押し（0.7秒）の使い心地・輪の表示・振動。
- 進捗のカード（4タブ）の見た目と動き。細い画面（幅320px前後）で窮屈でないか。
- BEFORE・AFTER の年月の小見出し、RELEASE カードの「SONGS ○」（albums 由来）の表示。
- BACKUP の書き出し・読み込み。

## 6. 既知の制限と不明点

- PLAN・COLLECTION・ATTENDED・HEARD の記録は、端末ごと（ブラウザの localStorage）で、端末間では共有されない。BACKUP で移せる。
- 「ISSUEで送信」は、URL の長さの限界（目安7500字）があるため、曲数の多いデータは「追加（キューへ）」を使う。
- ログの削除は、編集画面の「削除」ボタンだけで行う。ログだけを削除し、setlist・videos・albums は残る。logs 以外の削除はできない（必要なら、同じ方式で追加する）。
- 曲名の誤字は、別の曲として登録される。
- albums の曲番号は、一覧の通し番号で、実際のトラック番号は未入力。非 BD の曲順（表題曲の欠け、形態ごとの違い）は、ユーザーが直す。BD の `live` は未設定でよい。
- 作詞・作曲・編曲は、Gemini 作成のデータで、出典は未確認。yomi は推定。
- 不明: メンバーのコードに、グループ全体の `SARD` を入れるかどうか。
- 未実施のデータ補完: songs の original・lyricsid・keywords、動画の label、2026年のツアー・ライブの曲目、ツアー・ライブのログの URL。
- 要確認（ユーザーの回答待ち）: yomi の読み、Best AL の名前（logs 側を正と仮定）、新規28公演の名称・会場（暫定）、4th LIVE 2件の会場、開演が不明なライブの時刻、t23・t24 の適用範囲、メンバーの推定、Silent Night・Holiday の原曲、s00005 の発売日（Live BD の日付が入っている）。
- 保留: Gemini 案の UI 調整の追加分、`MONTH_FIXED` を戻すか（依頼があるまで実装しない）。

## 7. 作業の進め方（編集と検証の手順）

0. **最新版の取得**: 修正の前に、GitHub（https://github.com/piscenake52/sulinks）から最新版を取得する（この環境から `git clone` できる）。取得できなければ、最新版のアップロードを依頼する。
1. **編集**: Python の文字列置換で行う。置き換える文字列が、ちょうど1か所に一致することを、確認してから置き換える。
2. **構文の確認**: JavaScript は `node --check` と eslint（`no-undef`）。YAML は読み込んで確認。Python は `py_compile`。
3. **Blogger 用の文字**: 貼る部分（`loader.txt`）と、`index.html` のスクリプトの文字列・正規表現・テンプレートは、かな・漢字以外の文字を `\uXXXX` か文字参照にする。変更のあとは、変換が必要な文字が残っていないか確認する。
4. **データの検証**: ID の重複と参照（live・song・album）の整合を確認し、結果を1行で報告する。
5. **ファイルの提示**: その回に変更したファイルだけを個別に出し（zip にしない）、アップロード先のリンク（リポジトリ直下は https://github.com/piscenake52/sulinks/upload/main 、データは `/upload/main/data/<種類>`）と、Release viewer のリンクを添える。この環境からは push できないので、ユーザーが GitHub に置く（Upload files）。
6. **反映後の確認**: Actions の成功（Tests・Publish pages）→ テスト用ページ → Release viewer → 必要なときだけ Blogger の貼り直し。
7. **記録**: 決まったことは、その場でメモリに記録する。資料（MD）は、「更新して」と言われたときだけ更新する。
8. **実行環境の注意**: シェルは `sh` 相当なので、`{a,b}` の展開、`$'...'`、`<(...)` は使えない場合がある（Python で処理する）。`cut -c` や `grep -o` は、日本語を途中で切るので使わない。
