# Hold the Line — 3D, 30 s (fast-cut mode)

**Workflow version:** v1.3.0 (2026-12-19) · **Mode:** fast-cut example — **not**
the dialogue default ·
**Repo:** https://github.com/jefferygeibel-source/realistic-mini-dramas ·
**Playbook:** https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md

> **Fast-cut mode, clearly labeled.** The dialogue default is a 45 s drama in
> about 7–9 shots, kept around 5–7 s per clip after trimming. This pack is the
> separate fast-cut mode: 10 short beats in 30 s, which only works because the
> lines are one to five words and the action beats carry no dialogue at all.
> Do not borrow this pacing for a normal dialogue drama, and do not shorten
> lines or clips further to force a total.

> A farmer, his wife and their adult daughter get through one night of an outbreak: the warning, the breach, the dead engine, the escape, the dawn.

## Settings

| Field | Value |
|---|---|
| Style | **3D** |
| Image Type | **3D** |
| Use Creative mode | **ON** |
| Automatically enhance my image prompt | **OFF** |
| Aspect ratio | **Vertical 9:16** |
| Target length | **30 s** fast-cut: 10 short beats, one-to-five-word lines, action beats with no dialogue |
| Sum of planned keeps | **≈ 29.6 s** (a plan, not a reason to clip speech) |
| Lipsync HD / Narration | OFF (dialogue comes from the video prompt) |
| Manual Video Length | Set per shot below |
| Share this in the public gallery | **OFF** — verify before every Create Video; it must never be checked |

**Style tag (start of every prompt):**

```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16.
```

## Story gate (pass this before generating anything)

| Beat | What happens |
|---|---|
| Setup | June sees the figures coming up the road and raises the alarm. |
| Conflict / problem with stakes | The family boards the door, the window bursts, and they run for the truck. |
| Twist / decision | The engine dies with the figures closing in; June spots the barn fire and the family commits to the escape anyway. |
| Resolution / payoff | The truck breaks through, and at dawn on the ridge the three are together and alive: “We held.” Visible changed state — besieged house becomes open ridge at sunrise — plus dialogue payoff. |

A revelation or tease alone would not pass this gate. If the assembled cut
fails it at the timeline gate, do not export it as a finished drama.

## Naming and tracking

Project prefix **HL**. First renders are `HL-S01-01` … `HL-S10-01`; portraits
are `HL-C01-01` (Dale), `HL-C02-01` (June), and `HL-C03-01` (Rosa). Every new
render or repair gets the next take number for that shot — regeneration,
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

- `DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt`
  - upper-body: `DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt` (same words: nothing in the full line sits below the chest)
- `JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse`
  - upper-body: `JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse` (same words: nothing in the full line sits below the chest)
- `ROSA — early 20s, dark curly hair in a loose braid, freckles, oversized rust-red hoodie`
  - upper-body: `ROSA — early 20s, dark curly hair in a loose braid, freckles, oversized rust-red hoodie` (same words: nothing in the full line sits below the chest)


### Voice Bible

Fixed voice traits are repeated **exactly** in every dialogue prompt for that
character; only the emotion/intensity after them changes per line. Descriptors
cannot guarantee the same voice from clip to clip, so the timeline listen is
the voice gate. Avoid anything that invites a robotic or flat synthetic tone.

- **DALE, fixed:** `50-year-old man's voice, neutral American accent, low pitch, gruff weathered timbre, slow commanding base pace, natural conversational delivery with breath and pauses`
- **JUNE, fixed:** `late-40s woman's voice, neutral American accent, medium-low pitch, calm steely timbre, measured base pace, natural conversational delivery with breath and pauses`
- **ROSA, fixed:** `early-20s woman's voice, neutral American accent, high pitch, bright clear timbre, fast base pace, natural conversational delivery with breath and pauses`

## Prop Bible and camera continuity

