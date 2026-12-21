---
name: ui-clutter-check
description: Use when reviewing or critiquing any software UI, including AI app screens, settings pages, dashboards, forms, and design mockups. Checks for nested boxes or cards, inconsistent capitalization, excessive subheaders, punctuation or dot separators, first useful interaction, system fonts, standard components, progressive loading, right-sized complexity, grid, rows, dead space, tight display tracking, high-DPI rendering, and editorial patterns. Returns a concise critique checklist with specific fixes.
compatibility: Works from screenshots, UI descriptions, or code. No dependencies.
---

# UI Clutter Check

Use this skill for design critique focused on visual clutter, hierarchy, and first useful interaction.

For observed UI and formatting patterns on product pages, see `references/ui-patterns.md`. Treat those patterns as context, not as clutter issues by themselves.

## Review checklist

Check each item and report only issues that are actually present:

- [ ] **Nested containers**: Look for boxes within boxes, such as cards inside panels inside modals. Prefer one outer container with spacing or dividers.
- [ ] **Inconsistent capitalization**: Look for ALL-CAPS labels or title case in UI text such as `ACCOUNT`, `Account Details`, or `Save Changes`. Prefer sentence case for titles, headings, buttons, and labels. Sentence case still capitalizes the first word and proper nouns.
- [ ] **Excessive subheaders**: Look for competing heading levels that fragment a simple page. Prefer fewer headings, with spacing or dividers for structure.
- [ ] **Punctuation or dot separators**: Look for metadata separated by `.`, `|`, `·`, or long rows of dots. Prefer labeled lines, small chips, or a thin divider.
- [ ] **First useful interaction**: Look for designs that prioritize visual polish before the main action. Recommend making the primary action or content available immediately.
- [ ] **Unnecessary webfonts**: Look for downloaded webfonts when system fonts would work. Prefer system font stacks.
- [ ] **Custom components**: Look for custom UI where an established accessible library would be simpler. Prefer standard components.
- [ ] **Progressive loading**: Look for heavy features or assets loaded before they are needed. Recommend route-level splitting and lazy loading.
- [ ] **Right-sized complexity**: Look for advanced architecture proposed without scale needs. Recommend simpler approaches unless constraints require more.
- [ ] **Grid and alignment**: Look for inconsistent columns, alignment, or spacing. Recommend a consistent grid with clear rows and columns.
- [ ] **Row structure**: Look for content that lacks clear row grouping or mixes unrelated elements in one row. Recommend full-width rows with consistent alignment.
- [ ] **Dead space**: Look for missing or excessive whitespace that either cramps the layout or fragments it. Recommend intentional whitespace to separate sections and reduce clutter.
- [ ] **Tight display tracking**: Look for large headlines with letter spacing so tight that adjacent letters merge or touch. Recommend looser tracking while preserving the intended display style.
- [ ] **Editorial alignment**: Look for titles, intros, media, body copy, and footers aligned to different columns. Prefer one consistent alignment column.
- [ ] **Illustration cropping**: Look for shapes or lines cut off at the frame edges or stray lines from another layout. Recommend intentional cropping.
- [ ] **Formulaic copy**: Look for not-X-but-Y constructions and generic taglines. Recommend natural copy.
- [ ] **Placeholder metadata**: Look for real-sounding names in placeholder bylines. Recommend obviously fictional names and details.
- [ ] **Meaningless numbering**: Look for 01, 02, 03 labels on unordered items. Prefer divider lines and headings without numbering.
- [ ] **Extra font switches**: Look for monospace or other fonts used only for tiny labels. Prefer system fonts and a consistent type scale.
- [ ] **Repeated eyebrow labels**: Look for small section labels on every section. Prefer fewer labels and clearer headings.
- [ ] **Two-beat headlines**: Look for headlines split into two competing statements. Prefer one clear headline.
- [ ] **Squeezed heading spacing**: Look for headings with cramped letter or line spacing. Recommend looser spacing.
- [ ] **Loud accent sections**: Look for full-width accent backgrounds that overpower an otherwise restrained page. Recommend restrained accent use.
- [ ] **High-DPI rendering**: Look for blurry or upscaled raster assets, missing density variants, or canvas content that ignores `devicePixelRatio`. Recommend SVG, 2x or 3x assets with `srcset` or CSS `image-set()`, and DPR-aware canvas scaling.
- [ ] **Cramped text**: Look for body copy with tight line spacing or overly long lines that make reading uncomfortable. Recommend comfortable line length and line spacing.
- [ ] **Underlined text**: Look for default underlined text links. Recommend using color, weight, or spacing to indicate links instead.

## Output format

Return a **UI Clutter Checklist** with one bullet per applicable issue. Use the issue labels from the review checklist and include the location, issue, and fix for each. Keep each finding specific and concise. Do not invent issues. If none apply, say "No clutter issues found." Ignore annotation marks such as red rectangles when reviewing screenshots. Treat logos and brand wordmarks as intentional brand choices.
