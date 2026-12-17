# このリポジトリについて

ユーザーはコードを書かない。説明は日本語で、専門用語を避けて行う。

## 楽天ウェブサービスAPI

環境変数に認証情報が設定済み（値はコード・チャット・コミットに書かない）:

- `RAKUTEN_APP_ID` … アプリID（`applicationId` パラメータ）
- `RAKUTEN_ACCESS_KEY` … アクセスキー（`accessKey` リクエストヘッダー）

商品検索・価格比較や旅行の計画を頼まれたら、このAPIを使う。

| 用途 | エンドポイント |
|---|---|
| 楽天市場の商品検索 | `https://openapi.rakuten.co.jp/ichibams/api/IchibaItem/Search/20260701` |
| 楽天トラベルの宿検索（キーワード） | `https://openapi.rakuten.co.jp/engine/api/Travel/KeywordHotelSearch/20170426` |

- 旧ドメイン `app.rakuten.co.jp` はこのアプリIDでは使えない（`wrong_parameter` になる）。
- 商品検索ツール: `tools/rakuten_search.py`（Windows では `python` で実行）。
- `CLIENT_IP_NOT_ALLOWED` エラーは、接続元IPが楽天アプリで許可されていない。ローカルPCの場合はそのIPの追加をユーザーに案内する。
- カタカナのブランド名だと無関係な商品が混ざるので、品番で検索するほうが正確。

## Yahoo!ショッピングAPI

環境変数に認証情報が設定済み（値はコード・チャット・コミットに書かない）:

- `YAHOO_CLIENT_ID` … Client ID（`appid` パラメータ）

| 用途 | エンドポイント |
|---|---|
| Yahoo!ショッピングの商品検索 | `https://shopping.yahooapis.jp/ShoppingWebService/V3/itemSearch` |

- 商品検索ツール: `tools/yahoo_search.py`
- 楽天とYahooをまとめて安い順に比べる: `tools/price_compare.py`（価格比較を頼まれたら基本はこれを使う）

## メルカリ

一般向けの商品検索APIは公開されていない。自動取得（スクレイピング）は利用規約で禁止されているので行わない。

## 年末調整（顧問先の依頼に答えるとき）

**年分を最初に確かめる。** 令和8年分（2026年分）は基礎控除・給与所得控除・扶養の所得要件などが大きく変わったので、ほかの年分の数字と混ぜない。記憶の数字ではなく、次の資料の数字を使う。

| 用途 | 場所 |
|---|---|
| 令和8年分の要点（改正点・控除額の表・計算の流れ・Q&A） | Googleドライブ `01_税務会計/23_参考資料/令和08年度_年末調整_要点メモ.md`（ファイルID `1rxwrjEcW2h_Tr3eQpSMNEKnWcfiLbOxA`） |
| 令和8年分の計算式（ツールが使えないとき用） | 同じフォルダの `令和08年度_年末調整_計算式.md`（ファイルID `1Er4Oxe8hnL-6fRextntA6jmg9b5sDbYP`） |
| 令和8年分の年税額の計算 | `tools/nencho_r8.py`（`--example` で国税庁の設例と一致することを確認できる） |
| 元の資料（細かい点の確認） | 国税庁「令和8年分 年末調整のしかた」ほか https://www.nta.go.jp/publication/pamph/gensen/nencho2026/01.htm |

- 計算を頼まれたら手計算せず `tools/nencho_r8.py` を使い、途中の数字（給与所得控除後の金額・各控除額・課税給与所得金額）も示す。
- 顧問先・従業員の個人情報（氏名・マイナンバー・給与額など）はコミットしない。計算用のファイルは作業用フォルダに置き、終わったら消す。
- メモにないことや、判断が分かれることは、国税庁の資料（上のURL）を確認してから答え、確認した箇所を伝える。

### ICS（年末調整ソフト）への入力支援

ユーザーは日本ICSのソフトで年末調整を入力する。入力する値を渡すときは、クリックでコピーできるHTMLの表にして渡す。

