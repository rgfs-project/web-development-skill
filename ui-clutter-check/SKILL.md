---
name: ui-clutter-check
description: Use when reviewing or critiquing any software UI, including AI app screens, settings pages, dashboards, forms, and design mockups. Checks for nested boxes or cards, inconsistent capitalization, excessive subheaders, punctuation or dot separators, first useful interaction, system fonts, standard components, progressive loading, right-sized complexity, grid, rows, dead space, and tight display tracking. Returns a concise critique checklist with specific fixes.
compatibility: Works from screenshots, UI descriptions, or code. No dependencies.
---

# UI Clutter Check

Use this skill for design critique focused on visual clutter, hierarchy, and first useful interaction.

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

## Output format

Return a **UI Clutter Checklist** with one bullet per applicable issue. Use the issue labels from the review checklist and include the location, issue, and fix for each. Keep each finding specific and concise. Do not invent issues. If none apply, say "No clutter issues found." Ignore annotation marks such as red rectangles when reviewing screenshots. Treat logos and brand wordmarks as intentional brand choices.
