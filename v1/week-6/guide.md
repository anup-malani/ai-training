# Session 1.6: Custom Briefing Tool, Skills, and Structured Data

## How to run this session

This guide is built to be handed to an AI assistant, which then walks you through it one
step at a time. Claude Code in a terminal, Claude Desktop, and Codex all work. Save this
page to your machine, open a fresh assistant session, give it this file, and paste this:

```
Walk me through Session 1.6 one step at a time.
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

About 60 minutes. Run this from `~/cms-ai-training`, the working directory you set up in
Session 1.1.

Posture: **public and synthetic data only.** The briefing tool you build today runs on public sources by design. Don't repurpose it for internal use until you're on the developer laptop.

---

---

# Reference Sections

*Claude: walk the user through. Today is the session where the curriculum starts paying off — the user builds the leadership-briefing generator that becomes the Session 1.8 automation and the Session 1.10 capstone.*

---

## Assignment 1: Revisit — Coverage-Posture Brief (10 minutes)

*Claude: brief. "Run the full posture workflow from Session 1.5 on a new public topic, end to end. Time yourself. Goal: under 10 minutes."*

---

## Assignment 2: Custom Briefing-Generator Tool (35 minutes)

*Hook:*

"Build a CLI tool — call it `briefing` — that takes a topic on the command line, pulls public NCDs/LCDs and Federal Register text, and outputs a `.docx` leadership briefing in your memo template. By Session 1.8 we'll schedule it. By Session 1.10 it's the capstone. Today, build the v1."

---

### Step 1: Plan with Claude (5 minutes)

Hit `shift-tab` twice for plan mode. Then:

```
I want to build a CLI tool at ~/cms-ai-training/tools/briefing.py.

Inputs: a topic string (e.g., "continuous glucose monitors") and optionally a state (for LCD jurisdiction).

Behavior:
1. Use the cms-coverage MCP (call from inside the script via `claude -p` headless) to pull NCDs, LCDs, and contractor data on the topic.
2. Pull recent Federal Register notices on the topic (public API at federalregister.gov).
3. Hand all of that to Claude as input and ask for a one-page leadership briefing in markdown. Footer: "Hypothetical synthesis exercise — public sources only."
4. Convert markdown to .docx via pandoc with the memo template at ~/cms-ai-training/templates/memo-template.docx.
5. Output filename: ~/cms-ai-training/briefings/<topic-slug>-<date>.docx.