年末調整の補助は、毎回この流れで進める。

1. 元帳（役員報酬・給料、法定福利費、預り金）から、毎月の支給額・社会保険料（本人負担分）・源泉税を確認する。記帳漏れや合わない点は指摘する。
2. ユーザーがドライブに上げた資料（控除証明書・納付書など）を読み、命名規則に沿った名前を提案する（名前を変えられないファイルは名前の案を伝える）。
3. `tools/nencho_r8.py` で年税額を計算し、途中の数字も示す。
4. ICSの画面のスクリーンショットを見て、その画面の並びに合わせたコピー表を作る。
5. ICSで作った源泉徴収票と計算結果を項目ごとに照合し、空欄や不足（配偶者・扶養親族など）を伝える。

**令和8年分のICSで毎回確かめること**（ICSシステムニュース Vol.126、2026年11月24日。国税庁「令和8年度税制改正（所得税の基礎控除の引上げ等関係）Q&A」Q1-3）

- **本年最後の給与等支払日**（社員登録 →「年末調整」または「税金・年調」タブ）。改正後の基礎控除などは、居住者として最後に給与を受けた日が12月1日以後の人だけに使う。
  - 12月に給与が出る人: 初期値の「12月1日以後」のままでよい。
  - 11月30日以前に死亡退職・海外転出などで年末調整を済ませた人: 「11月30日以前」に切り替え、改正前の基準で計算する。切り替えないと改正後の基準で計算し直され、済んだ税額が変わる。改正後の控除を受けるには本人（または相続人）の確定申告などが必要になる。`tools/nencho_r8.py` は改正後の基準だけなので、この人には使わない。
  - 退職者がいる顧問先では、既退職者を表示して該当者がいないか確かめ、いれば伝える。
- **配偶者・扶養親族の所得見積額**（社員登録 → 扶養情報①タブ）。バージョンアップで消えているので入れ直す。入力は12月支給の処理月に進んでから（11月中に入れると扶養区分・源泉税が変わることがある）。
- **23歳未満の扶養親族**（保険料控除入力タブ）。生命保険料控除の特例は自動でオンにならないので、保険料控除申告書を見て手でオンにする。オンにすると源泉徴収票の摘要欄に「措法41の15の5第1項適用」が自動で入るので、出力時に確かめる。
- **国税庁の年調ソフトから取り込んだデータ**: 扶養親族等が23歳未満・ほかの人の控除対象・所得見積額62万円超の条件にすべて当たると、控除額が正しく計算されない。該当者は11月12日以降に更新された国税庁ソフトで作り直して取り込み直す。

- **氏名は姓と名を別の枠にする**（ICSの契約者・受取人などの欄は姓と名が分かれているため）。例: 「山田」「太郎」。
- 金額はカンマなしの数字でコピーされるようにする。表示はカンマ付きでよい。
- 枠はICSの画面の並び（タブ名・欄名）に合わせる。ICSで選択式の欄（旧／新の区分など）は、その旨を書いておく。
- 最後に、ICSの計算結果と見比べる「答え合わせ」の数字を載せる。
- 個人情報を含むので、作業用フォルダに作ってユーザーに送る。ドライブやartifactには保存しない。年末調整が終わったら消す。

### 税理士報酬の支払調書

- 報酬の金額は**源泉税の領収証書（納付書）の「税理士等の報酬」欄の支給額・税額**から計上する。元帳の支払手数料には記帳代などが混ざっているので、そこから拾わない。
- 支払月は領収証書の支払年月日にする。支払金額は**税込**で入れる（領収証書の支給額をそのまま使う。源泉税が税抜額で計算されていても、支払金額は税込にする）。

## Googleドライブの資料（必要なときに読む）

ユーザーの情報は Googleドライブの `00_マイハブ` にまとまっている。Google Drive コネクタで読む
（`.md` は `get_file_metadata` の `snippetVerbosity: MAX_ALLOWED` で本文が取れる）。
毎回全部読むのではなく、**話題に関係するものだけ**読む。ファイルIDで見つからなければ、ファイル名で `search_files` する。

