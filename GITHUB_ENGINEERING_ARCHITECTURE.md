# GitHub Engineering & Cybersecurity Architecture

**Status:** Proposed architecture; implementation is controlled through reviewed pull requests.  
**Scope:** Public-repository governance and a separate private-repository operating model.  
**Security posture:** Zero Trust, least privilege, defense in depth, evidence-based verification.

> This document defines target controls. It does not assert that GitHub account settings, branch protections, scanners, or organization policies are enabled. Verify each control in GitHub before marking it enforced.

## 1. Control-plane architecture

Use three logical planes:

1. **Public Engineering Plane** — open-source projects, public documentation, demos, educational forks, and approved portfolio work.
2. **Private Engineering Plane** — proprietary products, business systems, internal agents, confidential source, and operational infrastructure.
3. **Shared Governance Plane** — versioned policy, reusable CI workflows, security standards, review checklists, incident playbooks, and audit evidence.

Keep public and private assets separate by repository visibility and access grants. A personal GitHub account does not provide repository folders or independent security boundaries through topics. Topics and Projects are classification aids only. Stronger namespace and membership separation can be achieved with separate GitHub Organizations, subject to a migration impact review and explicit approval.

## 2. Repository classification model

Every repository must have a recorded owner, business purpose, data classification, visibility, operational criticality, deployment destination, external integrations, and lifecycle state.

| Class | Intended contents | Default visibility |
|---|---|---|
| PUBLIC-OSS | Approved open-source code and contributions | Public |
| PUBLIC-EDU | Learning exercises, tutorials, upstream examples | Public, preserve upstream intent |
| PUBLIC-PORTFOLIO | Approved demos and portfolio projects | Public after disclosure review |
| PRIVATE-PRODUCT | Proprietary product and application source | Private |
| PRIVATE-AI | Agents, prompts, orchestration, model integrations | Private unless explicitly approved |
| PRIVATE-DATA | Company brain, data pipelines, indexes, customer data interfaces | Private |
| PRIVATE-INFRA | Deployment, infrastructure, environment and operational tooling | Private |
| RESTRICTED-SECURITY | Incident response, sensitive security research and credentials handling | Private with narrowly scoped access |

Do not place credentials, customer data, private architecture, internal hostnames, deployment secrets, or confidential incident details in public repositories, issues, discussions, logs, artifacts, or Actions output.

## 3. Repository metadata standard

Where appropriate, apply a consistent description and a small set of classification topics:

- msd-public, msd-private (classification labels only; not access controls)
- security-reviewed only after a documented review
- codeql only when CodeQL is configured and verified
- dependabot only when dependency update configuration is present and verified
- production only for repositories confirmed to support production workloads
- educational-fork for upstream learning repositories

Do not apply a topic as proof that a security feature is active.

## 4. Identity and access controls

- Require MFA for every account with repository access; prefer passkeys or security keys.
- Use least-privilege roles and grant access to teams rather than individuals where organization teams are available.
- Remove stale collaborators and unused deploy keys/tokens after ownership review.
- Use short-lived GitHub Actions OIDC credentials instead of long-lived cloud secrets where supported.
- Scope GitHub Apps and fine-grained tokens to the minimum repositories and permissions.
- Review access quarterly and after role changes or incidents.
- Never store tokens, private keys, .env files, or credentials in Git history.

## 5. Repository and branch governance

Target policy for maintained application repositories:

- Protect the default branch with a ruleset or branch protection.
- Require pull requests; prohibit direct pushes to the protected branch for normal contributors.
- Require at least one independent approval for production-critical changes where staffing permits.
- Dismiss stale approvals when new commits materially change the diff.
- Require CODEOWNERS review for sensitive paths where owners are defined.
- Require relevant CI and security checks before merge.
- Resolve review conversations before merge.
- Restrict force pushes and branch deletion on protected branches.
- Prefer squash or rebase merge consistently; document the selected strategy.
- Disable automatic merging unless explicitly reviewed and approved.

Educational exercise repositories and upstream forks must retain their intended workflow and upstream structure; apply only compatible protections.

## 6. Application security and supply-chain defense

For repositories where the language and build system are supported:

- Enable secret scanning and push protection where available.
- Enable Dependabot alerts and security updates where available.
- Configure CodeQL or another appropriate static-analysis tool.
- Add dependency review to pull requests.
- Pin third-party Actions to immutable full commit SHAs and review updates.
- Set minimal workflow permissions, normally contents: read; grant write scopes only to the specific job that needs them.
- Avoid pull_request_target for workflows that execute untrusted pull-request code.
- Treat artifacts, caches, workflow inputs, issue text, PR descriptions, and external actions as untrusted.
- Use environment protection and required reviewers for sensitive deployment environments.
- Generate provenance and attestations for releases where the toolchain supports them.

## 7. Secure CI/CD reference flow

