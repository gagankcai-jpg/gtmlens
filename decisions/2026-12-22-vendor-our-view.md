## Decision: Vendor pages lead with "Our view" (view, verdict, last-reviewed date), starting with nine profiles
## Context: Profiles with several dated updates made readers piece together the current position. Phase 3 of the Q1 2027 design plan; the nine views were approved as written on Dec 22, 2026.
## Alternatives considered: (1) rewrite each take and drop the history; (2) move updates into a new field by hand; (3) keep the take as one field and split its "Update (Mon YYYY):" paragraphs when the page is drawn.
## Reasoning: Option 3 changes no stored history, and future updates written in the same format appear in "What changed" without extra work. The fields are registered in functions.php (P23) because the theme editor cannot create files.
## Trade-offs accepted: An update must be its own paragraph and start exactly "Update (Mon YYYY):", or it shows under "Original analysis". Verdicts are desk judgements. Views need a new review after funding, ownership or pricing changes.
## Supersedes: none
