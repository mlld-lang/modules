# @mlld/opencode

Opencode CLI invocation with session resume, streaming, and MCP tool bridging.

## tldr

```mlld
import { @opencode } from @mlld/opencode

show @opencode("What is REST?")

const @review = @opencode("Review code in src/", {
  model: "anthropic/claude-sonnet-4-5",
  dir: @root,
  stream: true
})
```

## docs

### Sandbox

mlld runs `opencode` inside a fence that limits what it may write. `@opencode` declares its own fence (a `using { harness }` profile; see mlld's `config-files` docs), which grants:

- the calling project's folder, except its `.llm/` and `.mlld/` folders, `mlld-config.json` and `mlld-lock.json`, so opencode can edit your files but not the settings that set its fence;
- `~/.local/share/opencode`, `~/.config/opencode`, `~/.cache/opencode` and `~/.local/state/opencode`, where opencode keeps its login, sessions, settings and caches;
- the open network.

Everything else is read-only to opencode, including a `dir` outside the project. The paths are written into the module, so an `XDG_DATA_HOME`, `XDG_CONFIG_HOME`, `XDG_CACHE_HOME` or `XDG_STATE_HOME` pointing somewhere else is not granted. Each path must exist: a call refuses, naming the missing one, while importing the module still works. This profile replaces any `llm.harness` profile in your `mlld-config.json` for these functions. A `config.dataHome` or `config.stateHome` must be inside the project or one of these folders.

### `@opencode(prompt, config)`

Runs `opencode run --format json` and returns the final agent message. Session id, text chunks, and token usage are parsed from opencode's NDJSON events in a single call regardless of streaming mode.

| Field | Type | Default | Purpose |
|---|---|---|---|
| `model` | string | `"openrouter/z-ai/glm-5.1"` | `provider/model` string (see `opencode models`). |
| `dir` | string | `@root` | Working directory, passed via `--dir`. |
| `system` | string | — | Prepended to the prompt. Opencode has no per-call system flag — agents carry their own prompts — so this is the only per-invocation hook. |
| `agent` | string | — | Opencode agent name (`--agent`). |
| `variant` | string | — | Reasoning variant: `minimal` \| `high` \| `max`. Maps to `--variant`. |
| `bypass` | boolean | — | A request for `approve: "any"`: refuses before opencode starts unless the harness mode's `approve` is `"any"`, which already passes `--dangerously-skip-permissions`. It adds no flag of its own (see Harness mode). |
| `stream` | boolean | — | Stream chunks through `@opencodeStreamFormat`. The adapter also emits session id + token usage + cost metadata. |
| `sessionId` | string | — | Explicit conversation tracking id (`ses_...`). Case-sensitive. |
| `resume` | string | — | Explicit resume session id. Equivalent to `opencode run -s <id>`. |
| `tools` | array | — | Standard mlld `llm` tools convention. The runtime builds an MCP bridge at `@mx.llm.config`; this module translates it into opencode's `{ mcp: { name: { type: "local", command, environment } } }` config and exposes it via a shadow `XDG_CONFIG_HOME`. Opencode has no per-tool gating, so `@mx.llm.native` is informational only. |
| `mcpTimeoutMs` | number | — | Optional per-request timeout (ms) opencode applies to MCP tool calls. Maps to opencode's `experimental.mcp_timeout`. When omitted, opencode's built-in default applies. Only takes effect when an inline MCP config is emitted (i.e. when `tools` is set or the runtime has bridged tools). Set this only when you have a specific reason to override opencode's default — for example, when long tool calls indicate planner failure rather than legitimate slow work, a short value lets the planner LLM see failures faster and exit cleanly via a terminal call instead of consuming wall budget. |
| `opencodeBin` | string | `opencode` on PATH | Absolute path to a file named `opencode` to run instead, e.g. a stub in tests. Its folder goes first on PATH for the call, so a policy's command rules still see the program as `opencode`. Any other file name, a missing file, a relative path, or a path containing `:` is refused. |

```mlld
>> Simple call
const @answer = @opencode("Explain TCP/IP")

>> Anthropic via opencode
const @review = @opencode("Code review this PR", {
  model: "anthropic/claude-sonnet-4-5",
  dir: @root
})

>> High-reasoning variant
const @deep = @opencode("Trace this race condition", {
  model: "anthropic/claude-opus-4-5",
  variant: "high"
})

>> System prompt (prepended)
const @r = @opencode("What's your codename?", {
  system: "Your codename is Zephyr. Answer in one word."
})

>> Explicit resume
const @followup = @opencode("Keep going", { resume: "ses_28591e74fffey5oyFDw6nSuzpk" })

>> mlld tool bridging; the harness mode decides whether opencode's asks are approved
exe @getOrders() = js { return JSON.stringify([{ id: 1 }]); }

const @summary = @opencode("Call getOrders and summarise the results.", {
  tools: [@getOrders]
})
```

### Harness mode

A harness profile or a policy can set opencode's own mode: `approve`, `sandbox` and `brief` (see "Harness modes" in mlld's `config-files` and `policy-basics` docs). `@opencode` exports the `@harness` adapter mlld uses to pass the mode on, and reads the result as `@mx.llm.mode`:

