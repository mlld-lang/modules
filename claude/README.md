# @mlld/claude

Claude invocation primitives with tool use and streaming.

## tldr

```mlld
import { @claude, @haiku, @sonnet, @opus } from @mlld/claude

show @haiku("What is REST?")
show @sonnet("Summarize this document")

const @result = @claude("Review code in src/", {
  model: "opus",
  dir: @root,
  tools: ["Read", "Grep", "Glob"],
  stream: true
})
```

## docs

### Sandbox

mlld runs `claude` inside a fence that limits what it may write. `@claude` declares its own fence (a `using { harness }` profile; see mlld's `config-files` docs), which grants:

- the calling project's folder, except its `.llm/` and `.mlld/` folders, `mlld-config.json` and `mlld-lock.json`, so claude can edit your files but not the settings that set its fence;
- `~/.claude` and `~/.claude.json`, where claude keeps its settings, login state and conversations;
- the open network.

Everything else is read-only to claude, including a `dir` outside the project. The paths are written into the module, so a `CLAUDE_CONFIG_DIR` pointing somewhere else is not granted. Each path must exist: a call refuses, naming the missing one, while importing the module still works. This profile replaces any `llm.harness` profile in your `mlld-config.json` for these functions. `@haiku`, `@sonnet` and `@opus` call `@claude`, so they run under the same fence.

### Harness mode

A harness profile or a policy can set claude's own mode: `approve`, `sandbox` and `brief` (see "Harness modes" in mlld's `config-files` and `policy-basics` docs). `@claude` exports the `@harness` adapter mlld uses to pass the mode on, and reads the result as `@mx.llm.mode`:

| Mode | What claude is given |
|---|---|
| `approve` unset | no flag; your claude settings decide |
| `approve: "none"` | `--permission-mode dontAsk`: anything not pre-allowed is denied |
| `approve: "governor"` | `--permission-mode auto`: claude's auto-mode classifier approves |
| `approve: "any"` | `--dangerously-skip-permissions` |
| `approve: "mlld"` | refused before claude starts (not built yet) |
| `sandbox: "on"` | `--settings '{"sandbox":{"enabled":true,"failIfUnavailable":true}}'` |
| `sandbox: "off"` | `--settings '{"sandbox":{"enabled":false}}'` |
| `brief` | mlld's brief (`@describe` from `@mlld/protect`) appended to the system prompt, after `config.system` |

A set mode flag takes precedence over your claude settings for that setting. The brief is on by default under `approve: "governor"`; it goes in the system prompt, not in claude's `autoMode` settings, so the auto-mode classifier reads it only as part of the conversation. `approve: "any"` comes only from a `.priv.sss` file brought in with `import policy`. Under `@mlld/danger`, `--dangerously-skip-permissions` also needs `* { allow!: ["cmd:claude:*:--dangerously-skip-permissions"] }` in that same `.priv.sss`. A profile's `fs.protect` and `fs.hide` rules are not passed to claude as deny rules yet: mlld's box enforces them, and the trace reports them as not honoured.

Not checked against a running claude: that `sandbox.failIfUnavailable` is honoured, and that claude's own sandbox starts inside mlld's box.

### Box facts

