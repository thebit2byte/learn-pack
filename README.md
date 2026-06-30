# Learn Pack

A Claude Code plugin that transforms any source — an article, paper, transcript, talk, book chapter, docs, or thread — into **one unified mastery document**.

Read it once and it works for every goal at the same time:

- **Teach** it to you from zero
- **Reference** it long-term
- **Refresh** it in minutes
- **Retain** it for weeks
- **Apply** it in practice
- **Reconstruct** the source without rereading

It always drives for the deepest understanding the source supports — from intuition up to expert nuance — without padding, repetition, or invented content.

## Usage

```
/learn-pack <pasted text>
/learn-pack https://example.com/article
/learn-pack this PDF
/learn-pack summarize this paper
```

The skill is explicit-invocation only — it never activates on its own.

## What you get

One document with six sections, each holding a different **kind** of knowledge (no information is restated at different lengths):

1. **The Big Picture** — the problem, the central idea, and a top-down mental model.
2. **Section-by-Section Mastery** — mirrors the source's exact section/subsection hierarchy, teaching each part (intuition → analogy → definition → example → expert nuance → misconception → recognition cue → link).
3. **How It All Connects** — concept graph, core principles, and tradeoffs.
4. **Putting It to Work** — operational playbook, decision frameworks, common mistakes.
5. **Beyond the Source** — clearly labeled commentary: limitations, gaps, open questions, what to study next.
6. **Lock It In** — flashcards, recognition drills, and a spaced-repetition recap.

## Design guarantees

- **Structure fidelity** — the source's sections and subsections are preserved exactly (titles, order, nesting). Layers wrap around them; they never replace them.
- **One fact, one home** — no summary-of-summaries, no duplicated explanations.
- **No fabrication** — claims, evidence, frameworks, and examples are never invented; assistant commentary is isolated to Section 5; interpretations are labeled.
- **Adaptive depth** — expands only until more detail stops adding understanding, retention, or usefulness.
- **Continuation-safe** — long sources stream with `[CONTINUED]` and resume exactly where they left off.

## Install

From Claude Code:

```
/plugin marketplace add dicarsmtz/learn-pack
/plugin install learn-pack@learn-pack
```

## Structure

```
learn-pack/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── commands/
│   └── learn-pack.md        # /learn-pack entrypoint
└── skills/
    └── learn-pack/
        └── SKILL.md         # full skill specification
```

## License

MIT — see [LICENSE](LICENSE).
