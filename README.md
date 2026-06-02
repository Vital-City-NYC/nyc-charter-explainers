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

## Collapse / expand

Each page opens as a **compact card** (kicker + headline + a one-line "inside" teaser + an Expand button) so it doesn't overtake an article. Clicking the button reveals the full breakdown in place; a Collapse button closes it again. In embed mode the page posts its height to the parent on every expand/collapse so the iframe resizes to fit (no inner scrollbar, no trailing whitespace).

## Embedding in a Ghost article (recommended: iframe)

Because the cards are now interactive (height changes on expand), embed them with an iframe pointed at the live Pages URL with `?embed=1`. That strips the page's own border (the wrapper div supplies the single border) and turns on height-posting. Paste this into a Ghost HTML card:

```html
<!-- What the City Charter does -->
<div style="margin:1.5em 0;">
  <div style="position:relative;width:100%;border:2px solid #050507;overflow:hidden;">
    <iframe class="vc-embed-contents"
      src="https://vitalcity-nyc.github.io/nyc-charter-explainers/charter-contents.html?embed=1"
      title="What the City Charter does" loading="lazy" scrolling="no"
      style="display:block;width:100%;height:420px;border:0;background:#fff;"></iframe>
  </div>
  <script>
  (function(){window.addEventListener('message',function(e){var d=e&&e.data;if(!d||d.type!=='vc-embed-height'||d.id!=='charter-contents')return;var f=document.querySelector('.vc-embed-contents');if(f&&typeof d.height==='number')f.style.height=d.height+'px';});})();
  </script>
</div>

<!-- How the Charter gets amended -->
<div style="margin:1.5em 0;">
  <div style="position:relative;width:100%;border:2px solid #050507;overflow:hidden;">
    <iframe class="vc-embed-revision"
      src="https://vitalcity-nyc.github.io/nyc-charter-explainers/charter-revision.html?embed=1"
      title="How the Charter gets amended" loading="lazy" scrolling="no"
      style="display:block;width:100%;height:420px;border:0;background:#fff;"></iframe>
  </div>
  <script>
  (function(){window.addEventListener('message',function(e){var d=e&&e.data;if(!d||d.type!=='vc-embed-height'||d.id!=='charter-revision')return;var f=document.querySelector('.vc-embed-revision');if(f&&typeof d.height==='number')f.style.height=d.height+'px';});})();
  </script>
</div>
```

The `height:420px` is just a fallback before the first height message arrives. The single black border lives on the wrapper div; `?embed=1` removes the page's own border so they don't double up.

Note on fonts: the Gascogne dek is loaded from an absolute Pages URL, so it renders correctly inside the iframe (and falls back to Source Serif 4 only if that URL is ever unreachable).

## Files

```
charter-contents.html      Infographic 1
charter-revision.html      Infographic 2
fonts/GascogneTS-Light.ttf Secondary serif (self-hosted)
methodology.md             Sources + claim-by-claim verification
```
