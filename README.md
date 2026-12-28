# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset used across my
repositories, so dependency policy lives in one place instead of being copied
per repo.

## Usage

In a repository's `renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>austek/renovate-config"]
}
```

Add repository-specific rules alongside the `extends`. Anything that could
publish an artifact belongs there, not here.

## What the preset sets

- `schedule:weekly` (Monday before 4am). `prHourlyLimit` and
  `prConcurrentLimit` cap the volume. Non-major, major and first-party updates
  automerge once checks pass. Vulnerability fixes bypass the schedule.
- A Dependency Dashboard issue in each repository. Ticking an update there
  creates its PR on the next run, ahead of the schedule and
  `minimumReleaseAge`.
- A 7-day `minimumReleaseAge`, so a compromised release has time to be yanked
  before it is proposed. Vulnerability fixes bypass this.
- `semanticCommits` with everything defaulting to `chore`. `config:recommended`
  maps `depType: dependencies` to `fix`, which in a release-on-commit-type
  repository publishes an artifact — so releasing is opt-in.
- Two groups: `non-major dependencies` (minor, patch, digest, pin) and
  `major dependencies`. A failing non-major bump holds the whole group until
  fixed or ignored.
- Major updates open no PR until someone ticks their group on the Dependency
  Dashboard, because they often need code changes. This includes majors of the
  first-party packages below. One tick covers the whole group, and a major that
  appears while the group's PR is open joins it without another tick.
  Vulnerability fixes need no tick, even when the fix is a major.
- Each dependency jumps straight to its latest major instead of stepping
  through every intermediate one.
- ZirekHQ, hominux and compress4j bumps automerge and group into one
  `first-party artifacts` PR. They skip the seven-day `minimumReleaseAge` and the
  weekly window, and carry a higher `prPriority` so they open first under the PR
  limits. Renovate opens a PR and enables native auto-merge
  (`platformAutomerge: true`), so it merges once checks pass and any required
  review is given. Each consuming repository must mark every status check that
  should block a merge as required in its branch protection or ruleset. GitHub
  waits only for required checks, so an optional check that fails does not block
  auto-merge. Without a required check, GitHub can merge before checks finish or
  after they fail.
  The Renovate app must be a ruleset bypass actor on any repo that requires
  reviews, or its PRs wait for a human approval. In practice native auto-merge
  does not use that bypass: an unapproved PR merges only when a later Renovate
  run merges it directly, often hours after its checks pass. `automergeType: branch`
  (direct push, no PR) was tried first but stalls forever on any repo whose
  base branch requires PR reviews or `pull_request`-triggered status checks,
  since those checks never fire without a PR to attach to.
- `ZirekHQ/.github` and `hominux/.github` are the exception. They change often,
  and each change would open a PR in every consumer, so their non-major updates
  join the weekly `non-major dependencies` PR. They still skip
  `minimumReleaseAge`. While that PR is open, Renovate adds new updates to it at
  any time. Tick the group on the Dependency Dashboard to open it early.
- `lockFileMaintenance` runs in the weekly window and automerges once checks pass, so
  transitive/lockfile versions don't rot between direct-dependency bumps.
  Renovate's vulnerability alerts only cover extracted (declared) packages, so
  this is the only path that moves a vulnerable transitive crate.
- GitHub Actions are pinned to a digest (`helpers:pinGitHubActionDigestsToSemver`).
  A version update writes a full `vX.Y.Z` comment, and a rule accepts `vX` and
  `vX.Y` comments as current values so those pins get version updates too. Existing
  pins are not migrated until they next update, and an initial pin may keep the
  tag it was created from. A floating comment such as `v8.5` goes stale when the
  tag moves, and zizmor then flags the pin as mismatched.
- The `pre-commit` manager is on, so hook `rev`s in `.pre-commit-config.yaml`
  get bumped like any other dependency. Renovate leaves it off by default.
- `pip_requirements` matches any `requirements*.txt`, including multi-part names
  like `requirements-test-e2e.txt` that the default pattern skips.
- The `ghcr.io/zizmorcore/zizmor` image is in `ignoreDeps`. Workflows must not
  set the `version:` input of `zizmorcore/zizmor-action`; the action then runs
  the zizmor version bundled with its own release. Bumping the image
  separately opened PRs naming a version the pinned action had no lock for.

## What it deliberately leaves out

Runtime dependency lists and anything that re-enables `fix`. Those must be
enumerated exactly, in the repository that publishes, because a stray pattern
match ships a release.
