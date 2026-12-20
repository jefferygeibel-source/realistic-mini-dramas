# Example packs

**Workflow version:** v1.4.0 (2026-12-19) ·
**Repo:** https://github.com/jefferygeibel-source/realistic-mini-dramas ·
**Playbook:** https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md

Copy-ready reference productions built to `PLAYBOOK.md`. Each prompt is written
out in full — style tag, Character Bible anchors, and fixed voice traits spelled
out every time — so nothing has to be filled in. The packs are agent-agnostic:
the same pack can be run through any of the supported browser-agent routes
(ChatGPT, Claude/Codex, or Muse) or pasted into VideoExpress by a person.

## Default vs fast-cut — read this first

There are two pacing modes, and the packs are labeled by mode:

- **Dialogue default** (the Realistic pack): a 45-60 s drama in about **7-10
  shots**, using the shortest length in that range that fits the story. Dialogue clips generate at 5–9 s, about 1 s longer than the intended
  keep, and usually stay around 5–7 s after trimming. Lines are concise, one
  idea, usually no more than about 12 words, with a minimum kept-duration floor
  of `words / 2.5 + 1.3 s` (rounded up). This is the mode to imitate for a
  normal talking mini drama.
- **Fast-cut mode** (the 2D and 3D packs): many short beats — here, 10 shots in
  30 s — which only works because the lines are a handful of words and several
  beats carry no dialogue at all. Fast-cut is a separate mode with much shorter
  lines, not a shortcut for dialogue. Never cut dialogue down to hit an exact
  total in either mode; if a line needs more room, keep the room.

| Pack | Style | Mode | Length | Shots |
|---|---|---|---|---|
| [realistic-the-last-delivery.md](realistic-the-last-delivery.md) | Realistic — Photorealistic (Cinematic), Creative OFF | **Dialogue default** | 45 s | 9 |
| [2d-office-heist.md](2d-office-heist.md) | 2D — Image Type 2D, Creative ON | Fast-cut | 30 s | 10 |
| [3d-hold-the-line.md](3d-hold-the-line.md) | 3D — Image Type 3D, Creative ON | Fast-cut | 30 s | 10 |

## Rules every pack follows

- **Story gate before generation.** Setup, conflict/problem with stakes, twist
  or decision, resolution/payoff. A revelation or tease alone is not a complete
  mini drama; a fuller drama shows a visible changed state or action plus a
  dialogue payoff. Each pack carries its own story-gate map. If the story fails
  at the timeline gate, it is not exported as finished. Clarity test: a first-time viewer can tell who wants what, what blocks them, and what changed by the end. Show the Section 2a script gate card and wait for approval or edits before generating, unless it was waived. If a Series/episode is given, read `SERIES.md` in the repo and follow it.
- **Naming.** Project prefix plus take names (`LD-S02-01`, `DJ-C01-02`,
  `HL-S07-03`). Every new render or repair — regeneration, Redesign, Fix
  Subtitles — gets the next take number, never reused. Record source take → new
  take and the selected takes. Trimming makes a project/export version, not a
  new take.
- **Portraits.** Clean plain neutral background, even good lighting, clear
  face/hair/wardrobe, no distracting props or people; scene backgrounds belong
  in the shot start image. Waist-up is acceptable when the anchors are clear.
  Portrait Create Image may return 1 image; shot Create Image may return 2.
  Selection proof is the border/highlight plus Create Video enabled; a checkmark
  may or may not appear. Identify picker portraits by look and verify slot
  order. Skin tone, age, hair, and wardrobe are hard identity gates; the human
  is the final identity judge.
- **Voice Bible.** Fixed traits (age, accent, pitch/register, timbre/texture,
  base pace, natural conversational delivery with breath and pauses) repeat
  exactly in every dialogue prompt; only the line's emotion/intensity varies.
  Descriptors cannot guarantee the same voice — the timeline listen is the
  voice gate.
- **Prop Bible and camera.** Important props get one-prop scale, holder,
  progression, and end-state visibility, checked at start/mid/end. A camera
  continuity plan (scale, angle, eyeline, screen direction, transition intent)
  is set before generation; matched continuity is the default.
- **Fresh start vs chaining.** A fresh generated start image plus consistent
  portraits is the identity-safer default. Chaining from a saved last frame is
  conditional on the end frame passing identity, framing, lighting, hands, and
  prop gates — each pack says where it is even a candidate.
