# Style Guide

## Goal

Produce academic figures that are clean, readable, and easy to insert into a thesis.

## Default layout

- Prefer left-to-right flow.
- Use top-to-bottom only when the process is naturally hierarchical.
- Keep the number of turns per connector as low as possible.
- Split the figure if one diagram becomes crowded.

## Diagram types

| Type | Preferred form | Notes |
| --- | --- | --- |
| Flowchart | Horizontal chain with decisions below or above | Keep the main path obvious. |
| System architecture | Layered or modular blocks | Show inputs, core logic, and outputs clearly. |
| Structure diagram | Tree or grouped modules | Use hierarchy, not a dense mesh. |
| Algorithm diagram | Step chain with brief feedback loops | Avoid tangled back edges. |
| UI/process diagram | Input -> processing -> result | Show only the evidence that matters. |

## Nodes

- Use rounded rectangles for normal steps.
- Use diamonds for decisions.
- Use ovals for start/end.
- Use document or callout shapes only when the label needs a different semantic.
- Keep text short. If a node needs a paragraph, the figure is too crowded.

## Group boxes

- Wrap related blocks in dashed containers.
- Use a light warm fill for modules or subsystems.
- Put the module name inside the box or on the top edge.
- Do not use group boxes only for decoration. Every group must communicate structure.

## Color rules

- Use one neutral base color for most nodes.
- Use blue for core pipeline steps.
- Use green for results or successful outputs.
- Use orange for retry, warning, or fallback paths.
- Use gray for secondary notes or annotations.
- Keep saturation low and avoid vivid rainbow palettes.

## Lines and arrows

- Route connectors manually when auto-routing creates bends, crossings, or overlaps.
- Prefer one clean elbow over several small zigzags.
- Keep branch labels close to the branch origin.
- Center vertical lines on the target node when possible.
- Keep arrows consistent across the figure.
- If a connector still looks awkward, redraw the local area instead of accepting it.

## Text and formulas

- Use a consistent Chinese font, such as Microsoft YaHei or another readable sans-serif.
- Keep font sizes stable across one figure.
- Render formulas as actual text or rendered graphics.
- Never leave raw LaTeX source visible in the final figure.

## Export

- Save the editable source file as `.drawio`.
- Export the same figure as `.svg` and `.png`.
- Use the same basename for all three files.
- Check the SVG in the target document and keep PNG as a fallback.
- Do not ship a figure until it is readable at thesis insertion size.
