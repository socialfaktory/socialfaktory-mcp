---
name: socialfaktory
description: "Write, schedule and publish a brand's social media posts with SocialFaktory: posts in the brand's own voice and the user's own images and videos, on TikTok, Instagram, YouTube, X, LinkedIn, Facebook, Pinterest and Threads. Use when the user wants to draft, schedule, publish or review a brand's social posts."
---

# SocialFaktory

SocialFaktory runs a brand's social media from one place. Through its connector you can read
the brands, channels and media library a user already has, write posts in the brand's voice,
upload the user's own files, compose one post per channel, schedule or send it, and read the
metrics back. The user needs a SocialFaktory account with at least one brand and a connected
social channel. Reading spends no credits; writing and publishing need an active SocialFaktory plan.

If the socialfaktory tools are not available, ask the user to connect SocialFaktory and sign in
when prompted. The sign-in happens in the user's browser. Never ask the user to paste a password
or token into the chat.

## Rules the user expects you to follow

- Start with `list_brands`. Reading spends no credits.
- `generate_text` spends the user's credits: it reserves 4 and settles what it used, up to that
  reserve. Say so before running it. Poll `get_text_generation` for the variants it wrote.
- `brand_id` goes at the top level for `generate_text` and `get_text_generation`. A token pinned
  to one brand fills it in wherever the schema marks it optional.
- `create_posts` makes drafts. Show the draft, then `send_post` queues it for publishing. Send
  drafts one at a time so a refusal names the channel it belongs to.
- `create_posts` with status `scheduled` checks every target and queues them in one call; use it
  only when the user has approved every post.
- On X, a target's `parts` are the whole thread, first post included. A thread from
  `generate_text` goes in `parts` as it came back, and the caption can be left out.
- `delete_post` withdraws a scheduled post; a published post stays online. To reschedule, call
  `delete_post`, then `create_posts` again.
- To upload a file, `create_upload` returns a `url` and `headers`. Send the bytes in one raw
  HTTPS PUT with exactly those headers, then call `complete_upload` and follow `get_upload`
  until the ticket is ready. An upload always finishes within 16 minutes.
- Poll `get_upload` and `get_text_generation` every 2 seconds, backing off to 5, until they
  finish.
- `list_posts` shows a sent post go queued, then scheduled, then published. Its release link
  and metrics appear a few minutes after the channel reports back.
- Send a fresh `idempotency_key` on every spending or publishing call and reuse it only to
  retry that same call within 24 hours.
- A refusal comes back as an error envelope with a reason. Explain it; never retry blindly.
- This connector does not make images, video, voice or music. When the user asks for one, say
  so, tell them they can make it in the SocialFaktory web app, and carry on with what the
  connector can do. Videos already made in the web app show up in `list_generations` and
  `list_media`, ready to post.

## The 16 tools

Read permission, no credits spent:

- `list_brands`: the brands this token may act for.
- `list_channels`: a brand's connected social channels, with the caption and media limits each
  one enforces.
- `get_channel_requirements`: what a connected account accepts right now, including the TikTok
  privacy levels the creator allows and the Pinterest boards a pin can go to.
- `list_media`: the finished exports in a brand's media library, by folder or by name.
- `get_generation`, `list_generations`: videos made in the web app, with their status, the
  finished file and its cover image.
- `get_text_generation`: one text generation and the post variants it wrote.
- `get_upload`: the state of an upload ticket. A ready video ticket carries the thumbnail a
  Pinterest pin needs.
- `list_posts`: posts with their scheduled time, release link and metrics.
- `get_wallet`: the credit balance of the account.

Generate permission:

- `generate_text`: write post variants from a brief, a link, a finished video or a media item,
  optionally shaped for X or LinkedIn. Spends credits.
- `create_upload`, `complete_upload`: bring a file from the user's machine into the brand's
  media library.

Publish permission:

- `create_posts`: compose one post per channel from the same media.
- `send_post`: send one draft to its channel, at its scheduled time or straight away.
- `delete_post`: delete a post; a scheduled one is withdrawn from its channel first.

## Done in the app

Connecting or disconnecting a social channel, changing the plan and buying credits happen in the
app: send the user there. Access ends the moment the user revokes it in Settings, API tokens.

Docs: https://www.socialfaktory.com/docs/mcp#claude-directory. Support: hello@socialfaktory.com
