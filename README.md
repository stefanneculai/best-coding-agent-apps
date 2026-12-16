<div align="center">

<img src="assets/header.png" width="100%" alt="Awesome Coding Agent Apps — three parallel branches, one ready, one running, one waiting">

**22 tools for running coding agents in parallel.**

[Workspaces](#workspaces) · [Terminals](#terminals) · [Task orchestration](#task-orchestration) · [Agent apps and editors](#agent-apps-and-editors) · [Worktree tools](#worktree-tools)

</div>

## Where to start

One agent is fixing a bug. Another is writing tests. A third has been waiting twenty minutes for you to answer a question.

| I want to… | Try these first |
| --- | --- |
| Run Claude Code and Codex side by side | [Dockazor](https://www.dockazor.com/), [Orca](https://orca.dev/), [T3 Code](https://t3.codes/) |
| Check on agents from my phone | [Herdr](https://herdr.dev/), [Agent of Empires](https://github.com/agent-of-empires/agent-of-empires) |
| Automate new worktree setup | [workmux](https://github.com/raine/workmux), [Worktrunk](https://worktrunk.dev/) |
| Compare several solutions to the same task | [Cursor](https://cursor.com/changelog/3-0), [Paradev](https://docs.paradev.com/workspaces) |
| See which pull requests need my attention | [Emdash Classic](https://github.com/generalaction/emdash), [Orchestrator.inc](https://github.com/OrchestratorInc/agent-orchestrator) |

**New to worktrees?** [Try two parallel sessions with Git alone](#try-it-with-git-alone).

## Workspaces

Bring agents like Claude Code, Codex, and OpenCode into one app.

| Project | A reason to try it |
| --- | --- |
| <img src="assets/icons/dockazor.svg" width="22" height="22" align="absmiddle" alt=""> [**Dockazor**](https://www.dockazor.com/) | Start a task in a Git worktree on your Mac, run your installed coding agents, review the diff, and merge from the same window. |
| <img src="assets/icons/emdash.svg" width="22" height="22" align="absmiddle" alt=""> [**Emdash Classic**](https://github.com/generalaction/emdash) | Run agents locally or over SSH, then inspect CI checks and merge pull requests from the desktop app. |
| <img src="assets/icons/herdr.svg" width="22" height="22" align="absmiddle" alt=""> [**Herdr**](https://herdr.dev/) | See agents from several machines in one sidebar and answer a waiting terminal prompt from your phone. |
| <img src="assets/icons/orca.svg" width="22" height="22" align="absmiddle" alt=""> [**Orca**](https://orca.dev/) | Give each agent a worktree and switch between chat, a terminal, and code review. Send tasks from Slack, Linear, or GitHub. |
| <img src="assets/icons/paradev.svg" width="22" height="22" align="absmiddle" alt=""> [**Paradev**](https://docs.paradev.com/workspaces) | Try competing approaches in parallel using local worktrees or separate cloud clones. Formerly Superset. |
| <img src="assets/icons/t3-code.svg" width="22" height="22" align="absmiddle" alt=""> [**T3 Code**](https://t3.codes/) | Use your existing agent subscriptions in one desktop or web app. Mix providers in a single thread. |

## Terminals

Keep your shell workflow and see which session needs you next.

| Project | A reason to try it |
| --- | --- |
| <img src="assets/icons/agent-deck.svg" width="22" height="22" align="absmiddle" alt=""> [**Agent Deck**](https://github.com/asheshgoplani/agent-deck) | Preview live tmux sessions, spot agents waiting for input, and fork a conversation to explore another approach. |
| <img src="assets/icons/agent-of-empires.svg" width="22" height="22" align="absmiddle" alt=""> [**Agent of Empires**](https://github.com/agent-of-empires/agent-of-empires) | Keep sessions running in tmux, reach them through a web dashboard, and optionally run agents in Docker. |
| <img src="assets/icons/amux.svg" width="22" height="22" align="absmiddle" alt=""> [**amux**](https://github.com/andyrewlee/amux) | Import worktrees you already created and manage agent terminals inside each workspace. |
| <img src="assets/icons/ccmanager.svg" width="22" height="22" align="absmiddle" alt=""> [**CCManager**](https://github.com/kbwo/ccmanager) | See which sessions are busy, waiting, or idle. Create, merge, and remove worktrees from the same interface. |
| <img src="assets/icons/claude-squad.svg" width="22" height="22" align="absmiddle" alt=""> [**Claude Squad**](https://github.com/smtg-ai/claude-squad) | Pair each tmux session with a branch and worktree. Pause a session, inspect the changes, and resume it later. |
| <img src="assets/icons/cmux.svg" width="22" height="22" align="absmiddle" alt=""> [**cmux**](https://cmux.com/) | Put terminals and browser panes side by side. Notification rings point to the workspace that needs a reply. |

## Task orchestration

Delegate work across agents and track each task through review.

| Project | A reason to try it |
| --- | --- |
| <img src="assets/icons/conductor.svg" width="22" height="22" align="absmiddle" alt=""> [**Conductor**](https://www.conductor.build/) | Give each cloud agent its own virtual machine with the repository and dependencies ready to go. |
| <img src="assets/icons/orchestrator.svg" width="22" height="22" align="absmiddle" alt=""> [**Orchestrator.inc**](https://github.com/OrchestratorInc/agent-orchestrator) | Ask a lead agent to split a project into tasks. The board groups sessions by progress, CI results, and review feedback. |
| <img src="assets/icons/vibe-kanban.svg" width="22" height="22" align="absmiddle" alt=""> [**Vibe Kanban**](https://www.vibekanban.com/) | Start worktree sessions from a task board and review the diffs. The team has announced a move to community maintenance. |

## Agent apps and editors

Try the parallel workflow in an app you already use.

| Project | A reason to try it |
| --- | --- |
| <img src="assets/icons/claude-desktop.svg" width="22" height="22" align="absmiddle" alt=""> [**Claude Desktop**](https://code.claude.com/docs/en/desktop) | Open the Code tab to run Claude Code sessions in separate worktrees. Preview the app and comment on changes. |
| <img src="assets/icons/codex.svg" width="22" height="22" align="absmiddle" alt=""> [**Codex app**](https://openai.com/index/introducing-the-codex-app/) | Run multiple threads against the same repository in separate worktrees and inspect an agent’s changes locally. |
| <img src="assets/icons/cursor.svg" width="22" height="22" align="absmiddle" alt=""> [**Cursor**](https://cursor.com/changelog/3-0) | Use `/best-of-n` to send one task to several models in separate worktrees and compare the results. |
| <img src="assets/icons/jetbrains-air.svg" width="22" height="22" align="absmiddle" alt=""> [**JetBrains Air**](https://www.jetbrains.com/air/) | Track sessions across projects and leave line comments on a diff for the agent to address. |
| <img src="assets/icons/vs-code.svg" width="22" height="22" align="absmiddle" alt=""> [**VS Code**](https://code.visualstudio.com/docs/agents/run/agents-window) | Choose **New Worktree** in the Agents window to start from another branch while keeping your current checkout open. |

## Worktree tools

Prepare a clean checkout for each task and automate the setup you repeat.

| Project | A reason to try it |
| --- | --- |
| <img src="assets/icons/workmux.svg" width="22" height="22" align="absmiddle" alt=""> [**workmux**](https://github.com/raine/workmux) | Create a worktree and terminal window together. Choose local files to copy and commands to run at setup. |
| <img src="assets/icons/worktrunk.svg" width="22" height="22" align="absmiddle" alt=""> [**Worktrunk**](https://worktrunk.dev/) | Switch, list, and merge worktrees from the command line. Hooks can install dependencies and start a development server. |

## Try it with Git alone

To compare two approaches to the same bug, start both branches from the same commit. Run these commands from the root of your repository.

```sh
git worktree add -b fix/approach-a ../approach-a HEAD
git worktree add -b fix/approach-b ../approach-b HEAD
```

Open each directory in a separate terminal, give the agents the same failing test, and compare the patches. Did both pass the test? Which change would you be happier to maintain?

> [!TIP]
> A [Git worktree](https://git-scm.com/docs/git-worktree) gives each agent a separate set of working files. When running both apps at once, use different ports and test databases. Worktrees still share your machine’s resources.

## Suggest a tool

I build [Dockazor](https://www.dockazor.com/). I list projects alphabetically in each section and welcome alternatives, corrections, and maintenance updates.

To suggest an addition, open an issue or pull request with the official link, your affiliation, and one concrete example of how the tool helps you run, separate, monitor, or review multiple coding sessions.

[↑ Back to the guide](#where-to-start)
