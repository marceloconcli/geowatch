# Screenshots: US wildfire perimeters

All images are uncropped, unannotated screenshots of the standalone preview (`npm start`) taken with headless Chromium on 2026-12-24 (UTC). Data are live from NIFC and the other feeds at the time shown and will differ later. "Before" is upstream `main` at `84104ca`; every other image is the branch at `66b3ff6`, since amended to `0dc481b` (an identifier check and the migration number) with no visible change, which changes the map and its details only. Desktop is 1440×900; phone is 390×844 at device scale 2.

- `before-desktop-en.png` — Upstream `main`, Aspen Acres, CO selected from Records, English. Origin marker only. Captured 03:00:44 UTC.
- `after-desktop-en.png` — The branch, same incident and same map position. The mapped perimeter is drawn and the panel adds the perimeter date and caveat lines. Captured 03:01:34 UTC.
- `before-phone-en.png` — Upstream `main` on a phone viewport, Aspen Acres selected, English. Captured 03:01:01 UTC.
- `after-phone-en.png` — The branch, same phone view with the perimeter drawn. Captured 03:03:07 UTC.
- `detail-desktop-en.png` — Detail panel in English: "Perimeter mapped · Aug 2, 05:30 UTC" and "This perimeter is older than the latest incident update. Outline generalized to about 100 m, so a smaller fire is drawn at about that size. A mapped perimeter can lag the real fire edge." Captured 03:01:34 UTC.
- `detail-desktop-pt.png` — The same detail in Brazilian Portuguese: "Mapeamento do perímetro · 2 de ago., 05:30 UTC". Captured 03:02:20 UTC.
- `detail-phone-en.png` — Detail sheet expanded on the phone viewport, English, scrolled to the perimeter lines. Captured 03:03:09 UTC.
- `detail-phone-pt.png` — The same sheet in Brazilian Portuguese. Captured 03:03:27 UTC.
- `old-perimeter-desktop-en.png` — The safety behaviour for an old perimeter: Route 2, SD, zoomed in three steps. The incident was last updated on Dec 23 at 19:45 UTC but its perimeter was mapped on Aug 26; the outline is drawn with that date and the line saying it is older than the incident update. Captured 03:01:53 UTC.
- `old-perimeter-desktop-pt.png` — The same view in Brazilian Portuguese. Captured 03:02:39 UTC.
- `too-small-desktop-en.png` — An incident whose perimeter is withheld: Pickerel Lake, WI, 0.13 acres. Nothing is drawn and the panel says "NIFC has a perimeter for this incident. It is too small to draw at this resolution of about 100 m." Captured 03:02:02 UTC.
- `too-small-desktop-pt.png` — The same view in Brazilian Portuguese. Captured 03:02:48 UTC.
- `sources-desktop-en.png` — Sources dialog with the "NIFC · WFIGS · perimeters" entry, its own check time and coverage note, English. Captured 03:02:04 UTC.
- `sources-desktop-pt.png` — The same dialog in Brazilian Portuguese. Captured 03:02:50 UTC.

Not shown, because they did not occur in live data during capture or cannot be reached in the standalone preview:

- Upstream's 24-hour trend charts under Sources: the standalone preview keeps no history, so none appear in `sources-*.png`. The perimeter source is never recorded for those charts.
- The "does not agree with the reported location or size", "geometry could not be read", "list is incomplete" and "unavailable" states of the detail panel. The feed reported 9 perimeters, 2 withheld as too small, none withheld for a mismatch and no truncation. These states are covered by tests only.
- Email: this change does not alter who receives alerts. The email rule and its screenshots are in `pr-assets/us-fire-perimeter-alerts/`.
