# Advisor guide portability review

This checklist tracks proposed changes to `references/advisor-review-guide.md`. The initial advisor guide was renamed and copied without textual changes. Each item below must be decided and applied separately so its provenance and behavior remain reviewable.

## Explicit vendor-language scan

The initial scan found no occurrences of `Claude`, `Opus`, `Sonnet`, `Anthropic`, or `Codex` in the guide. There are therefore no literal Claude-specific passages to translate. The following passages are cross-agent compatibility or workflow concerns rather than vendor-name substitutions.

## Pending decisions

1. **Coverage backlog write exception — lines 21–25 and 528–541**
   - Current behavior permits writing `coverage_gap_backlog.md` during an otherwise report-only review.
   - Portability concern: filesystem permissions and review-only guarantees differ across agents, and the file location is underspecified.
   - MVP behavior in `SKILL.md`: report backlog candidates inline and do not write the file.
   - Proposed guide change: pending individual review.

2. **Separate-session requirement — lines 43–47**
   - Current wording requires fixes to happen in a separate session under different permissions.
   - Portability concern: session and permission models differ across products. The durable requirement appears to be a separate explicit user request, not necessarily a new product session.
   - Proposed guide change: pending individual review.

3. **Availability of prior PR history — around line 488**
   - Current wording refers to what an agent with access to prior PR history can detect.
   - Portability concern: neither agent should be assumed to have that history unless it is bundled, present locally, or supplied through an authorized integration.
   - Proposed guide change: pending individual review.

4. **Branch-comparison semantics — throughout Sections 1–3**
   - Current wording assumes a “PR” and its “current full diff/state” are already defined.
   - Portability concern: local agents need explicit working revision, reference revision, merge-base, and uncommitted-change semantics.
   - MVP behavior in `SKILL.md`: resolve the revisions and review changes relative to their merge base.
   - Proposed guide change: likely unnecessary if this remains workflow-level behavior in `SKILL.md`; pending confirmation.

5. **State across repeated review rounds — Sections 2 and 6**
   - Current wording describes repeated rounds and a later comprehensive final pass.
   - Portability concern: conversation persistence and compaction differ, so the guide must not rely on remembered findings.
   - Existing portable safeguard: re-scan the current repository state on every invocation.
   - Proposed guide change: likely unnecessary; pending confirmation.

## Review procedure

For each item:

1. Compare the current passage with the intended autonuke behavior.
2. Agree on one narrowly scoped replacement.
3. Modify only that passage.
4. Record the decision in the commit message or pull-request discussion.
5. Re-run the byte/content comparison deliberately; after the first approved edit, compare against the previous autonuke version rather than the original experimental file.
