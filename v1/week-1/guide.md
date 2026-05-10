# Session 1.1: Setup and Posture

Welcome. This is a 10-week curriculum to get you working with Claude Code at the level you'll need to be effective on CMS AI transformation. You're not learning to code — you're learning a workflow that turns "synthesize this, draft that, automate the other" from a multi-day chore into a one-session task. By Week 10 you should be able to ship a working tool that produces a recurring policy briefing on a topic of your choice.

This session takes about 45 minutes. Setup is the first 20; the rest is posture, organization, and a short conversation so I can tailor the next nine sessions to what you actually need.

You're running this on your personal laptop — the one where you have administrative privileges and can install software freely. If you're an HHS colleague awaiting a CMS-issued developer laptop, the same setup carries over once it arrives; the posture rules in Step 0 still apply until then. Step 0 covers it.

---

## Why the Terminal

Most of the work in this curriculum happens in a terminal, not in Claude's web UI or desktop app. Three reasons it's worth the upfront friction:

1. **In-place file edits.** Claude Code can read and modify the actual files on your machine — your memo drafts, your `.docx` outputs, your Python scripts. The web app can't.
2. **Hand-this-guide-to-Claude pattern.** The rest of this session, and most sessions after, work by you opening a terminal session and saying "read the file at [path] and walk me through it." That pattern only works when Claude has filesystem access.
3. **Two-terminal workflow.** Starting Session 1.3, you'll run two `claude` sessions side-by-side in split panes — one drafting, one running headless jobs in the background. The web UI doesn't do split panes.

That's the why. The rest is mechanics.

---

## Step 0: Read the Personal-Laptop Policy

Before you install anything, read the file at `POLICY-personal-laptop.md` (in the same folder as this guide). It's one page. The single rule: **public and synthetic data only on this machine, until you have a developer laptop.**

This is non-negotiable. The curriculum is built to be useful entirely on public sources — published NCDs and LCDs, Federal Register notices, regulations.gov dockets — plus synthetic examples for anything that would otherwise require an internal artifact. You'll learn the *shape* of the work here. The *substance* of the work happens later, on the right machine.

When you've read POLICY-personal-laptop.md and understood it, come back here.

---

## Step 1: Install Wispr Flow (2 minutes)

Voice input. Faster than typing, especially when you're describing what you want while your hands are on the keyboard.

1. Open the **App Store** on your Mac (Cmd+Space → "App Store")
2. Search **Wispr Flow** and install
3. Open it; grant Accessibility permissions when prompted
4. Default hotkey: hold **Fn**. Hold, talk, release — your words appear at the cursor.

Skip if already installed.

---

## Step 2: Install Claude Code CLI (2 minutes)

In your terminal:

```
curl -fsSL https://claude.ai/install.sh | bash
```

Close and reopen the terminal, then:

```
claude
```

It'll open a browser to authenticate. Sign in with your personal Claude account (Pro or Max — both work; Max is worth it once you're using this daily). Quick smoke test inside the session:

```
What files are in my home directory? Just a quick summary.
```

`/exit` when done.

Skip if `claude --version` already returns a version.

---

## Step 2.5: Set Up Your Working Directory

Make a single home for your Claude Code work *now*, before you hand Claude this guide. Doing this up front means every future session opens in the right folder by default, and the `CLAUDE.md` you'll write later gets picked up automatically.

```
mkdir -p ~/cms-ai-training
cd ~/cms-ai-training
```

The directory name is up to you — `cms-ai-training` matches the rest of this curriculum, but if you prefer something else (`claude-master`, `briefings`, anything), use that. Whatever you pick, be consistent: `cd` into it before every `claude` session.

**Optional alias.** If you'd rather skip the `cd` step every time, add a one-word shortcut to your shell. Name it whatever you want — `goclaude`, `briefings`, `cmsai`, anything you'll remember:

```
echo "alias goclaude='cd ~/cms-ai-training && claude'" >> ~/.zshrc
source ~/.zshrc
```

Now `goclaude` from any new terminal jumps you into the working directory and starts Claude in one step.

---

## Step 3: Hand Claude This Guide

The rest of this session runs through Claude. From inside `~/cms-ai-training` (or whatever you named your working directory), start `claude` and paste:

