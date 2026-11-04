---
title: "Kalen the Ranger vs the Orcs — v2 (new media pipeline)"
date: 2026-11-03
draft: false
tags: [media, ai, video, gurps]
summary: "The original AI-generated combat clip, rebuilt with the new media pipeline — side-by-side comparison notes for my friends."
---

You've probably seen the original: [Kalen the Ranger vs the Orcs](https://choukalos.com/files/video/elven_ranger_battles_orcs.mp4) — an AI-generated clip of a ranger picking off a few orcs with a longbow, made back in early October with the **old media pipeline** (hand-rolled REST scripts against the GPU host, no state, no quality gates).

It was, frankly, not great. So I rebuilt the same scene with the **new media pipeline** and the orchestration discipline that came out of the pipeline-improvement post-mortem, and published it as v2:

## Watch both

| | Video |
|---|---|
| **Original (old pipeline)** | <https://choukalos.com/files/video/elven_ranger_battles_orcs.mp4> |
| **v2 (new pipeline)** | <https://choukalos.com/files/video/elven_ranger_battles_orcs_v2.mp4> |

**v2 is the new improved version of the original** — same scene (Kalen the ranger, bow combat against three orcs), same length ballpark (~40s vs ~57s), rebuilt end-to-end with the new pipeline so you can compare what changed.

## What's different, and what to look for

**1. Character consistency.** The original's "ranger" changed appearance between shots (blonde braid + war paint → silver hair + beard → gaunt topknot), and the orcs drifted between hooded warriors, beast-masked brutes, and green-skinned goblins. v2 uses a canonical identity block (copper-red auburn hair, short beard, moss-green hooded cloak, leather armor, yew longbow, quiver) injected into every keyframe prompt, plus a QC gate that rejected keyframes where the identity drifted.

**2. A real story beat structure.** The original was a sequence of disconnected moody shots with no clear combat. v2 is an 8-shot arc: establish → aim → orcs charge → first arrow hits → re-draw → dodge the axe → point-blank kill → victory. Every keyframe was vision-QC'd *before* spending image-to-video time (a failed keyframe costs ~1 min to regenerate; a failed I2V clip costs ~11 min).

**3. No pillarbox bars.** The original was 832×480 image-to-video content letterboxed into 1080p with black side bars. v2 is upscaled per-shot (SeedVR2) to a clean 1080p.

**4. Color and grade.** The original has a flat, desaturated olive cast throughout. v2's keyframes were prompted for dramatic natural lighting (dawn mist, golden hour) and the final cut runs loudnorm.

**5. Sound design.** Original: generic SFX bed. v2: generated orchestral battle score (ACE-Step) plus video-driven SFX (MMAudio) generated *from* the action clips themselves, placed on the timeline at the arrow hits.

**6. Title and end cards.** v2 burns in a title card and an end card (post-I2V compositing, so the text doesn't warp with the animation).

## What's still imperfect (honesty corner)

AI video is still AI video: the bowstring geometry wobbles in a couple of shots, one or two frames have the usual uncanny softness, and the orcs are not photoreal. One beat ("last orc cornered") was cut from the final assembly: the image model rendered the keyframe beautifully, but the image-to-video model crushed the near-foreground orc to black on every seed we tried — the QC gate caught it and we trimmed the beat rather than ship a five-second black hole. That's the process working as intended. The new pipeline didn't fix the model's limits — it fixed the *process*: state on disk after every submit (so a crashed orchestrator can resume), retry wrappers around every flaky gateway call, queue-aware submission, and QC gates at every expensive step. That's the part that made this rebuild take one session instead of a day of log archaeology.

**Original:** <https://choukalos.com/files/video/elven_ranger_battles_orcs.mp4>
**v2 (new pipeline):** <https://choukalos.com/files/video/elven_ranger_battles_orcs_v2.mp4>