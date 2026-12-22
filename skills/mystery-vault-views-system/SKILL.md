---
name: mystery-vault-views-system
description: Daily production + maximum-views system for Mystery Vault, a faceless Hindi cartoon history channel (YouTube @channel, Instagram @channel). Use for every Mystery Vault story, Short/Reel, long video, title/thumbnail, hook, script, research, captions, and performance review. 1 long + 10 Shorts/Reels daily, cartoon animation, deep Hindi narration, suspense music, free tools only.
---

# Mystery Vault — Views System

Methods below are summarized in our own words from open-source repos Aira saved/recommended (credit: sonlovinbot-team/Muse-animated-short-film, clonn/awesome-agent-video-skills, Jakeschincariol/youtube-agent-skill [MIT], TubeLabHQ/youtube-research-skills, AgriciDaniel/claude-youtube, amliuyong/html-to-explainer-video). Do not copy their text; apply the methods. Free only — never require paid plans/APIs (TubeLab data and some TTS engines are paid; use free/manual equivalents).

## Non-negotiables
- Faceless, separate brand: never Aira's name/face. Easy Hindi/Hinglish. Real old stories + trending topics tied to history.
- Verified facts, dated sources, allegations labelled, AI visuals disclosed as illustrations. Tragedies respectful, no gore/sensationalism, no disputed numbers (use number-free line if reports disagree).
- Never promise virality/income. Publish only with Aira's go-ahead when she asked to review first.

## 1. Research before scripting (outlier method)
- Don't copy the biggest channel; find videos that beat their OWN channel's median by 2x+ — that signals a topic/format, not channel size.
- Weekly: scan Hindi history/mystery + trending-topic history angles; log title, views, channel median, multiple, date, hook shape. Pick topics with high multiple + a question viewers already ask in comments.
- "Bend" a proven format into Hindi history (e.g. same-mine-two-disasters, last-letter, unsolved disappearance) instead of inventing untested formats.
- Mine comments of own + competitor videos for next story questions.

## 2. Packaging first: title + thumbnail as ONE unit
- Write 10 titles, keep 2. Title ≤40 chars visible on mobile (60 desktop): front-load name/number/date; max 2 ALL-CAPS words.
- Thumbnail ≤3 big words, must NOT repeat title words — different words, same promise. One shocked/curious cartoon face or object, high contrast, readable at feed size.
- Shorts: title 4–6 words, hook text on first frame (feed autoplays; swipe-away replaces CTR).

## 3. Hook (first 1–3s Shorts, first 15s long)
Hook does 3 jobs: confirm the title's promise in sentence 1, open a question viewer can't close, prove payoff exists. One idea only; specific number/name/date beats adjectives; never open with channel intro/subscribe.
Write 5 hooks from different shapes, score, pick best:
- Statistic: unknown number flat, then consequence ("68 saal pehle yahi khadan 176 jaanen le chuki thi…")
- Contrarian flip: "Sab kehte hain itihaas dohrata nahi. Is khadan ne dohra diya."
- Question: viewer's exact question. Warning: cost about to be paid. Reveal: promise to show, show early (≤20s).
- Before/after, mistake, superlative (earn it), clock (only if true).
Shorts hook = first line + first frame + on-screen text all stop the scroll together.

## 4. Retention script structure
- 0–5s attention break; 5–15s promise; 15–30s stakes. Open loops: tease twist early, pay late; re-hook every segment ("lekin asli raaz abhi baaki tha…").
- Pattern interrupt every 2–3s in Shorts (visual change, caption pop, zoom, sound hit), every 30–60s in long (scene change, map, document, question).
- Strategic pauses before reveals; energy bursts at twists. No dead air/filler; cut every dull line.
- CTA after first value (~1 min long; end-question in Shorts), never only at end. End with comment question + loop-friendly last line for Shorts (completion 70%+ and loops drive promotion; viewed-vs-swiped <60% = rebuild opening).
- Long 8–10 min (8-min mid-roll threshold); Shorts 35–50s, self-contained aha moment, new first line per Short (3 cut from long + 7 standalone, each different angle — avoid repetitive templates, monetization risk).

## 5. Cartoon pipeline (animated-short-film method)
1. Lock duration/language/ratio first (9:16 Shorts, 16:9 long); all refs same ratio.
2. Character sheet (multi-angle + expressions) = character lock; load it first in every generation.
3. Story bible: logline, character/style lock, per-scene beat + first/last frame + VO + music.
4. Keyframes K1..K(N+1); last frame of scene N = first of N+1 (match-cut continuity).
5. One mega-prompt per scene: locks + ref order + first frame/motion/camera/last frame/sound.
6. Generate clips (~10s each) when AI video limit allows; otherwise animated scene images + local motion (zoom/pan/parallax/flicker/dust/pose swaps) via ffmpeg. Verify on-model + ratio with ffprobe/frames.
7. VO: deep trending-style Hindi narration, ~60% density in long (leave breathing room), energetic in Shorts; suspense music ducked under voice, swell at hook/twist.
8. Assemble: normalize resolution/fps, concat, mix, verify audio levels + frames before delivery.

## 6. Captions (explainer method)
- Word-level timestamps from TTS; burned-in large white/yellow Devanagari captions synced to speech; animation beats anchored to spoken words so visuals land on the word.
- Also export SRT. QC: no caption-band overlap, readable at phone size, numbers/dates correct.

## 7. Daily system
- 1 long (7 PM IST default unless Aira says now) + 10 Shorts/Reels spread through day; same file to Instagram (no watermark), platform-specific caption/hashtags (3–5), pinned comment question.
- Description: hook line first 125 chars, chapters (validated timestamps), sources + date, AI disclosure, 3 search queries it should win. Tags minor — don't over-invest.
- Batch: research day → scripts/hooks/packaging → scenes → VO/captions/music → QC → schedule with free platform tools only.

## 8. Learn loop (weekly)
- Read retention: cliff <15s = hook fail; valley mid = pacing; spikes = rewatch moments, make more. Note exact second + line where viewers left; fix that beat next video.
- Track viewed-vs-swiped, completion, CTR, AVD per video; double down on topics/formats beating own median; one fix at a time, improve one thing per video (100-video mindset).

## Paid/API flags (do not use without Aira's explicit approval)
- TubeLab MCP data: paid plan/credits for search/analytics (skills free; do manual free research instead).
- html-to-explainer default Aliyun/Volcano TTS: API key/paid; edge-tts free alternative. Our existing TTS is fine.
- claude-youtube optional YouTube Data API/DataForSEO: quota/key; manual Studio data works.
- youtube-agent-skill: free MIT, no API; optional Python helper scripts (hook/title/retention) can be cloned free if needed.
