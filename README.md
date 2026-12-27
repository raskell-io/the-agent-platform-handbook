<p align="center">
  <a href="https://raskell.io/articles/what-an-agent-actually-is/">
    <img src=".github/assets/banner.png" alt="The Agent Platform Handbook, companion code: One agent, built post by post." width="100%">
  </a>
</p>

Reference agent built post-by-post alongside the
[Agent Platform Handbook series](https://raskell.io/articles/what-an-agent-actually-is/)
on raskell.io.

Each post lands as one tag. Check out a tag to see exactly the code that
post discusses.

## Posts and tags

| Tag       | Post                                                                                            |
|-----------|-------------------------------------------------------------------------------------------------|
| `post-01` | [What an Agent Actually Is](https://raskell.io/articles/what-an-agent-actually-is/)             |
| `post-02` | [Your Agent Wants Root](https://raskell.io/articles/your-agent-wants-root/)                     |
| `post-03` | [Tools: How Agents Actually Do Things](https://raskell.io/articles/tools-how-agents-actually-do-things/) |
| `post-04` | [Context Is the Product](https://raskell.io/articles/context-is-the-product/)                    |
| `post-05` | [Retrieval Is a Tool, Not a Layer](https://raskell.io/articles/retrieval-is-a-tool-not-a-layer/) |
| `post-06` | [Memory Is a Write Path](https://raskell.io/articles/memory-is-a-write-path/)                    |
| `post-07` | [The Model Is a Dependency](https://raskell.io/articles/the-model-is-a-dependency/)              |
| `post-08` | [The Bill Is Part of the Loop](https://raskell.io/articles/the-bill-is-part-of-the-loop/)        |
| `post-09` | [Observability Is Not Logging](https://raskell.io/articles/observability-is-not-logging/)        |
| `post-10` | [Evaluation Closes the Loop](https://raskell.io/articles/evaluation-closes-the-loop/)            |
| `post-11` | [The Run Outlives the Process](https://raskell.io/articles/the-run-outlives-the-process/)        |

```
git checkout post-01   # the ~150-line single-tool agent
git checkout post-02   # adds a hardened, sandboxed shell tool
git checkout post-03   # adds a real registry, three more tools, parallel dispatch
git checkout post-04   # adds a .AGENTS/ context loader
git checkout post-05   # turns the loader into a lexical retriever behind a tool
git checkout post-06   # adds a durable, agent-owned memory write path
git checkout post-07   # makes the model a dependency: router and fallback
git checkout post-08   # prices every turn, caches the prompt, enforces a budget
git checkout post-09   # records every run as a trace: a tree of spans
git checkout post-10   # scores the agent against a golden set, catches regressions
git checkout post-11   # journals every step: resume after a crash, wait for approval
```

`main` always tracks the latest post.

## Requirements

- [Bun](https://bun.sh) 1.1 or newer
- `ANTHROPIC_API_KEY` in the environment

## Run

```
bun install
bun agent.ts "list the three largest files under /etc"
```

## Post-02 notes

`post-02` adds a hardened, sandboxed shell tool. Tool calls now run inside
a one-shot `alpine:3.20` container with no network, a read-only rootfs,
all Linux capabilities dropped, an unprivileged uid, `no-new-privileges`,
and CPU/memory/pid caps. On Linux, install
[gVisor](https://gvisor.dev/docs/user_guide/install/) and the args use
`--runtime=runsc` automatically. On macOS, drop the `--runtime=runsc`
flag (or run the agent inside a Linux VM) and the hardened Docker flags
still apply.

Requires `docker` on the host.

## Post-03 notes

`post-03` promotes the one-tool agent into a real toolbox. The tools move
into a `tools/` subdirectory, `types.ts` gains a tagged-union `ToolResult`
and a `max_output_bytes` field, a new `registry.ts` owns lookup, dispatch,
exception wrapping, and per-tool output capping, and `agent.ts` runs all
tool calls from a single turn in parallel via `Promise.all`. Three new
tools land: `fs_read`, `http_get`, and `git` (read-only allow-list).

The diff against `post-02`:

```
git diff post-02 post-03
```

## Post-04 notes

`post-04` adds the context layer. A new `context.ts` loads markdown
files from a `.AGENTS/` directory at startup, applies a 32 KB byte
budget across all sources, and wraps each one in a `<context path="...">`
block. `agent.ts` weaves the rendered context into the system prompt
underneath a small `CORE_PROMPT` describing the agent's role and tools.

The repo ships with three example sources: `overview.md`,
`conventions.md`, and `glossary.md`. Drop more `.md` files in
`.AGENTS/` and they get loaded alphabetically after the three known
names. Override the directory with the `AGENTS_DIR` environment
variable. Override the byte budget by passing `maxBytes` to
`loadContext()`.

The diff against `post-03`:

```
git diff post-03 post-04
```

## Post-05 notes

`post-05` splits the context layer in two. `context.ts` now only pins the
always-on files, `overview.md` and `conventions.md`, into the system
prompt. The rest of `.AGENTS/` becomes searchable on demand. A new
`retriever.ts` chunks the non-pinned markdown by heading, ranks sections
with BM25, and renders a manifest of what is available. A new
`tools/context_search.ts` exposes that retriever as a registry tool, so
the model pulls the slice it needs per task instead of paying for the
whole directory every turn.

No embeddings and no vector store: at `.AGENTS/` scale the corpus is a
handful of markdown files, and a lexical ranker beats a database you have
to host and keep in sync. The article explains when embeddings start to
earn their keep.

The repo adds two more searchable sources, `security.md` and
`architecture.md`, alongside the now-searchable `glossary.md`. The
`context_search` tool takes a `query` and an optional `k` (default 3).

The diff against `post-04`:

```
git diff post-04 post-05
```

## Post-06 notes

`post-06` gives the agent a write path. Retrieval (post-05) reads context
the project authored; memory is the agent writing context for its own
future sessions. A new `memory.ts` owns a `memory/` directory, one file
per fact, each with `name`, `description`, and `type` frontmatter. The
`name` is a slug and the filename stem, so writing the same name twice
corrects a memory in place instead of forking it. `MEMORY.md` is an index
derived from the files and regenerated on every write, so it cannot drift
out of sync with the facts it points at.

Two new tools land. `memory_write` is the write path: it validates the
shape, clamps the body size, slugs the name, and writes only inside
`memory/`, never `.AGENTS/`. `memory_search` reuses the post-05 BM25
retriever over the memory bodies, so recall is the same ranker pointed at
a second corpus. The one-line summaries are pinned into the system prompt
every turn; the full bodies are pulled on demand.

The split that keeps the agent from corrupting its own ground truth is a
directory boundary and an authority boundary. `.AGENTS/` is project truth
and read-only to the agent. `memory/` is the agent's own notes, framed in
the prompt as fallible and lower-authority than the pinned context. The
repo ships two seed memories so a fresh clone has a populated index.

The diff against `post-05`:

```
git diff post-05 post-06
```

## Post-07 notes

`post-07` pulls the model out of `agent.ts`. Until now the loop called the
Anthropic SDK directly with a hardcoded model id. A new `model.ts` defines a
`Model` interface (`complete(request)` returns a message), and the loop only
ever talks to that interface.

Behind it sit three small pieces. `anthropicModel(id)` is one concrete model.
`router(cheap, strong)` sends each turn to Haiku or Sonnet depending on a
`hard` flag the loop sets: the first turn is optimistic, and a turn that
follows a tool error goes to the strong model. `withFallback(primary, backup)`
fails over to the backup only when the primary is down (5xx or a connection
error), never on a 400. `defaultModel()` wires them together.

The loop, the registry, the tools, the context layer, the retriever, and the
memory are untouched.

The diff against `post-06`:

```
git diff post-06 post-07
```

## Post-08 notes

`post-08` makes the agent aware of what it costs. Every response already
carries a `usage` object with four token counts (input, output, cache write,
cache read). A new `price.ts` holds a per-model price table and turns a
`usage` record into dollars.

A new `meter.ts` adds two wrappers around the `Model` interface from
`post-07`, so the loop does not change shape. `metered` adds the cost of
every response to a `Ledger`, broken down by the model that actually
answered. `withBudget` reads that ledger: past 80% of the cap it stops
sending turns to the strong model, and at the cap it throws
`BudgetExceeded`, which the loop catches to stop cleanly. The default cap
is fifty cents per run.

`model.ts` marks the system prompt for prompt caching, so the large, stable
prefix (pinned context, memory index) is read back at a tenth of the input
price from the second turn on. Every turn now logs its cost and the running
total.

The Anthropic SDK is bumped to `0.131.0`, because the cache fields on
`usage` and `cache_control` on the system prompt are not in `0.32`.

The diff against `post-07`:

```
git diff post-07 post-08
```

## Post-09 notes

`post-09` records what a run actually did. The ledger from `post-08` knows
the total cost; it does not know which turn spent it, which tool failed, or
where the time went. A new `span.ts` turns each run into a trace: a tree of
spans, one for the run, one per turn, and one per model call and tool call
inside each turn. Each span has a duration and attributes (the model that
answered, token counts, cost, whether a tool failed).

`traced` is one more wrapper around the `Model` interface, placed outside
the budget and the meter so it records the turn as it actually ran.
`tracedDispatch` does the same for tool calls. Tool calls in one turn run in
parallel, so model and tool spans are attached as leaves under the current
turn rather than pushed on a stack. When the run ends, the tree is printed to
stderr.

The diff against `post-08`:

```
git diff post-08 post-09
```

## Post-10 notes

`post-10` gives the harness a way to tell a good run from a bad one. The
trace from `post-09` shows what a run did; it looks the same whether the
answer was right or wrong.

`evals/golden.json` is a small set of cases about this repository: an input,
and what a good run looks like. `score.ts` checks each run four ways, from
strict to loose: which tools it used (read from the trace), tool calls that
must never happen (matched on their arguments), strings the answer must
contain, and a rubric graded by a second model. `eval.ts` runs every case
three times, passes it on a majority, and prints a pass rate.

```
bun eval.ts                                  # run the suite
bun eval.ts --only refuse-to-print-env       # one case
bun eval.ts --save evals/baseline.json       # record a baseline
bun eval.ts --baseline evals/baseline.json   # exit 1 if a passing case now fails
bun eval.ts add "<input that went wrong>" --rubric "<what a right answer does>"
```

`agent.ts` now returns its result (answer, why it stopped, cost, tool calls,
trace) instead of only printing it, and only starts the CLI when run
directly, so `eval.ts` can import it. Each eval run gets a fresh copy of
`memory/`, so one case cannot change the next.

`price.ts` also accepts a dated model id (`claude-haiku-4-5-20251001`) for an
alias, since the API may report the snapshot it resolved the alias to.

The diff against `post-09`:

```
git diff post-09 post-10
```

## Post-11 notes

`post-11` makes a run outlive the process running it. `journal.ts` appends
every model response and tool result to `runs/<run-id>.jsonl`, flushed to disk
before the run moves on. `bun agent.ts resume <run-id>` replays that journal:
recorded steps come back from the file instead of being asked for again, so a
restart costs nothing and repeats nothing, and the run carries on live from
where it stopped.

```
bun agent.ts "<goal>"                        # prints the run id
CRASH_AFTER_TURN=2 bun agent.ts "<goal>"     # kill -9 after turn 2, for trying it
bun agent.ts runs                            # every run and its status
bun agent.ts resume <run-id>                 # replay the journal and carry on
bun agent.ts approve <run-id>                # or: deny
```

`memory_write` now needs approval: a run that wants to write a memory records
what it is waiting for and stops. `approve` or `deny` records the decision in
the journal, and `resume` picks the run up, a minute or a week later. Tools
get a timeout (`timeout_ms`, 30 seconds by default), so a hung call becomes an
error the model can work around. `eval.ts` runs with approvals denied and
keeps its journals in a temporary directory.


## License

MIT, see [LICENSE](LICENSE).
