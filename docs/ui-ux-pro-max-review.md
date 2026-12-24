# Review of UI UX Pro Max

We reviewed [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) at `813772f` on 24 December 2026 to learn what makes it useful and popular. We read its skill, data and scripts, and ran its search tool. We judged the text it returned and did not build designs from it.

## What is useful

1. **Observable failures paired with fixes.** The newer rows in its interface data (100–141) name something you can see go wrong and what to do about it. They cover form errors, undo, dialog focus, text reflow and interrupted animation.
2. **Reasons not to use something.** Its chart and style data say when a choice is wrong. That helps a model decide without forcing the answer.
3. **Concrete values.** Named fonts and color roles give a model something to accept, change or reject.
4. **Saying when nothing matched.** Its instructions ask the model to report an empty search instead of inventing a result.

## What didn't work

Its design-system generator picks a style, palette and page structure from keywords. On ten varied briefs, one result was good, two were partly usable and seven were generic or wrong. A nuclear control room matched a plant-care app and got a testimonials carousel. A synthesizer, a poster, an engineering specification and a bookshop all received the same style and landing-page structure. The readable output didn't show that these were fallbacks.

The queries were the lower-cased names below, each run with `--design-system`. Results change with wording.

| Query | Verdict |
| --- | --- |
| law firm website | Good |
| hospital operations dashboard | Partly usable |
| brutalist architecture magazine | Partly usable |
| museum exhibition website, children's reading app, synthesizer audio plugin ui, conference poster print, engineering specification document, independent bookshop website, nuclear plant control room monitoring | Generic or wrong |

Its skill marks that generator as required for new pages. We didn't adopt the generator, the industry-to-style tables, the priority table or the fixed checklist.

## Why it is popular

On the review date it had about 169,600 stars, 17,700 forks and roughly 115,000 monthly npm downloads across two package names. Those numbers don't show which feature brought people in.

Our inference is that reach matters most: installers for about 25 assistants, documentation in 13 languages, a promise that is easy to understand, and strong demand for design skills in general. Its most-reacted issues are mostly about installation and client support. We found no evidence tying the growth to output quality.

## What we changed

- [Type](../skills/ingenium/references/type.md), [color](../skills/ingenium/references/color.md), [composition](../skills/ingenium/references/composition.md) and [charts](../skills/ingenium/references/charts.md) offer specific options and say when to look elsewhere.
- [Interfaces](../skills/ingenium/references/interfaces.md) pairs common failures with fixes. Most of that table adapts upstream rows 100–141, shortened and reworded.
- The [gallery](../examples/gallery/README.md) covers kinds of work the generator handled worst.
- The main skill has no required search, stage or checklist.

## Did it make the designs better?

We can't show that it did. We gave alpha.5 and a draft of alpha.6 the same two briefs, run by Claude Opus 5.6 and GPT-6.3 Astra. One reviewer compared the results without knowing which was which, and found no measurable improvement. The model mattered more than the version of the skill.

We then rewrote the advice about first ideas and ran Astra again on both briefs, plus a new one with each version. Without a blind review, we saw the same habit: Astra still opened with a picture of the topic, even though the skill names it. These are small samples. What alpha.6 clearly changes is how much a model must read and how many steps it is told to follow.

UI UX Pro Max is MIT licensed, copyright 2024 Next Level Builder. The skill ships its [notice](../skills/ingenium/LICENSE-UI-UX-PRO-MAX) because of the adapted interface table. No upstream code, palettes, font tables or artwork are included.
