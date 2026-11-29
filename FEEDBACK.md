# Peer review record

Satisfies the portfolio checklist item *"A classmate reviewed my portfolio. I made
and committed at least one improvement based on their feedback. I recorded the
feedback and identified the corresponding commit."*

| | |
|---|---|
| **Reviewer** | wenziming (CISC7204 classmate) |
| **Date** | 30 November 2026 |
| **Material reviewed** | the live site, the `data-science-project` README, and figure 01 |

## Feedback (verbatim)

> **Peer review**
>
> Figure 1 is easy to misread. The Mainland China annotation sits on the same line
> as the Indonesia and Singapore labels, and its leader line cuts across the
> chart, so it initially looks like it describes Indonesia. The site also omits
> `02_shortfall_contribution.png`, which is the figure that actually supports the
> 77% shortfall claim.
>
> README numbers don't quite match the script. The README says the quoted figures
> can be reproduced exactly, but the script prints 76.6% (share of shortfall) and
> 70.1% (share of arrivals), while the text says 77% and 70%. The script ran fine
> in a clean environment — it just needs a note about rounding.
>
> Overall the write-up is strong, especially the limitations section.

## Changes made in response

| Feedback | Change | Commit |
|---|---|---|
| The callout reads as a caption for Indonesia | The note now sits on the Mainland China row, immediately left of its bar, and the leader line is gone, so nothing crosses another market. | `data-science-project` [`8fb6719`](https://github.com/terrygao44/data-science-project/commit/8fb67194ab0084538484a97f188f32353fd6431c) |
| The site omits the figure that supports the 77% claim | `02_shortfall_contribution.png` is now the middle figure of the showcase, introduced by a sentence naming the 77% claim as what it supports. | `data-science-portfolio` [`e9bb8cb`](https://github.com/terrygao44/data-science-portfolio/commit/e9bb8cb5b3c87fe57caf70391fed7d04c6c1f139) |
| Quoted figures vs. script output | The README now lists which values are rounded (76.6% → 77%, 70.1% → 70%, 101.4% → 101%, 77.2% → "23% below"), and the console labels each rounding as it prints the exact figure. | `data-science-project` [`8fb6719`](https://github.com/terrygao44/data-science-project/commit/8fb67194ab0084538484a97f188f32353fd6431c) |

The site also serves its **own copy** of figure 1 rather than linking the project
repository, so correcting the chart in `data-science-project` did not by itself
change what a visitor sees. That copy was refreshed separately:
`data-science-portfolio`
[`61bd179`](https://github.com/terrygao44/data-science-portfolio/commit/61bd179).

## Why the callout went on the row

I considered moving the note to the empty top-right area or out of the figure into
the caption, and did neither:

- the top-right blank area holds the "2019 baseline = 100" and 116.6% labels, so a
  two-line note there would have displaced one of them — one collision traded for
  another;
- a caption separates the number from the mark it explains, which is the cost the
  review was pointing at in the first place.

On the row, the note stays next to its datum, needs no leader line at all, and
reuses the convention the chart already uses for Japan ("largest relative gap").
The underlying complaint — that the note read as a caption for the wrong market —
is addressed by the placement rather than by the coordinates.

## How to verify

```bash
git clone https://github.com/terrygao44/data-science-project.git
cd data-science-project
pip install -r requirements.txt
python analysis/recovery_analysis.py
```

The console prints `76.6%  (README quotes 77%)` and
`70.1%  (README quotes 70%)`, and regenerates the three committed figures.
