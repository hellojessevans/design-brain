# Accessibility

## Accessibility Standards

We design for the full range of people who use our products: different ages, abilities, devices, contexts, literacy levels, and levels of digital confidence.

### Our Standard

WCAG 2.2 AA is the minimum accessibility standard for all design work. This is not a stretch goal. It is the baseline.

What this means in practice:

| Requirement | Standard |
|---|---|
| Colour contrast | 4.5:1 for normal text, 3:1 for large text (18pt+) and UI components |
| Touch targets | Minimum 44x44pt (iOS) / 48x48dp (Android) / 24x24px minimum (web, 44px recommended) |
| Text alternatives | All meaningful images, icons, and media have alt text or aria-labels |
| Keyboard access | All interactive elements reachable and operable via keyboard |
| Screen reader | Logical reading order, semantic structure, meaningful labels |
| Motion | Respect prefers-reduced-motion; no autoplaying animation without controls |
| Responsive text | Content reflows at 400% zoom without horizontal scroll |

### How It Fits In

Accessibility is not a separate workstream or an end-stage QA catch. It applies across every stage:

- Research: include participants with diverse abilities when testing
- Design: check contrast, targets, and reading order as you design, not after
- Prototyping: test key flows with screen readers and keyboard navigation
- Systems thinking: account for assistive technology in system design
- Delivery: include accessibility in the definition of done and quality bar
- Design system: components should be accessible by default; accessibility is a component requirement, not an add-on