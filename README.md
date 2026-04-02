# OpenClaw Skills Lab

Prototype sandbox for testing a small set of workflow skills inspired by oh-my-codex, but rewritten from scratch for a lighter OpenClaw-style workflow.

## Goals

- keep the UX ideas that feel strong
- avoid OMX-specific runtime plumbing
- test whether the command surfaces are genuinely useful in practice
- iterate based on real usage, not theory

## Phase 1 Skills

- `plan`
- `research`
- `ulw`
- `autopilot`
- `cancel`

## Phase 2 Skills

- `security-review`

## Design Principles

- Each skill must have a sharp identity.
- Each skill must say when to use it and when not to use it.
- Skills should compose cleanly.
- Prefer simple, testable workflows over magic.
- Do not depend on OMX runtime/state machinery.
- Keep the instructions compact and operational.

## Expected Relationships

- `plan` clarifies and structures work.
- `research` investigates and synthesizes evidence.
- `ulw` runs independent lanes in parallel when that is actually beneficial.
- `autopilot` orchestrates the other skills for end-to-end execution.
- `cancel` stops the current workflow cleanly.

## Next Evaluation Questions

- Do these skill surfaces feel natural in actual chat use?
- Does `autopilot` help, or just add ceremony?
- Is `ulw` distinct enough from normal execution to be worth keeping?
- Should `research` stay broad, or split into search vs analysis later?
