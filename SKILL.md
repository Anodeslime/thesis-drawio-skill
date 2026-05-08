---
name: thesis-drawio-skill
description: Refine or create paper-ready draw.io/diagrams.net diagrams for thesis flowcharts, system diagrams, structure diagrams, algorithm diagrams, and UI/process figures. Use when Codex needs to build, polish, re-route, or export academic diagrams, especially when layout, arrows, grouping boxes, formulas, or SVG/PNG output need manual adjustment.
---

# Thesis Drawio Skill

## Role

Make thesis figures look like paper figures, not app screenshots.

## Core Rules

- Prefer an existing `.drawio` source file when it already exists.
- Keep the main layout horizontal unless a vertical layout is clearly clearer.
- Use short, factual labels.
- Group related blocks with dashed containers and a light warm fill.
- Route connectors by hand when auto-layout creates bends, crossings, or overlaps.
- Keep yes/no branches symmetric and readable.
- Render formulas as text or rendered graphics. Do not paste raw LaTeX source into the figure.
- Export the source `.drawio`, plus matching `.svg` and `.png`, with the same basename.
- Check the exported figure at the final thesis insertion size before finishing.

## Workflow

1. Read the figure purpose and the surrounding thesis text first.
2. Decide the diagram type: flow, architecture, structure, algorithm, or UI/process.
3. Sketch a left-to-right backbone and place grouped modules first.
4. Add nodes, then add connectors, then clean every bend and crossing by hand.
5. Tighten spacing, labels, and group boxes.
6. Export `.svg` and `.png`, then verify the result in Word or at real size.
7. If the user asks for minimal edits, preserve the existing visual language and only fix the weak parts.

## When the Input Is Rough

- Treat Mermaid, screenshots, or hand-drawn sketches as drafts.
- Rebuild the final figure in draw.io if the draft still looks crowded or uneven.
- Split one overloaded diagram into two figures if the layout becomes cramped.
- Keep source and export names aligned so the figure is easy to reference in the thesis.

## References

- [Style guide](references/style-guide.md)
- [Workflow](references/workflow.md)
- [Checklist](references/checklist.md)

Read the references when you need layout details, routing conventions, export rules, or a final review list.

## Avoid

- decorative effects
- dense paragraphs inside nodes
- random line breaks in the middle of a logical path
- raw LaTeX source rendered as visible text
- unreadable labels or captions that only make sense after guessing
