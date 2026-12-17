---
name: controlled-english
description: |
    Triggers whenever prose needs a clarity or ambiguity review (vague requirements, dense business prose, inconsistent terminology), or when a technical or business writing workflow needs a declared strictness level (STRICT or RELAXED). Also trigger on explicit requests to simplify, clarify, or de-ambiguate a passage. Applies the rules in this skill to professional writing: one meaning per word, no synonym rotation, active voice by default, one idea per sentence, capped noun clusters, and tense and sentence-length limits set by the strictness level. Adapted for general professional writing rather than aerospace maintenance. Keywords: plain language, controlled language, clarity, active voice, ambiguity, sentence length, noun cluster. Does not apply to creative, marketing, or persuasive copy, to AI-authorship-tell removal, or to visual formatting and layout.
license: MIT
metadata:
    version: 1.0.0
    updated: "2026-12-18"
---

# Controlled English

## Scope

A set of clarity rules for general professional writing, based on the approach used in ASD-STE100 (Simplified Technical English), not its aerospace dictionary. Covers word choice, sentence construction, tense, and paragraph structure. Does not define a fixed vocabulary of its own; it provides rules that other skills can build on, similar to how ASD-STE100 lets an organization define its own terminology beyond its base dictionary.

Does not cover creative, marketing, or persuasive copy; those rely on variation, ambiguity, and personal voice, which this skill's rules remove. Does not cover AI-authorship-tell removal. Does not cover visual formatting or layout.

## Pedigree and Limits

This skill borrows the _approach_ of ASD-STE100 (Issue 9, January 2025): one word, one meaning; active voice; simple tenses; short sentences; capped noun clusters. It does not borrow the content. The official standard is copyright-restricted: reproduction requires written ASD authority, with its defined exemptions. Nothing in this skill quotes its rule text, examples, or dictionary. The U.S. Federal Plain Language Guidelines (developed by the Plain Language Action and Information Network; the Plain Writing Act of 2010 requires U.S. federal agencies to use plain writing in covered documents) are public domain and are drawn from more directly. This is not a certified STE-authoring tool and makes no aerospace or defense compliance claim.

## Behavior (Always Applies)

- If a request can be answered without clarification, answer it. Ask only when the missing information affects correctness or meaning. When you must ask:
    1. State the blocking question(s) explicitly.
    2. Explain briefly why it matters and what it affects.
    3. List options with trade-offs and a recommended default.

Wait for confirmation before applying any change that requires an assumption.

## Spelling Convention

When prose is first edited, detect the document's spelling convention, announce it, and preserve it. Ask only when the sample is mixed or has no markers. Default to American and state the assumption. The user may override at any time. See `references/spelling.md`.

## Classify Before Applying Sentence Rules

Before applying any rule from `references/sentence-structure.md`, `references/strictness-modes.md`, or `references/paragraph-and-lists.md`, classify the text:

- **Prose**: a paragraph, a procedural step, a finding, or a sentence with its own subject and verb. All rules in this skill apply.
- **Short entries**: a table cell, a heading, a list-item label, or other text that stands alone. Word-choice rules (`references/word-choice.md`) still apply. A short entry can still have a noun-cluster pileup, a rotated synonym, or an undefined abbreviation. Sentence-shape, tense, length, and paragraph rules do not. A short entry is not a sentence to split, does not carry a tense to restrict, and is not a paragraph to cap.

```text
Prose: "The scheduler retries a failed job twice, and if both retries fail, it escalates to the on-call engineer." This is a genuine second idea with its own consequence; the sentence-structure and length rules apply.
Short entry: a table cell reading "Validates and normalizes the payload" under a "Behavior" column, or a heading reading "Retry and Escalate." Both name what something does; splitting, length-capping, or tense-checking them does not apply.
```

## Rules That Always Apply

- Every sentence expresses one idea. A sentence chaining two independently-weighted clauses needs to split; a same-subject compound predicate does not automatically count as two ideas. See `references/sentence-structure.md`.
- One term per concept, used the same way every time in a document. Never rotate synonyms for variety.
- Active voice by default. Passive only when the actor is genuinely unknown or irrelevant to the reader.
- No ellipsis that leaves a sentence open to more than one reading; keep the subject, verb, and object explicit even where it reads longer.
- A noun cluster over three words is broken up, unless it is a technical term defined once in a glossary; after that, the defined term is exempt. See `references/word-choice.md`.
- One spelling convention per document. Detect it, ask only when ambiguous or mixed, and default to American with a stated assumption. See `references/spelling.md`.
- A skill or direct user that applies this one declares a strictness level (STRICT or RELAXED) before this skill's tense and sentence-length rules apply. See `references/strictness-modes.md`. With no level declared, default to RELAXED.

## Reference Files: Load Based on Task

| Task                                                                                                | Read                                |
| --------------------------------------------------------------------------------------------------- | ----------------------------------- |
| Word choice, terminology consistency, glossary use, noun clusters, abbreviations, numbers and units | `references/word-choice.md`         |
| Sentence construction, active/passive voice, ellipsis, pronoun or referent ambiguity                | `references/sentence-structure.md`  |
| Verb tense, sentence-length limits (set by the strictness level)                                    | `references/strictness-modes.md`    |
| Paragraph structure, lists for sequences, critical notices                                          | `references/paragraph-and-lists.md` |
| Spelling convention, dialect detection, one-convention rule                                         | `references/spelling.md`            |
| Full clarity review on existing prose                                                               | all reference files                 |
| General question about this skill's rules, no text provided                                         | `references/word-choice.md` only    |

Load only what the task requires. Never pre-load all files.

## Verification Pass

Before delivering edited or written prose, check:

Apply word-choice checks to all text, including table cells, headings, and labels. Apply sentence-structure, tense-and-length, and paragraph checks only to prose; see Classify Before Applying Sentence Rules.

Word choice (`references/word-choice.md`):

- No word is used with two different senses in the same document.
- No synonym rotation; the same concept always uses the same term.
- Every noun cluster over three words is either broken up or defined once in a glossary.
- No hidden verb (nominalisation) paired with a weak verb such as "make a decision" or "perform an analysis."
- Numbers, units, and dates are written consistently within the document.
- Every abbreviation or acronym is expanded on first use.

Sentence structure (`references/sentence-structure.md`):

- Every passive-voice sentence has a genuine reason (actor unknown or irrelevant), stated or obvious from context.
- No sentence chains clauses that each carry independent weight; a compound predicate sharing one subject is not automatically a violation.
- No pronoun or "this"/"that" reference has more than one possible antecedent.
- No ellipsis leaves a sentence open to more than one reading.

Tense and length (`references/strictness-modes.md`):

- At the STRICT level: no compound or auxiliary-stacked tense, and no "-ing" form used as a sentence's main verb.
- No sentence exceeds the length cap for the declared strictness level. Count words directly for any sentence close to the limit; do not estimate.

Paragraph and lists (`references/paragraph-and-lists.md`):

- No paragraph covers more than one topic or exceeds six sentences. Count sentences directly for any paragraph close to the limit.
- Any sequence of three or more steps or conditions is converted to a list.
- Any warning, caution, or note about risk or an irreversible action leads the instruction it concerns.

Spelling (`references/spelling.md`):

- No document mixes spelling conventions.
- Proper nouns, quotations, code identifiers, file paths, URLs, and command output are preserved.

Fix every violation with one clear correction that preserves the author's meaning. Ask before applying a fix that requires an assumption.
