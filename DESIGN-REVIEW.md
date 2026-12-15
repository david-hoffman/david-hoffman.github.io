# Why my first draft looks like everyone else’s website

A design review of David P. Hoffman’s site, starting at `c122fe6` • 14 December 2026

At 390 × 844, the old homepage gives me 53 pixels of David’s micrograph before I have to scroll. It gives me the word “useful” in giant terracotta italics, five stretches of bold type in a single paragraph, three actions and two descriptions of David’s field before I can see what he made. A scientist who helped image the inside of frozen cells has a much better opening available.

That’s where I go wrong. I can finish a plausible portfolio layout before I’ve worked out which thing on the page is irreplaceable. Then I treat the layout as fixed and spend the rest of the time making the content fit it. Here’s how I’d catch myself doing that.

## What the criticism actually says

I searched public repositories on GitHub and read designer essays, pattern libraries, implementation guides and an HCI preprint. The network here limits wider web search. This is a selection of published opinions, heavily weighted toward people working with coding agents. Several guides explicitly build on one another. Counting their shared advice as independent votes would overstate the evidence. No visual trait establishes authorship.

**I accept the first answer too readily.** [Donghoon Shin and colleagues](https://github.com/donghoon-io/donghoon-io.github.io/blob/main/assets/pdf/arxiv2026_design-homogenization_paper.pdf) describe how a polished first result can narrow the alternatives someone considers. Their paper examines risks through prior work and tool walkthroughs. It doesn’t measure how often a particular layout occurs. My practical test is to draw a version organized around a different first question. “Who could I hire?” suggests a resume. “How did they do that?” suggests a figure with a route to the paper. Here, both questions deserve an answer in the opening view.

**I guess the wrong job and execute it confidently.** In [Sean C Davis’s example](https://github.com/seancdavis/seancdavis-com/blob/main/www/src/posts/2026-02-12-ai-cant-read-your-thoughts.md), a request for a candy website turned into a shop when the child wanted to report on Halloween candy. I do the same thing when I give every personal site a sales pitch, a feature grid and a conversion button. Write down the destinations before drawing the navigation. A scientist, a hiring manager and a reader arriving from search need different routes through the same material.

**I borrow a whole visual recipe at once.** [F Cary Snyder](https://github.com/fcarysnyder/portfolio/blob/main/src/content/blog/claude-skills-changed-the-way-i-work.mdx#skills-help-you-stop-making-ai-stuff) identifies the recurring font, blue-purple gradient and UX copy combination. [Paul Bakaus’s guesthouse comparison](https://github.com/pbakaus/impeccable#impeccable) shows how easily the alternative becomes a recipe too. Cream paper, an elegant serif and the one italicized word can be just as interchangeable. Try the same opening for an architect, a consultant and a lab. Anything that survives intact has to justify its place. David’s CLEM image and the route to the paper pass easily.

**I keep adding small signals of importance.** [Adrian Krebs](https://github.com/AdrianKrebs/design-slop-cop#patterns) catalogs telltale clusters, including hero font changes, badges, step numbers and statistics banners. His detector has false positives. [Meng To’s pattern library](https://github.com/MengTo/Skills/blob/main/agent-skills/ui/no-ai-design-slop/ARTICLE.md) gives the more useful editorial test. Remove the detail and identify what somebody lost. A figure number that a paragraph refers to is worth protecting. “01 / ABOUT” above “About me” buys no information. A real employment date beats a decorative sequence number.

**I force unrelated things into identical boxes.** [Anthropic’s frontend guidance](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md#design-principles) describes how headings, separators, repeated cards, arrows and animated entrances can turn into automatic punctuation. A five-word post title, a three-sentence summary and a journal citation put different demands on a layout. Let people scan the titles down one edge. Let a methods figure take the width it needs. Use movement when someone manipulates the image. Don’t make them wait for a paragraph to arrive.

**I edit out the person.** The [Humanizer writing guide](https://github.com/blader/humanizer/blob/main/SKILL.md) describes inflated claims, forced groups of three and boldface as decoration. A title like “Oh no, I squished my OTF!” and the aside about a daughter’s Legos tell me more about David than another brand statement could. Keep his sentences, technical terms and jokes. Cut back the typographic commentary around them. Never manufacture testimonials, counts, dates or current job claims to fill an empty slot.

**I stop at the screenshot.** [Together AI’s Hallmark](https://github.com/Nutlope/hallmark#hallmark) separates style habits from failures such as pretend form submissions. [Vercel’s interface guidelines](https://github.com/vercel-labs/web-interface-guidelines#interactions) give more concrete checks for focus, gestures, target sizes and URLs. My screenshot can hide a broken download, a zoom gesture that hijacks scrolling or a dark-mode chart with unreadable axes. A prettier screenshot is a poor excuse for breaking any of those.

## A repair plan for this site

| What I saw in the original | What it costs the reader | What to do instead |
| --- | --- | --- |
| The header, eyebrow, slogan, bold intro and discipline strip all vie to explain the person. | The largest words could belong to almost anyone. | Give David’s name the heading. Set his first-person introduction as one thought. Keep the resume and PDF within reach. |
| A 1600 × 674 micrograph is squeezed into a roughly 522 × 460 window at 1440px. Two stamps, a caption, a research link and a separate control panel surround it. | At the default crop, barely half the field is visible. The caption and paper look unrelated. | Use the natural dark field to frame the image. Link the caption directly to the research. Group the controls and offer help where someone uses them. |
| The same diagonal arrow follows a local jump, a remote link and a submit button. Some render as empty squares in Linux Chromium. | There is no reliable way to infer the action. | Remove decorative arrows. Keep meaningful icons paired with text or accessible names. |
| Project categories, photo labels and numbered stamps repeat the project titles. Uniform padding makes a software example look like a marketing tile. | Readers have to work out what is a caption, a link or a category. | Let the images show the apparatus, the laser and the simulated aberrations. Keep a short, specific label. Show where each project leads. |
| A second set of numbers restarts at 01 inside the writing section. Each entry has two links to the same place. | The numbers imply a reading order. Keyboard users stop twice. | Give each essay one descriptive link. Keep the original one-line jokes and longer explanations. |
| A long abstract and a short paper summary appear one after another on the homepage. | The first pushes the second far away from the section heading. | Keep the summaries available on request, with years, titles and paper links in view. |
| “Research archive” recurs above specific archive names. An article’s back link, category and metadata repeat context. | Navigation takes up the space a reader came for. | Start with the title and useful context. Align the heading and reading column. Keep real dates, citation fields, plots and cross-references. |

### The tradeoff I made

I considered showing the entire panorama above the introduction. That would preserve both edges of the field, but the subject would be tiny on a phone. The new layout keeps an adjustable crop. At 1440 pixels wide the viewport now shows about 64% of the original width, up from 48%. The black edge treatment lifts during zoom, dragging or keyboard focus. The help control links to the complete image. At 390 × 844 the viewer, paper link and controls all fit on the first screen.

## How to review the next change

1. Start with a real specimen. Find the longest title, densest citation, smallest plot label and most useful original photograph. Lay those out first. If every picture could be replaced by the same stock photo, revisit the concept.
2. Look at the page from across the room. Then tab through it. Do the first things you notice and the first things you can reach correspond to the same tasks?
3. Cover the labels. Put back anything needed to identify a figure, tell a download from a page, indicate a state or disambiguate an action. Leave out the rest.
4. Check at 320 and 390 pixels and on a wide screen. Try keyboard navigation, touch scrolling at 100%, zoom and reset. Disable JavaScript. Check system dark mode and print. Read an actual equation and follow a figure reference.
5. Trace every consequential claim to the approved resume or the source paper. Follow the real links. Test form validation locally without sending a message. Run `python3 scripts/check.py` and inspect the rendered pages. The checker can’t see a missing glyph.
