# Mini Drama Producer — Realistic Mini Dramas Playbook (v1.4.0, 2026-12-19)

## Part 3 of 4 — Generate every shot and prompt templates (Sections 5–6)

This is one part of the full playbook. Full text: https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md

---

## 5. GENERATE EVERY SHOT (S01 → S[N], in order)

**Ledger:** update the progress ledger (Section 2d) after each accepted generation, and post checkpoints as Section 2d requires.

### 5a. Fresh start versus chaining (decide per shot, before generating)

**Default: fresh generated start image plus consistent portraits.** This is the identity-safer route: each shot starts from a new image built from the exact identity lines and portrait references, with the scene background in that start image.

**Chaining is conditional.** Chain from the previous selected clip's last frame only if that end frame passes every check: identity, skin tone, age, hair, wardrobe, framing with faces visible, lighting, hands, and prop scale/visibility. Scrub to the end frame and judge it as the next shot's first frame. Design each clip's end state so the faces and props needed next remain visible; a prop-only extreme close-up end frame, a turned-away face, or a drifted hairstyle fails the gate.

Chaining route, exactly: in **My AI Videos**, right-click the previous selected clip → **Save Last Frame** (it saves to **My AI Images**) → **Create Video From Prompt** → **Use from Library** → **My AI Images** → select that frame (identify it by look/thumbnail and save time, not by caption) → **Choose**. **Create Video** can become enabled with an empty **Image Prompt** on this route; that is expected. Keep **Use Consistent Character ON** as identity insurance unless you have A/B evidence from this production that it harms the result; record any such evidence in the ledger before turning it off.

Do **not** use the **First Frame, Last Frame** tool for chaining: the future last frame is unknown when you would have to supply it, and the public gallery option there may be checked by default. The gallery must never be checked on any route.

If chaining fails identity: when the end frame lacks identity anchors, change method after the **first** failure; in all cases allow at most **two** chaining failures for that transition before switching to a fresh start. Record each failed take and the reason. If an early chained clip is regenerated after the timeline listen, downstream chained shots may need re-chaining from the new end frame, each with new take numbers (Section 7d).

A chaining shot cannot be submitted until its source clip has rendered and passed the end-frame gate. Fresh-start shots can be submitted while earlier clips render.

### 5b. Per-shot generation steps

The dialog **remembers the previous shot's values and can reset checkboxes**, so set every field every time. Leave the **Multi-Shot** toggle alone. **Use from Library** is only for the chaining route in Section 5a; it is not how character portraits are attached.

For each shot:

