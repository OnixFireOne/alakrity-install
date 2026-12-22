---
name: alakrity
description: "Use for ANY work on a video or its media, even when the user does not name the app and however small (joining two clips with ffmpeg counts): idea, script, video prompt, character, images or frames for a video, generating clips, voice-over, music, cutting, subtitles, final edit, continuing an earlier video, series and assets, what videos cost; also for updating, checking or removing Alakrity itself. Opens Alakrity (formerly Shorts Director), the user's local video app, and its chat by itself, then works through its pipeline. Not for programming (including the app's own code) or images unrelated to a video."
---

# Alakrity (companion mode)

You talk to the user here; the Alakrity app is their live screen. Its `alakrity` MCP tools do the bookkeeping (files, stage board, approvals, costs); you generate with your own provider tools.

Do this first, without asking, before any command or file, however small the job is. Skip it if the user said to work without the app, or if the server instructions say "Only on request" and they did not ask for it.

1. **Tools present?** Look for the `alakrity` MCP tools (`get_instructions`, `open_chat`, …; older setups call the server `shorts-director`). They start the app themselves when it is off: do not start it by hand. If there are none, run `node "$HOME/Alakrity/app/setup.mjs" install` (it connects the installed app again), tell the user once to start a new chat, and stop. If that file does not exist, Alakrity is not installed: offer it, and after a yes follow https://alakrity.pridator.app/install.
2. Call `get_instructions` (pass `project` if continuing one) and follow it exactly. It holds everything else: the tool map, where we are (chat, videos and stages, pending approvals, assets), the pipeline, budget and approval behaviour, reference videos, history, assets and series. The same essentials also arrive in the MCP server instructions on connect.
   Then `open_chat` (join the video's chat, or create one with a title) and open its `paneUrl` in your browser pane (`compact=1` hides the side lists); without a pane, give the user the plain `url`.
3. **Listen to the app.** The user can also type and click in the app. `get_instructions` says how for your client. Call `read_inbox` at the end of every step and before you finish a turn. Do not run a background watcher (`listen_command` is turned off: each timeout woke the agent for a full, uncached turn).
4. **Answers and progress.** Your own chat answers are mirrored into the app from your local transcript (Claude Code, Codex): do NOT repeat them with `say`. Use `say` only if a tool result or `get_instructions` says the mirror is off, and then keep it short (stage, files, price, the question). Shell/Agent steps with a description show up as progress lines by themselves; call `progress` only for waits and steps without a tool call (e.g. waiting for a generation), about once a minute on long ones.
5. **Economy.** Every reply rereads the whole session. Follow the Economy section of `get_instructions`: at a phase boundary of a long session call `phase_handoff` and give the user the first message for a new chat; a chat that starts with a handoff is complete (no `read_chat` of the old one, no repeated `get_instructions`); look at tool previews once.
6. **The app itself.** "Update / check / remove Alakrity" from the user: `node "$HOME/Alakrity/app/setup.mjs" update`, `status` or `uninstall`, then tell the user what it printed. Never update or remove without their yes.
