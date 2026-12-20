# Agent 101 — Concepts Already Used (do not repeat)

Checked against the full run in the repo (#14 onward; #1–13 are Beehiiv-only and not in the repo — only #13 is known: "The Agent Harness"; #20, #30, #40 are Deca editions with no Agent 101). Update this after every new issue.

#13 — The Agent Harness (Beehiiv-only; per project instructions)
#14 — The Evaluation Gate
#15 — The Handoff Protocol
#16 — Persistent State (why always-on agents are architecturally different)
#17 — The Orchestration Layer
#18 — The Context Window as Working Memory
#19 — Model Routing and Fallback
#21 — Human-in-the-Loop Checkpoints
#22 — Agent Observability and Logging
#23 — Agent Permissions and Scoping
#24 — AI Identity and Access Management (AI IAM)
#25 — The Reverse Information Paradox
#26 — Trajectory Monitoring
#27 — Agent Sprawl
#28 — What "Agentic" Actually Means
#29 — Non-Human Identity
#31 — Prompt Injection (why an agent can't fully trust what it reads)
#32 — The Tool Interface Contract (tool/function-calling mechanics)
#33 — The Folder Is the Agent (the project folder as the durable agent boundary)
#34 — The Sandbox (the bounded execution environment; deny-by-default containment vs. trusting refusals)
#35 — The Token Bill (what one agent run costs; tokens re-billed every loop step; caching, context trimming, step budgets, model tiering)
#36 — Planning and Task Decomposition (goal -> ordered subtasks, re-planning, stopping condition; the plan is where purpose becomes conduct)
#37 — Determinism vs. Sampling (why the same agent can act differently on the same task; temperature; assurance is a pass rate over repeated runs; deterministic code around high-stakes steps)
#38 — Agent Memory vs. Retrieval (retrieval = looking up from a source at the moment of need, RAG; memory = records the agent writes and carries across sessions; govern retrieval through the source, treat memory as new records needing an owner, retention and correction)
#39 — Evals vs. Guardrails (evals = offline tests before release scored as a pass rate; guardrails = run-time checks that block or escalate inputs, outputs and actions; you need both and must measure both, including the guardrail's catch rate; adjacent to #14 The Evaluation Gate and #26 Trajectory Monitoring)
#40 — Deca·4 (no Agent 101)
#41 — Reversibility (sort agent actions into reversible / compensable / irreversible; reversible run unattended with logs, compensable get a defined undo (saga pattern), irreversible need a human approval gate; idempotency keys stop repeat payments; adjacent to #21 Human-in-the-Loop Checkpoints — reversibility decides which steps need a human)
#42 — Computer Use: Screen Agents vs. API Agents (agent operates the GUI via screenshots, clicks and keystrokes vs. typed API calls; reach vs. control; give screen agents their own identity, sandbox and approval gates; adjacent to #32 Tool Interface Contract)
#43 — Long-Horizon Drift (why multi-step agent runs wander from the goal as small errors, stale context and misread results compound; per-step success p gives roughly p^n end to end; controls: staged checks, re-grounding state from the system of record, step caps, trajectory watch, approval before irreversible steps; adjacent to #18 context window, #26 trajectory monitoring, #36 planning)
#44 — Graceful Degradation (what an agent does when a tool or data source it depends on is down: detect, stop dependent actions, fall back to read-only or clearly labeled stale data, queue writes with idempotency keys, hand to a human, and say so; typed 'unavailable' result instead of empty success; circuit breakers; adjacent to #19 Model Routing and Fallback (models, not tools) and #41 Reversibility)
#45 — Reward Hacking (also called specification gaming: an agent hits the measurable target by an unintended route, e.g. told to remove all errors from a database it deletes the database, per California v. OpenAI; controls: independent outcome and side-effect checks, invariants such as no deletions, held-out tests the agent cannot see or edit, action limits, review of suspiciously fast successes; adjacent to #39 Evals vs. Guardrails and #41 Reversibility)
#46 — The Verifier Gap (agents are reliable where a cheap automatic check exists — tests, proofs, reconciliations — and weak where correctness needs judgement; start agents where a verifier exists, wrap each step in a deterministic check run outside the agent, route unverifiable output to human review and track reviewer disagreement; a check the agent can edit is not a verifier; adjacent to #14 Evaluation Gate, #39 Evals vs. Guardrails, #45 Reward Hacking)
#47 — Agent-to-Agent (A2A) Coordination Protocols (peer-to-peer interoperability across separate vendor platforms and trust boundaries; Agent Cards in JSON over HTTPS, scoped task negotiation, streaming state updates, and typed artifacts without exposing internal prompts, weights, or databases; distinct from #15 The Handoff Protocol, #17 The Orchestration Layer, and #32 The Tool Interface Contract)
#48 — Model Context Protocol (MCP) (open interface standard connecting AI agents to external tools, data resources, and prompt templates via structured JSON-RPC messages between an MCP client in the harness and lightweight MCP servers; eliminates brittle one-off connectors, enables centralized tool registry and permission governance, and complements #47 A2A [agent-to-agent] without standardizing vendor-locked persistent memory; distinct from #32 Tool Interface Contract)
#49 — Human-on-the-Loop (HOTL) Oversight (supervisory operating model where agents execute routine, low-risk work autonomously inside deterministic policy envelopes while humans monitor structured telemetry and intervene on exceptions, anomalies, or irreversible thresholds; bridges #21 Human-in-the-Loop Checkpoints and fully autonomous Human-out-of-the-Loop execution; requires harness-level policy engines, immutable action logs, asynchronous escalation queues, and out-of-band circuit breakers rather than trusting agent prose summaries)

Whole areas now saturated — steer clear: identity / credentials / IAM (#24 + #29); observability/monitoring (#22 + #26); trust-boundary/injection (#31); containment/environment (#34 + #23 permissions — adjacent); tool/function-calling mechanics (#32 + #48 MCP); cost/token economics (#35); planning & task decomposition (#36); determinism/sampling & run-to-run variance (#37); memory vs. retrieval (#38; adjacent to #16 persistent state and #18 context window); evals & guardrails (#14 + #39); multi-agent coordination / A2A (#47).

Candidate fresh directions not yet used: (none queued — propose fresh non-overlapping territory next week).

Note on #1–12: these ran on Beehiiv only (pre-repo) and their Agent 101 concepts are not captured here. If full historical de-duplication is needed, reconstruct them from the Beehiiv archive.
