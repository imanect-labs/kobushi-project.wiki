# [git-flow](https://atmarkit.itmedia.co.jp/ait/articles/1708/01/news015.html)による開発フロー

⚠️
**以下の内容は__git通常コマンドを用いた__開発の仕方です<br>**
**git flow専用コマンドを用いた開発を優先してください。→**[git flow cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/index.ja_JP.html)

１．git-flowをインストールする

`$git flow init`

# 2.機能開発

2-0.developブランチの作成及びfeatureブランチのdevelopブランチからの分岐

`$git branch develop`

`$git branch feature/[Sample-branch]`

(`$git flow feature start [Sample-branch]`)←上記二つを同時にできる

2-1.developブランチ及びfeatureブランチをリモートで作成

`$git push -u origin develop`

`$git push -u origin feature/Sample-branch`

2-2.各featureブランチで開発する

2-3.`add`(ファイルのステージング)して、`commit`（ローカルブランチに保存）する

`$git add .`

`$git commit -m [Commit-name]`

2-4.定期的に`push`（リモートブランチに保存）する

`$git push `

(`$git flow feature publish Sample-branch`)

2-5.プルリクエストの前に`fetch`(ブランチの状態を最新のものに)する

`$git checkout develop`(ローカルのdevelopブランチに移動)

`$git fetch`(ローカルのdevelopブランチ内で行う)

2-6.その後`rebase`（変更点をリモートのdevelopブランチに反映）する

`$git rebase origin origin/develop`

※コンフリクト（競合）した場合、featureブランチの方を修正し、`add`と`rebase --continue`を競合がなくなるまで繰り返す。

`$git add .`

`$git rebase --continue`

2-7.競合がなくなったら、リモートのfeatureブランチに`push`する。

`$git push `

(`$git flow feature publish Sample-branch`)

2-8.githubからプルリクエストを行う。

`develop <- feature/[Sample-branch]`

レビュワーから変更のコメントがあれば修正し、2-6,7を行う

2-9.承認されたら、`merge`を行う。

2-10.ローカルにリモートのdevelopブランチの内容を`pull`(反映)する。

`$git checkout develop`

`$git pull`

2-11.ローカルおよびリモートのfeatureブランチを削除する

`$git branch -d feature/Sample-branch`

'$git branch -d origin/feature/Sample-branch`

(`$git flow feature finish Sample-branch `は使わないでほしい)

#　3.リリース

3-0.releaseブランチを作成

`$ git branch release/[Realease-branch] develop`

(`$git flow release start [Release-branch]`)

3-1.releaseブランチをリモートに上げるプルリクエストする。

`$git push `

3-2.githubからプルリクエストを行う

`main <- release/[Release-branch]`

3-3.プルリクエストが通ったら、mainとdevelopに`merge`する。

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