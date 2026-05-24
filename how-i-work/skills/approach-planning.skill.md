---
name: design-approach-planning
description: 'Assess a framed design problem to determine discovery depth. Takes the framed brief from design-framing and evaluates unknowns, impacts, dependencies, and reversibility to recommend Light/Medium/Deep discovery approach. Use after design-framing to decide what you still need to learn before solution design. Triggers: design approach, plan approach, right-size discovery, how deep should discovery go, what do we still need to know, discovery roadmap.'
argument-hint: 'Framed design brief or problem (e.g. "assess the discovery needed for account recovery")'
---

# Design Approach Planning

Use this skill after `design-framing` to assess a framed problem and determine how deep discovery needs to go.

This is step 2 of the discovery loop. It takes what you framed and evaluates what's still unknown, what could go wrong, and what impacts/dependencies exist. From there, it recommends a discovery depth (Light/Medium/Deep) and a high-level sequence.

## Boundaries

This skill is for **assessing a framed problem and planning discovery depth**, not running detailed research or solution design.

- Use this skill to take a framed brief and evaluate unknowns, risks, impacts, and dependencies.
- Input: A framed problem from `design-framing` (with confidence level and known unknowns).
- Output: Recommended discovery depth and a high-level sequence of activities.
- Use `research-planning` after this to design detailed research methods.
- Use `design-explore` to ideate solutions once discovery is complete and the problem is validated.

## When to Use

- Taking a framed brief and needing to assess what's still unknown or risky
- Deciding whether to run light, medium, or deep discovery
- Aligning PM/design/engineering on discovery scope before committing work
- Evaluating impacts, dependencies, and reversibility of the framed problem
- Rescoping when timelines, risk, or constraints change

## Procedure

### 1. Start with the Framed Brief

Ask the user to share the framed problem from `design-framing`:
- What is the problem and user?
- What success looks like?
- What are the confidence level and flagged unknowns?
- What constraints exist?

This becomes your input for assessing discovery depth.

### 2. Assess the Problem Shape

Score each area as Low, Medium, or High:

- **Ambiguity**: how unclear is the problem and root cause?
- **Impact/Risk**: user, business, and quality risk if wrong
- **Breadth**: one surface or cross-journey/system change
- **Evidence strength**: existing signal quality and recency
- **Reversibility**: easy rollback (two-way door) or hard to unwind (one-way door)
- **Dependencies**: how many teams/systems must align

### 3. Recommend Discovery Depth

Choose one path based on the assessment:

- **Light path** (low risk, reversible, strong evidence)
- **Medium path** (moderate ambiguity/risk, partial evidence)
- **Deep path** (high ambiguity, high risk, low confidence, one-way door)

For the selected path, define:
- confidence target to proceed
- explicit check-in points
- stop/go criteria

### 4. Define a Discovery Sequence (Not Detailed Scripts)

Create a short sequence of activities at the right level, for example:
- context scan and assumptions audit
- targeted input gathering
- quick concept probes
- synthesis checkpoint
- decision checkpoint

Keep this section action-oriented and brief. Detailed method plans belong in `research-planning`.

### 5. Capture Risks, Assumptions, and Unknowns

Document:
- top assumptions that could invalidate the plan
- biggest unknowns still open
- signals to watch that would trigger a scope change

### 6. Produce the Approach Plan

Your output should always include:
- recommended depth: Light / Medium / Deep
- why this depth is appropriate
- scope boundaries (in/out)
- confidence level and what would increase confidence
- checkpoints and decision gates
- risks and mitigations

Use the structure below as your template.

## Output Format

Return a concise plan with these headings:
- **Problem Summary** (reference to the brief)
- **What's Still Unknown** (knowns vs unknowns)
- **Risk & Impact Assessment** (what matters if wrong, dependencies)
- **Recommended Discovery Depth** (Light / Medium / Deep with rationale)
- **Approach Sequence** (high-level activities, not detailed methods)
- **Confidence Targets & Decision Gates** (when/how to validate assumptions)

## Guardrails

- Keep it design-led but cross-functional in language.
- Avoid team- or company-specific process labels unless the user asks.
- Prefer right-sized plans over heavy process.
- If context is weak, ask for only the minimum extra details required.

## Next Step: Research Planning

Once discovery depth is agreed, use `research-planning` to design the specific methods and activities for that depth.

---

## Design Approach Plan Template

### 1. Decision Context

- **Problem/opportunity**:
- **Decision to make**:
- **Deadline / time horizon**:
- **Consequence of wrong decision**:

### 2. Problem Shape Assessment

Rate each as Low / Medium / High, with one-line rationale.

- **Ambiguity**:
- **Impact/Risk**:
- **Breadth**:
- **Evidence strength**:
- **Reversibility**:
- **Dependencies**:

### 3. Recommended Discovery Depth

- **Recommendation**: Light / Medium / Deep
- **Why this is right-sized**:
- **What is in scope**:
- **What is out of scope**:

### 4. Approach Sequence

List 3-6 high-level activities in order.

1. 
2. 
3. 
4. 

### 5. Risks, Assumptions, Unknowns

- **Top assumptions**:
- **Key unknowns**:
- **Main risks**:
- **Mitigations**:

### 6. Decision Gates

- **Gate 1 (checkpoint + evidence needed)**:
- **Gate 2 (checkpoint + evidence needed)**:
- **Go/No-go criteria**:

### 7. Confidence and Next Step

- **Current confidence**: Low / Medium / High
- **What increases confidence most**:
- **Immediate next best step**:
