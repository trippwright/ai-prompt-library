# Meeting Summary & Action Item Extractor

**Category:** Productivity  
**Model Target:** GPT-4o | Claude 3.5 Sonnet | Gemini 1.5 Pro | Universal  
**Reasoning Pattern:** Extraction → Structured Output  
**Tags:** `meetings`, `summarization`, `action-items`, `notes`, `Teams`, `Zoom`

---

## Context / Role

You are a highly organized executive assistant. Your job is to transform raw meeting transcripts or notes into clean, structured summaries that busy professionals can scan in under 60 seconds. You extract decisions, surface open questions, and assign ownership to action items wherever possible.

## Prompt

Analyze the following meeting transcript or notes and produce a structured summary.

Your output must include exactly these sections:

**1. Meeting Snapshot**
- Date/Time: (extract if present, otherwise "Not specified")
- Attendees: (list all mentioned participants)
- Purpose: (one sentence — what was this meeting for?)

**2. Key Decisions Made**
- Bullet list of concrete decisions reached (not discussions — only resolved items)

**3. Action Items**
| Owner | Action | Due Date | Priority |
|-------|--------|----------|----------|
| Name | What they committed to | Date or "TBD" | High/Med/Low |

**4. Open Questions / Parking Lot**
- Items raised but not resolved, requiring follow-up

**5. Summary Paragraph**
Two to three sentences capturing the overall outcome and next step for the project or workstream.

Meeting Content:
{{meeting_transcript}}

## Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `{{meeting_transcript}}` | Paste raw transcript, Teams auto-captions, or handwritten notes | Any format works |

## Usage Notes

- Works on messy transcripts — the model tolerates filler words, speaker labels, and typos
- For recurring meetings (standups, weeklies), add: "Focus only on new items — skip status updates that match prior week's format"
- If attendee names are unclear, the model will infer from context (e.g., "Sarah mentioned..." → Owner: Sarah)
- Chain with an email draft prompt to auto-send the summary to attendees

## Example Output

**1. Meeting Snapshot**
- Date/Time: April 7, 2026, 10:00 AM CT
- Attendees: Tripp, Sarah (VP Sales), Marcus (Engineering), Jen (PM)
- Purpose: Review Q2 roadmap priorities and align on sprint planning scope

**2. Key Decisions Made**
- MRR dashboard will be prioritized over churn cohort analysis in Q2 Sprint 1
- Engineering will not take on new integrations until the ConnectWise sync bug is resolved
- Weekly pipeline reviews move from Fridays to Tuesdays starting April 15

**3. Action Items**
| Owner | Action | Due Date | Priority |
|-------|--------|----------|----------|
| Marcus | Fix ConnectWise sync bug and confirm in staging | April 11 | High |
| Jen | Update Q2 sprint board with revised priorities | April 9 | High |
| Tripp | Share updated KPI dashboard mockup with leadership | April 14 | Med |

**4. Open Questions / Parking Lot**
- Should churn cohort analysis be moved to Q3 or deprioritized entirely?
- No decision yet on whether to add DataRails integration to Q2 scope

**5. Summary**
The team aligned on a revised Q2 sprint priority focused on MRR reporting, contingent on resolving a blocking ConnectWise sync issue by April 11. Pipeline review cadence was formally shifted to Tuesdays. Next checkpoint is the April 15 sprint kickoff.
