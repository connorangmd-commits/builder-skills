# Motion

Motion should answer a question: what changed, where did it go, did that work? If it answers none, leave it
out.

## Rules
- **The more often something is used, the less it should animate.** A menu opened fifty times a day should
  simply open. Save expression for rare moments.
- **Keep it short.** Around 100 to 200 ms for small feedback and 200 to 350 ms for larger moves. Exits are
  quicker than entrances.
- **Animate `transform` and `opacity`.** Animating width, height, top or left makes the browser lay the page
  out again on every frame.
- **Never make someone wait** for an animation before they can act, and let a new action interrupt it.
- **Respect `prefers-reduced-motion`.** Replace movement with a plain change or a short fade. Anything that
  moves by itself for more than five seconds needs a way to pause it.

## Patterns worth knowing
| Name | Use it for |
|---|---|
| Pulse to confirm | A save or add that worked: one small pulse, and the word changes too |
| Tick drawn in | Completing a step |
| Expand the same element | A card that grows into its detail view, so people see where it came from |
| Grow, do not swap | A button that becomes a panel, or a thumbnail that becomes a picture, changes size in place of vanishing and reappearing |
| Icon crossfade with a slight blur | Swapping play for pause, copy for copied |
| Rubber band | Dragging past the end of a list: resistance, then a spring back |
| Reveal with a mask | An image or heading entering, in place of a plain fade |
| Dim the surroundings | Drawing attention to a dialog or a step |
| Rolling number | A figure that changes while watched. Announce the final value only to screen readers |
| Lift on drag | Showing that an item has been picked up |
| Collapse on delete | Closing the gap so the list does not jump. Offer undo |
| Toast stack | Several messages at once. Errors stay until dismissed |
| Swipe actions | Touch lists. Always give a button for the same action |
| Theme wipe | Switching light and dark: rare, so it can be expressive |

## Three ideas behind good interaction
- **Fitts's law:** larger and closer targets are quicker to hit. Make the whole row clickable, not only the
  icon. WCAG 2.2 AA asks for targets of at least 24 by 24 CSS pixels, with exceptions; 44 is comfortable on touch.
- **Hick's law:** more choices take longer. Show the usual few and put the rest behind "More".
- **Doherty threshold:** a response within about 400 ms keeps people in the flow. When the work takes longer,
  show at once that it has begun. Show success early only where failure is rare and can be undone.

More on these: [Laws of UX](https://lawsofux.com/).
