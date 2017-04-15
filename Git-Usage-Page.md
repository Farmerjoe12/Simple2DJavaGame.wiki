This page is for helping users understand command line git commands.





List of commands:
-----------------
git status    
- Checks what changes are staged/unstage for commit   

git log      
- Shows a commit history of the current branch     
  
git add filename   
- Adds files to be committed  
- add . adds all files  
- add *.java adds all java files  

git rm filename  
- Removes a file from your local branch. If you want to remove from get but not delete the file type  
- git rm --cached filename  

git commit -m "commit message"  
- Commits current added changes. Requires -m "commit message"  

git pull 
- Pulls changes to current branch, or if on master, also pulls new branches you don't have  

git push  
- Pushes your current branch to the repository  

git checkout branchname  
- Discards changes and moves to the branchname branch  

git branch branchname  
- Creates a new branch  
- branch -a shows all branches  

git merge branchToMerge
- Merges branchToMerge into current branch  

git reset --hard commitID  
- Resets working directory to a commitID found from git log or github  

git stash  
- Stashes current working changes  

Things to note:
---------------

When you are merging your branch into master you want to follow this sequence of events:
1) Make sure all changes are committed to your branch : git status
2) Checkout master : git checkout master
3) Make sure master is up to date : git pull
4) Checkout your branch : git checkout mybranch
5) Merge master into your branch : git merge master
6) resolve conflicts if any and commit result : git commit -m "merged with master"
7) Checkout master : git checkout master
8) Merge your branch into master : git merge mybranch
9) resolve conflicts if any and commit : git commit -m "merged with mybranch"
10) push master : git push master


A git branch is stored in the repository when it is committed and pushed. When you pull or checkout a branch any changes you have made to your local build must be committed or stashed. This is because 

 A) If you're on a different branch and you are switching to the new branch, git doesn't know what to do with those changes.

 B) If you're trying to do a git pull on a branch you've been working on, but haven't committed, git might not know how to merge those changes.

It's best therefore, if you can't commit your changes, to stash you changes using 'git stash'

 For case A you can checkout the other branch and make changes/commit them(or just look at it), then switch back and type 'git stash pop' to return your changes to your branch.

 For case B you can type 'git stash' then 'git pull' then 'git stash pop'. With this method, you will need to resolve any merge conflicts that happen from the code you pulled and the code your trying to pop from the stack.