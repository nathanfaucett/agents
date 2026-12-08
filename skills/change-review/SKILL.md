---
name: change-review
description: Reviews MRs/PRs/patches from relevant technical perspectives, reports findings with clear fixes.
disable-model-invocation: true
---

# Change Review

## Workflow

1. Inspect the diff and relevant code.
2. Select perspectives; default to code/QA, design, architecture, and security.
3. Run one parallel subagent per perspective; never invoke repository-defined agents.
4. Verify, deduplicate, and prioritize findings.
5. Report with `references/review-workflow.md`; use `references/subagent-prompts.md` for prompts.

Without a target, compare the branch with the default branch.

## Rules

- Report correctness, security, data, runtime, deployment, and critical-test risks first.
- Findings need a project-relative location, evidence, impact, and a clear fix when available.
- Design findings require a concrete simpler path, and verify the change's intent aligns with the project's overall goals; otherwise, use Open Questions for missing or misaligned intent.
- Omit unverified concerns, empty sections, and cosmetic comments.
- Check if the change is fixing the root cause of a problem or just a symptom; if the latter, report the root cause and suggest a fix.

## Use when

- Reviewing a PR, branch, commit range, or patch before merge.
- Reviewing risky security, architecture, UX, QA, performance, data, or deployment changes.

## Don't use when

- Fixing code or tests, checking builds, or reviewing only style.
