# 次に書く記事(企画部隊 2026-12-10 稼働分)

**3本。** 型は3本とも 失敗・トラブル系(案1 作業用ヘッドライト/案2 イヤーマフ・耳栓/案3 耐切創手袋)。

- 案1は 12-08・12-09 からの持ち越し(`articles/` に `headlight-kurai` はまだ無い)。12-09 の本番は `ph-kei-awanai` の1本だった(`dfc9af4`)
- 公式ページは今日 curl で開き、全URL 200 と下の表の数値の記載を確認した。ブラウザは使っていない
- 既存 248本(`python audit.py --all` と `ls articles/`)で slug の重複なしを確認した
- 着手ゲートの「1位」確認はできていない(日本の Google の順位を見る手段が無い)。判断は語の性質からの推定。注意点は各案に書いた
- Search Console 未登録のため表示回数は見ていない。人気・需要の大小は書いていない
- **3本とも比較表は1社の製品だけ**(GENTOS/重松製作所/パナソニック)。12-08 以降と同じ扱い
- **優先順位を付けるなら 案2(イヤーマフ) → 案3(手袋) → 案1(ヘッドライト)。** 案2は製品ページ1枚ずつで全項目がそろい、数値の逆転(低音のL値)が記事の芯になる

**捨てた案**
- **防じんマスクが息苦しい(吸気抵抗・排気弁)** — 重松製作所の製品ページ(例 https://www.sts-japan.com/products/dd/dd02_s2_2k.php 、TW01S 等)には区分・指定防護係数・質量・使用限度時間はあるが **吸気抵抗・排気抵抗の欄が無い**。興研の防じんマスクページ(https://www.koken-ltd.co.jp/product/safe/industrial/dust.html)は「吸気抵抗、排気抵抗も区分毎に規定」と書くだけで製品の値は無く、製品ダイジェストPDF(`/product/pdf/dust_respirators.pdf`)は**文字が化けて値を読めなかった**。軸の数値が取れないので捨てた。PDFを正しく読める手段があれば復活できる
- 3M PELTOR イヤーマフ(H540A 等)を案2の表に入れる: **日本の3M公式で製品ページが見つからなかった**。SNR 34dB は英国3M公式と国内小売の記載のみ。表に入れない

---

## 案1: 作業用ヘッドライトが暗い原因(ルーメンとカンデラ・ビーム・電池)

1. **slug 案**: `headlight-kurai`(既存に同名なし)
2. **タイトル案**: 作業用ヘッドライトが暗い原因｜ルーメンとカンデラ(24字)
3. **型**: 失敗・トラブル系。「ヘッドライト 暗い 作業用」「ヘッドライト ルーメン 遠くまで届かない」「ヘッドライト 乾電池 暗い」で調べる層(設備点検・夜間工事・屋根裏/床下)。**なぜこの型か**: 「700ルーメンを買ったのに遠くが見えない」は、公式に**ルーメン(光の総量)とカンデラ(光度)が並べて載っている**ことで説明できる。GH-280RG は 700lm で 291cd・照射距離 34m、CP-03R は 260lm で 2772cd・105m。数値の逆転がそのまま記事の芯になる。日が短い時期に合う。
   - **注意**: 「ヘッドライト 暗い」単独では**車のヘッドライト**の意図が多いはず。タイトル・見出しの前半に必ず「作業用」を入れる
4. **軸**: 公式の**明るさ(lm)・光度(cd)・照射距離・照射特性(スポット/ワイド/フォーカス)・モード別点灯時間・電源(専用充電池/乾電池)・保護等級**の差。
   - **点灯時間はモード別**: GH-300RG は 8.5時間(Max)/13時間(High)/20時間(Mid)/96時間(Eco)
   - **乾電池だと仕様が変わる(公式注記)**: GH-300RG・GH-280RG は「乾電池で使用した場合は、上記仕様と異なります」、HW-K433HD は逆に「専用充電池で使用した場合は、上記仕様と異なります」(基準が乾電池)。**どちらの電池の値か**を見る、という確認手順にできる
   - **保護等級**: GH-300RG・GH-280RG IP66、CP-03R IP65、HW-K433HD IP64(`dendou-kougu-bousui` へ)
5. **比較表の候補(全URL 200・12-10 に再確認。GH-300RG 16267cd・GH-280RG 291カンデラ・CP-03R 2772・HW-K433HD 5824 の記載を確認。その他の値は 12-08 に読んだもの)** — GENTOS 1社のみ

| メーカー | 型番 | 公表値(確認済み) | 公式ページ |
| --- | --- | --- | --- |
| GENTOS | GH-300RG | 1500lm(Max)/800/280/60lm、光度 16267cd(Max)/8285/3097/624cd、照射距離 255m(最大時)、フォーカスコントロール、点灯 8.5h(Max)/13h(High)/20h(Mid)/96h(Eco)、専用Li-ion 3.7V 5,600mAh 20.72Wh または単3アルカリ×4、充電 約5時間、IP66、2m落下耐久 | https://www.gentos.jp/products/series/g_series_headlight/gh-300rg/ |
| GENTOS | GH-280RG | 700lm(High)/280/60lm、光度 291cd(High)/123/25cd、照射距離 34m、ワイドビーム(COB LED)、点灯 12h(High)/19h(Mid)/42h(Eco)、電池は GH-300RG と同じ、充電 約5時間、IP66 | https://www.gentos.jp/products/series/g_series_headlight/gh-280rg/ |
| GENTOS | CP-03R | 260lm(High)/60lm、光度 2772cd/638cd、照射距離 105m、照射角固定スポットビーム、点灯 6h(High)/22h(Eco)、Li-po 3.7V 700mAh 2.59Wh 内蔵、充電 約2時間、IP65、2m落下耐久、約52g | https://www.gentos.jp/products/series/compact_headlight/cp-03r/ |
| GENTOS | HW-K433HD | 570lm(High)/250/40lm、光度 5824cd/2792/529cd、照射距離 153m、フォーカスコントロール、点灯 8h(High)/14h(Mid)/41h(Eco)、単3アルカリ×3 または専用Li-po 3.7V 1,800mAh 6.66Wh、IP64、1m落下耐久、約223g(電池含む) | https://www.gentos.jp/products/series/head_wars/hw-k433hd/ |

6. **公式で取れなかった項目**
   - **価格**: GENTOS の製品ページに価格欄が無い。実売の調査値で `price_note` に時点を書く
   - **点灯時間・照射距離の測定基準**: 公式で確認できていない。確認できなければ定義は書かない
   - **低温(冬の屋外)での点灯時間の低下**: 製品ページの欄に無い。書かない
   - 他社(パナソニック・マキタ等)のヘッドライトは調べていない
7. **内部リンク先(既存 slug のみ)**: `worklight-kurai`, `shoudokei-awanai`, `laser-sumidashi-mienai`, `dendou-kougu-bousui`, `juudenki-lamp-tenmetsu`, `battery-ah-erabikata`, `kannai-camera-hairanai`

---

## 案2: イヤーマフが効かない原因(SNR・NRR と低音のL値・耳栓との差)

1. **slug 案**: `earmuff-kikanai`(既存に同名なし。`mimisen`・`earmuff` を含む slug は無い)
2. **タイトル案**: イヤーマフが効かない原因｜SNR・NRRと低音(23字)
3. **型**: 失敗・トラブル系。「イヤーマフ 効かない」「イヤーマフ うるさい」「イヤーマフ 低音 聞こえる」「耳栓 イヤーマフ どっち」で調べる層(はつり・グラインダー・コンプレッサー・発電機の近く)。**なぜこの型か**: 公式に **SNR・NRR に加えて H/M/L(高・中・低音域の遮音値)が並んで載っている**。イヤーマフ uvex K1 は H:35 に対して **L:17**、K4 でも L:25。一方、耳栓 uvex x-fit は **L:34**。「高い音は消えるのに、低いうなりが残る」をそのまま数値で見せられる。`souonkei-awanai`(騒音計)の続きとしてつなげられる。
   - **注意**: 「イヤーマフ」は**子ども用・聴覚過敏・勉強用**の意図も混ざる。タイトルか導入で「作業用」「騒音作業」に絞る
4. **軸**: 公式の **SNR・NRR・H/M/L・種類(イヤーマフ/耳栓)・質量・適合規格(EN 352-1/-2:2020)** の差。
   - **低音(L)が弱いのはイヤーマフ側**: K1 L:17、K2 L:21、K4 L:25 に対し、耳栓 x-fit L:34、com4-fit L:29(すべて公式の値)
   - **SNR と NRR は別の数え方**: uvex whisper は SNR:22・NRR:23、K1 は SNR:28・NRR:23。**NRR が同じでも SNR は6違う**。違う規格の数値を並べて比べない、という確認手順にできる(測定方式の説明は記事側で出典を取ってから書く。今日は確認していない)
   - **遮音を上げると重くなる**: K1 171g(「シゲマツのイヤーマフの中で最軽量」)、K2 218g、K4 336g(「Kシリーズの中で最高の遮音性能」)
5. **比較表の候補(全URL 200・12-10 に製品ページの「特長」「質量」「適合規格」欄を読んだ)** — 重松製作所(取扱いは uvex 製品)1社のみ

| メーカー | 型番 | 公表値(確認済み) | 公式ページ |
| --- | --- | --- | --- |
| 重松製作所 | uvex K1(商品コード 79325) | イヤーマフ、SNR:28、NRR:23、H:35、M:25、L:17、171g、EN 352-1:2020 | https://www.sts-japan.com/products/hearing_protector/uvex_k1.php |
| 重松製作所 | uvex K2(79326) | イヤーマフ、SNR:32、NRR:26、H:37、M:29、L:21、218g、EN 352-1:2020 | https://www.sts-japan.com/products/hearing_protector/uvex_k2.php |
| 重松製作所 | uvex K4(79327) | イヤーマフ、SNR:35、NRR:30、H:38、M:33、L:25、336g、EN 352-1:2020 | https://www.sts-japan.com/products/hearing_protector/uvex_k4.php |
| 重松製作所 | uvex x-fit(ひも付 2112-010/79288 ほか) | 耳栓、SNR:37、NRR:32、H:36、M:35、L:34、EN 352-2:2020 | https://www.sts-japan.com/products/hearing_protector/uvex_x_fit.php |
| 重松製作所 | uvex com4-fit(ひも付 2112-012/79345 ほか) | 耳栓、SNR:33、NRR:30、H:34、M:31、L:29、「外耳道が狭くても快適装着」、EN 352-2:2020 | https://www.sts-japan.com/products/hearing_protector/uvex_com4_fit.php |

   - 他の候補(同じく12-10に読んだ): uvex hi-com 耳栓 SNR:26・NRR:20・H:30・M:23・L:18(https://www.sts-japan.com/products/hearing_protector/uvex_hi_com.php)、uvex whisper 耳栓(水洗い再使用可)SNR:22・NRR:23・H:23・M:19・L:17(https://www.sts-japan.com/products/hearing_protector/uvex_whisper.php)、uvex xact-fit 耳栓 SNR:26・NRR:27・H:28・M:23・L:20(https://www.sts-japan.com/products/hearing_protector/uvex_xact_fit.php)

6. **公式で取れなかった項目**
   - **価格**: 製品ページに価格欄が無い。実売の調査値で `price_note` に時点を書く
   - **耳栓の質量**: 耳栓のページには質量欄が無い。書かない
   - **H/M/L の周波数の範囲・SNR/NRR の測定方式**: 製品ページに説明が無い。記事で説明するなら EN 352 の公的な説明など出典を取ってから書く
   - **イヤーマフと耳栓の併用時の遮音値・メガネ併用時の低下**: 製品ページに無い。書かない
   - **騒音作業で何dBから着用が必要か(厚労省のガイドライン)**: 今日は確認していない。書くなら条文・ガイドラインの記載を確認し、断定しない
7. **内部リンク先(既存 slug のみ)**: `souonkei-awanai`, `hatsuri-hammer-susumanai`, `compressor-kuuki-tarinai`, `grinder-kickback-taisaku`, `hogo-megane-kumoru`, `bojin-mask-ds2-rs2`, `hatsudenki-dendou-kougu-ugokanai`

---

## 案3: 耐切創手袋が切れる原因(切創レベルA〜Fと耐摩耗・ゲージ)

1. **slug 案**: `taisetsusou-tebukuro-kireru`(既存に同名なし。`tebukuro`・`glove` を含む slug は無い)
2. **タイトル案**: 耐切創手袋が切れる原因｜切創レベルと耐摩耗(21字)
3. **型**: 失敗・トラブル系。「耐切創手袋 切れる」「耐切創手袋 すぐ破れる」「耐切創 レベル 違い」「切れない手袋 切れた」で調べる層(鉄板・ガラス運搬、金属加工、カッター作業)。**なぜこの型か**: 公式の比較表で、**耐切創レベルが最高の F(WKTG4＊H)なのに耐摩耗性レベルは 2**、レベル D の WKTG3＊＊ は耐摩耗 4。「切れにくい手袋ほど擦り切れに強い」とは限らないことが公式の数字だけで言える。さらに公式に「刃物やガラス、金属のバリなどに対して絶対に切れない、破れないというものではありません」の注意書き(プロユースのページ https://panasonic.jp/gloves/pro.html で確認)があり、**切れることがある前提**を出典付きで書ける。
   - **注意**: 1位にメーカー(ショーワグローブ・パナソニック等)の解説ページが来る可能性がある。今日は確認できていない
4. **軸**: 公式の **耐切創レベル(EN388:2016・TDM試験)・耐摩耗性レベル・ゲージ数・ゴムコートの範囲・おすすめ用途(◎○△)** の差。
   - **切創レベルと摩耗の逆転**: 上記(F で摩耗2、D で摩耗4、E で摩耗4)
   - **ゲージ(編みの細かさ)**: 18ゲージ(WKTG4＊H)/15ゲージ(WKTG3＊＊・WKTG4＊＊)/13ゲージ(WKTG1＊H1AX・WKTG0＊H1AX)
   - **用途の◎△が公式に出ている**: 鉄板・ガラス運搬は WKTG1＊H1AX が◎、WKTG4＊＊ は△。金属加工作業は WKTG4＊H・WKTG1＊H1AX が◎
   - **旧規格の値と比べられない**: 公式に「従来規格である、回転刃試験(クープ試験)の結果とは対比不能」とある。他社の古い表記(数字0〜5)と並べない、という確認手順にできる
5. **比較表の候補(URL 200・12-10 に公式の比較表を読んだ。値はすべて比較表 https://panasonic.jp/gloves/comparison.html のもの。※2 EN388:2016、耐切創レベルはTDM試験に基づく)** — パナソニック 1社のみ

| メーカー | 品番 | 公表値(確認済み) | 公式ページ |
| --- | --- | --- | --- |
| パナソニック | ストロングンテ デイリーユース レギュラー WKTG3＊＊ | 耐切創 D、耐摩耗 4、15ゲージ、手のひら柔らかゴムコート、タッチパネル対応◎、SS〜LL | https://panasonic.jp/gloves/comparison.html (シリーズ: https://panasonic.jp/gloves/products/strongunte/daily.html) |
| パナソニック | 同 デイリーユース 小さめ WKTG4＊＊ | 耐切創 D、耐摩耗 3、15ゲージ、指先ゴムコート、SSS〜S | https://panasonic.jp/gloves/comparison.html |
| パナソニック | 同 プロユース 薄手・指先ゴムコート付 WKTG4＊H | 耐切創 F、耐摩耗 2、18ゲージ、指先ゴムコート、金属加工作業◎ | https://panasonic.jp/gloves/comparison.html (シリーズ: https://panasonic.jp/gloves/pro.html) |
| パナソニック | 同 プロユース 手のひらゴムコート付 WKTG1＊H1AX | 耐切創 F、耐摩耗 4、13ゲージ、手のひらゴムコート、鉄板・ガラス運搬◎、細かい組立作業△ | https://panasonic.jp/gloves/comparison.html |
| パナソニック | 同 プロユース 手のひらゴムコートなし WKTG0＊H1AX | 耐切創 E、耐摩耗 4、13ゲージ、ゴムコートなし、インナー手袋◎ | https://panasonic.jp/gloves/comparison.html |

   - 品番の「＊」はサイズ・色の文字。公式の個別品番は例として WKTG1MH1AX・WKTG0LH1AX(pro.html に記載)、WKTG3MR・WKTG3LA(daily.html に記載)。比較表の `model` にはシリーズ品番(＊入り)か代表の個別品番のどちらかで統一する
   - 公式の比較表の注記「※1 他商品の耐切創レベルについては、JIS T 8052(ISO 13997に対応)附属書A表1に基づき作成」は今日見たが、JIS T 8052 本文は確認していない

6. **公式で取れなかった項目**
   - **価格**: 比較表・シリーズページで価格を確認できなかった。実売の調査値で `price_note` に時点を書く
   - **切創力(N)の数値・素材の構成・耐熱温度**: 比較表に無い。個別の製品ページは今日開いていない。b5 で開いて載っていれば使い、無ければ書かない
   - **洗濯で性能が落ちるか・交換の目安**: 今日は確認していない。書かない
   - 他社(ショーワグローブ・東和コーポレーション等)は公式製品ページを確認していない
7. **内部リンク先(既存 slug のみ)**: `cutter-ha-kirenai`, `teppan-hizumu`, `grinder-kickback-taisaku`, `anzengutsu-shurui-kigou`, `hogo-megane-kumoru`, `chipsaw-cutter-kirenai`, `sentei-basami-kirenai`
