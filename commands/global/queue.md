# /queue — Work through the items waiting on the owner

Arguments: `$ARGUMENTS` — optional: a business (`acme`), a `business/project`, an item id, or `list`.

Work items that need the owner sit at status "needs you" with one request each (standard: `~/Knowledge-Base/_system/reference/work-item-standard.md`, section 9). This command brings them up one at a time in a live session, records their answer in the item's record, and returns the item to the queue for the next session. It does not do the item's work.

## Steps

1. **Find the items.** Records are files:
   ```
   grep -l -i -E '^\| Status \| *`?needs you' ~/Knowledge-Base/*/projects/*/items/*.md 2>/dev/null
   ```
   Also find items that are still being worked but carry an unanswered request (standard, section 9):
   ```
   grep -l -i -E '^\| Open request \| *`?(define|decide|clarify|permit|provide|review)' ~/Knowledge-Base/*/projects/*/items/*.md 2>/dev/null
   ```
   Show these as "claimed, with a request". When the owner answers one, write the answer and set "Open request" to `none`; do not change its stage, status or claim (skip step 7 for it).
   Narrow to the business, project or item id in the arguments if one was given. `git pull` each repo that has matches first, so the records are current.
2. **Order them:** priority (high first), then stage furthest along (release → plan), then the oldest request.
3. **Show the queue** as one line per item: id · title · request type · what is blocked. With `list`, stop here. If nothing is waiting, say so in one line and stop.
4. **Take the first item. Read only that item's record.** Present, in this order: the question; the options with the recommendation; what is blocked; what continues meanwhile; then the minimum context needed to answer (the relevant write-up lines, not the whole record). For a `review` request, show the evidence (what to look at, where).
5. **Get the answer** by request type:
   - `decide`, `permit`, `clarify`, `review` → ask once (AskUserQuestion when the options are discrete, plain text otherwise).
   - `define` → hold the requirements conversation as the standard describes (section 3 notes): one batch of clarifying questions, concrete behaviours to confirm or correct, edge cases, then a confirmed list.
   - `provide` → say exactly what is needed and where it goes. Secrets never go in chat: name the variable for `~/Knowledge-Base/.env`.
6. **Write the answer to the record, in the same turn:**
   - under "Request for the owner" → "Answer", their exact words with the date;
   - a log line of type `answer` (and `permission` when they granted one; add the grant to "Permissions granted");
   - for `define`, the Requirements write-up and the item's settings;
   - any correction they give, as a log line of type `correction`, in their words.
7. **Move the item on:** status to `waiting` (or pass the gate they just passed and set the next stage), a new resume line saying what the next session does with their answer, claim cleared. If they send it back or drop it, set the stage accordingly and say why in the log.
8. **Commit and push that one record** (`git add <that file>` only), then go to the next item. Do not start the item's work in this session unless the owner asks.
9. **At the end**, one line: how many answered, how many left, and anything they deferred.

## Rules

- One item at a time. Do not load other items' records while one is open.
- Never answer for them and never infer approval from an earlier, different item.
- If a request is missing its options, recommendation, or what is blocked, say so, fill what the record supports, and ask anyway; log a `correction` noting the request was incomplete.
- If an item's record changed while it was open (push rejected), pull, re-read it, and re-confirm before writing.
