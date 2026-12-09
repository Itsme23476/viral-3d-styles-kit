# Prompts

Paste the setup prompt once, in an empty folder. Then one style prompt per style, in a new chat, with the channel's videos.

## Setup prompt
```
Set up this folder as my 3D video studio. Install these free agent skills into .agents/skills in this folder:
1. Three.js Skills (every skill in its skills folder): https://github.com/CloudAI-X/threejs-skills
2. Watch (skills/watch): https://github.com/bradautomates/claude-video
3. REA Video (skills/rea-video, plus its command-line tool, free tools-only mode only): https://github.com/JuneYaooo/rea-video
4. Shot Director (skills/shot-director): https://github.com/AustinZ21/cinematic-skills
5. Webapp Testing (skills/webapp-testing): https://github.com/anthropics/skills
6. HyperFrames, to turn the 3D code into a real MP4 (run npx hyperframes skills update, then npx hyperframes browser ensure): https://github.com/heygen-com/hyperframes
7. My 3D styles skill (skills/copy-3d-style), with the tested style guides and quality tricks for all seven styles: https://github.com/Itsme23476/viral-3d-styles-kit
Also install the free Kokoro voice for HyperFrames (pip install kokoro-onnx soundfile, in a Python 3.10 to 3.14 environment) and Playwright for Webapp Testing.
If Node 22 or newer, Python 3.10 or newer, FFmpeg or yt-dlp are missing, install them. When you're done, list the skills you can see and tell me everything is ready.
```

## Style prompts

**1. 3D stickman (like Rick's Clips)**
```
Here are three videos in the style I want to copy: [link 1] [link 2] [link 3]. This is the style: 2D stickman characters in a painted, textured 3D world, where every background and object is 3D. Copy how the script grows from one idea, the camera moves, the shot direction, how the stickmen act, and the lighting. Study every frame, write yourself a detailed style guide in styles/stickman/STYLE.md with 6 to 10 reference frames, then generate me one 15-second video replicating this style 1:1 about a stickman trying to steal the last slice of pizza at a party without anyone noticing. Render it as a vertical 1080x1920 video with a voice and sound effects.
```

**2. "In this town" story (like cannonanimates)**
```
Here are three videos in the style I want to copy: [link 1] [link 2] [link 3]. This is the style: a fun "In this town..." story with a meme twist, blocky characters and realistic, game-like lighting. Design our own characters: no Roblox logo, avatars or items. Study every frame, write yourself a detailed style guide in styles/in-this-town/STYLE.md with 6 to 10 reference frames, then generate me one 15-second video replicating this style 1:1 about a town where everyone gets a superpower on their tenth birthday, except Leo. Render it as a vertical 1080x1920 video with a voice and sound effects.
```

**3. Pixel 3D explainer (like Engineered Within)**
```
Here are three videos in the style I want to copy: [link 1] [link 2] [link 3]. This is the style: pixelated 3D "how does it work" explainers with a retro title card, speed gauges on screen, an upbeat song, and every explanation timed to the beat. Study every frame, write yourself a detailed style guide in styles/pixel-explainer/STYLE.md with 6 to 10 reference frames, then generate me one 15-second video replicating this style 1:1 about how a microwave heats food. Render it as a vertical 1080x1920 video with an upbeat track, text cards timed to the beat and sound effects, no voiceover, like the originals.
```

**4. Netflix-style documentary (like Vox)**
```
Here are two videos in the style I want to copy: [link 1] [link 2]. This is the style: a narrated documentary explainer, 16:9. Every claim is shown on screen with charts, maps, archive-style images and text callouts, and the music builds with the story. Study every frame, write yourself a detailed style guide in styles/documentary/STYLE.md with 6 to 10 reference frames, then generate me one 15-second video replicating this style 1:1 about why plane windows have rounded corners. Render it as a 1920x1080 video with a voice and sound effects.
```

**5. Long-form 3D documentary (like Fern)**
```
Here is a video in the style I want to copy: [link]. This is the style: a long-form 3D documentary, 16:9. Note how each part of the story is staged in 3D, the lighting, the colours and the pacing. Study every frame, write yourself a detailed style guide in styles/fern-doc/STYLE.md with 6 to 10 reference frames, then generate me one 20-second video replicating this style 1:1 about Creeper, the first computer worm, in 1971. Make the key images first, then animate them in code, with a short clip only where someone has to act. Render it as a 1920x1080 video with a voice and sound effects.
```
Critic pass (after the first render):
```
Now act as a strict critic. Watch your render frame by frame next to the reference frames and list every scene that doesn't make sense: objects passing through each other, hands that don't move, anything that breaks the style. Fix them, render again, and save each fix as a rule in STYLE.md.
```

**6. Cinematic 2D story (like Zelva Studio)**
```
Here are five videos in the style I want to copy: [link 1] [link 2] [link 3] [link 4] [link 5]. This is the style: cinematic 2D story Shorts. Study every frame, write yourself a detailed style guide in styles/zelva/STYLE.md with 6 to 10 reference frames, then generate me one 15-second video replicating this style 1:1 about how Louis Braille, blinded as a small child, invented a way to read with your fingers at 15. Make the key images first, then animate them in code, with a short clip only where someone has to act. Render it as a vertical 1080x1920 video with a voice and sound effects.
```

**7. Photoreal 3D (like Zack D. Films)**
```
Here are three videos in the style I want to copy: [link 1] [link 2] [link 3]. This is the style: photoreal 3D. Make the people and the main shots as photoreal images first, with a short clip only where someone has to act. Use free CC0 textures and HDRIs from Poly Haven for anything built in 3D, and write down where each one came from and its licence. Match the reference lighting, textures and camera moves. Study every frame, write yourself a detailed style guide in styles/photoreal-3d/STYLE.md with 6 to 10 reference frames, then generate me one 15-second video replicating this style 1:1 about what happens inside your ear when a plane takes off, and why it pops. Render it as a vertical 1080x1920 video with a voice and sound effects.
```

## Any other channel
```
Here are three videos in the style I want to copy: [link 1] [link 2] [link 3]. This is the style: [one line]. Study every frame, write yourself a detailed style guide in styles/[name]/STYLE.md with 6 to 10 reference frames, then generate me one 15-second video replicating this style 1:1 about [idea]. Render it as a vertical 1080x1920 video with a voice and sound effects.
```
