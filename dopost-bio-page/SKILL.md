---
name: dopost-bio-page
description: Manage a dopost link-in-bio page, its variants, profile, content blocks, design, gallery images, publication and aggregate analytics. Use after the workspace has claimed its public URL in the dashboard.
---

# dopost Bio page

Use MCP when connected. The REST alternative uses `https://dopost.co/api/v1/bio` and the `x-api-key` header. Reads need `bio:read`; owners and admins need `bio:write` for changes. API and MCP require a paid workspace with the feature enabled. Setting up or changing the public handle happens in the dashboard.

1. **Read the page and catalog.** Use `list_bio_pages`, `get_bio_page` and `get_bio_catalog` (GET `/bio`, `/bio/{bioId}` and `/bio/catalog` under `/api/v1`). There is one public URL with one active variant. The workspace can have up to 20 variants, each with its own profile, content, and design.
2. **Pick a working variant.** Create an inactive variant or duplicate a source variant with `from`. A new blank variant starts with the existing profile and socials. Reuse the same idempotency key on retries. Edit the inactive variant to prepare changes before changing what visitors see.
3. **Distinguish profile, links, and design.** Profile fields include title, bio, avatar, and socials. Content blocks are buttons (`link` with a URL), headings (`heading`) or text (`text`). Use the ordered `links` array only when the user wants to change blocks. Include all blocks they want to retain and keep their IDs to preserve click history. The design catalog describes the available themes, fonts, wallpaper IDs and paths, icon styles, shapes, and image layouts. Image themes need a background URL. For a custom theme, supply fill, from/to colors, angle, and pattern.
4. **Use supported images.** Import an existing workspace gallery image with `import_bio_image` and use its returned URL as `avatarUrl`, `backgroundUrl`, or a block's `imageUrl`. Do not pass image bytes through the management tool.
5. **Apply the correct action.** `update_bio_content` patches a variant using its latest `updatedAt` revision. `update_bio_variant` renames or switches the active variant. `set_bio_publication` takes `activeBioId` and the active variant revision, and can publish or unpublish the URL. Before a live change, show the URL, active variant, and proposed changes and wait for approval. After a revision conflict, reread and reconcile with the latest values before trying again.
6. **Read aggregate analytics.** Use `get_bio_analytics` for a date range by workspace or variant. Explain missing traffic as reported. Losing API access does not unpublish a Bio page. Hiding dopost branding requires Agency.

REST examples under `/api/v1`: POST `/bio` with `{ "name": "Launch", "from": "<source-id>" }`; PATCH `/bio/{bioId}/content` with `{ "revision": "<updatedAt>", "content": { "title": "Launch" } }`. Omitting the blocks preserves them. PATCH `/bio/publication` with `{ "activeBioId": "<bio-id>", "revision": "<updatedAt>", "published": true }` only when publication is approved.
