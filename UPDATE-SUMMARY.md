# pstack update 101b274dd9 -> ddb8f8d2a0 (0.15.25 -> 0.15.51)

Review branch: `update/ddb8f8d2a0` (delivered as `smvlx/pstack-update`). Status: **ported — gate clean, tests green.**

## Upstream change
618 files changed, +35792 / -5801. A large restructuring: upstream inlined most `references/*` prompt files into their skills and added a formal-verification stack.

New skills: `statechart` (Lean/TLC formal verification, with its own `scripts/` + test corpus), `create-formal-verification-skill`, `maintain-formal-verification-skill`, `reframe`, `no-prose`, `ketchup-video`, and `skills/poteto-mode/worker.md`.

Removed upstream (so removed here): `skills/poteto-mode/playbooks/orchestrate.md`, `skills/poteto-mode/scripts/check-plan.*`, `skills/poteto-mode/scripts/orch/*`, and many `references/*` files now inlined (`architect`, `how`, `interrogate`, `reflect`, `why`).

## What was ported

The port mapping (CLAUDE-PORT.md §4) was re-applied to every conflicted/changed file. Highlights:

- **Wholesale port files** (kept port's Claude Code body, carried upstream's new behavior by hand): `setup-pstack` (added step 8 "Offer a formal verification skill"; dropped retired model roles from the written `models.md` shape), `poteto-help` (added rows for the new skills; `/no-prose`, `/make-bot-ui`), the Subagents section of `poteto-mode/SKILL.md`.
- **Taken from upstream + re-mapped tokens**: `architect`, `why`, `how` (explainer spawn → `Agent` `subagent_type: "general-purpose"` + "Do not edit files."), `interrogate` (`generalPurpose` → general-purpose Agent subagent), `reflect` (`.cursor/skills` paths → Claude Code skill paths), `babysit` / `opening-a-pr` (Graphite/Origin → `gh` + plain git; deslop → `simplify`).
- **Playbooks** (`feature`, `bug-fix`, `perf-issue`, `autonomous-run`, `autopilot-full`, `autopilot-stack`, `multi-phase-plan`, `shipping`, `eval`): carried upstream wording deltas while keeping the port's GitHub/worktree/model mappings. `eval.md` took upstream's statistical-rigor content, mapped to the port's transcript path and model scheme.
- **`worktree-audit.sh`**: carried upstream's GNU/BSD `stat` portability fix while keeping the port's two-dir transcript loop.
- **`models.md` + `setup-pstack`**: dropped roles whose skills no longer fan out (how explorer, why investigators, why synthesizer, reflect tooling, reflect judgment/divergent/synthesizer, architect runners); kept how explainer, arena, swarm, interrogate, recall.
- **`port/agents/` (installed copies, UPDATING.md §4)**: carried upstream's `agents/poteto-agent.md` model pin (`claude-opus-5-5-xhigh-fast` → `model: opus`) and `agents/comment-sicko.md` how/why reword.
- **New skills** mapped where needed: `no-prose` (`.cursor/rules|skills` → `.claude/skills`), `maintain-formal-verification-skill` ("step by step" → "one step at a time"). `statechart`, `reframe`, `ketchup-video`, `create-formal-verification-skill`, `worker.md` had no banned tokens.

## Gate
`node scripts/check-port.mjs` → **0 failures**, 5 Cursor mentions to eyeball (all deliberate port-contract explanations in `port/entry/SKILL.md` and the `poteto-mode` header).

## Tests
`cd skills/poteto-mode/scripts && bun test` → **54 pass, 0 fail** (after `bun install`, which pulls `commander`).

## Not ported / notes
- `docs/`, `automations/`, and the top-level `agents/` snapshot are upstream-verbatim by design (gate-excluded; only `port/agents/*` and `port/entry/` install). They still carry Cursor references, as in prior releases.
- The new `statechart` test corpus (`skills/statechart/scripts/test/*`) needs Lean/TLA+ toolchains and was not executed; its sources passed the gate. UPDATING.md only requires the `poteto-mode/scripts` suite.

## Apply after review
```sh
scripts/apply-update.sh
```
