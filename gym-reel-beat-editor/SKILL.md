---
name: gym-reel-beat-editor
description: Plan, structure, and prompt beat-synced gym videos for Instagram Reels, TikTok, and YouTube Shorts using an AI video editor. Use when the user asks to edit gym footage, create a motivational, thought-provoking, or hybrid workout reel, sync cuts to a new song's beats, or generate an AI video editor prompt or shot-by-shot cut plan.
---

# Gym Reel Beat Editor

Direct and structure beat-synced vertical gym edits (Instagram Reels, TikTok, YouTube Shorts) for AI video editors. Because the music changes on every run, treat the provided song as the dynamic pacing driver and map gym footage onto its energy curve.

## When to Use

- The user wants to edit gym footage into a short-form vertical reel (9:16).
- The user provides a new song, audio file, BPM, or drop timestamp and wants cuts synced to the beat.
- The user asks for a motivational/high-energy, thought-provoking/cinematic, or hybrid (reflective intro to high-energy drop) gym edit.
- The user wants a structured edit plan, beat-sheet, or copy-paste prompt for an AI video editor.

## Steps

### 1. Gather Dynamic Inputs
Identify what the user provided for this run. If the music or vibe mode is missing, ask briefly before generating the full plan:

- **Audio Driver:** Song title, audio file, BPM, or key timestamps (intro, build-up, main drop, outro).
- **Vibe Mode:** Select one mode based on user intent:
  - **Motivational (High-Energy):** Fast cuts, heavy beat-drops, speed ramps on concentric lifts, high contrast.
  - **Thought-Provoking (Cinematic):** Longer holds, vocal/phrase-synced cuts, reflective pacing, minimal text, room for ambient gym audio.
  - **Hybrid (Reflective Intro to High-Energy Drop):** Opens with 5-8 seconds of quiet, introspective pacing (breath, chalk, stillness, hook text) before snapping into fast, beat-locked heavy lifting cuts on the drop.
- **Footage Pool:** Available gym clips (or clip categories: setup/chalking, heavy lifts/PRs, rest/fatigue, walking in/out).
- **Target Length & Platform:** Default to 20-35 seconds at 9:16 (1080x1920), 30fps (or 60fps for heavy slow-mo).

### 2. Map the Music Arc
Divide the selected section of the track into four narrative phases before assigning any video clips:

1. **Hook (0s - 2s):** Must open mid-action or on a striking visual/audio moment. Never fade in from black.
2. **Build-Up (2s to Drop):** Tension-building section matching prep footage (wrapping wrists, stepping up to the bar, chalking hands, locking eyes).
3. **Drop / Climax (Peak Energy):** Highest intensity lift footage synced directly to downbeats, snares, or bass hits.
4. **Resolution / Outro (Last 3s - 5s):** Decompression clip (racking the bar, exhaling, walking out) engineered to loop back cleanly into frame 1.

### 3. Apply Mode-Specific Pacing, Color, and Audio Rules

- **Motivational Mode:**
  - **Pacing:** Cut every 1-2 beats during the drop; use rapid 0.5-beat flashes during the final 2 seconds of the build-up. Trigger speed ramps (e.g., 100% to 50% slow-mo to 120% snap) right at the sticking point or lockout of a heavy lift.
  - **Color Grading:** High contrast, slightly crushed shadows, desaturated backgrounds so skin tones and physique definition pop. Neutralize harsh fluorescent green/yellow tints.
  - **SFX & Audio Layering:** Add subtle risers/whooshes leading into the drop, low-end bass hits on PR lockouts, and crisp natural sound (barbell clang, chalk clap, zipper) layered under the music so the edit feels physical.

- **Thought-Provoking Mode:**
  - **Pacing:** Hold shots longer (4-8 beats or cutting on vocal phrases instead of every drum hit). Keep camera movement smooth or slightly slowed (75%-80% speed) for reflective moments (sitting on the bench, looking down, catching breath).
  - **Color Grading:** Cooler or muted tones, subtle film grain, and softer highlights to create a moody, introspective atmosphere.
  - **SFX & Audio Layering:** Duck the music slightly during 1-2 key moments so raw gym audio (heavy breath, barbell clang, quiet footsteps) carries emotional weight.

