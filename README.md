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
```

1. **Vision Session** — Use the Vision Assistant prompt to explore your presentation idea. Output: About, Audience, Initial Topics.

2. **Producer Setup** — The Producer creates this repo and drafts the Portable Prompt based on the vision output.

3. **Capture Insights** — While working in any AI session, reference the Portable Prompt when you have an insight worth capturing. The AI generates a `si-[timestamp].md` file and pushes it to this repo.

4. **Production** — The Producer ingests slide-ideas, updates topic tracking, and either writes slides directly or delegates to specialized agents (writers, visual creators, etc.).

## Components

| File | Purpose |
|------|---------|
| `prompts/vision-assistant.md` | Prompt for exploring and shaping the presentation idea |
| `prompts/producer.md` | Prompt for the Producer role (setup, ingestion, production) |
| `portable-prompt.md` | Lightweight context file — referenced by any AI session to capture insights |
| `slide-ideas/si-*.md` | Captured insights waiting to be processed |
| `slides/` | Produced slide content |

## Usage

### Starting a New Presentation

1. Open an AI session and paste the contents of `prompts/vision-assistant.md`
2. Describe your rough presentation idea
3. Work through the vision session to clarify direction
4. Hand the output to a Producer session (using `prompts/producer.md`)
5. Producer creates the repo and `portable-prompt.md`

### Capturing an Insight

When you're in any AI session and want to capture something for the presentation:

1. Describe what you want to capture
2. Reference the `portable-prompt.md` file (paste it in or point to it)
3. The AI generates a `si-[YYYYMMDD-HHMM].md` file
4. Push to the `slide-ideas/` directory with a short commit message

### Processing Slide-Ideas

1. Open a Producer session
2. Review new `si-*.md` files in `slide-ideas/`
3. Producer updates `portable-prompt.md` with new topic tags
4. Producer writes slides or delegates to specialized agents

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

## Philosophy

This is a **prompt framework**, not a product. It's a set of prompts and conventions designed to work with any AI system. The goal is to reduce friction between having an insight and preserving it — capturing the bridge, not just the destination.
