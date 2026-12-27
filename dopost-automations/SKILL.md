---
name: dopost-automations
description: Plan and manage dopost Instagram and Facebook automated replies, choose an automation template, attach rules to specific scheduled or published posts, and inspect delivery outcomes. Use for comment and DM triggers and follow-ups. Inbox conversations and manual messages are outside this skill.
---

# dopost Automations

Use MCP when connected. With an API key, send it in `x-api-key` to the documented `https://dopost.co/api/v1/automations` routes. Activating a rule requires the Pro plan or higher. Reads require `automations:read`; owners and admins use `automations:write` to change rules. A new scope may require reconnecting OAuth or issuing a new key.

## Select a template

Call `list_automation_templates` or GET `/api/v1/automations/templates?locale=en` for the current localized examples, supported options, and limits. The template is a starting point for a rule, not an action or authorization. Ask for a real landing URL, offer, or event detail only when you need that information to draft the rule.

| Template | Purpose | Supply or confirm |
| --- | --- | --- |
| Guide | Send a resource people requested | Resource URL and keyword |
| Discount | Deliver a code or an offer link | Code or URL, eligibility, deadline if any |
| Booking | Send an appointment or call link | Calendar URL and the meeting purpose |
| Product | Share a product or collection link | Product URL and which item to send |
| Webinar | Send registration details | Signup URL, time and timezone if the message includes them |
| Event | Share event details or tickets | Event URL and any details that must be in the reply |
| Collaboration | Route partnership or creator inquiries | Destination URL and intended audience |
| Blank | Start from a custom workflow | Trigger, target, and message |

## Understand the rule format

- `socialAccountId` selects one connected Instagram or Facebook account. Discover it and check reconnect or missing-permission indicators with `list_automation_accounts`.
- `postScope: SPECIFIC` uses `postIds` for provider IDs or `scheduledPostIds` for local dopost IDs. `ANY` applies broadly to the account's posts. Empty `keywords` means any matching comment or DM; confirm that broad behavior. Use `dmOptions.trigger: dm` to listen only to DMs or `both` for comments and DMs where supported. Omit it for comments only.
- `dmMessage` is the private reply. Use `{first_name}`, `{name}`, or `{username}` if useful. `publicReplyEnabled` and up to three `publicReplies` provide public comment reply variants. A DM-only rule has no public reply.
- `oncePerPerson: true` sends the rule only once to each person, even if they comment or write again. It is off when omitted. Recommend it, above all when any word starts the rule; otherwise people get the message again while they are chatting with the account.
- `followGate` configures everything around `dmMessage`: opening interaction, buttons, and follow request. `prompt` and `checkLabel` are the opening message and button. `linkLabel` and `url` define the first link, with optional `secondLink` and `thirdLink`. To send only buttons, use `openingEnabled: false`, `requireFollow: false`, and empty `prompt` and `checkLabel`. `requireFollow` and `followStep` control the Instagram follow check. Use `requireFollow: false` for Facebook link buttons. Check the currently reported platform capabilities.
- `followGate.flow` replaces the link fields when a button sends another message, for questions such as Yes or No. `flow.buttons` go under `dmMessage` (1 to 3). A button is `{ id, type: "link", label, url }` or `{ id, type: "reply", label, next }`, where `next` is the `id` of a step. `flow.steps` holds up to 20 messages `{ id, text, buttons }`, each with 0 to 3 buttons. IDs are up to 16 lowercase letters or numbers and unique. A button can lead back to an earlier step. Steps no button leads to are removed on save.
- `dmOptions.followUp` takes `text` and `delayMinutes`. It goes to people who tapped no button in the last message. It needs a supported Instagram connection, a verified interaction, and an available delivery queue. Delivery respects the provider's reply window.

## Link a rule to a post and activate it

1. If publishing or scheduling a group, wait for the creation response. Select the `posts[].postId` matching the automation account. The `groupId` identifies the batch; pass it with that account to `get_automation_post_targets` or GET `/api/v1/automations/accounts/{accountId}/posts?groupId=...` to check readiness.
2. A scheduled local post can be selected before publication. Use its `postId` in `scheduledPostIds`. If eligibility is false, keep the intended target and stop or recheck when the post state changes. Do not broaden to `ANY` or invent an ID. To ensure the rule is live when the post goes out, schedule the post and activate the rule before that time.
3. Show the chosen account, posts, trigger, every message with its buttons and where each one leads, once per person, and follow-up timing for approval. Create a draft with `create_automation_draft` or POST `/api/v1/automations` using `{ "rule": { ... } }`. Retry creation only with the same body and idempotency key.
4. Activate separately with `set_automation_status` or PATCH `/api/v1/automations/{automationId}/status` using `{ "active": true, "revision": "<latest updatedAt>" }`. Read back the rule and inspect delivery outcomes with `get_automation_activity`. For edits, pause an active rule, reread it, then submit the partial rule with the latest revision. `followGate` and `dmOptions` are replaced as a whole, so send them complete; `null` removes them.
5. To duplicate a rule, read it and create a draft with its fields. To remove one, name it, get explicit approval, and use `delete_automation` or DELETE `/api/v1/automations/{automationId}`. This also deletes its activity and cannot be undone; pausing keeps both.
6. A subscription downgrade pauses active rules without deleting them or their history. After access returns, review and activate them explicitly. A successful activation confirms the rule state, not delivery of any message.

Example rule before activation, after receiving the local Instagram post ID:

```json
{
  "name": "Send the guide",
  "socialAccountId": "<instagram-account-id>",
  "postScope": "SPECIFIC",
  "scheduledPostIds": ["<local-post-id>"],
  "keywords": ["GUIDE"],
  "publicReplyEnabled": true,
  "publicReplies": ["I sent it to your DMs."],
  "dmMessage": "Hi {first_name}! Here's the guide: https://example.com/guide"
}
```

Example `followGate` for a conversation, with `"dmMessage": "Do you have experience at the gym?"`:

```json
{
  "openingEnabled": false,
  "requireFollow": false,
  "prompt": "",
  "checkLabel": "",
  "flow": {
    "buttons": [
      { "id": "yes", "type": "reply", "label": "Yes", "next": "advanced" },
      { "id": "no", "type": "reply", "label": "No", "next": "start" }
    ],
    "steps": [
      {
        "id": "advanced",
        "text": "Great! This is the advanced plan.",
        "buttons": [{ "id": "plan", "type": "link", "label": "See the plan", "url": "https://example.com/advanced" }]
      },
      { "id": "start", "text": "No problem, we start from zero.", "buttons": [] }
    ]
  }
}
```
