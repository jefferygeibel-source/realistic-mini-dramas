# The Last Delivery — Realistic, 45 s dialogue drama

> A midnight courier delivers a package with her own name on it. The man who opens the door says she was never meant to. Then the doorman comes upstairs.

**Workflow version:** v1.3.0 (2026-12-19) · **Mode:** dialogue default ·
**Repo:** https://github.com/jefferygeibel-source/realistic-mini-dramas ·
**Playbook:** https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md

This pack models the current default: a 45-second dialogue drama in **9 shots**
(the usual range is 7–9), with most clips kept around 5–7 seconds after trimming.
It is not a fast-cut pack. Do not cut dialogue down just to hit 45.0 s exactly;
if a performed line needs more room, keep the room and let the total move, or
rework the story before generation.

## Story gate (pass this before generating anything)

| Beat | What happens | Why it is complete |
|---|---|---|
| Setup | Nia arrives at midnight with a package addressed to her. | Courier, place, and anomaly are clear in one shot. |
| Conflict / problem with stakes | Victor pulls her inside and locks the door; the box contains a phone showing Kane approaching. | She is trapped, watched, and running out of time. |
| Twist | Victor was never afraid: Kane works for him, and he has taken Nia's courier badge. | The apparent victim is running the trap. |
| Decision | Nia chooses the phone over safety and fights her way to the window. | She acts instead of only reacting to a revelation. |
| Resolution / payoff | Kane bursts into an empty room; Nia is outside on her bike with the phone and delivers the last line. | Visible changed state — trapped inside becomes free outside with the evidence — plus dialogue payoff. |

A revelation or tease alone would not pass this gate. If, at the timeline gate,
the assembled cut no longer shows the decision and changed state, do not export
it as a finished drama.

## Settings (verified Realistic setup)

Set **Image Type first**, then confirm the rest before every **Create Video**.
The public gallery must never be checked; verify it is OFF every time.

| Field | Value |
|---|---|
| Style | **Realistic** |
| Aspect ratio | **Vertical 9:16** |
| Image Type | **Photorealistic (Cinematic)** — set first |
| Use Creative mode | **OFF** |
| Automatically enhance my image prompt | **OFF** |
| Automatically enhance my video prompt | **OFF** |
| Use Consistent Character | **ON** |
| Lipsync / Narration | **OFF** (dialogue comes from the video prompt) |
| Advanced | **ON** |
| Video Only | **OFF** |
| Manual Video Length | Set per shot below |
| Share this in the public gallery | **OFF** — verify before every Create Video |
| Target length | **45 s**, planned as 9 dialogue-default shots |
| Sum of planned keeps | **≈ 45.0 s** (a plan, not a reason to clip speech) |

**Style tag (start of every image and video prompt):**

```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16.
```

## Duration and line math

Dialogue clips generate at 5–9 s. Generate about 1 s longer than the intended
kept duration so there is handle room, but do not over-lengthen into a frozen
reaction hold. Lines stay concise — one idea, usually no more than about
12 words. The minimum kept-duration floor is
`words / 2.5 + 1.3 s`, rounded up. The floor is a floor, not a target; never
pad it with frozen frames. Every line below is 7 words or fewer, and every
planned keep sits comfortably above its floor.

## Naming and tracking

Project prefix **LD**. First renders are `LD-S01-01` … `LD-S09-01`; portraits
are `LD-C01-01` (Nia), `LD-C02-01` (Victor), and `LD-C03-01` (Kane). Every new
render or repair gets the next take number for that shot — regeneration,
Redesign, and Fix Subtitles included — and a take number is never reused.
Record source take → new take, the selected take per shot, and the generation
ID/time if available. Trimming creates a project/export version, not a new
take, and the final export is not renamed to a take name.

## Character Bible

Identity anchors are hard gates: skin tone, age, hair, and wardrobe must match
the portrait at the start, middle, and end of every clip. The human is the
final identity judge. Use the upper-body line for portraits and for close or
medium close-up start images, and add framing words such as “framed from
mid-chest up, legs and feet out of frame” there; use the full line for medium
and wider shots. A close-up built from a full line naming lower-body clothing,
with a full-body reference, has come out full-body in testing.

