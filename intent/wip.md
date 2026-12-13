---
verblock: "13 Dec 2026:v0.10: gc - globalfold on hv's fold order: DOING and TODO only"
---

# Work In Progress

## DOING

Nothing. No steel thread is open. `intent outstanding` gives the live state.

## TODO

### The next unit of work: hv's decision

Nothing is queued. hv chooses the next unit. Bring these candidates and their reasons to hv. Do not choose one and start it.

1. **A second consumer.** Most parts of Riffle have one consumer. For that reason some mechanisms do not exist: there is no fan-out registry, no subscriber table and no datasource layer. A second consumer, eg a fan-in source or a second pattern layer over the same waist, shows whether the separation is real. ST0004 was a partial test, and the separation held: the CLI was built with no change to the engine, the waist or the pattern layer.
2. **Publishing.** `mix hex.publish` is wired, but an external dependency blocks it. `arca_cli` is not on hex, and neither are its git dependencies `arca_config` and `optimus`. Hex cannot take Riffle while the CLI is a runtime dependency. The move of the arca packages to hex is on hv's plan. After that move, Riffle needs a version number and hv's decision.
3. **Streaming, persistence or a datasource layer.** The README says that these are not here yet. Each one is a steel thread. No consumer asks for one yet.

Two of the rulings below are small enough for one session: the perturbation and emission twins, and one error vocabulary at the loader boundary. hv can choose them in place of new work.

### Needs an hv ruling

- A socrates review of the structural twins in perturbation and emission. 7 of 10 pairs are the same field for field, and 4 knot transitions are only renames. Is that duplication, or does the type system do its job?
- Should the measured-surface fence parse `extrication-handoff.md`, or keep its transcription of it?
- One error vocabulary for malformed DSL text at the loader boundary. This changes a public contract.
- A socrates review of one recogniser for definition-argument shapes in `Dsl.Statements`.
- The roster. The cc seat from before the `solo` profile is still registered. It is paused since 2026-09-21 and has 36 live items. Retiring it is hv's roster decision. A retired seat keeps its board.

### Needs a steel thread

- Cache performance: a persistent_term flag and ets counters (ST0001 DD-9/M4).
- Source qualification of the cache key. The key is the predicate's name, so two sources that define the same name share one entry. ST0003 disables the cache where it tests equivalence.

### Needs an agent run, not an hv ruling

- A diogenes spec pass over the fence files.

## Context for LLM

Read `intent/restart.md` first. It says where things stand and points to everything else.
