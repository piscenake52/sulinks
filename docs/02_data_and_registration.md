# SARD UNDERLINKS 資料 02: データの構造と登録の流れ

## 4. データの構造（JSON 5ファイル）

**共通のきまり**: データは `data/<種類>/<種類>.json` に、配列で保存する。**1件1行**。値が空の項目は出力しない。日付は `YYYYMMDD`、時刻は `HHMM`。要素名は、短い英単語にそろえてある。文字コードは UTF-8（BOM なし）、改行は LF。

### logs.json（LINKS の元データ。1行が1件の投稿・出来事）

- `id` … `L` で始まる英数字（登録画面が付ける）。更新・削除のときの目印。
- `date` … 日付（必須）。`time` … 時刻（任意）。ライブ系では、開演の時刻を入れる。
- `cat` … 種類（小文字）。登録画面で選べるのは、`live` `tour` `event` `release` `tv` `radio` `fanclub` `sns` `youtube` `web` `ticket` `anniversary` `birthday` `cd` `bd` `dvd` `digital` `musiccard` `goods` `book` `magazine` `newspaper` `fanmeeting` `stage` `debut` `formation` `campaign`（画面の絞り込みの定義と、そろえてある）。
- `title` … タイトル（必須。任意の位置に改行文字を入れられる）。`url` … 元の投稿・公式ページ・動画の URL（X は `a` `s` `t`、YouTube は `si` `feature` などの不要なパラメータを付けない。`⋯` は `…` に統一）。
- `members` … メンバーのコードの配列（`YUA` `IZM` `HRM` `MIU` `OFFICIAL`）。
- `tags` … 検索に使う任意のタグの配列。
- `live` … つながる setlist の `id`（12桁）。`cat` が live・tour・event のログの登録で、自動で入る。
- `album` … RELEASE 系のログがつながる albums の `id`。`ed` … 形態の `id`（品番または URL の名前）。形態ごとに1件のログを持つ。
- 任意で、`yomi`（読み）、`relations`、`display_pc` も、そのまま通る。
- 廃止: `official`、`src`（出典。削除済み。コード内の `i.src` は URL の種類で、別物）。
- **LINKS の日付とタイトルは、logs だけで表示できる**作りにしている。

**`cat` と絞り込みチップの対応**: LIVE=live / TOUR=tour / RELEASE=release・cd・bd・dvd・digital・musiccard・goods・book・magazine・newspaper / EVENT=event・ticket・anniversary・birthday ほか / TV=tv / RADIO=radio / FUNCTION=fanclub / SNS=sns・youtube / WEB=web。

### setlist.json（LIVES の元データ。1行が1回のライブ）

- `id` … 日付＋開演時刻の12桁（例 `202609271800`）。
- `title` / `venue`（会場）/ `area`（エリア。カードには出さず、検索用）。
- `cat` … 大分類（`live` `tour` `event`）。ログの `cat` から、自動で入る。
- `kind` … `cat` の中の区分。候補は、live=`fes` / `oneman`、event=`releaseevent` / `talk` / `fanmeeting` / `stage`、tour=なし。帯の表記が変わるのは、`releaseevent` と `fes` だけ。
- `tour` … ツアー名、またはシリーズ名。`cat` が tour のときは必須。
- `open` … 開場の時刻（`HHMM`）。`members` … 出演メンバー。
- `songs` … 曲目の配列。各曲は、`no`（順番）、`song`（songs の `id`）、`type`（`encore` など）、`note`、曲ごとの `members`。songs に無い曲名は、`title` で渡すと、登録時に `id` に置き換わる。

**setlist の曲目の登録ルール**

