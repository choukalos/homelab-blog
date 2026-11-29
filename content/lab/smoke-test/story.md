---
title: "Smoke Test: STATIC SAINTS — a short story through the story-studio pipeline"
date: 2026-11-29
draft: false
tags: [lab, creative-studio, story, smoke-test]
summary: "Milestone M2 of the creative-studio smoke run: a ~2.1k-word noir cyberpunk short story produced end-to-end through the 11-stage story-studio pipeline — bibles, machine-checked scene specs, an exercised outline gate, independent critique, and a clean continuity report."
---

The creative-studio smoke run is one concept — **STATIC SAINTS** (a noir
cyberpunk detective story) — pushed through four production milestones to
prove the full pipeline: concept → cheap gate pass → expensive production →
publish. This post is **milestone M2**: the short story, produced through the
**story-studio** 11-stage pipeline with the NAS project store as the
durable archive.

## What was built

A ~2,100-word first-person noir short story set in **Halloway**, a
rain-drowned vertical megacity where memories are the contraband: a
burned-out street detective with a blacked-out past takes a case to recover
a stolen memory chip — and discovers the memory is his own. The twist and
the noir ending are fixed by the approved concept brief; the three action
beats (the bar fight at The Static, the rooftop maglev chase, the
cathedral heist) are shared canon with the sibling milestones (the comic,
the video, the album).

**Published files** (verified HTTP 200, sizes match):

- [The story](https://choukalos.com/files/smoke-test/story/static-saints.md)
- [The story bible](https://choukalos.com/files/smoke-test/story/story-bible.md) (world rules, the canon knowledge ledger, characters, locations, relationships, timeline, threads)
- [The continuity report](https://choukalos.com/files/smoke-test/story/continuity-report.md) (verdict: CLEAN)

## How the pipeline ran

The story-studio pipeline is 11 stages, each with an artifact, a
responsible model, and a quality gate. The key rules: **stages, not
prompts** (every stage consumes the previous stage's artifact), **writer ≠
critic** (matrix-copywriter writes, a coder-family model critiques — the
writer never judges its own work), and **the machine checks what the
machine can check** (a deterministic validator enforces scene-spec
structure, canon referential integrity, the per-character knowledge
ledger, and open-thread tracking).

| Stage | Artifact | Result |
|---|---|---|
| S1–S2 | concept portfolio + selection | STATIC SAINTS (concept gate approved 2026-11-29) |
| S3 | story blueprint | first-person noir, 3 acts, fixed ending |
| S4 | world + character bibles | Halloway rules, 6 characters, 16-fact knowledge ledger |
| S5 | master plot outline | 12 beats, foreshadowing→payoff map, word budgets |
| S6 | scene architecture | 12 machine-checkable scene specs — **validator: 141 checks, 0 errors** |
| — | **outline gate** | exercised: gate review written, approval recorded (chuck's 2026-11-29 smoke-run pre-approval) |
| S7 | draft | v1, 2,470 words (writer: matrix-copywriter) |
| S8 | independent critique | coder-family critic: 2 blockers, 3 majors, 2 minors |
| S9 | revision | v2, 2,161 words (all blockers/majors applied) |
| S10 | continuity QA | validator clean + critic pass — **CLEAN** |
| S11 | production handoff | handoff doc with the shared action-beat canon for M1/M3/M4 |

### The interesting parts

- **The knowledge ledger is what makes the twist fair-play.** Every
  established fact is a canon record with `revealed_to` (which characters
  know it) and `revealed_in` (where). Each scene spec declares which facts
  it relies on each character knowing — the validator rejects any
  knowledge leak. The reader's knowledge is a first-class citizen
  (`audience`), so the twist is planted by construction, not by luck.
- **The outline gate is the cheap pass.** No drafting spend before the
  outline + scene specs exist and validate. For this smoke run the gate
  was *exercised* (artifact + recorded approval) with chuck's pre-approval
  of the smoke-run gates; the mechanism is the point.
- **Crash-proofing paid off.** The writer model's reasoning overflow blew
  the 300s call window twice on the full-story call; the run degraded to
  timeboxed per-act chunks (state on disk after every stage, resume from
  `project.json`) and the critic degraded to the coder-family fast model —
  slower, not broken.
- **The project store is the archive.** Everything lives on the NAS at
  `creative-studio/projects/static_saints_story/` — project.json (gates,
  assets, sync state), concepts, blueprint, bibles, outline, scene specs,
  drafts, critiques, handoffs. The workspace is transitory; the NAS is
  canonical.

## What's next

The other smoke-run milestones reuse this canon: **M1** (the 5-page
gritty-90s comic, first act), **M3** (the 30–60 s rooftop-chase video, 4
shots), and **M4** (the 3-track "LOW LIFE" album). One story seed, four
deliverables, every one gated.
