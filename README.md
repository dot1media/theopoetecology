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

| Token | Value | Use |
| --- | --- | --- |
| Ink | `#1B1F1A` | Body text, dark panel |
| Moss | `#4A5A3C` | Links, rules, primary accent |
| Clay | `#9A5B34` | Secondary accent, labels, numerals |
| Parchment | `#F7F4EC` | Page background |
| Parchment alt | `#EFEAE0` | Alternating band |
| Rule | `#DBD3C2` | Hairlines |

Display face is Fraunces, text face is Source Serif 4, both from Google Fonts.

## The five stages

Seed, Root, Growth, Fruit and Harvest are five distinct movements and must never be merged or presented as pairs. They are laid out as five full-width rows at every breakpoint rather than in a grid, because a grid wraps into pairs at some screen widths. Keep that layout if the section is edited.

## Before deploying

- [ ] Write the five stage descriptions, replacing the dashed placeholder boxes
- [ ] Replace the book title placeholder in the Work section
- [ ] Confirm whether *Ariyal's Hue* is purchasable, and add a link if so
- [ ] Confirm the twelve episodes are published somewhere linkable
