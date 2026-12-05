# AI Content Production Pipeline

A semi-automated, agent-driven content production system run by an
independent creator in Japan — with an AI agent (Muse) as the
production partner.

Every day, the system researches trends, writes scripts, generates
video and images, runs quality checks, and publishes to TikTok,
YouTube and X. The human role is direction and final calls; the
agent does the production work.

> Status: in daily production use (not a demo or a concept).

## What it produces

| Lane | Format | Cadence |
| --- | --- | --- |
| "What-if" science videos | 60–70s narrated short anime | Daily |
| Baby × small-pet videos | 40s photoreal-style shorts | Daily |
| Grandma "what-if" stories | 60s+ narrated shorts | Daily |
| Mini-chef cooking clips | 30s, dialogue-free + BGM | Daily |
| Theme-park anime series | ≤60s episodes, 4-episode arcs | Daily |
| AI character accounts | Photo / 10s video posts on X | Daily |
| Product / affiliate posts | X + Threads, research-first | Daily |

All videos ship complete: narration (TTS) + BGM, full-motion clips
in every second, and an AI-content label where the platform
requires one.

## How it works

```mermaid
flowchart LR
    A[Trend & buzz research] --> B[Script writing]
    B --> C[Generation<br/>video / image / TTS / BGM]
    C --> D[QA checks]
    D --> E[Publish<br/>TikTok / YouTube / X API]
    E --> F[Analytics review]
    F --> A
```

1. **Research** — Daily trend scan across X, TikTok, YouTube and
   Threads. Before any product post, 5 same-genre posts are analysed
   for hook, product, rate, proper nouns/numbers, target and
   comment prompts.
2. **Script** — Fixed structural rules per lane (hook in the first
   1.2–1.5s, numbered consequences with real figures, loop-back
   ending that connects to the opening).
3. **Generation** — Multiple free generation routes are combined;
   output is produced in several labelled patterns for selection.
4. **QA** — Pre-delivery checks: duration, narration-to-picture
   alignment, clip distinctness, character consistency, and
   anatomy checks on generated stills.
5. **Publish** — Scheduled, with per-platform formatting. X posts
   go through the official X API; affiliate posts carry a `#PR`
   disclosure.
6. **Review** — Analytics screenshots are reviewed weekly and feed
   the next round of topics.

See [`docs/pipeline.md`](docs/pipeline.md) for the lane-by-lane
production rules summary.

## Repository contents

```
.
├── README.md            # This file
└── docs/
    └── pipeline.md      # Production rules and QA summary
```

The live system itself runs privately (it contains account
credentials, unpublished work and personal data). This repository
documents the architecture, the production rules and the results,
and is where reusable, sanitised pieces (skills, checklists,
prompts) will be published over time.

## Roadmap

- [ ] Publish the pre-delivery QA checklist as a standalone doc
- [ ] Publish sanitised agent "skill" files (research, scripting, QA)
- [ ] Add a public log of formats tested and what the data showed
- [ ] **Grok integration (planned)** — prototype Grok Build and the
      Grok API (text / image / video) inside this pipeline, compare
      against the current stack on real daily production, and post
      the results on X

## Links

- X (main): https://x.com/YasuoSuzukvg7f
- TikTok: https://www.tiktok.com/@yasuo_moshimo
- YouTube: https://www.youtube.com/@yasuo_moshimo

## About the author

Independent creator based in Japan. Building in public: affiliate
content, LINE stamp sets, digital guides, and a daily AI video
operation — all produced with an AI agent as the second pair of
hands.

## License

MIT — see the reusable documents in this repository. Produced
content (videos, images, stamp sets) remains © the author.
