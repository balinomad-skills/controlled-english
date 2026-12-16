# Word Choice

Reference file for the `controlled-english` skill. Covers the one-meaning-per-word rule, synonym rotation, and noun-cluster limits.

## One Word, One Meaning

A word used with more than one sense in the same document forces the reader to resolve the ambiguity from context, and context does not always resolve it. Pick the sense the document needs and use the word only that way throughout.

```text
Non-compliant: "The report covers the last quarter." (covers = discusses, or covers = spans in time?)
Compliant: "The report discusses the last quarter." One sense, stated plainly.
```

When a word in ordinary use carries multiple senses and no single-sense replacement exists, state the intended sense on first use and hold to it for the rest of the document.

## No Synonym Rotation

Human writers vary vocabulary for style. This creates ambiguity when the varied words might not be exact synonyms, or might not be recognized as referring to the same thing. Pick one term per concept and reuse it; repetition is a feature here, not a flaw.

```text
Non-compliant: "The system checks the input. It then verifies the data and confirms the result." Check, verify, and confirm may or may not be the same action; the reader cannot tell.
Compliant: "The system checks the input. It then checks the data and checks the result." Same action, same word, unambiguous.
```

This applies to nouns as much as verbs. If a document sometimes calls something "the record" and sometimes "the entry," a reader cannot be certain the two terms refer to the same thing.

## Multi-Word Nouns (Noun Clusters)

Stacking nouns as a modifier ("the account balance transfer request handler") forces the reader to parse the grammatical relationship between each word with no signal of which words group together. Cap noun clusters at three words.

```text
Non-compliant: "the customer order status notification service" (five words stacked).
Compliant: "the service that sends order-status notifications to customers" (same meaning, parseable).
```

### Exemption for Defined Technical Terms

A multi-word term defined once, explicitly, in the document's glossary is exempt from the three-word cap for the rest of that document; the reader looks it up once and then recognizes it as a fixed unit.

```text
Glossary: "Account Balance Transfer Request (ABTR): a user-initiated request to move funds between two accounts held by the same customer."
Later in the document: "The system logs every ABTR." The exemption applies because the term was defined; do not re-explain it on each use.
```

An undefined ad hoc noun stack still has to be broken up, even if it is used only once. Define it or break it up; never leave it stacked and undefined.

## One Term Per Concept

A document-level glossary is the way to handle both the exemption above and the general one-word-one-meaning practice in field-specific writing. Define a term once, at first use or in a dedicated glossary section, and use it identically for the rest of the document.

## Numbers, Units, and Dates

Write quantities as numerals, not words, once a value is being measured, counted, or compared. "12 requests" is faster to scan and harder to misread than "twelve requests." Spelled-out number words are acceptable only for a value with no measurement role, such as the start of a sentence or a rough figure of speech.

Use one unit and one abbreviation for that unit throughout a document. Do not mix "km" and "kilometers," or "kg" and "kilos," inside the same document.

```text
Non-compliant: "The server processes twelve requests per second, up from 8/s last month." Spelled-out and numeral forms mixed; the unit is abbreviated once and spelled out once.
Compliant: "The server processes 12 requests per second, up from 8 requests per second last month."
```

Write dates in a single, unambiguous format throughout a document. A numeric date such as "03/04/2025" is read as 3 April in most of the world and 4 March in the United States. State the format explicitly on first use, or use the ISO 8601 form (`2025-04-03`), which has only one reading.

## Abbreviations and Acronyms

Expand every abbreviation or acronym at its first use in a document, then use the short form for every occurrence after that. Do not expand the term again later. Do not introduce a second short form for the same term.

```text
Non-compliant: "Configure the TTL before deploying. The time-to-live determines how long a cached entry stays valid, and the cache expiry setting should match your SLA." TTL, "time-to-live," and "cache expiry" may or may not be the same thing; the reader cannot be certain.
Compliant: "Configure the time-to-live (TTL) before deploying. The TTL determines how long a cached entry stays valid, and it should match your service-level agreement (SLA)."
```

An abbreviation that is more widely recognized than its expansion, such as "API" or "URL," does not need expansion, but this is a narrow exception, not a default. When in doubt, expand it.

## Avoid Hidden Verbs (Nominalizations)

Turning a verb into a noun and pairing it with a weak supporting verb hides the action and adds words without adding meaning.

```text
Non-compliant: "The team will make a decision on the proposal." (decision = hidden verb "decide")
Compliant: "The team will decide on the proposal."

Non-compliant: "Perform an analysis of the results before you provide a recommendation."
Compliant: "Analyze the results before you recommend a next step."
```

If a sentence's main verb is a weak, generic one, such as make, perform, conduct, provide, or give, paired with a noun that is really a verb in disguise, restate it as the direct verb.
