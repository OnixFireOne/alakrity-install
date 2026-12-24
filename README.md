# Alakrity

**Make AI videos step by step with the agent you already use.**

Alakrity is a local app that works together with Claude Code, Codex and Antigravity. You talk to your agent; Alakrity
is the live screen next to the chat. It leads each video from idea to finished clip, checks prompts before you pay for a
take, asks before every paid step and keeps the costs.

> **Beta.** It works, it changes often, and some things are not tested yet (see [What is tested](#what-is-tested)).

## Install

Say this to your agent:

```
Install Alakrity from https://alakrity.pridator.app/install
```

The agent does the rest and tells you when to open a new chat. You type no commands. You need Node.js 22.13 or newer;
if it is missing, the agent offers to install it.

Then, in a new chat, ask for a video:

```
Make a short about a fox in the snow
```

## What it does

- **A pipeline, not one prompt.** Idea, brief, references, checked prompt, generation, review. Each step waits for you.
- **Fewer paid retakes.** A prompt is checked against rules learned from real failed takes before anything is generated.
- **No surprise spending.** Every paid step shows an estimate and needs your yes. Costs are kept per video.
- **Everything in one place.** Stages, files, takes, approvals and costs of every video on one screen.
- **Your own way of working.** Change the pipeline by talking to the agent, or make your own.

Alakrity does not generate video itself. Your agent uses a generator you connect, for example Higgsfield or Dreamina,
and that service charges you directly. You need none for the idea, brief and prompt.

## Update or remove

Say "Update Alakrity" or "Remove Alakrity" to your agent. Removing keeps your videos and data.

## What goes where

| | |
|---|---|
| The app | `~/Alakrity/app` |
| Your videos and data | `~/Alakrity/alakrity-workspace` |
| In your agents | an MCP server named `alakrity` and a skill; old settings are saved in `~/.alakrity` first |

The installer is one readable file: [setup.mjs](https://alakrity.pridator.app/setup.mjs). It checks the download against
a published checksum. If a new version does not start, the previous one comes back.

## Privacy

Alakrity runs on your computer: videos, prompts and history stay there and are never uploaded. The app asks its site for
new versions and the pipeline list, and the site counts downloads as daily totals. Anonymous usage counts are sent only if
you say yes; you can see exactly what is sent, or turn it off, at any time. Your agent and the generators you use still see
what you send them.

## What is tested

| | |
|---|---|
| macOS with Claude Code | installed, used and updated from the phrases above |
| macOS with Codex | installed and used from the command line. Codex protects its own settings folder, so it may ask you to allow the installer; that step in the Codex app is not tested yet |
| Antigravity | supported by the installer, not tested yet |
| Linux | install, update and removal checked on Debian, Ubuntu, Fedora and Alpine (in containers); a real agent chat is not tested yet |
| Windows | should work, not tested yet |

## Problems and ideas

[Open an issue](../../issues/new/choose). Please leave out passwords, keys and private files.

## Licence

Free for personal and commercial work. What you make is yours. Redistributing, reselling or re-hosting the app or its
official pipelines is not allowed. Full terms: [LICENSE](LICENSE). The app's source code is not in this repository.
