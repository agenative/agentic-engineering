# Write developer README

Produce a README that lets an experienced developer run and trust a tool or module in minutes. Actionable, precise, not verbose. Usage docs only; design rationale belongs in `write-tech-doc` and ADRs.

1. **Ground in facts.** Read the entry points (Makefile/CLI), config templates, shipped example configs, and existing docs (AGENTS.md, glossary, ADRs). Run the primary command if you can. Note what the tool does not do. Every command, path, and field in the README must exist; do not write from memory.

2. **Fix the skeleton in user-journey order.** Title with what it is and what it is not (2 sentences, link glossary/ADR). Then open with **Topology** as the stage-setter: what the tool offers and which targets or components it talks to. Add one Mermaid diagram when there are several targets or components; skip it for a single-target tool. Then Quick start (Prerequisites, Run) → Read results → Validate results (only if output can be wrong) → Customize → Extend → How it runs (internals, last, optional). Drop any section the reader does not act on.

3. **Prerequisites: what and where, never how.** Bullets of what is needed, each with a short inline example. One line naming the files where each is defined. Add a note only for a non-obvious gotcha (e.g. "must allow password login"). Link existing setup docs instead of repeating them.

4. **Run: zero-edit copy-paste.** One fenced block per target: `cd` plus one command. Ship runnable example configs so the reader does not copy and edit first. Name examples by intent (`single_call`, `1_min`), not internal jargon (`smoke`, `c1`). Add only the one or two caveats that prevent a wrong run (what not to start, warnings that are expected).

5. **Push config detail into the config template.** Field meaning, defaults, and valid values live as comments in the template or example file, so the file is self-contained. The README names the file to copy, the one command, and the packaged examples. Do not restate fields.

6. **Results: interpret, do not dump.** Explain only what a reader could misread: counting and exclusion rules, units, formulas, what good looks like. Give a decision rule (use / discard). If numbers can be wrong, add a short checklist with runnable commands and an explicit pass/fail rule.

7. **Presentation: bullets first, tables only for real grids.**
   - A list of items, each with a one-line description: use bullets (`- \`item\` — description`). Two-column tables waste space and hurt readability.
   - Use a table only when each row has three or more attributes that a reader compares across rows (e.g. file | where | what it does).
   - Use a definition-style bullet list for field or metric meanings (`- Completed — ...`).

8. **Trim.** Cut how-to-get steps for common tasks, field-by-field restatement, duplicated instructions that exist elsewhere (link them), tables where bullets work, change history, and hedging. Keep a sentence only if it changes what the reader does or how they read the output.

9. **Verify.** Run or grep every command, path, config name, and link. Check the README's examples match the real example files. Check that every table has three or more columns of comparable data. Report the README path and anything you could not verify.

10. **Format.** Markdown, Mermaid for diagrams, following the project's AGENTS.md.
