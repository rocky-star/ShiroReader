# AGENTS.md

## Tech stack and tooling

- **Runtime and GUI**: Target Python 3.11 or higher with PySide6.
- **PySide6**: Use `from __feature__ import snake_case, true_property`
  for Pythonic Qt APIs.
- **Project management**: Use `uv` for dependency, environment, and
  command management.
- **Linting and type checking**: Use Ruff for static checking and Ty
  for type checking.
- **Formatting**: Do not use Ruff's auto-formatter; only use Ruff for
  import sorting (`isort`), and keep an idiomatic Python code style.

## Text formatting

Fill prose (such as Markdown documentation and commit messages)
naturally toward a soft 72-column line length limit, like a typesetting
program. When wrapping near the limit, prefer logical boundaries when
practical: sentences (after `.`, `?`, or `!`), clauses (after words such
as `and`, `which`, `if ... then`, or `,`), or large phrases, rather than
forcing a break at every boundary.

Both the 72-column limit and logical breaking are soft guidelines:
tables, code blocks, URLs, or awkward lines may ignore them if
reformatting is impractical.

For GitHub issues, pull requests, release notes, discussions, and their
comments, do not insert manual hard line breaks inside paragraphs.

## Commit messages

Follow the style described in <https://cbea.ms/git-commit/>:

1. **Separate subject from body with a blank line** so tools such as
   `git log`, `shortlog`, `rebase`, and `format-patch` can distinguish
   the title from the body. Not every commit needs a body: a single
   subject line is fine for trivial changes that need no extra context.
2. **Limit the subject line to 50 characters** as a rule of thumb to
   keep summaries concise and encourage atomic commits; treat 72
   characters as the hard limit (GitHub warns past 50 and truncates past
   72).
3. **Capitalize the subject line** like a standard sentence.
4. **Do not end the subject line with a period**, since trailing
   punctuation is unnecessary in a title and wastes space.
5. **Use the imperative mood in the subject line** (matching Git's own
   `Merge` and `Revert` messages) so it completes *"If applied, this
   commit will `<subject>`"*. Avoid past tense, gerunds, or noun
   descriptions in the subject; this rule may be relaxed in the body.
6. **Wrap the body at 72 characters** manually so Git's log indentation
   keeps lines under 80 columns, following the text formatting
   guidelines above.
7. **Use the body to explain what and why vs. how**, leaving
   implementation details to the diff and source comments. Explain the
   problem, prior behavior, new behavior, motivation, and any side
   effects or unintuitive consequences.

### Body formatting and metadata

- Separate additional paragraphs with blank lines.
- Bullet points are acceptable in the body (typically `-` or `*`
  preceded by a single space, separated by blank lines).
- Place issue tracker and reference links at the bottom of the body
  (for example, `Resolves: #123` and `See also: #456, #789`).

## Agent skills

### Issue tracker

Issues and specs are tracked on GitHub (`rocky-star/ShiroReader`) via
the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default triage labels (`needs-triage`, `needs-info`, `ready-for-agent`,
`ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context layout (`GLOSSARY.md` and `docs/adr/` at the repo root).
See `docs/agents/domain.md`.
