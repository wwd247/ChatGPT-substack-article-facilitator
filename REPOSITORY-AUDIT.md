# Repository Consistency Audit

**Purpose:** Track the final consistency audit of the Substack Article Facilitator repository so that the scope, decisions and completed work remain visible between sessions.

**Status:** Not started  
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
- [ ] Check that internal file references and paths are correct.
- [ ] Check that the README accurately describes the actual repository.

**Stage outcome / findings:** All seven expected files have been confirmed at their documented paths. README was absent initially and has now been created and re-fetched successfully. Cross-file references and content consistency remain to be checked.

### Stage 2 — Check that the three components work together
- [ ] Confirm Article Coach is the controller of the end-to-end workflow.
- [ ] Confirm Article Writer follows the agreed writing methodology.
- [ ] Confirm Article Grader applies the agreed scoring criteria.
- [ ] Confirm Writer applies Grader recommendations without taking over grading.
- [ ] Confirm the revision limit and pass threshold are consistent across the skills.

**Stage outcome / findings:** Pending.

### Stage 3 — Test the important workflow scenarios
- [ ] Author writes about themselves and their expertise, with no company involvement: brand interview is skipped.
- [ ] Author writes about one company: the separate profile for that company is used.
- [ ] Author writes about multiple companies: each organisation has its own profile and only the relevant one is used.
- [ ] No completed author profile is available: Coach uses the author interview guide.
- [ ] User only wants an existing article graded: Grader can work independently without unnecessary profile interviews.

**Stage outcome / findings:** Pending.

### Stage 4 — Correct issues and verify changes
- [ ] Make only corrections supported by the audit findings.
- [ ] Re-fetch each changed file from GitHub.
- [ ] Confirm the committed content contains the intended corrections.
- [ ] Update this tracker with the final outcome and any remaining limitations.

**Stage outcome / findings:** Pending.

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
| 28 November 2026 | Created this tracker before beginning the final repository consistency audit. Confirmed all seven expected files are present; created and verified README. |
