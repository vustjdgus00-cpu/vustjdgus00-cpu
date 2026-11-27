# Windows and macOS GitHub workflow

This workflow keeps the repository as the shared source of truth. Do not edit the same files on both computers before syncing.

## 1. Create the local workspace

Create a Projects folder on the Desktop on each computer.

**Windows PowerShell**
~~~powershell
New-Item -ItemType Directory -Force "$HOME\Desktop\Projects"
Set-Location "$HOME\Desktop\Projects"
~~~

**macOS Terminal**
~~~bash
mkdir -p "$HOME/Desktop/Projects"
cd "$HOME/Desktop/Projects"
~~~

Clone once per computer:

~~~bash
git clone https://github.com/vustjdgus00-cpu/REPOSITORY.git
cd REPOSITORY
git status
~~~

Private repositories require GitHub authentication and access. Never place a token in a command, URL, or project file; use Git Credential Manager, GitHub CLI, or SSH keys configured locally.

## 2. Start each work session

~~~bash
git switch main
git pull --ff-only
git status
~~~

Create a short-lived branch for larger changes:

~~~bash
git switch -c docs/readme-refresh
~~~

## 3. Python environment

**Windows**
~~~powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
~~~

If PowerShell blocks activation, use .venv\Scripts\python.exe -m pip ... without changing system execution policy.

**macOS**
~~~bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
~~~

Use requirements.txt to record tested direct dependencies; use a lock file or pip freeze only when the project needs exact reproducibility. Rebuild .venv separately on each OS; do not sync virtual environments.

## 4. Save and sync

~~~bash
git status
git add README.md src/ notebooks/
git diff --cached
git commit -m "Add reproducible analysis workflow"
git push -u origin HEAD
~~~

Open a pull request for review when working on a branch; merge only after checking the diff, data rights, and any application-specific requirements. For a simple solo README change, a direct commit to main can be appropriate.

## 5. Finish on one computer, continue on the other

Push all intended commits, then on the second computer:

~~~bash
git switch main
git pull --ff-only
~~~

If Git reports local changes, inspect them before pulling. Commit or stash only changes you understand. Do not use reset --hard, force push, or delete/recreate a repository to resolve a routine sync issue.

## 6. New project checklist

1. Create $HOME/Desktop/Projects/project-name and initialize a repository.
2. Choose public or private based on data, team rights, competition rules, and credentials. Default to private until checked.
3. Add a project-specific README, .gitignore, and dependency declaration before the first commit.
4. Keep raw datasets out of Git unless the license explicitly permits redistribution; document acquisition steps and checksums instead.
5. Inspect git status and git diff --cached; scan for .env, tokens, personal data, and large files before pushing.
6. Push a branch first for consequential changes. Keep original files and a backup until the new version is reviewed.
7. Record OS, Python version, data version, and reproducibility caveats in the README.

## 7. Baseline Python .gitignore

~~~gitignore
.venv/
venv/
__pycache__/
*.py[cod]
.ipynb_checkpoints/
.env
.env.*
!.env.example
.DS_Store
Thumbs.db
.vscode/
.idea/
.pytest_cache/
.mypy_cache/
.coverage
htmlcov/
data/raw/
~~~

If a dataset is authorized for public release, document provenance and license and add only the approved files. A .gitignore does not remove files already tracked by Git.
