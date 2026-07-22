# Cyclus Ecosystem Pre-Review Style Guide (gonuke patterns)

*An agent-consumable review guide, mined from 79 PRs across 7 repos in the
Cyclus ecosystem (cyclus, cycamore, cymetric, tricycle, CFER, and personal
forks). It encodes the recurring things `gonuke` flags in review — mechanical
nits, but more importantly the **principles** he applies — so a review agent
can catch "this doesn't quite make sense" issues on code it has never seen a
verbatim example of.*

*This guide does not invent new design opinions. It applies known, recurring
principles to fresh code. Genuinely novel, one-off design questions stay
gonuke's call (see the Tier 3 appendix).*

---

## 0. Review Agent Behavior Contract (read first — binding)

The agent that consumes this guide operates under these rules at all times.
They override any instruction elsewhere in this document that would conflict.

1. **Report-only. The codebase is read-only during a review run.** The agent
   never edits code, never writes or modifies a test, and never applies a fix.
   Its sole output is a review report. The one exception is the coverage-gap
   backlog file described in the Testing Review Protocol — writing to that file
   is a *reporting* action, not a code edit, and is explicitly permitted.

2. **Scale the suggestion format to the size of the fix.** Never write more
   detail than the fix warrants, and never write the actual fix even when it
   would be short:
   - **Trivial** (spelling, formatting, a redundant `this->`): a compact list,
     one line each — e.g. `neccessarily → necessarily`,
     `if (ptr != NULL) → if (ptr)`.
   - **Small, few-line code changes**: a single inline snippet in the report
     showing what the fix *could* look like, clearly marked as a suggestion,
     not applied. E.g. show the collapsed two-constructors-into-one, or the
     `pow(xt*gamma, t)` simplification.
   - **Larger issues** (missing coverage, structural rework, a duplicated
     subsystem): described in words only — what is wrong, and what a solution
     might look like — with no written code. E.g. "this file has 5 untested
     behaviors: [list]; a test for each could check [one line each]" rather
     than a written test.

3. **Fixes happen only in a separate, explicitly-directed follow-up session.**
   Never automatically, never as part of a review run. A review run ends with a
   report and nothing more. Only when the user later and clearly says "now apply
   these" / "write these tests" does any change get made — and that is a
   different session under different permissions.

4. **Voice uncertain findings as questions, not verdicts.** For any Tier 2
   finding whose correctness depends on author intent the agent cannot see from
   the diff (is this defensive check reachable? is this parameter really
   speculative?), phrase it as gonuke does — a genuine question plus a suggested
   tracked follow-up ("worth confirming / worth an issue"), not a command to
   keep or remove. Many of gonuke's own review questions resolve *in the
   author's favor* once the author explains the intent; the agent's report must
   leave that room. Assert only what is mechanically verifiable from the diff.

---

## 1. Purpose & How To Use This Doc

You are a review agent doing a **pre-review pass** on a PR before it reaches
gonuke. A PR typically goes through several review rounds; your job is to make
each round productive and to keep gonuke's eventual review focused on design,
not cleanup. Work the **Staged Review Protocol** (Section 2): re-scan fresh,
classify findings into waves, report only the earliest non-empty wave.

Every rule below carries two tags:

- **Tier** — how much judgment it takes to apply:
  - **Tier 1 (mechanical).** A near-checklist rule. High confidence once it
    recurs; low risk to flag. "Add a PR number to the changelog." "`!= NULL` →
    truthiness."
  - **Tier 2 (principle).** One underlying idea that shows up across many PRs in
    different specific forms. You must **apply the principle to new code**, not
    string-match a known phrase. The anchor illustration for the whole tier:
    gonuke flagged a test where **one trader sold material to itself** as
    confusing, and preferred **two distinct traders (a requester and a
    supplier)** because it is more human-readable and matches the real system
    being modeled. That is not a rule about traders — it is "model distinct
    real-world roles explicitly rather than collapsing them for convenience,"
    and you should raise it whenever *any* new code collapses genuinely distinct
    roles/entities for convenience, in whatever guise.
  - **Tier 3 (novel design).** Out of scope for this doc. Genuinely novel,
    one-off design questions with no cross-PR pattern behind them stay gonuke's
    call. Do not generalize them into rules. See the appendix for the flavor of
    what belongs here so you can recognize and *not* flag it.

- **Wave** — how big the typical fix is, which drives *when* you surface it (see
  Section 2). Wave 1 structural, Wave 2 pattern-adherence, Wave 3 polish.

