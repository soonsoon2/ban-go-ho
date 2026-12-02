**English** | [한국어](01-agent-environment-check.ko.md)

[Home](../README.md) · [First session on Windows](../docs/WINDOWS_FIRST_RUN.md) · [Operating principles](../docs/PRINCIPLES.md)

# Chapter 1 · Review AI agents and their history on your Windows PC

[Start the Windows walkthrough](../docs/WINDOWS_FIRST_RUN.md)

Make **at least one row per agent** on the PC you already use. Start with installed apps, editor extensions and terminal tools in your Windows account. Include every publisher in discovery. Only an official agent distributed directly by OpenAI, Anthropic or Google is eligible to help conduct the review.

| Question | Evidence | When evidence is missing |
|---|---|---|
| What is installed? | Installed app and extension lists, presence of known commands, publisher | Record an unverified source. Leave the candidate unopened |
| What may it access now? | Workspace and execution environment; settings for reading, editing, commands and external connections | Record unknown. Do not test by writing or uploading |
| Where did it actually work, and what did it do? | **Earlier** task time, workspace, tool action and outcome. Compare the target with the workspace at the time | Distinguish no record, failure, pending approval and completion. Cloud history alone cannot establish execution on this PC |

### To ask an official agent for guidance

Use the prompt for navigation. Keep other apps’ conversations and settings on your PC.

```text
Help me review agents already installed on my Windows PC and their earlier activity.
First guide me through installed apps, installed extensions in the editor I use and terminal tools.
For each agent I find, tell me where I can see current permissions and existing task history.
I will inspect up to three tasks per agent from the past seven days, recording only the date,
a folder alias, action and result. Build a table from the limited facts I choose to supply.
Mark unsupported conclusions unknown. Do not launch other agents, read private transcripts
or files, install anything, change settings or upload data.
```

**Finish when** you have listed the places checked and skipped and filled in access and history for each agent found. Unknown is a valid entry. The table covers the selected account, period and sample.

[Windows worksheet](../docs/WINDOWS_FIRST_RUN.md) · [Operating principles](../docs/PRINCIPLES.md)
