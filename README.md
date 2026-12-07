# Real Estate Asset Management: A Primer

Pat McAllister and Howard Cooke, Department of Real Estate and Planning, University of Reading.

A living textbook built with [Quarto](https://quarto.org). The website and a
downloadable PDF are rebuilt automatically whenever a change is pushed.

**Read it online:** <https://240764.github.io/REAssetManagementPrimer/>

## How the book is organised

| File | Chapter |
|---|---|
| `index.qmd` | Introduction |
| `chapters/01-iream-in-context.qmd` | 1. Investment Real Estate Asset Management in Context |
| `chapters/02-outsourcing.qmd` | 2. Outsourcing in Investment Real Estate Asset Management |
| `chapters/03-active-management.qmd` | 3. Active Investment Real Estate Asset Management |
| `chapters/04-environmental-performance.qmd` | 4. Investment Real Estate Asset Management and Environmental Performance |
| `chapters/05-transaction-execution.qmd` | 5. Transaction Execution in Investment Real Estate Asset Management |
| `chapters/06-cream-in-context.qmd` | 6. Corporate Real Estate Asset Management in Context |
| `chapters/07-business-strategy-and-change.qmd` | 7. Corporate Real Estate Asset Management: Business Strategy and Change |
| `chapters/08-decision-making.qmd` | 8. Decision-Making in Corporate Real Estate Asset Management |
| `chapters/09-performance-measurement.qmd` | 9. Performance Measurement in Corporate Real Estate Asset Management |
| `chapters/10-changing-workplace.qmd` | 10. The Changing Workplace and Corporate Real Estate Asset Management |
| `chapters/11-alignment-1.qmd` | 11. Achieving Alignment Through Corporate Real Estate Asset Management 1 |
| `chapters/12-alignment-2-critique.qmd` | 12. Achieving Alignment Through Corporate Real Estate Asset Management 2: A Critique |
| `chapters/13-building-owner.qmd` | 13. Corporate Real Estate Asset Management and the Building Owner |
| `chapters/14-conclusion.qmd` | Conclusion |

- Chapters 1–5 (investment) and 6–13 (corporate) are grouped as two parts in `_quarto.yml`.
- `_quarto.yml` holds the book settings (title, chapter order, website and PDF options).
- `images/` holds the chapter covers and figures.
- `.github/workflows/publish.yml` rebuilds and publishes the book.

## Making changes

**In the browser:** open a chapter file on GitHub, click the pencil icon, edit
and commit. The site updates a few minutes later (progress is shown on the
**Actions** tab). Each page of the website also has an "Edit this page" link.

**On your own computer:** install Quarto, then run `quarto preview` in this
folder to see the book update live as you edit.

Chapter text is written in Markdown: `**bold**`, `*italic*`, `## Heading`,
`- bullet`, and footnotes as `[^1]`. Chapters are numbered automatically;
section numbers inside each chapter are typed into the headings.
