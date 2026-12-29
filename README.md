# FreeSynergy Git

The versioning program: look at repositories, their branches and tags and their history. First step, not releasable: it only shows today; push, merge (fast-forward), tag and the ancestor question come when the module `git` serves them.

This repository is a program that is only a description: a manifest (`program.toml`), one fill of the manager template (`forms/git.fill.toml`), texts and packaging. It holds no code. The repositories are kept by the module `git` ([fs-module-git](https://github.com/FreeSynergy-Net/fs-module-git)) behind its host kinds (GitHub, local); git comes first, other version systems come later as further host kinds, never as code here. Registering repositories, their kinds and sources is the program `fs-repositories`.

- Needs: the module `git` 0.1.0 or newer.
- Sample data: none of its own; the module serves the fixed set `git.sample` (CHECKLIST.md).
- Design: [DESIGN.md](DESIGN.md). Open work: [CHECKLIST.md](CHECKLIST.md).
- Written with AI help (Claude).

Part of [FreeSynergy](https://github.com/FreeSynergy-Net).

Licence: Apache-2.0, see [LICENSE](LICENSE).
