# Governance Model

## Overview

CSMP is a community-driven open protocol. This document defines how decisions
are made, who makes them, and how conflicts are resolved.

## Roles and Responsibilities

### 1. Users
Anyone using CSMP or building on it. Users provide valuable feedback through
issues and discussions.

### 2. Contributors
Anyone who contributes code, documentation, or participates in RFC discussions.
Contributors are listed in `CONTRIBUTORS.md`.

### 3. Committers
Trusted contributors with write access to the repository.

**Current Committers:**
- @alice (Alice Johnson) — Protocol Core
- @bob (Bob Smith) — Cryptography
- @carol (Carol Williams) — Networking

**Responsibilities:**
- Review and merge PRs
- Triage issues
- Release management

**Becoming a Committer:**
- Sustained contribution over 6+ months
- Demonstrated understanding of the protocol
- Nominated by existing Committer, seconded by another
- No objections during 7-day review period

### 4. Technical Steering Committee (TSC)
Oversees the technical direction of the project.

**Current TSC Members:**
- @alice (Alice Johnson)
- @bob (Bob Smith)
- @dave (Dave Chen)
- @elena (Elena Rodriguez)
- @frank (Frank Mueller)

**Responsibilities:**
- Approve/reject RFCs
- Resolve technical disputes
- Define roadmap and versioning strategy
- Ensure security review process

**TSC Decisions:**
- Quorum: 3/5 members
- Decisions by consensus or simple majority vote
- Votes conducted in private, results published publicly

### 5. Project Lead
Elected by TSC annually. Current: @alice

**Responsibilities:**
- Represent the project externally
- Facilitate TSC meetings
- Tie-breaking vote if needed

---

## Decision Making Process

### Types of Decisions

| Type | Who Decides | Process |
|:---|:---|:---|
| Typo fix | Anyone with write access | Direct commit or PR |
| Documentation clarification | Any Committer | PR review |
| Non-breaking spec clarification | TSC (lazy consensus) | RFC not required |
| New feature (extension) | TSC | RFC + 14-day comment |
| Breaking change | TSC + Community Vote | RFC + 30-day comment + vote |
| Cryptographic algorithm change | TSC + External Review | RFC + security audit |

### Lazy Consensus
For non-controversial changes, if no objections are raised within 7 days,
the change is considered approved.

### Voting (if required)
- Eligible voters: Contributors with 3+ merged PRs in last 12 months
- Voting period: 14 days
- Threshold: 2/3 majority of votes cast

---

## RFC Approval Workflow
[RFC PR Opened]
|
v
[14-day Discussion Period]
|
v
[TSC Review] ---> [Request Changes] ---> [Revised RFC]
|
v
[Final Comment Period (7 days)]
|
v
[Decision: Accept / Reject / Defer]
|
+---> [Accepted: Merge to main]
+---> [Rejected: Close with summary]
+---> [Deferred: Label for future]


---

## Conflict Resolution

1. **Direct Communication:** Parties attempt to resolve privately.
2. **Mediation:** TSC member facilitates discussion.
3. **TSC Ruling:** Formal vote by TSC, result is binding.
4. **Appeal:** Can be raised at next TSC election.

---

## Elections

### TSC Elections
- **Frequency:** Annually (March)
- **Term:** 1 year, no term limits
- **Eligibility to Vote:** Contributors with 3+ merged PRs
- **Eligibility to Run:** Committers with 10+ merged PRs

### Project Lead Election
- **Frequency:** Annually (March, after TSC election)
- **Electors:** TSC members only
- **Term:** 1 year, max 3 consecutive terms

---

## Transparency

- All TSC meeting minutes published within 7 days
- RFC decisions published with rationale
- Security incidents disclosed after patch availability
- Annual report summarizing project health

---

## Amendments

This governance document may be amended by:
1. TSC proposal (2/3 majority)
2. 30-day community comment period
3. Final TSC vote (2/3 majority)

---

*This document is inspired by the governance models of Kubernetes, Rust, and Matrix.*