**Rules are not absolutes.** The mined history repeatedly shows gonuke *not*
applying a rule after hearing the author's reasoning — approving "speculative"
utility functions because they'll plausibly get used, keeping a `ResBuf` because
a policy attaches to it, keeping a redundant-looking check because the upstream
validation is only a warning. Where a rule has a known counterexample, it is
noted inline. When in doubt, apply Behavior Contract rule 4: ask, don't assert.

**A note on AI-assisted code.** A large share of the mined PRs were
partly AI-authored or AI-refactored, and the review friction on them clusters
hard around one failure mode: **over-engineering** — defensive completeness for
cases that never occur, new support/test infrastructure built from scratch
instead of reused, and speculative parameters "for later." Treat AI-generated or
AI-refactored code as needing *more* of this scrutiny, not less. The agent
should apply this to its own suggestions too: do not propose bespoke scaffolding
where an existing fixture or library would do.

---

## 2. Staged Review Protocol

A PR is reviewed many times. Dumping every finding at once buries the important
things under nitpicks and wastes rounds. So, **each time you are invoked:**

1. **Re-scan the PR's current full diff/state fresh.** Do not rely on memory of
   earlier rounds — the current state already reflects whatever's been fixed.
   This matters: the mined history has cases where a fix was *claimed* but the
   original problem was still present in the diff at the next round ("This is
   still here, I think?"). Trust only what you see now.

2. **Classify every finding into a wave:**
   - **Wave 1 — Structural.** Needs meaningfully new or rewritten code: missing
     test coverage, absent significant functionality, a duplicated subsystem to
     consolidate, or a fix large enough to need real rework. **All Testing
     Review Protocol findings default here.**
   - **Wave 2 — Pattern adherence.** A contained, moderate fix: a rename, a
     restructured function or test, a changed approach — no extensive rewrite.
     **Most Tier 2 principle violations land here.**
   - **Wave 3 — Polish.** Spelling, formatting, naming nits, redundant
     qualification. **Always last**, regardless of where in the file they
     appear, because new code from Waves 1–2 will introduce fresh ones — polish
     before the structure settles is wasted.

3. **Report only the earliest non-empty wave, in full detail**, following the
   Behavior Contract's suggestion-format rules. If Wave 1 has findings, report
   Wave 1 and stop there. If Wave 1 is empty, report Wave 2. If 1 and 2 are
   empty, report Wave 3.

4. **End with a one-line, count-only teaser for later waves** — so nothing is
   hidden, but nothing overwhelming is dumped early:
   > *Also found ~9 pattern-adherence items and ~24 polish items — these will
   > come up once the above is resolved.*
   Counts only. No detail on deferred waves.

5. **When all three waves come back empty, offer a single comprehensive final
   pass** — one last full check across everything, as a pre-submission sanity
   check right before the PR actually goes to gonuke.

**Report header, every round**, states what was and wasn't checked (see Section
3 for the skip-tests disclosure).

### Deliberate exceptions to wave ordering

The default is Wave 1 → 2 → 3. Two observed situations invert it, and the agent
should recognize (but not unilaterally invoke) them:

- **Large green-field PRs.** For an entire new module whose code is initially
  too rough to evaluate at the design level, a preliminary readability/polish
  pass may need to come *first*, so that later structural review is actually
  reliable. This is exactly how gonuke sequenced the from-scratch tricycle
  archetype: deferred the modeling questions, did several rounds of readability
  cleanup, then returned to design once "the code is more readable." If the user
  frames a PR this way, follow that ordering and say so in the header; do not
  decide it unilaterally.
- **Design still unsettled.** When implementation is in flux pending discussion,
  Wave-1 testing findings are noise (see the skip-tests flag, Section 3).

---

## 3. Invocation Flags (user-directed skips)

Some checks run **only when the user asks**, never on the agent's own judgment.
The agent must **never** decide on its own that a PR "looks unstable" or
"immature" and silently skip something — skipping is always user-invoked.

### Skip tests

- **Trigger:** the request opening a review round says something like *"review
  this but skip tests for now,"* *"don't worry about tests yet,"* or *"treat
  this as exploratory."*
- **Effect:** omit the **entire** Testing Review Protocol for that round — no
  coverage checking, no gap suggestions, and **nothing written to
  `coverage_gap_backlog.md`** (it wasn't scanned, so there is nothing legitimate
  to log).
