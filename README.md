# Omabook workspace

The main workspace for developing Omabook and its plugins, and the planning workspace for [Omabook](https://github.com/jellespijker/omabook),
the ebook library and reader for Omarchy, and its
[Storyteller plugin](https://github.com/jellespijker/omabook-storyteller), the
[notebook plugin](https://github.com/jellespijker/omabook-notebooks), the
[barbarian unit converter](https://github.com/jellespijker/omabook-barbarian-units), the
[webhook plugin](https://github.com/jellespijker/omabook-webhooks), the
[Home Assistant integration](https://github.com/jellespijker/omabook-homeassistant) and
[shelfkit](https://github.com/jellespijker/shelfkit), the parts Omabook shares with another app.
[Omaspin](https://github.com/jellespijker/omaspin), that other app, is on the same board (alias `spin`).
It holds the shared Kanban board configuration (`.herdr-kanban.toml`) for all
the repositories; the code lives in each repository.

## Set up

```bash
gh repo clone jellespijker/omabook-workspace && cd omabook-workspace
herdr-kanban sync-repos     # clones omabook and its plugins here
herdr-kanban board          # the board: Triage, Ready, In Progress, Review, Done
```

Tickets are named by repository: `omabook#12`, `storyteller#3`. A ticket is
worked on in its own worktree, which can read the other repository under
`.siblings/`. A ticket lands on `main` only after that repository's tests pass.

## Labels and milestones

Every ticket carries one `type:*` and at least one `domain:*` label and a project `Priority`
(`P0`–`P3`); the facets live in `.herdr-kanban.toml` and `herdr-kanban sync-labels --cwd <repo>`
provisions them. Milestones are release versions: Omabook `0.1.6`, `0.1.7`; Storyteller
`1.3`, `1.4`. Agents: see [AGENTS.md](AGENTS.md).

## Packaging

Omabook's recipe for Omarchy is reviewed in [omacom/omarchy-pkgs#2779](https://github.com/omacom/omarchy-pkgs/pull/2779),
from the `omabook` branch of the fork `jellespijker/omarchy-pkgs`; Omabook's own
`packaging/omarchy-pkgs/PKGBUILD` is the copy its release checks read. Omabook is not on the AUR.

On each Omabook release, after the `v<version>` tag's release workflow has passed, update the
pull request from a clone of the fork:

1. `git clone -b omabook https://github.com/jellespijker/omarchy-pkgs.git` and go to `pkgbuilds/omabook/`.
2. Set `pkgver`, `pkgrel=1` and `_shelfkit`: the commit the tag's `external/shelfkit` submodule pins
   (`git ls-tree v<version> external/shelfkit` in Omabook). Omabook's `packaging/omarchy-pkgs/PKGBUILD`
   at the tag has the kit's `source` entry and the `prepare()` that moves it into place; GitHub's
   tarball of a tag leaves the submodule empty, so a recipe without the kit's source does not build.
3. `updpkgsums`, `makepkg --verifysource`, commit `omabook: update to <version>`, push to `omabook`.

## Building

On a machine with little memory, build with `bin/build` in `omabook/` (it
limits the parallel jobs) and run one build at a time.
