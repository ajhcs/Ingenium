# Examples

Eight finished pieces and the choices behind them. Read them for how a fact about the subject became a design decision. Copying the look onto another subject misses what makes them work. Each link opens the live source, images and full notes.

All organizations and data are fictional.

## Operations screen: [Harbor Watch](https://github.com/ajhcs/Ingenium/tree/main/examples/gallery/harbor-watch)

**Brief.** A duty officer decides which vessels can cross a shallow sandbar and when.
**From the subject.** The ship's keel either clears the sand or it doesn't. The waterline stays flat, the bar rises as the tide falls, and hulls hang at true draft. A bad booking is a keel in the sand.
**Choices.** One vertical scale for water, draft and safety margin. Berths share the time axis below, so one move shows both effects. Red `#BF2413` appears only for conflicts. B612 at 12–14 px for labels and 30 px for readings. Suggested times state their consequences, and every change can be undone.
**Wrong when** there are dozens of crossings an hour or depth isn't the constraint.

## Children's app: [One More Page](https://github.com/ajhcs/Ingenium/tree/main/examples/gallery/one-more-page)

**Brief.** A bedtime story for an adult and a child to read together.
**From the subject.** Bedtime is a negotiation for one more page. The story is a night bus, and turning the page drives it to the next stop while the sky darkens.
**Choices.** Two voices: the adult reads plain text and the child's line sits on a bus ticket with the character's face. ABeeZee at 30 px on a tablet, line height 1.42. Two road signs are the only controls. One number, distance along the road, drives everything that moves.
**Wrong when** a child reads alone and needs help word by word.

## Shop website: [Mendable](https://github.com/ajhcs/Ingenium/tree/main/examples/gallery/mendable)

**Brief.** Help a neighbor learn whether a broken lamp or radio can be fixed, the likely cost and when to come in.
**From the subject.** At a repair counter you point at the broken part. Here four objects stand on a shelf and you point to the fault. A yellow flex runs from it to a ticket with the answer.
**Choices.** Two-tone workshop paint, `#BFD6C3` over `#12483C`, separates question from answer. Yellow `#FFC62E` is kept for the current selection and the flex that joins it to the answer. Solway ExtraBold at 108 px with Karla. Verdicts are plain and come with a count: "Maybe. We mended 11 of the last 21."
**Wrong when** there are hundreds of product types or no typical prices to publish.

## Instrument: [Drift Loop](https://github.com/ajhcs/Ingenium/tree/main/examples/gallery/drift-loop)

**Brief.** A browser instrument that plays tape loops of different lengths against each other.
**From the subject.** Real tape loops ran around a room. Every belt moves at the same speed around one wheel, so a longer belt takes longer to return. The waveform is printed on the moving tape.
**Choices.** Dragging a peg changes length or pan, so the control and the picture are the same thing. The wheel is about 360 px across, and its metal disc is the only part with a finish. Pink `#F2A9B4` with oxide `#2E1410`. Anybody at width 150 for the title and 100 for controls.
**Wrong when** the work needs precise editing or many tracks.

## Slide deck: [Quiet Hours](https://github.com/ajhcs/Ingenium/tree/main/examples/gallery/quiet-hours)

**Brief.** Persuade a city council to change its night delivery rules, on a poor projector.
**From the subject.** The argument is about one moment, 06:00. Slides about time run from 22:00 to 08:00 at the same scale, so that moment stays in one place until the last slide moves it to 07:30.
**Choices.** Large flat areas of night blue `#BFCBEE` and day yellow `#FFC21A` that survive weak projection. Overpass 900, a relative of highway lettering, at 54–284 px. Density swings from a single number to a full cost table. An uncertainty panel sits beside the costs.
**Wrong when** the talk has no shared scale.

## Technical document: [Valve specification](https://github.com/ajhcs/Ingenium/tree/main/examples/gallery/valve-spec)

**Brief.** Engineers need to find and cite a clause in seconds, on screen or in black and white.
**From the subject.** A specification is looked up more than it is read, so it borrows from dictionaries: the clause range is large in the corner and section tabs run down the edge.
**Choices.** One ink. Each requirement repeats one row of number, sentence and proof at fixed 14, 38 and 160 mm positions. STIX Two Text for sentences and Archivo for anything scanned. Drawing outlines are 0.5 mm and dimension lines 0.2 mm. Limits live in numbered table rows that tests can cite.
**Wrong when** people read from start to finish.

## Data story: [Late Swifts](https://github.com/ajhcs/Ingenium/tree/main/examples/gallery/late-swifts)

**Brief.** Thirty years of swift arrival and departure dates for the public, with two incomplete years.
**From the subject.** A swift in flight is mostly wing. Each year is one bird whose wingtips sit on the first and last sighting, so a short summer is a narrow bird.
**Choices.** The headline states the finding. A lost year stays blank with its reason, and an arrival without a departure is a broken wingtip. Grenze throughout, for its bladelike cuts. The chart is drawn from the HTML table, so the two agree.
**Wrong when** readers need exact comparison or the subject has no natural span.

## Bilingual poster: [Two Tides](https://github.com/ajhcs/Ingenium/tree/main/examples/gallery/two-tides)

**Brief.** An A2 poster for Arabic and English spoken word on a ferry, with both languages equal.
**From the subject.** The Arabic word for tide also means a vowel held long, and Arabic lettering can stretch a join. That stretched stroke becomes the waterline and the bar of both English Ts. Neither title is complete alone.
**Choices.** Red `#A01D15` and blue `#1F4FA6` have the same contrast on pink `#F3B9C4`, so neither language recedes. The program begins at opposite edges and shares its rows. Cairo serves both scripts.
**Wrong when** strangers must read the title instantly. The Arabic still needs review by a native reader.

## More

[Common Measure](../assets/common-measure.html) is a playable circular score included with this skill. The [thirteen staged studies](https://github.com/ajhcs/Ingenium/tree/main/examples/process) cover books, posters, identities and products, and show how each was built up.
