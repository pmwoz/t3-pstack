# pstack under T3 Code

The pstack skills are Cursor's, kept as upstream wrote them. These files map every Cursor mechanic they name to T3 Code, for the Claude and the Codex provider. Everything else in the skills holds as written.

- **This file** is for every thread that runs a pstack skill.
- **[t3-adapter-root.md](t3-adapter-root.md)** is for every top-level thread. Read it in full now, before you write or delete anything. A delegated child skips it, unless its brief tells it to start agents or to open or merge a PR. Its sections are Subagents, Model per role, Worktrees and parallel writers, Pull requests, Waiting and loops, Questions and the user, and Cursor products with no counterpart.
- **[t3-adapter-benny.md](t3-adapter-benny.md)** is for `automations/benny` and for adding an MCP server.

T3 Code's own injected instructions and tool descriptions win over these files, except where a file names a T3 rule and replaces it for pstack. Report any other conflict to the user.

## Paths

`<pstack-root>` is the installed plugin directory: the directory that holds `skills/`, `agents/`, and `docs/`. It is two levels above the base directory of any pstack skill you are running. The session-start context names it. On Codex, that context arrives only after the user trusts the pstack hook.

A `poteto-agent` given no path looks for poteto-mode under `~/.claude/plugins/cache/t3-pstack/` (Claude) or `${CODEX_HOME:-$HOME/.codex}/plugins/cache/t3-pstack/` (Codex), not `~/.cursor/plugins/`. It compares the `version` in `.claude-plugin/plugin.json` or `.codex-plugin/plugin.json`. Do not search all of `plugins/`, because other pstack ports install there with higher versions.

The skills cite upstream paths such as `pstack/skills/<x>/...` or `git show origin/main:pstack/skills/<x>/...`. Read `<pstack-root>/skills/<x>/...` instead.

**The work dir** is `${PSTACK_STORE:-$HOME/.pstack/store}/<repo-name>/<run>/`. Its parent is autopilot-full's "root agent's store". Write the decision log, verification output, review prompts, and reports there, never inside a worktree, because evidence outlives worktrees. When a project verification skill writes evidence inside the checkout (`build/`, `work/`), copy this run's evidence into the work dir before the reply or the trail cites it. Never copy build outputs such as `DerivedData`, `target/`, or `node_modules/`, or evidence from other runs.

**Skills and rules you write:**
- A project skill (`.cursor/skills/<name>/`) goes to `.claude/skills/<name>/`, with `.agents/skills/<name>` symlinked to it. Claude reads only the first and Codex the second.
- A user skill (`~/.cursor/skills/<name>/`) goes to `~/.claude/skills/` and `~/.agents/skills/`.
- For `.cursor/rules`, read `CLAUDE.md` and `AGENTS.md`, plus any `.cursor/rules` the repo still has.
- For "MCPs from the Cursor environment" and `mcps/`, group your tools by MCP server name.

## Starting another skill

A skill that names another one ("the **how** skill", "run `/deslop`", "the **prove-it-works** principle skill", "the control skill") means: read `<pstack-root>/skills/<name>/SKILL.md` in full and follow it. Do not call the Skill tool for a pstack skill. Claude refuses it for every skill upstream marks typed-only. If a project or user skill folder holds a skill of that name, read that copy instead. `reflect` puts its edits to a pstack skill there.

- Principle skills live at `skills/principle-<name>/SKILL.md`.
- `deslop`, `control-ui`, and `control-cli` come from Cursor's team kit and ship in `skills/`.
- The control skill for native mobile ("whatever simulator-driving skill the repo has") is T3's device tools when the session has them. A repo skill for the simulator still gives the build, install, and launch-prep steps. Save evidence screenshots and recordings into the work dir.
- The control skill for a web UI (`control-ui`) is T3's browser (`preview_*`) when the current request asks for browser work, such as checking the change in a browser, screenshots, or a video of it. Color scheme emulation is `preview_set_appearance`, and viewport changes are `preview_resize`. Open the project's dev server with `preview_open` and `target: {kind: "environment-port", port, path}` instead of a `localhost` URL. Answer a page dialog with `preview_dialog` and the `dialogId` that `preview_status` reports, so the answer cannot reach a later dialog. Copy each screenshot (`preview_snapshot` with `save: true`) and recording into the work dir. On a `notVisibleReason`, tell the user to open this thread's browser panel, because opening the tab again does not show it. Without such a request, T3 forbids `preview_*` for your own edit, so `control-ui` builds its local harness as written.
- A `create-skill` step uses the `skill-creator` skill when the session has it. Otherwise follow `playbooks/authoring-a-skill.md`.