| 読むとき | ファイル（場所） | ファイルID |
|---|---|---|
| ユーザーの前提・答え方の方針を確認したいとき | `SSOT.md`（03_AI環境/51_SSOT） | `1S6IlfP0n7GfnPXCE5pCx-1tRNB79qAlx` |
| 過去にどんな相談をしたか、続きの話か確かめたいとき | `2026-10-29_Claudeチャット履歴_整理.md`（03_AI環境/54_共有コンテキスト） | `1BqYE9hdyyNcyHsRBgK009vdd_4kau63L` |
| 楽天API・ホームサーバー・パッチパネルの経緯 | `2026-10-29_ClaudeCode作業まとめ_楽天API_ホームサーバー.md`（同上） | `1fjrKOuQh3WCp-_ZW5LjOqsKI-5OdK6jH` |
| 税務・住宅・車・投資・開発の進行中案件 | `context_summary.md`（同上） | `1HXSLqxxKMueUHlft9zXQmWbbfTY6Hgvm` |
| ドライブにファイルを保存・整理するとき（フォルダ構成と命名規則） | `00_INDEX.md`（00_マイハブ直下） | `1-MGz87SK3Wpe5rBLJ-9de0Cv25M3Xuj8` |
| マイハブでの作業ルール（削除はごみ箱へ、触ってはいけないもの） | `CLAUDE.md`（00_マイハブ直下） | `115eMIDYKJlZBeyPGIT1CBOCM93KmNcP3` |
| サーバー機（Open WebUI・ComfyUI・Ollama）の起動や接続 | `サーバー機_やることリスト.md`（03_AI環境/51_SSOT） | `1qllNFuSQIgoGhko2CUHXA_D51WGmsL17` |
| ごみの出し方（今日は何ごみ？・〇〇は何ごみ？・粗大ごみ・家電）。四国中央市川之江町（ユーザーはB地区）の収集曜日・分け方・連絡先 | `四国中央市_川之江町_ごみの出し方メモ.md`（11_旅行生活/38_地域家族） | `1cSfMCRkPMFi34HCGya7FY-sJryKlNQNi` |

- マイハブのトップは11分類（01_税務会計／02_自作アプリ／03_AI環境／04_マンガ制作／05_買い物ガジェット／06_車／07_新築住宅／08_木工DIY／09_ホームサーバー／10_情報整理／11_旅行生活）。
- 分野別の詳しい資料は `03_AI環境/54_共有コンテキスト/knowledge/` にある（新築住宅・車両・投資資産・税務会計・開発プロジェクト）。
- `01_税務会計/10_顧問先/` は顧問先の税務・財務データ。必要なときだけ読み、外部サービスに送らない。
- ドライブに新しく保存するときは、`03_AI環境/54_共有コンテキスト`（AI向けの記録）か各分類のフォルダ、迷ったら `00_受信箱（未整理）` に置く。既存ファイルを書き換える前はユーザーに確認する。

## PDFを作ったとき（ユーザーに渡す方法）

claude.ai のファイルのリンク（`claude.ai/api/.../files/.../contents`）は、ログインしたブラウザでしか開けず、PDFアプリなどで開くと「壊れている」と表示される。そのため、ユーザーに渡すPDFは**毎回 Googleドライブに保存して、ドライブのリンクを渡す**。

