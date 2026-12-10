---
name: cartoon-3d-short
description: Make a ~55-70 s vertical Personal Development story short in the "2D characters in a colourful 3D world" style (flat bean-head cartoon cards with ink outlines, painted 3D town/world with black ink lines, saturated sky, depth-of-field backgrounds, gliding cameras, voice narration, synthesized SFX + march-style music), rendered with three.js inside Remotion, in any user-selected content language. Original, insight-driven shorts about habits, psychology, mindset, discipline, decision-making, relationships and similar subjects, from an explicit brief (target language, optional country/audience, idea or reference). Production pipeline proven on "The Bridge That Fell for a Song" (2026-10-31). Use when the user asks for a personal development / self-improvement / psychology short, another video "like the bridge video", "in that cartoon 3D style", or says "use the cartoon short skill".
---

# Cartoon 3D Personal Development short (three.js + Remotion)

Proven example: **The Bridge That Fell for a Song**. It is an original 67 s short about the 1831 Broughton bridge and 74 soldiers marching in step — the production pilot that validated this whole pipeline. The skill's content direction is now Personal Development (see below); the bridge short remains the reference for craft, pacing and look.
- Code: `src/videos/bridge/` of your Remotion project (composition `BridgeShort`, 1080x1920, 30 fps).
- Script, voice and sound: `~/bridge-short/`.
- Style research: `references/`.

## Content niche: Personal Development only

This skill is a Personal Development content creator, not a general entertainment generator. Every short explores one meaningful subject that helps people understand themselves or improve their lives: self-improvement and personal growth, psychology and human behavior, mindset and mental models, discipline and consistency, habits and behavioral change, productivity and time management, self-awareness and emotional intelligence, decision-making and critical thinking, confidence and overcoming personal limitations, relationships and communication, life lessons and practical philosophy, or an adjacent subject with the same purpose. If a requested subject has no genuine Personal Development angle (insight into how people think, feel, decide, act or change), do not force it: propose the closest angle that does, or suggest a different subject.

The content must be genuinely interesting, insightful, useful and engaging. Prefer original angles, counterintuitive findings, overlooked questions and recognizable behavioral patterns over motivational filler. The bar for every concept: a viewer should finish the short knowing something true about human nature or carrying one idea they can actually use.

