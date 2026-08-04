# Session 1.5: cms-coverage MCP Deep Dive

## How to run this session

This guide is built to be handed to an AI assistant, which then walks you through it one
step at a time. Claude Code in a terminal, Claude Desktop, and Codex all work. Save this
page to your machine, open a fresh assistant session, give it this file, and paste this:

```
Walk me through Session 1.5 one step at a time.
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

About 60 minutes. Run this from `~/cms-ai-training`, the working directory you made in
Session 1.1.

Posture: **public and synthetic data only.** Everything cms-coverage returns is already public. Today is the deep-dive on how to use that surface fluently.

---

---

# Reference Sections

*Claude: walk the user through. By the end the user should be able to answer "what's the current Medicare public coverage posture on X" in one session, fluently, without re-reading docs.*

---

## Assignment 1: Revisit — Pre-Claude Commit + Sub-Agent (10 minutes)

*Claude: brief. "Do one full cycle from Session 1.4: `git commit -m 'pre-claude'` → dispatch a Haiku sub-agent to summarize a public source → review the output. Goal: fluency."*

---

## Assignment 2: cms-coverage MCP — The Tool Surface (45 minutes)

*Hook:*

"By the end of this session you can answer 'what's the public Medicare coverage posture on X' in one Claude session. Not in a week of digging through coverage.cms.gov manually. The MCP server is the productivity gap."

---

### Step 1: The eight tools you'll actually use (10 minutes)

The cms-coverage MCP exposes Medicare Part B coverage data. Important: Part B only — procedures, DME, lab tests, drugs administered in clinical settings. It does **not** cover Part D (oral prescription drugs), Part A (inpatient), or Part C (Medicare Advantage). When in doubt about scope, ask Claude to confirm.

The eight tools, in roughly the order the user will reach for them:

1. **`search_national_coverage`** — search NCDs, NCAs, CALs, MEDCAC meetings, Technology Assessments. Set `document_type='ncd'` for NCDs specifically.
2. **`batch_get_ncds`** — fetch up to 20 NCDs in one call. Use when the user has a list of NCD numbers.
3. **`get_coverage_document`** — full details on a specific document by type and ID.
4. **`search_local_coverage`** — search LCDs, Proposed LCDs, Articles. Set `document_type='lcd'` etc.
5. **`get_contractors`** — find the Medicare Administrative Contractors (MACs) for a state.
6. **`whats_new_national`** — recent national coverage changes.
7. **`whats_new_local`** — recent local coverage changes.
8. **`sad_exclusion_list`** — Self-Administered Drug Exclusion List.

Walk through the help on each in Claude:

```
Show me the input schema and a short example for each cms-coverage tool. Group by national vs local. One paragraph each, not a wall of text.
```

---

### Step 2: A real workflow — coverage posture on a topic (15 minutes)

Pick a public topic the user cares about for this exercise (continuous glucose monitors, knee arthroplasty, transcatheter valve replacement, whatever).

Step-by-step in Claude:

```
I want to understand the current public Medicare coverage posture on <topic>.

Step 1: search_national_coverage with document_type='ncd' for the topic. Tell me the top 5 hits with NCD number, title, effective date, and status.

Step 2: For the most relevant NCD, batch_get_ncds to pull the full text. Save to ~/cms-ai-training/coverage-posture/<topic>/ncd.md.

Step 3: search_local_coverage with document_type='lcd' for the same topic, no contractor filter. Top 5 LCDs with title, contractor, effective date.

Step 4: get_contractors for my state (use <state>). Cross-reference: which of the LCDs above apply to my state?

Step 5: search_local_coverage with document_type='article' for billing articles on the topic. Top 5.

Step 6: Synthesize all of this into a one-page coverage posture brief at ~/cms-ai-training/coverage-posture/<topic>/brief.md. Structure: National posture, Local variation, Billing nuances, Recent changes, Open questions.
```

*Claude: run this for real. Pause at each step so the user sees what each tool returns. The point is muscle memory on the tool *names* — by step 4 the user should be predicting which tool the user'd reach for.*

---

### Step 3: What's new (5 minutes)

```
whats_new_national for the last 90 days. Group changes by topic area. Flag anything in <the user's chosen public-tracking area>.
```

```
whats_new_local for the last 90 days, contractor_id=<their state's MAC>. Same grouping.
```

This is the foundation of the Session 1.8 scheduled briefing — a weekly "what's new in public Medicare coverage in my topic area" agent.

---

### Step 4: Compose with sub-agents (10 minutes)

Tie back to Session 1.4. Ask Claude:

```
For each of three topics — <topic A>, <topic B>, <topic C> — spawn a sub-agent (model=haiku) that runs the full posture workflow above (search NCDs, search LCDs, get contractor, synthesize one-page brief). Save each brief at ~/cms-ai-training/coverage-posture/<topic>/brief.md.

