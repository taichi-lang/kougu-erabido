# 毎日の記事ルーティーン（自動実行用・リポジトリ内版）

このファイルは**自動実行のために、リポジトリ内で自己完結させた手順書**である。

⚠ **判断基準の本体は Obsidian vault の `20_Projects/工具えらび堂 事業方針.md` にある。**
実行環境から vault が見えない場合があるため、実行に必要な部分だけをここに写している。
**方針が変わったら、vault を直したうえでこのファイルも直す。**

> **2026-09-29 追記。** クラウドの定期実行（routines）は**停止した**。
> メーカー公式サイトへの egress が 403 で拒否され、GitHub への push 権限も無く、成果物が届かなかったため。
> **いまはこのPC上のアプリ内スケジューラ `b5-kougu-routine`（毎日02:15）が本番。**
> ローカル実行なので、公式サイト・push・vault すべてに届く。

## やること（1日分）

**方針: 新規記事は毎日3本＋過去記事1本の改修**（2026-09-29 決定。旧方針「1日0〜1本」から戻した）。
この方針は3か所に書かれている。**変えるときは3か所すべてを直す。**

| 場所 | 役割 |
| --- | --- |
| vault `20_Projects/工具えらび堂 事業方針.md` | 判断基準の本体 |
| `~/.claude/scheduled-tasks/b5-kougu-routine/SKILL.md` | 毎日走るルーティーン |
| このファイル | 実行手順（リポジトリ内で自己完結させた版） |

0. **`notes/next-articles.md` を読む。** 前夜01:12の企画部隊（`kougu-article-planner`）が、
   **その日書く3本の案を、比較表候補の型番と公式ページURLまで確定して置いてある。**
   - **ここに案があるなら、テーマ選びをやり直さない。** 公式URLを開いて仕様を確認し、書き始める
   - 案が0本、または案の公式値が実際には取れなかった場合は、自分でテーマを選ぶ
1. **新規記事を3本書く**
2. **過去記事を1本改修する**（下の改修キューの上から1本）
3. `python audit.py --gate` を通す（**終了コード0でないものは公開しない**）
4. `python build.py`
5. `notes/rewrite-log.md` に、改修した記事の行を1行足す
6. コミットする（Conventional Commits）

7. **出荷する（2026-10-01 オーナー様指示で自動化）**: `git push origin main` → 本番で新規URL 200・sitemap の URL 数一致・キーファイル 200 を確認 → `python indexnow_submit.py`

> 旧記述「デプロイと IndexNow 送信は太一の作業。自動実行ではコミットまでで止める」は、push 権限の無かったクラウド版の名残だった。
> 09-29〜09-30 に記事が未公開のまま ahead 8 まで溜まったため、2026-10-01 に**ローカル実行のルーティーンが出荷まで行う**形へ戻した。
> gate・linkcheck が通らない日は push しない。push が拒否されたら迂回せず記録する。

## ディスプレイ広告（2026-09-29 実装済み）

`ads.json` の `adsense.client` が空のあいだは**枠もスクリプトも一切出さない**。
**AdSenseの審査が通ったら、`client` に `ca-pub-...` と `slots.article_bottom` に広告ユニットIDを入れるだけ**で全記事に出る。

- 記事内の順序は **見積導線 → 比較表 → 末尾検索リンク → 広告**。単価の大きい順を崩さない
- CLS対策で `min-height` を先に確保している（既定280px、`adsense.heights` で変更可）
- **PR記事（META に `pr: true`）では描画しない。** メーカー課金ページに競合の広告を出さないため
- **クリック誘導の文言・矢印を足さない**（AdSenseポリシー）。ラベルは「広告」だけ

## 「1本」の定義（満たさないものは1本と数えない）

| # | 条件 |
| --- | --- |
| 1 | **比較表（META の `products` 3件以上）が本文中にある。** `{{PRODUCT_TABLE}}` を本文の該当箇所に置く（記事末尾ではない） |
| 2 | **商品の仕様はメーカー公式の公表値のみ。** 小売店の記載を仕様として書かない。**公式で取れない項目は書かない**（「公式表記を確認できていないため記載しない」と明記する） |
| 3 | 価格は実売の調査値。`price_note` に調査時点を書く |
| 4 | **本文中の内部リンクを4本以上**（存在する slug に限る。`python linkcheck.py` で0件を確認） |
| 5 | 体験を装う表現を書かない（「使ってみた」等）。`shop_keyword` は記事のテーマまで絞る |

**販売店リンクは書かなくてよい。** `links` が空なら「メーカー名 型番」での楽天/Amazon検索リンクが自動生成される。

## 書く先（カテゴリ）

**新規は「比較・選定」「用途別選定」から書く。**

- **規格辞典は増やさない。** 67本で足りている。数値を答えるだけの記事は AI 検索で流入が削られる層
- ただし**記事を書く手そのものは止めない。** 書く先を購買に近い側へ移すという意味

## 改修キュー（上から順に。比較表を入れる）

Search Console が未確認で表示回数が見えないため、**購買意図の高いカテゴリ順**で進める。

