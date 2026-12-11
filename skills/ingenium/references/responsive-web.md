# Responsive pages and HTML documents

Test with the supplied content, especially long headings, translated controls, identifiers, units and replacement text. The [editable starter](../assets/responsive-starter.html) offers optional patterns. Skip it when worked examples are withheld.

## Diagnose reflow

- **Thin text columns.** Inspect the usable width inside the deepest panel. Reduce compounded gutters or stack the sidebar. Grid and flex children may need `min-inline-size: 0`. A grid such as `repeat(auto-fit, minmax(min(100%, 24rem), 1fr))` lets a track shrink below its preferred width.
- **Fragmented words.** Let prose and actions wrap naturally. Use language-appropriate hyphenation for long words. Scope `overflow-wrap: anywhere` to exceptional tokens such as URLs. Isolate mixed-direction values with `<bdi dir="auto">` where appropriate.
- **Missing labels or values.** Preserve the user's font setting and requested enlargement. Allow control labels to wrap and their containers to grow. Inspect the selected value inside native controls even when the outer box fits. Provide a way to read or edit the full value. Avoid clipping content or scaling away the enlargement.
- **Wide tables or diagrams.** Preserve relationships that need two dimensions. Bound scrolling to the region, give it an accessible name and visible keyboard focus, and retain captions and headers. Check that the keyboard can reach the last column and Tab out. Ordinary paragraphs should reflow.

## Verify affected states

Use a browser or the optional [inspection tools](checks.md). Check narrow and wide layouts, enlarged text and keyboard operation, including expanded, error and long-value states as applicable. For example, sample 320, 390, 768 and 1440 CSS pixels, then stress-test 320 with a 200% root font. Verify the computed root size doubled. Fixed-size children can escape this test.

Check real browser page zoom separately at 200% where available. Record the resulting CSS viewport and zoom setting. A root override, viewport resize, CSS zoom or scaled screenshot cannot verify browser zoom.

Inspect rendered text, overlap, clipping and focus at readable size even when page width passes. Compare wording, units, links and status meanings with the source. Try the changed action and verify its result. After repair, repeat the failing case and check the wide view and affected interactions. Keep the initial failure and repaired result separately, each tied to its revision.

If a browser fails to launch, try available project tooling with sandbox protections intact. Report which checks remain unverified. Never count source inspection as a browser pass.
