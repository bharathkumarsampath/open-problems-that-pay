# open-problems-that-pay

A catalogue of open problems that carry a cash prize, kept as a dataset rather than a blog post.

**29 entries across 5 categories, all verified on 2026-12-17.** Every row carries the URL of the awarding body's own page and the date that page was last read.

| Category | Entries |
|---|---|
| Mathematics | 7 |
| Research prizes | 12 |
| Security and model-safety bounties | 5 |
| Data-science and forecasting competitions | 4 |
| Paid open-source bounties | 1 |

## The data

[`data/problems.csv`](data/problems.csv) is the dataset. One row per problem:

| Column | What it holds |
|---|---|
| `id` | stable identifier, never reused |
| `category` | mathematics, research-prize, security-bounty, data-science, open-source |
| `problem` | the problem or competition, as the awarding body names it |
| `prize_amount` | the headline figure as a number, for sorting |
| `currency` | USD or EUR, as the page states it. No conversion is applied anywhere |
| `prize_note` | the figure as the page states it, including bands, averages and totals |
| `eligibility` | who may enter: publication rules, team limits, country restrictions |
| `deadline` | a date, or `standing` for a perpetual prize |
| `submission` | what a submission actually is, in one sentence |
| `source_url` | the awarding body's own page |
| `last_verified` | the date that page was read |
| `status` | open, closing, closed, paid out |
| `notes` | what the number means, and anything a reader would otherwise misread |
| `payer` | who puts up the money, which is not always who lists it |
| `related_id` | the Prize Problem Ledger number where the problem is already catalogued there |

## Rules this catalogue holds itself to

1. **A source per row, from the awarding body.** A roundup, an aggregator or a news article is not a source. If the awarding body's own page does not state it, it is not in the file.
2. **No amounts from memory.** A band stays a band: the Microsoft and OpenAI bounties are ranges, so `prize_amount_usd` carries the top of the range and `prize_note` says so. A figure that a page states as a fund is recorded as a fund.
3. **Closed problems stay in.** A list that only shows open problems rots silently. The Poincaré Conjecture is in, marked closed, because the Millennium fund has paid out once and that is part of the record.
4. **Status is checked on a cadence.** Monthly, on the first working day, every `source_url` is re-read and every row's `status` and `last_verified` are updated in a commit. The commit history is the record of what closed and when.

## What is deliberately not in here

- **Apple Security Bounty.** The programme page is public but renders its amounts in a way that could not be read, so no figure could be verified. It goes in when a page states one.
- **Google's AI Vulnerability Reward Program.** The rules page is a JavaScript application that returned no text. Its published categories are per-report and no figure was readable.
- **HackerOne's Internet Bug Bounty, Cantina, Superteam Earn, CrunchDAO.** Either the page returned nothing readable or the only figures available came from an aggregator rather than the programme. A ceiling quoted by a third party is not a source.
- **Kaggle competitions.** The index is a JavaScript application; individual competitions would need one fetch each.
- **Crypto bounty ceilings from aggregator counts.** Where a figure exists only in an aggregator's summary, it stays out, however large it is.

Two categories remain thin: paid open-source bounties has a single entry, Opire, and security is five entries deep. The next pass adds those one programme page at a time, with the same rule: the awarding body's page or nothing.

## One source class worth naming

[India Grants](https://indiagrants.org/) is a curated directory of Indian and international funding open to researchers in India. Its rows are in this file only where the money is an award or prize an individual or a small team can take: the Infosys Prize, the three Breakthrough Prizes, the ICTP-IMU Ramanujan Prize, the IUPAC-Soong Prize, the Future For Nature Award and the Tamil Nadu Scientists Award. Its 460 individual and 74 team listings are otherwise grants, fellowships and travel support, which fund work rather than reward a solved problem, and those are deliberately not here.

It also happens to be the most pullable source in this file: `https://indiagrants.org/data.zip` is a zip of `institutions.csv` and `grants.csv` under CC BY-SA 4.0, with a deadline, an eligibility line, an amount and a currency on every row, and a JSON API at `/api/grants/`. Its `last_verified_at` field is the same idea as this file's `last_verified`.

## The prize and the payer are different things

`prize_amount` is what is on offer; `payer` is who funds it. They are separate columns because a platform that hosts a list is usually not the party paying: HackerOne and Bugcrowd administer programmes that Anthropic and OpenAI fund, Immunefi administers vault-funded bounties that the protocol funds, XPRIZE administers prizes that a named foundation funds, and DrivenData administers competitions that a host lab funds. Where the split matters, the `notes` column says which part the platform does. Where the payer genuinely could not be established from the page, the row says so rather than leaving the column blank.

The same rule governs the cross-references: where a PPL number carries the mathematics, our row carries the prize terms and the payer, and the PPL record carries the problem and its references. Neither file has to restate the other.

## Related projects, and what each one does better

This catalogue is deliberately not a maths library. Three projects already do parts of this better than we ever will, and they should be cited rather than copied.

- **[Prize Problem Ledger](https://github.com/rishigajjala/math-prize-problems)** (177 unresolved mathematical problems, permanent PPL numbers, primary sources). It is deeper on mathematics than this file will ever be, and its identifiers are the ones to cite. Where one of our rows is a Millennium problem, the `related_id` column carries its PPL number and the row defers the mathematics there: P versus NP is PPL 091, the Riemann Hypothesis PPL 056, Yang-Mills PPL 069, Navier-Stokes PPL 011, Birch and Swinnerton-Dyer PPL 100, the Hodge Conjecture PPL 110. The Poincaré Conjecture has no PPL number because it is resolved, and PPL lists unresolved targets.
- **[mission.land](https://github.com/timqian/mission.land)** packages open mathematical problems for AI agents: each mission has a machine-readable statement, a witness format and a deterministic verifier, so an agent submits a pull request and CI checks it with no human referee. That is the most interesting idea in this space and it is not ours to copy; see the note on mechanical verification below.
- **[formal-math-bounties](https://github.com/munimtechnologies/formal-math-bounties)** is a field guide to Lean bounties: which problems carry a reward, and what a formalised submission looks like. It covers the formalisation angle better than a catalogue can.
- **The Justin Sun Prize awards repo** carries 1,072 problems, mostly mathematical, and is broader in that field than this file.

What this file adds, and what nothing above does: security and model-safety bounties, data-science competitions, research prizes and paid open-source bounties in one table with one schema, and a status that is re-read and committed rather than written once.

## Which entries a machine could verify

The mission.land idea is worth stating plainly because it separates two kinds of entry in this file.

**Mechanically verifiable today: none of the 23.** Every entry here is judged by a human panel, a platform leaderboard or a bounty triager. A data-science competition is scored by the platform's own harness, which is machine-checked but is not a verifier anyone else can run. A security bounty is triaged by the programme. A mathematical proof is refereed by people.

**Verifiable in principle, with work:** the mathematical entries, if the statement were formalised in a proof assistant. That is what the Lean bounty field guide is about, and it is why PPL numbers matter: a formal statement needs a stable identifier to attach to. mission.land's solve-type missions already do this for a smaller set.

**Never mechanically verifiable:** whether a company's data is worth licensing, which is what most of this catalogue's non-mathematical entries really ask.

So the practical rule for an agent working unattended: only a mission with a public deterministic verifier can be attempted without a human in the loop, and none of the entries in this file qualifies yet. That is a gap in the field, not a gap in this file, but it is the gap worth watching.

## Contributing

One row, one source, one date. A pull request that adds an entry without a URL on the awarding body's own domain will be closed, and that is the whole review standard.
