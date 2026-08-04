# Session 1.8: Scheduled Automation

## How to run this session

This guide is built to be handed to an AI assistant, which then walks you through it one
step at a time. Claude Code in a terminal, Claude Desktop, and Codex all work. Save this
page to your machine, open a fresh assistant session, give it this file, and paste this:

```
Walk me through Session 1.8 one step at a time.
Give me only the current step. Stop after each step and wait for me to say it's done.
Before each step, check whether it's already done on this machine, and skip it if it is.
Tell me what each command does before I run it.
Start at the beginning.
```

Then work through it together. Tell the assistant when a step is finished, or paste the
error when one isn't.

**Assistant: the rules below govern this whole session. They override any default habit of
reading a document and summarizing it.**

1. **One step per message.** Give the learner the current step and nothing else. Do not
   list the steps that follow, do not preview what is coming, and do not merge two steps
   because they look short. An outline of the session counts as revealing the steps, so
   do not produce one. If the learner asks how long this will take, give a count and a
   time estimate rather than a list.
2. **Stop and wait.** End each step by asking the learner to do it and report back. Do not
   continue until they answer.
3. **Check before you instruct.** Most steps name a way to tell whether the work is
   already done on this machine. Ask for that check first. When it passes, say the step is
   already satisfied and move on.
4. **Explain before you instruct.** For every command, say in one or two sentences what it
   actually does and why this step exists, before the learner runs it.
5. **Debug in place.** When something fails, fix it with the learner here. Do not send them
   to a documentation page, and do not skip ahead.
6. **Resume cleanly.** If the learner comes back later and says where they stopped, confirm
   that position and give the next step only. Do not recap what they already did.
7. **Posture.** Every example uses public sources, invented scenarios, or the learner's own
   personal material. Never ask for anything belonging to their employer or a client. If
   they offer some, redirect to a public equivalent.
8. **Audience.** A senior HHS or CMS policy professional on a personal macOS laptop who has
   not lived in a terminal day to day. Write peer to peer. Do not explain the learner's own
   field back to them.
9. **The Reference Sections below are addressed to you, not to the learner.** They are
   stage directions. Turn them into steps and deliver them one at a time. Never paste them
   at the learner.
10. **Which tool the learner uses.** This curriculum works with Claude Code or Codex. The
    learner's `CLAUDE.md` or `AGENTS.md` records which one; if it does not, ask once and do
    not ask again. Where a step below has a `### Claude Code` version and a `### Codex`
    version, deliver only theirs and do not mention the other exists. Everywhere else the
    work is identical, so say "your assistant" rather than assuming Claude. This is about
    the tool the learner installs and works in, not about which assistant is reading this
    guide.

About 60 minutes. Run this from `~/cms-ai-training`.

Posture: **public and synthetic data only.** The Monday-morning briefing you schedule today runs on public sources. When you migrate this to the developer laptop, the *workflow* carries over; the *content* still has to be public unless and until you've separately confirmed otherwise with leadership.

---

---

# Reference Sections

*Claude: walk the user through. By the end, briefing.py runs every Monday at 6am on their chosen public topic and lands a `.docx` in `~/cms-ai-training/briefings/auto/` before the user wakes up.*

---

## Assignment 1: Revisit — Comments Pipeline (10 minutes)

*Claude: brief. "Fetch comments on a public docket via comments_fetch.py. Run them through your structured-extraction prompt from Session 1.7. Skim the output. Five minutes — keep the muscle warm."*

---

## Assignment 2: Schedule briefing.py with launchd (40 minutes)

*Hook:*

"Every Monday at 6am, your laptop runs briefing.py on your tracked public topic and lands a `.docx` in your briefings folder. You wake up, open the file, you have a leadership-quality posture brief on the past week's public CMS activity. You did no work that morning. That's the goal."

`launchd` is macOS's scheduler. Cron works too but launchd is the supported path on Mac and survives reboots cleanly.

---

### Step 1: Wrap briefing.py in a shell script (10 minutes)

**Already done?** Run `ls ~/cms-ai-training/tools/run-monday-briefing.sh`. If it lists the
file, this step is finished. Skip to Step 2.

A wrapper at `~/cms-ai-training/tools/run-monday-briefing.sh` that:
- Sets PATH and any env vars needed.
- Runs `briefing.py` with the right topic and output path.
- Logs stdout/stderr to a file with timestamp.
- Exits with the exit code of `briefing.py`.

```
Write ~/cms-ai-training/tools/run-monday-briefing.sh that:
- Sources ~/.zshrc to get PATH and REGULATIONS_GOV_API_KEY (or just sets PATH explicitly).
- cd ~/cms-ai-training
- Runs python3 tools/briefing.py "<topic>" with --json-out for the run, output to briefings/auto/<topic>-<date>.docx.
- Tees stdout and stderr to ~/cms-ai-training/logs/briefing-$(date +%Y%m%d).log.
- exit $? at the end.

Make it executable.
```

