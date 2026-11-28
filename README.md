# Substack Article Facilitator

A coordinated editorial workflow for planning, writing, grading and preparing long-form articles for Substack, LinkedIn newsletters and blogs.

The facilitator is organised into three cooperating components:

- **Article Coach** plans the work, establishes the author's profile, gathers source material and controls the end-to-end process.
- **Article Writer** develops the angle, headlines, opening, outline and article, then revises it using the Grader's feedback.
- **Article Grader** independently scores a draft across eight dimensions and identifies the three highest-impact improvements.

The default publishing sequence is a Substack article first, followed by a LinkedIn newsletter adaptation. The facilitator prepares content for the user to publish; it does not publish or schedule posts.

## Repository structure

```text
.
├── plugin.json
├── README.md
├── author-profile.md
├── brand-profile.md
└── skills/
    ├── article-coach/
    │   └── SKILL.md
    ├── article-writer/
    │   └── SKILL.md
    └── article-grader/
        └── SKILL.md
```

## How the workflow operates

1. **Establish the author profile.** The Coach checks for an already completed profile. If none is available, it uses `author-profile.md` as an interview guide and prepares a profile for the author to review and approve.
2. **Decide whether a brand profile is needed.** The final author-profile question asks whether the author will write about a company, brand or organisation.
   - If the answer is **no**, the brand interview is skipped.
   - If the answer is **yes**, the Coach uses `brand-profile.md` to prepare a separate profile for the relevant organisation.
   - Each organisation has its own profile. Profiles are never merged.
3. **Gather the real material.** The Coach collects the author's experiences, examples, evidence, results, tools, dates and lessons. Missing facts are marked `[TO CONFIRM]`, not invented.
4. **Develop and draft the article.** The Writer creates the article promise, headline options, opening, outline, body, ending and call to action.
5. **Grade and revise.** The Grader scores the article against eight weighted dimensions, runs the voice and format audit, and ranks the three most important fixes. The Writer applies improvements for up to three revision rounds, targeting a score of at least 8/10.
6. **Prepare platform versions.** The finished package includes the Substack article and a LinkedIn newsletter adaptation, with supporting publishing details and image suggestions.

## Author and brand profiles

The two root-level Markdown files are **reusable interview guides and blank templates**. They are not completed profiles for any particular person or organisation.

- `author-profile.md` records the individual author's background, expertise, intended readers, writing voice, language preferences and exclusions.
- `brand-profile.md` records confirmed information about a particular company, brand or organisation, including its identity, offerings, audience, positioning, approved messages, evidence and exclusions.

Keep these records separate. The author profile governs personal identity and voice. A relevant approved brand profile governs organisational facts and claims. Do not attribute company achievements to the author personally unless that connection has been confirmed.

Completed profiles must be supplied in the conversation or made available in the project/workspace where the facilitator can actually access them. Do not assume that a blank template is a completed profile or that a file from another conversation is automatically available.

## Using the components

- Use **Article Coach** when starting from an idea, developing an article from source material, or running the complete process.
- Use **Article Writer** when asking for a long-form article or newsletter draft.
- Use **Article Grader** when asking for an independent assessment of an existing draft.

The Coach is the controller for profile interviews and the end-to-end workflow. The Writer and Grader should use the relevant approved profiles when available, without launching duplicate interviews.

## Quality and accuracy principles

- Use the author's real stories, words, experience and evidence.
- Never invent credentials, quotations, statistics, customer results, testimonials or company claims.
- Clearly mark information that needs confirmation.
- Preserve the author's established voice and UK or US spelling preference.
- Keep grading notes outside the publishable article.
- Do not claim that content has been saved, published or scheduled unless that action has actually been completed.

## Main files

- [Article Coach](skills/article-coach/SKILL.md)
- [Article Writer](skills/article-writer/SKILL.md)
- [Article Grader](skills/article-grader/SKILL.md)
- [Author Profile Guide](author-profile.md)
- [Brand Profile Guide](brand-profile.md)
- [Plugin Manifest](plugin.json)
