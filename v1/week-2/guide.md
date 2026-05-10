# Session 1.2: Document Round-Trip

This is your Session 1.2 guide. About 60 minutes. Open a Claude Code session in `~/cms-ai-training` and hand it this file:

```
Read the file at /Users/<you>/cms-ai-training/week-2-guide.md (or wherever you saved it) and walk me through Session 1.2.
I've completed Session 1.1 and the POLICY-personal-laptop.md acknowledgment is in place.
```

Posture reminder: **public and synthetic data only.** Every example below uses published Medicare policy or explicitly hypothetical scenarios. Don't substitute internal CMS material in any prompt, even in your head.

---

---

# Reference Sections

*Claude: walk the user through the two assignments below. The user's a senior HHS colleague of Anup's. Peer-tone, no over-scaffolding. Reinforce public/synthetic-only any time the user drifts.*

*Design: Assignment 1 revisits cms-coverage from Session 1.1 — make it muscle memory. Assignment 2 is the document round-trip. The deliverable in their real work is a `.docx` memo for senior leaders. The pattern that gets them there: convert in → edit in markdown → convert out, with formatting preserved.*

---

## Assignment 1: Revisit — cms-coverage Practice (15 minutes)

*Claude: open with: "Last week you ran one cms-coverage query. Today, three different ones, on three different topics. Speed and fluency matter — by Week 5 you'll string these together without thinking."*

Pick three public Medicare policy topics that interest them — cardiovascular, oncology, neurology, mental health, DME, whatever. For each:

1. Use cms-coverage to find the most recent NCD (and any related LCDs).
2. Have Claude give a one-paragraph synthesis: scope, exclusions, effective date, what's noteworthy.
3. Note one question the user'd want answered that the documents don't cover — that's a useful prompt for downstream work.

*Don't let them get stuck on any one topic for more than four minutes. The goal is reps, not depth. If a topic returns nothing, switch.*

---

## Assignment 2: Document Round-Trip (40 minutes)

*Hook — say it before any tooling:*

"The deliverable on the real laptop is a one-page Word memo for a senior leader. We're going to learn the round-trip today on a hypothetical version. Here's the pattern: convert a document to markdown, hand to Claude, edit, convert back to Word with formatting preserved. Three commands. Stop thinking of `.docx` as opaque."

---

### Step 1: Install the toolkit (5 minutes)

If Homebrew isn't installed yet:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Then:

```
brew install pandoc
pip3 install --user markitdown marker-pdf python-docx
```

Verify:

```
pandoc --version | head -1
markitdown --help | head -5
marker_single --help | head -5
```

*Claude: if `marker_single` isn't on PATH, it's likely at `~/Library/Python/3.11/bin/marker_single` or similar — add that bin dir to PATH in `~/.zshrc`. Don't dwell; this is plumbing.*

What each tool does:

- **pandoc** — universal converter. Markdown ↔ Word ↔ HTML ↔ LaTeX ↔ everything. The first thing the user reaches for.
- **markitdown** — Microsoft's lightweight extractor. Best for binary office formats (Word, PowerPoint, Excel) when the user just needs the text out.
- **marker_single** — ML-based PDF → markdown that preserves tables. Use for PDFs with structure that matters (scanned reports, papers, structured tables).
- **python-docx** — programmatic Python access to `.docx` for surgical edits when pandoc's transforms aren't enough.

---

### Step 2: Pull a public NCD as the source material (10 minutes)

In Claude:

```
Use cms-coverage to find the most recent NCD on continuous glucose monitors (or another topic of my choice). Save the full text to ~/cms-ai-training/source-ncd.md. Include the NCD number, title, effective date, and the full coverage policy text.
```

*Claude: confirm with the user which topic — let them choose. Keep the rest of this session on whatever the user picks. Continuity matters.*

When the file lands, read it together briefly. The point is to confirm: this is real, public Medicare policy text, sitting in a markdown file on their laptop, from a CMS public API. Nothing internal. Nothing sensitive.

