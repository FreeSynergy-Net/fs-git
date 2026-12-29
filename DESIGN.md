# FreeSynergy Git - design

Status: first step, not releasable. What is not built says so (CHECKLIST.md).

## What it is
The versioning program (git first; svn and older systems only as later add-ons through host kinds). A pure description: `program.toml`, `forms/git.fill.toml` (a fill of the manager template of fs-forms), `texts/`, `packaging/`. No code, no own types, no copies.

## What it shows
- ONE frontend with the pages of the versioning: the list of repositories, the chosen one with its refs (branches, tags) and its log.
- Push, merge (fast-forward), tag and the ancestor question: words of the module `git`, shown as "not available yet" until the module serves them. Every one is human started; the module owns the floor (no run, no AI seat acts for a person).

## Where the data lives
In the module `git` (repo fs-module-git) behind its host kinds `fs-git-host-github` and `fs-git-host-local`. This program stores nothing and reads no file at run time.

## Place of each part
| Part | Owner |
|---|---|
| Repository, ref, commit, push, merge, tag, ancestor | module `git` and its host kinds |
| Registering repositories, kinds, sources, trust | module `repositories` and the program `fs-repositories` |
| List and detail blocks, empty state, menus, help | the manager template of fs-forms |
| This program | the choice of the module, the words around it |
