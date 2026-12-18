# claude-code-cockpit

<p align="center"><img src="docs/social-preview.png" alt="claude-code-cockpit: a side panel and a readable chat for Claude Code in the terminal" width="100%"></p>

<p>
  <a href="https://github.com/xlollx/claude-code-cockpit/actions/workflows/validate.yml"><img src="https://github.com/xlollx/claude-code-cockpit/actions/workflows/validate.yml/badge.svg" alt="Validate"></a>
  <a href="https://github.com/xlollx/claude-code-cockpit/stargazers"><img src="https://img.shields.io/github/stars/xlollx/claude-code-cockpit?style=flat&color=e8a33d" alt="GitHub stars"></a>
  <a href="https://github.com/xlollx/claude-code-cockpit/commits"><img src="https://img.shields.io/github/last-commit/xlollx/claude-code-cockpit?style=flat" alt="Last commit"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-AGPL--3.0-blue?style=flat" alt="License: AGPL-3.0"></a>
  <a href="https://www.claudepluginhub.com/plugins/xlollx-cockpit?ref=badge"><img src="https://www.claudepluginhub.com/badge/xlollx-cockpit" alt="Listed on ClaudePluginHub"></a>
  <a href="https://ko-fi.com/xlollx"><img src="https://img.shields.io/badge/Ko--fi-support-72a4f2?style=flat&logo=kofi&logoColor=white" alt="Support me on Ko-fi"></a>
  <a href="https://github.com/sponsors/xlollx"><img src="https://img.shields.io/badge/GitHub%20Sponsors-%E2%99%A5-ea4aaa?style=flat&logo=githubsponsors&logoColor=white" alt="GitHub Sponsors"></a>
</p>

A Claude Code mod for the terminal. It adds two things:

- an **operational side panel** that shows where you are (folder, Azure, Kubernetes, git), which model you are using, how full the context is, what is running in Azure DevOps and what you changed in the session;
- a **chat that is easier to read**: boxed prompts, coloured headings and lists, tables with a header and stripes, code blocks with a **Copy code** button, and a thin line between turns.

The look is inspired by OpenCode.

![A tour of the cockpit: the side panel, search, Copy buttons under tables and code, compact mode](docs/demo.gif)