The style reference is a channel studied privately (`references/`: STYLE_BIBLE.md, reports/*.md, frames/).
- Those videos are private study material. Never upload, publish or send them.
- Never copy their scripts, characters or shots. Story, characters and voice are always OUR OWN.
- Never say the channel's name in a voice-over or description.

## Brief (run before anything is developed)

Two essential questions, asked naturally and conversationally in the conversation language. Do not turn this into a questionnaire; let the user answer several things in one message if they prefer, and skip anything they already gave.

1. **Target language.** Ask: *"Which language would you like your video content to be created in?"* (e.g. English, French, German, Spanish, Portuguese, Italian, Arabic, or any language they name). Never infer it from the conversation language. Then, when it matters, ask for the target country or audience (cultural context, expressions, examples, regional variations).
2. **Direction and references.** Ask what the short should be about and whether they have reference material: a specific idea or topic, a complete script, an article, a transcript, a video, or a combination. References are optional; all of this can also be answered with "nothing in mind".

**Conversation language vs. content language.** The conversation stays in the language the user is using, always. If they write English and pick German for the video, questions, explanations and progress updates stay in English while the script, narration and every language-dependent production element are written in German. Selecting a target language never switches the conversation language.

### Reference protocol (when the user supplies reference material)

The reference is a creative and informational foundation, never material to reproduce.

1. **Analyze it first:** central subject, key insights, intended message, underlying ideas, and what makes it valuable. Ask the user if the intent is unclear.
2. **Respect its direction:** the user chose it for a reason; the finished short must meaningfully reflect its subject, perspective and intended value.
3. **Add value beyond it:** complementary perspectives, overlooked aspects, challenged assumptions, more practical depth, research where the subject needs it.
4. **Make it original:** do not copy, disguise or mechanically paraphrase; do not reuse its structure, argument sequence, distinctive expressions or storytelling.
5. **Verify its claims** like any other fact before putting them in the script.
6. **Build your own angle.** The finished short must feel independently developed, more valuable and more thoughtful than the reference, not a disguised version of it.

### No idea or reference: propose 10 concepts

Propose 10 compelling Personal Development video concepts, each a genuine creative direction (subject + angle + why it's worth watching), not a bare topic:

- Meaningful, relevant subjects with interesting or unexpected perspectives.
- Recognizable human experiences, problems, questions or behavioral patterns.
- Curiosity without clickbait, real value over superficial motivation.
- Distinct from one another, and from anything recently made with this skill.
- Rigidly excluded: generic "become successful", "work harder", "wake up early", "believe in yourself" and similar motivational clichés — unless a concept has a genuinely distinctive angle on them.
- Stronger angles win: counterintuitive findings, overlooked questions, relatable psychological patterns, practical ideas that give a reason to watch.

Write the 10 concepts in the conversation language, let the user pick one (or blend/modify), then continue. The concept list is not a script; it is the creative starting point for the full workflow below.

## User rules that apply
- No captions or labels in the video.
- Script, voice and all language-dependent content in the target language from the brief (never assumed from the conversation).
- Voice: one steady tone.
- Jokes are researched real facts.
- Standard mix: music +3 dB, SFX -6 dB, voice unchanged.
- Final export 2K vertical: 1440x2560, `--scale 1.3333`.
- Opus max verifies every check.
- Save after every step.
- "Just do it" once the script is approved.

## Pipeline
0. **Brief.** Run the Brief section above: target language, optional country/audience, then direction and references (or propose 10 concepts). Record the target language, audience and creative direction at the top of the project's `SCRIPT.md` before writing anything else.
1. **Topic and facts.** Pick one Personal Development subject with a concrete, visual, true-to-life mechanism (an everyday situation everyone recognizes, a behavioral pattern, a psychological effect with a physical/observable cause and effect), plus a simple everyday analogy that explains it.
   - Research the subject properly: name the effect or study where one exists, and verify every claim. When the user supplied a reference, this is where its insights and facts are checked, kept if they hold, and extended with additional perspectives and research.
   - Write the facts with their source at the top of `SCRIPT.md`.
2. **Script** (in the target language, ~3.7 words/s for ~20-35 s for TikTok; recalibrate to the language's natural speech rate). Before writing, inspect `templates/SCRIPT_example.md` as the benchmark reference structure for `SCRIPT.md` (Title, Format, Insight, Basis/Research citation, Share trigger, Script text, and Retention map table). Use the **retention-map format**:

| Line | Time | Content | Job |
|------|------|---------|-----|
| 1 | 0.0-3.2 s | **Hook**: the paradox stated as fact, no setup | Pain/claim that lands immediately |
| 2 | 3.2-7.0 s | **Setting**: when, who and the game, in one line | Context + relatable situation |
| 3 | 7.0-10.5 s | **Escalation 1**: the confident prediction/expectation | Build stakes |
| 4 | 10.5-13.5 s | **Escalation 2**: the bigger consequence/humor | Increase tension |
| 5 | 13.5-16.2 s | **Break**: the key number/fact that cracks it open | The pivot point |
| 6 | 16.2-17.8 s | **Ironic beat**: the gap between belief and reality | "But that's not what happened" |
| 7 | 17.8-27.0 s | **Pivot**: "You see," with everyday analogy explaining the mechanism | Core insight + metaphor |
| 8 | 27.0-31.4 s | **Payoff**: one thing to do next time | Actionable takeaway |
| 9 | 31.4-34.1 s | **Last line**: ironic, loops back to line 1 | Reinforces hook, enables replay |

**Reference script handling**: When the user supplies a reference script, **analyze it for core insights** — never copy its structure directly. Identify the central insight, supporting facts, and what makes it valuable. Then **rewrite in your own voice** with added perspectives, making it more valuable, not a duplicate.

**Transform, don't translate**: The reference's subject and intended value must be honored; its structure, argument sequence, distinctive expressions and storytelling must not be copied — build the script as an original work. Natural, fluent, culturally appropriate language for the target audience — never literal translations. Regional forms when a country/audience was specified.
3. **Voice.** Record or generate `voice.wav` in the target language, then make its word timings `words.json` (any speech-to-text with word times; make sure it supports the language).
   - Put them in the project folder, e.g. `~/bridge-short/voice/`.
   - Hand-fix the word timings. Everything is timed to words.json.
4. **Shot plan** in `story.ts`: copy `templates/bridge/` (the final bridge source, same as `src/videos/bridge/` of your Remotion project) to `src/videos/<name>/`, register a new composition next to `BridgeShort` in `src/Root.tsx`, and rename it.
   - `SHOTS`: id, a/b frames, light day/golden, crowd mode, `tau` story time.
   - `XFADE`: crossfades at place/time changes.
   - `FLASH_AT`: a white flash after the hook.
   - `CAMS`: per-shot keys `{f, dur?, cut?, s: f => {pos, look, fov, roll}}`.
   - `KICKS`: impact flip-shakes.
   - `DOF`/`dofAt`: lens blur per beat.
   - `FOREGROUND`: near framing props.
   - Every visual reaction lands 0-3 frames before its word.
5. **World.**
   - `lights.ts`: LIGHTS plus the LOOK sky/river/cloud palette per light.
   - `shade.ts`: two-tone shading and `untone()`.
   - `build.ts`: town, houses and Kenney CC0 kit props, recoloured, with sight-line culling of anything blocking a camera.
   - `paint.ts`: HD Canvas2D painted textures with seams painted in as dark tints.
   - `world.ts`: sky shader, fog = horizon colour, river, per-frame posing, sun frozen per shot and camera-relative.
6. **Characters.**
   - `toon.ts`: the Canvas2D `Pen` drawing API, 600x1000 design canvas, soles at y = 975, bean heads, stick limbs, plum variable-width outline, face library.
   - `cast.ts`: camera-facing billboards, crowds, effect cards, blinks, walk cycles. All billboards go on the `NOINK` layer.
   - `cardshade.ts`: cards lit by the scene light, no emissive.
7. **Post** (`Bridge.tsx` + `ink.ts` + `lensblur.ts` + `grade.ts`).
   - Composer order: ink → lens pre → lens main → bloom → NEUTRAL tone map → grade (MSAA 4).
   - Every pixel parameter scales with output height / 1920.
8. **Sound** (`~/bridge-short/audio/`: timeline.py, sfx_gen.py, sfx.py, music.py, instruments.py, dsp.py, mix.py).
   - Event table → synthesized SFX plus an original score ducked under the voice.
   - Output: mix.wav (48 kHz, exact length), stems and cues.md.
   - Lock the picture's time constants before the sound is made. Any later timing change means re-running the sound.
9. **Look checks.** Run `node scripts/bridge-stills.mjs out/<name>/x_ 100,400 0.5`.
   - Set `BRIDGE_ENTRY=src/sandboxes/<n>/index.tsx` to render a sandbox copy.
   - Make side-by-sides against reference frames with `python scripts/sbs_sheet.py out.jpg --ours ... --ref ...`.
   - Send them to an Opus max verifier: 1-3 images, a ≤200-word verdict.
10. **Final render.**
    - `npx remotion render src/index.ts <Comp> out/<name>/video.mp4 --codec h264 --crf 16 --scale 1.3333`
    - Mux with `-map 0:v:0 -map 1:a:0` (Remotion writes a silent audio track).
    - QA: `python scripts/short_qa.py final.mp4 out/<name>/qa shots.json` checks every frame for black, white, frozen and pop frames, plus loudness and sheets.
    - Fix anything it finds, then run a deep Opus audit.
11. **Deliver.** SendUserFile the final mp4, update memory, write notes.

## Final look values (bridge after 4 verifier rounds; all in `templates/bridge/`)
Start every new short from `templates/bridge/` (copy to `src/videos/<name>/`): the look lives in these values, the
story lives in story.ts / build.ts layout / cast.ts roles. Opus max scores at the end: colour day 7, golden 5-6,
lighting 5-6, ink 6, textures 5-6, characters 7, depth 6-7, composition 6-7 (from 5/3/4/5/4/7/4/6 at the start).
- **Light presets** (`lights.ts`, sun camera-relative and frozen per shot):
  - day: az 75 / el 48, lit [1.58,1.5,1.33], shade [.30,.29,.36], lift [.05,.06,.11] (cool tint ONLY in shade), sky
    top #3e7fd2 → horizon #b8d0ec, fog = horizon, 25→300 m, uSat 1.08, ~15 % blue haze past 60 m.
  - golden: az 6 / el 7 (backlit low sun), key toward #FFB36B ×1.5, violet-blue shade (facade ≈ #444380), sky
    #ffc47c → #8a6f8a, peach fog only past 50 m, sun disc #ffcf9e + bloom, contact blobs + real card shadows.
- **Albedos** (`paint.ts`/`build.ts`): muted brick / cream / ochre / terracotta houses with plinth, cornice, sills,
  hoods, door step, chimney + pot, heights 7 / 8.4 / 9.8 m; warm grey/beige stone (saturation −35 % from "storybook");
  ochre wood deck C* ~51-58 with near-black seams; iron dark and desaturated. Never lemon, never lavender lit faces.
- **Ink** (`ink.ts`): #030303, 5.1 px near (6 m) → 3.3 px far (90 m) at 1080x1920, creases ×0.8 from 35°, depth
  jumps from 1 %, fog tint 0.3 only far; character cards on layer `NOINK` (they carry their own plum ink).
- **Lens** (`lensblur.ts` + `dofAt` in story.ts): cInf px at 1080: hook/river CU 15-16, close-ups 12-14, MS 10-12,
  park 7, golden sway 5, wides/aerials 0. Focus on the eyes of the front row.
- **Post** (`Bridge.tsx`): ink → lens pre → lens main → bloom (thr 1.0, int .5, 6 levels, radius .6) → NEUTRAL tone
  map → grade; MSAA 4. Film grain exists but is OFF (reference measures no grain; it quadruples the file size).
- **Characters** (`toon.ts`/`cast.ts`/`cardshade.ts`): bean heads h/w .94, plum ink #241726, eyes .26 W apart, no blush,
  14 expressions; adults 3.5 head-heights; walk bob 5 %, lean 1-7°, planted 0.8 m stride; blinks 0.5-2.3 s; tight
  contact shadow ~.5 under the feet + sun-direction tail by day; golden rim inner only (never an offset outer copy).
- **Camera** (`story.ts`): cuts on big jumps, smootherstep glides 18-40 f, every hold creeps (no static hold ≥4 f),
  flip kicks decaying over 7 f on impacts, 4-4.6° rolls, foreground props (`FOREGROUND`) in ~1/3 of shots.

## Look targets (measured from the reference; see references/reports/)
- **Ink:**
  - World lines: about 3 px at 1080 wide, near-black #0b0a0c, nearly constant with distance. Silhouettes, depth jumps and normal creases only. No line on wall/floor joins or the horizon. Character cards are never outlined by the world ink.
  - Character ink: dark plum #201628-#2f1d28, thicker on the bottom/shadow side.
- **Colour:**
  - Day median luma ~.57. Non-ink p5 ~.23 (no crushed blacks). Lit chroma C* p90 ~55. Day sky top ~#5e93d9, horizon 1.28x brighter.
  - Golden: peach horizon #ffd08a, violet-blue shadows (never brown), backlit sun.
- **Depth:**
  - DOF on about 1/3 of screen time (CU, MS, inserts), cInf 10-16 px at 1080, focus on the eyes. Establishing and wide shots stay sharp.
  - Fog = horizon colour, 25→420 m day, 20→360 m golden.
  - Bloom only on HDR emissives: threshold 1.0.
- **Camera:**
  - Hard cuts on big jumps. Everything else is a smootherstep glide of 18-40 f, peak ≤ 25 px/f at 720p.
  - Every hold pushes in 0.15-0.35 %/f, with 0.6 %/f on punch words.
  - Rolls of 4-5°.
  - No hand-held float. Impact shakes flip sign every frame and decay over 7 f.
- **Characters:**
  - About 3.5 head-heights tall, legs 1.4 HH.
  - Stick limbs about 0.055 of head width, ink-dot hands.
  - Bean head (h/w ~0.93, narrower chin, pointier crown).
  - No blush or eye highlights. Faces at brightness ~.93.
  - Walk bob 3-7 %, lean 1-7°, planted feet.
  - Blinks every 0.5-2.3 s, lasting 4 f.

## Look-match loop (how the bridge look was reached; reuse for any "make it look like X" pass)
1. **Measure the reference first.** One analysis agent per topic (motion, depth, textures, characters, lighting, outlines, grade), each writing numbers, not adjectives, to `references/reports/<topic>.md`. Shared brief: `compare/CONTEXT.md`. Reports are the source of truth for every agent after.
2. **Sandboxes, one owner per file.** Copy the project folder to `src/videos/<name>_{cam,world,mat,char,post}` with entries `src/sandboxes/<n>/index.tsx` (same `index.tsx` as main, only the import path changed). Ownership used for the bridge:
   - cam: story.ts (camera keys, cuts, kicks, DOF table, foreground props)
   - world: world.ts, lights.ts, shade.ts, grade.ts (sun, sky, fog, river, colour, grade)
   - mat: paint.ts, build.ts (painted textures, buildings, props)
   - char: toon.ts, cast.ts, cardshade.ts (character drawing, posing, card lighting, fx cards)
   - post: ink.ts, Bridge.tsx, lensblur.ts (outline pass, composer, lens blur, bloom)
   Agents only edit their own files in their own sandbox and render stills with `BRIDGE_ENTRY=src/sandboxes/<n>/index.tsx node scripts/bridge-stills.mjs out/<name>/<n>/x_ <frames> 0.5`.
3. **Merge** with `python scripts/bridge_merge.py [cam,world,mat,char,post]` (backs main up to `backup/bridge_<time>/`, copies owned files only). Then `npx tsc --noEmit` (filter to the project folder), then **re-sync every sandbox from main** (`cp -f src/videos/<name>/* src/videos/<name>_<n>/`) before the next round.
4. **Verify** with a fresh Opus max agent: side-by-side sheets (`python scripts/sbs_sheet.py out.jpg --ours a b --ref r1 r2`), score each area out of 10 (colour day / golden, lighting, ink, textures, characters, depth, composition) plus a numbered fix list with frame numbers. Map each fix to the file owner and resume that owner's agent with SendMessage (keeps its context). Bridge scores: round 1 5/3/4/5/4/7/4/6 → round 2 5/4/5/6/4/7/6/6 → round 3 see notes.
5. Contracts between owners live in exported constants (e.g. `NOINK` layer from ink.ts, `dofAt`/`FOREGROUND` from story.ts, `LIGHTS`/`LOOK` from lights.ts). Changing a contract means telling every owner that reads it.

## Gotchas
- Kenney nature-kit materials are teal: recolour them by material name in build.ts.
- Cameras end up inside houses: the sight-line culler in build.ts/world.ts removes anything blocking any camera ray.
- Ink in the same merged effect pass as DOF gets overwritten. Ink must be its own pass before the blur.
- Pixel-sized post parameters must scale with resolution: stills are at 0.5, the final at 1.333. R3F clamps dpr to ≥ 1, so `--scale 0.5` stills still render a 1080x1920 buffer.
- **Disk:** every Remotion bundle copies `public/` (~1.3 GB) into `the temp folder\remotion-webpack-bundle-*` and never deletes it. 60+ GB filled the system drive during the bridge passes and a render died with ENOSPC. Always render with `export TEMP='<big drive>/remotion-tmp' TMP='<big drive>/remotion-tmp'` (bridge-stills.mjs sets it itself) and ask the user before deleting old bundle folders in the shared the temp folder (auto mode blocks the sweep). <big drive>/remotion-tmp fills too (~500 folders / 110 GB after the 4 bridge rounds): when a project is finished and nothing is rendering, delete its `remotion-webpack-bundle-*` and `puppeteer_dev_chrome_profile-*` folders there.
- In JS strings write `"<big drive>/remotion-tmp"`, never `"<big drive>\remotion-tmp"` (`\r` becomes a carriage return).
- Remotion writes a silent audio track: mux with `-map 0:v:0 -map 1:a:0`.
- Sub-agents can't write report files in this harness: ask them for a ≤150-word final message and save it yourself to `out/<name>/<n>/REPORT.md`.
- Scratch `.ts` files inside `out/` break `tsc`: name them `.txt`.
- 2K renders run ~4 fps (≈10 min for 67 s). Stills at 0.5 take 3-8 s each after a ~40 s bundle.
- Film grain at 2.5 % made the 2K file 910 MB instead of ~250 MB and will turn to mush on YouTube; the reference has none. Keep it off.

## Readability traps the verifier caught (check every new prop/shot for these)
- **A swing drawn as one rope that disappears behind the kid reads as a HANGING.** Always two ropes to a wide plank
  with the kid between them (`swingKid` in toon.ts), and a frame whose legs clear the arc (A-frame at each end).
- Props or flotsam closer than ~2 m to a lens become huge cut-off blobs at the frame edge. When a camera moves, re-check
  every prop near its new position (the river cameras moved into the floating hats).
- A foreground bush cut by the frame edge reads as a "green ball"; a foreground prop must be recognisable or gone.
- Flags: red + yellow star/diamond reads as Vietnam's. Use a period-correct flag (St George's cross for England 1831).
- Painted signs lit by a side sun go grey-blue and unreadable: give the sign face an unlit material.
- Golden rim light done as an offset outer copy turns every hat into a picture frame: inner rim only, head/torso only.
- Balcony/railing rails at chest height through characters: put the lens ~2.5 m up so rails cross legs, not torsos.
- Flat holds read as freezes in QA (frozen span ≥12 f): every hold needs a creeping push-in.
