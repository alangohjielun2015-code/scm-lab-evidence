# Session 2 Reflection

## Q1: How do Issues and pull requests together support change control?
Issues and pull requests create a structured, traceable lifecycle for every modification in a repository. An Issue formally documents the requirement, reason, and acceptance criteria before any work begins, ensuring changes are authorized and scoped. A pull request then links the actual code or document edits to that Issue (using keywords like `Closes #1`), providing a checkpoint for inspection, discussion, and automated status updates upon merging.

## Q2: Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
The conflict in Part 4 happened because two different branches modified the exact same lines of the same file independently, preventing Git from automatically determining which version to keep. A team can reduce such conflicts by pulling updates from `main` frequently, keeping feature branches short-lived, and dividing tasks so developers avoid editing the same file sections simultaneously. Clear communication and modular file structures also minimize overlapping edits.

## Q3: What would be lost if people merged straight into main without a pull request?
If developers merged straight into `main` without pull requests, the team would lose its primary quality gate for peer review and automated testing before changes reach the shared baseline. Broken code, formatting errors, or incomplete work could directly disrupt everyone else's work. Additionally, the repository would lose valuable audit trails, discussion history, and explicit links connecting commits back to approved Issues.
EOF