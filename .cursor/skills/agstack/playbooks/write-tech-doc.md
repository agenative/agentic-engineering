# Write tech doc

Produce a short design document for a system or module. Audience is engineers who need architecture understanding, not implementation walkthroughs. Design over code; system/module level only.

1. **Scope and abstraction.** Confirm the codebase boundary the doc must cover (modules, services, boundaries). Confirm the audience and the abstraction level that fits them. Prefer module/system contracts, responsibilities, and interactions over file or function detail. Stop and ask if scope or audience is ambiguous.

2. **Survey the design.** Map the in-scope modules, their responsibilities, dependencies, and primary data/control flows. Identify algorithms or multi-step mechanisms that need clarification. Do not inventory source files or walk code line-by-line.

3. **Diagram where it clarifies.**
   - Block diagrams for cross-module relationships and dataflow.
   - Sequence diagrams for algorithms and multi-party mechanisms.
   - ER diagrams for data model and relationships.
   Omit diagrams that do not reduce ambiguity.

4. **Write the design doc.** Keep it short and precise. Cover purpose, scope, module responsibilities, interactions, key design decisions, and tradeoffs. Use diagrams from step 3 inline. Do not explain code, APIs signature-by-signature, class hierarchies, or coding details that belong in the implementation. Stay at system/module level.

5. **Trim.** Remove verbosity, restated points, and any coding-level exposition that slipped in. On-point prose only.

6. **Verify.** Confirm the doc matches the agreed scope and abstraction, uses diagrams where they help, exposes design not code, and stays short. Report path of the written doc and any open design questions.

7. **Format.** Unless specified otherwise, draw diagram in Mermaid and format the document as Markdown. 
