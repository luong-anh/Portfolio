# Paper Portfolio Prototype

**Question:** Which layout, furniture level, and voice make the academic-paper metaphor feel intentional without hurting scanability?

Open `paper-portfolio.html` directly, or use `?variant=A|B|C` plus `?layout=two-col|single|margin&furniture=light|medium&voice=first|third`.

## Verdict

- **Layout:** two columns on desktop, collapsing to one column on mobile (`two-col`).
- **Furniture:** medium — numbered sections, keywords, figure number, references.
- **Voice:** first person.

Exact combination: `paper-portfolio.html?variant=A&voice=first`.

Why: the two-column layout reads most clearly as a paper, and single-column is the mobile fallback rather than a separate design. Medium furniture adds enough academic signal without burying the content. First person is warmer and more direct than the paper's third person.

The losing variants (single-column, annotated margin) and the switcher stay on this branch as the primary source. The final page should be rewritten from the winning combination, not promoted directly.
