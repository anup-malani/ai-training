# Session 1.3: Two Terminals and Headless Agents

About 60 minutes. Open a Claude Code session in `~/cms-ai-training` and hand it this guide.

Posture: **public and synthetic data only.** Today's example uses a public Federal Register comment docket — that's fine. Anything you'd actually receive at the office is not, even if it's adjacent.

---

---

# Reference Sections

*Claude: walk the user through the assignments. Peer-tone. Reinforce posture only when the user drifts.*

*Design: Assignment 1 revisits the Session 1.2 round-trip — same shape, slightly harder document. Assignment 2 introduces the two-terminal pattern and headless agents (`claude -p`). The bigger frame: the user stops being the bottleneck because Claude can run jobs while the user works on something else.*

---

## Assignment 1: Revisit — Round-Trip on a Federal Register Notice (15 minutes)

*Claude: open with: "Last session you drafted a synthesis memo from an NCD. Today, same pattern, harder source — a Federal Register notice. Federal Register text is denser and more legalistic; the round-trip habit pays off more, not less."*

Pick a recent (public) Federal Register CMS notice — proposed rule, final rule, or notice with comment period. URL is fine; the user doesn't need to download.

```
Fetch the Federal Register notice at <URL>. Save the full text to ~/cms-ai-training/fr-source.md.
```

Then the round-trip the user learned in Session 1.2:

```
Read ~/cms-ai-training/fr-source.md. Draft a one-page synthesis memo (hypothetical exercise) with: what's proposed, who it affects, the comment period dates, and the three substantive questions CMS is asking the public to weigh in on. Save to ~/cms-ai-training/fr-memo.md.
```

```
pandoc ~/cms-ai-training/fr-memo.md --reference-doc=~/cms-ai-training/templates/memo-template.docx -o ~/cms-ai-training/fr-memo.docx
```

*Claude: don't dwell. The point is fluency. If the user can do the round-trip in 15 minutes without re-reading the Session 1.2 guide, the habit is forming.*

---

## Assignment 2: Two Terminals and Headless Agents (40 minutes)

*Hook:*

"While you draft a memo in this terminal, send Claude to a second terminal to summarize an entire comment docket — hundreds of public comments — in the background. Come back to a structured summary while your draft is still in progress. The goal isn't to do two things at once; the goal is for Claude to do one of the things while you do the other."

---

### What headless mode is

Two modes for Claude Code:

- **Interactive** — what the user's been doing. One conversation, the user's present, Claude asks clarifying questions.
- **Headless** (`claude -p "prompt"`) — Claude executes a task to completion with no human in the loop, then exits. Output goes to a file (or stdout). The user reads it when the user's ready.

Headless plus a second terminal is the foundation of every workflow in this curriculum from here forward.

---

### Step 1: Open two terminals (5 minutes)

In iTerm2: `Cmd+D` for vertical split. Left half is their "working" terminal. Right half is for background agents.

Left:
```
cd ~/cms-ai-training
claude
```

Right:
```
cd ~/cms-ai-training
```

(No `claude` in the right one — the user will launch headless jobs there.)

---

### Step 2: First headless job (15 minutes)

A real, public test case: regulations.gov comment dockets are public. Pick a recent CMS rule with public comments — or use the same Federal Register notice from Assignment 1.

In the right terminal:

```
claude -p "Fetch the comment docket for CMS docket <DOCKET-ID> from regulations.gov (public). For each of the first 30 comments, extract: commenter type (individual / org / industry / advocacy), one-sentence summary of position, and whether they support, oppose, or are neutral on the proposed rule. Output as a markdown table at ~/cms-ai-training/comments-summary.md." > ~/cms-ai-training/agent-run.log 2>&1 &
echo "Agent PID: $!"
```

*Claude: walk them through what each piece does — `-p` is non-interactive, the prompt is the job, `> file 2>&1` redirects stdout and stderr, `&` backgrounds it, `$!` is the PID. The user can `kill <PID>` if it goes sideways.*

While that runs, in the left terminal — keep working. Ask Claude to extend the synthesis memo from Assignment 1 with a paragraph on the public comment landscape. The user's literally doing the work the agent will inform, in parallel with the agent doing the lookup.

---

### Step 3: Read the output (10 minutes)

When the right-terminal prompt returns, the agent is done.

```
cat ~/cms-ai-training/comments-summary.md | head -50
```

Then bring it into the interactive session:

```
Read ~/cms-ai-training/comments-summary.md. Summarize the comment landscape in 4 bullets — who's saying what, where the genuine disagreement is, and any commenter type that's underrepresented relative to who's affected.
```

*Claude: review with the user. Be honest about quality — headless agents on public dockets get the obvious stuff right and miss nuance. The right framing: this is excellent for *first-pass triage on volume*. It's not a substitute for reading the comments that matter. But it tells them which ones matter.*

---

### Step 4: Structured-data output (10 minutes)

The same job, but with JSON output for downstream tooling:

```
claude -p "Same comment docket. Output as a JSON array, one object per comment, with fields: commenter_id, commenter_type, position (support|oppose|neutral|mixed), confidence (high|medium|low), one_line_summary." --output-format json > ~/cms-ai-training/comments.json 2>&1 &
```

When done:

```
cat ~/cms-ai-training/comments.json | python3 -m json.tool | head -40
```

JSON is the foundation of building tools on top of Claude. Session 1.6 turns this kind of pattern into a custom CLI tool. Today, just notice that the same task can produce structured data ready for further processing.

---

### Step 5: Two agents in parallel (bonus, if time)

Run two headless jobs at once in the right terminal:

```
claude -p "Same docket. Identify the three most substantive technical critiques of the proposed rule (specific provisions, specific evidence). One paragraph each." > ~/cms-ai-training/critiques.md 2>&1 &

claude -p "Same docket. Identify the three most substantive supportive comments — what specific evidence or experience are they citing? One paragraph each." > ~/cms-ai-training/support.md 2>&1 &
```

Two PIDs printed. Two backgrounded jobs. Wait for both. Read both. The pattern is: when work decomposes into independent jobs, fan them out. The user's not the bottleneck.

---

## Wrapping Up Session 1.3

1. **Update CLAUDE.md.** Add: "Two-terminal pattern: left = interactive, right = headless agents (`claude -p`). Output redirected to files; JSON output via `--output-format json`."

2. **Submit feedback.**

   **Feedback survey.**

   *Claude: collect the user's answers in the chat first. Then build a prefilled URL by taking the **prefill template** below and substituting each `{PLACEHOLDER}` with the URL-encoded answer. Show them the prefilled URL and have them click Submit. If anything about prefill fails — wrong entry ID, encoding issue, anything — fall back to the **bare form URL** and have them fill it out manually. The form is the only delivery channel; no email.*

   **Bare form URL (manual-entry fallback — always works):**

   https://docs.google.com/forms/d/e/1FAIpQLSeucRvf8DozJmBpoWV3hoh--RGfJdoJU-k_LfcHJDgRoGVeUw/viewform

   **Prefill template** (substitute `{PLACEHOLDER}` slots, URL-encode each value):

   ```
   https://docs.google.com/forms/d/e/1FAIpQLSeucRvf8DozJmBpoWV3hoh--RGfJdoJU-k_LfcHJDgRoGVeUw/viewform?usp=pp_url&emailAddress={EMAIL}&entry.624308760={NAME}&entry.557155433={USEFULNESS_1_5}&entry.494223910={ROUND_TRIP}&entry.855147644={MCP_FLUENCY}&entry.709144165={TOOL_SURPRISE}&entry.2120561189={HYPOTHETICAL_FOOTER}&entry.1907654308={BETTER}&entry.1652597942={CONFUSING}&entry.99498798={FREE_TEXT}
   ```

   **Question → entry ID mapping:**

   | Placeholder | Entry ID | Type | Required | Question |
   |---|---|---|---|---|
   | `{EMAIL}` | `emailAddress` | email | yes | Your email |
| `{NAME}` | `entry.624308760` | short text | yes | Your name |
   | `{USEFULNESS_1_5}` | `entry.557155433` | scale 1–5 | yes | Overall usefulness 1-5 |
   | `{ROUND_TRIP}` | `entry.494223910` | paragraph | yes | Round-trip pattern reaction |
   | `{MCP_FLUENCY}` | `entry.855147644` | paragraph | yes | cms-coverage practice fluency |
   | `{TOOL_SURPRISE}` | `entry.709144165` | paragraph | yes | Which tool surprised most |
   | `{HYPOTHETICAL_FOOTER}` | `entry.2120561189` | paragraph | yes | Hypothetical-exercise footer feedback |
   | `{BETTER}` | `entry.1907654308` | paragraph | no | What would have made session better |
   | `{CONFUSING}` | `entry.1652597942` | paragraph | no | What's confusing right now |
   | `{FREE_TEXT}` | `entry.99498798` | paragraph | no | Anything else for Anup |

**Session 1.3 Survey** (Claude collects, fills the form):

1. Overall usefulness (1–5).
2. Two-terminal pattern — natural or awkward in iTerm2?
3. Headless agents on a public docket — useful first-pass triage, or did the output disappoint?
4. Did running two parallel agents click as a workflow, or did it feel like overkill?
5. Where in your real (future, on-developer-laptop) work does headless mode pay off most?
6. What was confusing today?
7. What do you want to cover next session?
8. Anything Anup should hear? (free-text)

---

## Things to Try This Week

1. **Run one headless agent a day on a public source.** Federal Register notice, public comment docket, MedPAC chapter, public CMS data file. Ten minutes of setup; Claude does the work; you read the output.

2. **Two-terminal habit.** When you sit down at iTerm2 this week, your default should be `Cmd+D` first, then start working. The split is the workflow.

3. **JSON output once.** Run one headless job with `--output-format json`. Look at the result. Notice how it's ready to be loaded by Python. That's the bridge to Session 1.6.
