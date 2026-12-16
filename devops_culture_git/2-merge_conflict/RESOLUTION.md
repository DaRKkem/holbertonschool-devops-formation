# Merge conflict resolution

## What happened
Running `git merge feature/dark-mode` from `feature/scale-up` produced a conflict in `config.yml`:

```text
<<<<<<< HEAD
version: 1.1.0
=======
version: 2.0.0
>>>>>>> feature/dark-mode
```

## Which line was in conflict, and why only that one
Only the `version` line conflicted. Both branches changed that **same line** from the common base (`1.0.0`): `feature/scale-up` set it to `1.1.0`, `feature/dark-mode` set it to `2.0.0`. Git cannot guess which value is right, so it asks a human.

The other changes merged automatically:
- `replicas: 4` was changed only on `feature/scale-up`;
- `feature_dark_mode: true` was changed only on `feature/dark-mode`.

Git compares each branch to the common ancestor (three-way merge). When only one side touched a line, Git simply takes that side. A conflict only happens when **both sides modify the same lines (or adjacent lines) differently**.

## My choice
I kept both features and settled the version at `2.0.0`:

```yaml
version: 2.0.0
replicas: 4
feature_dark_mode: true
```

`2.0.0` is the higher version and reflects the combined release (scale-up + dark mode). I removed all conflict markers, checked the file, then completed the merge commit.

## Why small, focused changes reduce conflicts
- A small change touches fewer lines, so the chance that two people edit the same line is lower.
- Short-lived branches merged often (GitHub Flow / trunk-based development) diverge less from `main`.
- A focused change is easier to review and, when a conflict does happen, easier to understand and resolve.
- Shared hot spots such as a version number are best changed in one dedicated place or step (e.g. at release time) rather than in every feature branch.
