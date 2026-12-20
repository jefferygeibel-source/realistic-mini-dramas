# The Donut Job — 2D, 30 s (fast-cut mode)

**Workflow version:** v1.3.0 (2026-12-19) · **Mode:** fast-cut example — **not**
the dialogue default ·
**Repo:** https://github.com/jefferygeibel-source/realistic-mini-dramas ·
**Playbook:** https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md

> **Fast-cut mode, clearly labeled.** The dialogue default is a 45 s drama in
> about 7–9 shots, kept around 5–7 s per clip after trimming. This pack is the
> separate fast-cut mode: 10 short beats in 30 s, which only works because the
> lines are a handful of words and half the beats carry no dialogue at all. Do
> not borrow this pacing for a normal dialogue drama, and do not shorten lines
> or clips further to force a total.

> An overconfident intern plans a midnight heist on the boss's golden donut. The boss is waiting. So is someone else.

## Settings

| Field | Value |
|---|---|
| Style | **2D** |
| Image Type | **2D** |
| Use Creative mode | **ON** |
| Automatically enhance my image prompt | **OFF** |
| Aspect ratio | **Vertical 9:16** |
| Target length | **30 s** fast-cut: 10 short beats, very short lines, half with no dialogue |
| Sum of planned keeps | **≈ 29.8 s** (a plan, not a reason to clip speech) |
| Lipsync HD / Narration | OFF (dialogue comes from the video prompt) |
| Manual Video Length | Set per shot below |
| Share this in the public gallery | **OFF** — verify before every Create Video; it must never be checked |

**Style tag (start of every prompt):**

```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16.
```

## Story gate (pass this before generating anything)

| Beat | What happens |
|---|---|
| Setup | Pip announces the midnight donut heist; Dot kills the cameras for ninety seconds. |
| Conflict / problem with stakes | Pip must cross the office and reach the dome before the cameras return. |
| Twist | Mr. Grant is already waiting, holding the donut — the prize was never under the dome. |
| Decision / reversal | Dot uses Pip as the distraction and takes the donut herself. |
| Resolution / payoff | Dot escapes with the donut; Pip, flat on the desk, declares it the best internship ever. Visible changed state — donut changes hands twice — plus dialogue payoff. |

A revelation or tease alone would not pass this gate. If the assembled cut
fails it at the timeline gate, do not export it as a finished drama.

## Naming and tracking

Project prefix **DJ**. First renders are `DJ-S01-01` … `DJ-S10-01`; portraits
are `DJ-C01-01` (Pip), `DJ-C02-01` (Dot), and `DJ-C03-01` (Mr. Grant). Every
new render or repair gets the next take number for that shot — regeneration,
Redesign, and Fix Subtitles included — and a take number is never reused.
Record source take → new take, the selected take per shot, and the generation
ID/time if available. Trimming creates a project/export version, not a new
take, and the final export is not renamed to a take name.

## Character Bible

Identity anchors are hard gates: skin tone, age, hair, and wardrobe must match
the portrait at the start, middle, and end of every clip. Each character has
two lines: the full line (first) and the upper-body line (second: hair, face,
top and accessories only, nothing below the chest). The upper-body line goes
into the character reference prompt and every close-up, extreme close-up and
medium close-up Image Prompt, and close-ups and medium close-ups add "framed
from mid-chest up, legs and feet out of frame"; the full line goes into
medium, wide and over-the-shoulder Image Prompts. In live testing a close-up
made from a full line naming trousers and boots, with a full-body reference,
came out full-body. Paste the visual part verbatim.

- `PIP — 22, lanky intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge`
  - upper-body: `PIP — 22, intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge`
- `DOT — 30, short IT tech, sharp narrow eyes, purple bob haircut, black hoodie with a yellow lightning-bolt patch, headset around her neck`
  - upper-body: `DOT — 30, IT tech, sharp narrow eyes, purple bob haircut, black hoodie with a yellow lightning-bolt patch, headset around her neck`
- `MR. GRANT — 60, round bald boss, bushy white mustache, tight brown suit, bright red tie`
  - upper-body: `MR. GRANT — 60, round bald boss, bushy white mustache, tight brown suit jacket, bright red tie`


### Voice Bible

Fixed voice traits are repeated **exactly** in every dialogue prompt for that
character; only the emotion/intensity after them changes per line. Descriptors
cannot guarantee the same voice from clip to clip, so the timeline listen is
the voice gate. Avoid anything that invites a robotic or flat synthetic tone.

