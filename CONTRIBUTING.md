# Contributing to the AI Prompt Library

Thank you for contributing. This library is built for practitioners — every submission should be tested, specific, and production-ready.

---

## Ground Rules

- **No vague prompts.** Every submission must include real context, clear variables, and expected behavior.
- **Model-tested.** State which model(s) you validated against. Universal prompts should be tested on at least two.
- **No proprietary data.** Strip all company-specific, PII, or confidential content before submitting.
- **One prompt per file.** Don't bundle multiple unrelated prompts into a single file.

---

## Folder Placement

| Category | Folder | What belongs here |
|----------|--------|-------------------|
| Business | `/business` | Finance, ops, reporting, sales, strategy |
| Productivity | `/productivity` | Summarization, scheduling, email, planning |
| Developer | `/developer` | Code gen, debugging, review, SQL, architecture |

If your prompt spans categories, place it in the dominant use-case folder and add cross-reference tags.

---

## File Naming Convention

Use lowercase kebab-case:

```
{category}-{short-description}.md

# Examples:
business-kpi-variance-analysis.md
developer-pr-review-chain-of-thought.md
productivity-meeting-summary-action-items.md
```

---

## Required Prompt Schema

Every file must follow the standard schema defined in the [README](README.md). At minimum, include:

- `# Prompt Title`
- Frontmatter block (Category, Model Target, Reasoning Pattern, Tags)
- `## Context / Role`
- `## Prompt`
- `## Variables` table (even if empty — write "None")
- `## Usage Notes`

The `## Example Output` section is strongly encouraged but not required for initial submissions.

---

## Submission Process

1. Fork this repository
2. Create a branch: `git checkout -b prompts/your-prompt-name`
3. Add your file(s) in the appropriate folder
4. Run a self-review against the schema checklist below
5. Open a Pull Request with a short description of the use case and which model(s) you tested

---

## Self-Review Checklist

Before opening a PR, verify:

- [ ] File is in the correct category folder
- [ ] File name follows kebab-case convention
- [ ] All required schema sections are present
- [ ] Variables table is filled out (or marked "None")
- [ ] Prompt has been tested on at least one model
- [ ] No PII, proprietary data, or placeholder lorem ipsum text
- [ ] Prompt produces consistent, useful output on re-runs

---

## What Makes a Great Prompt

- **Specificity:** Concrete role, task, and output format — not "summarize this"
- **Reasoning structure:** Leverage CoT, step-by-step, or analytical patterns where appropriate
- **Parameterization:** Use `{{variables}}` so others can adapt without rewriting
- **Edge case handling:** Note known failure modes or conditions where the prompt underperforms
- **Reusability:** Others should be able to drop it into their stack with minimal changes

---

## Code of Conduct

Be direct, be respectful, be useful. Feedback on PRs should be constructive and specific.
