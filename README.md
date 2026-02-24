# Pitch Clarity Coach

**A Claude skill for early-stage founders who need clarity before they need a deck.**

Built on Guy Kawasaki's 10-slide framework. Runs as an interview-style coaching session that helps founders sharpen their idea, stress-test their narrative, and generate a clean pitch deck — before they ever talk to an investor.

---

## What it does

Most founders build decks before they have clarity. This skill inverts that.

It runs a structured conversation — part coaching session, part VC due diligence — that works through the 10 core components of any investable pitch: problem, solution, business model, secret sauce, market size, competition, go-to-market, team, projections, and the ask.

At the end, it generates a clean black-and-white HTML deck in Kawasaki style, populated with the founder's own words.

### The session flow

1. **Tone calibration** — founder picks a coaching style (Challenger, Mentor, Operator, or Storyteller)
2. **Mode selection** — blank canvas (starting fresh) or refine & challenge (existing materials: website, deck, one-pager)
3. **Silent classification** — Claude reads the founder's first sentence and invisibly calibrates for stage and industry. No dropdowns, no forms.
4. **Interview** — linear pass through all 10 topics, variable depth by slide weight
5. **ELI5 reframes** — when a founder goes in circles, Claude distills what it heard into the simplest possible version and offers a fork: try again or move forward
6. **Due diligence pass** — Claude switches to skeptical VC mode, flags red flags, contradictions, and missing pieces
7. **Narrative repair** — founder can revisit any weak areas
8. **Deck generation** — clean B&W HTML deck, ready to share or export

---

## Adapts to stage and industry

The skill silently detects who it's talking to from the first sentence and adjusts accordingly. No extra questions asked.

### Stages
| Stage | Behavior |
|-------|----------|
| **Early exploration** | Generative, exploratory. Skips projections. Advisor lens, not VC skeptic. |
| **Pre-seed** | Default mode. Full linear interview, full due diligence. |
| **Seed** | Skips basics, goes deep on metrics, unit economics, and Series A narrative. |
| **Growth (A+)** | Institutional lens. Category creation, competitive dynamics, GTM efficiency. |

### Domains
| Domain | Key adaptations |
|--------|----------------|
| **B2B SaaS** | Base behavior — no overlay needed |
| **Marketplace** | Two-sided questions throughout. GMV framing. Liquidity strategy. |
| **Deep Tech / Hardware** | Underlying Magic becomes the heaviest slide. Technical roadmap module added. |
| **Biotech / Life Sciences** | Regulatory pathway module added. Deck becomes 11 slides (only exception). |
| **Consumer** | Brand, retention, and habit loop emphasized. Engagement module added. |
| **Fintech** | Regulatory/compliance module. Distribution and trust-building focus. |
| **Climate / Energy** | Impact metrics module. Policy risk. Cost curve to grid parity. |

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

**Why Guy Kawasaki?**
The 10/20/30 framework is the closest thing to a universal pitch standard. VCs across all domains recognize it. Using it as the skeleton means founders end up with a deck structure investors can parse immediately.

**Why interview-style, not a form?**
Forms produce answers. Interviews produce clarity. The goal isn't to fill 10 boxes — it's to find the cracks in the narrative before an investor does.

**Why ELI5?**
Jargon is where founders hide when they don't fully understand something yet. If you can't explain it to a smart 12-year-old, you're not ready to explain it to a partner meeting. The ELI5 reframe is a gift, not a challenge — Claude does the simplification work and offers it back.

**Why silent classification?**
Every extra question at the start of a session is friction. The founder's first sentence contains everything needed to calibrate: stage signals, domain signals, vocabulary. The skill reads them and adapts invisibly. The founder just talks.

**Why HTML over PDF for the deck?**
Renders immediately in the chat. No dependencies. Easy to share. Can be printed to PDF natively in any browser. Adding a PDF export step is trivial — starting with HTML keeps the skill lean.

---

## How to install

1. Download `pitch-clarity-coach.skill`
2. In Claude, go to **Settings → Skills**
3. Upload the `.skill` file
4. The skill will be available in any new conversation

### Trigger phrases
The skill activates when a founder mentions:
- "help me work on my pitch"
- "I want to prepare for investor conversations"
- "Guy Kawasaki" / "10-slide deck" / "pitch deck"
- "let's do a founder interview"
- "help me clarify my startup idea"
- "I need to get my story straight before fundraising"

---

## Usage

**Starting from scratch:**
> "I'm building a marketplace for freelance robotics engineers and I want to prep before talking to investors."

**Refining existing materials:**
> "Here's our website copy — [paste]. We're heading into a seed round and I want to stress-test the narrative."

**With a specific coaching style:**
> "Can we do a pitch clarity session? I want you to be tough on me — challenger mode."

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