- 曲名は songs を正とする（表記ゆれ・綴りの誤りは、songs の曲名に合わせる）。songs に無い曲は、songs に登録する。
- 同じツアーは、特に記載がなければ同じセットリスト。ツアー内で違うときは、公演ごとに別のセットリストとして登録する。
- アンコールは `type: encore`。アコースティックは `note: Acoustic`（略号 A）。テレビ尺などの注記は `note`。同じ曲が、本編とアンコールの両方に入ることがある。
- `t23`・`t24`（tribute 2023・2024）は、その tribute 版の曲の `date` 以降のライブでだけ、tribute 版の曲 `id` を使う。
- 開場・開演が不明なライブは、開場を空にし、開演を `0000` とする（`id` は日付＋`0000`）。同じ日に2公演あって `id` が重なるときは、2つ目を `0001` とする。
- 時刻が不明なライブの `members` は、時期から推定する（〜2021/5/27 は4人、〜2024/9/30 は3人、以降は YUA のみ）。公演名・会場が略称しか分からないときは、暫定として登録し、確認する。
- 曲目がないライブもある（例: 2026年のツアー・ライブ、リリースイベント、中止のライブ）。件数は `setlist.json` から数える。

### songs.json（曲）

- `id`（`s00001` の連番。自動）/ `title` / `yomi`（ひらがなの読み。推定）/ `url`（YouTube）/ `lyric`（歌詞の一部。本文は持たない）。
- `lyricist`（作詞）/ `composer`（作曲）/ `arranger`（編曲）… 複数人は「 / 」区切り。106曲に入っている（Gemini 作成のデータで、出典は未確認）。
- `original` … カバー曲の原曲（`name` `title` `year` `work`）。洋楽などは `name` だけ。
- `keywords`（歌詞のキーワード）、`lyricsid`（歌ネットの曲番号。番号だけ）は、現在は未入力。
- `release` と `date` は廃止。曲の発売日は、index.html が albums から求める（収録作品の最も早い発売日）。
- tribute の版は、別の曲として持つ（例 `揺れる想い [tribute 2023]`）。

### videos.json（動画）

- `id`（`v00001` の連番。自動）/ `title` / `url` / `label`（`MV` など。任意）/ `song`（紐づく曲の songs の `id`。曲名で入れても、自動で `id` に置き換わる）/ `lyric`（その動画の歌詞の一部。おすすめの診断で、曲の `lyric` より優先して使う）。
- 曲ではない映像（Digest・SPOT・生配信など）は、`song` なしで持つ。「X First / Second Studio Live」は、曲 X の videos（label つき）。

### albums.json（作品）

- `id`（`a00001` の連番。自動）/ `name`（作品名）/ `type`（`album` `single` `digital` `bd` `dvd`）/ `date`（発売日）。
- `tracks` … 曲の並び。各要素は `{song: 曲ID}`。BD・DVD は `no`・`song`・`type`（`encore` `extra`）・`note`・`disc` を持つ。形態で曲が違うときだけ、その形態に `tracks` を持つ。曲の詳細は songs に残す。
- `editions` … 形態の配列。`id`（品番または URL の名前）/ `code`（品番）/ `name` / `price`（税込）/ `price_ex`（本体）/ `url` / `note`。
- BD・DVD は、`discs` と、任意の `live`（setlist の `id`）を持つ。

### version.json

- `{"commit": "<40桁>", "files": {"logs": "<ハッシュ>", "songs": ..., "setlist": ..., "videos": ..., "albums": ...}}`。

## 5. 登録の流れ

登録の入口は2つあり、どちらも同じキューに入る。

1. **追加（キューへ）**: adminhelper.html（GitHub Pages の helper）が、キューのファイル `data/<種類>/queue/<時刻>-<乱数>.json`（中身は `{"item": {...}}`）を、GitHub の API で直接書き込む。GitHub のトークン（Fine-grained。対象は `sulinks` だけ、Contents を Read and write）が必要。トークンは SETTINGS タブに入れる（パスフレーズを入れると、暗号化して保存。開くたびに unlock。パスフレーズなしの平文保存は確認が出る）。失敗したときは自動で再試行する。送信後、処理の結果（完了 / 失敗と理由）が RESULTS に表示される。
2. **ISSUEで送信**: トークンが不要。GitHub の Issue フォーム（`add_queue.yml`。kind は logs / songs / setlist / videos / albums）を、`kind` と `item`（JSON）が入った状態で開く。URL の長さの限界（目安7500字）を超えるときは、使えない。

**process-queue.yml の処理**（push・Issue の作成/編集・手動で動く。1つずつ順に処理する）

