Lua FilterはJSON Filter（PythonやHaskellなどを使って、JSON ASTの形で文書を受け渡しするもの）と違い、次のような利点がある。

- Lua処理系がPandocに埋め込まれているため、どのような環境でもPandoc本体のバイナリだけあればLua Filterも必ず動かせる
- JSON Filterより高機能（らしい）

公式の解説（おすすめ）: [Pandoc - Pandoc Lua Filters](https://pandoc.org/lua-filters.html)

以下、Slackにてoririさんによる発言を引用。

（あとで書く）aaa