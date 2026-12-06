# Changelog

## 0.2.1

Captcha resolution follows the environment policy, and Witness stops short of solving puzzles.

- `/witness:captcha` and `references/captcha.md` describe one rule: the environment policy sets the strategy order (`test_keys`, `solver_service`, `human`, `block`), never the agent.
- `solver_service` runs only when the policy lists the domain, the key is a vault reference, the cost fits the limit, and one `witness.captcha.resolved` event is written. Otherwise the next strategy runs.
- Removed: vision, coordinate, and audio solving, silent bypass, token replay, and token injection as a strategy of its own. Injection stays only as the delivery step of `test_keys` or an authorized `solver_service`.
- `witness.config.json`: `captcha.environments.{env}.strategies` replaces `strategy`. The old value is still read (`test` and `mock` as `test_keys`, `human` as `human`, each followed by `block`). `captcha.solver.*`, `maxSolveAttempts`, and `storeTokens` are gone.
- `captcha-state.json` records the resolution event and accepts the `solving` status.
- The package test fails if a removed strategy comes back.

## 0.2.0

Witness reads the repository and acts, and it can prove the layers under the browser journey.

- Discovers the project name, environment, base URL, test commands, and connected MCP tools before asking. A question remains only when two hosts disagree, a production write is required, or a tool must be installed.
- `/witness:suite` runs the unit, integration, mutation, or e2e command the app already declares. Pass requires exit code 0 and a quoted excerpt in `suite.json`.
- A diff of a function or route points at that layer. An observed screen stays on the `.feature` and `/witness:run`.
- Mutation evidence is the tool report (killed, survived, timeout). No mutator is installed unless you agree.

## 0.1.0

First release of the Witness QA plugin for Cursor, Claude, and Codex.

- Records only observed steps in flow JSON and writes the exact Gherkin journey, one When per step.
- Skills for init, explore, map, spec, mission, run, captcha, repro, debug, heal, gaps, report, and affected.
- Proves behavior with Playwright MCP. When computer-control is already connected, a fast proof runs on the machine without Playwright code.
- QA agent, Cursor session-start hook, and templates for Playwright, Jam, and optional computer-control.
- JSON schemas for config, flows, results, failures, captcha state, HAR, and media.
- Marketplace catalogs for Claude Code and Codex, and the Cursor plugin manifest.
