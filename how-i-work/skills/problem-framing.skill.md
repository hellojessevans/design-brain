---
name: design-framing
description: 'Frame a design problem sharply on one page. Define the problem, user, success criteria, and scope so design and cross-functional teams align on what is being solved. This is the first step — capture what you know so far, then use design-approach-planning to assess what you still need to know. Triggers: frame the problem, design brief, sharpen the scope, define success criteria, design framing, what are we solving, align on the problem, put it on a page.'
argument-hint: 'Design problem or feature to frame (e.g. "frame the design brief for account recovery")'
---

# Design Framing

Use this skill first to get the problem on a page and align the design team and cross-functional partners (product, engineering) on what you think is being solved.

This is step 1 of the discovery loop. It captures what you know *so far* about the problem. After framing, use `design-approach-planning` to assess what you still need to know and how deep discovery should go.

## Boundaries

This skill is for **problem framing**, not solution design or discovery depth planning.

- Use this skill to define the problem, user, success criteria, constraints, and scope **based on what you know today**.
- After this, use `design-approach-planning` to assess unknowns and right-size discovery effort.
- Use `design-explore` to ideate solution directions once the problem is clear and you've validated your approach.

## When to Use

- Starting design work and the brief feels unclear or contested
- Design, product, and engineering disagree on what the problem is
- The success criteria are vague ("make it better" instead of "reduce time to task by 30%")
- Scope creep is a risk and you need explicit in/out decisions
- Aligning stakeholders before committing design effort

## Procedure

### 1. Gather What You Already Know

Ask the user or team to provide:
- Initial problem statement (from product, support, research, or intuition)
- Any existing research, data, user feedback, or metrics
- Draft success criteria or outcomes
- Constraints (technical, timeline, stakeholder, brand)
- Key stakeholders and their concerns

### 2. Sharpen the Problem Statement

Use the **Lean Brief** structure to fill in each section. Work through collaboratively; this is a thinking tool, not a document exercise.

Start with:
- **Problem**: What is the specific pain point or opportunity? Why does it matter?
- **"How Might We"**: Reframe as a design challenge (e.g. "How might we help users find their order faster so they spend less time in support?")
- **Evidence**: What signals prove this is real? (user feedback, metrics, support tickets, research)

Then clarify:
- **User/Customer**: Who is affected? What is their context? What job are they trying to do?
- **Success Criteria**: How will you know this is solved? What user value and business value matter most?
- **Constraints**: What are the hard limits? (tech complexity, timeline, brand guardrails, dependencies)
- **Scope**: What are you solving now vs. later? (explicit in/out decisions)

### 3. Define the Hypothesis

Articulate what you believe will happen if you solve this:
- **Consumer perspective**: What will users gain or experience differently?
- **Business perspective**: What does the business/organisation gain or improve?

### 4. Capture Risks, Assumptions, and the Kill Question

Document:
- **Top assumptions**: What are you assuming is true? What could invalidate this?
- **Risks**: What could make this fail? (tech complexity, adoption, resourcing, dependency on other teams)
- **The "Kill Question"**: What is the one thing you need to learn first to decide if this is worth pursuing?

### 5. Assess Confidence and Flag Unknowns

Rate the team's current confidence on this brief (Low / Medium / High):
- **Low**: The problem is unclear, evidence is weak, or there's disagreement on scope. 
- **Medium**: The problem is mostly clear, but some unknowns remain. 
- **High**: The problem is clear, evidence is strong, scope is aligned. 

Capture what's still unknown or uncertain. This feeds directly into `design-approach-planning` to assess discovery depth.

### 6. Produce the Framing Brief

