# Spelling Conventions

Reference file for the `controlled-english` skill. Covers spelling-convention detection, the session-start protocol, and the one-convention rule.

## One Convention Per Document

A document uses one spelling convention throughout its own prose. British, American, Australian, Canadian, and Indian English differ in spelling. The skill preserves the document's convention rather than imposing one. The rule is fulfilled when every word in the document follows the same convention.

## Session-Start Protocol

Execute Part 1 once when prose is first edited. Enforce Part 2 for the rest of the session.

### Part 1: Detect the Convention

Scan a representative sample in order of reliability:

| Source                  | What to read                                                   |
| ----------------------- | -------------------------------------------------------------- |
| Existing prose          | The document's own body text                                   |
| Conversation            | An explicit user statement, for example "use British spelling" |
| Style guide or glossary | A declared convention in the project                           |
| Metadata                | A `lang` or locale declaration, if present                     |

Marker table:

| Marker      | British-leaning                       | American-leaning                      |
| ----------- | ------------------------------------- | ------------------------------------- |
| -our / -or  | `colour`, `behaviour`, `organisation` | `color`, `behavior`, `organization`   |
| -re / -er   | `centre`, `metre`, `theatre`          | `center`, `meter`, `theater`          |
| -ise / -ize | `recognise`, `analyse`, `standardise` | `recognize`, `analyze`, `standardize` |
| -ce / -se   | `licence` (noun), `defence`           | `license`, `defense`                  |
| -ll- / -l-  | `travelled`, `cancelled`              | `traveled`, `canceled`                |
| -ogue / -og | `catalogue`, `dialogue`               | `catalog`, `dialog`                   |

Decision:

- **Consistent British markers:** announce `Detected British spelling; preserving it.` Do not ask.
- **Consistent American markers:** announce `Detected American spelling; preserving it.` Do not ask.
- **Mixed markers:** ask which convention to use. Recommend the dominant one.
- **No markers:** use American. Announce `No spelling convention detected; using American. Correct me if you need another.`
- **User explicitly names a convention:** follow the user. Announce the override.

If a question was asked, wait for the answer before editing.

### Part 2: Continuous Rules

- Use the declared convention for all prose the skill writes or edits.
- Do not mix conventions within one document.
- Preserve proper nouns, quotations, code identifiers, file paths, URLs, and command output.
- The user may change the convention at any time. Announce the change before continuing.
- If new text arrives with a conflicting convention, stop, announce the conflict, and ask which convention takes precedence.

## Examples

Non-compliant: a document that uses `organisation` in one paragraph and `organization` in the next.
Compliant: a document that uses `organisation` throughout, or `organization` throughout.

Non-compliant: changing `World Health Organisation` to `World Health Organization` because the document uses American spelling.
Compliant: preserving the proper noun and using American spelling in the document's own prose.
