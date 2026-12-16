# Strictness Levels

Reference file for the `controlled-english` skill. Defines the STRICT and RELAXED strictness levels. A calling skill or direct user declares one level; this skill's tense and sentence-length rules apply according to that declaration.

## Why Two Levels

The two sources behind this skill disagree here. Technical standards bodies that demand zero ambiguity (such as ASD-STE100 Issue 9, January 2025) ban compound tenses and ban "-ing" as a verb form outright, because a maintenance technician must resolve a sentence's meaning with zero room for interpretation. General plain language guidelines (e.g., the U.S. Federal Plain Language Guidelines) ask only for active voice and short sentences; natural tense, including "-ing" forms, is not a problem for their target reader. Applying full STE strictness to narrative business prose reads stiff and unnatural; applying the relaxed level to a functional specification leaves room for exactly the kind of ambiguity this skill exists to prevent. Rather than pick one position for all writing, this skill exposes both and lets the caller choose.

## STRICT Level

### Verb Tense

Permitted: infinitive, imperative, simple present, simple past, simple future, and the past participle used only as an adjective. The simple future uses "will" and is the only permitted auxiliary construction.

Not permitted: present perfect, past perfect, or any other compound or auxiliary-stacked tense.

```text
Permitted: "The system will validate the input." (simple future)
Not permitted: "The system will have validated the input." (future perfect)

Non-compliant: "We have received your request." (present perfect)
Compliant: "We received your request." (simple past)

Non-compliant: "The system will have processed the batch by midnight." (future perfect)
Compliant: "The system processes the batch before midnight." (simple present, or restate as a requirement)
```

Use the simple present when it expresses the future meaning clearly. Use the simple future with "will" when the future reference is essential.

### "-ing" Forms

Permitted only as a technical noun, or as part of a technical noun. Never permitted as a verb form: no present participle functioning as the sentence's main verb, and no gerund standing in for a finite verb in an instruction.

```text
Non-compliant: "The system is validating the input." (present participle as main verb)
Compliant: "The system validates the input." (simple present)

Permitted as a noun: "Complete the onboarding process before the deadline." (onboarding = technical noun)
```

### Sentence Length

Maximum 20 words for procedural or instructional sentences (steps, commands, requirements). Maximum 25 words for descriptive sentences (background, rationale, architecture explanation). Both are hard limits: split any sentence that exceeds them, do not shorten by ellipsis.

Count words directly for any sentence close to either limit. Do not estimate; subordinate clauses and long lists of examples are easy to undercount.

## RELAXED Level

### Verb Tense

No restriction beyond the `controlled-english` skill's universal rules (active voice, one idea per sentence). Compound tenses and "-ing" forms as verbs are both fine when they read naturally; "the company is expanding into three new markets" is not a violation.

### Sentence Length

No hard cap. Treat 25 to 30 words as a flag for review, not an automatic violation: read the sentence back; if it still carries one clear idea at that length, leave it. If it needs re-reading to parse, split it regardless of word count.

## Declaring a Strictness Level

A skill that applies this one states its strictness level explicitly near the top of its own SKILL.md body, for example, "This skill applies the `controlled-english` skill at the STRICT level." A direct user states the level in the request, for example, "apply the STRICT level." With no level stated, default to RELAXED, since most direct use is business or general prose, not formal specifications.
