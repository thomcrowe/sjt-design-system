# Saint John's Episcopal — Design System

A visual language for **Saint John's Episcopal Church, Tulsa** — ecclesial, timeless, and unmistakably ours. Rooted in Holy Scripture and the historic Christian faith, with an anglo-orthodox sensibility.

**[→ View the living spec](https://YOUR-USERNAME.github.io/sjt-design-system/)** *(once GitHub Pages is enabled — see below)*

---

## What's here

| File | What it is |
|------|------------|
| `index.html` | The full design system, rendered in the actual brand styling — open it in any browser |
| `assets/tokens.css` | Brand colors & type as CSS custom properties — drop into any web project |
| `assets/tokens.json` | The same tokens as structured data for designers / tooling |
| `assets/cross.svg` | The square cross mark, standalone |

---

## The palette

| Name | Hex | Use |
|------|-----|-----|
| Cathedral Blue | `#1F4E79` | Headers, links, primary buttons |
| Liturgical Gold | `#C8A24A` | Accents, rules, badges (sparingly) |
| Charcoal | `#2B2B2B` | Body text, icons |
| Warm Ivory | `#F7F4EF` | Backgrounds, section blocks |
| Slate Gray | `#6B7280` | Captions, metadata |
| Deep Green | `#2F5D50` | Seasonal / stewardship accents |

## Typography

- **Display & emphasis:** Cormorant Garamond (web) / Georgia (print & Word)
- **Body & UI:** Source Sans 3 (web) / Calibri (print & Word)
- Headings in **sentence case**, never all-caps. Body 16–18px, line height 1.5–1.7.

## Principles

1. **Reverent, not stiff** — gravitas without coldness; welcome without dilution.
2. **Tradition with a capital T** — name Scripture and the historic faith plainly.
3. **Restraint is the aesthetic** — white space, one accent at a time, clean serifs.
4. **Plain, active words** — "Plan your visit," not "Submit."

---

## Using this with Claude Design

Paste this token block at the top of any Claude Design request so artifacts come out on-brand:

```
COLORS
Cathedral Blue #1F4E79 — headers, links, primary buttons
Liturgical Gold #C8A24A — accents, rules, badges (sparingly)
Charcoal       #2B2B2B — body text
Warm Ivory     #F7F4EF — backgrounds
Slate Gray     #6B7280 — captions, metadata
Deep Green     #2F5D50 — seasonal / stewardship accents

TYPE
Display/emphasis: Cormorant Garamond (web) / Georgia (print)
Body/UI: Source Sans 3 (web) / Calibri (print)
Headings sentence case, never all-caps. Body 16–18px, line height 1.5–1.7.

FEEL
Anglo-orthodox, reverent, restrained. Blue + ivory carry; gold accents only.
Square cross as a quiet mark. No teal/pink, no gradients, no "vibrant."
```

---

## Publishing the live page (GitHub Pages)

After you push this repo to GitHub:

1. Go to the repo's **Settings → Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Select the `main` branch and `/ (root)` folder, then **Save**.
4. After a minute, your spec is live at `https://YOUR-USERNAME.github.io/sjt-design-system/`.

(Update the link at the top of this README with your username.)

---

*Saint John's Episcopal Church · 4200 S. Atlanta Pl., Tulsa, OK 74105*