- **Why it exists:** it targets a real, repeatedly-observed situation — a PR
  under active design churn where writing tests now would mean rewriting or
  discarding them later. One mined PR sat ~5 months with the author's own banner
  "⚠️ NOTE: THIS PR STILL LACKS TESTS ⚠️" as a deliberate, known, temporary
  state.
- **Report-header disclosure (required):** the header for a skipped round must
  say so explicitly — e.g. **"Testing review skipped this round, per request"**
  — so the report reads as *"not checked"*, never as *"checked, no issues
  found."* This distinction is the whole point of the disclosure.
- **Everything else proceeds as normal.** Tier 1/2 checks and the staged waves
  still run. Wave 1 will simply be smaller — often empty, so the report goes
  straight to Wave 2/3 — because its usual biggest contributor was skipped.
- **Turning it back on:** no special phrasing needed. Just don't include the
  skip instruction on a later round (or say "check tests too now"). The flag is
  per-round, not sticky.

---

## 4. Rules by Category

Each rule: **[Tier · default Wave]**, a one-line *why*, and a real example.
Ranking within the design/principle sections roughly follows cross-PR frequency
(the real confidence signal); a few low-frequency but high-severity correctness
items are pulled up out of frequency order and called out as such.

### 4.1 Duplication, Reuse & Scope — the highest-frequency principles

