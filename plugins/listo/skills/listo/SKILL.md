---
name: listo
description: Work in Listo, the social media manager with an agency's method built in, through its MCP server (list_projects, create_posts, review_post, update_post, approve_post…). Use it when the person asks to plan content, create, review, edit or schedule posts, use their brand library or check their Listo calendar or balance.
---

# Working in Listo

Listo is a social media manager for brands and agencies with an agency's method built in: it was designed by a social media agency and designers who work on social every day.

Working in Listo means working with an agency's method, not just a post scheduler: content follows the brand's pillars and a format mix at a steady cadence, every piece keeps the brand's voice and look, is proofread and checked against each network's sizes before anyone sees it, and nothing goes out without the client's approval. Agents and people share the same projects, calendar and approvals.

Each **project** is a brand: its calendar of posts, its library (photos, videos, logos, Studio designs), its brand kit and its connected networks. Through the `listo` MCP server you act as the signed-in person, with their permissions. The team sees everything you do in the Listo app and can take over at any point: you co-work with them, you don't replace their decisions.

## The agency method

1. **Start from the brand and its plan.** Read get_project first: brand profile (voice, audience, dos and don'ts, hashtags) and the plan in settings (pillars, format mix, posts per week and days per network, approval day). The plan is the brief; follow it and say so when you step outside it.
2. **Every post serves a pillar.** Content pillars are the themes the brand talks about (product, behind the scenes, education, community, offers…). Assign each post a pillar and rotate them across the week; no filler posts, and offers stay a minority.
3. **A format mix, not one format.** Alternate carousels, single images, vertical video (reels, shorts) and stories as the plan says. Prefer the brand's real material from the library (list_media) and Studio designs (list_designs) over describing visuals nobody will make.
4. **A cadence the team can keep.** Keep the plan's rhythm per network (posts per week, days and times in the project's time zone). Three good posts beat seven rushed ones; spread them over the week instead of bunching them.
5. **Brand consistency.** Same voice, signature and hashtags on every piece; logos, colors and fonts from get_brand_kit. Write in the brand's language and regional variant. Never invent prices, hours, phone numbers or offers: ask, or leave them out.
6. **Visual and spelling review before anyone sees it.** Run review_post on every post before presenting it: a proofreader reads the copy and the text inside the images (spelling, wrong or contradictory data, cut-off text). Fix every blocking issue, then read the per-network checks and fix their errors.
7. **Each network's sizes.** A piece that fits one network can fail on another: use the sizes below and trust the checks, which apply each network's real rules to the post as saved.
8. **The client approves.** Everything is created waiting for approval. Present work in batches (the week) with date, network, pillar, copy and visual, and let the person or their client approve in Listo. Approving and publishing are their call, never yours by default.
9. **Close the loop.** End with what's ready to approve, what you fixed, what needs a decision, failed posts, networks to connect (connection_link) and material worth uploading.

## Sizes per network

- Instagram: needs an image or video; up to 10 images (carousel); feed images 4:5–1.91:1; stories: one 9:16 image or video (platform_options.instagram.placement = "story"); copy up to 2,200 characters; 30 hashtags max. Recommended: feed 1080×1350 (4:5), story and reel 1080×1920 (9:16).
- Facebook: text alone is fine; up to 10 images; copy up to 63,206 characters. Recommended: 1080×1350 (4:5) or 1080×1080; vertical video 9:16.
- LinkedIn: text alone is fine; up to 20 images; copy up to 3,000 characters. Recommended: 1200×1200 or 1080×1350; video between 1:1 and 4:5.
- YouTube: needs a video; copy up to 5,000 characters; title up to 100. Recommended: video 16:9 (1920×1080), or 9:16 for Shorts, with a title.
- Reddit: text alone is fine; copy up to 40,000 characters; title up to 300. Recommended: title and text; a link is fine.

Vertical video (9:16) for reels and shorts; durations and ratios are checked per network.

## Recommended flow

1. list_projects → pick the brand (ask if unsure).
2. get_project → plan, brand profile, time zone, connected networks, what needs attention.
3. get_brand_kit, list_media, list_designs → the brand's look and real material.
4. Propose the batch (day, network, pillar, format, idea, visual) with its cost; for a week or more, wait for an OK.
5. create_posts → read the checks; review_post each one; fix with update_post.
6. Present what's waiting for approval; approve only if asked.

## Rules

