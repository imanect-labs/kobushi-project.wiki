# [git-flow](https://atmarkit.itmedia.co.jp/ait/articles/1708/01/news015.html)による開発フロー

⚠️
**以下の内容は__git通常コマンドを用いた__開発の仕方です<br>**
**git flow専用コマンドを用いた開発を優先してください。→**[git flow cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/index.ja_JP.html)

１．git-flowをインストールする

`$git flow init`

2.developブランチの作成及びfeature/○○ブランチのdevelopブランチからの分岐

`$git flow feature start`



  [`$ git branch <新しいブランチ名>　<分岐元のブランチ名>`](https://blog.inouetakuya.info/entry/20120826/1345979787)

  ex)`$ git branch feature/new develop`

<br>
<br>

3.作業ごとにcommit 、定期的に（進捗がわかる程度に作業が進んだら）push、機能が完成したらプルリクエストする。  
<br>
  ※コミットやブランチをひとまとめにしたい場合、[`$ git rebase`](https://www.sejuku.net/blog/71919)をしてもよい。

<br>
<br>

4.レビューを見て修正していき、プルリクエストが通ったら、devlopブランチにmergeし、元のfeature/○○ブランチは削除。
<br>
<br>
### -リリース時-

<br>
<br>
5.リリースするときにreleaseブランチを作成。細かいバグ修正やテキストの更新を行う。
  `$ git branch release develop`

<br>
<br>

6.リリースブランチをpushして、プルリクエストする。

<br>
<br>
7.プルリクエストが通ったら、mainブランチとdevelopブランチにmergeし、ver.を[タグ付け](https://howpon.com/7676)する。releaseブランチは削除。

<br>
<br>

### -緊急対応-

<br>
<br>

8.本番環境での緊急のバグは、hotfixブランチをmainから作成。バグ修正後pushしプルリクエストする。

<br>
<br>

9.プルリクエストが通ったら、mainとdevelopにmergeする。

<br>
<br>
<br>

## git-flowのメリット

<br>

バージョン管理がしやすく、コンフリクトが起きにくい

<br>
<br>

## git-flowのデメリット

<br>

操作が慣れるまで複雑