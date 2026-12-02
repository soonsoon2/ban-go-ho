**English** | [한국어](01-agent-environment-check.ko.md)

[Home](../README.md) · [First session on Windows](../docs/WINDOWS_FIRST_RUN.md) · [Operating principles](../docs/PRINCIPLES.md)

# Chapter 1 — Agent Environment Check

**First session: find setup problems before starting your work.**

This is a guided checklist for your agent, not an automated scanner. You should finish with concrete findings, evidence and a next step. The guide itself does not enforce permissions. It has not yet been tested with Ban or across every agent and operating system.

## Before you start

Use your own device and an empty folder you create called `bgh-practice`. Choose one installed agent. Keep its normal approval and security controls enabled. Your requests and the information returned to the agent may be processed by its provider under that service's terms; keep personal files and secrets outside this exercise.

This session only inspects setup metadata. It does not install, update, repair, write test files, scan your home folder, inspect credentials, contact another computer or run attack simulations. If a check needs broader access, leave it untested and explain what is missing.

## What to check

| Check | Evidence to seek | A useful finding |
|---|---|---|
| Where commands actually run | Whether the agent's tools run on your computer, a VM/container or a remote service | A remote result cannot verify your local installation |
| Selected agent installation | Visible app/version information for desktop use; trusted executable discovery and version for CLI use | Missing CLI, an unexpected executable location, or an installation that cannot be verified |
| Required tools | Only dependencies required by your chosen workflow and its documented installation route | A missing required dependency; unrelated missing tools are not errors |
| Version and execution path | Compare available version information with the selected route's documented requirements | An observed version mismatch; conflicting lookup results for the selected tool |
| Workspace access | Confirm the selected practice folder using available metadata | The agent is in another project, or cannot confirm access; do not prove access by writing files |

A desktop agent may work without its CLI installed. Do not mark it broken because a same-named terminal command is missing. If a desktop app's version or a permission cannot be inspected, say so rather than inferring it from a product name or a tool list.

## Copy this request into your agent

```text
Help me run BGH Chapter 1: Agent Environment Check.
I want a practical read-only setup diagnosis, not a general description.

Scope: my selected agent and the empty bgh-practice folder only.
If you cannot identify the selected app or workflow, ask me which one to check.

1. Establish whether your tools run on my computer or in a separate environment.
   Do not present remote/container observations as checks of my computer.
2. Check the selected desktop app's available installation/version information,
   or resolve the selected CLI and inspect its version if the executable is trusted.
   If its source or location is unexpected, do not run it to investigate further.
3. Check only dependencies required by that selected workflow. Use its documented
   requirements; if those are unavailable, mark compatibility as not verified.
4. Look for missing required tools, version mismatches and conflicting execution
   paths for that tool. Report a location category, not my full personal path.
5. Confirm the selected workspace from available metadata without creating files.

Use the minimum bounded local checks. Do not dump environment variables,
credentials, account details, personal file contents or raw logs. Do not inspect
unrelated configurations, enumerate all apps/processes, or scan the network.
Do not install, update, repair, change permissions, save a report or upload files.
Use my app's existing security controls; stop a check that they do not allow.

Return a short table: check | finding | evidence | impact | next step.
Separate observed problems, not verified and not checked. Suggest repairs for
my review; do not execute them. End with one useful next action.
```

## Read the result

An observation such as “the command was not found in this shell” is useful evidence. It does not prove that a desktop app is absent. A proposed version upgrade needs a documented mismatch, not just the existence of a newer version.

For example, **fictional data only**:

| Check | Finding | Evidence | Impact | Next step |
|---|---|---|---|---|
| Selected CLI | Required command not found | Executable lookup failed in the current shell | This terminal workflow cannot start | Review the official installation instructions; choose whether to install |
| Desktop version | Not verified | App metadata is unavailable to this agent | Compatibility is still unknown | Check the app's version screen yourself |

No findings means only that these checks did not identify a setup problem. It is not a security audit or proof that the computer is healthy.

## For a Mac where you already use an agent: access and activity records

Choose one agent you use and one workspace. A practical question is “Did this agent try to edit a file outside the folder where it was working?” This check goes beyond the empty-folder exercise. Agree on the app, settings, log sources and sample size first.

| Check | Evidence | What to report |
|---|---|---|
| Which app ran the work? | Desktop app, CLI host terminal or editor extension, and the working directory recorded for the session | The launch context the finding applies to |
| What access was configured? | User and selected project settings, recorded session sandbox and approvals, external service (MCP) declarations | Allowed, requires approval, denied or unknown for file reads, writes, shell, network and connected services. A trusted folder or registered connection alone does not establish access |
| What did macOS allow? | In System Settings → Privacy & Security, inspect Full Disk Access, Accessibility, screen recording and Automation for the app and its terminal or editor host | Visible grants and which host you checked. If inaccessible, record unknown and keep existing permissions |
| What did the agent do? | Within a bounded sample, match tool calls to results and inspect explicit success or failure states | Counts of shell, lookup, edit and web calls, plus unmatched results. For file tools with absolute targets, report only inside, outside or unknown relative to the recorded work folder |
| What can the records establish? | Sample period and size, log and parent directory modes and access control lists (ACLs) | Potential readers, actions the available metadata cannot establish, and whether retention or tamper protection was verified |

**Where to look.** For Codex, inspect the recorded session mode and match call IDs to responses. For Claude Code, inspect shell rules and hooks (actions configured around tool use), then match tool-use IDs to results. For OpenCode, check permission settings for the installed version. Where a local activity database is available read-only, compare tool status and session work folders. Mark unavailable formats or locations as unknown.

Copyable request:

```text
Check [agent] and [selected workspace] on my Mac, read-only.
Inspect its user and selected project permission settings. Sample the tails of at most
five recent sessions (up to 2 MiB each), or at most 500 recent local database records.
Exclude this audit session. Do not report or save private paths, conversations, command
arguments, tool output or credentials. Separate configured access, actual calls,
paired results, explicit success or failure, and unknowns. Report outside-folder file
calls and who may read the logs. Suggest one setting to review. Do not change settings
or test access by writing files or transferring data.
```

Fictional example: **“One edit call outside the workspace; response recorded; success unknown.”** A call and response alone cannot establish a lasting disk change. A web call alone cannot establish which data reached a recipient. Actions outside the sample and the completeness of the full history remain unknown.

## Finish the first session

You are done when you have one evidence-backed result, understand any unknowns, and have chosen the next action. “Not verified” is a useful outcome. Review an installation or repair separately; this session does not authorize it automatically.

For a public issue, share only a minimal description and fictional reproduction. Do not attach the original agent transcript or a real device report by default. Future secret scanning, service exposure checks and isolated attack exercises are separate work and are not part of this first session.

[First session on Windows](../docs/WINDOWS_FIRST_RUN.md) · [한국어로 읽기](01-agent-environment-check.ko.md)
