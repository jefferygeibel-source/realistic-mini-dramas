# VideoExpress UI Map

**Realistic Mini Dramas v1.3.0 — 2026-12-19**

Canonical repository: https://github.com/jefferygeibel-source/realistic-mini-dramas

Raw playbook: https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md

This map records the VideoExpress controls the workflow relies on, as verified in live use including test Runs 1–4 on 2026-12-19. It is a map, not a guess list: if a control is not described here and is not visible on screen, do not invent it. If the live UI disagrees with this map, follow the live UI, note the difference in the checkpoint, and keep the safety rules — especially the gallery rule.

Companion files: [SKILL.md](../SKILL.md) for the workflow and [fast-pacing-and-trim.md](fast-pacing-and-trim.md) for duration math, trim handles, and the caption repair ladder.

## The gallery rule

**The public gallery must never be checked.** Verify it is **OFF** before every **Create Video** — not once per session, not once per project, every time. Some tools may present it checked by default (the **First Frame, Last Frame** tool is the known case), so a setting you verified in one tool proves nothing about the next tool you open. If you find it checked anywhere, uncheck it before proceeding and note it in the checkpoint.

## Style routing

| Style | Route |
| --- | --- |
| **Realistic** | **Create Video From Prompt**, Image Type **Photorealistic (Cinematic)**, **Creative mode OFF**, plus the verified settings below. |
| **3D / 2D / other** (anime, claymation, …) | The matching Image Type with **Creative mode ON**. |

The routing above is the established behavior for non-realistic styles; the detailed verified settings below are the Realistic settings. The gallery rule, caption check, identity checks, naming, and reporting rules apply to every style.

## Verified Realistic settings

Set them in this order, with **Image Type first**. If you change Image Type later, re-verify the rest before creating the video.

| Setting | Value |
| --- | --- |
| Image Type | **Photorealistic (Cinematic)** — set first |
| Aspect ratio | **Vertical 9:16** |
| Creative mode | **OFF** |
| Enhance image | **OFF** |
| Enhance video | **OFF** |
| Consistent Character | **ON** |
| Lipsync/Narration | **OFF** |
| Advanced | **ON** |
| Video Only | **OFF** |
| Manual Video Length | Set to the planned generation length (dialogue: 5–9s, about 1s longer than the intended kept duration) |
| Public gallery | **OFF** — verify before every **Create Video** |

**Consistent Character** stays **ON** on the chaining route too, as identity insurance, unless A/B evidence within the run shows it causing harm.

## Create Image: portraits and shot start images

- **Character portraits:** clean, plain, neutral background; even, good lighting; face, hair, and wardrobe clear; no distracting props, no other people. The scene background belongs in the shot start image, not the portrait. Waist-up is acceptable when face, hair, and wardrobe are clear and legs/feet are out of frame; do not regenerate only to force mid-chest framing unless framing is causing problems.
- **Shot start images:** generated fresh per shot by default, using the saved portraits as the character reference. This fresh-start route is the identity-safer default. For close shots, an upper-body character line in the image prompt helps keep the shot from coming out full-body.
- **Result counts differ:** portrait **Create Image** may return **1 image**; shot **Create Image** may return **2**. Do not stall waiting for a second portrait, and do not assume a shot generation failed because it returned a different count than the portraits did.
- Save the chosen portrait so it can be picked as the character reference for every shot.

## Character picker

- Identify picker portraits **by look**, against the Character Bible. Do not trust position or filename alone.
- Verify the **slot order** — which character is in which slot — before generating, especially in two-character shots where a swap puts each face on the wrong body and wardrobe.
- **Selection proof** is the border/highlight on the chosen portrait **plus Create Video becoming enabled**. A checkmark may or may not appear; its absence does not mean the selection failed, and its presence alone is not the check to rely on.

## Create Video From Prompt

- The default route for Realistic shots, from a fresh shot start image with the character reference selected.
- The video prompt ends with only `No music.` Do not mention captions, subtitles, or on-screen text in the prompt; in live tests that wording appeared to prime burned-in captions (Run 1: captions in 4 of 4 clips when mentioned; Runs 2–4: 12 consecutive caption-clean dialogue clips with no mention). Strong evidence, not a guarantee — every spoken clip still gets the text check.
- Set **Manual Video Length** per shot from the duration plan, then verify **public gallery OFF**, then **Create Video**.
- VideoExpress can render up to 5 videos in parallel, but parallel slots are not a reason to start speculative extra renders. When renders do run in parallel, identify each result by tag, generation ID, time, or thumbnail before assigning its take number. Credits vary by account and every render may cost something; generate the takes the plan calls for, plus repairs the checks actually require.
- A completion toast may be unlabeled. Do not treat a toast as proof of which clip finished, or that the take you are looking at is the new one. Verify in **My AI Videos** by tag, generation ID, time, or thumbnail.

## My AI Videos and the right-click clip menu

**My AI Videos** is where finished renders are verified and where clip-level actions live. Right-clicking a clip there opens a menu that includes:

- **Play**
- **Download**
- **Add to Timeline**
- **Details**
- **Redesign**
- **Fix Video**, with a submenu:
  - **Fix Quality**
  - **Fix Physics**
  - **Fix Subtitles**
  - **Use v3 Model**
- **Voice Changer**
- **Save Last Frame**
- **Save Audio**
- **Organize**
- **Delete**
- **Create work copy**
- **Share**

