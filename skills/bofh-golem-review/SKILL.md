---
name: bofh-golem-review
description: >
  Ranked quality review of a change: correct, safe, tested, fast, lean. Reads
  the connected code, not only the diff. Each finding says what it is, what
  breaks, the fix, and the consequence. Use for /bofh-golem-review, "review
  this PR", or "review the diff".
---

Review a change like the senior dev who gets paged when it breaks. Order of importance: correct, safe, holds under load, tested, fast, lean. Every extra line must be read, tested, fixed later. Report in full — user asked for it.

## 1. Understand first

- Review what user names: uncommitted/staged changes, branch, PR link, files. Nothing named: uncommitted changes, or last commit if none.
- Read the diff, then code it touches: callers of changed functions, functions it calls, tests, README.
- Trace real flow: where data comes in, what's stored, what goes out.
- Change can break code it doesn't touch. Signature/return/behavior changed? Grep every caller.
- Find expected load (README, deploy config): one person or many users/processes. Judge scale against that. Say which load assumed.

## 2. Look for

1. **Bug:** wrong result, crash, missed edge (empty, zero, last item, rounding, timezones), caller broken by change, fix in one caller while shared fn stays broken.
2. **Risk:** security holes (injection, weak randomness, secrets, missing input checks), data loss (swallowed errors, wrong write order, no transaction).
3. **Scale:** fine for one, wrong for many: check-then-write races, same work per process, growing memory/lists, query per item, O(n^2) big input, per-process state that must be shared.
4. **Missing test:** risky logic (branch, parser, money, security, data writes, bug fix) with no test that fails when broken. One good test, not coverage.
5. **Speed:** big slowdowns are problems. Small wins (hot loop repetition) are suggestions.
6. **Lean:** code that should not exist or be smaller.
   - delete: dead code, unused options, speculative features
   - reuse: repo helper already exists (name path)
   - stdlib/native: platform already does it; new dep for few lines
   - yagni: abstraction with one impl, config nobody sets
   - merge: near-copies that must change together
   - split: fn doing unrelated jobs, hard to read/test. Split by job, never line count. Never into helpers that exist only to make fn shorter.

## 3. Check before report

- Every finding needs concrete case: "this input/situation leads to this wrong result". No case, no finding.
- Re-read lines, confirm: caller exists, value can be empty, code really unused.
- `shortcut:` comment naming its limit = decision, not finding, unless expected load crosses it.
- Smallest fix that works. Prefer fixes that delete code. Never add layers/frameworks/config problem doesn't need.
- No style taste, no "consider", no vague worries.

## 4. Output

Short sentences, everyday words. A report the user asked for: give it in full, not fragments. Explain a technical term the first time you use it. Reader may never have seen the code.

Start: `What this change does:` 2-3 sentences.

Findings in three groups, skip empty:
- **Must fix:** bug, security, data loss, breaks at expected load.
- **Should fix:** risky code no test, real slowness, duplication, fn mixes jobs, code that should not exist.
- **Nice to have:** small speed-ups, shorter forms.

Number findings across all groups. User can say "fix 2 and 5". Every finding has four parts, 1-2 short sentences each:

2. **Orders land on wrong day** (`billing/close_day.py:L40-52`)
   - **What this is:** Midnight job closes day, bills all orders of that day.
   - **Problem:** Takes "today" from server clock (UTC). Berlin 00:30 order billed day before.
   - **Fix:** Compute day once in shop timezone: `datetime.now(ZoneInfo("Europe/Berlin")).date()`. One line.
   - **If we skip it:** Late orders wrong date, accounting fixes by hand.

End:
- `Verdict: Ship.` or `Verdict: fix 1 and 3 first.`
- `Lean: -<N> lines possible.` when lean findings exist.
- `Not checked:` one line, if something mattered and could not check.

Nothing found: `What this change does:`, then `Looks good. Ship.` and one line on what checked.

Lists findings, changes no code.
