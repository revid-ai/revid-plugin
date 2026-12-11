---
name: revid
description: >-
  Make, edit and publish AI videos through the Revid MCP server: research what is
  going viral on TikTok, YouTube, Instagram, X, Reddit, Threads and LinkedIn, render
  faceless short-form videos, product and UGC ads, motion graphics, songs and series,
  generate standalone images and clips, edit an existing video, and post or schedule
  it on the user's connected social accounts. Use whenever the user asks for a video,
  an ad, a reel, a short, a TikTok, a song, a demo video or a social post, or names
  Revid or revid.ai.
---

# Revid

[Revid](https://www.revid.ai) is an AI video platform. The `revid` MCP server
(`https://www.revid.ai/api/mcp`) gives you its tools. The user signs in once with their
Revid account in the browser (OAuth); never ask them for a password or an API key.

## A first video, in order

1. Ask what the video is about, if the user has not said.
2. `search_viral_videos` on the topic. It is free. Show the best hooks with their views and
   link each result's `mediaUrl`.
3. `calculate_credits` with the payload you plan to send. Tell the user the cost before
   spending anything, and wait for their yes on anything expensive.
4. `render_video` once and keep the `pid` it returns.
5. `get_project_status` with that `pid` until the response has `videoUrl`. Each call waits up
   to 40 seconds. Never call `render_video` again to get the result: that pays twice.
6. Give the user the link. Offer to change it or to post it.

Example `render_video` payload:

```json
{ "workflow": "prompt-to-video", "source": { "prompt": "Why most founders quit one week too early", "durationSeconds": 30 }, "aspectRatio": "portrait" }
```

The always-current payload reference is the MCP resource `revid://docs/render`.
`list_presets`, `list_voices` and `list_music_tracks` list the styles, voices and music you
can pick.

## Pick the right tool

| The user wants | Use |
|---|---|
| A video ad (UGC creator, product commercial, launch ad, jingle) | `create_ad` (supports `dryRun: true` for a credit quote) |
| Motion graphics, an explainer, a product launch animation | `create_motion_graphics` |
| A recurring series with the same characters | `list_series`, `create_episode`, `get_episode_status` |
| A standalone image or clip | `generate_media`, then `get_media_status` with its `mediaIds` |
| A recurring character or a cloned voice | `create_character`, `list_characters`, `clone_voice` |
| Something already in their Revid library | `search_media`, `list_projects` |

## Change a video instead of rendering again

When a video is mostly right, edit it in place: `get_timeline` to read it, `view_frames` to
look at it, `describe_edit_tools` for what can change, `edit_project` then `get_edit_job`,
and finally `export_video` then `get_export_status`. This costs far less than a new render.

## Files

Every media input takes a public URL. For a file attached in the chat use `upload_files`
and pass the `url` it returns. For a local file, call `create_upload_url`, PUT the bytes to
its `uploadUrl`, then pass its `url`. Do not use third-party file hosts.

## Posting

`list_social_accounts` shows the accounts connected in Revid. Use `publish_now` or
`schedule_publish` only when the user asks, and only to the accounts they name, then
`get_publish_status` to confirm.

## Ground rules

- Quote the credit cost before every render. `get_account` shows the plan and credits left.
- Generation needs an active Revid plan. Without one, generation tools return
  `402 SUBSCRIPTION_REQUIRED`: say so plainly and link https://www.revid.ai/pricing. Viral
  search, credit estimates, project tools and publishing work without a plan.
- `delete_project`, `delete_character` and `cancel_episode` cannot be undone: confirm first.

## More

- Agent playbook: https://www.revid.ai/llm/revid-ai-for-ai-agents.md
- MCP reference: https://www.revid.ai/llm/revid-ai-mcp-server.md
- Credit costs: https://www.revid.ai/llm/revid-ai-credit-costs.md
- 13 more video skills: https://github.com/tmakersas/revid-skills
