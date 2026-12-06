# AGENTS.md

Rules for any agent working in this repository. They apply to LoopWorkspace and to every submodule in it.

## What this is

A personal fork of the Loop automated insulin delivery app. LoopWorkspace is the umbrella repo: it pins each component as a git submodule and holds the Xcode workspace that builds the app.

Code here doses insulin. A bug can hurt the person using it. Prefer small, reviewable changes, never guess at dosing, units or timing logic, and ask when a change touches them and the intent is unclear.

Pod communication throttling comes first: no change may add pod communication outside the pod communication interval. See `docs/adr/0001-pod-communication-throttling.md`. Domain terms are in `GLOSSARY.md`; decisions in `docs/adr/`.

## Repository layout

| Path | Repo | Owner |
|---|---|---|
| `.` | LoopWorkspace | `michael-prinz-org/LoopWorkspace` |
| `Loop/` | Loop app | `michael-prinz-org/Loop` |
| `LoopKit/` | LoopKit | `michael-prinz-org/LoopKit` |
| `OmnipodKit/` | OmnipodKit | `michael-prinz-org/OmnipodKit` |
| other submodules | upstream LoopKit and others | not ours: do not change |

Work only in `Loop/`, `LoopKit/` and `OmnipodKit/` (and LoopWorkspace itself). The remote of these four must stay `git@github.com:michael-prinz-org/<repo>.git`; never point them anywhere else.

A submodule may have its own `AGENTS.md` with rules for that repo only. Those add to this file.

## Git workflow with submodules

Each submodule is a full git repo. Run git commands inside the submodule for changes to its code.

1. **Before editing a submodule**, check it is on a branch (`git status`). After `git submodule update` it is on a detached HEAD; commits made there belong to no branch. Check out the right branch first.
2. **Commit in the submodule**, then push it to its `michael-prinz-org` remote.
3. **Then commit the new submodule pointer in LoopWorkspace** (`git add <submodule>`), and push LoopWorkspace.

Always push the submodule before LoopWorkspace, or LoopWorkspace points at a commit that does not exist on GitHub.

A feature often spans several repos. Keep branch names aligned across them, and mention in each commit message which other repos are part of the change.

Commit or push only when the user asks.

## Building and testing

There is no local build: the only machine is Windows, with no Xcode or Swift toolchain. Do not run `xcodebuild` or `swift`. The app builds and its tests run only on GitHub Actions in LoopWorkspace: `build_loop.yml` builds, `test_loop.yml` runs LoopTests, LoopKitTests and OmniTests. Neither runs on push (both start by hand; `build_loop.yml` also runs on a weekly schedule), so after a change say that it is unbuilt and untested and which workflow would check it.
