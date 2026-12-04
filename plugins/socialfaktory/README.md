# SocialFaktory

SocialFaktory runs a brand's social media from one place. This plugin connects Claude to it, so Claude can write posts in the brand's own voice, bring in the images and videos you already have, and schedule or publish them on TikTok, Instagram, YouTube, X, LinkedIn, Facebook, Pinterest and Threads, then read the results back.

## What you can ask

- "Write three LinkedIn posts about our autumn launch, in our voice."
- "Turn this article into an X thread and schedule it for Tuesday at 9am."
- "Upload this video and post it to TikTok and Instagram tomorrow evening."
- "What did we publish last week, and how did it do?"

Posts start as drafts, and the skill tells Claude to show you each one before it queues anything.

## What is inside

- **One connector**: SocialFaktory's hosted MCP server at https://www.socialfaktory.com/mcp/claude, over Streamable HTTP. It is the same server as the SocialFaktory listing in Claude's connector directory.
- **One skill**, socialfaktory, that teaches Claude the order of calls: start from the brand, show a draft before anything is sent, say what a call will spend before running it, and follow an upload until it is ready.

The plugin runs no code on your machine: no hooks, no scripts, no local server. Every request goes over HTTPS to www.socialfaktory.com, and SocialFaktory publishes to the social accounts you connected in its web app.

## Before you start

You need a SocialFaktory account with at least one brand and a connected social channel: https://www.socialfaktory.com

Reading spends no credits. Writing and publishing posts need an active SocialFaktory plan, and writing a post spends credits from your wallet.

## Signing in

On first use, Claude opens SocialFaktory's sign-in in your browser. On the consent screen you choose what Claude may do (read, write, publish), pin it to one brand if you like, cap what it may spend each month and choose when the access expires. Claude never sees your password. You can revoke the access at any time in the SocialFaktory app, under Settings, API tokens.

## The 16 tools

| Tool | What it does |
|---|---|
| list_brands | Lists the brands Claude may act for. |
| list_channels | Lists a brand's connected social channels and the limits each one enforces. |
| get_channel_requirements | Reads what a connected account accepts right now, such as TikTok privacy levels and Pinterest boards. |
| list_media | Browses the finished files in a brand's media library. |
| get_generation, list_generations | Read the videos made in the SocialFaktory web app. |
| generate_text | Writes post variants for a brand from a brief, a link or a media item. Spends credits. |
| get_text_generation | Reads the variants a text generation wrote. |
| create_upload, complete_upload, get_upload | Bring a file from your machine into the media library. |
| create_posts | Composes one post per channel from the same media, as drafts or scheduled. |
| send_post | Sends one draft to its channel, at its scheduled time or straight away. |
| list_posts | Lists posts with their scheduled time, release link and metrics. |
| delete_post | Deletes a post; a scheduled one is withdrawn from its channel first. |
| get_wallet | Reads the account's credit balance. |

## Links

- Docs: https://www.socialfaktory.com/docs/mcp#claude-directory
- Privacy: https://www.socialfaktory.com/privacy
- Terms: https://www.socialfaktory.com/terms
- Support: hello@socialfaktory.com

The files in this folder are MIT licensed. The hosted service is governed by its own terms.
