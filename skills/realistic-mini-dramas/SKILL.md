---
name: realistic-mini-dramas
description: Produce a vertical 9:16 mini drama in VideoExpress with a browser agent, from topic and style through story and script gate approval, character portraits, shot generation, caption and identity checks, timeline trim, a human timeline gate, and a FullHD MP4 export. Use for Realistic, 3D, 2D, or other styled VideoExpress mini dramas.
---

# Realistic Mini Dramas

**Version:** v1.4.0 — 2026-12-19

**Canonical repository:** https://github.com/jefferygeibel-source/realistic-mini-dramas

**Raw playbook:** https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md

This skill is the compact operating version of the playbook. Read the two references before starting a run:

- [VideoExpress UI map](references/videoexpress-ui-map.md) — verified controls, settings, menus, routes, warnings, and export listing behavior.
- [Fast pacing and trim](references/fast-pacing-and-trim.md) — duration math, a worked dialogue-default example, trim handles, caption checks, repairs, and the timeline gate.
- [Series productions](../../SERIES.md) — read this too when the user gives a Series/episode or asks for a multi-episode series.

The rules below incorporate live test Runs 1–4 on 2026-12-19. Where an older habit conflicts with this version, this version controls.

## Routes

The same production workflow can be driven through:

- **ChatGPT** — retain the Full access guidance in `CHATGPT_SETUP.md`: on desktop, set **Settings → General → Permissions → Full access** and choose Full access in the chat's permissions menu before expecting browser automation to start; pick **Work** where Chat and Work are separate. On the web, the cloud browser has its own session, so the user may need to sign in to VideoExpress inside it.
- **Claude / Codex** — Claude in Chrome or the Claude desktop app's built-in browser, or Codex with browser control following the playbook.
- **Muse** — use `MUSE_PROMPT.md`, the Muse paste prompt. It defines **TEST** and **FULL** modes, browser-tab privacy, usage saving, approvals, and checkpoint/resume. Limited or free Muse usage may apply; VideoExpress credits are separate. Do not run a preflight audit. Before generating anything, show the user the Section 2a script gate card with every dialogue line and wait for their approval or edits, unless they explicitly waive the script gate for this production. After approval, do not ask for routine approvals.
A route prompt controls browser use and approvals for that route. This skill and the playbook control story, generation, editing, and export. If Topic, Style, or Mode is missing, ask one short question for the missing items, then start. Do not run a preflight audit and do not ask the user to approve the script or storyboard unless they asked for that.

## Non-negotiables

1. **Story before generation.** Every drama needs a setup, a conflict or problem with stakes, a twist or decision, and a resolution or payoff. It must pass the clarity test: a first-time viewer can tell who wants what, what blocks them, and what changed by the end, from the visuals and dialogue alone. Before generating anything, show the user the Section 2a script gate card and wait for approval or edits, unless they waived it. A revelation or tease alone is not a complete mini drama.
2. **Dialogue pacing is measured, not guessed.** Dialogue clips generate at 5–9 seconds and usually keep about 5–7 seconds after trim.A 45-60 second dialogue drama is usually 7-10 shots, using the shortest length in that range that fits the story. Fifteen shots is a separate, explicitly chosen fast-cut mode with much shorter lines.
3. **Never cut dialogue to hit an exact total.** Keep natural handles around speech and let the finished length land near the target.
4. **The video prompt ends with only `No music.`** Do not mention captions, subtitles, or on-screen text anywhere in a video prompt; mentioning them appeared to prime burned-in captions in live tests.
5. **Public gallery OFF, always.** Verify it is off before every **Create Video**. It must never be checked, including in tools where it may be checked by default.
6. **Identity is a hard gate.** Skin tone, age, hair, and wardrobe must match the Character Bible. The human is the final identity judge.
7. **Fresh start images are the identity-safer default.** Chain from a previous end frame only when that frame passes the chaining checklist.
8. **Every render gets a new take number.** Repairs, redesigns, and regenerations never reuse a take number. Trimming creates a project/export version, not a new take.
9. **Check every spoken clip for burned-in text**, including readable writing on props, paper, and signs, and repair through the ladder in the pacing reference.
10. **The human ear is the final audio check** at the timeline gate before export. Report pipeline, visual, caption, audio, and export-metadata status separately; never call a run fully finished while any of them is unverified.
11. **Credits are the user's.** Do not assume unlimited VideoExpress credits. Record repair time and cost when the UI shows them. Never ask for passwords or codes, accept terms, or buy credits.
12. **Pause only when necessary:** sign-in, verification, Terms, payment, the script gate approval, or the human timeline gate.

## 1. Intake and story gate

