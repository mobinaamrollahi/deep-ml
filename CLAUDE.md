# Rules

## General

1. Before pushing, ask for approval.
2. Upon each pull, read the `.tex` file and make sure everything is correct grammatically.
3. Upon each pull, read the `.tex` file and make sure the math is correct and compiles.
4. Upon each pull, read the `.tex` file and make sure all equations have labels prefixed with `eq:`, and all sections, subsections, subsubsections, and paragraphs are labeled following the cascading convention: `\label{sec:name}`, `\label{subsec:sec-name:subsec-name}`, `\label{subsubsec:sec-name:subsec-name:subsubsec-name}`, `\label{para:sec-name:subsec-name:subsubsec-name:para-name}`.

## Macros

5. All reusable mathematical commands (symbols, operators, shorthands) must be defined in `macros.tex`, which is imported into `techniques.tex` via `\input{macros}`. Any new mathematical term introduced in the document must have its macro defined there first.

## Numpy

6. Keep every item in the Numpy section's itemized list to at most 120 characters.

## Diffusion Models

7. `diffusion_model.tex` has two parts. Its Plan section is a progress tracker, maintained like `backup_plan.tex`. Everything after the Plan section is notes and follows the same rules as `techniques.tex` (rules 2–5).
