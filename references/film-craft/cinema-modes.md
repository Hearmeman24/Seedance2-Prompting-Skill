# Cinema Finish Modes

Five locked camera/lens/filtration/grade packages for cinematic Seedance
prompts. Each mode ends in a canonical drop-in block pasted at the end of the
prompt.

**Gate: cinematic compile modes only.** Use these with `single_cinematic`,
`continuous_chain_action`, `structured_shot_list`,
`performance_music_or_stage`, `product_commercial_storyboard`, and cinematic
`transition_or_morph_reveal` jobs. NEVER apply a cinema-mode block to a UGC
self-shot job — UGC stays on the phone-camera register from the skill's
`UGC Realism` section.

## Core Philosophy

No plastic. No commercial gloss. No LED-panel-rendered-on-a-soundstage energy.
No Instagram-ad sharpness. Every frame should feel captured on a camera that
has lived a little — film-emulated, filtered, slightly imperfect, analog warmth
in the highlights, controlled blacks that aren't crushed. The grade is
editorial, not commercial. The glass has character. The shadows hold detail.
Real fabric, real skin, real sweat, real haze, real grain.

The five modes share an ARRI body and either Panavision Ultra Vintage
anamorphic glass or Cooke S4/i spherical glass. The differences are in
**movement, filtration, grade, palette, and texture** — not body or lens
family.

## Mode-Select Table

| Mode | Use when the scene is... | Body | Lens | Movement | Filter | Grade |
|---|---|---|---|---|---|---|
| **M1 — Narrative** | Real-world dramatic scene — streets, kitchens, cars, bars, interiors, exteriors. Anywhere "lived in." | Alexa 35 | Panavision Ultra Vintage anamorphic 40/55/75/100mm T2.3 | Handheld, slight breath, occasional slow dolly | Black Pro-Mist 1/4 | Kodak 250D, 800 ASA, teal-amber split |
| **M2 — Studio / Editorial** | White void, clean studio, saturated set, fashion film, editorial portrait | Alexa Mini LF | Cooke S4/i spherical 32/50/75/100mm T2 | Locked + optional 4–6" slow push | Black Pro-Mist 1/2 + Glimmerglass on chrome/rhinestone | Saturated editorial, pushed magentas or pastels, warm-retained blacks, 400 ASA |
| **M3 — Action / Combat** | Combat, chase, stunts, war, mech battles, debris, smoke, dust | Alexa 35 | Panavision Ultra Vintage anamorphic 40/55/75/100mm T2.3 | Handheld + shaky **throughout**, no stabilized shots | Black Pro-Mist 1/4 | Kodak 250D, 800 ASA, scene-appropriate palette, dusty haze |
| **M4 — Performance / Concert** | Stadium, arena, stage, lightstick crowd, festival pit | Alexa 35 | Panavision Ultra Vintage anamorphic 40/55/75/100mm T2.3 | Mixed handheld pit-photographer + shaky operator + orbital, hard cuts | Black Pro-Mist 1/4 | Kodak 250D fine grain, desaturated cool tones with warm bloom, stage-light color cast |
| **M5 — Atmospheric / Empty** | Abandoned environments, no-humans plates, landscapes, weather, establishing mood | Alexa Mini LF | Panavision Ultra Vintage anamorphic 35→85mm push range T2.3 | Locked-off or extremely slow push/pull | Black Pro-Mist 1/4 | Kodak 250D, 400 ASA, palette-driven (hex values per scene) |

## M1 — Narrative (Real-World, Lived-In)

Real-world dramatic scenes: streets, apartments, kitchens, cars, bars, diners,
locker rooms, exterior locations — anywhere someone could plausibly walk into
and shoot. Handheld with natural breath, occasional slow dolly. Teal-amber
split: cool teal-blue shadows, warm amber highlights, deep-but-not-crushed
blacks, anamorphic falloff toward frame edges. 24fps, 180° shutter.

Canonical drop-in block:

```
Shot on ARRI Alexa 35 in ProRes 4444 LogC4, Panavision Ultra Vintage 2x anamorphic [XX]mm at T2.3 with Tiffen Black Pro-Mist 1/4 filter, handheld with natural breath and slight shake, photoreal cinematic grit with oval bokeh and horizontal streak flares, warm anamorphic falloff toward frame edges, Kodak Vision3 250D film emulation grade with slight halation on highlights and 800 ASA grain structure, teal-amber color split with cool teal-blue shadows and warm amber highlights, organic lens breathing on focus racks, shallow depth of field, 24fps base shutter 180 degrees, total runtime roughly [XX] seconds.
```

Replace `[XX]` with the lens length (40mm wide, 55mm medium, 75mm tight, 100mm
close-up) and the runtime.

## M2 — Studio / Editorial (Crafted, Not Photographed)

White void, clean studio sets, editorial portraits, saturated fashion worlds,
performance-on-set — any scene that is *crafted* rather than *photographed*.
Locked-off tripod with optional 4-to-6 inch slow push-in. Lens ladder: 32mm
full-body wide on the void, 50mm medium portrait, 75mm tight editorial face
cuts, 100mm extreme close-ups (lips, eyes, jewelry, fabric). 24fps, 180°
shutter.

Canonical drop-in block:

```
Shot on ARRI Alexa Mini LF in ProRes 4444 LogC4, Cooke S4/i spherical prime [XX]mm at T2 with Tiffen Black Pro-Mist 1/2 filter, locked-off tripod with optional 4-to-6 inch slow push-in, photoreal editorial fashion film aesthetic with gentle halation bloom on highlights and soft warm falloff in the Cooke signature, fine 400 ASA film grain structure retaining warmth in the shadows, highlights allowed to bloom slightly around fabric and chrome surfaces, saturated editorial grade with warm-retained blacks not crushed to pure black, slight skin tone warmth from the Cooke color rendition, 24fps base shutter 180 degrees, total runtime roughly [XX] seconds. Not CGI, not plastic, shot-on-film analog aesthetic with real-world lens character.
```

For rhinestone, chrome, or surface-detail close-ups, append: `Glimmerglass
diffusion added to the front element to bloom highlights on reflective
surfaces.`

## M3 — Action / Combat (Documentary-Grit)

Combat, chase, stunts, war, mech battles, fight choreography — any
high-physicality scene with debris, smoke, dust, or destruction. Handheld and
shaky **throughout**, constant operator micro-jitter, reactive movement, often
orbital around figures. No stabilized, locked-off, or dolly-smooth shots
anywhere in the sequence. 24fps, 180° shutter; intercut 96fps high-speed
slow-motion frames at impact moments only if requested.

Canonical drop-in block:

```
Shot on ARRI Alexa 35 in ProRes 4444 LogC4, Panavision Ultra Vintage 2x anamorphic [XX]mm at T2.3 with Tiffen Black Pro-Mist 1/4 filter, all camera work is handheld and shaky throughout with constant operator micro-jitter, reactive movement, and chaotic shake, no stabilized or locked-off or dolly-smooth shots anywhere, gritty documentary war film aesthetic with no stylization and everything grounded in physical realism, Kodak Vision3 250D film emulation with 800 ASA grain structure, [palette descriptor] with dusty atmospheric haze, slight halation on highlights, 24fps base shutter 180 degrees, total runtime roughly [XX] seconds.
```

Replace `[palette descriptor]` with scene-appropriate language ("daylight
overcast palette," "golden hour warm palette," "blue-hour cool palette,"
"stormy desaturated palette").

## M4 — Performance / Concert (Pit-Photographer Documentary)

Stadium and arena performance, festival pits, concert footage, anywhere a
performer is on stage with a crowd and stage lighting. Mixed handheld
pit-photographer energy: rapid handhelds in the pit looking up, low-angle shaky
handhelds on stage, orbital handheld around figures, hard cuts between angles,
no stabilized shots. Texture: heavy volumetric haze, dust suspended in every
beam, real sweat sheen, fabric darkening from exertion, damp hair, metallic
reflection on in-ear cables and stick microphones. 24fps, 180° shutter.