- `NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey cross-body messenger bag`
  - upper-body: `NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey messenger-bag strap across the chest`
- `VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand`
  - upper-body: same words; nothing in the line sits below the chest.
- `KANE — 50, broad-shouldered, shaved head, thick black beard, navy doorman coat with brass buttons, black leather gloves`
  - upper-body: same words; nothing in the line sits below the chest.

### Voice Bible

Fixed voice traits are repeated **exactly** in every dialogue prompt for that
character; only the emotion/intensity after them changes per line. Descriptors
cannot guarantee the same voice from clip to clip, so the timeline listen is
the voice gate. Avoid anything that invites a robotic or flat synthetic tone.

- **NIA, fixed:** `26-year-old woman's voice, light New York accent, medium-low pitch, husky textured timbre, brisk base pace, natural conversational delivery with breath and pauses`
- **VICTOR, fixed:** `45-year-old man's voice, neutral American accent, medium pitch, smooth dry timbre, measured base pace, natural conversational delivery with breath and pauses`
- **KANE, fixed:** `50-year-old man's voice, neutral American accent, low pitch, deep gravelly timbre, slow heavy base pace, natural conversational delivery with breath and pauses`

## Character portraits (once per character)

Portraits sit on a clean, plain, neutral background with even, good lighting
and a clear face, hair, and wardrobe — no distracting props or other people.
Scene backgrounds belong in the shot start image, not the portrait. A waist-up
portrait is acceptable if face, hair, and wardrobe are clear and legs/feet are
out of frame; do not regenerate only to force mid-chest framing unless the
framing causes problems.

Portrait **Create Image** may return 1 image; a shot Create Image may return 2.
Selection proof is the border/highlight plus **Create Video** becoming enabled;
a checkmark may or may not appear. Save each portrait with **Save Image** (the
floppy icon on hover; it lands in **Media Library → My Media → My AI Images**;
if Save Image is missing, use **+ Consistent Character**). In the picker,
identify portraits by look and verify the slot order before generating: the
named characters go into **Reference Photo** (and **Reference Photo 2** for a
second one) via **Select Image → My AI Images → Choose**.

