---
name: ai-maintainer
description: Run the ai-maintainer CLI over the owned GitHub checkouts, follow up on its failures and warnings, or preview a run. Use when asked to maintain the repositories, check their CI, or fix what a maintenance run reported. Not for developing the CLI itself.
---

# AI Maintainer

Run the installed `ai-maintainer`, or `./ai-maintainer` from this checkout. The [README](../../../README.md) describes what a run does and its [options](../../../README.md#options). This skill sets the default scope and which repairs need a decision.

## Scope

Use the scope the user names. Otherwise use every repository that this lists:

```bash
ai-maintainer --list-repos --base-dir ~/src
```

The listing stops at the first repository whose GitHub metadata it cannot read. Report that repository, then list again with `--exclude` for it.

The listing gives GitHub names, and a run takes paths. Point `--base-dir` at one checkout, or at the directory holding them. A run over a directory covers every checkout directly inside it, including forks, so pass `--exclude NAME` for each one outside the scope. Here `NAME` is the checkout's directory name, not `OWNER/NAME`. A run always skips `ai-maintainer` itself.

Exclude each checkout whose default branch has diverged from its remote, because a run uses plain `git pull`, which can create a merge commit. The CLI itself skips a checkout with uncommitted changes.

## Run

Use the first mode that matches the request:

- **Preview:** run with `--dry-run --verbose` and stop at the report. A preview does not pull, so its CI results are for the local commit.
- **Inspection**, for a request to check without changing anything on GitHub. It pulls each checkout and reports its CI without updating, merging, fixing or pushing:

  ```bash
  ai-maintainer --no-update-dependencies --no-merge-dependabot --no-push --base-dir DIR
  ```

- **Full run**, the default. The CLI's own agent updates dependencies and fixes failures, and the CLI merges verified Dependabot PRs and pushes, all without review:

  ```bash
  ai-maintainer --base-dir DIR
  ```

After a full run, follow up on each failed check and actionable warning as below. Wait until the CLI has finished with a checkout before working in it. After a preview or inspection, report the findings without fixing them unless the user asks.

## Fix or ask

These rules cover the session's own follow-up work, not the changes a full run makes.

Follow each repository's own instructions and ownership rules, and leave uncommitted changes and diverged branches alone.

**Fix without asking** when the problem is verified, an established convention determines the repair, and the change is small, reversible and preserves behavior, interfaces, dependency versions, deployment configuration and verification coverage.

- If a Git hook lacks dependencies, install them with the declared runtime and existing lockfile, then retry with the hook enabled.
- If a failure was temporary, verify that it cleared, then retry the affected repository once.
- Reproduce a failing check with the project's `make check`, and run it again after the fix.

**Ask** when evidence is incomplete, when reasonable fixes have different tradeoffs, or when a change affects behavior, versions, runtime floors, enforcement, security settings, PRs, branches or deployment. Give the options, how peer repositories are configured, and a recommendation. A subagent returns these decisions to its caller. Continue independent clear fixes while waiting.

Stop retrying when a failure recurs without new evidence.

## Report

- Repairs made, the checks that ran, and the CI result for each exact pushed commit.
- Unresolved failures, with the failing phase and a short diagnostic free of secrets.
- Skipped repositories and failed lookups, separately from successful results.
