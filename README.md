# Aleksandr Shulgin

Full-cycle engineer: bots, automation, websites, AI agents. I build systems that keep running without me.

Verifiable first: **[shulgin.is-a.dev/proof](https://shulgin.is-a.dev/proof/)** lists only links that open and can be checked in a minute.

### Machine-checked mathematics
An agent pipeline that produces Lean 4 / Mathlib proofs, used to contribute to **[google-deepmind/formal-conjectures](https://github.com/google-deepmind/formal-conjectures)**. Twelve PRs merged after maintainer review, every proof of mine checked by the Lean kernel (`#print axioms` clean, no `native_decide`):

- [PR #4245](https://github.com/google-deepmind/formal-conjectures/pull/4245): Erdos 1084, `f1(n) = n - 1` for unit-distance configurations on a line (merged June 15, 2026)
- [PR #4244](https://github.com/google-deepmind/formal-conjectures/pull/4244): Erdos 1052, the 24-digit unitary perfect number via a sigma-star multiplicativity API (merged June 22, 2026)
- [PR #4364](https://github.com/google-deepmind/formal-conjectures/pull/4364): Green's open problem 64, the statement formalized with three witnesses of non-triviality (merged August 14, 2026)
- [PR #4361](https://github.com/google-deepmind/formal-conjectures/pull/4361): Erdos 418, the Odd Noncototient Conjecture stated in Mathlib terms (merged September 2, 2026)
- [PR #6509](https://github.com/google-deepmind/formal-conjectures/pull/6509): Erdos 885, the `k = 4` case proved with an explicit witness from a computer search (merged September 23, 2026)
- [PR #4379](https://github.com/google-deepmind/formal-conjectures/pull/4379): Erdos 90, the statement linked to an external Lean disproof, not my proof (merged September 23, 2026)
- November 2026, four records linked to the Lean proofs in OpenAI's math release, not my proofs: Kaplansky's direct finiteness conjecture ([#7744](https://github.com/google-deepmind/formal-conjectures/pull/7744)) and its characteristic-zero idempotent case ([#7742](https://github.com/google-deepmind/formal-conjectures/pull/7742)), the Flint Hills series ([#7757](https://github.com/google-deepmind/formal-conjectures/pull/7757)), the Barker conjecture ([#7759](https://github.com/google-deepmind/formal-conjectures/pull/7759))
- [PR #9468](https://github.com/google-deepmind/formal-conjectures/pull/9468): cleanup, unused binders removed from two statements, the Mean Value Problem and Erdos 757 (merged December 9, 2026)
- [PR #10035](https://github.com/google-deepmind/formal-conjectures/pull/10035): Greenfeld and Tao's open question on continuous periodic tiling in the plane, stated with its solved variants as Lean 4 statements; the variants' proofs are not mine (merged December 10, 2026)

These are formalizations of known results and statements, not solutions of open problems.

### Open source
- [curated-claude-code](https://github.com/Sanexxxx777/curated-claude-code): a small, vetted, self-evolving harness for Claude Code
- [teardown](https://github.com/Sanexxxx777/teardown): weighs someone else's repository by counting its code, with a measured dataset of 138 trending repos
- [slopcheck](https://github.com/Sanexxxx777/slopcheck): a linter for the tells of AI writing, no model and no network, exits non-zero for CI
- [palette-lock](https://github.com/Sanexxxx777/palette-lock): locks an AI-generated image to an exact palette after generation, then measures how close it landed
- [server-hardening-playbook](https://github.com/Sanexxxx777/server-hardening-playbook): every item is failure, fix, verify
- [evidence-to-skill](https://github.com/Sanexxxx777/evidence-to-skill): untrusted source material into attributed AI skills through evidence gates
- [once-guard](https://github.com/Sanexxxx777/once-guard): a Claude Code hook that refuses to re-run a risky command whose last outcome is unknown (ssh exit 255, timeout, hidden exit code)
- [transcript-drift](https://github.com/Sanexxxx777/transcript-drift): tells you when the Claude Code transcript format changes, and in which version
- [lean-statement-lint](https://github.com/Sanexxxx777/lean-statement-lint): text-only checks that a Lean 4 statement means what it says, precision measured on formal-conjectures
- [agent-census](https://github.com/Sanexxxx777/agent-census): which skills, subagents and MCP servers your agent was offered and never used
- [secret-fence](https://github.com/Sanexxxx777/secret-fence): a PreToolUse hook that keeps secret values out of the agent transcript
- [QwertySwitcher](https://github.com/Sanexxxx777/QwertySwitcher): native macOS layout auto-switcher, free, 872 automated checks

### Also
Unattended trading infrastructure (Python with a Rust hot path), 13 live UI mechanics with sources at [shulgin.is-a.dev/lab](https://shulgin.is-a.dev/lab/), client websites, a free 152-FZ site check.

Site: [shulgin.is-a.dev](https://shulgin.is-a.dev) · Email: sanexxx777@gmail.com · Telegram: [@Aleksandr_NFA](https://t.me/Aleksandr_NFA)

Open to remote roles (contract, part-time, full-time): AI/LLM engineering, Python backend, bots and automation. Business orders (websites, bots, integrations) are always open. GMT+10, async-friendly.