**LD-C01 · NIA**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Character reference portrait of NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey messenger-bag strap across the chest. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, clean plain neutral background, even good lighting, sharp focus on face and hair.
```
**LD-C02 · VICTOR**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Character reference portrait of VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, clean plain neutral background, even good lighting, sharp focus on face and hair.
```
**LD-C03 · KANE**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Character reference portrait of KANE — 50, broad-shouldered, shaved head, thick black beard, navy doorman coat with brass buttons, black leather gloves. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, clean plain neutral background, even good lighting, sharp focus on face and hair.
```

## Prop Bible

One important prop at a time, with real-world scale, holder at start and end,
progression, and end-state visibility. Check prop scale at start/mid/end.

| Prop | Scale and handling | Progression | Must be visible at end of |
|---|---|---|---|
| Cardboard box | One small shoebox-sized brown box, carried in two hands, then set on the glass table | Sealed in Nia's hands → on table → tape ripped, flaps open | S03 (open, phone inside) |
| Smartphone | One normal smartphone, palm-sized, held in one hand | Inside box → Nia's hand → clipped to bike handlebars | S05, S07, S09 |
| Courier ID badge | One palm-sized card on a yellow lanyard, blank side toward camera | On Nia's chest → twirled in Victor's hand → his pocket | S06 (in Victor's hand before pocketing) |

Keep the shipping label angled toward Nia and away from camera, the badge's
blank side out, and the phone screen an abstract glowing hallway image, so no
readable writing is invited. Still text-check all three props in every clip
they appear in.

## Camera continuity plan

Matched continuity is the default: subtle angle/scale shifts, same side of the
action, eyelines that meet across cuts. Do not change angle, scale, and
background all at once every clip; one clear angle change is enough to mask a
discontinuity. A motivated reverse is fine when the geography still matches.
Faces stay visible at start/mid/end where possible — scrub the middle of every
clip, not just the ends. Push-ins keep the face in frame; avoid prop-only
extreme close-up end frames that lose the identity anchors.

| Shot | Scale / angle | Screen direction and eyeline | Transition intent |
|---|---|---|---|
| S01 | Medium close-up, slight low angle | Nia screen left, eyeline down to label, door screen right | Establish hallway geography |
| S02 | Medium two-shot, same side | Victor screen right pulls Nia screen left → inside | Continuous motion through the door |
| S03 | Medium, table height | Nia screen left, eyeline down into box; Victor soft screen right | Subtle scale shift, same room side |
| S04 | Medium close-up over Nia's shoulder | Victor screen right at peephole, eyeline back to Nia | Motivated reverse; door stays screen right |
| S05 | Medium close-up | Nia screen left with phone, eyeline to screen then Victor | Match S03 side; badge visible on her chest |
| S06 | Medium close-up | Victor screen right, eyeline to Nia off-screen left | Matched reverse of S05 |
| S07 | Medium wide | Nia screen left drives table toward Victor screen right, exits toward window screen left | Same axis; her exit direction is set up here |
| S08 | Medium wide from inside | Kane bursts in screen right, eyeline to open window screen left | Same geography, now empty where Nia was |
| S09 | Medium close-up tracking | Nia moving left to right, eyeline down to phone then ahead | New location, clear angle change after escape |

## Fresh start vs chaining

A fresh generated start image plus consistent portraits is the identity-safer
default, and most shots here use it. Chaining is conditional: only chain when
the previous clip's end frame passes identity, skin tone, age, hair, wardrobe,
framing/faces, lighting, hands, and prop scale/visibility. The candidates here
are **S06 from S05** and **S07 from S06**, because they share a room and axis —
and only if the end frame still shows the faces and the badge/phone the next
shot needs. Design each such clip's end state so those anchors remain visible.

Chaining route: right-click the clip in **My AI Videos → Save Last Frame**
(it saves to **My AI Images**), then **Create Video From Prompt → Use from
Library → My AI Images →** select the frame **→ Choose**. **Create Video** can
enable with an empty Image Prompt; keep **Consistent Character ON** as identity
insurance unless A/B evidence shows harm. Do not use the **First Frame, Last
Frame** tool for chaining — the future last frame is unknown, and its public
gallery may be checked by default. If identity fails and the end frame lacks
anchors, change method after the first failure; two failures maximum before a
fresh start. If an early chained clip is regenerated after the timeline
listen, downstream chained shots may need re-chaining as new takes.

## Shot list

| Shot | Role | Dialogue (words → floor) | Generate | Planned keep | Start |
|---|---|---|---|---|---|
| S01 | Setup / hook | NIA: “This package is addressed to me.” (6 → 3.7 s) | 6 s | ~5.0 s | Fresh |
| S02 | Conflict | VICTOR: “You were never supposed to deliver it.” (7 → 4.1 s) | 7 s | ~5.5 s | Fresh |
| S03 | Conflict | NIA: “Then who sent it?” (4 → 2.9 s) | 6 s | ~5.0 s | Fresh |
| S04 | Stakes rise | VICTOR: “Kane. The doorman. He's coming up.” (6 → 3.7 s) | 6 s | ~5.0 s | Fresh |
| S05 | Stakes rise | NIA: “It's calling me.” (3 → 2.5 s) | 6 s | ~5.0 s | Fresh |
| S06 | Twist | VICTOR: “Sorry, Nia. Kane works for me.” (6 → 3.7 s) | 7 s | ~5.5 s | Fresh, or chain from S05 if end frame passes |
| S07 | Decision | NIA: “Then come and take it.” (5 → 3.3 s) | 6 s | ~5.0 s | Fresh, or chain from S06 if end frame passes |
| S08 | Resolution | KANE: “Where is she?” (3 → 2.5 s) | 6 s | ~4.5 s | Fresh |
| S09 | Payoff | NIA: “Next delivery: you, Victor.” (4 → 2.9 s) | 6 s | ~4.5 s | Fresh |

Every video prompt below ends with only “No music.” Do not add any mention of
captions or on-screen writing to a video prompt: in live testing, mentioning
them appeared to prime burned-in captions (4 of 4 clips when mentioned; 12
consecutive caption-clean dialogue clips across later runs without the
mention). That is evidence, not a guarantee — text-check every spoken clip.

### S01 · Setup / hook · medium close-up

- **Take:** `LD-S01-01` · **Generate:** 6 s · **Planned keep:** ~5.0 s
- **Consistent Character:** NIA · **Start:** fresh image

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Medium close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame, slight low angle. NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey messenger-bag strap across the chest, screen left at a penthouse door, holding one small shoebox-sized brown cardboard box in two hands, its white shipping label angled toward her and away from camera, rain dripping off her beanie, eyes narrowing as she reads, eyeline down to the label. Marble penthouse hallway at midnight, brass wall sconces casting warm amber light, cold blue city glow from a window at the far end, closed dark wood door screen right. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
LD-S01 — Nia reads her own name. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Slow push-in that keeps her face in frame. Nia lifts the box closer, rereads the label, and her jaw tightens as the door begins to open screen right. Nia says in a 26-year-old woman's voice, light New York accent, medium-low pitch, husky textured timbre, brisk base pace, natural conversational delivery with breath and pauses, stunned and quiet: "This package is addressed to me." Only Nia speaks; everyone else keeps their mouth closed. She ends looking up toward the opening door, face and box both visible. Keep faces, hair, outfits and props identical to the start image. Sound: rain dripping off her jacket, a sharp intake of breath, the low hum of hallway lights, a door latch. No music.
```