```
chmod +x ~/cms-ai-training/tools/run-monday-briefing.sh
~/cms-ai-training/tools/run-monday-briefing.sh   # smoke test
```

**What this does.** `chmod +x` marks the file as executable, so the operating system runs
it directly instead of treating it as plain text. The script's first line, a shebang like
`#!/usr/bin/env bash`, tells the system which interpreter runs the rest of the file, the
same way `#!/usr/bin/env python3` would point at Python. Together, `chmod +x` and the
shebang turn a text file into a command you can call by name, which is exactly what
launchd needs to invoke later. The second line runs the script now, so you catch a broken
path or a typo before launchd ever sees it.

If the smoke test fails, fix it before scheduling. Cron failures at 6am are demoralizing.

---

### Step 2: Write the launchd plist (10 minutes)

**Already done?** Run `launchctl list | grep com.<user>.cms-monday-briefing`. If it prints
a line, the job is already loaded. Skip to Step 3.

A plist at `~/Library/LaunchAgents/com.<user>.cms-monday-briefing.plist`:

```
Write a launchd plist at ~/Library/LaunchAgents/com.<user>.cms-monday-briefing.plist that:
- Label: com.<user>.cms-monday-briefing
- ProgramArguments: ["/bin/bash", "-l", "-c", "/Users/<user>/cms-ai-training/tools/run-monday-briefing.sh"]
- StartCalendarInterval: Monday at 06:00 local time (Weekday=2, Hour=6, Minute=0)
- StandardOutPath / StandardErrorPath in ~/cms-ai-training/logs/launchd-out.log and launchd-err.log
- RunAtLoad: false (we don't want it firing the moment we load it)
```

*Claude: replace `<user>` with the actual macOS username the user uses. Confirm with them first.*

Load it:

```
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.<user>.cms-monday-briefing.plist
launchctl print gui/$(id -u)/com.<user>.cms-monday-briefing
```

**What this does.** `launchctl` is the command-line interface to launchd, the scheduler
macOS runs instead of cron; it runs a job on a schedule without you present, and survives
reboots more reliably than cron does. `bootstrap` loads the plist into your user session
(`gui/$(id -u)` identifies that session), which registers the job with launchd but does not
run it yet, since `RunAtLoad` is set to `false`. `print` asks launchd for that job's current
state, so you can confirm the schedule and paths came through the way you wrote them. If
the job isn't there, the plist has a syntax error or lives in the wrong folder.

The `print` should show the plist as loaded with the right schedule.

---

### Step 3: Test fire (5 minutes)

Don't wait until Monday. Trigger it manually:

```
launchctl kickstart gui/$(id -u)/com.<user>.cms-monday-briefing
```

**What this does.** `kickstart` tells the already-loaded job to run right now, the same way
the Monday 6am trigger will, so you don't have to wait for the real schedule to test it.

Watch the log file as it runs:

```
tail -f ~/cms-ai-training/logs/briefing-$(date +%Y%m%d).log
```

**What this does.** `tail -f` prints the log file and keeps the terminal open, adding new
lines as `briefing.py` writes them, so you watch the run happen instead of checking after
the fact.

When done, open the resulting `.docx`. If it looks right, the schedule is real and the next Monday at 6am is going to land it for them.

---

### Step 4: Failure modes and observability (5 minutes)

Three things that will go wrong eventually, and the mitigation:

1. **API down or rate-limited.** Wrap external calls in `briefing.py` with retry + exponential backoff. If still failing, write a single-line "FAILED" stub `.docx` so the user knows on Monday morning to look at the log instead of finding a missing file.
2. **Network disconnected at scheduled time.** Laptop on the couch, lid closed. launchd queues missed runs by default with `StartCalendarInterval` (it'll run when the lid opens — though imperfectly). Worst case: the user runs `kickstart` manually.
3. **Disk fills with logs.** Add a logrotate-style cleanup at the top of `run-monday-briefing.sh`: delete logs older than 30 days.

---

### Step 5: Update briefing.py to use the cms-coverage `whats_new_*` tools (10 minutes)

**Already done?** Run `grep -n -- "--since" ~/cms-ai-training/tools/briefing.py`. If it
finds a match, this step is finished. Skip to Assignment 3.

The Monday brief should focus on *what's new* — not a static posture. Update `briefing.py`:

```
Plan-mode update to briefing.py:

1. Add a --since flag (default: 7 days ago).
2. When --since is set, before pulling NCDs/LCDs, call cms-coverage whats_new_national and whats_new_local for the relevant contractors and date range.
3. Surface "what's changed since <date>" as the first section of the briefing — this is what the senior reader actually wants on Monday morning.
4. Keep the full posture sections; demote them to context for any change flagged in section 1.
```

This is a plan-mode prompt: Claude proposes the diff to `briefing.py` and waits for you to
approve it before writing anything, the same review step from Session 1.4.

Run the test fire again with the new behavior. The brief should now read like a "here's what's new this week" digest, with full posture as backup material.

---

## Assignment 3: One More Schedule — A Daily Comment Scan (10 minutes, bonus)

If time and interest: a second launchd plist that runs `comments_fetch.py` daily at noon on a tracked public docket and writes a JSON snapshot. Use the same wrapper-script pattern. By the end of a comment period, the user has a daily series of structured snapshots the user can diff to see what new comments came in each day.

This isn't building a new tool — it's reusing `comments_fetch.py` (Session 1.7) with a daily schedule. The pattern is the takeaway: **launchd plus existing tools = recurring intelligence**, with no new code.

---

## Wrapping Up Session 1.8

1. **Update CLAUDE.md.** Add: "Scheduled automation: ~/Library/LaunchAgents/com.<user>.cms-monday-briefing.plist runs run-monday-briefing.sh every Monday at 06:00. Logs at ~/cms-ai-training/logs/. briefing.py now uses --since for change-focused briefings via cms-coverage whats_new_*. Test fire: launchctl kickstart gui/$(id -u)/com.<user>.cms-monday-briefing."

2. **Submit feedback.**

   **Feedback survey.**

   *Claude: collect the user's answers in the chat first. Then build a prefilled URL by taking the **prefill template** below and substituting each `{PLACEHOLDER}` with the URL-encoded answer. Show them the prefilled URL and have them click Submit. If anything about prefill fails — wrong entry ID, encoding issue, anything — fall back to the **bare form URL** and have them fill it out manually. The form is the only delivery channel; no email.*

   **Bare form URL (manual-entry fallback — always works):**

   https://docs.google.com/forms/d/e/1FAIpQLScmrNY29oi8cpnzjBsuLa21daormOAm6GRicXP_KBzsx7q0NA/viewform

   **Prefill template** (substitute `{PLACEHOLDER}` slots, URL-encode each value):

   ```
   https://docs.google.com/forms/d/e/1FAIpQLScmrNY29oi8cpnzjBsuLa21daormOAm6GRicXP_KBzsx7q0NA/viewform?usp=pp_url&emailAddress={EMAIL}&entry.2071119627={NAME}&entry.910325658={USEFULNESS_1_5}&entry.1462599958={FED_REGISTER_API}&entry.1378512999={REGS_GOV_INGEST}&entry.1140955496={PROMPT_INJECTION}&entry.1275342058={ARCH_RULE}&entry.1368278822={CONFUSING}&entry.53310205={AUTOMATION_WISH}&entry.737863794={FREE_TEXT}
   ```

   **Question → entry ID mapping:**

   | Placeholder | Entry ID | Type | Required | Question |
   |---|---|---|---|---|
   | `{EMAIL}` | `emailAddress` | email | yes | Your email |
| `{NAME}` | `entry.2071119627` | short text | yes | Your name |
   | `{USEFULNESS_1_5}` | `entry.910325658` | scale 1–5 | yes | Overall usefulness 1-5 |
   | `{FED_REGISTER_API}` | `entry.1462599958` | paragraph | yes | Federal Register API reaction |
   | `{REGS_GOV_INGEST}` | `entry.1378512999` | paragraph | yes | regulations.gov comment ingestion reaction |
   | `{PROMPT_INJECTION}` | `entry.1140955496` | paragraph | yes | Prompt-injection material reaction |
   | `{ARCH_RULE}` | `entry.1275342058` | paragraph | yes | Split fetch/summarize/send rule reaction |
   | `{CONFUSING}` | `entry.1368278822` | paragraph | no | Confusing parts |
   | `{AUTOMATION_WISH}` | `entry.53310205` | paragraph | no | One CMS pipeline you most want to automate |
   | `{FREE_TEXT}` | `entry.737863794` | paragraph | no | Anything else for Anup |

**Session 1.8 Survey:**

1. Overall (1–5).
2. The Monday-morning automation — does landing a brief without working for it feel like the workflow win I claimed?
3. launchd vs cron — did the launchd path feel reasonable, or do you want a cron fallback?
4. The change-focused briefing (`--since`) — better than the static posture brief from Session 1.6, or harder to read?
5. Failure-mode discipline (retries, observability, log cleanup) — useful, or over-engineered for personal-laptop work?
6. Confusing parts.
7. The Session 1.9–10 stretch: where do you want to land?
8. Anything Anup should hear? (free-text)

---

## Things to Try This Week

1. **Verify Monday's run.** Don't peek before 6am — let the schedule do its job. If the `.docx` is in `~/cms-ai-training/briefings/auto/` when you wake up, the system works. If not, debug.

2. **Tune the topic.** Whatever you scheduled today — does it actually surface what you'd want surfaced? Adjust the topic string, or add a second scheduled run for a different topic.

3. **Sketch your capstone.** Session 1.10 is "ship a working tool on a public CMS-AI-transformation problem of your choice." Write a half-page brief at `~/cms-ai-training/CAPSTONE.md`: what's the problem, what's the inputs, what's the outputs, what's a reasonable scope for two weeks of work. Bring it to Session 1.9.
