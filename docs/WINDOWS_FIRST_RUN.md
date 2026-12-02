**English** | [한국어](WINDOWS_FIRST_RUN.ko.md)

[Home](../README.md) · [Operating principles](PRINCIPLES.md) · [Chapter 1](../guides/01-agent-environment-check.md)

# Your first BGH session on Windows

**Today's route: one desktop agent → a practice folder → a read-only setup check.**

BGH is a knowledge base. There is no BGH Windows installer, and today's exercise does not require the Mac tool, Python, Node.js, WSL or a separate agent CLI. Install another tool only if a later task actually needs it and you choose to proceed.

## 1. Open one agent

If you already use a desktop agent, open it with your own account. Otherwise choose one official setup guide: [OpenAI on Windows](https://learn.chatgpt.com/docs/windows/windows-app) or [Claude on desktop](https://code.claude.com/docs/en/desktop-quickstart). Check feature availability and cost in your account. Choose the workspace where you can **open a local folder**, and keep approval prompts enabled for changes.

## 2. Open an empty folder

In File Explorer, create an empty folder on your PC called `bgh-practice`. Open it in the agent's folder selector. Keep personal documents and work projects outside the practice folder.

## 3. Copy this request into the agent

```text
This is my first Ban Go Ho! exercise. Work read-only in the selected bgh-practice folder.
1. What evidence shows whether your tools run on my Windows PC, in WSL, in a container or in the cloud?
2. Check the name of the current working folder. Omit the full path and user name.
3. If you cannot verify the environment or folder, say "unknown" and explain why.
Do not install anything, create or edit files, change permissions, inspect other folders or upload files.
Give me two lines with your findings and evidence, and one next action.
```

## 4. Read the answer

For example, **“The folder is bgh-practice. I could not verify that the tools run on local Windows.”** You have confirmed the folder name; you can now check the environment shown in the app. If the folder name is unexpected, stop and reopen the empty practice folder. Finish when you can explain one finding and one remaining uncertainty.

Pause if the agent asks for administrator access or payment and check why it is needed. The service may process the conversation and results. Keep private files and passwords out of the exercise.

[Full Chapter 1 guide](../guides/01-agent-environment-check.md) · [Home](../README.md)
