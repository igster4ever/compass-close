# compass-close

Fast-close sub-skill for `/compass`, invoked from its RALF half when `path=fast`. Deep and
multi-namespace close run from the router's `scripts/prompts/router-sections.md`, not here.
**Input:** `namespace`, plus the todo list state (no TodoWrite-equivalent → `goal_progress`).

Run Steps 1–6 in order; `close-apply` is the last action. Never call `close` as a shortcut.
Maintenance (skill harvesting, SkillOpt, friction logging, corpus summarisation, learning decay)
never runs here: it is `/compass maintain`.

---

## Step 1 — Prepare (no pause)

```bash
~/.claude/skills/compass/scripts/compass.sh close-prepare <namespace> '{"context": "<note + completed items>", "compact": true}'
```
`compact: true` drops `gitlog` and `ground` (`brief_markdown` has them) so the reply reads whole.
Never cut it with `head`: the candidates sit near the end. A repeat call is safe.
It stamps the close-phase start and returns `close_context`, `gitlog`, `reality_sections`,
`backlog_match`, `boost_candidates`, `brief_markdown`, `bundle_skeleton` (Step 6's bundle, pre-filled) and
`bundle_review` (keys:
`~/.claude/skills/compass/scripts/compass.sh schema close-prepare`). A failed part is listed under
`errors` with a null key: run that command by hand. The host todo tool's goal items, if any, beat
`goal_progress`; plan tasks nested under a goal are not goals.

## Step 2 — Summary and close batch (one screen)

Compute the defaults silently first:
- **Goals:** marked done, or shipping evidence in this session's commits → **completed** (cite it).
  Otherwise `(needs input)`, never defaulted.
- **Boosts:** per `boost_candidates` entry, **boost** if the session relied on it, else **skip**,
  with a one-clause reason. Keep each entry's `learning_id`: Step 6 boosts by id, not by text.
  Low-confidence candidates are hidden (`hidden_low_confidence` counts them).
- **Learnings:** distil the session's durable learnings (usually one; at most three). Per learning
  run `suggest-tags <namespace> '{"text": "<learning>"}'`: tags are `suggested_tags`, zone is
  `inferred_zone` (`null` renders as `none`, never `warning`). When `zone_basis` is
  `type_default`, render `golden (default)` (a prior); a hand-set zone is `warning (override)`.
- **Close steps:** list each `close_steps` entry as a `[STEP]` line, done by this close's `reality_ops`,
  never tracked as a goal.

```
## 🔄 Compass — <namespace> · fast close
<brief_markdown lines>

🗂 Close batch:
  1. [GOAL 0] "<goal, 60 chars>" → completed (evidence: <commit>)
  2. [GOAL 1] "<goal, 60 chars>" → (needs input)
  3. [BOOST] "<learning, 60 chars>" [w:N] → yes — <reason>
  4. [LEARNING] "<learning, 60 chars>" → goal: 0 | tags: [process] | type: fact | zone: none
  5. [STEP] "<close_steps text, 60 chars>" → done in this close
Enter accepts all, or override by number ("2:B", "3n", "4:zone=warning"), or "note: <text>".
GOAL letters: C completed, S skipped, A abandoned, B blocked.
```

A direct instruction to close ("close", "commit and close", "quick close") counts as Enter: apply
the batch, then print it; do not tally `batch`. Stop first, showing only the flagged items (and
tally `batch`), when the batch has: a goal status that contradicts commit evidence or has none
behind it; a backlog removal at `medium` or `low` confidence (`bundle_review.review_flags`); a
learning with `reconciliation_action: "pending"`, a contradiction or a warning zone; any decay or
distil removal; a `remove` or `replace` of a "What exists and works" bullet that changes a
capability claim (not a count or date refresh). Enter never answers a `(needs input)` goal
(`bundle_review.needs_input_goals`): ask once more for just that goal. A GOAL override that
contradicts shipping evidence: confirm once. Nothing completed and the note empty: ask
"Nothing recorded this session — confirm close? [Y/n]" instead.

## Step 3 — Code context

With commits this session, write without asking (`write-code-context` on stdin, never the Write
tool):
```bash
~/.claude/skills/compass/scripts/compass.sh write-code-context <namespace> <<'EOF'
## Last updated: <YYYY-MM-DD>
**Last touched files:** <files> · **Next micro-step:** <first incomplete todo, or "none">
**Tried and discarded:** <only if the note mentions a pivot>
EOF
```
No commits: leave `code_context.md` alone.

## Step 4 — Learnings and goal reasons

For each goal marked **B** or **A**, load
`~/.claude/skills/compass/scripts/compass.sh prompt close-conditional-flows --section "Step 4.1a — Reason capture for blocked/abandoned goals (P14)"`.

### Step 4.5 — Log learnings with conflict check (mandatory)

```bash
~/.claude/skills/compass/scripts/compass.sh log-learnings-batch <namespace> - <<'EOF'
[{"text": "<learning>", "tags": [...], "learning_type": "fact", "reconcile": true}]
EOF
```
Keep each `learning_id` for the zone and boost lists. If a result carries
`reconciliation_action: "pending"`, a `contradiction_candidate` or `require_conflict_resolution`,
load `~/.claude/skills/compass/scripts/compass.sh prompt close-conditional-flows --section "Step 4.5 — Result handling (reconciliation, contradiction, cross-namespace conflict)"`.

## Step 5 — Backlog match

Only when `backlog_match` has candidates (never `excluded_same_session`): one screen, one line each,
`[BACKLOG MATCH] "<item>" looks resolved → clear it? (default: yes)`, Enter accepts all. A
`confidence: low` candidate (shared an identifier and little else) defaults to **keep**. Accepted
items: load `~/.claude/skills/compass/scripts/compass.sh prompt close-conditional-flows --section "Step 5 item — BACKLOG MATCH"`.
Tally the screen as `checklist`.

## Step 6 — Reality and close

**Reality rule:** `reality.md` says what is true now, not what happened; git log is the changelog.
Add a "What exists and works" bullet only when a capability a future session must know about
appeared or changed, and remove the bullets it supersedes. Keep that section under ~20 bullets.
A half-done plan file becomes one Tactical bullet citing its path ("Plan `<path>`: tasks N–M open"),
never one bullet per task; tick the checkboxes for tasks that landed before you close.

One `close-apply` call with `{zones, boosts, reality_ops, screens, close}`. Start from `bundle_skeleton`
(goals, high-confidence backlog `remove` ops and boost ids are filled): add `learnings` and `note`,
prune `boosts`, settle `bundle_review.needs_input_goals`, add each flagged removal you confirmed. Shapes:
`~/.claude/skills/compass/scripts/compass.sh help close-apply`.
- `reality_ops`: one op per add, remove or replace (`replace` edits in place), including BACKLOG MATCH
  removals and every `close_steps` chore. `remove` and `replace` take the 8-char hash as `hash_or_text`
  (`list-reality-bullets <namespace> --full` lists them), never the text (`"position": "first"` on an
  append starts the section); a `section` must be a leaf from `reality_sections`; `close.reality` is `""`.
- `boosts`: `{"learning_ids": [...]}` from `boost_candidates`, never `texts` (cut to ~60-80 characters, so
  the match fails with "Learning not found").
- `close` carries `completed` and `incomplete` from the todo state (the skeleton uses `goal_progress`). A goal
  with a conditional outcome ("edit now, else backlog") also gets `close.goal_outcomes`:
  `delivered`|`deferred-to-backlog`|null per goal.
- `screens`: the screens that waited for a response (`batch`, `reason`, `conflicts`, `checklist`,
  `question` for any other question), or `[]`.
- Then `verify-reality <namespace> '<JSON array>'` on the response's `unverified_hashes`.

A full-rewrite `update-reality` or a deep close instead loads
`~/.claude/skills/compass/scripts/compass.sh prompt close-conditional-flows --section "Step 6 — Close without close-apply"`.

Confirm: `✓ Closed. <N> learning(s) recorded. Reality updated (or "unchanged").` Then return
`{"result": "closed", "namespace": "<ns>", "learnings_count": N}`.