One important prop at a time, with real-world scale, holder, progression, and
end-state visibility; check prop scale at start/mid/end. The through-line prop
is one normal hand-carried kerosene lantern: in Rosa's hands at the window
(S03) → carried as June hauls her out (S05) → sprinting at center (S06) →
hanging from Rosa's hand at dawn (S10). The small battery radio (S01), claw
hammer and planks (S02), and the truck's normal finger-sized ignition key
(S07) each appear in one beat and must stay real-world scale in the hand.
Camera continuity is matched by default — subtle angle/scale shifts, same side
of the action, eyelines that meet across cuts — with the fast-cut energy coming
from the action, not from changing angle, scale, and background all at once.
Faces stay visible at start/mid/end where possible; scrub the middle of every
clip, and do not end a clip on a prop-only frame that loses the faces.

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

**DALE**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Character reference portrait of DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```
**JUNE**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Character reference portrait of JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```
**ROSA**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Character reference portrait of ROSA — early 20s, dark curly hair in a loose braid, freckles, oversized rust-red hoodie. Front-facing, framed from mid-chest up, legs and feet out of frame, neutral expression, plain neutral background, even soft lighting, sharp focus on face.
```

## Shot list

| Shot | Role | Framing | Dialogue | Generate (Manual Video Length) | Planned keep |
|---|---|---|---|---|---|
| S01 | HOOK | medium close-up | JUNE: "They're coming up the road." | 5 s | keep ~3.8 s |
| S02 | Escalation | medium | none | 4 s | keep ~2.6 s |
| S03 | Escalation | close-up | ROSA: "Dad!" | 5 s | keep ~2.8 s |
| S04 | Escalation | medium | none | 4 s | keep ~2.6 s |
| S05 | Escalation | medium | JUNE: "Truck. Go!" | 5 s | keep ~2.8 s |
| S06 | Escalation | wide | none | 4 s | keep ~2.6 s |
| S07 | TWIST | close-up | DALE: "Come on. Come on!" | 5 s | keep ~3.0 s |
| S08 | Escalation | wide | none | 4 s | keep ~2.8 s |
| S09 | PAYOFF | medium close-up | JUNE: "Dale. The barn!" | 5 s | keep ~2.8 s |
| S10 | PAYOFF | wide | JUNE: "We held." | 5 s | keep ~3.8 s |

### S01 · HOOK · medium close-up

- **Dialogue:** JUNE: "They're coming up the road."
- **Manual Video Length:** 5 s
- **Planned keep:** keep ~3.8 s (cut the head before she moves)
- **Use Consistent Character:** JUNE

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Medium close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse, at a tall farmhouse window, gripping a small battery radio, face hardening as she stares out through the glass, screen right, eyeline out the window. Farmhouse window at dusk; beyond the glass a dirt road with shambling shadowy cartoon figures with glowing pale eyes walking toward the house; cool blue dusk outside, warm lantern light on her face. One small battery radio. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S01 — June spots them. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast push-in to her face. June snaps the radio down from her ear and whips around toward the room. Immediately, within the first half-second, June says in a late-40s woman's voice, neutral American accent, medium-low pitch, calm steely timbre, measured base pace, natural conversational delivery with breath and pauses, flat and urgent: "They're coming up the road." Only June speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: radio static cutting out, a wind gust, low distant moaning. No music.
```

### S02 · Escalation · medium

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Planned keep:** keep ~2.6 s (cut out on the grab)
- **Use Consistent Character:** DALE

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Medium, vertical 9:16 composition. DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt, mid-swing, claw hammer raised high in his right hand, left hand bracing a wooden plank across the farmhouse front door, center frame. Farmhouse front door at night, warm lantern light, two more planks leaning against the wall. One claw hammer, three wooden planks. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S02 — Dale boards the door. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked medium with a snap zoom on each strike. Dale drives the nails home with three fast, hard hammer strikes and snatches the next plank. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: three loud hammer strikes, wood creak, a heavy thump from outside the door. No music.
```

### S03 · Escalation · close-up

- **Dialogue:** ROSA: "Dad!"
- **Manual Video Length:** 5 s
- **Planned keep:** keep ~2.8 s (cut in on the shatter)
- **Use Consistent Character:** ROSA

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. ROSA — early 20s, dark curly hair in a loose braid, freckles, oversized rust-red hoodie, clutching a lit kerosene lantern at chest height, eyes going wide, flinching, center frame, a tall dark window directly behind her. Weathered farmhouse kitchen at night, warm kerosene lantern light from below, cold blue moonlight through the windows. One kerosene lantern. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S03 — Window bursts behind Rosa. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Handheld close-up that jolts with the impact. The window explodes inward behind Rosa in a spray of glass shards; she ducks low, the lantern swinging wildly. Immediately, within the first half-second, Rosa says in an early-20s woman's voice, neutral American accent, high pitch, bright clear timbre, fast base pace, natural conversational delivery with breath and pauses, terrified scream: "Dad!" Only Rosa speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: glass shattering, loud moaning through the gap, lantern clank. No music.
```

