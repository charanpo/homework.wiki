shun@DESKTOP-2I7DELB:/mnt/c/homework$ ls
try.py
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git add
fatal: Not a git repository (or any parent up to mount point /mnt/c)
Stopping at filesystem boundary (GIT_DISCOVERY_ACROSS_FILESYSTEM not set).
shun@DESKTOP-2I7DELB:/mnt/c/homework$  git remote add origin https://github.com/charanpo/homework.git
fatal: Not a git repository (or any parent up to mount point /mnt/c)
Stopping at filesystem boundary (GIT_DISCOVERY_ACROSS_FILESYSTEM not set).
shun@DESKTOP-2I7DELB:/mnt/c/homework$
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git clone https://github.com/charanpo/homework.git
Cloning into 'homework'...
warning: You appear to have cloned an empty repository.
Checking connectivity... done.
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git remote add origin https://github.com/charanpo/homework.git
fatal: Not a git repository (or any parent up to mount point /mnt/c)
Stopping at filesystem boundary (GIT_DISCOVERY_ACROSS_FILESYSTEM not set).
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git remote add origin git@github.com:charanpo/homework.git
fatal: Not a git repository (or any parent up to mount point /mnt/c)
Stopping at filesystem boundary (GIT_DISCOVERY_ACROSS_FILESYSTEM not set).
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git init
Initialized empty Git repository in /mnt/c/homework/.git/
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git status
On branch master

Initial commit

Untracked files:
  (use "git add <file>..." to include in what will be committed)

        try.py

nothing added to commit but untracked files present (use "git add" to track)
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git add try.py
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git commit -m "try"
[master (root-commit) b87458a] try
 1 file changed, 1 insertion(+)
 create mode 100644 try.py
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git remote -v
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git status
On branch master
nothing to commit, working directory clean
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git push -u origin test-branch
error: src refspec test-branch does not match any.
error: failed to push some refs to 'origin'
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git remote add https://github.com/charanpo/homework.git
usage: git remote add [<options>] <name> <url>

    -f, --fetch           fetch the remote branches
    --tags                import all tags and associated objects when fetching
                          or do not fetch any tag at all (--no-tags)
    -t, --track <branch>  branch(es) to track
    -m, --master <branch>
                          master branch
    --mirror[=<push|fetch>]
                          set up remote as a mirror to push to or fetch from

shun@DESKTOP-2I7DELB:/mnt/c/homework$ git remote add origin https://github.com/charanpo/homework.git
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git remote -v
origin  https://github.com/charanpo/homework.git (fetch)
origin  https://github.com/charanpo/homework.git (push)
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git status
On branch master
nothing to commit, working directory clean
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git add try.py
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git commit -m "second try"
On branch master
nothing to commit, working directory clean
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git add .
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git commit -m "second try"
[master 7f552c0] second try
 1 file changed, 1 insertion(+)
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git commit -m "second try"
On branch master
nothing to commit, working directory clean
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git push -u origin master
Username for 'https://github.com': charanpo
Password for 'https://charanpo@github.com':
Counting objects: 6, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (6/6), 455 bytes | 0 bytes/s, done.
Total 6 (delta 0), reused 0 (delta 0)
To https://github.com/charanpo/homework.git
 * [new branch]      master -> master
Branch master set up to track remote branch master from origin.
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git push -u origin master
Username for 'https://github.com':
Password for 'https://github.com':


remote: Anonymous access to charanpo/homework.git denied.
fatal: Authentication failed for 'https://github.com/charanpo/homework.git/'
shun@DESKTOP-2I7DELB:/mnt/c/homework$
shun@DESKTOP-2I7DELB:/mnt/c/homework$
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git checkout -b test-branch
Switched to a new branch 'test-branch'
shun@DESKTOP-2I7DELB:/mnt/c/homework$ git push -u origin test-branch
Username for 'https://github.com': charanpo
Password for 'https://charanpo@github.com':
Total 0 (delta 0), reused 0 (delta 0)
To https://github.com/charanpo/homework.git
 * [new branch]      test-branch -> test-branch
Branch test-branch set up to track remote branch test-branch from origin.
shun@DESKTOP-2I7DELB:/mnt/c/homework$









