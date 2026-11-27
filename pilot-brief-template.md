# CRISP-DM Pilot Brief — Word Document Specification

The Pilot Brief is the document the user takes to a sponsor or steering group. It must be professional, concise (normally 4–8 pages) and fully traceable to the project record. Build it as a .docx following the docx skill.

## Document setup
- A4 page size unless the user's locale or request indicates US Letter. Margins 2–2.5 cm.
- One clean sans-serif font (e.g. Calibri or Arial), body 10.5–11 pt, headings in a single accent colour.
- Use real Word heading styles (Heading 1 / Heading 2) so a table of contents and navigation pane work.
- Header: project name and "CRISP-DM Pilot Brief". Footer: classification (default "Internal"), page X of Y.
- Tables: header row shaded, consistent column widths, no merged-cell gymnastics.
- No invented logos, signatures or names. Use role titles when names were not given.

## Structure (use these headings in this order)

**Title block** — project name, "CRISP-DM Pilot Brief", version, date, decision owner, prepared by ("Prepared with Claude for <owner>"), status (Draft for approval).

**Document control** — small table: version, date, change, approver.

**1. Executive summary** (half a page)
- The business problem and decision in two sentences.
- Recommendation: **Proceed / Revise / Stop**, stated first and plainly.
- Three to five key evidence points, each with its status (Observed / Assumption / Not executed).
- Decisions requested from the reader.

**2. Stage status at a glance** — table with one row per CRISP-DM stage: Stage | Status (Complete / In progress / Not yet completed) | Key output | Open issues.

**3. Business understanding** — problem, decision, owner, scope, constraints, baseline, success criteria table (business vs. analytical).

**4. Data understanding** — sources and coverage, data quality summary table, representativeness, privacy and sensitivity, leakage flags.

**5. Data preparation** — transformation log (summary), target definition, final inputs, split design.

**6. Modelling** — baseline, chosen approach and rationale, threshold method, limitations. Label rules as rules.

**7. Evaluation** — results table vs. baseline (test data only), workload, error consequences in business terms, group performance, uncertainty. If not executed, state so explicitly and describe the planned evaluation.

**8. Pilot deployment plan** — delivery, human review, ownership table, monitoring and review cadence, escalation / rollback / stop criteria, expansion gate.

**9. Risks and mitigations** — table: Risk | Likelihood | Impact | Mitigation | Owner.

**10. Recommendation and next actions** — the recommendation repeated with rationale; next actions table: Action | Owner | Due | Dependency.

**Appendix A — Project record** (decisions, assumptions, transformations, results, unresolved issues).
**Appendix B — Glossary** of the technical terms used, in plain language.

## Content rules
- Every figure must come from an analysis actually run in the conversation. Anything else is labelled "Not executed" or "Assumption".
- Stages not reached appear with status "Not yet completed" and the planned approach — never with placeholder numbers.
- Keep personal or sensitive data out of the document; describe fields, aggregate counts only.
- Write in the same plain, professional register as the conversation; explain each technical term at first use or in the glossary.
- Before presenting, check: recommendation stated in the executive summary; every table has a header row; no unlabelled numbers; page numbers render; headings use Word styles.
