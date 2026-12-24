# Composition

Start with what the reader must notice, find or compare. Structure follows from that. The proportions below are starting points that you can break once you know what you want from the break.

## Structures

| Structure | Proportions to try | Good for | Weak when |
| --- | --- | --- | --- |
| **One gesture** | One element fills 60–80% of the area. Everything else sits in one small cluster. | Posters, covers, title slides | Several items need equal weight |
| **Collision** | Type and image overlap by 10–25%. One crops the other. | Covers, music, exhibitions | The words or the evidence must stay fully clear |
| **Offset column** | Text column 55–62%, active margin 25–30% for notes, figures or numbers | Reports, essays, specifications | Phone screens, unless the notes fold into the text |
| **Ledger** | Full-width rows with one repeated alignment. Row height varies with importance. | Programs, indexes, catalogs, schedules | Readers need to compare on several axes. Use a table. |
| **Field and inspector** | Main field 65–75%, detail panel 25–35% | Maps, operations, creative tools, review queues | Details matter only occasionally. Let them open on request. |
| **Priority stack** | First item gets 40–50% of the area, the next two share 30%, the rest become a list | Dashboards, home screens, briefings | The order of importance changes by reader |
| **Strip** | One horizontal band holds time or sequence. Notes hang above and below. | Timelines, scores, process, travel | There are many parallel branches |
| **Modular grid** | 6, 8 or 12 columns with some cells merged and some left empty | Identity manuals, magazines, collections | Every cell ends up the same size |
| **Split** | Two unequal parts, such as 38/62, with the tension at the join | Comparison, before and after, bilingual work | The two parts have no relationship |

## Finding faults

- **Nothing leads.** Squint at it. If two things compete, make one much larger or remove it.
- **It feels boxed in.** Remove containers and let spacing and alignment do the grouping. Cards suit objects that move, open or get compared.
- **It feels scattered.** Reduce the number of starting edges. Two or three strong verticals can organize a complicated page.
- **Groups are unclear.** Space between groups should be clearly larger than space within them. Try at least twice as much.
- **It is evenly gray.** Vary density. A crowded area makes an empty one feel deliberate.
- **It looks misaligned but measures correctly.** Trust your eye. Round shapes, triangles and large capitals need optical adjustment. Leave a note in the source so a later edit keeps the offset.
- **A shape implies something untrue.** Lines suggest connection, size suggests quantity, and order suggests rank. Change anything that says what the content doesn't.

## At final size

Check a cover as a thumbnail, a poster from across the room, and a slide from the back row. For fixed-size work, place the longest real text and look for collisions before refining the details.

For a projector, assume washed-out blacks and weak contrast. On a 1920 px slide, keep body text around 36 px or more and notes no smaller than 28 px. Use flat areas over thin lines, and strong differences in lightness.

For print from HTML, set the real size with `@page { size: 420mm 594mm; margin: 0 }`, use millimeters or points, add `print-color-adjust: exact` where backgrounds matter, and open the PDF to check page count and page breaks. Keep text about 5 mm or more from a trimmed edge and extend color about 3 mm past it when a printer asks for bleed. Around 9–11 pt suits text held in the hand. For a poster, allow at least 1 cm of letter height for every 3 m of reading distance. That is a floor, so go well above it for anything people read while walking.

For a worked grid with editable guides, see the [Listening Garden generator](https://github.com/ajhcs/Ingenium/blob/main/examples/composition/listening-garden.mjs).
