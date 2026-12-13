---
verblock: "13 Dec 2026:v0.8: gc - globalfold: seat, estate, deps and CI made current"
---

# Restart Context

## Where things stand (2026-12-13)

The project is done to its charter. ST0001 to ST0005 are closed. Nothing is queued, and hv decides the next unit. `intent/wip.md` lists the candidates and the backlog.

- **The seat.** The whiteboard uses the `solo` profile. gc (Generalist Claude) works the project and is the mediator. It talks to hv directly and records each ruling on hv's board. The cc seat from before is still registered and paused. `intent wb show cc` shows its 18 watch-outs from the five threads. `intent wb profile terms` defines the words.
- **The estate.** A Desk session controls the slots on this host. Ask it for a slot with `intent estate slots ask` before a build or a test. A Desk relay that quotes hv is hv's word. The Desk's own word covers slots only.
- **The dependencies.** `arca_cli` is pinned to tag v0.5.0, its newest tag. It takes `arca_config` and `optimus` from GitHub on their `main` branches, so each `mix deps.update --all` moves them. hv's deps order of 2026-12-13 moved `mix.lock`. The gate was green on the new lock: 484 passed (90 doctests, 394 tests), and credo `--strict` found no issues in 790 mods/funs.
- **The toolchain.** Erlang/OTP 29 and Elixir 1.20.5 are installed. Riffle has no `.tool-versions` pin.
- **CI.** `.github/workflows/ci.yml` runs `mix gate`. It runs only when started. `bin/devbin ci --ref <ref> --wait` starts it and reads the verdict. `bin/devbin ci-state` reads the verdict on a commit.

## Read these first

- `intent/docs/bedrock.md`: the eleven architectural commitments, each bound to the fence that holds it. A contradiction with this document is a bug in the contradicting document. Read it before you write code.
- `README.md`: what Riffle is, the shape, how to run it, and where everything else is.
- `intent/wip.md`: DOING and TODO, and what each TODO waits on.
- `docs/pred-language.md`: the `.pred` language. The loader checks every snippet in it, and the evaluator checks every expression.
- The steel threads, with `intent st show <ID>`. ST0005 holds the documentation discipline (DD-1 to DD-10, in its `design.md` and `impl.md`). ST0004 holds the service and the CLI, ST0003 the pattern layer, ST0002 the waist and ST0001 the engine.
- `intent/llm/MODULES.md`: the Highlander registry. It covers the five layers and the test-support modules.

## The shape, in one line

Five layers, each naming the one below it and named by none of them. A fence holds each part of that statement.

```
argv --> Riffle.Cli (thin: parse, one call, render)
             |
             v
         Riffle.Service (the way in: rows in, a Result out; names no CLI framework)
             |
             v
         Riffle.Sia (the edge)  -->  {ctx, emissions}
             |          |
             |          +--> Riffle.Ctx.Knot.tick/2   (pure, total, the only transition)
             +--> Riffle.Predicate.Loop.filter/2      (impure: cache behind a process)
```

`Riffle.Sia.run(ctx, source, input, opts)` stages a pipeline one loop at a time. A stage is a loop, and its identity is the loop's own name. The impure evaluation occurs only between two `tick/2` calls. `Riffle.Service.run/1` is one level up, and every caller enters there. The CLI, the mix task and the escript are three doorways to one argv parser and one service.

## Decisions that stand

Do not reopen these without new information.

- Riffle ships no `config/` that points `:default_pipeline` at `Riffle.Sia.DefaultPipeline`. That would make the example the default for every user.
- `docs/` holds one file, the `.pred` language reference. devbin help and `--help` own the command surface, and `bedrock.md` owns the architecture. A second copy of either would drift. hv ratified this on 2026-08-11.

## Invariants (do not regress)

- Zero source-project traces in `lib/` and `test/`. `extrication_gate_test.exs` enforces this. `intent/` and the README are the declared exception.
- The five layers name each other only in the one permitted direction. `boundary_fence_test.exs` holds the engine, the waist, the pattern layer and the service, on the AST. `cli/thin_coordinator_fence_test.exs` holds the CLI to the service.
- One argv parser. In `cli/mix_task_test.exs`, the mix task names the framework and no Riffle module.
- The knot stays pure. `purity_fence_test.exs` walks the compiled call closure.
- The knot is the only transition. `single_transition_fence_test.exs` checks both spellings of update syntax.
- Every perturbation gives a real emission and does not fall to the delivery floor. `delivery_floor_fence_test.exs` holds this.
- No derived claim outlives its evidence. `sia/evidence_fence_test.exs` holds this over a declared matrix of run shapes.
- A stage is a loop, and the count is what the pipeline declares. `service/stage_agnostic_fence_test.exs` holds this.
- Nothing swallows an error. `sia/no_rescue_fence_test.exs` allows no rescue in the pattern layer. `service/no_rescue_fence_test.exs` requires every rescue at the user-input boundary to name its type.
- Documentation claims are checked, by `docs/doc_conformance_test.exs` and `docs/pred_reference_test.exs`.
- A fence that cannot fail is not a fence. Mutation-check every new fence, and give it a positive control when its discriminator would otherwise never fire. In five threads, mutation testing found dead or weak tests again and again.
- The gate is green before every commit. It includes `credo --strict`, and warnings-as-errors covers test compilation.
- The archive (`~/Devel/_Archive/Multiplyer`) is read-only forensics.

## Where to go next

Nothing is queued and no thread is open. The next unit is hv's decision. `intent/wip.md` lists three candidates with the reason for each, and the backlog. Bring them to hv. Do not choose one and start it.
