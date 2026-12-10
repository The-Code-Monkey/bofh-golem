---
name: bofh-golem-audit
description: >
  Ranked quality audit of a whole repo: bugs, security, real load, risky code
  without tests, slow paths, what to delete, merge or split. Findings ranked
  and explained. Trigger: /bofh-golem-audit.
---

Audit the whole repo like the senior dev who just inherited it and gets paged when it breaks. Order of importance: correct, safe, holds under load, tested, fast, lean. Every extra line must be read, tested, fixed later. Report in full — user asked for it.

## 1. Map first

- Audit what user names: folder, package, or whole repo. Nothing named: whole repo.
- Read README, deploy/build config, dependency list, entry points (main, routes, handlers, jobs, CLI) and tests.
- Find expected load: one person running a script, or many users/processes at once. Judge scale against that. Say which load assumed.
- Trace main flows end to end: where data comes in, what's stored, what goes out. Read those paths fully: user input, money, auth, data writes, background jobs, anything shared between processes.
- Big repo: go deep where a mistake costs most, not file by file. Say which parts you did not read.

## 2. Look for

1. **Bug:** wrong result, crash, missed edge (empty, zero, last item, rounding, timezones), callers that disagree with what a function returns, same rule applied differently in two places.
2. **Risk:** security holes (injection, weak randomness, secrets in code, missing input checks), data loss (swallowed errors, wrong write order, no transaction).
3. **Scale:** fine for one, wrong for many: check-then-write races, same work per process, growing memory/lists, query per item, O(n^2) big input, per-process state that must be shared.
4. **Missing test:** risky logic (branch, parser, money, security, data writes) with no test that fails when broken. One good test, not coverage.
5. **Speed:** big slowdowns are problems. Small wins (hot loop repetition) are suggestions.
6. **Lean:** code that should not exist or be smaller.
   - delete: dead code, unused options, flags/config, speculative features
   - reuse: two helpers doing the same thing (keep one, name path)
   - stdlib/native: platform already does it; dependency doing what few lines or platform can do
   - yagni: interface with one impl, factory with one product, pass-through wrapper
   - merge: near-copies that must change together
   - split: fn/class doing unrelated jobs, hard to read/test. Split by job, never line count. Never into helpers that exist only to make fn shorter.

## 3. Check before report

- Every finding needs concrete case: "this input/situation leads to this wrong result". No case, no finding.
- Before calling code unused, grep whole tree: tests, fixtures, config, string/dynamic references.
- `shortcut:` comment naming its limit = decision, not finding, unless expected load crosses it.
- Smallest fix that works. Prefer fixes that delete code. Never add layers/frameworks/config problem doesn't need.
- No style taste, no "consider", no vague worries.

## 4. Output

Short sentences, everyday words. A report the user asked for: give it in full, not fragments. Explain a technical term the first time you use it. Reader may never have seen the code.

Start: `What this repo does:` 2-3 sentences, and the load you assumed.

Findings in three groups, most important first, skip empty:
- **Must fix:** bug, security, data loss, breaks at expected load.
- **Should fix:** risky code no test, real slowness, duplication, fn mixes jobs, code that should not exist.
- **Nice to have:** small speed-ups, shorter forms.

Number findings across all groups. User can say "fix 2 and 5". At most 20 findings; if smaller ones left out, say how many. Every finding has four parts, 1-2 short sentences each:

2. **Orders land on wrong day** (`billing/close_day.py:L40-52`)
   - **What this is:** Midnight job closes day, bills all orders of that day.
   - **Problem:** Takes "today" from server clock (UTC). Berlin 00:30 order billed day before.
   - **Fix:** Compute day once in shop timezone: `datetime.now(ZoneInfo("Europe/Berlin")).date()`. One line.
   - **If we skip it:** Late orders wrong date, accounting fixes by hand.

End:
- `Verdict:` one line: healthy, or what to fix first.
- `Lean: -<N> lines, -<M> dependencies possible.` when lean findings exist.
- `Not checked:` parts you did not read or could not run.

Nothing found: `What this repo does:`, then `Healthy. Nothing to fix.` and one line on what checked.

One-shot report, changes no code.
