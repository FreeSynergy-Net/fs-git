# Checklist: fs-git

These are the open items for this repo. Tick the line in the commit that does the work.

- [ ] FIRST STEP, NOT RELEASABLE: read only (repositories, refs, log). Before any release tag: push, merge (fast-forward), tag and the ancestor question as served words of the module `git`, each human started and shown with its refusal reason; create/register and delete of a repository stay in the program `fs-repositories`.
- [ ] The module `git` (repo fs-module-git) has no sheet (`commands.toml`) and no kinds as data yet: the words named in `forms/git.fill.toml` (`git.log`, `git.refs`, `git.push`, `git.merge-ff`, `git.tag`, `git.ancestor`) and the contract version `git@>=0.1.0, <0.2.0` are ASSUMPTIONS to check against the real sheet when it exists; the kind name `Repository` likewise.
- [ ] Samples: the fixed set `git.sample` is served by the module (card for fs-module-git: a few repositories with refs and a short log, CC0); the fill's `rows@^1.1.0` sample form is the people/screenshot pattern, check when the manager fill reader exists.
- [ ] A run of the fill reader on `forms/git.fill.toml` (condition of the first land row).
- [ ] The icon name `git`: check that the icon set has it; else choose another name before the first release.
- [ ] Other version systems (svn, older ones) arrive as host kinds of the module; this program shows what the module serves and needs no change for them except texts.
- [ ] An older triage said "no fs-git program"; the user's decision of 29.12. makes fs-git the versioning program and fs-repositories keeps the kinds and sources screens: the triage text is corrected to the decision of 29.12.
- [ ] The fill-reader run must show that the manager template shows NO action for a word the module does not serve (the fill names push, merge, tag and ancestor words today); and the word names are checked against the real sheet of the module when it exists.
- [ ] 30.12. The contract of the module `git` now names its sets: `git.read` (`ancestor`, `log`, `changed_paths`, `resolve`) and `git.act` (`push_branch` under `unreviewed/` only, `advance_fast_forward` with the expected old head, `tag_annotated`; no force, no delete, no merge word: the land is the fast-forward). The assumed names of `forms/git.fill.toml` (`git.push`, `git.merge-ff`, `git.tag`, `git.ancestor`) become these when the sheet of the module exists; the screens show the refusal codes `act-*` (raced, not-fast-forward, tag-exists, unconfirmed: stop and read) as stable words, never a sentence of the host.
