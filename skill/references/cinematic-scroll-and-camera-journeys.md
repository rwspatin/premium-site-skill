# Cinematic scroll, camera journeys, procedural scenes, point clouds, building explorers

Canonical reference for scroll-driven 3D/film sites.
Labels follow `video-3d-production` → `references/metrics-and-honesty.md`, "Four layers":
**[declared]** what an author said, **[evidence]** what we read in their code or frames,
**[inferred]** our reading, **[proposed]** our recipe. Everything here is [proposed] unless labelled otherwise; none of it
has shipped on one of our sites yet.

Pick the cheapest tier first (`immersive-3d-hero.md`); the performance budget in `SKILL.md`
still binds; R3F rules in `webgl-r3f-doctrine.md`; seekable clock in `motion-page-contract.md`.

## A. Pre-rendered cinematic scroll (a film the visitor scrubs)

**Choose the carrier by cost and benefit:**
| Carrier | Good for | Cost |
|---|---|---|
| Image sequence on `<canvas>` | photoreal film, exact scrub in both directions | many requests, memory for decoded frames |
| `<video>` scrubbed via `currentTime` | short, small | seeks are asynchronous; fast scrolling drops or bunches frames; short-GOP or all-intra encodes help but must be measured for weight and decode cost |
| WebGL scene | interactive, light payload, renders at any screen size | build cost; GPU fill-rate on phones; looks "game" unless lit well |