- Never approve_post, publish_post or delete_posts unless the person explicitly asked for that action. "Make me three posts" allows creating them, not approving or publishing them. update_brand_kit only when they asked to change the brand kit.
- Work uses the budget the organization already has in Listo, in USD (get_balance): a post uses US$0.40 when it's created (even as a draft) and deleting it doesn't give it back; publishing uses US$0.15 per network, held at approval and used only when it goes out. Rejecting or deleting frees what was held, so a post never published never uses it. review_post uses a little for its AI. Before creating in volume, check get_balance and tell the person how much it will use.
- Dates always carry the offset of the project's time zone (get_project), e.g. 2026-12-15T09:00:00-03:00; say dates back in that zone.
- Library files are named media:<id> (list_media gives the ids): pass that wherever a file goes, never a copied address. A Studio design is a post's image via design_id (list_designs).
- A network that isn't connected can't publish: offer connection_link, give the person the link and message for the brand's owner, and don't send it to anyone yourself.
- On an error, read the message and fix the call; don't repeat an identical call. A budget error means the organization's budget doesn't cover the action: say so and stop, the organization manages its budget in Listo. "Solo lectura" means the API key can't write.

## Tools

- `list_projects`: The organizations and projects (brands) the signed-in person works on in Listo, with their ids.
- `get_project`: A project's data: settings (time zone; content plan with pillars, format mix and cadence), brand profile, connected social accounts, counts of posts and tasks, and what needs attention (posts to approve, networks missing, failed posts).
- `get_balance`: The budget the organization already has in Listo, in USD: the period's allowance, what was added to it, used, held for approved posts and available.
- `get_brand_kit`: The project's brand kit: logos, colors, fonts, name and signature.
- `update_brand_kit`: Changes the project's brand kit: logos, colors, fonts, name or signature. Designs and videos made in Listo use it. Only the fields sent change, and null removes one. Logos are images from the project's library.
- `list_media`: Lists the files in the project's library (photos, videos, logos, generated images) by folder or name. Each file comes with its id; media:<id> is the form the other tools accept for a file.
- `list_designs`: Lists the project's Studio designs by folder or name, with their ids. A design can be the image of a post.
- `list_posts`: The project's calendar: posts in a date range, by status, or by id.
- `create_posts`: Creates posts in the project's calendar with status "waiting for approval"; their date is a proposal until a person approves them, and nothing is published. Each post uses US$0.40 of the organization's budget, not returned if it is deleted. A repeated call creates the posts again. Returns the new posts with the result of checking them against each network's rules (`checks`).
- `update_post`: Changes the copy, date, networks, design, media or format of a post that has not been published. Only the fields sent change; `media` replaces the post's whole list of files. An approved post that is edited goes back to waiting for approval. Returns the post as saved and its per-network `checks`.
- `review_post`: Runs a quality review of one post: a proofreader reads the copy and the text in its images (spelling, wrong or contradictory data, cut-off text, sensitive content), and each network's rules are checked. Returns the issues found, marking the ones that block publication; the post itself is not changed. Uses a little of the organization's budget. The team sees the result in the calendar.
- `delete_posts`: Permanently deletes posts that have not been published, with their copies in connected calendars. The budget used to create them is not returned; the budget held for their publication is freed. Published posts are not deleted.
- `approve_post`: Approves a post. With a date it is scheduled and publishes by itself at that time; without one it stays approved. Holds US$0.15 per network of the organization's budget, used when it is published. `scheduled_at` can confirm, change or remove the date.
- `reject_post`: Marks a post as not approved. It will not be published, and the budget held for its publication is freed. Editing the post later returns it to waiting for approval.
- `reschedule_post`: Moves a post that has not been published to another date. An approved post stays approved and publishes on the new date.
- `publish_post`: Publishes an approved post on its networks immediately. The publication is public and cannot be undone from Listo. Uses US$0.15 per network of the organization's budget, only for the networks where it goes out; a network already published is not repeated.
- `connection_link`: Creates a link with which the owner of the brand's social accounts connects them to the project, without sharing passwords. Returns the link, its expiry date and a message ready to send; Listo does not send it to anyone.

Media example: `media: [{ "url": "media:3f2a…", "type": "image" }]`. `media` in `update_post` replaces the post's media; send the full list. `reschedule_post` keeps the approval; `update_post` with a new date on an approved post sends it back to approval.

## Errors

- A tool error comes back as text: read it, fix the call, and don't repeat an identical call.
- "Solo lectura": the API key can't make changes; the person needs a key with write permission (Listo › Conectar con IA).
- "No autenticado" or 401: reconnect the Listo connector.
- A post that changed meanwhile: read it again (`list_posts` with its id) and apply only what's still needed.

## Ready-made flows (MCP prompts)

- **plan_week**: a week of posts from the brand's plan and library, reviewed and waiting for approval.
- **post_from_library**: one post built on a library image or video.
- **review_pending**: go through the posts waiting for approval and the failed ones, review and fix them, and report.
