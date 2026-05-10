# Session 1.4: Sub-Agents, Model Selection, and Git as Safety Net

About 60 minutes. Open a Claude Code session in `~/cms-ai-training` and hand it this guide.

Posture: **public and synthetic data only.** The "pilot intake notes" used in Assignment 2 are explicitly synthetic — Claude generates them today. Do not substitute real cohort or program data, even mentally.

---

---

# Reference Sections

*Claude: walk the user through. Today is the multiplier session — sub-agents, model selection, plan mode, and Git-as-safety-net. By the end the user can dispatch parallel workers and recover when an edit goes wrong.*

---

## Assignment 1: Revisit — Headless on a New Source (10 minutes)

*Claude: brief. "Run one headless job on a source you haven't used yet — MedPAC chapter, MACPAC chapter, public CMS data brief. Same `claude -p`. Same redirect to file. Five minutes. Goal is just keeping the muscle warm."*

---

## Assignment 2: Sub-Agents and the Task Tool (25 minutes)

*Hook:*

"Up to now you've talked to one Claude. But Claude can dispatch *sub-agents* — helper Claudes — that run in parallel on subtasks while the main session keeps reasoning. When a job has independent parts, dispatch them as sub-agents instead of doing them sequentially. The parent waits for all of them and synthesizes — you wait once, not N times. This is the 2026 multiplier."

---

### Step 1: Generate a synthetic pilot-intake corpus (5 minutes)

We need something to fan out over. Have Claude generate it:

```
Generate a synthetic corpus of 5 fictional AI pilot intakes for a hypothetical health agency. Each should be one paragraph and include: pilot name (fake, e.g., "Project Alpha"), problem being solved, technical approach, current status, blockers, lead's role title (no real names). Save each as a separate file at ~/cms-ai-training/synthetic-pilots/pilot-{1..5}.md.

Make clear at the top of each file: "SYNTHETIC EXERCISE DATA — not based on any real pilot or person."
```

*Claude: confirm with the user these are explicitly synthetic. The point isn't realism — it's the workflow shape.*

---

### Step 2: Dispatch five sub-agents in parallel (10 minutes)

In the interactive Claude session:

```
For each of the 5 pilot-intake files in ~/cms-ai-training/synthetic-pilots/, spawn a sub-agent (Task tool, subagent_type=general-purpose, model=haiku) that:

1. Reads the file.
2. Extracts: pilot_name, one_sentence_summary, status_color (green/yellow/red based on blockers), top_risk, recommended_next_action.
3. Returns a single JSON object with those fields.

Run all 5 sub-agents in parallel. When all return, synthesize a single leadership-ready table at ~/cms-ai-training/pilot-rollup.md with one row per pilot and a final row "Portfolio summary" that captures the cross-pilot pattern.
```

*Claude: while it runs, explain: parent session is dispatching 5 worker agents at once, each on `model="haiku"` (cheap, fast for this kind of structured extraction). Sequentially this would be 5× the wait. In parallel it's roughly 1×.*

When done, read the rollup table together. The "wow" is that the user just produced a leadership-ready portfolio summary in the time a single sub-agent took, not five times that.

---

### Step 3: Pick the right model (5 minutes)

Three-line cheat sheet for every Task call from here forward:

- **Haiku** — file searches, structured extraction, summarization, simple lookups. ~20× cheaper than Opus. **Default for sub-agents.**
- **Sonnet** — most coding, refactors, judgment calls, drafting. **Default for the parent session.**
- **Opus** — architecture, hard debugging, plan mode (`shift-tab` twice in Claude Code). Reach for it when the work genuinely needs more.

Cost shape: agent fan-outs amplify spending — five sub-agents on Opus = five Opus sessions. Always `model="haiku"` on Task calls unless the subtask actually needs more.

---

### Step 4: Plan mode (5 minutes)

In any Claude Code session, hit **`shift-tab` twice** to enter plan mode. Claude proposes a plan; you approve before any tool runs. Use this whenever a task touches multiple files or shared state.

Try it now — ask Claude (in plan mode) to "extend the pilot rollup with a section on cross-pilot dependencies and a section on resource constraints." Watch the plan appear. Approve. Run.

The discipline: plan mode is the right default for any non-trivial change to a memo, a script, or anything in `~/cms-ai-training/`. The cost is one extra approval click; the benefit is you never get surprised by what Claude did.

---

## Assignment 3: Git as AI Safety Net (20 minutes)

> **Why this matters now (callout):** Before you let Claude touch a file you care about, run `git add -A && git commit -m "pre-claude"`. If the edit goes wrong, `git restore .` undoes it instantly. This is the difference between trusting Claude with real work and not. Every habit below is also an AI safety net.

---

### Step 1: Initialize Git on the training directory (5 minutes)

```
cd ~/cms-ai-training
git init
git add -A
git commit -m "Initial commit — Sessions 1-3 work"
```

`git config --global user.name "the user <Last>"` and `git config --global user.email <personal email>` if not yet set.

A `.gitignore` for noise:

```
# ~/cms-ai-training/.gitignore
*.log
agent-run.log
__pycache__/
.DS_Store
```

```
git add .gitignore && git commit -m "Add gitignore"
```

---

### Step 2: The pre-claude habit (5 minutes)

Before every meaningful Claude edit, commit. Try it now:

```
git add -A && git commit -m "pre-claude: about to refine the pilot rollup memo" --allow-empty
```

Then ask Claude to make the edit. If you don't like the result:

