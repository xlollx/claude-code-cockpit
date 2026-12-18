# Delegation: let Claude hand work to OpenCode, Antigravity, Codex, Gemini CLI or Grok Build

Claude's context is precious. Reading fifty files or a long log to answer a short question fills it with material it never needs again. With [OpenCode](opencode.md), [Antigravity](antigravity.md), [Codex](https://github.com/openai/codex), [Gemini CLI](https://github.com/google-gemini/gemini-cli) or [Grok Build](https://docs.grok.com/build/overview) installed, Claude can give that work to another agent and read only the answer. Design notes: [ADR-0006](../adr/0006-delegation-detached-processes.md).

## Turn it on

The **Delegation** section appears in the panel when `opencode`, `agy`, `codex`, `gemini` or `grok` is in `PATH`. It has one toggle per agent:

- **on**: Claude may delegate **easy, bulky, read-only** work to that agent on its own, such as searching or reading many files, logs or docs, or a summary;
- **off**: Claude delegates to that agent only when you ask.

Toggles are kept across sessions. Claude is told the current choice when a session starts, after `/clear`, and whenever you change one.

## Ask for it

Say it in your own words. Examples:

- "delegate to OpenCode: find every place we call the payments API and list file:line";
- "ask Antigravity for a second opinion on this plan";
- "delegate this to OpenCode with deepseek v4.1". The name is matched against the agent's model list. If it fits several models, Claude shows the candidates and picks one or asks you.
- "ask Codex with gpt-5.5-codex to review this module" or "Gemini CLI with gemini-3-pro". Codex and Gemini CLI have no model list to match against, so give the exact id. The same goes for Grok Build ("Grok Build with grok-4.6"): `grok models` lists its ids.
- "have OpenCode write the boilerplate for the five new modules". This is **write mode**, see below.

## What happens

1. Claude calls the tool `mcp__cockpit__delegate` with a self-contained task. The other agent knows nothing of your conversation.
2. The agent starts in the background, detached from Claude Code. The panel lists it with `◌`; `✕` stops it.
3. Its answer is written to `~/.claude/delegations/<date-time>-<agent>.md`. Claude gets a short message and reads it. Click the task in the panel to copy the path.
4. Claude checks what matters before using it: the answers come from a cheaper model.

With `wait: true` Claude waits for the answer in the same call, up to 10 minutes, instead.

## How each agent runs

| Agent | Read-only | Write mode |
|---|---|---|
| OpenCode | `opencode run --agent plan` | `--agent build` |
| Antigravity | `agy --mode plan` | `--mode accept-edits` |
| Codex | `codex exec -s read-only --ephemeral` | `-s workspace-write` (writes only in its folder) |
| Gemini CLI | `gemini --approval-mode plan` | `--approval-mode auto_edit` |
| Grok Build | `grok --permission-mode dontAsk --tools read_file,grep,list_dir` | adds `write,search_replace` |

None of them auto-approves an action it would have to ask about: headless, it is denied.

## Grok Build

The mod gives Grok Build only the tools the task needs and denies the rest by rule:

- **read-only**: `--tools read_file,grep,list_dir`, with `--allow Read --allow Grep` and `--deny Write --deny Edit --deny Bash --deny MCPTool`;
- **write mode**: `--tools` adds `write,search_replace`, and `Write` and `Edit` are allowed; `Bash` and `MCPTool` stay denied.

Both halves are needed. A tool that only lacks an allow rule ends the whole run ("a headless run cannot ask for approval"), and Grok Build reads the MCP servers of your other tools, so without the `MCPTool` rule it tries them when it has no shell. With the rules above a task that asks for a write or a command gets an answer that says it could not do it. The shell, the web tools and MCP tools are never available, so a delegated Grok Build cannot run a command.

- **Sign in first**: `grok login`, or set `XAI_API_KEY`. A run that is not signed in fails, and the result file says why.
- **The task** is passed as a file, with `--prompt-file`.
- **The answer** is the `result` of the run's JSON output, with its token count. It holds everything the agent said during the run, its short notes between tools included.
- **Sessions**: Grok Build saves every headless run as a session (`grok sessions list`); it has no flag to skip that.
- **Updates**: the run passes `--no-auto-update`, so a delegated task never waits for an update check.
- **No handover yet**: the Handover buttons do not list Grok Build.

Cursor's CLI is not a separate agent here: its documentation (`cursor.com/docs/cli`) now redirects to Grok Build's, so `grok` is the command to install.

## OpenCode Go (subscription)

With OpenCode signed in to an [OpenCode Go](https://opencode.ai) subscription (`opencode auth login` → OpenCode account), `opencode models` lists `opencode-go/…` models. The mod notices them and tells Claude to use one when it delegates to OpenCode, so the work comes out of the flat subscription and not out of pay-per-use models. A name you give that matches the same model both in OpenCode Zen (`opencode/…`) and in Go picks the Go one.

Your OpenCode account can refuse some models. For example, a model hosted outside Europe and the United States is refused when your privacy settings allow only those regions. The delegation then fails, and the result file states OpenCode's reason. Claude picks another model, or you change the setting in the OpenCode console.

## Local models (Ollama, LM Studio, vLLM)

Models that run on your PC or your private network can take delegated work too, through OpenCode, and the data never leaves your machine or network.

1. Start the server: `ollama serve` (port 11434), LM Studio's local server (port 1234), vLLM or llama.cpp with an OpenAI-compatible endpoint.
2. If it is not on one of the default addresses, add it to the `localModels` option (`/config` → cockpit), comma separated, e.g. `http://localhost:11434, http://192.168.1.50:8000`.
3. The Delegation section lists it, `◈ Ollama · localhost:11434 · 3 models`, within two minutes (or press `↻`).
4. Ask: "delegate this to OpenCode with the local qwen3-coder". The model ids look like `local-localhost-11434/qwen3-coder:30b`; a short name is matched as usual, and when it also matches a hosted model Claude asks which one.

The mod asks each server `GET /v1/models` and gives OpenCode the servers as `@ai-sdk/openai-compatible` providers for that run only, through `OPENCODE_CONFIG_CONTENT` (merged into yours if you set it). Your OpenCode config files are not changed. Local models are usually smaller than hosted ones: give them simple, well-bounded tasks.

## Write mode

Only when you ask. The agent may then edit files, but never your working tree:

- inside a git repository it works in a separate **git worktree** at `HEAD`, so your uncommitted changes are not in it;
- outside git it works only in a new, empty folder.

The result file lists the changed files. Claude then:

1. reads the whole diff (`git -C <worktree> diff --cached`);
2. fixes or drops what is wrong, and applies only what passes (`git apply --3way`);
3. runs your project's checks;
4. removes the worktree.

Commits, pushes and deployments are never delegated.

## Data

The other agents send what they read to their own model providers (Google, NVIDIA, OpenRouter, OpenCode). Claude is told never to pass them secrets, tokens, or personal or customer data. The context needed for the task, such as file paths and resource names, does go to them.

## When it is worth it

- **Worth it**: reading a lot to answer a little (a large repository, logs, documentation), or generating a lot from a short spec in write mode.
- **Not worth it**: when a single `grep` is enough, or when Claude would have to write into the task everything the answer needs.

## Files

- `~/.claude/delegations/*.md`: the answers (task, answer, duration, tokens). Delete old ones whenever you like.
- `~/.claude/delegations/work/`: the running jobs' files, cleaned when a job ends.
- `~/.claude/delegations/wt/`: write-mode worktrees, removed by Claude after review. `git worktree prune` in the repository cleans one that was left behind.
