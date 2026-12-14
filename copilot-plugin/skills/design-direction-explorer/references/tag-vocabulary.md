# Tag vocabulary

The library tags websites with a controlled vocabulary of kebab-case slugs. Use only these slugs in the `tags` filter of `search_websites`. `list_tags` returns the same slugs with the number of websites that carry each one (pass `facet` or `category` to narrow the counts).

Industry lives in `category` (`list_categories`), not in tags. Font families come from typography tokens, not from tags.

## Style tags (18)

The overall visual direction of a site.

| Slug | Meaning |
| ---- | ------- |
| `dark-mode` | The default page background is dark (near-black or deep navy) across the site, not just one hero band. |
| `minimal` | Few elements, generous whitespace, restrained color and ornament; content carries the page. |
| `editorial` | Magazine-like typography-led layout: strong headline hierarchy, columns, long-form reading rhythm. |
| `corporate` | Conservative enterprise look: structured grids, brand-blue/neutral palette, stock or product photography, institutional tone. |
| `monochrome` | Essentially black, white and grays; any accent color is rare and small. |
| `cinematic` | Large full-bleed photography or video dominates; immersive, image-first storytelling. |
| `playful` | Friendly and fun: bright accents, rounded or bouncy shapes, mascots, casual copy. |
| `vibrant` | Several saturated colors used boldly across large surfaces. |
| `luxury` | Premium, refined feel: elegant serif or thin type, muted or gold palette, generous spacing, high-end imagery. |
| `technical` | Developer or engineering aesthetic: monospace type, terminal/code motifs, grid lines, blueprint details. |
| `gradient` | Color gradients (mesh, aurora, glowing blends) are a defining visual element, not an incidental button fill. |
| `glassmorphism` | Frosted, translucent panels with background blur are a defining visual element. |
| `brutalist` | Raw, deliberately unpolished: heavy borders, hard offset shadows, clashing type, exposed structure. |
| `illustrated` | Custom illustrations or hand-drawn artwork are a primary visual element. |
| `pastel` | Soft, light, low-saturation colors dominate the palette. |
| `vintage` | Old-fashioned look: period or traditional serif type, archival or scanned photos, print-era layouts, aged-paper colors. |
| `rugged` | Tough outdoor look: heavy condensed headlines, earthy palette with one signal color, real adventure or field photography. |
| `organic` | Warm, natural and handmade feel: earthy or soft natural palette, natural materials and textures, wholesome product photography. |

## Trait tags (22)

A concrete design feature that you can check on the page.

| Slug | Meaning |
| ---- | ------- |
| `pill-buttons` | Primary buttons are fully rounded pills. |
| `rounded` | Cards, inputs and containers use large corner radii (about 12px or more). |
| `sharp-corners` | Corners are square or nearly square (radius 2px or less) throughout. |
| `serif-headings` | Headings are set in a serif typeface. |
| `flat` | No or almost no shadows, depth or texture; surfaces are flat fills. |
| `dense` | Information-dense portal or dashboard layout: many links, small type, tight spacing. |
| `material` | Built on Google Material Design (2 or 3). |
| `fluent` | Built on Microsoft Fluent Design. |
| `cjk` | The primary content is Chinese, Japanese or Korean. |
| `bold-type` | Oversized display type is the main visual of the page; the headline itself carries the hero, not an image. |
| `monospace-type` | Headings or body text are set in a monospace typeface, not only code samples. |
| `condensed-type` | Headings are set in a condensed, compressed or narrow typeface. |
| `uppercase-labels` | Navigation, labels or buttons are set in small all-caps type with wide letter spacing. |
| `bento-grid` | Features or content are shown as a bento grid: cards of mixed sizes packed into one grid. |
| `visible-grid` | Thin visible rules (1px borders, column lines) divide the layout into a visible grid. |
| `full-bleed-imagery` | Real photography or video runs edge to edge as the hero or as main section backgrounds. |
| `hard-shadows` | Shadows are solid, offset and unblurred (blur 0), a neo-brutalist detail. |
| `soft-shadows` | Cards and panels float on large, blurred, low-opacity shadows. |
| `grain-texture` | Surfaces or images carry visible grain, noise, paper or print texture. |
| `outlined-buttons` | Primary or most buttons are outlined (border only, no fill). |
| `3d-renders` | 3D-rendered objects, scenes or product models are a primary visual element. |
| `rtl` | The primary content is in a right-to-left script (Arabic, Hebrew, Persian, Urdu). |
