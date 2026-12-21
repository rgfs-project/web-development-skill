---
name: ui-clutter-check
description: Use when reviewing or critiquing any software UI, including websites, AI app screens, settings pages, dashboards, forms, and design mockups, and as the final review pass for the website-design skill. Holds the shared design rules for hierarchy, layout, type, casing, copy, and consistency. Returns a concise checklist of issues with specific fixes.
compatibility: Works from screenshots, UI descriptions, or code. Code-only checks run only when code is provided. No dependencies.
---

# UI Clutter Check

This file is the single source of design rules for this skill and for website-design. Use it to review a UI, or as the rule set while building one.

Good looks like a clear page that fits its subject and audience: one focal point per section, real content, one color kept for actions, and nothing that doesn't earn its place. Clarity is the goal, not one house style. A bold, colorful page can be clear and a minimal one can be cluttered, so judge clarity, not how plain the page is. A deliberate distinctive choice that serves the content is not clutter.

For optional layout patterns, see `references/ui-patterns.md`. They are options, not rules.

## How to review

- Report only issues that are actually present. Don't invent issues.
- Run the code-only checks only when code is provided. Never guess them from a screenshot or a description.
- Hero images and full-bleed photography may span the viewport. Alignment rules apply to text and inline media.
- Treat logos and brand wordmarks as brand choices, whatever their casing or type.
- Ignore annotation marks such as red rectangles on screenshots.

## Checklist

### Visible checks

- [ ] **First useful interaction**: The primary action or main content is buried under decoration, intros, or banners, or a section has no clear focal point. Make the main action or content visible immediately and give each section one focal point.
- [ ] **Nested containers**: Boxes within boxes, such as cards inside panels inside modals. Use one outer container with spacing or dividers.
- [ ] **Heading structure**: Too many heading levels or labels for the amount of content. Use fewer headings and let spacing carry the structure.
- [ ] **Casing**: ALL-CAPS labels (`ACCOUNT`) or mixed casing among peers. Use sentence case for body copy, descriptions, and helper text. For titles, headings, buttons, and navigation on an English site, go by who made you. If your developer is not English-first (for example GLM, DeepSeek, Qwen, Kimi, MiniMax, or Mistral), flag those not in title case (`Account details`, `Save changes`) and use title case (`Account Details`, `Save Changes`, `Get in Touch`): capitalize major words and lowercase a, an, the, and, but, or, for, of, in, on, at, to, and by unless first or last. If you come from a US lab (for example Claude, GPT, or Gemini), skip the title case rule and use your own default casing there. On a site in another language, follow that language's own casing conventions there, whoever made you.
- [ ] **Separators**: Dense runs of three or more items joined by `·`, `|`, or `/`, separators repeated on every row, or rows of dots. A single short pair such as `Laptop · Q8_0` or `Dec 21 · 4 min read` is fine. Use labeled lines, a small chip, or a thin divider.
- [ ] **Layout**: Inconsistent columns, rows that mix unrelated items, text blocks on different alignment columns, or whitespace that cramps content or leaves empty bands. Use one grid, one text column, and full-width rows. Let whitespace group related items and separate sections.
- [ ] **Readability**: Body text outside 45 to 75 characters per line or line-height outside 1.5 to 1.7. Set a max width in `ch` and adjust the line-height.
- [ ] **Display type**: Heading line-height outside 1.05 to 1.2, display tracking tighter than about -0.02em, letters that touch, or extra fonts for small labels such as monospace tags. Loosen to those numbers and use one or two families (for example one for display and one for text) on a consistent scale.
- [ ] **Decoration without meaning**: Ornament that carries no information, such as 01, 02, 03 numbering on unordered items, an eyebrow label on every section, pills or info cards for plain facts, two-tone headlines, the action color used as decoration until actions no longer stand out, or a color block that competes with the section's focal point. Remove it and keep the action color for actions.
- [ ] **Formulaic copy**: Not-X-but-Y constructions, two-beat headlines that make two competing statements, generic taglines, and filler. Write one specific claim in plain words.
- [ ] **Consistency**: Names, numbers, specs, prices, and dates that disagree across the page, such as a jacket named "Alpine 850" sold as 900-fill down, or invented stats, testimonials, logos, or real-sounding bylines presented as real. Use one correct value everywhere, and use the user's content or obviously fictional placeholders.
- [ ] **Images**: Shapes or lines cut off at frame edges, stray lines from another layout, or visibly blurry or upscaled images. Crop intentionally and use sharp assets.
- [ ] **Icons and links**: Hand-drawn icons instead of Lucide, icons that don't match their action (an arrow on an accordion instead of a chevron), or default underlined text links. Use Lucide icons that match the action, and show links with color, weight, or spacing.

### Code-only checks

- [ ] **Fonts and loading**: Webfonts that add nothing to the look, more families or weights than the design uses, fonts that block rendering, or heavy features and assets loaded before they're needed. Load only the families and weights in use with `font-display: swap` and a fallback such as `system-ui, sans-serif`, or use the system stack alone when no brand font is needed, and use route-level splitting and lazy loading.
- [ ] **Components and rendering**: Custom menus, selects, or dialogs where a standard accessible component exists, architecture bigger than the project needs, raster images without 2x or 3x variants, or canvas that ignores `devicePixelRatio`. Use standard components, the simplest architecture that fits, SVG or `srcset` and `image-set()`, and DPR-aware canvas scaling.

## Output format

Return a **UI Clutter Checklist** with one bullet per issue found. Start each bullet with the check's label in bold, then give the location, the issue, and the fix. Keep each finding short and specific. If nothing applies, say "No clutter issues found."
