# AI Prompt Library

A curated, community-driven collection of production-ready prompts organized by use case. Built for builders, analysts, and AI practitioners who want structured, reusable prompt engineering assets.

---

## Structure

```
ai-prompt-library/
├── business/          # Strategy, operations, financial analysis, reporting
├── productivity/      # Summarization, planning, meeting notes, task management
├── developer/         # Code generation, debugging, review, architecture
├── CONTRIBUTING.md
└── README.md
```

---

## Categories

### Business
Prompts for financial analysis, executive reporting, sales ops, MSP metrics, competitive intelligence, and strategic planning.

### Productivity
Prompts for summarization, email drafting, meeting transcription, project management, and daily workflow automation.

### Developer
Prompts for code generation, debugging, PR reviews, architecture design, SQL authoring, and API documentation.

---

## Prompt Format

Each prompt file follows a consistent Markdown schema:

```markdown
# Prompt Title

**Category:** Business | Productivity | Developer  
**Model Target:** GPT-4o | Claude 3.x | Gemini 1.5 | Universal  
**Reasoning Pattern:** Chain-of-Thought | Analytical | Step-by-Step | Direct  
**Tags:** `tag1`, `tag2`, `tag3`

---

## Context / Role

[System-level framing or persona instruction]

## Prompt

[The actual prompt text — copy-paste ready]

## Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `{{var}}` | What it represents | Example value |

## Usage Notes

[When to use, how to adapt, model-specific tips]

## Example Output

[Representative output or expected behavior]
```

---

## Usage

1. Browse the category folder for your use case
2. Copy the prompt into your AI interface of choice
3. Replace `{{variables}}` with your context
4. Adapt the system/role block to your persona or workflow

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for submission guidelines, quality standards, and the review process.

---

## License

MIT — use freely, attribute optionally.
