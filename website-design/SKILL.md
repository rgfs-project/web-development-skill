---
name: website-design
description: Use when designing or building a website from scratch, including storefronts, blogs, landing pages, marketing sites, product pages, dashboards, and multi-page sites. Picks a stack (React with TypeScript, Astro, or HTML, CSS, and JavaScript), aims for a clear Apple-product-page look, follows the design rules in the ui-clutter-check skill, and runs that skill as a final review. Returns a short design summary and the website code.
compatibility: Works from a written brief. Can produce HTML/CSS/JavaScript, Astro, or React/TypeScript code. Uses the ui-clutter-check skill for its design rules. No dependencies.
---

# Website Design

Use this skill to turn a written brief into a website from scratch. Support single-page and multi-page sites. Ask only for details that materially change the result: website type, purpose, content, brand, required pages, and stack preference. If the brief is clear, make reasonable choices and proceed.

## Target look

- Aim for the clarity of an Apple product page: one idea per section, confident type, and the product or content doing the talking.
- Use real content and real images: the user's copy and photos where given, specific copy and clearly marked placeholders where not. No lorem ipsum or invented stats.
- Use one accent color on a neutral base, saved for actions and the occasional highlight.
- Give each section one clear focal point, such as a headline, an image, or a primary action.
- Leave comfortable whitespace that groups content, without empty bands that split it apart.
- Write specific copy that says what the thing is and does, in plain words.
- Make one distinctive visual choice per page that fits the brand, such as a full-bleed color field, an oversized product photo, or an unusual layout. One, done well.

## Choose the stack

- Use React with TypeScript for interactive, app-like websites.
- Use Astro for content-focused or multi-page sites that benefit from static generation.
- Use HTML, CSS, and JavaScript for simple static sites.
- Use CSS for styling and standard, established libraries for routing, accessible components, and data fetching when needed.
- Do not add a framework or library without a project need.

## Before you build

Start the summary with a short plan:

- Name the audience and describe the look a hired designer would give the site in one sentence, before choosing colors or fonts.
- Match each section's format to its content, such as a sentence, list, table, timeline, photo, or grid, and say why. Reserve divided tables for at least four rows of label-value data and cards for items people need to compare side by side.
- Do not copy layouts, section order, or components from earlier pages in the same conversation unless the brief asks for them.
- Keep headlines consistent in voice but vary their structure, avoiding repeated formulas.
- Use the current year. Do not invent people, credentials, counts, or quotes, and label placeholders clearly.

## Design rules

- Casing for titles, headings, buttons, and navigation on an English site depends on who made you. On a site in another language, follow that language's own casing conventions there, whoever made you. If your developer is not English-first (for example GLM, DeepSeek, Qwen, Kimi, MiniMax, or Mistral), use title case there (`Account Details`, `Save Changes`, `Get in Touch`): capitalize major words and lowercase a, an, the, and, but, or, for, of, in, on, at, to, and by unless first or last. If you come from a US lab (for example Claude, GPT, or Gemini), skip the title case rule and use your own default casing there. Everyone: no ALL-CAPS labels (`ACCOUNT`), no mixed casing among peers, and sentence case for body copy, descriptions, and helper text. Treat logos and brand wordmarks as brand choices.
- Use high-DPI assets and rendering: prefer SVG, provide 2x or 3x raster variants with `srcset` and `image-set()`, and scale canvas for `devicePixelRatio`.
- Use `01`, `02`, `03` numbering only when sequence or order carries meaning. Do not use it as decoration on unordered items.

The design rules live in the ui-clutter-check skill, so the two skills never drift apart. Load that skill before you design, or read `../ui-clutter-check/SKILL.md` when working from this repo, and follow its checklist while you build. Its optional patterns are in `../ui-clutter-check/references/ui-patterns.md`.

When the page is done, run ui-clutter-check on it as a final review pass, code-only checks included, and fix everything it flags before you return.

After that review, verify that every fact on the page agrees with every other fact: names, prices, dates, weekdays, times, and descriptions.

## Output

Return a short design summary, then the website code or files. The summary covers the website type, chosen stack, page structure, the page's one distinctive choice, and anything the final review pass caught and fixed. Produce the smallest complete implementation that satisfies the brief.
