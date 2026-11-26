---
title: "Potato Wars v2 — trilogy comparison review"
date: 2026-11-25
draft: false
tags: [media, potato-wars, pipeline]
summary: "All eight v2 film variants vs the two 2026-10-03 originals — pipeline gain, film-skill evolution, draft-to-production delta, and what the skill learned."
---

**Date:** 2026-11-25 · **Author:** ai-kanban task 15 (PWV2-REVIEW) · **Status:** candidate homelab blog post (lab entry)

This review compares the eight completed "Potato Wars v2" film variants against the two
published 2026-10-03 originals, and assesses what the media-film skill and the media
pipeline learned from running the trilogy. It is self-contained: every term is defined on
first use, and every claim is grounded in either the per-card QC records (the `state.json`
files archived with each cut) or frame-level vision observations made for this review.

---

## 0. Scope, method, and URL legend

### What is being compared

The **Potato Wars trilogy** is a three-film Star Wars parody made of toy figures
(Mr. Potato Head, a banana, a broccoli "Darth Vader") in a kitchen. Each film exists in
up to four "variants":

| Code | Meaning |
|---|---|
| **A** | The published original (2026-10-03). A1 = *Potato Wars*, A2 = *Revenge of the Banana*. A3 does not exist — film 3 is new. |
| **B** | **Verbatim draft remake** of A with the new pipeline: the *reconstructed original script*, shot for shot, no story changes. Isolate **pure pipeline gain**. |
| **Cd** | **Evolved draft** — the re-written "C" script (more beats, new gags, new characters) rendered at **draft tier**. |
| **Cp** | **Production final** of the C script at **production tier** (same keyframes as Cd, re-rendered I2V clips, upscaled). |

"Draft tier" and "production tier" are the pipeline's two render budgets (defined in §6):
draft = LTXV 2B image-to-video (I2V) at 768×512, ~4 s clips; production = Wan 2.2 14B I2V
at 1280×720, 81-frame (~5 s) clips, plus SeedVR2 upscaling to 1080p.

**Film 3 (*Revenge of the Potato*) has no A or B baseline** — it is a new film, so its
section covers Cd vs Cp plus cross-trilogy character consistency.

### Method

1. **Preflight (2026-11-25):** all 10 public URLs returned HTTP 200 (HEAD); all 8 NAS
   archive directories present with mp4 + state.json; all 5 state files and 5 scripts
   present; NAS CIFS mount health-checked (read + write probe).
2. **Inventory:** all 10 cuts downloaded from the public URLs and probed with a static
   ffmpeg (duration, resolution, fps, codecs, size). The two A files' sha256 match the
   values recorded at publish time (2026-10-03), confirming they are the exact originals.
3. **Ledger:** every GPU job for the five client tags (`pwv2-b1`, `pwv2-b2`, `pwv2-c1`,
   `pwv2-c2`, `pwv2-c3`) was pulled from the pipeline's durable job ledger
   (`media_list_jobs`, exact-match client filter, per-client sweep) — 224 done jobs.
4. **State harvest:** per-shot QC verdicts (`qc.kf`, `qc.clip`, `ACCEPTED-WITH-NOTE`
   notes), measured per-shot durations and cumulative timelines, keyframe/clip/assemble
   job IDs, and audio records were extracted from the 8 state files (sources listed in §8).