1. Issue のときは、本文から `kind` と `item` を取り出して、キューのファイルにする。**処理するのは、リポジトリの持ち主・メンバー・共同作業者が作った、タイトルが `[QUEUE]` の Issue だけ。**
2. キューのファイルを、種類ごとに、メインの JSON に取り込む。**albums を先に処理する**（同じ回の logs が作品を参照できるように）。同じ `id`（songs は同じ曲名、videos は同じ URL、albums は同じ ID か同じ作品名）は上書き、無ければ追加。形式が不正なものは `failed/` に移す。必須項目は、logs=date・cat・title、songs=title、setlist=id・title、videos=title・url、albums=name・type・date。 **削除**: item が `{"id": "<ログのID>", "_delete": true}` のとき、`logs.json` から該当 ID を削除する。対象は logs だけ。logs 以外、ID なし、ID が見つからない場合は、`failed/` に移して結果にエラーを出す。
3. **logs 起点の一括登録**: ログに `_live`（会場・開場・曲目など）、`_video`（label・曲）が付いていると、setlist・videos も一緒に登録する。setlist の `id` は日付＋時刻（`time` が必要）。setlist の `cat` は、ログの `cat` に合わせる。旧 `_release` は使わない。
4. **RELEASE 系のログ**は、`album`（作品名か ID）と `ed`（形態の ID・品番・名前）で、albums の ID に直す。作品や形態が見つからないとき、形態が複数あるのに `ed` がないときは、登録せずエラーにする。
5. setlist と videos と albums の曲名は、songs の `id` に置き換える。songs に無い曲名は、曲名だけの songs を自動で作る（結果の `notes` に出る）。
6. データのコミットのあと、`version.json` を更新する。
7. 処理した1件ごとに、`data/results/<キューのファイル名>.json`（`status` が `done` か `error`、`errors`、`notes`）を書く（新しい200件だけ残す）。helper が、これを読んで表示する。
8. Issue のときは、成功したら「登録しました」とコメントして閉じる。失敗したら、閉じずに、確認を促すコメントを付ける。

**adminhelper.html**（タブ: LOGS / SONGS / SETLIST / VIDEOS / ALBUMS / SETTINGS）

- 入力補助: メンバーは自由入力とチェックボックス、日付と時間はピッカーと自動整形。logs と setlist の TITLE は複数行（Enter で改行）。マスタを読み込んで、曲名・会場・ツアー・エリアの候補を出し、会場からエリアを自動で補う。LIVE ID の自動設定を表示する。kind は cat ごとの候補。URL は、送る前に整形する。
- LOGS は、`cat` を選ぶと、必要な欄だけが出る（live・tour・event は会場・エリア・kind・tour・開場・曲目、release 系は ALBUM と ED、youtube は label と曲名）。入力チェック: live 系は TIME 必須、tour は TOUR 必須、動画は URL 必須、など。
- ALBUMS タブ: ID・NAME・TYPE・DATE・LIVE・DISCS・EDITIONS（1行: 形態名 | 品番 | 値段 | 本体 | URL | 備考。形態の ID は URL の名前から自動）・TRACKS（1行: 曲名 | type | note | disc。形態ごとの曲順は `@形態ID` の行から）。「既存の作品を読み込む」ボタンがある。
- SONGS タブには、DATE と RELEASE の欄はない（曲の発売日は albums から求める）。
- 未実装: 重複の警告、点検（未登録の参照の一覧）。
- 編集の読み込み: URL の末尾が `#edit=logs:<ID>` のとき、`data/logs/logs.json` から読み込んで LOGS タブに展開する（ライブ系は setlist の会場・エリア・kind・tour・開場も、動画は label と曲名も）。送信は同じ ID で更新する。欄にない項目（`relations` など）は保持する。SONGS（曲目）は展開せず、空のまま送ると既存の曲目は変わらない。編集中は、上部に「編集中」の表示と「編集をやめる」ボタンを出す。 編集画面に、削除ボタン（キューへ / ISSUEで送信）を出す。押すと、タイトルを示した確認のダイアログが出て、OK で上の削除の item を送る。

**JSON の書式**: 既存のファイルの書式（1件1行）を保つ。process-queue.yml は、登録で書式を変えない書き出し方にする。