### S02 · Conflict · medium two-shot

- **Take:** `LD-S02-01` · **Generate:** 7 s · **Planned keep:** ~5.5 s
- **Consistent Character:** NIA, VICTOR (verify slot order by look) · **Start:** fresh image

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Medium two-shot, vertical 9:16 composition. NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey cross-body messenger bag, screen left in the doorway clutching one small shoebox-sized brown cardboard box to her chest, eyeline to Victor; VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand, screen right inside the entryway gripping her jacket sleeve, eyeline to Nia. Penthouse entryway at midnight, dark wood front door open between them, cold blue window light from the left with warm amber lamp glow from the living room. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
LD-S02 — Victor pulls her inside. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Handheld medium two-shot on the same side of the action. Victor yanks Nia inside by the sleeve, slams the door, and twists the deadbolt shut while she stumbles screen left still holding the box. Victor says in a 45-year-old man's voice, neutral American accent, medium pitch, smooth dry timbre, measured base pace, natural conversational delivery with breath and pauses, clipped and nervous: "You were never supposed to deliver it." Only Victor speaks; everyone else keeps their mouth closed. Both faces and the box stay visible at the end. Keep faces, hair, outfits and props identical to the start image. Sound: door slam, deadbolt clack, jacket fabric snap, rain muffled by the closed door. No music.
```

### S03 · Conflict · medium

- **Take:** `LD-S03-01` · **Generate:** 6 s · **Planned keep:** ~5.0 s
- **Consistent Character:** NIA, VICTOR · **Start:** fresh image

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Medium, vertical 9:16 composition, table-height angle. NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey cross-body messenger bag, screen left kneeling at a glass coffee table, both hands on the tape of one small shoebox-sized brown cardboard box that is jolting on the glass, eyeline down into the box; VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand, soft in the background screen right, watching her. Minimalist luxury penthouse living room at midnight, rain streaking floor-to-ceiling windows, cold blue window light from the left with one warm amber floor lamp on the right. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
LD-S03 — Nia opens the box. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Gentle push-in that keeps Nia's face and the box in frame. The box buzzes on the glass; Nia rips the tape, flips the flaps open, and reveals one normal smartphone glowing inside, held in the box by crumpled brown paper. Nia says in a 26-year-old woman's voice, light New York accent, medium-low pitch, husky textured timbre, brisk base pace, natural conversational delivery with breath and pauses, sharp and defiant: "Then who sent it?" Only Nia speaks; everyone else keeps their mouth closed. She ends looking up toward Victor, face, open box and phone all visible. Keep faces, hair, outfits and props identical to the start image. Sound: phone vibration on glass, tape ripping, cardboard flaps, rain on glass. No music.
```

### S04 · Stakes rise · medium close-up over shoulder

