---
name: vibeking-lovable-cursor-fix
description: Fix SEO, technical health and AI visibility problems in a website you build yourself with Lovable, Cursor, Claude Code or another AI coding tool - one finding at a time, in your own code, with a check afterwards. Works with a Vibeking account (tasks and fix plans through the Vibeking MCP) or without one (findings from the free Vibeking SEO check). Use when the user wants to fix a finding from Vibeking or an SEO check in their own codebase, or asks why their Lovable or React site is empty for Google or AI.
license: MIT
---

# Fix website findings in your own code

Goal: turn one finding into one small, verified change in the user's own codebase. Answer in the user's language.

## 1. Get the finding

Pick the route that applies:

- **Vibeking connected (MCP)**: call `get_portfolio`, then `list_tasks` for the site. Pick one open task with the user, read its steps with `get_fix_plan`.
- **No account**: ask the user to run the free quick check of their homepage at https://vibekingdevelopment.com/en/seo-check (Dutch: /seo-check; no account needed) and paste one finding with its fix text. Work only from what they paste. A free account gives the full scan of all pages.

If the user names several findings, list them and do one at a time.

## 2. Look before changing

- Find where the finding lives in the code: page component, layout, head or meta handling, `public/robots.txt`, sitemap, routing, build config.
- Say in one or two sentences what is wrong and which files you will change. Change nothing outside that.

## 3. Make the change

Common findings and the usual fix:

- **Site empty without JavaScript** (single-page app): the HTML that crawlers and AI bots get has no content. Use the framework's prerendering or server rendering if the project has it; otherwise add static prerendering for the public pages. Keep the existing routes and do not change the hosting setup without the user's yes.
- **Title or meta description missing, duplicate or too long**: one unique title (about 50 to 60 characters) and description (about 120 to 160) per public page, set where the project already manages the head.
- **Canonical or noindex wrong**: one canonical per page to its own preferred URL; noindex only on pages the user wants out of search.
- **robots.txt or sitemap**: robots.txt must not block public pages or the AI search bots the user wants; list the sitemap URL in it. The sitemap lists only public, indexable URLs.
- **Structured data**: JSON-LD that matches what is visible on the page (Organization, LocalBusiness, Product, FAQPage). Never mark up content that is not on the page.
- **llms.txt**: a short Markdown file at the site root with what the site is and links to the key pages.
- **Answer to a question AI engines miss**: a short answer block on the page that should answer it, with facts the user confirms. Never invent prices, claims or reviews.

Keep each change small. Do not rename routes, remove pages or change design unless the finding needs it and the user agrees.

## 4. Check

- Build or preview the site and confirm it still works.
- Check the result the way a crawler sees it: fetch the page HTML without JavaScript (for example `curl` the URL) and confirm the title, description, content or markup is there.
- **Vibeking connected**: after the user has published, call `recheck_task` for the task and report fixed, improved, not_fixed or no_verdict. AI answer gaps cannot be rechecked; they show in the next weekly measurement.
- **No account**: suggest running the free check again after publishing.

## Rules

- One finding, one change, one check. Then ask before the next.
- Only facts from the user or the site in any text you add.
- Do not publish or deploy for the user unless they ask.
- Never paste secrets or API keys into code or prompts.