- **Video prompts end with only “No music.”** Do not mention captions or
  on-screen writing in a video prompt; mentioning them appeared to prime
  burned-in captions in live testing (4 of 4 clips when mentioned; 12
  consecutive caption-clean dialogue clips across later runs without the
  mention). Still not a guarantee: text-check every spoken clip (full scrub, or
  start/mid/end plus junctions) and check props, paper, and signs for readable
  writing.
- **Repair ladder.** Right-click clip → **Fix Video → Fix Subtitles** once;
  review captions/text, identity, exact dialogue, voice/lip sync, timing,
  quality, and continuity; accept only if captions are gone and the alteration
  is minor softness/smoothing. Redesign once, with a materially changed prompt,
  only if captions remain or the artifact is localized. If face, voice,
  dialogue, or story action is damaged, skip Redesign and regenerate. Record
  source/new take, time, cost if shown, duration change, and alteration type —
  do not assume unlimited VideoExpress credits.
- **Trimming and audio.** Handles: start 0.4–0.6 s before first mouth
  movement/speech; end 0.8–1.2 s after the mouth closes, up to 1.5 s for a
  reaction. If audio is unverified, trim conservatively (often tail-only; no
  more than 0.5 s head or 0.5 s tail unless clearly frozen/inactive; unclear
  mouth movement means keep the full clip or at least 90%). Use the waveform if
  visible. Clip-by-clip listening is for first voice establishment, risky
  lines, repairs, and mouth concerns; the human ear at the timeline gate is the
  final audio check. No routine file-download audio analysis. If any dialogue gets clipped, restore that clip's handles and trim again more conservatively.
- **Gallery and settings.** The public gallery must never be checked; verify it
  is OFF before every Create Video. The Realistic pack lists the full verified
  Realistic settings; the 2D/3D packs keep their style routing.
- **Honest status.** Pipeline complete, visually checked, caption-clean,
  audio-checked, and export metadata verified are separate statuses. A piece is
  not called fully finished while any of them is unverified, and if the user
  explicitly says to export without listening, audio is reported as pending.

## How to use them

- **The AI producer** can imitate these for quality and density: story-gate and clarity-test map
  first, script gate approval unless waived, hook in S01, one idea per line, fixed voice traits repeated verbatim,
  prop and camera plans, fresh-start default, and a payoff that changes the
  visible state. The workflow does not require reading these files.
- **A person** can paste a pack into VideoExpress shot by shot, field for field:
  1. Confirm the story gate and clarity test still hold for the version being made, and get script gate approval before generating unless it was waived.
  2. Make the character portraits and save each with **Save Image** (floppy icon
     on hover; it lands in My AI Images; **+ Consistent Character** only if Save
     Image is missing). In each shot, tick **Use Consistent Character** and put
     the character into **Reference Photo** (a second into **Reference Photo
     2**) via Select Image → My AI Images → Choose, verifying slot order by
     look.
  3. For each shot, set the pack's settings, paste the **Image Prompt**, click
     **Create Image**, paste the **Video and Audio Prompt** exactly as written
     (it ends with “No music.” and nothing after it), set **Manual Video
     Length**, verify the public gallery is OFF, then click **Create Video**.
     Name and log every take as it lands.
  4. Text-check every spoken clip and run the repair ladder where needed. Then
     **≡** → **New**, click **Vertical 9:16** on the canvas, drag the selected
     takes onto track 1, click **Auto Align Clips**, trim with the handle rules,
     align again, and hold the timeline gate: the human watches and listens
     before **Save** and **Export Video** (High / FullHD / MP4). Exports are
     hosted in **My Videos** for up to 50 days; that listing may not show
     dimensions, duration, or a download URL, so export metadata is partly
     verified unless separately checked.
- **New stories:** keep the structure — story gate, clarity test, script gate, bibles, camera plan, mode
  math — then swap the characters, locations, and beats. Pick the mode first:
  dialogue default for talking dramas, fast-cut only when the lines really are
  a few words each.

Planned keeps add up to roughly each target length (≈ 45.0 s, 29.8 s, and
29.6 s). Generated clips vary, so trim by what is actually on screen and in the
audio, and use the planned keeps as a guide — never as a reason to clip speech.