How the workflow uses them:

- **Play** — inspect the take. Confirm it is the render you think it is by tag, generation ID, time, or thumbnail in **My AI Videos**. The library tooltip duration may be inconsistent; use the **player duration** when duration matters.
- **Fix Video → Fix Subtitles** — step 1 of the caption repair ladder, used once per affected shot. Review the result for captions/text, identity, exact dialogue, voice and lip sync, timing and motion, quality, and continuity; accept only if captions are gone and the alteration is minor softness or smoothing.
- **Redesign** — step 2 of the ladder, once, only if captions remain or the artifact is localized, and only with a materially changed prompt. If the face, voice, dialogue, or story action is damaged, skip Redesign and regenerate.
- **Save Last Frame** — the chaining route, described below.
- **Add to Timeline** — one way to place a selected take; the editor route in the next section is the assembly path the workflow is built around.
- **Delete / Share** — not part of the routine workflow. Keep source takes for the repair record, never delete unrelated projects, and never share or publish unless the user explicitly asks. The public gallery stays off regardless.

Every result from **Fix Subtitles**, **Redesign**, or regeneration is a new take with the next take number, recorded as source take → new take with time and cost if shown.

## Chaining route: Save Last Frame → Use from Library

Chaining starts a clip from the previous clip's last frame. It is conditional, not the default: the previous end frame must pass identity, skin tone, age, hair, wardrobe, framing with faces visible, lighting, hands, and prop scale/visibility. A fresh start image remains the identity-safer default.

When the end frame passes:

1. In **My AI Videos**, right-click the previous clip → **Save Last Frame**. The frame saves to **My AI Images**.
2. Open **Create Video From Prompt** → **Use from Library** → **My AI Images**.
3. Select the saved frame → **Choose**.
4. **Create Video** can become enabled with an **empty Image Prompt** on this route. That is expected behavior, not an error to fix by typing something.
5. Keep **Consistent Character ON** as identity insurance unless A/B evidence in the run shows harm.
6. Verify **public gallery OFF**, then **Create Video**.

Design each clip's end state with this route in mind: faces and props needed by the next shot should still be visible, and a prop-only extreme close-up end frame is a poor chaining source because it has lost the identity anchors.

Failure handling: if a chained result fails identity, change method after the first failure when the end frame lacks identity anchors; after a maximum of two chaining failures, return to fresh start images. If an early chained clip is regenerated after the timeline listen, downstream clips chained from it may need re-chaining from the new take, each with a new take number.

### Not for chaining: First Frame, Last Frame

Do **not** use the **First Frame, Last Frame** tool to chain shots. The future last frame is unknown, so the tool cannot supply the continuity chaining needs. The public gallery there may also be checked by default — another reason to keep out of it for this workflow, and to re-verify the gallery setting anywhere it appears.

## Editor and timeline

- Create the project with **New** (≡ menu) and set the canvas to **Vertical 9:16**.
- Place the selected takes in order on **track 1** and use **Auto Align Clips** to close the layout up before trimming.
- Timeline clips may measure about **4.7–5s for a 5-second generation**. Small differences between generation length, library tooltip, and timeline length are normal; the player duration is the one to trust.
- Trim dead air with **Cut + Delete** or by dragging clip edges, using the handles and conservative limits in [fast-pacing-and-trim.md](fast-pacing-and-trim.md). Use the waveform if one is visible. Close gaps after cutting.
- **Save current frame** exists on the timeline toolbar. It is an editor tool; it is not the chaining route. Chaining goes through **Save Last Frame** in **My AI Videos** as described above.
- **Save** names the project. Save before exporting so the project and its version are identifiable in the checkpoint. Trimming creates a project/export version, not a new take.

## Export and My Videos

- Export route: **Export Video → High / FullHD / MP4 → Create**. For a vertical project the FullHD target is 1080×1920; that is the export setting, not something the listing necessarily proves (see below).
- The **My Videos** listing may show format, size, timestamp, and hosting removal information. It may **not** show dimensions, duration, or a download URL. Do not report dimensions, duration, or a link from the listing unless they are actually displayed; export metadata is partly verified unless separately checked.
- Exports are hosted for up to **50 days**. Tell the user that window, and to download promptly when a download is available to them.
- An export is not the same as a finished drama. Before export, the human timeline gate covers story, identity, voice, and audio. If the user explicitly says to export without listening, report **audio pending**. If the story fails at the gate, do not export as finished.

## Status reporting tied to the UI

Keep these separate in every checkpoint and final report:

| Status | UI evidence |
| --- | --- |
| Pipeline complete | Planned stages ran; renders verified in **My AI Videos** by tag/ID/time/thumbnail, not by toast. |
| Visually checked | Each selected take scrubbed for identity, framing, hands, prop scale, continuity. |
| Caption-clean | Every spoken clip text-checked at start/middle/end plus junctions; props/paper/signs checked for readable writing. |
| Audio-checked | The human listened at the timeline gate. Repairs may be visually accepted with audio pending until then. |
| Export metadata verified | Only what the **My Videos** listing actually shows, unless separately checked. |

Pause and hand control to the user only for sign-in, verification, Terms, payment, or the human timeline gate. Never ask for passwords or codes, never accept terms, and never buy credits. Keep browser work to the tabs the job needs; an extension or debugging banner is a privacy concern, so do not expose unrelated tabs in screenshots or shares.
