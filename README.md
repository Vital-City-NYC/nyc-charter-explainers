# NYC City Charter explainers

Two static infographics, companions to Richard Briffault's "A Clutter of Commissions" (Vital City):

- **`charter-contents.html`** — "What the City Charter does": the offices, watchdogs, agencies and rules the Charter creates.
- **`charter-revision.html`** — "How the Charter gets amended": the decision tree, the three ways to create a charter revision commission, and the mayor's bumping power.

Built to the Vital City design system (Halyard + Gascogne, brand palette, sharp corners, 2px black border). All factual claims verified against the codified NYC Charter, the NY Municipal Home Rule Law, and Briffault's manuscript — see `methodology.md`.

## Preview locally

```
python3 -m http.server 8902 --directory /Users/joshgreenman/Experiments/nyc-charter-explainers
# then open http://localhost:8902/charter-contents.html and /charter-revision.html
```

## Embedding in a Ghost article

These are static, so the simplest path is to paste the whole file into a Ghost HTML card — the CSS is scoped under `.vc-cc` / `.vc-cr`, so it won't leak into the surrounding article.

Note on fonts: the Gascogne dek is self-hosted via a relative path (`fonts/GascogneTS-Light.ttf`). That resolves on a standalone host (e.g. GitHub Pages) but not inside a pasted Ghost card, where the dek falls back to Source Serif 4 (the brand-approved serif fallback). To get true Gascogne inside Ghost, deploy to a Pages URL first and change the `@font-face src` to that absolute URL.

## Files

```
charter-contents.html      Infographic 1
charter-revision.html      Infographic 2
fonts/GascogneTS-Light.ttf Secondary serif (self-hosted)
methodology.md             Sources + claim-by-claim verification
```