- **Hybrid Mode (Reflective Intro to High-Energy Drop):**
  - **Pacing:** Use Thought-Provoking pacing for the first 5-8 seconds (intro/hook), then snap into Motivational pacing (1-2 beat cuts and speed ramps) on the exact beat drop.
  - **Color Grading:** Shift from muted, softer tones in the reflective intro to punchier high-contrast grading right as the drop hits.
  - **SFX & Audio Layering:** Duck the music in the intro to highlight raw breath/chalk audio, insert a short riser or silence-cut (0.2s-0.5s beat stop) immediately before the drop, then layer in bass impact and crisp lift SFX on the drop.

#### Cinematic Fluorescent-Fix Color Grading Preset (Copy-Paste Ready)
Include this base preset (plus the matching mode tweak) inside the AI Video Editor Prompt whenever harsh overhead gym lighting needs cleanup:

- **Base Preset:** "Color grade this gym footage to remove harsh overhead fluorescent lighting and create a clean, cinematic look. First, neutralize green and yellow color casts by shifting tint slightly toward magenta (+8 to +12) and cooling white balance slightly (-5 to -10). Lower highlights (-15 to -25) so overhead lights do not blow out, drop shadows (-15 to -20) for depth, and add a gentle S-curve for punchy contrast. Desaturate overall background colors (-15 to -20) so bright gym plates and walls recede while keeping skin tones natural and balanced. Increase clarity/texture slightly (+10) for muscle definition, add a subtle vignette (12%), and apply light 35mm film grain (8%) to unify clips shot under mismatched lighting."
- **Motivational Tweak:** "Push contrast slightly higher (+10), deepen the black point so shadows look rich and crushed, and lift warm skin midtones slightly so physique definition pops against a cool, desaturated background."
- **Thought-Provoking Tweak:** "Keep contrast softer and more matte by raising the black point slightly (+5), cool the shadows further into a muted slate-blue tone, and keep saturation low (-25) for a quiet, reflective atmosphere."
- **Hybrid Tweak:** "Apply the muted, cooler matte grade to the opening reflective intro, then snap directly into the high-contrast, deeper-shadow motivational grade on the exact frame of the beat drop."
- **Multi-Gym Color Matching:** When cutting between clips from different gyms or lighting setups (e.g., moody dark lighting vs. bright warm commercial lighting), match exposure and white balance across both environments before applying the final grade so alternating cuts feel cohesive instead of jarring.

### 4. Select from the Reusable Transitions Toolkit (80/20 Rule)
Keep **~80% of cuts as clean hard cuts** matched to motion and beat transients. Pick **1-2 transitions per reel** from this toolkit matched to the song's energy so the edit stays clean and intentional rather than over-processed:

- **Smooth Reverse Zoom + Halftone Overlay (Peak Drop / PR Lockout):**
  - Lead-in clip zooms from `100%` to `135%` scale and rotates `0°` to `5°` clockwise using `cubic-in`.
  - Immediately follow with the same clip duplicated and reversed, zooming back from `135%` to `100%` and `5°` to `0°` using `cubic-out`.
  - Layer a full-frame black-and-white halftone dot texture above the cut point set to `Overlay` blend mode with a `0.5s` fade-out animation.
- **Camera Wipe (Motivational / Hybrid, set-to-set movement):**
  - Apply a fast `0.2s` directional whip-pan/slide transition matching the movement direction of the outgoing clip (e.g., passing behind a weight stack or pillar), with heavy directional motion blur peaking at the cut frame.
- **Luma Fade (Thought-Provoking / Hybrid, intros & mood shifts):**
  - Use a `0.35s` luminance-based fade (`luma fade`) so overhead gym lights and highlights bleed briefly into the next shot before the midtones resolve.
- **Flicker Mask (Motivational / Hybrid, build-up right before the drop):**
  - Insert a `0.2s-0.3s` strobe/flicker pulse (2-3 quick exposure drops or masked flashes alternating on the beat transient) right before settling into the incoming lift clip.
