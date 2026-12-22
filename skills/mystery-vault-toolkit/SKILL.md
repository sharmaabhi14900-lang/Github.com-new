---
name: mystery-vault-toolkit
description: Installed free GitHub tools + scriptwriter/thinker system for Mystery Vault research, script, edit, generate, captions, TTS, thumbnail, analysis. Use with mystery-vault-views-system.
---
# Mystery Vault Toolkit (free, installed 2026-12-20)
Venv: ~/workspace/mystery-vault/tools/venv/bin/
- yt-dlp (Unlicense) https://github.com/yt-dlp/yt-dlp — research metadata/trends, competitor titles/views, transcripts where public. Respect copyright, research only.
- ffmpeg-python (Apache-2.0) https://github.com/kkroening/ffmpeg-python — edit/concat/loudnorm/caption burn/frames.
- edge-tts https://github.com/rany2/edge-tts — Hindi neural narration hi-IN, rate/pitch, SRT. Unofficial endpoint, fallback Kokoro (Apache-2.0 https://github.com/hexgrad/kokoro, not installed heavy).
- faster-whisper (MIT) https://github.com/SYSTRAN/faster-whisper — auto captions word timestamps QA. (install attempted)
- rembg (MIT) https://github.com/danielgatis/rembg + Pillow — thumbnail cutouts, Hindi text layout.
- HyperFrames (Apache-2.0) https://github.com/heygen-com/hyperframes — already used, HTML animation to MP4, telemetry disable, pin version.
Scheduling: free platform scheduling only (YouTube Studio/Instagram), no paid tools.

# Scriptwriter + Thinker system
Thinker pehle: 1) Trend/outlier check 2) Ek sawaal jo viewer poochhta hai 3) Sach vs katha vs aarop alag 4) Twist kahan hai 5) Risk: naam/sensitive/disputed number check.
Scriptwriter: 5 hooks score karo (number, ulta sach, sawaal, warning, reveal), best chuno. Structure: Hook 0-3s, promise, stakes, open loop, har 3-4s scene change, beech mein re-hook, climax twist, comment sawaal, loop ending (Shorts). Documentary chapters, funnel 3 half-story cliffhanger.
Har reel different style/animation/story, fresh visuals, no reuse, no AI warning text, respectful tone.
Analysis: views/retention dekh kar next topic, jo chala wahi format bend karo, copy nahi.
- trendspyg (MIT) https://github.com/flack0x/trendspyg — Google/YouTube trends India, topic picking. Rate limit dhyaan, cache karo.
- youtube-transcript-api (MIT) https://github.com/jdepoix/youtube-transcript-api — competitor hook/script teardown, Hindi captions jahan mile.

# Abhi ki Video genration playlist — naye GitHub skills (checked 2026-12-20, reference-only)
STATUS: Security execution-risk check ki wajah se in repos ka code abhi install/run/test NAHI kiya gaya. video-shotcraft + pixelfx ke shallow clones ~/workspace/mystery-vault/tools/github-skills/ mein pade hain (quarantined, chalaye nahi); lemo-opuscar + claude-animation-skills clone hi nahi hue. Chalane se pehle Abhi ki explicit approval lo. Tab tak sirf neeche wale style/shot ideas apne existing HyperFrames pipeline mein khud likh kar use karo, unka code copy/run mat karo.

