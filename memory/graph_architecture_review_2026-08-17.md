---
name: graph-architecture-review-2026-08-17
description: Graph Engineering Architect review of the reel-ease agent stack (2026-08-17) — verdict, findings, and changes applied to the agent files.
metadata:
  type: project
---

On 2026-08-17, the 7-agent reel-ease stack was evaluated with the `anthropic-skills:graph-engineering-architect` skill and 5 ranked improvements were applied directly to the agent `.md` files (not just discussed).

**Verdict:** the system is a Loop (human-paced, approval-gated at nearly every side-effecting step, one reel at a time), not a Graph — no open fan-out over N items. Two narrow 2-way "diamonds" exist inside it: `{heygen-video, broll-*}` both fed only by the approved script, and `{social-publisher, ad-manager}` both fed only by the edited video + approved caption. Neither pair depends on the other member, so they were fake edges when described as strict sequential steps.

**Changes applied:**
- [reel-ease.md](../agents/reel-ease.md) — pipeline section rewritten to show the two diamonds explicitly instead of a linear numbered list, so the orchestrator (or main-session fallback) doesn't serialize independent stages.
- [heygen-video.md](../agents/heygen-video.md) — added an idempotency check: look for an existing `videos/<slug>.md` record with a `video_id` before rendering, to stop silent double-spend of HeyGen credits on a retry. Also now saves that record after a successful render.
- [social-publisher.md](../agents/social-publisher.md) — added a dedup check (local `social/` record + `getScheduledPosts` cross-check) before creating a post, and a liveness check (HEAD/GET) on the public media URL before scheduling — this was the highest-risk gap since Metricool posts are public and hard to undo.
- [ad-manager.md](../agents/ad-manager.md) — now routes new/edited creative copy through the new `ad-copy-verifier` agent (or a self-check if the harness can't invoke a separate agent) before showing the user the execution confirmation summary.
- [ad-copy-verifier.md](../agents/ad-copy-verifier.md) — new agent, added specifically to mirror the clean-context verifier pattern already used elsewhere in this user's setup (`ads-optimizer` → `ads-recommendation-verifier`). Checks ad creative copy against `BRAND.md` rules with no visibility into `ad-manager`'s drafting reasoning.
- [broll-images.md](../agents/broll-images.md) — capped the per-beat stock-photo retry loop at 3 candidates before escalating to the user, closing a Level-2-agent gap (no hard iteration cap was previously declared).
- README.md / README.es.md — stack tables updated with the new `ad-copy-verifier` row.

**Why:** the two highest-impact findings were idempotency gaps on side-effecting nodes (`social-publisher` risked duplicate public posts, `heygen-video` risked duplicate credit spend on retries) — silent-failure risk was judged higher priority than the parallelization win, even though both were applied.

**How to apply:** when extending this stack with new side-effecting agents, check for the same two things by default: (1) does it dedup against its own saved record before acting twice, and (2) does any external URL/ID it depends on get verified live rather than trusted as given. See [[reel_ease_project_context]] for the broader project (not yet written — write it if this file starts getting referenced before a general project-context memory exists).
