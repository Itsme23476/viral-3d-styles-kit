# Viral 3D Styles Kit

**Paste three videos from a channel you like. Get back a new video in that style, about your own idea.** One agent skill, `copy-3d-style`, for Google Antigravity, Claude Code, Codex or any agent that reads skills. It studies the videos frame by frame, writes its own style guide, builds the video in code and renders it on your computer with [HyperFrames](https://github.com/heygen-com/hyperframes), with a free local voice and free sound effects.

It ships with tested style guides and quality recipes for seven styles:

| Style | Like | Quality level |
|---|---|---|
| 2D stickmen in 3D sets | Rick's Clips | 2 |
| "In this town..." blocky stories | cannonanimates | 1 |
| Pixel 3D "how it works" explainers | Engineered Within | 2 |
| Documentary explainer (16:9) | Vox | 1 + real archive |
| Long-form 3D documentary (16:9) | Fern | 3 |
| Cinematic 2D stories | Zelva Studio | 3 |
| Photoreal 3D | Zack D. Films | 3 |

Any other channel works too: the skill studies it from scratch.

## Install
Easiest: open an empty folder in your agent and paste the setup prompt from [PROMPTS.md](PROMPTS.md). It installs this skill, the free skills it works with, and the free voice.

By hand: copy `skills/copy-3d-style` into your project's `.agents/skills/` (Antigravity) or `.claude/skills/` (Claude Code). You also need Node 22+, FFmpeg, yt-dlp, Python 3.10-3.14 and HyperFrames (`npx hyperframes skills update`). For the free voice: `pip install kokoro-onnx soundfile`.

## Use
One prompt per style, in a new chat, with the channel's videos. All seven prompts are in [PROMPTS.md](PROMPTS.md).

## The quality ladder
- **Level 1, code only:** motion graphics, maps, charts, text, simple 3D worlds and characters.
- **Level 2, + free images:** rich sets, pixel art, illustration or realism come from an image generator; code animates them and draws characters, text and effects on top. If your agent can't make images, it writes the prompts for you to paste into [Google Flow](https://flow.google.com) and waits for the files.
- **Level 3, + 2-3 short clips:** only where someone has to act. Clips cost credits, so the skill tells you the cost first.

Tested scores against the original channels (10 = can't tell them apart): stickman 8, documentary 8, pixel explainer 7.5, "In this town" 7.5, photoreal 7.5, Fern 7, Zelva 7 (code only they were 3 to 7). Level 3 clips haven't been tested yet.

## What it uses (all free)
- Voice: Kokoro through `npx hyperframes tts`, on your computer.
- Sounds and music: Openverse (CC0 / CC BY only, credits written for you) and HyperFrames' bundled effects.
- Textures and HDRIs: [Poly Haven](https://polyhaven.com) (CC0). Maps: Natural Earth (public domain). Archive photos: public domain only, credited on screen.
- Skills it works with: [Three.js Skills](https://github.com/CloudAI-X/threejs-skills), [Watch](https://github.com/bradautomates/claude-video), [REA Video](https://github.com/JuneYaooo/rea-video) (free tools-only mode), [Shot Director](https://github.com/AustinZ21/cinematic-skills), [Webapp Testing](https://github.com/anthropics/skills).

## Rules it follows
- Copies the style only: never a channel's characters, logos, names or footage. You design your own characters.
- No paid APIs. Anything that costs credits is named, priced and left to you.
- Checks the facts in every script and credits every asset.

Not affiliated with any of the channels named here; their names only describe the styles.

## License
MIT. See [LICENSE](LICENSE).
