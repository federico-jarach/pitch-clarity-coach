# Pitch Clarity Coach

A Claude skill for early-stage founders who need clarity before they need a deck — and for anyone who needs to know what a VC actually sees when they open one.

Built on Guy Kawasaki's 10-slide framework. Runs as an interview-style coaching session that helps founders sharpen their idea, stress-test their narrative, and generate a clean pitch deck — before they ever talk to an investor.

**v2.0 adds VC First Impression Simulation** — a fast pattern scan that shows exactly what an investor sees when they open a deck cold.

---

## What it does

Most founders build decks before they have clarity. This skill inverts that.

It runs a structured conversation — part coaching session, part VC due diligence — that works through the 10 core components of any investable pitch: problem, solution, business model, secret sauce, market size, competition, go-to-market, team, projections, and the ask.

At the end, it generates a clean black-and-white HTML deck in Kawasaki style, populated with the founder's own words.

---

## The session flow

1. **Tone calibration** — founder picks a coaching style (Challenger, Mentor, Operator, or Storyteller)
2. **Mode selection** — blank canvas (starting fresh) or refine & challenge (existing materials: website, deck, one-pager)
3. **Silent classification** — Claude reads the founder's first sentence and invisibly calibrates for stage and industry. No dropdowns, no forms.
4. **Interview** — linear pass through all 10 topics, variable depth by slide weight
5. **ELI5 reframes** — when a founder goes in circles, Claude distills what it heard into the simplest possible version and offers a fork: try again or move forward
6. **Due diligence pass** — Claude switches to skeptical VC mode, flags red flags, contradictions, and missing pieces
7. **Narrative repair** — founder can revisit any weak areas
8. **VC First Impression** *(new)* — optional: before deck generation, Claude runs a 3-minute pattern scan to show how a cold investor will read the finished deck. Gaps can be fixed before the HTML is built.
9. **Deck generation** — clean B&W HTML deck, ready to share or export

---

## VC First Impression Simulation *(new in v2.0)*

A standalone mode — or an end-of-session add-on — that simulates how a VC reads a pitch deck in the first 3 minutes and 20 seconds.

**As standalone:** share a deck (PDF upload, DocSend or Google Slides link, or pasted content) and ask how a VC will read it. The skill skips the coaching interview entirely.

**As add-on:** at the end of any coaching session, before deck generation, the skill offers a preview of how the deck will land with a cold investor. Fixes can be incorporated before the HTML is built.

**Trigger phrases:** "how will VCs read this?", "simulate a VC reading my deck", "first impression", "stress test my deck", "what does a VC see in 3 minutes?", or any variation of wanting to see the deck through an investor's eyes.

**Output:**

```
⚡ FIRST IMPRESSION
One-sentence gut read — what the deck communicates before reading a word.

🧠 ELI5 TEST
Two sentences. Plain English. If it can't be written, that's the finding.

📊 THE 3-MINUTE SCAN
Five signals VCs check first, each with a 1–2 line verdict:
  1. Problem — real, urgent, validated?
  2. Market — obviously large, or needs explaining to seem big?
  3. Why Now — clear inflection point, or could this have started any time?
  4. Team — bios that justify confidence? Unfair advantage visible?
  5. Traction — best signal on the deck. Where on the ladder of proof?

✅ WHAT'S WORKING (2–3 things)

🚩 RED FLAGS / GAPS

❓ THE UNANSWERED QUESTION
The single thing a VC is still wondering that makes or breaks the meeting request.

📬 VERDICT
Yes / Probably / Needs more / No — one-line reason.
```

After the scan, the skill offers to roll into a full coaching session to work through the gaps.

---

## Adapts to stage and industry

The skill silently detects who it's talking to from the first sentence and adjusts accordingly. No extra questions asked.

### Stages

| Stage | Behavior |
|---|---|
| Early exploration | Generative, exploratory. Skips projections. Advisor lens, not VC skeptic. |
| Pre-seed | Default mode. Full linear interview, full due diligence. |
| Seed | Skips basics, goes deep on metrics, unit economics, and Series A narrative. |
| Growth (A+) | Institutional lens. Category creation, competitive dynamics, GTM efficiency. |

### Domains

| Domain | Key adaptations |
|---|---|
| B2B SaaS | Base behavior — no overlay needed |
| Marketplace | Two-sided questions throughout. GMV framing. Liquidity strategy. |
| Deep Tech / Hardware | Underlying Magic becomes the heaviest slide. Technical roadmap module added. |
| Biotech / Life Sciences | Regulatory pathway module added. Deck becomes 11 slides (only exception). |
| Consumer | Brand, retention, and habit loop emphasized. Engagement module added. |
| Fintech | Regulatory/compliance module. Distribution and trust-building focus. |
| Climate / Energy | Impact metrics module. Policy risk. Cost curve to grid parity. |

