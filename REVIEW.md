# Morning workshop review draft

This branch is a static HTML/CSS/JavaScript proposal, not a production release. It adds no deployment workflow or domain configuration. The live website and main branch are outside this change.

## Workshop verification

Reviewed the complete attached `Pasted markdown.md` (agenda plus all transcript segments through “I'm just gonna stop recording”), and the preceding “Meeting Audio Summary” minutes. The available cached minutes end during Publications; the complete transcript supplies the closing discussion. The private transcript is deliberately not committed to this public repository.

Line references below use the original attached file, including its agenda and blank lines. They are review aids, not speaker attributions; the transcription is noisy and speakers are not consistently identified.

| Evidence | Outcome in this draft | Status |
| --- | --- | --- |
| Audience discussion: students, postdocs and collaborators; direct access to the right person | Visible individual email addresses, expertise where evidenced, recruitment within People | Agreed direction |
| Two phrases, “How does life work?” and “We push the limits of microscopy to find out” | Exact requested headline; existing introductory paragraph retained verbatim | Working headline, subject to Clemens' review |
| Big scroll and menu headings matching page sections | Research, Technology, People, Publications, Gallery and Contact anchors | Agreed architecture; supporting section placement is an implementation choice |
| Final return to the scale compromise, lines 1054–1066 | Five original scales; motivating questions precede descriptions, linked methods; extra examples in expandable panels | Closing compromise, after discussion of alternative organisations |
| Technology follows scale examples, lines 1058–1066; people follows, line 1068 | Research → Technology → People → Publications | Strongest closing working order; still reviewable |
| Separate technology route for technologists; software incorporated into technology | Optics, engineering, computing and AI; software catalogue inside Technology | Separate section agreed; exact categories provisional |
| People should communicate expertise and humanity; profiles and common photography discussed | All 13 current prototype entries, including PI, support, postdocs and PhD students, with individual profile pages | Structure implemented; several bios and images still need contributions |
| Alumni name, years and current affiliation; Ries example | Collapsible table with Name, Position, Topic, Period / graduation, Current affiliation | Agreed requirement; unknown data explicitly marked |
| Join/work-with-us tabs unnecessary; fellowship support should be explicit | Student and postdoc enquiries, fellowship support and contacts within People | Agreed direction |
| Closing publication discussion, lines 1082–1100 | Search, year and topic filters; all 276 original records retained; no selective PI bolding | Inclusion policy, author emphasis and corresponding-author filter unresolved |
| “How we work” judged redundant, lines 428–456 | Removed; no duplicate research-themes or standalone example-project sections | Agreed simplification |

## Choices requiring review

- Group positioning: multi-scale breadth is a useful route into content, but the workshop explicitly did not resolve the shared scientific narrative or technology-led versus question-led identity. The website does not claim that this discussion has been settled.
- Headline approval and final group naming/branding with Clemens. Existing Laser Analytics Group identity is preserved alongside Kaminski Lab.
- Final technology categories and selection of inventions; card images currently show scientific outputs, not new instrument photographs. A coherent instrument photo set should be supplied.
- Project coverage: examples are drawn only from the original prototype. Extra examples are expandable rather than a carousel. Molecular machines currently has only its original example. This is not an exhaustive inventory of every active project.
- People: eleven members have no usable portrait in the prototype. No anonymous avatars, fabricated portraits or member-unapproved substitute images are inserted. S.E. Cesar-Alberi, Delong Fan, Yuetong Jia, Anmin Li and Rebecca McClelland need expertise text. Other expertise summaries are drawn from the workshop, thesis titles or publication authorship and require member review. Detailed bios/project links and personal details remain incomplete for most profiles. No new group photo was available.
- Alumni: 97 source records include people in multiple historical roles and PhD graduates still in the group. The supplied PhD year is labelled as graduation, never represented as a full membership period. Only the three current affiliations evidenced by the current team list are populated; all other missing periods/affiliations remain “Not recorded.”
- Publications: the source catalogue includes historical combustion work and collaborations. The final discussion questions inclusion criteria and proposes several competing author-emphasis policies, ending with “or no one is bold / or everyone is bold.” This draft keeps all source records and removes PI-only bolding. A corresponding-author filter is not implemented because the source has no corresponding-author metadata. No corresponding authorship is inferred from author order.
- News and gallery maintenance ownership/frequency were not settled. Gallery is included and news links to the original archive instead of creating a second feed.
- Confirm current people, titles, publication metadata, recruitment wording and rights/credits before production use. Scientific claims are preserved from the prototype, not independently revalidated against every paper.

## Sources and asset provenance

Reviewed on 2 December 2026:

- https://www.kaminskilab.org/ — exact introductory paragraph, institutional details and gallery.
- https://www.kaminskilab.org/research/ — five-scale model, questions, descriptions, examples and original images/movies.
- https://www.kaminskilab.org/people/ — 13 current people, public email addresses, roles, two portraits, 97 graduate/former-role entries and partner group.
- https://www.kaminskilab.org/facilities/ — microscopy capabilities.
- https://www.kaminskilab.org/software/ — original tools and download links, retained inside Technology.
- https://www.kaminskilab.org/publications/ — 276 publication records, DOI destinations, years and topic tags.
- https://www.kaminskilab.org/join-us/ — application contacts and fellowship support.
- https://rieslab.de/ — alumni interaction and schema: collapsible table, Name / Position / Topic / Period / Current affiliation. No Ries people, images, CSS or implementation code copied.

Media and Inter font were copied from the lab's existing public prototype for this lab review, under the user's instruction to preserve existing content and imagery. Original filenames and descriptive captions are retained. No new ownership or blanket licence is asserted. Confirm original photographer/scientific image credits and redistribution permissions before a production release. `assets/SOURCES.json` records each source URL and SHA-256. Media works locally; original software downloads, news, policies and external paper links still require internet access.

## How to review

Open `index.html` directly, or serve this folder with a static web server. No package installation or build is required. All internal paths are relative so the draft works under a GitHub project subpath. Opening the file locally is sufficient for the interactions; video codec support depends on the browser.

No analytics, accounts, trackers, forms or backend are added. `noindex,nofollow` is a search indexing request, not an access restriction. The requested repository is public, including review branches.

## Feedback revision — 2 December 2026

The subsequent reviewed brief supersedes the original presentation choices above. The update uses prominent section names, a contained opening image, research carousels, dedicated method pages, grouped people with expertise filtering, five initial publications, a hardware disclosure, and dated news before Gallery. Recruitment is now fully within People; it no longer links into the old recruitment page. Repeated technology images were removed where no distinct instrument photograph was available.

Research questions were aligned with the actual pictured data: ER protein trajectories and lifetime imaging in a moving worm. The instrument-development example was removed from Research. The cold-cell example links specifically to cold microscopy.

Method pages are concise draft explanations plus relevant family capabilities, contacts and filtered publications. They do not assert that every listed method uses all capabilities in its family. Detailed instrument specifications, project mapping and approved instrument photographs still require group contributions. Molecular-machine and organism scales currently have one verified example each, so carousel controls are hidden there rather than fabricating more content. Photography, unrecorded expertise, alumni updates and publication author policy remain outstanding. Expertise filters are conservative and should be reviewed by members.

The three dated news items are retained from the original prototype; news ownership and future maintenance still need agreement. Square media corners remain. The main technology cards retain their arrangement, supplemented by the comprehensive capability table copied from the original facilities page; no instrument counts are invented.

## Presentation revision — 2 December 2026

Restored the full-width image splash with overlaid text, the requested single-sentence headline in the existing pale blue-green highlight colour, and the image caption at bottom right. The headline stays on one line at desktop widths and wraps at phone widths to remain legible. Updated the group identity to Kaminski Lab / Laser Analytics and Multiscale Imaging throughout HTML pages. Research now includes the requested scale description. Technology restores the “If the technology doesn’t exist, we build it” wording with space, time and temperature retained.

Carousel controls are side arrows with accessible previous/next names. Heading sizes are reduced by 25%, with a 1rem (12pt at default browser settings) floor; the desktop splash also fits the full sentence to one line. Paragraph spacing is reduced where it can remain at least one line high; already smaller gaps are retained. Scale buttons are approximately half their prior desktop height, with a 44px minimum control height. Group rules sit above their group headings, technology subject labels precede media, and missing technology images have explicit same-size placeholders. Copy-email buttons are removed. Join us uses the full normal content width without an extra inset.
