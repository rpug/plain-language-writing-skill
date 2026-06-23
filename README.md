# Plain Language Writing Skill

Use this skill to write, rewrite, edit, or review content in plain language.

The skill helps an LLM make public-facing, legal, policy, government, instructional, web, notice, form, regulation, handbook, brochure, or service content easier to find, understand, and use. It also tells the LLM to preserve meaning, legal effect, requirements, definitions, citations, dates, deadlines, conditions, exceptions, rights, and required details.

## How the Skill Works

Start with [SKILL.md](SKILL.md). It gives the core rule, the minimal workflow, and a short final check.

Then load only the reference file that fits the task:

- [audience-structure.md](references/audience-structure.md): audience, top tasks, headings, lists, conditions, and document order
- [sentence-word-edits.md](references/sentence-word-edits.md): active voice, requirements language, jargon, definitions, abbreviations, and wordy phrases
- [formats-legal-notices.md](references/formats-legal-notices.md): regulations, preambles, notices, forms, handbooks, brochures, and reports
- [web-design.md](references/web-design.md): web content, links, FAQs, PDFs, tables, visuals, layout, and cross-references
- [testing-examples.md](references/testing-examples.md): review criteria, user testing methods, and rewrite patterns from examples

## Main Rule

Make the content usable for the intended reader and task. Do not simplify by removing substance. If the source is ambiguous, flag the ambiguity instead of guessing.

## Maintenance

Keep `SKILL.md` short. Put detailed guidance in the reference files so an LLM can load only the context it needs.

## Credit

This skill is derived from the guidelines provided by the US GSA and the Plain Language Action and Information Network (PLAIN). For more information, please see [@GSA/plainlanguage.gov](https://github.com/GSA/plainlanguage.gov/).
