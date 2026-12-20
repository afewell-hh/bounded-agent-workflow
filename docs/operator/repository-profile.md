# BAW repository expertise and project entry points

**Workflow status:** adopted for BAW at reviewed revision
`cda1c4521f1717037c8fb3f5a4f8c7fed1791cfc` under the
[operator decision](https://github.com/afewell-hh/bounded-agent-workflow/issues/55#issuecomment-7895482152),
integrated by [#56](https://github.com/afewell-hh/bounded-agent-workflow/pull/56)
as `992011ee9069bfa8cd0e6fa10b666441e81fb3b2`.
The separately approved [BAW-only pilot #57](https://github.com/afewell-hh/bounded-agent-workflow/issues/57#issuecomment-7896963592)
configures the manual issue routing described below; this profile grants no dispatch authority.

This repository owns the Bounded Agent Workflow method, Go CLI implementation and
its templates/contracts. It can supply workflow/adoption/verification expertise to
other repository leads. It does not own those repositories' product intent, source
truth, live resources or routine directing roles merely by providing advice.

- Shared rules: [AGENTS.md](../../AGENTS.md), [protocol](../../workflow/protocol.md),
  [repository coordination](../../workflow/repository-coordination.md).
- Product/capabilities: [README](../../README.md),
  [product contract](../design/product-contract.md). Proposed controller functions are
  distinct from implemented commands.
- Development: [environment](../developer/environment.md),
  [verification](../developer/verification.md), [documentation policy](../developer/documentation-policy.md).
- Coordination entry point for project/assignment/authority records:
  [coordination issue #1](https://github.com/afewell-hh/bounded-agent-workflow/issues/1).
  Follow its current project registry to the canonical plan and state receipt; superseded navigation is retained as history.
- Specialist intake: a bounded issue linked from #1, with the
  [request template](../../workflow/templates/cross-repository-request.md), under
  separately recorded sender/receiver authority.
- Other repository owners are discovered from their maintained entry points. The HNP
  team owns HNP development; BAW's expertise is not authority to resume its attempts.

## Issue routing and ownership

BAW uses issue-only routing. **Issue labels are authoritative for Status and Priority.**
There is no GitHub Project or synchronization service. Each classified work item has
one primary Type, Project, Priority and Status; unrelated existing labels are preserved.
The ten original labels retain their names and definitions. Exact local mapping:

| Dimension | BAW labels / canonical meaning |
| --- | --- |
| Type aliases | `bug` → `type:bug`; `enhancement` → `type:feature`; `documentation` → `type:docs` |
| Other types | `type:research`, `type:design`, `type:maintenance`, with their shared-method meanings |
| Priority | `priority:p0` urgent severe impact; `priority:p1` current critical path; `priority:p2` normal queued; `priority:p3` deferred |
| Status | `status:backlog`, `status:ready`, `status:in-progress`, `status:review`, `status:blocked`, `status:done`, with the shared lifecycle conditions |
| Project | `project:repository-coordination` for method/routing adoption; `project:reviewer-admission` for native reviewer admission |

No redundant `type:bug`, `type:feature` or `type:docs` labels are created. No area labels
are needed. The pilot classifies only #55, #36 and #57, without retrofitting history.
#1 is the index, not an executable work item; an empty Ready view is valid.

WIP is **one implementation assignment plus independent verification/review of its
frozen candidate**, with one writer per worktree/resource. Named ownership, scope,
consumed allowances and resource holds stay in the assignment/current-state receipt;
a label cannot assign a worker or renew a budget. Other host agents do not authorize
reuse of their workspace or resources.

## Concrete discovery views

These views use the actual labels above. Read the full issue and its canonical receipt
before acting; search ordering is not priority or authorization. Search indexing can
lag: reconcile a discrepancy against actual issue labels/API state before dispatch.

- [Ready work](https://github.com/afewell-hh/bounded-agent-workflow/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22status%3Aready%22).
- [Active work](https://github.com/afewell-hh/bounded-agent-workflow/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22status%3Ain-progress%22).
- [Review work](https://github.com/afewell-hh/bounded-agent-workflow/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22status%3Areview%22).
- [Blocked work](https://github.com/afewell-hh/bounded-agent-workflow/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22status%3Ablocked%22).
- [Current critical path](https://github.com/afewell-hh/bounded-agent-workflow/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22priority%3Ap1%22).
- [Repository coordination project, including completed work](https://github.com/afewell-hh/bounded-agent-workflow/issues?q=is%3Aissue%20label%3A%22project%3Arepository-coordination%22).
- [Reviewer admission project](https://github.com/afewell-hh/bounded-agent-workflow/issues?q=is%3Aissue%20label%3A%22project%3Areviewer-admission%22).
- [Open pull requests](https://github.com/afewell-hh/bounded-agent-workflow/pulls?q=is%3Apr%20is%3Aopen).

## Current-action authority and remaining limits

The authoritative home for a project's **next permitted action** is its canonical
current-state receipt linked from [#1's project registry](https://github.com/afewell-hh/bounded-agent-workflow/issues/1).
The project plan links that receipt. It identifies role/session, task/head,
approval/delegation chain, dependencies/holds, cumulative spend and next permitted action.
At each durable milestone the lead posts an explicitly superseding receipt and updates
the registry pointer; an arbitrary recent comment is not a replacement.

Status/Priority labels route work; approval, assignment and evidence remain in linked
records. A stale receipt, unknown owner, conflicting statuses, missing approval or
source/label/receipt mismatch blocks affected dispatch. Report the missing fact rather
than selecting whichever source permits action. An unassigned fresh agent reports
readiness; neither an empty queue nor this profile creates a next assignment.

The pilot supplies manual GitHub routing, not executable enforcement. Native Claude
instruction import/loading remains unverified by this setup; `CLAUDE.md` points to
`AGENTS.md` but a source import alone is not runtime loading proof. Automatic wakeups,
notifications, polling, persistent specialists, Projects synchronization and cross-repo
operational delivery are not installed or proved. Native Codex reviewer admission
remains separately held in #36. Adoption in another repository needs its own owner
and authority; HNP development remains with its local team.
