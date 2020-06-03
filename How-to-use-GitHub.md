## 個人作業のやり方
1. 各自ソースコードを書く時は，ブランチを切ってから作業をする
1. 作業が終わったらpullrequestを出してレビューしてもらう
1. 自分以外の3人のレビューが終わったらmasterにmergeする
1. 他の人がmasterに変更を加えたら，必ずローカルのmasterを更新し，自分の作業ブランチにmergeしておく

## gitコマンド詳細
### 1. 各自ソースコードを書く時は，ブランチを切ってから作業をする
- `git branch` 今のbranchの確認(*がついているbranchが今いるbranch)
- `git branch 作業ブランチ名` 作業ブランチ名という名前のbranchを作る
- `git checkout 作業ブランチ名` 作業ブランチ名という名前のbranchに移動する
- ソースコードを書く

### 2. 作業が終わったらpullrequestを出してレビューしてもらう
- `git branch` 今のbranchの確認(*がついているbranchが今いるbranch)
- `git add -A` commitするファイルを選択(-Aで全てのファイルを選択)
- `git commit -m "Message"` メッセージ付きでcommitする
- `git push origin 作業ブランチ名` リモートにpushする
- githubのwebページ上でpullrequestを出す

### 3. 自分以外の3人のレビューが終わったらmasterにmergeする
- 3人にレビューしてもらう
- レビューする人はokだと思ったら"approve"を選択する
- okでなければコードを修正して2をもう一度する
- 3人全員がapproveしたら"Merge Pull Request"を押す


### 4. 他の人がmasterに変更を加えたら，必ずローカルのmasterを更新し，自分の作業ブランチにmergeしておく
- `git branch` 今のbranchの確認(*がついているbranchが今いるbranch)
- 今いる場所がmasterなら`git pull origin master` リモートのmasterブランチの内容をローカルのmasterブランチに反映
- 今いる場所が作業branchなら2のcommitまでして`git checkout master` master branchに移動してから`git pull origin master`
- `git checkout 作業ブランチ` 作業ブランチに移動
- `git merge master` 作業ブランチにmasterブランチの内容をmerge