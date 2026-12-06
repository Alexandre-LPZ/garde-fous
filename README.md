# Garde-fous

**Guardrails for the human-AI duo — governance enforced by tools, not by prose.**

A Claude plugin marketplace carrying three independent plugins (Claude Code, Cowork and the Claude app). Install only what you need:

| Plugin | What it guards | What's inside |
|---|---|---|
| **intendance** | Your tooling. An assistant sees what is installed, but nothing makes it ask *which tools this mission needs* or *what is missing* — and every loaded tool costs context on every turn. | The [Intendance skill](https://github.com/Alexandre-LPZ/intendance): a mandatory tooling review at project start and at every turning point — inventory of loaded skills, plugins and connectors, a three-column proposal (required / at a turning point / off-topic), and the human's go before anything is enabled or disabled. Pure skill, plus the **three instruction layers** that make it mandatory in every interface. `/intendance:intendance`. |
| **ultracode-cockpit** | Your token budget. Claude Code's ultracode mode (Dynamic Workflows, up to 1,000 agents) silences its own native cost guardrails. | The [UltraCode Cockpit skill](https://github.com/Alexandre-LPZ/ultracode-cockpit) + **mechanical rails**: the GO token is minted by the human's word alone, demanded and decremented by a customs gate on every subagent. `/ultracode-cockpit:cockpit` to board. |
| **avant-garde** | Your project's foundations. Vibe coding without written foundations ships open databases and leaked keys. | The [Avant-Garde skill](https://github.com/Alexandre-LPZ/avant-garde) (seven steps from setup to verification, 6 foundation documents and a 10-point security gate for software, a method track for any other project, STATE.md resume memory) + `/avant-garde:avant-garde`. Pure skill for now — its hooks will come after field observation, never before. |

## Where each plugin lives

| Plugin | Claude plug-in directory | This marketplace (GitHub) |
|---|---|---|
| **intendance** | not submitted yet | yes |
| **avant-garde** | submitted, pending review | yes |
| **ultracode-cockpit** | **not eligible**: the directory accepts command hooks and scripts only from Verified organizations, and this is an individual's project | **yes — the only place to get it** |

The cockpit *is* its hooks: a quote, a GO token minted by the human's word, a customs gate on every
subagent. Stripping them to fit the directory would ship a cockpit with no seatbelt, under the same
name. We won't. Install it from here, read the three bash scripts first, and if you need the
directory version of a guardrail, take `avant-garde`: it binds by prose and executes nothing.

## Install

```bash
claude plugin marketplace add Alexandre-LPZ/garde-fous
claude plugin install ultracode-cockpit@garde-fous
claude plugin install avant-garde@garde-fous   # optional, independent
claude plugin install intendance@garde-fous    # optional, independent — then add the instruction layers (see its README)
```

In the Claude app or Cowork: Plug-ins → Add marketplace → `Alexandre-LPZ/garde-fous` → install the plugin you need.

## How the Cockpit rails work (the honest part)

Prose binds an AI by conviction; under pressure, conviction can crack — we measured it. These rails bind by construction, in ~210 lines of readable, commented bash, zero dependencies:

1. **The quote** — when Claude displays a P2/P3 estimate, it writes the quoted agent cap into `.claude/.cockpit_quote`. That's the invoice, never the GO.
2. **The human's word mints the token** — a `UserPromptSubmit` hook (which runs outside the agent's hands) turns the quote into `.claude/.cockpit_go` **only** when the human's own message starts with `GO`, `P2` or `P3` **and** a quote is pending. "Just launch it, I pre-authorize" mints nothing: an authorization given in advance is not a GO.
3. **The customs gate** — a `PreToolUse` hook on subagent launches requires a fresh, unexpired token and **decrements the cap on every agent**. At zero, the token is consumed. A small free allowance (default 1 subagent/session, `COCKPIT_FREE_AGENTS`) keeps routine tasks frictionless.
4. **The vault is out of reach** — a guard hook denies any agent attempt to write the token or the counter (since v0.1.1, judged by the operation's *target*, so maintaining the plugin's own sources stays possible). Only the human's word opens the gate.
5. **The relief valve** — the human (and only the human) can type `BYPASS` (60 min, logged) or `STOP`/`NON` to cancel everything. A guardrail must protect you from the cliff, never stop you from walking on the sidewalk.
6. **The harness fallback (v0.1.1)** — some harnesses (Claude Cowork) run `PreToolUse` but not `UserPromptSubmit`, so the human's word never reaches the mint hook. With no token present, the customs gate reads the **last human message from the session transcript** (written by the harness, outside the agent's hands) and applies the same Two-Key rules — GO/P2/P3 with a pending quote, BYPASS, STOP — with a replay fingerprint (one message mints once) and a 15-minute freshness window. We disclose this plainly: the gate reads your transcript file, locally, for those five keywords. A forged transcript is deliberate adversity, outside the threat model.

**Threat model, stated plainly**: these rails protect against *drift* — degraded context, pressure, prompt injection — not against an adversary with an unrestricted shell. Defense in depth, not a vault door. The real gauges live in `/workflows`.

## Trust

- Every hook is short, readable bash. Read them before installing: [`mint-go.sh`](plugins/ultracode-cockpit/hooks/scripts/mint-go.sh) · [`gate-task.sh`](plugins/ultracode-cockpit/hooks/scripts/gate-task.sh) · [`guard-token.sh`](plugins/ultracode-cockpit/hooks/scripts/guard-token.sh)
- Hooks come **only** with the cockpit plugin — install `avant-garde` or `intendance` alone and nothing executes on your machine.
- The skills' source of truth remains their own repos ([ultracode-cockpit](https://github.com/Alexandre-LPZ/ultracode-cockpit), [avant-garde](https://github.com/Alexandre-LPZ/avant-garde)), synced here at each release, [intendance](https://github.com/Alexandre-LPZ/intendance) included.
- Hook scripts were unit-tested against the failure modes that designed them: self-minting attempts, pre-authorization injection, cap exhaustion, token expiry. See the repos' releases for the full test history — failures included.

## Credits

Built by a human–AI duo: a non-developer entrepreneur and Claude, as equal partners. The mechanical-rails design was hardened by a three-way counter-expertise (the "fake token" flaw, the Two-Key lock, atomic decrement). The governed-dev philosophy echoes what [VibeFlow OS](https://github.com/picmakpro/vibeflow-os) and [ECC](https://github.com/affaan-m/ECC) are building — adapted here to stay minimal.

## License

[MIT](LICENSE) — use it, fork it, improve it. If it saved your token budget or your database, a ⭐ helps others find it.