1. Pull request opened or synchronized.
2. Validate formatting, syntax, tests, and build.
3. Run secret and dependency checks.
4. Run SAST / CodeQL where supported.
5. Review dependency and workflow permission changes.
6. Publish check results and preserve logs/artifacts with appropriate retention.
7. Require human review and all required checks.
8. Merge only after approval under repository policy.
9. Create a tagged, traceable release.
10. Deploy through a protected environment with approval and least-privilege credentials.
11. Verify deployment health and preserve release evidence.

CI success is not equivalent to a security approval. A passing workflow does not prove that branch protection, scanning alerts, or deployment approvals are enabled.

## 8. Advanced engineering features

Build these as advisory or gated automation, not silent autonomous control:

- **Repository Security Scorecard:** evidence-backed status for branch rules, secret scanning, dependency alerts, CodeQL, CI, ownership, and recovery.
- **Workflow Auditor:** detect broad permissions, mutable Action tags, unsafe event triggers, untrusted input interpolation, and exposed secrets.
- **Dependency Risk Monitor:** identify vulnerable, stale, abandoned, or unpinned dependencies and open proposed remediation PRs.
- **PR Risk Classifier:** flag sensitive files, infrastructure changes, authentication changes, data migrations, and dependency lockfile changes for extra review.
- **Release Integrity Gate:** require tagged source, successful checks, reviewed changes, and release provenance.
- **Repository Inventory:** track ownership, classification, default branch, visibility, criticality, integrations, and lifecycle.
- **Incident Response Assistant:** provide containment checklists and evidence capture; never rotate credentials, revoke access, or delete data without authorized human action.
- **Governance Drift Detector:** compare observed repository settings with the approved baseline and create reports or proposed changes.

Every feature must emit evidence, identify its data sources, timestamp its checks, and distinguish PASS, FAIL, NOT_CONFIGURED, NOT_VERIFIED, and NOT_APPLICABLE.

## 9. Incident response and recovery

For suspected credential exposure:

1. Treat the credential as compromised; do not paste it into issues or chat.
2. Revoke or rotate it through the owning provider.
3. Review audit logs, workflow runs, deployments, and access history.
4. Identify affected repositories, artifacts, and environments.
5. Remove exposed values from active code and prevent recurrence.
6. Assess Git-history cleanup only with explicit approval because history rewriting is disruptive.
7. Record scope, timeline, evidence, actions, and follow-up controls.

Maintain tested backups or mirrors for critical private repositories, protect backup credentials separately, and periodically test restoration. A GitHub clone alone is not a complete disaster-recovery plan if it shares the same identity and access plane.

## 10. Migration and separation guardrails

Before moving any repository to an Organization or changing visibility:

- Confirm business owner and destination.
- Inspect forks, upstream relationships, Pages, Actions secrets, environments, webhooks, Apps, deploy keys, package links, branch rules, collaborators, and external integrations.
- Check open pull requests, issues, releases, and automation references.
- Confirm the destination plan supports required private-repository features.
- Prepare rollback and communication steps.
- Obtain explicit approval for each transfer or visibility change.
- Verify links, permissions, Actions, deployments, and integrations after migration.

Do not transfer educational forks or public templates merely to make the inventory look uniform. Do not expose private repository names or internal system details in this public governance repository.

## 11. Verification and acceptance criteria

A control is complete only when there is observable evidence:

| Control | Acceptance evidence |
|---|---|
| Classification | Every repository has an owner, purpose, class, and visibility decision |
| Access | MFA and collaborator/team access reviewed |
| Branch governance | Default-branch rules are visible and tested |
| Secrets | Scanner status and push-protection status verified in repository settings |
| Dependencies | Alerts and update configuration verified |
| Code scanning | Successful scan and alerts visible in Security |
| CI/CD | Required checks run on a test PR; permissions inspected |
| Release | Protected release path and provenance evidence verified |
| Recovery | Restore test recorded with date and result |
| Migration | Owner approval and post-transfer validation recorded |

Use NOT_VERIFIED when the connector or permissions cannot inspect a setting. Never report a control as enabled based only on a file existing in the repository.

## 12. Rollout sequence

1. Inventory and classify all repositories without changing visibility.
2. Review existing pull requests and preserve upstream/educational work.
3. Establish the public/private target map and migration impact register.
4. Complete central policy and template review.
5. Verify identity, access, branch, secret, dependency, and code-scanning settings.
6. Add secure reusable CI patterns to suitable application repositories.
7. Pilot the scorecard and workflow auditor on a low-risk repository.
8. Expand by repository class with pull requests and test evidence.
9. Evaluate Organization separation and migrate only after explicit approval.
10. Run quarterly governance and recovery reviews.

**Current implementation boundary:** documentation and reviewed pull-request changes only. No repository transfer, visibility change, organization creation, settings mutation, merge, deployment, deletion, or history rewrite is authorized by this document.
