# Live Test Runs 1–4: Evidence Summary

**Workflow version:** 1.3.0
**Test date:** 2026-12-19
**Repo:** https://github.com/jefferygeibel-source/realistic-mini-dramas

This page records what the live VideoExpress tests did and did not establish, in public form. It contains no generation IDs, no download links, and no private account details. It is the evidence base for the v1.3.0 rule changes; it is not a promise that every future generation will behave the same way.

## How to read the verdicts

Statuses are kept separate throughout the workflow, and they are kept separate here:

- **Pipeline complete** — the steps were carried through.
- **Visually checked** — frames were scrubbed for identity, framing, props, camera, and continuity.
- **Caption-clean** — spoken clips passed the text check, including props, paper, and signs where present.
- **Audio-checked** — a human listened and judged dialogue, voice, and lip sync. Visual checks alone do not establish this.
- **Export metadata verified** — only the export items actually seen. A listing that shows format, size, timestamp, and hosting removal does not by itself verify dimensions, duration, or a download URL.

A run is not called fully finished if any relevant status is unverified. In particular, a repair can be visually accepted with audio pending until the human listens, and an export made after an explicit instruction to skip the listen is reported with audio pending.

## Caption evidence at a glance

| Phase | Video-prompt approach | Result |
|---|---|---|
| Run 1 | Caption-related wording was mentioned in the video prompt | Burned-in captions in **4 of 4** clips |
| No-mention screening | Caption-related wording left out of the video prompt | **3 of 3** dialogue lines passed the text check: 2 lines at 5 seconds and 1 line at 7 seconds |
| Runs 2–4 | No-mention approach continued | **12 consecutive** caption-clean dialogue clips |

That is 12 no-mention dialogue clips observed caption-clean in total across Runs 2–4, including the 3 screening clips. The current rule follows from that contrast: the default video prompt ends with only "No music." and does not mention captions, subtitles, or on-screen text at all. Mentioning them appeared to prime burned-in captions.

This is still not a guarantee. Every spoken clip is text-checked with a full scrub, or start/middle/end plus the junction, and props, paper, and signs are checked for readable writing.

## Run-by-run summary

### Run 1 — caption approach fails

- **Verdict:** caption gate **fail**.
- **Evidence:** captions appeared in 4 of 4 clips when caption-related wording was mentioned in the video prompt.
- **Status separation:** whatever else the pipeline completed, the run was not caption-clean and could not be reported as a clean finished result on that approach.
- **Rule change:** remove caption-related wording from the video prompt entirely, keep the ending to only "No music.", and keep the text check on every spoken clip because the new approach is evidence-based, not guaranteed.

### No-mention screening — approach worth continuing

- **Verdict:** text check **pass** for the screened lines.
- **Evidence:** 2 dialogue lines at 5 seconds and 1 dialogue line at 7 seconds passed without burned-in captions.
- **Status separation:** a small visual text-check pass only. Three lines do not establish voice consistency, identity stability, story quality, or export metadata.
- **Rule change:** continue the no-mention approach into fuller runs and count consecutive results instead of treating the screening as proof.

### Runs 2–4 — caption-clean streak, with the other gates made explicit

- **Verdict:** caption gate **pass** across the three runs on visual text checks.
- **Evidence:** 12 consecutive caption-clean dialogue clips with the no-mention prompt approach.
- **Status separation:** caption-clean and visually checked are the claims supported by that streak. Audio-checked still requires the human timeline listen, because exact dialogue, voice sameness, and lip sync are heard, not seen. Export metadata remains partly verified unless dimensions, duration, or a download URL are separately checked beyond what the My Videos listing shows.
- **Rule change:** keep the no-mention rule, keep text-checking every spoken clip, and use the repair ladder when text does appear: Fix Subtitles once; Redesign once only if captions remain or the artifact is localized, with a materially changed prompt; regeneration when face, voice, dialogue, or story action is damaged. Record source take → new take, time, cost if shown, duration change, and alteration type for each repair. Public instructions must not assume unlimited VideoExpress credits, so repair time and cost are part of the record.

## Other lessons carried into v1.3.0

These findings came out of the same live testing and are now rules, not preferences:

