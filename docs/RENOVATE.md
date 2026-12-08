# Renovate: rules for dependency PRs

Applies to this repository. Read it before merging a Renovate PR; it applies to people and AI agents alike. The configuration itself is [`renovate.json`](../renovate.json).

> [!NOTE]
> A merge to `main` does not ship anything. The extension is published to the Visual Studio Marketplace and Open VSX only when a GitHub release is published ([`release.yml`](../.github/workflows/release.yml)).

## Tiers

| Tier | Updates | Who merges | Condition |
| --- | --- | --- | --- |
| A | none at the moment (`renovate.json` has no `automerge`) | Renovate | would need a config change and the owner's go |
| B | minor, patch and grouped updates (`devDependencies`, `react-stack`, `vscode`) | Claude or the owner | CI green, review clean (checklist below) |
| C | majors with breaking changes, anything touching `engines.vscode` beyond the `@types/vscode` group, security-relevant default changes, anything unclear | the owner | Claude prepares the PR (fixes, notes) and asks |

Majors without breaking changes that need manual work may be merged under tier B once CI is green and the changelog has been read. Dependency upgrades proposed by Renovate are covered by these tiers; the sign-off rule in [`.github/copilot-instructions.md`](../.github/copilot-instructions.md) applies to dependencies an agent adds or upgrades on its own initiative.

## Checklist for tier B

1. CI is green: `typecheck` and `test-and-build` ([`ci.yml`](../.github/workflows/ci.yml)). The ruleset does not require them, so check by hand.
2. The diff only touches `package.json`, `package-lock.json` and, for the `vscode` group, `engines.vscode`. Anything else is a warning sign.
3. Read the release notes between the old and the new version: breaking changes, removed APIs, changed Node or VS Code requirements, security notes.
4. For `ckeditor5`, `mermaid`, `marked` and the React stack: these end up in the webview bundle, so also check that `npm run build:prod` in CI succeeded.
5. Squash-merge with the Renovate title (Conventional Commits).
6. In doubt: do not merge, ask the owner.

## Red CI

Find the cause and fix it on the Renovate branch. Never skip or disable a test. Merge `main` into the branch on conflicts; never rewrite history.

## Known limits

- CI is not a required check (ruleset `Protected` only blocks deletion and force-push), so a red PR can be merged by hand.
- Digest-only updates of GitHub Actions are disabled; Actions move with their releases only.
- Packages younger than one day are not proposed (`minimumReleaseAge`).
- Nothing is tested inside a real VS Code window before release; the extension tests run in `@vscode/test-electron` in CI.
