# open-problems-that-pay

A catalogue of open problems that carry a cash prize, kept as a dataset rather than a blog post.

**17 entries across 4 categories, all verified on 2026-12-17.** Every row carries the URL of the awarding body's own page and the date that page was last read.

| Category | Entries |
|---|---|
| Mathematics | 7 |
| Research prizes | 6 |
| Security and model-safety bounties | 2 |
| Data-science and forecasting competitions | 2 |

## The data

[`data/problems.csv`](data/problems.csv) is the dataset. One row per problem:

| Column | What it holds |
|---|---|
| `id` | stable identifier, never reused |
| `category` | mathematics, research-prize, security-bounty, data-science, open-source |
| `problem` | the problem or competition, as the awarding body names it |
| `prize_amount_usd` | the top of the published figure, as a number, for sorting |
| `prize_note` | the figure as the page states it, including bands and totals |
| `eligibility` | who may enter: publication rules, team limits, country restrictions |
| `deadline` | a date, or `standing` for a perpetual prize |
| `submission` | what a submission actually is, in one sentence |
| `source_url` | the awarding body's own page |
| `last_verified` | the date that page was read |
| `status` | open, closing, closed, paid out |
| `notes` | what the number means, and anything a reader would otherwise misread |

## Rules this catalogue holds itself to

1. **A source per row, from the awarding body.** A roundup, an aggregator or a news article is not a source. If the awarding body's own page does not state it, it is not in the file.
2. **No amounts from memory.** A band stays a band: the Microsoft and OpenAI bounties are ranges, so `prize_amount_usd` carries the top of the range and `prize_note` says so. A figure that a page states as a fund is recorded as a fund.
3. **Closed problems stay in.** A list that only shows open problems rots silently. The Poincaré Conjecture is in, marked closed, because the Millennium fund has paid out once and that is part of the record.
4. **Status is checked on a cadence.** Monthly, on the first working day, every `source_url` is re-read and every row's `status` and `last_verified` are updated in a commit. The commit history is the record of what closed and when.

## What is deliberately not in here

- **Apple Security Bounty.** The programme page is public but renders its amounts in a way that could not be read, so no figure could be verified. It goes in when a page states one.
- **Google's VRP, Anthropic's disclosure programme, HackerOne's Internet Bug Bounty.** The pages fetched are JavaScript applications that returned no text. No amount, no row.
- **Kaggle competitions.** The competition index is a JavaScript application as well; individual competitions would need one fetch each.
- **Paid open-source bounty boards.** The two checked either publish no prize figure on their own site or are defunct.

Four categories are seeded and two are thin: security has two entries, and paid open-source bounties have none. The next pass adds those, with the same rule: the awarding body's page or nothing.

## Contributing

One row, one source, one date. A pull request that adds an entry without a URL on the awarding body's own domain will be closed, and that is the whole review standard.
