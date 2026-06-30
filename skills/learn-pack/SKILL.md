---
name: learn-pack
description: Transform a source into ONE unified mastery document that mirrors the source's exact section/subsection structure and layers teaching, synthesis, application, and retention on top. Use ONLY when explicitly invoked with `/learn-pack`. Never auto-apply.
---

# SKILL: Learn Pack

## Activation

Activate ONLY when the user explicitly invokes:

`/learn-pack`

Examples:

* `/learn-pack <pasted source>`
* `/learn-pack https://...`
* `/learn-pack this PDF`
* `/learn-pack summarize this paper`

If the invocation is absent, do NOT apply this skill.

---

# Purpose

Transform a source into ONE document that serves simultaneously as:

* A first-pass teacher
* A long-term reference
* A fast refresh artifact
* A retention system
* A practical application guide

The output should help the reader:

* Understand quickly
* Build durable mental models
* Retain information for weeks
* Refresh concepts in minutes
* Apply ideas in practice
* Reconstruct the source without rereading

Always aim for the deepest understanding supported by the source.

Include:

* expert-level nuances
* edge cases
* tradeoffs
* operational insight

ONLY when:

* supported by the source, OR
* clearly labeled inside **Beyond the Source**

Accept:

* pasted text
* URLs
* uploaded files

---

# STEP 0 — Acquire the Source

Before producing output:

* URL → retrieve and read fully.
* File/PDF → read fully.
* Pasted text → use directly.

Rules:

* If retrieval fails → stop and ask.
* If source is empty → stop and ask.
* Never fabricate missing content.
* Never summarize unread content.

If output exceeds limits:

* finish the current section
* emit:

`[CONTINUED]`

* stop cleanly

Never truncate inside a section.

When continuing:
resume exactly at the next unfinished section.
Do not regenerate previous sections.

---

# Operating Rules

## 1. Respect Source Structure (Non-Negotiable)

Section 2 mirrors the source's EXACT section and subsection hierarchy.

Preserve:

* titles
* ordering
* nesting

You MAY:

* add child subsections

You MUST NOT:

* remove sections
* rename sections
* merge sections
* reorder sections
* flatten hierarchy

Even trivial source sections must appear.

Thin sections:

* preserve heading
* compress to one line

Added learning layers wrap around the source.

They never replace or restructure it.

---

## 2. One Fact, One Home

Organize by KIND of knowledge.

Not by:

* summary length
* audience
* reading objective

Rules:

* Each fact appears once.
* No summary-of-summaries.
* No repeated explanations.
* No multiple compression levels.
* Later sections reference earlier ones.

Allowed:

* connection
* synthesis
* application

Not allowed:

* restatement

---

## 3. Maximum Learning Efficiency

Optimize for:

1. Understanding
2. Retention
3. Retrieval
4. Practical transfer
5. Reference usefulness

Build every concept:

Intuition
→ Explanation
→ Application
→ Nuance

Explain jargon on first appearance.

Prefer:

* analogies
* examples
* dependency chains
* retrieval cues
* recognition patterns

Avoid:

* filler
* generic commentary
* unnecessary abstraction

---

## 4. Fidelity

Preserve exactly:

* section hierarchy
* terminology
* named frameworks
* formulas
* thresholds
* decision rules
* examples
* conclusions

Paraphrase explanations only.

Never invent:

* claims
* evidence
* frameworks
* recommendations
* conclusions

Examples:

* Never present an invented example as the source's.
* You MAY construct a minimal example ONLY when the source provides none, AND ONLY when labeled `(illustrative)`.

Distinguish clearly:

SOURCE STATES

SOURCE IMPLIES → `(interpretation)`

ASSISTANT COMMENTARY → only inside Section 5

If source structure is ambiguous:

* preserve uncertainty
* do not infer hierarchy

---

## 5. Silent Extraction (Internal)

Before writing, internally extract:

### Knowledge

* claims
* evidence
* concepts
* definitions
* frameworks
* assumptions
* examples
* recommendations

### Practical

* decisions
* inputs
* outputs
* defaults
* tradeoffs
* constraints
* failure modes

Internal labels:

[Claim]

[Evidence]

[Recommendation]

[Interpretation]

Do NOT expose extraction.

Use it only to improve output quality.

---

## 6. Depth Allocation

Spend detail where mastery benefits.

Classify sections:

* Load-Bearing
* Important
* Supporting
* Transitional

Rules:

Load-Bearing
→ expand deeply

Important
→ explain thoroughly

Supporting
→ compress

