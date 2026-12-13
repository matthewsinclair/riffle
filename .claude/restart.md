# Claude Code: restart focus

This file is the entry point, and it holds no state. `intent/restart.md` says where things stand, and `intent/wip.md` holds DOING and TODO.

## On wake

1. Run `/in-session` at the start, and after every `/compact` or context reset. It chains `/in-whiteboard pickup gc`.
2. Read `intent/docs/bedrock.md` before any code. It has eleven commitments, each bound to the fence that holds it. A contradiction with it is a bug in the contradicting document.
3. Read `intent/restart.md`, then `intent/wip.md`. `README.md` says where everything else is.

## Standing rules

- The gate is green before every commit. The gate is `mix gate` in `mix.exs`. Run its parts through `bin/devbin`: `check compile`, `check format`, `test mix --warnings-as-errors` and `test credo`. Ask the Desk for a slot first.
- Commit by explicit pathspec, never `-A`.
- Remotes are `local` and `upstream`. There is no `origin`. A push needs hv's word.
- A fence that cannot fail is not a fence. Mutation-check every new one, with `cp` backups. Never use `git checkout --` for this.
- A documentation claim that a machine can check gets checked. That is bedrock 11.
- The archive (`~/Devel/_Archive/Multiplyer`) is read-only forensics. `lib/` and `test/` hold zero traces of it.
