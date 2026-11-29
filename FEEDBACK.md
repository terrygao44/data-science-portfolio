# Peer review record

This file satisfies the portfolio checklist item *"A classmate reviewed my
portfolio. I made and committed at least one improvement based on their feedback.
I recorded the feedback and identified the corresponding commit."*

## Review

| | |
|---|---|
| **Reviewer** | CISC7204 classmate — *name to be confirmed with the reviewer* |
| **Date** | 30 November 2026 |
| **Material reviewed** | the live site, the `data-science-project` README, and figure 01 |
| **Reply** | incorporated below; both points are now committed |

## Feedback received

Recorded verbatim in the language it was given, with an English summary.

### 1. The callout in the main figure sits in the wrong place

> 主图里最关键的那句注释放错了位置（看图时容易误解）。图 01 里 "Mainland
> China: −3.43M visitors vs 2019 — 77% of Macau's total shortfall…" 这段注释被放在
> 左上角，正好跟 Indonesia / Singapore 的标签在同一水平线上，引线又斜穿整张图指向
> Mainland China。我第一眼看过去以为这行字是在解释 Indonesia，得顺着引线找一遍才
> 反应过来。建议把注释挪到图内右上角的空白处（105–120% 上方），或者干脆移到图注
> 里，别让引线穿过其他市场。另外网站只放了 2 张图，仓库里的
> `02_shortfall_contribution.png` 没放上来——而"77% 的缺口来自中国内地"这个论断其实
> 主要靠那张图才看得明白。

**Summary.** The Mainland China callout was anchored top-left, level with the
Indonesia and Singapore labels, with a diagonal leader crossing the chart; read
at a glance it appeared to caption Indonesia. The site also showed only two of
the three figures, and the missing one is the figure that actually supports the
77% claim — on the index chart alone, Mainland China (87.7%) is hard to
distinguish from Thailand (88.9%) and Malaysia (88.2%).

### 2. "Reproducible exactly" does not survive contact with the script

> README 写 "the eleven numbers quoted in this README can be reproduced exactly by
> running the script"，但实际运行输出的是 Mainland China share of the shortfall:
> 76.6% 和 share of arrivals 2024: 70.1%，而 README 和网站正文写的是 77% 和 70%。
> 运行时没卡住，但照着核对数字的人会以为自己跑错了。

**Summary.** The script prints 76.6% and 70.1%; the prose says 77% and 70%. The
claim of exact reproduction is therefore false for anyone checking it by hand.

## Changes made in response

| Feedback | Change | Commit |
|---|---|---|
| 1a — callout placement | The note now sits on the Mainland China row itself, in the blank space immediately left of its bar, and the leader line is gone entirely. It cannot be read as labelling a neighbouring market because nothing crosses another market. | `data-science-project` [`8fb6719`](https://github.com/terrygao44/data-science-project/commit/8fb67194ab0084538484a97f188f32353fd6431c) |
| 1b — missing figure | `02_shortfall_contribution.png` is now the middle figure of the showcase, introduced by a sentence naming the 77% claim as the thing it supports. | `data-science-portfolio` [`e9bb8cb`](https://github.com/terrygao44/data-science-portfolio/commit/e9bb8cb5b3c87fe57caf70391fed7d04c6c1f139) |
| 2 — rounding | The README now states which values are rounded (76.6% → 77%, 70.1% → 70%, 101.4% → 101%, 77.2% → "23% below"), and the console output labels each rounding as it prints the exact figure. | `data-science-project` [`8fb6719`](https://github.com/terrygao44/data-science-project/commit/8fb67194ab0084538484a97f188f32353fd6431c) |

The site also serves its **own copy** of figure 1 rather than linking the project
repository, so correcting the chart in `data-science-project` would not by itself
have changed what a visitor sees. That copy was refreshed separately:
`data-science-portfolio`
[`61bd179`](https://github.com/terrygao44/data-science-portfolio/commit/61bd179).

## Where I did not take the advice, and why

The reviewer offered two options for the callout — move it to the top-right
blank area (above 105–120%), or move it out of the figure into the caption. I did
neither, and put it on the Mainland China row instead:

- **Top-right blank area** is already occupied by the "2019 baseline = 100" label
  and the 116.6% value label. Fitting a two-line callout there would have meant
  displacing one of them, trading one collision for another.
- **Moving it to the caption** would separate the number from the mark it
  explains, which is the cost the reviewer was trying to avoid in the first place.
- **On the row** keeps the note adjacent to the datum, needs no leader line at
  all, and reuses the convention the chart already uses for Japan ("largest
  relative gap").

The underlying complaint — that the note read as a caption for the wrong
market — is fully addressed by this placement; the specific coordinates
suggested were not the only way to satisfy it.

## How to verify

```bash
git clone https://github.com/terrygao44/data-science-project.git
cd data-science-project
pip install -r requirements.txt
python analysis/recovery_analysis.py
```

The console now prints `76.6%  (README quotes 77%)` and
`70.1%  (README quotes 70%)`, and regenerates the three committed figures.
