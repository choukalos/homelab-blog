---
title: "How far we've come — media pipeline v1→v3 (Potato Wars → High Noon)"
date: 2026-12-03
draft: false
slug: media-pipeline-v1-v3-how-far-weve-come
tags: [media, pipeline, high-noon, potato-wars, review]
summary: "Three generations of the creative media pipeline — the 2026-10-03 Potato Wars originals (v1), the PWV2 A/B/C controlled comparison (v2), and High Noon Duel (v3) — with the High Noon draft-vs-production delta as the centerpiece and a process/model/craft verdict on how much we've actually improved."
---

**Date:** 2026-12-03 · **Author:** ai-kanban task 30 (HN3-REVIEW) · **Status:** lab entry

This post analyzes how much the creative media pipeline has improved across three
generations, using *High Noon Duel* (v3, 2026-12-01..03) as the latest data point and its
**draft-vs-production delta** as the centerpiece. It is an *extension* of the
[Potato Wars v2 trilogy comparison review](https://choukalos.com/lab/potato-wars-v2-trilogy-comparison-review/)
(task 15, 2026-11-25): the v2 post's per-shot findings, measurements, and ledger figures are
**linked, not duplicated** — this post reuses its numbers and adds the v3 generation, the
High Noon draft/production comparison, and the v1→v3 verdict.

---

## 0. Scope, method, and URL legend

### The three generations

| Gen | What it is | When | What it proves |
|---|---|---|---|
| **v1** | The original *Potato Wars* films (A1/A2), made on the **old pipeline** (pre-720p tiers, pre-M1–M5 orchestration, pre-durable-ledger resume) | 2026-10-03 | The A baseline — the "how far" in "how far we've come" |
| **v2** | The PWV2 A/B/C controlled comparison: 8 variants (B = pure pipeline gain at draft tier; C = draft→production at wan14b + SeedVR2) | 2026-11-22..25 | Pipeline gain, skill evolution, draft→production delta — **fully reviewed in the [v2 post](https://choukalos.com/lab/potato-wars-v2-trilogy-comparison-review/)** |
| **v3** | *High Noon Duel*: NAS-durable film project store, approve gate before GPU spend, 4-tier flow (keyframes → animatic → draft → hero), takes ledger, reference-guided keyframe edits, crash-proofed orchestration, 5 owner feedback rounds | 2026-12-01..03 | The current state of the pipeline — and, via its draft vs production, the current draft→production delta |

### Method

1. **Preflight (2026-12-03):** all 12 public URLs (the 10 trilogy files + both High Noon
   cuts) returned HTTP 200 with sizes recorded; the HN3-PROD dependency verified (production
   final on the NAS, published URL 200, QC evidence readable); the blog-repo guard verified
   (the *Kalen the Ranger v2* post source present on origin main before any commit).
2. **Probe:** both High Noon cuts ffprobed (static ffmpeg): duration, resolution, fps,
   codecs, size. Trilogy numbers are reused from the v2 post (not re-measured).
3. **State harvest:** the staged High Noon `state.json` (draft era: 5 feedback rounds,
   keyframe re-rolls, draft QC flags), the NAS project store
   (`/media-store/creative-studio/projects/high_noon_duel/` — `project.json`, `takes.json`,
   `production/state.json`, `production/hero_state.json`, `production/det_qc_hero.log`), and
   the PWV2 `PLAN.md`.
4. **Ledger sweep:** `media_list_jobs` (mcp_media via the LiteLLM MCP gateway) over the
   `high_noon_duel` client prefix (status filter + prefix scan — the `since`/`client`
   filters are unreliable, a documented gotcha): **116 done jobs**, reconciled against the
   state files (all 20 draft job IDs + 30 hero job IDs present, 0 orphans).
5. **Vision pass (this review's own observations):** 24 frames extracted from the two
   High Noon cuts at the two flagged shots (sh07, sh09), the frame-chained shot (sh12), the
   fall shot (sh13), and a spread of overall shots (sh01, sh05, sh11, sh15); assembled into
   six labeled 2×2 contact sheets (draft top row, production bottom row) and analyzed with
   the matrix-coder vision model in **batches of 3 images per call** (reading >5 images at
   once is exactly what hung the High Noon session — the hard limit is now law).
6. **Deterministic cross-checks (this review's own):** consecutive-frame MAD (mean
   absolute frame difference) and bright-pixel profiles computed at full resolution on the
   final cuts, so motion/timing claims don't rest on single-frame vision samples alone.

**Jargon** (defined in the v2 post, reused here): *I2V* = image-to-video; *kf* = keyframe;
*QC* = quality control; *AWN* = `ACCEPTED-WITH-NOTE`; *FLF2V* = first-last-frame
image-to-video (a clip is anchored to both a start keyframe and an end keyframe);
*draft/production tier* = the two render budgets (ltxv2b vs wan14b + SeedVR2);
*17f micro-clip* = a shot of 17 frames (~1 s at 16 fps) — see §4.

### URL legend (all 12 verified HTTP 200 on 2026-12-03)

Trilogy (the v2 post's §0 legend, unchanged — all in the `Potato Wars Trilogy` folder):

| Code | URL |
|---|---|
| **A1** | https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-1-potato-wars_original.mp4 |
| **A2** | https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-2-revenge-of-the-banana_original.mp4 |
| **B1** | https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-1-potato-wars_updated_draft.mp4 |
| **B2** | https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-2-revenge-of-the-banana_updated_draft.mp4 |
| **Cd1** | https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-1-potato-wars_revisited_draft.mp4 |
| **Cd2** | https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-2-vegetables-strike-back_revisited_draft.mp4 |
| **Cd3** | https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-3-revenge-of-the-potato_revisited_draft.mp4 |
| **Cp1** | https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-1-potato-wars_production.mp4 |
| **Cp2** | https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-2-vegetables-strike-back_production.mp4 |
| **Cp3** | https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-3-revenge-of-the-potato_production.mp4 |

High Noon (this post's centerpiece):

| Code | URL |
|---|---|
| **HN-D** (draft, ltxv2b) | https://choukalos.com/files/video/high_noon_duel.mp4 |
| **HN-P** (production, wan14b hero) | https://choukalos.com/files/video/high_noon_duel_production.mp4 |

**Watch both:** [HN-D draft](https://choukalos.com/files/video/high_noon_duel.mp4) · [HN-P production](https://choukalos.com/files/video/high_noon_duel_production.mp4) — 15 shots, ~23 s, a high-noon western duel: standoff → glare → draw → the twist (the hero's hog leg is *already up*) → slow-mo impact → aftermath.

---

## 1. Executive summary

**Verdict table** (one line per generation × axis; detail in §4):

| Axis | v1 → v2 (the v2 post's finding) | v2 → v3 (this post's finding) |
|---|---|---|
| **Process** | Consistency + verification: canonical identity prompts, pre-I2V keyframe QC, deterministic frame-diff motion checks, per-shot QC verdicts in durable state, a job ledger. | Durable *by construction*: NAS project store (state survives session crashes), **approve gate before any GPU spend**, takes ledger with active pointers, deterministic QC gate that **overrules false vision verdicts**, bounded re-rolls, and two survived crash/resume incidents. |
| **Model** | The 720p production tier *existed* for the first time (Q8_0 promotion + 2-GPU host, 2026-11-22); qwen21 keyframes; SeedVR2 upscale. | **Flat on purpose** — the same wan14b + SeedVR2 + qwen21 stack as v2 production. The v3 delta is not a new model; it's what the process does *with* the same models. |
| **Craft** | One action per shot; C4 implied gags; `ACCEPTED-WITH-NOTE` as a first-class outcome. | The **17f micro-clip** ("fast cutting IS the action language" — a bad beat is an ~8 s re-roll, not a 55 min one), screen-direction lock in every prompt, reference-guided keyframe *edits* (the gun-holster saga, 5 feedback rounds), SFX J-cut audio, FLF2V end-anchors and frame-chaining at hero tier. |

**Bottom line:** the biggest improvement between v2 and v3 is *process*, not model. The
v3 pipeline spent its expensive GPU time **once, after an approve gate**, on a film whose
storyboard had already survived five owner feedback rounds at image-only cost; it
survived two crashes without losing state; and its deterministic QC layer caught and
overruled two false "static" vision verdicts. The draft→production delta shrank in
*duration* (−4.6 % vs v2's +0.8/+26.5/+28.1 %) because the draft was already 720p-class
and the shot structure was locked — but it got *sharper in intent*: the production pass
was a targeted fix pass (FLF2V end-anchor on sh07, tuned late-window motion prompt on
sh09, frame-chaining on sh12), not a blanket re-render. And the honest cost: at hero
tier, the 17f micro-clip technique renders 81-frame clips and keeps ~1.06 s of each —
§4b quantifies what that buys and what it costs.

---

## 2. The three generations

### 2.1 v1 — the A baseline (2026-10-03, old pipeline)

The two published originals: [A1 *Potato Wars*](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-1-potato-wars_original.mp4)
(44.42 s) and [A2 *Revenge of the Banana*](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-2-revenge-of-the-banana_original.mp4)
(36.33 s), both 1920×1080 h264 24 fps with AAC 44.1 kHz audio. They were made before the
720p tiers, before the M1–M5 orchestration updates (2026-11-19), and before the durable
job ledger's resume protocol was load-bearing. Their own 2026-11-04 QA had already flagged
helmet-shape drift and a "mossy" helmet texture in A1, and the reconstructed plan documents
three A2 flaws (day/night temporal jump, flattened perspective, an over-asked explosion).
That is the baseline everything else is measured against. (Full A-side analysis: the v2
post's §2–4 per-shot tables.)

### 2.2 v2 — the PWV2 controlled comparison (2026-11-22..25)

Eight variants across the trilogy — B (verbatim draft remakes isolating pure pipeline
gain), Cd (evolved drafts), Cp (production finals) — 224 ledger jobs, ~43.9 h GPU,
$0.1776 total GPU cost, owner sign-off 2026-11-24 ("I sign off on all the drafts.").
The v2 post's verdict stands and is **not re-litigated here**: pipeline gain (A→B) is
real but modest at draft tier — *consistency and process*, not raw motion; skill
evolution (B→C) is where the films got funnier; the production delta (Cd→Cp) is a clear
quality step at ~$0.05 per film, with the honest caveats (SeedVR2 softens small figures;
reusing draft keyframes inherits their defects; wan14b is not monotonically better per
shot). Everything in that post — per-shot tables, the four-question assessment, the
skill/pipeline commentary, the ledger summary — lives at
[choukalos.com/lab/potato-wars-v2-trilogy-comparison-review](https://choukalos.com/lab/potato-wars-v2-trilogy-comparison-review/).

What v2 *established* for v3: the two-tier draft/production structure (C13), the bounded
fix-forward budgets (C6), `ACCEPTED-WITH-NOTE` (C4), the 720p tiers, and the ~55
min/clip wan14b 720p economics that §4b normalizes against.

### 2.3 v3 — High Noon Duel (2026-12-01..03)

A 15-shot, ~23 s western duel, produced end-to-end on the current pipeline. The v3
machinery, in the order it ran:

1. **NAS-durable film project store.** `media_project_create` (2026-12-01T02:08:57Z) —
   the project's state (script, shotplan, bible, keyframes, takes, production finals)
   lives on the NAS (`/media-store/creative-studio/projects/high_noon_duel/`), synced
   after every phase (`nas_sync.ok=true, pending=false`, 32 files at closeout). A
   session crash can no longer lose the film: the store outlives the session.
2. **Look-dev as single source of truth.** 8 qwen21 images (2 character turnarounds,
   2×2 emotion grids, 4 environment plates), each vision-QC'd and registered under
   `bible/` before any keyframe exists.
3. **Two-tier shotplan** (scene → beats → micro-shots): 15 shots / 367 frames / ~22.9 s,
   with 10 of 15 shots as **17f micro-clips** (§4) and a screen-direction lock
   ("El Cuervo: screen-left facing right | The Stranger: screen-right facing left")
   injected verbatim into every keyframe prompt.
4. **16 keyframes** (15 shots + the sh07 end-frame anchor) via **multi-reference
   `media_edit_image`** — character sheets + emotion grid + the env plate for that
   angle — never plain text-to-image for a shot containing a character.
5. **Five owner feedback rounds** (2026-12-01/02) *before the gate* — the gun-holster
   saga and the SALOON sign, §4.
6. **The approve gate.** `media_project_approve("storyboard")` at **2026-12-02T01:27:10Z**
   — recorded in `project.json` — before a single I2V job was submitted. Everything in
   steps 1–5 cost image-tier GPU only; the expensive spend started only after sign-off.
7. **4-tier flow.** Keyframes → (animatic available at $0 — an ffmpeg-only stitch of the
   keyframes with the planned moves, the pipeline's pacing gate) → **draft** (15× ltxv2b
   1280×720 I2V + ACE-Step music + MMAudio gunshot J-cut @13.2 s) → **hero** (15× wan14b
   1280×720 81f/16fps + SeedVR2 1080p + warm_neutral LUT + grain 0.3).
8. **Takes ledger.** `takes.json` records every take per shot (draft takes 1, hero takes
   101+), with active pointers and recorded failures — e.g. sh13 draft take1 (zero fall
   motion) is preserved as inactive/FAIL with take2 (seed 331) active.
9. **Crash-proofed orchestration.** State written after every submit; the job ledger as
   the resume backbone. Two incidents, both survived (§4).

---

## 3. Centerpiece — High Noon DRAFT vs PRODUCTION

### 3.1 The two cuts (ffprobe-measured, 2026-12-03)

| | [HN-D draft](https://choukalos.com/files/video/high_noon_duel.mp4) | [HN-P production](https://choukalos.com/files/video/high_noon_duel_production.mp4) |
|---|---|---|
| Clip tier | ltxv2b 1280×720 I2V (state.json; the plan's "768×512" claim is not corroborated by state or measurement — the measured value wins) | wan14b 1280×720, 81f/16fps (5.0625 s raw clips, windows trimmed) |
| Upscale | none (1080p container from 720p clips) | SeedVR2 per-clip to 1080p (the assemble `upscale_each` stage 400'd at ComfyUI — 3 repros — so 15 manual per-clip SeedVR2 jobs + assemble without upscale) |
| Final container | 1920×1080 h264 **24 fps**, AAC 96 kHz stereo | 1920×1080 h264 **16 fps**, AAC 96 kHz stereo |
| Duration | **23.250 s** | **22.188 s** (Δ −4.6 %) |
| Size | 8,564,924 B (sha256 `e7793da7…4966f`) | 19,325,822 B (sha256 `bd5450f8…c861`) |
| Audio | ACE-Step music (job `c0359c812fbd`) + MMAudio gunshot SFX (`91444e0f4b01`) J-cut @13.2 s | **Reused** — same music + same gunshot, J-cut re-timed to the hero cut's sh08→sh09 boundary (0.3 s pre-lap before the 13.5 s cut) |
| Final QC | deterministic gate PASS + vision PASS (3-image subagent batch) | deterministic gate PASS (`det_qc_hero.log`) + 8-point vision montage PASS; 15 per-shot verdicts: 11 PASS, 3 AWN (sh09/sh12/sh14), 1 PASS-with-trim (sh15) |

Note on audio: the plan's locked decision was "SFX only, no music" — but the published
draft (and the production, which reuses the draft's audio identity) **does** carry the
ACE-Step music track, per the draft's state.json. The measured cuts contain what the
state records; the deviation is noted here rather than papered over.

**Measured timelines** (production from `hero_state.json` windows at 16 fps; draft by
scene-detection at 24 fps, ±1–2 frames):

| Shot | Beat | Draft (s) | Production (s) |
|---|---|---|---|
| sh01 | Standoff (wide) | 0.00–3.08 | 0.00–3.06 |
| sh02 | Glare — villain | 3.08–5.17 | 3.06–5.12 |
| sh03 | Glare — hero | 5.17–7.25 | 5.12–7.19 |
| sh04 | Glare — macro eyes | 7.25–8.33 | 7.19–8.25 |
| sh05 | Draw — hand to grip | 8.33–9.42 | 8.25–9.31 |
| sh06 | Draw — barrel clears | 9.42–10.50 | 9.31–10.38 |
| **sh07** | **Draw — raise to aim** | **10.50–11.58** | **10.38–11.44** |
| sh08 | Twist — hog leg already up | 11.58–13.67 | 11.44–13.50 |
| **sh09** | **Twist — he fires** | **13.67–14.75** | **13.50–14.56** |
| sh10 | Twist — muzzle macro | 14.75–15.83 | 14.56–15.63 |
| sh11 | Impact — slug in (slow-mo) | 15.83–16.92 | 15.63–16.69 |
| **sh12** | **Impact — slug out (slow-mo)** | **16.92–18.00** | **16.69–17.75** |
| sh13 | Impact — revolver slips | 18.00–19.08 | 17.75–18.81 |
| sh14 | Impact — body drops | 19.08–20.17 | 18.81–19.88 |
| sh15 | Aftermath (wide) | 20.17–23.25 | 19.88–22.19 |

The structure is identical — same 15 shots, same order, same fast-cut rhythm — which is
what makes the delta a clean single-variable comparison (same keyframes, same edit;
different clip tier and different targeted fixes).

### 3.2 The two flagged shots — and their fixes

The draft's final QC (2026-12-02) passed but carried two explicit hero-pass flags:
**sh07 near-static aim** and **sh09 muzzle-flash timing early in clip**. Both were fixed
in the production pass by different mechanisms:

**sh07 — near-static aim → FLF2V end-anchor.** The storyboard had already generated a
QC-passed *end* keyframe (`s01_b03_sh07_end.png`: gun fully raised, aim true, empty
holster, legible SALOON sign). The production render ran sh07 as FLF2V with that end
frame as the anchor (job output `end_keyframe: true`; the MCP end_keyframe wiring was
broken, so the job went through the direct pipeline API). This review's own
deterministic check on the final cuts:

| | Draft (window 10.50–11.58 s) | Production (window 10.38–11.44 s) |
|---|---|---|
| Consecutive-frame MAD (mean abs diff /255) | **0.03–0.09** — genuinely static | **6.2–12.9** — continuous motion |
| Vision (this review, 2×2 sheet) | "near-frozen… the revolver is already at aim height in both frames; no upward draw" | "at t=10.60 the arm is extended with the gun low; by t=11.20 the gun is raised higher, barrel more vertical — a definite draw-to-aim" |

The draft didn't just have *weak* aim motion — it had essentially none (MAD < 0.1 across
the whole window). The FLF2V anchor forced the clip to *arrive* at the approved end pose,
and the production shot now performs the raise. (One low-res vision note, recorded for
honesty: at 640×360 the production sh07 villain read with a different mustache/hat shape
and a garbled sign against the draft — the recorded QC verdicts (keyframe v2 PASS,
8-point montage consistency PASS) are the primary evidence; this is a downsampled-frame
observation, not a finding.)

**sh09 — muzzle-flash timing → FLF2V + tuned late-window motion prompt.** The draft's
flash landed early in the clip and was spent by mid-window, so in the fast cut the
shot's energy arrived before the cut could use it. The production fix was two-part:
FLF2V (start = the sh08 pre-fire keyframe, end = the sh09 flash keyframe) **plus** a
motion prompt tuned so the flash lands late in the kept window. Evidence:

- **Card's deterministic profile (raw hero clip):** steady aim t=0–3.25 s, flash bursts
  at t≈3.4 s, sustained (185–213 bright px) through t=5.0 s; kept window `in=4.0` →
  4.0–5.06 s holds the full flash + recoil + dust to the end of the shot.
- **This review's deterministic profile (final cut, full-res):** the production sh09
  window's bright-pixel count sits at a ~78–136k baseline and jumps to **1.16M/1.19M px
  at t=14.44/14.56 s — the last ~0.15 s of the window**, i.e. the flash now lands at the
  *end* of the shot, right before the cut to the sh10 muzzle macro. The draft's window,
  by contrast, shows a small early flash (vision: a bright star at the barrel at
  t=13.80) and a flat bright profile thereafter, with the recoil/dust MAD spike (17.8)
  mid-window.
- **Audio timing:** the SFX J-cut at 13.2 s (0.3 s pre-lap before the 13.5 s
  sh08→sh09 boundary) means the *sound* of the shot leads the *image* of the flash —
  the classic western sound-first cut, now landing where the flash actually is.
- **Vision caveat (recorded):** my two production sample frames (13.70/14.30 s) both
  predate the 14.44 s burst, so the vision model reported "no clear flash" in them — a
  single-frame sampling artifact. The deterministic bright-pixel profile is the
  arbiter, and it confirms the fix.

### 3.3 sh12 — frame-chaining

The shotplan marked sh12 (slug exits the back, slow-mo) as **chaining from sh11**. The
production pass did it literally: `media_extract_frame` (job `c62bed253b7f`) pulled the
last kept-window frame of the sh11 hero clip (@t=1.0 s) and used it as sh12's I2V start.
After two failed takes, take3 (seed 432) held the chain; the recorded verdict is AWN —
"chain continuity HOLDS (wound location + black duster coat consistent across
sh11-end → sh12 frames; start frame = extracted sh11 end frame, chain criterion met)",
with the head-ramp darkness (luma 13.2 @t0 → 25.7 @0.25 s) trimmed by `in=0.3`. This
review's 2×2 sheet confirms it: the production sh12 start frame is *nearly the same
frame* as the sh11 end frame (the chain is visible to the eye), while the draft's
sh11→sh12 cut is a normal shot-to-shot jump (front-chest impact → back-exit against
sky). The cost, also visible: the production pair is darker and lower-contrast than the
draft's (the dark coat against the bright impact — mitigated by the warm_neutral LUT and
the 1.06 s fast cut, and recorded on the card).

### 3.4 The rest of the cut — per-shot vision deltas (this review)

From the six 2×2 contact sheets (draft top row, production bottom row; matrix-coder
vision, 3 images per call):

- **sh13 (the fall).** Production: "a smoother, continuous forward collapse — the body
  leans and drops, the arm/gun angle shifts, the face stays sharp and consistent."
  Draft sample frames read choppy (a static crouch, then a head-down jump) — though the
  draft's *recorded* take2 QC is PASS (explicit-collapse prompt after take1's zero-motion
  FAIL), so the draft's motion is in the clip, not necessarily in my two sample frames.
  Both versions leave the literal "revolver slips out of the hand" implied rather than
  shown (the gun stays in the hand; the drop reads via the body + the sh14 tumble).
- **sh01 (standoff) / sh11 (impact).** The surprising one: **the draft reads *sharper*
  in these samples** — crisp wood texture and bright sky in sh01, a clearly defined
  embedded slug with crisp radiating blood in sh11 — while the production is softer and
  flatter (underexposed left buildings; the sh11 blood a diffuse dark smear, the slug a
  dim out-of-focus dot). This is the same SeedVR2 small-detail softening the v2 post
  documented on the F2 Fruit Squadron and F3 toy ship, now visible on a macro impact
  beat. The production's wins are elsewhere (motion, continuity, §3.2–3.3); its texture
  cost is real.
- **sh15 (aftermath).** Production wins clearly: the draft is dominated by a large,
  over-bright, blurry smoke plume that obscures the body; the production has only a
  faint haze, so the body, boots, and the dropped revolver read clearly — better
  continuity with the fall beat and a cleaner ending. (The production window was trimmed
  3.06→2.4 s so a partial foot entering frame at t≈2.5 s never makes the cut — the
  owner's round-2 "villain alone" intent, honored in the kept window.)
- **sh05 (hand at the holster).** Draft sharper ECU (crisp hand, leather, buckle);
  production a touch softer but compositionally consistent.

**Overall motion/continuity lift.** The production cut's gains are concentrated exactly
where the draft was weakest: the two flagged shots (static aim → performed aim;
early-spent flash → late-landing flash), the chained slow-mo pair (sh11→sh12), and the
fall (sh13). Character identity and screen direction hold across all 15 shots in both
cuts (the 8-point montage verdict; the screen-direction lock did its job — no
left/right flips across cuts). The production cut is the version to publish; the draft
cut is the version that *proved the film worked* for ~3 minutes of GPU.

---

## 4. The verdict — how much have we improved, and in what axis

Splitting the v1→v3 improvement into **process / model / craft** (the model axis is
deliberately the boring one — see §4b for the economics):

### 4.1 PROCESS — the biggest gain

- **State that outlives the session.** v1 state was a task-directory `state.json`; v2
  state was per-card `state.json` files archived to the NAS after the fact; v3 state is
  the **NAS-durable project store**, synced after every phase (32 files, `pending=false`).
  The film's entire history — script, shotplan, bible, 16 keyframes, takes, both finals,
  both QC logs — is queryable after the fact, which is what made this review possible
  without re-deriving anything.
- **The approve gate before GPU spend.** Storyboard approved 2026-12-02T01:27:10Z —
  *after* five owner feedback rounds and *before* any I2V job. The 47 keyframe/lookdev
  jobs (2,595 s GPU, $0.061) and all the re-rolls in §4.3 happened at image-tier cost.
  The 20.8 h of wan14b spend started only after sign-off. In v1/v2 the expensive render
  was the first place problems were found; in v3 it's the last.
- **Takes ledger.** Every take per shot is recorded with active pointers and recorded
  failures (sh13 draft take1 FAIL preserved with take2 active; hero re-rolls 417/419/422/425/
  429/432/435 all in `takes.json`). "Which take shipped, and why not the others" is an
  auditable question with a durable answer.
- **Deterministic QC that overrules vision.** The production pass's deterministic
  consecutive-frame MAD **overruled two false "static" vision verdicts** (sh01:
  MAD [3.77, 2.10, 1.71, 1.00]; sh04: MAD [3.18, 1.81, 1.50, 0.80] with a localized
  33/255 max at the temple — the designed sweat drop). v2 had deterministic checks; v3
  treats them as the *tie-breaker of record* when vision and pixels disagree — and this
  review used the same method to settle the sh09 flash question (§3.2).
- **Bounded re-rolls.** Hero pass: 22 wan14b jobs for 15 shots — 7 re-rolls total
  (sh07 ×2, sh09 ×3, sh12 ×3, sh15 ×3 counting the adopted take), every one recorded
  with its seed and verdict. No shot burned unbounded GPU.
- **Crash/resume survival — two incidents, both survived:**
  1. **Batch-D queue flush** (2026-12-01): 4 jobs submitted OK, never appeared in the
     ledger (queue flush); detected by the ledger-absent check, resubmitted, no
     duplicates (the sh12 keyframe's "resubmitted — first submission lost to queue flush"
     note is the record).
  2. **Session hang** (2026-12-02): the draft's final-QC vision pass read >5 images at
     once and the session hung; resumed with subagent-delegated **3-image** vision
     batches (<120 s budget). The 3-image cap is now a hard rule in this workflow — and
     is exactly how this review ran its own vision pass.
  Neither incident lost state: the store + ledger made both resumable, which is the
  whole point of the crash-proofing (R1–R6).

### 4.2 MODEL — flat, by design

The v3 production tier is the **same stack as v2 production**: wan14b (Q8_0) 1280×720
81f/16fps, SeedVR2 1080p, qwen21 keyframes, ltxv2b drafts. No new model appears in the
v3 delta. What *did* change is what the process does with the same models:

- **FLF2V end-anchors** (sh07 aim, sh09 flash) — a capability the v2 trilogy never
  needed (its beats were one-action-per-shot tableaux) and which v3 uses to *guarantee
  the end pose* of action shots.
- **Reference-guided keyframe edits** — `media_edit_image` with a QC-passed reference
  (the villain turnaround, the sh05_v5 close-up) instead of re-rolling text-to-image.
  The gun-holster saga (§4.3) is the evidence: plain text generation failed the
  "fully-seated gun" brief **three times in a row** (barrel exposed / half-drawn), and
  the reference-guided edit solved it — then had to be *re*-referenced (against sh05_v5)
  when the first edit overcorrected to an empty holster.
- **Frame-chaining** (sh12) — a clip's start frame is literally the previous clip's end
  frame, so the slow-mo pair can't drift.

### 4.3 CRAFT — the new axis

- **The 17f micro-clip technique — a named v3 craft win.** The pre-production plan's own words (plan.md):
  *"the action is built from very short micro-clips (17f ≈ 1 s each) stitched into fast
  cuts — one physical beat per clip. Fast cutting IS the action language, each clip is
  cheap to generate, and a bad beat is a ~8 s re-roll, not a 55 min one."* 10 of 15
  shots are 17f (51% of runtime is the 10-shot draw/fire/impact core, sh05–sh14 = 186/367 f). The economics at
  draft tier are the proof: **the entire 15-clip draft I2V pass cost 78 s of GPU**
  (4–12 s per clip). At hero tier the same technique costs more than it saves (§4b) —
  but the *craft* property (a bad beat is a bounded, cheap re-roll; the edit is the
  action) is what made a 23 s action film tractable at all.
- **Five owner feedback rounds, all before the gate.** The gun-holster saga, round by
  round (state.json notes): R1 (12-01) — 8 shots regenerated: single gun / empty
  holster after the draw, consistent legible SALOON sign, sh08 = sh09's aim geometry
  pre-fire, sh15 = villain face-down alone. R2 (12-02) — sh02 (gun flush, SALOON spelled
  correctly), sh05 (single barrel — v1 had an extra barrel), sh07_end (empty holster +
  SALOON). R3 (12-02) — the gun must be **muzzle-down** in the holster (sh02 v4, sh05
  v3). R4 (12-02) — the gun must look **fully in** the holster like the turnaround:
  text-gen failed 3× → reference-guided edits (sh02 v6, sh05 v5) + the villain-side
  plate regenerated with a legible SALOON sign (v1's sign was the garbled
  "MUADIG IBLKEE"). R5 (12-02) — sh02 v6's holster was *empty* (the edit overcorrected)
  → reference-guided edit using the QC-passed sh05_v5 close-up as reference → **sh02 v7
  PASS** (grip/cylinder/frame visible above the rim, barrel hidden, SALOON intact).
  Final re-roll counts: **sh02 v7, sh05 v5, 8 shots at v2, sh07_end v2** — 47
  keyframe/lookdev jobs in the ledger.
- **Screen-direction lock.** Injected verbatim into every keyframe prompt; the
  two-character wides (sh01/sh15) got both character sheets as references. Result: no
  left/right flips across 15 cuts in either version (montage verdict).
- **SFX J-cut audio.** The gunshot at 13.2 s — 0.3 s *before* the 13.5 s sh08→sh09
  boundary — leads the flash that now lands at the end of sh09 (§3.2). Sound-first
  cutting, timed to the *measured* hero-cut boundary, not the plan's.

### 4.4 The one-line verdict

**We've improved most in process, second in craft, and not at all in model — and that's
the right shape.** The v2 post found the pipeline gain was "consistency and process, not
raw motion"; v3 is what happens when the process gets durable, gated, and auditable:
the expensive spend happens once, after sign-off, on a storyboard that already survived
five rounds of owner feedback; crashes stop being losses; and QC has a tie-breaker of
record. The model did the same job it did in v2 — and the honest texture costs (§3.4,
§5) are the same honest costs.

---

## 4b. Cost / time per film — three generations

Ledger `cost_usd` is **GPU cost** (matrix pricing); LLM spend (vision/QC calls) is not
in the ledger and is not included. v1 has no ledger data (the ledger's 14-day retention
long since expired — its jobs are unmeasurable, which is itself part of the v1→v3
story). v2 figures are reused from the v2 post's ledger sweep (2026-11-25); v3 figures
are this review's sweep (2026-12-03).

| | v1 (old pipeline) | v2 (PWV2) | v3 (High Noon) |
|---|---|---|---|
| Films / variants | 2 films / 2 variants (A1, A2) | 3 films / 8 variants (A reused; B1/B2, Cd1–3, Cp1–3) | 1 film / 2 variants (HN-D, HN-P) |
| Finished runtime | 80.8 s (44.42 + 36.33) | 403.3 s across 10 cuts | 45.4 s (23.25 + 22.19) |
| Ledger jobs | n/a (pre-ledger) | 224 done | 116 done (+4 error/killed: 3 upscale repros + 1 killed probe) |
| GPU time (Σ duration_s) | n/a | ~43.9 h | 26.84 h (96,635 s) |
| GPU cost (Σ cost_usd) | n/a | $0.1776 | $0.1143 |
| Per film (all variants) | n/a | ~14.6 h / $0.059 | 26.8 h / $0.114 |
| Per variant | n/a | ~5.5 h / $0.022 | 13.4 h / $0.057 |

The v3 breakdown (this review's sweep):

| Phase | Jobs | GPU | Cost |
|---|---|---|---|
| Look-dev (qwen21) | 9 | 0.10 h | $0.011 |
| Keyframes + 5 feedback rounds (qwen21 edit) | 38 | 0.62 h | $0.050 |
| Draft pass (16 ltxv clips + music + SFX + 2 assembles) | 20 | **0.05 h (173 s)** | $0.003 |
| Hero pass (22 wan14b clips incl. 7 re-rolls + assembles + extract + QC) | 27 | 20.79 h | $0.009 |
| Hero upscale (15 SeedVR2 + 1 test) | 16 | 5.28 h | $0.041 |
| QC montages | 6 | ~0 h | $0.000 |

Two honest observations the table supports:

1. **The draft got dramatically cheaper; the hero got deliberately targeted.** v3's
   draft pass is 173 s of GPU for a complete, publishable 23 s film (the 17f
   micro-clips doing their work: 4–12 s per clip vs v2's ~4 s ltxv clips at 97f). v3's
   hero pass (26.1 h) is ~1.8× v2's per-film draft+production average (~14.5 h) — but
   v3's film is 23 s vs v2's ~46 s per film, and v3's hero pass includes 7 re-rolls and
   the full SeedVR2 pass on every clip.
2. **The 17f technique has a hero-tier tax.** wan14b renders 81f (5.06 s) clips; the
   17f shots keep ~1.06 s of each. Across the 15 hero clips, **22.2 s of finished film
   came from 75.9 s of rendered hero video — ~29% kept, ~71% trimmed away** (the 33/49f
   bookend shots keep 41–60%). That is the price of "fast cutting IS the action
   language" at hero tier: the re-roll is cheap *in edit*, but every 55-minute render
   mostly renders frames the cut won't show. At draft tier the same structure costs
   78 s total — which is exactly why the 4-tier flow (draft at 17f, hero only on the
   approved structure) is the economic shape of v3.

---

## 5. Honesty corner

What is still imperfect:

1. **Single-frame sampling (again).** This review's vision pass samples two frames per
   flagged shot and one per overall shot. The sh09 "no clear flash" vision report and
   the choppy sh13 draft both turned out to be sampling artifacts (the deterministic
   profiles in §3.2/§3.4 are the arbiters). Motion claims here lean on the cards'
   recorded clip-level QC + this review's deterministic MAD/bright-pixel checks, not on
   the vision frames alone.
2. **SeedVR2 softness is still the production tier's visible cost.** The v2 post
   documented it on small figures; this review sees it on macro impact beats (sh11's
   slug reads as a dim out-of-focus dot in production vs a crisp one in the draft) and
   on the sh12 pair (dark, low-contrast). Upscaling is not a detail source.
3. **The literal "revolver slips from the hand" beat is implied, not shown, in both
   versions** — the gun stays in the hand through the fall; the beat survives via the
   body's collapse + the sh14 tumble + SFX. Same class of C4 implied-beat adoption as
   the v2 trilogy.
4. **The plan's "SFX only, no music" decision did not ship** — the published draft (and
   the production, which reuses its audio) carries the ACE-Step music track. Recorded
   here from state.json + the measured cuts, not assumed.
5. **The plan's "768×512 draft" claim is not corroborated** — state.json records ltxv2b
   1280×720 and the measured container is 1920×1080. The measured/state values are used
   throughout; plan claims lose to measurements (a rule the v2 post also applied to
   A1's resolution).
6. **The hero-tier trim tax is real** (§4b): ~71% of the hero I2V GPU rendered frames
   the final cut trims away. If v4 wants 17f-native hero rendering, that's a model/pipeline
   change, not a prompt one.
7. **The assemble `upscale_each` stage is broken** (400 at ComfyUI `/prompt`, 3
   repros, deterministic) — the per-clip SeedVR2 fallback worked and is now the
   documented path, but the pipeline fault itself is unfixed (flagged to the owner by
   the HN3-PROD task).
8. **v1 is unmeasurable.** No ledger data survives for the 2026-10-03 originals; the
   v1 row of the §4b table is honest about that rather than estimated.
9. **The vision model's low-res identity notes on sh07** (§3.2) are recorded but not
   treated as findings — the recorded QC verdicts (keyframe v2 PASS, 8-point montage
   PASS) stand.
10. **Nothing new was published.** All 12 videos are public from their own cards; this
    post only links them. The post itself is committed to the blog repo and archived to
    the NAS project store.

---

## 6. Sources

**Public cuts (all 12 HTTP 200 at preflight 2026-12-03, sizes recorded):** the §0 URL
legend — A1/A2/B1/B2/Cd1/Cd2/Cd3/Cp1/Cp2/Cp3 (trilogy folder) +
[HN-D](https://choukalos.com/files/video/high_noon_duel.mp4) (8,564,924 B, sha256
`e7793da7…4966f`, matches the draft's publish record) +
[HN-P](https://choukalos.com/files/video/high_noon_duel_production.mp4) (19,325,822 B,
sha256 `bd5450f8…c861`, matches the production publish record; draft untouched,
last-modified 2026-12-02).

**High Noon state (QC verdicts, timelines, job IDs, audio records, feedback rounds):**
- Staged: `/files/7/high_noon_duel/state.json` (draft era — 5 feedback rounds, keyframe
  re-rolls, draft QC flags, publish record), `plan.md` (pre-production plan, 17f
  micro-clip technique, SFX-only decision), `shotplan.json` (15 shots, 367f,
  screen-direction lock, per-shot prompts), `takes.json` (draft takes).
- NAS project store: `/media-store/creative-studio/projects/high_noon_duel/` —
  `project.json` (approve gate 2026-12-02T01:27:10Z, asset registry, nas_sync),
  `takes.json` (draft + hero takes, active pointers), `production/state.json` (hero
  phase, publish record), `production/hero_state.json` (per-shot hero verdicts,
  windows, re-rolls), `production/det_qc_hero.log` (deterministic final QC + 15
  per-shot verdicts), `production/final_draft_v2.mp4` + `production/final_production.mp4`
  (the two cuts probed in §3.1).
- PWV2: `/files/7/potato-wars-v2/PLAN.md` (execution contract) and
  `/media-store/potato-wars-v2/{b1,b2,c1,c2,c3,c1-draft,c2-draft,c3-draft}/` (state
  files; measurements reused from the v2 post, not re-measured).

**Ledger:** `media_list_jobs` (mcp_media via the LiteLLM MCP gateway), status filter +
`high_noon_duel` client-prefix scan (the `since`/`client` filters are unreliable —
documented gotcha), 2026-12-03: 116 done jobs (window 2026-11-30→2026-12-03) + 4
error/killed; reconciled against the state files (all 20 draft + 30 hero job IDs
present; 0 orphans). The batch-D queue-flush jobs (4) and the sh12 keyframe's first
submission are the documented ledger-absent jobs.

**This review's vision + deterministic pass (2026-12-03):** 24 frames (static ffmpeg,
at the §3.1 timeline points) → 6 labeled 2×2 contact sheets → matrix-coder vision via
the LiteLLM proxy (base64, **3 images per call**, 2 calls) → reports retained in the
task working directory; deterministic consecutive-frame MAD + bright-pixel profiles at
full resolution on both final cuts (§3.2/§3.4 numbers).

**The v2 post (extended, not duplicated):**
[choukalos.com/lab/potato-wars-v2-trilogy-comparison-review](https://choukalos.com/lab/potato-wars-v2-trilogy-comparison-review/)
— v2 per-shot tables, the four-question assessment, the skill/pipeline commentary
(R1–R5, C1–C14, M1–M5, 720p tiers, qwen21, SeedVR2), and the v2 ledger summary (224
jobs, ~43.9 h, $0.1776) that §4b reuses.

**Timeline anchors:** qwen21 default 2026-09-23 · A1/A2 published 2026-10-03 · 720p
VRAM-gate failure 2026-10-25 · 2-GPU host 2026-11-14 · M1–M5 + C-lessons landed
2026-11-19 · Q8_0 promotion + 720p enablement 2026-11-22 · PWV2 drafts 2026-11-22/23 ·
owner sign-off 2026-11-24 · PWV2 production finals 2026-11-24/25 · High Noon project
created 2026-12-01 · storyboard approved 2026-12-02T01:27:10Z · High Noon draft
published 2026-12-02 · High Noon production published 2026-12-03.