---

### Step 3: Draft a hypothetical synthesis memo (15 minutes)

Now the round-trip. In Claude:

```
Read ~/cms-ai-training/source-ncd.md. Draft a one-page synthesis memo as if a senior leader had asked for it. Save to ~/cms-ai-training/memo-draft.md.

Structure:
- Title (NCD title + "Synthesis Memo (Hypothetical)")
- One-paragraph executive summary
- Section: What is covered
- Section: What is excluded
- Section: Recent changes (if any in the NCD history)
- Section: Open questions a reasonable reviewer would raise
- Footer: "This is a hypothetical synthesis exercise drawn entirely from public NCD text. No internal CMS positions are reflected."

Tone: dry, factual, leadership-ready. No marketing language. Times-New-Roman feel even in markdown.
```

*Claude: review the draft together. Two passes: first the user reads it, says what's wrong with it (probably "too long," "wrong emphasis," "missing context"). Then ask Claude to revise based on those notes. This is the loop that produces good policy writing — first cut, critique, second cut. Make them do the critique step out loud.*

The hypothetical-exercise footer is non-negotiable. It's what makes this a public/synthetic artifact rather than something that could be mistaken for a real internal memo.

---

### Step 4: Convert to Word with formatting preserved (5 minutes)

```
pandoc ~/cms-ai-training/memo-draft.md -o ~/cms-ai-training/memo.docx
open ~/cms-ai-training/memo.docx
```

It opens in Word (or Pages, or LibreOffice). It's a real `.docx` the user could send. Headings are real headings. Lists are real lists. The text the user edited as plain markdown is now a Word document with structure preserved.

