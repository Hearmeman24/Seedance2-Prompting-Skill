---
name: seedance2
description: Use when planning Seedance 2 / Seedance2 video jobs — duration discipline, reference limits, native lip-sync languages, the black-video audio carrier (BVAC) technique, moderation risk variables, and generated-audio QA. Provider-neutral; covers the model's behavior, not any one provider's API.
---

# Seedance2 Operational Manual

This is a technical operating reference only. It is provider-neutral: it
describes how the Seedance 2 model behaves and the operational gates any
submission path must respect, not any specific provider's API surface. Do not
place scene composition, UGC concepting, narrative hooks, or prompt-writing
strategy in this reference.

## Prompt Delegation

Before compiling a Seedance prompt, dynamically load the companion Seedance 2
prompting skill. That skill may validate inputs and gates, but it must not
author creative direction by itself.

## Dataset-Backed Prompt Routing

When a task involves prompt authoring, prompt rewriting, corpus evaluation, or
reference-prompt synthesis, classify the request before delegation:

`ugc_single_beat`, `bvac_lip_sync`, `single_cinematic`,
`structured_shot_list`, `continuous_chain_action`,
`fpv_path_or_marker_reference`, `storyboard_or_panel_sequence`,
`transition_or_morph_reveal`, `product_commercial_storyboard`,
`stylized_anime_or_nonreal`, `reference_identity_and_axis_lock`,
`performance_music_or_stage`, or `long_prompt_compression`.

Load the prompting skill with the compile intent. Operational constraints still
apply to any submission, but prompt-only corpus work may require cinematic,
stylized, product, storyboard, or path-reference structures outside this
workflow's defaults. If engagement data is available, pass it as ranking
evidence only; do not let low-quality viral rows become templates.

## Craft Inputs

Full project orchestration belongs to the upstream video-generation framework.
For ad, UGC, promo, commercial, or cinematic prompt tasks, pass upstream
`ad_strategy_brief` and `film_execution_brief` to the prompting skill; do not
perform strategy or direction here.

## Generation Modes And References

- Three structural modes, by reference set:
  - no references: text-to-video
  - 1-2 images only: first/last-frame
  - mixed images/videos/audio: omni/multi-reference
- Text-to-video jobs must not receive reference URLs or reference tags in the
  prompt.
- First/last-frame jobs accept 1-2 images only.
- Multi-reference jobs typically accept up to ~12 total references across
  images, videos, and audio; audio-only reference sets are rejected.
- Audio references: mp3/wav, total audio duration <= 15s, and must be
  accompanied by at least one image or video reference.
- Video references: mp4/mov; providers cap total input video duration at
  roughly 15s.
- Every reference mentioned in the prompt must exist in the supplied payload.
  Providers reject prompts that name a missing reference (e.g. `@image3` when
  only two images were supplied).
- Use public, provider-fetchable URLs. Never send local filesystem paths.
- Some providers map media to explicit roles (first frame, last frame,
  reference image, reference video, reference audio); match the active
  adapter's convention.

## Duration And Resolution

- The model's duration range is integer 4-15s, but this workflow's operational
  contract uses only `5`, `10`, or `15` for Seedance jobs.
- Use `5` by default.
- Use `10` only for one continuous self-shot frame or one continuous cinematic
  take.
- Use `15` only for a stable single-scene ad, talking-head/podcast anchor, or
  lip-sync continuity case. Do not use one long job for an internally timed
  montage.
- For BVAC or plain reference audio, choose the smallest allowed duration at or
  above audio length: `<=5s -> 5`, `>5s and <=10s -> 10`, `>10s and
  <=15s -> 15`.
- Providers commonly default to a low resolution (e.g. 480p); set resolution
  explicitly when quality matters, and confirm the chosen model tier supports
  1080p before promising it.
- Treat audio generation and camera-lock behavior as prompt/reference
  controlled, not as portable submission flags; flags like `camera_fixed` are
  not reliably supported for Seedance 2.0.

## Audio / BVAC Lip-Sync Contract

- In this workflow, BVAC means black-video audio carrier: an empty/black MP4
  whose visuals are ignored and whose audio drives speech timing/lip-sync.
- BVAC is not an official model or provider feature. Document it as a local
  workflow layered over official audio/video reference behavior.
- Seedance natively lip-syncs only English and Chinese. For any other language,
  use BVAC: supply the spoken audio on the black MP4 carrier and write the
  spoken line in Latin transliteration of the target language so the model can
  shape mouth movement against phonemes it can read. Do not feed non-Latin
  script directly.
- For English or Chinese speech/lip-sync, use plain reference audio: mp3/wav in
  a multi-reference job, accompanied by at least one image or video reference.
  Do not create a black-video carrier by default.
- Use post-edit voiceover when generated lip-sync is not required.
- The black-video carrier must be <= 15s.
- Source-carrier transcript QA is not enough. After generation, extract audio
  from the Seedance output and run a second transcript gate before stitching,
  captions, or delivery.
- If generated-video audio is garbled, wrong-language, silent, semantically
  drifted, or missing required brand/CTA terms, the Seedance clip fails. Do not
  hide failure by replacing it with the clean source carrier unless the human
  explicitly approves a post-audio delivery path.

## Moderation And Queue Gotchas

- Use strict moderation defaults. Some providers sell less-restricted variants
  at a price premium that also forfeit the alternate moderation review retry;
  this workflow does not use them unless a later operator policy overrides it.
- Real-person face references, brand/IP, political content, and visual frame
  review are documented moderation-risk variables. Treat model/tier choice and
  reference media as diagnosis variables, not only prompt wording.
- A content rejection may leave the task pending or retrying before terminal
  status. Keep polling until the provider returns an explicit completed or
  failed status; transient empty responses mid-queue mean keep polling, not
  task failure.
- Peak-traffic queues can stretch to hours.
- Generated output URLs can expire quickly; download outputs immediately.

## Stop Conditions

- Stop if a non-English/non-Chinese speech/lip-sync job is not using BVAC with
  Latin-transliterated dialogue.
- Stop if references were required by the concept but only text-to-video
  remains; do not degrade a reference-planned job into a text-only substitute.
- Stop if the carrier is longer than 15s or the requested duration is not
  5/10/15.
- Stop if generated BVAC output has not passed extracted-audio transcript QA.

## Sources

- Seedance 2.0 model card: https://arxiv.org/abs/2604.14148
- Volcano Ark Seedance video task docs (first-party ByteDance platform):
  https://www.volcengine.com/docs/82379/1520757?lang=zh
