## Personal work flow
1. When you write your own source code, do the work after branching
1. When the work is done, send out a Pull Requests and have it reviewed
1. When the other 3 people's reviews are done, merge them into the master
1. Make sure to update the local master and merge it into your working branch when other people make changes to the master

## Details of git command
### 1. When you write your own source code, do the work after branching
- `git branch` check working branch (The branch with the * is working the branch)
- `git branch branch-name` Create a branch named branch-name(e.g. play-music)
- `git checkout branch-name` move to a branch named branch-name
- Write source code.

### 2. When the work is done, send out a Pull Requests and have it reviewed
- `git branch` check working branch (The branch with the * is working the branch)
- `git add -A` Select the files to commit (select all files with -A)
- `git commit -m "Message"` Committ with a message
- `git push origin branch-name` Push branch-name to the remote 
- Sending a Pull Requests on a github web page(Pull Requests -> new Pull Requests -> )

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