### S04 · Escalation · medium

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Planned keep:** keep ~2.6 s (cut out after the second thud)
- **Use Consistent Character:** DALE

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Medium, vertical 9:16 composition. DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt, swinging the butt of an old double-barrel shotgun at a broken window, screen left, eyeline to the window. Weathered farmhouse kitchen at night, warm kerosene lantern light from below, cold blue moonlight through the windows, shambling shadowy cartoon figures with glowing pale eyes reaching in through a broken window at screen right. One double-barrel shotgun. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S04 — Dale drives them back. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Handheld whip pan with the swing. Dale slams the shotgun butt into the window frame twice, knocking the reaching arms back out into the dark. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: two heavy wooden thuds, moaning, wind. No music.
```

### S05 · Escalation · medium

- **Dialogue:** JUNE: "Truck. Go!"
- **Manual Video Length:** 5 s
- **Planned keep:** keep ~2.8 s (cut out on the door bang)
- **Use Consistent Character:** JUNE, ROSA

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Medium, vertical 9:16 composition. JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse, hauling Rosa toward the back door by the wrist, mid-stride, screen right, eyeline to the door; ROSA — early 20s, dark curly hair in a loose braid, freckles, oversized rust-red hoodie, stumbling after her with the lantern, screen left. Weathered farmhouse kitchen at night, warm kerosene lantern light from below, cold blue moonlight through the windows. One kerosene lantern. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S05 — June hauls Rosa out. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast handheld follow. June yanks Rosa across the kitchen and kicks the back door open. Immediately, within the first half-second, June says in a late-40s woman's voice, neutral American accent, medium-low pitch, calm steely timbre, measured base pace, natural conversational delivery with breath and pauses, barking: "Truck. Go!" Only June speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: boots pounding floorboards, door bang, wind rushing in. No music.
```

### S06 · Escalation · wide

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Planned keep:** keep ~2.6 s (cut out on the last door slam)
- **Use Consistent Character:** DALE, ROSA, JUNE

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Wide, vertical 9:16 composition. DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt, sprinting in front at screen left; ROSA — early 20s, dark curly hair in a loose braid, freckles, oversized rust-red hoodie, sprinting at center with the lantern; JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse, sprinting at screen right. Dark farm yard at night, moonlight, an old red pickup truck ahead, shambling shadowy cartoon figures with glowing pale eyes closing in from both sides. One old red pickup truck, one kerosene lantern. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S06 — Sprint to the truck. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast tracking wide. The three sprint flat-out across the yard, dodge grabbing hands, and dive into the truck cab. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: running feet on dirt, moaning closing in, truck doors slamming. No music.
```

### S07 · TWIST · close-up

- **Dialogue:** DALE: "Come on. Come on!"
- **Manual Video Length:** 5 s
- **Planned keep:** keep ~3.0 s (cut in on the grind)
- **Use Consistent Character:** DALE

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt, in the driver seat of the old pickup, cranking the ignition key, teeth gritted, dashboard glow on his face, center frame. Inside an old pickup cab at night, rain-flecked windshield, shambling shadowy cartoon figures with glowing pale eyes in the side mirror. One ignition key. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S07 — The engine dies. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked close-up with a snap zoom on the line. Dale cranks the key; the starter grinds, the engine coughs and dies, and he slams the wheel. Immediately, within the first half-second, Dale says in a 50-year-old man's voice, neutral American accent, low pitch, gruff weathered timbre, slow commanding base pace, natural conversational delivery with breath and pauses, desperate, through gritted teeth: "Come on. Come on!" Only Dale speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: starter grinding, engine sputter, fists pounding on the truck bed. No music.
```

### S08 · Escalation · wide

