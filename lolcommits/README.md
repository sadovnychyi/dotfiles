# Lolcommits hook

Installs a `post-commit` hook with linked-worktree support. Captures are
synchronous for non-interactive callers and retain the configured lolcommits
behavior in a terminal.

New repositories initialized or cloned with `.gitconfig` receive this hook
automatically via `init.templateDir` (`git-template/hooks/post-commit`).

To install or update the hook in an existing repository, run from this checkout:

```sh
lolcommits/install
```

Or provide a repository path:

```sh
lolcommits/install /path/to/repository
```

The installer follows Git's shared hooks path, so installing from the primary
checkout or any linked worktree has the same result. Existing hook content is
preserved; reinstalling replaces only the managed lolcommits block.
