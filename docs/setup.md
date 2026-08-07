# Setup

This stack is a set of Claude Code subagent definitions (`agents/*.md`), not a standalone application — there's nothing to `npm install`. Setup means: (1) install the agent files, (2) write your brand-voice config, (3) connect the MCP servers / CLIs each stage needs.

## 1. Install the agents

Copy the files from `agents/` into either:
- Your project's `.claude/agents/` directory (scoped to that project), or
- Your global `~/.claude/agents/` directory (available across all your Claude Code projects).

Each file's frontmatter (`name`, `description`, `tools`) is what Claude Code reads to know when to route a request to that agent — you generally don't need to edit the frontmatter, only the body if you want to change behavior.

## 2. Write your brand-voice config

Copy `config/brand-voice.example.md` into your own project (e.g. as `BRAND.md`) and fill it in. Every agent in this stack reads from this file instead of having tone/rules hardcoded — this is the one file that makes the stack "yours".

## 3. Per-stage setup

### `reel-copy`
No external dependency beyond your `BRAND.md`. Works out of the box.

### `heygen-video`
- Requires a HeyGen account and its CLI, authenticated (`heygen auth login --oauth`).
- **On Windows**, the CLI runs inside WSL, not natively — see `docs/lessons-learned.md` for the exact path-mangling gotcha and the required `MSYS_NO_PATHCONV=1` prefix on every `wsl` call.
- Fill in your own `avatar_id` (a look ID, not a group ID), `voice_id`, and background `asset_id` in `agents/heygen-video.md`'s config block, or better, in your `BRAND.md` and have the agent read from there.

### `broll-veo-prompts`
- No API connection required — this agent only produces text prompts. You run them manually wherever you access Veo (the Gemini app, Flow, etc.).
- If a Veo API becomes available to you, you could adapt this agent to call it directly instead of asking the user to paste manually — that's an intentional simplification in this repo, not a hard limitation of the approach.

### `broll-images`
- Requires whatever image-stock search tool you have access to (a HeyGen asset-search endpoint, a stock photo API, etc.) — this agent template assumes the HeyGen CLI's `asset search --type image` command; swap for your own provider's search call if different.
- Requires `ffmpeg`/`ffprobe` on PATH for the crop-to-square step.

### `social-publisher`
- Requires a Metricool MCP server connected, with `getBrandSettings`, `getBestTimeToPostByNetwork`, `getScheduledPosts`, `createScheduledPost`, and `updateScheduledPost` tools available.
- Fill in your `blogId`/`brandId`, timezone, and connected networks in `agents/social-publisher.md` or your `BRAND.md`.
- Remember: media must be a public URL — this integration doesn't upload local files.

### `ad-manager`
- Requires a Meta Marketing API MCP server connected with read + write tools (campaign/ad set/ad/creative creation and editing), distinct from any read-only Meta Ads analytics MCP you might also have.
- Fill in your ad account ID, Page ID, and IG account ID — resolve them via the MCP's own lookup tools rather than hardcoding, since they can change.

### `reel-ease` (orchestrator)
- Only useful if your Claude Code harness allows a subagent to itself invoke other subagents (nested `Agent`/`Task` calls). If it doesn't, use this file's content as guidance in your project's `CLAUDE.md` instead — the pipeline logic applies either way, just driven by the main session rather than an installed subagent.

## Skipping stages

Every stage is independent. If you don't run paid ads, skip `ad-manager` entirely. If you don't use Metricool, skip `social-publisher` and hand off the final video/caption manually. The only two stages doing genuinely load-bearing work for *any* reel are `reel-copy` and whichever video-generation stage you use.
