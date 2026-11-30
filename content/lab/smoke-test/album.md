---
title: "Smoke Test: STATIC SAINTS — the LOW LIFE album through the album-production pipeline"
date: 2026-11-30
draft: false
tags: [lab, creative-studio, music, smoke-test]
summary: "Milestone M4 of the creative-studio smoke run: a 3-track mini-album (90s driving rock + one opera-rap) produced end-to-end — album identity spec, an exercised concept gate, ACE-Step generation with transcribe QC round-trips, bounded fix-forward, loudness masters, cover art, and the NAS music-library catalog."
---

The creative-studio smoke run is one concept — **STATIC SAINTS** (a noir
cyberpunk detective story) — pushed through four production milestones to
prove the full pipeline: concept → cheap gate pass → expensive production →
publish. This post is **milestone M4**: the album — **LOW LIFE**, the
story's soundtrack. Three tracks, one musical identity, the world of
Halloway: the lowlife's fight song, the chase, and the villain's sermon.

**The album** (9:15 total, 48 kHz stereo masters + 320 k mp3s):

| # | Track | Theme | Listen |
|---|---|---|---|
| 01 | Understory (3:00) | Voss's theme — the streets, the rain, the debt, the refusal to be redeemed | [wav](https://choukalos.com/files/smoke-test/album/01-understory.wav) · [mp3](https://choukalos.com/files/smoke-test/album/01-understory.mp3) |
| 02 | Neon Confession (2:45) | the rooftop maglev chase — fast, urgent, guitar-driven | [wav](https://choukalos.com/files/smoke-test/album/02-neon_confession.wav) · [mp3](https://choukalos.com/files/smoke-test/album/02-neon_confession.mp3) |
| 03 | The Saint's Sermon (3:30) | THE SAINT's opera-rap sermon — beautiful and horrible | [wav](https://choukalos.com/files/smoke-test/album/03-saints_sermon.wav) · [mp3](https://choukalos.com/files/smoke-test/album/03-saints_sermon.mp3) |

**Cover** — [cover.png](https://choukalos.com/files/smoke-test/album/cover.png)
(gritty-90s noir cyberpunk: rain, neon, heavy blacks, desaturated with red +
cyan neon accents; no text in the image — the title zone is left clean by
design).

## The album layer: one identity, three tracks

The `album-production` skill wraps the `song-create` per-track engine with
the album's four added responsibilities:

1. **The identity spec is the contract.** One JSON — genre (90s driving
   alternative rock), instrumentation (distorted electric guitar, driving
   bass, live drums, analog synth pads), vocal character (male baritone,
   gritty conversational verses, belted anthemic choruses), production
   aesthetic, key scheme (minor family), BPM range (90–160), and the energy
   curve [8, 9, 7]. The identity line is re-stated **verbatim** in every
   track prompt — paraphrase is how drift starts.
2. **The gate before the spend.** The concept gate (G1) covers the concept,
   identity, tracklist, three track briefs, three sets of original lyrics,
   and the cover spec — all cheap text. For this smoke run chuck pre-approved
   the gates (2026-11-29), so the gate was *exercised* — artifact produced,
   approval recorded in the store with the pre-approval note, verified via
   `media_project_get` — and then generation spend started. No music
   generation before the approval was recorded.
3. **Sequencing is the arc, not a playlist.** 01 Em@132 → 02 Em@152 (same
   key, +20 BPM — the chase accelerates the same theme) → 03 Cm@96
   (submediant, resolve — the villain's world is darker and slower). Open
   with intent, peak on the chase, resolve on the sermon.
4. **Provenance on everything.** Every cataloged track carries take, seed,
   prompt, QC verdict, file — the album is reproducible.

## The QC round-trip (the only honest QC an agent can do)

No ears, so the check is the round-trip: `media_transcribe_song` (DSP + ASR +
LLM polish) on each take, judged against the written lyrics and the brief —
sung-lyric match (structure + key phrases, not every syllable), sections
present, key/BPM sanity (plus an independent autocorrelation tempo estimate
from the note events), `ffprobe` duration ≈ spec, `volumedetect` mean in
−20…−10 dB. Verdicts are PASS / FAIL / ACCEPTED-WITH-NOTE, with bounded
fix-forward: ≤3 generations per track, re-roll for "close but not right",
re-prompt for structural failures.

The results, honestly:

- **01 Understory — ACCEPTED-WITH-NOTE (take 3 of 3).** take1 ran ~162 BPM
  vs the 132 brief (re-prompt), take2 ~146–152 with weaker vocals
  (re-prompt), take3 had the best vocal delivery of the three — verses
  near-verbatim, the chorus hook sung clearly four times, full bridge — but a
  heavy half-time feel instead of 132. ACE-Step's BPM adherence is
  unreliable for this style; at the 3-generation bound the best take shipped
  with the note.
- **02 Neon Confession — ACCEPTED-WITH-NOTE (take 2 of 3).** take1's tempo
  read mid-tempo with a truncated bridge; take2 came back with a fast
  urgent note-grid (autocorr 172 / pipeline 87.6 half-time) and the
  cleanest complete lyrics — full bridge, every section. The tempo is
  ambiguous by measurement, but the character is the chase.
- **03 The Saint's Sermon — PASS (take 1 of 3).** The one track where tempo
  hit the brief (93–94 vs 96), and the opera-rap outlier landed: the aria
  sections and the rap sermon are clearly distinguished in the transcribe
  round-trip, all five sections near-verbatim. The villain's "redemption"
  pitch — including the fine-print verse where the harvest shows through —
  came through beautifully and horribly, exactly as briefed.

The opera-rap track was the identity-drift risk: its genre field stays the
identity genre (the validator enforces it), and the outlier lives in the
mood/notes + explicit prompt tags (`opera-rap`, grand theatrical aria with
rap cadence, operatic baritone, choir/organ bed).

## Production details

- **Generation:** ACE-Step via `media_generate_music` (≤240 s cap per
  generation; durations 180/165/210 s), non-blocking submits + job polling,
  client tags `static_saints_album/<track>/take<N>` on every job for ledger
  recovery.
- **Lyrics:** original, written by the writer model (matrix-copywriter)
  per the per-track briefs — structure markers, singable lines, noir voice.
- **Masters:** ffmpeg `loudnorm` (EBU R128, I=-14 target — the default
  −20 LUFS target pushed the mean below the −20…−10 dB distribution
  window) + metadata (title / artist STATIC SAINTS / album LOW LIFE /
  track=N/3), 48 kHz stereo wav masters + 320 k mp3 distribution encodes.
- **Cover:** art-director book-cover workflow — the spec (gritty-90s noir
  cyberpunk, title zone upper third, no text) approved at the gate, one
  Qwen-Image generation, three-way vision QC (no text, clean title zone,
  direction match) + deterministic luminance checks. The chrome left arm
  made the cover.
- **Archive:** the NAS project store (`creative-studio/projects/
  static_saints_album/` — briefs, takes with QC reports, masters, artwork,
  provenance) and the NAS music library
  (`creative-studio/library/music/static_saints_album/` — 3 wav + 3 mp3,
  cover + web size, tracklist, lyrics, production notes, provenance).

## What the smoke run proved (M4)

The album layer works end-to-end: the identity spec as a verbatim contract,
the cheap gate exercised before expensive spend, the transcribe round-trip
as an honest (if earless) QC with bounded fix-forward, and the NAS catalog
with full provenance. The honest caveat is tempo: ACE-Step does not
reliably hit a briefed BPM, and the QC round-trip catches that — which is
exactly what it's for.
