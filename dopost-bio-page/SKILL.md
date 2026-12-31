---
name: dopost-bio-page
description: Build and manage a dopost link-in-bio page end to end: set it up, pick the handle, edit bios (variants), profile, blocks, design, fonts, colours, wallpapers and images, preview it as a screenshot, publish it and read its analytics.
---

# dopost Bio page

Use MCP when connected. The REST alternative uses `https://dopost.co/api/v1/bio` and the `x-api-key` header. Reads need `bio:read`; owners and admins need `bio:write` for changes.

A workspace has one public link, `bio.dopost.co/<handle>`, and up to 20 bios (variants). Only the active bio is visible. Each bio holds up to 50 blocks.

1. **Read first.** Call `list_bio_pages`. If `page` is null, the workspace has no Bio page yet: agree on a handle, check it with `check_bio_handle`, then create it with `setup_bio_page` (unpublished unless the user asks to publish). Call `get_bio_catalog` for the exact themes, wallpapers, fonts and limits.
2. **Ask what to keep.** Before changing the look, tell the user what is set now and ask what to keep, for example: "The page uses the Fraunces font and the Sunset theme. Keep the font?" Do not silently replace choices the user made.
3. **Work safely on live pages.** If the page is published, prefer building changes in an inactive bio (`create_bio_variant`, blank or with `from`), preview it, and only switch with `update_bio_variant` (`active: true`) after the user approves.
4. **Edit with `update_bio_content`.** It covers everything the editor offers:
   - Profile: `title`, `bio`, `avatarUrl`.
   - Blocks in `links`: `kind` (`link`, `youtube`, `feed`, `heading`, `text`), `align` (`left`, `center`, `right`), `imageUrl` with `imageStyle` (`thumb`, `wide` 16:9, `square` 1:1) and focal point `imageX`/`imageY`, `enabled`.
   - Videos: a `youtube` block with a video `url` shows that video. With `https://www.youtube.com/channel/<channelId>` it always shows the latest one; `list_bio_pages` returns the connected channels in `youtubeChannels`. An empty `title` shows the video's own. For a channel, `videoStyle` sets how it looks: `single` (default, only the latest), `list` (the last four in a list), `featured` (the latest with the previous two in a list below) or `carousel` (the last ten in a row).
   - Photos: a `feed` block with an `accountId` shows the latest photos of that Instagram, Threads, Bluesky, Mastodon or Grain account, with likes, followers and a follow button. `list_bio_pages` returns the accounts to choose from in `feedAccounts`. Send an empty `title`. `feedStyle` sets how they look: `carousel` (default), `grid` (the last six), `single` (only the latest) or `profile` (three photos with the account's picture, numbers and follow button).
   - Design: `theme`, `font`, `linkShape` (corners of every button, video and feed: `rounded` or `pill`), `socialStyle`, `socials`.
   - Backgrounds: a wallpaper `url` from the catalog or an uploaded image as `backgroundUrl` with `theme: "image"`, plus `backgroundBlur`, `backgroundDim`, `backgroundNoise`. Custom colours use `theme: "custom"` and `customTheme` (`fill` solid or gradient, `from`/`to` as `#rrggbb`, `angle`, `pattern`).
   Send only the fields that change. `links` replaces the whole list: include every block to keep, with its `id`.
5. **Images.** Use `import_bio_image` with a Media library image (`list_media`, or `upload_media` first where available). `kind` is `avatar`, `background` or `link`. Use the returned URL in the content.
6. **Show the result.** After edits, call `preview_bio_page` (`mobile` by default, `desktop` on request) and show the image to the user. Do not describe a page you have not previewed.
7. **Publication and handle.** `set_bio_publication` publishes or unpublishes, changes the handle (the old address stops working) or hides dopost branding on Agency. It needs the active bio's `id` and `updatedAt`. Show the URL and the change and wait for explicit approval.
8. **Deleting.** `delete_bio_variant` is permanent. Name the bio and wait for approval. The last bio cannot be deleted.
9. **Revisions.** Every edit takes `revision`, the latest `updatedAt`. On `REVISION_CONFLICT`, read again and reconcile before retrying. Reuse the same idempotency key when retrying `create_bio_variant`.
10. **Analytics.** `get_bio_analytics` returns aggregate visits and clicks for the workspace or one bio, with `from` and `to` as `yyyy-mm-dd`.

REST examples under `/api/v1`: GET `/bio/handle?handle=mybrand`; POST `/bio/setup` with `{ "handle": "mybrand", "title": "My brand" }`; PATCH `/bio/{bioId}/content` with `{ "revision": "<updatedAt>", "content": { "font": "fraunces" } }`; GET `/bio/{bioId}/preview?device=mobile`; PATCH `/bio/publication` with `{ "activeBioId": "<bio-id>", "revision": "<updatedAt>", "published": true }` only when publication is approved.
