<div align="center">

<img src="docs/assets/logo.png" alt="HastyCR" width="160">

# HastyCR

![status](https://img.shields.io/badge/status-offline%20research-7c5cff)
![env](https://img.shields.io/badge/test%20env-Null's%20Royale%20(private%20server)-e8a316)
![python](https://img.shields.io/badge/python-3.10%20%7C%203.12-3776AB)
![engine](https://img.shields.io/badge/engine-headless%20game%20logic-22c55e)
![license](https://img.shields.io/badge/license-MIT-6b7280)

**Research into learning a Clash Royale-style real-time card game from replays and self-play, entirely offline.**

[Approach](#approach) · [Imitation](#1-imitation-learning) · [Reinforcement](#2-reinforcement-learning) · [Evaluation](#evaluation) · [Findings](#findings) · [Layout](#layout) · [Limits](#limits)

</div>

> [!IMPORTANT]
> HastyCR is an offline research project. Agents are trained and evaluated in a headless simulation of the game rules; the only environment used for testing has been **Null's Royale**, a private server. This repository contains no tools for connecting to official servers, no game binaries, assets or extracted engine files, and no trained weights.

<br>

## Approach

<p align="center"><img src="docs/assets/pipeline.svg" alt="Offline training pipeline" width="100%"></p>

A match is a sequence of decisions: every few ticks the agent either waits or plays one of four cards on an 18x32 tile grid. The policy is a transformer that reads the board as a set of tokens (units, towers, hand, elixir, recent plays) and outputs three heads: wait/play, which card, and which tile.

Training has two stages, both inside a headless simulation of the game rules, so every training row matches a real game state rather than a guess.

### 1. Imitation learning

The starting policy copies what people do. Public battle replays give the decks and the sequence of plays but not the full board, so each replay is **re-driven** through the engine: the recorded plays are fed in at their ticks and the engine produces the board the player actually saw. The policy then learns to predict the human's next action from that board (behaviour cloning, one cross-entropy loss per head).

What mattered:
- **Data volume over data quality, up to a point.** Hundreds of thousands of re-driven games beat a smaller set of top-ranked games alone; adding the top-ranked set on top helped.
- **Re-drive fidelity is the ceiling.** If the engine and the recording disagree, the label teaches the wrong lesson. Winner agreement between re-driven and recorded games is the check we track.
- **Imitation alone plateaus.** It learns the common answer, including common mistakes, and is unsure when to wait.

### 2. Reinforcement learning

The imitation policy is then improved by playing itself (PPO). Each update, workers play batches of games in the engine against a mix of opponents; the learner updates the policy toward actions that led to wins.

What mattered:
- **A KL anchor to the starting policy is essential.** Without it, and with a large learning rate, a strong model collapsed within about 20 updates.
- **Opponent mix.** Training only against the newest self overfits to its habits. A pool of frozen past models plus the original imitation model keeps it honest.
- **Ghost opponents.** Recorded human winners replayed as scripted opponents expose weaknesses self-play does not find.
- **Reward.** A plain win/loss reward is the baseline; shaping it is easy to get wrong.

Some components that took the longest to get right are not described here yet; they will be written up as the research continues.

<br>

## Evaluation

Every candidate is tested against a fixed reference in the engine:

- **Paired seeds.** Each deck pairing is played twice with the same seed and the sides swapped, so deck and card-order luck cancel.
- **Held-out decks.** Besides popular ladder decks, candidates play random legal decks they never trained on.
- **Controls.** Engine behaviour is checked against known outcomes (for example, an unblocked Hog Rider lands exactly seven tower hits) before any number is trusted.

| Measurement | Result |
|---|---|
| Imitation + RL policy vs held-out opponent, engine | 86.8% (200 games) |
| Same policy with placement search on the exact board | 93.5% (200 games) |

<br>

## Findings

- **Search is only as good as the board it searches.** On the exact board, a one-tile placement search adds about 7 points. On an approximate board it overrides good plays and loses.
- **Short look-aheads undervalue buildings.** A few seconds of simulation see a building's cost but little of its value.
- **Searching when the policy wants to wait hurts.** The agent plays too much; win rate drops sharply.
- **Engine wins do not transfer one-to-one.** A model that wins its engine gate at ~55% is not reliably stronger elsewhere; gates need held-out decks and larger samples.
- **Sampling the wait decision is costly.** Near-greedy play beats temperature-1 sampling by a wide margin.
- **Temperature and the wait bias drift together.** After each fine-tune the wait bias needs recalibrating or the policy stops playing at low temperature.

<br>

## Layout

| Path | What it is |
|---|---|
| `tools/league/model.py`, `obs.py` | Policy network and its token input. |
| `tools/league/realsim.py` | The headless engine behind a simulator interface. |
| `tools/league/engine_bc.py` | Imitation on replays re-driven in the engine. |
| `tools/league/actor.py`, `learner.py` | Self-play workers and the PPO learner. |
| `tools/league/gate.py`, `train_eval_cycle.py` | Paired-seed evaluation and the train/eval loop. |
| `tools/league/ghost_prep.py`, `meta_decks.py` | Ghost opponents and the deck pool. |
| `tools/league/controls/` | Engine sanity checks (unit hits, card battery). |
| `tools/realengine_redrive.py` | Re-driving recorded replays through the engine. |
| `tools/royale_scrape.py`, `ladder_pull.py` | Public replay and deck collection. |
| `sim/` | The project's first, simpler simulator and token model. |
| `docs/SCRAPING.md` | How the replay data is collected. |

<br>

## Limits

- The headless engine, the replay data and the trained models are not in this repository; the code assumes you built or collected them yourself.
- Engine results are measured against the engine. How well they carry over to other environments is an open question this project is still studying.
- Hero abilities and some newer cards are only partly supported.

<br>

<div align="center"><sub>MIT license · offline research · not affiliated with or endorsed by Supercell</sub></div>
