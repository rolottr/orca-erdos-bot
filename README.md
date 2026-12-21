![Erdos Bot: an Orca coordinator mascot in glasses and a vest in front of a chalkboard of glowing graphs, number spirals, and proof trees, flanked by two small helper mascots](docs/assets/social-preview.jpg)

# Erdos Bot for Orca

A shareable [Orca](https://github.com/stablyai/orca) bot package for **Erdos Bot**, a coordinator bot that orchestrates multi-model agent swarms attacking open Erdős problems with Lean 4 kernel verification, check-first falsification, dependency lemma maps, written stop rules, outside-the-box pathway discovery, prior-work searches, tiered model routing, and cross-family blind reviews.

## What is included

This repository follows Orca's bot-package layout (`dev.orca.bot-sharing/bot.json`, `SOUL.md`, and `skills/<name>/SKILL.md`) and ships the full 12-skill suite aligned with [`rolottr/mining-science-erdos-swarm`](https://github.com/rolottr/mining-science-erdos-swarm):

| Path | Purpose |
| --- | --- |
| `dev.orca.bot-sharing/bot.json` | Orca bot-sharing manifest (`schemaVersion: 1`): bot name, mascot look, purpose, agent hint, all 12 declared skills, and setup note |
| `SOUL.md` | Coordinator persona, prioritized goals, independent-desk & multi-host scaling rules, standing verification gates, worker tiering policy, and safety guardrails |
| `skills/new-pathways/SKILL.md` | Outside-the-box discovery: target-shape triage, proof-route credibility hierarchy, Explicit-Crossover Bridge & bounded-gap compute-first pricing, Lock-the-Win Rule, orthogonal simplification sprints, 5-line Banned-Graveyard Card, calibrated witness-first funnel & obstruction-breaking synthesis, kill-fast crucible, and hard kill switch |
| `skills/check-first/SKILL.md` | Lightweight local execution (`<= 10 s`, `<= 2 GB` via `tools/packet_gate.py run`), differential float-vs-interval printing, asymptotic/non-integer/functional stress fuzzing, code-bound constants, and mandatory `--self-test` planted violations |
| `skills/lemma-map/SKILL.md` | One-page per-problem dependency ledger (`_map.tsv` + `_map.md`) with earned status, weakest-premise derived status (`tools/lemma_map.py`), premise gating, and common blind-review packet inputs |
| `skills/stop-rule/SKILL.md` | Written stop criteria (`_stop.md`) fixed before work goes deep: progress tests, Margin-Dominance Pruning (pause after Gate 0 + Gate 1), Lock-the-Win enforcement, dated/seat-hour checkpoints, immediate stops, and obstruction notes |
| `skills/swarm-coordinator/SKILL.md` | End-to-end swarm coordination: parallel independent desks, Architecture-Freeze Before Lean, Margin-Dominance Pruning, tiered review cadence, Tier-0 bookkeeping (`tools/tick.py`), gain measurement (`tools/efficiency.py`), budgets, and reporting |
| `skills/prior-work-search/SKILL.md` | Required prior-work search (`erdosproblemaday.com`, GitHub, Formal Conjectures, open PRs on public AI-audit repos such as `BoltonBailey/formal-conjectures-ai-review`, Palomar, arXiv, Zenodo, OEIS, optional web hook), resilient retries, verdict recording, and release-day recheck |
| `skills/statement-check/SKILL.md` | Independent statement fidelity check: kernel bridge to upstream, non-vacuity witnesses, and blind back-translation |
| `skills/counterexample-hunt/SKILL.md` | Bounded CPU-backed counterexample and finite certificate search with mandatory calibration gate and independent cross-checking |
| `skills/lean-gate/SKILL.md` | Mechanical Lean 4 verification gate (`tools/lean_gate.py`: `lake build`, `leanchecker` replay, axiom audit, bridge check) with serialized compute-host builds |
| `skills/blind-review/SKILL.md` | Gate 0 pre-review audit (`tools/packet_gate.py`) followed by tiered cross-family blind proof review (fast-fail adversarial referee first, converged final stamp on the frozen digest) |
| `skills/release-checklist/SKILL.md` | Pre-release and update verification checklist (authorship consistency, scope honesty, human-submitted external releases, plus private-hold option for promising partial leads) |
| `skills/palomar-packaging/SKILL.md` | Palomar Registry packaging under the registry's current rules: Lean `module`-system port, `Challenge`/`Solution` split, `comparator.json`, `formalization.yaml`, `tools/palomar_check.py`, second-kernel dry runs, and human-submitted registry handoff |

No personal memory, chat history, credentials, machine-specific paths, or connectors are included.

## Scaling architecture

Erdos Bot scales cleanly from a single workspace to a multi-host setup:

- **Parallel independent problem desks:** run one desk per active target with a fixed share of provider slots and a disjoint compute core block (`jobs.allowed_cpus`), avoiding a single central admission bottleneck.
- **Persistent deep-turn authors + Tier-0 bookkeeping:** prefer two persistent authors per target (backed by mandatory `check-first` scripts and `lemma-map` gating) over short idea-lottery turns, while delegating routine inventory and ledger checks to `tools/tick.py`.
- **Optional specialized multi-host bots:** separate lightweight reasoning/coordination hosts from a dedicated Linux compute host running bounded cgroup jobs (`--cpus`, `--mem`, `--wall`), serialized Lean/Lake builds (shared absolute `--lock`, single allowed CPU, `LEAN_NUM_THREADS=1`), and smart OOM/PSI/swap checks (`tools/host_health.py`). Optional specialized bots can cover **Scout** (prior work), **Referee** (blind cross-family reviews), **Compute** (bounded searches), and **Lean** (bridges and kernel builds).

## Install in Orca

Orca's **New bot → From a link…** currently accepts Orca Cloud share links (`https://app.orca.dev/bots/share/<id>` or `orca://bots/share/<id>`) rather than raw GitHub repository URLs. You can install this repository in Orca using either method below.

### Option 1: Import from a local clone (recommended UI flow)

1. Clone this repository on your **local computer**:
   ```sh
   git clone https://github.com/rolottr/orca-erdos-bot.git
   ```
2. In Orca's sidebar **Bots** section, click **+** → **New bot** → **Import from another app…**.
   - Select your **local computer** as the target host (Orca disables local folder import when a remote host is selected).
   - If Orca detects bots from other apps on your computer, click **From export** to switch to folder import.
3. Drop or choose the cloned `orca-erdos-bot` folder.
4. Name the bot (for example, `Erdos Bot`), choose your preferred agent (Claude Code, Codex, Antigravity CLI `agy`, or any supported Orca agent), and click **Import**.
5. In the bot's first chat, review the agent-assisted import plan — verifying the proposed `SOUL.md` and all 12 skills before approving — so Orca installs only the bot payload cleanly.

### Option 2: Copy directly into an Orca bot home

1. In Orca, create a new bot (**+** → **New bot** → **Start from scratch**) named `Erdos Bot` and note its home directory (for example `BOT_HOME="$HOME/.orca/bots/erdos-bot"`).
2. Clone this repository, check that `SOUL.md` and `skills/` in `"$BOT_HOME"` do not contain files you want to keep, and copy them in:
   ```sh
   git clone https://github.com/rolottr/orca-erdos-bot.git
   BOT_HOME="$HOME/.orca/bots/erdos-bot"   # replace with your bot's actual home folder
   test ! -e "$BOT_HOME/SOUL.md" && test ! -e "$BOT_HOME/skills"   # preflight: stop if files already exist
   cp orca-erdos-bot/SOUL.md "$BOT_HOME/SOUL.md"
   mkdir -p "$BOT_HOME/skills"
   cp -R orca-erdos-bot/skills/. "$BOT_HOME/skills/"
   ```
3. Orca automatically links `skills/` into the agent skill folders (`.claude/skills` and `.agents/skills`) for every supported agent.

### Re-sharing via an Orca Share Link

Once Erdos Bot is installed in Orca, you can publish an unlisted Orca Cloud share link from the bot's **Settings → Share** page. Orca exports a filtered package containing only the allowed package paths (`dev.orca.bot-sharing/bot.json`, `SOUL.md`, and `skills/<name>/SKILL.md`), excluding repository-only files such as `README.md`, `LICENSE`, `scripts/`, `docs/`, and `.github/`.

## Pair with the companion toolkit

Erdos Bot coordinates workers using the scripts, prompt templates, and Lean gate from the public companion repository:

- **Companion toolkit:** [`rolottr/mining-science-erdos-swarm`](https://github.com/rolottr/mining-science-erdos-swarm)
- **Upstream Lean statements:** [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures)

To set up a research workspace for Erdos Bot:

1. Clone `https://github.com/rolottr/mining-science-erdos-swarm` and register your research workspace in Orca.
2. Copy `swarm.example.json` to `swarm.json` in your working repository and configure the agent CLIs you have installed (such as Claude Code, Codex, Antigravity CLI `agy`, or opencode), ensuring reviewer roles use a different model family than prover roles.
3. If you use a dedicated Linux compute host for searches and Lean builds, set `jobs.host`, `jobs.root`, and `jobs.allowed_cpus` in `swarm.json`, and serialize Lean builds with a shared absolute `--lock`, a single allowed CPU, and `LEAN_NUM_THREADS=1` (`lake` itself has no `-j` flag).
4. If your research workspace is separate from your clone of `mining-science-erdos-swarm`, set `SWARM_TOOLS` to the toolkit's `tools/` folder as described in the companion toolkit's README.
5. In Erdos Bot's chat, tell it which Orca workspace to coordinate and what problem targets or priorities you want to start with.

## Validation

Run the repository validator and its built-in negative self-tests locally (also enforced in GitHub Actions CI):

```sh
python3 scripts/validate_bot.py
python3 scripts/validate_bot.py --self-test
```

## License

MIT License — see [LICENSE](LICENSE).