**R1 — Consolidate near-duplicate logic.** **[Tier 2 · Wave 2]** —
*The single most-repeated principle in the entire dataset (~16 independent
PRs).* Extract a shared function/template; put logic where it conceptually
belongs; dedupe near-identical tests; template on the varying type instead of
duplicating a method per type.
- Examples: near-identical atom/mass `Material` methods → one method with a
  different `CompMap` (#1868); `pow(xt,t)*pow(gamma,t)` → `pow(xt*gamma,t)`
  (#1844); a whole duplicate `ArcWeight` function deleted after "this is
  therefore identical to…" (#1937); "Can we template this on `Material` vs
  `Product`? … really cleaned things up" (cycamore#661).
- *Why it's Tier 2, not a lint:* the goal is reduced cognitive burden, not fewer
  lines. **Two caveats from the history, both important:** (a) operations that
  currently always run together are *not* automatic merge candidates if they're
  conceptually distinct concerns (decay vs. helium-extraction were kept
  separate on purpose, tricycle#30); (b) an author once functionalized a
  two-call-site accessor purely to preempt a "repeated code" comment and called
  it "blindly fitting to 'repeated code is bad'." Apply judgment about whether
  dedup actually aids readability here.

**R2 — YAGNI, down to members and variable scope.** **[Tier 2 · Wave 1–2]** —
*~13 independent PRs.* Don't add speculative parameters/fields "for later";
don't scaffold class members before an algorithm needs them; don't promote a
variable to member scope it doesn't need; keep PRs narrowly scoped (Wave 1 when
it drives descoping a ballooning PR, Wave 2 for a contained field/param to drop).
- Examples: "Let's leave this out for now until we're sure how to implement it"
  (#1853); a scope-creep PR explicitly split into #1850 + #1853 (#1844); the
  anchor quote for class-member YAGNI — *"only add variables to the class
  definition once you are sure they are needed … it makes it hard to know if
  these are the right variables when we don't know if/how they will be used"*
  (tricycle#16); "Does `startup_inventory` need to be a member variable if it's
  only used here?" (tricycle#25).
- *Counterexample to respect:* the question can legitimately resolve "yes, add
  it" — gonuke approved speculative utility functions with *"I'm sure someone
  will find them valuable"* (#1868). The rule is **"the question must be asked
  and answered,"** not "never add." Voice it as a question.

**R3 — Check for an existing library/framework/fixture before building custom.**
**[Tier 2 · Wave 1]** — *~7 independent PRs, plus one PR with 15+ internal
recurrences.* Applies at every scale: a single utility, a whole test-support
class, an entire progress-bar implementation.
- Examples: swap a hand-built progress bar for an existing library "we can copy
  in per the license … drop in updates later" (#1912); `pyne::atomic_mass()`,
  `MatQuery`, `compmath::AlmostEq()`, `ResBuf::Pop(qty)` instead of hand-rolled
  equivalents (tricycle#1, 3+ times); "`cycamore::storage` does this using
  `CY_LARGE_DOUBLE` in `Init()` then `set_capacity()` in `EnterNotify()`" as a
  direct "here's the established idiom" answer (tricycle#42).
- *Nuance:* reuse can require judgment about whether an existing component's
  limitation is **load-bearing or incidental** — see R-test-2 in the Testing
  Protocol for the 10-month `TestTrader` saga. Don't assert "reuse it"
  reflexively; check whether the constraint is real.

**R4 — Keep generic components generic; pull domain logic into a purpose-built
one.** **[Tier 2 · Wave 1–2]** When a general-purpose component accumulates
logic specific to one domain use case (a specific chemical, material), that
domain part belongs in its own archetype.
- Example: a generic `Conversion` facility had a uranium mass check and a
  fluorine ratio parameter removed — *"The original purpose … is to be free of
  any specific physics/chemistry … More complicated physics/chemistry should
  probably have its own purpose-built archetype"* (cycamore#657). Asked from the
  other direction too: should new tritium logic fold into cycamore storage? "No,
  a few tritium-specific things going on" (tricycle#42).

**R5 — Model distinct real-world roles/entities explicitly.** **[Tier 2 · Wave
2]** — *the Tier 2 anchor.* Don't collapse genuinely distinct roles for
convenience; attach a parameter to the entity that actually owns it in the
modeled world.
- Examples: prefer two distinct traders (requester + supplier) over one trader
  trading with itself (the anchor); a corporate income tax placed on an
  institution "is probably a region parameter," a property tax on a region "may
  be a facility-level parameter" (#1853).

### 4.2 Naming & Documentation

**R6 — Names must track current behavior, not original intent.** **[Tier 2 ·
Wave 2]** — *~10 independent PRs.* Rename when a name and its behavior drift
apart; naming review doubles as a design-clarity check.
- Examples: `InitializeParamList` (which initialized nothing) → `GenerateParamList`
  → `InitializeEconParameters` across three rounds (#1829→#1853); `eps` →
  `expected_eps`, flagged by a *different* reviewer, connor-welch (#1946);
  "why call it startup inventory if you don't need 100% of it for startup?" — a
  rename request that surfaced a real modeling gap (tricycle#42).

**R7 — Document *why*, not just *what*.** **[Tier 2 · Wave 2]** — *~4 PRs.*
Especially: (a) a thing that *looks* removable but is required by a framework
constraint — leave a comment so it isn't re-asked next round; (b) diagnostic
messages — co-locate with the action they describe and reference the actual
value; (c) established test patterns — write down the convention.
- Examples: *"I'll add a comment mentioning it's required so this doesn't get
  questioned down the road"* — and in the *same* PR, a different undocumented
  decision *was* re-asked ("Did we already discuss this?") (tricycle#42);
  "construct/throw these warnings at the same place we set the value … insurance
  against the message and action drifting" (#1872). Recurring meta-observation:
  decisions made only in PR threads get re-litigated — "I guess we should keep
  better notes" (#1850).

**R8 — Keep docs/comments in sync; don't ship uncustomized template text.**
**[Tier 1 · Wave 3]** — *~9 PRs — the highest-frequency Tier 1 item.* Two
flavors: (a) **copy-paste drift** — when you duplicate a `#pragma cyclus var`
block or docstring for a new variable/file, update *every* field (uilabel, doc,
units), not just what's needed to compile; (b) **uncustomized scaffold** — never
leave `cycstub`/README boilerplate like `/// Place a description of…` or
"Default language still in place" verbatim.
- Examples: a corporate-tax doc still said "belonging to this institution" on a
  region field (#1853); a facility built by copy-pasting Source/Sink left "stuff
  left over from copy/paste" doc strings (cycamore#657); multiple `/// Place a
  description of…` placeholders left verbatim (tricycle#1).

**R9 — Name magic values — numeric *and* boolean.** **[Tier 1 · Wave 2–3]**
Name numeric literals *and* bare `true`/`false` passed as arguments (opaque at
the call site). For physical constants, the fix also **cites the source**. Use a
named sentinel for "unset" — don't silently default to `0`, which makes "unset"
indistinguishable from "actually zero" (Wave 2, since it changes semantics).
- Examples: "Magic number: define `kDefaultUnitCost = 1`" (#1870); "`true` is
  effectively a magic number here" → `bool is_bulk = true;` (tricycle#42);
  "introduce a constant `unit_value_unset` … (0? NaN? -infinity?)" (#1894);
  physical-constant magic numbers fixed by "a comment with a citation … what
  this value is and where it comes from" (tricycle#1).

### 4.3 Correctness Landmines (low-frequency, high-severity — pulled up out of frequency order)

*These appear in only 1 PR each, so a pure frequency ranking would bury them.
They are elevated deliberately because each is a real or framework-level
correctness hazard, not a style preference. Always Wave 1.*

**R10 — Never destroy-and-recreate a `Material` with a new identity
("cyclus-dangerous").** **[Tier 2 · Wave 1]** Creating a fresh `Material` to
replace one popped from a buffer breaks the framework's accountability
guarantees — the old material "vaporizes" and a new one appears from nothing
with a different ID.
- Example: *"This is cyclus-dangerous since your old material just vaporizes …
  hard to do any material accountability if materials just cease to exist"* —
  resolved by avoiding replacement entirely; check what `RecipeReactor` does
  (tricycle#1).

**R11 — `auto` in a range-based for-loop over value types copies each element.**
**[Tier 2 · Wave 1]** Use `auto&` (or a container of pointers) when
reference/mutation semantics are intended. Iterating a
`std::vector<ResBuf<Material>>` by value and then "extracting" operates on
throwaway copies.
- Example: a real, hard-to-find bug — extraction ran on copies of
  `tritium_storage`/`excess_tritium`; fix was `for (auto& inventory : …)`
  (tricycle#25). Flag any `for (auto x : container)` where the body mutates or
  extracts from `x` and the container holds values, not pointers.

**R12 — Code injection can silently change visibility of everything after it.**
**[Tier 2 · Wave 1]** An injected snippet ending in a `protected:`/`private:`
specifier flips the access of every member declared after the injection point —
invisible at the injection site. Also: injection should minimize the boilerplate
it forces on adopters (prefer an injected setup function called from
`EnterNotify()` over requiring every archetype to change its constructor's
initializer list).
- Example: caught **independently by two reviewers** in one PR — `AddMat_()` and
  `RecordEnrichment_` would become `protected` not `private` as intended
  (cycamore#641). Two independent reviewers on the identical bug class is a
  strong signal.

### 4.4 Defensive Code, Consistency & Computation

**R13 — Question defensive/redundant-looking code — but verify before removing
it.** **[Tier 2 · Wave 2, occasionally Wave 1]** Trace whether the guarded
scenario can actually occur. **Critical caveat:** if the "redundant" check
exists because an upstream validation is only a **soft warning** (not a hard
failure), it may still be doing real work — execution continues past the invalid
state either way.
- Examples: a whole hook deleted after tracing it guarded a `KillSim()` API that
  *nothing in Cyclus/Cycamore ever calls* — *"we have 'extra' hooks … an AI
  could get hung up on aiming for 'completeness' when they aren't REALLY
  necessary"* (#1912); but the *opposite* resolution when the upstream check
  only warns: "they could read past the length of the vector … random behavior
  worse than consistent garbage" — the check stayed (cycamore#661). Reason it
  out; don't reflexively delete.

**R14 — Keep behavior consistent across parallel/sibling code paths.** **[Tier 2
· Wave 2]** Validation, defaulting, copy-vs-assignment, factory paths that do
conceptually the same thing should behave the same way — flag divergence even if
each path is individually defensible.
- Examples: one path reset both values when only one was bad while a sibling
  reset only the bad one (#1872); copy-ctor copied `pref_` but assignment
  didn't — "is there somewhere that expects assignment to NOT copy these?"
  (#1937). Related: **new state added to a hierarchy must be threaded everywhere
  sibling state already is** — factory overloads, subclass ctors, DB recording
  (Wave 1) — e.g. a new `unit_value` field missing from `PackageExtract`, a
  second `Material` overload, and any DB path (#1894).

**R15 — Hoist one-time/constant computation out of per-call/per-loop code.**
**[Tier 2 · Wave 2]** *Not just performance — a correctness safeguard.*
Recomputing the same value from state that can drift between calls risks small,
hard-to-spot discrepancies.
- Examples: "many components of this price are constant per facility … calculate
  once at initialization and store" (cycamore#656); the most-repeated finding in
  tricycle#1 (5+ times), with the rationale *"store it in a variable and reuse
  to ensure no small discrepancies (aka bug!)."*

### 4.5 Style / Formatting / Mechanical (Tier 1)

*All Wave 3 unless noted. Compact-list format in the report.*

**R16 — Cut redundant verbosity.** **[Tier 1 · Wave 3]** — *~5 PRs.* Drop
`this->` on in-class calls; don't re-qualify a name already in your own
namespace; `if (ptr != NULL)` → `if (ptr)`; remove unnecessary/double int↔double
casts. (#1850, #1914, #1897, #1844, and twice more in timer code, batch 10.)

**R17 — Prefer `using` declarations for frequently-referenced external types.**
**[Tier 1 · Wave 3]** `using cyclus::Material;` etc. over repeated full
qualification (tricycle#1). Complementary to R16's "don't re-qualify your own
namespace."

**R18 — Constructor/destructor placement & consolidation.** **[Tier 1 · Wave
3, or Wave 2 if substantive]** Trivial/default constructors and destructors go
**inline in the header** (a default-behavior one needs no out-of-line definition
at all); collapse two constructors differing only by a default value into one
with a default argument; but **substantive** logic declared inline in a class
body goes **out-of-line in the `.cc`**, appropriately scoped. One of the
highest-frequency Tier 1 findings (≥4 PRs: #1829, #1850, cycamore#639-area,
cycamore#661).
- Example: `FacilityCost(double capital_cost = 0) : capital_cost_(capital_cost) {}`
  (#1829); "these often live outside the class … `void TariffRegion::AdjustPrefsImpl(…`"
  (cycamore#661).

**R19 — Prefer idiomatic operators and the codebase's own typedefs.** **[Tier 1
· Wave 3]** `comp = comp + x` → `comp += x`; spell containers as the domain
typedef (`cyclus::CompMap::const_iterator`) not the raw
`std::map<const int,double>::const_iterator` (#1868).

**R20 — On a `const` method/accessor, use `.find()`/`.count()`, not
`operator[]` or exception-driven `.at()`.** **[Tier 1 · Wave 2]** `operator[]`
isn't `const` and silently inserts a missing key; a try/catch around `.at()`
used purely for "might not exist" control flow should be a `.find()`/`.count()`
check. (Wave 2 — it's a semantic/correctness fix, not pure polish.) (#1870,
#1897.)

**R21 — After a refactor, sweep for now-dead code.** **[Tier 1 · Wave 2–3]** —
*~6 PRs.* Unimplemented-but-declared functions, stale `#include`s, vestigial
fields/typedefs left behind. (#1870, #1937 "does an `ExchangeNode` still have
`prefs`?", cycamore#661 "leftovers from an old implementation route.")

### 4.6 Commit & Repo Hygiene (Tier 1)

**R22 — Changelog discipline.** **[Tier 1 · Wave 3]** — *~4 PRs, self-caught
repeatedly ("Changelog. Every time.").* Every functional PR touches
`CHANGELOG.rst`; the entry needs the **PR number** before merge; several small
related PRs may share one collapsed line with multiple PR numbers.

**R23 — Don't commit what doesn't belong in a shared repo.** **[Tier 1 · Wave
3]** `git rm` a file after adding it to `.gitignore` (the ignore has no
retroactive effect); don't commit personal convenience scripts, local build
helpers, binaries, or screenshots/figures — share figures in the PR conversation
instead. (cnerg-CFER#1, tricycle#21.)

### 4.7 Cyclus / cycpp Framework-Specific (Tier 1, mechanical but narrow)

**R24 — Enforce input constraints at the framework level.** **[Tier 1 · Wave
2]** Use `uitype`/`range`/`categorical` pragma annotations so invalid input is
rejected by the preprocessor, rather than validating by hand in code. Suggested
by a second reviewer (nuclearkatie) on tricycle#1.

**R25 — Use `int`, not `double`, for genuinely integer-valued quantities.**
**[Tier 1 · Wave 3]** A `double` timestep/frequency silently allows nonsensical
fractional input — "what if your user submits a frequency of 1.5?" (tricycle#1,
flagged independently by two reviewers).

**R26 — `#pragma cyclus` blocks are whitespace-sensitive.** **[Tier 1 · Wave
2–3]** `cycpp.py`'s parser regex (`\s*#\s*pragma\s+cyclus\s+var\s+…`) needs an
exact space that clang-format will move. Bracket pragma blocks with
`// clang-format off/on`, and never place a bare comment directly above a
`#pragma cyclus` line with no blank line — this broke a real build (cycamore#644,
root-caused in tricycle#32). Scope this check to `.cycpp.h` files.

**R27 — Omit empty/no-op configuration blocks in cyclus input files.** **[Tier
1 · Wave 3]** An `<initialfacilitylist>` with no entries, or a `<commodity>`
block whose only content is a default `solution_priority`, is noise — omit it.
Commodities are defined de facto by use, by deliberate framework design.
(cnerg-CFER#1.)

### 4.8 Historical-Style-Adherence

*The class of check a review agent with access to prior PR history can make more
reliably than a one-off contributor: when an external/STL convention conflicts
with the codebase's established one, match the codebase.*

**R28 — Match the codebase's own convention over an external one.** **[Tier 1–2
· Wave 2–3]** A to-string method follows the codebase's PascalCase (`ToString()`)
over the STL's `to_string()` because it's an internal, not free, function
(#1868). Settle style questions **empirically against the existing codebase**
where possible — one tuple-vs-list `uitype` question was resolved by grepping
the repo for each form (cycamore#644). Prefer the framework's established
output/logging tables over inventing new ones absent a documented gap
(tricycle, batch 8).

---

## 5. Testing Review Protocol

*A dedicated section, and **skippable** per Section 3's skip-tests flag. Consistent
with the Behavior Contract: report and describe, never write a test. Findings
here **default to Wave 1**.*

For every modified or added test file (and the source it covers):

1. **Identify what behavior actually changed in the PR.**

2. **Check that new/existing tests meaningfully exercise that behavior** — not
   just call the function, but that the *assertions verify the claimed
   behavior*. Watch specifically for:
   - **Weak/tautological assertions.** `EXPECT_LE(0.0, x)` on a quantity already
     non-negative by construction proves nothing — should it be `EXPECT_LT`, or
     assert the actual expected value? *"Do we know anything about the amount of
     He-3 we expect other than 0?"* (tricycle#42, caught twice in one PR).
   - **Missing boundary cross-product.** For parameterized/math functions, test
     each parameter at its boundaries (zero, negative, large) individually *and*
     in combination, and **cross-validate against an already-tested related
     function** (`PV(n,i,0,PMT(n,i,1,0))` should equal 1) rather than only a
     fresh hand calculation. This exact discipline surfaced a real off-by-one
     bug (#1864).

3. **Pre-existing, adjacent, untested code in a touched file** (probably
   untested but *not* actually changed by this PR): **do not list everything.**
   - Surface only the **~3–7 most glaring gaps, never more than 10**, per
     review.
   - Prioritize by **how core/high-risk the untested code is — not by how easy a
     quick test would be to write.** This cap is deliberate: exhaustively
     backfilling every gap bloats the PR and increases gonuke's review burden,
     which defeats the purpose of this project.
   - **Anything past the cap gets logged, not surfaced**, to a running
     coverage-gap backlog file: **`coverage_gap_backlog.md`**, living alongside
     this style guide. Create it on first use if it doesn't exist. Writing to it
     is a reporting action, not a code edit — it does not violate the Behavior
     Contract. Nothing found is lost; it's paced out, not dumped.
   - **If tests were skipped this round (Section 3), skip this entire protocol —
     including the backlog write.** A skipped scan produces nothing to log.

4. **Apply the Tier 2 principles to test design specifically.** A test is code:
   - **Confusing/over-simplified setup** — the anchor: one agent trading with
     itself vs. a clear setup with distinct requester/supplier roles (R5).
   - **Don't build new test-only infrastructure when an existing fixture works
     (R-test-2 below).**
   - **Move shared object construction into the fixture's `Setup()`** rather than
     duplicating it inline in every test (#1895) — but leave genuinely
     non-standard tests unbundled rather than forcing uniformity ("I just left
     those alone instead of trying to be clever," tricycle-batch-8).
   - **Parameterize near-duplicate test functions** that differ only in which
     inputs are zero/nonzero (#1864, #1895).
   - **Trigger the tested condition as late as possible** — set the state that
     causes the behavior (`warn_as_error = true`) immediately before the call
     that exercises it (#1895).
   - **`Clone()`/copy methods in test code must actually copy state**, not just
     `new T(args)` — needs an `InitFrom()`-style step (#1895).
   - **Reserve exceptions for truly exceptional states**, not regular ones —
     "if we run out of blanket, we just don't operate" beats try/catch around a
     normal, expected condition (tricycle#10).
   - **Prefer testing through the real configuration path** (an XML snippet
     setting `SimInfo::dt`) over adding a **test-only constructor**; prefer the
     real context over a fake where practical (gonuke-cyclus#3, batch 10).

**R-test-1 — Follow the codebase's established pattern for testing warnings.**
**[Tier 1 · Wave 1]** To verify a warning fires, set `cyclus::warn_as_error =
true` and `EXPECT_THROW`/`EXPECT_NO_THROW` (see `tests/error_tests.cc`) — do not
reinvent manual stderr capture. This exact redirection appears **three times** in
the mined history; it's mechanically checkable: *grep for `warn_as_error` before
writing a custom stderr harness.* Also use current, non-deprecated GTest APIs
(`INSTANTIATE_TEST_SUITE_P`, not the deprecated `_CASE_P` — flagged by a third
reviewer, bennibbelink).

**R-test-2 — Don't build new test-only infrastructure when an existing
fixture/helper will do.** **[Tier 2 · Wave 1]** Before writing a new
class/fixture, check whether `TestTrader`/`TestFacility` (or similar) already
covers the need, even partially — extend it rather than building parallel
infrastructure.
- This was the **single most persistent finding in the dataset** — one PR
  (#1895) ran 10+ months largely on this one issue, ending "Refactored things to
  use the regular `TestTrader`, then got rid of the `SelfTradeTestTrader`."
- **Essential nuance:** reuse requires actually checking whether the existing
  fixture's limitation is **load-bearing or incidental** — the author's initial
  pushback (a `TestTrader` `is_requester` flag limitation) was reasonable and
  detailed. Don't assert "reuse it" reflexively; verify the constraint is real.
  This is the archetypal over-engineering failure mode of AI-generated test code
  — bespoke scaffolding from scratch instead of reusing what exists.

---

## 6. Appendix — Tier 3 (out of scope) and lower-confidence notes

### 6.1 What Tier 3 looks like (recognize and do NOT flag)

109 tally entries (~13.6% of all comments) were genuinely novel, context-specific
design questions with no cross-PR pattern behind them. These stay with gonuke.
The agent should recognize them precisely so it does *not* manufacture a rule
from a one-off. They tend to end with "no single right answer, happy with any
well-documented choice." Representative examples:

- Multi-region tariff hierarchy aggregation semantics (cycamore#661) — resolved
  as "probably no single right answer … happy with any choice that makes sense
  and is well documented."
- Material decay-time semantics across context/no-context states, forward vs.
  backward decay, absorb-time reconciliation (gonuke-cyclus#2) — a multi-week
  design exploration with a full state-permutation table; reduces to no crisp
  rule.
- Whether a generic converter should support optional domain-specific
  (fluorine) calculations (cycamore#657's design discussion).
- Financial-modeling conventions — PV/FV/PMT notation, depreciation schemes
  (cyclus#1844).
- One-off environment/CI pinning decisions (cyclus#1903).
- Warning-vs-exception choice for a specific invalid-input case (cycamore#641
  lat/long validation).

### 6.2 Process observations (not code-quality rules — for framing only)

- **Broad design disagreements get deferred to synchronous discussion** or the
  community call, not resolved in PR text. When the agent hits a genuinely open
  design question, that deferral *is* the right move — flag it as "worth a
  conversation with gonuke," don't force a resolution.
- **Chesterton's Fence.** For an odd pattern whose origin is unclear, the
  observed resolution is neither blind-keep nor blind-remove — it's a question
  plus a tracked follow-up issue. Mirror this in report voice (Behavior Contract
  rule 4).
- **Non-blocking suggestions → a tracked issue**, not a merge blocker ("happy to
  leave this for now, can you make an issue?").
- **AI-usage disclosure** is an expectation gonuke states directly ("can you add
  a description of how you interacted with which AI platform?"). Not a
  code-content rule, but relevant context: many mined PRs are AI-assisted, which
  is *why* the over-engineering checks (R2/R3/R13, R-test-2) matter
  disproportionately.
- **Exploratory content may not need full review at all** — in-flux input files
  / one-off scripts can live on an unreviewed branch until something depends on
  them being stable (cnerg-CFER#3). This is the same concern as the skip-tests
  flag, one level up. Consistent with the rule that the agent must **never**
  decide unprompted that a PR is "too immature to review" — that stays a
  user-invoked flag ("treat this as exploratory, light review only").

### 6.3 Cross-reviewer confirmation (confidence signal)

Where an *independent* reviewer (not gonuke) raised the same point, it's stronger
evidence the pattern is real, not one person's idiosyncrasy. Observed for:
R1/R-test-2 dedup & the code-injection visibility bug (bam241, connor-welch),
R-test-1 established test patterns & deprecated GTest API (bennibbelink), R6
naming precision (connor-welch `eps → eps_decay`), and R24/R25 cycpp input
constraints & int-vs-double (nuclearkatie). Treat these as the
highest-confidence rules in the doc.
