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
- Sending a Pull Requests on a github web page(Pull Requests -> new Pull Requests, Add members to assigners)

### 3. When the other 3 people's reviews are done, merge them into the master
- Have a member review it.
- If the reviewer thinks it's OK, select "approve"
- If it's not OK, fix the code and do 2 again
- Click the "Merge Pull Request" when all the other members approve.

### 4. Make sure to update the local master and merge it into your working branch when other people make changes to the master
- `git branch` 今check working branch (The branch with the * is working the branch)
- If working branch is master : 
    - `git pull origin master` Reflects the contents of the remote master branch to the local master branch
- If working branch is own branch : 
    - `git add -A`
    - `git commit -m "Message"`
    - `git checkout master`
    - `git pull origin master`
- `git checkout branch-name` 作move to a branch named branch-name
- `git merge master` merge the contents of the master branch into the working branch