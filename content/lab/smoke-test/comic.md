---
title: "Smoke Test: STATIC SAINTS — a 5-page comic through the comic-book pipeline"
date: 2026-11-29
draft: false
tags: [lab, creative-studio, comic, smoke-test]
summary: "Milestone M1 of the creative-studio smoke run: a 5-page gritty-90s noir comic produced end-to-end through the comic-book pipeline — locked visual bible, 4 GPU character sheets, a deterministic thumbnail gate, page-at-a-time panel art with per-page gates, and fully deterministic lettering."
---

The creative-studio smoke run is one concept — **STATIC SAINTS** (a noir
cyberpunk detective story) — pushed through four production milestones to
prove the full pipeline: concept → cheap gate pass → expensive production →
publish. This post is **milestone M1**: a 5-page comic in the gritty-90s
graphic-novel style (1990s Image Comics era — heavy black inks, desaturated
muted palette, chiaroscuro, realistic anatomy), produced through the
**comic-book** skill with the NAS project store as the durable archive.

## What was built

A self-contained first-act mini-arc in 5 pages: the case opens (Ada's
murder, the SAINT chip), the bar fight at The Static, the rooftop maglev
chase, the catch at the edge, and the first dive into the SAINT memory —
ending on a face that's almost Voss's own. The twist is saved for the
sibling short story.

**Published files** (verified HTTP 200, sizes match):

- [The comic (PDF, print master)](https://choukalos.com/files/smoke-test/comic/static-saints-comic.pdf)
- [The comic (CBZ, reader archive)](https://choukalos.com/files/smoke-test/comic/static-saints-comic.cbz)
- [Page 1 — The Static](https://choukalos.com/files/smoke-test/comic/page-01.png)
- [Page 2 — The bar fight](https://choukalos.com/files/smoke-test/comic/page-02.png)
- [Page 3 — The rooftop chase begins](https://choukalos.com/files/smoke-test/comic/page-03.png)
- [Page 4 — The catch at the edge](https://choukalos.com/files/smoke-test/comic/page-04.png)
- [Page 5 — The first dive](https://choukalos.com/files/smoke-test/comic/page-05.png)

Project store: `creative-studio/projects/static_saints_comic/` on the NAS
(visual bible, character sheets, thumbnails, panels, pages, exports).

## The pipeline, stage by stage

1. **Locked visual bible** — an art-direction spec that extends the
   cinematic noir direction (rain, neon, chrome, heavy blacks, desaturated
   with neon accents) into the 2D gritty-90s medium: style block, page
   format (GN 1988×3075 @300 DPI, black gutters), the lettering plan, a
   per-page color script, and the consistency protocol. The deterministic
   half of the look is a local PIL grade (`gritty90s` pass: desat LUT +
   S-curve, no halftone) — guaranteed regardless of what the GPU outputs.
2. **Character sheets (the only pre-gate GPU spend)** — Voss (chrome left
   arm), Sister Ada, the chrome-masked Cleaner, and THE SAINT. The SAINT's
   sheet was generated *from Voss's sheet as a reference* so the page-5
   hook — a face that's almost his own — reads visually.
3. **Thumbnail gate** — 5 thumbnail pages (layout + panel boxes + beat text,
   rendered locally with PIL, no art, no spend) were the gate artifact.
   Chuck pre-approved the smoke-run gates (2026-11-29); the approval was
   recorded in the store (`approval.gates.thumbnails`) and the gate was
   exercised: no panel art was generated before the gate landed.
4. **Page-at-a-time panel art** — 26 panels, pages 1→5 in order. First
   appearance of a character = plain generation with the style block +
   identity re-statement; every later panel = an edit pass with the
   character sheet(s) + the previous panel as references. Every panel was
   vision-QC'd (identity, anatomy, no leaked text) before the style pass;
   each page's finished state recorded a `page_N` gate.
5. **Style pass + composition + lettering** — the `gritty90s` grade per
   panel, panels composed into 300 DPI pages with black gutters, and all
   lettering (Voss's noir captions, sparse dialogue, SFX) overlaid with
   deterministic PIL text. The generative model never rendered a single
   letter — models garble text; lettering is a local deterministic pass.
6. **Export + publish** — PDF (print master) and CBZ (reader archive),
   published here with the 5 page PNGs.

## Why the gates matter

The cheap pass (bible + sheets + thumbnails) costs a handful of image
generations; the expensive pass (26 panels + QC + passes) costs an order of
magnitude more. A layout or character problem caught at the thumbnail stage
costs seconds; caught after 26 panels it costs 26 re-generations. The store
makes the discipline machine-checkable: the gate timestamp precedes the
first panel job in the ledger, and each page gate precedes the next page's
spend.

## Sibling milestones

- **M2 — the short story** (story-studio): [read it](/lab/smoke-test/story/)
- **M3 — the action video** (art-director + media-film): the rooftop maglev chase
- **M4 — the album** (album-production): "LOW LIFE" — 90s driving rock + one opera-rap
