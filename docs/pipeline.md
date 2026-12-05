# Pipeline — production rules summary

Public summary of the rules the daily system runs on.
(Full internal rulebook is private; this is the shareable version.)

## Global rules

- Every video ships **complete**: narration (TTS) + BGM.
  Silent versions are rejected. (Exception: the dialogue-free
  mini-chef lane, which is BGM-only by design.)
- **Full motion, every second.** No stills, no Ken Burns
  zoom/pan fillers. Runtime is built from ~10s generated clips:
  70s = 7 clips, 40s = 4 clips, 30s = 3 clips.
- **Hook in 1.2–1.5s**, and the ending loops back to the opening
  so the video repeats cleanly.
- Realistic AI people/scenes carry the platform **AI label**.
- Child safety: no minors in dangerous situations (no children
  with wild animals, heights, water, vehicles or falls).
  Baby × animal content is indoor, gentle small pets, adult nearby.

## Lane rules

### What-if science (60–70s)
- Short-anime story format with a protagonist.
- At least **5 numbered consequences**, each carrying a real
  number or fact (checked against sources before scripting).

### Baby × animal (40s)
- Photoreal style, indoor, gentle small pets only.

### Grandma what-if (60s+)
- Photoreal style, played for comedy.

### Theme-park series (≤60s episodes)
- One famous scene = one attraction: entrance signage, ride POV,
  park-style intro narration.
- 4-episode arcs per franchise; characters in photoreal
  live-action styling with original-accurate hair/costumes.

### Product / affiliate posts
- Research first: 5 same-genre posts analysed on 6 points
  (hook, product, rate, proper nouns/numbers, target,
  comment prompt) before writing.
- Discount/coupon information goes in the **first 3 seconds**
  of sale-period videos.
- `#PR` disclosure on affiliate posts.

## QA checklist (pre-delivery)

- [ ] Duration matches the lane spec
- [ ] Narration and picture align beat by beat
- [ ] Every clip is distinct, moving footage (no reused stills)
- [ ] Character face/identity consistent across clips
- [ ] Generated stills pass an anatomy check (hands, arms, eyes)
- [ ] AI label / disclosure set correctly for the platform
- [ ] Caption, hashtags (3–5) and links checked before posting
