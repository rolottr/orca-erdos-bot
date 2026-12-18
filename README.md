![Erdos Bot: an Orca coordinator mascot in glasses and a vest in front of a chalkboard of glowing graphs, number spirals, and proof trees, flanked by two small helper mascots](docs/assets/social-preview.jpg)

# Erdos Bot for Orca

A shareable [Orca](https://github.com/stablyai/orca) bot package for **Erdos Bot**, a coordinator bot that orchestrates a multi-model agent swarm attacking open Erdős problems with Lean 4 kernel verification, prior-work searches, tiered model routing, and cross-family blind reviews.

## What is included

This repository follows Orca's bot-package layout (`dev.orca.bot-sharing/bot.json`, `SOUL.md`, and `skills/<name>/SKILL.md`):

| Path | Purpose |
| --- | --- |
| `dev.orca.bot-sharing/bot.json` | Orca bot-sharing manifest (`schemaVersion: 1`): bot name, mascot look, purpose, agent hint, declared skills, and setup note |
| `SOUL.md` | Coordinator persona, prioritized goals, standing verification rules, worker tiering policy, reporting style, and safety guardrails |
| `skills/swarm-coordinator/SKILL.md` | End-to-end swarm coordination workflow: budgeting, target selection, briefs, waiting, stall handling, and reporting |
| `skills/prior-work-search/SKILL.md` | Required prior-work search, reading, verdict recording, and release-day recheck procedure |
| `skills/statement-check/SKILL.md` | Independent statement fidelity check: kernel bridge to upstream, non-vacuity witnesses, and blind back-translation |
| `skills/lean-gate/SKILL.md` | Mechanical Lean 4 verification gate (`tools/lean_gate.py`: `lake build`, `leanchecker` replay, axiom audit, bridge check) |
| `skills/blind-review/SKILL.md` | Cross-family blind proof review procedure (Lean and prose) |
| `skills/counterexample-hunt/SKILL.md` | CPU-backed counterexample and finite certificate search procedure |
| `skills/release-checklist/SKILL.md` | Pre-release and update verification checklist (human-gated external submissions) |

No personal memory, chat history, credentials, machine-specific paths, or connectors are included.

## Install in Orca

Orca's **New bot → From a link…** currently accepts Orca Cloud share links (`https://app.orca.dev/bots/share/<id>` or `orca://bots/share/<id>`) rather than raw GitHub repository URLs. You can install this repository in Orca using either method below.

### Option 1: Import from a local clone (recommended UI flow)

1. Clone this repository:
   ```sh
   git clone https://github.com/rolottr/orca-erdos-bot.git
   ```
2. In Orca's sidebar **Bots** section, click **+** → **New bot** → **Import from another app…**.
   - If Orca detects bots from other apps on your computer, click **From export** to switch to folder import.
3. Drop or choose the cloned `orca-erdos-bot` folder.
4. Name the bot (for example, `Erdos Bot`), choose your preferred computer and agent (Claude Code, Codex, Antigravity CLI `agy`, or any supported Orca agent), and click **Import**.
5. In the bot's first chat, review the import plan and approve it so the bot installs `SOUL.md` and all seven skills.

### Option 2: Copy directly into an Orca bot home

1. In Orca, create a new bot (**+** → **New bot** → **Start from scratch**) named `Erdos Bot` (Orca creates its home folder under `~/.orca/bots/<bot-folder>/`).
2. Clone this repository and copy `SOUL.md` and `skills/` into the bot's home folder:
   ```sh
   git clone https://github.com/rolottr/orca-erdos-bot.git
   cp orca-erdos-bot/SOUL.md ~/.orca/bots/<bot-folder>/SOUL.md
   cp -R orca-erdos-bot/skills/. ~/.orca/bots/<bot-folder>/skills/
   ```
3. Orca automatically links `skills/` into the agent skill folders (`.claude/skills` and `.agents/skills`) for every supported agent.

### Re-sharing via an Orca Share Link

Once Erdos Bot is installed in Orca, you can publish an unlisted Orca Cloud share link from the bot's **Settings → Share** page. That share archive uses the exact `dev.orca.bot-sharing/bot.json`, `SOUL.md`, and `skills/<name>/SKILL.md` structure stored in this repository.

## Pair with the companion toolkit

Erdos Bot coordinates workers using the scripts, prompt templates, and Lean gate from the public companion repository:

- **Companion toolkit:** [`rolottr/mining-science-erdos-swarm`](https://github.com/rolottr/mining-science-erdos-swarm)
- **Upstream Lean statements:** [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures)

To set up a research workspace for Erdos Bot:

1. Clone `https://github.com/rolottr/mining-science-erdos-swarm` and register your research workspace in Orca.
2. Copy `swarm.example.json` to `swarm.json` in your working repository and configure the agent CLIs you have installed (such as Claude Code, Codex, or Antigravity CLI `agy`), ensuring reviewer roles use a different model family than prover roles.
3. If your research workspace is separate from your clone of `mining-science-erdos-swarm`, set `SWARM_TOOLS` to the toolkit's `tools/` folder as described in the companion toolkit's README.
4. In Erdos Bot's chat, tell it which Orca workspace to coordinate and what problem targets or priorities you want to start with.

## License

MIT License — see [LICENSE](LICENSE).
