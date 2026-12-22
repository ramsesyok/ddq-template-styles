# 様式の変え方

## 進め方

1. `examples/company`（外枠様式）か `examples/company-spec`（スペック様式）で PDF を作り、直す前の姿として別の名前で取っておきます。
2. 見本の `page_styles/*.typ` を書き換え、PDF を作り直して確かめます。
3. できあがったら、同じ内容を `styles/<様式>/page-style.typ` に写します。見本と原本が違うと CI（`check`）が落ちます。
4. その様式を使っている設計書では、執筆フォルダに置いた様式のファイルを置き換えてコミットします。自動では更新されません。

自分の設計書だけで変えたいときは、執筆フォルダに写したファイルを直接書き換えてください。

書き方を誤ると PDF は作られず、失敗の通知が出ます。**出力を表示** を押すと、Typst のエラーがファイル名と行番号つきで見られます。

## 寸法・線・文字の大きさを変える

様式のファイルの冒頭「【1】調整パラメータ」の値を書き換えます。寸法の図もそこにあります。

### 2 つの様式に共通

| やりたいこと | 変える値 | あわせて直すもの |
|---|---|---|
| 縦ページの外枠を動かす・大きさを変える | `FRAME-P-POS`（左上）・`FRAME-P-SIZE`（幅・高さ） | 本文の余白 `PAGE-P-MARGIN` |
| 横ページ・IPO 図の外枠を動かす・大きさを変える | `FRAME-L-POS`・`FRAME-L-SIZE` | 本文の余白 `PAGE-L-MARGIN`・`PAGE-IPO-MARGIN` |
| 外枠の線の太さ・色 | `FRAME`（例: `0.8pt + black`） | なし |
| IPO 図と外枠の下辺の隙間 | `IPO-BOTTOM-GAP` | なし |

外枠を動かすときは、2 つの様式の両方を直すと位置が揃います。

### 外枠様式（`page_border`）の資料番号欄

| やりたいこと | 変える値 |
|---|---|
| 位置・幅（縦ページ） | `DOCNUM-P-LEFT`（外枠の左端から）・`DOCNUM-P-WIDTH` |
| 位置・幅（横ページ） | `DOCNUM-L-TOP`（外枠の上端から）・`DOCNUM-L-WIDTH` |
| 文字の大きさ・欄の高さ | `DOCNUM-SIZE`・`DOCNUM-INSET`（欄は外枠に接したまま動く） |

### スペック様式（`spec_border`）の表題欄・ページ番号・会社名

| やりたいこと | 変える値 |
|---|---|
| 表題欄の行の高さ | `SPEC-ROW`（本文の余白も追従する） |
| 表題欄の列の幅 | `SPEC-LABEL-W`（見出しの列）・`SPEC-VALUE-W`（値の列） |
| 表題欄の文字の大きさ | `SPEC-TITLE-SIZE`・`SPEC-SUB-SIZE`・`SPEC-LABEL-SIZE`・`SPEC-VALUE-SIZE` |
| 表題欄と本文の間隔（縦ページ） | `SPEC-GAP` |
| ページ番号の幅・位置（縦ページ） | `PAGENUM-WIDTH`・`PAGENUM-P-LEFT` |
| 会社名の大きさ・外枠からの間隔 | `SPEC-COMPANY-SIZE`・`SPEC-COMPANY-GAP`（間隔は縦ページだけ） |

「スペック」「SPECIFICATION」などの固定の文言は、`_spec-title-block` の中に書いてあります。

### 欄の罫線

欄の罫線は、DDQ Template 本体の `RULE`（IPO 図の罫線と同じ値）です。様式だけで変えるには、冒頭の `#import` から `RULE` を外し、様式の中で決めます。

```typst
#import "/_extensions/ddq/lib.typ": JP-SANS, FURNITURE-SIZE
#let RULE = 0.4pt + black
```

`_extensions/ddq/` のファイルは書き換えないでください。機構の更新で元に戻ります。

## 文字や欄を足す

背景（`background`）に `place` を足します。縦ページは `portrait`、横ページと IPO 図のページは `_side-furniture` が描いています。

次は、縦ページの外枠の左下の外に「社外秘」と入れる例です。`portrait` の中の、外枠を描く `place(…)` のすぐ後に足します。

```typst
place(top + left,
  dx: FRAME-P-POS.x,
  dy: FRAME-P-POS.y + FRAME-P-SIZE.height + 1mm,
  text(font: JP-SANS, size: FURNITURE-SIZE)[社外秘])
```

横ページは、縦に綴じたまま用紙を回して読めるよう、様式ごと 90° 回して描いています。横ページにも出すなら `_side-furniture` にも足し、文字を `rotate(90deg, reflow: true, …)` で回して、時計回りに 90° 回した位置（縦の左下は、横の左上）に置きます。

## 新しい様式を作る

近い様式を `styles/<様式の名前>/page-style.typ` に写して書き換えます。枠の無いものから始めるなら、DDQ Template が執筆フォルダに置く `_extensions/ddq/page-style-plain.typ` を写します。

ページ様式は、次の 3 つの関数を持つ Typst のファイルです。3 つとも要ります。

| 関数 | 返すもの | 使われるページ |
|---|---|---|
| `portrait(meta)` | `(margin:, background:)` | 縦ページ（A4 縦） |
| `landscape(meta)` | `(margin:, background:)` | `.landscape` で囲んだ横ページ（A4 横） |
| `ipo(meta)` | `(margin:, background:, height:)` | IPO 図のページ（A4 横）。`height` は表番号から IPO 枠の下辺までに使える高さ |

`meta` には `_quarto.yml` の値が `title`・`doc-number`・`doc-revision`・`company-ja`・`company-en` として入ります。

見本も足すときは、`examples/company` を写して `page-style` のパスを変え、`.github/workflows/check.yml` に原本との比較を 1 行足します。

## 守ること

- **本文の余白は外枠の内側に取る。** 外枠だけ動かすと、本文が枠に重なります。
- **IPO 図の `height` の計算式は残す。** 外枠の値から求めているので、外枠を動かしても追従します。
- **背景の中で `table` を使わない。** 本文用の表の設定を巻き込み、組版が収束しなくなります（`layout did not converge`）。欄は `grid` や `box` で組みます。
- **総ページ数は `context` の中で取る。** `counter(page).final()` は組版の後で決まります。
- **本体からは名前を絞って `import` する。** 使えるのは `JP-SANS`・`RULE`・`FURNITURE-SIZE` などです。
- **開始ページ番号（`page-start`）は扱わない。** 本体が適用します。

## 確かめること

直す前の PDF と並べて、次を見ます。

- 縦ページ・横ページ・IPO 図のページで、外枠・欄・ページ番号が意図した位置にある
- 本文と IPO 図が外枠や欄に重なっていない
- 変えたつもりの無いところが動いていない
