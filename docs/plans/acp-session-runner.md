# Issue plan: `acprun` — standalone sequential coding-session runner

> Status: **proposed** · Scope: **new standalone crate + executable** (own git
> repo, `cargo install`-able, runs anywhere) — *not* a rustmetrics subcommand ·
> Implementation follows the `std-dev` flow (schemas first, type-first, tests,
> conventional commits). This document is the issue body / implementation plan.
>
> Tracking: issue #1 on `Electron/rustmetrics` holds this plan until the
> `Electron/acprun` repo exists (created in M0, issue re-posted there).
> Name `acprun` verified available on crates.io (alternatives: `acp-run`,
> `acp-runner`, `acpseq`).
>
> **Fact-check (2026-11-27, against official pi docs & changelog v1.6.1):**
> pi has **no native ACP mode** → pi is driven **directly via its CLI**
> (`pi --mode rpc`, the official headless protocol). ACP remains an optional
> backend for other agents. See §4 for sources.

## 1. Summary

**`acprun`** is a small standalone Rust binary: a terminal UI that drives
**coding-agent sessions** against a **local llama.cpp model**. Because a local
model serves only **one request at a time** and llama.cpp reuses the KV cache
only for a **shared prompt prefix**, the runner executes sessions
**sequentially** with a simple, predictable rule: **drain the running
session's queue first (session affinity), then serve the oldest pending
request overall (global FIFO)**.

The primary agent is **pi**, executed via its **native RPC CLI**
(`pi --mode rpc`, JSONL over stdin/stdout — the officially documented
headless protocol; pi does not speak ACP natively). pi connects to llama.cpp
through its **built-in llama.cpp provider** (`LLAMA_BASE_URL` /
`LLAMA_API_KEY` env vars). An optional **ACP backend** (Agent Client Protocol,
JSON-RPC over stdio) supports other agents that do speak ACP.

A project can host **many independent sessions** — each submitted task opens
its own session/conversation (task 1 → `a#1`, task 2 → `a#2`, task 3 → `a#3`),
and follow-ups can be fired at any of them in any order, alongside tasks in
other projects. Everything is queued, nothing is lost, and the dispatch order
is deterministic: follow-ups keep their session's prompt cache warm; everyone
else is served strictly first-come-first-served. Sessions, queues and
transcripts persist in a **JSON file database** so a restart resumes the queue.

All git projects live under one workspace root (`~/Workspaces`). The TUI
includes a **two-level picker** (project → session/new) with recent-first
ordering and instant type-to-fuzzy-filter. Agent command and local-model
endpoint are configured once in **`~/.config/acprun/config.toml`**.

Install and run like any typical Rust project:

```sh
cargo install --path .        # from a checkout → ~/.cargo/bin/acprun
acprun                        # from anywhere: opens the workspace picker
acprun ~/Workspaces/project-a # or pre-open one project (session #1)
```

## 2. Goals / non-goals

### Goals (v1)

1. **Standalone crate `acprun`** in its own git repo (`Electron/acprun`,
   checked out under `~/Workspaces/acprun`): typical Rust layout, single
   executable, `cargo install --path .` / `--git` / crates.io. No code
   dependency on rustmetrics; no changes to rustmetrics at all.
2. **pi via native RPC CLI (primary backend)**: spawn `pi --mode rpc` per
   session, send `prompt`/`abort`/`get_state`/`set_model`/`switch_session`
   commands, consume the JSONL event stream (`message_update` deltas,
   `tool_execution_*`, `agent_settled`), wire llama.cpp through pi's official
   `LLAMA_BASE_URL`/`LLAMA_API_KEY` env vars. No third-party adapters.
3. **Optional ACP backend** for ACP-native agents (claude-code-acp, gemini,
   opencode, …) behind the same backend trait — fast-follow, not required
   for the pi workflow.
4. **One global execution lane**: at most one agent turn in flight across all
   sessions, enforced by a pure, unit-tested scheduler.
5. **Session-drain + global FIFO scheduling** (§6): drain the running
   session's queue first (warm cache); otherwise dispatch the oldest pending
   request across *all* sessions and projects. Random follow-ups to any
   session are queued and dispatched by these two rules — no project tier.
6. **Many sessions per project**: each task creates an independent session
   (own pi process + pi session file, own queue/transcript), auto-named
   `<project>#<n>` with an optional label.
7. **JSON database** (`sessions.json` in the XDG data dir): sessions, pending
   queues, transcripts, recent projects, stats (incl. pi's cache-read/write
   token counters). Atomic writes, corruption quarantine, versioned schema,
   restart resume. One global store → the same dashboard and queue no matter
   which directory you launch from.
8. **Beautiful TUI** (ratatui, Dark/Light palettes in the visual style of the
   rustmetrics llamacpp monitor — pattern copied, not imported): sessions
   grouped by project, queue panel with dispatch-order preview, streaming
   transcript, input box targeted at the selected session, dialog modal.
9. **Workspace picker** (§8): discover git repos under the workspace root
   (default `~/Workspaces`), recent-first, fuzzy-filter while typing;
   two levels: project → its sessions + "new session"; `tab` cycles recent
   sessions, `1..9` jump-select, `N` new session in the current project.
10. **`config.toml`** (§9): one file configures agent presets (pi command,
    protocol) and the local model endpoint (llama-server URL, model id), plus
    runner defaults. CLI flags override it; missing file means built-in
    defaults (zero-config still works).

### Non-goals (v1)

- Parallel inference, multi-model routing, load balancing (the lane is the point).
- Project-level affinity / grouping in scheduling — deliberately **not** done;
  after session drain the order is pure global FIFO (user decision).
- Third-party pi↔ACP adapters (`pi-acp` forks) — unnecessary now that pi is
  driven through its official RPC protocol.
- Being an ACP *agent* or an MCP server manager (agents keep their own config).
- Full ACP `terminal/*` client-capability emulation (optional backend, phase 2).
- Web dashboard for sessions; headless `--once` scripting mode (future).
- Managing llama.cpp itself (starting servers, loading/downloading models via
  `/llama`) — document the setup; the router's autoload or a preloaded model
  is assumed (§9).
- Watching the workspace for new repos (rescan when the picker opens).
- Sharing code with rustmetrics (theme/persistence patterns are copied;
  extracting a shared crate is premature).

## 3. Why session drain (the cache argument)

llama-server keeps a per-slot KV cache and reuses the **longest common prompt
prefix** between consecutive requests (`cache_prompt`; `--cache-reuse N`
extends reuse across small divergences). An agent turn sends
`system prompt + project context + full conversation history + new message`.
Warmth levels between consecutive requests:

| Consecutive requests | Shared prefix | Prefill cost |
| --- | --- | --- |
| Same session (follow-up) | everything up to the new message | **warm** — only new tokens |
| Different session, same project | system prompt + project context | **partial** — conversation re-prefilled |
| Different project | system prompt at best | **cold** — full re-prefill |

**Session drain** captures the biggest win: follow-ups to the running session
are exactly the warm case, and they are the common interactive pattern (fire
several prompts at one task). Draining them before switching avoids re-prefill
of the whole conversation on every turn — several times slower on local
hardware. pi's `get_session_stats` reports `cacheRead`/`cacheWrite` tokens, so
the TUI can show the hit rate per session and make the win visible.

