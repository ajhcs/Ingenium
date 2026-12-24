# Motion and sound

Use movement to explain a change, direct attention or give something character. If nothing would be lost by cutting it, consider cutting it.

## Interfaces

| Change | Duration to try | Easing |
| --- | --- | --- |
| Press, toggle, hover | 80–150 ms | ease-out |
| Menu, tooltip, small panel | 150–220 ms in, a little faster out | `cubic-bezier(.2, .8, .2, 1)` |
| Sheet, dialog, page region | 240–360 ms | same curve, starting from where it was opened |
| Shared element moving across a layout | 300–500 ms | ease-in-out, or a spring with little bounce |
| Staggered list | 20–40 ms between items, under about 300 ms total | ease-out |

Longer distances and larger objects need more time. Tools used all day want shorter, quieter motion than a page someone visits once.

- Let people interrupt. Start the new movement from the current position. Never make the correct final state depend on `transitionend` firing, since a canceled transition doesn't fire it.
- Animate `transform` and `opacity` where possible. Moving `width`, `height` or `top` can stutter.
- With `prefers-reduced-motion`, replace travel with a cut or short fade and keep the information. Give looping or autoplaying movement a pause control.
- Keep content visible if the script fails. Text that waits for a scroll trigger can stay invisible forever.

## Film and illustration

Describe how the subject moves and what the viewer should follow. Move the actual forms so that joints, weight and contact make sense. A planted foot stays put as the body passes over it. Stretching a still image rarely looks alive.

Vary the timing. A pause before a move gives it weight, and overlapping starts feel natural. Give people time to read after text appears.

Watch it at real speed, then look at frames between the main poses for drift, collisions and sudden jumps. Check that the composition holds during the movement as well as at the ends. If you only saw stills, say so.

## Sound

If the subject is sound, let people hear some. Without recordings, a short synthesized stand-in works, labeled as one in the piece. A waveform that can't be played is a letdown.

Stay silent until the person starts something, and keep an obvious stop on screen. Fade over a few milliseconds so starts and stops don't click. Keep levels even between sounds and leave headroom when they overlap. Pair any meaning carried by sound with something visible. Listen to it. Meters can't tell you whether it's pleasant.
