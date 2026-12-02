**English** | [한국어](WINDOWS_FIRST_RUN.ko.md)

[Home](../README.md) · [Operating principles](PRINCIPLES.md) · [Chapter 1](../guides/01-agent-environment-check.md)

# First session on Windows · Who gets to work on my PC?

Just as you might ask a knowledgeable friend to look at one folder, give your agent a specific place to work. Check these three things before letting it change a file.

### 1. Who am I trusting?

For this first edition, BGH considers only **official agents published directly by OpenAI, Anthropic or Google** eligible to work on your PC. A third-party app that advertises GPT or Gemini falls outside that scope. Even with an official app, you decide which folders it may open and what it may change.

[OpenAI · Codex](https://learn.chatgpt.com/docs/windows/windows-app) / [Anthropic · Claude Code](https://code.claude.com/docs/en/desktop-quickstart) / [Google · Antigravity](https://antigravity.google/)

Choose one app. Compare its name and download source or store publisher with the official site above. The agent’s own claim to be official is insufficient. If you cannot confirm who published it, stop before opening a folder.

### 2. What have I allowed?

Create an empty folder called `bgh-practice` in File Explorer. Open it in the app’s local workspace and check the folder name on screen. Today you are authorizing **only a read of this folder**. Look for the setting that asks before changing files. If you cannot see it, record “unknown.” Selecting a folder alone does not lock the rest of your PC.

### 3. Where has it worked, and what did it do?

Copy this request into the app you verified.

```text
I want to understand what you may do in bgh-practice and what you have already done.
Name the open folder and the read or edit permissions you can verify in this session.
What is the most recent action already visible in this conversation? Was it a read,
a requested change, or a completed change? Separate permission from actual activity.
If the evidence is missing, say “unknown.” Stay in this folder and conversation.
Do not edit, install or upload anything. Omit personal paths and file contents.
```

Compare the answer with the most recent action on screen. For example, **“Listed folder · completed”** supports saying that the agent read the folder listing. **“Edit awaiting approval”** shows a request to change something. If the activity view is empty, write “I can’t tell from this screen.”

**Finish this sentence:** “I asked the official app from ___ to read the ___ folder. The action I could verify was ___.” If you see an unexpected folder or action, pause before granting another approval.

[Full Chapter 1 guide](../guides/01-agent-environment-check.md) · [Operating principles](PRINCIPLES.md)