## When you are a delegated child

- **Workspace.** Work only in the worktree your brief names, or the one you started in. Commit your work and report the branch and head SHA. A read-only lane reads code, diffs, and the evidence a writing lane produced, only at the path and SHA in its brief. It does not build or run the app unless the brief asks for that.
- **A before run.** Reproduce the old behavior only in a separate detached worktree at the base revision: the one your brief names, or one you add with `git worktree add --detach` under `${TMPDIR:-/tmp}/pstack/<repo>/<run>/` and remove by its exact path. Never copy base files into the head checkout or switch its revision.
- **Questions.** Never ask the user. Return `BLOCKED` with the question. Do the same when you need a secret or an MCP server. The brief then gives you the path of the secret's file, never its value. Put text the user must read in your report, because a message or a visual you send lands in your own thread.
- **Pull requests.** Return the URL and head SHA of a PR you open or work on, and the URL of an issue you file. The root links them. Told to babysit, do one `check` pass, fix what you can, and return the PR state. Never arm a watch.
- **Shipping verdict.** Post it with `pull_request_review`, `verdict: "comment"`, and `expectedHeadSha` set to the full head SHA you ran. The `body` holds `PASS`, `PASS+NOTES`, or `FAIL` and that SHA, and each finding with a file and line goes in `comments`. Never send `approve` or `request-changes`, because T3 agents act as the user's forge account.
- **Simulator or emulator.** Use only the `hostId` and `deviceId` in your brief, and never create a simulator. Before you return, call `device_close`, with `shutdown: true` when the brief says the device was not booted. Report `DEVICE_IN_USE` to the root.

## Pull request tools

Use the `pull_request_*` tools, `ci_logs`, and `ci_rerun` when T3 lists them, wherever a playbook reads, lists, opens, edits, reviews, replies on, closes, or merges a PR, or reads or re-runs its checks. Without them, the playbooks' forge commands apply.

None of them takes a `url`. `pull_request_read`, `pull_request_update`, `pull_request_respond`, `pull_request_review`, `pull_request_merge`, `ci_logs`, and `ci_rerun` take `number`, plus `repository` for another repository. `pull_request_list` and `pull_request_create` take neither and work on the thread's repository. When a `pull_request_list` result carries `note`, follow it: a host that cannot search ignored `query`, or a repository has more PRs than the list reached. The link and watch tools take the PR's `url`, or `number` alone for a PR in the thread's repository. For a custom host pass `repository` and `number` with the `url`. `watch_pull_request`, `unwatch_pull_request`, and `read_pull_request_guide` with no PR named act on the PR of the thread's own branch, so name the PR whenever it lives on another branch, such as a child's. `link_pull_requests` takes `urls`.

A `pull_request_read` result shows green CI when `checks.failed` is empty, `checks.pending` is 0, and `checks.incomplete` is absent. `checks.passed` counts only successful checks, and skipped and neutral ones do not block. With `include: ["checks"]`, `checkRuns` lists only the runs that did not pass, skip, or end neutral. To find a passed or skipped run by name, read again with `passedAndSkippedRunsCursor` as `cursor`. A report that CI or a bot attached to the head commit as a GitHub PR artifact, such as a test or coverage report, is listed with `include: ["artifacts"]`. Read one body with `artifact` set to its `number` or exact `name`, and page with `artifacts.nextCursor` as `cursor`.

**Babysit threads and CI.** Read review threads with `pull_request_read` and `include: ["threads"]`, and page with `conversation.nextCursor` as `cursor` until it is null. Triage again a comment whose `editedAt` is later than your last reply in its thread. A bot's comment on the PR itself, such as a summary or status report, can come shortened with `fullTextCursor`. Read it in full with that value as `cursor` before you triage it. Review threads and reviews are never shortened. Reply with `pull_request_respond` and the thread's `id` as `reviewThreadId`. Set `resolved: true` on a bot's thread once the reply cites the fixing commit or a disproof. Leave escalated threads and human reviewers' threads open. Read a failing check with `ci_logs`, and spend a flake's one fresh build as `ci_rerun` with that `check`. On GitLab, read approvals with `include: ["comments"]`: an `APPROVED` comment counts only with `approvalConfirmed: true`, and when the history is cut off, `conversation.currentApprovers` lists who approves the current head.

## Long shell commands