- **PIP, fixed:** `22-year-old man's voice, neutral American accent, high pitch, bright squeaky timbre, fast base pace, natural conversational delivery with breath and pauses`
- **DOT, fixed:** `30-year-old woman's voice, neutral American accent, medium-low pitch, dry flat timbre, quick base pace, natural conversational delivery with breath and pauses`
- **MR. GRANT, fixed:** `60-year-old man's voice, neutral American accent, low pitch, booming resonant timbre, measured base pace, natural conversational delivery with breath and pauses`

## Prop Bible and camera continuity

One important prop at a time, with real-world scale, holder, progression, and
end-state visibility; check prop scale at start/mid/end. Here that is one
normal hand-sized golden donut: under the glass dome on its cushion (S02) →
already in Mr. Grant's hand, cushion empty (S07) → snatched by Dot and gone
up the vent (S09). The dome, cushion, and donut must never multiply or change
size between those beats. Camera continuity is matched by default — subtle
angle/scale shifts, same side of the action, eyelines that meet across cuts —
with the fast-cut energy coming from the action, not from changing angle,
scale, and background all at once. Faces stay visible at start/mid/end where
possible; scrub the middle of every clip. The S02 donut insert is a prop beat,
not a chain source.

A fresh generated start image plus consistent portraits is the identity-safer
default for every shot here. Chaining is conditional only: chain solely when
the previous end frame passes identity, skin tone, age, hair, wardrobe,
framing/faces, lighting, hands, and prop scale/visibility, via right-click
clip in **My AI Videos → Save Last Frame**, then **Create Video From Prompt →
Use from Library → My AI Images →** select the frame **→ Choose**, keeping
**Consistent Character ON**. Do not use the **First Frame, Last Frame** tool
for chaining; its public gallery may be checked by default. If identity fails
and the end frame lacks anchors, change method after the first failure; two
failures maximum before a fresh start.

## Character portraits (once per character)

Portraits sit on a clean, plain, neutral background with even, good lighting
and a clear face, hair, and wardrobe — no distracting props or other people.
Scene backgrounds belong in the shot start image, not the portrait. A waist-up
portrait is acceptable if face, hair, and wardrobe are clear and legs/feet are
out of frame; do not regenerate only to force mid-chest framing unless the
framing causes problems. Portrait **Create Image** may return 1 image; a shot
Create Image may return 2. Selection proof is the border/highlight plus
**Create Video** becoming enabled; a checkmark may or may not appear. Save each
portrait with **Save Image** (the floppy icon on hover; it lands in
**Media Library → My Media → My AI Images**; if Save Image is missing, use
**+ Consistent Character**). In the picker, identify portraits by look and
verify the slot order before generating: the named characters go into
**Reference Photo** (and **Reference Photo 2** for a second one) via
**Select Image → My AI Images → Choose**. Skin tone, age, hair, and wardrobe
are hard identity gates at start/mid/end; the human is the final identity
judge.

**PIP**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Character reference portrait of PIP — 22, intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```
**DOT**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Character reference portrait of DOT — 30, IT tech, sharp narrow eyes, purple bob haircut, black hoodie with a yellow lightning-bolt patch, headset around her neck. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```
**MR. GRANT**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Character reference portrait of MR. GRANT — 60, round bald boss, bushy white mustache, tight brown suit jacket, bright red tie. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```

## Shot list

| Shot | Role | Framing | Dialogue | Generate (Manual Video Length) | Planned keep |
|---|---|---|---|---|---|
| S01 | HOOK | extreme close-up | PIP: "Tonight, we steal the donut." | 5 s | keep ~3.8 s |
| S02 | Escalation | close-up | none | 4 s | keep ~2.4 s |
| S03 | Escalation | medium | DOT: "Cameras down. Ninety seconds." | 5 s | keep ~3.0 s |
| S04 | Escalation | wide | none | 4 s | keep ~2.6 s |
| S05 | Escalation | medium | PIP: "I'm basically a secret agent." (5 words → 3.3 s floor) | 5 s | keep ~3.4 s |
| S06 | Escalation | close-up | none | 4 s | keep ~2.4 s |
| S07 | TWIST | medium | MR. GRANT: "Looking for this, intern?" | 5 s | keep ~3.0 s |
| S08 | Escalation | close-up | none | 4 s | keep ~2.4 s |
| S09 | PAYOFF | medium | DOT: "Thanks for the distraction." | 5 s | keep ~3.0 s |
| S10 | PAYOFF | close-up | PIP: "Best. Internship. Ever." | 5 s | keep ~3.8 s |

### S01 · HOOK · extreme close-up

- **Dialogue:** PIP: "Tonight, we steal the donut."
- **Manual Video Length:** 5 s
- **Planned keep:** keep ~3.8 s (cut the head before the lean)
- **Use Consistent Character:** PIP

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Extreme close-up, vertical 9:16 composition. PIP — 22, intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge, leaning into camera with a sneaky grin, glasses flashing white, rubbing his hands together, center frame, eyeline to camera. Open-plan office at night, rows of desks, blue moonlight through tall windows, the green glow of an exit sign. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S01 — Pip announces the plan. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Snap zoom into his face. Pip leans into the lens, his glasses flash, and he wiggles his eyebrows. Immediately, within the first half-second, Pip says in a 22-year-old man's voice, neutral American accent, high pitch, bright squeaky timbre, fast base pace, natural conversational delivery with breath and pauses, overconfident whisper: "Tonight, we steal the donut." Only Pip speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: a cartoon sparkle ding, office air-conditioner hum. No music.
```

