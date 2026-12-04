**English** | [한국어](02-daily-device-health.ko.md)

# Chapter 2 · How much free space has my computer lost this week?

![Ban Go Ho! Youngwoo marks a day on his calendar and looks at a week of free space on his monitor.](../assets/covers/ban-go-ho-daily-health.jpg)

## 1. Why do this?

Youngwoo wants to install a game. His computer says it has 80 GB free. Is that usual? If he wrote down 92 GB last Monday, he knows his free space **dropped by 12 GB between readings**. Today, all you need is a first entry to compare with later.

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

Here’s a fictional first row from Youngwoo’s Mac.

| Day | Operating system | Free space | Memory at the time | Last restart |
|---|---|---|---|---|
| Nov 2 | macOS 15.7 | 92 GB | Memory pressure normal | Nov 1 at 6 p.m. |

### Keep a daily diary if you want to

Once you’ve seen your first row, paste this into **the same conversation**. You can change 9 a.m. to a time when you usually use the computer.

```text
I’d like to keep this diary once a day at 9 a.m. local time.
First show me the schedule name, where the diary will live, what will run, and how to turn it off. Wait until I ask you to register it, then use my account’s built-in scheduler.
Make the task work with the AI app closed, using local built-in tools without admin access, network access or AI calls. Write the same fields as today to daily.csv, at most one row per local date. If a run is missed, record only the current day once when the computer is next available.
Group days into seven-day periods starting on the date of my first entry. On the next run after each period ends, write a short summary in the weekly folder. Give the number of recorded days, the dates of the first and last valid free-space readings, and their difference. With fewer than two valid readings, say there is too little data to compare.
On each run keep daily rows for 30 days and weekly summaries for 90 days. Apply cleanup only to the records this diary created.
After registration do a test run. Verify there is just one row for today and that the schedule is enabled. Tell me what you could not verify.
```

Windows has **Task Scheduler**, Macs have **per-user launchd jobs**, and Linux systems with systemd can use **a user timer**. On a Mac, a calendar trigger alone can miss a run while the computer is powered off. Have the job check for today’s row at login too. [Windows scheduling](https://learn.microsoft.com/en-us/windows/win32/taskschd/tasksettings-startwhenavailable) · [Mac scheduling](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/ScheduledJobs.html) · [Linux timers](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)

If your computer can’t use a scheduler, you can repeat the first prompt on any day you want a reading.

**To stop**, tell the same app, “Turn off the BGH health diary schedule and verify it is off. Keep my records.” Old entries are cleaned up during scheduled runs. If you turn off the schedule or only use the first prompt, the files stay on your computer. If you also want to erase the diary, review its dedicated folder first.

## 4. What will I learn?

> **Youngwoo’s first week · fictional example**
>
> Recorded on 5 of 7 days. From Monday to Friday, free space went from 92 GB to 80 GB, **a drop of 12 GB between readings**. There were no readings on the weekend.

After a week, open the summary in the `weekly` folder inside `BGH-Health`. The dates can help you ask a more specific question, such as “Did I install a game that day?” Finding the cause takes a separate check.

An AI app may send conversations and tool output to its provider. The requests above direct readings into a local file and ask for scheduled runs that work without AI calls.

[Chapter 1 · AI activity on my computer](01-agent-environment-check.md) · [Home](../README.md) · [Operating principles](../docs/PRINCIPLES.md)
