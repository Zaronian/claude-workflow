# Work Item Standard — software work

**Version:** 1 (stages and gates approved 2026-12-08; record approved 2026-12-09).
**Applies to:** any model or tool working on software for any business, on work that is managed as work items. Written to be tool-neutral: nothing here depends on which tool or model is running.
**Owner:** the workspace owner. Change it only with their approval.

The purpose: work is cut into items small enough to finish a stage in one session; every stage ends at a gate where everything needed to continue is written down; any session, from any tool, can pick up the next stage from the record alone; and the owner sees one queue of what needs them.

## 1. Terms

- **Work item** — one piece of work that can ship on its own. It has one record (section 11), one stage and one status at any time.
- **Stage** — where the item is in its life.
- **Gate** — the boundary at the end of a stage. A gate is first a checkpoint and a handoff point, and only sometimes a stop for a person.
- **Status** — what is happening to the item right now: `waiting`, `claimed`, `at gate`, `needs you`.

## 2. The checkpoint rule (applies at every gate)

Before an item leaves a stage, the session writes to the item's record:

1. The stage's written output (section 3).
2. Every decision and action since the last gate, in the item's log (section 7).
3. A **resume line**: the single next action, stated so a different model could do it.
4. Working references: who worked on it (tool, model, session), branch, worktree, pull request, links.
5. Open questions, each marked as blocking or not.

**Test for a passed checkpoint:** a different model, with only the record and what it links to, can continue without asking what happened. Conversation history is never the record. A session also writes a checkpoint when it sees a compaction coming, and re-reads the item's record after one (section 12).

## 3. Stages and gates

| # | Stage | Written output | Gate passes when | Passed by |
|---|---|---|---|---|
| 1 | **Plan** | Problem; outcome wanted; why now; size (small, standard, large); priority | It is worth defining, or it is dropped or parked | the owner |
| 2 | **Requirements** | Accepted behaviours, each checkable; rejected alternatives; out of scope; details left to the builder; surfaces and code areas to look at; split decision; the item's settings (section 4) | No blocking question remains and the owner has confirmed the behaviour list | the owner, in a live session |
| 3 | **Design** | Approach; files and areas touched; data changes; decisions with the alternatives considered; build steps; test plan | Each build step can be done without asking, and no flagged decision is unapproved | Automatic, unless the design contains a flagged decision (section 5) or the item is set to "show me the design" |
| 4 | **Implement** | Code and tests on a branch in the session's own worktree; draft pull request; full test results; decisions made on the owner's behalf | The full test suite passes and every accepted behaviour is covered | Automatic (tests) |
| 5 | **Review** | Findings, each with severity; fixes and regression tests; a final verdict | A reviewer from a **different model family** than the author gives a pass, and the full suite passes again | A different model |
| 6 | **Release** | Merge; additive migrations; deploy; live check; evidence (what to look at, where); the "decisions made for you" list | The live check passes, and the owner has reviewed it — before go-live or after, per the item's release mode | Automatic checks, then the owner |

Notes:

- **Requirements is a conversation.** The pattern that worked in the trial: one batch of clarifying questions first (terms, scope edges, which screens), then concrete behaviours to confirm or correct, then edge cases, then a confirmed list. Where existing behaviour is being reused, state that once instead of asking about each detail.
- **Review fixes.** The reviewer reports; any session may fix. After fixes the item returns to Review as `waiting`, and the same or another qualifying reviewer rechecks. Four failed rounds → `needs you`.
- **Review is in-session work.** A session that finds an item waiting at Review, written by a different model family, may claim it. No separate paid review service is assumed.
- **Release never touches production data** beyond additive migrations. Destructive migrations and data rewrites are always `needs you`.

## 4. Item settings (set at the Requirements gate)

| Setting | Values | Default |
|---|---|---|
| Release mode | `straight through` (deploy, then the owner reviews afterwards) or `hold` (the owner reviews before it goes live) | `hold` while the system is new |
| Design visibility | `by exception` or `show me the design` | `by exception` |
| Reviewer rule | different model family than the author | on; cannot be turned off for code |
| Permissions granted | The specific things the run may do without asking: start a reviewer, push documents, merge, deploy, apply additive migrations, remove its own worktree | listed per item |
| Size | `small`, `standard`, `large` | set at Plan, confirmed here |

A written grant in the item's record is what a session cites when a tool's approval check questions an action.

## 5. Flagged decisions (a design or build decision that must go to the owner)

- Anything irreversible, or touching production data.
- Who can see or change what (access, privacy, security).
- A new dependency, service, or recurring cost.
- A change to behaviour that the owner defined, or a new user-visible behaviour they did not.
- Anything involving an outside party.
- A departure from a recorded decision (ADR).

