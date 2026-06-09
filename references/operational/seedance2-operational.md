---
name: seedance2
description: Use when planning or submitting Seedance 2 / Seedance2 video jobs, especially BVAC lip-sync, plain reference-audio speech timing, strict PiAPI model routing, duration/reference validation, moderation retries, and generated-video audio QA.
---

# Seedance2 Operational Manual

This is a technical operating reference only. Do not place scene composition,
UGC concepting, narrative hooks, or prompt-writing strategy in this skill.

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
apply to provider submission, but prompt-only corpus work may require cinematic,
stylized, product, storyboard, or path-reference structures outside this
workflow's defaults. If engagement data is available, pass it as ranking
evidence only; do not let low-quality viral rows become templates.

## Craft Inputs

Full project orchestration belongs to the upstream video-generation framework.
For ad, UGC, promo, commercial, or cinematic prompt tasks, pass upstream
`ad_strategy_brief` and `film_execution_brief` to the prompting skill; do not
perform strategy or direction here.

## API Surface

- PiAPI endpoint: `POST https://api.piapi.ai/api/v1/task`; poll with
  `GET https://api.piapi.ai/api/v1/task/<task_id>`.
- Use `model: "seedance"`.
- Current formal task types:
  - `seedance-2`: Pro/strict. Required for BVAC and the default for plain
    reference-audio speech timing/lip-sync.
  - `seedance-2-fast`: fast/strict. Use only for explicit non-speech Seedance
    comparison or human override.
- Do not use `-less-restriction` variants in this workflow unless a later
  operator policy overrides it. PiAPI documents matching schemas but +25%
  pricing and no second moderation retry on rejection.
- Deprecated preview/VIP task types are redirected by PiAPI; do not submit them
  from new packages. Formal models default to `480p`, so pass `resolution`
  explicitly when quality matters.
- Provider IDs are not interchangeable. Volcano uses IDs such as
  `doubao-seedance-2-0-260128`; PiAPI uses task types such as `seedance-2`;
  Runway exposes `seedance2`; fal uses `bytedance/seedance-2.0/...`.

## Modes And References

- PiAPI can infer `mode`, but pass it explicitly when validating strict input:
  - no references: `text_to_video`
  - 1-2 images only: `first_last_frames`
  - mixed images/videos/audio or other reference sets: `omni_reference`
- `text_to_video` must not receive reference URLs.
- `first_last_frames` accepts 1-2 images only and may use `aspect_ratio: "auto"`.
- `omni_reference` accepts 1-12 total references across images, videos, and
  audio; audio-only is rejected.
- Audio refs: mp3/wav only, total audio duration <= 15s, and must be accompanied
  by at least one image or video reference.
- Video refs: mp4/mov; total input video duration is capped by PiAPI at about
  15.4s.
- Prompt references must match supplied arrays. PiAPI rejects missing references
  such as `@image3` when only two images were supplied.
- Use public/provider-fetchable URLs. Never send local filesystem paths.
- Official Volcano roles map media explicitly: images as `first_frame`,
  `last_frame`, or `reference_image`; videos as `reference_video`; audio as
  `reference_audio`.

## Duration And Resolution

- Provider range is integer 4-15s, but this workflow's operational contract uses
  only `5`, `10`, or `15` for Seedance jobs.
- Use `5` by default.
- Use `10` only for one continuous self-shot frame.
- Use `15` only for a stable single-scene ad, talking-head/podcast anchor, or
  lip-sync continuity case. Do not use one long job for an internally timed
  montage.
- For BVAC or plain reference audio, choose the smallest allowed duration at or
  above audio length: `<=5s -> 5`, `>5s and <=10s -> 10`, `>10s and
  <=15s -> 15`.
- `seedance-2-fast` does not support 1080p on PiAPI. Use `seedance-2` when
  1080p and Seedance are both required.
- Official Volcano docs expose `generate_audio`, defaulting true, and
  `camera_fixed`, which is not supported for Seedance 2.0. Treat audio and
  camera behavior as provider/prompt/reference controlled, not portable flags.

## Audio / BVAC Lip-Sync Contract

- In this workflow, BVAC means black-video audio carrier: an empty/black MP4
  whose visuals are ignored and whose audio drives speech timing/lip-sync.
- BVAC is not an official provider-named feature found in ByteDance/Volcano,
  PiAPI, fal, or Runway docs. Document it as a local workflow layered over
  official audio/video reference behavior.
- Seedance natively lip-syncs only English and Chinese. For any other language,
  use BVAC: supply the spoken audio on the black MP4 carrier and write the
  spoken line in Latin transliteration of the target language so the model can
  shape mouth movement against phonemes it can read. Do not feed non-Latin
  script directly.
- For English or Chinese speech/lip-sync, use plain reference audio: mp3/wav in
  `omni_reference`, accompanied by at least one image or video reference. Do not
  create a black-video carrier by default.
- Use post-edit voiceover when generated lip-sync is not required.
- Every BVAC or plain reference-audio speech job uses `task_type: "seedance-2"`.
- The black-video carrier must be <= 15s.
- Source-carrier transcript QA is not enough. After generation, extract audio
  from the Seedance output and run a second transcript gate before stitching,
  captions, or delivery.
- If generated-video audio is garbled, wrong-language, silent, semantically
  drifted, or missing required brand/CTA terms, the Seedance clip fails. Do not
  hide failure by replacing it with the clean source carrier unless the human
  explicitly approves a post-audio delivery path.

## Moderation And Queue Gotchas

- Strict `seedance-2` / `seedance-2-fast` may get one alternate review retry on
  content rejection; less-restriction variants do not.
- Official docs and provider wrappers flag real-person face references,
  brand/IP, political content, and visual frame review as moderation-risk
  variables. Treat model/task choice and reference media as diagnosis variables,
  not only prompt wording.
- Content rejection refunds credits per PiAPI, but the task can remain pending
  or retrying before terminal status. Keep polling until completed or failed.
- Seedance peak traffic is documented around 09:00-15:00 GMT; queues can stretch
  to hours.
- Volcano callbacks/statuses include queued/running/succeeded/failed/expired;
  generated URLs can expire quickly, so download outputs immediately.
- PiAPI polling has been observed to return empty or non-JSON bodies mid-queue.
  Treat missing transient JSON as keep-polling, not as task failure, unless the
  provider returns an explicit failed status.

## Stop Conditions

- Stop if a planned BVAC or plain reference-audio speech job is not
  `seedance-2`.
- Stop if a non-English/non-Chinese speech/lip-sync job is not using BVAC with
  Latin-transliterated dialogue.
- Stop if a non-BVAC job routes to Seedance without an explicit comparison or
  override request.
- Stop if references were required but only text-to-video remains.
- Stop if the carrier is longer than 15s or requested duration is not 5/10/15.
- Stop if generated BVAC output has not passed extracted-audio transcript QA.

## Sources

- PiAPI Seedance 2 docs: https://piapi.ai/docs/seedance-api/seedance-2
- Volcano Ark Seedance video task docs: https://www.volcengine.com/docs/82379/1520757?lang=zh
- Seedance 2.0 model card: https://arxiv.org/abs/2604.14148
