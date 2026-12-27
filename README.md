<div align="center">

<img src="assets/header.png" width="100%" alt="Three parallel tasks, one ready, one running and one waiting">

<h1>Run coding agents in parallel</h1>

</div>

A curated list of tools for running several coding agents, such as Claude Code and Codex, on the same repository at the same time. Start from what you want to do.

| I want to… | Start here |
| --- | --- |
| Run Claude Code and Codex side by side | [Workspaces](#workspaces) · [Screenshots](#workspace-screenshots) |
| See which terminal session needs an answer | [Terminals](#terminals) |
| Assign tasks and track them through review | [Task orchestration](#task-orchestration) |
| Run parallel sessions in my editor or agent app | [Agent apps and editors](#agent-apps-and-editors) |
| Automate setup for each branch | [Worktree tools](#worktree-tools) |
| Try two approaches without installing another app | [Git walkthrough](#try-it-with-git-alone) |

**Disclosure:** I build Dockazor, one of the tools listed here. Every category is in alphabetical order, and the [selection criteria](#how-tools-are-selected) are below.

## Workspaces

Dedicated apps for running several agents side by side.

<table>
  <tr><th align="left" width="24%">Project</th><th align="left" width="900">When to use it</th></tr>
  <tr><td><img src="assets/icons/dockazor.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://www.dockazor.com/"><strong>Dockazor</strong></a></td><td>Review and merge changes from separate worktrees in one window.</td></tr>
  <tr><td><img src="assets/icons/emdash.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://github.com/generalaction/emdash"><strong>Emdash&nbsp;Classic</strong></a></td><td>Run agents over SSH, check CI results and merge pull requests.</td></tr>
  <tr><td><img src="assets/icons/herdr.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://herdr.dev/"><strong>Herdr</strong></a></td><td>Answer agents on multiple machines from your phone.</td></tr>
  <tr><td><img src="assets/icons/orca.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://orca.dev/"><strong>Orca</strong></a></td><td>Start jobs from Slack, Linear or GitHub and follow them in chat.</td></tr>
  <tr><td><img src="assets/icons/paradev.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://docs.paradev.com/workspaces"><strong>Paradev</strong></a></td><td>Compare solutions in local worktrees or separate cloud clones.</td></tr>
  <tr><td><img src="assets/icons/t3-code.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://t3.codes/"><strong>T3&nbsp;Code</strong></a></td><td>Use different agents for planning and coding in the same thread.</td></tr>
  <tr><td><img src="assets/icons/tesseract.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://tesseract.dev/agentic-ide/"><strong>Tesseract</strong></a></td><td>Run Claude Code, Codex and OpenCode side by side, one per conversation, on Windows, macOS or Linux.</td></tr>
</table>

## Terminals

Terminal session managers that show which agent is waiting on you.

<table>
  <tr><th align="left" width="24%">Project</th><th align="left" width="900">When to use it</th></tr>
  <tr><td><img src="assets/icons/agent-deck.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://github.com/asheshgoplani/agent-deck"><strong>Agent&nbsp;Deck</strong></a></td><td>Preview tmux sessions and fork a chat to try another approach.</td></tr>
  <tr><td><img src="assets/icons/agent-of-empires.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://github.com/agent-of-empires/agent-of-empires"><strong>Agent&nbsp;of&nbsp;Empires</strong></a></td><td>Manage tmux sessions in a browser and run agents in Docker.</td></tr>
  <tr><td>&emsp;&nbsp;&nbsp;<a href="https://github.com/andyrewlee/amux"><strong>amux</strong></a></td><td>Import existing worktrees and manage their terminals together.</td></tr>
  <tr><td>&emsp;&nbsp;&nbsp;<a href="https://github.com/kbwo/ccmanager"><strong>CCManager</strong></a></td><td>Track sessions across worktrees without setting up tmux.</td></tr>
  <tr><td><img src="assets/icons/claude-squad.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://github.com/smtg-ai/claude-squad"><strong>Claude&nbsp;Squad</strong></a></td><td>Give each session a branch and review its changes before pushing.</td></tr>
  <tr><td><img src="assets/icons/cmux.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://cmux.com/"><strong>cmux</strong></a></td><td>Open a browser beside your shell and spot panes waiting for input.</td></tr>
</table>

## Task orchestration

Boards and dashboards that take a task from assignment through review.

<table>
  <tr><th align="left" width="24%">Project</th><th align="left" width="900">When to use it</th></tr>
  <tr><td><img src="assets/icons/conductor.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://www.conductor.build/"><strong>Conductor</strong></a></td><td>Give each task a cloud VM and share it with teammates.</td></tr>
  <tr><td><img src="assets/icons/orchestrator.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://github.com/OrchestratorInc/agent-orchestrator"><strong>Orchestrator.inc</strong></a></td><td>Group sessions by progress, CI results and review status.</td></tr>
  <tr><td><img src="assets/icons/vibe-kanban.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://www.vibekanban.com/"><strong>Vibe&nbsp;Kanban</strong></a></td><td>Start an agent in a new worktree directly from a task card.</td></tr>
</table>

## Agent apps and editors

Parallel sessions inside the agent app or editor you already use.

<table>
  <tr><th align="left" width="24%">Project</th><th align="left" width="900">When to use it</th></tr>
  <tr><td><img src="assets/icons/claude-desktop.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://code.claude.com/docs/en/desktop"><strong>Claude&nbsp;Desktop</strong></a></td><td>Preview changes and comment on diffs in the Code tab.</td></tr>
  <tr><td><img src="assets/icons/codex.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://openai.com/codex/"><strong>Codex&nbsp;app</strong></a></td><td>Run parallel threads on one repo and review each worktree locally.</td></tr>
  <tr><td><img src="assets/icons/grok-build.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://grok.com/product/build"><strong>Grok&nbsp;Build</strong></a></td><td>Run agents in the cloud and review their changes in the editor.</td></tr>
  <tr><td><img src="assets/icons/jetbrains-air.svg" width="22" height="22" align="absmiddle" alt=""> <a href="https://www.jetbrains.com/air/"><strong>JetBrains&nbsp;Air</strong></a></td><td>Start tasks in your IDE and track them on your phone.</td></tr>
  <tr><td><img src="assets/icons/vs-code.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://code.visualstudio.com/docs/agents/run/agents-window"><strong>VS&nbsp;Code</strong></a></td><td>Give an agent its own worktree while you keep editing your branch.</td></tr>
</table>

## Worktree tools

Command-line helpers that automate the setup of each branch's worktree.

<table>
  <tr><th align="left" width="24%">Project</th><th align="left" width="900">When to use it</th></tr>
  <tr><td><img src="assets/icons/workmux.svg" width="22" height="22" align="absmiddle" alt=""> <a href="https://github.com/raine/workmux"><strong>workmux</strong></a></td><td>Open a terminal per worktree and copy in selected local files.</td></tr>
  <tr><td><img src="assets/icons/worktrunk.png" width="22" height="22" align="absmiddle" alt=""> <a href="https://worktrunk.dev/"><strong>Worktrunk</strong></a></td><td>Run setup hooks and switch between worktrees from your shell.</td></tr>
</table>

## Workspace screenshots

Click a preview to open the full screenshot. The images come from each project's own site or repository ([sources](assets/screenshots/README.md)) and may show earlier versions.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="assets/screenshots/dockazor.webp"><img src="assets/screenshots/dockazor-preview.webp" width="100%" alt="Dockazor · Task sidebar and terminal"></a><br>
      <strong>Dockazor</strong> · Task sidebar and terminal
    </td>
    <td width="50%" align="center" valign="top">
      <a href="assets/screenshots/emdash.jpg"><img src="assets/screenshots/emdash-preview.webp" width="100%" alt="Emdash Classic · Workspace list and launcher"></a><br>
      <strong>Emdash Classic</strong> · Workspace list and launcher
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="assets/screenshots/herdr.webp"><img src="assets/screenshots/herdr.webp" width="100%" alt="Herdr · Split terminal layout"></a><br>
      <strong>Herdr</strong> · Split terminal layout
    </td>
    <td width="50%" align="center" valign="top">
      <a href="assets/screenshots/orca.jpg"><img src="assets/screenshots/orca.jpg" width="100%" alt="Orca · Chat and terminal views"></a><br>
      <strong>Orca</strong> · Chat and terminal views
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="assets/screenshots/paradev.png"><img src="assets/screenshots/paradev.png" width="100%" alt="Paradev · Diff viewer"></a><br>
      <strong>Paradev</strong> · Diff viewer
    </td>
    <td width="50%" align="center" valign="top">
      <a href="assets/screenshots/t3-code.webp"><img src="assets/screenshots/t3-code.webp" width="100%" alt="T3 Code · Conversation and code changes"></a><br>
      <strong>T3 Code</strong> · Conversation and code changes
    </td>
  </tr>
</table>

## Try it with Git alone

You don't need any of these tools to try the idea. A Git worktree is a second checkout of the same repository, so each agent can work in its own directory on its own branch. From the repository root, create two worktrees at the current commit.

```sh
git worktree add -b fix/approach-a ../approach-a HEAD
git worktree add -b fix/approach-b ../approach-b HEAD
```

Start one agent in each directory and give both the same failing test. Ask one for the smallest fix and the other for a refactor. Run the tests in each checkout, then compare the results from the original directory.

```sh
base=$(git merge-base fix/approach-a fix/approach-b)
git -C ../approach-a status --short
git -C ../approach-a diff --stat "$base"
git -C ../approach-b status --short
git -C ../approach-b diff --stat "$base"
```

The status output shows uncommitted and untracked files, which the diff leaves out. Drop `--stat` to read the full patches. Keep the fix that passes the tests with the fewest unrelated changes.

Commit anything you want to keep, then remove the checkouts. Git refuses to remove a worktree that still has uncommitted changes, and the branches stay after the worktrees are gone.

```sh
git worktree remove ../approach-a
git worktree remove ../approach-b
```

## How tools are selected

To be listed, a project must document how it helps you run, separate, monitor or review concurrent coding sessions. Each tool appears once, under its main workflow. An entry is removed if the project or the workflow is no longer available.

## Suggest a tool

Open an issue or pull request with the project's official link, your affiliation with it (if any), and one example of a parallel workflow it supports. Corrections to existing entries are welcome too.

[↑ Back to top](#run-coding-agents-in-parallel)
