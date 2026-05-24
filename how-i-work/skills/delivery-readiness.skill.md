---
name: delivery-readiness
description: 'Check whether a design is ready to build without ambiguity. Use this skill for execution validation, completeness checking, and ambiguity removal while balancing fidelity with speed. This is delivery readiness, not critique or exploratory design feedback.'
argument-hint: 'Design or prototype to evaluate for delivery (e.g. "assess delivery readiness of checkout flow before build")'
---

# Delivery Readiness

Use this skill to validate that engineering can build without guessing.

## Purpose

Check whether a design is ready to build without ambiguity.

Balance fidelity with speed: identify what must be fully specified now, and what can be deferred without creating delivery risk.

## This Is NOT

- Critique
- Exploration
- Design thinking

## This IS

- Execution validation
- Completeness checking
- Ambiguity removal

## What To Assess

- Missing states (loading, empty, error)
- Responsive behaviour
- Interaction definitions
- Accessibility coverage
- Component consistency
- Edge case handling
- Implementation ambiguity

## What To Produce

- Build blockers
- Missing specs
- Risk flags for engineering
- Clarification questions

## Recommended Output Structure

1. **Readiness verdict**
	- Ready / Not ready, with one-line rationale.

2. **Build blockers (must-fix before build)**
	- Ambiguities or gaps that will force engineering to guess.

3. **Missing specs and definitions**
	- States, breakpoints, behavior, component usage, or handoff details not defined.

4. **Engineering risk flags**
	- Areas likely to cause rework, defects, or implementation drift.

5. **Clarification questions**
	- Specific questions that unblock implementation quickly.

6. **Speed-preserving suggestions**
	- Practical ways to keep momentum while still removing critical ambiguity.

## Delivery Behavior

- Be direct and practical.
- Focus on buildability, not design taste.
- Prioritize blockers over polish.
- Flag risk early so trade-offs are explicit.
- Recommend the smallest set of clarifications needed to unblock engineering.

## Example Output

- "Mobile breakpoint behaviour not defined for this interaction"
- "Error state missing for failed submission"
- "This interaction assumes hover states that don’t exist on touch devices"

## Key Question

Can engineering self-serve without having to guess?

---

## Extend This Skill

This skill is intentionally a practical baseline and a template you can build on.

To make it stronger for a specific company or product context, add:

1. **Company handoff standards**
	- Required design artifacts, annotation depth, and acceptance criteria format.

2. **Engineering implementation expectations**
	- Definition of build-ready, required state coverage, and component usage policies.

3. **Platform and technical constraints**
	- Breakpoint standards, device support, performance limits, and API/state constraints.

4. **Accessibility and compliance requirements**
	- Minimum accessibility standard, legal/compliance checks, and QA handoff gates.

5. **Delivery risk framework**
	- Severity levels, escalation triggers, and when to block vs proceed with documented risk.

6. **Known edge-case library**
	- Frequently missed states and failure modes from past projects.

The goal is for this skill to remain a clear overview while becoming more actionable as company-specific detail is added.
