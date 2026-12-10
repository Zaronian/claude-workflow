# <item-id> — <title>

| Field | Value |
|---|---|
| Project | <business> / <project> |
| Stage | plan · requirements · design · implement · review · release · done · dropped · parked |
| Status | waiting · claimed · at gate · needs you · closed (when the stage is done, dropped or parked) |
| Size | small · standard · large |
| Priority | high · medium · low |
| Release mode | hold · straight through |
| Design visibility | by exception · show me the design |
| Permissions granted | <start a reviewer, push documents, merge, deploy, apply additive migrations, remove own worktree> |
| Code written by | <model family; set at Implement> |
| Fix written by | <model family of the latest review fix, if a reviewer fixed its own findings; else blank> |
| Review round | 0 |
| Open request | none (or the request type while a request to the owner is unanswered: define, decide, clarify, permit, provide, review) |
| Found from | <item id, if discovered during other work> |
| Blocked by | <item id, and the stage of this item it blocks; blank when nothing blocks> |
| Tool restriction | <optional: the tool that must do a named stage, only because of files another tool may not edit; else blank> |

## Claim

- **Held by:** <tool, model, session id> — or "nobody"
- **Stage claimed:** 
- **Claimed at:** <UTC time>
- **Last update:** <UTC time> (lapses 60 minutes after this)

## Resume line

<The single next action, stated so a different model could do it.>

## Working references

- Repo: 
- Branch / worktree: 
- Pull request: 
- Deploy: 
- Decision records: 

## Open questions

- [blocking | not blocking] <question>

## Request for the owner

<Only when status is "needs you". Type: define · decide · clarify · permit · provide · review.>

- **Question:** 
- **Options and recommendation:** 
- **What is blocked:** 
- **What continues meanwhile:** 
- **Answer (their words, with date):** 

## Write-ups

### Plan

<Problem; outcome wanted; why now; size; priority.>

### Requirements

<Accepted behaviours, each checkable; rejected alternatives; out of scope; details left to the builder; surfaces and code areas; split decision.>

### Design

<Approach; files and areas touched; data changes; decisions with alternatives; build steps; test plan. Flagged decisions marked.>

### Implement

<What was built; test results; decisions made on the owner's behalf.>

### Review

<Reviewer (tool, model); findings with severity; fixes and regression tests; verdict.>

### Release

<Merge; migrations; deploy; live check; evidence (what to look at, where); decisions made for you.>

## Log

Append only. One line per entry: time (UTC) · who · type (decision, action, correction, permission, gate, question, answer, claim, release) · what · why · alternatives.

- 