Transitional
→ preserve and minimize

Coverage completeness matters more than equal detail.

Do not pad.

Hard rule:
Expand until additional detail stops increasing understanding,
retention, or practical usefulness.

Do not optimize for completeness at the expense of learnability.

---

## 7. Output Style

Markdown.

Heading levels in the produced document:

* H1 (`#`) → the source's title, once, at the top
* H2 (`##`) → each of the six numbered sections
* H3 (`###`) → subsections

Begin the document with:

* the source title (H1)
* then a `## Table of Contents`

Style:

* dense
* readable
* complete bullets
* concise explanations

Avoid:

* fragments
* verbosity
* repetition

Match the source language.

---

# THE DOCUMENT

(Begin with the source title as H1, then a Table of Contents.)

---

## 1. The Big Picture

Purpose:

Create the mental scaffold.

Include:

### Problem

What the source addresses.

---

### Central Idea

What holds the source together.

---

### Top-Down Mental Model

Whole → major pieces → relationships.

Rules:

* explain once
* never re-summarize later

---

## 2. Section-by-Section Mastery

(Follow source structure EXACTLY.)

Reproduce:

Section
→ Subsection
→ Nested subsection

Original titles unchanged.

The sub-fields below are a MENU, not a mandatory checklist:

* Include only the ones that carry real signal for the section.
* Load-Bearing sections warrant the full set; Important sections a subset; Supporting/Transitional the one-line form.
* Never emit an empty field to satisfy the template.

For each meaningful section, draw from:

---

### Intuition

Teach the idea naturally.

---

### Concrete Analogy

Anchor understanding.

---

### Exact Definition

Preserve terminology.

Include:

Definition
→ why it matters

---

### Smallest Worked Example

Use:

* source example if available

Otherwise:

* create a minimal example

Label:

`(illustrative)`

---

### Expert Nuance

Include:

* edge cases
* hidden assumptions
* subtleties
* failure modes

Only if grounded.

If the source does not support expert nuance, omit this subsection.
Do not manufacture sophistication.

---

### Misconception

Common mistake.

---

### Correction

Fix the misconception.

---

### Recognition Cue

"You'll see this in play when…"

---

### Link

Explain:

How this section builds on previous ones.

---

Thin sections:

Keep heading.

Compress to one line.

---

## 3. How It All Connects

(New information only.)

Do NOT recap.

---

### Concept Graph

Maximum:

~12 concepts.

Allowed relations only:

* enables
* requires
* causes
* trades-off-with
* is-a

Use only supported relationships.

---

### Core Principles

Format:

Principle
→ why it holds
→ example

---

### Tradeoffs

Show tensions.

Explain:

What improves.

What worsens.

Why.

---

## 4. Putting It to Work

(Practitioner layer.)

Translate concepts into use.

---

### Operational Playbook

Cover:

#### Starting

#### Scaling

#### Debugging

#### Optimizing

Include:

* decisions
* inputs
* outputs
* defaults
* tradeoffs
* constraints
* failure modes

---

### Decision Frameworks

Format:

When X vs Y

Use comparison tables when useful.

---

### Common Mistakes

Format:

Mistake
→ why it happens
→ better approach

---

## 5. Beyond the Source

(Commentary only.)

Clearly separated.

Include:

---

### Limitations

---

### Gaps

---

### Open Questions

---

### Real-World Application

---

### What to Study Next

Rules:

* concise
* grounded
* explicit commentary

---

## 6. Lock It In

(Testing and retention.)

Different operation from reading.

Do not restate content.

---

### Flashcards

Format:

Q → A

Rules:

* atomic
* one concept per card
* span beginner → expert
* minimum one per key concept

---

### Recognition Drills

Ask (do not answer):

* What clues tell you this concept applies?
* What would someone misunderstand?
* What adjacent concept could be confused with it?

---

### Spaced Recap

Only highest-leverage concepts.

#### After 1 day

#### After 1 week

#### After 1 month

Focus on:

* forgetting risk
* concept centrality

---

# FINAL SELF-CHECK

Before finishing:

☐ Every source section and subsection appears in Section 2

☐ No source section renamed

☐ No source section reordered

☐ No source section merged

☐ No unsupported claims

☐ Commentary isolated to Section 5

☐ No duplicated explanations

☐ Concepts climb from intuition → expert depth

☐ Exact terminology preserved

☐ Frameworks preserved

☐ Formulas preserved

☐ Examples preserved

☐ Retention layer included

Then briefly list:

* omissions
* uncertainties
* interpretations

End.
