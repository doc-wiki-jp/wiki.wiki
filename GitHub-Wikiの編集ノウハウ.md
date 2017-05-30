## はじめに

困ったらこれを読みましょう。

- GitHub Wikiの公式ヘルプ: <https://help.github.com/categories/wiki/>

## 編集を希望される方へ

しばらく試験的に、編集権限を**誰でも自由**にしてみます。編集・ページ追加を歓迎します。

編集は基本的にブラウザ上で行ってください。（cloneやPullReqを使った方法は今のところ難しいので、検討します）

- 各ページ右上の「Edit」から編集できます
- GitHubへのログインが必要です
    - ログインしても編集できない場合は、[お問い合わせフォーム](https://docs.google.com/forms/d/e/1FAIpQLSeItns6gP48GrqvTAzIyC0yfcztshSa-b14qJuHzOcXYooZ7Q/viewform?usp=sf_link)までご連絡ください

#### 応用：画像を貼る

このWikiでは、自身を含むGitHubリポジトリ([doc-wiki-jp/wiki](https://github.com/doc-wiki-jp/wiki))に画像を置くことにします。

「Gitの使い方がわからないけど、入れたい画像がある」人は、[お問い合わせフォーム](https://docs.google.com/forms/d/e/1FAIpQLSeItns6gP48GrqvTAzIyC0yfcztshSa-b14qJuHzOcXYooZ7Q/viewform?usp=sf_link)まで。

※ 現状、管理者以外だとPull Requestが必要で煩雑なので、運用を再検討します。

1. <https://github.com/doc-wiki-jp/wiki> の右上にある「Fork」をクリック
2. リポジトリ名が自分の名義になったことを確認し、下記のURLで`git clone`する
    - https://github.com/(自分のアカウント名)/wiki.**git**
3. cloneしたディレクトリの中にある`images`に画像を入れる
4. `git push -u origin master` する（SourceTreeの場合は「プッシュ」）
5. このリポジトリの[Pull Requests](https://github.com/doc-wiki-jp/wiki/pulls)ページで「New Pull Request」からPullReqを申請する
5. PullReqが受理されたら、リポジトリの[images](https://github.com/doc-wiki-jp/wiki/tree/master/images)から画像のファイル名を選ぶ
6. 「Download」をクリックして、URLを取得
    - 普通の画像ファイルであれば、ダウンロードは始まらずブラウザにそのままURLが出ると思います
7. WikiページにMarkdownの画像記法として貼る
    - 画像記法: `![代替テキスト](ここにURLを貼る)`

参考: [GitHubのWikiに画像を貼付ける際にちょっと迷ったのでメモ。 - Qiita](http://qiita.com/jollyjoester/items/55a863d6b53f8ffd2d48)

### 編集に関する注意事項

- 編集画面下部の「Edit Message」には、必ず簡潔に「何を追加・編集したか」を書いてください
    - 例: 「このWikiの記法」の○○を編集、「例」の○○を追加（あくまでも一例です）
- 推奨: こまめにプレビューをしましょう（上部に「Preview」というタブがあります）
- 不適切な編集があれば、適宜差し戻しや権限のクローズ化を行う場合があります

## このWikiの記法

### Markdown (GitHub Flavored Markdown)

- 公式（英語）
    - [Basic writing and formatting syntax - User Documentation](https://help.github.com/articles/basic-writing-and-formatting-syntax/)
    - [GitHub Help](https://help.github.com/categories/writing-on-github/)
    - GitHub Wiki独特の記法: [GitHub Help](https://help.github.com/categories/wiki/)
- 非公式（日本語）
    - [翻訳 GitHub Help - GitHub Flavored Markdown - Qiita](http://qiita.com/qurage/items/a2f3f52c60d7c64b2e08)

### その他の記法

下記が使えるらしいです。

* textile
* rdoc (Ruby)
* org
* creole
* mediawiki
* rst (reStructuredText)
* asciidoc
* pod (Perl)

### Markdown以外で書きたい方へ

- このWikiの公式マークアップ言語は **(GitHub Flavored) Markdown** とします
- Markdown以外で書きたい場合は、「コンテンツについて自身のみ（あるいは自身のコミュニティ）で編集できるページ」でお願いします
    - 例: SphinxについてのページをreStructuredTextで書く→OK
- 使ってみた方はレポート（あるいはページ自身の中で記法を自己申告）あれば嬉しいです

## トリビア

- [gollum](https://github.com/gollum/gollum/wiki)というWikiエンジンで動いている
    - 注意: GitHub Wikiはgollumの持つ機能の全てをサポートしているわけではない
- [About GitHub Wikis](https://help.github.com/articles/about-github-wikis/)によると
    - 内部のマークアップ処理系は[github/markup](https://github.com/github/markup)らしい
    - さらに、その内部のMarkdown処理系は[vmg/redcarpet](https://github.com/vmg/redcarpet)らしい