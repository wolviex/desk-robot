# Project scope

## What this is

Rocky is a home companion with eyes and a voice, built around Home Assistant (HA) and OpenClaw. You talk to it
through an HA voice satellite. OpenClaw is the brain: it holds the memory, makes the decisions and controls the
house. This repo provides the eyes (an IP camera, with vision, "tell me when" watches and focus mode) and the
voice (Rocky's character voice, played on a Google Home through HA). The original desk robot (`firmware/`) stays
supported as an optional body.

## Parts

| Part | Where | Does |
|---|---|---|
| Ears and house | Home Assistant (user's install) | Voice satellite: wake word and speech-to-text through Assist. Lights, locks and other devices. Camera feed. Plays audio on the Google Home (Cast). |
| Brain | OpenClaw Gateway (user's install) | Decides what to do and say, keeps memory, controls the house through HA's API, calls this service for anything needing eyes or Rocky's voice. |
| Eyes and voice | `server/` (Python, on the user's computer) | Reads the IP camera, answers "what's there", runs watches and focus mode and pushes their events to OpenClaw, speaks replies in Rocky's voice on the Google Home. |
| HA bridge | (new, location set by the spec) | A small HA custom integration: an Assist conversation agent that hands the user's words to OpenClaw. |
| Robot body (optional) | `firmware/` (XIAO ESP32S3 Sense) | The original desk robot: face, neck, camera, mic, speaker. Still works as one body option. |

## In scope

- The four non-robot parts above: Home Assistant setup, the OpenClaw brain integration, the eyes and voice service
  in `server/`, and the HA bridge.
- The optional robot body: hardware build docs (`README.md`, `docs/wiring.md`), the firmware, and the brain code
  that drives it. It keeps working, and the existing tests keep passing.
- Speaking on the Google Home by default, with the satellite's own speaker as a configurable alternative.
- Characters, voices and models stay customisable.
- Tests under `server/tests/`, and the changelog and release notes for each version.

## Out of scope

- V1. It's frozen as the `v1.0` release and is never changed.
- Replacing OpenClaw or Home Assistant. We integrate with them; we don't reimplement them.
- Cloud hosting of this service. It runs on the user's own machine.
- Exposing tokens or the camera beyond the local network.
- Recreating copyrighted characters' assets. Rocky's character is the user's to change, and none is shipped
  besides the text persona.

## Constraints

- OpenClaw is the brain, so this service does not make its own decisions about the house.
- Credentials are stored only where the component that uses them runs, and are never logged or sent anywhere
  else. In `server/.env`: the HA long-lived token and the OpenClaw hook token. In Home Assistant's config entry
  (set up through the HA UI): the OpenClaw gateway token used by the HA bridge. The gateway token is owner-level,
  so it is never put in `server/.env`, the repo or the docs examples, and the HA bridge is the only component that
  holds it.
- Audio for the Google Home must be served at a URL it can reach by IP address or a publicly resolvable name.
  `.local` names fail.
- The robot path must keep working.
- Firmware stays thin. New behaviour goes in the brain unless it physically can't.
- Python dependencies stay pinned in `server/requirements.txt`. Adding one is a deliberate decision noted in the
  changelog.
- The README's privacy section is updated whenever more data leaves the machine.
- Each release is a git tag plus a `CHANGELOG.md` entry that says what to reflash and what to reinstall.
