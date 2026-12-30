# Borrowed parts and showpiece effects

A component library or a striking effect can lift a page, and is also the quickest way to make it look like everyone else's, or to make it slow. Decide what
the page needs first. Then go looking.

## Choosing a component library

- **One library for the ordinary parts**, matched to what the project already uses. Mixing three gives three kinds of button, three focus styles and three
  sets of animation code. Take a single striking piece from elsewhere if it earns its place.
- **Read the licence before copying.** Code on a public page with no licence is not free to use. "Free" sites often mix in paid parts, and some allow use in your
  own products but not in a library of your own.
- **Look at what it brings with it:** packages, download size, whether it needs a certain framework, when it was last updated.
- **Restyle it with the project's own colours, type, spacing and corners.** Untouched defaults are what make a page look borrowed.
- **Test it as you would your own:** keyboard only, a screen reader's names for the controls, 320 px wide, long text, dark theme, reduced motion. A good
  demonstration says nothing about these.

Starting points. Their code has not been reviewed for this skill, so check before installing:

| Library | For | Licence when last looked at, December 2026 |
|---|---|---|
| [affectUI](https://github.com/flohoeller/affectui) | Screens that show what an AI agent is doing | MIT |
| [BoardUI](https://github.com/BoardUI/boardui) | Dashboards | MIT for the free parts |
| [EvilCharts](https://github.com/legions-developer/evilcharts) | Animated charts | MIT |
| [Transitions.dev](https://github.com/Jakubantalik/transitions.dev) | Small transitions | Its own: free in your products, not to be resold as a library |

## Taking one effect from someone's project

Ask for "the smallest part that makes this effect", not the whole repository:
1. Check the licence allows it, and keep the notice it asks for.
2. Try it on a separate branch, on one plain page.
3. Remove everything the effect does not need. Name what each remaining setting does.
4. Replace its colours, sizes and speeds with the project's own.
5. Bring it into the real page only once it passes the checks below.

## Showpiece effects

One to a page, usually at the top, and only on pages meant to impress: a launch, a portfolio, a campaign. Never on a screen people use for work every day.

| Effect | Suits | Watch for |
|---|---|---|
| Objects moving along a path as the page scrolls | Telling a story in order | Taking over normal scrolling. Let people scroll at their own speed |
| An object that follows or answers the pointer | A single product or character | Phones have no pointer: decide what happens there |
| A wall of pictures to drag around | A large collection | People get lost. Give an ordinary list as well |
| Floating panels | A few playful links | Moving targets are hard to press. Hold still on hover and on focus |
| A 3D scene whose objects are links | A place worth exploring | Slow to load, and invisible to a screen reader. Give the links as text too |
| Particles that scatter and gather | One logo or object | Battery and heat. Stop when off the screen |
| Glass panels | Small floating controls | Text over a moving background can fail contrast at any moment. Put a solid layer behind it |
| Moving colour gradients | A quiet background | Easily becomes the usual AI look. Slow, few colours, or a still picture |

Before keeping one:
- The page makes sense, and its main button works, **before the effect loads and if it never does**.
- With `prefers-reduced-motion` there is a still version that looks chosen, not broken.
- Anything that moves by itself for more than five seconds can be paused, and nothing
  [flashes more than three times a second](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html).
- It is smooth on an ordinary phone, and the page still [answers quickly to a tap](https://web.dev/articles/inp).
- Take it away and look again. If the page is as good without it, leave it out.
