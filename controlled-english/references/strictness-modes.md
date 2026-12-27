# Strictness Levels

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

No restriction beyond the `controlled-english` skill's universal rules, such as active voice and one idea per sentence. Compound tenses and "-ing" forms as verbs are both fine when they read naturally; "the company is expanding into three new markets" is not a violation.

### Sentence Length

No hard cap. Treat 25 to 30 words as a flag for review, not an automatic violation: read the sentence back; if it still carries one clear idea at that length, leave it. If it needs re-reading to parse, split it regardless of word count.

## Declaring a Strictness Level

A skill that applies this one states its strictness level explicitly near the top of its own SKILL.md body, for example, "This skill applies the `controlled-english` skill at the STRICT level." A direct user states the level in the request, for example, "apply the STRICT level." With no level stated, default to RELAXED, since most direct use is business or general prose, not formal specifications.
