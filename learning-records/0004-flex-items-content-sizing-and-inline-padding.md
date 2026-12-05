# Applies the algorithm model in real code; one gap: thinks Flexbox reaches grandchildren

In their own React/Tailwind Filter component, the user correctly diagnosed four things:
1. A block `nav` stretches in Flow but shrinks to its content as a flex item, and `grow` restores the stretch.
2. Vertical padding on an inline `<a>` paints but doesn't push the line box, so it overflows the parent.
3. `inline-block` makes padding count and `width` apply.
4. The padding arithmetic (`py-1` + `p-2` = 12px).

They also confirmed the Tailwind v4 Preflight image rule (block + `vertical-align: middle`) and found the `max-width: 100%; height: auto` rule.

**Misconception**: they believed `<a class="block">` stays on the same line "because its positioning is governed by the flexbox algorithm." In fact Flexbox only lays out its *direct children* (the `li`s). Each `<a>` is in Flow inside its own `li`. It stays on the line because it's the only child of its `li`, and the `li`s sit side by side. Corrected on 2026-12-05.

**Open questions raised by the user**: (a) the "siblings move up" quirk, which is cross-axis `align-items: stretch` plus content starting at the top of each stretched `li`; (b) what "replaced elements" means. Both were explained on 2026-12-05 but not yet tested.

**Evidence**: written experiment notes pasted on 2026-12-05.

**Implications**: content-based (intrinsic) sizing is the next step. They have already run into it without having the name. Interleave "direct children only" and `align-items` questions into Lesson 0002. Replaced elements and natural sizes lead into Lesson 0003 (responsive images).