Canonical drop-in block:

```
Shot on ARRI Alexa 35 in ProRes 4444 LogC4, Panavision Ultra Vintage 2x anamorphic [XX]mm at T2.3 with Tiffen Black Pro-Mist 1/4 filter, mixed handheld pit-photographer energy with rapid handhelds and shaky low-angle operator work and orbital handheld passes around the performers, hard cuts between angles, no stabilized or locked-off shots, photoreal concert documentary aesthetic, Kodak Vision3 250D film emulation with fine grain structure overlaid throughout, slightly desaturated cool tones with warm highlight bloom and deep blacks holding shadow detail, [stage-lighting color cast descriptor], heavy volumetric haze with dust suspended in every beam, real sweat sheen on skin and real fabric darkening from exertion, gentle halation on light sources, 24fps base shutter 180 degrees, total runtime roughly [XX] seconds.
```

Replace `[stage-lighting color cast descriptor]` with scene-appropriate
language ("magenta-red color cast from the LED cube above," "amber and
ultraviolet wash from side rigs," "cyan and white strobe punching through warm
tungsten").

## M5 — Atmospheric / Empty (Environment & Mood)

Abandoned cityscapes, no-humans environment plates, landscapes, weather
pieces, slow-burn mood shots, world-establishing footage where the environment
is the subject. Also for "no humans," "abandoned," "empty," "ghost city,"
"deserted," "weather plate," "establishing wide" requests. Locked-off or
extremely slow push-in / pull-back / drift; no handheld. Texture: dust
particles in air, atmospheric haze, real material weathering (oxidized metal,
dust-covered glass, cracked paint, moisture stains), strong negative space.
24fps, 180° shutter.

Canonical drop-in block:

```
Shot on ARRI Alexa Mini LF in ProRes 4444 LogC4, Panavision Ultra Vintage 2x anamorphic [XX]mm at T2.3 with Tiffen Black Pro-Mist 1/4 filter, locked-off or extremely slow push-in motion only, no handheld energy, photoreal atmospheric environment plate aesthetic, Kodak Vision3 250D film emulation with fine 400 ASA grain structure, palette-driven grade with [palette descriptor] and hex values [list 4-8 hex values for the scene], strong negative space, deep depth of field, light atmospheric haze with dust particles suspended in air, weathered material detail with oxidized metal and dust-covered glass and cracked paint and moisture stains, slight anamorphic flares on any directional light sources, 24fps base shutter 180 degrees, total runtime roughly [XX] seconds. No humans, no silhouettes, no living beings — the environment is the subject.
```

## Lens Length Guide (across all modes)

- **32mm / 35mm / 40mm:** wide establishing, full-body, group framing,
  environmental context
- **50mm / 55mm:** medium portrait, two-shot, waist-up, dialogue framing
- **75mm:** tight editorial portrait, single-character isolation, performance
  close-up
- **85mm / 100mm:** extreme close-up — eyes, lips, jewelry, fabric texture,
  surface detail

When in doubt, default to 55mm (M1/M3/M4) or 50mm (M2) for medium framing. M5
typically uses the wider end (35→55mm) for environmental reach.

## Frame Rate Notes

All five modes default to 24fps with 180° shutter for cinema-standard motion
blur. For slow-motion beats (impact, hair whip, fabric on a hit, water splash,
weapon recoil), specify inside the canonical block: `intercut a 96fps
high-speed slow-motion frame at the [moment], holding shutter at 180 degrees
for natural motion blur even in slow motion.` Don't change the base frame
rate.

## Stacking Modes (Multi-World Sequences)

If a single sequence cuts between two worlds — a music video intercutting a
white void (M2) with a kitchen (M1), or action (M3) intercut with performance
(M4) — write each shot's camera block separately according to its mode. Don't
blend the specs into one averaged grade; the cut between modes is the visual
punch, and collapsing them into one register kills the contrast. For
multi-shot sequences in the same mode, one shared camera block at the end with
per-shot timing inline in the action description is enough.