```
Read the file at [path to this guide] and walk me through the Reference Sections.
I've read POLICY-personal-laptop.md and acknowledge the public/synthetic-only rule.
I've installed Wispr Flow and Claude Code CLI, and I'm running this from my working directory.
```

Claude takes over from here.

---

---

# Reference Sections

*Claude: the sections below are instructions for you. Walk  the user through them in order. the user is a senior colleague of Anup's at HHS, working on CMS AI transformation. The user is not a kid being scaffolded — write peer-to-peer, terse, no over-explanation. The user is an experienced policy professional who has not lived in a terminal day-to-day, so concepts that touch shell, file paths, or version control may be new; the workflow framing is not new.*

*Hard rule throughout this entire 10-week curriculum: every example is either drawn from genuinely public sources (NCDs, LCDs, Federal Register, regulations.gov) or is explicitly synthetic. Never ask the user to paste real internal CMS material — not memos, not names, not initiatives. If the user volunteers something internal, redirect: "let's abstract that one level — what's the public-data analogue we can work with?" This rule is in POLICY-personal-laptop.md. Reinforce it whenever it's relevant.*

*Interaction rules:*
- *the user knows the conceptual work. Don't explain what an NCD is. Do explain what the cms-coverage MCP server is and what it does.*
- *The user is likely on Terminal.app and has not customized their shell. Walk the user through any terminal upgrade.*
- *If something fails, debug with the user directly — don't hand off to a documentation page.*

---

## Confirm the Posture

*Before any setup work, confirm out loud that the user has read POLICY-personal-laptop.md and understands the public-and-synthetic-only rule. If the user hasn't, pause and read it together now (it's one page in the same folder as this guide). This is the load-bearing piece of the entire curriculum; don't skip past it.*

*Then ask one question to make sure it landed: "Quick check — if a colleague forwards you an internal pre-read this afternoon and you want to ask me to summarize it, what's the right move?" Correct answer: don't paste it. Wait until the developer laptop. The wrong answer doesn't disqualify the user from continuing — but it tells you to spend an extra minute on the rule before moving on.*

---

## Upgrade Your Terminal

*Ask the user what terminal they use. If iTerm2 or Ghostty, skip and move on. If Terminal.app, recommend iTerm2 — the user mentioned iTerm2 by name in a prior conversation with Anup, so default to that.*

iTerm2 is a feature-richer Mac terminal than the built-in Terminal.app — it has profiles, better search, and split-pane support that the user will rely on starting Session 1.3.

Install via Homebrew (Homebrew is the standard package manager for macOS — `brew install <thing>` is how most command-line tools get installed):

```
brew install --cask iterm2
```

