• Pull latest changes before starting work
git pull

• Check current branch
git branch

• List all remote and local branches
git branch -a

• Switch to main branch
git checkout main

• Switch to dev branch
git checkout dev

• Fetch all latest updates from remote
git fetch --all

• If remote has changes but local code is old
git fetch --all
git pull origin main

• Check local file changes
git status

• Save local changes temporarily (safe)
git stash

• Apply saved local changes back
git stash pop

• Discard local changes and sync with remote (use carefully)
git reset --hard origin/main

• Add files for commit
git add .

• Commit local changes
git commit -m "clear change message"

• Push changes to remote branch
git push origin branch-name

• Create new feature branch
git checkout -b feature/short-name

• Check recent commit history
git log --oneline -5

• If teammate changes not visible
Ask them to push
git pull

• If pushed to wrong branch
Stop work
Inform maintainer
Do not force push

• Daily team rule (DevOps-1 / DevOps-2)
Pull → Work → Commit → Push → PR
Never push directly to main