Everything else the model decides, records in the log with its reasoning, and lists under "decisions made for you" at Release.

## 6. Sizing and splitting

- **Small** — Plan, Requirements and Design merge into one **Define** step with one gate (the owner). Then Implement, Review, Release as normal.
- **Standard** — all six stages.
- **Large** — Plan and Requirements happen at project level and produce several items; each item then runs Design through Release on its own.
- **Session rule:** one stage of one item should finish inside one session without a compaction. If a stage compacts twice, checkpoint, stop, and split the item.
- **Split rule (at the Requirements gate):** behaviours that could ship separately become separate items, unless they are the same code change.

## 7. The item log

Append-only, inside the item's record. One line per entry: time; who (person, or tool and model); type (`decision`, `action`, `correction`, `permission`, `gate`, `question`, `answer`); what; why; alternatives where there were any. the owner's exact words are quoted for requirements, decisions and corrections. The log is what he audits to see what happened on a task.

## 8. Claiming work

- A session claims **one stage of one item** by writing its idbusiness (tool, model, session, time) to the item. One claim per session.
- **Order:** highest priority first; among equals, the item furthest along (finish before starting); then the oldest.
- **Eligibility:** never claim an item that `needs you`. Claim a Review only for code written by a different model family.
- **Lease:** a claim lapses after 60 minutes without an update, and the item returns to `waiting`. Any write to the record renews it.
- **Leaving:** a session leaves an item only at a gate, or back at `waiting` with a resume line saying exactly what remains.

## 9. When the work needs the owner

The item moves to `needs you` with one request. The session releases its claim and takes other work.

| Type | What it is | Where it is answered |
|---|---|---|
| Define | A multi-turn conversation to settle requirements | Live session |
| Decide | A choice between stated options, with a recommendation | Session now; portal later |
| Clarify | One factual question | Session now; portal later |
| Permit | Approval to do a named thing | Session now; portal later |
| Provide | Access, a credential, a file, a contact | Session now; portal later |
| Review | Look at a result and accept or send back | Session now; portal later |

Every request states: the question; the options and a recommendation; what is blocked; what continues meanwhile. Questions are batched — everything known to be needed is asked at once.

The owner works their queue with a single command in a live session that brings up the waiting items one at a time, loading only that item's record.

## 10. Rules against orphaned work

- **Side work becomes an item.** Anything discovered mid-task is written as a new item linked to its origin. The original keeps its stage and its place.
- **Every project names its next item.** Finishing is not complete until the next item is named or the project is marked finished or paused.
- **One record.** A session writes to the item's record, not to notes of its own.

## 11. The record

One record per item. It holds: stage, status, size, settings, the claim, working references, the resume line, open questions, the current request (when the item needs the owner), one write-up per stage, and the log.

**Where it lives.** The record is **one markdown file per item**, unless your workspace has a shared task store that holds it:

- Path: `<business>/projects/<project>/items/<item-id>-<short-name>.md`, from the template `_system/Templates/work-item-record-template.md`.
- Item id: the project's short name plus a number, for example `billing-003`. Numbers are never reused.
- **Claiming with a file record:** pull, write the claim block, commit and push that one file. If the push is rejected because the file changed, the claim is lost: pull, read the record again, and pick other work. Renew the lease by updating the claim's "last update" time at each checkpoint.
- A write-up is corrected by adding a dated revision under it, not by rewriting it. The log is only ever appended to.

**What stays elsewhere, linked from the record:** code, branches and pull requests (the code host); decision records (the project's decision log); large output such as test logs and screenshots (attached or linked). Work logs for time and value are a separate record with a different purpose; they cite item ids.

**Visibility.** An item's write-ups and log are the owner's. Do not copy them into shared or team documents.

## 12. Working inside a session

These rules exist because a long session's early conversation is summarised or dropped, and a summary keeps conclusions but loses detail.

- **The record is the memory.** Write decisions, corrections and the owner's words to the record when they happen, not at the end.
- **Start clean at boundaries.** Begin a fresh session when starting a different item, after a gate the owner passed, or after a long idle period. Within one stage, keep going.
- **Before the session's history is compacted** (or when it is clearly close): write a checkpoint.
- **After a compaction or a restart:** re-read the item's record and the working rules for the repository before doing anything else. Do not rely on the summary for specifics.
- **Two compactions inside one stage** means the item is too big: checkpoint, stop, split it (section 6).
- **Side investigations** are items (section 10), not detours inside the current session.

## 13. When the record cannot be reached

Applies when the record is held in a shared store rather than files. Keep working inside the current stage and keep the checkpoint locally. Do not claim new work, pass a gate, merge or deploy until the saved writes have been sent. If the claim lapsed meanwhile and another session took the item, read the record again and reconcile; never overwrite.
