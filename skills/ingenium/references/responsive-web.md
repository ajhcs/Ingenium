# Responsive pages and HTML documents

Let content decide where a layout changes. The [editable starter](../assets/responsive-starter.html) has working patterns for a header, sidebar, table and form. Use whatever parts help.

## Problems and fixes

- **Thin text columns.** Measure the usable width inside the deepest panel. Reduce stacked gutters or move the sidebar below. Grid and flex children may need `min-inline-size: 0`. `repeat(auto-fit, minmax(min(100%, 24rem), 1fr))` lets a track shrink below its preferred width.
- **Broken words.** Let prose and buttons wrap naturally. Save `overflow-wrap: anywhere` for URLs, IDs and other long tokens. Language-aware hyphenation helps long words.
- **Ragged headings.** Limit the measure and use `text-wrap: balance`. Forced line breaks fail at the next width.
- **Clipped labels or values.** Use content-driven heights and unitless line height. Check that the selected value inside a native control is readable. Let the control grow or show the full value nearby.
- **Wide tables and diagrams.** Keep relationships that need two dimensions. Scroll the region instead of the page, name it, make it focusable by keyboard and keep headers visible. Ordinary paragraphs should still reflow.
- **Large type that never settles.** Use `clamp()` with a rem component so that it follows the reader's font size.
- **Full-height sections cut off on phones.** Prefer `min-height: 100svh` to `height: 100vh`.
- **Components that break in a sidebar.** Use container queries when the component's own width matters more than the window.
- **Layout jumps.** Give images and embeds dimensions or an aspect ratio.
- **A desktop page squeezed small.** On a phone, reconsider the order, crop and emphasis. A different composition may serve better.

## Checking

Look at a narrow phone, a middle width, and a wide screen, with real long content and the main states open. Around 320, 768 and 1440 px catches most faults. Enlarged text breaks different things from a narrow window, so try a 200% root font or browser zoom as well. Compare the content after any repair to make sure nothing was dropped.