```
git restore .          # discard working-tree changes
# or for a single file
git restore ~/cms-ai-training/pilot-rollup.md
```

---

### Step 3: Recovery scenarios (10 minutes)

*Claude: walk through each. The point is recovery becomes muscle memory.*

**Scenario A — Bad edit, not yet committed.** Claude rewrote a memo and broke its structure:

```
git restore .
```

Done.

**Scenario B — Bad commit, already made.** You committed Claude's edit, then realized it's wrong:

```
git reset --soft HEAD~1   # undo commit, keep changes staged for further editing
git reset --mixed HEAD~1  # undo commit, unstage, keep file changes
git reset --hard HEAD~1   # destroy commit AND changes — destructive, only when sure
```

When in doubt: `--mixed`. `--hard` is irreversible.

**Scenario C — Bad direction, want a known-good earlier state.** Claude has been busy for an hour, the commits are messy, but somewhere in there is a state you want back:

```
git reflog
git reset --hard HEAD@{5}   # jump back to a known-good earlier state
```

`git reflog` is the safety net under the safety net. Any commit that existed in the last 90 days, reflog can find — even if you `reset --hard`-ed past it.

**Pair with `claude --fork-session`** (or hit Esc twice). Git branches the *code*; `--fork-session` branches the *conversation*. When about to try a risky direction, fork the session — one branch keeps the current approach, another tries something new.

---

## Wrapping Up Session 1.4

1. **Update CLAUDE.md.** Add a short section: "Sub-agents: dispatch with Task tool, default `model='haiku'` for subtasks, parent stays on Sonnet. Plan mode: `shift-tab` twice for any non-trivial change. Git: `git add -A && git commit -m 'pre-claude'` before any AI edit; `git restore .` to undo, `git reflog` for the deep undo."

2. **Submit feedback.**

   **Feedback survey.**

   *Claude: collect the user's answers in the chat first. Then build a prefilled URL by taking the **prefill template** below and substituting each `{PLACEHOLDER}` with the URL-encoded answer. Show them the prefilled URL and have them click Submit. If anything about prefill fails — wrong entry ID, encoding issue, anything — fall back to the **bare form URL** and have them fill it out manually. The form is the only delivery channel; no email.*

   **Bare form URL (manual-entry fallback — always works):**

   https://docs.google.com/forms/d/e/1FAIpQLSfjenOzLbZZ85KS-MxQio0x6q4h8snIKkXpnUhuAqY8JwAhpw/viewform

   **Prefill template** (substitute `{PLACEHOLDER}` slots, URL-encode each value):

   ```
   https://docs.google.com/forms/d/e/1FAIpQLSfjenOzLbZZ85KS-MxQio0x6q4h8snIKkXpnUhuAqY8JwAhpw/viewform?usp=pp_url&emailAddress={EMAIL}&entry.1204144418={NAME}&entry.294533774={USEFULNESS_1_5}&entry.1674386381={TWO_TERMINAL}&entry.1727937351={HEADLESS_AGENTS}&entry.1832641359={PARALLEL_AGENTS}&entry.678830581={HEADLESS_USE_CASE}&entry.1082360432={CONFUSING}&entry.1354831000={NEXT_SESSION_WISH}&entry.318135453={FREE_TEXT}
   ```

   **Question → entry ID mapping:**

   | Placeholder | Entry ID | Type | Required | Question |
   |---|---|---|---|---|
   | `{EMAIL}` | `emailAddress` | email | yes | Your email |
| `{NAME}` | `entry.1204144418` | short text | yes | Your name |
   | `{USEFULNESS_1_5}` | `entry.294533774` | scale 1–5 | yes | Overall usefulness 1-5 |
   | `{TWO_TERMINAL}` | `entry.1674386381` | paragraph | yes | Two-terminal pattern reaction |
   | `{HEADLESS_AGENTS}` | `entry.1727937351` | paragraph | yes | Headless agents on public docket |
   | `{PARALLEL_AGENTS}` | `entry.1832641359` | paragraph | yes | Two parallel agents reaction |
   | `{HEADLESS_USE_CASE}` | `entry.678830581` | paragraph | yes | Where headless mode pays off |
   | `{CONFUSING}` | `entry.1082360432` | paragraph | no | What was confusing today |
   | `{NEXT_SESSION_WISH}` | `entry.1354831000` | paragraph | no | What to cover next session |
   | `{FREE_TEXT}` | `entry.318135453` | paragraph | no | Anything else for Anup |

**Session 1.4 Survey:**

1. Overall (1–5).
2. Sub-agents — does parallel fan-out feel like the multiplier I claimed, or did it feel like over-engineering?
3. Model selection: did the Haiku/Sonnet/Opus split land?
4. Plan mode — useful, or extra friction?
5. Git pre-claude commits — do you see yourself doing this on the developer laptop, or is it likely to slip?
6. Confusing parts.
7. Wishes for next session.
8. Anything Anup should hear? (free-text)

---

## Things to Try This Week

1. **One sub-agent fan-out a day** on a public corpus (recent NCDs, Federal Register notices, MedPAC chapter sections). Always `model="haiku"` on the workers. Notice the wait shape.

2. **Plan mode on every multi-file change.** If you're touching more than one file, hit `shift-tab` twice first. No exceptions for a week.

3. **Pre-claude commits.** Every meaningful Claude edit gets a `git commit -m "pre-claude: <context>"` before it. Build the habit while the stakes are low.
