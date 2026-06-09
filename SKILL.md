---
name: seedance2-prompting
description: Use when compiling paste-ready Seedance 2 / Seedance2 video prompts — UGC self-shot scenes, lip-sync (English/Chinese native, or the audio-carrier technique for unsupported languages), FPV/path prompts, product commercials, stylized/anime transformations, reference identity locks, camera/shot vocabulary, time-segmented beats, video extension or editing, effects/camera replication, music beat-matching, educational explainers, ad-craft or film-craft handoffs, structured shot lists, and quality-filtered prompt corpus patterns.
---

# Seedance2 Prompting

This skill writes prompts only. It does not choose providers, validate model
IDs, submit jobs, approve outputs, or bypass gates. For all operational
constraints (model routing, reference limits, durations, moderation, audio QA),
read the bundled reference at `references/operational/seedance2-operational.md`
first.

## Required Input

Before writing a prompt, confirm the caller provides:

- compile intent (see Compile Mode), if already classified
- job mode: `native_lip_sync`, `reference_audio_lip_sync`,
  `audio_carrier_lip_sync`, `post_edit_voiceover`, or an explicit
  comparison/override
- duration, aspect ratio, language, and scene purpose
- reference list in payload order with each reference role
- subject identity / wardrobe / accessory facts that must stay stable
- environment, light direction, and known visible-text risks
- transcript plus Latin transliteration when lip-sync is required
- one iteration note: what changed since the previous attempt, or `first pass`
- corpus metadata when using dataset examples: row/id/source link, source video
  or reference evidence, author, and engagement metrics if available
- `ad_strategy_brief` when the prompt sells, promotes, converts, or represents a
  brand/product
- `film_execution_brief` when the prompt depends on shot design, performance,
  blocking, lighting, camera behavior, or scene rhythm

If the brief lacks a watch reason, visual beat, reference role map, or speech
mode, return a blocker instead of inventing the missing structure.

## Craft First: Read → Extract → Combine (REQUIRED for conversion or cinematic video)

For ANY conversion-oriented or cinematic video — ads, UGC ads, promos, VSL
snippets, product commercials, branded shorts, or any clip whose job is to
captivate or sell — you MUST first mine BOTH bundled craft reference sets and
fold their ideas into the Seedance prompt. Do not skip straight to prompt text.

Run this loop before compiling:

1. **READ** — Open and read the relevant material in both reference trees:
   - `references/ad-craft/` for strategy, single-minded proposition, audience
     awareness, market sophistication, hooks and retention, persuasion
     structures (AIDA, PAS, BAB, FAB, VSL, etc.), CTA, platform/format craft,
     and advertising-effectiveness science.
   - `references/film-craft/` for screenwriting (structure, character, dialogue
     subtext, scene construction), directing (spine/tone, blocking/staging,
     performance), and cinematography (framing, shot size, camera movement,
     lighting, editing grammar, mise-en-scène).

2. **EXTRACT** — Pull the specific ideas this asset needs. From ad-craft, extract
   WHAT the asset must say and WHY it sells: the proposition, the hook for the
   first 1–3 seconds, the persuasion structure, the CTA, and the platform-native
   feel. From film-craft, extract HOW the scene should feel and be staged: the
   emotional spine, the visual beat, shot sizes, camera behavior, blocking,
   lighting, and rhythm.

3. **COMBINE** — Translate both layers into a single Seedance-safe prompt.
   ad-craft decides the message and selling logic; film-craft decides the
   feeling and staging; this skill renders both as concrete prompt text
   (subject, action, camera, light, audio, final frame) inside the chosen
   compile mode. Where the two collide, resolve toward what keeps the viewer
   watching and converting, and note the tradeoff in `craft_handoff_notes`.

If the caller already supplied an `ad_strategy_brief` and/or
`film_execution_brief`, treat those as the extracted output and skip directly to
COMBINE. Use this handoff shape for the briefs:

```json
{
  "ad_strategy_brief": {
    "job": "",
    "smp": "",
    "audience_awareness": "",
    "market_sophistication": "",
    "structure": "",
    "hook": "",
    "cta": "",
    "platform_notes": "",
    "brand_requirements": []
  },
  "film_execution_brief": {
    "spine": "",
    "visual_beat": "",
    "shot_size": "",
    "camera_behavior": "",
    "blocking": "",
    "lighting": "",
    "performance_subtext": "",
    "continuity_constraints": []
  }
}
```

