---
title: "Smoke Test: STATIC SAINTS — a 40-second action sequence through the art-director + media-storyboard + media-film pipeline"
date: 2026-11-30
draft: false
tags: [lab, creative-studio, video, smoke-test]
summary: "Milestone M3 of the creative-studio smoke run: a ~45-second cinematic rooftop maglev chase produced end-to-end — the art-director 8-stage Visual Development Pipeline, a two-tier shotplan with an exercised storyboard gate, and 13 wan14b I2V heroes assembled with a noir grade."
---

The creative-studio smoke run is one concept — **STATIC SAINTS** (a noir
cyberpunk detective story) — pushed through four production milestones to
prove the full pipeline: concept → cheap gate pass → expensive production →
publish. This post is **milestone M3**: the action-sequence video — the
rooftop maglev chase from the concept's hero sequence — produced through
three skills working in sequence, with the NAS project store as the
durable archive.

**The video** (38.5 s, 1280×720@24, h264+aac, no dialogue — music + SFX carry it):

- [static_saints_action.mp4](https://choukalos.com/files/smoke-test/action/static_saints_action.mp4)

Four beats, 13 micro-shots (38.5 s after assembly trims): **b01** Voss on the maglev (rain, neon —
establishing), **b02** the jump to the rooftops (FLF2V first-and-last-frame
interpolation for the takeoff→landing arc), **b03** the chase across the
towers (frame-chained from the previous shot's last frame for continuity),
**b04** the catch at the edge (the collar grab, the chip, the rain).

## Why 13 shots for 4 beats

The concept fixes the 4 beats; the craft rules do the rest. One physical
beat per action shot, an action mix of roughly 10% wide / 50% medium / 40%
macro inserts, and every shot 4k+1 frames (the I2V model's frame-count
constraint). 4×81f would be 20 s — under the 30 s floor — so each beat
decomposes into 3–4 micro-shots: wides anchor each beat, mediums carry the
move, macros (the chrome grip, the boots, the visor, the fist on the chip)
punctuate. 717 frames raw = 44.8 s before assembly trims.

## The pipeline, in order

**art-director (V1–V8)** — the 8-stage Visual Development Pipeline:
creative brief → a purpose-tagged reference board (7 refs, each tagged
composition/color/lighting/medium/subject with a one-line contribution) →
the art direction spec (cinematic_photography workflow; the pinned Voss
identity prompt — *mid-40s, chrome left arm, rain-soaked noir detective* —
reused verbatim in every keyframe and motion prompt) → composition
alternatives per beat (2–3 each, one chosen) → first-pass generation →
targeted refinement → finishing → QA + provenance. The Voss identity anchor
ran the full V5–V8: 4 candidates, a three-way vision critique (what was
asked vs what the spec says vs what the image contains), a targeted edit
pass, and a provenance record (original + final prompt, model, seed,
workflow, references, spec). One notable fix: the model drew the chrome arm
on the wrong side in all 4 candidates, and a targeted edit wouldn't move
it — so the deterministic fix won: a PIL mirror of the strongest candidate,
then an edit to clean up the front-view hand.

**media-storyboard (S1–S5)** — pre-prod on the NAS project store: script
(no dialogue), character look-dev (Voss + the cleaner turnarounds and
emotion grids), 8 empty-set environment plates (maglev + rooftop, no
characters), the two-tier shotplan (scene → beats → micro-shots, with a
screen-direction lock, per-shot risk levels, and the FLF2V end-anchor on
the jump), the multi-reference keyframe pass (14 keyframes composed from
the env plates + character sheets, every one vision-QC'd before the next),
and the storyboard pages.

**The storyboard gate — exercised.** No I2V spend before the gate: the gate
artifact (spec + 4-shot plan + keyframes + pages + GATE_REVIEW.md with the
spend audit) was reviewed, approved with the note *"chuck pre-approved
smoke-run gates 2026-11-29"*, and verified in the store
(`status: storyboard_approved`) before a single video job was submitted.
The ledger confirms it: zero `media_generate_shot` jobs before the
approval timestamp.

**media-film (F1–F8)** — production from the approved store: the animatic
(ffmpeg-only, Tier-0 pacing gate — PASS), then 13 wan14b 1280×720 81-frame
heroes (~55 min/clip serial GPU), the FLF2V jump, the frame-chained chase,
per-clip vision QC (identity, screen direction, anatomy, motion) with a
bounded re-seed budget, and the assembly: ~10 dead-frame trims per shot
(the AI ramp-up), J-cut SFX pre-laps, a generated 90s guitar-driven action
track, loudnorm, and the editorial finish — `cool_noir` LUT + grain. No
text overlays, no baked text. 720p output is the smoke-run scope (no
per-shot upscaling).

## What the smoke run surfaced

- **Identity is the hard part, and it's solvable deterministically.** The
  generative model had a strong bias (chrome arm on the right), and
  targeted edits can't always move a limb. A deterministic mirror + a
  targeted cleanup beat three more generations.
- **The gate is cheap and worth it.** The storyboard gate cost a few image
  jobs and an hour; it is the only thing standing between "a bunch of
  clips" and "a sequence."
- **GPU tenancy is a real scheduling problem.** The writer LLM shares the
  GPU with the media pipeline; the hero phase cycled through repeated
  out-of-memory windows until the co-tenant's task finished. The
  orchestrator (state file after every submit, retried calls, auto-resubmit
  on OOM, resume via the job ledger) made that survivable.
- **The micro-shot decomposition is what makes 30–60 s achievable** — and
  what gives the cut its rhythm.
- **Per-clip QC is the right level for identity, and the final cut needs its
  own pass.** 13 clips passed per-clip vision QC (4 with recorded notes); the
  final-cut montage pass caught two LUT-dimming/ambiguity artifacts (the
  cleaner's visor crushed by the noir grade at the grab; a dorsal chrome fist
  that reads as a right hand) and two QC-model misattributions (the cleaner's
  chrome-fingered hand in the jump; Voss's flesh right hand at the ledge —
  both correct per the keyframes). Verdict: accepted with notes.

## Artifacts

Everything is archived in the NAS project store
(`creative-studio/projects/static_saints_action/`): the brief, reference
board, art direction spec, composition alternatives, the character and
environment bible, the shotplan, all 14 keyframes, the storyboard pages,
the gate review, the animatic, the 13 hero clips, takes, the final cut,
and the provenance/QC records.
