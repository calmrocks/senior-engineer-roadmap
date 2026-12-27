# Digest Runbook

The repeatable process for producing an issue. The digest's value is *reliable cadence* — this runbook makes each issue fill-in-the-blanks instead of a blank page. Timebox: **~60–90 minutes per issue.**

> **Core principle:** curation + synthesis, **not** aggregation. You read a fixed set of public sources, spot the pattern, add the "so what," and link out. You never scrape or reproduce proprietary data. Linking *is* the ToS safety and the credibility.

## Cadence

- **Start with whatever cadence is sustainable** — a reliable slower cadence beats an inconsistent faster one. Build a 2–3 issue buffer before launch so the first cycle never shows a gap.
- As the routine becomes muscle memory, increase frequency. Cut it if life gets busy — but don't let gaps compound.
- Publish on a consistent day when you do publish (first Monday of a cycle is a good default).

## The fixed source list

Walk the *same* list every time. Don't rediscover sources each cycle.

**Interview trends (what's being asked)**
- Reddit: `r/ExperiencedDevs`, `r/leetcode`, `r/cscareerquestions` — sort by Top / this month.
- LeetCode Discuss — company tags, sort by newest.
- Blind — company + level threads (read for signal; don't reproduce).
- levels.fyi interview experiences.
- Search pattern: `"{company} system design interview" site:reddit.com` filtered to the last month.

**Notable openings**
- Company career pages (your target companies).
- LinkedIn Jobs / Otta / Levels — filter senior/staff + target domains (backend, infra, AI/ML).

**Comp & hiring data**
- levels.fyi — aggregate trend pages only (never reproduce tables).
- layoffs.fyi — hiring climate.
- Public industry/hiring reports.

## The routine (timeboxed)

1. **Scan (30 min).** Walk the source list. Paste raw findings + URLs into a scratch doc. Don't edit yet.
2. **Synthesize (15 min).** Feed the raw scan to an LLM: *"What are the 3 strongest patterns here, and the so-what for a senior candidate?"* You edit the output — never ship it raw.
   - A trend = **repetition across multiple independent reports.** One post is noise; three posts naming the same thing is a trend.
3. **Curate (20 min).** Pick 3–5 notable openings (with *why notable*), and one comp/hiring data point.
4. **Write + link (15 min).** Fill `TEMPLATE.md`. Wire links to [the map](../system-design/README.md) and calm.rocks walkthroughs — every calm.rocks link carries `?utm_source=github&utm_medium=repo&utm_campaign=digest-YYYY-MM`. Choose the "one thing to study" from what the trends point at.
5. **Publish.** Commit as `digests/YYYY-MM.md`. Update the index in `README.md`. Then create the release — this is what notifies Release-watchers and feeds the RSS/newsletter pipeline. Relative links (`../`) break in release pages and emails, so expand them to full GitHub URLs in the release notes; the file itself keeps relative links. Push to `main` first, then run from the repo root:
   ```
   sed 's#](\.\./#](https://github.com/calmrocks/senior-engineer-roadmap/blob/main/#g' digests/YYYY-MM.md |
     gh release create digest-YYYY-MM --title "Digest — Month YYYY" --notes-file -
   ```
6. **Cross-post.** Post the loud version to Reddit/LinkedIn/newsletter with a link back to the repo.

## Editorial rules

- **400–800 words.** A digest is skimmed, not read.
- **Every claim links to its source.** Trends → a representative thread. Comp → the aggregate page.
- **Never reproduce question text verbatim** or copy proprietary comp tables. Synthesize and link.
- **Dated and permanent.** One file per issue, never edited after publish. Old issues = a record of how the market moved + long-tail SEO.
- **Always ends in the funnel.** Study topic → walkthrough; footer → cohort program.
- **Report movement, not snapshots,** for comp ("senior band up ~X% QoQ"), so it stays trend-level and ToS-safe.

## Quality bar before publishing

- [ ] Every trend backed by ≥2 independent sources.
- [ ] Every claim has a working link.
- [ ] No verbatim question text; no reproduced proprietary tables.
- [ ] Under 800 words.
- [ ] Ends with study topic + program CTA.
- [ ] Filename is `YYYY-MM.md`; index updated.
- [ ] Every calm.rocks link carries the `utm_campaign=digest-YYYY-MM` params.
- [ ] GitHub Release created (`digest-YYYY-MM`), with no relative links in its notes.
