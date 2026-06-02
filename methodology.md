# Methodology and sources — City Charter explainers

Two static infographics explaining (1) what the New York City Charter does and (2) how it gets amended. Built as companions to Richard Briffault, "A Clutter of Commissions: Charter Revision as a Go-to Move in New York Politics," Vital City.

- `charter-contents.html` — what the Charter covers
- `charter-revision.html` — how the Charter is revised

## Sources

1. **New York City Charter**, codified text, accessed via the BetaNYC NYC Charter index (mirror of American Legal Publishing's code library at codelibrary.amlegal.com). Version: current through Local Law 2026/086, amendments effective through May 17, 2026.
2. **New York State Municipal Home Rule Law (MHRL)**, §36 (charter revision commissions) and §23 (mandatory referendum), via nysenate.gov.
3. **Richard Briffault, "A Clutter of Commissions,"** Vital City (manuscript provided by the author/editor, June 2026) — the editorial source for the commission history and the "12 of 14" count.

## Claim-by-claim verification

Every factual claim was checked against a primary source before publication. The article-derived claims were checked against Briffault's manuscript; legal-structure claims were checked against the codified Charter and the Municipal Home Rule Law.

### Infographic 1 — what the Charter covers

| Claim | Source | Verified |
|---|---|---|
| Mayor = chief executive | Charter §3 | Yes |
| City Council powers; 51 members | Charter §28; council = 51 districts | Yes |
| Public Advocate (ombudsman role; first in line of succession) | Charter §24 (duties); succession on mayoral vacancy | Yes |
| Comptroller; Borough Presidents (5) | Charter (offices) | Yes |
| Conflicts of Interest Board | Charter ch. 68 | Yes |
| Campaign Finance Board | Charter §1052 | Yes |
| Civilian Complaint Review Board | Charter ch. 18-A, §440 | Yes |
| Community boards (59) | Charter ch. 70, §2800 | Yes |
| Landmarks Preservation Commission | Charter ch. 74 | Yes |
| Term limits — 2 consecutive 4-year terms | Charter §1138 ("two or more consecutive full terms") | Yes |
| ULURP, budgets, procurement, franchises, local law | Charter (land use / budget / procurement chapters) | Yes |
| "Relatively easy to amend... voter approval required for changes affecting elected officials' powers" | Briffault; MHRL §23 | Yes |
| Mayoral control of schools set by state Education Law §2590 | NY Education Law | Yes |
| Five district attorneys are county offices under the State Constitution | NY State Constitution | Yes |
| Board of Elections set by state Election Law | NY Election Law | Yes |

### Infographic 2 — how the Charter is revised

| Claim | Source | Verified |
|---|---|---|
| A commission can be created by the mayor, the City Council, or a voter initiative | MHRL §36; Briffault | Yes |
| Mayoral commissions are by far the most common | Briffault | Yes |
| 12 of the 14 charter revision commissions since 1998 were created by the mayor | Briffault (manuscript): "starting in 1998 there have been 14 charter revision commissions, 12 created by the mayor" | Yes |
| A mayoral commission has 9 to 15 city residents; the mayor names the chair | MHRL §36; Briffault | Yes |
| Ranked-choice voting (approved 2019) came from a Council-created commission | Briffault; 2019 NYC ballot | Yes |
| A commission reviews the entire charter; changes take effect only if voters approve | MHRL §36; Briffault | Yes |
| Proposals must be ready 60 days before Election Day | MHRL §36; Briffault | Yes |
| A commission has until the second general election after it is created to finish | MHRL §36; Briffault | Yes |
| Changes affecting elected officials' powers require voter approval; other changes can pass as ordinary local law with no public vote | Briffault; MHRL §23 | Yes |
| The mayor's "bumping" power: when a mayoral commission puts a question on the ballot, no other question can go to the voters at that election | MHRL §36; Briffault ("no other question can be submitted to the voters at that election") | Yes |

## Notes and limitations

- **The "12 of 14" count is Briffault's**, reflecting commissions created from 1998 through the writing of the article (June 2026). It is higher than counts published earlier (e.g., a July 2024 NY1 tally of ~10 commissions, 9 mayoral) because three more commissions were created in 2024–2026. The source line credits the figure to Briffault rather than presenting it as an independent tally.
- The decision-tree question — "Does the change affect the powers of an elected official?" — uses Briffault's framing. The precise statutory trigger for a mandatory referendum is narrower (MHRL §23: a change that "abolishes, transfers or curtails any power of an elective officer"). The infographic uses the plainer editorial wording.
- The "bumping" power is set by the Municipal Home Rule Law, not the City Charter itself. Infographic 2 attributes it to "state law" accordingly.
- These are explainer diagrams, not data charts. Per Vital City brand guidance, that is the basis for keeping an orange kicker and a Gascogne serif dek (treatments reserved for article-page graphics, not data-viz cards).

## Design / brand

- Typography: Halyard Text (Adobe Typekit, kit `qqk2vto`) for all headings, labels and body; GascogneTS Light (self-hosted in `fonts/`) for the deks and italic descriptors; Source Serif 4 as the serif fallback.
- Palette: Vital City tokens only (black, white, cloud, chartreuse, safety orange, magenta, indigo, cerulean, charcoal, plus 20% tints).
- Sentence case throughout; straight quotes; acronyms spelled on first reference; no serial (Oxford) comma; "New York City" written in full.
- Wordmark (text "Vital City"), not the raster logo, per brand. Sharp corners, 2px black card border.
- CSS is scoped under `.vc-cc` / `.vc-cr` (no bare `body`/`h1` selectors) so the markup can be pasted into a Ghost HTML card without leaking styles into the host article.
