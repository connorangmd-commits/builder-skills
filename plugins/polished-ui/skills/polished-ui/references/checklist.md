# Checklist: signs of a generated page

Check each against the running page, at phone and desktop widths, in every theme the project has.

## Layout
| Check | What to do |
|---|---|
| Edges line up | Pick a few vertical lines and hold everything to them. Icons and text share a centre line. |
| No sideways scroll | At 320 px wide the page itself must not scroll sideways. A wide table may scroll inside its own box. |
| Nothing jumps | Set width and height (or `aspect-ratio`) on images and embeds, and reserve room for late content. [Layout shift](https://web.dev/articles/cls) |
| Fewer boxes | If removing a card's border changes nothing, remove it. Avoid cards inside cards. |
| One star a screen | One thing is allowed to be striking: a picture, a number or a button. If two compete, quieten one. |
| Not everything centred | Centre a short heading if you like. Left-align (or start-align) paragraphs, lists and forms. |

## Type
| Check | What to do |
|---|---|
| Readable body text | About 16 px or more for reading text, line height around 1.5, contrast checked with a tool. |
| No thin small text | Weights under 400 belong to large headings only. |
| Button text on one line | Shorten the words first. Wrapping is still allowed at large text sizes, so do not clip it. |
| Figures line up | Use `font-variant-numeric: tabular-nums` in tables and on changing numbers. |
| Zero is not O | For codes and references, `slashed-zero` helps where the font supports it. |
| Quotes hang | On large pull quotes, `hanging-punctuation` or a small negative indent lets the text edge stay straight. |

## Colour and depth
| Check | What to do |
|---|---|
| The project's colours | Use its variables. Purple to blue gradients are the best known giveaway. |
| One kind of grey | All cool, all warm or all neutral. |
| Soft gradients | Neighbouring hues and a small change in lightness, or none. |
| Coloured shadows | Tint a shadow with the surface beneath it and layer two soft ones. Plain black at high opacity looks dirty. |
| Dark theme chosen | Pick its colours on purpose. Inverting the light theme is not a dark theme. |

## Behaviour
| Check | What to do |
|---|---|
| Focus is visible | Use `:focus-visible` to style the outline. Do not remove it. |
| Familiar controls | Menus, forms and settings look and work as people expect. Save originality for what is special about the product. |
| Success is seen | A "Saved" message stays long enough to be read, about two seconds or more, and does not vanish as the eye arrives. |
| Errors say what is wrong | Beside the field: what happened and how to fix it. "Invalid input" is not enough. Keep what was typed. |
| Motion is smooth or absent | A stutter is worse than no animation. |
| Things that belong together move together | Fade a group as one. A long staggered cascade makes people wait. |
| Real states exist | Empty, loading, error, very long names, one item, a thousand items. |

## Words
| Check | What to do |
|---|---|
| Specific copy | "Three orders are late" beats "Stay on top of your workflow". |
| Buttons name the action | "Send invoice", not "Submit" or "Get started" everywhere. |
| Nothing invented | No made-up testimonials, customer logos or statistics. They mislead people and can be unlawful. |

## Before sharing the link
A page title that means something, a description, a favicon, and a preview image that looks right when the
link is pasted into a chat. Test the preview; do not assume it.