- **Take:** `LD-S04-01` · **Generate:** 6 s · **Planned keep:** ~5.0 s
- **Consistent Character:** VICTOR, NIA · **Start:** fresh image

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Medium close-up over the shoulder, vertical 9:16 composition, framed from mid-chest up on the main subject. VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand, screen right pressed to the front-door peephole, one eye squinting through it, sweat on his forehead; NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey messenger-bag strap across the chest, soft over-the-shoulder shape screen left, face turned toward Victor. Penthouse entryway at midnight, dark wood front door screen right, cold blue window light from the left with warm amber lamp glow spilling in. One brass deadbolt. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
LD-S04 — Victor at the peephole. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Handheld over-the-shoulder, motivated reverse of the previous setup. A distant elevator ding; Victor jerks back from the peephole, face draining, and turns to Nia screen left. Victor says in a 45-year-old man's voice, neutral American accent, medium pitch, smooth dry timbre, measured base pace, natural conversational delivery with breath and pauses, panicked whisper: "Kane. The doorman. He's coming up." Only Victor speaks; everyone else keeps their mouth closed. His face stays visible at the end, eyeline on Nia. Keep faces, hair, outfits and props identical to the start image. Sound: distant elevator ding, a sharp breath, rain, muffled hallway quiet. No music.
```

### S05 · Stakes rise · medium close-up

- **Take:** `LD-S05-01` · **Generate:** 6 s · **Planned keep:** ~5.0 s
- **Consistent Character:** NIA · **Start:** fresh image (this end frame is the S06 chain candidate)

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Medium close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey messenger-bag strap across the chest, one palm-sized courier ID badge on a yellow lanyard against her chest with its blank side toward camera, screen left lifting one normal smartphone out of the open box in one hand, its screen glowing with an abstract blurred hallway image, eyeline to the phone. Minimalist luxury penthouse living room at midnight, rain streaking floor-to-ceiling windows, cold blue window light from the left with one warm amber floor lamp on the right. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
LD-S05 — The phone rings. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Subtle push-in keeping her face, the phone and the badge in frame. The phone erupts with a ringtone in Nia's hand; she flinches, grips it tighter, and looks from the screen toward Victor off-screen right. Nia says in a 26-year-old woman's voice, light New York accent, medium-low pitch, husky textured timbre, brisk base pace, natural conversational delivery with breath and pauses, low and tense: "It's calling me." Only Nia speaks; everyone else keeps their mouth closed. End state holds her face, the phone in her hand and the badge on her chest all clearly visible. Keep faces, hair, outfits and props identical to the start image. Sound: harsh ringtone, rain, a sharp breath. No music.
```

### S06 · Twist · medium close-up

- **Take:** `LD-S06-01` · **Generate:** 7 s · **Planned keep:** ~5.5 s
- **Consistent Character:** VICTOR · **Start:** fresh image, or chain from S05 only if its end frame passes every chain gate

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Medium close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand, screen right standing tall and suddenly calm, a thin smile, twirling one palm-sized courier ID badge on its yellow lanyard around one finger with the blank side toward camera, glasses catching the lamp light, eyeline to Nia off-screen left. Minimalist luxury penthouse living room at midnight, rain streaking floor-to-ceiling windows, cold blue window light from the left with one warm amber floor lamp on the right. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
LD-S06 — Victor reveals the setup. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked medium close-up with a slight push-in. Victor's fear vanishes; he twirls the badge once, catches it flat in his palm, and smiles at Nia off-screen left. Victor says in a 45-year-old man's voice, neutral American accent, medium pitch, smooth dry timbre, measured base pace, natural conversational delivery with breath and pauses, smooth and cold, suddenly calm: "Sorry, Nia. Kane works for me." Only Victor speaks; everyone else keeps their mouth closed. A heavy knock lands on the door after the line; his face and the badge in his hand stay visible at the end. Keep faces, hair, outfits and props identical to the start image. Sound: lanyard whip, rain on glass, a heavy knock on the door. No music.
```

### S07 · Decision · medium wide

- **Take:** `LD-S07-01` · **Generate:** 6 s · **Planned keep:** ~5.0 s
- **Consistent Character:** NIA, VICTOR (verify slot order by look) · **Start:** fresh image, or chain from S06 only if its end frame passes every chain gate

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Medium wide, vertical 9:16 composition. NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey cross-body messenger bag, screen left gripping the edge of the glass coffee table with one hand and holding one normal smartphone in the other, coiled to shove, eyeline to Victor; VICTOR — 45, pale gaunt face, slicked-back salt-and-pepper hair, thin gold wire-rim glasses, open-collar white dress shirt with rolled sleeves, gold signet ring on his right hand, screen right mid-step toward her, one hand reaching out. Minimalist luxury penthouse living room at midnight, rain streaking floor-to-ceiling windows, one tall window screen left, cold blue window light from the left with one warm amber floor lamp on the right. One glass coffee table between them. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
LD-S07 — Nia chooses the phone. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Handheld medium wide on the same axis as the previous shots. Nia rams the glass table into Victor's shins, he crashes backward over the sofa, and she sprints screen left toward the tall window with the phone still in her hand. Nia says in a 26-year-old woman's voice, light New York accent, medium-low pitch, husky textured timbre, brisk base pace, natural conversational delivery with breath and pauses, fierce and breathless: "Then come and take it." Only Nia speaks; everyone else keeps their mouth closed. She ends at the window latch, face and phone visible. Keep faces, hair, outfits and props identical to the start image. Sound: glass table scraping, a body crashing into cushions, running footsteps, rain. No music.
```

