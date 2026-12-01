# GTM Draft

A one-minute browser game about building a go-to-market machine on a budget.

**Play it:** https://noahcoker2-ctrl.github.io/gtm-draft/

## How it works

You're the new Head of Go-to-Market. The board wants $200k in new pipeline this quarter, and 30% more every quarter after. Miss once and you're out.

- **Seven picks.** Target, Data, Enrichment, Signal, Channel, Scoring, Routing. Each round shows three options and you choose one.
- **1,000 credits.** Every option has a catch, and the best of everything costs about 1,700.
- **Risky cards.** Some cheap options can backfire at quarter end, with the odds shown up front.
- **Between quarters** something breaks, you get 400 new credits, and you can rebuild up to two more parts. Unspent credits carry over.

Your score is how many quarters you survive.

## What's modelled

- Three ratings per card: Reach, Precision, Speed.
- A funnel from accounts targeted to deals opened. Each channel has a limit on how many accounts it can work in a quarter.
- Deals opened are drawn from a Poisson distribution, so a list of 50 enterprise accounts is boom or bust and a list of 2,000 small businesses is steady.
- Combination rules that reward or punish picks that do or don't fit together. A timing signal is wasted without fast follow-up. Old data plus a mass blast gets the domain flagged. AI scoring with nothing to score on is expensive guessing.

Balance was checked by scoring all 78,125 possible machines against the rising targets. A perfect machine has about a 73% chance of clearing quarter 7 and 28% of clearing quarter 8.

## Notes

- One HTML file, no build step, no tracking, no data collected.
- All tool and data source names are invented. The game makes no claims about real products.
- Built with Claude Code.

Built by [Noah Coker](https://www.linkedin.com/in/noah-coker-399805121).
