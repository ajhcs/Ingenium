# Harbor watch

**Brief.** The working screen for one duty officer at a small harbor with a strong tide. They decide who crosses the shallow bar and when, assign berths, and catch conflicts through a 12-hour shift.

**Idea.** The chart is drawn from the ship's side. The waterline stays flat and the sandbar rises as the tide falls. Each hull hangs at its true draft, so a bad booking is a keel in the sand. Berths share the same time axis, so one move shows both consequences.

**Worth borrowing**

- One vertical scale for depth, draft and the 1.0 m kept under the keel. Hull width is not to scale.
- Day colors from paper charts: water `#B9DCEA`, sand `#ECD59B`, ink `#15242C`, page `#E8EDEC`. Red `#BF2413` is only for conflicts.
- Night colors: page `#0A1013`, text `#CFC4AA`, alarm `#F0694B`.
- B612, drawn for cockpit displays: 12–14 px labels, 24 px vessel name, 30 px readings.
- Suggested times state their consequences. Every change can be undone.

**Wrong when** there are dozens of crossings an hour, or depth isn't the constraint. Use a sortable table or a map.

**Other directions.** A paper-style tide table with vessels written into its rows, or a chart of the approach with a time scrubber.

**Open it.** Open `index.html`. Drag a hull, or focus it and use the arrow keys (Shift for 30 minutes). Ctrl+Z undoes.

**Limits.** Port Sallow, its vessels and its tide are invented. The tide is a single cosine, and this is not navigation software. Changes are lost on reload. Phones scroll the chart sideways.

Font: B612, SIL Open Font License, subset to WOFF2. See `fonts/OFL-B612.txt`.
