# Security Operations Runbook

This runbook is an operational checklist for repositories owned by this account. It is guidance only: the presence of this file does not enable GitHub security features or prove that a repository is protected.

## 1. Repository onboarding

For each repository, record:
- Repository owner/name, visibility, default branch, and whether it is a fork or learning exercise
- Maintainers and least-privilege collaborator access
- Languages, package manifests, build/test commands, deployment targets, and data sensitivity
- Existing branch rules, Actions workflows, security policies, and open pull requests

Do not overwrite upstream learning exercises or fork-specific workflows with generic automation.

## 2. Required settings review

A repository administrator should inspect GitHub Settings and record evidence for:
- Private vulnerability reporting (where supported)
- Dependabot alerts and security updates
- Secret scanning and push protection (plan and repository eligibility may vary)
- Code scanning / CodeQL for supported languages
- Default-branch protection or repository rulesets
- Required pull-request reviews and required status checks
- Actions permissions, allowed actions, and workflow token permissions

Enable controls only after reviewing repository compatibility and the account's GitHub plan. Do not record a control as enabled without checking the live setting.

## 3. Pull request controls

- Work on a dedicated branch; do not commit directly to the default branch.
- Require review for security-sensitive changes.
- Review workflow changes, third-party Actions, permissions, and dependency updates.
- Prefer immutable Action commit SHAs for security-critical workflows.
- Set the minimum required GITHUB_TOKEN permissions per workflow/job.
- Never expose secrets to untrusted pull-request code or fork workflows.
- Do not auto-merge security-sensitive changes without a successful review and required checks.

## 4. Vulnerability and secret response

1. Triage privately; do not publish exploit details or exposed credentials.
2. Identify affected repositories, branches, releases, and deployment environments.
3. Revoke or rotate exposed credentials at the issuing provider immediately.
4. Preserve relevant logs and evidence without copying secrets into tickets or commits.
5. Assess impact, prepare a fix, and validate it with reproducible tests.
6. Coordinate disclosure with the reporter and publish an advisory only when appropriate.
7. Record remediation, affected versions, and follow-up prevention actions.

Removing a secret from the latest commit does not invalidate it. Consider history cleanup only as a separately reviewed operation; it is not part of routine remediation.

## 5. CI/CD and supply-chain controls

- Use supported runtimes and pin critical third-party Actions to full commit SHAs.
- Keep dependency manifests and lockfiles consistent.
- Use Dependabot or another reviewed update process for applicable ecosystems.
- Separate build, test, security analysis, and deployment permissions.
- Protect deployment environments with approvals where appropriate.
- Do not deploy from untrusted fork pull requests.
- Retain workflow logs and artifacts only as long as operationally necessary.

## 6. Evidence and status vocabulary

Use these labels in audit records:
- VERIFIED — inspected live configuration or successful run evidence is available.
- NOT VERIFIED — evidence is unavailable or permissions prevent inspection.
- NOT CONFIGURED — the setting was inspected and is absent/disabled.
- NOT APPLICABLE — the repository's purpose or ecosystem makes the control irrelevant, with rationale.
- REMEDIATION PROPOSED — a branch or pull request exists but is not merged.

A passing workflow does not prove that code scanning alerts are published, branch protection is enabled, or secrets are safe.

## 7. Review cadence

Review access, rulesets, Actions permissions, security alerts, dependency updates, and active maintainers at least quarterly and after ownership or architecture changes. Record the date, reviewer, repository, evidence, and outstanding exceptions.