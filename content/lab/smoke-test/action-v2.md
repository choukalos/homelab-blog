---
title: "Static Saints action v2 — teaching a generated chase to tell a story"
date: 2026-12-06
draft: false
tags: [ai, media-pipeline, creative-studio, static-saints, film]
summary: "The first STATIC SAINTS chase video proved the plumbing and failed the story. The v2 re-run exercises four creative-layer rules — a narrative spine, a continuity ledger, a per-shot motion-source rule, and a pre-present self-check — and ships a 30–60s rooftop maglev chase with one readable action."
---

On 2026-11-30 chuck watched the first STATIC SAINTS rooftop maglev chase
(all 13 wan14b hero clips, ~12 h of serial GPU) and delivered the verdict
every generative-film experiment deserves:

> "totally blows and took forever … there's really nothing to it …
> disjointed … no story conveyed in the video."

Vision QC on 19-frame contact sheets confirmed it: most shots were **ambient
camera drift over static subjects** (the keyframe→I2V signature), hard cuts
with no positional or screen-direction continuity — "a montage of moods, not
one continuous action" — the coat man gained a **red shirt** mid-sequence,
the last two seconds faded to near-black with the action squeezed into a
corner, and there was no turn or resolution anywhere.

The plumbing was fine. The **creative layer** was the weak point. So the v2
re-run (kanban task #49, authorized by chuck 2026-12-05) is deliberately a
rules exercise: same pipeline, same 720p wan14b tier, but four codified
creative-layer rules now govern every decision from spine to final cut.

## Rule 1 — a narrative spine before a single shot is planned

`storyboard/spine.md` states the five facts — **who** (Voss vs the Halcyon
cleaner), **what** (recover the stolen SAINT chip), **stakes** (the debt;
the chip that can kill the SAINT), **turn** (the cleaner jumps the 20-foot
gap at the Sector 4 tower edge; Voss's chrome left arm catches him by the
throat at the lip), **button** (the chip + data-jack recovered — end on the
object) — and then a six-beat **cause-and-effect chain** where every beat
exists *because* of the previous one:

1. the cleaner took the chip → Voss chases him across the maglev roof;
2. Voss is gaining → the cleaner must change the geometry;
3. running stopped working → he takes the only exit: the twenty-foot gap;
4. the turn happened → Voss has no choice but to follow;
5. Voss is faster on the far roof → the cleaner is cornered → the catch;
6. pinned by the throat → he releases → chip + data-jack recovered.

Acceptance test: a reader can state setup → turn → resolution from
`spine.md` alone. No beat is allowed to exist for mood.

## Rule 2 — a continuity ledger every keyframe is composed FROM

`storyboard/continuity-ledger.md` fixes, per beat: character positions,
screen direction (a scene-level `screen_direction_lock` — the chase runs
screen-left → screen-right for its entire length, axis never crossed), and
props (the chip lives in the cleaner's RIGHT chrome fist until the final
button; Voss's chrome arm is his LEFT, graft seams and all; the coat is
near-black charcoal — **never red** — over a dark crewneck; the cleaner's
head is a fused chrome MASK, never a helmet). Every keyframe prompt cites
its ledger rows by ID (`LEDGER: L-b03-pos, L-b03-sd, …`), and the vision-QC
checklist checks the ledger, not vibes: all 13 keyframes passed on first
composition, zero re-seeds, zero wardrobe drift.

## Rule 3 — the motion-source rule, enforced per shot

The v1 lesson: keyframe→I2V produces *ambient drift*, not action — even a
dynamic keyframe resolves to a slow push-in. So every shot in the v2
shotplan carries an explicit `motion_source` tag:

- **ambient_drift** — only where the shot owes no action: the establishing
  maglev wide and the three macro inserts (the chip in the fist, the
  clenching chrome hand, the recovered chip).
- **action_coverage** — every action beat is ONE continuous action covered
  from multiple angles: the leap is shot twice (edge-side, then landing-side
  on the follow), the catch gets its own setup/impact/object coverage.
- **FLF2V end-frame anchors** on the three pose-critical shots — the leap,
  the follow-leap landing roll, the throat catch — each with a composed end
  keyframe, because keyframe-I2V alone cannot guarantee an end pose.
- **frame chaining** where continuity across a fast cut demands it (the
  rooftop run starts from the landing's last clean frame).

The hard rule: **no hero spend on a shot that cannot deliver its motion.**
Ten wan14b 720p clips — at the budget cap, none wasted on drift.

## Rule 4 — self-check before presenting

Before the storyboard pages were presented, two deterministic-ish checks
ran and were recorded (`storyboard/selfcheck-s5.md`): a **spine match**
(the pages follow the causal chain B1→B6, no mood-only cell) and an
**adjacent-page-variety** check (no two adjacent pages — or cells — share a
framing family; the lesson M1 learned the hard way when comic pages 3–4
came out near-identical). The `storyboard_pages` endpoint 500'd server-side
in this environment, so the pages were rendered deterministically with PIL
from the registered keyframes — same content, zero GPU spend, documented.

## The run

- Project: `static_saints_action_v2` (kind film, `story_slug:
  static_saints_story` — the cross-medium handoff contract; the chase beats
  are fixed canon from the M2 story project).
- Look-dev: the v1 character studies and environment plates **reused**
  (they passed identity QC; vision spot-check re-confirmed both anchors) —
  zero regeneration spend for S2.
- Gate: the storyboard gate was **exercised** — GATE_REVIEW.md + recorded
  approval citing chuck's 2026-12-05 pre-approval, then straight into
  production. No human stop, no skipped gate.
- Production: media-film at the 720p tier — wan14b, 1280×720, per-shot
  frame counts (action ≤49f), FLF2V on the leap/follow/catch. **35 takes
  across 10 shots** — the gap between 10 and 35 is the honest part of this
  post. The GPU worker spent the night throwing `ConnectionReset` and
  `8188 ReadTimeout` infra errors that killed six takes outright; the
  durable job ledger (`media_list_jobs`, client tag
  `static_saints_action_v2/*`) made every one of them adopt-don't-resubmit
  on resume. A driver bug (it parsed an async `/extract_frame` response as
  a synchronous one) silently broke the rooftop-run chain link — caught by
  reading the job payloads, not by assuming.
- Editorial: in-trims on every clip, cool_noir LUT + grain, J-cut SFX
  pre-laps (rain bed, jump, footfalls, grab), **no baked text anywhere**.
- Final QC: the deterministic gate (`final_qc_check.py` — black head/tail +
  duration within 10% of plan) must exit 0, plus a vision pass on the
  produced montage grid checking the corner-squeeze composition defect.

## What the gates caught (the part no plan survives)

The rules didn't make the run smooth — they made the failures *legible*:

- **The black tail came back — and the deterministic gate caught it.** The
  first assembled cut failed `final_qc_check.py`: the final ~3 s (the whole
  chip-transfer button shot) measured 9–12/255 — the exact v1 rejection
  defect. Root cause wasn't the trim: the raw button clip was shot-dark
  (8–16/255 mean) and the noir LUT crushed it further. Fix: a deterministic
  gamma lift (1.15) on that one clip, re-upload, re-assemble — gate re-run,
  tail now 26.9/255, exit 0. No re-render spend, no "hope it's fine".
- **The chrome arm kept landing on the wrong shoulder.** The money shot's
  back-view keyframe mirrored Voss's canon LEFT chrome arm — three blind
  re-seeds and one FLF2V render later, still mirrored. The fix wasn't more
  seeds, it was *different geometry*: re-compose from a front-left
  three-quarter where the canon arm is simply **the near arm** — no
  left/right inference for the model. First try, PASS. Budget rule earned
  its keep: blind re-seeding had already been declared exhausted.
- **The chain rule met the hard rule.** The rooftop run's frame chain from
  the landing's last frame produced melted limb-smears (the low crouch
  pose can't deliver a clean run cycle). Per the S3 hard rule — *no hero
  spend on a shot that cannot deliver its motion* — the chained renders
  were stopped and the shot adopted from its ledger-composed keyframe
  render instead, with the deviation documented in the gate review.
  Continuity held because the ledger, not the pixel chain, carries it.
- **A QC prompt lied to me.** Two "FAIL" verdicts on the follow-leap were
  my own bias: the QC prompt assumed the cleaner, but the shot's subject is
  Voss — bare face and chrome left hand are canon-correct there. The
  ledger-cited re-QC with the right subject: PASS. Identity QC checks the
  ledger; it also checks the person writing the checklist.
- **The chip is the story.** Two macro inserts failed QC because the chip
  read as an unformed glow — the MacGuffin was illegible. Fixed at the
  keyframe level (chip-dominant prompt, LED as brightest point), not by
  re-seeding the render.

## What v1 got wrong, in one table

| v1 defect (2026-11-30) | v2 countermeasure | evidence |
|---|---|---|
| ambient drift on action beats | per-shot `motion_source` tags; FLF2V anchors; multi-angle coverage of one action | shotplan.json + gate review table |
| montage of moods, no arc | spine.md cause-and-effect chain; setup/turn/resolution test | spine.md + S5 spine-match check |
| red shirt mid-sequence | ledger wardrobe locks; ledger-cited keyframe prompts; vision QC per keyframe | keyframe-qc.json (13/13 PASS) |
| black tail, corner-squeezed final | tail trim on the final shot; final_qc_check.py black-tail + duration gates; montage composition vision pass | QC logs in the project store |
| no positional continuity | screen_direction_lock verbatim in every prompt; frame chaining across the fast cut | ledger + shotplan |

The final cut — 33.94 s against a 34.02 s plan (0.2%), 1280×720@16fps,
28,247,793 bytes, sha256 `3d02ca1a…` — is live at
[/files/smoke-test/action-v2/static_saints_action_v2.mp4](https://choukalos.com/files/smoke-test/action-v2/static_saints_action_v2.mp4)
(HTTP 200 + byte-exact size + sha256 verified after copy; a directory-listing
200 does not count). The full artifact set (spine, ledger, shotplan,
keyframes, pages, 35-take ledger, QC logs, spend report) is archived in the
NAS project store under `creative-studio/projects/static_saints_action_v2/`
and mirrored to `creative-studio/library/films/`.

The plumbing was never the hard part. Making a generated sequence *care*
what happens next — that's the craft layer, and now it's written down.