- **Story gate.** A revelation or tease alone was not a complete mini drama. The gate is setup, conflict or problem with stakes, twist or decision, and resolution or payoff, checked before generation and again at the timeline. A short test may end on a realization line; a fuller drama should show a visible changed state or action plus dialogue payoff. If the story fails at the timeline gate, it is not exported as finished.
- **Dialogue pacing.** Dialogue clips generate 5–9 seconds and usually keep about 5–7 seconds after trimming. Generating about 1 second longer than the intended kept duration works better than over-lengthening into a reaction hold. A 45-second dialogue drama is usually 7–9 shots; a 15-shot version is a separate fast-cut mode needing much shorter lines. Lines stay concise, one idea, usually no more than about 12 words unless duration math supports more. The minimum kept-duration floor is words/2.5 + 1.3 seconds, rounded up; it is a floor, not a target, and frozen frames are not padding.
- **Trimming and audio.** Dialogue is not cut to hit an exact total. Handles are about 0.4–0.6 seconds before first mouth movement or speech, and about 0.8–1.2 seconds after the mouth closes or speech ends, up to 1.5 seconds for a reaction. With audio unverified, trimming is conservative and often tail-only: no more than 0.5 seconds from the head or 1.0 seconds from the tail unless that part is clearly frozen or inactive, and if mouth movement is unclear the full clip or at least 90% of it is kept. The waveform is used if visible. The human ear at the timeline gate is the final audio check; clip-by-clip audio is reserved for first voice establishment, risky lines, repairs, and mouth concerns. There is no routine file-download audio analysis.
- **Take naming.** A project prefix plus take name, such as LK-S02-01 or LK-C01-02, keeps clips from different projects apart; S02-01 or C01-01 is acceptable without a prefix. Every new render or repair gets the next take number, including Fix Subtitles, Redesign, and regeneration. Source take → new take, selected takes, and generation ID/time if available belong in the checkpoint. Trimming creates a project/export version, not a new take.
- **Portraits and selection.** Portraits belong on a clean plain neutral background with even, good lighting and clear face, hair, and wardrobe; scene background belongs in the shot start image. Waist-up is acceptable when face, hair, and wardrobe are clear and legs and feet are out, so credits are not spent forcing mid-chest without a framing problem. Portrait Create Image may return 1 image while shot Create Image may return 2. Selection proof is the border or highlight plus Create Video enabled; a checkmark may or may not appear. Picker portraits are identified by look and slot order is verified. Skin tone, age, hair, and wardrobe are hard identity gates, and the human is the final identity judge.
- **Voice bible.** Fixed voice traits — age, accent, pitch/register, timbre/texture, base pace, and natural conversational delivery with breath and pauses — are repeated exactly in every dialogue prompt, while line emotion and intensity vary. That separation is meant to avoid a robotic or flat synthetic tone, but descriptors cannot guarantee the same voice. The timeline listen is the voice gate.
- **Prop bible.** Important props need one specified prop, real-world scale and hand relationship, holder at start and end, progression, and end-state visibility. The working examples are a normal finger-sized brass key and a palm-sized pocket watch held in one hand. Prop scale is checked at start, middle, and end.
- **Camera continuity.** Shot scale, angle, eyeline, screen direction, and transition intent are planned before generation. Matched continuity is the default, with subtle angle or scale shifts from the same side of the action and a motivated reverse only when the geography matches. Changing angle, scale, and background on every clip reads as discontinuity; one clear angle change is reserved for masking a discontinuity. Faces stay visible at start, middle, and end when possible, the middle is scrubbed, push-ins keep faces unless an intentional prop insert will not be a chain source, and prop-only extreme close-up end frames are avoided because they lose identity anchors.
- **Fresh start versus chaining.** A fresh generated start image plus consistent portraits is the identity-safer default. Chaining is conditional on the previous end frame passing identity, skin tone, age, hair, wardrobe, framing and faces, lighting, hands, and prop scale and visibility. The verified route is right-click the clip in My AI Videos → Save Last Frame, which saves to My AI Images, then Create Video From Prompt → Use from Library → My AI Images → select the frame → Choose. Create Video can enable with an empty Image Prompt, and Consistent Character stays ON as identity insurance unless A/B evidence shows harm. The First Frame, Last Frame tool is not used for chaining, because the future last frame is unknown and its public gallery option may be checked by default. If identity fails, the method changes after the first failure when the end frame lacks anchors, with two failures at most before a fresh start. Regenerating an early chained clip after the timeline listen can require re-chaining downstream clips as new takes.
- **Verified Realistic settings.** Vertical 9:16, Image Type Photorealistic (Cinematic) set first, Creative mode OFF, enhance image/video OFF, Consistent Character ON, Lipsync/Narration OFF, Advanced ON, Video Only OFF, Manual Video Length set, and public gallery OFF. The gallery must never be checked and is verified OFF before every Create Video. Existing 3D and 2D style routing is preserved: matching Image Type with Use Creative mode ON.
- **Interface facts worth not relearning.** The right-click clip menu includes Play, Download, Add to Timeline, Details, Redesign, Fix Video → Fix Quality / Fix Physics / Fix Subtitles / Use v3 Model, Voice Changer, Save Last Frame, Save Audio, Organize, Delete, Create work copy, and Share. A completion toast may be unlabeled, so completion is verified in My AI Videos by tag, ID, time, and thumbnail. A library tooltip duration may be inconsistent, so the player duration is used. Timeline clips may measure about 4.7–5 seconds for a 5-second generation. Save current frame exists on the editor timeline toolbar. Export uses High / FullHD / MP4, exports are hosted up to 50 days, and the My Videos listing may show format, size, timestamp, and hosting removal without dimensions, duration, or a download URL.
- **Reporting and pauses.** Pipeline complete, visually checked, caption-clean, audio-checked, and export metadata verified are reported separately. Checkpoints include selected takes, source → new repairs, separated statuses, next step, and resume information. Pauses are for sign-in, verification, terms, payment, or the human timeline gate. Passwords and codes are never asked for in chat, terms are never accepted for the user, and credits are never bought for the user. Browser work stays to the needed tabs, with extension or debugging banners treated as a privacy concern.
- **Muse route.** Muse is now supported alongside ChatGPT and Claude/Codex through `MUSE_PROMPT.md`, with TEST and FULL modes, browser-tab privacy, usage saving, approvals, and checkpoint/resume. ChatGPT setup retains its Full access guidance. No specific Muse usage or credit claim is made beyond limited or free usage possibly applying, with VideoExpress credits separate.

