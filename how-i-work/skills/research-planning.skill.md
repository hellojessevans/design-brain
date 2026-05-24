---
name: research-planning
description: 'Plan research to fill knowledge gaps before decision-making. Start by deciding if research is actually needed, then clarify what you want to learn, who to learn from, which method fits your time constraint, and what logistics you need. Use after design-approach-planning when you've decided discovery depth and now need to plan the specific research activities. Triggers: research plan, plan research, what research method, who do we need to talk to, research objectives, learning questions, how to run research, research logistics.'
argument-hint: 'Learning objective or knowledge gap (e.g. "understand why users abandon checkout on mobile")'
---

# Research Planning

Use this skill to plan research activities when you need to fill knowledge gaps before making a design decision.

This is part of the discovery loop after `design-approach-planning`. It helps you clarify what you need to learn, who to learn from, and which research method actually fits your constraints (especially time). It prevents research for research's sake and keeps the focus on learning what matters for the decision.

## Boundaries

This skill is for **planning research activities**, not running them.

- Use this skill to decide if research is needed, what to learn, who to talk to, and which method to use.
- Input: Learning objectives from `design-approach-planning` (what's still unknown about the framed problem).
- Output: Research plan with clear objectives, participant criteria, method choice, and logistics.
- After this, move to method-specific planning (script design, task creation, survey setup, etc.).
- Use `research-synthesis` after research to turn findings into themes and recommendations.

## When to Use

- You've identified a knowledge gap in `design-approach-planning` and need to fill it
- You're unsure if research is actually needed or which method to use
- You need to plan research activities within time/budget constraints
- You want to avoid assumptions or gut feelings in a decision
- Multiple team members disagree on what's needed

## Procedure

### 1. Decision Gate: Do We Actually Need Research?

Before planning research, decide if it's necessary.

Ask:
- **What do we know already?** (existing data, research, feedback, patterns)
- **What decision are we trying to make?** (be specific)
- **What information would change that decision?** (only research what matters)
- **What's our confidence level without research?** (do we have enough to move forward?)

**If you have enough to decide:**
- Stop. Document your decision and reasoning. Move forward based on what you know.
- Flag the assumption for validation post-launch if it's high-risk.

**If there's a genuine gap:**
- Proceed to clarify learning objectives.

### 2. Clarify Learning Objectives

Get specific about what you want to learn. Avoid vague goals like "understand the user."

Ask:
- **What do we not understand?** (the core gap from approach planning)
- **Why does it matter?** (how does it affect the decision?)
- **What would we do differently if we learned this?**

Write 2-3 clear learning objectives. Examples:
- "Understand why users abandon checkout on mobile (vs desktop)"
- "Test whether visual hierarchy change reduces support tickets for X flow"
- "Validate that segmented templates would actually be used by newsrooms"

### 3. Define Learning Questions

Turn each objective into specific research questions.

Learning objective: "Understand why users abandon checkout on mobile"
→ Research questions:
- At which step do users most often abandon? (behavior)
- What causes them to leave? (friction points, confusion, errors)
- Do they return later, or is it permanent abandonment? (intent)
- Which user segments have highest abandonment? (who is most affected)

### 4. Identify Participant Criteria & Sample Size

Decide who you need to talk to and how many.

Ask:
- **Who has the problem or behavior we're studying?** (user segment, role, behavior)
- **Who can answer the research questions?** (actual users, internal staff, prospects)
- **What screening criteria matter?** (device, frequency, segment, job role)

**Sample sizing** depends on method, complexity, synthesis time, and tool constraints:

| Method | Ideal Size | Tool Constraint | Synthesis Time | How to Decide |
|---|---|---|---|---|
| 1:1 interviews | 8-12 | N/A | 2-3 days per interview (coding, verbatims) | If timeline is tight: do 8. If complex behaviors: go to 12. If very generative: consider 8 + deeper depth per interview. |
| Unmod tasks | 20-50 | Askable max: 50 | Depends on answer complexity. 50 = 3-5 days. 20 = 1-2 days. | If answers are structured (video + clicks): aim for 50. If many open text fields: consider 20-30 to keep synth manageable. |
| Surveys | 400-1000+ | Askable max: 400 | Depends on open vs closed. Closed only = 1 day. Many open-ended = 3+ days. | If quantitative only: 400 is good. If many open-ended: 200-300 is enough for patterns. |

**Decision logic:** Start with ideal. Then adjust down if synthesis time is tight or answer complexity is high.

Example: "Ideal: 12 interviews. Constraint: Need insights by Friday. Adjusted: 8 interviews, deeper analysis per person."

Example: "Ideal: 50 unmod. Constraint: Open-ended feedback adds analysis time. Adjusted: 25 unmod, 2-day synth window."

### 5. Assess Time Constraint (PRIMARY FACTOR)

Time is not a "nice to have" — it's a real constraint that changes everything.

Ask:
- **When do we need insights?** (by when must we decide?)
- **How many weeks do we have?** (be realistic)
- **Who's available to run this?** (you, your team, Insights partnership needed?)

**Time budgets by research type:**
- **Unmod task-based (Askable):** 24-48 hours turnaround. A few hours setup + analysis.
- **Surveys:** 1-2 weeks. Days to set up + 3-7 days in field + days to analyse.
- **1:1 interviews:** Virtual: 1-2 weeks. In-person: 2-3+ weeks (scheduling, travel, location).
- **Insights partnership:** 4-8 weeks. Requires planning, recruitment, incentive management, research design collaboration.

**Participant source trade-offs:**
- **Askable direct:** Fast (participants available immediately). **Trade-off:** You assume screener honesty; some sample quality risk.
- **Insights internal panel:** Slower (need to coordinate). **Trade-off:** Verified customers/users; higher confidence in data.
- **Insights recruitment:** Slowest (need external recruitment lead time). **Trade-off:** Specific demographics or behaviors; higher rigor.

### 6. Match Method to Your Constraints

Use this framework to pick the right method:

| Learning Goal | Method | Timeline | Effort | Participant Source | Budget | When to Use |
|---|---|---|---|---|---|---|
| Test specific flows/interactions quickly | Unmod task-based (Askable) | 24-48 hours | A few hours | Askable direct | Free (already paid). Constraint: 1 live study at a time. | You need answers in days. Specificity matters more than rigor. Check calendar: is Askable free? |
| Understand usability + user behavior | 1:1 interviews (generative or usability) | Virtual: 1-2 wks / In-person: 2-3 wks | Medium | Askable direct OR Insights panel | Free (Askable). Budget item (Insights panel). | You need depth + context. Time allows for scheduling. |
| Validate broad patterns / preferences | Surveys | 1-2 weeks | Low-medium | Askable direct, Insights panel, or site intercept | Free (Askable). Budget item (Insights panel). | You need scale quickly. Questions are clear. |
| Deep generative / contextual research | Partner with Insights team | 4-8 weeks | High | Insights recruitment | Budget item. Plan in advance. | You have time. Rigor is critical. New domain or high-risk decision. |

**Decision logic:**
1. **Is Askable free right now?** (Check: is 1 live study slot available?) → Use it for unmod or interviews. No budget impact; fast turnaround.
2. **Do I need answers in <1 week and Askable is free?** → Unmod Askable
3. **Do I need to understand *why* (not just what), and have time for interviews?** → 1:1 interviews. Use Askable direct if free; budget line if Insights panel needed.
4. **Do I need to validate a pattern across many people?** → Surveys. Use Askable if free; otherwise budget consideration.
5. **Do I need rigorous, deep research and have time?** → Insights partnership. Budget item; coordinate early with Insights team on lead time and cost.

### 7. Plan the Sequence (If Multiple Methods)

If you're combining methods, sequence them:
- **Generative → Validative:** Start with interviews to understand the space, then survey to validate patterns
- **Quick → Deeper:** Start with unmod to get fast signal, then interviews if results warrant deeper dive

### 8. Logistics & Next Steps

Document:
- **Who's running this?** (you, your team, Insights team)
- **Timeline:** Start date → field date → analysis → insights back
- **Effort:** Hours/days required from team
- **Budget:** 
  - Askable: Free (no cost). **Constraint:** 1 live study at a time. Check calendar before committing.
  - Insights internal panel or recruitment: Budget item. Coordinate with Insights team on cost and lead time.
- **Dependencies:** Do we need Insights team? Recruitment lead time? Figma Make setup? Askable availability?
- **Success criteria:** What counts as enough data? When do we stop?

### 9. Hand Off to Method-Specific Planning

Once you've chosen the method, the next step depends on what it is:
- **Unmod Askable:** Design tasks, build Figma Make prototype, set up Askable study
- **1:1 interviews:** Write interview guide, schedule participants, prepare setup (Zoom or in-person logistics)
- **Surveys:** Draft questions, set up survey tool, configure routing/screeners
- **Insights partnership:** Brief Insights team, align on research design, establish timeline

Each of these has detailed planning that's method-specific. This skill hands off with enough clarity for the next step to proceed.

## Output Format

Your output should include:
- **Knowledge Gap** (what's the learning objective?)
- **Research Questions** (specific things you need to know)
- **Participant Criteria** (who and how many)
- **Time Constraint** (when do you need answers, and realistic timeline)
- **Selected Method(s)** (which method fits, and why)
- **Participant Source** (Askable direct vs Insights panel, and trade-off reasoning)
- **Logistics** (timeline, effort, dependencies, costs)
- **Success Criteria** (what counts as enough data)
- **Next Steps** (method-specific planning)

Use the template below to structure your plan.

## Guardrails

- **Be honest about time.** If you have 3 days, you can't do in-person interviews across 3 cities. Pick a method that fits.
- **Avoid research for research's sake.** If you already know enough to decide, move forward.
- **Flag sample quality trade-offs.** If using Askable direct, note the screener honesty assumption in your findings.
- **Scope is everything.** A tightly scoped 1:1 with 6 users beats a loose unmod with 100 if you know what you're testing.
- **Involve dependencies early.** If you need Insights team, get them in this conversation — don't plan research and then ask them to execute.

## When to Pause and Escalate

- **Timing mismatch:** Realistic research timeline doesn't fit your decision deadline. Escalate to PM/stakeholders; you may need to decide with less data or extend the timeline.
- **Participant access:** You can't reach the people you need within the time/budget. Talk to Insights team about trade-offs or alternatives.
- **Disagreement on what matters:** Team can't agree on learning objectives. This is a framing problem; loop back to `design-framing` or `design-approach-planning`.

---

## Research Plan Template

_Plan research activities to fill knowledge gaps and inform design decisions._

### Knowledge Gap & Learning Objectives

**What decision are we making?**

**What do we already know?**

**What's the gap?** (what would change our decision if we learned it)

**Learning objectives** (2-3 specific things we want to learn):
1. 
2. 
3. 

---

### Research Questions

Convert each learning objective into specific research questions.

**Objective 1:** [objective]
- Question:
- Question:
- Question:

**Objective 2:** [objective]
- Question:
- Question:

---

### Participant Criteria

**Who has the problem or behavior we're studying?**

**Screening criteria** (device, frequency, segment, role, behavior):

**Sample size & synthesis trade-off:**

Ideal: [number] / Adjusted to: [number] / Reason: [time constraint or complexity]

**Example participant profile:**

---

### Time Constraint (PRIMARY)

**When do we need insights?** (exact date)

**How many weeks do we have?** (realistic)

**Who's available to run this?** (you, team, Insights team)

---

### Research Method Selection

**Method:** (Unmod Askable / 1:1 Interviews / Surveys / Insights Partnership)

**Why this method?** (matches learning questions + time constraint + participant access)

**Realistic timeline:**
- Setup:
- Field:
- Analysis:
- Insights back:

---

### Participant Source & Trade-Offs

**Where are participants coming from?**
- ☐ Askable direct (fast, assume screener honesty)
- ☐ Insights internal panel (slower, verified customers/users)
- ☐ Insights recruitment (slowest, specific demographics)
- ☐ Site intercept (fast, unknown quality)

**Trade-off reasoning:**

**Sample quality assumptions:**

---

### Logistics & Synthesis Timeline

**Budget & Availability:**
- Method: [Askable/Insights panel/Insights recruitment]
- Cost: [Free (Askable) / Budget line (Insights)]
- Askable availability: [1 slot open / need to wait until date]
- Insights team coordination: [if needed, when do they need lead time?]

**Sample size & synthesis effort:**
- Sample size: [number]
- Answer complexity: [structured clicks/video, or open-ended text, or mix]
- Estimated synthesis time: [days]
- Buffer: [days]

**Who's running this?**
- You: [hours/days]
- Team member: [name, hours/days]
- Insights team: [involvement level]

**Dependencies** (Insights partnership, recruitment lead time, prototype prep, etc.):

---

### Success Criteria

**What counts as "enough data"?** (sample size, saturation point, pattern clarity)

**When do we stop collecting?**

**Confidence target after research:** (do we expect High confidence, or Medium + acceptance of risk?)

---

### Next Steps

**Method-specific planning needed:**
- ☐ Task design + Figma Make prototype (unmod)
- ☐ Interview guide + participant scheduling (interviews)
- ☐ Survey questionnaire + tool setup (surveys)
- ☐ Insights team brief + research design alignment (partnership)

**Timeline to start method-specific work:**

**Who's responsible for next steps:**