Used every day on Windows Terminal with Claude Code 2.1.327: the panel, search, model and effort buttons, active modes, context, paste image, Copy code / Copy table and the chat styling all work there. One command to install, one to remove everything. Status of the less used parts is at the end, in [Status](#status).

## Install

At the prompt of a Claude Code terminal session:

```
/plugin install cockpit --marketplace xlollx/claude-code-cockpit
```

From a shell:

```
claude plugin install cockpit --marketplace xlollx/claude-code-cockpit
```

The panel opens by itself in new sessions (turn that off with `openOnStart`). Nothing else is required: no particular font, prompt theme or shell setup.

**Windows Terminal**: the first time, the mod offers the recommended terminal look (a toast and an orange `Terminal look` button in Quick actions, or `/cockpit-setup`). One press backs up Windows Terminal's `settings.json` and sets, on the profile Claude Code runs in, the "Ember Dark" colour scheme (`#1E1E1E` background), real bold text (`intenseTextStyle: "all"`, without which headings and inline code do not look bold) and a little padding. The mod never changes the terminal without that press; to undo, copy the backup over `settings.json`. In other terminals pick a dark background close to `#1E1E1E` (the colours are in `extras/`).

## Update

At the Claude Code prompt:

```
/cockpit-update
```

It works out how the mod is installed. From a clone it runs `git pull --ff-only`, and the new version loads by itself a moment later. From the marketplace it updates the plugin; then restart Claude Code. By hand:

- **Installed from the marketplace**: `/plugin update cockpit@claude-code-cockpit` (or `claude plugin update cockpit@claude-code-cockpit` from a shell), then restart Claude Code.
- **Loaded from a clone** (`CLAUDE_CODE_PLUGIN_DIRS` or `--plugin-dir`): `git -C <folder> pull --ff-only`; open sessions pick the new version up at the end of their next turn, no restart needed. Claude Code watches such a folder, so every change to it prints a `plugin.json changed — reloaded` line in every open session.
- **Installed from a clone** (`claude plugin marketplace add <folder of the clone>`, then `claude plugin install cockpit@claude-code-cockpit`): the plugin is read from the clone itself, without the watching and its reload lines; after `git -C <folder> pull --ff-only`, `/reload-plugins` in each open session loads the new version.

**`cockpit-update`** does whichever applies, from PowerShell: it finds the clone through `CLAUDE_CODE_PLUGIN_DIRS` or a folder marketplace in Claude Code's `settings.json`, otherwise it updates the marketplace install. Load it from your profile:

```powershell
# in $PROFILE (notepad $PROFILE)
. "<folder of the clone>\extras\cockpit-update.ps1"
```

Without a clone, copy the function from [`extras/cockpit-update.ps1`](extras/cockpit-update.ps1) into `$PROFILE`.

## Uninstall

One command puts everything back as it was before the mod:

```
/cockpit-uninstall yes
```

It restores Windows Terminal's `settings.json` from the first backup the mod took (only if you pressed `Terminal look`), removes the mod's options from `~/.claude/settings.json` (keeping a backup next to it), deletes the panel state the mod stored and the pasted images, and runs `claude plugin uninstall cockpit@claude-code-cockpit`. Your reminders file is not touched. Then restart Claude Code and Windows Terminal.

`/cockpit-uninstall` without `yes` only lists what it would do. If you load the mod from a clone (`CLAUDE_CODE_PLUGIN_DIRS` or `--plugin-dir`), remove that folder from the variable as the last step.

By hand: `/plugin uninstall cockpit`, then copy `settings.json.cockpit-<date>.bak` over Windows Terminal's `settings.json` if you used `Terminal look`.

## Commands

| Command | What it does |
|---|---|
| `/cockpit` (alias `/sidebar`) | opens the side panel again after you closed it with `×` |
| `/aside <question>` | asks a side question from the prompt box, which wraps a long one; the answer shows in the panel's Aside section, never in the chat |
| `/cockpit-setup` | applies the recommended Windows Terminal look (see Install), with a backup |
| `/cockpit-update` | updates the mod to its latest version (see Update) |
| `/cockpit-update-force` | updates the mod and then runs `/reload-plugins` in this session, so the new version is loaded at once |
| `/cockpit-uninstall` | lists what uninstalling puts back; `/cockpit-uninstall yes` does it (see Uninstall) |
| `/newstyle off` | turns the whole look off: panel and chat styling. `/newstyle on` turns it back on. The choice is remembered across sessions |

## The side panel

<img src="docs/panel-where-model.png" alt="The panel: where you are (folder, Azure, kubectl, git) and the model and effort buttons" width="320" align="right">

The panel sits on the right of the chat when the terminal is wide enough (about 110 columns or more). In a narrow terminal it becomes a two-line bar above the prompt.

- **Click a section title** to fold or unfold it. Folded sections are remembered across sessions.
- **`↻`**, at the top, refreshes every section at once (folder, Azure, kubectl, git, context, reminders, sessions, pull request, pipelines) instead of waiting for its timer; it shows `◌` while the answers come in. The compact bar has it too.
- The panel opens at once with what is already known and fills in as the answers arrive: a slow GitHub or Azure DevOps lookup never delays it.
- Sections with nothing to show (no PR, no pipelines, no reminders) stay hidden.
- **`⚙ layout`**, at the top, opens the layout editor: `●`/`○` shows or hides a section, `↑`/`↓` moves it, `↺ reset` goes back to the default order, `density` (compact, normal, airy) sets the room around the text: side padding and blank lines between sections, since a terminal has a single font size; `✓ done` closes the editor. Order, hidden sections and density are remembered across sessions. The editor also switches the **theme** (`auto`, `dark`, `light`, `nord`, `high-contrast`, `colorblind`; `auto` follows `/theme`): the panel and the chat change at once, and the choice is saved as the `palette` option.

  ![The layout editor: show, hide and move the panel sections](docs/layout.png)

- Hide sections for good with the `hiddenSections` option (they do not show up in the layout editor).
- At the bottom edge: `● Claude Code <version>`, how long the session has been running (dropped first when the panel is narrow) and **`? help`**, always pinned there while the sections scroll.
- **`? help`** opens the cockpit guide in a pane of its own: a short entry for every section, button, command and option, with a link back to this page. `Esc` or `← back` returns to the panel.
- **`⇥ compact`**, at the top next to the panel's `✕`, closes the side panel and shows a 2-line summary above the prompt instead (folder, subscription, kubectl context, branch, model and effort, context, running pipelines, writes, reminders, other sessions), so the chat gets the whole width; `⇤ expand` on that bar, or `/cockpit`, brings the side panel back. The choice is remembered across sessions.

![Compact mode: the side panel gives way to a 2-line summary above the prompt](docs/compact.png)


The sections, from top to bottom:

### Where you are

- **dir**: the current folder (`~` for your home).
- **az**: the Azure subscription and tenant you are logged into (read from the Azure CLI profile files, no `az` call).
- **k8s**: the kubectl context and namespace (read from the kubeconfig file).
- **git**: the branch, `●N` uncommitted changes, `↑N` commits to push and `↓N` to pull.

Production is easy to spot: a subscription, context or branch whose name matches `prodPattern` (default `prod`, never `noprod`/`nonprod`) turns **red**; `main` and `master` turn **yellow**. The section is checked again every 30 seconds, so an `az account set` or `kubectl config use-context` done in another terminal shows up by itself. Change the pattern in `⚙ layout` (the `prod` field, e.g. `prod|prd|live`): it applies at once and is saved as the `prodPattern` option.

### Model

- At the top, the model in use: its name (`Opus 5.5`) and the exact id (`claude-opus-5-5`). Click it to open Claude Code's full model picker.
- One button per model family (`Fable`, `Mythos`, `Opus`, `Sonnet`, `Haiku`...). One click switches model. A new family appears by itself as soon as it is used, or when an agent in `~/.claude/agents` names it in `model:`.
- `low medium high xhigh max`: one click sets the effort.

### Aside

![Aside: a side question answered in a box in the panel, the chat untouched](docs/aside.png)

A side question, like Claude Code's `/btw`, in a small window of its own. Type it and press Enter: Claude answers with the conversation in mind, briefly, in a box under the field, and nothing is added to the chat. The keyboard goes back to the prompt at once, so what you type next lands in the chat. Under the answer, `⧉ Copy` and `✕ Close`; earlier side questions stay underneath on one line each, a click shows them again (the last 5). The field is one line that scrolls: `✕ clear` empties it, and a long question is easier to type as `/aside <question>` in the prompt box, which wraps. Each question is one request to the model, read from the prompt cache, and counts toward your usage like any other.

### Search

Type text in the field and press **Enter**: the panel lists every occurrence in the session's messages (your prompts and Claude's replies), newest first, with the match highlighted.