### S02 · Escalation · close-up

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Planned keep:** keep ~2.4 s (keep only the gleam)
- **Use Consistent Character:** OFF (no character in frame)

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Close-up, vertical 9:16 composition. The golden glazed donut glows under a spotlight on the boss's mahogany desk, light rays and sparkles bursting around the glass dome. Corner boss office at night, big mahogany desk, city skyline through the window, a single desk-lamp spotlight. One golden glazed donut on a red velvet cushion under a glass dome. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S02 — The golden donut. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast push-in. The spotlight blazes on and the donut gleams as cartoon sparkles pop around the dome. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: a bright chime, sparkle twinkles. No music.
```

### S03 · Escalation · medium

- **Dialogue:** DOT: "Cameras down. Ninety seconds."
- **Manual Video Length:** 5 s
- **Planned keep:** keep ~3.0 s (cut in mid-spin)
- **Use Consistent Character:** DOT

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Medium, vertical 9:16 composition. DOT — 30, short IT tech, sharp narrow eyes, purple bob haircut, black hoodie with a yellow lightning-bolt patch, headset around her neck, spinning around in a desk chair to face camera, cracking her knuckles, three glowing monitors behind her, center frame. Open-plan office at night, rows of desks, blue moonlight through tall windows, the green glow of an exit sign. Three glowing monitors, one keyboard. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S03 — Dot kills the cameras. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Whip pan with her spin. Dot spins to face camera, cracks her knuckles, and slams the Enter key; the monitors behind her flick to static. Immediately, within the first half-second, Dot says in a 30-year-old woman's voice, neutral American accent, medium-low pitch, dry flat timbre, quick base pace, natural conversational delivery with breath and pauses, deadpan: "Cameras down. Ninety seconds." Only Dot speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: chair squeak, knuckle cracks, keyboard slam, static fizz. No music.
```

### S04 · Escalation · wide

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Planned keep:** keep ~2.6 s (cut out on the clatter)
- **Use Consistent Character:** PIP

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Wide, vertical 9:16 composition. PIP — 22, lanky intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge, army-crawling at full speed under a row of desks, elbows pumping, tongue sticking out in concentration, moving from screen left to right. Open-plan office at night, rows of desks, blue moonlight through tall windows, the green glow of an exit sign. One stapler on the floor. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S04 — Pip crawls under desks. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast tracking wide. Pip scrambles under the desks, bonks his head on one, and sends a stapler skittering across the floor. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: squeaky elbow scuffs, a hollow bonk, stapler clatter. No music.
```

### S05 · Escalation · medium

- **Dialogue:** PIP: "I'm basically a secret agent."
- **Manual Video Length:** 5 s
- **Planned keep:** ~3.4 s (above the 3.3 s floor for 5 words; keep handles around the line)
- **Use Consistent Character:** PIP

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Medium, vertical 9:16 composition. PIP — 22, lanky intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge, dangling upside-down from an open ceiling vent on a tangle of orange extension cords above the boss's desk, arms spread in a spy pose, center frame. Corner boss office at night, big mahogany desk, city skyline through the window, a single desk-lamp spotlight. Orange extension cords, one golden glazed donut on a red velvet cushion under a glass dome on the desk below. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S05 — Pip drops from the vent. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Snap tilt down with his drop. Pip drops out of the vent, bounces to a stop on the cords, and strikes a spy pose. Immediately, within the first half-second, Pip says in a 22-year-old man's voice, neutral American accent, high pitch, bright squeaky timbre, fast base pace, natural conversational delivery with breath and pauses, smug: "I'm basically a secret agent." Only Pip speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: vent clang, a cord boing, creaking cords. No music.
```

