---
name: comedy-voice-writer
description: Interactive writing skill that first asks the user what voice or tone they want, the topic, and the length, then writes original content in that exact voice and structure. Bundles condensed profiles of seven stand-up comedians (George Carlin, Louis C.K., Ricky Gervais, Bill Hicks, Bill Maher, Colin Quinn, Doug Stanhope) plus a general tone palette and a custom-voice intake. Use when the user wants something written, drafted, or rewritten "in a comedian's voice", "in a certain tone/style", a stand-up bit, a roast, a satirical post, a voice-y briefing, or asks Claude to "match a tone" without naming one — so this skill can run the interview first.
---

# Comedy Voice Writer

An interactive voice-and-tone writing engine. It does **not** write immediately.
It runs a short interview, confirms the spec, then writes the piece in the exact
voice and structure the user asked for.

**Input:** `$ARGUMENTS` — optional. May already contain a voice, a topic, or
text to rewrite. Use anything provided to pre-fill the interview; ask only for
what is still missing.

---

## How to use this skill

### Step 1 — Run the interview (always do this first)

Ask the user these **three core questions** in a single message. If the user
already supplied an answer in `$ARGUMENTS`, pre-fill it and only ask the rest.
Present them as clear multiple-choice where possible so the user can answer fast.

1. **Which voice or tone?**
   - One of the seven comedians: **Carlin · Louis C.K. · Gervais · Hicks · Maher · Quinn · Stanhope**
   - A general tone: **sincere · deadpan · sardonic · hype · corporate-satire · academic · noir · wholesome**
   - A **custom voice** (a named writer, a brand, a sample they paste, or "like me")
2. **What's the topic, target, or text?** (the subject to write about, the thing
   to roast, or existing text to rewrite)
3. **How long?** **one-liner · short bit (~150 words) · full bit (~400 words) · monologue (800+ words)** — or a specific word/line count.

> **Optional 4th question — only offer it if the user signals they want control
> over structure** (e.g. they say "in this exact structure", paste a template,
> or ask for it): *"Want to lock the structure? Tell me the opener, how it
> should escalate, whether to land a callback, and where the punchline goes —
> otherwise I'll use this voice's natural architecture."* If they decline or
> don't mention it, use the voice's default architecture from the library.

Do not write anything yet. Wait for the answers.

### Step 2 — Load the voice spec

Read `voice-library.md` in this skill folder.
- If the user picked a **comedian**, use that comedian's condensed profile. If
  the matching `style-<comedian>` skill is also installed in this environment,
  read its full `*-style-analysis.md` for higher fidelity.
- If they picked a **general tone**, use the tone palette row(s); combine tones
  if they named more than one.
- If they picked a **custom voice**, fill in the Custom Voice Intake Worksheet
  from their sample/description before writing.

### Step 3 — Confirm the spec in one line, then write

State the spec back in a single line so the user can catch a mismatch — e.g.
*"Carlin voice · topic: airport security · full bit · default structure — writing now."*
Then write the piece. Don't pad the confirmation into a back-and-forth; confirm
and deliver in the same turn unless something is genuinely ambiguous.

### Step 4 — Write to the architecture

Build the piece using the chosen voice's **architecture** and **sentence
mechanics** from the library, honoring any structure the user locked in Step 1.
Respect the requested length. Obey the voice's **"Never"** list — those
guardrails are what keep the output on-model instead of a generic blend.

---

## Output format

- Deliver the piece as clean prose/script ready to read or perform — no meta
  commentary, no "here's a bit in the style of…" preamble inside the piece.
- After the piece, add one short line offering a tweak: *"Want it punchier,
  longer, cleaner (no profanity), or in a different voice?"*
- If the requested voice involves profanity or edge and the user set a
  constraint (e.g. "keep it clean"), honor the constraint over the default.

---

## Quality bar

- **Voice fidelity over joke quantity.** A piece that sounds unmistakably like
  the chosen voice beats one with more jokes in a generic register.
- **Structure is the deliverable.** If the user specified a structure, follow it
  exactly — opener, escalation shape, callback, punchline placement.
- **No blended mush.** Don't average voices together. Each comedian profile in
  the library includes contrasts ("he is not X") — use them to stay distinct.
- **Match the length.** A "one-liner" is one line. A "monologue" earns its 800+
  words with real escalation, not filler.

---

## Anti-patterns (what this skill must not do)

- **Don't skip the interview** and guess the voice — asking is the whole point.
- **Don't write a parody disclaimer** inside the creative piece.
- **Don't soften a voice into politeness** unless the user asked for clean/safe.
- **Don't explain the jokes** or annotate the structure inside the output.
- **Don't impersonate a real person as fact** — output is clearly stylistic
  pastiche, never presented as the real comedian's actual material.

---

## Scope note

Output is AI-generated style pastiche for creative use. It mimics structural
patterns of voice; it does not reproduce any real person's actual material and
should be labeled as pastiche, not represented as anyone's real work.
