# Contributing to Auernyx MK2

Thank you for your interest in contributing. This document applies equally to human
contributors and AI agents — all collaborators are held to the same standard.

---
Proof above all. Honesty and integrity are not optional.

## Who Can Contribute

Contributions are welcome from anyone willing to follow this process. Auto-authorization
require manual authorization review.
is granted only after explicit vetting by the project maintainer. Until then, all PRs


If you believe you qualify for auto-authorization, contact **admin@auernyx.com**.

---
## Before You Open a PR
Every change to this repository requires an authorization record before the CI gate

will pass. No exceptions.

### 1. Write Your Intent

Be clear and direct. Your intent needs three things:

- **What needs to be fixed** — specific, bounded, no ambiguity
- **Your name** — GitHub login or agent identifier
- **Why and how** — the problem and your proposed solution

Vague intent will be rejected. "Improve code quality" is not an intent. 
"Fix null pointer exception in `server.ts` line 142 caused by missing guard on 
empty response payload" is an intent.

### 2. Create an Authorization Record

Create a JSON file at:

```
governance/alteration-program/authorization/records/YYYY-MM-DD-<short-description>.json
```

With the following fields:

```json
{
  "authorizedBy": "<your-github-login>",
  "reason": "<what you are fixing and why>",
  "authorizedAt": "YYYY-MM-DD",
  "pullRequest": <PR number once opened>
}
```


`authorizedAt` must be a valid ISO date and cannot be in the future.
### 3. Request Authorization
Open an issue or email **admin@auernyx.com** with your intent before opening a PR.


- Minor fixes and improvements: **2–3 days**
**Expected response times:**
- Major vulnerabilities or security issues: **As soon as possible — do not wait**

For security vulnerabilities, follow the process in [SECURITY.md](SECURITY.md) and
report privately rather than opening a public issue.

---

## Opening a PR

Once you have authorization:

- Branch off `main`
- Name your branch descriptively: `fix/description`, `feat/description`, `docs/description`
- Keep scope tight — one intent, one PR
- Include the authorization record in the same PR as your changes
- Fill out the PR template completely — incomplete PRs will not be reviewed

---
## The CI Gate


All PRs must pass the `mk2-alteration-gate` before merging. The gate is fail-closed —
it will block your PR if requirements are not met.

The gate checks:

- The authorization record contains all required fields
- At least one valid authorization record exists for this PR
- `authorizedBy` is a recognized contributor
- `authorizedAt` is valid and not in the future
- Changes are bounded to the declared scope

> Full gate logic: `tools/ci_gate.py`


```bash
To validate locally before pushing:
export MK2_BASE_REF=$(git merge-base main HEAD)
python3 tools/ci_gate.py
```

---
## What Gets Rejected

- PRs without a valid authorization record

- Vague or unbounded scope
- Attempts to bypass or modify governance controls without explicit authorization
- Changes that touch files outside the declared intent scope
- PRs from unvetted contributors without manual authorization approval

---

## Code Standards

- TypeScript: compile clean with `npm run compile`
- Run `npm run verify` before submitting — memory check and repo scan must pass
- No direct writes to `.auernyx/kintsugi/` — this is protected governance storage
- No secrets in code, commits, or PR descriptions


## Questions
---


Open an issue or contact **admin@auernyx.com**.
---
*Maintained by Wyerd AI Governance LLC — wyerd.ai*
