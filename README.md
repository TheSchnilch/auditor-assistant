# Auditor Assistant

A small set of files that guide an AI coding agent (for example Claude Code) on
how to support you during a smart contract security audit.

These reflect how I like an agent to work during an audit. They are a starting
point, not gospel: adjust the rules and job definitions so the agent does what
*you* want.

## What's here

- `CLAUDE.md` — the main guide. It defines the general working rules and the set
  of jobs the agent can be asked to do: search for bugs, generate an attack
  surface, explain code, write a PoC, validate a finding, and write a report. It
  is written to work for any smart contract language (Solidity, Vyper, Cairo,
  Move, Rust/Anchor, ...).
- `extra-information/` — reference docs the guide points to:
  - `GeneralValidityRequirements.md` — the bar every finding must clear before
    it is reported, including the feasibility gate and severity calibration.
  - `AttackSurface.md` — the format and rules for generating a per-file attack
    surface.

## Usage

Drop `CLAUDE.md` and `extra-information/` into the root of the repo you are
auditing (or your audit workspace). The agent picks up `CLAUDE.md` automatically
and follows it. Tweak any rule or job to fit your own workflow.