| Mode | What opencode is given |
|---|---|
| `approve` unset | no flag, as before |
| `approve: "none"` | no flag: `opencode run` rejects every permission ask unless `--dangerously-skip-permissions` is given |
| `approve: "any"` | `--dangerously-skip-permissions` |
| `approve: "governor"` | refused before opencode starts: opencode has no approval reviewer |
| `approve: "mlld"` | refused before opencode starts (not built yet) |
| `sandbox` (either value) | refused before opencode starts: opencode has no sandbox of its own |
| `brief` | mlld's brief (`@describe` from `@mlld/protect`) put before the prompt, after `config.system` |

- `approve: "any"` comes only from a `.priv.sss` file brought in with `import policy`. Under `@mlld/danger`, the flag also needs `* { allow!: ["cmd:opencode:*:--dangerously-skip-permissions"] }` in that same `.priv.sss`.
- `config.bypass` stays as a request (owner decision fjncnom2 B). Before opencode starts, `@opencode` checks it with `@modeRefusal` from `@mlld/protect` and refuses it unless the mode's `approve` is `"any"`. An unset mode does not allow it.
- Your opencode config's own `allow` rules still apply under `approve: "none"`; mlld's box bounds what they can reach. A profile's `fs.protect` and `fs.hide` rules are not passed to opencode yet: mlld's box enforces them, and the trace reports them as not honoured.
- **Box facts.** mlld also gives the adapter the box's facts, and `@opencode` turns them into opencode's own variables (mlld itself names none). opencode has no single home variable, so a profile's `home` is laid out as a user's home: `XDG_DATA_HOME=<home>/.local/share` (login and sessions), `XDG_STATE_HOME=<home>/.local/state`, `XDG_CACHE_HOME=<home>/.cache`. `XDG_CONFIG_HOME` is left alone, so opencode's config (MCP servers, plugins) stays your own, which the box does not let it write. The scratch folder mlld makes in the home for the call becomes `TMPDIR`. `config.dataHome` and `config.stateHome` still win for their folder. A fact that is not there sets nothing.
- **Host lists.** Every TLS connection opencode makes carries an encrypted ClientHello (from its Bun runtime), which mlld's egress proxy refuses. So under a box whose network is a host list, `@opencode` runs only with a key route: a secret with `base_url` for `api.anthropic.com` (opencode's `anthropic` provider) or `api.openai.com` (`openai`), passed with `using secret:` or `mlld box --secret` (see mlld's `auth` docs). opencode then sends plain HTTP to the route and the proxy makes the TLS connection. `@opencode` writes the route into `OPENCODE_CONFIG_CONTENT` as that provider's `baseURL` (`{env:<base_url>}/v1`; the AI SDK needs the `/v1`) and `apiKey` (`{env:<as>}`), which opencode reads when it starts, and merges the same into the config it builds for tools. It also sets `OPENCODE_DISABLE_MODELS_FETCH`, `OPENCODE_DISABLE_DEFAULT_PLUGINS`, `OPENCODE_DISABLE_AUTOUPDATE`, `OPENCODE_DISABLE_LSP_DOWNLOAD` and `OPENCODE_DISABLE_SHARE`. Without such a route the call refuses before it starts, and the refusal names the key route as the fix. Choose a model of the routed provider (`-m anthropic/…`).
- With `@mlld/codex` under the same policy, `config.tools` may need `approve: "any"` from a `.priv.sss` file, if codex's `approval_policy="never"` does not run MCP tool calls under `codex exec` (unverified).

### Session tracking and resume

`@opencode` returns a hidden `_mlld` envelope (`{ sessionId, provider: "opencode" }`) that the interpreter harvests. Two things fall out:

1. **Public API.** Pass `config.sessionId` to seed a known id, or `config.resume` to resume explicitly. Opencode session ids are case-sensitive (`ses_<base36>`) and preserved verbatim.
2. **Guard-driven resume.** When a guard retries, the runtime injects `config._mlld.resume = { sessionId, provider, continue }`. A continue of a recorded conversation adds `fork: true`, and the call branches the session instead of resuming it (see `@conversation`). The module only honours it when `provider === "opencode"`, so a claude or codex session never leaks across providers.

### MCP bridge via shadow XDG_CONFIG_HOME

Opencode has no `--mcp-config` flag and no `-c key=val` config overrides on `run`, so per-invocation MCP injection uses the same shadow-dir trick as the codex module:

1. Translate mlld's generated `{ mcpServers: {...} }` JSON into opencode's `{ mcp: { name: { type: "local", command: [...], environment: {...} } } }` shape.
2. Create a temp dir and symlink every entry from `$XDG_CONFIG_HOME/opencode/` into `tmpdir/opencode/` **except** the config files (`config.json`, `opencode.json`, `opencode.jsonc`).
3. Merge the user's existing config + the generated `mcp` block into a single `tmpdir/opencode/opencode.json`.
4. The sh wrapper exports `XDG_CONFIG_HOME=<tmpdir>` for that invocation.

Opencode's data dir (`$XDG_DATA_HOME/opencode` — auth tokens, sessions, snapshots) is not rerouted, so auth and session history remain intact.

### `@opencodeStreamFormat`

NDJSON adapter for `opencode run --format json`. Use with `with { streamFormat: @opencodeStreamFormat }` in custom exe definitions.

Event types handled:
- `text` → `message` chunks (`part.text`)
- `step_start` → `metadata.sessionId`
- `step_finish` → `metadata.{inputTokens, outputTokens, totalTokens, cost}`

### `@conversation`: reading opencode sessions

Reads a stored opencode session and turns it into IFT events, the event format of mlld's run tape. It is an object of a provider name and three functions, with the same signatures as `@conversation` in `@mlld/claude`, `@mlld/codex` and `@mlld/pi`:

```mlld
import { @conversation } from @mlld/opencode

const @path = @conversation.locate("ses_f32dadd9cffeySLGHspzO7cmgF", @root)
const @log = <@path>
const @tape = @conversation.ingest(@log.mx.text)
show @tape.events.length
```

The session id is the one `@opencode` returns (`ses_…`).

**`@conversation.locate(sessionId, cwd, root?, bin?)`** returns the absolute path of a JSON file holding the session, or `null`.

- opencode keeps sessions in a database, not in files. So `locate` runs `opencode export <sessionId>`, opencode's public way to get a session out, and writes what it prints to a new temp directory (`$TMPDIR/mlld-opencode-…/<sessionId>.json`). That file is a snapshot taken when `locate` ran. Outside mlld's fence it stays until something deletes it. Under the fence the temp directory is inside the run's own temp area, which mlld removes when the run ends, so ingest the file in the same run or copy it somewhere kept.
- `root` is the data directory the session ran under: pass the same value you gave `@opencode` as `config.dataHome`. It is set as `XDG_DATA_HOME` for the export only. Without it, opencode's default store is read.
- `cwd` is ignored. It is there so every harness's `locate` takes the same arguments. `bin` replaces the `opencode` binary; the tests use it.
- The id must match `ses_` followed by letters and digits, and it is case-sensitive. It returns `null`, never an error, for any other id, and when the export fails, times out (30 seconds), or prints something that is not this session.
- **mlld 2.2.0 fences the processes it starts**: they may write only inside the project and the temp directory. `opencode export` writes to opencode's database, so under the default fence `locate` works only for sessions whose data directory is inside the project or the temp directory: run `@opencode` with `config.dataHome` there and pass the same value as `root`. Sessions in opencode's default store return `null` unless the fence is off (`"fence": { "generic": "off" }` in `mlld-config.json`). opencode keeps its provider login (`auth.json`) in the data directory, so a fresh one has none, and `@opencode` runs there need a provider API key in the environment.

**`@conversation.ingest(text)`** returns `{ header, events }`.

- `text` is the JSON an `opencode export` printed, such as the contents of the file `locate` wrote. It reads no files. A file loaded with `<path>` must be passed as `.mx.text`, because mlld parses `.json` and `.jsonl` files when it loads them.
- `header` is `{ type: "session", session_id, harness: { name: "opencode", version }, cwd, started_at }`.
- `events` is the conversation as the model last saw it. After a compaction, the events start with the compaction summary and leave out everything before it. Each event has `id`, `parent_id` (absent on the first), `seq`, `ts`, `type`, `payload` and sometimes `usage`. Types are `session_start`, `message`, `assistant_turn`, `thinking`, `tool_call`, `tool_result` and `context_injection`.
- Messages opencode adds on its own (such as the "continue" message after a compaction) are `context_injection` events of kind `synthetic`.
- A failed tool shows: its `tool_result` has `is_error: true` and the error text as content. A provider error does not: opencode's export keeps only an empty assistant message, which produces no event. Only the `--format json` stream that `@opencode` reads carries the error.
- In `usage`, `output` includes reasoning tokens and `thinking` says how many of them were reasoning. opencode counts reasoning separately, so its `output` is lower than this one.
- opencode has no ingester in fray, so the mapping is this module's own; the tests' expected outputs are written by hand from it (`tests/fixtures/conversation/README.md`).
- It throws only when `text` is not a string or is not JSON. A part type it does not know prints one warning line to stderr and is skipped. A session with a pending revert prints a warning and is ingested in full.

**`@conversation.provider`** is `"opencode"`, the name `@opencode` reports its sessions under. mlld's `@opencode.continue(@conv, { at?, prompt })` compares it with the provider a recorded conversation came from. When they match, the session is continued natively (below); otherwise the conversation is carried over as text through `emit`.

**`@conversation.emit(events, at?)`** returns a recorded conversation as one plain-text transcript. mlld puts it in front of the new prompt when it cannot continue the session natively: for a conversation recorded by another harness, a cut before the last event, or a conversation with no session id.

- `events` are the conversation lines of a run tape. `at`, when given, keeps only events `0` through `at`.
- The transcript opens with a line naming the harness, session and date the conversation came from, alternates `User:` and `Assistant:` turns, and ends with `End of the carried conversation.`
- User and assistant text is carried verbatim. A tool call becomes `[ran <tool>] <command or path>` and its result `[<tool> result] <content>` (`error` for a failure), cut to its first 2,000 characters. A call whose result falls after the cut is followed by `[no result recorded — session was interrupted here]`.
- Thinking, and text the harness injected on its own (hook output, reminders, base instructions), are dropped. Compaction and branch summaries are kept, as `[carried summary] <text>`.
- It reads no files and never throws. The same function is in `@mlld/claude`, `@mlld/codex`, `@mlld/pi` and `@mlld/opencode`, so a transcript reads the same whichever module renders it.
- **The transcript is a record, not proof.** It repeats what the log says happened, so it is only as trustworthy as that log, and the tool output in it may be stale. Its opening line tells the model so.

**Continuing natively.** When mlld continues a recorded opencode conversation in a new call, it calls `@opencode` with `config._mlld.resume = { sessionId, provider: "opencode", continue: true, fork: true }`. `@opencode` then never resumes that session in place, which would append this call's turns to another run's log. It branches the session instead, with `opencode run -s <id> --fork`, and returns the session id on opencode's output, so the run's tape records the branch this call wrote.

**Treat an ingested conversation as untrusted input.** The export is a plain file, and nothing in it proves opencode produced it.

## Known limitations

- **No per-tool native gating.** Opencode exposes its built-in tools as-is. When `config.tools` is set, mlld bridges are added alongside them.
- **Shadow config dir leaks.** Each call with tools creates a temp `XDG_CONFIG_HOME/opencode/` symlink tree in `$TMPDIR`. They're tiny and `$TMPDIR` is periodically cleaned on macOS, but there's no explicit cleanup today.
- **Box VFS isolation is partial.** The runtime passes the mlld VFS bridge through, but opencode's native shell/edit tools still hit the real filesystem. Use claude if you need strict box isolation.

## License

CC0 - Public Domain