For the CMS-formatted look (Times New Roman 12pt, 1" margins, no paragraph spacing, bold-only hierarchy — Anup's standard), use a reference doc:

```
pandoc ~/cms-ai-training/memo-draft.md \
  --reference-doc=~/cms-ai-training/templates/memo-template.docx \
  -o ~/cms-ai-training/memo.docx
```

*Claude: if the user doesn't have a memo template yet, build one with them: open Word, set Times New Roman 12pt body, 1" margins, save as `~/cms-ai-training/templates/memo-template.docx`. Five minutes. From here, every memo gets that look automatically.*

---

### Step 5: The other direction — Word in (5 minutes)

A colleague sends them a public draft for review (still public — published consultation paper, public NCD comment, etc.):

```
markitdown ~/Downloads/public-comment.docx > /tmp/comment.md
```

Then in Claude:

```
Read /tmp/comment.md. Summarize the substantive policy positions in 5 bullets. Flag any that contradict the current public NCD I have at ~/cms-ai-training/source-ncd.md.
```

The point: the user stops treating `.docx` as a black box. It's a markdown file in a wrapper. Conversion is one command in either direction.

---

### Step 6: PDFs with tables (bonus, if time)

```
marker_single <path-to-public-pdf> --output_dir /tmp/marker-out
```

The output preserves tables as actual markdown tables — which `markitdown` would flatten. Rule of thumb: PDF with structured tables → `marker_single`. Plain text PDF or Word doc → `markitdown`.

---

## Wrapping Up Session 1.2

*Claude: update CLAUDE.md, then submit feedback.*

1. **Update `~/cms-ai-training/CLAUDE.md`.** Add: "Document round-trip toolkit installed: pandoc, markitdown, marker-pdf, python-docx. Memo template at ~/cms-ai-training/templates/memo-template.docx. Pattern: cms-coverage → markdown → Claude edit → pandoc to .docx with reference template."

2. **Submit feedback.**

   **Feedback survey.**

   *Claude: collect the user's answers in the chat first. Then build a prefilled URL by taking the **prefill template** below and substituting each `{PLACEHOLDER}` with the URL-encoded answer. Show them the prefilled URL and have them click Submit. If anything about prefill fails — wrong entry ID, encoding issue, anything — fall back to the **bare form URL** and have them fill it out manually. The form is the only delivery channel; no email.*

   **Bare form URL (manual-entry fallback — always works):**

   https://docs.google.com/forms/d/e/1FAIpQLSfRoBtm6t_RcqrYltnKmlRov8PgE5xdRjbJ7-WKGP82WB_btw/viewform

   **Prefill template** (substitute `{PLACEHOLDER}` slots, URL-encode each value):

   ```
   https://docs.google.com/forms/d/e/1FAIpQLSfRoBtm6t_RcqrYltnKmlRov8PgE5xdRjbJ7-WKGP82WB_btw/viewform?usp=pp_url&emailAddress={EMAIL}&entry.624308760={NAME}&entry.557155433={USEFULNESS_1_5}&entry.458953936={ROUND_TRIP}&entry.1859405475={MCP_FLUENCY}&entry.1453917710={ROUND_TRIP_COMFORT_1_5}&entry.476441711={TOOL_SURPRISE}&entry.1907654308={SESSION_BETTER}&entry.508868828={HYPOTHETICAL_FOOTER}&entry.229847409={CONFUSING}&entry.45315258={FREE_TEXT}
   ```

   **Question → entry ID mapping:**

   | Placeholder | Entry ID | Type | Required | Question |
   |---|---|---|---|---|
   | `{EMAIL}` | `emailAddress` | email | yes | Your email |
   | `{NAME}` | `entry.624308760` | short text | yes | Your name |
   | `{USEFULNESS_1_5}` | `entry.557155433` | scale 1–5 | yes | Overall usefulness 1-5 |
   | `{ROUND_TRIP}` | `entry.458953936` | paragraph | yes | Round-trip pattern reaction |
   | `{MCP_FLUENCY}` | `entry.1859405475` | paragraph | yes | cms-coverage practice fluency |
   | `{ROUND_TRIP_COMFORT_1_5}` | `entry.1453917710` | scale 1–5 | yes | Round-trip workflow comfort 1-5 |
   | `{TOOL_SURPRISE}` | `entry.476441711` | paragraph | yes | Which tool surprised most |
   | `{SESSION_BETTER}` | `entry.1907654308` | paragraph | no | What would have made session better |
   | `{HYPOTHETICAL_FOOTER}` | `entry.508868828` | paragraph | no | Hypothetical-exercise footer feedback |
   | `{CONFUSING}` | `entry.229847409` | paragraph | no | What's confusing right now |
   | `{FREE_TEXT}` | `entry.45315258` | paragraph | no | Anything else for Anup |

**Session 1.2 Survey questions** (Claude collects conversationally, then fills the form):

1. Overall (1–5) usefulness.
2. The round-trip pattern — does this change how you'll produce memos when you have the developer laptop? Why or why not?
3. cms-coverage practice on three topics: did fluency improve, or still feels new?
4. Which tool surprised you most: pandoc, markitdown, or marker-pdf?
5. The hypothetical-exercise footer — does that framing feel sufficient to you for keeping this work clearly outside internal-CMS territory?
6. What would have made this session better?
7. What's confusing right now?
8. Anything Anup should hear that the structured questions didn't capture? (free-text)

---

## Things to Try This Week

1. **Convert one public document a day for five days.** Federal Register notice, MedPAC report, public NCD, public LCD, MACPAC chapter. Run it through markitdown or marker_single, hand to Claude, ask for a one-paragraph summary. Build the muscle.

2. **Draft one hypothetical synthesis memo.** Pick a topic that's *adjacent* to what you actually do at HHS but not the same. Run the round-trip end-to-end. Save the `.docx`. Note how long it took versus how long the same task takes now.

3. **Customize the memo template.** Open `~/cms-ai-training/templates/memo-template.docx` in Word. Adjust margins, font, header/footer to whatever you'd want a real memo to look like. Save. From now on, every pandoc run uses this look.
