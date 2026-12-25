# Pliego · reading modes, advertising and subscription tiers on SYX

### [View the demo →](https://pizarradas.github.io/pliego/)

Front page and article of a fictional general-interest newspaper with seven reading
modes, each in light and dark. The HTML is the same in every mode: the mode lives in
`<html data-lectura="…">` and the appearance in `<html data-theme="…">`, the same
convention SYX uses for its dark theme.

The site, its class names and its modes are in Spanish. Mode and tier names are kept
as they appear in the code, with an English gloss where they are introduced.

## Structure

```
index.html                   front page
articulo.html                article (NewsArticle in JSON-LD)
css/pliego.css               reading contract (--pliego-* tokens) and layout, mobile first
css/lectura/diario.css       default mode
css/lectura/facil.css        easy reading
css/lectura/reportaje.css    long-form feature
css/lectura/edicion.css      premium
css/lectura/expres.css       quick scanning
css/lectura/contexto.css     background before the story
css/lectura/escucha.css      read aloud (Mecenas only)
css/pliego-adaptaciones.css  print, higher contrast and data saving
css/pliego-publicidad.css    ad map and tier ladder
css/pliego-planes.css        subscription page
css/pliego-acabados.css      finishes per tier
css/pliego-demo.css          demo bar (tier, mode, theme, map)
suscripcion.html             tiers, format comparison and commitments
img/pub/                     creatives from fictional advertisers
auditoria/                   detailed audit (see AUDITORIA.md)
js/pliego-lectura.js         writes data-lectura / data-theme, reading progress, actions
syx/                         compiled example-01 theme and fonts from SYX v5.0.0
img/                         illustrations generated for the demo
```

## How it works

1. **SYX provides the vocabulary.** Buttons, tags, radios, breadcrumbs, progress
   bar, table, figures, avatars and disclosures are untouched `atom-*` and `mol-*`.
   The app doesn't restyle any SYX class (`syx-scan`: 0 high or medium findings).
2. **`pliego.css` defines the contract.** Around a hundred `--pliego-*` tokens that
   read `--semantic-*`: papers and inks, families, scale, measure, image, grids with
   named areas, named article lines and visibility switches. No rule has a
   hard-coded colour or font family.
3. **Each mode rewrites two layers and nothing else.**
   - `--semantic-*`: palette, families and radii. This changes the SYX atoms too
     (a button, a tag or the progress bar adopt the mode without a line of
     custom CSS).
   - `--pliego-*`: measure, grid, image ratio and filter, what is shown.
   - A few structural rules, always in `@layer syx.app`.
4. **Dark without duplication.** Each mode colour is declared once with
   `light-dark(light, dark)`. SYX already sets `color-scheme` in its three states
   (system, `data-theme="light"`, `data-theme="dark"`), so the same token resolves
   correctly in all three. Only what isn't a colour (Edición's image filter)
   repeats the three-block pattern.

## Brand minimums

So that the modes don't look like different newspapers, they all share:

- **Three colour constants** in `css/pliego.css`, in light and dark: paper
  (*papel*), ink (*tinta*) and sealing-wax red (*lacre*). The whole SYX semantic
  palette derives from them with relative colour
  (`oklch(from var(--pliego-lacre-claro) …)`). A mode can only shift lightness or
  chroma by a few tenths; the "highlighter" in Exprés and the "gold" in Mecenas come
  from the wax red, they are not new colours.
- **A single family: Roboto Serif.** Four axes (width 50–150, optical size 8–144,
  weight 100–900, grade −50–100) plus italic. Each role (headline, text, interface,
  data, masthead) has its own voice through `--pliego-<rol>-ancho` and
  `--pliego-<rol>-ejes` tokens; SYX inherits it in buttons, tags and forms.
- **The grade axis compensates for dark mode**: −35 in dark, so that light ink
  doesn't look heavier and text doesn't reflow when the theme changes.
- **The "Pliego" masthead** is set the same way in every mode.

## The modes

| Mode | Colour on top of the minimums | Roboto Serif voice |
|---|---|---|
| Diario (daily) | as is | headline 640 / width 92%, neutral text |
| Fácil (easy) | blacker ink, darker wax red (AAA), slate in dark | everything wider (104–106%), grade +25, optical size 14 |
| Reportaje (feature) | cinema paper in dark | headline 300 at optical size 144 |
| Edición (edition) | paper with more body, bluer ink | headline 420 / width 72% / optical 144, letterspaced capitals |
| Exprés (express) | paper with no colour temperature, highlighter from the wax red | headline 700 / width 60%, text 82% |
| Contexto (context) | context blocks on the soft tone of the wax red | headline 560 / width 96% |
| Escucha (listen, Mecenas only) | accent in Mecenas gold | text 1.31 rem, optical 18, line height 1.7 |

