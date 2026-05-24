---
name: design-accessibility
description: 'Run a designer-focused accessibility check before handoff. Focus on design-owned decisions: contrast, hierarchy, zoom and reflow, focus states, target sizes, motion, labels, hints, error messaging, keyboard journey expectations, and state coverage. This is not a full engineering accessibility audit. Triggers: design accessibility, accessibility checklist, a11y design review, WCAG design check, pre-handoff accessibility.'
argument-hint: 'Figma URL, screen, flow, or component to review (e.g. "run a design accessibility check on checkout form")'
---

# Design Accessibility

Use this skill when you want an accessibility review scoped to what designers directly own or strongly influence.

This is a **design accessibility** workflow, not a full implementation compliance audit. For deep cross-discipline accessibility audits, use [../../open-source/accessibility-expert/SKILL.md](../../open-source/accessibility-expert/SKILL.md).

## Standard

At Nine, the baseline is **WCAG 2.2 AA**. Use [../../../references/philosophy/design-philosophy.md](../../../references/philosophy/design-philosophy.md) as source-of-truth.

## When to Use

- Pre-handoff accessibility check for a Figma screen, flow, or component
- Design critique where accessibility is a primary review lens
- Checking focus states, contrast, zoom behaviour, and state coverage
- Auditing forms from a UX and content design perspective
- Preparing clear accessibility notes for engineering handoff

## Procedure

### 1. Scope the Review

Ask:

- What flow, screen, or component is in scope?
- Which platform(s): web, iOS, Android?
- Is this pre-handoff, redesign, or regression review?

### 2. Run the Designer Checklist

Check these design-owned areas:

- **Contrast**: text at 4.5:1 minimum, large text/UI at 3:1 minimum
- **Hierarchy and readability**: clear visual hierarchy and predictable grouping
- **Focus states**: visible focus on all interactive elements and designed focus order
- **Target size**: minimum touch targets for platform conventions
- **Zoom and reflow**: content remains understandable and usable at high zoom
- **Motion**: reduced-motion-respectful transitions and no critical motion-only cues
- **Forms**: clear labels, helpful hints, and actionable error messaging
- **State coverage**: default, hover, focus, active, disabled, loading, empty, success, error
- **Keyboard journey expectations**: expected tab sequence and escape paths are documented
- **Heading/content structure**: headings and sections are organized for scanning and orientation

### 3. Include WCAG 2.2 Design-Relevant Risks

Explicitly check and call out:

- Focus appearance
- Target size
- Dragging alternatives
- Consistent help placement
- Redundant entry in multi-step flows

### 4. Report Findings

Structure the output as:

- **Summary**: one paragraph with overall design accessibility quality
- **Issues**: Critical, Major, Minor
- For each issue: problem, user impact, WCAG reference, and design fix suggestion
- **Handoff notes**: what engineering must implement to preserve accessibility intent

### 5. Escalate to Broader Audits When Needed

If issues depend on semantics, ARIA behavior, screen reader output, or implementation details, escalate to [../../open-source/accessibility-expert/SKILL.md](../../open-source/accessibility-expert/SKILL.md).

For broader UX consistency + usability + accessibility reviews, use [../ui-ux-review/SKILL.md](../ui-ux-review/SKILL.md).
