---
name: |
  website-design
description: |
  Use when designing or building a website from scratch, including storefronts, blogs, landing pages, marketing sites, product pages, dashboards, and multi-page sites. Clarify the website's purpose and choose an appropriate stack such as React with TypeScript, Astro, HTML/CSS, or JavaScript. Returns website code or a design plan that follows the user's UI rules.
---

# Website Design

Use this skill to turn a written brief into a website from scratch. Support single-page and multi-page sites. Ask only for details that materially change the result: website type, purpose, content, brand, required pages, and stack preference. If the brief is clear, make reasonable choices and proceed.

## Choose the stack

- Use React with TypeScript for interactive, app-like websites.
- Use Astro for content-focused or multi-page sites that benefit from static generation.
- Use HTML, CSS, and JavaScript for simple static sites.
- Use CSS for styling and standard, established libraries for routing, accessible components, and data fetching when needed.
- Do not add a framework or library without a project need.

## Design rules

- Use Lucide icons for web projects. Do not hand-draw icons.
- Use system fonts instead of downloading webfonts when possible.
- Prefer sentence case for titles, headings, buttons, and labels. Capitalize the first word and proper nouns. Treat logos and brand wordmarks as intentional brand choices.
- Avoid nested boxes or cards, ALL-CAPS labels, excessive subheaders, and punctuation or dot separators used as metadata.
- Use consistent grids, clear rows, and intentional whitespace.
- Make the primary action or main content available immediately.
- Keep complexity right-sized and load heavy features or assets only when needed.
- Avoid display tracking so tight that adjacent letters merge or touch.

## Editorial layouts

- Use one consistent alignment column for titles, intros, media, body copy, and footers. Avoid mixing left-aligned and centered columns unless the layout intentionally requires it.
- Crop illustrations intentionally. Keep shapes and lines inside the frame, and avoid stray lines or frames from different layouts.
- Write natural copy. Avoid formulaic contrasts such as "not X, but Y" and generic taglines.
- Use obviously fictional names and details for placeholder bylines and metadata.

For observed UI and formatting patterns, see `references/ui-patterns.md`. Treat them as options, not requirements.

## Output

Return a short design summary and the website code or files. Keep the summary concise: website type, chosen stack, page structure, and key design choices. Produce the smallest complete implementation that satisfies the brief.
