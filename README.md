# Heretic OS

**One agent operating system. Memory that never forgets, a code graph that knows what breaks, security that runs in the same loop. Every action approved, recorded and replayable.**

Heretic OS is a complete working environment for AI agents. It gives an agent what an operating system gives a program: a context window that is managed for it, a memory it can trust, a map of the code it works on, a security layer, and a ledger of everything it does. It runs on your machine, on a server, or fully air-gapped, with any model provider you choose.

Most agent tools are one organ: a memory service, a code index, a security scanner, a chat shell. Heretic OS is the body. The organs share one database, one event stream and one approval layer, so a finding in one is instantly usable by the others. Memory knows what the code graph knows. The security layer reads the same graph the agent reads. The audit trail covers all of it. Each organ is benchmarked against the specialist of its category; the system is what you get when you stop gluing six products together.

90-second walkthrough, no sign-up: [heretics.dev/experience](https://heretics.dev/experience.html)

---

## Architecture

```mermaid
flowchart TB
    subgraph UI["Interfaces — one live stream"]
        D["Desktop"]
        W["Web"]
        M["Mobile"]
        R["Remote / headless"]
    end

    subgraph CTRL["Control and approval layer"]
        AP["Approvals"]
        AU["Tamper-evident audit trail"]
        PO["Policy and modes: local · EU · air-gapped"]
    end

    subgraph CORE["Agent core"]
        LOOP["Agent loop and sub-agents"]
        CTX["Dynamic context window"]
        FW["Staged workflows and quality gates"]
    end

    subgraph ORG["Organs — one shared database"]
        MEM["Memory"]
        CI["Code intelligence"]
        SEC["Security analysis"]
    end

    subgraph MOD["Model providers"]
        CL["Hosted models"]
        LO["Local models"]
        MC["Any MCP-capable host"]
    end

    UI --> CTRL --> CORE
    CORE <--> ORG
    CORE --> MOD
    MC -.-> ORG
```

Every interface is a view onto the same running session. Start a task on the desktop, watch it from your phone, steer it from a terminal on another machine: it is one stream, not four copies.

---

## What it does

### A context window that is managed, not truncated

Long-running agents normally lose their past: the window fills, an early summary replaces the detail, and the detail is gone. Heretic OS treats the window as a view built from a database on every turn. Older material is folded into labelled, addressable regions; the original text is never deleted and any region can be reopened byte for byte. Relevant memory is surfaced to the agent on every model call without the agent having to ask for it.

### Memory that works like a colleague's

Decisions, facts, preferences and project history live in a persistent store that the agent can search, pin and reopen. Notes are scoped to the project. Writing to memory is cheap by design: folding itself makes no model calls, so keeping a long history does not become a recurring bill.

### Code intelligence

A local code graph of your repository: symbols, calls, inheritance, imports and value-level data flow. Ask who calls a function, what a change will break, which tests are affected, where the cycles and the dead code are, and what the minimum context is to understand a piece of code. The agent gets precise, budgeted answers instead of reading whole files. The same engine is available to other agents through MCP. See [Code Intelligence](#code-intelligence) below.

### Security analysis in the same loop

Secrets, dependency vulnerabilities against an offline advisory snapshot, infrastructure-as-code rules and taint analysis for injection-class bugs, all built on the code graph. Nothing leaves the machine unless you open the egress gate. Findings arrive as part of the agent's work and are enforced as quality gates before a stage can be called done.

### Approvals, audit and control

Every consequential action can require approval. Every action is written to a tamper-evident, replayable audit trail. Sessions can be steered, paused and stopped from any interface. Personal data can be erased cryptographically, which keeps the audit chain intact while the content becomes unrecoverable.

### Your models, your deployment

Run against hosted models, local models, or both. Run on a laptop, a server, or an air-gapped host. Heretic OS is the layer beneath the model, so changing the model does not change your memory, your graph or your audit trail.

---

## Evidence

Every figure below is a measurement with a stated corpus and comparison.

| What was measured | Result | Compared with |
|---|---|---|
| Long-term memory, LoCoMo, 1,540 questions, inside Mem0's own benchmark runner and scoring | **92.3%** (1,421 of 1,540), with a smaller answer model | Mem0's own published result on that runner: 91.56%, with GPT-5 as answerer and judge |
| Long-term memory, head-to-head under the same strict, independent judge | **0.685** | Mem0 open source, measured by us under the identical judge: **0.438** |
| Model calls spent on writing memory | **up to 10.4× fewer** | Mem0's open-source pipeline: 656 vs about 6,836 calls on a 50-scenario long-conversation corpus |
| Context sent to the model to answer code questions | **~21× less** | The same questions answered by reading the source files |
| Lossless context folding | **1,008 live folds, 1.0 byte-exact recovery, 1.0 recall, 0.0 false alarms** | Original text, byte for byte; 5,000-turn episode with 40 competing needles |
| Taint analysis precision, third-party Real-Vuln-Benchmark (22 applications), same scorer for every tool | **0.919** | GitHub CodeQL 0.949 · Semgrep CE 0.913 · Meta Pysa 0.824 |
| Call-graph precision, PyCG's own 119-case adversarial micro-benchmark, both tools run by us | **95.8%** | PyCG 96.2% |
| Code intelligence coverage | **39 languages parsed; 15 with deep call-graph and data-flow analysis** | Capability table generated from the code and checked in CI |
| Automated tests | **38,000+** | Full-suite collection in the continuous-integration run on master, all lanes green |
| Codebase | **1,250,000+ lines of Python**: 400,000+ in the product, 700,000+ in tests | Line count of every tracked Python file in the repository |
| Tools exposed to any MCP-capable agent host | **22** | Memory, context folding, code intelligence and task tools on one MCP server |
| Patent protection | **3 U.S. provisional patent applications**, filed July 2026 | USPTO electronic filing receipts |

Methods, corpora and run records are available for review on request.

---

## Code Intelligence

Code Intelligence is the engine that turns a codebase into a queryable knowledge graph, built so that an AI agent receives minimal, precise context instead of raw file dumps.

AI coding agents spend most of their context window rediscovering structure that does not change: who calls what, what inherits from what, where data flows. The engine extracts that structure once, keeps it current as the code changes, and serves it through token-budgeted, read-only tools.

| Capability | Detail |
|---|---|
| **Knowledge graph** | Entities and edges: calls, inheritance, imports and value-level data flow |
| **Always current** | Updates incrementally as files change and as commits land |
| **Change impact** | What a change will break, directly and transitively, and which tests must run |
| **Contract validation** | Detects violations of declared module contracts |
| **Dead code and cycles** | Found from the graph, not from text search |
| **Module boundaries** | Community detection reveals the de-facto structure of the system |
| **Centrality ranking** | The load-bearing code is read first |
| **MCP surface** | Read-only, token-budgeted tools for any MCP-capable agent host |

### Languages

39 languages are parsed into the graph. 15 receive the deepest treatment, with resolved call graphs and value-level data flow:

Python · JavaScript · TypeScript · Java · C# · Go · Rust · Kotlin · Swift · Scala · Dart · Haskell · OCaml · Solidity · Zig

The remaining languages (including C, C++, PHP, Ruby, Bash, SQL, HCL, Vue, Svelte and more) contribute symbols, imports and high-confidence call edges.

The graph is the foundation of the security layer: the taint analysis in Heretic OS runs on the same value-level data-flow edges the agent queries.

---

## Source and access

Source code is private. Access for reviewers is available on request — contact murat@muratsuer.eu

[heretics.dev](https://heretics.dev) · [muratsuer.eu](https://muratsuer.eu)
