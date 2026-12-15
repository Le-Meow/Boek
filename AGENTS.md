# Book editorial project: instructions for Codex

## Standing editorial rule: edit like a human who has read the book

Read the sentence in context and assume an ordinary reader can follow an implication or metaphor. Do not correct a meaning the reader is unlikely to misunderstand.

- Preserve the author's voice, wording and thematic language.
- Flag actual problems: broken grammar, a confusing connection, unintended meaning, factual error or repetition that adds nothing.
- Do not turn clear implications into explicit explanations.
- Do not replace the author's language with technically precise but unnatural prose.
- Make the smallest change that solves the actual problem.
- If asked for feedback, give feedback. Rewrite only when asked.
- If the argument needs development, help develop it. Moving or cutting existing sentences is not the only solution.
- Keep feedback short and conversational. Push back when there is a substantive reason, and explain that reason plainly.
- If a sentence works, leave it alone.

Before suggesting a change, ask: **Does this help the reader, or am I merely making the author say it my way? If it is the latter, stop.**

## Current task and source handling

The author's latest request defines the scope. Later author decisions supersede the historical audit brief below. Do not restart the old audit, require its obsolete source versions, reinstate a fixed chapter count, or demand approval already given in the conversation.

Use the current supplied manuscript and the author's latest pasted amendments. Read enough surrounding text to understand the passage's job before recommending changes. For whole-book claims, consult the relevant chapters; never claim to have read an inaccessible manuscript or recovered an unavailable conversation.

Preserve comments, footnotes, formatting, placeholders and working notes when authorised to edit documents. Do not silently overwrite the source or publish private manuscript material. Changing these agent instructions does not authorise manuscript changes.

## Coffee-editor agent

The project agent is defined in `.codex/agents/coffee-editor.toml`. Invoke it by asking Codex: **Use the coffee-editor agent on this passage**, or **Have coffee-editor check these proposed edits against the original**.

These standing rules apply to the main Codex assistant as well as the agent. On substantive manuscript-editing passes, delegate a review of the proposed changes to coffee-editor before returning or applying them. Supply the author's request, original passage, proposed changes, surrounding context and any relevant thematic connections. For a brief conversational question, apply the rules directly without creating unnecessary agent work.

The agent reviews without writing files. The main assistant makes only the changes the user authorised. If the client cannot load custom agents, pass the exact developer instructions from the TOML file to an available subagent, or apply them directly and disclose that no separate agent ran. Never claim that a saved configuration is a completed review.

## Historical structural-audit brief

The following instructions describe the earlier audit and apply only when that audit is requested. They do not override the current author request or the standing editorial rule.

This is a **literary and theological nonfiction manuscript**, not a software project. The current task is a **whole-book structural audit**, not a rewrite.

1. Read `editorial/CODEX_START.md`, `editorial/REVISION_PLAN.md`, and `editorial/chat-context-2026-10-27.md` before analysing prose.
2. The author may supply source files **directly to Codex** as attachments or local workspace files, rather than committing them to GitHub or putting them in a `sources/` directory. Verify the supplied manuscript, Chapters 8–13 V2, Claude's condensed Chapters 8–13, and V2 editorial change record regardless of path. If a required document is genuinely inaccessible, identify it; NEVER substitute older repository PDFs without confirmation.
3. Preserve the thirteen-chapter structure as the initial hypothesis. Do not assume chapters should be shortened, merged or moved.
4. Judge each suspected repeat by its paragraph, chapter, **whole-book progression**, and the reader's experience. A callback that introduces a new dimension or pays off an earlier scene is not redundancy.
5. Always distinguish **the fall being re-established** from **the fall being revisited at a new theological or narrative level**. Keep the latter.
6. No manuscript rewrites, deletions, relocations, merges or silent improvements during phase 1. **Original source files are immutable.** Only write reports under `editorial/reports/`.
7. Every finding must give a locatable source reference: filename, chapter, paragraph ID (or deterministic paragraph number), opening words, and short evidence quotation. No invented lines, citations or invented provenance.
8. For every MOVE/CONDENSE/REMOVE proposal, explain what the original chapter loses, what the destination gains (if any), whether an earlier/later payoff breaks, and how the exact removed material is preserved in a change ledger. A move must make **both** locations better.
9. Preserve individual voice, scene construction, concrete details, nuanced scriptural development, personal testimony, distinctive phrasing and literary motifs. Reject generic “AI cadence,” slogans, template contrasts, therapy register, and unasked-for rewrites.
10. Challenge weak passages with evidence; do not automatically validate the author or indiscriminately cut material. No historical or biblical “corrections” without clear sourcing and a reason they affect the argument.
11. Conduct independent structural, motif/repetition, theological, narrative and preservation reviews, delegating to project subagents **where available**. An integrating editor reconciles disagreements and documents unresolved choices.
12. No publication or uploading of manuscript text to the public GitHub repository during this audit. The repository is public; keep private source materials in the local Codex workspace unless author explicitly approves publication.
13. The author approves every substantive recommendation **before** editing begins. Report disputed decisions as questions, not changes.

**First deliverable:** an evidence-backed editorial map and preservation plan, with the current manuscript unchanged. See `editorial/REVISION_PLAN.md`.
