# 1. Pull Request workflow

Pair: **DaRKkem** & **Pawnee33**
Sandbox repository: https://github.com/Pawnee33/DevOps-Culture-Git-collaboration

## PR 1 — Author: Pawnee33 / Reviewer: DaRKkem

**URL:** https://github.com/Pawnee33/DevOps-Culture-Git-collaboration/pull/1

Pawnee33 initialized the repository with a README on `main`, then opened a PR from the branch `setup/Readme` to fill in the **About** section.
During the review, I left a comment and requested changes to complete the About section content.
He pushed a fix commit on the same branch, I approved the PR, and he merged it into `main` and deleted the branch.

## PR 2 — Author: DaRKkem / Reviewer: Pawnee33

**URL:** https://github.com/Pawnee33/DevOps-Culture-Git-collaboration/pull/2

I created the branch `docs/authors-section` and added an **Authors** section to the README with my name.
Pawnee33 reviewed it and requested changes: he asked me to add him to the authors list.
I pushed the fix on the same branch and replied to his comment; he approved, then I merged into `main` and deleted the branch.
Along the way, my branch hit a merge conflict on `README.md` because it was created before PR 1 was merged — I resolved it by keeping both sections.
