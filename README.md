# ddq-template-styles

VSCode 拡張 [DDQ Template](https://github.com/ramsesyok/ddq-template-vscode) で作る設計書 PDF の、**ページ様式**（外枠・資料番号欄・表題欄・会社名など）を置くリポジトリです。

| 様式 | 見た目 | ファイル | 見本 |
|---|---|---|---|
| 外枠様式 `page_border` | 外枠と、右上の資料番号欄・ページ番号 | [styles/page_border/page-style.typ](styles/page_border/page-style.typ) | [examples/company](examples/company) |
| スペック様式 `spec_border` | 外枠と、上部の表題欄（スペック番号・改訂符号）、枠の下の会社名 | [styles/spec_border/page-style.typ](styles/spec_border/page-style.typ) | [examples/company-spec](examples/company-spec) |

外枠様式:

![外枠様式の縦ページと横ページ](docs/images/page_border.png)

スペック様式:

![スペック様式の縦ページと横ページ](docs/images/spec_border.png)

（画像の書体は代替フォントです。Windows では Meiryo UI などで出ます）

## 様式を使う

1. 使う様式の `page-style.typ` を、設計書の執筆フォルダ（`_quarto.yml` のあるフォルダ）の `page_styles/` に写します。
   名前は `page_border.typ` のように、どの様式か分かるものにします。
2. `_quarto.yml` に、執筆フォルダからのパスを書きます。

   ```yaml
   ddq:
     page-style: page_styles/page_border.typ
     doc-number: SD-2026-101
     doc-revision: A
   ```

3. **DDQ: PDF を作成** で PDF を作ります。
4. 様式のファイルと `_quarto.yml` を、設計書のリポジトリにコミットします。

様式を替えるときは、`page-style` のパスを変えるだけです。原稿は書き直しません。

| `ddq:` の設定 | 外枠様式 | スペック様式 |
|---|---|---|
| `doc-number` | 資料番号欄 | 表題欄のスペック番号 |
| `doc-revision` | 資料番号の末尾に付く（`SD-2026-101A`） | 表題欄の改訂符号 |
| `company-ja` / `company-en` | 使わない | 外枠の下の会社名 |

## 様式を変える

外枠の位置・大きさ・線の太さ、欄の幅、文字の大きさは、様式のファイルの冒頭「【1】調整パラメータ」の値を書き換えて変えます。たとえば外枠を太くするには、次の 1 行を直します。

```typst
#let FRAME = 1.2pt + black     // もとは 0.8pt
```

どの値が何を決めるか、文字や欄の足し方、新しい様式の作り方は [docs/customize.md](docs/customize.md) にあります。

## 見本で確かめる

このリポジトリを DDQ Template の入った VSCode で開き、`examples/company` か `examples/company-spec` を右クリックして **DDQ: PDF を作成** を選びます。
初回は機構（`_extensions/ddq/`）が無いと聞かれるので、**機構を更新して続ける** を選んでください（機構はこのリポジトリではコミットしません）。

見本には縦ページ・横ページ・IPO 図のページが揃っています。2 つの見本は、前付けと様式の説明を除いて同じ内容です。

## ライセンス

[MIT License](LICENSE)
