# Public Repository Classification & Baseline Audit

**Owner:** `msdshopfinds12-spec`  
**Audit date:** 2026-12-02  
**Scope:** Public repositories only; default branch `main`; Git tree inventory.  
**Method:** Read-only GitHub repository metadata and recursive Git tree inspection. This is a structural inventory, not a full code, dependency, secret, workflow-permission, or runtime security assessment.

## Executive summary

The account currently has **17 public repositories** and **24 private repositories** in the observed inventory (41 total). Public/private visibility is already separated at the repository level. No visibility, ownership, transfer, organization, branch-protection, ruleset, Actions, or security-setting changes were made during this audit.

The public repositories fall into four operating classes. They should not all receive identical workflow or policy changes.

## Public repository classification

| Class | Repositories | Recommended treatment |
|---|---|---|
| First-party public projects | `-msd-digital-finds`, `Open-ai`, `Detectiverx` | Apply the public-project baseline: clear README, SECURITY.md, contribution policy where relevant, CI, dependency hygiene, and code scanning appropriate to the actual languages. Review each PR independently. |
| Central governance | `.github` | Maintain reusable default community-health guidance and the account-level engineering architecture. Do not put private repository names, private system details, credentials, or internal topology here. |
| Learning / educational exercises | `skills-getting-started-with-github-copilot`, `skills-customize-your-github-copilot-experience`, `skills-integrate-mcp-with-copilot`, `skills-build-applications-w-copilot-agent-mode`, `skills-agentic-workflows-that-read-the-room`, `skills-agent-orchestration-build-your-ai-dream-team`, `skills-hello-github-actions`, `skills-introduction-to-codeql`, `skills-migrate-ado-repository`, `skills-github-pages`, `introduction-to-github` | Preserve lesson files and exercise workflows. Do not bulk-replace workflow YAML, README instructions, or starter files. Review upstream/fork status before proposing changes. |
| Upstream / example collections | `explore`, `examples` | Treat as upstream-derived/fork/template material. Preserve upstream workflows and contribution structure. Use isolated branches for any local customizations and verify upstream synchronization before changing shared files. |

## Structural observations from the default-branch tree inventory

### First-party public projects

- `-msd-digital-finds`: tree contains 3 paths; observed top-level content includes README.md. No repository-local `.github/workflows/` or `.github/dependabot.yml` was present in the inspected tree.
- `Open-ai`: tree contains 3 paths; observed top-level content includes README.md. No repository-local `.github/workflows/` or `.github/dependabot.yml` was present in the inspected tree.
- `Detectiverx`: tree contains 6 paths; CodeQL workflow exists at `.github/workflows/codeql.yml`. A separate CI workflow was not present in the inspected default-branch tree; remediation work is tracked separately in its existing draft PR.

These are structural findings only. They do not prove that GitHub security products, repository settings, or organization-level controls are enabled or disabled.

### Educational repositories

The inspected GitHub Skills repositories contain lesson-specific workflows such as `0-start-exercise.yml`, numbered `step` workflows, and exercise validation workflows. These are functional course assets, not generic CI boilerplate. Preserve them unless the lesson maintainer explicitly approves a change.

### Upstream-derived repositories

- `explore` contains an extensive workflow set, Dependabot configuration, CODEOWNERS, and contribution/community files. Treat those as inherited project governance and inspect their intent before local changes.
- `examples` contains a large template/example tree, CODEOWNERS, and release/publishing workflows. Treat it as upstream template infrastructure; do not impose broad account-specific workflow replacements.

## Target public engineering baseline

For first-party public projects, adopt these controls through separate reviewable PRs:

1. **Identity and ownership:** identify maintainers; add CODEOWNERS only when real owners are known.
2. **Contribution and disclosure:** clear CONTRIBUTING.md and SECURITY.md; use private vulnerability reporting only after checking repository eligibility and settings.
3. **Branch governance:** require reviewed PRs and successful required checks where supported; do not assume rulesets are active.
4. **CI integrity:** minimal GITHUB_TOKEN permissions, explicit workflow triggers, safe handling of untrusted input, and immutable action references for production workflows.
5. **Application security:** CodeQL for supported languages; dependency review and Dependabot where relevant; secret scanning and push protection where available.
6. **Release integrity:** protected release environments where appropriate, tagged releases, provenance/attestation where supported, and a documented rollback procedure.
7. **Evidence:** every control must be marked PASS, FAIL, NOT_CONFIGURED, NOT_VERIFIED, or NOT_APPLICABLE with a timestamp and source.

## Target private engineering baseline

Private repositories should use a stricter internal baseline: least-privilege access, restricted collaborators, protected environments, secret isolation, dependency and code scanning, reviewed deployment workflows, backup/restore testing, and incident-response ownership. Keep private inventory and architecture exclusively in private documentation.

## Change-control rules

- Do not change repository visibility, transfer ownership, create organizations, or move repositories as part of routine remediation.
- Do not modify `main` directly; use isolated branches and pull requests.
- Preserve existing open PRs and educational/upstream workflows.
- Never report a security control as enabled without a direct settings or execution check.
- Never include private repository names or internal implementation details in public documentation.
- Merge, deployment, destructive changes, and security-setting mutations require separate explicit authorization.

## Audit limitations and next verification work

This inventory did not inspect every workflow body, dependency manifest, commit history, secret-scanning result, alert, branch rule, ruleset, Actions setting, collaborator, or deployment environment. Branch-protection reads were previously blocked by the connected GitHub integration's permission response. Accordingly, no repository receives an overall security PASS from this document.

Next sequence:
1. Review the three first-party public project repositories individually.
2. Inspect workflow YAML and dependency manifests before proposing security PRs.
3. Re-check existing draft PRs and their CI results; avoid duplicate PRs.
4. Perform a separate private-repository audit without publishing private names or internal architecture.
5. Present a repository-by-repository migration/organization plan for approval before any transfer or visibility changes.
