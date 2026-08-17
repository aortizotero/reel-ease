# reel-ease

*[Leer en español](README.es.md)*

A Claude Code agent stack for producing and publishing short-form educational video ads ("reels") end-to-end: script → AI avatar video → B-roll → paid ads → scheduled publishing.

Built and battle-tested running a real weekly content pipeline for a local business, then stripped of every brand-specific detail so anyone can drop it into their own Claude Code setup.

## Stack

| Stage | Tool | Agent |
|---|---|---|
| Script + caption | Claude Code | [`reel-copy`](agents/reel-copy.md) |
| Talking-avatar video | [HeyGen](https://heygen.com) | [`heygen-video`](agents/heygen-video.md) |
| B-roll (AI-generated) | [Veo 3 / 3.1](https://ai.google.dev/gemini-api/docs/veo) (prompts only, no API) | [`broll-veo-prompts`](agents/broll-veo-prompts.md) |
| B-roll (stock photo, alternative) | HeyGen asset search | [`broll-images`](agents/broll-images.md) |
| Paid promotion | Meta Marketing API (MCP) | [`ad-manager`](agents/ad-manager.md) |
| Ad copy compliance check | — (clean-context check against `BRAND.md`) | [`ad-copy-verifier`](agents/ad-copy-verifier.md) |
| Scheduling / publishing | [Metricool](https://metricool.com) (MCP) | [`social-publisher`](agents/social-publisher.md) |
| Orchestration | — | [`reel-ease`](agents/reel-ease.md) |

Video editing (assembling the avatar clip + B-roll into a final cut) is **not automated** — this stack produces the raw materials and hands them to a human for CapCut/Premiere/whatever NLE you use. That's a deliberate boundary, not a gap: creative editing judgment stays with a person.

## Why this exists

Every piece here started as a one-off script for a single client and got generalized after enough weeks of real use exposed the actual gotchas — a WSL path-mangling bug, a Meta Ads creative that silently needs a field this stack's tooling doesn't expose cleanly, a "confirmed" that turned out to be a relayed claim instead of the user's own words. Those lessons are the reason this exists as a repo instead of a gist. See [`docs/lessons-learned.md`](docs/lessons-learned.md) — it's arguably the most useful file here.

## Quickstart

1. Copy `agents/*.md` into your project's `.claude/agents/` directory (or your global `~/.claude/agents/`).
2. Copy `config/brand-voice.example.md` into your own project as `BRAND.md` (or wherever your agents read brand context from) and fill it in — every agent here reads from a brand-voice file instead of hardcoding tone/rules, so this is the one file you actually have to write yourself.
3. Wire up the MCP servers you need: HeyGen CLI (see `docs/setup.md`), a Meta Marketing API MCP, a Metricool MCP. Skip whichever stages you don't need (e.g. no paid ads, no Metricool — just script + video).
4. Read `docs/setup.md` for platform-specific setup notes (Windows/WSL in particular has sharp edges).
5. Start with `reel-copy` for your first script, then follow the pipeline.

## Repo structure

```
agents/           the Claude Code subagent definitions, generic and ready to install
config/           brand-voice template — the one thing you customize per project
docs/
  setup.md              environment/MCP setup per stage
  lessons-learned.md    the non-obvious gotchas, written up so you don't rediscover them
```

## License

MIT — see [LICENSE](LICENSE).

## Memoria persistente (Tier 2)

Este proyecto usa `MEMORY.md` + `memory/` para memoria persistente entre sesiones (formato del skill architect-audit-migration). Revisar `MEMORY.md` al iniciar sesion; agregar entradas conforme surjan hechos, decisiones o feedback que valga la pena recordar.