**Image sequence recipe:**
- Separate desktop (landscape) and mobile (portrait, cropped or re-rendered around the subject)
  sets; a poster frame that paints first; under reduced motion, render the finished or a key state
  instead of scrubbing (`motion-page-contract.md` renders `seek(duration)`; a film whose last frame
  doesn't explain itself may use its poster instead, say so in the decision log).
- Weight budget (`SKILL.md` performance budget): the poster and first frames fit inside the
  above-fold 600 KB; a whole set stays ≤ 8 MB (the video-hero ceiling) unless the user approves
  more. The vendor example below works out to roughly 4–19 MB per set, so it usually needs fewer
  frames, smaller frames, or range-based lazy loading.
- Progressive loading: the first and resting frames, then coarse to fine (every 32nd, 16th, …
  frame), a few at a time, painting the nearest loaded neighbour meanwhile.
- Bounded cache and memory: decide how many decoded frames may live at once, release what
  scrolled away, measure memory on a real phone.
- Vendor example, not a budget **[evidence, scrolltide `patterns/film.md` @ c8f31ea]**: 12–20 s at
  24 fps (290–480 frames), landscape ~1600 px wide, portrait ~720 px, WebP 15–40 KB per frame.
- **[declared, same file]** the vendor says `ImageBitmap`s crash phones because each pins decoded
  pixels. Don't codify that as a rule: measure compatibility, memory and resource cleanup
  (`close()`) on target devices.
- A worked example of this pattern (~1600 frames scrubbed onto a canvas) is dissected in
  `motion-teardown-protocol.md` ("Tier 0.5").

## B. One continuous camera journey
- The camera is a deterministic function of scroll progress through named keypoints (e.g. `wide`,
  `approach`, `inside`, `window`); no cuts, no time-based easing that depends on scroll speed.
- A layered stage: 3D behind, editorial type in front, with drawn paths or a side carousel tied to
  the same progress.
- One coordinated render loop when the stage is one scene; suspend offscreen work
  (IntersectionObserver, `visibilitychange`).
- **[declared, VIVE README @ 91ee4b0; code not read]** one scroll-driven Three.js journey; `window.__SCENE__` exposes
  `setProgress`, `setPointer`, `sample`, `stats`; `?shot=0…4` opens at a named camera key; no-WebGL
  falls back to a static gradient with all copy kept; reduced motion keeps scroll tracking but
  freezes the clock. Study only: its licence forbids copying the code (see Sources).

## C. Procedural scene for architecture and mechanics
- Parametric geometry, canvas textures from a fixed seed, `InstancedMesh` for repeats, physical
  scale (metres), one coherent light rig, LOD.
- Choose procedural vs asset per object and required precision. Procedural wins for repetitive,
  rule-based structure; a scanned or modelled asset wins for organic or brand-exact objects. Never
  "always procedural" (`webgl-r3f-doctrine.md`, decision tree).

## D. Point-cloud hero
Sample a GLB's surface (`MeshSurfaceSampler`), draw as `Points` with a small shader, respond to the
cursor (repel or swirl), and ship a static image fallback. **[proposed]** This is our recipe; we have
not seen the code of the commercial templates that show this look, so any match with them is
**[inferred]**.

## E. Building explorer
- Select a floor; hide or pull apart the slabs above it; camera moves over the floor plan.
- Units linked to data (price, area, status) with a CTA per unit.
- Keyboard and touch operable, and a plain list/table alternative that works without WebGL.

## F. Visual directions seen (examples, not rules)
- Biotech: glass/chrome with one acid accent colour.
- Night architecture: emissive interiors against a dark massing.
- Editorial type placed over areas of the frame measured to be legible, not over scrims.
- Keep tokens centralised (Blueprint) so a direction can be reskinned.
One example's colour or material preferences are not universal rules; the Blueprint and
`design-world-never-protocol.md` decide per project. (`design-directions` can use these as
candidate directions.)

## Verification (applies to A–E)
- Named review positions: camera keys or scroll stops covering start, middle, end and every
  transition, reproducible through the page's own API or a capture parameter
  (`motion-page-contract.md`: `seek(p)` with `p` = scroll progress, `?t=`). Don't impose names on a
  project or ship test tooling to production that it doesn't need.
- Fixed seeds for every procedural element, so the same position renders the same frame.
- Check desktop, 390 px mobile and `prefers-reduced-motion`; console errors, horizontal overflow,
  font loading (`responsive-doctrine.md`).
- Essential content and CTAs reachable with WebGL off and with JS off.
- Use only the browser tools the environment allows (agent-browser, Playwright MCP).
- Review order and fix notes: errors → legibility → timing → detail; each fix states where,
  problem, change, what to preserve (`video-3d-production` → `metrics-and-honesty.md`).

## Sources (accessed 2026-12-04)
- **Scrolltide** — github.com/scrolltide/ai-studio-skill, pinned commit
  `c8f31ea93ee21ffc1531f7acdcc9a76d9775f062`. LICENSE: instructions, house style, patterns, checks
  and scripts are MIT; `library/*.md` builds (except `library/INDEX.md`) and the assets they
  download are "All rights reserved" (use for your own/client sites; no resale or redistribution
  as templates). Reuse only MIT material, with attribution; strip ads, UTMs and sales copy; never
  redistribute library builds. Read any script before running it, and don't run the scripts that
  download library assets. Posts: x.com/amananimates/status/2127050873545396362,
  x.com/himanshubuildss/status/2107447467453423922,
  x.com/himanshubuildss/status/2128221272417165386. A related shaders skill was mentioned:
  evaluate separately.
- **VIVE** — github.com/rishabdesigns/vive @ `91ee4b0c017095e1e53dda66cad655ca0a8ee5f7`; LICENSE
  "All rights reserved, published for reference and study": reading and independent
  reimplementation of ideas allowed, copying code or design not allowed. Post:
  x.com/rishabhjoshii/status/2093717613327315286.
- **NODAL / Framer** — x.com/builtwithseth/status/2126982655317262729; scrubbing behaviour inferred
  visually **[inferred]**.
- **MotionSites** — x.com/viktoroddy/status/2126649060807610606: a template library plus
  customisation; lesson: be open about origin, cost and the human work involved.
- **Building explorer claim** — x.com/itsyarvis/status/2127314753890484425: an isolated third-party
  claim; not a basis for model routing.
- Real places, Blender MCP, 2.5D and the "evaluate later" repo list live in
  `video-3d-production` → `references/scene-building.md`.