**Global FIFO** then governs everything else: predictable first-come-first-
served fairness across sessions and projects. Project locality is deliberately
not privileged — an older request in B runs before a younger one in A once the
running session drains. This trades some cache locality for simplicity and
predictability; the queue panel makes the resulting order visible.

Recommended server shape (document, don't manage):
`llama serve --parallel 1 --cache-reuse 256 …` (single slot, prefix reuse on;
router mode per pi's llama-cpp docs). The separate `rustmetrics llamacpp` TUI
is an independent verification tool. No code coupling — acprun only polls
`/health` for its status dot.

## 4. Verified background facts (fact-check record)

Checked 2026-11-27 against the official pi repository
(`earendil-works/pi`, formerly `badlogic/pi-mono`; docs also at pi.dev),
changelog **v1.6.1 (2026-11-25)** + Unreleased:

- **pi has NO native ACP mode.** `docs/cli.md` / `docs/cli-integration.md`
  list exactly four CLI modes — interactive (text), `--print`, `--mode json`,
  `--mode rpc` — plus the in-process TypeScript SDK. The changelog contains
  no ACP support. Third-party `pi-acp` adapters exist but are unofficial;
  this plan does not use them. **→ pi is executed via its CLI (RPC mode).**
- **RPC mode is the official language-independent integration**
  (`docs/rpc.md`, `docs/rpc-commands.md`, `docs/json.md`,
  `src/modes/rpc/rpc-types.ts`): long-lived subprocess, strict **JSONL**
  (LF-delimited; U+2028/U+2029 inside JSON strings are *not* record
  boundaries; optional CR stripped). Commands carry optional `id`s;
  responses correlate by id, not order. stdout = protocol only; stderr =
  diagnostics. Shutdown: close stdin (or SIGTERM) → orderly exit.
  - `prompt {message}` → response `data.disposition: started | queued |
    handled` (`handled` = extension command consumed it, no run starts).
    Prompting while streaming requires `streamingBehavior` — acprun never
    does this (one turn per session, waits for settle).
  - **`agent_settled` is the turn-completion signal**, not `agent_end`
    (retries, overflow recovery, compaction, steering/follow-up work can
    follow `agent_end`). `agent_settled.aborted` marks cancellation.
  - Streaming: `message_update.assistantMessageEvent` deltas
    (`text_delta`, `thinking_delta`, `toolcall_start/delta/end`);
    `message_end.message` is authoritative. Tools:
    `tool_execution_start/update/end` correlated by `toolCallId`.
  - Control: `abort` (waits for idle), `clear_queue`, `new_session`,
    `switch_session {sessionPath}`, `fork`, `get_state` (returns
    `sessionFile`, `sessionId`, `isStreaming`, model), `set_model
    {provider, modelId}`, `get_session_stats` (tokens incl.
    `cacheRead`/`cacheWrite`, context usage), `set_session_name`.
  - Extension dialogs arrive as `extension_ui_request` records (separate
    subprotocol, answered with `extension_ui_response`); pi's built-in tools
    have no ACP-style permission gate.
- **pi has first-class llama.cpp support** (`docs/llama-cpp.md`,
  `docs/models.md`): connects to the llama.cpp **router**; configured via
  `/login llama.cpp` or env **`LLAMA_BASE_URL`** (default
  `http://127.0.0.1:9931`, the current llama-server default port) and
  **`LLAMA_API_KEY`**. `/llama` loads/unloads/downloads models; `/model`
  selects; in RPC use `set_model {provider: "llama.cpp", modelId: …}`.
  With router autoload, selecting a model loads it; with
  `--no-models-autoload` it must be loaded first. Alternative for any
  OpenAI-compatible server: `models.json` provider with
  `api: "openai-completions"` (official example verified).
- **ACP** (agentclientprotocol.com, for the optional backend): JSON-RPC 2.0
  over stdio; v1 methods `initialize`, `session/new`, `session/load`,
  `session/prompt`, `session/cancel`, `session/update`,
  `session/request_permission`, `fs/read_text_file`, `fs/write_text_file`.
  Rust SDK `agent-client-protocol` **v5** (stable v1 API, `process` feature:
  `AcpAgent::from_str(cmd)` → `Client.v1().connect_with(…)`). v2 is
  draft/unstable — do not use.
- **TOML**: `toml` crate **1.x** (verified 1.2.3, serde + parse by default).
- **Crate name**: `acprun` unclaimed on crates.io (`acp-run`, `acp-runner`,
  `acpseq`, `acp-lane` also free).
- **Workspace layout** (user convention): every git project is a direct child
  of `~/Workspaces`. Discovery = flat `read_dir` + `.git` check.
- **Reference patterns** (copied from rustmetrics, not linked): clap derive
  CLI, `run(args) -> ExitCode` entry, ratatui 0.30 with re-exported crossterm,
  blocking crossterm reader thread → mpsc → tokio `select!` event loop,
  `Arc<Mutex<State>>` shared state, atomic tmp+rename persistence with
  `.corrupt` quarantine.

## 5. Architecture

### Project layout (typical standalone Rust project)

```
acprun/
  Cargo.toml        name = "acprun", edition 2021, MIT, [[bin]] acprun
  README.md         quick start: install, config.toml, pi + llama.cpp setup
  LICENSE           MIT (same as rustmetrics)
  .gitignore        /target, .env
  src/
    main.rs         thin entry: clap parse → acprun::run(args) → ExitCode
    lib.rs          module declarations (integration tests link the lib)
    types.rs        canonical schemas: ids, ProjectKey, Session, Request,
                    TurnEvent, SessionStatus, Project, StoreFile — serde
    settings.rs     config.toml: load, CLI/env merge, validation, presets
    projects.rs     workspace discovery, fuzzy matcher, recency ordering;
                    pure logic + one read_dir boundary
    scheduler.rs    pure decision core: session drain + global FIFO
    store.rs        JSON load/save: atomic tmp+rename, quarantine, version,
                    lockfile (one runner per data dir)
    backend/
      mod.rs        AgentBackend trait: spawn, start_turn, cancel, close;
                    backend-native events → canonical TurnEvent
      pi_rpc.rs     pi --mode rpc JSONL client (PRIMARY): command correlation,
                    LF framing, agent_settled turn boundary, env wiring
      acp.rs        OPTIONAL ACP client (agent-client-protocol SDK v5)
    executor.rs     the lane owner: consumes Cmd + AgentEvent, drives scheduler,
                    applies state, triggers persistence, scans projects
    tui.rs          rendering + key handling; Dark/Light palette pattern
  tests/
    scheduler.rs    A/B + multi-session scenarios + invariant suites (via lib)
    pi_rpc.rs       scripted JSONL fixture over duplex streams (no real pi)
```

Dependencies (minimal): `clap` (derive, env), `ratatui` 0.30, `tokio`
(rt-multi-thread, macros, process, io-util, sync, time, signal), `serde` +
`serde_json`, `toml` 1, `reqwest` (default-features = false; local http
health check only). `agent-client-protocol` 5 (`process`) only when the
optional ACP backend is built (feature-gated). XDG paths via a ~20-line std
helper — no `dirs` crate.

### Runtime architecture

One process, three kinds of tokio tasks, one shared state, one JSON file, one
TOML config. Dependency direction (std-dev): `tui` and the backends depend on
the canonical types in `types.rs` and the pure `scheduler` / `projects`
logic; the core never depends on them. (`ProjectKey` groups sessions for
display/picker only — the scheduler is project-blind.)

```mermaid
flowchart TB
    subgraph RUN["acprun (single process)"]
        CFG["settings.rs<br/>config.toml + CLI merge"]
        UI["tui.rs<br/>ratatui dashboard + input + picker<br/>(200 ms render tick)"]
        EX["executor.rs<br/>single dispatch loop<br/>owns the lane"]
        SCH["scheduler.rs<br/>session drain + global FIFO<br/>(no I/O, unit-tested)"]
        PRJ["projects.rs<br/>git-repo scan · fuzzy filter<br/>recent-first ordering"]
        ST["shared State<br/>(Arc + Mutex)"]
        DB["store.rs<br/>atomic JSON save/load"]
        subgraph AG["backend/ — one agent subprocess per session"]
            A1["pi_rpc task a#1<br/>pi --mode rpc"]
            A2["pi_rpc task a#2<br/>pi --mode rpc"]
            A3["pi_rpc task b#1<br/>pi --mode rpc"]
        end
    end
    LL["llama-server (router)<br/>1 slot · KV prompt cache"]
    FS[("~/.local/share/acprun/sessions.json<br/>+ acprun.lock")]
    WS[("~/Workspaces/*/.git")]
    TOML[("~/.config/acprun/config.toml")]

    TOML --> CFG --> EX
    UI -- "Cmd: enqueue / new / cancel / rescan…" --> EX
    EX -- "consult on every event" --> SCH
    EX -- "scan on picker open" --> PRJ
    PRJ -- "read_dir + .git check" --> WS
    EX -- "mutate" --> ST
    ST -- "read (sessions, projects, recency)" --> UI
    EX -- "persist on transitions" --> DB
    DB --> FS
    EX -- "dispatch: only ONE turn at a time" --> A1
    EX -. "spawned lazily, idle while queued" .-> A2
    EX -.-> A3
    A1 -- "AgentEvent: deltas / tools / settled / stats" --> EX
    A2 -- "AgentEvent" --> EX
    A3 -- "AgentEvent" --> EX
    A1 -- "pi llama.cpp provider<br/>LLAMA_BASE_URL env" --> LL
    A2 -- "only when it holds the lane" --> LL
    A3 -- "only when it holds the lane" --> LL
```

### Processes & lifecycle

- **One pi subprocess per session** (not per project): `a#1`, `a#2`, `a#3`
  are three independent `pi --mode rpc` processes with three independent pi
  session files, even though they share a cwd. Spawned **lazily on first
  dispatch** with cwd = project dir and `LLAMA_BASE_URL`/`LLAMA_API_KEY` from
  `[model]`; kept alive while the session is open; orderly shutdown on close
  or exit (stdin close → wait → SIGTERM per pi's documented shutdown).
- Serialization is enforced by the **scheduler**, not the transport: idle pi
  processes cost memory but never touch the model. Memory note: each Node-
  based pi costs ~100–200 MB; an optional `idle_timeout` (shut down idle pi,
  respawn + `switch_session` on next dispatch) is a fast-follow (§16).
- Each backend task owns its subprocess and protocol parsing; it forwards
  canonical `AgentEvent`s and blocks dialog/permission requests on a oneshot
  answered by the executor (see §10).

### Concurrency contract

| Channel | Direction | Payload |
| --- | --- | --- |
| `cmd_tx/cmd_rx` (unbounded mpsc) | TUI → executor | `Cmd::{Enqueue, NewSession, CloseSession, CancelTurn, DropRequest, DialogAnswer, Retry, RescanProjects, Save, Quit}` |
| `ev_tx/ev_rx` (unbounded mpsc) | backend tasks → executor | `AgentEvent::{Started, Update(TurnEvent), Dialog{…oneshot}, Finished{outcome}, Failed{error}, Exited, Stats{tokens}}` |
| crossterm thread → TUI (unbounded mpsc) | OS → TUI | `Event` (blocking reader thread pattern) |
| `Arc<Mutex<State>>` | executor writes, TUI reads | dashboard snapshot: sessions grouped by project, queues, transcripts, lane, project list + recency, modal |

Only the executor mutates `State` and the store → no write races; the TUI
never blocks on the model or on disk scans. Picker query/selection are
TUI-local UI state; the project/session lists come from `State`.

## 6. Scheduling

### Rules (session drain + global FIFO)

On every dispatch point (turn finished, cancel, error, first enqueue):

1. **Lane invariant**: at most one `(session, request)` turn `Running`
   globally. Dispatch only when the lane is free.
2. **Session drain (warm)**: if the session that just finished still has
   pending requests, dispatch its oldest pending request — *even if other
   sessions/projects enqueued earlier*. Follow-ups arriving for the running
   session append to its queue and are drained in FIFO order.
3. **Global FIFO**: otherwise pick the **oldest pending request overall**,
   across all sessions and projects (smallest `enqueued_at`; ties → session
   creation order, then request id). Dispatch it. No project grouping.
4. A session blocked on a **dialog/permission prompt keeps the lane** (the
   agent turn is still open); the TUI shows a blocking modal banner naming
   the session.

The rules are deterministic given the event sequence; the executor is the
only caller, and every rule is a unit test (§14). A pi turn is "finished"
only at `agent_settled` — retries/compaction inside pi do not release the
lane early.

### Basic case: one session per project

```text
arrivals:      A1        B1        A2   A3   A4
                │         │         │    │    │
time ─────────────────────────────────────────────────────────────▶
lane:          │  A1 run │  A2 run │  A3 run │  A4 run │  B1 run │
cache:           cold      warm      warm      warm      cold
B1:                      └────────── queued, A drains first (rule 2) ────────┘
```

```mermaid
sequenceDiagram
    participant U as User (TUI)
    participant E as Executor
    participant S as Scheduler
    participant A as pi a#1 (--mode rpc)
    participant B as pi b#1 (--mode rpc)
    participant L as llama-server

    U->>E: Enqueue A#1
    E->>S: next_dispatch?
    S-->>E: A#1 (lane free)
    E->>A: spawn + prompt command (id r1)
    A->>L: chat/completions (cold prefill)
    U->>E: Enqueue B#1
    E->>S: next_dispatch?
    S-->>E: none (lane busy → B queued)
    U->>E: Enqueue A#2, A#3, A#4
    L-->>A: token stream
    A-->>E: message_update deltas / tool events
    E-->>U: live transcript + queue panel
    A-->>E: agent_settled (turn complete)
    E->>S: turn_finished(A)
    S-->>E: A#2 (rule 2: drain A)
    E->>A: prompt command (id r2)
    A->>L: chat/completions (warm prefix)
    Note over E,L: A#3, A#4 follow — all warm
    A-->>E: agent_settled (A#4)
    E->>S: turn_finished(A), A queue empty
    S-->>E: B#1 (rule 3: oldest pending)
    E->>B: spawn + prompt command
    B->>L: chat/completions (cold prefill, once)
```

### Multi-session case: three sessions in A, random follow-ups, task in B

The full target scenario. Tasks create sessions; follow-ups target existing
sessions in arbitrary order; B's task arrives mid-stream:

| # | arrival | target | kind |
| --- | --- | --- | --- |
| 1 | t0 | `a#1` (created) | task 1 |
| 2 | t1 | `a#2` (created) | task 2 |
| 3 | t2 | `a#3` (created) | task 3 |
| 4 | t3 | `a#2` | random follow-up |
| 5 | t4 | `a#1` | random follow-up |
| 6 | t5 | `b#1` (created) | task in project B |
| 7 | t6 | `a#3` | random follow-up |
| 8 | t7 | `a#1` | random follow-up |

Assume request 1 dispatches immediately (lane free) and everything else
arrives while it runs — realistic on a slow local model. Dispatch order:

```text
rule applied:   start   2·drain a#1     3·FIFO: oldest=2   3·FIFO: oldest=3   3·FIFO:
                        (session)       → a#2, drain 4     → a#3, drain 7     oldest=6
time ─────────────────────────────────────────────────────────────────────────────▶
lane:  │ a#1·1 │ a#1·5 │ a#1·8 │ a#2·2 │ a#2·4 │ a#3·3 │ a#3·7 │ b#1·6 │
cache:   cold    warm    warm    partial  warm    partial  warm    cold
```

Step by step:

1. `a#1·1` runs (cold). `a#2`, `a#3` created; their tasks and all follow-ups
   queue. `b#1·6` queues like everyone else.
2. `a#1·1` settles → rule 2: `a#1` has pending (5, 8) → drain `5`, then `8`
   (warm). A follow-up arriving *during* an `a#1` turn simply appends and is
   drained next — random follow-ups to the running session never yield the
   lane.
3. `a#1` empty → rule 3: oldest pending overall is `2` (`a#2`, t1) → run
   `a#2·2` (partial: system + project prefix reused), then rule 2 drains
   `a#2·4` (warm).
4. Rule 3: oldest pending is `3` (`a#3`, t2) → run `a#3·3` (partial), then
   drain `a#3·7` (warm).
5. Rule 3: oldest pending is `6` (`b#1`) → spawn B's pi, run (cold, once).

**No project tier — the distinguishing variant**: if B's task had arrived
*before* A's second task (arrivals `1→a#1, 2→b#1, 3→a#2, 4→a#1`), the order
would be `1, 4` (drain), **`2` (b#1 — oldest pending)**, `3`. B cuts in front
of A's younger sessions strictly by arrival time. That is the intended
semantics: session drain, then global FIFO.

**Timing variants are covered by the same rules**: if `a#1·1` settles
*before* follow-up 5 arrives, rule 3 picks the oldest pending (`a#2·2`); when
5 later arrives it queues and runs when FIFO next selects `a#1` — or
immediately after the current turn if `a#1` is the running session again.
The order is always a pure function of the event sequence — pinned by unit
tests for both variants (§14).

### State machines

```mermaid
stateDiagram-v2
    direction LR
    state "Request" as R {
        [*] --> Pending
        Pending --> Running: dispatched (lane free)
        Running --> Done: agent_settled / stopReason end_turn
        Running --> Failed: error / refusal / max_tokens
        Running --> Cancelled: abort / session/cancel
        Pending --> Dropped: user removes from queue
        Failed --> Pending: Retry
    }
```

```mermaid
stateDiagram-v2
    direction LR
    state "Session" as SS {
        [*] --> Idle: created / restored
        Idle --> Queued: enqueue while lane busy
        Idle --> Running: enqueue while lane free
        Queued --> Running: dispatched
        Running --> AwaitingDialog: extension_ui / permission request
        AwaitingDialog --> Running: answered
        Running --> Queued: turn done, queue non-empty (rule 2)
        Running --> Idle: turn done, queue empty
        Running --> Error: agent exited / turn failed
        Error --> Queued: retry or new request
        Idle --> Closed: user closes
        Queued --> Closed: user closes (queue dropped)
        Error --> Closed: user closes
    }
```

### Scheduler API (pure, deterministic, no I/O)

```rust
// scheduler.rs — all inputs are values; returns decisions, performs nothing.
// Project-blind: sessions are independent queues; ProjectKey lives in types.rs
// for display/picker grouping only.
pub struct Scheduler {
    lane: Option<(SessionId, RequestId)>,
    // per-session FIFO queues + enqueue timestamps (values, not I/O)
}

pub enum Decision {
    Dispatch { session: SessionId, request: RequestId },
    Wait,                       // lane busy or nothing pending
}

impl Scheduler {
    pub fn on_enqueue(&mut self, s: SessionId, r: RequestId, now: Ts) -> Decision;
    pub fn on_turn_finished(&mut self, s: SessionId, outcome: Outcome) -> Decision;
    pub fn on_cancel(&mut self, s: SessionId) -> Decision;
    pub fn on_agent_failed(&mut self, s: SessionId) -> Decision;
    pub fn on_close(&mut self, s: SessionId) -> Decision;
}
```

The executor applies each `Decision` (spawn backend if needed, start turn,
update state, persist). The TUI queue panel renders the *predicted* dispatch
order by running the same pure logic over a clone of the queues.

## 7. Data model & JSON database

Canonical types live in `types.rs` (serde; producers and consumers import the
same types — no parallel hand-written shapes). File:
`<data-dir>/sessions.json`, default data dir **`~/.local/share/acprun`**
(`XDG_DATA_HOME` respected, `--data-dir` overrides). A global store means one
queue/dashboard across all projects regardless of launch directory.

```json
{
  "version": 1,
  "next_request_id": 9,
  "next_session_id": 5,
  "lane": { "session": "s1", "request": 8 },
  "recent_projects": [
    { "path": "/home/gamer/Workspaces/project-a", "last_opened_at": 1764230007000 },
    { "path": "/home/gamer/Workspaces/project-b", "last_opened_at": 1764230005000 }
  ],
  "sessions": [
    {
      "id": "s1",
      "name": "project-a#1",
      "label": "add retry logic",
      "cwd": "/home/gamer/Workspaces/project-a",
      "agent": "pi",
      "backend": "pi-rpc",
      "pi_session_file": "/home/gamer/.pi/agent/sessions/…/abc123.jsonl",
      "acp_session_id": null,
      "status": "running",
      "created_at": 1764230000000,
      "last_used_at": 1764230007000,
      "queue": [
        { "id": 8, "text": "also handle timeouts", "state": "running",
          "enqueued_at": 1764230007000, "started_at": 1764230008000 }
      ],
      "transcript": [
        { "request_id": 1, "role": "user", "text": "add retry logic", "ts": 1764230000000 },
        { "request_id": 1, "role": "agent", "text": "I'll update src/…", "ts": 1764230004000 }
      ],
      "stats": { "turns": 2, "failed": 0, "last_outcome": "settled",
                 "tokens": { "input": 50000, "output": 10000,
                             "cache_read": 40000, "cache_write": 5000 } }
    },
    {
      "id": "s2",
      "name": "project-a#2",
      "label": "refactor storage",
      "cwd": "/home/gamer/Workspaces/project-a",
      "agent": "pi",
      "backend": "pi-rpc",
      "pi_session_file": null,
      "acp_session_id": null,
      "status": "queued",
      "created_at": 1764230001000,
      "last_used_at": 1764230003000,
      "queue": [
        { "id": 2, "text": "refactor storage", "state": "pending", "enqueued_at": 1764230001000 },
        { "id": 4, "text": "keep the old API", "state": "pending", "enqueued_at": 1764230003000 }
      ],
      "transcript": [],
      "stats": { "turns": 0, "failed": 0, "last_outcome": null, "tokens": null }
    }
  ]
}
```

Schema rules:

- `version` gates loading; unknown version → quarantine + fresh start (never
  refuse to boot).
- **Many sessions per project**: `cwd` is the `ProjectKey` grouping sessions
  *for display and the picker only*; there is no dedupe and no scheduling
  significance. `name` = `<basename>#<n>` (per-project counter derived at
  creation, stored); `label` defaults to the first prompt's first line
  (truncated). Session `id` is global (`s<counter>`).
- `backend`: `pi-rpc` (default) | `acp` (optional). `pi_session_file` is
  captured from `get_state` after the first turn and used for resume via
  `switch_session`; `acp_session_id` is the ACP equivalent. Both nullable.
- `Request.state`: `pending | running | done | failed | cancelled | dropped`.
  On save, a `running` request is downgraded to `pending` (the runner died
  with it) so restart re-dispatches it.
- `Session.agent` stores the resolved preset name or raw command, so a
  restored session respawns the same agent even if config changed.
- `stats.tokens` mirrors pi's `get_session_stats` (incl. `cache_read` /
  `cache_write`) — refreshed at turn end; drives the per-session cache-hit
  display.
- `last_used_at` per session drives recency ordering (touched on
  enqueue/select). FIFO order derives purely from `enqueued_at` — no extra
  affinity state to persist.
- `recent_projects`: touched on session create/select and on enqueue; capped
  at 50 entries, ordered by `last_opened_at` desc.
- Transcript entries are append-only per request; cap at `transcript_cap`
  (default 500 entries/session, oldest dropped) to bound file size. pi keeps
  its own full session files independently (they are the resume source).
- **Atomic save**: write `sessions.json.tmp` → `sync_all` → `rename`. Save on
  every structural transition (enqueue, dispatch, turn end, dialog answer,
  close) plus a 5 s debounce for streaming transcript growth; final save on
  exit.
- **Lockfile** `acprun.lock` (pid, `O_EXCL`): a second runner on the same data
  dir exits with a clear error; stale lock (dead pid) is reclaimed.
- **Restart resume**: restore sessions + queues; pi subprocesses are gone.
  pi-rpc: respawn in the same cwd and `switch_session {sessionPath}` when
  `pi_session_file` exists (full context restored by pi itself); else fresh
  session + `context_lost` badge. ACP: `session/load` when advertised, else
  same fallback. Pending work is never silently dropped; dispatch order
  resumes from the persisted `enqueued_at` timestamps.

## 8. Workspace picker (project → session)

### Discovery (`projects.rs`)

- Root: `workspace` setting (default `~/Workspaces`, `~` expanded; `--workspace`
  overrides). Flat scan, depth 1 — matches the user's layout.
- A child directory is a **project** iff it contains a `.git` entry (directory
  *or* file — the file form covers worktrees/submodules). Hidden dirs skipped.
- Scan runs in the executor on `Cmd::RescanProjects` (sent when the picker
  opens and on startup); results cached in `State.projects`. A `read_dir` over
  a few dozen entries is sub-millisecond; no file watching in v1.
- Ordering: **recent-first** (`recent_projects.last_opened_at` desc), then
  alphabetical by dir name. Projects show aggregate badges (session count,
  total queued; ▶ if they contain the lane-holding session — display only).
- Missing root → empty list + hint row ("workspace not found — set
  `workspace` in config.toml"); never a crash.

### Fuzzy filter (pure function, unit-tested)

```rust
// projects.rs — no I/O; case-insensitive subsequence match with scoring.
pub fn fuzzy_score(query: &str, candidate: &str) -> Option<i32>;
// bonuses: consecutive run, word boundary (start, '-', '_'), basename start
// empty query → Some(0) for everything (recency order preserved)
```

Level 1 matches dir basenames (`rstm` → `rustmetrics`); level 2 matches
session `name` + `label` (`retry` → `project-a#1 "add retry logic"`).
Deterministic ties → recency, then name. No external fuzzy crate; ~60 lines
keeps the dependency list minimal.

### Two-level picker UX

- `n` / `ctrl+p` opens **level 1** (projects, recent-first, fuzzy filter).
- `enter` on a project → **level 2**: that project's sessions (recent-first,
  status + queue badges) with a pinned top entry **`＋ new session`**.
  - `enter` on a session → target the input box at it, close picker.
  - `enter` on `＋ new session` → create `<project>#<n+1>` (agent preset
    inherited, subprocess lazy) and target the input box.
  - `esc` → back to level 1; `esc` again → close.
- **Typing filters instantly** at either level; `↑/↓` (or `ctrl+n/p`) move;
  `tab` jumps through recents without typing.
- Recency updated on open/select/create, persisted in the store.

Fast paths that skip the picker entirely:

- `N` — new session in the **currently targeted project**, immediate.
- `tab` / `shift-tab` — cycle the input target across open sessions in
  recency order (the two-or-three-projects bounce path).
- `1..9` — jump-select the nth session in the sessions panel.
- `acprun <CWD>` — start with one session already created for that project.

```text
╭ open project ────────────────────────────────────────────╮
│ filter: rstm█                                            │
│ ★ rustmetrics       ~/Workspaces   3 sess · q:4 · ▶      │
│   rust-experiments  ~/Workspaces   —                     │
│ enter open · tab recent · ↑↓ move · esc cancel           │
╰──────────────────────────────────────────────────────────╯
        │ enter
        ▼
╭ rustmetrics — sessions ──────────────────────────────────╮
│ filter: █                                                │
│ ＋ new session                                           │
│ ★ #1  add retry logic       RUN  q:2                     │
│   #2  refactor storage      WAIT q:1                     │
│   #3  write tests           IDLE                         │
│ enter open · esc back · N new                            │
╰──────────────────────────────────────────────────────────╯
```

## 9. `config.toml` — agent & local-model settings

### Location & precedence

- Path: `$XDG_CONFIG_HOME/acprun/config.toml`, fallback
  `~/.config/acprun/config.toml`. `--config PATH` overrides.
- **Missing file → built-in defaults** (zero-config ethos preserved).
- Precedence: **CLI flag > env var > config.toml > built-in default**.
  Implementation: `Args` fields that config can supply are `Option<T>`
  without clap `default_value`; `settings::resolve()` merges once at startup
  and returns a frozen `Settings` value used everywhere downstream.
- Parse at the boundary (std-dev): invalid TOML / wrong types → hard error
  naming file + key, exit before the TUI starts; unknown keys → warning list
  (typo detection); `~` expansion; URL validated http/https.
- `acprun --show-config` prints the resolved settings (debugging).

### Schema & example

```toml
# ~/.config/acprun/config.toml

workspace = "~/Workspaces"        # root scanned for git projects (§8)
agent = "pi"                      # default agent preset
data_dir = "~/.local/share/acprun"
yolo = false                      # auto-answer dialogs/permissions (ACP mainly)
transcript_cap = 500
theme = "dark"                    # dark | light

[agents.pi]                       # PRIMARY: pi via its native RPC CLI
protocol = "pi-rpc"               # pi-rpc | acp
cmd = "pi --mode rpc"             # normal pi CLI flags may be appended
# LLAMA_BASE_URL / LLAMA_API_KEY are injected automatically from [model]
# (pi's officially documented env configuration — no models.json edit needed)

[agents.claude]                   # OPTIONAL: any ACP-native agent
protocol = "acp"
cmd = "claude-code-acp"
env = { ANTHROPIC_API_KEY = "{api_key}" }   # placeholders for acp presets

[model]                           # the local llama.cpp endpoint
url = "http://localhost:2464"     # your router; pi's own default is 127.0.0.1:9931
model = "qwen38"                  # model id as served by the router
api_key = ""                      # optional; llama serve --api-key must match
health_poll = 10                  # seconds; 0 disables the header health dot
```

### What `[model]` does

1. **pi-rpc wiring (official)**: the backend spawns pi with
   `LLAMA_BASE_URL=<url>` and `LLAMA_API_KEY=<api_key>` (when set) — pi's
   documented env configuration for its built-in llama.cpp provider. If
   `model` is set, the backend sends
   `set_model {provider: "llama.cpp", modelId: <model>}` after spawn (or
   appends `--model llama.cpp/<model>` to the cmd). The model must be loaded
   or loadable: router autoload (default) handles it; with
   `--no-models-autoload`, load it once via pi's `/llama` or the server API.
   A `set_model` failure surfaces as a session error with the pi message.
2. **Placeholder expansion (acp presets)**: `{url}`, `{model}`, `{api_key}`
   in any preset's `cmd`/`env` are substituted at spawn time.
3. **Header health dot**: a read-only `GET {url}/health` every `health_poll`
   seconds drives a `● model up/down` indicator. Never scrapes `/metrics`
   (respects llama.cpp's one-poller-per-child rule), never sends inference.

`--agent NAME|CMD` (env `ACPRUN_AGENT`): if `NAME` matches a preset, use it;
otherwise treat the value as a raw command line — protocol defaults to
`pi-rpc` when the command starts with `pi`, else `acp` (explicit
`protocol` in a preset always wins). v1 sessions inherit the default and
record it in the store (§7).

## 10. Data flow — one turn, end to end (pi-rpc)

```mermaid
flowchart LR
    K["keystrokes"] --> T["tui.rs"]
    T -- "Cmd::Enqueue{session, text}" --> E["executor.rs"]
    E --> SC["scheduler.rs<br/>Decision::Dispatch"]
    SC --> E
    E -- "1 spawn pi --mode rpc (lazy)<br/>env LLAMA_BASE_URL…<br/>2 set_model / switch_session<br/>3 prompt {id, message}" --> AG["backend/pi_rpc.rs task"]
    AG -- "stdin JSONL" --> P["pi subprocess"]
    P -- "llama.cpp provider<br/>(one request)" --> LL["llama-server<br/>warm KV prefix"]
    LL -- "SSE tokens" --> P
    P -- "stdout JSONL events" --> AG
    AG -- "AgentEvent::Update / Stats" --> E
    E -- "append transcript, meters" --> S["State"]
    E -- "debounced save" --> J[("sessions.json")]
    S --> T
    AG -- "AgentEvent::Finished (agent_settled)" --> E
    E -- "on_turn_finished → next Decision" --> SC
```

Numbered:

1. User targets a session (picker §8, `tab`, `1..9`, or `N` for a new one),
   types in the input box and hits Enter → `Cmd::Enqueue`. Input is accepted
   **any time**, for **any session**, even while another session runs —
   queuing is the whole point. A brand-new task is `N` (or picker →
   `＋ new session`) then type; the first prompt becomes the session label.
2. Executor appends the request to that session's queue, updates `State`,
   persists, asks the scheduler. Lane busy → `Wait` (TUI shows `WAIT n`).
3. Lane free → `Dispatch`: executor ensures the pi subprocess exists (lazy
   spawn: cwd = project dir, env from `[model]`, `--name <session>`), then
   `set_model`/`switch_session` as needed, then sends
   `{"id":"r<N>","type":"prompt","message":<text>}`. Response
   `disposition: started` → request `running`; `handled` (extension command)
   → completes immediately without a run. acprun never prompts a streaming
   session, so no `streamingBehavior` is needed.
4. pi streams events → backend maps them to canonical `TurnEvent`s:
   `message_update.text_delta` → transcript append; `thinking_delta` → dimmed
   thought text; `tool_execution_start/update/end` → tool rows;
   `message_end` → authoritative replacement; `auto_retry_*` /
   `compaction_*` → status notices (lane stays held).
5. Extension dialog (`extension_ui_request`) → `AgentEvent::Dialog` with a
   oneshot responder; executor raises the TUI modal; answer travels back as
   `Cmd::DialogAnswer` → `extension_ui_response`. (ACP backend: same flow via
   `session/request_permission`; `yolo` auto-answers.)
6. **`agent_settled`** → `AgentEvent::Finished` (outcome from `aborted` +
   last message stop reason) → request `done/failed/cancelled`, transcript
   finalized, `get_session_stats` → cache/token meters, persist,
   `scheduler.on_turn_finished` → next `Dispatch` (rule 2, else rule 3) or
   `Wait`. `agent_end` alone never releases the lane.
7. Cancel (`c`) → `{"type":"abort"}` (pi waits for idle, then responds);
   `agent_settled.aborted = true` finishes the request as `cancelled`.

## 11. TUI design

Visual language: Unicode box/block glyphs, RGB Dark/Light palettes, KPI
header, footer key hints (style of the rustmetrics llamacpp monitor, pattern
copied). Layout:

```text
╭──────────────────────────────────────────────────────────────────────────────╮
│ ◆ ACPRUN                               ● LANE: project-a#1  ·  4 sessions    │
│ agent pi (rpc) · model ● qwen38 @ localhost:2464 · store ~/.local/share/acprun│
╰──────────────────────────────────────────────────────────────────────────────╯
╭ sessions ──────────────────╮ ╭ transcript — project-a#1 ─────────────────────╮
│ ▼ project-a            ▶   │ │ you│ add retry logic                          │
│  1▶ a#1  RUN  q:2  ⚡82%   │ │ ag │ I'll update src/client.rs …              │
│  2  a#2  WAIT q:1          │ │ ⚙  │ edit src/client.rs ✓                     │
│  3  a#3  IDLE              │ │ ag │ Done — 3 tests pass █                    │
│ ▼ project-b                │ │                                               │
│  4  b#1  WAIT q:1          │ │                                               │
╰────────────────────────────╯ ╰────────────────────────────────────────────────╯
╭ queue — predicted dispatch order ────────────────────────────────────────────╮
│ a#1: #8 run · #5 · #6 │ then a#2: #2 · #4 │ then a#3: #3 · #7 │ then b#1: #6  │
╰──────────────────────────────────────────────────────────────────────────────╯
╭ input → project-a#1 ─────────────────────────────────────────────────────────╮
│ █                                                                            │
╰──────────────────────────────────────────────────────────────────────────────╯
 tab recent · 1-9 select · n picker · N new · enter send · c cancel · x drop · q quit
```

- **Sessions panel**: grouped by project for readability (project header =
  aggregate badges; ▶ if it contains the lane session — display only, no
  scheduling meaning); session rows show index (`1..9` quick-select), name,
  state (`RUN/WAIT/IDLE/DLG/ERR`), queue depth, and cache-hit % (`⚡`, from
  pi's `cacheRead` tokens); `▶` marks the lane holder, highlight marks the
  input target. Sessions within a project ordered by recency.
- **Picker**: two levels, fuzzy filter, recent-first (§8 mockups).
- **Transcript panel**: targeted session's conversation; streaming agent
  text, thinking deltas dimmed, tool calls as one-line rows with spinner/✓/✗;
  retry/compaction notices inline; auto-scroll with manual override
  (`j/k`, `pgup/pgdn`).
- **Queue panel**: predicted global dispatch order computed from the same
  pure scheduler logic (drain + FIFO), so the user can see exactly when B
  will run and why.
- **Input box**: single-line v1 with paste support; header names the target
  session; Enter enqueues; `ctrl+u` clear. Multi-line editor is a stretch goal.
- **Dialog modal**: session name + extension dialog / ACP permission summary
  + options, keys `a/A/r` (allow once / allow always / reject) or the dialog's
  own choices; banner stays visible while the lane is blocked.
- **Header**: lane holder, session count, resolved agent preset + protocol,
  model health dot from `[model]` (§9), store path.
- **Session lifecycle keys**: `N` new session in target project; `d` close
  targeted session (confirm if queue non-empty; closing the last session of
  a project just removes the group); `c` cancel its running turn; `x` drop a
  queued request; `R` retry a failed session.
- **Quit** (`q`/`ctrl+c`): if a turn is running, confirm; then abort turn,
  final save, orderly shutdown of all pi subprocesses (stdin close → wait →
  SIGTERM).
- `theme` config / `--light` flag + `t` toggle.

## 12. CLI, install & distribution

```text
acprun [CWD] [flags]

  CWD                    optional project dir; pre-creates session #1 named
                         after the dir basename (default: no initial session)

  --config PATH          config.toml location (default: XDG path, §9)
  --show-config          print resolved settings and exit
  --workspace PATH       git-project root for the picker (default ~/Workspaces)
  --agent NAME|CMD       agent preset name or raw command line (env ACPRUN_AGENT)
  --data-dir PATH        store location (default ~/.local/share/acprun)
  --name NAME            name for the initial session
  --yolo                 auto-answer dialogs/permission requests
  --transcript-cap N     max transcript entries kept per session
  --no-resume            ignore existing store, start fresh (old file kept)
  --light                light theme
```

Every flag except `--config`/`--show-config`/`--no-resume` has a `config.toml`
counterpart (§9 precedence).

Install & distribution (typical Rust project):

```sh
# from a checkout
cargo install --path .

# directly from the Gitea repo (once pushed)
cargo install --git https://git.tokyofy.top/Electron/acprun

# from crates.io (name verified available; publish is optional)
cargo install acprun
```

Runtime requirements: `pi` on PATH (Node/Bun or standalone binary) and a
reachable llama.cpp router with the model loaded/autoloadable. The binary
itself is self-contained; `cargo build --release`, CI runs
`cargo test && cargo fmt --check && cargo clippy -- -D warnings`.

## 13. Error handling & edge cases

| Case | Behavior |
| --- | --- |
| pi spawn fails (not on PATH) | session → `Error` with stderr tail; queue preserved; `R` respawns |
| pi crashes mid-turn | in-flight request → `failed`; lane released; drain/FIFO continue (failed session skipped until retry); other sessions unaffected |
| `set_model` fails (model not loaded / unknown) | session → `Error` with pi's message + hint (load via `/llama` or enable router autoload); queue preserved |
| `prompt` disposition `handled` | extension command consumed it; request completes immediately, no run awaited |
| `agent_end` without `agent_settled` | lane stays held (retries/compaction/queued work may follow); status notice shown |
| Follow-up to a failed/closed session | failed: queued, runs after `R`; closed: input rejected with hint, request not silently lost |
| New session created at any time | its requests compete by `enqueued_at` under global FIFO — no rotation to join |
| New task in another project (B) | queues; runs when its request is the oldest pending after the running session drains |
| llama-server down | header dot red; pi surfaces provider errors (auto-retry notices shown); queue intact; error row + retry |
| Cancel (`c`) | `abort` command; `agent_settled.aborted` → request `cancelled`; scheduler picks next (drain, else FIFO) |
| Dialog/permission pending | lane held, modal + header banner naming the session; no timeout in v1; `yolo` bypasses |
| Invalid config.toml | hard error naming file + key before TUI starts; unknown keys warn |
| Workspace root missing / no git repos | picker shows hint row; runner still works with manual `CWD` arg |
| Corrupt JSON store | quarantine to `.corrupt`, start fresh, warn |
| Two runners, one data dir | lockfile → second exits with error |
| Restart with pending queue | requests restored as `pending`; order resumes from `enqueued_at`; pi resume via `switch_session` (full context), else fresh + `context_lost` badge |
| pi session file gone (deleted/moved) | `switch_session` fails → fresh session + `context_lost` badge; queue preserved |
| Many idle sessions (memory) | v1 keeps pi alive; optional `idle_timeout` reaping is a fast-follow (§16) |
| Terminal too small | degraded layout: hide queue panel, then transcript; picker degrades to list-only; never panic |
| Ctrl+C during turn | graceful: abort → save → orderly pi shutdown (stdin close, then SIGTERM) |

## 14. Testing plan

- **scheduler.rs (pure, the crown jewels)**:
  - basic A/B scenario (`A1,B1,A2,A3,A4` → order `A1,A2,A3,A4,B1`);
  - **multi-session scenario of §6**: arrivals 1..8 → exact dispatch order
    `1,5,8,2,4,3,7,6` (all-late-arrivals variant);
  - **cross-project FIFO variant**: arrivals `1→a#1, 2→b#1, 3→a#2, 4→a#1` →
    order `1,4,2,3` (B cuts in by arrival time — no project tier);
  - timing variant: turn finishes before follow-ups arrive → FIFO picks the
    oldest pending; late follow-up runs when FIFO next selects its session;
  - follow-up arriving mid-turn for the running session appends and drains;
  - cancel mid-turn; agent failure releases lane and is skipped until retry;
    close with pending queue;
  - lane invariant + no-lost-requests under property-style randomized event
    sequences (random sessions/projects/follow-ups, seeded).
- **backend/pi_rpc.rs**: scripted JSONL fixtures over in-process duplex
  streams (no real pi needed): command/response id correlation (out-of-order
  responses); LF-only framing incl. U+2028/U+2029 inside strings and CRLF
  input; `prompt` dispositions (`started`/`handled`); delta reconstruction
  (`text_delta` → `message_end` authoritative); tool lifecycle correlation;
  **`agent_end` ≠ turn end, `agent_settled` = turn end** (retry/compaction
  sequences); `abort` → `settled.aborted`; `get_state`/`switch_session`
  resume path; `get_session_stats` mapping; malformed JSON → parse response
  handling; unexpected exit → `Failed`.
- **projects.rs**: discovery on a tempdir fixture (plain dirs, `.git` dirs,
  `.git` *files* (worktrees), hidden dirs skipped, missing root); fuzzy score
  cases (`rstm` → rustmetrics, `retry` → session label, no-match, empty
  query); recency ordering + cap.
- **settings.rs**: missing file → defaults; full example parse; CLI/env/config
  precedence; invalid TOML error names the key; unknown-key warnings; `~`
  expansion; preset protocol resolution; `LLAMA_BASE_URL`/`LLAMA_API_KEY`
  injection; `{url}/{model}/{api_key}` placeholder expansion (acp presets).
- **store.rs**: encode/decode round-trip (multiple sessions sharing one cwd,
  `pi_session_file`, `recent_projects`), corruption quarantine, unknown
  version, `running → pending` downgrade on save, lockfile stale reclaim.
- **backend/acp.rs (optional)**: mock ACP agent with the SDK's `Agent` role
  over an in-process `Channel`: initialize, session/new, updates, permission
  round-trip, cancel, crash.
- **tui.rs**: `TestBackend` render smoke tests (grouped panels, both picker
  levels, dialog modal, small-terminal degradation).
- Optional `#[ignore]` e2e: real `pi --mode rpc` + llama-server, two sessions
  in one project + one in another, assert drain order and cache-hit growth.
- Quality gate: `cargo test && cargo fmt --check && cargo clippy -- -D warnings`.

## 15. Milestones (issue checklist)

- [ ] **M0 — repo & skeleton**: create `Electron/acprun` on Gitea, `cargo init`
      under `~/Workspaces/acprun`, README/LICENSE/.gitignore, CI (test/fmt/
      clippy), re-post this issue there. `types.rs` canonical schemas
      (multi-session model), `settings.rs` (config.toml + merge + validation),
      `store.rs` + tests, lockfile. *Accept*: `acprun --help` / `--show-config`
      work; settings + store tests green.
- [ ] **M1 — pi RPC backend (primary)**: `backend/mod.rs` trait +
      `backend/pi_rpc.rs`: spawn with env wiring, JSONL framing/correlation,
      prompt/abort/get_state/set_model/switch_session/get_session_stats,
      event → TurnEvent mapping, `agent_settled` turn boundary; full fixture
      test suite. *Accept*: one scripted turn streams into `State` headlessly
      against the fixture; real-pi smoke turn works locally.
- [ ] **M2 — scheduler & executor**: pure drain+FIFO scheduler + full unit
      suite (basic A/B, §6 multi-session order, cross-project FIFO variant,
      timing variants); executor lane loop, lazy spawn,
      persistence on transitions. *Accept*: dispatch order `1,5,8,2,4,3,7,6`
      and `1,4,2,3` tests pass; crash/cancel paths tested.
- [ ] **M3 — TUI + picker**: grouped dashboard, transcript, dispatch-order
      queue panel, cache-hit meters, input, `projects.rs`
      discovery/fuzzy/recency, two-level picker, `N`/`1..9`/`tab` fast paths,
      dialog modal, themes, keys. *Accept*: picker lists `~/Workspaces` repos
      recent-first, creates multiple sessions per project; live demo against
      pi + llama-server shows warm drains and FIFO switches.
- [ ] **M4 — resume & robustness**: restart resume via `switch_session`,
      error rows/retry, model health dot, graceful shutdown, small-terminal
      layout. *Accept*: kill -9 mid-queue → restart resumes pending work in
      the same order with pi context intact.
- [ ] **M5 — docs & install polish**: README quick start (config.toml
      example, llama.cpp router setup per pi's llama-cpp docs, model
      loading), `cargo install --path .` verified from a clean clone;
      optional crates.io publish.
- [ ] **M6 — optional ACP backend**: `backend/acp.rs` via
      `agent-client-protocol` v5 for ACP-native agents; permission modal
      reuse; mock-agent tests. *Accept*: an ACP agent runs through the same
      scheduler/TUI unchanged.

Suggested PR split: M0+M1 → M2 → M3 → M4+M5 → M6 (each independently
testable).

## 16. Risks & open questions

| Risk | Mitigation |
| --- | --- |
| pi RPC protocol evolves (pi ships fast) | protocol is officially documented + typed (`rpc-types.ts`); pin a tested pi version in README; fixture tests catch drift; backend isolated in one module |
| `agent_end` mistaken for turn end | hard rule: only `agent_settled` releases the lane; dedicated fixture tests with retry/compaction sequences |
| JSONL framing pitfalls (U+2028/2029, CRLF, backpressure) | LF-only splitter (tokio `lines()` semantics verified), continuous stdout drain, stdin backpressure honored; framing unit tests |
| Model not loaded / autoload off | `set_model` error surfaced with hint; README documents router autoload vs `/llama` preloading |
| Agent injects dynamic content into system prompt → cache misses despite drain | document stable-system-prompt requirement; verify via pi cacheRead stats + `rustmetrics llamacpp` charts |
| Starvation: continuous follow-ups to the running session starve others | drain is the requested behavior, by design; queue panel shows wait times so the order is never a surprise |
| Global FIFO ignores project locality → partial/cold switches | accepted trade-off for predictable fairness (user decision); queue panel makes the order visible |
| Many sessions × pi memory (~100–200 MB each) | lazy spawn; close unused sessions; optional `idle_timeout` reaping + `switch_session` respawn as fast-follow |
| JSON file growth (many sessions/transcripts) | transcript cap (pi keeps full history in its own session files); atomic writes |
| Dialog modal blocks the only lane | prominent banner naming the session; `yolo` for trusted local setups |
| Nested project layouts (repos deeper than depth 1) | flat scan matches the stated layout; `scan_depth` option is a fast-follow |

Open questions (decide before M1):

1. Ship `[agents.pi] cmd = "pi --mode rpc"` as the built-in default preset?
   (Proposal: yes — zero-config works when `pi` is on PATH.)
2. Auto-send `set_model` from `[model].model`, or leave model choice to pi's
   own defaults/`--model` flag? (Proposal: send when set, skip when empty.)
3. Multi-line input in v1 or fast-follow?
4. Final crate/binary name: `acprun` (proposed, available) vs alternatives —
   note the name now covers pi-RPC primarily, ACP optionally.
5. Session rename/label editing in v1, or auto-label from first prompt only?

## 17. References

**pi (official, verified 2026-11-27, v1.6.1):**
- Repo: <https://github.com/earendil-works/pi> (formerly badlogic/pi-mono) ·
  docs: <https://pi.dev>
- RPC mode: `packages/coding-agent/docs/rpc.md` · commands:
  `docs/rpc-commands.md` · events: `docs/json.md` · extension UI:
  `docs/rpc-extension-ui.md` · types: `src/modes/rpc/rpc-types.ts`
- CLI modes (no ACP): `docs/cli.md`, `docs/cli-integration.md`
- llama.cpp integration: `docs/llama-cpp.md` (`LLAMA_BASE_URL`,
  `LLAMA_API_KEY`, router, `/llama`) · compatible endpoints: `docs/models.md`
- Changelog: `packages/coding-agent/CHANGELOG.md` (v1.6.1, 2026-11-25)

**ACP (optional backend):**
- Protocol: <https://agentclientprotocol.com/>
- Rust SDK: <https://docs.rs/agent-client-protocol> ·
  <https://github.com/agentclientprotocol/rust-sdk>

**Other:**
- llama.cpp server: `--parallel`, `--cache-reuse`, router mode (llama.app)
- TOML crate: <https://github.com/toml-rs/toml> (1.x, serde built in)
- Reference patterns (copied, not linked): rustmetrics `src/config.rs`,
  `src/llamacpp/{mod,tui}.rs`, `src/snapshot.rs`