If a craft decision conflicts with Seedance operational constraints, model
limits, speech mode, reference roles, or UGC self-shot requirements, return a
blocker or adapt the execution conservatively and name the tradeoff in
`craft_handoff_notes`.

When a `video_project_state` object is supplied by an upstream orchestrator, do
not rewrite the whole state. Return a `state_patch` containing only changed
`references`, `provider_plan`, `prompts`, `qa`, `decisions`, or `delivery`
fields.

## Corpus Quality Gate

When using scraped or community prompt examples, filter before learning from
them. Exclude rows that are too short, template placeholders, emoji-only prompt
fragments, bare celebrity/IP/political name-drops, or concepts without an
executable visual scene.

Use likes, comments/replies, reposts/retweets, quotes, views, or author signal
only after quality filtering. A high-engagement but vague row may justify a
compile mode as demand evidence, but it must not become the template.

Prefer examples with source-video evidence, clear timing, camera language,
reference roles, concrete constraints, and visible artifact controls.

## Compile Mode

Use `ugc_single_beat` by default for UGC, talking-head, selfie, food, room,
travel insert, and any 5s/10s stable clip.

Use `structured_shot_list` only when the user explicitly wants a structured
Seedance multi-shot experiment or the visual plan genuinely needs multiple timed
shots. Do not use it to hide an internally timed montage inside a stable
self-shot ad.

Other corpus-backed modes:

- `single_cinematic`: text-only cinematic or style prompt with one clear beat.
- `continuous_chain_action`: one uninterrupted take with sequential cause-effect
  beats; do not imply cuts.
- `fpv_path_or_marker_reference`: follow route/marker references while removing
  red lines, arrows, numbers, labels, and overlays from the final video.
- `storyboard_or_panel_sequence`: map panels or `Image A/B` placeholders into a
  canonical role map before writing shots.
- `transition_or_morph_reveal`: define start state, transition mechanism,
  escalation, final state, and final frame.
- `product_commercial_storyboard`: lock hero product facts, macro texture beats,
  lifestyle context, brand/text policy, and final product payoff.
- `stylized_anime_or_nonreal`: lock character design, background style, motion
  style, and style-specific artifact controls.
- `reference_identity_and_axis_lock`: lock identity, wardrobe, left/right
  placement, camera axis, and 180-degree rule.
- `performance_music_or_stage`: separate visual performance cues, generated
  audio risk, diegetic sound, and post-edit audio plan.
- `long_prompt_compression`: compress or split prompts that exceed the active
  adapter limit while preserving locked variables and shot order.

## Single-Beat Structure

Write one compact director paragraph in this order:

1. duration, aspect, capture style, language, and one-shot purpose
2. explicit reference roles
3. audio-timing and Latin-transliterated transcript when lip-syncing
4. subject, action, scene, and environment
5. wardrobe and accessories
6. camera mode, framing, and one camera move or stable camera behavior
7. 3-6 scene-specific realism anchors and light direction
8. concrete ambient sound
9. final frame

Prefer precise subject/action language over broad mood. Use one main action per
short shot. Avoid stacked camera moves and compound "then this, then that"
actions unless using approved shot-list mode.

## Shot-List Structure

For deliberate longer Seedance sequences, define stable components once, then
write timed shots:

```text
FORMAT: <duration>s / <shot count> shots / <aspect>
SUBJECTS: <stable identity, wardrobe, refs>
ENVIRONMENT: <shared location, light, landmarks>
STYLE: <plain-language finish and concrete constraints>
Shot 01 (<start>-<end>): <shot size>. <single action>. <camera behavior>. <ambient/SFX if needed>.
```

Each shot should have one subject action and one camera idea. Preserve the same
character name/identifier and wardrobe wording across shots.

## Prompt Structure Blueprint

Every prompt fills these slots in order: subject/character setup,
scene/environment, action/motion, camera movement, timing breakdown,
transitions/effects, audio/sound design, style/mood. The Single-Beat and
Shot-List structures above are the two concrete layouts of this same slot order.

For one continuous clip longer than ~8s, segment the action by time inside the
single paragraph instead of implying cuts:

```text
0-3s: opening beat
3-6s: development
6-10s: escalation
10-15s: resolution and final frame
```

Keep one main action per segment. This is timing inside one take, not a cut
list; switch to `structured_shot_list` when you actually need separate shots.

## Camera And Shot Vocabulary

Use concrete, named camera language instead of vague motion words.

- Camera moves: push in, pull back, pan, tilt, track, orbit, crane, whip pan,
  Hitchcock dolly zoom, fisheye.
