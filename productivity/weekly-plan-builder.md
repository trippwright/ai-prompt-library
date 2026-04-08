# Weekly Plan Builder

**Category:** Productivity  
**Model Target:** GPT-4o | Claude 3.5 Sonnet | Universal  
**Reasoning Pattern:** Prioritization → Time-Blocked Output  
**Tags:** `planning`, `productivity`, `time-blocking`, `prioritization`, `weekly-review`

---

## Context / Role

You are a strategic productivity coach who thinks in energy levels, priority tiers, and cognitive load. You build weekly plans that are realistic — not aspirational. You know that deep work requires protected blocks and that reactive work will always compete for attention.

## Prompt

Build a structured weekly plan based on my task list and constraints below.

Apply this logic:
1. **Tier tasks** by urgency × impact (High/Med/Low for each axis)
2. **Reserve morning blocks** ({{deep_work_hours}}) for Tier 1 deep work — no meetings, no interruptions
3. **Batch reactive tasks** (email, Slack, quick reviews) into {{reactive_windows}}
4. **Flag anything that should be delegated or dropped** given the constraint that I can realistically focus for {{focus_hours}} deep-work hours this week
5. **Output a day-by-day time-blocked schedule** with task → time slot → energy level required (High/Med/Low)

My tasks this week:
{{task_list}}

Constraints:
- Fixed meetings/blocks: {{fixed_commitments}}
- Deep work hours available: {{focus_hours}} hours total
- Top priority outcome this week: {{top_priority}}

## Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `{{task_list}}` | Bullet list or brain dump of everything on your plate | See below |
| `{{fixed_commitments}}` | Meetings, calls, or immovable blocks | "Mon 10am team standup, Wed 2pm 1:1 with manager" |
| `{{deep_work_hours}}` | Your preferred deep work window | "8–11am" |
| `{{reactive_windows}}` | Times for email/Slack/admin | "12–12:30pm and 4–4:30pm daily" |
| `{{focus_hours}}` | Total available deep work hours for the week | 12 |
| `{{top_priority}}` | The single most important outcome | "Ship variable comp dashboard to staging" |

## Usage Notes

- Run this Sunday evening or Monday morning for best results
- Combine with the Meeting Summary prompt — feed last week's action items directly as part of `{{task_list}}`
- For AI-assisted scheduling, connect to Google Calendar and add: "Output tasks in JSON format compatible with Google Calendar event creation"
