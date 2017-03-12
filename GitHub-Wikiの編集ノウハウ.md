## 画像の貼り方

このWikiでは、自身を含むGitHubリポジトリ([doc-wiki-jp/wiki](https://github.com/doc-wiki-jp/wiki))に画像を置くことにします。

1. Git（またはSourceTreeなど）で `https://github.com/doc-wiki-jp/wiki.git` を手元のPCにcloneする
2. cloneしたディレクトリの中にある`images`（エクスプローラー・Finderで開いてもOK）に画像を入れる
3. `git push -u origin master` する
4. リポジトリの[images](https://github.com/doc-wiki-jp/wiki/tree/master/images)から画像のファイル名を選ぶ
5. 「Download」をクリックして、URLを取得
    - 普通の画像ファイルであれば、ダウンロードは始まらずブラウザにそのままURLが出ると思います
6. WikiページにMarkdownの画像記法として貼る
    - 画像記法: `![代替テキスト](ここにURLを貼る)`

参考: [GitHubのWikiに画像を貼付ける際にちょっと迷ったのでメモ。 - Qiita](http://qiita.com/jollyjoester/items/55a863d6b53f8ffd2d48)