Plan the implementation. Don't write code yet. Show me the function structure and the failure modes you're considering.
```

This is a planning prompt, not a shell command: it gets Claude to commit to a design for `briefing.py` before either of you writes a line of code, which is the point of plan mode.

*Claude: review the plan with the user. Push back on anything that feels wrong. Approve the plan before writing code.*

---

### Step 2: Write v1 (15 minutes)

**Already done?** Run `ls ~/cms-ai-training/tools/briefing.py`. If it prints a filename, you already have a v1. Skip to Step 3.

Approve plan mode and let Claude write the script. Save to `~/cms-ai-training/tools/briefing.py`.

Run a real test:

```
cd ~/cms-ai-training
git add -A && git commit -m "pre-claude: building briefing.py"
python3 tools/briefing.py "wearable cardiac monitors"
```

**What this does.** The `cd` and `git commit` are the same working-directory and pre-Claude-safety-commit patterns from Sessions 1.3 and 1.4, nothing new here. `python3 tools/briefing.py` runs the script Claude just wrote, and `python3` always needs a path to the script it's running. Here that path is relative, `tools/briefing.py`, which only resolves because the `cd` above already put your shell inside `~/cms-ai-training`. Give `python3` a full path instead, for example `python3 ~/cms-ai-training/tools/briefing.py`, and it runs that same script no matter what directory your shell is sitting in.

Open the resulting `.docx`. Two passes:

1. the user critiques the output: what's wrong, what's missing, what's weirdly emphasized.
2. Claude revises `briefing.py` based on the critique. Run again.

Two iterations is plenty for v1. Don't try to make it perfect. Make it useful.

---

### Step 3: Add a `--json-out` mode (5 minutes)

**Already done?** Run `grep -q json-out ~/cms-ai-training/tools/briefing.py && echo yes`. If it prints `yes`, `--json-out` is already wired up. Skip to Step 4.

Modify `briefing.py` so that with `--json-out path.json` it also dumps the structured data (NCDs found, LCDs found, FR notices found, posture-summary fields) to a JSON file. This is the bridge to Session 1.8 — automation needs structured data, not just a `.docx`.

```
python3 tools/briefing.py "wearable cardiac monitors" --json-out /tmp/briefing.json
cat /tmp/briefing.json | python3 -m json.tool | head -30
```

**What this does.** The `--json-out` flag tells `briefing.py` to also write the structured data it gathered to a file, on top of the `.docx` it already produces. `cat` prints that JSON file, `python3 -m json.tool` reformats it so it's readable, and `head -30` shows just the first 30 lines instead of dumping the whole thing.

---

### Step 4: Commit (5 minutes)

```
git add tools/briefing.py
git commit -m "Add briefing.py — leadership briefing generator on public sources"
```

**What this does.** Same git add-and-commit pattern as Session 1.4, this time locking in the finished v1 of `briefing.py`.

This is the artifact. the user now has a real tool, in a real Git repo, that produces a real `.docx` briefing on real public Medicare policy. The capstone is just a hardened version of this.

---

## Assignment 3: Skills and Slash Commands (10 minutes)

*Claude: skills are how the user bakes recurring workflows directly into Claude. The briefing.py is "I built a CLI tool with Claude's help." A skill is "I taught Claude a new verb."*

A skill lives at `~/.claude/skills/<name>/SKILL.md`. Frontmatter names the skill, describes when to invoke it, lists trigger phrases. The body is the workflow Claude executes when the skill loads.

**Already done?** Run `ls ~/.claude/skills/cms-briefing/SKILL.md`. If it exists, this skill is already built. Skip to Assignment 4.

Build one for the briefing flow. Have Claude write `~/.claude/skills/cms-briefing/SKILL.md`:

```
---
name: cms-briefing
description: Generate a public Medicare coverage briefing on a topic. Use when user says "build a briefing on X", "draft a posture memo on X", or runs "/cms-briefing X". Public sources only — no internal CMS material.
---

Workflow:
1. Confirm the topic with the user.
2. Run python3 ~/cms-ai-training/tools/briefing.py "<topic>" --json-out /tmp/briefing.json
3. Read /tmp/briefing.json and the generated .docx path. Show the user the .docx path and a one-paragraph summary.
4. Offer to revise: "what would you change about emphasis, structure, or scope?"
5. If the user wants revisions, edit the markdown source at ~/cms-ai-training/briefings/<slug>-<date>.md, then re-run pandoc with the template to regenerate the .docx.