The deck visual — 10 slides, black and white, Playfair Display + Inter — stays consistent across all domains and stages. Only slide labels and content treatment shift.

---

## File structure

```
pitch-clarity-coach/
├── SKILL.md                          # Main orchestration — session flow and coaching rules
├── README.md                         # This file
├── references/
│   ├── slides.md                     # Question bank — all 10 slides with depth weights
│   ├── archetypes.md                 # Coaching style guide for each of the 4 personas
│   ├── stage-overlays.md             # How behavior shifts by funding stage
│   └── domain-overlays.md            # Industry-specific question and deck modifications
└── assets/
    └── deck-template.html            # B&W Kawasaki-style HTML deck template
```

---

## Design decisions

**Why Guy Kawasaki?** The 10/20/30 framework is the closest thing to a universal pitch standard. VCs across all domains recognize it. Using it as the skeleton means founders end up with a deck structure investors can parse immediately.

**Why interview-style, not a form?** Forms produce answers. Interviews produce clarity. The goal isn't to fill 10 boxes — it's to find the cracks in the narrative before an investor does.

**Why ELI5?** Jargon is where founders hide when they don't fully understand something yet. If you can't explain it to a smart 12-year-old, you're not ready to explain it to a partner meeting. The ELI5 reframe is a gift, not a challenge — Claude does the simplification work and offers it back.

**Why silent classification?** Every extra question at the start of a session is friction. The founder's first sentence contains everything needed to calibrate: stage signals, domain signals, vocabulary. The skill reads them and adapts invisibly. The founder just talks.

**Why the VC First Impression mode?** Most founders optimize for completeness — covering all 10 slides, answering every question. VCs don't read that way. They pattern-match in 3 minutes and decide whether the meeting is worth their time. The simulation surfaces the delta between "what the founder thinks they communicated" and "what a VC actually registers." That gap is where most decks lose meetings they could have won.

**Why HTML over PDF for the deck?** Renders immediately in the chat. No dependencies. Easy to share. Can be printed to PDF natively in any browser. Adding a PDF export step is trivial — starting with HTML keeps the skill lean.

---

## How to install

1. Download `pitch-clarity-coach.skill`
2. In Claude, go to **Settings → Skills**
3. Upload the `.skill` file

The skill will be available in any new conversation.

---

## Trigger phrases

The skill activates when a founder mentions:

- "help me work on my pitch"
- "I want to prepare for investor conversations"
- "Guy Kawasaki" / "10-slide deck" / "pitch deck"
- "let's do a founder interview"
- "help me clarify my startup idea"
- "I need to get my story straight before fundraising"
- "how will VCs read this?" *(triggers VC First Impression mode)*
- "stress test my deck" *(triggers VC First Impression mode)*
- "simulate a VC reading my deck" *(triggers VC First Impression mode)*

---

## Usage

**Starting from scratch:**
> "I'm building a marketplace for freelance robotics engineers and I want to prep before talking to investors."

**Refining existing materials:**
> "Here's our website copy — [paste]. We're heading into a seed round and I want to stress-test the narrative."

**With a specific coaching style:**
> "Can we do a pitch clarity session? I want you to be tough on me — challenger mode."

**VC First Impression (standalone):**
> "Here's our deck [attach PDF]. How will a VC read this?"

**VC First Impression (end of session):**
> Offered automatically before deck generation at the end of any coaching session.

---

## Changelog

### v2.0
- Added **VC First Impression Simulation** — standalone mode and end-of-session add-on
- Pattern scan covers the 5 signals VCs check in the first 3 minutes: Problem, Market, Why Now, Team, Traction
- Structured output: First Impression → ELI5 → Signal Scan → What's Working → Red Flags → Unanswered Question → Meeting Verdict
- Standalone mode accepts PDF uploads, DocSend/Google Slides URLs, or pasted content
- After the scan, founders can roll directly into a coaching session to fix what's weak

### v1.0
- Initial release
- Interview-style coaching session (Blank Canvas and Refine & Challenge modes)
- Four coaching archetypes: Challenger, Mentor, Operator, Storyteller
- Silent stage and domain classification with overlay system
- Narrative Audit due diligence pass with ELI5 test
- Optional HTML pitch deck generation (Guy Kawasaki 10-slide format)

---

## Built by

Federico Jarach — operations leader, ecosystem builder, and connector between Bay Area and European tech. Based in San Francisco.

If you use this and find it useful, open an issue or reach out. Always interested in how founders are using it and what's breaking.

---

## Contributing

Pull requests welcome. Especially interested in:

- New domain overlays (edtech, proptech, legaltech, defense tech)
- Additional coaching archetypes
- Deck template variants
- Translations / non-English founder support

---

## License

MIT
