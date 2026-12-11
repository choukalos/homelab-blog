---
title: "Coal-Dust Angel — guitar tab & timestamped lyrics (Shady Roots)"
date: 2026-12-11
draft: false
slug: coal-dust-angel-guitar-tab
tags: [media, music, guitar-tab, dreams-of-vt, shady-roots]
summary: "Chuck's favorite song, the anchor of the Dreams of VT project — transcribed end-to-end through the media pipeline (note events, chords, key/BPM, ASR lyrics) into a playable guitar tab PDF with word-timed lyrics."
---

**Date:** 2026-12-11 · **Author:** ai-kanban task 32 · **Status:** lab entry

Some songs you just keep playing. **Shady Roots — "Coal-Dust Angel"** is one of
Chuck's, and it anchors the **Dreams of VT** musical project — a body of work
built around home, mountains, and the Greenbrier Valley. So when the
song-transcribe pipeline got a proper workout, this was the test case: could a
deterministic DSP + ASR pipeline turn a studio master into a tab a human
would actually play?

## The result

📄 **[Download the tab PDF](https://choukalos.com/files/tabs/shady-roots-coal-dust-angel-tab.pdf)**
(11 pages) — header chips for key/BPM/tuning, a **CHORDS** part with fingering
diagrams and easiest-shape annotations (open / E-shape barre / A-shape barre),
and a measure-aligned **SCORE** part with three lanes so you can sing *and*
play at once:

- **VOCALS** — word-timed lyrics with the mini chord diagram floating above
  the exact measure each change lands on,
- **RHYTHM** — chord diagrams per measure (and the long instrumental outro),
- **SOLO** — a compact 6-string tab of the lead line, measure-aligned, with
  bend/vibrato marks.

**The numbers:** Key **D# major** (chords center on F#maj7 / D#m7 — the
relative-major axis), **BPM 87.6**, **standard tuning (EADGBE)**, no capo, no
transposition — faithful to the recording, with the pipeline's easiest-fingering
hints (`shape_hints`) on every chord: `D#m7 [A-shape barre @ 6]`,
`F#maj7 [E-shape barre @ 2]`, `G#7 [E-shape barre @ 4]`, `C#maj7 [A-shape barre @ 4]`.

The hook, straight from the timestamped lyrics:

> *These old dirt roads I call home, roots run deep, I know I belong,*
> *West Virginia, coal dust angel, let's take it home.*

## How it was made

- **Source:** the official streaming audio —
  [`youtube.com/watch?v=kJvydFbxSHk`](https://www.youtube.com/watch?v=kJvydFbxSHk)
  (Shady Roots - Topic, 3:50 studio master).
- **Pipeline:** the `song-transcribe` flow on the GPU media pipeline —
  demucs vocal stem first (cleaner ASR on the mix), note-event extraction,
  chord/key/BPM detection, Whisper ASR on the stem, then LLM polish that only
  labels sections and flags uncertainty. Chord/key/fingering are deterministic
  post-processing — the LLM never touches them.
- **QC:** chord roots/3rds/5ths/7ths spot-checked against the MIDI note events
  at four chord changes (all consistent); the 87.6 BPM grid is the best-fit
  beat candidate in an onset-alignment sweep; all 33 sections returned chords
  (none empty), so no re-run was needed.

## Two honest caveats

1. **The tab is a strong draft, not a certified transcription.** Chords, key,
   BPM, and section structure are high-confidence; the **fret-by-fret lead
   line is medium-confidence** — verify the solo lane against the recording
   before relying on it. (The raw `song.mid` and note events are archived for
   exactly that kind of checking.)
2. **The lyrics are ASR of a commercial recording.** They came off the vocal
   stem via speech recognition — one line is flagged uncertain by the pipeline
   itself (*"the trees with pursues"*, ~2:28, clearly a mishearing of
   something), and two words were context-corrected by the polish step
   ("born from moonshine", "Coal dust angel"). No lyric line was corrected
   from memory; everything uncertain is flagged in the artifact.

The full artifact set (tab markdown, timestamped lyrics, structured analysis,
MIDI, and the PDF) is archived to the homelab NAS — and this transcription is
also the style/naming reference for the **Dreams of VT flagship song**, where
this song's sound is the target. Play it loud. 🎸