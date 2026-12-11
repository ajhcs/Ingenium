# Measured composition

What must the reader notice, find or compare at the intended size? Use that task to decide which relationships deserve emphasis. Preserve the wording, meaning and settled choices the brief protects.

## Diagnose the layout

- **Alignment.** Trace actual edges, focal axes and baselines. Check claimed proportions against the spans, insets and gutters they describe. A familiar ratio alone says little about fit.
- **Spacing.** Compare padding, gaps within a group and separation between groups. For an optical adjustment, identify the element and offset so the next edit can preserve it.
- **Type.** Check size, weight, leading and alignment by content role. Inspect the longest text and actual glyph bounds in the rendered font. A filled band can draw the eye before larger type.
- **Meaning.** Look at what shape, color, rhythm and empty space imply about relationships. Treat an intended association as a hypothesis until you have audience evidence.

## Check the result

If alignment is in question, derive editable guides from the same layout values as the artwork. Check guide coordinates against the source, then hide the guides to judge reading order, balance and legibility at delivery size. Keep review notes off the audience copy.

Separate measurements from visual judgments and reader observations. To substantiate findability, observe a representative reader locating the information. Contrast measurements alone cannot establish accessibility. Include a meaningful text alternative where the medium calls for one.

## Worked source

In the full repository, the synthetic [Listening Garden generator](https://github.com/ajhcs/Ingenium/blob/main/examples/composition/listening-garden.mjs) writes `clean.svg`, `guides.svg` and `layout.json` from shared values. Run from the repository root with Node 22 or newer and a fresh output path.

```sh
node examples/composition/listening-garden.mjs <new-output-directory>
```

Compare both views at 1000 × 1200, optionally using the [SVG helper](svg.md) for separate PNGs. The title starts four units left of the content axis. Inspect whether the actual serif capitals look aligned in your renderer. Generic fallback fonts can change that judgment.

## Reading connections

Sources include Alex Hass’s *Design Elements, Design Principles, and Compositional Organization* (2015) on grids and type, Rougier, Droettboom and Bourne’s *Ten Simple Rules for Better Figures* (2014) on audience and medium, NN/g’s visual-design glossary on perception, and Pissierssens, Claes and Poels’s review of diagram aesthetics (2019 preprint) on grouping and semantic distinctions. No private annotations or source figures are distributed.