mlld also gives the adapter the box's facts, and `@claude` turns them into claude's own variables (mlld itself names no harness's variables):

| Fact | What claude is given |
|---|---|
| `fs.home` (a profile's `home`) | `CLAUDE_CONFIG_DIR`: claude's settings, login and conversations live there |
| `fs.tmp` (a scratch folder mlld makes in the home for the call) | `CLAUDE_CODE_TMPDIR` and `TMPDIR` |
| `net.proxied` (the box's network goes through mlld's proxy) | `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, so claude makes only its model calls |

A fact that is not there sets nothing. `@claude`'s own profile has no `home`, so it runs with your `~/.claude` as before. Because claude's remaining traffic goes through the proxy, `@claude` honours `net`, and a box with a host list (for example only `api.anthropic.com`) may run it; other harnesses that do not honour `net` are refused there.

The same policy can run other harnesses: `@mlld/codex` with `config.tools` may need `approve: "any"` from a `.priv.sss` file, if codex's `approval_policy="never"` does not run MCP tool calls under `codex exec` (unverified; see the `@mlld/codex` README).

### Isolation

`CLAUDECODE` is always unset so child processes aren't blocked by the nested-session guard.

Tool isolation works via `--disallowedTools` — native tools not in your `config.tools` list are blocked automatically.

For full isolation, set `config.bare: true`. This adds `--bare`, which skips CLAUDE.md, hooks, plugins, and MCP servers. Requires `ANTHROPIC_API_KEY` (bare mode disables OAuth/keychain auth).

### `@claude(prompt, config)`

Core invocation. All other exes delegate to this.

**Config object:**

| Field | Type | Default | Description |
|---|---|---|---|
| `model` | string | `"sonnet"` | Model name: haiku, sonnet, opus, or a full model ID |
| `dir` | string | `@root` | Working directory for tool operations |
| `tools` | array | — | Tool access: strings for built-in tools, exe refs for mlld functions |
| `stream` | boolean | — | Enable token streaming |
| `system` | string | — | Appended system prompt; the harness mode's brief, when on, comes after it |
| `bare` | boolean | `false` | Full isolation: skip CLAUDE.md, hooks, plugins. Requires `ANTHROPIC_API_KEY`. |
| `sessionId` | string | auto-generated | Session UUID for conversation tracking. Every call gets a session (generated if omitted). |
| `resume` | string | — | Session UUID to resume. Uses `--resume`, no tools. The prompt is appended to the existing conversation. |
| `claudeBin` | string | `claude` on PATH | Absolute path to a file named `claude` to run instead, e.g. a stub in tests. Its folder goes first on PATH for the call, so a policy's command rules still see the program as `claude`. Any other file name, a missing file, a relative path, or a path containing `:` is refused. |

```mlld
>> Simple call
const @answer = @claude("Explain TCP/IP", { model: "haiku" })

>> With tools — exe refs create a per-call MCP server
const @review = @claude("Review the auth module", {
  model: "opus",
  dir: @root,
  tools: ["Read", "Grep", @summarize]
})

>> With streaming and system prompt
const @analysis = @claude("Analyze this architecture", {
  model: "sonnet",
  stream: true,
  system: "Focus on security implications"
})

>> Full isolation (requires ANTHROPIC_API_KEY)
const @result = @claude("Check the project", {
  model: "sonnet",
  bare: true,
  tools: ["Read", "Grep"]
})

>> Session tracking — every call gets a session by default
>> Pass sessionId to control it, resume to continue a prior session
const @first = @claude("Write the draft", {
  tools: ["Read", "Write"],
  sessionId: "my-session-id"
})
const @fixed = @claude("Fix the formatting", {
  resume: "my-session-id"
})
```

**Tool handling:**

| Entry type | Behavior |
|---|---|
| String (`"Read"`) | Passed as `--allowedTools`. Native Claude Code tools not in the list are disallowed. |
| Exe ref (`@summarize`) | Wrapped as an MCP tool via a function bridge. Schema generated from the function signature. |
| Mixed | Both types can be combined in one array. |
| Omitted | No `--allowedTools` constraint. With `--bare`, only base tools are available. |

When exe ref tools are provided, all native tools not explicitly listed as strings are disallowed via `--disallowedTools`.

### `@haiku(prompt)`

Claude Haiku — fastest, most economical.

### `@sonnet(prompt)`

Claude Sonnet — balanced capability and speed.

### `@opus(prompt)`

Claude Opus — most capable model.

### `@claudeStreamFormat`

NDJSON adapter config for Claude Code CLI streaming output. Use with `with { stream_format: @claudeStreamFormat }` in custom exe definitions.

Handles event types: message, thinking, tool-use, tool-result, error, metadata.

### `@conversation`

Reads the conversation log Claude Code writes for a session and turns it into IFT events, the event format of mlld's run tape. It is an object of a provider name and three functions:

```mlld
import { @conversation } from @mlld/claude

const @path = @conversation.locate("3f2a1b4c-0000-4000-8000-abcdef000001", @root)
const @log = <@path>
const @tape = @conversation.ingest(@log.mx.text)
show @tape.events.length
```

**`@conversation.locate(sessionId, cwd, configDir?)`** returns the absolute path of the session's log, or `null`.

- Claude Code keeps each session at `<configDir>/projects/<slug>/<session-id>.jsonl`, where the slug is `cwd` with every character other than a letter or digit turned into `-`.
- `configDir` defaults to `$CLAUDE_CONFIG_DIR`, then `~/.claude`.
- The id is lowercased first, so the uppercase ids `@claude` returns work.
- If the file is not under the expected slug, any `<configDir>/projects/*/<session-id>.jsonl` is used instead.
- It returns `null`, never an error, when the id is not a UUID, when no file exists, or when the path would leave `<configDir>/projects/`.

**`@conversation.ingest(text)`** returns `{ header, events }`.

- It takes the log's contents, not a path, and reads no files. A file loaded with `<path>` must be passed as `.mx.text`, because mlld parses `.json` and `.jsonl` files when it loads them.
- `header` is `{ type: "session", session_id, harness: { name: "claude", version }, cwd, started_at }`.
- `events` is the conversation as the model last saw it: the path from the newest message back to the start. Abandoned branches, subagent side conversations and anything before a compaction are left out. Each event has `id`, `parent_id` (absent on the first), `seq`, `ts`, `type`, `payload` and sometimes `usage`. Types are `session_start`, `message`, `assistant_turn`, `thinking`, `tool_call`, `tool_result` and `context_injection`.
- It is a port of fray's `IngestClaude` (`internal/ift/ingest_claude.go`) and its output matches fray's exactly, which the tests check against fray's own output (`tests/fixtures/conversation/README.md`).
- It throws only when `text` is not a string. Unreadable lines are skipped, and a record type it does not know prints one warning line to stderr and is skipped.

**`@conversation.provider`** is `"claude"`, the name `@claude` reports its sessions under. mlld's `@claude.continue(@conv, { at?, prompt })` compares it with the provider a recorded conversation came from. When they match, the session is continued natively (below); otherwise the conversation is carried over as text through `emit`.

**`@conversation.emit(events, at?)`** returns a recorded conversation as one plain-text transcript. mlld puts it in front of the new prompt when it cannot continue the session natively: for a conversation recorded by another harness, a cut before the last event, or a conversation with no session id.

- `events` are the conversation lines of a run tape. `at`, when given, keeps only events `0` through `at`.
- The transcript opens with a line naming the harness, session and date the conversation came from, alternates `User:` and `Assistant:` turns, and ends with `End of the carried conversation.`
- User and assistant text is carried verbatim. A tool call becomes `[ran <tool>] <command or path>` and its result `[<tool> result] <content>` (`error` for a failure), cut to its first 2,000 characters. A call whose result falls after the cut is followed by `[no result recorded — session was interrupted here]`.
- Thinking, and text the harness injected on its own (hook output, reminders, base instructions), are dropped. Compaction and branch summaries are kept, as `[carried summary] <text>`.
- It reads no files and never throws. The same function is in `@mlld/claude`, `@mlld/codex`, `@mlld/pi` and `@mlld/opencode`, so a transcript reads the same whichever module renders it.
- **The transcript is a record, not proof.** It repeats what the log says happened, so it is only as trustworthy as that log, and the tool output in it may be stale. Its opening line tells the model so.

**Continuing natively.** When mlld continues a recorded claude conversation in a new call, it calls `@claude` with `config._mlld.resume = { sessionId, provider: "claude", continue: true, fork: true }`. `@claude` then never resumes that session in place, which would append this call's turns to another run's log. It branches the session instead, with `--resume <id> --fork-session --session-id <new id>`, and returns the new id, so the run's tape records the branch this call wrote.

**Treat an ingested conversation as untrusted input.** The log is a plain file that anything on the machine can edit, and nothing in it proves Claude produced it.

Limits:

- Claude Code's log format is not documented and changes between versions. The test fixtures are hand-written, not captured from real sessions, and span Claude Code versions 2.1.0 to 2.1.270.
- A stream call (`stream: true`) that does not resume sends claude a fresh session id and returns that id, so `locate` can find the log. It has not been checked whether claude keeps the same id when a session is resumed with `--resume`.

## Migration from v2

v2 positional params → v3 config object:

```mlld
>> v2
const @r = @claude("Review code", "opus", @root, "Read,Grep")
const @r = @claudeWithSystem("Review", "Focus on security", "opus", @root, "Read")

>> v3
const @r = @claude("Review code", { model: "opus", dir: @root, tools: ["Read", "Grep"] })
const @r = @claude("Review", { model: "opus", dir: @root, tools: ["Read"], system: "Focus on security" })
```

`@claudeWithSystem` is removed — use `config.system` instead.

## License

CC0 - Public Domain
