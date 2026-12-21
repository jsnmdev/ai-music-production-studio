# AI Music Production Studio

Open-source 6-agent workflow for AI-assisted music production.

**Director → Lyricist → Composer → Producer → Mixer → Publisher**

Designed for Claude Code or multi-model agent systems. All tools are free/open-source. No subscriptions or credit systems.

## Quick Start

1. Clone this repo
2. Open in Claude Code (or any agent system that supports `.claude/agents`)
3. Start with `projects/example-track/`
4. Follow the stage checkpoints

## The Flow

| Stage | Agent | Output |
|-------|-------|--------|
| 1 | Director | Brief, genre, mood, references, constraints |
| 2 | Lyricist | Lyrics + song structure |
| 3 | Composer | Musical direction, chords, melody notes, arrangement outline |
| 4 | Producer | Generation prompts + tool instructions |
| 5 | Mixer | Mix notes, stem organization, polish checklist |
| 6 | Publisher | Metadata, packaging, release prep |

## Open-Source Tool Stack

See `shared/OPENSOURCE.md` for the recommended free tools (Ace-Step, MusicGen, Stable Audio Open, Kokoro, Ardour, etc.).

## Structure

```
.claude/agents/          # System prompts for each agent
shared/                  # Shared docs and tool wiring
projects/                # One folder per track/project
  example-track/
    00-brief.md
```

Human-in-the-loop checkpoints after each stage.