1. PDFは作業用フォルダ（スクラッチパッド）に作る。日本語は文字の形（フォント）を埋め込む（例: reportlab の `TTFont` に、クラウドでは `/usr/share/fonts/truetype/wqy/wqy-zenhei.ttc`、Windows では `C:\Windows\Fonts\msgothic.ttc` を登録）。
2. 渡す前に `pypdf` でページ数と文字を読み出し、壊れていないこと・文字化けしていないことを確かめる。
3. Google Drive コネクタの `create_file` で保存する。`contentMimeType: application/pdf`、`disableConversionToGoogleType: true`、`base64Content` は `sha256:<ハッシュ>:<絶対パス>` の形でファイルを指定する（中身を手で base64 にしない）。保存後、返ってきた `fileSize` が元のファイルの大きさと一致するか確かめる。
4. 保存先は内容に合う分類フォルダ（上の11分類と `00_INDEX.md` の命名規則に従う）、迷ったら `00_受信箱（未整理）`（フォルダID `18Euc2TdLuLwUsIPufvILL_NiAX33Ggr_`）。
5. 返ってきた `viewUrl`（`https://drive.google.com/file/d/.../view`）をユーザーに渡す。クリックするとドライブでそのまま開ける。
6. 顧問先の個人情報を含むPDFも、保存先はユーザー本人のドライブだけにする（共有設定は変えない）。作業用フォルダのPDFは渡したあと消す。

## 開発メモ（Claude 向け）

テストは pytest ではなく、ファイルを直接実行するだけ（失敗すると assert で止まる）。Windows では `python3` を `python` に読み替える。
PR を出すと GitHub Actions（`.github/workflows/test.yml`）が下の3つを自動で動かす。テストを増やしたらそこにも足す。
**PR を作る前に `code-review` スキルで変更を確認し、見つかった問題を直してから出す**（ユーザーはコードを読まずに取り込むため）。

```bash
pip install openpyxl numpy scipy pillow
python3 skills/bank-journal/tests/test_sample.py   # 通帳仕訳: 架空の元帳・通帳＋模擬JEVサーバーで全体を通す
python3 manga/tests/test_panels.py                 # マンガ: コマ切り出し→はめ込み
python3 tools/nencho_r8.py --example               # 年末調整: 国税庁の設例2つと一致するか
```

### 構成（複数ファイルにまたがる点）

- **skills/bank-journal** … Claude.ai 用スキル。`SKILL.md` が手順書で、Claude が元帳・通帳を標準形式の `ledger.csv`／`passbook.csv` にしてから `build_rules.py`（元帳→ルール表）→ `journalize.py`（仕訳＋Excel出力、`jev_client.py` で JEV 判定）を動かす。`common.py` は共通処理。**スキルの中身を変えたら `python3 skills/bank-journal/package.py` で `release/bank-journal.zip` を作り直してコミットする**（ユーザーは zip をアップロードして使う）。zip に入るファイルは `package.py` の `FILES` で決まるので、スクリプトを増やしたらそこにも足す。`jev_config.json`（APIキー）は .gitignore 済み。
- **manga** … Windows 用。`setup.bat` → `install.ps1` が ComfyUI 本体・追加ノード・モデルを入れ、`workflows/*.json` を ComfyUI にコピーし、デスクトップに `.bat` のショートカットを作る。`split_panels.py` がネーム画像を切り出して `<名前>_コマ/` に `コマ情報.json`（位置）と `マスク/` を書き、`assemble_page.py` がそれを読んで `採用/` の画像をはめ込む。共通の定数・読み書きは `koma_common.py`。
  - `workflows/*.json`・`コマ表.xlsx`・`sample/p1.png` は**生成物**。直接編集せず `make_workflow.py`／`make_sheet.py`／`tests/make_sample.py` を直して作り直す（`manga/README.md` の「開発者向け」）。
- **mods** … Claude Code のプラグイン（TypeScript の hooks）。各 mod は `.claude-plugin/plugin.json`＋`hooks/hooks.json`（`register.ts` を読み込む）。ルートの `.claude-plugin/marketplace.json` に登録されたものが `/plugin install <名前> --marketplace shun0624/si` で入る。mod を足したら marketplace.json と `mods/README.md` の表にも追加する。`nedan` は `tools/price_compare.py` を呼ぶだけ。
- **tools** … 標準ライブラリだけで動く単独スクリプト。`price_compare.py` は `rakuten_search.py`・`yahoo_search.py` を読み込んで使う。
- `sample/` の Excel はテスト用の架空データ。