## Open validations

The following are not settled by Runs 1–4 and should be treated as open until further live runs establish them:

1. **Caption rate beyond the observed streak.** Whether the no-mention approach stays clean across more topics, longer lines, other durations, 3D/2D and other styles, and scenes with unavoidable paper, signs, or screens. The repair ladder's success rate, alteration types, and typical time and credit cost also need more samples.
2. **Voice sameness over a fuller cast and longer drama.** Whether exact fixed voice traits hold across 7–9 dialogue shots, emotional variation, repairs, and regenerations, as judged at the human timeline listen.
3. **Identity over a full drama.** Fresh start versus chaining across a complete sequence, including whether keeping Consistent Character ON during chaining helps or harms in a direct A/B comparison, and how often skin tone, age, hair, or wardrobe still drift.
4. **Story payoff at full length.** Repeated 45-second dramas at 7–9 shots that pass the story gate on the timeline with a visible changed state or action plus dialogue payoff, rather than ending on a tease.
5. **Audio trim accuracy.** How often conservative visual trimming plus the timeline listen catches clipped heads, tails, and junction problems, and how reliably a waveform is visible when needed.
6. **Camera and prop continuity across cuts.** Whether the continuity plan and prop bible hold eyeline, screen direction, geography, and prop scale across a full sequence, including motivated reverses and prop handoffs.
7. **Export metadata.** A reliable way to verify dimensions, duration, and download availability when the My Videos listing shows only format, size, timestamp, and hosting removal, and to confirm hosting-removal timing in practice.
8. **Gallery defaults in every dialog.** Whether any other generation or frame dialog besides the known ones can reopen with the public gallery checked, so the verify-OFF step covers every entry point.
9. **Route parity.** Full TEST and FULL runs through the Muse route, and equivalent runs through ChatGPT, Claude, and Codex, checking browser-tab privacy, checkpoint/resume after an interruption, and total time and credit use per finished drama.
10. **Style parity.** The preserved 3D, 2D, and other-style routing under the v1.3.0 story, pacing, caption, identity, and reporting rules, since the verified settings set is the Realistic one.
