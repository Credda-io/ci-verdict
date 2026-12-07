## What changed

## Why

Jira: EN-

## How it was tested

<!-- The exact commands you ran and what they printed. Say what you did not run, and why. -->

## Risk and rollback

<!-- What could break, who would notice, and how to undo it. -->

## Checklist

- [ ] No secrets: `gitleaks git . --no-banner --redact` is clean.
- [ ] Every number follows credda-honest-figures: read off a committed artifact, with its denominator and date.
- [ ] No `.github/` changes, unless this pull request intends them and says so.

## Repo checks (ci-verdict)

- [ ] `npm run check` passes on Node 20, 22 and 24.
- [ ] No module in `src/` names a specifier that is not a relative path inside `src/`, not even a Node builtin.
- [ ] Nothing gained a way to say "approved": `classifyFailingStep` and `classifyFailureLog` still return `CiRejection | null`.
- [ ] Nothing throws, and no payload text is interpolated into an `explanation`.
- [ ] A new layer-2 pattern names a resource the repository does not control, is anchored and literal, and has a test that fails without it.