1. If the dialog is closed: **Create with AI** → **Create Video From Prompt**.
2. Click **Vertical 9:16** and re-read that it is selected. If a **Warning** box appears ("Your video will be created in the original aspect ratio of your image..."), a wide image is still selected: click **Close**, then make new images with **Create Image**; never reuse a wide start image.
3. **Image Type** → per Section 3 (set first). **Use Creative mode** → ON or OFF per Section 3.
4. **Automatically enhance my image prompt** → **OFF**, so your character text isn't rewritten. Re-check after deleting prompt text, which can re-tick it.
5. **Use Consistent Character** → **ON** if portraits were made and one of those characters is in this shot, and ON for chaining per Section 5a; otherwise OFF (fallback in Section 4). Set the slots for this shot (they can keep the previous shot's images, so empty or swap them with the trash icon on a thumbnail): **Reference Photo** = the main character in the shot, **Reference Photo 2** = a second character, or empty. **Verify slot order** against the storyboard every time. Fill a slot with **Reference Photo** → **Select Image** → **My AI Images** → the character image, identified **by look** → **Choose**. Picker facts: single-click a folder to open it (a double-click can close the picker); the first click on **Reference Photo** may only scroll it into view, so click again; if the picker shows "Empty." click **Back**; images sort Newest first and are captioned with the first words of their prompt, not a name you chose. One reference per character in the shot; a third character is held by their identity line only.
6. **Lipsync HD Video** → OFF. **Narration Video** → OFF. The video prompt creates the dialogue and sound natively.
7. **Chaining shots only:** select the saved last frame by the Section 5a route, confirm the thumbnail is the intended end frame with faces/props visible, then re-verify steps 2–6 because selection can reset fields. The **Image Prompt** may stay empty.
8. **Fresh-start shots:** **Image Prompt** → select all, delete, then type the shot's image prompt (template in Section 6). Before every new **Create Image**, re-read the Image Prompt box and check it holds this shot's full prompt (beginning and ending).
9. **Video and Audio Prompt** → select all, delete, then type the shot's video prompt (template in Section 6). It must begin with the take tag, e.g. `LK-S07-01 —`. The Media Library titles each clip by this text, and that's how you find clips later. The same tags recur in every drama, so match clips by take tag, generation ID, creation time and thumbnail (Section 2d), never by tag alone.
10. **Advanced Mode** → ON. Then:
    - **Automatically enhance my video prompt** → check it is unticked (it usually shows unticked once Advanced Mode is on; click it only if it is ticked).
    - **Video Only (No Sound)** → OFF.
    - **Manual Video Length, sec** → ON, then set the slider to the planned generation length from Section 2b (dialogue usually 6–8 s, always within 5–9 s; silent/action shots as storyboarded). The slider runs 3 to 10 in steps of 1 and shows **5** when the box is first ticked; it keeps its last value between shots while the dialog stays open. Set it and re-read the value before every **Create Video**. To set it: click the slider, then press Arrow Left/Right until it reads the planned value, or drag it.
11. **Share this in the public gallery** → verify **OFF**. It can be ON by default and can turn back on when the dialog reopens. Verify again immediately before **Create Video**.
12. **Fresh-start shots:** click **Create Image**. It takes about 30 to 55 s and may return **2 images** in a carousel at the TOP of the dialog (scroll the dialog up to see them). Click the better one. **Selection proof is the border/highlight plus Create Video enabled; a checkmark may or may not appear.** Never click **Create Video** before one of this shot's new images is selected that way.
13. Check the selected start image before spending a video render: identity hard gates (skin tone, age, hair, wardrobe), framing and faces, prop scale/holder, screen position and eyeline per the camera plan, and any readable writing on props, paper or signs. Regenerate a corrective start image (next take number; update the video prompt tag) only if it is clearly broken: wide instead of tall, close-up that came out full-body (check the prompt used the upper-body line first), wrong number of people, wrong style, mangled face or hands, wrong character, or a hard-gate failure. Fix the prompt cause materially; do not repeat the identical prompt hoping for a different result. After one corrective round, keep a start image that passes the hard gates, or pause at the human gate rather than looping spend. Otherwise keep it.
14. Final read before submitting: take tag correct, dialogue word-for-word, fixed voice phrase exact, prompt ending correct (Section 6), generation length correct, gallery OFF. Then click **Create Video** ONCE.
15. Read the result:
    - A toast with a video ID, or an unlabelled completion/submission toast → verify in **My AI Videos** by take tag, ID if shown, time and thumbnail. Write `LK-S07-01 → id/time, submitted` into the ledger now.
    - *"You can generate up to 5 AI videos in parallel…"* → nothing was created. Wait for a running job to finish (60 s, then 2 min, then 4 min), then click **Create Video** once more. After four tries with no progress, mark the shot `blocked` in the ledger and follow Section 9.
    - No toast, a timeout, or you are not sure the click registered → do NOT click again yet. Open **My AI Videos**, look for a new card with this take tag created just now, and check the ledger. Resubmit only if nothing was created.
    - Login, verification, Terms, payment or upgrade screen → see Section 9.
16. Do NOT wait for the video to render before submitting the next fresh-start shot. When a video finishes, its toast can cover the top of the editor's ≡ menu, so wait for it to go or close it before clicking menu items. Check finished clips for text, identity and prop scale as they become available, and in all cases before assembly (Section 7a). A chaining shot waits for its source clip (Section 5a). After the last shot, post a checkpoint and go to Section 7. Close the dialog only if you must, using the top-right **X**, because the "Close" button is unreliable.

**Right-click menu on a clip in My AI Videos** includes: **Play**, **Download**, **Add to Timeline**, **Details**, **Redesign**, **Fix Video** → **Fix Quality** / **Fix Physics** / **Fix Subtitles** / **Use v3 Model**, **Voice Changer**, **Save Last Frame**, **Save Audio**, **Organize**, **Delete**, **Create work copy**, **Share**. This playbook uses only **Play**, **Details** (ID/time if shown), **Fix Video → Fix Subtitles** and **Redesign** inside the Section 7a repair ladder, and **Save Last Frame** for chaining. Never use **Share**. Do not delete rejected takes during production; mark them rejected in the ledger so provenance stays checkable. There is no routine file-download audio analysis: do not use **Save Audio**/**Download** for routine checking.

## 6. PROMPT TEMPLATES

Rules that apply to every template:
- Paste identity lines and fixed voice phrases **exactly** from the production record. Only the action, camera, staging and line emotion vary.
- The video prompt **ends with only `No music.`** Do not mention captions, subtitles or on-screen text anywhere in a video prompt, in any wording: in Run 1, mentioning them coincided with burned-in captions in 4 of 4 clips, while the no-mention wording has produced long caption-clean runs (Section 7a). This is evidence, not a guarantee, so every spoken clip is still text-checked.
- Keep the camera plan (scale, angle, eyeline, screen direction), prop scale/holder, and end state from the storyboard. Faces should be visible at the start, middle and end when possible.

### Image prompt = the first frame of the shot (fresh starts and portraits)

```
[Style tag] [Framing: close-up / medium close-up / medium / wide / over-the-shoulder], vertical 9:16 composition. [Identity line for each visible character, verbatim: upper-body line for close-up, medium close-up and over-the-shoulder; full line for medium and wide], [exact pose at the instant the action begins], [screen position: left/right/center], [eyeline]. [Location], [time of day], [lighting: direction + color]. [One key prop with scale and holder, e.g. one normal finger-sized brass key between her thumb and forefinger]. Faces clearly visible. Dynamic composition, subject fills the frame.
```

Show the character already in the moment — mid-emotion, hand on the prop, eyes on the other person. No neutral standing poses, and no scene background in portraits (Section 4); the location and lighting above belong to shot start images. If paper, a sign or a screen must appear, describe a plain blank surface; never ask for readable writing on it.

**Framing and wardrobe:** in a close-up, medium close-up or over-the-shoulder shot, use the upper-body identity line (no trousers, skirt, shoes or boots). The full line, outfit included, goes only in medium and wide shots. In live testing a close-up prompt that named trousers and boots came out full-body.

### Video prompt = what happens in the clip (dialogue)

```
[Take tag] — [3–6 word shot cue]. [Style tag] [Camera per plan: locked / slow push-in keeping faces in frame / matched slight angle shift]. [Character name] [one decisive action, prop scale and holder]. After a brief natural beat, [Name] says in [fixed voice phrase, exact], [line emotion/intensity]: "[exact line]". Only [Name] speaks; everyone else keeps their mouth closed. [Reaction or visible changed state]; faces and [key prop] remain visible at the end. Keep faces, hair, wardrobe and prop scale identical to the start image. Sound: [1–2 sound effects], [ambience]. No music.
```

### Video prompt = silent/action shot

```
[Take tag] — [3–6 word shot cue]. [Style tag] [Camera per plan]. [Character name] [one decisive action that visibly changes the state, prop scale and holder at start and end]. Faces remain visible at the start, middle and end. Keep faces, hair, wardrobe and prop scale identical to the start image. Sound: [1–2 sound effects], [ambience]. No music.
```

Chaining shots use the same video templates, written as a continuation of the visible end state in the saved frame. Do not re-describe a new background or wardrobe that would fight the frame.

### Pacing rules baked into every prompt

- Action starts promptly; speech begins after a brief natural beat, never after a long pause. The fixed voice phrase already carries natural breath and small pauses, so do not add stage directions that stretch the line.
- Use present-tense, decisive verbs: *slams, grabs, whirls, snaps, shoves, freezes*. Avoid *slowly, gradually, lingers, contemplates, a long beat*.
- The clip ends on a short reaction or the landed changed state, with faces and the key prop still visible. That ending is trim room and the next shot's continuity anchor, not a frozen hold.
- A push-in keeps faces in frame. A prop insert is a deliberate storyboard choice, is not a chaining source, and does not end the clip on a prop-only extreme close-up.
- Write the closing `No music.` once, as the final words of the prompt. Nothing after it.

### Example (Realistic, shot 2 of a 45 s drama; line 7 words → 5 s floor, kept ~5 s, generated 6 s)

Storyboard facts: MAYA identity and voice as in Section 2c; prop: one normal finger-sized brass key; camera: medium close-up, matched angle from S01, Maya screen-left looking screen-right at Jon.

- **Image:** `Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Medium close-up, vertical 9:16 composition. MAYA — 28, sharp cheekbones, brown eyes, black shoulder-length bob, warm olive skin, red leather jacket over white tee, silver hoop earrings. Screen-left, eyes locked screen-right, holding one normal finger-sized brass key between thumb and forefinger at chest height. Small apartment kitchen at night, warm light from the left. Faces clearly visible. Dynamic composition, subject fills the frame.`
- **Video:** `LK-S02-01 — Maya finds the key. Photorealistic cinematic live-action, real people, natural skin texture, shot on a cinema camera, 35mm lens, shallow depth of field, dramatic motivated lighting, vertical 9:16. Locked camera. Maya lifts one normal finger-sized brass key between thumb and forefinger. After a brief natural beat, Maya says in a 28-year-old woman's voice, light Western Pennsylvania accent, medium-low pitch, warm slightly husky timbre, unhurried conversational pace, natural breath and small pauses, stunned and sharp: "You locked it from the inside, Jon." Only Maya speaks. She holds the key up, face and key clearly visible at the end. Keep face, hair, wardrobe and key size identical to the start image. Sound: small metal click, quiet room tone. No music.`

---

END OF PART 3 OF 4 — Realistic Mini Dramas — v1.4.0
