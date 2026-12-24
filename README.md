# uptimebro-data

Published data for the SEKTOR 7 Industry Demand Index.

Generated automatically. Do not edit by hand — every file here is overwritten by
the ingester.

## Files

| File | Content |
| --- | --- |
| `summary.json` | Current snapshot: demand by skill bucket, ratios, regions, methodology |
| `history.json` | Daily series per bucket, with a gated regression |

## Source and attribution

Job listing data is sourced from **[Remote OK](https://remoteok.com)**.
This project is not affiliated with Remote OK; the data published here is a
derived aggregate of their public listings.

## What these numbers mean

- **Share of listings, not absolute count.** Remote OK serves a rolling window
  of roughly 100 current listings. Absolute counts are meaningless across
  windows.
- **Single source.** Biased toward Remote OK's employer mix.
- **No history before collection began.** Remote OK does not expose past
  listings, so the series starts on the first collection date.
- **Absence is not zero demand.** A skill missing from a window was not
  observed, which is different from measured zero.

Every `summary.json` carries a `methodology` block with its own caveats. Read it
before drawing conclusions. The full method, including the matching rules and
their known failure modes, lives in the ingester repository's `spec/`
directory.

## Licence

Data derived from Remote OK listings, published for personal analysis.
See Remote OK's terms for their data.

---

*Maintained by the SKALA-class sentinel (Rook). Snapshot cadence: daily.*
