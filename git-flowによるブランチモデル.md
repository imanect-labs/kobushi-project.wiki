🏴󠁧󠁢󠁷󠁬󠁳󠁿 ( ):git flow　専用コマンド　　[ ]:任意の名前に変更

# 1.git-flowのインストール

`$git flow init`

<br>
<br>

# 2.機能開発

2-0.developブランチの作成及びfeatureブランチのdevelopブランチからの分岐

`$git branch develop`

`$git branch feature/[Sample-branch]`

(`$git flow feature start [Sample-branch]`)←上記二つを同時にできる

<br>
<br>

2-1.developブランチ及びfeatureブランチをリモートで作成

`$git push -u origin develop`

`$git push -u origin feature/Sample-branch`

<br>
<br>

2-2.各featureブランチで開発する

<br>
<br>

2-3.`add`(ファイルのステージング)して、`commit`（ローカルブランチに保存）する

`$git add .`

`$git commit -m [Commit-name]`

<br>
<br>

2-4.定期的に`push`（リモートブランチに保存）する

`$git push `

(`$git flow feature publish Sample-branch`)

<br>
<br>

2-5.プルリクエストの前に`fetch`(ブランチの状態を最新のものに)する

`$git checkout develop`(ローカルのdevelopブランチに移動)

`$git fetch`(ローカルのdevelopブランチ内で行う)

<br>
<br>

2-6.その後`rebase`（変更点をリモートのdevelopブランチに反映）する

`$git rebase origin origin/develop`

<br>

⚠️ コンフリクト（競合）した場合、featureブランチの方を修正し、`add`と`rebase --continue`を競合がなくなるまで繰り返す。

`$git add .`

`$git rebase --continue`

<br>
<br>

2-7.コンフリクトがなくなったら、リモートのfeatureブランチに`push`する。

`$git push `

(`$git flow feature publish Sample-branch`)

<br>
<br>

2-8.githubからプルリクエストを行う。

`develop <- feature/[Sample-branch]`

レビュワーから変更のコメントがあれば修正し、`push`を行う

<br>
<br>

2-9.承認されたら、レビュワーが`merge`し、リモートのfeatureブランチが削除される。

<br>
<br>

2-10.ローカルにリモートのdevelopブランチの内容を`pull`(反映)する。

`$git checkout develop`

`$git pull`

<br>
<br>

2-11.ローカルのfeatureブランチを削除する

`$git branch -d feature/Sample-branch`

(`$git flow feature finish Sample-branch `は使わないでほしい)

<br>
<br>
<br>

# 3.リリース

3-0.releaseブランチを作成

`$ git branch release/[Realease-branch] develop`

(`$git flow release start [Release-branch]`)

<br>
<br>

3-1.releaseブランチをpushする。

`$git push origin release/[Release-branch]`

<br>
<br>

3-2.githubからプルリクエストを行う

`main <- release/[Release-branch]`

<br>
<br>

3-3.承認されたら、レビュワーが`merge`し、リモートのreleaseブランチが削除される

<br>
<br>

3-4.バージョンのタグ付けをする

<br>
<br>

3-5.ローカルのrelease/[Release-branch]を削除する

`$git branch -d release/[Release-branch]`

<br>
<br>
<br>

# 4.緊急対応

4-0.hotfixブランチを作成

`$ git branch hotfix/[Hotfix-branch]`

(`$git flow hotfix start [Hotfix-branch]`)

<br>
<br>

4-1.hotfixブランチを`push`する

`$git push origin hotfix/[Hotfix-branch]`

<br>
<br>

4-2.githubからプルリクエストを行う

`main <- hotfix/[Hotfix-branch]]`

<br>
<br>

4-3.承認されたら、レビュワーが`merge`し、リモートのhotfixブランチが削除される

<br>
<br>

4-4.タグ付けする

<br>
<br>

4-5.ローカルのrelease/[Release-branch]を削除する

`$git branch -d release/[Release-branch]`