| 順 | カテゴリ | 残り | 記事 |
| --- | --- | --- | --- |
| 1 | 比較・選定 | 0本 | — |
| 2 | 用途別選定 | 0本 | —（2026-10-06 完了） |
| 3 | 基礎知識 | 0本 | —（2026-10-14 完了） |
| 4 | 規格辞典 | 17本 | **次はここ（残るのはこのカテゴリだけ）。** 内部リンク整備から（2026-10-15 1本目: senjouki-encho-hose／10-16 2本目: cordreel-teikaku-gendo／10-17 3本目: bojin-mask-ds2-rs2／10-18 4本目: tap-shitaana-jis-b1004／10-19 5本目: rokkaku-nut-style-takasa／10-20 6本目: nogisu-seido-jis／10-21 7本目: dendou-kougu-bousui／10-22 8本目: grinder-toishi-size／10-23 9本目: encho-code-futosa/10-24 10本目: socket-taihen-size／10-26 11本目: bolt-shimetsuke-torque-kikaku／10-27 12本目: spanner-nimenhaba-kousa／10-28 13本目: shujinki-hose-kei／10-29 14本目: juudenki-taiou-battery／10-30 15本目: tacker-staple-size／10-31 16本目: chipsaw-naikei／11-01 17本目: zagane-kikaku-jis-b1256／11-02 18本目: hex-key-size-awanai／11-03 19本目: carbon-brush-shitei／11-04 20本目: shujinki-kamipack／11-05 21本目: sander-paper-size／11-06 22本目: tomewa-yobi-jis-b2804／11-07 23本目: jigsaw-blade-shank／11-08 24本目: impact-socket-vs-hand／11-09 25本目: recipro-blade-erabikata／11-12 26本目: chainsaw-guidebar-chain／11-13 27本目: torque-wrench-seido／11-14 28本目: warepin-yobikei-jis-b1351／11-15 29本目: neji-shime-nouryoku／11-16 30本目: marunoko-dust-nozzle／11-17 31本目: kanyou-neji-r-rc-rp-g／11-18 32本目: anzengutsu-shurui-kigou／11-19 33本目: anchor-shitaana-kei／11-22 34本目: air-coupler-kata／11-23 35本目: pin-nail-size／11-25 36本目: senjouki-nozzle-hose／11-26 37本目: bolt-ana-zaguri-jis-b1001／11-27 38本目: tomeneji-saki-jis-b1177／11-28 39本目: laser-sumidashi-class(被リンク18)／11-29 40本目: socket-henkan-adapter(被リンク17)／11-30 41本目: holesaw-shank(被リンク17)／12-02 42本目: atsuchaku-tanshi-yobi-jis-c2805(被リンク17)／12-03 43本目: convex-jis-1kyu-2kyu(被リンク19、12-03 数え直し)／12-04 44本目: sumidashi-sankyaku-neji(18)／12-06 45本目: oring-p-g-jis-b2401(16)／12-07 46本目: coursethread-shitaana(16)／12-08 47本目: air-hose-taiatsu(16)／12-09 48本目: trimmer-bit-jikukei(15、12-09 数え直し)／12-10 49本目: key-keyway-jis-b1301(15)／12-11 50本目: heikou-pin-kousa-m6-h8(15)／12-12 51本目: suijunki-kando-toukyu(14)／12-13 52本目: bearing-yobibangou-jis-b1513(14)／12-14 53本目: bane-zagane-jis-b1251(14)。14本組は消化。12-15 54本目: yousetsuki-100v-shiyouritsu(被リンク16、12-15 数え直し。次点 blower-nozzle-tekigou 15)。12-16 55本目: blower-nozzle-tekigou(15)。12-17 56本目: taper-pin-jis-b1352-b1358(13、12-17 数え直し。次点 kenmazai-ryudo-p-f-sharp・karibarai-nylon-cutter 13)。12-18 57本目: kenmazai-ryudo-p-f-sharp(13)。12-19 58本目: karibarai-nylon-cutter(13)。12-20 59本目: drill-chuck-jt-mt-jis-b4634(被リンク12、12-20 数え直し。次点 sara-neji-atama-b1013 12)。次は被リンク数を数え直して決める)。次は被リンク数を数え直して決める。次の被リンク17本組: 11-29 時点の同数組は消化済み。次回数え直す(linkcheck.py は固定3ページの inbound しか出さない)。次は被リンク数を数え直して決める。次の候補: 被リンク数の多い規格辞典から順に（11-13 に数え直した。18本組は 11-19 の anchor-shitaana-kei まで。次回に被リンク数を数え直して決める） |

**改修は1記事につき1箇所だけ変える。** 目標 → 仮説 → 1箇所だけ変更 → 記録。

**Search Console が開いたら、この順番は表示回数の上位順に置き換える。**

## 編集方針（崩してはいけないもの）

- **実機レビューを装わない。** すべてメーカー公式の公表値・規格という一次情報で書く
- **アフィリエイトリンクは `rel="sponsored nofollow"`、枠に「PR」ラベル。** 外さない
- **`ads.json` の url が空なら枠自体を描画しない。** この設計を崩す変更をしない
- **法令・規格の記述は、確認できた条文だけ書く。** 断定しない

## 既知の問題（実行時に踏まえること）

- **索引に出ていない記事が45本ある**（`notes/index-gap.md`、2026-09-26 実測の下限値）。
  記事側に直せる共通の欠陥は見つかっていない。**書いても即座に索引に出るとは限らない**
- **本数を目標にしない。** 3本書けなかった日は、本数ではなく**公式値が取れなかった品目**を記録する
