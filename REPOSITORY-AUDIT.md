# Repository Consistency Audit

**Purpose:** Track the final consistency audit of the Substack Article Facilitator repository so that the scope, decisions and completed work remain visible between sessions.

**Status:** Repository audit complete; live workflow trial pending  
**Last updated:** 28 November 2026

## Agreed approach

Complete a repository-level review in four stages, correcting issues found and verifying every change in GitHub. Estimated effort: **15–20 minutes**, assuming no unexpected problems.

This audit checks the repository files and their instructions. It is not, by itself, proof that the plugin has passed a live runtime test. A separate trial in the actual working environment will follow.

## Progress tracker

### Stage 1 — Inspect the complete repository
- [x] Confirm the expected files exist and are named correctly:
  - [x] `plugin.json`
  - [x] `README.md`
  - [x] `skills/article-coach/SKILL.md`
  - [x] `skills/article-writer/SKILL.md`
  - [x] `skills/article-grader/SKILL.md`
  - [x] `author-profile.md`
  - [x] `brand-profile.md`
- [x] Check that internal file references and paths are correct.
- [x] Check that the README accurately describes the actual repository.

**Stage outcome / findings:** Complete. All seven expected files are present at their documented paths, README accurately reflects the repository, and the manifest's repository metadata is consistent. Fixed a malformed reference in `brand-profile.md`, corrected duplicate step numbering in Article Writer, and clarified that Article Coach must confirm profiles before skipping idea generation. The three corrected files were re-fetched and verified.

### Stage 2 — Check that the three components work together
- [x] Confirm Article Coach is the controller of the end-to-end workflow.
- [x] Confirm Article Writer follows the agreed writing methodology.
- [x] Confirm Article Grader applies the agreed scoring criteria.
- [x] Confirm Writer applies Grader recommendations without taking over grading.
- [x] Confirm the revision limit and pass threshold are consistent across the skills.

**Stage outcome / findings:** Coach controls the workflow, Writer drafts and applies the Grader's feedback, Grader returns an independent scorecard, and the 8/10 threshold with a maximum of three revision rounds is consistent. Profile handling remains separated and conditional.

### Stage 3 — Test the important workflow scenarios
- [x] Author writes about themselves and their expertise, with no company involvement: brand interview is skipped.
- [x] Author writes about one company: the separate profile for that company is used.
- [x] Author writes about multiple companies: each organisation has its own profile and only the relevant one is used.
- [x] No completed author profile is available: Coach uses the author interview guide.
- [x] User only wants an existing article graded: Grader can work independently without unnecessary profile interviews.

**Stage outcome / findings:** All five scenarios pass an instruction-level walkthrough across Coach, Writer and Grader. These are documented workflow dry-runs, not live execution tests in the plugin environment.

### Stage 4 — Correct issues and verify changes
- [x] Make only corrections supported by the audit findings.
- [x] Re-fetch each changed file from GitHub.
- [x] Confirm the committed content contains the intended corrections.
- [x] Update this tracker with the final outcome and any remaining limitations.

**Stage outcome / findings:** Complete. Corrections were limited to issues found in the review. Updated files were re-fetched and checked after commit. The remaining limitation is that a live plugin/runtime trial has not yet been performed.

## Important profile rules to preserve

- `author-profile.md` and `brand-profile.md` are separate interview guides/templates, not completed profiles.
- The final author interview question is: **“Will you be writing articles about a company, brand or organisation?”**
- If the answer is **no**, do not conduct a brand interview.
- If the answer is **yes**, complete the author profile first, then establish a separate profile for the relevant organisation.
- Keep personal identity, experience and writing voice separate from organisational facts and claims.
- Never invent credentials, company history, products, customers, results, statistics, testimonials or approvals. Mark missing facts `[TO CONFIRM]`.
- Do not claim that a profile or document has been saved unless the storage action is confirmed.

## After the audit — live workflow trial

The repository audit is followed by a practical test in the plugin's actual working environment:
- [ ] Run a scenario with no company/brand involvement.
- [ ] Run a scenario involving one company and its separate profile.
- [ ] Check the article drafting, grading and revision hand-off.
- [ ] Record any runtime issues separately from repository-level findings.

**Note:** This live trial is a follow-on test, not included in the 15–20 minute repository-audit estimate.

## Change log

| Date | Update |
|---|---|
| 28 November 2026 | Completed the four-stage repository audit. All five workflow scenarios passed an instruction-level dry run. Corrected three issues and verified committed changes. Live runtime trial remains separate and pending. |