(If Homebrew isn't installed: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` first.)

Open iTerm2, set as default terminal (iTerm2 menu → Make iTerm2 Default Term). Key shortcuts: **Cmd+D** vertical split, **Cmd+Shift+D** horizontal, **Cmd+T** new tab. The user will use the splits constantly starting Session 1.3.

---

## Install the cms-coverage MCP server

*This is the only MCP server the user needs in Week 1. It queries public CMS Medicare coverage policy — NCDs, LCDs, Federal Register coverage decisions, contractor jurisdictions. Everything it returns is already public, so it's safe on a personal laptop.*

In a terminal:

```
claude mcp add --scope user --transport http cms-coverage https://mcp.deepsense.ai/cms_coverage/mcp
```

This is the deepsense.ai-hosted MCP wrapper around the public CMS Coverage Database API. No authentication required. (Documented at <https://docs.mcp.deepsense.ai/guides/cms_coverage.html>.)

Verify it loaded:

```
claude
> /mcp
```

The user should see `cms-coverage` listed as connected. Try a quick test:

```
Use cms-coverage to search national coverage determinations for "continuous glucose monitor". Just give me the top 3 hits with their NCD numbers and dates.
```

The point of the test: the user sees Claude calling a real CMS API and getting back real, public Medicare policy. That's the foundation of half the workflows in this curriculum.

*Optional, defer if the user wants:* the `qmd` MCP server is useful once the user has a corpus of markdown notes to search across. The user doesn't have that yet. Skip until Session 1.6 or later.

---

## Project Organization

*Set up a single working directory for the curriculum. Personal-laptop posture means everything in this folder is public or synthetic — no exceptions.*

```
mkdir -p ~/cms-ai-training
cd ~/cms-ai-training
```

Create a `CLAUDE.md` at the root with the following content (Claude: write this file for the user, then have the user review and adjust):

```
# CMS AI Transformation Training

## Posture
- Personal laptop. Public and synthetic data ONLY.
- Never paste internal CMS material, real names, or non-public positions.
- See POLICY-personal-laptop.md (or wherever it's stored).

## Background
- Working on CMS AI transformation at HHS.
- Background in [the user fills in: policy, ops, engineering, etc.].
- Comfortable with: [the user fills in].
- New to: terminal-driven workflows, Claude Code, MCP servers.

## Goals for this curriculum
- Build a recurring leadership-ready policy briefing tool by Week 10.
- Be able to synthesize a coverage policy from public NCDs/LCDs in one session.
- Automate a weekly scan of new public CMS activity in a chosen specialty.

## Tools available on this machine
- cms-coverage MCP (public Medicare policy)
- pandoc, markitdown, marker-pdf (document round-trip — installed Session 1.2)
- Standard Python, Git

## Working style
- Peer-level technical explanation. No over-scaffolding.
- Surface the why, not just the how.
- When I propose something internal-sounding, redirect to a public/synthetic analogue.
```

*Tell the user:* every time the user opens a `claude` session in `~/cms-ai-training`, Claude reads this file first. It's how the assistant remembers who the user is and what the rules are.

---

## Brief Conversation

*Run this as a real conversation, not a form. The point is to learn enough about  the user to tailor Sessions 2-10. Keep it under 10 minutes.*

Ask:

1. What's their background — policy, ops, engineering, clinical, mixed? What does the user reach for first when handed a hard problem?
2. What does a "good week" look like for the user on CMS AI transformation work? What's the deliverable the user wishes was easier to produce?
3. How comfortable is the user in a terminal? Has the user used Git? Has the user written Python or another scripting language, even casually?
4. If they're an HHS colleague, what's the status on the CMS-issued developer laptop — applied, in process, weeks away, months away? This sets expectations for when the personal-laptop posture lifts. (For non-HHS readers, the personal-laptop posture is the steady state; the public-and-synthetic-only rule still keeps things clean.)
5. What kinds of *public* CMS activity does the user most want to be able to track and synthesize? Coverage policy, regulatory rulemaking, state-level Medicaid waivers, MACPAC/MEDPAC reports? Pick one — that becomes the running example for the rest of the curriculum.

*Based on their answers, write a 3-bullet "Suggested Session 1.2 Focus" at the bottom of the feedback file later. The tailoring matters — the curriculum is the same shape for everyone, but the public examples should hit closest to what the user will actually want to do.*

---

## Examples: What's Possible (All Public / Synthetic)

*Show the user a few concrete things the user could do today. Run one with the user — preferably tied to whatever public topic the user chose in question 5 above.*

**Synthesize a public coverage policy:**
> "Use cms-coverage to find the most recent NCD on [public topic the user picked]. Read it. Give me a one-page synthesis: what's covered, what's excluded, what changed from the prior version, and what questions a reasonable person would have."

**Compare two public coverage decisions:**
> "Pull NCDs X and Y. Lay out the differences in scope, evidence cited, and effective dates as a table."

**Read a Federal Register notice:**
> "Fetch the Federal Register notice at [public URL]. Summarize: what's the proposed rule, who does it affect, what's the comment period, and what are the three substantive questions CMS is asking the public to weigh in on."

**Draft a hypothetical synthesis memo:**
> "Imagine a senior leader has asked for a one-page memo on the public coverage posture for a class of cardiovascular monitoring devices. Use cms-coverage to gather material, then draft the memo. Make clear in the memo that this is a hypothetical synthesis exercise."

*Pick one and run it together. The "wow" moment in Week 1 is when the user sees Claude pull real Medicare policy from a real API and turn it into something readable in 30 seconds.*

---

## Wrapping Up Session 1.1

*Three concrete things for the user to try this week. Tailor to their answers above. Defaults if you need them:*

1. Run one cms-coverage query a day for five days, on five different public topics. Build the muscle memory of "ask Claude, get policy back, read it."
2. Update their CLAUDE.md as the user learns about themselves — what works, what doesn't, what tone the user wants. Five minutes maintenance now saves an hour of re-explaining later.
3. Read POLICY-personal-laptop.md once more before next session. Notice anything that felt unclear or that the user wants to push back on — bring it to Session 1.2.

**Feedback survey.**

*Claude: collect the user's answers in the chat first. Then build a prefilled URL by taking the **prefill template** below and substituting each `{PLACEHOLDER}` with the URL-encoded answer. Show the user the prefilled URL and have the user click Submit. If anything about prefill fails — wrong entry ID, encoding issue, anything — fall back to the **bare form URL** and have the user fill it out manually. The form is the only delivery channel; no email.*

**Bare form URL (manual-entry fallback — always works):**

<https://docs.google.com/forms/d/e/1FAIpQLSdhtAOFIWA5AfsujRwNNY-ZD0fAOQmhFeuoa9c2Ca_3g3b2xQ/viewform>

**Prefill template** (substitute `{PLACEHOLDER}` slots, URL-encode each value):

```
https://docs.google.com/forms/d/e/1FAIpQLSdhtAOFIWA5AfsujRwNNY-ZD0fAOQmhFeuoa9c2Ca_3g3b2xQ/viewform?usp=pp_url&emailAddress={EMAIL}&entry.1376243223={NAME}&entry.565468745={USEFULNESS_1_5}&entry.742913963={POSTURE_RULE}&entry.472729146={MCP_DEMO}&entry.629414245={ITERM_COMFORT_1_5}&entry.277214301={WORKFLOW_GOAL}&entry.1403936650={DEV_LAPTOP_STATUS}&entry.1260975051={CONFUSING}&entry.956990155={NEXT_SESSION_WISH}&entry.661371707={FREE_TEXT}
```

**Question → entry ID mapping:**

| Placeholder | Entry ID | Type | Required | Question |
|---|---|---|---|---|
| `{EMAIL}` | `emailAddress` | email | yes | Your email |
| `{NAME}` | `entry.1376243223` | short text | yes | Your name |
| `{USEFULNESS_1_5}` | `entry.565468745` | scale 1–5 | yes | Overall usefulness 1-5 |
| `{POSTURE_RULE}` | `entry.742913963` | paragraph | yes | Personal-laptop posture feedback |
| `{MCP_DEMO}` | `entry.472729146` | paragraph | yes | cms-coverage MCP demo reaction |
| `{ITERM_COMFORT_1_5}` | `entry.629414245` | scale 1–5 | yes | iTerm2 comfort 1-5 |
| `{WORKFLOW_GOAL}` | `entry.277214301` | paragraph | yes | Most-wanted workflow by Week 10 |
| `{DEV_LAPTOP_STATUS}` | `entry.1403936650` | short text | yes | Developer laptop status |
| `{CONFUSING}` | `entry.1260975051` | paragraph | no | What confused you most |
| `{NEXT_SESSION_WISH}` | `entry.956990155` | paragraph | no | What to cover next session |
| `{FREE_TEXT}` | `entry.661371707` | paragraph | no | Anything else for Anup |

The questions in the form mirror the conversational ones below — same content, structured submission:

1. On a 1–5 scale, how useful did this session feel?
2. Did the personal-laptop posture rule land cleanly, or does any part of it feel impractical?
3. The cms-coverage MCP demo — did it click? Or did the value feel theoretical?
4. How comfortable are you in iTerm2 right now? 1 (foreign) to 5 (second nature).
5. Of the example workflows, which one do you most want to be able to do fluidly by Week 10?
6. What's the status on your developer laptop?
7. What confused you most this session?
8. Anything you want me to cover in Session 1.2 that you didn't see here?
9. (Free-text catch-all) Anything Anup should hear that the structured questions didn't capture?

---

## Good to Know

**Personal Claude account, not CMS.** This curriculum runs entirely on a personal Claude subscription. No CMS auth, no commercial agreement. That's intentional — see POLICY.

**Pro vs Max.** Pro ($20/mo) is fine for the early sessions. By Session 1.4 (sub-agents), Max ($100/mo) starts to pay for itself — agent fan-outs eat tokens.

**`/fast`.** Type `/fast` in any session for faster Opus 4.6 output when full 4.7 is overkill.

**When Claude is wrong about policy.** Claude trained on a snapshot of public CMS material; the cms-coverage MCP is live. Always trust the MCP-returned text over Claude's recollection. If they disagree, the MCP wins.

**When in doubt about content posture, ask Anup.** A 30-second clarifying message is always cheaper than a misstep.
