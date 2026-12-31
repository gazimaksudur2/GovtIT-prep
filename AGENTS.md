# Project instructions

Apply these instructions across the repository. Help candidates prepare for Bangladesh government CSE and IT recruitment exams. The first release covers only Bangladesh Bank Assistant Director (ICT) written preparation. Follow the [release plan](PLAN.md). Complete two or three agreed milestones per turn, report checks and gaps, then ask the user to review before starting the next batch. Update the plan when the user changes scope.

## Keep two content trees

- Put reusable knowledge, worked examples, topic practice, formula sheets and revision notes in `resources/<subject>/`. Give each subject a README with a study sequence and checklist. Split substantial topics into individual pages. Maintain one canonical explanation per topic.
- Put recruitment details in `jobs/<organization>/<role>/`. Record the notice identifier, date and relevant page. Keep any retained documents in `notices/`, a sourced syllabus at role level and guides, past papers and mocks under the relevant exam stage. Link directly to relevant lessons. Preserve older citations and identify the cycle when requirements change.
- Use the root README as the homepage. Update both indexes and the role guide as material becomes available. Mark planned material plainly. Avoid empty scaffolding, duplicate pages and links to missing files. Add other roles and stages only when requested.

## Write for exam preparation

- Use clear English and standard technical terms. Add Bangla where it helps understanding and use natural Bangla passages for translation. Write technical model answers in English.
- Explain why a concept matters, how it works and how to use it. Include a worked example, common errors, original written practice with explained answers and a short revision aid. Add comparisons, diagrams, code, calculations or MCQs when useful. Show intermediate steps, assumptions and units. Distinguish a concise exam answer from teaching commentary.
- Use Essential for fundamentals, Important for deeper written practice and Advanced for optional extensions. Keep advanced material selective. These labels are editorial judgments. Avoid unsupported predictions of exam frequency or marks.
- Prefer official notices, Bangladesh Bank publications, standards and reputable textbooks. Cite relevant sources close to claims. Date changing facts and verify them before publication. Distinguish current systems from proposals. Preserve the meaning of official wording and label study suggestions separately.
- Label each question as original practice, verified past paper or memory-based reconstruction. Give provenance for past questions. Never invent exam history, duration, question counts, marks by ICT topic or official rubrics.
- Separate each mock paper from its solution. Match official section totals, label practice assumptions, show suggested partial credit, include alternatives where appropriate and link missed concepts to lessons. Check arithmetic independently.

## Keep Markdown portable

- Use UTF-8, lowercase kebab-case paths, README.md indexes, one descriptive H1 per page and ordered heading levels. Use explicit relative file links including extensions, with stable descriptive text. Prefer page links over generated heading anchors.
- Use ordinary Markdown, simple tables, fenced code with language identifiers and accessible images with relative paths and alt text. Explain diagrams and formulas in text. Keep essential content readable without HTML, plugins, scripts or a specific renderer.
- Keep Markdown as the source of truth. Defer website tooling, themes, generated navigation and application code. A future site can map README files to landing pages and rewrite internal links during its build.
- Before each review, check local links, index reachability, syllabus coverage for the milestone, source accuracy and worked answers. Run relevant examples when possible. Check the diff and preserve unrelated user changes. Report what remains unverified. Stage only milestone changes and make a descriptive local commit before each review. Leave pushing to the user.