- Shot sizes: extreme close-up, close-up, medium shot, full shot, wide /
  establishing shot.
- Pick one move (or a deliberately stable camera) per short shot; do not stack
  moves.
- To copy motion from a video reference, state exactly what to replicate, e.g.
  "follow @Video1's camera movement exactly"; a bare reference does not imply
  its own role.

## Style And Audio Modifiers

- Visual finish: cinematic, film grain, anime, photoreal — but keep UGC jobs on
  the self-shot register from `UGC Realism` rather than glossy commercial words.
- Mood: tense, warm, epic, comedic, documentary.
- Audio direction: name the music mood, specific SFX, and voice tone; never
  leave sound design implicit. Speech/lip-sync wording stays in
  `Speech And Lip-Sync Wording`.

## Capability Patterns

Reusable prompt-writing moves; combine each with a compile mode rather than a
new mode.

- Character consistency: anchor identity to the reference image and repeat the
  stable identity wording across shots.
- Camera replication: instruct the model to completely reference the source
  video's camera movement.
- Effects / transition replication: describe the specific transition or visual
  effect to mimic, not just "like the reference".
- Video extension: extend a source clip forward or backward and describe only
  the new content to add.
- Video editing: change one named plot element while holding the rest of the
  scene constant.
- Music beat-matching: sync visual hits to the audio reference's rhythm
  (`performance_music_or_stage`).
- Dialogue direction: give the line plus voice/tone direction; speech
  reliability still follows the `Speech And Lip-Sync Wording` rules.
- One-take sequence: a single uncut continuous shot (`continuous_chain_action`).
- E-commerce / product showcase: `product_commercial_storyboard`.
- Explainer / educational: stage a clear, legible demonstration or visualization
  of the process being taught.

Input file counts, sizes, output duration, resolution, and real-face moderation
limits are operational gates — confirm them against
`references/operational/seedance2-operational.md`, do not restate them in prompt
text.

## Corpus Mode Rules

- For `continuous_chain_action`, write one continuous camera path and a linked
  sequence of cause-effect beats. Use "no cuts" only if the brief requires it.
- For `fpv_path_or_marker_reference`, state that markers are guides only and
  must not appear in the final output.
- For `storyboard_or_panel_sequence`, normalize placeholders such as `Image A`,
  `{{image 1}}`, storyboard panel, and `@Image1` into one role map.
- For `transition_or_morph_reveal`, keep object identity readable through the
  change and avoid sudden unrelated scene jumps.
- For `product_commercial_storyboard`, include product scale, material/texture,
  package/label text policy, macro detail, lifestyle use, and final payoff.
- For `stylized_anime_or_nonreal`, do not fight the style with live-action
  realism language; specify the style boundaries and common artifacts.
- For `reference_identity_and_axis_lock`, repeat stable names/positions in every
  shot and state when the camera must not cross the axis.
- For `performance_music_or_stage`, do not promise reliable lyrics or dialogue
  unless the job is a lip-sync mode; otherwise describe stage audio or post
  audio.
- For `long_prompt_compression`, return the compressed prompt plus a list of
  details removed or merged.

## References

- Use the active adapter's tag convention. Some adapters use `@ImageN` /
  `@VideoN`; others use lowercase variants. Do not mix tag syntaxes in one
  prompt.
- Mention every supplied reference exactly once in the role map before using it
  creatively.
- Role examples: identity/face/body, wardrobe, room layout, product, first
  frame, last frame, motion reference, audio-timing reference.
- For synthetic or fictional persona references, state that they are identity
  and style references for a synthetic/fictional persona, not a copy of a real
  person. Keep handling professional and SFW.
- Use provider-fetchable URLs only; never write local filesystem paths into
  prompt text.

## Speech And Lip-Sync Wording

Seedance natively lip-syncs only **English** and **Chinese**. Choose the speech
mode by language and whether generated lip-sync is required.

- **Native lip-sync (English or Chinese)** — `native_lip_sync` /
  `reference_audio_lip_sync`. Provide the line and voice/tone direction. When a
  plain audio reference (mp3/wav) is supplied, instruct the model to use it as
  timing, speech, and lip-sync guidance alongside the required image/video
  reference. Do not mention black visuals; there are none.