5. **Vision pass (this review's own observations):** one mid-shot frame per shot was
   extracted from each of the 8 variant cuts (static ffmpeg, at the measured shot
   midpoints from §2–4 timelines). For the A side, the existing 2026-11-04 frame
   extractions (13 frames for A1, 11 for A2, with timestamps) were reused. Frames were
   assembled into labeled 2×2 contact sheets (A / B / Cd / Cp per shot, N/A where a
   variant lacks the beat) — 33 sheets — and each was analyzed with the `mcp_vision`
   `vision_analyze_image` tool (matrix-coder vision model, via the LiteLLM MCP gateway).
   The vision pass spent its budget on **cross-variant deltas** (what changed between
   variants), not on re-QC from scratch: the 8 production cards' recorded verdicts remain
   the primary QC evidence, and this review adds the side-by-side observations.

**Jargon used throughout:** *I2V* = image-to-video (a keyframe image is animated into a
clip); *kf* = keyframe (the still image an I2V clip starts from); *QC* = quality control
(vision + numeric checks); *AWN* = `ACCEPTED-WITH-NOTE` (a first-class QC outcome: the
defect is recorded but the beat survives via SFX/VO/a neighboring shot — see C4, §6);
*text_overlays* = burned-in text windows applied at assembly; *media_freeze* = a still
image held as a static clip (used for title cards and the "button" shots, because I2V
warps hands and text); *C14* = the assembler concatenates clips at **natural** length —
planned durations never frame-hold.

### URL legend (all verified HTTP 200 on 2026-11-25)

All ten files live in the blog's public drop zone, in the `Potato Wars Trilogy` folder
(URL-encoded as `Potato%20Wars%20Trilogy`). The pre-2026-11-23 flat URLs
(`Potato_Wars.mp4`, `potato-wars-v2*.mp4`, etc.) are 404 — do not cite them.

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

Per-shot tables below cite the variant code + start timestamp (e.g. `Cd1 @ 11.06`); the
code maps to the URL above. A-side timestamps are from the **reconstructed** shot plans
(the original prompts were lost; the plans were rebuilt from the published cuts) and are
marked "recon". B/C timestamps are **measured** from the archived assembly timelines.

---

## 1. Executive summary

Watch both, side by side:

- **Film 1:** [A1](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-1-potato-wars_original.mp4) · [B1](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-1-potato-wars_updated_draft.mp4) · [Cd1](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-1-potato-wars_revisited_draft.mp4) · [Cp1](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-1-potato-wars_production.mp4)
- **Film 2:** [A2](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-2-revenge-of-the-banana_original.mp4) · [B2](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-2-revenge-of-the-banana_updated_draft.mp4) · [Cd2](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-2-vegetables-strike-back_revisited_draft.mp4) · [Cp2](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-2-vegetables-strike-back_production.mp4)
- **Film 3 (new):** [Cd3](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-3-revenge-of-the-potato_revisited_draft.mp4) · [Cp3](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-3-revenge-of-the-potato_production.mp4)

**Verdict table** (one line per film × comparison):

| Film | A vs B — pipeline gain | B vs Cd — skill evolution | Cd vs Cp — production delta |
|---|---|---|---|
| **F1** | Real, but modest: cleaner prop text ("1980"), identity-correct duels with sparks, deterministic motion verification; draft-tier motion stays subtle (B1 S1 lid-open beat unrendered, AWN). | Big: new 9-beat structure (crawl → fall → escape → title → "button"), banana Obi-Wan + potato Luke cast, Mom's VO, 3 new gags; cost is more AWNs (static tails on S4/S5/S7). | Sharper, brighter, more dynamic (S5 motion blur, S6 anatomy fix) at 1080p; 47.1 s vs 47.5 s; defects inherited from the reused keyframes survive (S1 starfield fade, S7 static tail). |
| **F2** | Real: the original's three documented flaws (day/night jump, flattened perspective, over-asked explosion) are all absent in B2; B2 S3/S8 carry draft-tier AWNs (limb stubs, identity drift). | Big: Fruit Squadron, "I am your TOPPING!" double-VO, microwave Death Star, two-round duel, puppet-reveal as series device; 8 I2V clips passed first attempt. | 35.0 s → 44.3 s (+26 %), wan14b 720p clips + SeedVR2; S4 zero-motion AWN and S7 swarm-morph AWN (C6 budget exhausted); small-figure softness in Cp (S2). |
| **F3** | N/A — new film. | N/A — new film (baseline set by Cd3 itself: matched-pair S2/S10, audio-only scream, 10 beats). | 37.4 s → 47.9 s (+28 %, the documented C14 tier-change exception); draft S2/S10 pair adopted over a worse production regen; 4 of 10 production clips AWN-adopted under budget. |

**Bottom line:** the pipeline gain (A→B) is in *consistency and process*, not raw motion —
draft-tier LTXV clips are quiet. The skill evolution (B→C) is where the trilogy gets
funnier: more beats, more characters, implied gags that survive QC. The production delta
(Cd→Cp) is a clear quality step up (resolution, texture, dynamic motion) at ~$0.05 per
film of GPU cost, with the honest caveat that reusing draft keyframes inherits their
defects. Total GPU cost for all eight variants: **$0.178** (§6).

---

## 2. Film 1 — *Potato Wars* (A1 / B1 / Cd1 / Cp1)

### Variants

| Variant | URL | Duration | Video | Audio | Tier |
|---|---|---|---|---|---|
| A1 | [A1](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-1-potato-wars_original.mp4) | 44.42 s | 1920×1080 h264 24 fps | AAC 44.1 kHz stereo | original (2026-10-03) |
| B1 | [B1](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-1-potato-wars_updated_draft.mp4) | 27.25 s | 768×512 h264 24 fps | AAC 96 kHz stereo | draft (ltxv2b 768×512, no upscale) |
| Cd1 | [Cd1](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-1-potato-wars_revisited_draft.mp4) | 47.50 s | 1920×1080 h264 24 fps | AAC 96 kHz stereo | draft (wan14b 832×480 81f clips — the one draft rendered on the production model at 480p, no upscale) |
| Cp1 | [Cp1](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-1-potato-wars_production.mp4) | 47.13 s | 1920×1080 h264 24 fps | AAC 96 kHz stereo | production (wan14b 1280×720 81f + SeedVR2) |

(Note: A1's container is 1920×1080 as measured — the tasking note's "1024×768" was the
source-render figure; sha256 confirms the file is the exact 2026-10-03 original.)

### Per-shot table

C-script numbering (9 shots). A/B used the 7-shot original script; the mapping is noted.
A/B timestamps are reconstructed; Cd/Cp timestamps are measured (identical timelines —
Cp reuses Cd's shot structure).

| C shot | Beat | A1 | B1 | Cd1 | Cp1 | Per-shot notes (evidence: state QC + this review's vision) |
|---|---|---|---|---|---|---|
| S1 | Opening crawl | — | — | 0.00 (6.0 s) | 0.00 (6.0 s) | New in C. Cd/Cp visually identical: faint starfield + "A long time ago in a kitchen far, far away…" overlay (vision). Crawl is **static** drawtext — no scroll support in the pipeline (draft approximation, recorded on the card). kf AWN on the card: sparse stars + central blue dot (beat carried by overlay text). |
| S2 | The home planet (lunchbox) | A-S1 @ 1.0 recon | 0.00 | 6.00 | 6.00 | A: teal lunchbox, "1980" **distorted into the texture** (vision). B: green/brown box, "1980" **clean and legible** — first visible pipeline text win. Cd/Cp: moonlit shelf, dramatic light beam, nearly identical; Cp "sharp focus, smooth gradients". kf needed 3 attempts (kitchen clutter ×2 — C6 budget). |
| S3 | The standoff (duel) | A-S2 @ 4.0 recon | 3.88 | 11.06 | 11.06 | A's frame shows broccoli-Vader alone (wide duel in A spans 4–15 s). B: two-identity duel, sabers crossed, spark at clash — kf+clip PASS, but vision flags a **melted eye region** on the potato (draft tier). Cd/Cp: banana Obi-Wan + broccoli + potato watching — 3 characters (C5 limit), all identities correct; clip AWN: **no visible sparks** (sfx_saber_hum carries the beat — C4). |
| S4 | Spatula logic | A-S3 @ 18.0 recon | 7.76 | 16.12 | 16.12 | A: potato dual-wields saber+spatula vs Vader. B: solo hero shot, spatula in left hand (PASS; face "flatter" per vision). Cd: banana with **glowing blue plasma spatula** — the new gag; clip AWN: raise not animated, spatula already up by ~1 s (C6 2/2). Cp: same pose, "cleaner glow, smoother texture, sharper background" (vision) — production polish on an accepted static beat. |
| (merged into C-S4) | Spatula strike | A-S4 @ ~22.0 recon | 11.64 | — | — | The evolved script **merged the dual-wield (A-S3) and strike (A-S4) beats into the single "Spatula Logic" shot** — the strike itself was cut, and the spatula became the banana's weapon (the C-S4 plasma-spatula gag). B1 S4 renders the strike verbatim: PASS (card QC: spatula-strike progression across frames, clean impact sparks, both identities correct). |
| S5 | The turn (broccoli's arc) | — | — | 21.19 | 21.19 | New in C. Cd: static mid-clash pose (clip AWN: action in first half, static hold after — "continuous-motion prompt unreliable"). Cp: **heavy motion blur, banana recoiling** — the same beat reads dramatically more dynamic in production (vision). kf AWN inherited: saber in thrust, not "wide low arc". |
| S6 | The fall (banana down) | — | — | 26.25 | 26.25 | New in C — the emotional core. Hard-QC holds in both: banana clearly down, hat separate, broccoli looming, no warping (card QC). Vision: Cd's banana arm **melts into the saber hilt**; Cp "much more defined and structurally sound" — a concrete draft→production anatomy fix. |
| S7 | The escape (potato flees) | — | — | 31.31 | 31.31 | New in C. Cd: run collapses to static hold after one motion-blur frame; look-back present (AWN, C6 2/2; v2 plain-run fallback rejected for a red-saber artifact). Cp: "significantly higher image quality, stronger highlights, sharper textures" (vision); tail static-hold AWN recorded on the production card too. kf AWN: orange-tinted potato head (re-QC'd at production, accepted). |
| S8 | Title card | A-S7 @ 40.0 recon | 23.28 | 36.37 (7.0 s) | 36.37 (7.0 s) | A: yellow "POTATO WARS" / white taglines. B: same card, white title, subtitle order swapped (verbatim script, PASS). Cd/Cp: black screen at the sampled midpoint — the card's 7 s window holds title (36.67–39.77) **then** tagline+rating (39.97–43.07); overlays verified verbatim on the card ("COMING NEVER TO A TOY STORE NEAR YOU", "Rated T for Toys"). |
| S9 | The button (lid closes) | — | — | 43.37 (4.0 s) | 43.37 (4.0 s) | New in C — the "mic drop". media_freeze still (by design; I2V warps the lid beat). Cd: "1980" slightly soft; Cp: "slightly crisper" (vision). Mom's VO "Eat your broccoli." lands over the dark (TTS `doris_day`). Card P6: AWN — "screen going dark" not rendered; beat lives in still + VO + hard end. |
| (removed) | Blaster clash / hero close-up | A-S5 @ 32.0, A-S6 @ 37.0 recon | 15.52, 19.40 | — | — | The evolved script **cut Boba Feet** ("not in the original film and doesn't fit"). B still renders both beats verbatim: B1 S5 PASS (strongest motion of the set, 2.9–9.9/0.5 s frame-diff), S6 PASS (hero hold). Vision on B1 S5: potato identity drifted (mustache gone, bulbous nose, oversized blaster) — the exact defect class the C-script's canonical identity re-anchors (C3) were built to prevent. |

### Findings

**A vs B — pure pipeline gain.** Same script, new pipeline. Gains: (1) prop text — the
"1980" engraving goes from distorted (A) to clean (B); (2) identity — B's keyframes are
generated from canonical identity prompts and QC'd before any I2V submit, so both duel
identities hold with correct saber colors and a real spark at the clash (A's own 2026-11-04
QA had flagged helmet-shape drift and a "mossy" helmet texture); (3) process — B's card
records deterministic frame-diff motion verification that refuted two false "no motion"
vision verdicts (S2, S3). Losses: B is 27 s vs A's 44 s (the reconstructed plan is
tighter), B1's container is 768×512 (draft tier), and B1 S1's lid-open sub-beat was not
rendered (AWN — C4 implied). Verdict: **pipeline gain is real but modest at draft tier —
consistency and verification improved; raw motion did not.**

**B vs Cd — film-skill evolution.** The C script changes the story, not just the pixels:
7 → 9 beats; the lunchbox becomes a "home planet"; the banana (Obi-Wan) is added and Boba
Feet cut; the ending gains the crawl, the title/rating card, the "button", and Mom's VO.
Costs visible in QC: three more AWNs (S4 raise unanimated, S5 static tail, S7 run
collapse) — the draft pass still can't hold continuous motion (the same static-tail
behavior the ltxv drafts show in B1/F2/F3), and the C6 fix-forward
budgets (kf 3 / clip 2) were exhausted on S2, S4, S5, S7. The skill's answers — C3
identity re-anchors, C4 implied gags, C5 ≤3 characters/frame, C13 draft-then-final — are
all exercised in this film's state file.

**Cd vs Cp — production delta.** Same 9 keyframes (reused, re-QC'd 9/9), re-rendered at
wan14b 1280×720 81f, SeedVR2 1080p upscale, 47.13 s vs 47.50 s (Δ0.8 %). Note the near-zero
duration delta: unlike F2/F3, the Cd1 draft was already rendered on wan14b (832×480 81f,
5.0625 s clips — the ledger shows zero ltxv jobs under `pwv2-c1`), so the production pass
changed resolution and re-rolled the clips, not the clip lengths. Vision deltas:
S5 gains real motion blur (dynamic swing vs static pose), S6's melted arm is fixed, S7/S4
gain texture and lighting depth, S9's "1980" crispens. Inherited defects: S1's starfield
fades more post-upscale (AWN), S7's static tail persists (the clip was re-rendered, not
the beat). Final QC: 8 timeline points, 6 PASS + 2 AWN, 0 FAIL.

---

## 3. Film 2 — *Vegetables Strike Back* (A2 / B2 / Cd2 / Cp2)

### Variants

| Variant | URL | Duration | Video | Audio | Tier |
|---|---|---|---|---|---|
| A2 | [A2](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-2-revenge-of-the-banana_original.mp4) | 36.33 s | 1920×1080 h264 24 fps | AAC 44.1 kHz stereo | original (2026-10-03) |
| B2 | [B2](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-2-revenge-of-the-banana_updated_draft.mp4) | 29.13 s | 1920×1080 h264 24 fps | AAC 96 kHz stereo | draft (ltxv2b 768×512 clips, 1080p container) |
| Cd2 | [Cd2](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-2-vegetables-strike-back_revisited_draft.mp4) | 35.00 s | 1280×720 h264 24 fps | AAC 96 kHz stereo | draft (ltxv2b clips, 720p container) |
| Cp2 | [Cp2](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-2-vegetables-strike-back_production.mp4) | 44.29 s | 1920×1080 h264 24 fps | AAC 96 kHz stereo | production (wan14b 1280×720 81f + SeedVR2) |

(B2 and Cd2 were assembled into different container resolutions by their cards — the
*tier* is defined by the generation model and the upscale step, not the container.)

### Per-shot table

C-script numbering (9 shots); A/B used the 8-shot original script.

| C shot | Beat | A2 | B2 | Cd2 | Cp2 | Per-shot notes (evidence: state QC + this review's vision) |
|---|---|---|---|---|---|---|
| S1 | The return (banana on a spoon) | A-S1 @ 0.0 recon | 0.00 | 0.00 | 0.00 | A: banana intro in a **bright daytime kitchen** — the original's documented flaw #1 (day/night jump). B: moonlit, kf+clip PASS — flaw fixed by the "lock all shots to moonlit night" prompt rule. Cd/Cp: banana on a giant silver spoon before the glowing microwave "Death Star"; Cp "smoother, more consistent" (vision). |
| S2 | The squadron (fruit troops) | — | — | 3.88 | 5.062 | New in C. Cd: three fruit-headed astronaut toys (cherry lead, maroon berry, blueberry) sharp and well-defined (kf+clip PASS). Cp: same trio but **softer/blurrier, middle and right figures less distinct** (vision) — SeedVR2 softness on small figures; recorded as the production's visible cost. |
| S3 | Villain reveal (toaster) | A-S2 @ 3.0 recon | 3.88 | 7.76 | 10.124 | A: broccoli on a cutting board, bright, high-fidelity. B: back-turned, moody, "significantly darker, hazy" (vision) — identity held, detail lost at draft tier. Cd: tight close-up by a chrome toaster with red indicator — cleanest of the four panels (vision); clip PASS. Cp: attempt-2 clip (seed 43), 5/5 criteria PASS, "helmet held, reveal clean". |
| S4 | Duel — round 1 (potato on offense) | A-S3 @ 5.0 recon | 7.76 | 11.64 | 15.186 | A: banana vs broccoli clash, big central spark, bright kitchen. B: **identity drift** — banana loses mustache+hat, reads as "plain curved banana with a single eye" (vision); kf+clip PASS on the card (drift is within the brief's identity but visually regressed). Cd: potato Jedi vs Mandalorian-helmet broccoli, glancing spark — PASS. Cp: **AWN — both wan14b attempts produced zero motion** (static tableaux, C6 2/2 exhausted); the glancing-spark beat survives via SFX (sfx_sabers @ 15.35, sfx_spark @ 16.95). |
| S5 | Duel — round 2 (broccoli goes to town) | A-S4 @ 12.0 recon | 11.64 | 15.52 | 20.248 | A: duel continues (defeat beat follows). B: banana sitting/falling, dark, PASS. Cd: broccoli dominant, potato pushed back — PASS (kf v2 after a dual-saber artifact, C6). Cp: kf AWN inherited — **potato floats mid-air** (a keyframe trait, re-QC'd and accepted); clip attempt 2 PASS, "broccoli-dominant beat reads, motion present". |
| S6 | The escape (potato slips away) | A-S5 @ 18.0 recon | 15.52 | 19.40 | 25.310 | A: banana leaps over a toaster (the original's physical-comedy highlight). B: same leap, "grainier, limbs slightly melted" (vision) — PASS on the card. Cd: **beat replaced** — the potato runs while the broccoli's swing misses (the evolved script's "escape, not duel" joke); double VO lands here ("Luke… I am your TOPPING!" + "Nooooooo!"). Cp: same beat, PASS (4/4 criteria). |
| S7 | The strike (microwave burst) | A-S6 @ 24.0 recon | 19.40 | 23.28 | 30.372 | A: big yellow/red explosion with flying debris (over-asked by today's standards — C4). B: darker cutting-board duel, banana face "extremely distorted" (vision) — PASS on card. Cd: cherry hammering the microwave buttons, door open — C4 implied (impact + light only; kf v2 after a "giant unarmored cherry" artifact). Cp: **AWN — attempt 1 morphed the fruit swarm into a blurry mass during the light burst; attempt 2 adopted** (C6 2/2); microwave intact in every frame (targeted window QC). |
| S8 | Title card | A-S7 @ 30.0 recon | 23.28 | 27.16 | 35.434 | A: color-coded card (yellow "MR. BANANA HEAD" / green "BLACK ARMOR BROCCOLI HEAD" / "THE KITCHEN STRIKES BACK") — stronger design than B's uniform-white block (vision). B: verbatim text, PASS. Cd/Cp: "VEGETABLES STRIKE BACK / A POTATO WARS FILM" — identical in both (vision); retitled for the trilogy. |
| S9 | The reveal (hand on the stem) | A-S8 @ 34.0 recon | 25.28 | 31.04 (4.0 s) | 40.496 (4.0 s) | The franchise's best gag, now a series device. A: clean 3D hand on the broccoli stem. B: **reads like a photograph of physical prototypes** (vision) — the draft clip accidentally *enhanced* the meta-gag; card AWN (2-attempt budget, 75 % frame identity drift). Cd/Cp: hand grasping the broccoli stem over the black-armored figure, "visually nearly identical" (vision); media_freeze still (hand warps in I2V — by design), music hard-cut to silence. |

### Findings

**A vs B — pure pipeline gain.** The original's three *documented* flaws (from the
reconstructed plan's "known flaws" list) are the cleanest test: (1) day/night temporal
jump — fixed in B2 (all shots moonlit); (2) flattened perspective in the defeat shot —
B2 S4 PASS with explicit camera-height prompting; (3) the over-asked explosion — B2 keeps
impact+debris per C4. Vision adds: B2's draft-tier cost is visible (S3 hazy, S5 grainy
melted limbs, S6 distorted face, S8 photographic look) — the pipeline bought *consistency
and fixability*, and the draft model still shows its age on faces.

**B vs Cd — film-skill evolution.** 8 → 9 beats with a structural change: the hero no
longer wins the duel — he escapes during the villain's monologue ("funnier because the
broccoli is still unstoppable"), the Fruit Squadron and microwave Death Star are new
gags, and the double-VO "TOPPING" reveal is the film's centerpiece. QC-wise it's the
cleanest draft of the trilogy: **all 8 I2V clips passed first attempt** (two keyframes
needed one fix-forward each — C6 within budget).

**Cd vs Cp — production delta.** 35.0 s → 44.29 s (**+26.5 %** — wan14b 5.062 s clips vs
ltxv 3.88 s, plus the 4 s freeze). Production QC: 8 timeline points, 6 PASS + 2 AWN +
0 FAIL; S4's zero-motion and S7's swarm-morph are the recorded costs (C6 exhausted, beats
carried by SFX/light). VO re-mixed at production offsets (25.604/28.110 s). Documented
deviations: `upscale_each=true` 400'd at ComfyUI (same as C1) → per-shot SeedVR2
fallback; ACE-Step music worker down → deterministic fallback from the draft's approved
track (the "music dies at the hand" gag preserved).

---

## 4. Film 3 — *Revenge of the Potato* (Cd3 / Cp3 — new film, no A/B)

### Variants

| Variant | URL | Duration | Video | Audio | Tier |
|---|---|---|---|---|---|
| A3 | N/A — new film | — | — | — | — |
| B3 | N/A — new film | — | — | — | — |
| Cd3 | [Cd3](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-3-revenge-of-the-potato_revisited_draft.mp4) | 37.38 s | 1920×1080 h264 24 fps | AAC 96 kHz stereo | draft (ltxv2b clips, 1080p container) |
| Cp3 | [Cp3](https://choukalos.com/files/video/Potato%20Wars%20Trilogy/potato-wars-trilogy-3-revenge-of-the-potato_production.mp4) | 47.88 s | 1920×1080 h264 24 fps | AAC 96 kHz stereo | production (wan14b 1280×720 81f + SeedVR2) |

### Per-shot table

10 shots (the longest of the trilogy). A/B columns are N/A by definition.

| C shot | Beat | Cd3 | Cp3 | Per-shot notes (evidence: state QC + this review's vision) |
|---|---|---|---|---|
| S1 | Title card | 0.00 | 0.00 | "REVENGE OF THE POTATO" — visually identical in Cd/Cp (vision); clean white sans-serif, no artifacts. |
| S2 | The demand (Emperor Mom's plate) | 3.88 | 5.024 | The matched-pair "before" state (with S10). Cd: potato wedge + broccoli + half-eaten gummy bag + untouched sprout bowl (kf attempt 3, seed 424242); clip AWN — wedge flesh reads **pale/fruit-like** (both attempts, C6 2/2; MOM VO carries the beat). Cp: clip AWN — wedge **morph 3–5 s** (attempt 1 adopted); vision sees a smooth featureless "appendage" entering frame — that is the morph. Pair joint QC: PAIR MISMATCH (bag position/background differ) → AWN, C6 pair budget 3 exhausted. |
| S3 | Squad huddle (gummy bears) | 7.76 | 10.048 | Cd: exactly 3 bears (red/green/purple) + starfighter + blender lid (kf attempt 2); clip PASS. Cp: same scene, "cleaner, sharper, more consistent smooth surface" (vision); clip AWN — temporal freezing 2–4 s + purple bear's inward-point gesture at the tail (C6 2/2; attempt 2 OOM'd before generation — infra, not counted). |
| S4 | The assault (red bear vs blender lid) | 11.64 | 15.072 | Cd: red bear + starfighter flying at the giant lid, moonlit (kf+clip PASS). Cp: kf AWN — bear reads as a **fused amorphous mass** attached to the cockpit (owner-approved draft note); clip PASS (4/4). Vision: composition identical Cd/Cp; Cp darker/hazier. |
| S5 | The explosion (lid pops) | 15.52 | 20.096 | C4 implied (impact + burst only). Cd: lid floating with sparks/juice droplets — dynamic (vision). Cp: at the sampled mid-frame the lid is **seated and static** (vision) — the beat is in the clip's motion, which the card's clip QC verified PASS (4/4 criteria); single-frame sampling can't show it. |
| S6 | The enemy (sprout stormtroopers) | 19.40 | 25.120 | Cd: exactly 2 armored sprout figures marching (kf attempt 2); clip PASS. Cp: same two figures, "noticeably darker, cooler tone" (vision); clip PASS (5/5). Kid VO "Ew… they stink!" lands here. |
| S7 | Duel — round 1 (potato rocking his world) | 23.28 | 30.144 | Cd: mid-clash with sparks, both identities correct (kf+clip PASS). Cp: sampled frame shows the **aftermath** (broccoli down, potato victorious) — the duel beat is earlier in the clip; card clip AWN (beat clean 0–2 s, static aftermath tail 2–5 s, C6 2/2). Vision notes the blue-saber hilt design changed between variants (re-rendered clip, same kf). |
| S8 | Duel — round 2 (final thrust) | 27.16 | 35.168 | C4: the scream is **audio only** (SFX at 27.6 s draft / re-pointed in Cp) — never ask the model for a screaming face. Cd: kf attempt 1 FAIL (static standoff) → attempt 2; clip PASS with **neutral expressions** (C4 confirmed). Cp: clip AWN — **mustache identity drift on the potato for ~1 s** (attempt 2 adopted); vision: Cp reframes to a tight over-the-shoulder with the new mustache — the drift is visible and recorded. |
| S9 | The escape (ship leaves the table) | 31.04 | 40.192 | Cd: toy ship above the looming wooden table, moonlit (kf+clip PASS). Cp: "smaller, less distinct, darker" (vision) — SeedVR2 softening on a small bright object; clip PASS (4/4). The scale trick (kitchen table = Death Star) pays off here. |
| S10 | The reveal (the final plate) | 34.92 (2.5 s) | 45.216 (2.5 s) | The matched-pair "after" state — still + media_freeze (2.5 s, measured exactly), **no I2V job by design**. Cd: empty plate, crumpled empty gummy bag, untouched sprouts (kf attempt 2, seed 424242 — same seed as S2). Cp: kf AWN — sprout bowl contains **broccoli mixed with sprouts** + extra props; the production regen round fixed S10's bowl but **broke the S2/S10 composition match**, so the draft pair was adopted (pair budget exhausted, recorded in `qc.pair_regen`). MOM's "EAT YOUR VEGGIES, YOUNG MAN!!!!" over the hard-cut silence. |

### Findings

**Cd vs Cp — production delta.** 37.38 s → 47.88 s (**+28.1 %** — the documented C14
tier-change exception: natural wan14b clip lengths vs ltxv, recorded as a gate note
rather than silently accepted). Production QC: 8 timeline points, 5 PASS + 3 AWN + 0
unresolved FAILs (the S8 collapse beat verified present at 35.7/36.1 s after the initial
sample point proved to be post-action). The film's defining technique — the S2/S10
matched pair (same seed 424242, S10 generated first) — survived the production re-QC only
by *keeping the draft pair*: the production regen improved S10's content but broke the
cross-shot composition match that makes the reveal work. That is the clearest
demonstration in the trilogy that **keyframe-level consistency is the asset; I2V is
re-rollable**.

**Cross-trilogy consistency (new-film check).** Contact sheets across the three C films:
- **Potato Luke** (Cp1 S7 / Cp2 S4 / Cp3 S7): "character models remain consistent across
  all panels — brown potato head, white robe, mustache, blue saber" (vision); the mustache
  drift in Cp3 S8 is the one visible exception (recorded AWN).
- **Dark Broccoli** (Cp1 S3 / Cp2 S3 / Cp3 S7): black tactical helmet + red saber holds
  across all three; armor styling drifts (Vader-cape → Mandalorian-helmet) per film's
  identity prompt — expected, each film's `characters.md` block is canonical for that film.
- **Gummy bears** (Cd3/Cp3 S3–S4): identities consistent Cd→Cp, with Cp showing "more
  distinct highlights and translucency" (vision) — the production tier's clearest
  material win.

---

## 5. Cross-film assessment (the four questions)

**Q1 — B drafts vs published originals A: pure pipeline gain?**
Yes, and it is specifically a *consistency + process* gain. Text rendering improved
(A1's "1980" distorted → B1 clean; title cards verbatim in both B films). Identity
holding improved (canonical prompts + pre-I2V keyframe QC; A1's documented helmet drift
absent in B1). The three documented A2 flaws were all fixed in B2 by prompt discipline
(moonlit lock, explicit camera height, C4 implied explosion). What did *not* improve at
draft tier: face quality under draft LTXV (B2 S6 distorted face, B1 S5 identity drift in
the blaster shot) and motion amplitude (B1 S1 lid beat unrendered; B2 S3 limbs simplified
to stubs). The pipeline also gained *verification* the originals never had: deterministic
frame-diff motion checks, per-shot QC verdicts in durable state, and a job ledger.

**Q2 — C drafts vs B drafts: film-skill evolution on the five dimensions?**

- **Consistency:** the C scripts centralize identity (one `characters.md`, canonical
  identity blocks re-anchored into every kf *and* i2v prompt — C3), cap frames at 3
  characters (C5), and add the matched-pair technique (F3 S2/S10, same seed). Result:
  three-film cast coherence (potato/broccoli/gummy all track across films, §4), with the
  residual drifts (Cp3 S8 mustache, Cd1 S7 orange head) caught and recorded by re-QC
  rather than shipping silently.
- **Motion:** the C scripts specify *one action per shot* (a raise, an arc, a run, a
  thrust) instead of the originals' multi-beat descriptions — which the draft model can
  actually render. Draft-tier tails still go static (Cd1 S5/S7, Cp2 S4 zero-motion), but
  the beats survive via C4 implied gags + SFX, and the production tier recovers real
  motion (Cp1 S5 blur, Cp3 S7–S8 action windows).
- **Text:** `text_overlays` with verbatim transcription at P6 (all end cards verified
  word-for-word across the trilogy); the crawl is a static approximation (no scroll
  support — recorded, not hidden); title cards are artifact-free in every variant.
- **Timing:** C14 (natural clip lengths, never estimates) + the P6 numeric gate
  (duration range, last-VO-end and last-overlay-end fit inside the cut) replaced guesswork
  with measured timelines — every per-shot start time in §2–4 is measured, and the
  draft→production duration deltas (+0.8 % / +26.5 % / +28.1 %) are recorded gate notes,
  not surprises.
- **Gags:** the evolution is structural. A's gags were visual accidents of the model; B
  kept them verbatim; C *designs* gags the pipeline can survive: the TOPPING reveal (VO,
  not face), the microwave Death Star (impact + light, C4), the audio-only broccoli scream
  (C4), the lunchbox "button" (still + VO), and the puppet-reveal as a franchise device
  (still + music cut). `ACCEPTED-WITH-NOTE` as a first-class QC outcome (C4) is what lets
  a beat be "the SFX carries it" instead of a FAIL.

**Q3 — C production finals vs C drafts: draft→production delta?**
Uniform direction, honest magnitude: resolution 720p-class → 1080p (SeedVR2), and for the
two ltxv drafts (F2, F3) clip length 3.88 s → 5.02–5.06 s (wan14b 81f); film length
+0.8 %/+26.5 %/+28.1 % (F1's draft was already wan14b 81f, so its delta is a resolution
pass, not a length pass). Gains: texture and
lighting depth (F1 S4/S7), anatomy fixes (F1 S6 arm), dynamic motion where the draft was
static (F1 S5), material translucency (F3 gummies). Costs: small-figure softening (F2 S2
squadron, F3 S9 ship), inherited keyframe defects (F2 S5 float, F3 S10 bowl), and two
zero/low-motion production clips (F2 S4, F3 S7 tail) where the *draft* clip had motion —
wan14b is not monotonically better per shot, which is exactly why the C6 bounded budget +
AWN adoption exists. Net: production is the version to publish; draft is the version to
*decide with* (C13), and the owner sign-off gate between them (human gate 2, 2026-11-24)
is what made that two-pass structure safe.

**Q4 — skill + pipeline commentary** — see §6.

---

## 6. Skill + pipeline commentary

### media-film skill evolution (what the trilogy proved)

The skill's **five survival rules** (R1 state-on-disk after every submit, R2 4-attempt
retry wrapper on every MCP call, R3 timeboxed chunks, R4 resume-from-ledger, R5 queue
management) were load-bearing, not decorative: the F3 production survived two external
GPU OOM waves via probe-gated resubmits (R1/R5), a crashed F3 keyframe job was recovered
via ledger adopt (R4), and the 60 s gateway timeouts hit throughout (R2).

The **C1–C14 production lessons** (baked into the skill 2026-11-19, from the 2026-11-17
36-shot film) each show up in the trilogy's state files:

- **C1/C2** (single-source state + shot-card schema + `validate_state.py` preflight):
  every card ran the validator; the B2 QA round found a fix-forward script that had
  dropped two kf verdicts — the schema made that recoverable and auditable.
- **C3** (identity re-anchor in every i2v prompt): the B1 S5 drift (mustache gone, nose
  bulbous) is the defect class this prevents; C films re-anchor per shot and their drift
  is an order of milder (one mustache, one orange head — both caught).
- **C4** (implied gags + `ACCEPTED-WITH-NOTE` first-class): used in *all three* C films
  (F1 S1 lid, F2 S7 microwave, F3 S8 scream, F1 S9 button) — the gags shipped because the
  beat could be carried by SFX/VO when the render couldn't hold it.
- **C5** (≤3 characters/frame): F1 S3 is exactly 3 (banana/broccoli/potato); F2 S2's
  squadron is 3 fruits.
- **C6** (bounded fix-forward: kf 3 / clip 2 / audio 2): exhausted on F1 S2/S4/S5/S7,
  F2 S5/S7 kfs, F2 S4/S7 clips, F3 S2/S3/S7/S8 clips and the S2/S10 pair — every
  exhaustion is recorded with the adopted attempt and the reason.
- **C7** (batch vision QC): used as multi-frame batched calls on clips; this review's
  contact sheets are the same idea applied cross-variant.
- **C8** (assemble preflight): every card ran path checks before assembly.
- **C9/C10** (22050 Hz probe before `asetrate`; `amix normalize=0` + level gate): the
  VO mixes in all three C films were probed and level-gated (F2 speech region mean
  −15.1 dB, max −0.0 dB).
- **C11/C12** (canonical audio keys; raw-text prompt getter): audio records are uniform
  across the 5 state files.
- **C13** (draft-then-final): the whole B→Cd→Cp structure *is* C13 at trilogy scale —
  three draft cuts passed P6 and got owner sign-off ("I sign off on all the drafts.",
  chuck, 2026-11-24) before a single production frame was rendered.
- **C14** (no frame-hold; natural lengths; VO/overlay fit gate): the +26.5 %/+28.1 %
  production deltas were caught by the numeric gate and recorded as the documented
  tier-change exception, with SFX/VO re-pointed to the *measured* upscaled boundaries.
- **A2/D1** (fan-out cap 8–12; per-shot auto-retry + card preflight): the 5-in-flight
  cap and per-shot retry discipline are visible in the ledger (no orphaned in-flight
  jobs under any of the five client tags).

**What the trilogy would add to the skill next:** (a) a *matched-pair* recipe as a
first-class plan construct (generate the "after" shot first, same seed, joint QC) — it
worked, but it was improvised in F3; (b) a *production-clip regression check* — when a
re-rendered clip loses motion the draft had (F2 S4), compare against the draft clip's
frame-diff before adopting; (c) small-figure *upscale softness* is a recurring SeedVR2
cost (F2 S2, F3 S9) — worth a per-shot "detail-critical" flag.

### media-pipeline updates (what the trilogy ran on)

- **720p draft/production tiers.** Draft = `ltxv2b` (LTXV 2B) 768×512, 97f/25 fps, ~4 s
  clips, ~8 s/clip GPU. Production = `wan14b` (Wan 2.2 14B) 1280×720, 81f (4n+1), 16 fps,
  ~5 s clips. The 720p production tier was only possible after the **Q8_0 GGUF promotion
  (2026-11-22, from Q5_K_M)** and the 2-GPU host (since 2026-11-14; the pipeline runs on
  the RTX PRO 4000 24 GB): 1280×720/81f peaks at 19,577 MiB with CPU offload, ~55
  min/clip. (720p had failed the VRAM gate on 2026-10-25 on the single-GPU host — the
  tier did not exist until the hardware + quantization both moved.)
- **qwen21 keyframes.** Qwen-Image-2.1 has been the default keyframe model since
  2026-09-23 and was vision-verified as the best available keyframe model on 2026-11-22
  (beats `legacy` Qwen-Image-2512 Q4_0/Q6_K at 720p). All 43 draft keyframes across the 5
  B/C drafts (7+8+9+9+10, reused and re-QC'd at production) are qwen21 at 1280×720 — the
  production tier *reuses* the draft's keyframes (re-QC'd), which is what makes the
  draft→production delta a clean single-variable comparison.
- **SeedVR2 upscale.** `media_upscale_video(pipeline="b")` (SeedVR2 3B, ~5 min/shot)
  produced the 1080p finals. The `upscale_each=true` assemble path 400'd at ComfyUI
  `/prompt` on all three production cards (documented upstream fault) → the deterministic
  fallback (per-shot SeedVR2 + assemble `upscale_each=false`) was used everywhere; 27
  upscale jobs (9 per C film) in the ledger.
- **Orchestration/queue (M1–M5, landed 2026-11-19).** M1 assemble duration hold/trim +
  `duration_adjustments` (the C14 root cause — planned durations now actually hold/trim
  instead of being ignored); M2 `media_kill_job` (queued-only kill — used for the
  superseded/orphaned jobs, e.g. C1's duplicate S7); M3 `media_queue_status` (FIFO
  visibility, `oldest_queued.waited_s` — checked at every preflight); M4 `status=running`
  accuracy fix (the ledger no longer under-reports in-flight work); M5 job-progress field
  for long assembles. The 6-slot global queue (1 running + 5 queued, 503 +
  `retry_after_seconds` when full) is why the R5 queue-management rule and the 5-in-flight
  submission cap exist.
- **Ledger.** Durable, restart-surviving, 14-day retention; `media_list_jobs(client=…)`
  with exact-match client filter is the resume/audit backbone (R4) — this review's own
  per-client sweep (224 jobs) is the same query the cards' closeout sweeps ran.

### Production ledger summary (this review's sweep, 2026-11-25)

Pulled from the durable ledger via `media_list_jobs` (exact-match client, per-client
sweep; `done` status — failed jobs are $0 and documented per card). Reconciled against an
independent most-recent-200 sweep: exact match on c1/c2/c3 counts.

| Client tag | Film/phase | Jobs | Models (count) | GPU time (Σ duration_s) | Cost (Σ cost_usd) | Window (first→last done) |
|---|---|---|---|---|---|---|
| `pwv2-b1` | F1 B draft | 23 | ltxv-2b×6, qwen-image-2.1×6, ffmpeg×2, ace-step-1.5×5, mmaudio×4 | 477 s | $0.0135 | 11-23 01:29 → 01:47Z |
| `pwv2-b2` | F2 B draft | 24 | ltxv-2b×9, qwen-image-2.1×11, ffmpeg×1, ace-step-1.5×1, mmaudio×2 | 601 s | $0.0166 | 11-23 00:25 → 01:05Z |
| `pwv2-c1` | F1 Cd + Cp | 54 | wan14b(Q8)×16, qwen×13, seedvr2×9, ffmpeg×9, mmaudio×4, ace-step×2, xtts×1 | 44,577 s (~12.4 h) | $0.0464 | 11-23 02:06 → 11-24 14:02Z |
| `pwv2-c2` | F2 Cd + Cp | 53 | wan14b(Q8)×13, qwen×11, ltxv-2b×8, seedvr2×9, ffmpeg×5, mmaudio×4, xtts×2, ace-step×1 | 54,885 s (~15.2 h) | $0.0447 | 11-23 05:20 → 11-25 05:43Z |
| `pwv2-c3` | F3 Cd + Cp | 70 | qwen×18, wan14b(Q8)×14, ltxv-2b×10, seedvr2×9, ffmpeg×6, mmaudio×5, xtts×3, ace-step×1, qwen-2512×4 | 57,642 s (~16.0 h) | $0.0564 | 11-23 12:34 → 11-25 23:15Z |
| **Total** | 8 variants | **224** | | **~43.9 h GPU** | **$0.1776** | |

The C14-era lesson holds at trilogy scale: the expensive pole is I2V+upscale (wan14b
720p ~55 min/clip × ~24 production clips + 27 SeedVR2 passes), while keyframes, audio, and assembly
are minutes — which is exactly the economics the two-tier draft/production structure
exploits.

---

## 7. Honesty corner

What is still imperfect:

1. **Draft-tier motion is the weak link.** LTXV 768×512 clips go static in their second
   half more often than not (F1 S5/S7, F2 S4 at *production* tier too). The beats survive
   (C4 + SFX), but a viewer comparing Cd1 and Cp1 shot-by-shot will notice the drafts are
   often posed, not performed.
2. **SeedVR2 softens small figures.** The F2 Fruit Squadron and F3 toy ship read blurrier
   in the 1080p finals than in their drafts. Upscaling is not a detail source.
3. **Keyframe reuse inherits defects.** The production tier re-renders clips, not
   keyframes — so the F2 S5 floating potato and the F3 S10 sprout-bowl defect ship in the
   finals. The F3 pair episode shows the fix (regen the pair) can *worsen* cross-shot
   consistency; there is no clean automated answer yet.
4. **Single-frame sampling.** This review's vision pass samples one mid-shot frame per
   shot per variant. Motion claims therefore lean on the cards' recorded deterministic
   frame-diff data and clip-level QC, not on this review's own temporal sampling.
5. **A-side timestamps are reconstructed.** The originals' prompts were lost; the A/B
   shot plans were rebuilt from the published cuts (2026-11-22). A-side per-shot start
   times are therefore storyboard estimates, not measured cut points.
6. **A1 resolution note.** The tasking brief listed A1 as 1024×768; the measured file
   (sha256-verified identical to the 2026-10-03 original) is a 1920×1080 container. The
   measured value is used here.
7. **Container resolution varies by card at draft tier** (B1 768×512; B2/Cd1/Cd3 1080p;
   Cd2 720p) — the *tier* is defined by generation model + upscale step, and the
   differences are recorded rather than normalized.
8. **Ledger sweep is `done`-status.** Failed jobs (e.g. F2's 3 failed music jobs, F3's
   OOM'd attempt 2 on S3) are $0 and documented in the cards' states; they are not in
   the counts above. The `media_list_jobs` API also ignores `offset` (a client-side
   pagination gap) — the per-client exact-match sweep sidesteps it.
9. **The vision model had a transient outage mid-run** (LiteLLM 400 "invalid model name"
   on matrix-coder during the F2 pass); the affected calls were retried after recovery —
   no finding in this document was taken from a degraded response.
10. **Nothing here is published.** This document is archived to the NAS as a candidate
    blog post; the 8 variant videos are public from their own cards, and this card
    published nothing new to the media drop.

---

## 8. Sources

**Public cuts (all HTTP 200 at preflight 2026-11-25 and re-verified at write time):**
A1/A2/B1/B2/Cd1/Cd2/Cd3/Cp1/Cp2/Cp3 — the ten URLs in the §0 legend. A1 sha256
`82a72ce1…af94c` and A2 sha256 `7e574a0f…5d44d` match the 2026-10-03 publish records.

**State files (QC verdicts, timelines, job IDs, audio records):**
- B1: `/workspace/potato-wars-v2/B1-potato-wars/state.json` (container home; NAS mirror
  `/media-store/potato-wars-v2/b1/state.json`, byte-identical)
- B2: `/workspace/task-3/B2-banana/state.json` (NAS mirror `/media-store/potato-wars-v2/b2/state.json`)
- Cd1: `/media-store/potato-wars-v2/c1-draft/state.json` (+ `REVIEW_PACK.md`)
- Cp1: `/media-store/potato-wars-v2/c1/state.json` (production phase; `draft-state.json`,
  `qc-report.md`, `GATE_REPORT.md` alongside)
- Cd2: `/media-store/potato-wars-v2/c2-draft/state.json`
- Cp2: `/media-store/potato-wars-v2/c2/state_prod.json` (+ `qc-report.md`)
- Cd3: `/media-store/potato-wars-v2/c3-draft/state.json` (+ `REVIEW_PACK.md`)
- Cp3: `/media-store/potato-wars-v2/c3/state.json` (+ `qc-report.md`)

**Scripts (beat maps):**
- `originals/Potato_Wars_original.md` (7 shots, FROZEN, reconstructed 2026-11-22)
- `originals/Potato_Wars_Revenge_of_the_Banana_original.md` (8 shots, FROZEN, reconstructed 2026-11-22)
- `evolved/01_movie1_potato_wars.md` (9 shots), `evolved/02_movie2_vegetables_strike_back.md` (9 shots),
  `evolved/03_movie3_revenge_of_the_potato.md` (10 shots), `evolved/characters.md` (identity source of truth)
  (all under `/workspace/potato-wars-v2/`)

**Ledger:** `media_list_jobs` (mcp_media via the LiteLLM MCP gateway at
`llm.choukalos.com/mcp/`), exact-match client sweep over
`pwv2-{b1,b2,c1,c2,c3}/<suffix>` candidates derived from the state files, `status=done`
(+ `failed` for audio/assemble candidates — none found), 2026-11-25; reconciled against
the most-recent-200 unfiltered sweep (exact match on c1/c2/c3).

**A-baseline vision references (2026-11-04):** `/workspace/vision/potato_wars/` (13
timestamped frames + report) and `/workspace/vision/potato_wars_revenge_of_the_banana/`
(11 timestamped frames + report).

**This review's vision pass:** 8 variant cuts → one mid-shot frame per shot at the
measured shot midpoints (static ffmpeg, imageio-ffmpeg 9.0.2) → 33 labeled 2×2 contact
sheets (drawtext labels, 640×360 cells) → `mcp_vision` `vision_analyze_image`
(matrix-coder) per sheet, 2026-11-25. Findings: per-shot notes in §2–4; raw reports
retained in the task working directory.

**Reference docs (skill + pipeline commentary, §6):**
- `agents-skills/media-film/SKILL.md` (R1–R5, P0–P7, R6 QC gates) +
  `references/pipeline-contract.md` (updated 2026-11-21: Q8_0 promotion, 720p tiers,
  qwen21, M1–M5, queue model)
- `docs/media-mcp-handoff.md` (pipeline updates 2026-09-07 / 09-23 / 10-31: qwen21
  default, wan14b/ltxv2b model selection, SeedVR2 upscale)
- `docs/matrix_media_pipeline_improvements_handoff.md` (M1–M5 spec, landed 2026-11-19)
- `proposals/archive/2026-11-19-tier2-media-film-production-lessons.md` (C1–C14, A2, D1)

**Timeline anchors:** qwen21 default 2026-09-23 · 720p VRAM-gate failure 2026-10-25 ·
wan14b default 2026-10-31 · 2-GPU host 2026-11-14 · M1–M5 + C-lessons landed 2026-11-19 ·
Q8_0 promotion + 720p enablement 2026-11-22 · B/C drafts 2026-11-22/23 · owner sign-off
2026-11-24 · production finals 2026-11-24/25.
