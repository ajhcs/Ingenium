# Type

Choose a face for how its shapes and history suit the subject, then make it work with size, width, weight and spacing. One family used with conviction often beats a pair. All families below are open source and available from Google Fonts. Use the user's own typefaces when they have them.

## Starting points

The subject may already point to a face: its signage, its printed matter, its era. Start there if so. Otherwise these are workable places to begin. Sizes suit a 1280–1440 px page unless noted. "Tracking" is letter-spacing.

| Voice | Families | Settings to try | Look elsewhere when |
| --- | --- | --- | --- |
| Industrial, loud, compact | Big Shoulders 800 with Barlow 400/600 | Display 120–220 px, leading 0.85, tracking −0.01em. Body 17/26. | The title is long or needs a gentle tone |
| Wide and engineered | Archivo at width 125, weight 700, with Archivo at width 100 | Display 64–96 px, leading 0.95, tracking −0.02em. Body 16/25. | Space is narrow. Wide faces eat the measure. |
| Literary and sharp | Newsreader 300–500, display optical size for titles | Title 72–112 px, leading 1.0, tracking −0.02em. Body 19/30 at 62–68 characters. | Text is mostly labels and numbers |
| Eccentric, warm, bookish | Fraunces with softness and wonk axes, with Figtree | Title 56–88 px at weight 600. Body 17/27. | The subject is sober. The quirks become noise. |
| Contemporary with character | Bricolage Grotesque 700 with Source Serif 4 | Title 64–104 px, leading 0.92, tracking −0.03em. Body 18/29. | You need a neutral system voice |
| Technical, document-heavy | IBM Plex Sans, Condensed for tables, Mono for codes | Body 15/23, table 13/18, codes at 0.94em | Warmth or luxury is the point |
| Civic and plain-spoken | Public Sans 400/700 | Body 18/28, headings 28–48 px at 700 | The piece needs a distinct personality |
| Dense interface | Inter or Instrument Sans with tabular figures | 13/18 for tables, 14/20 for controls, 20–28 px for key values | It is a poster. Go find a face with a point of view. |
| Early readers | Andika or ABeeZee | 24–32 px, leading 1.4–1.5, about 30–45 characters per line | Adults are the main readers |
| Low vision, or characters that must not be confused | Atkinson Hyperlegible Next, with its Mono for codes | Body 18–20 px, leading 1.5, weights 400 and 700 | You need a face with strong period or cultural character |
| Editorial contrast | Bodoni Moda at large sizes only, with Instrument Sans | Title 96–180 px, leading 0.9. Keep below-40 px text in the sans. | Rendering is small, low-resolution or reversed. Hairlines vanish. |
| Many scripts | Noto Sans or Noto Serif for the required scripts | Match apparent size by eye across scripts. Allow more leading for Arabic, Devanagari and Thai. | The project already has a multilingual face |

## Craft

- **Scale.** Make jumps decisive. A page with 16, 20 and 88 px usually has a clearer hierarchy than 16, 20, 24, 32 and 40.
- **Measure.** About 45–75 characters suits long reading in Latin scripts. Captions and side notes can run shorter.
- **Leading.** Tighten as size grows. Around 1.4–1.6 for text and 0.85–1.1 for display is a normal range. Check accents and descenders for collisions.
- **Tracking.** Tighten large type slightly. Open up small capitals by 0.04–0.08em. Leave lowercase text alone. Avoid tracking connected scripts such as Arabic.
- **Numbers.** Use tabular figures in columns and right-align or decimal-align them. Use proportional figures in prose.
- **Emphasis.** Choose size, weight, position or color. All four at once shouts.
- **Alignment.** Large letters carry side bearing. Nudge them so the visible stem meets the margin.
- **Breaks.** Break titles by sense. Test the longest real title, name and translated label.

## More than one script

Give each script a face with its own character. Noto covers almost everything and is a safe floor. For Arabic, look at Cairo or Changa for compact display, Reem Kufi for geometric titles, and Amiri or Noto Naskh Arabic for reading. For Japanese, compare Zen Kaku Gothic New, Shippori Mincho and Dela Gothic One.

- Equal standing comes from equal visual weight. Compare the amount of ink, the contrast and the position. Matching point sizes won't do it.
- Arabic is joined. Leave letterspacing at zero. To widen a word, extend a join where the script allows it.
- Pick one digit style per language and keep it consistent. Put number ranges and mixed-direction phrases in `<bdi>` or set their direction.
- Set `lang` and `dir` on each passage so that shaping, hyphenation and speech work.
- Ask a fluent reader to review display lettering and copy before publication.

## Comparing faces

Set the actual words at the actual size. Include the hard characters the work uses, such as 0O, 1lI, →, ≤, Δ, é or ğ. Equal point sizes can look quite different, so judge apparent size too. Confirm which font really rendered. A family name in CSS or SVG does nothing if the font is missing. Bundle the font files and their licenses with a standalone deliverable. Before subsetting or converting one, check its license for a Reserved Font Name. If there is one, ship the original file or rename the changed version. You can also convert only the display lettering to outlines and keep an editable copy.
