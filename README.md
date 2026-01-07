# github-and-git-tips
Below is a concise guide to the core Git commands you asked for, with what each command does, common options, and practical examples you can copy-paste.

git status
What it does

Shows the current state of the working directory and staging area: which files are modified, staged, untracked, or ready to commit.
Examples

bash
# show concise status
git status

# show more detailed info (e.g., modified lines in working tree)
git status --short
Typical output (short mode)

Code
 M modified-file.txt      # modified but not staged
A  added-file.txt         # staged for commit
?? new-file.txt           # untracked file
Notes

Use this frequently to see what Git will commit.
git init
What it does

Creates a new local Git repository (initializes .git directory) in the current folder.
Examples

bash
# create a new repository in the current directory
mkdir my-project
cd my-project
git init

# initialize and make initial commit
echo "# My Project" > README.md
git add README.md
git commit -m "Initial commit"
To connect to a remote after init:

bash
git remote add origin https://github.com/username/repo.git
git push -u origin main   # push local main to remote and set upstream
Notes

If you already have a repo on GitHub, you can clone it instead (see git clone).
Newer Git defaults to branch name main; you can create whichever initial branch you like.
git clone
What it does

Copies a remote repository to your machine (creates a local copy and sets up origin remote).
Examples

bash
# clone default branch (usually main or master)
git clone https://github.com/owner/repo.git

# clone into a specific directory
git clone https://github.com/owner/repo.git my-local-dir

# clone only the last N commits (shallow clone)
git clone --depth 1 https://github.com/owner/repo.git

# clone a specific branch
git clone --branch feature-branch https://github.com/owner/repo.git
Notes

After cloning, origin is set as the default remote; git remote -v shows remotes.
git add
What it does

Moves changes from the working directory into the staging area (index) so they are included in the next commit.
Examples

bash
# stage a single file
git add file.txt

# stage all changed and new files in current directory (but not deleted ones unless tracked)
git add .

# stage all changes, including removals
git add -A

# interactively stage parts of files (patch mode)
git add -p
Notes

Staging lets you craft commits containing exactly the changes you want.
git commit
What it does

Records the staged snapshot (index) into the repository history as a new commit.
Examples

bash
# commit with a message
git commit -m "Add login feature"

# commit and open editor for full message
git commit

# commit all tracked changes without explicit git add (stages modifications to tracked files)
git commit -a -m "Update config"

# amend previous commit (use cautiously if already pushed)
git commit --amend -m "Fix typo in previous commit message"
Notes

Keep commit messages short and descriptive; one-line subject then optional body.
Avoid amending or rewriting commits that you've already pushed/shared unless you understand how to coordinate with collaborators.
git push
What it does

Uploads local commits to a remote repository (syncs branch commits from local to remote).
Examples

bash
# push current branch to origin (remote)
git push origin main

# set remote upstream and push (first push of a new branch)
git push -u origin feature-branch

# force push (overwrites remote branch — use with extreme caution)
git push --force-with-lease origin feature-branch
Notes

If you push a branch for the first time, use -u to set upstream so future git push works without extra args.
Prefer --force-with-lease over --force because it avoids unintentionally clobbering others' changes.
Authentication (SSH keys or token) is required for writing to remotes.
git pull
What it does

Fetches commits from a remote and integrates them into the current branch. By default it does git fetch then git merge (result can be a fast-forward or merge commit).
Examples

bash
# fetch and merge remote changes for current branch
git pull origin main

# fetch and rebase local commits on top of remote (keeps linear history)
git pull --rebase origin main

# equivalent two-step form (more control)
git fetch origin
git merge origin/main
# or
git rebase origin/main
Notes

git pull = git fetch + git merge by default.
Using --rebase avoids merge commits and is often preferred for feature branches.
If there are conflicting changes, Git will pause the pull and ask you to resolve conflicts, then git add the resolved files and git rebase --continue or git commit depending on the strategy.
Quick example workflow (putting it all together)

bash
# start from a remote repo (clone)
git clone https://github.com/you/repo.git
cd repo

# create a feature branch
git checkout -b feature-xyz

# make edits, check status
git status

# stage and commit changes
git add file1.py file2.py
git commit -m "Implement feature XYZ"

# ensure your branch is up-to-date before pushing
git pull --rebase origin main

# push branch to remote and set upstream
git push -u origin feature-xyz

# later, update local main
git checkout main
git pull origin main
