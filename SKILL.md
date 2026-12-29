---
name: semantic-html-first
description: Build, revise, or audit web interfaces with semantic HTML, native browser controls, minimal CSS, and concise UI copy. Use for webpages, dashboards, settings forms, internal tools, and other web UIs when the user wants an uncluttered, practical interface or wants to remove AI-generated UI bloat.
---

# Semantic HTML First

Start with a working document, not a design system. Add visual treatment only when it serves a specific purpose.

## Build

- Use landmarks, headings, paragraphs, lists, tables, and forms according to their meaning. Preserve a logical reading order.
- Use links for navigation and buttons for actions. Prefer native inputs, selects, checkboxes, radios, and disclosure elements to custom imitations.
- Use the existing stack. Do not add a framework, component library, icon set, or font solely for styling.
- Begin with browser defaults. Add CSS for readable typography, alignment, spacing, responsive layout, contrast, and meaningful visual distinction.
- Keep related elements close together. Use headings and simple separators before introducing containers. Do not wrap every group of content in a card.
- Avoid decorative badges, gradients, shadows, oversized headings, ornamental icons, and rounded containers unless they solve a concrete visual or functional problem.
- Preserve keyboard navigation, visible focus, accessible names, meaningful status feedback, and mobile usability.

## Write

- Use direct, familiar labels. A link or button should often be sufficient on its own.
- Do not restate a heading, label, action, or visible state in a subtitle or explanatory paragraph.
- Retain instructions, constraints, error messages, confirmations, and help text when they convey information the user cannot infer.
- Keep information and controls visible rather than concealing them merely to make the page appear clean.

## Review

For each component, sentence, and CSS rule, ask what would become harder to understand or use if it were removed. Remove it if nothing meaningful changes. Then verify that the remaining interface works at narrow and wide widths, with keyboard input, and in supported color schemes.

Respect explicit design requirements and established project conventions. Minimalism is a starting point, not a reason to omit functionality or accessibility.

See `examples/settings.html` for a small standalone example.
