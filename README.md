# synaptik

**An AI-maintained knowledge base that grows with you.**

Drop lecture PDFs, transcripts, and practice exams into `raw/`. Your AI compiles them into structured wiki pages, quizzes you, tracks your knowledge gaps, and compounds your understanding session over session.

![synaptik hero — raw PDFs on the left, compiled wiki pages on the right](assets/hero.png)

## Quickstart

1. [Use this template](../../generate) → clone your repo
2. Drop source files into `raw/<course>/` (e.g., `raw/biology/lecture1.pdf`)
3. Open in [Claude Code](https://claude.ai/download) → type `/ingest`

That's it. Your wiki builds itself.

## What you get

| You do | AI does |
|--------|---------|
| Drop files in `raw/` | `/ingest` → structured wiki pages with cross-links |
| Type `/quiz <topic>` | Exam-style questions, tracks what you get wrong |
| Type `/explain <topic>` | Ground-up explanation with diagrams |
| Review `/gaps` | Prioritized list of what to study next |

## Commands

| Command | What it does |
|---------|-------------|
| `/ingest <file>` | Process source material into wiki pages |
| `/quiz <topic>` | Active recall quiz with 3 modes: quick check, exam prep, gap attack |
| `/explain <topic>` | Deep explanation with visuals (5-element tutoring protocol) |
| `/practice <exam>` | Walk through a practice exam problem by problem |
| `/tutor` | Generate a personalized study plan |
| `/save` | File a useful answer back into the wiki |
| `/gaps` | Review your knowledge gap tracker |
| `/lint` | Wiki health check |
| `/status` | Session orientation |

## How it works

```
raw/                          wiki/
├── biology/                  ├── biology/
│   ├── lecture1.pdf    →     │   ├── cell_membrane.md
│   ├── lecture2.pdf    →     │   ├── action_potential.md
│   └── practice_exam.md      │   └── synaptic_transmission.md
└── history/                  ├── index.md      ← master catalog
    └── notes.md              ├── gaps.md       ← knowledge gap tracker
                              └── log.md        ← session history
```

Every wiki page includes:
- One-line definition + core explanation
- Cross-links to related concepts (`[[wikilinks]]`)
- Provenance tags (which source each fact came from)
- Confidence level (low/medium/high — updated by quiz performance)

![A compiled wiki page rendered in Obsidian, showing frontmatter, cross-links, and provenance tags](assets/compiled-page.png)

## Quiz yourself — and get caught when you're wrong

`/quiz` generates exam-style questions that require inference, not recall. When you miss one, the explanation walks you through it in plain English, with a diagram if it helps. Every miss becomes a tracked gap in `gaps.md` so next session starts where you left off.

![A /quiz session in Claude Code — question, wrong answer, full tutoring-style correction](assets/quiz-in-action.png)

![gaps.md showing a narrative gap entry — what struggled with, the mistake, the correct understanding](assets/gaps-tracker.png)

## View your wiki

**Obsidian** (recommended): Open the `wiki/` folder as a vault. Wikilinks, graph view, and search work natively.

**VS Code / Cursor**: Open the repo. Markdown preview works out of the box.

**Any markdown viewer**: The wiki is plain `.md` files — works everywhere.

## What can I study with this?

Anything. Course lectures, textbook chapters, research papers, YouTube transcripts, technical documentation. If it's text or PDF, drop it in `raw/` and `/ingest`.

See [synaptik-berkeley](https://github.com/fischerxz/synaptik-berkeley) for a working example with real university courses.

## Requirements

- [Claude Code](https://claude.ai/download) (CLI, desktop app, or web)
- Python 3.8+ (for wiki_guard.py — stdlib only, no pip install)
- No other dependencies

## Credit

Inspired by [Andrej Karpathy's "LLM wiki" gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — the idea of turning raw source material into a compiled, cross-linked personal knowledge base maintained by an LLM. Synaptik operationalizes that pattern as a repo you can clone, with slash commands, a gap tracker, and session continuity baked in.

## License

MIT