Collect Topic, Style, Mode or target length, a Series/episode if this is a series, and an optional reference video. The default full drama is 45-60 seconds, using the shortest length in that range that fits the story. A short test may end on a realization line, but a fuller drama should show a visible changed state or action plus a dialogue payoff.

Before generating anything, write the story in four beats and check that each is present:

| Beat | Test |
| --- | --- |
| Setup | Who is here, what do they want, and what is normal before it breaks? |
| Conflict / problem | What goes wrong, and what is at stake if it is not resolved? |
| Twist or decision | What new fact changes the meaning, or what choice does a character make under pressure? |
| Resolution / payoff | What visibly changes, and what line lands the payoff? |

Open on the hook or problem rather than on exposition. If the fourth beat is only a revelation, a tease, or a promise that something will happen later, rewrite before spending credits. The same gate applies at the end: if the assembled timeline fails the story gate, do not export it as finished. Report the failure at the timeline gate and let the user decide whether to repair, add, or replace shots. Before spending credits, also run the clarity test: a first-time viewer must be able to tell who wants what, what blocks them, and what changed by the end, from the visuals and dialogue alone. If it fails, rewrite the beat causing the confusion instead of adding exposition. Then show the user the Section 2a script gate card and wait for approval or edits before generating, unless they waived it.

## 2. Duration plan

Plan shots from the dialogue, not from a fixed shot count.

- Keep lines concise and to one idea, usually no more than about 12 words unless the duration math supports a longer line.
- Minimum kept duration floor = `words / 2.5 + 1.3s`, rounded up. The floor is a minimum, not a target. Do not pad frozen frames to reach it; if the performance finishes sooner and cleanly, the story beat may need a stronger action or reaction, not dead air.
- Generate about 1 second longer than the intended kept duration so there is something to trim. Do not over-lengthen into a reaction hold.
- Dialogue generation is 5–9 seconds; the usual kept result is about 5–7 seconds.
- At that pace, 45-60 seconds of dialogue is usually 7-10 shots, using the shortest length in that range that fits the story. A fifteen-shot cut is fast-cut mode: it needs much shorter lines and must be chosen deliberately, not assumed.

See [Fast pacing and trim](references/fast-pacing-and-trim.md) for the word-count table and a worked dialogue-default example.

## 3. Character, voice, prop, and camera bibles

Write these before the first generation and reuse them verbatim where noted. They are the continuity contract for the whole run.

### Character Bible

For each character record:

- Name or role, age, skin tone, face shape, hair color/style/length, and any permanent distinguishing feature.
- Wardrobe for the drama, item by item, including colors. Wardrobe does not change between shots unless the story changes it on screen.
- Identity anchors: the two or three features that must survive every generation for the character to still read as the same person.
- Which saved portrait is the reference for this character.

Skin tone, age, hair, and wardrobe are hard identity gates, not preferences. Reject a shot that fails one even if the action and dialogue are good.

### Voice Bible

Split voice direction into two parts:

- **Fixed traits — repeat exactly in every dialogue prompt for that character:** age, accent, pitch/register, timbre/texture, base pace, and natural conversational delivery with breath and pauses. Ask for a human, conversational read; avoid anything that invites a robotic or flat synthetic tone.
- **Line emotion/intensity — varies per line:** the feeling and pressure of this specific line only.

Descriptors cannot guarantee the same voice from clip to clip. The timeline listen at the human gate is the voice gate; until then, voice consistency is unverified.

### Prop Bible

For every important prop, specify:

- One prop, described once, with its real-world scale and hand relationship — for example, a normal finger-sized brass key, or a palm-sized pocket watch held in one hand.
- Who holds it at the start of the shot and who holds it at the end.
- Its progression across shots, and whether it must still be visible in the end state.

Check prop scale at the start, middle, and end of every clip in which the prop matters. A prop that grows, shrinks, multiplies, or changes hands without an on-screen reason fails the shot. Choose props, paper, and signs that do not need readable writing; any readable writing that appears anyway is checked like a caption.

### Camera continuity plan

Before generation, plan each shot's scale, angle, eyeline, screen direction, and transition intent.

- Matched continuity is the default: subtle angle or scale shifts, same side of the action, consistent eyelines and screen direction.
- A motivated reverse angle is fine when the geography still matches.
- Do not change angle, scale, and background all at once in every clip.
- Use one clear angle change only when it masks a discontinuity that matched continuity would expose.
- Keep faces visible at the start, middle, and end of a clip when possible, and scrub the middle — identity drift often appears there first.
- A push-in must keep the face unless it is an intentional prop insert, and a prop insert is not used as a chaining source. Avoid prop-only extreme close-up end frames; they lose the identity anchors the next shot needs.

