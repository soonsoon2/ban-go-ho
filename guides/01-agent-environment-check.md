**English** | [한국어](01-agent-environment-check.ko.md)

[Home](../README.md) · [First session on Windows](../docs/WINDOWS_FIRST_RUN.md) · [Operating principles](../docs/PRINCIPLES.md)

# Chapter 1 · Review AI agents and their history on your computer

On Windows, Mac and Linux, ask the same three questions: **What is installed? What may it access today? Where did it actually work, and what did it do?** Read the section for your operating system, then make one row per agent.

Include every publisher in discovery. Only an official agent distributed directly by OpenAI, Anthropic or Google is eligible to help conduct the review. Leave unverified apps unopened and use only evidence already visible.

### Windows

Start in **Settings → Apps → Installed apps**. The [Windows walkthrough](../docs/WINDOWS_FIRST_RUN.md) covers editor extensions, terminal tools and earlier activity on screen. Label work performed in WSL separately.

### macOS

Look in **Finder → Applications** for AI apps you use. Also check installed extensions in your editor. For a tool you used only in a terminal, see the optional lookup below.

In **System Settings → Privacy & Security**, check relevant categories such as Full Disk Access and Accessibility for the app and its host terminal or editor. These are macOS grants. Look separately at the agent's project settings for whether it asks before editing files. [Apple settings guide](https://support.apple.com/guide/mac-help/change-privacy-security-settings-on-mac-mchl211c911f/mac)

### Linux

Start with your application menu and the **Installed** list in your software manager. Coverage varies by distribution and installation method. Check editor extensions and terminal tools separately.

Look in the agent's settings for its workspace and approvals for reads, edits and commands. For a Flatpak app, you can use `flatpak list --app` to find its ID, then `flatpak info --show-permissions APP_ID` to inspect its permissions. Skip this step for other installation methods. Keep your normal user privileges. [Flatpak command reference](https://docs.flatpak.org/en/latest/flatpak-command-reference.html)

**Optional for Mac and Linux terminal users:** For example, `command -v codex` checks whether your current shell can find that name. Substitute a command you have used. This does not run the agent; an empty result leaves other installation methods unverified. Keep personal paths local.

### Read the evidence the same way on all three platforms

Open **previous tasks or session history** in an app you used. Review up to three tasks per agent from the past seven days. Record the date, a workspace alias, and the visible action and outcome (read, edit requested, completed or failed). If your terminal or editor used SSH or a container, label the task as remote or container work. Mark missing records as unknown.

| Question | Evidence | When evidence is missing |
|---|---|---|
| What is installed? | Installed app and extension lists, presence of known commands, publisher | Record an unverified source. Leave the candidate unopened |
| What may it access now? | Workspace and execution environment; settings for reading, editing, commands and external connections | Record unknown. Do not test by writing or uploading |
| Where did it actually work, and what did it do? | **Earlier** task time, workspace, tool action and outcome. Compare the target with the workspace at the time | Distinguish no record, failure, pending approval and completion. Cloud history alone cannot establish execution on this PC |

**Example worksheet (fictional):**

| Agent and installation evidence | Current access and evidence | Earlier location | Recorded action and result |
|---|---|---|---|
| Official app in installed list | Asks before edits in app settings | Yesterday, local photo folder | Listing completed. Edit awaiting approval |

### To ask an official agent for guidance

Use the prompt for navigation. Keep other apps’ conversations and settings on your PC.

```text
My operating system is [choose Windows, macOS or Linux]. Help me review installed agents and their earlier activity.
First guide me through installed apps, installed extensions in the editor I use and terminal tools.
For each agent I find, tell me where I can see current permissions and existing task history.
I will inspect up to three tasks per agent from the past seven days, recording only the date,
a folder alias, action and result. Build a table from the limited facts I choose to supply.
Mark unsupported conclusions unknown. Do not launch other agents, read private transcripts
or files, install anything, change settings or upload data.
```

**Finish when** you have listed the places checked and skipped and filled in access and history for each agent found. Unknown is a valid entry. The table covers the selected account, period and sample.

[Windows worksheet](../docs/WINDOWS_FIRST_RUN.md) · [Operating principles](../docs/PRINCIPLES.md)
