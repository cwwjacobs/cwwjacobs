# Corey Jacobs

I build evidence-first infrastructure for AI systems: observable agent runs, deterministic verification, bounded authority, reproducible proof, and local-first tooling.

The common thread is simple: **probabilistic systems should leave deterministic evidence behind.**

## Current focus

**Agentic browser safety, prompt-injection defense, and observable web-agent execution.** I recently applied for an agentic browser position with Mercor, and the work below reflects the systems problems I care most about in that space: treating web content as untrusted data, constraining authority, detecting behavioral deviation, and leaving replayable evidence behind.

## Upstream contributor — kimi-k3-in-c

I contribute to [FareedKhan-dev/kimi-k3-in-c](https://github.com/FareedKhan-dev/kimi-k3-in-c), a low-level C inference project where checkpoint integrity, buffer ownership, streaming, and memory behavior can directly affect model correctness.

Two of my changes have been merged upstream:

- **[PR #6 — verify checkpoint downloads against Hub checksums](https://github.com/FareedKhan-dev/kimi-k3-in-c/pull/6)** — repaired the downloader around the supported Hugging Face CLI, pinned immutable Hub revisions, and added checksum verification so a same-size corrupted checkpoint cannot silently pass size-only validation. The verification path was explicitly tested by changing a byte without changing file size and confirming the corruption was rejected. Merged August 6, 2026.
- **[PR #13 — synthetic trunk streaming regression coverage](https://github.com/FareedKhan-dev/kimi-k3-in-c/pull/13)** — added checkpoint-free regression coverage for one-slot and two-slot trunk streaming, asynchronous prefetch isolation, ring wraparound, slot ownership, and failed-read publication safety. A mutation test deliberately defeats the one-slot guard and must fail, proving the regression test can actually detect the ownership error it protects against. Merged August 26, 2026.

Both changes turn silent correctness risks into explicit, testable invariants: **byte integrity at the checkpoint boundary and buffer ownership at the streaming boundary.**

## Selected work

### [DIF Defense](https://github.com/cwwjacobs/dif-defense)
Working research prototype for **behavioral prompt-injection detection in bounded agent workflows**. Compares observable traces against a frozen Kernel of forbidden tools, outputs, and state mutations; can use a known-clean baseline and returns bounded `clean` / `warn` / `compromised` verdicts without claiming access to hidden model reasoning.

### [Crumple Zone](https://github.com/cwwjacobs/crumple-zone)
Single-use Firecracker microVM evidence chamber (Build Target 1) for exercising an isolated Codex CLI against a synthetic poisoned MCP tool fixture. All model requests and tool calls cross host-owned mediators, raw guest output stays quarantined, and runs produce deterministic policy replays and hash-bound evidence envelopes (scripted mock provider in Build Target 1).

### [CINDERmVM](https://github.com/cwwjacobs/CINDERmVM)
Experimental Firecracker microVM containment runtime for untrusted LLM skills (passive `skill.md` inspection) and passive Chromium/CDP web inspection behind a pinned-DNS CONNECT proxy. Only bounded classifications, hashes, and HMAC-signed receipts cross to the trusted host; full guest transcripts are HPKE-sealed to an offline key.

### [Local Eval Foundry](https://github.com/cwwjacobs/local-eval-foundry)
Deterministic, provenance-bound AI evaluation infrastructure. Sealed scoring, reproducible benchmark packs, and auditable run receipts — evals that can be replayed, challenged, and verified instead of trusted.

### [Agent Flight Recorder](https://github.com/cwwjacobs/agent-flight-recorder)
Local-first observability for tool-using agents. Captures model calls, tool activity, state, checkpoints, replay evidence, exports, regression cases, and eval seeds.

### [Terminus Release Protocol](https://github.com/cwwjacobs/terminus-release-protocol)
Evidence-backed release machinery for AI capabilities. Runs controlled baseline/augmented pairs, admits claims through deterministic proof, and only renders release media after the evidence survives independent verification.

### [Zero Authority Witness](https://github.com/cwwjacobs/zero-authority-witness)
A receipt-bearing intake boundary for untrusted content. Converts external input into evidence-only data before LLM reasoning or action, with explicit authority and action gates.

### [Card Forge](https://github.com/cwwjacobs/Card-Forge)
Reusable workflow Cards, Stacks, Decks, Runs, and Receipts for AI-assisted work. Built around bounded instructions, provenance, operator approval, and portable execution packets.

### [Terminus XI Protocol](https://github.com/cwwjacobs/terminus-xi-protocol)
Deterministic watchdogs and admission rules for probabilistic systems. XI evaluates evidence against named boundaries and emits explicit ADMIT / REJECT outcomes with integrity receipts.

### [LocalParse](https://github.com/cwwjacobs/LocalParse)
A local-first JSON and JSONL browser tool. No backend, no account, no telemetry, and no upload path: files stay in the browser while you inspect, navigate, and export them.

## What I care about

- Evidence before claims
- Untrusted context as data, never implicit authority
- Reproducible receipts instead of plausible completion narratives
- Explicit failure states instead of silent scope expansion
- Local-first and operator-controlled workflows
- Systems that can be inspected, replayed, challenged, and verified

## Contact

**Corey Jacobs**  
Commercial licensing / project inquiries: **hello@gtdataworks.com** · **cjacobs@gtdataworks.com**

[Gold Trace Dataworks](https://gtdataworks.com) — evidence-bound dataset production  
[Terminus Protocol](https://terminusprotocol.io) — the U-KSL method and core canon

Most current releases are source-available under the PolyForm Noncommercial license. Repository-specific license files control permitted use.