Hard rule: this skill operates only on public sources. If the user asks to incorporate non-public material, refuse and remind them of POLICY-personal-laptop.md.
```

Now in any Claude Code session, `/cms-briefing knee arthroplasty` will trigger the workflow.

---

## Assignment 4: Structured-Data Loop (5 minutes)

*Claude: name the four-step loop explicitly so it sticks for Session 1.7 and beyond.*

Whenever the user has tabular data — a CSV, a parquet file, a SQL result, the JSON output from `briefing.py`:

1. **Read.** Load it. Or hand the path to Claude.
2. **Ask Claude what columns / fields mean.** "Read the first 5 rows. Describe each field. Flag anything ambiguous." Half of all data bugs come from misunderstood columns.
3. **Ask for the analysis as code.** "Compute X by Y; output a sorted result." Claude writes pandas / SQL. The user runs it.
4. **Iterate.** Read the output, refine the question, run again.

The win versus "ask Claude to just do the analysis" is reproducibility — the *code* is the artifact. Run it again next month with new data; share with a colleague (when on the developer laptop, on real data); put it in a script.

Try it on the JSON `briefing.py` produced above:

```
Read /tmp/briefing.json. Describe each top-level field. Then write Python that prints: number of NCDs found, number of LCDs found, distribution of FR notice statuses (proposed / final / withdrawn), and most recent NCD effective date.
```

That prompt runs the whole loop end to end: Claude reads the file, explains what each field means, and hands back Python you can rerun the next time `briefing.py` produces new data.

---

## Wrapping Up Session 1.6

1. **Update CLAUDE.md.** Add: "Custom tool: ~/cms-ai-training/tools/briefing.py. Skill: ~/.claude/skills/cms-briefing/. Structured-data loop: read → describe fields → analysis as code → iterate."

2. **Submit feedback.**

   **Feedback survey.**

   *Claude: collect the user's answers in the chat first. Then build a prefilled URL by taking the **prefill template** below and substituting each `{PLACEHOLDER}` with the URL-encoded answer. Show them the prefilled URL and have them click Submit. If anything about prefill fails — wrong entry ID, encoding issue, anything — fall back to the **bare form URL** and have them fill it out manually. The form is the only delivery channel; no email.*

   **Bare form URL (manual-entry fallback — always works):**

   https://docs.google.com/forms/d/e/1FAIpQLSfCw7qBJWC6eeqHqo5dPbNBFmuYPolMKhSiKPXeR_TqWcFehQ/viewform

   **Prefill template** (substitute `{PLACEHOLDER}` slots, URL-encode each value):

   ```
   https://docs.google.com/forms/d/e/1FAIpQLSfCw7qBJWC6eeqHqo5dPbNBFmuYPolMKhSiKPXeR_TqWcFehQ/viewform?usp=pp_url&emailAddress={EMAIL}&entry.1250794038={NAME}&entry.687124432={USEFULNESS_1_5}&entry.1248917648={FLUENCY_CHECK}&entry.1231112793={TOOL_SURPRISE}&entry.1003486728={PARTB_PARTD}&entry.1465947039={SUBAGENT_FANOUT}&entry.399497316={CONFUSING}&entry.1530066149={NEXT_SESSION_WISH}&entry.2042431476={FREE_TEXT}
   ```

   **Question → entry ID mapping:**

   | Placeholder | Entry ID | Type | Required | Question |
   |---|---|---|---|---|
   | `{EMAIL}` | `emailAddress` | email | yes | Your email |
| `{NAME}` | `entry.1250794038` | short text | yes | Your name |
   | `{USEFULNESS_1_5}` | `entry.687124432` | scale 1–5 | yes | Overall usefulness 1-5 |
   | `{FLUENCY_CHECK}` | `entry.1248917648` | paragraph | yes | Fluent enough to answer public-coverage questions |
   | `{TOOL_SURPRISE}` | `entry.1231112793` | paragraph | yes | Which cms-coverage tool surprised most |
   | `{PARTB_PARTD}` | `entry.1003486728` | paragraph | yes | Part B vs Part D distinction reaction |
   | `{SUBAGENT_FANOUT}` | `entry.1465947039` | paragraph | yes | Sub-agent fan-out across topics reaction |
   | `{CONFUSING}` | `entry.399497316` | paragraph | no | Confusing parts |
   | `{NEXT_SESSION_WISH}` | `entry.1530066149` | paragraph | no | What to cover next session |
   | `{FREE_TEXT}` | `entry.2042431476` | paragraph | no | Anything else for Anup |

**Session 1.6 Survey:**

1. Overall (1–5).
2. The briefing tool — does it feel like the seed of something you'd actually use on the developer laptop?
3. Skill vs CLI tool — which felt more natural? Where would you reach for one over the other?
4. Plan mode on the build — useful or annoying?
5. Structured-data loop — new for you, or already how you work?
6. Confusing parts.
7. What's the next feature you'd add to briefing.py?
8. Anything Anup should hear? (free-text)

---

## Things to Try This Week

1. **Run briefing.py daily on a new topic.** Five `.docx` briefings by Friday. Read each. Note what `briefing.py` consistently gets right vs wrong. That's your Session 1.7 backlog.

2. **Add one feature to briefing.py.** Something small — an extra field in the JSON, a section in the memo, a CLI flag. Use plan mode. Pre-claude commit.

3. **Use the `/cms-briefing` skill in conversation.** See how it feels different from invoking the script. Notice when one fits better than the other.
