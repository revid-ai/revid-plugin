# Revid plugin

The official [Revid](https://www.revid.ai) plugin for Grok Build and Claude Code, by Revid.

It connects your coding agent to Revid's hosted MCP server, so the agent can make and ship short-form video for you:

- **Viral research** across TikTok, YouTube, Instagram, X, Reddit, Threads and LinkedIn: hooks, transcripts and views (free).
- **Videos from a prompt, a script, an article or a URL**: script, voice, captions, music and AI footage, in portrait or landscape.
- **Ads**: UGC creator ads, product commercials, motion-graphics launch ads and jingle ads.
- **Motion graphics, songs and series** with recurring characters and cloned voices.
- **Editing** an existing video in place, instead of paying for a new render.
- **Publishing**: post now or schedule on the social accounts connected in Revid.

## What is in this plugin

| Component | Path | Purpose |
|---|---|---|
| MCP server | `.mcp.json` | The hosted server at `https://www.revid.ai/api/mcp` |
| Skill | `skills/revid/SKILL.md` | How to use the tools: order of calls, costs, what needs the user's yes |

There are no hooks, commands, scripts or local binaries. Nothing runs on your machine besides the agent's MCP client.

## Install

**Grok Build**

Install it from the [Grok Build Directory](https://grok-build.directory), or add this repository as a plugin source.

**Claude Code**

```
/plugin marketplace add revid-ai/revid-plugin
/plugin install revid@revid
```

**Any other MCP client** (Cursor, Codex, VS Code, Gemini CLI, Claude, ChatGPT): add `https://www.revid.ai/api/mcp` as a remote MCP server.

## Sign in

The first time the agent uses a tool, your browser opens revid.ai. Sign in with your Revid account and click Allow. Generation needs an active plan ([revid.ai/pricing](https://www.revid.ai/pricing)); viral research, credit estimates and publishing work without one. The agent quotes the credit cost before every render.

No account yet? Start on [https://www.revid.ai](https://www.revid.ai).

## Network endpoints and credentials

- `https://www.revid.ai/api/mcp`: the MCP server. Every tool call goes there.
- Credentials: the OAuth access token issued at sign-in. The plugin reads no files, environment variables or secrets from your machine.

## Links

- Website: [https://www.revid.ai](https://www.revid.ai)
- Support: hello@revid.ai

## License

MIT, see [LICENSE](LICENSE).
