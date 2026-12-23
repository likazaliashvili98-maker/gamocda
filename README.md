PS C:\Users\4518\Desktop\gamocda> 
PS C:\Users\4518\Desktop\gamocda> git init
Reinitialized existing Git repository in C:/Users/4518/Desktop/gamocda/.git/
PS C:\Users\4518\Desktop\gamocda> git config-globa "lika zaliashvili"
git: 'config-globa' is not a git command. See 'git --help'.
PS C:\Users\4518\Desktop\gamocda> git status 
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.html

nothing added to commit but untracked files present (use "git add" to track)
PS C:\Users\4518\Desktop\gamocda> git add .
PS C:\Users\4518\Desktop\gamocda> git status    
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   index.html

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md

PS C:\Users\4518\Desktop\gamocda> git add .
PS C:\Users\4518\Desktop\gamocda> git commit -m "added inxex.html and readmemd"
[master (root-commit) 456da5b] added inxex.html and readmemd
 Committer: lka <@schools.emis.ge>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 2 files changed, 22 insertions(+)
 create mode 100644 README.md
 create mode 100644 index.html
PS C:\Users\4518\Desktop\gamocda> git status
On branch master
nothing to commit, working tree clean
PS C:\Users\4518\Desktop\gamocda> git remote add origin https://github.com/likazaliashvili98-maker/gamocda.git
PS C:\Users\4518\Desktop\gamocda> git branch
* master
PS C:\Users\4518\Desktop\gamocda>                  