# Publish status — task 37 (kid-of-70s-80s.png)

- Artifact: `media/kid-of-70s-80s.png` — 2160×2890 px (2× retina of the 1080px-wide page),
  self-contained source at `kid-of-70s-80s.html` (parts in `parts/`).
- Intended target: `https://choukalos.com/files/images/kid-of-70s-80s.png`
  (drop zone `/home/chuck/data/media/public/images/`, subdirectory `images` — never `files`).
- This kanban container has no `mcp_skills run_skill` (publish_file) tool, no
  `/home/chuck` mount, and no reachable filebridge endpoint (probed
  `filebridge:8000`, `ai-net-filebridge:8000`, `172.17.0.1:8000`,
  `host.docker.internal:8000` — all unreachable). Per this environment's publishing
  contract, the final file is placed under `/workspace/task-37/media/` (the published
  directory) and committed; the board's publish stage copies it into
  `/home/chuck/data/media/public/images/kid-of-70s-80s.png`.
- As of 2026-12-11 the live URL returns 404 pending that copy; verify after publish:
  `curl -I https://choukalos.com/files/images/kid-of-70s-80s.png` → 200, width 2160.

## Gate + QA evidence

- Birth year 1971 CONFIRMED (chuck, 2026-12-11) before render/publish — recorded in
  `content.md`; placeholder ~1972 absent from all rendered output (grep-verified).
- Age badges verified arithmetically vs 1971-11-11: TRS-80 '77 → 5–6, C64 '82 → 10–11,
  hair metal ~'83–87 → ~11–16, Mac SE '87 → 15–16, KUA grad Jun '90 → 18.
- Structural QA: balanced tags, no `<script>`, no external assets beyond Google Fonts
  `<link>`, all sections/markers present, no markdown leaks.
- Render QA (headless Chromium via Playwright; vision model unavailable in this session,
  so deterministic layout checks were used): no horizontal overflow (scrollWidth ≤ 1080),
  no clipped elements (all bounding boxes inside canvas/page height 1445 CSS px),
  era panels uniformly 205px, journey steps uniformly 190px, Orbitron/Share Tech Mono
  loaded, amber+cyan theme pixels present in the PNG.