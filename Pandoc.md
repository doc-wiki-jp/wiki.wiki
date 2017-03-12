[Pandoc](http://pandoc.org/index.html)は文書フォーマットを変換するツールです。対応する書式が非常に多いことが特徴です。

## こんな用途に使える（はず）

- 書類をWord形式で提出しなければならないけど、Word重いし面倒
- Word文書をHTMLに変換せよとお達しがあった
- 手元にLaTeXのソースがあって、それをEPUBにしてくれと言われた
- 卒論のLaTeX辛いので、Markdownで書きたい
- Markdownでスライドショーを作りたい

## 対応フォーマット（一部省略）

- 入力
    - Markdown (Pandoc, CommonMark, PHP Markdown Extra, GitHub-Flavored Markdown, MultiMarkdown)
    - (subsets of) Textile, reStructuredText, HTML, LaTeX, MediaWiki markup, Emacs Org mode
    - OPML, DocBook, EPUB, ODT and Word docx
- 出力
    - Markdown (同上)
    - manページ, AsciiDoc, InDesign ICML
    - プレゼンテーション: LaTeX Beamer, HTML5(reveal.jsなど)
    - PDF (wkhtmltopdfまたはLaTeXエンジンが必要)


## 公式サイトの情報

- [Pandoc](http://pandoc.org/index.html)
- [Pandoc - Pandoc User’s Guide](http://pandoc.org/MANUAL.html)

## 日本語の情報（非公式）

- [Pandoc ユーザーズガイド 日本語版 - Japanese Pandoc User's Association](http://sky-y.github.io/site-pandoc-jp/users-guide/)
    - 情報が古いのでご注意ください。（藤原）

## チュートリアル

[Haskell with Skype](https://haskell-with-skype.connpass.com/)(lawtwaiさん主催)で実施されたチュートリアルの資料です。2017年1月時点の情報で、比較的新しいものです。（藤原）

- [Pandocチュートリアル第1回](https://github.com/sky-y/haskell-skype-pandoc-1/blob/master/index_github.md)
    - Pandocの基本的な使い方
- [Pandocチュートリアル第2回](https://github.com/sky-y/haskell-skype-pandoc-2/blob/master/index_github.md)
    - PandocのFilter機能とHaskellの入門について

![Pandoc Diagram](https://raw.githubusercontent.com/doc-wiki-jp/wiki/master/images/pandoc-diagram.jpg)