- **On Claude**, start a gate, a test suite, or a build with `run_in_background` and wait for the result that holds its ID. In the next step, never in the same one, call `t3_background_wait` with `taskIds: [<that ID>]`. A guessed ID registers no wait. End the turn only when the result lists the ID in `matched`. Otherwise check the command: when it has finished, read its output and exit code now, and when it still runs, call again with the ID its start returned. The command's exit wakes you, and so does each delegated task that finishes.
  - Add `needsUserAction: true` when only the user can end the command, such as a CLI sign-in. Never mark a dev server or a watcher you leave running.
  - Never wait in a foreground loop while children run, because a child's completion can stay queued until your turn ends. A foreground call stops at 600000 ms whatever its `timeout`.
  - Add no waiter loop for a command you started with `run_in_background`. Use an `until [ -s x.exit ]` loop, itself run with `run_in_background`, only for an exit file that another process writes.
- **On Codex**, never end a turn that waits only on a background shell command, because nothing wakes you when it dies. Write the reply first, and report what is still pending as a next step.

## History and transcripts

- **Current chat.** `t3_thread_read` with your thread id (`view: "activity"` lists tool calls and files read) replaces `agent-transcripts/` paths and "the chat UUID". `currentThreadId` in a `t3_thread_list` result is your thread id. A child that reads this run's transcript, such as show-me-your-work's cross-model reviewer, gets that thread id, never a JSONL path. An item with `senderThreadId` came from that thread, not from the user.
- **Earlier chats** (recall, session pickup, show-me-your-work audits). Use `t3_thread_search` and `t3_thread_list` in this project only, and pick threads from the `snippet` before you read them. Pass `limit: 50` when you look for message content, because message matches fill at most a fifth of `limit`. Drop the match whose `threadId` equals `currentThreadId`. `t3_thread_search` skips archived threads. When it misses a thread the user names, or the user says they archived it, call `t3_thread_list` with `archived: true` and `titleContains` before you report the thread as missing. A thread whose list item or read result carries `movedTo` continues on another machine, and this copy stops at the move. Read the rest with `t3_thread_read`, passing `movedTo.environmentId` as `environmentId` and `movedTo.threadId` as `threadId`. Page a thread with `limit: 20` and `maxCharsPerItem: 2000`. On Codex, never print a raw `t3_thread_read` result. Keep it in a variable and print what you need, such as each item's `position`, `type`, and first 300 characters.
- **The issue tracker** (recall's shared record). For the project's own tracker, search with `list_issues` and read each hit with `read_issue`.
- **Shell fallback.** `~/.claude/projects/<encoded-cwd>/*.jsonl` (Claude) and `~/.codex/sessions/**/*.jsonl` (Codex).
- **Pinned and active chats** ("from the user or the sidebar") are the threads `t3_thread_list` returns with `pinned: true` or `settledAt: null`, called with `includeSubagents: false`. An item with `movedTo` is the copy a move to another machine left behind. The thread took its code and edits along, and `settledAt` on the copy is out of date, so the copy counts only when it is pinned. A child task of such a chat is in use too, and its `parentThreadId` names that chat. Add `allProjects: true` when the work spans repositories, such as a disk cleanup.

## Tools and shell

- **The todolist.** On Claude, T3 exposes no todo tool. Keep poteto-mode's todolist as `todo.md` in the work dir. Copy the playbook's steps in, mark each one done as you work, and read it again after a context compaction and before the final reply. On Codex it is `update_plan`.
- **Tool names on Codex.** `Read`, `Grep`, and `Glob` are shell commands (`cat`, `rg`, `find`), and edits use `apply_patch`. T3 tools are `tools.mcp__t3_code__<name>` inside exec. Call them without probing first. A check for a tool prints `ALL_TOOLS.map(t => t.name)`, never the tool objects.
- **Local shell.** Upstream's commands assume a Linux cloud VM. Under T3 they run on the user's machine, often macOS with zsh, so check `uname` and `$SHELL` before you write shell.
  - macOS has no `timeout`. Bound a command with `perl -e 'alarm shift; exec @ARGV' <seconds> <command>`, which exits 142 on expiry.
  - zsh does not split an unquoted `$var` into words. Use `${=var}` or an array.
  - zsh fails on a word that starts with `=` (`echo =====`) and on an unquoted glob that matches nothing (`grep --include=*.rs`), and the call can still exit 0. Quote both, or use `rg -g '*.rs'`. On Claude in `bypassPermissions` mode, the pstack hook makes both cases behave as in bash. In other modes it blocks only an unquoted `--option=*glob` and an unquoted run of `=`, so a bare glob such as `cat dir/*.exit` still fails.

## A broken mapping

If a mapping here is wrong or missing, say so in the reply and fix this file in its own PR to the t3-pstack repository. Do not edit an upstream skill to work around it.