Your output should always include:
- **Problem & Challenge** (what + why + how might we)
- **User/Customer** (who has this, context)
- **Success Criteria** (user value + business value + key metrics)
- **Hypothesis** (consumer + business beliefs)
- **Evidence** (what signals support this)
- **Constraints & Scope** (what's in, what's out, why)
- **Risks, Assumptions, Kill Question**
- **Confidence Level** (Low / Medium / High)
- **Next Steps** (what's needed to increase confidence)

Use the structure below as your template.

## Output Format

Produce a crisp, one-page brief (or 2-page max if detail is needed).

- Keep language clear and cross-functional — write for designers, PMs, and engineers.
- Use bullet points and short sections over prose.
- Flag assumptions and trade-offs explicitly.
- Be honest about confidence level and gaps.

## Guardrails

- If the problem is genuinely unclear, ask for a research or discovery step first before framing.
- If teams disagree on the problem, surface that disagreement explicitly. Don't paper over it.
- Keep the brief design-led but collaborative — this is not a PM-only document.
- Prefer clarity over completeness. If a section feels soft, flag it rather than over-writing it.

## Next Step: Design Approach Planning

Once the brief is framed, use `design-approach-planning` to:
- Assess what's still unknown or risky about this framed problem
- Evaluate impacts, dependencies, and reversibility
- Recommend how deep discovery needs to go (Light / Medium / Deep)
- Plan the discovery sequence

## When to Pause and Get Help

If you surface high disagreement or very low confidence:
- Surface the disagreement explicitly — don't paper over it
- Recommend a workshop to align stakeholders before moving forward
- If confidence is very low (problem is too fuzzy), you may need research or stakeholder input before a sharp framing is possible

---

## Lean Brief Template

_A one-page problem brief to align the team before solution design work._

### Initiative / Challenge Name

**Date:** 
**Owner:** 
**Key Stakeholders:** 

---

### 1. Problem & Challenge

#### What is the problem?
Describe the specific pain point(s). Be precise — not "mobile is slow" but "users on 4G networks wait >5s for image load, causing 40% abandonment in checkout."

**Problem:**

#### The "How Might We"
Reframe as a design challenge.

**How might we** [action] **for** [user] **so that** [desired outcome]?

#### Evidence
What signals prove this is real? Link or reference:
- User feedback / support tickets
- Quantitative data / metrics
- Research findings
- Competitive/industry signals

**Evidence:**

---

### 2. User / Customer

#### Who has this problem?
Include segments, behaviours, context of use if helpful.

**Who:**

#### Context
When/where does this happen? What is the user's situation?

**Context:**

---

### 3. Success Criteria

#### User Value
What is the value to the end user?

**Consumer value:**

**Business user / Editorial value:**

#### Outcome Metrics
What are the key numbers or behaviour changes you want to move?

**Key metrics:**

#### Leading Indicators
What is the first sign this is working?

**Leading indicators / signals:**

---

### 4. Hypothesis

What do you believe will happen if you solve this?

**Consumer:** We believe that [outcome] will happen if [user] gets [benefit], because [reason].

**Business:** We believe that [business outcome] will happen if [user/org] gets [benefit], because [reason].

---

### 5. Constraints & Scope

#### Constraints
What are the hard limits? (tech, timeline, brand guardrails, dependencies, resourcing)

**Constraints:**

#### What We're Solving Now
What is explicitly in scope?

**In Scope:**

#### What We're Not Solving Yet
What are we deliberately deferring?

**Out of Scope:**

---

### 6. Risks, Assumptions, Kill Question

#### Top Assumptions
What are you assuming is true? What could invalidate this frame?

**Assumptions:**

#### Risks
What could make this fail? (adoption, tech complexity, stakeholder buy-in, resourcing, dependencies)

**Risks:**

#### The "Kill" Question
What is the one thing you need to learn first to decide if this is worth pursuing?

**Kill Question:**

---

### 7. Confidence & Next Steps

#### Confidence Level
**☐ Low** — Problem unclear, evidence weak, or misalignment on scope. More discovery needed.
**☐ Medium** — Problem mostly clear, some unknowns remain. Ready for exploration with checkpoints.
**☐ High** — Problem clear, evidence strong, scope aligned. Ready to explore solutions.

#### What Increases Confidence?
What would help the team move forward with more confidence?

**Next steps:**
