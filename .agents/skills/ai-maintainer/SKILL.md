---
name: ai-maintainer
description: Run AI Maintainer, fix clear maintenance issues, or preview a run.
---

# AI Maintainer

Use the installed `ai-maintainer` executable, or `./ai-maintainer` from this checkout. Consult the [CLI options](../../../README.md#options) for available controls.

## Scope

By default, discover GitHub checkouts under `~/src` whose `origin` owner is `andornaut` or `biniambekele`. Stop at each checkout root and deduplicate by GitHub `origin`. Use GitHub's archive and fork status to include only non-archived, non-fork repositories. Report any repository whose status cannot be verified. Use an explicitly requested scope in place of the default. Respect repository ownership restrictions and write permissions for changes.

## Run

The CLI accepts a checkout directly as `--base-dir`, or scans the immediate child repositories of a directory. When batching by parent, pass `--exclude` for any checkout outside the selected scope. `--limit` counts repositories changed. It does not select a target.

Default to a live maintenance run with normal progress output. Keep an explicitly
read-only review read-only. Apply fixes only where the operator has authorized
writes and the repository's ownership rules allow them.

Check for local changes or a diverged default branch before running the CLI, which can pull. Skip those checkouts. Start with `--no-update-dependencies --no-merge-dependabot --no-push` so the CLI can pull and check current CI while each proposed change is reviewed before it is made. For a requested preview, pass `--dry-run --verbose`.

## Fix vs ask

A live run includes following up on failed checks and actionable warnings. Capture the failing phase and a short, sanitized diagnostic for each affected repository. Wait for the CLI to finish with that checkout before working on it.

**Fix without asking** when an established convention determines the repair and
it preserves project behavior. Apply and verify these fixes before reporting results.
For AI Maintainer, the problem must be verified and the fix must be small and reversible. Preserve interfaces, dependency versions, deployment configuration, and verification coverage.

- If a native Git hook lacks dependencies, use the declared runtime and existing lockfile, then retry with the hook enabled. For a temporary failure, verify that it cleared before retrying just the affected repository once.
- Reproduce defective checks in the project's normal isolated gate. Run `make check` after a fix, publish under the project's normal rules, and verify CI on the exact published commit.

**Ask** about changes to enforcement, security settings, runtime floors, or
dependency compatibility that requires a policy choice. Include the existing
peer configurations and the recommended option. When running in a subagent,
return those decisions to the caller for prompting.

Prompt for a decision when evidence is incomplete, reasonable fixes have different tradeoffs, or a change affects behavior, versions, settings, PRs, branches, or deployment. Continue independent clear fixes while waiting. Preserve ownership holds and broker restrictions. Stop retrying when a failure recurs without new evidence.

## Verify

Report skipped repositories and incomplete lookups separately from successful results. For pushed changes, verify CI against the exact commit.

Report completed repairs, checks that ran, and unresolved failures.
