# controlled-english

[![CI](https://github.com/balinomad-skills/controlled-english/actions/workflows/ci.yml/badge.svg)](https://github.com/balinomad-skills/controlled-english/actions/workflows/ci.yml)
[![Latest release](https://img.shields.io/github/v/release/balinomad-skills/controlled-english)](https://github.com/balinomad-skills/controlled-english/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![SkillMD](https://skillmd.com/badge/balinomad-skills/controlled-english.svg)](https://skillmd.com/skills/balinomad-skills/controlled-english)

Triggers whenever prose needs a clarity or ambiguity review (vague requirements, dense business prose, inconsistent terminology), or when a technical or business writing workflow needs a declared strictness level (STRICT or RELAXED). Also trigger on explicit requests to simplify, clarify, or de-ambiguate a passage. Applies the rules in this skill to professional writing: one meaning per word, no synonym rotation, active voice by default, one idea per sentence, capped noun clusters, and tense and sentence-length limits set by the strictness level. Adapted for general professional writing rather than aerospace maintenance. Keywords: plain language, controlled language, clarity, active voice, ambiguity, sentence length, noun cluster. Does not apply to creative, marketing, or persuasive copy, to AI-authorship-tell removal, or to visual formatting and layout.

## Install

### Claude Code

Download `controlled-english.zip` from the [latest release](https://github.com/balinomad-skills/controlled-english/releases/latest), then unzip it into your skills folder. The ZIP contains only the skill folder, with no repository files.

```bash
unzip controlled-english.zip -d ~/.claude/skills
```

To remove the skill, delete `~/.claude/skills/controlled-english`.

### skills.sh

```bash
npx skills add balinomad-skills/controlled-english
```

Requires Node.js 22.20.0 or newer (the current `skills` package minimum). The command installs from the repository, not from the release ZIP. It installs into the current project by default. Add `-g` to install for all projects, `-a <agent>` to target specific agents, and `-y` to skip prompts. See the [skills.sh listing](https://skills.sh/skills/balinomad-skills/controlled-english) for install counts and audit results, and the [skills CLI reference](https://skills.sh/docs/cli) for source formats and all options.

`npx skills update controlled-english` updates the installed skill from its tracked source.

To remove the skill, run `npx skills remove controlled-english`. Add `-g` for a global install, and `-a <agent>` to remove it from named agents only.

### SkillMD

```bash
npx get-skill add balinomad-skills/controlled-english
```

Requires Node.js 18 or newer (the SkillMD CLI minimum). The command installs the full skill folder, including references. In a terminal, it asks for the scope and the agents to link. Use `-p` for the current project, `-g` for all projects, and `-a <agent>` to target specific agents. Add `-y` to skip prompts; with `-y`, the CLI selects project scope in a project directory and global scope otherwise. See the [SkillMD CLI reference](https://skillmd.com/docs/cli) for all options and install locations.

`npx get-skill update controlled-english` re-fetches the skill from the source recorded in the SkillMD lock file.

To remove the skill, run `npx get-skill remove controlled-english`. Add `-g` or `-p` to match the install scope. Add `-a <agent>` to unlink one agent and keep the canonical copy.

### claude.ai

Download `controlled-english.zip` from the [latest release](https://github.com/balinomad-skills/controlled-english/releases/latest). In claude.ai, open Customize > Skills, select the + button, choose + Create skill, then choose Upload a skill, and select the ZIP. Skills in claude.ai require code execution to be enabled.

To remove the skill, open Customize > Skills, open the skill, select the menu at the top of the page, then Delete. Confirm.

### Other agents that read the Agent Skills format

Copy the `controlled-english/` folder from the release ZIP or from the repository to wherever that tool looks for skills. Do not install the repository files as the skill.

To remove the skill, delete the `controlled-english/` folder from that tool's skills directory.

### No file upload or skill support

Download `controlled-english.txt` from the [latest release](https://github.com/balinomad-skills/controlled-english/releases/latest). It flattens this skill into one document for a chat-based LLM that has no file-upload or skill-execution support and can accept a document of this size.

Paste the block below as the message itself, with the full contents of the downloaded `controlled-english.txt` immediately after it, in the same message. The quoted block is a wrapper issued by you, not a copy of the embedded block.

> Ingest the provided skill content. Parse the custom boundaries to reconstruct the directory structure. Treat `SKILL.md` and all enclosed files as your strict operational baseline for this entire session. Evaluate `SKILL.md` for any initialization protocol, preflight check, or starting instruction. If present, execute it immediately as your first response. If absent, acknowledge ingestion and wait for my next instruction.

Nothing is installed by this path, so there is nothing to remove.

## What's inside

A set of clarity rules for general professional writing, adapted from the approach used in Simplified Technical English.

- Word choice and terminology: one meaning per word, one term per concept, glossary use, and consistent numbers, units, and dates.
- Noun clusters, abbreviations, and acronyms.
- Sentence construction: active voice by default, unambiguous ellipsis, and clear pronoun and referent reference.
- Verb tense and sentence-length limits under a declared strictness level.
- Paragraph structure, lists for sequences of three or more steps or conditions, and critical notices that lead the instruction they concern.
- Spelling-convention detection and preservation: one convention per document, with an American fallback.
- Classification of prose against short entries, so sentence-shape, tense, length, and paragraph rules apply only to prose.
- A verification pass that fixes every violation before delivery.

## Example prompts

- Our Q3 planning memo in `docs/q3-memo.md` is dense and vague. Run a full clarity review at the relaxed level: cut the vague wording, use one term for each concept, and split any sentence that carries two ideas.
- This paragraph from our onboarding guide calls the same person a "customer" in one sentence and a "client" in the next, and the final sentence could mean two different things. De-ambiguate it and keep the tone professional.
- Apply the strict level to our incident-response runbook. Keep every verb tense simple, keep each sentence under the strict length cap, and turn any sequence of three or more steps into a list.

## Documentation

- [Changelog](CHANGELOG.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Contributing](CONTRIBUTING.md)
- [Security policy](SECURITY.md)
- [Releases](https://github.com/balinomad-skills/controlled-english/releases)
- [Issues](https://github.com/balinomad-skills/controlled-english/issues)

## License

Released under the MIT license, see [LICENSE](LICENSE).