**Contexto** switches the body and chapters to `display: contents` so that key points,
timeline, data, disclosures and notes move to the top with `order`; it opens the
disclosures, spells out acronyms and marks each `<dfn>`.

**Escucha** only applies with `data-cuota="mecenas"`. On any other tier you see the
Diario edition with an unlock card. The player uses the browser's speech synthesis
(`speechSynthesis`, es-ES voice), reads the headline, standfirst, chapters, paragraphs
and quotes, highlights the paragraph being read and dims the rest, skips between
chapters, changes speed and integrates with the system controls (Media Session).
Durations are calculated for the worst case, at 140 words per minute. The front page
becomes a listening list.

## Automatic adaptations

No button needed, the reader's system asks for them: `@media print` (article only,
disclosures open, no ads or controls), `prefers-contrast: more` (stronger ink and
rules, grade +40, underlined links) and `prefers-reduced-data` (no illustrations or
ad creatives).

## Finishes per tier (`css/pliego-acabados.css`)

`--pliego-nivel` (0 Abierto · 1 Lector · 2 Habitual · 3 Mecenas; that is open, reader,
regular and patron) uses `calc()` to scale the space between blocks, the line height
and the tightness of headlines. On top of that, each step adds its own features:

- **Lector:** subscription line next to the date, block rules in wax red.
- **Habitual:** drop cap (Diario and Edición), fine 0.75 px rule, block titles and
  "Lo más leído" (most read) numbers in display italic.
- **Mecenas:** expanded masthead (width 145%), gold derived from the wax red in rules,
  drop cap and progress bar, paper grain, fleurons, captions in italic.

Fácil gets nothing that reduces legibility (no drop cap, grain or italics) and Exprés
nothing that reduces density. The full matrix is in the CSS header.

## Advertising and tiers

The tier lives in `<html data-cuota="abierto|lector|habitual|mecenas">`. Each slot
declares in the HTML which tiers it is served to (`data-cuotas`), its format and its
size. The CSS decides what is painted and how intrusive it is, with `--pliego-pub-*`
tokens that read `--semantic-*`, so each reading mode restyles the advertising too.

| Tier | Price | Advertising |
|---|---|---|
| Abierto | €0 | billboard, sticky half page, mid-page billboard, in-read ×2, silent outstream video, closable anchor, skin (≥ 1600 px), native, sponsorship and recommendations |
| Lector | €4.99/month | leaderboard instead of billboard, non-sticky half page, one in-read, native, sponsorship and recommendations |
| Habitual | €8.99/month | only a labelled sponsored piece and section sponsorship |
| Mecenas | €14.99/month | none |

- `data-mapa-pub` shows the map: each slot with its format, size and tiers; the ones
  your tier doesn't receive appear as ghosts.
- A CSS counter in the footer counts only the ads that are painted.
- Space reserved with `width`/`height` and `<source>` per width (no layout shift),
  a "Publicidad" (advertising) label on every slot, `rel="sponsored"`.
- Never: interstitials, pop-ups, video with sound, sticky ads over 30% of the screen
  or without a close button (Better Ads Standards).
- Reading modes are free on every tier.

## Demo bar

A strip in inverted ink above the header, on all three pages: tier, mode, theme and ad
map in one tap. It shares field names with the "Modo de lectura" (reading mode) panel,
so the two stay in sync, and your choices persist as you navigate. It isn't part of the
newspaper: in production, remove `<aside class="pliego-demo">` and its CSS.

## Adding a mode

1. Create `css/lectura/<modo>.css` with a `:root[data-lectura="<modo>"]` block that
   rewrites the `--semantic-*` colours with `light-dark()` and whichever `--pliego-*`
   you need.
2. Add its `.pliego-opcion--<modo>` card to the panel and its name to `MODOS` in
   `js/pliego-lectura.js`.
3. Run `npx syx-scan css index.html articulo.html --tema example-01`.

## Browser requirements

`light-dark()`, OKLCH relative colour, `subgrid`, `:has()`, the Popover API,
`@starting-style` and `::details-content` (the last one only to open the summary
automatically in Fácil mode; without it, the summary is still available as a
disclosure).

Fictional content: people, places and data are invented.
Designed and developed by José Luis Pizarro.
