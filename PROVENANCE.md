# Provenance: New Jersey 222nd Legislature (2026-2027)

The live data repo for one session, still being updated. This file records where the data came from, so that a
reader can trace any bill, action or date back to the scrape that produced it.

    country:us/state:nj/sessions/222/

| | |
|---|---|
| Bills (2026-12-30) | 11,880: A 5,892 · S 5,095 · AJR 194 · SJR 158 · AR 155 · ACR 154 · SCR 124 · SR 108 |
| Bills with roll-call votes | 1,260 |
| Bill scraper | OpenStates' New Jersey scraper. **From 2027-01-02:** OpenStates' own image, `openstates/scrapers:latest` (`sha256:79a42f72687a…` on 2027-01-01), built from OpenStates' [`2d424d154`](https://github.com/openstates/openstates-scrapers/commit/2d424d15463f3a7a94aa36799c64128069ad6be3). That commit is govbot's citations fix, merged by OpenStates on 2027-01-01 ([openstates-scrapers#6226](https://github.com/openstates/openstates-scrapers/pull/6226)); its `scrapers/nj/bills.py` is the same file as ours. **2026-12-31 to 2027-01-01:** govbot's image of that fix, `ghcr.io/govbot-openstates-scrapers/openstates-scrapers@sha256:5539e4ab4e79…` (tag `nj-codification-45ae27a50`): OpenStates' image of [`eb7fcdccb`](https://github.com/openstates/openstates-scrapers/commit/eb7fcdccb) with `scrapers/nj/bills.py` from [`45ae27a50`](https://github.com/tamara-builds/openstates-scrapers/commit/45ae27a505a64bd79915af5b95b06ee75fc5692e) |
| Raw scrapes | [`govbot-openstates-scrapers/nj-222-scraper`](https://github.com/govbot-openstates-scrapers/nj-222-scraper) |

## Where the data came from, in order

1. **Before 2026-12-12:** OpenStates' scraper (`openstates/scrapers:latest`), formatted daily into the repo now kept
   as [`govbot-history/nj-legislation-pre-fresh-2026-12-12`](https://github.com/govbot-history/nj-legislation-pre-fresh-2026-12-12).
2. **Fresh repo, 2026-12-12** ([`47b5c610`](https://github.com/govbot-data/nj-222/commit/47b5c610)): this repo was
   recreated from that one at `b5a5556e` with its data unchanged; the originals (PDFs and their text) moved to
   `refs/govbot/files`. The full history, originals included, stays in the old repo.
3. **2026-12-12 to 2026-12-30:** OpenStates' scraper, daily, on GitHub's runner.
4. **From 2026-12-31:** the same scraper with the citations fix (table above), still on GitHub's runner. The first
   fixed scrape was started by hand on 2026-12-31, right after the go-live.
   Tested first on 2026-12-31 against the live data: same 11,872 bills scraped; the only change is `citations` on
   98 bills (174 New Jersey Statutes citations) and a bookkeeping field (`extras`) on 116.
5. **From 2027-01-02:** OpenStates' own scraper again, which now includes the same fix (table above), on
   GitHub's runner. The first scrape on it, on 2027-01-02, was compared with the last one on the fix: the same
   11,872 bills and 2,378 votes, with the same contents (the 174 citations on 98 bills included; only the order
   of voters differs in 69 votes). Formatting it changed no data file (only format's own marker).

## Things to know (2026-12-31)

- **`first_seen` is the day a bill or action reached this repo**, not the day it was filed or happened. The
  action's own date is in `action.occurred_at`.
- **Statutes:** since 2026-12-31, enacted laws list the New Jersey Statutes sections they're codified at in
  `citations` (type `final`), and `substance.jsonl` gives them as the bill's `state_statutes` (98 bills on the
  first run). Bills that aren't enacted, and enacted laws that aren't codified (appropriations acts, joint
  resolutions, temporary laws), have none.
- **Known gaps in the statutes:**
  - **Partial lists:** where the Legislature's Codification column ends in "et al", only the sections it names are
    in `citations`; the column's full text is kept in `extras.codification`.
  - **The newest laws:** a law gets its sections when the Legislature's database adds its codification, which can
    be some time after it's enacted. Until then it has none here; the next daily scrape after that picks them up.
- **Every bill has a `substance.jsonl`** (11,880 on 2026-12-30). Two bills' documents couldn't be downloaded
  (A3461, SCR55; listed in `.extraction_unavailable.json`).
- **8 bill folders are no longer in the scrape** (11,880 here, 11,872 scraped on 2026-12-31). They stay as they were;
  nothing here deletes them: A4006, A5367, A5490, S4552, S4699, S4705, S4786, S4963. Why they dropped out
  hasn't been checked.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
