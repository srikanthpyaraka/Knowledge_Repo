---
title: "Anthropic just mapped out the 5 primitives of always-on agents. I built them locally without a cloud stack—and across 1.51B tokens, 24/7 background runs used just 0.41% of my quota : r/AI_Agents"
url: "https://www.reddit.com/r/AI_Agents/comments/1xxhtk5/anthropic_just_mapped_out_the_5_primitives_of/"
author: ""
published: "2026-11-16T06:02:53.448Z"
source_type: "reddit"
captured: "2026-12-12"
signal_score: 95
verdict: "Direct"
stack: [Anthropic, William Hu, Go, bwrap, macOS Seatbelt, GitHub zjshen14/agy-hq, OpenClaw]
tags: [AI Agents, Architecture, Local-First, Token Optimization, Go, Anthropic]
why_saved: ""
tokens_used: 2376
asset_count: 0
---

## Core Claim
Always-on AI agents can run locally and reliably 24/7 without a cloud stack or excessive resource consumption by remaining dormant (0 tokens) 99% of the time, utilizing five structural plumbing primitives: an Event Inbox with upstream file-hash checks, decoupled schedules vs. follow-up timers, memory index deduplication, sandboxed round-trip approvals, and a quiet-by-default outbox.

## Architecture & Workflow Mechanics
1. Run a 15-second shell hash check before creating an event to skip unchanged polls at 0 LLM tokens and track auth errors separately.
2. Route incoming triggers into a file-locked local JSON queue with pending, leased, and done states, maintaining one active worker per scope.
3. Persist one-shot follow-up timers to disk so the worker can exit to zero tokens immediately and survive app restarts.
4. Pass a 48-hour log of delivered alerts alongside a <=80-line pointer index to prevent duplicate notifications and maintain high prefix-cache hits.
5. Enforce outbound isolation inside Linux bwrap or macOS Seatbelt to protect sensitive local paths like ~/.ssh.
6. Require a SHA-256 phone prompt for outbound actions, capturing rejection feedback back into the Event Inbox to loop and rewrite drafts.
7. Sort output actions through a quiet-by-default outbox verified by a millisecond 10-case evaluation suite to prevent notification spam.

## Hard Evidence & Benchmarks
- Across 186 real sessions (31,296 steps, 1.51B gross tokens), deep coding/research threads consumed 75.6% of quota with a 91.5% cache hit rate.
- Delegated subagents consumed 19.8% of quota with a 94.5% cache hit rate.
- Pinned main chat consumed 4.2% of quota.
- All 22 unattended background runs combined used 0.41% of quota (6.7M gross tokens, approximately 45k fresh input per run, handling 59 incoming events batched into 22 runs while 23 unchanged polls were skipped at 0 tokens).

## Trade-Offs & Limitations
- Silent background failures (where the agent crashes or token expires without raising an alert) are indistinguishable from normal idle days without explicit status-line checking.
- Requires local machine uptime and OS-level sandboxing dependencies (bwrap or Seatbelt).

## Key Snippets, Commands & Tables
```
./scripts/bootstrap.sh --demo
```

## Thread Counter-Arguments
- Silent failure modes make it difficult to determine whether an agent is successfully running or has quietly crashed/lost auth validity without a persistent status line showing the last successful run time and login status.

## Actionable Takeaways
- [ ] Implement an upstream 0-token shell hash check before triggering model execution to bypass redundant runs.
- [ ] Separate standing schedules from self-set one-shot follow-up timers and persist them to disk.
- [ ] Isolate background agent execution paths using OS sandboxing tools like Linux bwrap or macOS Seatbelt to protect private keys and SSH directories.
- [ ] Keep background execution quiet by default, routing alerts through a batched outbox tested with a deterministic eval suite.

## Connected Concepts
[[Anthropic]] [[William Hu]] [[Go]] [[bwrap]] [[macOS Seatbelt]] [[GitHub zjshen14/agy-hq]] [[OpenClaw]]
