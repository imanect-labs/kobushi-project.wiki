# [git-flow](https://atmarkit.itmedia.co.jp/ait/articles/1708/01/news015.html)による開発フロー

１．新規リポジトリを作った時点でdevelopブランチを作成

<br>

2.機能やページ追加等はfeature/○○ブランチを作成（機能ごとに作成する）

  [`$ git branch <新しいブランチ名>　<分岐元のブランチ名>`](https://blog.inouetakuya.info/entry/20120826/1345979787)

  ex)`$ git branch feature/new develop`

<br>

3.作業ごとにcommit 、定期的に（進捗がわかる程度に作業が進んだら）push、機能が完成したらプルリクエストする。  
  ※コミットやブランチをひとまとめにしたい場合、[`$ git rebase`](https://www.sejuku.net/blog/71919)をしてもよい。

<br>

4.レビューを見て修正していき、プルリクエストが通ったら、devlopブランチにmergeし、元のfeature/○○ブランチは削除。

### -リリース時-

5.リリースするときにreleaseブランチを作成。細かいバグ修正やテキストの更新を行う。
  `$ git branch release develop`

6.リリースブランチをpushして、プルリクエストする。

7.プルリクエストが通ったら、mainブランチとdevelopブランチにmergeし、ver.を[タグ付け](https://howpon.com/7676)する。releaseブランチは削除。

### -緊急対応-

8-1.hotfixブランチを作る前にmainブランチからpullする。

8-2.本番環境での緊急のバグは、hotfixブランチを作成。バグ修正後pushしプルリクエストする。

9.プルリクエストが通ったら、mainとdevelopにmergeする。

## git-flowのメリット

バージョン管理がしやすく、コンフリクトが起きにくい

## git-flowのデメリット

操作が慣れるまで複雑