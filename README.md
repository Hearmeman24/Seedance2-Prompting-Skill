# Seedance 2 Prompting Skill

A portable [Agent Skill](https://www.skills.sh) that turns a creative brief into
captivating, paste-ready video prompts for ByteDance's **Seedance 2** video
generation model.

## What this is

This repository is a single skill (`seedance2-prompting`) plus its reference
corpus. Its **primary objective** is to take a brief — a product, a scene, a
UGC concept, an ad idea — and compile it into a Seedance-safe prompt that is
both *persuasive* and *cinematic*, by combining two distinct knowledge bases:

- **ad-craft** — the persuasion and conversion layer: strategy, single-minded
  proposition, hooks, retention, CTA, platform-native format, and
  advertising-effectiveness science.
- **film-craft** — the cinematic execution layer: screenwriting, directing,
  shot design, blocking, lighting, camera movement, and editing grammar.

The skill itself (`SKILL.md`) is the prompting engine. It writes prompts only —
it does not choose providers, validate model IDs, submit jobs, or approve
outputs. All operational constraints (model routing, reference limits,
durations, moderation, audio QA) live in the operational reference and are read
first.

## Architecture / file organization

```
seedance2-skill/
├── SKILL.md                                  # The prompting engine (entry point)
├── README.md                                 # This file
└── references/
    ├── operational/
    │   └── seedance2-operational.md          # Model routing, reference limits,
    │                                         #   durations, moderation, audio QA
    ├── film-craft/                           # Cinematic execution layer
    │   ├── film-craft.md                     #   Router + decision rules
    │   ├── film-craft.json                   #   Machine-readable index
    │   ├── screenwriting.md                  #   Structure, character, dialogue, subtext
    │   ├── directing.md                      #   Spine/tone, blocking, directing actors
    │   ├── cinematography.md                 #   Framing, camera, lighting, editing grammar
    │   └── sources.md                        #   Provenance of the distilled rules
    └── ad-craft/                             # Persuasion / conversion layer
        ├── ad-craft.md                       #   Router + decision rules
        ├── ad-craft.json                     #   Machine-readable index
        ├── strategy.md                       #   Single-minded proposition, awareness, sophistication
        ├── hooks-and-cta.md                  #   First 1–3 seconds, slippery slide, CTA
        ├── structures.md                     #   AIDA, PAS, BAB, FAB, VSL, ABCD — and when to use which
        ├── platform-format.md                #   Meta/Reels, TikTok, YouTube/Shorts, UGC native feel
        ├── effectiveness.md                  #   Binet & Field, Ehrenberg-Bass, System1, emotion
        ├── script-formatting.md              #   AV two-column script formatting
        └── sources.md                        #   Provenance of the distilled rules
```

**What each part does:**

- `SKILL.md` — the engine. Defines required input, compile modes, job modes
  (native lip-sync, reference-audio lip-sync, audio-carrier lip-sync,
  post-edit voiceover), and the read → extract → combine → compile loop.
- `references/operational/` — the hard constraints. Read this *before* writing
  any prompt; it governs what Seedance 2 can and cannot do.
- `references/film-craft/` and `references/ad-craft/` — the two craft corpora.
  Each has a `.md` router (decision rules + pointers into the topic files) and
  a `.json` index for fast machine lookup, plus topic files and a `sources.md`.

## Execution instructions (for AI agents)

The skill runs a deterministic loop. Do not freelance from memory — read the
references and pull concrete rules.

1. **Read operational constraints first.**
   Open `references/operational/seedance2-operational.md` and confirm the job
   mode, model routing, reference-image/clip limits, duration, moderation, and
   audio QA requirements. These bound everything downstream.

2. **Extract from ad-craft** (if the brief is selling or driving action).
   Open `references/ad-craft/ad-craft.md` (or `.json`), then pull from the
   relevant topic files:
   - the single-minded proposition and audience awareness (`strategy.md`),
   - the hook for the first 1–3 seconds and the CTA (`hooks-and-cta.md`),
   - the persuasion structure that fits the brief (`structures.md`),
   - the platform-native format rules (`platform-format.md`),
   - effectiveness guardrails (`effectiveness.md`).

3. **Extract from film-craft** (the cinematic execution).
   Open `references/film-craft/film-craft.md` (or `.json`), then pull:
   - scene/beat construction and subtext (`screenwriting.md`),
   - spine, tone, and blocking (`directing.md`),
   - framing, camera movement, lighting, and editing grammar
     (`cinematography.md`).

4. **Combine.** Map the ad-craft persuasion beats onto film-craft shot design:
   the hook becomes the opening shot, the proposition drives the blocking and
   subtext, the CTA lands on a deliberate final frame. The two layers are not
   alternatives — they compose.

5. **Compile a Seedance-safe prompt.** Fold the combined intent into the prompt
   shape and limits defined by the operational reference. Respect the active
   job mode (UGC self-shot, lip-sync, FPV/path, product commercial, stylized
   transformation, reference identity lock, time-segmented beats, extension/
   edit, etc.).

### Empty-MP4 audio-carrier technique (non-English / Chinese lip-sync)

Seedance 2 natively supports lip-sync for English and Chinese. For any other
language, use the **audio-carrier** technique: supply the target speech as a
short audio track muxed into an otherwise empty/black MP4, and pass that MP4 as
the driving reference. Seedance reads the audio off the carrier clip and drives
the mouth to it, sidestepping the native-language limitation. Use job mode
`audio_carrier_lip_sync` and follow the audio QA steps in the operational
reference.

## Installation

This skill is distributed through **[skills.sh](https://www.skills.sh)**, Vercel
Labs' open Agent Skills Directory, using the open-source
[`skills` CLI](https://github.com/vercel-labs/skills) (`npx skills`).

Install with the GitHub shorthand:

```bash
npx skills add Hearmeman24/Seedance2-Prompting-Skill
```

Equivalent with the full URL:

```bash
npx skills add https://github.com/Hearmeman24/Seedance2-Prompting-Skill
```

If you need to target this skill explicitly (for example if the repo grows to
hold more than one skill), pass `--skill` with the SKILL.md folder name:

```bash
npx skills add https://github.com/Hearmeman24/Seedance2-Prompting-Skill --skill seedance2-prompting
```

No account, login, or manual submit/publish step is required. With the `skills`
CLI, a public git repo containing a `SKILL.md` is installable immediately; the
skill auto-appears on the skills.sh leaderboard via anonymous install telemetry
the first time it is installed through the CLI. (Telemetry can be disabled with
`DISABLE_TELEMETRY` or `DO_NOT_TRACK`, and is auto-disabled in CI — disabling it
means installs won't count toward the leaderboard.)

Once the repo has recorded at least one CLI install, its directory page will
resolve at the standard pattern:

```
https://www.skills.sh/Hearmeman24/Seedance2-Prompting-Skill/seedance2-prompting
```

> Note: until the repo has been indexed (i.e., installed at least once through
> the CLI), the directory page above may return "resource not found." The
> install commands work regardless — indexing only affects the leaderboard
> listing, not installability.

> Not to be confused with GitHub's own `gh skill` CLI, which targets the same
> open Agent Skills spec but is a separate system from skills.sh.