### S06 · Escalation · close-up

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Planned keep:** keep ~2.4 s (cut out the instant the dome lifts)
- **Use Consistent Character:** PIP

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. PIP — 22, intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge, hanging upside-down, both hands stretching for the glass dome, eyes huge behind his glasses, center frame, eyeline down to the donut. Corner boss office at night, big mahogany desk, city skyline through the window, a single desk-lamp spotlight. One golden glazed donut on a red velvet cushion under a glass dome. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S06 — Pip lifts the dome. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Snap zoom on his fingers. Pip's fingertips grip the glass dome and whip it up off the donut. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: a glass ting, creaking cords. No music.
```

### S07 · TWIST · medium

- **Dialogue:** MR. GRANT: "Looking for this, intern?"
- **Manual Video Length:** 5 s
- **Planned keep:** keep ~3.0 s (cut in on the lamp click)
- **Use Consistent Character:** MR. GRANT

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Medium, vertical 9:16 composition. MR. GRANT — 60, round bald boss, bushy white mustache, tight brown suit, bright red tie, swiveling around in a big leather desk chair to face camera, holding the golden donut up between two fingers, a smug grin under his mustache, center frame, eyeline up to Pip off-screen. Corner boss office at night, big mahogany desk, city skyline through the window, a single desk-lamp spotlight, the glass dome lifted and the velvet cushion empty. One golden glazed donut. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S07 — Grant was waiting. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked medium with a snap zoom on the line. The desk lamp clicks on and Mr. Grant swivels his chair around, holding up the donut. Immediately, within the first half-second, Mr. Grant says in a 60-year-old man's voice, neutral American accent, low pitch, booming resonant timbre, measured base pace, natural conversational delivery with breath and pauses, pompous and smug: "Looking for this, intern?" Only Mr. Grant speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: lamp click, leather chair creak, a cartoon record scratch. No music.
```

### S08 · Escalation · close-up

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Planned keep:** keep ~2.4 s (cut out on the splat)
- **Use Consistent Character:** PIP

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. PIP — 22, intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge, falling face-first toward the desk, snapped extension cords flying around him, glasses popping off, center frame. Corner boss office at night, big mahogany desk, city skyline through the window, a single desk-lamp spotlight. Snapped orange extension cords, scattered papers. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S08 — Pip face-plants. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast tilt with the fall. The cords snap and Pip belly-flops onto the desk as papers explode everywhere. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: cord snap, a big cartoon splat, papers fluttering. No music.
```

### S09 · PAYOFF · medium

- **Dialogue:** DOT: "Thanks for the distraction."
- **Manual Video Length:** 5 s
- **Planned keep:** keep ~3.0 s (cut out as she vanishes into the vent)
- **Use Consistent Character:** DOT, MR. GRANT

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Medium, vertical 9:16 composition. DOT — 30, short IT tech, sharp narrow eyes, purple bob haircut, black hoodie with a yellow lightning-bolt patch, headset around her neck, zipping down from the ceiling vent on a fishing line behind Mr. Grant, snatching the donut from his raised hand, screen right; MR. GRANT — 60, round bald boss, bushy white mustache, tight brown suit, bright red tie, frozen in shock, hand still raised, screen left. Corner boss office at night, big mahogany desk, city skyline through the window, a single desk-lamp spotlight. One golden glazed donut, one fishing line. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S09 — Dot snatches the donut. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Whip pan up to the vent. Dot zips down on a fishing line, plucks the donut from Mr. Grant's hand, and zips back up into the vent. Immediately, within the first half-second, Dot says in a 30-year-old woman's voice, neutral American accent, medium-low pitch, dry flat timbre, quick base pace, natural conversational delivery with breath and pauses, deadpan and pleased: "Thanks for the distraction." Only Dot speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: zip-line whizz, a pop, a gasp. No music.
```

### S10 · PAYOFF · close-up

