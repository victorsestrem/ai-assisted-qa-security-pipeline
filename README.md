# AI-Assisted QA & Security Pipeline: Case Study

> How I audit software built with AI coding agents: one command runs the security, dependency, browser and performance checks in a fixed order, writes one report per project with stable finding IDs, and the next round retests every ID with proof. The agent that writes the code never audits it.
> **Source code is private.** This repository documents the process; a walkthrough with sanitized demo data is available on request.

![Claude Code](https://img.shields.io/badge/Claude_Code-skills_%26_subagents-D97757)
![Cursor](https://img.shields.io/badge/Cursor-independent_reviewer-000000)
![Playwright](https://img.shields.io/badge/Playwright-axe--core-2EAD33?logo=playwright&logoColor=white)
![k6](https://img.shields.io/badge/k6-load_testing-7D64FF?logo=k6&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-scanned_with_zizmor-2088FF?logo=githubactions&logoColor=white)

**Stack:** Claude Code skills and read-only subagents, Cursor as a second reviewer, Claude Security for diff scans before release, Semgrep for static analysis, OWASP ZAP and nuclei for dynamic checks, OSV-Scanner, cargo audit, composer audit and a dependency-audit skill, gitleaks, zizmor, an insecure-defaults check, Playwright with axe-core, k6 and Lighthouse.

**Status:** in use since September 2026. 30 audit reports across 10 projects as of December 3, 2026. The projects with reports are the higher-risk ones (logins, customer data, servers, payments); not every project has one.

## The problem

AI coding agents write code fast, and they are confident about it. A builder agent that also reviews its own work tends to approve it. Security tools exist, but run ad hoc they produce long lists that nobody follows up, and a finding that is "fixed" in a chat message is not the same as a finding that was verified. I needed three things: a fixed order of checks, a written report that survives the session, and a retest that proves each fix.

## How it works

- **One command, fixed order.** A QA skill runs the axes in sequence: diff security review and static analysis (Semgrep), insecure configuration, secrets in git history, dependencies (OSV-Scanner, cargo audit, composer audit), GitHub Actions workflows, real browser navigation with accessibility checks, and performance. Each axis first states whether it applies to the project and why.
- **One report per project, stable IDs.** Findings are written to `docs/qa/LAUDO-<date>.md` (*laudo* is Portuguese for report) with IDs such as `QA-001`, a severity and the proof (file and line, command, or commit). Old reports are never edited.
- **Mandatory retest.** The next round starts by re-reading the previous report. Every open ID is marked closed, partly closed, open, worse, not verifiable, or accepted, each with proof.
- **Only claims what ran.** An axis that did not run is reported as "not run" with the reason. It is never silently skipped or assumed green.
- **Flags, never fixes.** The audit never changes code. Each finding becomes a separate task for a builder session, and the auditor is a read-only subagent that starts with a fresh context. Cursor reviews work done by Claude, so the two tools check each other.
- **Security tests need written authorization.** The dynamic security test section (OWASP ZAP, nuclei, scripted checks) runs only when an authorization block is filled in, and I run it myself with these tools. Load tests run only against staging or inside the container network.
- **Security scan before release.** Before anything goes to a server or an app store, a Claude Security scan of the change runs. Confirmed findings become proposals in the project's improvement inbox; fixes wait for the owner's approval.

## Architecture

```mermaid
flowchart LR
    Diff[Change or release candidate] --> QA[QA skill: fixed order of axes]
    QA --> A1[Diff security + Claude Security]
    QA --> A2[Insecure defaults, secrets, dependencies, workflows]
    QA --> A3[Playwright + axe-core]
    QA --> A4[Performance: k6, Lighthouse]
    A1 & A2 & A3 & A4 --> Report[(Report with stable IDs)]
    Report --> Tasks[One task per finding]
    Tasks --> Builder[Builder session fixes]
    Builder --> Retest[Next round: retest every ID with proof]
    Retest --> Report
    Auditor[Read-only auditor, fresh context] -.reviews.-> Builder
```

## Technical decisions and trade-offs

**Separate the builder from the auditor.** The auditor cannot edit files, so it cannot "fix while reviewing" and hide a problem inside a large diff. Each finding carries a confidence score and a category (correctness or optional).
*Trade-off:* a fix takes two sessions instead of one. The auditor subagent runs only when the task declares a reason (security, login, payments, migrations, architecture), not "just in case", to keep the cost in check.

**Stable IDs instead of fresh lists.** A new scan of the whole codebase each round produces a new list and loses history. With IDs, the question in each round is simple: is QA-039 closed, and where is the proof?
*Trade-off:* someone has to keep the IDs honest. The rule that old reports are never edited keeps the history auditable.

**Report "not run" explicitly.** A green report that skipped half the checks is worse than no report.
*Trade-off:* reports look less clean, and that is the point.

## Results

- **30 audit reports across 10 projects**, written since September 2026.
- **One project, a self-hosted remote-access platform for my own use:** 72 findings tracked with IDs across 5 reports, each retested in the next round. One high finding was closed and verified live: a connection saturation test I ran myself in a lab environment, simulating 3 clients opening 25,000 connections each (75,000 in total), showed the connection limits refusing the excess with no crash.
- **One client system in staging:** an external, non-destructive security test, run by me with AI, with 0 critical, 0 high and 0 medium findings, 2 low.
- **8 projects** have a recorded Claude Security scan.

## Limits, stated honestly

- Reports exist in 10 projects, not in every project. Smaller sites and internal tools are not audited this way.
- The retest shows what is still open: open IDs stay in the report with their reason until they are closed with proof.
- Dependabot and CodeQL are not part of this process.
- The security test is a scoped, non-destructive exercise run by me with these tools, not a third-party penetration test or certification.

## What I'd do differently

- Start the report and ID discipline on day one of a project, not after the first incident.
- Wire the cheap local checks (secrets, dependencies, workflows) into every repository's CI from the start, so the audit can focus on design and behavior.

## My role

I designed the process and the skills, defined the report format and the retest rules, and run the audits with Claude Code and Cursor.

---
Built by **Victor Sestrem** · [LinkedIn](https://www.linkedin.com/in/victor-sestrem/) · victor-sestrem@hotmail.com
