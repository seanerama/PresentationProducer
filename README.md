# Presentation Prompt Framework

A prompt-based framework for capturing presentation ideas at the moment of inspiration — before they fade.

## The Problem

When you're deep in work and think "this would make a great slide," you're experiencing a moment of understanding. But by the time you context-switch to a presentation tool, the insight has already started to fade. The connection that made it click — the analogy, the example, the "aha" — slips into short-term memory and disappears.

This framework lets you capture those moments immediately, in whatever AI session you're already in, with enough context to produce presentation-ready content.

## How It Works

```
┌─────────────────┐
│ Vision Session  │  ← Explore and shape the presentation idea
└────────┬────────┘
         │ hands off to
         ▼
┌─────────────────┐       maintains       ┌───────────────────┐
│    Producer     │◀─────────────────────▶│  Portable Prompt  │
└────────┬────────┘                       └─────────┬─────────┘
         │                                          │
         │ ingests                                  │ referenced by
         ▼                                          ▼
┌─────────────────┐                       ┌───────────────────┐
│  si-*.md files  │◀──────────────────────│  Any AI Session   │
│  (slide-ideas)  │       generates       └───────────────────┘
└─────────────────┘

┌─────────────────┐       maintains       ┌─────────────────────┐
│    Producer     │◀─────────────────────▶│ Portable Brainstorm │
└────────┬────────┘                       └──────────┬──────────┘
         │                                           │
         │ ingests                                   │ referenced by
         ▼                                           ▼
┌─────────────────┐                       ┌───────────────────┐
│  bs-*.md files  │◀──────────────────────│  Any AI Session   │
│  (brainstorms)  │       generates       └───────────────────┘
└────────┬────────┘
         │ when ready
         ▼
┌─────────────────┐
│ Slide Engineer  │  → develops into si-*.md
└─────────────────┘
```

1. **Vision Session** — Use the Vision Assistant prompt to explore your presentation idea. Output: About, Audience, Initial Topics.

2. **Producer Setup** — The Producer creates this repo and drafts both the Portable Prompt and Portable Brainstorm based on the vision output.

3. **Capture Insights** — While working in any AI session, reference the Portable Prompt when you have a formed insight worth capturing. The AI generates a `si-[timestamp].md` file and pushes it to this repo.

4. **Explore Ideas** — When you have a half-formed thought, reference the Portable Brainstorm. The AI helps you explore and expand the idea, then generates a `bs-[timestamp].md` file.

5. **Production** — The Producer ingests slide-ideas and brainstorms. Slide-ideas go to production. Brainstorms are assessed — if ready, a Slide Engineer develops them into slide-ideas; if not, they inform future decisions.

## Components

| File | Purpose |
|------|---------|
| `prompts/vision-assistant.md` | Prompt for exploring and shaping the presentation idea |
| `prompts/producer.md` | Prompt for the Producer role (setup, ingestion, production) |
| `portable-prompt.md` | Lightweight context file — referenced by any AI session to capture formed insights |
| `portable-brainstorm.md` | Lightweight context file — referenced by any AI session to explore half-formed thoughts |
| `slide-ideas/si-*.md` | Captured insights waiting to be processed |
| `brainstorms/bs-*.md` | Explored thoughts waiting to be assessed |
| `slides/` | Produced slide content |

## Usage

### Starting a New Presentation

1. Open an AI session and paste the contents of `prompts/vision-assistant.md`
2. Describe your rough presentation idea
3. Work through the vision session to clarify direction
4. Hand the output to a Producer session (using `prompts/producer.md`)
5. Producer creates the repo and `portable-prompt.md`

### Capturing a Formed Insight

When you're in any AI session and have a clear insight ready to capture:

1. Describe what you want to capture
2. Reference the `portable-prompt.md` file (paste it in or point to it)
3. The AI generates a `si-[YYYYMMDD-HHMM].md` file
4. Push to the `slide-ideas/` directory with a short commit message

### Exploring a Half-Formed Thought

When you have an idea that needs development before it's ready to become a slide:

1. Describe the rough thought
2. Reference the `portable-brainstorm.md` file (paste it in or point to it)
3. The AI explores the idea with you — asking questions, offering angles, challenging assumptions
4. When sufficiently explored, the AI generates a `bs-[YYYYMMDD-HHMM].md` file
5. Push to the `brainstorms/` directory with commit message: "brainstorm: [short description]"

### Processing Slide-Ideas and Brainstorms

1. Open a Producer session
2. Review new `si-*.md` files in `slide-ideas/` — these go to production
3. Review new `bs-*.md` files in `brainstorms/`:
   - If ready → Spawn Slide Engineer to develop into a slide-idea
   - If not ready → File as context for future decisions
4. Producer updates `portable-prompt.md` and `portable-brainstorm.md` with topic tracking
5. Producer writes slides or delegates to specialized agents

## Slide-Idea Format

```markdown
# Slide Idea: [Short Title]

## Raw Insight
[Exactly what the user typed]

## User Comments
[Any additional context]

## Expanded Content

### What
[The concept/technique/idea]

### Why
[Why it matters / why it clicked]

### How
[How it works or how to apply it]

---

*Generated: [timestamp]*
*Source context: [where this came from]*
```

## Brainstorm Format

```markdown
# Brainstorm: [Short Title]

## Raw Thought
[Exactly what the user typed — the seed of the idea]

## Exploration
[The back-and-forth dialogue — key questions asked, angles explored, assumptions challenged]

## Summary

### Core Idea
[The central insight that emerged]

### Connections
[How this relates to existing topics in the presentation]

### Open Questions
[What still needs to be figured out]

### Potential
[Could this become a slide? A section? Background context only?]

---

*Generated: [timestamp]*
*Source context: [where this came from]*
```

## Portable Prompt Format

```markdown
# Portable Prompt: [Presentation Name]

## About
[1-2 sentences on what this presentation is about]

## Audience
[One-liner on who this is for]

## Topics Covered
| Topic | Slide Count |
|-------|-------------|
| tag   | count       |

## Output Instructions
[Instructions for generating slide-ideas]
```

## Portable Brainstorm Format

```markdown
# Portable Brainstorm: [Presentation Name]

## About
[1-2 sentences on what this presentation is about]

## Audience
[One-liner on who this is for]

## Topics Being Explored
| Topic | Status |
|-------|--------|
| [tag] | [exploring / covered / parked] |

## Output Instructions
[Instructions for brainstorming and generating bs-*.md files]
```

## Philosophy

This is a **prompt framework**, not a product. It's a set of prompts and conventions designed to work with any AI system. The goal is to reduce friction between having an insight and preserving it — capturing the bridge, not just the destination.