### S08 · Resolution · medium wide

- **Take:** `LD-S08-01` · **Generate:** 6 s · **Planned keep:** ~4.5 s
- **Consistent Character:** KANE · **Start:** fresh image

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Medium wide, vertical 9:16 composition. KANE — 50, broad-shouldered, shaved head, thick black beard, navy doorman coat with brass buttons, black leather gloves, screen right bursting through the splintering front door shoulder-first, head snapping toward screen left, face clearly visible. Minimalist luxury penthouse living room at midnight, rain streaking floor-to-ceiling windows, one tall window screen left flung open with white curtains whipping in wind and rain, the room otherwise empty, glass coffee table askew, cold blue window light from the left with one warm amber floor lamp on the right. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
LD-S08 — Kane bursts in too late. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked medium wide, the door bursting toward camera. Kane smashes in, wood splintering, scans the empty room, and locks onto the open window screen left. Kane says in a 50-year-old man's voice, neutral American accent, low pitch, deep gravelly timbre, slow heavy base pace, natural conversational delivery with breath and pauses, roaring: "Where is she?" Only Kane speaks; everyone else keeps their mouth closed. He ends staring at the whipping curtains, face visible. Keep faces, hair, outfits and props identical to the start image. Sound: door splintering, wind and rain rushing in, curtains flapping. No music.
```

### S09 · Payoff · medium close-up tracking

- **Take:** `LD-S09-01` · **Generate:** 6 s · **Planned keep:** ~4.5 s
- **Consistent Character:** NIA · **Start:** fresh image

**Image Prompt**
```
Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Medium close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. NIA — 26, Black woman, close-cropped natural hair under a rain-soaked charcoal beanie, dark brown eyes, small gold nose stud, rain-slick black courier jacket with a yellow reflective stripe across the chest, grey messenger-bag strap across the chest, riding a black fixed-gear bike through the rain moving left to right, one normal smartphone clipped to the handlebars glowing with an abstract incoming-call glow, a fierce half-smile, eyeline down to the phone. Rain-soaked city street at night, streaking red and cyan neon reflections, motion-blurred traffic light bokeh. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
LD-S09 — Nia rides away with the phone. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Handheld tracking alongside her, face kept in frame. Nia pedals hard through the rain, glances at the glowing phone on the handlebars, then looks ahead with a dangerous half-smile. Nia says in a 26-year-old woman's voice, light New York accent, medium-low pitch, husky textured timbre, brisk base pace, natural conversational delivery with breath and pauses, husky and dangerous: "Next delivery: you, Victor." Only Nia speaks; everyone else keeps their mouth closed. She rides on past camera, face and phone visible to the end. Keep faces, hair, outfits and props identical to the start image. Sound: rain, tires hissing on wet asphalt, phone ringing, a distant car horn. No music.
```

## Checks, repair ladder, and trimming

**Generating.** A completion toast may be unlabeled; verify each finished clip
in **My AI Videos** by tag, ID, time, and thumbnail. A library tooltip duration
may be inconsistent — trust the player duration. Timeline clips may run about
4.7–5 s for a 5 s generation, so judge keeps on the timeline, not the label.

**Text check.** Text-check every spoken clip with a full scrub, or
start/mid/end plus the junctions, and check props for readable writing — here
the shipping label, badge, and phone screen. Also scrub the middle of every
clip for identity drift and prop scale.

**Repair ladder, per shot.** If burned-in captions or unwanted writing appear:
right-click the clip → **Fix Video → Fix Subtitles**, once. Review the result
for captions/text, identity, exact dialogue, voice and lip sync, timing and
motion, quality, and continuity. Accept it only if the captions are gone and
the alteration is minor softness or smoothing. **Redesign** once, with a
materially changed prompt, only if captions remain or the artifact is
localized. If face, voice, dialogue, or story action is damaged, skip Redesign
and regenerate. Every repair is a new take number; record source take → new
take, time, cost if shown, duration change, and alteration type. Do not assume
unlimited credits — repairs cost time and possibly credits, so record both
when shown. The agent may mark a clip visually accepted with audio pending;
only the human listen clears audio.

**Trimming.** Never cut dialogue to hit the exact total. Leave handles: start
0.4–0.6 s before the first mouth movement or speech, end 0.8–1.2 s after the
mouth closes or speech ends, up to 1.5 s for a reaction. If audio is
unverified, trim conservatively — often tail-only; do not trim more than 0.5 s
from the head or 1.0 s from the tail unless that part is clearly frozen or
inactive, and if mouth movement is unclear keep the full clip or at least 90%
of it. Use the waveform if one is visible. There is no routine
file-download audio analysis; clip-by-clip listening is for first voice
establishment, risky lines, repairs, and mouth concerns. The human ear is the
final audio check at the timeline gate before export.

## Timeline gate and export

**≡** (top right) → **New**, click **Vertical 9:16** above the preview (the
canvas keeps no fixed default after New), then drag the selected takes from
**My AI Videos** onto track 1 in shot order and click **Auto Align Clips** (the
first clip snaps to 00:00; later ones land where dropped). **Zoom in** to trim
precisely, apply the handle rules above, and click **Auto Align Clips** again.
The editor's **Save current frame** sits on the timeline toolbar if a frame is
needed. Click **Save**; on a new project the **Save project** dialog asks for
the **Project name:** — type `The Last Delivery – Mini Drama`.

At the timeline gate, the human watches and listens from 0:00: story still
complete (setup, conflict, twist, decision, visible payoff), voices consistent
and natural, exact dialogue, no clipped speech, no gaps or frozen holds,
identity and prop scale holding at start/mid/end. Pause here for the human;
also pause only for sign-in, verification, Terms, or payment — never ask for
passwords or codes, never accept terms or buy credits on the user's behalf. If
the user explicitly says to export without listening, export and report audio
as pending.

Then **Export Video** → check **High** / **FullHD** / **MP4** → **Create** (if
a **Progress 1/1** box for an earlier export opens instead, click **Close**,
never **Stop**, wait about 30 seconds, and click **Export Video** again).
Exports are hosted in **My Videos** for up to 50 days. That listing may show
format, size, timestamp, and hosting removal, but not dimensions, duration, or
a download URL — so export metadata is only partly verified unless separately
checked.

## Checkpoint / report format

Keep these statuses separate; do not call the piece fully finished while any
of them is unverified:

- Pipeline complete: yes/no
- Visually checked (identity, prop scale, continuity, start/mid/end): yes/no
- Caption-clean (every spoken clip text-checked): yes/no
- Audio-checked (human timeline listen): yes/no/pending
- Export metadata verified: yes/partly/no
- Selected takes: `LD-S01-__ … LD-S09-__`
- Repairs: source take → new take, method, time, cost if shown, alteration
- Next step and resume info: what remains, and what a fresh session needs

Keep browser work to the tabs the job needs; an extension or debugging banner
is a privacy concern worth flagging, not ignoring.