## 4. Portraits

Create and save one reference portrait per character before shot generation.

- Clean, plain, neutral background with even, good lighting. Face, hair, and wardrobe must be clear. No distracting props and no other people.
- The scene background belongs in the shot start image, not in the portrait.
- Waist-up is acceptable when face, hair, and wardrobe are clear and legs/feet are out of frame. Do not regenerate a good portrait only to force mid-chest framing unless the framing is causing problems.
- Portrait **Create Image** may return 1 image; shot **Create Image** may return 2. Do not wait for a second portrait image that is not coming.
- In the character picker, identify portraits by look and verify the slot order before generating. Selection proof is the border/highlight plus **Create Video** becoming enabled; a checkmark may or may not appear, so do not rely on it alone.

## 5. Style routing and verified settings

**Realistic** uses **Create Video From Prompt** with these verified settings, set in this order:

1. **Image Type: Photorealistic (Cinematic)** — set this first.
2. Aspect ratio: **Vertical 9:16**.
3. **Creative mode OFF**.
4. **Enhance image OFF** and **enhance video OFF**.
5. **Consistent Character ON**.
6. **Lipsync/Narration OFF**.
7. **Advanced ON**.
8. **Video Only OFF**.
9. **Manual Video Length** set to the planned generation length.
10. **Public gallery OFF** — verify before every **Create Video**, every time.

**3D, 2D, or another style** keeps the existing routing: the matching Image Type with **Creative mode ON**. The gallery rule and the checks in this skill still apply.

Full control locations and menu contents are in the [VideoExpress UI map](references/videoexpress-ui-map.md). Do not invent controls that are not in the map or visible on screen.

## 6. Shot generation: fresh start by default, chaining by exception

The default shot route is image first, then video: generate a fresh start image for the shot using the saved character portraits, check it against the bibles, then create the video from it. A fresh generated start image plus consistent portraits is the identity-safer default. For close shots, an upper-body character line in the image prompt helps keep the shot from coming out full-body. Start the action already underway rather than on a frozen pose, and design the clip's end state so the faces and props the next shot needs are still visible.

### Prompt shape

A dialogue video prompt carries, in order: shot scale and angle, who is in frame with their identity anchors and wardrobe, the action, the exact spoken line, the character's fixed voice traits repeated exactly, this line's emotion, the prop and its scale/holder if relevant, and then the ending.

```text
[Shot scale/angle]. [Character, identity anchors, wardrobe] [action already underway].
[Character] says: "[exact line]"
Voice: [fixed voice traits, repeated exactly]. [This line's emotion/intensity].
[Prop, real-world scale, holder at start and end, if relevant.]
No music.
```

That final line is the only ending. Do not add any mention of captions, subtitles, or on-screen text to the prompt. In live tests, Run 1 produced captions in 4 of 4 clips when they were mentioned; a no-mention screening then passed 2 lines at 5 seconds and 1 at 7 seconds; including that screening, Runs 2–4 produced 12 consecutive caption-clean no-mention dialogue clips. That is strong evidence, not a guarantee — the caption check in section 8 still runs on every spoken clip.

### When chaining is allowed

Chaining — starting a clip from the previous clip's last frame — is conditional, never automatic. Use it only when the previous end frame passes all of these: identity, skin tone, age, hair, wardrobe, framing with faces visible, lighting, hands, and prop scale/visibility.

The chaining route is:

1. In **My AI Videos**, right-click the previous clip and choose **Save Last Frame**. It saves to **My AI Images**.
2. Open **Create Video From Prompt**, choose **Use from Library → My AI Images**, select the saved frame, and choose **Choose**.
3. **Create Video** can enable with an empty Image Prompt on this route; that is expected.
4. Keep **Consistent Character ON** as identity insurance unless A/B evidence in the run shows it causing harm.
5. Verify **public gallery OFF** before creating the video.

Do not use the **First Frame, Last Frame** tool for chaining: the future last frame is unknown, so it cannot do this job, and the public gallery there may be checked by default.

If a chained result fails identity, change method after the first failure when the end frame lacks identity anchors, and allow a maximum of two chaining failures before returning to fresh start images. If an early chained clip is regenerated after the timeline listen, downstream chained clips may need re-chaining from the new take, with new take numbers.

## 7. Naming and tracking

