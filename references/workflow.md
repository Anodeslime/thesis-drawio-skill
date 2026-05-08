# Workflow

## 1. Read the task

- Read the surrounding thesis text or caption first.
- Identify the figure role: explanation, evidence, workflow, structure, or interface.
- Reuse an existing drawio source if one already exists.

## 2. Choose the layout

- Default to a horizontal layout.
- Use a vertical layout only when the logic is naturally layered.
- Keep the main path linear.
- Move side information into grouped boxes or annotations.

## 3. Draft the figure

- Place the major blocks first.
- Add branches, loops, and exception paths second.
- Leave space for labels before tightening positions.
- If the draft is too dense, split it into two figures.

## 4. Clean the routing

- Remove unnecessary bends.
- Align parallel connectors.
- Avoid line crossings unless they are truly unavoidable.
- Make yes/no branches symmetric.
- Re-check each connector after moving a node.

## 5. Finalize the visual style

- Normalize font, line width, arrow size, and corner radius.
- Apply a light, restrained palette.
- Use dashed grouping boxes where modules need separation.
- Keep the title and caption aligned with the thesis numbering.

## 6. Export and verify

- Export `.svg` and `.png` together.
- Confirm the text is still readable at the target insertion size.
- Confirm the figure matches the surrounding chapter wording.
- Keep the editable source file with the same basename for later edits.

## 7. Revision policy

- If the user asks for a small change, do not rebuild the whole figure.
- If a line is ugly, fix the line first.
- If the layout is fundamentally crowded, rebuild the local section.
- If the figure serves as evidence, preserve the evidence and improve the presentation around it.