- **Dialogue:** none
- **Manual Video Length:** 4 s
- **Planned keep:** keep ~2.8 s (cut out as the truck clears the crowd)
- **Use Consistent Character:** OFF (no character in frame)

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Wide, vertical 9:16 composition. Seen from directly behind an old red pickup truck, headlights off, a crowd of shambling shadowy cartoon figures with glowing pale eyes filling the dark farm yard ahead, the farmhouse at the edge of frame. Farm yard at night, cold blue moonlight. One old red pickup truck. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S08 — Headlights through the horde. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Locked wide as the truck surges away. The engine roars to life, the headlights blaze across the yard, the figures reel back shielding their eyes, and the truck lunges through the gap. No dialogue; nobody speaks. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: engine roar, tires spitting dirt, moaning scattering. No music.
```

### S09 · PAYOFF · medium close-up

- **Dialogue:** JUNE: "Dale. The barn!"
- **Manual Video Length:** 5 s
- **Planned keep:** keep ~2.8 s (cut out on the brake screech)
- **Use Consistent Character:** JUNE

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Medium close-up, vertical 9:16 composition, framed from mid-chest up, legs and feet out of frame. JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse, in the passenger seat of the pickup, twisting to look back through the rear window, orange firelight on her face, screen right. Inside a pickup cab at night; through the rear window a barn blazes orange behind the farmhouse. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S09 — June sees the barn. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast push-in. June whips around to the rear window, then grabs Dale's arm off-screen left. Immediately, within the first half-second, June says in a late-40s woman's voice, neutral American accent, medium-low pitch, calm steely timbre, measured base pace, natural conversational delivery with breath and pauses, voice cracking, fast: "Dale. The barn!" Only June speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: distant fire roar, engine growl, brakes screeching. No music.
```

### S10 · PAYOFF · wide

- **Dialogue:** JUNE: "We held."
- **Manual Video Length:** 5 s
- **Planned keep:** keep ~3.8 s (hard cut to black on the hug)
- **Use Consistent Character:** DALE, ROSA, JUNE

**Image Prompt**
```
Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Wide, vertical 9:16 composition. DALE — about 50, farmer, close-cropped grey beard, weathered tan face, bushy grey eyebrows, green canvas work jacket over a red plaid flannel shirt, with a bandaged right hand, screen left, one arm out to catch June; ROSA — early 20s, dark curly hair in a loose braid, freckles, oversized rust-red hoodie, center, grinning with relief, lantern hanging from her hand; JUNE — late 40s, dark hair with grey streaks tied back, sharp dark eyes, small scar on her chin, grey wool cardigan over a cream blouse, at screen right, throwing herself into Dale's side, eyeline up to him. Grassy ridge at dawn beside the old red pickup truck, distant smoke on the horizon, pale gold sunrise light. One old red pickup truck, one kerosene lantern. Dynamic composition, subject fills the frame.
```

**Video and Audio Prompt**
```
S10 — Dawn on the ridge. Stylized 3D animated feature-film look, soft rounded character design, big expressive eyes, smooth subsurface skin, rich cinematic lighting with rim light, vertical 9:16. Motion starts on the very first frame: no static opening, no slow start, no fade-in. Fast push-in on the three. June throws her arm around Dale and Rosa piles into the hug. Immediately, within the first half-second, June says in a late-40s woman's voice, neutral American accent, medium-low pitch, calm steely timbre, measured base pace, natural conversational delivery with breath and pauses, exhausted relief: "We held." Only June speaks; everyone else keeps their mouth closed. The action completes by second 3 and the clip ends on it, with no lingering hold, no slow motion and no settling camera. Keep faces, hair, outfits and props identical to the start image. Sound: birdsong, wind, a distant crackle. No music.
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
writing — the battery radio, lantern, and any signs or papers the model invents. Also scrub the middle of every clip for identity drift and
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
the **Project name:** — type `Hold the Line – Mini Drama`.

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
- Selected takes: `HL-S01-__` … (one per shot)
- Repairs: source take → new take, method, time, cost if shown, alteration
- Next step and resume info: what remains, and what a fresh session needs

Keep browser work to the tabs the job needs; an extension or debugging banner
is a privacy concern worth flagging, not ignoring.
