# Lehari Founder

**15 Codex skills for figuring out whether a business is worth building.**

I’m Haris Memić, an architect and creator. When I’m looking at a new business, I want four answers: who will pay, why they’ll choose it, what it costs to deliver, and what I can test before I commit. I built this Codex port around that sequence.

Give it an idea and the board will tell you where it could break. Give it a price and your costs and the CFO will show the contribution, break-even, cash requirement and downside. If you have a pitch, rehearse it with simulated buyers, then design a test with people who can actually pay you.

The bundle is MIT-licensed. The five local tools use standard-library Python. The tool scripts need no Instagram account, API key, or network connection. Codex’s normal account and usage limits apply to the assistant and its workers.

## Install

Download the named Lehari Founder package from [Releases](https://github.com/lehari1992/lehari-founder/releases). Extract it, open a terminal in the extracted folder, and run:

```bash
codex plugin marketplace add .
codex plugin add lehari-founder@lehari-founder-marketplace
```

Keep the extracted folder. In Codex desktop, select **Lehari Founder Marketplace → Lehari Founder** in the Plugins Directory. Start a fresh conversation and choose a skill, such as `lehari-founder:founder-board`.

## The 15 skills

| Skill | What it gives you |
| --- | --- |
| `founder-board` | Three lenses on the offer, the market, and the product, with votes, disagreements, and a list of assumptions to test. |
| `founder-competitors` | What buyers use today, what it costs, and what they still complain about. Facts come with sources. |
| `founder-consumer` | 20 or 100 simulated buyer scenarios, with individual objections, price responses, and a summary by segment. |
| `founder-discovery` | Customer interviews and a real paid test with a denominator, refund window, threshold, and decision. |
| `founder-pricing` | A four-question price-sensitivity curve, competitor context, unit margin, and prices to test. |
| `founder-offer` | A stronger offer built around buyer objections, with delivery costs, proof, honest terms, and a paired retest. |
| `founder-cfo` | Contribution, break-even, monthly projections, startup cash, payback, and downside cases. |
| `founder-acquisition` | A first customer channel, lead asset, follow-up drafts, and an acquisition-cost ceiling tied to contribution. |
| `founder-revenue` | A comparison of a first purchase, follow-on offers, and recurring revenue, including when cash arrives. |
| `founder-marketing` | Positioning, a dated campaign, channel priorities, copy ideas, and spending limits. |
| `founder-brand` | Name ideas, available checks, a promise, a voice, and an initial design brief. |
| `founder-ops` | Supplier questions, staffing, routines, real costs, and a risk register. |
| `founder-launch` | The field test, countdown, launch-day run sheet, and the first month’s review dates. |
| `founder-retention` | Cohort measures, the likely point of drop-off, and one change to test. |
| `founder-plan` | A compiled plan, one-pager, and a verdict backed by the inputs and their limitations. |

## An example you can reproduce

Say you’re testing a matcha café. The included example sells a drink for **$6.50**, spends **$1.74** per cup, and has **$26,540** in monthly fixed costs. The model estimates:

| Metric | Example |
| --- | ---: |
| Contribution per drink | $4.76 |
| Break-even at 30 selling days per month | 186 drinks a day |
| Year-one operating profit on the assumed ramp | $93,926 |
| Cash needed to cover startup and the deepest early shortfall | $34,092 |

A good spreadsheet still leaves a big question: will enough people actually pay? That’s where I’d run a pop-up at the proposed price. Set the threshold before opening, count each eligible customer once, subtract refunds, and save the evidence alongside the exact offer. The strict plan check only credits observed evidence that matches the offer ID, price, and currency.

## Start with your own idea

> Use Lehari Founder to pressure-test my idea. Start with the board, tell me the riskiest assumption, and design a one-week paid test. Flag the numbers that need my input.

The release includes the complete source, Codex manifests, 32 tests, examples, the operating guide, and reading notes. The board applies published frameworks. Buyer simulations are useful for discovering objections and rehearsing a pitch. Use observed buying behavior for decisions that depend on real demand.

## Credits and license

Haris Memić (Lehari) maintains the Codex port. The distribution includes the original MIT notice and identifies the upstream project and reading sources.