Run all three sub-agents in parallel. When all return, write a meta-brief at ~/cms-ai-training/coverage-posture/META.md that compares the three coverage postures: where they're similar, where they diverge, and what the cross-cutting themes are.
```

The user just produced three coverage briefs and a meta-brief in the time of one. This is the workflow that will live in `~/cms-ai-training/` and grow each week.

---

### Step 5: Honest scope boundaries (5 minutes)

*Claude: be direct about what cms-coverage cannot do.*

- **Part D (oral drugs):** cms-coverage doesn't cover formulary or coverage-decision data. For oral oncology, oral diabetes meds, etc., the source is Part D plan data — different APIs, different posture.
- **Part C (Medicare Advantage):** plan-specific. Not in cms-coverage.
- **Part A (inpatient):** different rule set. Not in this MCP.
- **Real internal CMS positions on coverage:** these are not public, so they're not here, and they're not allowed on this laptop. Period.

When the user wants something that's outside the scope, Claude should say so explicitly rather than guess. If the user asks "what does CMS actually think about X" — the honest answer is "the public NCDs and LCDs say Y; CMS-internal positions are not in the public record and are out of scope for this curriculum."

---

## Wrapping Up Session 1.5

1. **Update CLAUDE.md.** Add: "cms-coverage workflows in ~/cms-ai-training/coverage-posture/. Default workflow for a new topic: search_national_coverage → batch_get_ncds → search_local_coverage → get_contractors → synthesize. Scope: Medicare Part B only. Out of scope: Part A/C/D, internal CMS positions."

2. **Submit feedback.**

   **Feedback survey.**

   *Claude: collect the user's answers in the chat first. Then build a prefilled URL by taking the **prefill template** below and substituting each `{PLACEHOLDER}` with the URL-encoded answer. Show them the prefilled URL and have them click Submit. If anything about prefill fails — wrong entry ID, encoding issue, anything — fall back to the **bare form URL** and have them fill it out manually. The form is the only delivery channel; no email.*

   **Bare form URL (manual-entry fallback — always works):**

   https://docs.google.com/forms/d/e/1FAIpQLSem_9p0OAIglXipsLg-rHIEUFx8TwbEGsndWU02as98atAq9g/viewform

   **Prefill template** (substitute `{PLACEHOLDER}` slots, URL-encode each value):

   ```
   https://docs.google.com/forms/d/e/1FAIpQLSem_9p0OAIglXipsLg-rHIEUFx8TwbEGsndWU02as98atAq9g/viewform?usp=pp_url&emailAddress={EMAIL}&entry.1132237564={NAME}&entry.1108094342={USEFULNESS_1_5}&entry.1210378233={SUBAGENTS}&entry.647742088={MODEL_SPLIT}&entry.604231249={PLAN_MODE}&entry.598629483={PRECLAUDE_COMMITS}&entry.396494808={CONFUSING}&entry.1039179652={NEXT_SESSION_WISH}&entry.1348787565={FREE_TEXT}
   ```

   **Question → entry ID mapping:**

   | Placeholder | Entry ID | Type | Required | Question |
   |---|---|---|---|---|
   | `{EMAIL}` | `emailAddress` | email | yes | Your email |
| `{NAME}` | `entry.1132237564` | short text | yes | Your name |
   | `{USEFULNESS_1_5}` | `entry.1108094342` | scale 1–5 | yes | Overall usefulness 1-5 |
   | `{SUBAGENTS}` | `entry.1210378233` | paragraph | yes | Sub-agents fan-out reaction |
   | `{MODEL_SPLIT}` | `entry.647742088` | paragraph | yes | Haiku/Sonnet/Opus model split reaction |
   | `{PLAN_MODE}` | `entry.604231249` | paragraph | yes | Plan mode reaction |
   | `{PRECLAUDE_COMMITS}` | `entry.598629483` | paragraph | yes | Pre-claude git commits |
   | `{CONFUSING}` | `entry.396494808` | paragraph | no | Confusing parts |
   | `{NEXT_SESSION_WISH}` | `entry.1039179652` | paragraph | no | Wishes for next session |
   | `{FREE_TEXT}` | `entry.1348787565` | paragraph | no | Anything else for Anup |

**Session 1.5 Survey:**

1. Overall (1–5).
2. By the end of the session, do you feel fluent enough to answer "what's the public coverage posture on X" without re-reading the guide? Honest answer.
3. Which cms-coverage tool surprised you most?
4. The Part B / not Part D distinction — was that obvious going in, or new?
5. The sub-agent fan-out across three topics — useful, or did it feel forced?
6. Confusing parts.
7. What would you cover in Session 1.6 if you were running it?
8. Anything Anup should hear? (free-text)

---

## Things to Try This Week

1. **One coverage-posture brief a day for five days.** Five different public topics. Save under `~/cms-ai-training/coverage-posture/`. By Friday you have a personal reference library on five topics.

2. **`whats_new_national` on Monday.** Make this a five-minute Monday-morning habit. By Session 1.8 we'll automate it; for now, do it by hand to internalize the rhythm.

3. **Boundary discipline.** When you find yourself wanting to ask "what does CMS actually do here," translate it to "what does the public record (NCDs/LCDs/FR) actually say." That translation is half the curriculum.