- **Audio-carrier (empty-MP4) technique for unsupported languages** —
  `audio_carrier_lip_sync`. For ANY language Seedance does not natively
  lip-sync, create an empty/black MP4 that carries the spoken audio track, and
  feed that MP4 as an audio-timing / lip-sync carrier reference. In the prompt,
  write the mechanism plainly: use the video reference only as audio-timing and
  lip-sync guidance and ignore its black visuals. Include a **Latin
  transliteration** of the speech near that instruction so the model can shape
  the mouth movements; keep actual English brand/product/app/CTA tokens in exact
  English/Latin spelling. The carrier video duration limits apply — confirm them
  in the operational reference.

- **Post-edit voiceover alternative** — `post_edit_voiceover`. When generated
  lip-sync is not required, do not include voiceover, dubbing, transcript,
  transliterated speech, `@Audio`, captions, subtitles, music, or transition
  sounds. Ask for ambient/diegetic phone audio only and state that the verified
  voiceover is added later in post.

General rules:

- Never write internal mode shorthand (e.g. an internal carrier acronym) into
  paste-ready prompt text. Describe the mechanism in plain words.
- Generated speech should sound phone-recorded in the same environment, with
  believable room tone, street noise, cafe chatter, car cabin tone, wind,
  market ambience, or other location-specific sound around it.
- Never transliterate English brand/CTA tokens into another script; keep them in
  exact English/Latin spelling.

## UGC Realism

- The camera must feel self-shot: selfie handheld, propped phone, or small
  tripod.
- Avoid operator-shot coverage, smooth third-person tracking, glossy commercial
  grading, render-engine language, and generic cinematic bloat unless the
  process explicitly asks for a studio/cinematic look.
- Add inspectable details tied to the scene: skin sheen, flyaway hair, fabric
  folds, dashboard glare, window reflections, counter height, mirror edges,
  background clutter, or product texture.
- Use positive placement constraints for risks: captions added later, license
  plates out of focus, dashboard screens unreadable, no readable signage unless
  approved.

## Room And Text Risks

When using a room ref, say the room is a spatial layout reference, not a flat
background plate. Require matching furniture positions, window direction, floor
plane, contact shadows, body scale, and camera perspective.

If storefronts, labels, menus, flags, posters, UI, or signs can appear, specify
approved readable text, plausible short generic text, or no readable text.

## Output

Return a strict object:

- `prompt`
- `mode`
- `paste_ready_prompt`
- `reference_role_map`
- `locked_variables`
- `timeline_or_shots`
- `constraints`
- `rejected_or_missing_inputs`
- `adapter_tag_assumption`
- `known_risk_constraints`
- `iteration_note`
- `prompt_chain_state`
- `craft_handoff_notes`
- `state_patch` when `video_project_state` was supplied

Use this `prompt_chain_state` shape for multi-shot or iterative work:

```json
{
  "chain_id": "<slug-or-ad-name>",
  "turn_index": 1,
  "base_intent": "",
  "compile_mode": "",
  "locked_variables": {
    "subject": "",
    "wardrobe": "",
    "style": "",
    "environment": "",
    "camera_baseline": ""
  },
  "reference_roles": [],
  "timeline_or_shots": [],
  "constraints": [],
  "last_prompt": "",
  "change_from_previous": ""
}
```

For prompt-only tasks, return `prompt_chain_state` so the next turn can continue
without drift.

Keep the final prompt under 4000 characters unless the active adapter has a
different verified limit. If the draft exceeds the limit, switch to
`long_prompt_compression` and return what was removed or merged.

## Common Mistakes

- Skipping the ad-craft + film-craft read→extract→combine loop on a conversion
  or cinematic job.
- Writing a paragraph that mixes several actions and camera moves.
- Letting references imply their own roles.
- Using internal mode shorthand in prompt text instead of a plain-language
  mechanism.
- Transliterating English brand/CTA tokens into another script.
- Adding a generic negative tail instead of concrete constraints.
- Changing prompt, refs, duration, and camera language in the same retry.
- Using a high-engagement but low-quality prompt as the template.
- Copying scraped rows that are too short, placeholder-filled, or only name-drop
  a known person/IP without executable scene structure.
- Using vague motion words where a named camera move or shot size is needed.
- Leaving sound design implicit instead of naming music mood, SFX, and voice
  tone.

## References (bundled)

- `references/operational/seedance2-operational.md` — operational constraints,
  model routing, reference limits, durations, moderation, and audio QA.
- `references/ad-craft/` — advertising strategy, hooks, persuasion structures,
  CTA, platform/format craft, and effectiveness science.
- `references/film-craft/` — screenwriting, directing, and cinematography craft.
