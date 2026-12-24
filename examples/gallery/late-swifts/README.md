# Late swifts

**Brief.** A one-page data story for the general public about 30 years of volunteer swift records, two of them incomplete. The town, people and figures are invented.

**Idea.** A swift in flight is mostly wing. Each year is drawn as one bird whose left wingtip sits on the arrival date and right wingtip on the last sighting. A short summer is a narrow bird. Missing years leave a hole in the flock.

**Worth borrowing**

- Grenze throughout, for its blade-like cuts: 700 at 42–66 px, leading 0.96; body 20/28.
- Sky `#abd0e6`, soot `#221b1a`, and brick `#8f2410` for the selected year only.
- Rows 35 px apart on desktop and 29 on a phone. Wings are 50 and 31 px deep, so neighbouring birds nest into each other.
- A faint line ties each label to its wingtip. A lost year gets a taller blank row with its reason. A year with only an arrival gets a broken wingtip. Neither enters the averages.
- The chart is drawn from the HTML table, so the two always agree.
- The selected year stays in view as the chart scrolls. Tap, hover, arrow keys, Home, End, Page Up and Page Down all work.

**Wrong when** exact comparison matters most, values can be zero, or the subject has no natural span. Wing depth and body size carry no data, so a technical audience may prefer plain range bars.

**Other directions.** A slope chart of the two ten-year averages, or a wall calendar with each year's empty days left bare.

**Open** `index.html` in a browser. Without JavaScript the text and table remain, but the chart does not. Screen reader output has not been tested with a real screen reader.

Font: [Grenze](https://github.com/Omnibus-Type/Grenze), from [Google Fonts](https://github.com/google/fonts/tree/main/ofl/grenze), SIL Open Font License, subset to Latin.
