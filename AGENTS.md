Commits and PR titles use Conventional Commits: `type(scope): subject`.

`main` is protected: no direct pushes or force pushes; changes go through a PR on a branch and are squash-merged.

After a PR from this repository is squash-merged into `main`, clean up its source branch locally and on the remote. Delete each copy only if its current tip matches the head commit recorded for the merged PR.
