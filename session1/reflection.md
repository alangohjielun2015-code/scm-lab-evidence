# Session 1 Reflection

## Q1. Why is a commit history useful when maintaining software?
A commit history provides a chronological record of who changed what, when, and why, which is essential for tracking down defects and understanding how the codebase evolved. For example, if a Markdown formatting error or broken link appeared in `session2/traceability-note.md`, I could inspect my commits—such as `5be06e7` ("Add traceability note template") and `85035e9` ("Update traceability note with actual repository details")—to pinpoint the exact revision that introduced the mistake and revert it safely. Clear commit messages save maintenance time by explaining the intent behind each update without requiring developers to guess.

## Q2. Explain the difference between Git and GitHub, using your two repositories as examples.
Git is a distributed version control tool installed locally on my computer that tracks file changes, manages branches, and records commits offline inside my local `scm-lab-evidence` folder. In contrast, GitHub is a cloud-based hosting platform built around Git that stores remote copies of repositories and adds collaboration features like Issues, Pull Requests, and automated workflows. For example, I used Git locally to stage and commit files in `scm-lab-evidence`, while I used GitHub's web interface to run the GitHub Skills exercise repository and manage pull request reviews online.

## Q3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing main directly. What risk does this reduce?
Working on a separate branch and merging through a pull request prevents unfinished, unverified, or broken changes from directly corrupting the stable `main` branch. It creates a controlled checkpoint where changes can be inspected, tested, and discussed before becoming part of the official project baseline. In team environments, this workflow also reduces the risk of accidental overwrites and ensures that all modifications meet quality standards prior to integration.

## Q4. State which of your commands changed only your computer and which changed GitHub.
Local repository commands such as `git init`, `git add`, `git commit`, `git switch`, and `git branch -d` changed only the files, staging area, and Git history stored on my local computer. Network synchronization commands—specifically `git push`—changed GitHub by uploading my local commits and branches to the remote repository online. Similarly, `git pull` communicated with GitHub to download merged remote changes, though it only modified the files on my local machine.
EOF


| Term | Your definition in one sentence |
|---|---|
| Repository | A storage location that contains all project files along with their complete revision history and metadata. |
| Working tree (working directory) | The local folder on your computer containing the actual checked-out files that you are currently viewing and editing. |
| Staging area (index) | An intermediate preparation area where modified files are gathered using `git add` before being saved into the next commit. |
| Commit | A permanent snapshot of staged changes recorded in the repository's history with a unique hash ID and descriptive message. |
| Branch | An independent line of development that allows you to work on features or fixes in isolation from the main codebase. |
| Merge | The operation of integrating changes and commit history from one branch into another branch. |
| Remote | A shared version of a repository hosted on a server or platform like GitHub for backup and collaboration. |
| Push / Pull / Clone | `Clone` downloads a remote repository to your computer for the first time, `Pull` fetches and merges remote updates into your local branch, and `Push` uploads your local commits to the remote repository. |
