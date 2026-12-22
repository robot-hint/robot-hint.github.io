# HINT

Project page for **HINT: Efficient Agent-Policy Coordination with Grounded Intent Steering for Robotic Manipulation**.

Repository: [robot-hint/robot-hint.github.io](https://github.com/robot-hint/robot-hint.github.io)

## Development

Requires Node.js 24 or later.

```bash
npm install
npm run dev
```

Build the static site with:

```bash
npm run build
```

Pushes to `main` are deployed automatically with GitHub Pages.

## Content and media

Page copy is in `src/paper.mdx`. The V2 update follows `root.tex` and its active experiment section, `Sections/4_experiment_extend.tex`, from the supplied `HINT_V2.zip` manuscript. Paper figures are in `src/assets/figures/`.

The overview uses `HINT_Fullscreen_50MB.mp4`, converted from HEVC to H.264 for browser compatibility. The three zero-shot evaluation clips map to `scene_01.mp4`, `scene_05.mp4`, and `scene_08.mp4` and are presented in `ZeroShotDemos.astro`. The public author list follows the GitHub code repository README, with Ding Pan added after Shirun Tang; paper/code links are retained.

BibTeX uses the current arXiv citation `mei2026hintefficientagentpolicycoordination`.