- **Film Burn (All Modes, between sets or leading into the outro):**
  - Layer a brief `0.3s` warm orange-white film burn / light-leak overlay (`Screen` or `Add` blend mode) peaking at `100%` opacity on the exact cut frame, then fading out cleanly.

### 5. Mode-Specific Captions, Hook & Loop Engineering
Never use default AI subtitle templates or clunky black background boxes. Style captions explicitly by mode and keep them inside the **central 9:16 safe zone**:

- **Motivational Captions:** Bold, condensed all-caps sans-serif (e.g., Anton, Bebas Neue, Oswald Bold) in white with a subtle dark drop shadow or soft glow; optionally highlight 1 power word per line in a crisp accent color. Animate with a hard `115% -> 100%` scale pop (`0.1s`) or word-by-word slam synced directly to kick/snare beats. Clear text before cutting to a new scene when appropriate.
- **Thought-Provoking Captions:** Clean, wide-tracked lowercase or sentence case (e.g., Inter, Helvetica Neue, minimal serif), thin-to-medium weight at `75%-85%` opacity, centered in the lower-middle safe zone. Animate with a slow `0.4s` fade-in or gentle upward drift (`+8px`) synced to vocal phrases or breaths.
- **Hybrid Captions:** Open with the minimal, low-opacity Thought-Provoking hook, clear to blank for `0.2s-0.5s` right before the drop, then slam the bold Motivational line/words onto the exact drop frame.
- **On-Screen Hook (0s - 2s):** Always provide a 1-line hook caption designed to stop scrolling on mute (1-4 punchy words for Motivational; 5-9 reflective words for Thought-Provoking/Hybrid).
- **Loop Engineering:** Match the motion direction, lighting, or audio tail of the final 0.5s directly into the opening frame (e.g., walking out of frame into walking into frame, or ending on a breath/barbell clang that bleeds into frame 1) so viewers replay seamlessly.

### 6. Generate the Output Deliverables
Always provide three concise, actionable blocks:

1. **Beat-Synced Timeline Table:** Columns for `Timestamp / Beat`, `Phase`, `Recommended Clip`, `Pacing / Transition`, and `Text / Audio / SFX Cue`.
2. **AI Video Editor Prompt:** A single, copy-paste plain-English prompt the user can feed directly into their AI video editor specifying aspect ratio (9:16), beat-sync rules, 80/20 hard-cut rule, dead-air trimming, speed ramps, the Cinematic Fluorescent-Fix Color Grading Preset (with mode tweak and multi-gym matching), SFX/audio ducking, selected transitions from the toolkit (with exact durations, curves, and blend modes), mode-specific caption typography/motion/safe-zone rules, and loop transition.
3. **Quick Polish Check:** 2-3 fast adjustments to verify before exporting (first-frame hook strength, no blank/error frames or dead-air walk-offs during the drop, UI safe-zone clearance, seamless audio/visual loop).

## Gotchas

- Never hardcode a specific song, artist, or fixed BPM across runs; always recalibrate timestamps to the track provided in the current prompt.
- Avoid cutting *after* the beat; align visual impact frames (bar leaving the floor, lockout, chalk clap) 1-2 frames *before* or directly *on* the beat transient for maximum punch.
- Trim `0.2s-0.4s` of dead air from the start/end of raw clips and never leave walk-away/cooldown frames inside the peak beat drop.
- Inspect for and remove any blank, dark, or broken AI-generated transition/error frames before finalizing.
- Never cut back-to-back between two nearly identical framing angles of the same exercise; respect motion continuity across cuts.
- Limit transitions from the Reusable Transitions Toolkit to 1-2 peak moments per reel so the edit hits hard without feeling repetitive or noisy.
- Keep all text overlays inside the central 9:16 safe zone (avoid the bottom ~20% caption area, top edge, and right-side engagement buttons on Instagram Reels, TikTok, and YouTube Shorts).
- Always neutralize mismatched phone camera lighting, overhead fluorescent green tints, and color temperature shifts between different gyms before applying mode-specific grading.