- **Click a hit** to scroll the chat to that message.
- While a search is on, its occurrences are **highlighted in the chat** too (prompts, replies, headings, tables; not inside code blocks).
- `clear` removes the search and the highlight.
- **Esc** gives the keyboard back to the prompt.

![Searching "helm": hits in the panel, newest first, and the match highlighted in the chat](docs/search.png)

### Sessions

The other Claude Code sessions running on this computer, each with the title of its terminal tab (on Windows; elsewhere the session name) and whether it is busy or idle (read from Claude Code's own session files, only those whose process is alive). Click one to select it: a text field appears, type a message and press Enter to send it to that session, as the `SendMessage` tool does. Click it again to deselect. `+ new session here` opens a new Claude Code session in a new Windows Terminal tab, in the same folder (outside Windows Terminal the command is copied, to paste into a new terminal).

### Active modes

Shows which style modes are on, so you never wonder why Claude is answering in a certain way:

- `newstyle` (this mod's look);
- the mode skills `i-have-adhd`, `caveman` (with `ultracave`/`megacave`) and `ponytail` (with its level), turned on with `/skill` or in words ("adhd mode on", "caveman mode off");
- `ultracode`, when the last prompt contains it.

A mode turned on by a hook of yours (a SessionStart or UserPromptSubmit hook that injects the skill's rules) is listed too: the panel reads the hook output the session's transcript keeps, at the start and after each turn.

`✕` next to a skill puts the phrase that turns it off into the prompt. A skill named `panic`, run without arguments, clears the list.

`+ add` lists the mode skills that are off (`i-have-adhd`, `caveman`, `ponytail`): a click turns one on as `/<name>` would (the prompt is filled instead when the skill is not installed). `other…` takes any skill name: an installed skill runs and joins the list; a missing one is installed only after you press `Install`, by Claude, who shows you the source and commit first. See [docs/guides/skills.md](docs/guides/skills.md).

### Context

- Three aligned bars: the context window in use (`ctx`), and your 5-hour and 7-day usage limits, which turn yellow at 60% and red at 80%.
- Under the 5-hour and 7-day bars: when the window resets and where the current pace takes it (`resets in 2h 36m · pace 44%`), or, when the pace runs out the limit before the reset, how long is left (`runs out in ~1h 05m`, yellow, red past 80%).
- The tokens in use (`112k / 1M tokens`).
- The prompt cache: `● cache warm · ~4 min left` while the next message re-reads the conversation cheaply (yellow in the last minute), `○ cache expired 12 min ago` once it has to be written again, which is slower and counts more toward your limits. The lifetime (5 minutes or 1 hour) is the one Claude Code's own requests report.
- At 80% a toast suggests `/compact` before a long task.

### Pipelines (Azure DevOps)

Runs **you** requested in the last 24 hours, however they were started: portal, `az pipelines run`, REST, a pull request.

- By default only the runs that need attention: **◐ running or queued**, **‖ waiting for approval**, **✗ failed**. `pipelinesShow: all` shows every run, finished ones included (✓ succeeded, ! partially succeeded, ⊘ cancelled).
- At most 4 runs (`pipelinesMax`), each with name, run number, branch and age.
- `✕` next to a finished run takes it off the panel, `✕ clear finished` takes them all; running runs stay until they end. Cleared runs stay gone in the next sessions (this only hides them in the panel, nothing changes in Azure DevOps).
- Refreshed every minute.
- Watched projects: the current repo's (when its remote is on Azure DevOps), any project named in a command you run, and those listed in `adoProjects`.
- **Display only**: the mod sends GET requests and never starts, cancels or approves anything.
- Needs `az login`; the mod asks the Azure CLI for a token of the organization's tenant.

### Pull request

The open pull request of the current branch, on GitHub or Azure DevOps: number, title, draft, reviews (✓ approved, ✗ changes requested or rejected, ‖ waiting) and the CI result.

- **Display only**: GET requests, never a change to the pull request.
- Uses the credential git already holds (Git Credential Manager) and never prompts for a login.
- Refreshed every 2 minutes, when the branch changes and after a `git push`.

### Tasks

Claude's task list for the session (`TaskCreate`/`TaskUpdate`, or `TodoWrite`): in progress ▶ first, then pending ○, then done ✓, with the done/total count in the title.


### MCP servers

The MCP servers whose tools this session has right now, connected (`●`, with how many tools; `✎ N` counts the ones that can change something, when the server marks its read-only tools), and in one dimmed line the ones that wait for a sign-in (`○ 3 need login: …`, sign in with `/mcp`). A plugin's server is shown by its own name, the plugin beside it. Checked again every minute and with `↻`.

### Running

Shown while something runs beside the conversation: the subagents Claude started (`◆`, with how long they have run and their tokens) and the commands it sent to the background (`▸`, `◉` for a monitor), with their duration. A background command shows up as soon as it starts and goes at the end of the turn that follows its end; a subagent goes when it finishes. Only the commands of the main conversation are listed: a subagent's own commands end inside it. The mod uses none of Claude Code's classic hooks, so a company plugin that takes them first (and the "hook was skipped" notice that comes with it) does not affect it.

### Quick actions

| Button | What it does |
|---|---|
| `Compact` | runs `/compact` |
| `Context` | runs `/context` (detailed context usage) |
| `Copy path` | copies the current folder's path to the clipboard |
| `Terminal look` | shown only in Windows Terminal while the recommended look is not applied: applies it (see Install) |
| `Paste image` | saves the image in the clipboard as a PNG (in `%TEMP%\claude-cockpit\` on Windows) and writes its path into the prompt. Also works with an image **file** copied in Explorer. Useful when you want the image as a file on disk, or the clipboard holds a file rather than pixels |
| `Handover` | for a session grown too long: asks where to continue, then Claude writes a hand-off note (goal, done, current state, next steps, decisions, gotchas) to `~/.claude/handovers/<date>-<folder>.md`, never inside your repository. **This session, cleared** then runs `/clear` and sends "read the note and continue" to the fresh conversation; **New session** opens a new Windows Terminal tab in the same folder with Claude already reading the note (outside Windows Terminal the command is copied, to paste into a new terminal). Both ask Claude for a short summary and wait for your go before doing anything; the resumed session is named after the title on the note's first line (`/rename` after the `/clear`, `claude --name` in the new tab). With [OpenCode](https://opencode.ai), Antigravity (`agy`), [Codex](https://github.com/openai/codex) (`codex`) or [Gemini CLI](https://github.com/google-gemini/gemini-cli) (`gemini`) in `PATH`, **→ OpenCode** / **→ Antigravity** / **→ Codex** / **→ Gemini CLI** continue in a new tab of that agent instead: the note is written without Claude-only references, and the agent starts by reading it |
| `files → attachments/` `off` `copy` `move` | files whose path you put in a prompt (a screenshot from Downloads, a PDF dragged into the terminal) are left alone, **copied** or **moved** into the project's `attachments` folder, and the prompt points to the new path, so what the conversation used stays with the project. Only files from where attachments arrive, Downloads and the temp folder (where Paste image keeps its clips): a path to any other file (a config file, a file of another repository) is left as it is, never copied nor moved. A name already taken gets `-1`, `-2`. The folder is a name or a relative path inside the working folder (`allegati`, `Workstation/allegati`): the `attachmentsFolder` option is the default everywhere, and the `files` field in `⚙ layout` sets a different one for the working folder of the session only (say `Workstation/allegati` for sessions opened on the Desktop, `allegati` in a repository). Remembered across sessions |

![Handover: write a hand-off note, then continue in this session cleared or in a new one](docs/handover.png)

### Delegation

Shown only when [OpenCode](https://opencode.ai) (`opencode`), Antigravity (`agy`), [Codex](https://github.com/openai/codex) (`codex`), [Gemini CLI](https://github.com/google-gemini/gemini-cli) (`gemini`) or [Grok Build](https://docs.grok.com/build/overview) (`grok`) is in `PATH`. The mod gives Claude a tool, `mcp__cockpit__delegate`, to hand a self-contained **read-only** task (search and read many files or logs, summarize, a second opinion) to one of them and save its own context.

- A toggle per agent: **on** lets Claude delegate easy, bulky read-only tasks on its own; **off** only when you ask ("delegate this to OpenCode"), which works whatever the toggle says. Toggles are kept across sessions, and Claude is told when you change one.
- The agent runs headless and read-only (OpenCode's `plan` agent, `agy --mode plan`, `codex exec -s read-only`, `gemini --approval-mode plan`, `grok --permission-mode dontAsk` with only its read, search and list tools), detached from Claude Code, so it survives a reload of the mod. Its answer lands in `~/.claude/delegations/<date>-<agent>.md`; Claude is woken up with a short message when it is ready (`wait: true` makes the tool wait instead, up to 10 minutes).
- Asked by you, Claude can also delegate harder work, pick a model ("delegate this to OpenCode with deepseek v4.1": the name is matched against `opencode models` / `agy models`, and an ambiguous one comes back as a list to choose from; Codex, Gemini CLI and Grok Build take an exact model id) and use **write mode**: the agent edits a separate git worktree of the repository at `HEAD` (or a new, empty folder outside git), never your working tree, and the result file lists what changed and how Claude reviews and applies it.
- **OpenCode Go**: with OpenCode signed in to an OpenCode Go subscription, Claude is told to pick its `opencode-go/…` models, so delegated work uses the flat subscription; a model name found both in Zen and in Go picks Go. If the account refuses a model (region settings), the result file says why. See the [delegation guide](docs/guides/delegation.md#opencode-go-subscription).
- **Local models**: models served on this PC or the private network (Ollama on `localhost:11434`, LM Studio on `localhost:1234`, vLLM, llama.cpp, any OpenAI-compatible server listed in the `localModels` option) show up under Delegation as `◈ Ollama · localhost:11434 · 3 models`. Claude can delegate to them through OpenCode ("delegate this to OpenCode with the local qwen3-coder"): the mod hands OpenCode the servers as providers for that run only (`OPENCODE_CONFIG_CONTENT`), your OpenCode config is not touched, and the data stays on your machine or network.
- The list shows each task (`✎` marks write mode): `◌` running, `✓` done, `✗` failed, with its duration; click to copy the result path, `✕` to stop it (or remove it from the list).
- The agents send what they read to their own model providers: Claude is told never to pass them secrets or personal data, and to verify their answers before relying on them.

### Write commands

The commands of this session that have effects **outside your machine**, with time and ✓/✗ result, so you can see at a glance what you changed:

| Tool | Recognised |
|---|---|
| OpenTofu / Terraform | `apply`, `destroy`, `import`, `taint`, `untaint`, `force-unlock`, `state rm/mv/push` |
| Azure CLI | `az ... create/delete/update/set/assign/start/stop/restart/deallocate/purge/import/invoke/add/remove/upgrade/failover/swap` |
| Az / Graph PowerShell | `Set-`, `New-`, `Remove-`, `Update-`, `Start-`, `Stop-`, `Restart-` `Az*` / `Mg*` cmdlets |
| kubectl / helm / flux | `kubectl apply/delete/patch/scale/rollout restart/edit/create/replace/annotate/label/drain/cordon/uncordon`, `helm install/upgrade/uninstall/rollback`, `flux reconcile/suspend/resume` |
| git / GitHub | `git push`, `gh pr create/merge/close`, `gh release create`, `gh repo create/delete/edit` |
| REST | `curl`, `Invoke-RestMethod`, `Invoke-WebRequest`, `az rest` with POST, PUT, PATCH or DELETE |
| MCP tools | tools that write, such as `kubectl_apply` or `repo_create_branch` |

A command counts only where it starts a command (`grep "git push"` or a commit message that mentions `tofu apply` does not). The title turns red as soon as there is one.

### Reminders

Open reminders due within 7 days, read from a JSON file (see [Optional integrations](#optional-integrations)); overdue ones in red. A long title is cut to one line: click it to read it whole, click again to fold it. Each has two buttons that update the file:

- `✓ done` marks it done;
- `+1 day` moves it one day later.

`+ add` opens a box to write a new one: `DD/MM HH:MM title`, `YYYY-MM-DD HH:MM title`, `HH:MM title` (today, or tomorrow if that time has passed) or `+30m` / `+2h` / `+1d title`. It is added to the same file.

### Edited files

The files Claude edited in the session, with how many times (`×3`).

## The chat

![Table with Copy table and Copy as code, code block with Copy code, quoted note with Copy text](docs/chat-and-panel.png)

| Element | Look |
|---|---|
| Your prompts | box with a blue bar on the left and a slightly lighter background |
| `/command` output | orange bar (red on error) |
| Short heading lines | bold orange (before a list or a table), and so is a bold lead-in that opens a line or list item (`**Next steps:** ...`) |
| Numbered and bulleted lists | orange numbers and bullets, sub-items indented with softer orange markers, a blank line between items that have sub-items |
| `inline code` and **bold** inside a sentence | saturated cyan and bold instead of Claude Code's periwinkle, so it stands out from plain text, headings and links (`inlineCodeColor` to change it) |
| Links | bare URLs too are blue, underlined, italic and clickable (in terminals that support links) |
| Prose | uses the whole chat width, or wraps at `proseWidth` columns |
| Tool results | `Wrote 17 lines to ...`, file previews and command output on a slightly lighter background with a grey bar on the left, as OpenCode draws them (the expanded ctrl+o view is left as Claude Code draws it) |
| Code blocks | box with a green bar, the language name, syntax highlighting, and a **`⧉ Copy code`** button under it |
| Tables | outer border, coloured header, striped rows; columns shrink and wrap when the table is wider than the chat; **`⧉ Copy table`** and **`⧉ Copy as code`** buttons under it |
| Under the prompt | `▣ Opus 5.5 · high` before Claude Code's own hint line, as OpenCode shows model and agent under its input |
| End of turn | `▣ Opus 5.5 · high · 40s` and a thin line between one turn and the next |

### Copy code

Click `⧉ Copy code` under any code block to copy its content, without the box, the language name or the indentation of the reply. It works for blocks inside a list too. A toast confirms how many lines were copied.

### Copy text

Quoted blocks (`> ...`) are drawn with a grey bar as tall as the block, their lists and wrapped lines indented. Under every quoted block, for example text Claude prepares for you to paste into a ticket or a mail, click `⧉ Copy text`: it is copied **with its formatting** (bold, italics, inline code, links, bulleted and numbered lists), so Teams, Outlook, Word and web forms paste it formatted, not as markdown. Editors that take plain text get it without markdown markers, links written as `text (url)`.

### Copy selection

Select any text in the chat with the mouse, then press `⧉ Copy selection` in Quick actions: it is copied **with the formatting of the original message** (bold, italics, inline code, links, lists, headings), even when the selection starts or ends in the middle of a line, so Teams, Outlook and web forms paste it formatted. A selection that spans several messages, or text outside a message, is copied as drawn, bullets turned back into a list. Needs Claude Code's fullscreen view (where the mouse selects text in the app).

### Copy table

Click `⧉ Copy table` under any table: it is copied **as a real table**, so pasting into Teams, Outlook, Word or Excel gives rows and columns, not pipes and dashes.

`⧉ Copy as code`, next to it, copies the same table as text with aligned columns and a dashed line under the header, inside a code block: useful where an app restyles pasted tables (Teams draws them large), as it stays compact and aligned.

- Windows: HTML plus tab-separated text, through PowerShell.
- macOS: HTML plus text, through `osascript` (not tested yet).
- Linux: HTML through `wl-copy` (Wayland) or `xclip` (X11) (not tested yet).

## Options

Set them in `/config` (the plugin's rows) or in `settings.json` under `pluginConfigs.cockpit.options`:

| Option | Default | What it does |
|---|---|---|
| `palette` | `auto` | `auto` follows Claude Code's `/theme` once confirmed (light themes → `light`, dark colour-blind → `colorblind`, else `dark`); `dark`, `light` for terminals with a light background, or a theme: `nord` (cool, muted), `high-contrast` (full colours on black), `colorblind` (Okabe-Ito colours, no red/green pairs; production stays vermilion) |
| `proseWidth` | `0` | wrap reply text at this column (40 or more, e.g. `100` for shorter lines); `0` uses the whole chat width |
| `panelWidth` | `0` | columns of the side panel, 24 or more (e.g. `32` for a small, compact panel on a wide screen); `0` lets Claude Code decide. Dragging the panel edge by hand also works and wins |
| `hiddenSections` | empty | panel sections to hide, comma separated: `search`, `sessions`, `pipelines`, `where`, `model`, `modes`, `context`, `pr`, `tasks`, `actions`, `delegation`, `writes`, `reminders`, `files` |
| `prodPattern` | `prod` | regular expression that marks a subscription, kubectl context or branch as production (`noprod`/`nonprod` never match) |
| `openOnStart` | `true` | open the panel when a session starts |
| `inlineCodeColor` | empty | colour of `inline code` in replies, as `#rrggbb` (default: cyan `#56b6c2` on dark, `#0e7490` on light) |
| `adoProjects` | empty | extra Azure DevOps projects to watch for pipeline runs, comma separated as `org/project` |
| `pipelinesShow` | `active-failed` | `all` shows every run of the last 24 hours, not only running, waiting and failed ones |
| `pipelinesMax` | `4` | how many pipeline runs the panel shows at most |

![The panel in the dark, nord, high-contrast and colorblind palettes](docs/themes.png)

Example:

```json
"pluginConfigs": {
  "cockpit": {
    "options": { "proseWidth": 100, "hiddenSections": "files,tasks", "adoProjects": "contoso/Platform" }
  }
}
```

## Optional integrations

None of these is required; each section stays hidden or empty when its source is missing.

- **Reminders**: put a JSON list in `~/.claude/reminders.json` (or the file named by the `COCKPIT_REMINDERS_FILE` environment variable). `due` is local time:

  ```json
  [{ "id": "renew-cert", "due": "2026-12-01T09:00", "title": "Renew the TLS certificate", "done": false }]
  ```

- **Azure** is read from `AZURE_CONFIG_DIR` (default `~/.azure`) and **Kubernetes** from `KUBECONFIG` (default `~/.kube/config`): files only, no CLI call.
- **Pipelines** need the Azure CLI (`az login`).
- **Pull requests** need git credentials for GitHub or Azure DevOps already stored by Git Credential Manager.
- **Active modes** follows the skills `i-have-adhd`, `caveman` and `ponytail` when they are installed; other skills are not tracked.

## What the mod does on your machine

So you know what you are trusting. Everything below happens only on your machine and in your Claude Code session; the mod has no server of its own and sends no telemetry.

### Programs it starts

- **Always, to fill the panel**: `git` (branch, status, remote) and `which` / `where` to find the agents in `PATH`. On Windows each program is looked up by absolute path in `PATH`, never in the current folder, so a repository cannot ship its own `git.exe` or `az.cmd` to be run.
- **Only with the matching integration**: `az account get-access-token` (Azure DevOps projects watched), `git credential fill` (Pull request: reads the token git already stores).
- **Only when you press a button**: PowerShell on Windows / `osascript` on macOS / `wl-copy`, `wl-paste` or `xclip` on Linux (copy and paste buttons); `wt` (Windows Terminal) and `claude`, `opencode`, `agy`, `codex` or `gemini` (`Handover` → `New session` or `→ <agent>`, `+ new session here` in Sessions); `git pull --ff-only` in the mod's own folder or `claude plugin update` (`/cockpit-update`).
- **Only when Claude calls the delegate tool**: `opencode`, `agy`, `codex`, `gemini` or `grok` headless, read-only unless you asked for write mode, through a hidden PowerShell on Windows and `sh` elsewhere; `git worktree add` for write mode; `taskkill` / `kill` when you stop a delegated task with `✕`.
- **Only with `files →` on copy or move**: `Copy-Item` / `Move-Item` on Windows, `cp -n` / `mv -n` elsewhere, for the files whose paths you put in a prompt.

### Network

Only GET requests, only to `api.github.com` and `dev.azure.com`, and `GET <server>/v1/models` to the local model servers in the `localModels` option (by default `localhost:11434` and `localhost:1234`), to list their models. The host is fixed in the code; a git remote or a command can choose the organization or repository, never the host. Tokens stay in memory and are never shown, logged or written to disk.

### Files it writes

- Windows Terminal's `settings.json` and a backup of it, only when you press `Terminal look` or run `/cockpit-setup`.
- The reminders file, only when you press `✓ done` or `+1 day`.
- A pasted image: `%TEMP%\claude-cockpit\` on Windows, a private `mktemp -d` folder on macOS and Linux.
- Handover notes in `~/.claude/handovers/`, never inside your repository.
- Delegated tasks and their answers in `~/.claude/delegations/`, and for write mode a git worktree in `~/.claude/delegations/wt/` (or a `.delegated` marker in the new, empty output folder you named).
- Files you named by their path in a prompt, copied or moved into the project's `attachments/` folder, only when `files →` is on copy or move.
- On Windows, a handover log in `%TEMP%\claude-cockpit\handover.log`.

### What it does in your Claude Code session

- **Slash commands it runs**: `/model` and `/effort` (model and effort buttons), `/compact` and `/context` (Quick actions), `/clear` and `/rename` (Handover → This session, cleared). If Claude Code does not let it run one, the command is written into the prompt for you to send.
- **Prompts it submits**: the handover request and, after `/clear`, "read the note at … and continue"; the message that a delegated task is done, with the path of its answer; the request to install a skill you asked for from Active modes. Each one says what it is for; none carries text from outside your session.
- **Text it adds to the conversation**: a short note telling Claude which agents it may delegate to on its own, and which local model servers it found.
- **Model calls**: Aside asks Claude your side question with the conversation as context, the same as a message you send; the answer stays in the panel.
- **Messages to other sessions**: only when you press send in Sessions, to the session you picked.
- **Settings it changes**: `cockpit.palette`, `cockpit.prodPattern` and `cockpit.attachmentsFolder`, only from the layout editor.
- **Environment**: `OPENCODE_CONFIG_CONTENT` is set only for the OpenCode process it starts, to point it at the local model servers it found.
- **A tool for Claude**: `mcp__cockpit__delegate`, described above.

The Write commands list is a reminder of what you ran, not a security control: a command wrapped in a script or `bash -c` is not seen.

## Extras


`extras/windows-terminal-ember-dark.json`: the "Ember Dark" colour scheme for Windows Terminal, with an Obsidian-like `#1E1E1E` background. Paste it into `schemes` in Windows Terminal's `settings.json` and pick it in the profile. In Claude Code, `/theme` -> "Dark mode (ANSI colors only)" uses the terminal palette.

## Known limits

These come from what Claude Code lets a mod change:

- The prompt box and the height of the docked panel cannot be restyled, and the panel always docks on the right: Claude Code offers no left side.
- `!` shell rows and the `❯ /command` row are drawn by Claude Code and keep their default look.
- MCP server status is not available to mods.
- The `※ recap` line Claude Code shows when you come back to a session is a system row that mods cannot restyle.
- A dropdown keeps the keyboard until Esc, so model and effort are buttons.
- Claude Code's markdown ignores blank lines inside lists, so the mod draws lists itself.
- Modes turned on before the mod loaded are not shown until you run the skill again.
- Images are not drawn inside the chat in Windows Terminal (only kitty, Ghostty and iTerm2 support them).

## Documentation

- [Guides](docs/README.md): OpenCode and Antigravity (install, free models), delegation, reminders, skills, Windows Terminal.
- [Architecture decision records](docs/adr/README.md): why the mod is built the way it is.
- [CONTRIBUTING.md](CONTRIBUTING.md): how to work on the mod.

## Development

Clone the repository and load the folder in every session with `CLAUDE_CODE_PLUGIN_DIRS` in the `env` block of your user `settings.json`, or start Claude Code with `claude --plugin-dir <folder>`. Changes reload at the end of each turn. After a change run `claude plugin validate <folder>`. `tsconfig.json` extends the types Claude Code writes into `.claude-plugin/types/` the first time it loads the mod.

## Status

Young project, moving fast. Verified daily on Windows Terminal with Claude Code 2.1.327. **Not fully tested yet**: the Pipelines, Write commands, Pull request and Tasks sections, the reminder buttons, the `light` palette, `hiddenSections`/`openOnStart`, and macOS and Linux. Reports for those are the most useful kind of [issue](https://github.com/xlollx/claude-code-cockpit/issues).

## Roadmap

Planned ideas and improvements: [ROADMAP.md](ROADMAP.md).

## Support

If the cockpit makes your terminal nicer, **a ⭐ on the repository** helps other people find it. The mod is free and stays free; if you want to say thanks:

<a href="https://ko-fi.com/xlollx"><img src="docs/assets/badges/kofi.svg" height="28" alt="Support me on Ko-fi"></a>

<sub><a href="https://ko-fi.com/xlollx">Ko-fi</a> (card or PayPal) or <a href="https://github.com/sponsors/xlollx">GitHub Sponsors</a>.</sub>

## License

AGPL-3.0, see [LICENSE](LICENSE).