1) Vincentwei1021/video-shotcraft — Apache-2.0, 124 shot recipe cards / 150 shots, Remotion-based cinematic motion (camera moves, typography tunnels, spotlight reveal, card stacks, beat-sync, sound design). Requirements: Node/npm, ffmpeg, Remotion (apna headless Chrome lata hai; Remotion ki apni licensing alag hai — commercial use se pehle check karo), puppeteer sirf page-capture ke liye. Mystery Vault use: documentary ke hook/opening title, chapter transitions, map/document close-ups, number-reveal shots; Reel mein pehle 3 sec ka pattern-interrupt shot. Avoid: Upload-Post publishing (paid/API), JianYing export (macOS), Freesound/BGM bina licence-credit check ke mat use karo.
2) patch-gg/pixelfx — MIT (gallery font excluded), 244 pixel-art effects, no dependencies, canvas/sprite-sheet export. Mystery Vault use: kabhi-kabhi ek poori Reel pixel/retro-game style mein (aag, portal, bijli, khazana sparkle, transition wipes) taaki 7 random Reels ka style sach mein alag lage; documentary mein sirf chhota accent, main style nahi. Avoid: Patch publishing/CLI, unka font.
3) lemomo-ai/lemo-opuscar — code MIT; style docs CC BY-NC 4.0 lekin repo khud permission deta hai ki docs follow/adapt karke apni commercial films bana sakte ho, films tumhari, credit zaroori nahi; docs aage share/sell mat karo. 99 film styles, 15 categories (documentary, painting, sketch, print, cartoons, maps/data, evidence/instruments). Requirements: Node 20+, ffmpeg 7+, Python 3.11+; ek film 30-60 min agent time, token-heavy; 3 styles ko image generator chahiye. Mystery Vault use: har documentary ke liye ek alag style category rotate karo (newsreel, archive light-table, map explainer, chalkboard, watercolor) aur Reel usi style ka chhota version; roz ke 10-Reel target ke liye poora chalana slow hai, isliye style-prompt idea lekar HyperFrames mein halka version banao. Avoid: demo films/voice tracks reuse (kuch narration tracks licence se bahar hain), Clawd/brand interfaces.
4) artemnovitckii/claude-animation-skills — MIT, 15-16 vertical reel styles, HyperFrames-based (hamari existing pipeline se sabse zyada match), 1080x1920 30fps, quick skills ~10 sec (2D) / 1.5-2.5 min (3D) render; voice wale 2 skills ko ~1GB Kokoro/Parakeet download chahiye, no API key. Requirements: Linux/macOS, ffmpeg, Node 18+, Python 3.9+. Mystery Vault use: 7 random Reels ke liye style rotation ka main source — paper-collage map explainer, low-poly 3D, voxel build, flat-vector space, stick-figure explainer, map-route, graph/number count-up, minimal line. TRADEMARK RULE: style naam PS2/Sims/Roblox/Minecraft/Kurzgesagt/Vox/Zach hain — published video/title/thumbnail mein ye brand naam, logo ya game assets kabhi mat use karo; sirf generic look rakho (retro-game, voxel, paper-collage, flat-vector).

Style rotation rule (har Reel alag): ek din ke 7 random Reels mein kam se kam 4 alag families rakho — (a) cartoon character (existing), (b) paper-collage/map, (c) pixel/retro ya voxel/low-poly, (d) typography/number/spotlight shotcraft-style, (e) painting/sketch/newsreel opuscar-style. Documentary style us din ke funnel Reels se match kare, random se alag rahe. Fresh story/visuals, scene change 3-4 sec, no AI warning text — ye rules sab par lagu.

# UPDATE 2026-12-20 evening — Abhi approved install/run, DONE
All 4 cloned in ~/workspace/mystery-vault/tools/github-skills/ and tested:
- pixelfx: no deps, sample arcane/portal MP4 rendered (tools/render.mjs --mp4). Samples: ~/workspace/mystery-vault/tools/samples/pixelfx/
- video-shotcraft: template npm install done (Remotion 4.0.484), sample 3s MP4 + still rendered (concurrency=1 needed). Samples: ~/workspace/mystery-vault/tools/samples/video-shotcraft/. Remotion licensing check before heavy commercial use.
- claude-animation-skills: install.sh done (skills linked ~/workspace/mystery-vault/tools/claude-skills/, HyperFrames+Chrome+GSAP warmed). Sample graph reel 4s rendered; NOTE set TMPDIR=~/workspace/tmp ( /tmp only 512M). Samples: ~/workspace/mystery-vault/tools/samples/claude-animation-skills/
- lemo-opuscar: npm install done (playwright-core, three). Demo render blocked: demo fonts not in git (fetch via build.sh) + software WebGL slow; poster sample saved ~/workspace/mystery-vault/tools/samples/lemo-opuscar/poster.jpg. Use style prompts -> HyperFrames light version for daily; full film only special documentary. PLAYWRIGHT_CHROME=~/.cache/ms-playwright/chromium_headless_shell-1148/chrome-linux/headless_shell
