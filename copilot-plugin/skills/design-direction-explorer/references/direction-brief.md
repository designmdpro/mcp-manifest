# From mood words to library searches

`search_websites` matches literal keywords against name, domain, description and category. It doesn't understand "calm" or "premium" on its own. The library's **tags** carry the controlled design vocabulary, so translate each direction into tags first.

## Procedure

1. Call `list_tags` (optionally with `facet: "style"` or `facet: "trait"`). It returns the controlled vocabulary of kebab-case slugs with website counts. `references/tag-vocabulary.md` defines what each slug means. Style tags describe the overall visual direction; trait tags describe concrete features (shape, type, layout, depth). Industry lives in `category` (`list_categories`), not in tags.
2. Call `list_categories` to get the product categories with counts.
3. For each direction, choose **1–3 tags** whose meaning matches its mood keywords. Use only slugs returned by `list_tags`.
4. Optionally add the user's product `category` so references come from the same field. Leave it out when the direction is meant to borrow from another field.
5. Call `search_websites` with `{ tags, category?, limit: 5, includeTotal: false }`. Tags match with OR, so more tags mean more results, not fewer.
6. If you get no results: drop `category`, then swap tags, then try one `query` keyword taken from the mood (for example `"editorial"`) without `includeTotal`.

## Mood → controlled tag slugs

| Mood words                        | Recommended slugs                                                                         |
| --------------------------------- | ----------------------------------------------------------------------------------------- |
| calm, quiet, focused, minimal     | `minimal`, `monochrome`, `flat`                                                           |
| premium, luxury, refined          | `luxury`, `editorial`, `serif-headings`, `uppercase-labels`, `outlined-buttons`           |
| technical, developer, precise     | `technical`, `dark-mode`, `sharp-corners`, `dense`, `monospace-type`, `visible-grid`      |
| bold, energetic, loud             | `vibrant`, `gradient`, `brutalist`, `bold-type`, `hard-shadows`                           |
| friendly, warm, approachable      | `playful`, `rounded`, `pastel`, `illustrated`, `pill-buttons`                             |
| trustworthy, corporate, financial | `corporate`, `minimal`, `flat`                                                            |
| futuristic, immersive             | `glassmorphism`, `cinematic`, `dark-mode`, `gradient`, `3d-renders`, `full-bleed-imagery` |
| editorial, content-first          | `editorial`, `serif-headings`, `minimal`                                                  |
| structured, data-heavy            | `dense`, `technical`, `sharp-corners`, `fluent`, `material`                               |

Always check counts via `list_tags` (passing `category` if you plan to combine both filters).

## Picking references

- Choose sites whose `previewColors` actually show the direction. Tags describe a site's overall feel, but the palette is what goes on the card.
- Choose references with different palettes across the three directions, so the user sees real alternatives.
- Prefer non-Pro sites (`locked: false`) when two candidates are equally good. Every token of a non-Pro site is available.
- Two references per direction are enough: one for color, and optionally another one for typography.
