**English** | [한국어](02-daily-device-health.ko.md)

# Chapter 2 · How much free space has my computer lost this week?

<picture>
  <source media="(max-width: 640px)" srcset="../assets/comics/02-baseline.en.jpg">
  <img src="../assets/comics/02-baseline-strip.en.jpg" alt="Four-panel comic. Ban asks SoonSoon what changed on his PC. They talk about saving a snapshot on a good day, setting up a daily check with AI, and comparing each reading with the baseline.">
</picture>

**A snapshot is a record of how your computer was doing on a particular day.** A good day to use as your baseline is one when the computer runs as expected, you’ve checked its update status, and there are no unresolved security warnings. If you’re unsure about today, just make an entry for now. Disk and memory readings alone can’t tell you whether a computer is infected.

## 1. Why do this?

Ban wants to install a game. His computer says it has 80 GB free. Is that usual? If last Monday’s baseline snapshot shows 92 GB, he knows his free space **dropped by 12 GB between readings**.

## 2. Who put this together?

I’m SoonSoon (soonsoon2). I wrote this so my friend Ban could try it on his own computer. In Chapter 1 we looked at where AI agents worked. This time we’re looking at the computer they run on.

<a id="start"></a>

## 3. How do I use it?

**You can try it just once today.** Open a new conversation in an official OpenAI, Anthropic or Google app that can work directly on your Windows PC, Mac or Linux computer. Paste this request.

### Make today’s first entry

```text
Help me start a health diary for my computer. First verify that your tools can see my actual computer. If you can see only a remote host or a virtual environment, explain and stop.
Use built-in tools to read the OS version, free space on the system drive (GB), current memory status and the last restart time. For memory, include the name, value and unit or label of the OS metric. Mark unavailable readings as unknown.
Write one row for today in daily.csv, in a private local folder named BGH-Health outside synced locations. If today already has an entry, skip the new row. Do not collect personal files, usernames or device identifiers. Write readings directly to the local file and keep them out of tool output and chat.
Explain how to open the diary on my computer and what each field means. Stop there today, without scheduling anything, installing software, cleaning up files or uploading data.
```

**What should I look at?** Open `daily.csv` as a table. Free disk space is room for another game or more photos. Memory is the workspace your open apps are using right now. Its reading can change as soon as you close an app.

Here’s a fictional first row from Ban’s Mac.

| Day | Operating system | Free space | Memory at the time | Last restart |
|---|---|---|---|---|
| Nov 2 | macOS 15.7 | 92 GB | Memory pressure normal | Nov 1 at 6 p.m. |

**When you’ve chosen a baseline day**, tell the same app, “Mark today’s existing row as my baseline. Keep its readings as they are.” If you’ve been keeping a diary for a while, you can name a date in place of “today.”

### Keep a daily diary if you want to

Once you’ve seen your first row, paste this into **the same conversation**. You can change 9 a.m. to a time when you usually use the computer.

```text
I’d like to keep this diary once a day at 9 a.m. local time.
First show me the schedule name, where the diary will live, what will run, and how to turn it off. Wait until I ask you to register it, then use my account’s built-in scheduler.
Make the task work with the AI app closed, using local built-in tools without admin access, network access or AI calls. Write the same fields as today to daily.csv, at most one row per local date. If a run is missed, record only the current day once when the computer is next available.
Compare today's free space with the most recent row I marked as my baseline. Write the signed difference in GB in today's row. Leave the difference blank if the baseline or either reading is missing. Never choose a baseline for me or copy an expired one forward.
Group days into seven-day periods starting on the date of my first entry. On the next run after each period ends, write a short summary in the weekly folder. Give the number of recorded days, the dates of the first and last valid free-space readings, and their difference. With fewer than two valid readings, say there is too little data to compare.
On each run keep daily rows for 30 days and weekly summaries for 90 days. Apply cleanup only to the records this diary created.
After registration do a test run. Verify there is just one row for today and that the schedule is enabled. Tell me what you could not verify.
```

Windows has **Task Scheduler**, Macs have **per-user launchd jobs**, and Linux systems with systemd can use **a user timer**. On a Mac, a calendar trigger alone can miss a run while the computer is powered off. Have the job check for today’s row at login too. [Windows scheduling](https://learn.microsoft.com/en-us/windows/win32/taskschd/tasksettings-startwhenavailable) · [Mac scheduling](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/ScheduledJobs.html) · [Linux timers](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)

If your computer can’t use a scheduler, you can repeat the first prompt on any day you want a reading.

**To stop**, tell the same app, “Turn off the BGH health diary schedule and verify it is off. Keep my records.” Old entries are cleaned up during scheduled runs. If you turn off the schedule or only use the first prompt, the files stay on your computer. If you also want to erase the diary, review its dedicated folder first.

## 4. What will I learn?

> **Ban’s first week · fictional example**
>
> Recorded on 5 of 7 days. Monday’s baseline showed 92 GB free. Friday’s entry showed 80 GB, so the difference for Friday was **−12 GB**. There were no readings on the weekend.

After a week, open the summary in the `weekly` folder inside `BGH-Health`. The dates can help you ask a more specific question, such as “Did I install a game that day?” Finding the cause takes a separate check.

The baseline row follows the same 30-day retention rule. If the difference later goes blank, choose a recent entry from a day you’ve checked and mark it as your new baseline.

An AI app may send conversations and tool output to its provider. The requests above direct readings into a local file and ask for scheduled runs that work without AI calls.

[Chapter 1 · AI activity on my computer](01-agent-environment-check.md) · [Home](../README.md) · [Operating principles](../docs/PRINCIPLES.md)
