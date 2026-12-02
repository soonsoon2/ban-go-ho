**English** | [한국어](WINDOWS_FIRST_RUN.ko.md)

[Home](../README.md) · [Operating principles](PRINCIPLES.md) · [Chapter 1](../guides/01-agent-environment-check.md)

# Chapter 1 · Which AI agents have worked on my Windows PC?

After letting someone work on your PC, you might ask three questions: **Who used it? What did I allow? Where did they actually work, and what did they do?** Start with the apps and records already on your PC, before giving any agent a new task.

### 1. List the agents you can find

- **Installed apps:** On Windows 11, open **Start → Settings → Apps → Installed apps**. Look for familiar agent or publisher names, such as Codex, Claude, Antigravity, Cursor or OpenCode. Note each agent and its publisher if shown. Include other agents you recognize.
- **Editor extensions:** If you use VS Code, press **Ctrl+Shift+X** and select the **Installed** view. Include disabled AI extensions and mark them as disabled. Give a desktop app and an extension separate rows even if they share a brand.
- **Terminal tools:** If you use PowerShell, try the optional lookup below. If you skip it, note “terminal tools not checked.”

<details><summary>Optional · Look up common command names in PowerShell</summary>

```powershell
Get-Command -Name codex,claude,gemini,agy,opencode -CommandType Application,ExternalScript -ErrorAction SilentlyContinue | Select-Object -ExpandProperty Name -Unique
```

Paste this into a regular PowerShell window. It lists matching command names visible in this Windows environment without running the agents. An empty result does not cover tools with other names or tools installed inside WSL.
</details>

**List every agent you find. Choose separately which ones may help with the check.** For this edition BGH accepts only official agents distributed directly by [OpenAI](https://learn.chatgpt.com/docs/windows/windows-app), [Anthropic](https://code.claude.com/docs/en/desktop-quickstart) or [Google](https://antigravity.google/). Match the publisher and distribution source with the official site. A model name alone cannot verify the app. For other vendors or an unknown publisher, record what you can inspect independently; do not launch the app or grant it access for this exercise.

### 2. For each agent, check what it may do

In an app whose source you have verified, open its existing workspace list and settings. Record three things:

1. **Where:** Which project or folder is selected? Look for evidence that its tools run on this Windows PC, in WSL (a separate Linux environment), or on a remote machine.
2. **What:** Can it read files, edit them, run commands or use the network or connected services? For each visible setting, record **allowed / asks first / blocked / unknown**.
3. **Evidence:** Which screen showed this? A selected folder does not prove that other folders are blocked. Today's settings may differ from those used during an earlier task.

Keep existing privileges. There is no need to test access by opening another folder. Keep a row even when you cannot inspect an agent's settings.

### 3. For each agent, check what it actually did

Open **existing conversations, recent tasks or session history** belonging to you. Start with **the past seven days, up to three recent tasks per agent**. Read each task as **date → workspace at the time → action → result**. If the target shown was outside that workspace, mark it separately. When sharing a summary, use a label like “photo folder” instead of a personal path.

For a desktop app, look for earlier conversations grouped by project. For an editor extension, look in the AI history of the workspace used at the time. Finding a terminal command proves only that a matching command is available. For an unverified app, use evidence already visible or records you have kept yourself; leave it unopened.

For example, **“edit awaiting approval”** shows a request. **“edit tool completed”** shows a completion recorded by the app. If the chat only says “I fixed it” with no action result, write “completion unknown.” If there are no visible records, or you cannot tell whether a conversation came from another device, write **“activity on this PC unknown.”**

### Finish with one table

These are **fictional examples**. Add rows for additional actions by the same agent.

| Agent found · evidence | Current access · evidence | Past date and location | Recorded action and result |
|---|---|---|---|
| Codex app · installed list and official publisher matched | Asks before edits · app settings | Dec 1 · photo project on local Windows | Folder listing completed. Edit awaiting approval |
| Unverified extension · editor's installed list | Unknown | Unknown | Left unopened. Earlier activity not verified |

Ask **“Did any agent work in a folder I never meant to give it?”** If so, review that record before assigning another task. Review the table locally. Keep transcripts, full paths, passwords and screenshots out of GitHub issues and other AI services.

[Chapter 1 criteria and a request for help](../guides/01-agent-environment-check.md) · [Operating principles](PRINCIPLES.md)

Screen references: [Windows app settings](https://support.microsoft.com/en-us/windows/privacy/windows-background-apps-and-your-privacy) · [VS Code installed extensions](https://code.visualstudio.com/docs/configure/extensions/extension-marketplace)