- **Dialogue:** PIP: "Best. Internship. Ever."
- **Manual Video Length:** 5 s
- **Planned keep:** keep ~3.8 s (hard cut to black on the thumbs-up)
- **Use Consistent Character:** PIP

**Image Prompt**
```
2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. PIP — 22, intern, huge round glasses, messy orange hair sticking straight up, oversized blue sweater vest over a white shirt, red lanyard badge, flat on the desk in a pile of papers, glasses crooked, grinning up and giving a shaky thumbs-up, center frame, eyeline to camera. Corner boss office at night, big mahogany desk, city skyline through the window, a single desk-lamp spotlight. Scattered papers. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S10 — Pip's verdict. 2D hand-drawn animation look, clean bold line art, flat cel shading, vibrant saturated colors, expressive faces, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast push-in. Pip pops his head up from the papers, shoves his glasses straight, and flashes a thumbs-up. Immediately, within the first half-second, Pip says in a 22-year-old man's voice, neutral American accent, high pitch, bright squeaky timbre, fast base pace, natural conversational delivery with breath and pauses, dazed and delighted: "Best. Internship. Ever." Only Pip speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: paper rustle, a cartoon twinkle. No music.
```

## Checks, repair ladder, and trimming

**Generating.** A completion toast may be unlabeled; verify each finished clip
in **My AI Videos** by tag, ID, time, and thumbnail. A library tooltip duration
may be inconsistent — trust the player duration. Timeline clips may run about
4.7–5 s for a 5 s generation, so judge keeps on the timeline, not the label.
Verify the public gallery is OFF before every **Create Video**; it must never
be checked.

**Text check.** Text-check every spoken clip with a full scrub, or
start/mid/end plus the junctions, and check props and set dressing for readable
writing — the lanyard badge, monitors, scattered papers, and the exit sign. Also scrub the middle of every clip for identity drift and
prop scale. Every video prompt in this pack ends with only “No music.” Do not
add any mention of captions or on-screen writing to a video prompt: in live
testing, mentioning them appeared to prime burned-in captions (4 of 4 clips
when mentioned; 12 consecutive caption-clean dialogue clips across later runs
without the mention). That is evidence, not a guarantee.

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

**Trimming in fast-cut mode.** The keeps below are short because the lines are
very short and several beats carry no dialogue — that is the fast-cut bargain,
not permission to clip speech. The minimum kept-duration floor
(`words / 2.5 + 1.3 s`, rounded up) still applies to every line, and dialogue
is never cut to hit the exact total. Leave handles: start 0.4–0.6 s before the
first mouth movement or speech, end 0.8–1.2 s after the mouth closes or speech
ends, up to 1.5 s for a reaction. If audio is unverified, trim conservatively
— often tail-only; do not trim more than 0.5 s from the head or 1.0 s from the
tail unless that part is clearly frozen or inactive, and if mouth movement is
unclear keep the full clip or at least 90% of it, even if the total runs long.
Use the waveform if one is visible. There is no routine file-download audio
analysis; clip-by-clip listening is for first voice establishment, risky
lines, repairs, and mouth concerns. The human ear is the final audio check at
the timeline gate before export.

## Timeline gate and export

**≡** (top right) → **New**, click **Vertical 9:16** above the preview (the
canvas keeps no fixed default after New), then drag the selected takes from
**My AI Videos** onto track 1 in shot order and click **Auto Align Clips** (the
first clip snaps to 00:00; later ones land where dropped). **Zoom in** to trim
precisely, apply the handle rules above, and click **Auto Align Clips** again.
The editor's **Save current frame** sits on the timeline toolbar if a frame is
needed. Click **Save**; on a new project the **Save project** dialog asks for
the **Project name:** — type `The Donut Job – Mini Drama`.

At the timeline gate, the human watches and listens from 0:00: story still
complete (setup, conflict, twist or decision, resolution/payoff), voices
consistent and natural, exact dialogue, no clipped speech, no gaps or frozen
holds, identity and prop scale holding at start/mid/end. If the story fails
here, do not export it as a finished drama. Pause here for the human; also
pause only for sign-in, verification, Terms, or payment — never ask for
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
- Selected takes: `DJ-S01-__` … (one per shot)
- Repairs: source take → new take, method, time, cost if shown, alteration
- Next step and resume info: what remains, and what a fresh session needs

Keep browser work to the tabs the job needs; an extension or debugging banner
is a privacy concern worth flagging, not ignoring.
