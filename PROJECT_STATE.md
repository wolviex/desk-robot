# Project state

Last updated: 2026-11-28

## Current version

- Software v2.2 (2026-11-24): "tell me when", drawing and Pictionary.
- Firmware 0.4.4. Drawing and Pictionary need it; everything else works on 0.4.3.

## Workflow

- Multi-agent framework installed (2026-11-25) from `wolviex/Claude-Multi-Agent`: `.claude/multi-agent.md`, the
  `implementer`, `supervisor` and `architect` agents, the `block-git-write` and `agent-gate` hooks, and the
  `multiAgent` roles in `.claude/settings.json` (orchestrator opus, supervisor sonnet, implementer haiku,
  architect fable). The architect writes to `dev/`.
- Required checks are listed in `CLAUDE.md`.

## Check baseline (2026-11-25, Linux container, Python 3.13)

- `server` tests: 181 passed, 2 failed. The failures are `test_perception.py::WaveTests` (2 tests), and both are
  environmental: mediapipe needs `libEGL.so.1`, which the container doesn't have.
- Firmware build: not run here (PlatformIO isn't installed in the container).

## Direction (decided 2026-11-28)

- The user is moving from the desk robot to Home Assistant, an IP camera and an HA voice satellite, with replies
  spoken on a Google Home. OpenClaw stays as the brain. The robot stays supported as an optional body. Google Home
  is the default speaker; the satellite's speaker is the alternative.
- Architecture sketch:
  - satellite -> HA Assist (wake word, speech-to-text) -> custom HA conversation agent -> OpenClaw
  - OpenClaw -> HA API for house control, and for satellite announce / ask_question / start_conversation
  - OpenClaw -> this service (look, watch, say) via tools or a skill
  - this service -> OpenClaw `/hooks/agent` for watch events
  - this service -> HA `media_player.play_media` -> Google Home
- Verified in the docs (2026-11-28):
  - OpenClaw `/v1/chat/completions` supports streaming, images (up to 8 per message), caller-supplied function
    tools, and sessions keyed by the OpenAI `user` field. Its gateway token is owner-level.
  - OpenClaw inbound webhooks: `POST /hooks/agent` with a dedicated hook token (`hooks.enabled`, `hooks.token`,
    `allowedAgentIds`).
  - HA's built-in OpenAI Conversation integration only works with OpenAI's official API, so a custom conversation
    agent is needed to reach OpenClaw.
  - HA `assist_satellite` offers `announce`, `ask_question` and `start_conversation`.
  - HA Cast plays `media_player.play_media` URLs only if the Google Home can reach them by IP or a publicly
    resolvable name.
- Not verified:
  - HA REST API endpoint details (the developer docs host was not reachable).
  - Latency of Cast playback.

## Next steps

- [x] Multi-agent framework and project files committed (6c88aaa).
- [ ] Architect spec: `dev/project_spec.md` (interface contracts for the new system).
- [ ] Supervisor plans implementation tasks from the spec.
