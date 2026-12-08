# theopoetecology.org

Static site for Theopoetecology, the interdisciplinary framework reading Theos, Poiesis and Oikos as one relation.

## Hosting

- **Domain and DNS:** Vercel
- **Site hosting:** Vercel, deployed from this repository

Deliberately separate from `1prayerresearch.org` and from the journal. The framework site argues a position; the journal has to read as an independent venue rather than a house organ for one thesis. They cross-link, they do not merge, and they do not share an identity.

## Structure

```
index.html    the whole site, one page
```

No build step. Vercel serves `index.html` from the repository root as is.

## Brand

Distinct from the 1Prayer Research Collective palette on purpose.

Taken from the emblem itself rather than chosen, so the site and the logo agree.

| Token | Value | Use |
| --- | --- | --- |
| Ink | `#192D30` | Body text, dark panel, footer |
| Gold | `#B0863F` | Links, rules, accents, call to action |
| Gold lift | `#CDA456` | Accents on dark grounds, hover |
| Paper | `#FDFCF8` | Page background, matches the emblem's own ground |
| Paper alt | `#F4F1E8` | Alternating band |
| Rule | `#DFD9CA` | Hairlines |

Display face is Cormorant Garamond, chosen to match the emblem's wordmark. Text face is Source Serif 4. Both from Google Fonts.

## Assets

```
assets/logo.png           full lockup, transparent, for light grounds
assets/logo-reversed.png  full lockup for dark grounds, used in the footer
assets/emblem.png         circular emblem only, 512 square
assets/emblem-small.png   emblem with alpha boosted for small sizes, used in the header
assets/favicon.png        64px
```

All derived from the supplied emblem with the background removed and edges un-composited, so none carries a halo.

## Click-through detail

The nodes of the Symbolic Ecosystem Model and each of the five stages open a native `<dialog>` carrying deeper context drawn from the source article: for the stages, how each maps onto the Prodigal Son and Hopkins's "God's Grandeur". Twelve dialogs, no dependencies, closes on Escape, on the close button, or on a click outside. If scripting is unavailable the page still reads; only the extra detail is unavailable.

The emblem is detailed line art, so it washes out when downscaled. `emblem-small.png` is pre-scaled with its alpha boosted so the strokes hold at header size. Do not point the header at `emblem.png`.

## The five stages

Seed, Root, Growth, Fruit and Harvest are five distinct movements and must never be merged or presented as pairs. They are laid out as five full-width rows at every breakpoint rather than in a grid, because a grid wraps into pairs at some screen widths. Keep that layout if the section is edited.

## Content source

The framework content on the page (the three roots, the Symbolic Ecosystem Model, the five stages of Theopoetecological Narrative Form, and the eight domains of the Analytical Coding Protocol) is condensed from the author's own article, *Theopoetecology: Toward an Integrative Framework for Theological, Poetic, and Ecological Meaning-Making*. It is summarised rather than reproduced.

## Before deploying

- [ ] Confirm whether *Ariyal's Hue* is purchasable, and add a link if so
- [ ] Confirm the twelve episodes are published somewhere linkable
- [ ] Check that the journal the article is under review with permits authors to describe the work publicly before a decision
