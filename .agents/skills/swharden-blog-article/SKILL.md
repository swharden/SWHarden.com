---
name: swharden-blog-article
description: Research, plan, and draft a new first-person technical article for SWHarden.com in the site's Hugo format and established voice.
---

# Write a SWHarden.com article

Use this skill when asked to create a new article from scratch for this repository. Work from the author's topic, notes, project files, code, photos, and measurements. Produce a publishable Markdown draft and any requested supporting assets; do not claim the author performed work unless the supplied material supports that claim.

## Learn the site before drafting

1. Read the root `AGENTS.md`, `README.md`, and `config.toml`.
2. Inspect several relevant posts in `content/blog/`, prioritizing posts from the last three years and posts on the same subject. Do not copy their text; use them to match structure, formatting, and level of detail.
3. Check the Hugo templates under `layouts/` when output behavior or metadata conventions are unclear. Posts are Hugo Markdown content. Hugo 0.111.3 is used by the blog deployment workflow.
4. Inspect project files and any existing article assets before asking the user for facts already available in the repository.

## Establish the facts

- Identify the intended reader, the practical question the article answers, the key result, and the scope of the article.
- Use supplied source material and project artifacts as the ground truth for personal claims, measurements, parts used, code behavior, and results.
- If an important personal fact is missing, leave a clearly marked concise placeholder or ask the author. Never make up anecdotes, experiments, photos, test results, opinions, or project links in the author's voice.
- Verify technical details that are uncertain or likely to change. Prefer primary sources such as datasheets, official documentation, and the project's own source. Link claims near where they are used, then collect useful further reading in a Resources section at the end of the article.
- State assumptions, known caveats, failure modes, and version constraints. Keep observations distinct from established facts.
- Provide runnable code that matches the stated language, platform, dependencies, and versions. Explain what readers must customize, especially credentials, hardware connections, paths, and destructive commands. Do not include real secrets.

## Match the recent voice

- Use only straight ASCII apostrophes and quotation marks (`'` and `"`) in article text. Never use curly single or double quotation marks.
- Never use em dashes; use a hyphen (`-`) instead.

Recent articles are practical first-person technical tutorials and project writeups. They usually:

- Open with a bold, direct summary of the result or central claim, then explain why the author explored it and what the reader will learn.
- Use first person for genuine experience and judgment ("I found...", "I use..."), with a conversational, curious, matter-of-fact tone. A little dry humor is natural when it fits; avoid sales language, hype, and generic motivational introductions.
- Give readers enough detail to reproduce or understand the work: concrete parts, commands, wiring, setup, code, screenshots, diagrams, and links to full source where available.
- Break a long tutorial into descriptive `##` sections. Add compact lists or numbered steps when they make a procedure easier to follow. Explain code before or after it rather than leaving a large unexplained block.
- Describe tradeoffs and limitations candidly, including what has not been tested. Connect the article to relevant earlier posts or projects where useful.
- End with a `## Resources` section of relevant further reading. Do not add a forced conclusion or boilerplate.

Lead paragraphs in sampled posts frequently use bold emphasis. Use it selectively for the central point and important section takeaways; do not bold whole paragraphs or every other sentence. Favor precise, plain language and varied sentence lengths. Retain the author's technical specificity without reproducing typos or unclear phrasing from older content.

## Create the Hugo post

- Put the post at `content/blog/YYYY-MM-DD-short-descriptive-slug.md` using the intended publication date. Ask or use the date supplied by the author; do not silently choose a publication date when it matters.
- Use YAML front matter with `title`, `description`, `Date`, and `tags`. Match the existing capitalization of `Date`. Prefer the site's established tags: `graphics`, `csharp`, `git`, `github`, `JavaScript`, `circuit`, `microcontroller`, `ai`, `python`, `hugo`, `amateur radio`, `blazor`, `maui`, `qrss`, `php`, `science`, `diyECG`, and `med`. Create a new tag only when none of these accurately fits the article and a distinct topic tag is strictly necessary. Preserve the established spelling and capitalization. Add `featured_image` only when there is a real appropriate image, using the established absolute URL style.

```yaml
---
title: Clear, Specific Article Title
description: One-sentence summary of what readers will learn or build
Date: YYYY-MM-DD HH:MM:SS
tags: ["topic", "technology"]
---
```

- Use a short, descriptive, lowercase slug. Check for an existing path before creating the file.
- Store article images and downloadable assets in `static/YYYY/MM/DD/` matching the post date. Existing posts commonly embed images using full `https://swharden.com/static/...` URLs and HTML anchors around images for a full-size view. Use the exact asset paths that exist; do not fabricate them. Add useful alt text when using Markdown image syntax.
- Use fenced code blocks with language identifiers (`csharp`/`cs`, `python`, `sh`, `ps1`, `cpp`, etc.). Prefer Markdown headings and lists. Raw HTML is supported by Hugo's Goldmark configuration when the layout genuinely needs it, such as linked responsive image layouts.
- Link to an existing GitHub repository or demo only when it is known and relevant. A source repository is common for projects but is not mandatory.

## Add the Resources section

Every article should end with `## Resources`, after the article's main content. Find and include relevant links in both of these groups when available:

- **Authoritative references:** primary sources that support or deepen the article, such as official documentation, standards, datasheets, original research, or the maintainer's project page.
- **Related work:** articles or project writeups from other sites that discuss the same topic or describe a similar build, experiment, or technique.

Search the web when needed to find useful resources. Open each candidate page and confirm it exists, is accessible, and actually supports the description you give it. Prefer primary sources for technical facts; use independent related work to show another implementation or perspective. Choose a small set of high-value links rather than padding the list, and give each a concise description explaining its relevance. Do not invent links, cite search-result pages, or treat the author's own article or repository as an external related-work item. If a category has no genuinely relevant result, omit that category rather than adding a weak link; still include the `## Resources` heading with the useful material found.

## Draft and deliver

1. Create a focused outline that answers the reader's question in a sensible order. For hands-on pieces, this is often: result/context, requirements or theory, setup, implementation, observed result, and limitations. Plan a final `## Resources` section for verified authoritative references and relevant work from other sites. Adapt the main sections to the subject instead of forcing a fixed structure.
2. Write the complete article in the author's voice using only supported first-person details. Include enough context for readers to reproduce the result, while keeping background that does not serve the article short.
3. Review titles and description for accuracy and clarity; ensure the opening states the main takeaway; check links, code fences, heading hierarchy, and front matter; remove unsupported claims and placeholders that can be resolved from repository sources.
4. Save the Markdown file in the correct location. If a key author-only detail remains unknown, flag it clearly in the delivery note so the author can fill it in. Summarize the created file and any unresolved factual inputs.

Do not publish, deploy, or commit unless separately requested. Do not run tests or a site build unless the user asks for verification.
