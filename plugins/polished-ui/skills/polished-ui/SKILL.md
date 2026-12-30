---
name: polished-ui
description: Make a web page, app screen or component look designed on purpose, not generated. Use it whenever you build, restyle or review a user interface, and whenever someone says a page looks generic, AI-made, vibe coded, cluttered, cheap, flat or "off", asks for it to look more professional, modern, cleaner or polished, or wants better animations, transitions or micro-interactions, wants a component library or a 3D, scrolling or glass effect, even if they never say the word design.
license: MIT
---

# Polished UI

Generated interfaces look alike because the same defaults get picked every time: a purple gradient,
everything in a rounded card, three greys that do not match, and motion on everything. Polish is mostly
removing those defaults and then being exact about small things. This skill gives an order to work in and
a list to check against.

## Before changing anything

1. **Look at the real page.** Run it and take a screenshot at a phone width (about 375 px) and a desktop
   width. Judging a design from its code misses most of what is wrong with it.
2. **Find the project's own design rules**: a theme file, CSS variables, a component library, a brand
   guide. These win over everything here. A polished page that ignores the brand is a worse page.
3. **Say what the page is for**, in one sentence, and what a person should see first. Without that, every
   later choice is decoration.

**Starting a new page?** Ask for two or three sites or pictures the person likes, and what they like about each. Write down the idea to
borrow ("lots of space and one large photo"), never the page itself. Without this, "make it beautiful" gets the average of everything.

If there are no design rules, propose a small set before restyling: one accent colour, one family of greys,
one typeface or a pair, a spacing scale and one corner radius. Show it on one screen before spreading it.

## Work in this order

Each step makes the next one easier to judge, so resist starting with colour or animation.

1. **Remove.** Take out what does not help the page's purpose: subtitles that repeat the heading, badges
   that say nothing, boxes inside boxes, icons beside every label. Group with space first, a thin line
   second, a card last.
2. **Hierarchy.** One thing should clearly come first. Use size, weight and space before colour. If
   everything is bold, nothing is.
3. **Alignment and spacing.** Line edges up to the same few verticals. Take every gap from the scale. Put
   related things closer together than unrelated things.
4. **Colour.** Mostly neutral, with the accent kept for what a person can act on or must notice. Use one
   temperature of grey throughout; a blue-grey beside a brown-grey reads as a mistake.
5. **Type.** Body text people can read without effort, lines of about 45 to 75 characters, and no thin
   weights at small sizes.
6. **States.** Empty, loading, error, long text, no permission. Generated pages usually handle only the
   perfect case, and that is where they give themselves away.
7. **Motion, last.** Only where it explains a change. See `references/motion.md`.

Take a screenshot after each step that changes the look and compare it with the one before. Stop when a
change no longer makes the page clearer.

## Libraries and showpiece effects

Read `references/borrowed-parts.md` before adding a component library, copying an effect, or building a 3D, scrolling or glass
showpiece. In short: one library, restyled; one showpiece to a page; and the page must work without it.

## The check

Read `references/checklist.md` before calling the work done, and go through it against the running page,
not from memory. It lists what most often makes a page look generated, with the fix for each.

## Accessibility is part of the look

Focus outlines, contrast and readable sizes are not a trade against beauty. Never remove a focus outline
without a visible replacement: keyboard users would lose their place. Meet WCAG 2.2 AA: 4.5:1 for normal
text, 3:1 for large text and for the parts of controls that carry meaning. Work these out with a tool.
Never signal something by colour alone.

## Reporting

Show before and after screenshots of the same view, then list what changed and why in a few lines. Name
anything you left alone because the project's own rules asked for it, and anything that is taste and so
needs the person's decision.