- Name takes with a project prefix plus shot or character number: `LK-S02-01`, `LK-C01-02`. Without a prefix, `S02-01` / `C01-01` is acceptable.
- Every new render or repair gets the next take number. Never reuse a number — this includes **Fix Subtitles**, **Redesign**, and regeneration results.
- Record source take → new take for every repair, which takes are selected, and the generation ID and time when the UI shows them.
- Trimming creates a project/export version, not a new take. Track the version in the checkpoint.
- Do not rename the final selected take or export to hide its history.
- Record repair time and cost when shown. Credits vary by account; plan repairs as if they cost something, because they may.

Keep this log in the checkpoint so a new session can resume without re-deriving it.

## 8. Caption check and repair ladder

Text-check every spoken clip: a full scrub, or start/middle/end plus the junctions with neighboring clips. Also check props, paper, and signs for readable writing. A clip is caption-clean only after this check.

Repair per shot, in this order:

1. **Fix Subtitles once.** Right-click the clip → **Fix Video → Fix Subtitles**. Then review the result for captions/text, identity, exact dialogue, voice and lip sync, timing and motion, quality, and continuity. Accept it only if the captions are gone and the alteration is minor softness or smoothing.
2. **Redesign once, only if** captions remain or the artifact is localized, and only with a materially changed prompt.
3. **Regenerate** when the face, voice, dialogue, or story action is damaged — in that case skip Redesign and go straight to regeneration.

Each step produces a new take number. Record source take → new take, time, cost if shown, any duration change, and the alteration type. After a repair, the agent may mark the clip visually accepted with audio pending; audio is only checked when the human listens.

## 9. Timeline assembly and trim

1. Create the editor project with **New** (≡ menu) and set the canvas to **Vertical 9:16**.
2. Place the selected takes in order on track 1 and use **Auto Align Clips**.
3. Trim dead air per clip using the handles in the pacing reference: start 0.4–0.6s before the first mouth movement or speech; end 0.8–1.2s after the mouth closes or the last speech, up to 1.5s for a reaction.
4. If audio is unverified, trim conservatively — often tail-only. Do not trim more than 0.5s from the head or 0.5s from the tail unless the material is clearly frozen or inactive. If mouth movement is unclear, keep the full clip or at least 90% of it. Use the waveform if one is visible. If any dialogue gets clipped, restore that clip's handles and trim again more conservatively.
5. Close the gaps after cutting. Note that timeline clips may measure about 4.7–5s for a 5-second generation, and the library tooltip duration may be inconsistent — trust the player duration.

Do not download files for routine audio analysis. Clip-by-clip audio attention is reserved for first voice establishment, risky lines, repairs, and mouth concerns. Everything else waits for the timeline listen.

## 10. Human timeline gate, export, and reporting

Before export, the user watches and listens to the assembled timeline. This is the final check for story, identity, voice consistency, exact dialogue, and audio. The human is the final identity judge and the final audio check.

- If the story fails at this gate, do not export as finished.
- If the user explicitly says to export without listening, export and report **audio pending** — not finished.
- Export with **Export Video → High / FullHD / MP4 → Create**, after saving to name the project.
- The **My Videos** listing may show format, size, timestamp, and hosting removal information, but not dimensions, duration, or a download URL. Report only what the listing actually shows; export metadata is partly verified unless separately checked. Exports are hosted for up to 50 days, so tell the user to download promptly when a download is available to them.

Report these statuses separately, never merged into a single "done":

| Status | Meaning |
| --- | --- |
| Pipeline complete | All planned stages ran. |
| Visually checked | Identity, framing, props, and continuity scrubbed. |
| Caption-clean | Every spoken clip passed the text check. |
| Audio-checked | The human listened at the timeline gate. |
| Export metadata verified | What the export listing actually shows was confirmed. |

A completion toast may be unlabeled; verify finished renders in **My AI Videos** by tag, generation ID, time, or thumbnail rather than trusting the toast.

## Checkpoints and browser conduct

Post a short checkpoint after characters are ready, at least every five generated shots, after timeline assembly and trim, and at export. A checkpoint includes: topic, style, mode, Series/episode and the Series Bible and continuity log if this is a series, story gate, script gate, stage, project name and version, characters ready, selected takes, source → new take repairs, the five statuses above, shots completed and remaining, export status, next step, and anything needed to resume. If the user pastes a checkpoint into a new session, check the current VideoExpress state against it, say in one line where you are resuming, and continue from the next step instead of starting over.

Keep browser work to the tabs the job needs. An extension or debugging banner is a privacy concern: do not expose unrelated tabs, and do not share screenshots that show them. After the script gate approval or waiver, routine VideoExpress clicks for the approved project do not need per-step approval. Pause and hand control to the user only for sign-in, verification, Terms, payment, the script gate approval, or the human timeline gate. Never ask for a password or verification code, never accept terms, never buy credits, never publish to the public gallery, and never delete unrelated projects.
