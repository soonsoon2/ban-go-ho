**English** | [한국어](01-agent-environment-check.ko.md)

# Chapter 1 · What have AI agents done on my computer?

<picture>
  <source media="(max-width: 640px)" srcset="../assets/comics/01-agent-activity.en.jpg">
  <img src="../assets/comics/01-agent-activity-strip.en.jpg" alt="Four-panel comic. Ban asks which AI apps are on his PC. SoonSoon explains how they can check what those apps can access and what their activity records show.">
</picture>

## 1. Why do this?

If you asked an AI to organize your photos, you might wonder whether it opened the photo folder or worked somewhere else too. This check looks at the computer you already use to find which agents are installed, what they have permission to do, and what their past activity shows.

## 2. Who put this together?

I’m SoonSoon (soonsoon2), the author and contributor to this first edition. I compared AI tools’ settings with their activity records on my Mac. I wrote this guide so my childhood friend Ban, who helped me get started with computers, could try it on his own.

<a id="windows"></a>
<a id="macos"></a>
<a id="linux"></a>
<a id="start"></a>

## 3. How do I use it?

**Start with an official AI app that can read information on your computer.** This first edition assumes you already have a desktop app or a terminal app (CLI) distributed directly by OpenAI, Anthropic or Google. Open a new conversation in that app and paste the whole request below. The same request works as a starting point on Windows, Mac and Linux.

```text
Please do a read-only check of the AI agents on my computer and their past work.
First check which operating system your tools can see. If you can see only a remote computer or a virtual environment, explain that limit and stop.
Look for AI apps, editor extensions and terminal tools in the installation lists available to my account. Do not launch anything you find.
For each agent, check which folders its current settings let it read or change, and whether running commands or connecting to the network needs my approval.
Look at up to three existing tasks per agent from the last seven days. Check only the date, a nickname for the folder, the action and its outcome. Distinguish requests, completions and failures. Mention any recorded action outside the task folder.
Do not install, change settings, request more access or upload anything. Do not open or retrieve conversations, raw commands, personal file contents or passwords. Keep full paths out of tool output and your reply. Skip a check if you cannot read just the fields you need.
Explain each agent in plain language. Tell me what its settings allow and what its records show it actually did. Name the source for each finding and say “unknown” where the evidence runs out.
```

## 4. What will I learn?

A fictional result might read **“The photo assistant is set to ask before changing files. Yesterday it listed the contents of your photo folder. There was an edit request too, but I couldn’t verify that it finished.”**

You can compare that account with the work you remember asking for. “Unknown” means the agent could not find enough evidence. Work may have happened even on a day with no visible record.

[Home](../README.md) · [Operating principles](../docs/PRINCIPLES.md)

[Next · Start your computer health diary in Chapter 2](02-daily-device-health.md)
