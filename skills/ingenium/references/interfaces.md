# Interfaces

Begin with the person's situation: what they came to do, how often, under what pressure, and on what device. A tool used eight hours a day can be dense. A form someone sees once a year should explain itself.

## Design the whole range

The ideal screenshot is one state of many. The others are where a product feels finished or doesn't.

Laying the states side by side is a quick way to spot the one that clips, shifts or lost its label.

- **Empty.** First use can invite a start. "No results" can offer to clear the filters. They need different words.
- **Loading.** Keep the shape of what's coming. For long work, show real progress or say what is happening.
- **Error.** Say what happened, what is safe, and what to do next. Keep the person's work in place.
- **Too much.** Long names, 4,000 rows, a negative balance, three alerts at once.
- **In between.** Saving, stale, offline, partly permitted, edited by someone else.

## Common failures and fixes

| What goes wrong | Try |
| --- | --- |
| Submit is grayed out and nobody knows why | Keep it enabled and explain what's missing on click. Prevent double submission while the request runs. |
| Errors appear while someone is still typing | Check when they leave a field they have filled in. Show live feedback for rules such as password length. |
| A fixed error stays red | Recheck as they edit and clear it as soon as it passes. |
| A failed save shows up only in a disappearing toast | Keep the message beside the affected work until it is resolved. |
| "Are you sure?" on every action | Act at once and offer Undo when it can be reversed. For permanent actions, name the item and use a specific button such as "Delete Harbor plan." |
| A form rejects a pasted phone number | Accept spaces and punctuation, then normalize. Allow paste everywhere, including passwords and codes. |
| Cards are cut off to make them the same height | Let essential text wrap. Truncate only when the full text is one obvious step away. |
| Dragging is the only way to reorder or resize | Add buttons, a menu or number entry. |
| Focus disappears under a sticky header | Add `scroll-padding`, and keep a clearly visible focus style. |
| A dialog loses the keyboard user | Move focus in, close on Escape, and return focus to the control that opened it. |
| Enter sends half a word in Japanese or Chinese | Ignore Enter while text is being composed (`event.isComposing`). |
| Everything can be clicked, or looks like it | Make links and actions look different from labels. Use real `button` and `a` elements. |

## Dense and high-stakes screens

- Keep normal quiet. If everything is colored, an alarm has nowhere to go.
- Put change, age and unit next to a value. "82" means little without them.
- Align numbers by decimal and keep column order stable between views.
- Mark critical states with position, shape and words as well as color.
- Reserve motion for a new event that needs attention, and let people acknowledge it.
- Show which system or record is being acted on, right beside the action.
- Match the domain's own conventions for alarm colors, notation and units.

## Direct manipulation

When people drag, draw or tune something, show the consequence while they move. Snap to values that mean something, and show the number. Give the same control arrow keys or a field. Treat one drag as one undo step. Refuse an impossible move with a reason, and leave the object where it was.

## Touch and reach

A 44 px target is comfortable for a primary touch control. WCAG 2.2 AA allows 24 px with some exceptions, which suits dense pointer-driven tools better. Put frequent phone actions where a thumb can reach, and respect safe areas.

## Themes and languages

Name colors by role, so that "warning text" can change without touching "brand." Dark mode needs its own choices: raise surfaces with lightness, soften pure white text, and reduce saturation on large areas.

Leave room for longer translations. Mirror layout and direction-bearing icons for right-to-left scripts, and leave clocks, media controls, logos and numbers alone. Wrap mixed-direction values in `<bdi>`. Format dates, currencies and separators by locale. Keep zero, unknown and not applicable visibly different.

## Sketching behavior

When the flow is still open, draw one realistic path through it, including the moment it fails and the way back. Low detail is fine. Real content isn't optional, because it decides the layout.
