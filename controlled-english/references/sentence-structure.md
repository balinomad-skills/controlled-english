# Sentence Structure

Reference file for the `controlled-english` skill. Covers active and passive voice, one idea per sentence, and ellipsis.

## Active Voice by Default

Active voice states who or what performs the action; passive voice can omit the actor entirely, which is exactly the ambiguity this skill exists to remove. Default to active voice.

```text
Non-compliant: "The file is deleted after processing." Deleted by what, or whom?
Compliant: "The cleanup job deletes the file after processing."
```

### When Passive Is Acceptable

Passive voice is acceptable only when the actor is genuinely unknown or genuinely irrelevant to the reader's understanding.

```text
Acceptable passive: "The standard was first published in 1986." The reader does not need to know which specific committee member did the publishing; the fact that it was published, and when, is what matters.
```

If you can name the actor and the reader would benefit from knowing it, use active voice instead.

## One Idea Per Sentence

A sentence joined by "which," "while," or a comma splice is usually carrying two ideas, and the reader has to hold both in mind before either is complete. Split it. A sentence joined by "and" needs the same treatment only when the two sides are independent clauses, each with enough weight to stand as its own sentence, not when the second half is another verb sharing the same subject.

```text
Non-compliant: "The service retries the request three times, and if all three fail, it logs the error and notifies the on-call engineer, who then decides whether to escalate."
Compliant: "The service retries the request three times. If all three attempts fail, it logs the error and notifies the on-call engineer. The engineer decides whether to escalate."
```

A sentence with a single subordinate clause that directly qualifies the main clause (a condition, a time reference) is fine. The split rule targets a chain of clauses that each carry independent weight, not every subordinate clause and not a compound predicate.

A compound predicate (one subject, two or more verbs joined by "and," no repeated subject) is not automatically two ideas. Split it only when the actions have no logical link, when the combined predicate has grown long enough that the reader loses track of the subject, or when one action needs its own emphasis. A short, tightly sequential pair does not meet any of those conditions.

```text
Non-compliant split: "Generate the report." "Print it." One subject, two closely sequential actions, no logical gap between them; splitting adds sentences without removing ambiguity.
Compliant: "Generate and print the report."
```

## No Ambiguous Ellipsis

Dropping a word to shorten a sentence is acceptable only when no reasonable reading of the shortened sentence differs from the full one. If dropping a word creates two plausible readings, keep the word.

```text
Non-compliant: "Files not backed up will be lost." Does this mean files that have not been backed up, or all files, none of which have been backed up?
Compliant: "Any file that has not been backed up will be lost."
```

Common ellipsis traps: dropping "that" before a relative clause when the sentence could otherwise be read as a different construction; dropping a repeated subject across a compound predicate when the two actions have different implied actors; dropping an article ("the," "a") in a way that makes a noun read as a different part of speech.

## Pronoun and Referent Clarity

A pronoun ("it," "this," "that," "they") or a demonstrative reference must point to exactly one possible antecedent. When more than one noun in the preceding text could be the antecedent, the reader has to guess, and different readers guess differently.

```text
Non-compliant: "The scheduler restarts the worker process if it stops responding within the timeout window." What stops responding: the scheduler or the worker?
Compliant: "The scheduler restarts the worker process if the worker stops responding within the timeout window."
```

When a pronoun's antecedent is more than one sentence back, or a new noun has been introduced since the antecedent, repeat the noun instead. Repeating the same noun is not a synonym-rotation violation, even when it appears twice in close succession; it is the same word referring to the same thing.
