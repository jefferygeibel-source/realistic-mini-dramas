# Changelog

Newest first. Older entries record what changed at the time. Where the 1.4.0 entry says a rule is superseded, follow 1.4.0 and the current `PLAYBOOK.md`, not the older entry.

Canonical repository: https://github.com/jefferygeibel-source/realistic-mini-dramas
Raw playbook: https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md

## 1.4.0 (2026-12-19): script gate, clarity test, series support, 45-60s default, and trim fix

- **Script gate.** Before generating anything, the agent shows the user the Section 2a script gate card with every dialogue line and waits for approval or edits, unless the user explicitly waives the script gate for that production. After approval, routine creative and production steps need no approval.
- **Clarity test.** A first-time viewer must be able to tell who wants what, what blocks them, and what changed by the end, from the visuals and dialogue alone. If it fails, rewrite the beat causing the confusion instead of adding exposition.
- **Series support.** New `SERIES.md` covers 5-10 episode productions, with a Series Bible, a continuity log, and per-episode story, clarity, and script gates.
- **Default length.** The default full drama is now 45-60 seconds, using the shortest length in that range that fits the story, usually 7-10 dialogue shots.
- **Trim fix.** If audio is unverified, do not trim more than 0.5s from the head or 0.5s from the tail unless that part is clearly frozen or inactive. If any dialogue gets clipped, restore that clip's handles and trim again more conservatively.
- **Checkpoints and pauses.** Checkpoints include story gate, script gate, and Series/episode with the Series Bible and continuity log if this is a series. Pause only for sign-in, verification, Terms, payment, the script gate approval, or the human timeline gate.
- Added the Seraphyne Insights format profile and the export-only thumbnail frame and prompt handoff. Aligned default-length wording, permanent series portraits, and episode naming.

## 1.3.0 (2026-12-19): live Runs 1–4 — story, pacing, captions, identity, chaining, and the Muse route

This release syncs the workflow to live test Runs 1–4 on 2026-12-19. It is written for a public audience: do not assume every user has unlimited VideoExpress credits, record repair time and cost if VideoExpress shows them, and treat the final identity and listening checks as the user/human gate.

### Story gate and pacing

- **Story gate before generation.** A mini drama needs a setup, a conflict or problem with stakes, a twist or decision, and a resolution or payoff. A revelation or tease on its own is not a complete mini drama. A short test may end on a realization line; a fuller drama should show a visible changed state or action as well as a dialogue payoff. If the story fails at the timeline gate, do not export it as finished.
- **Dialogue duration.** Dialogue clips generate at 5–9 seconds and usually keep about 5–7 seconds after trimming. Generate about 1 second longer than the intended kept duration; do not over-lengthen a clip into a reaction hold.
- **Shot count.** A 45-second dialogue drama is usually 7–9 shots. Fifteen shots is a separate fast-cut mode that needs much shorter lines, not the default plan for a dialogue drama.
- **Lines.** Keep each line concise and to one idea, usually no more than about 12 words unless the duration math supports more. The minimum kept-duration floor is words ÷ 2.5 + 1.3 seconds, rounded up. That floor is a minimum, not a target, and frozen frames are not padded to reach it.
- These pacing rules supersede the earlier fixed blind-trim arithmetic and any planning that treated very short clips as the normal dialogue unit.

### Trimming and the audio gate

- Do not cut dialogue merely to hit an exact total runtime.
- **Handles:** start about 0.4–0.6 seconds before the first mouth movement or speech, and end about 0.8–1.2 seconds after the mouth closes or the last speech ends, up to 1.5 seconds for a reaction.
- If the audio has not been verified, trim conservatively, often tail-only. Do not trim more than 0.5 seconds from the head or 1.0 seconds from the tail unless that part is clearly frozen or inactive. If mouth movement is unclear, keep the full clip or at least 90% of it. Use the waveform if it is visible.
- The human ear is the final audio check at the timeline gate before export. Clip-by-clip audio checking is for first voice establishment, risky lines, repairs, and mouth concerns. There is no routine file-download audio analysis. If the user explicitly says to export without listening, report the audio as pending.

### Naming and take tracking

- Use a project prefix plus take names where practical, for example `LK-S02-01` and `LK-C01-02`. Without a prefix, `S02-01` / `C01-01` is acceptable.
- Every new render or repair gets the next take number and numbers are never reused. That includes Fix Subtitles, Redesign, and regeneration.
- Record source take → new take, the selected takes, and the generation ID and time if available.
- Trimming creates a project or export version, not a new take. Do not rename the final export.

### Captions and on-screen text

- **Prompt wording changed.** The default video prompt now ends only with "No music." Do not mention captions, subtitles, or on-screen text in the video prompt; mentioning them appeared to prime burned-in captions. This supersedes the 1.2.0 caption wording and its immediate-regeneration rule.
- **Evidence, not a guarantee:** in Run 1, captions appeared in 4 of 4 clips when they were mentioned in the prompt. No-mention screening then passed 2 lines at 5 seconds and 1 line at 7 seconds, and Runs 2–4 produced 12 consecutive caption-clean no-mention dialogue clips. That still does not guarantee a clean clip, so every spoken clip is checked.
- **Text check:** scrub every spoken clip in full, or check start, middle, end, and the junction with the next clip. Also check props, paper, and signs for readable writing.
- **Repair ladder, per shot:** right-click the clip and use **Fix Video → Fix Subtitles** once. Then review captions and other text, identity, exact dialogue, voice and lip sync, timing and motion, quality, and continuity. Accept the repair only if the captions are gone and any alteration is minor softness or smoothing.
- Use **Redesign** once only if captions remain or the artifact is localized, and only with a materially changed prompt. If the face, voice, dialogue, or story action is damaged, skip Redesign and regenerate.
- Record the source and new takes, repair time, cost if shown, any duration change, and the type of alteration. The agent may mark a clip visually accepted while its audio remains pending until the human listens.

### Characters, portraits, and voice

- The Character Bible now includes identity anchors and a voice bible.
- **Portraits** use a clean, plain, neutral background with even, good lighting and a clear face, hair, and wardrobe, with no distracting props or other people. The scene background belongs in the shot start image, not the portrait.
- Waist-up framing is acceptable if the face, hair, and wardrobe are clear and the legs and feet are out of frame. Do not regenerate a portrait only to force mid-chest framing unless the framing is causing a problem.
- Portrait **Create Image** may return 1 image; shot **Create Image** may return 2. Proof of selection is the border or highlight plus **Create Video** becoming enabled; a checkmark may or may not appear.
- Identify portraits in the picker by how they look and verify the slot order before generating.
- Skin tone, age, hair, and wardrobe are hard identity gates. The human is the final identity judge.
- **Voice bible:** split fixed traits from line delivery. Repeat the fixed traits exactly in every dialogue prompt — age, accent, pitch/register, timbre/texture, base pace, and natural conversational delivery with breath and pauses. Emotion and intensity vary by line. Avoid a robotic or flat synthetic tone. Descriptors cannot guarantee the same voice, so listening at the timeline is the voice gate.

### Prop bible and camera continuity

- For an important prop, specify one prop, its real-world scale and hand relationship, who holds it at the start and end, how it progresses through the story, and whether it must be visible in the end state. For example, a normal finger-sized brass key, or a palm-sized pocket watch held in one hand.
- Apply a prop-scale gate at the start, middle, and end of the clip.
- Plan camera continuity before generation: shot scale, angle, eyeline, screen direction, and transition intent. Matched continuity is the default, with subtle angle or scale shifts and the camera on the same side of the action. A motivated reverse angle is fine if the geography still matches. Avoid changing angle, scale, and background in every clip; use one clear angle change only to mask a discontinuity.
- Keep faces visible at the start, middle, and end when possible, and scrub the middle of the clip rather than checking only its ends. Push-ins should keep the faces in frame unless the shot is an intentional prop insert, and a prop insert is not used as a chain source. Avoid prop-only extreme close-up end frames that lose the identity anchors.

### Fresh start images versus chaining

- A fresh generated start image with consistent portraits is the identity-safer default.
- Chaining from the previous clip is conditional. Use it only if the previous end frame passes identity, skin tone, age, hair, wardrobe, framing and faces, lighting, hands, and prop scale and visibility.
- **Chaining route:** right-click the clip in **My AI Videos** → **Save Last Frame**; the frame is saved to **My AI Images**. Then use **Create Video From Prompt** → **Use from Library** → **My AI Images** → select the frame → **Choose**. **Create Video** can become enabled with an empty Image Prompt. Keep **Consistent Character** ON as identity insurance unless A/B evidence shows it is causing harm.
- Design each clip's end state so the faces and props needed for the next shot remain visible.
- Do not use the **First Frame, Last Frame** tool for chaining, because the future last frame is not known when the clip is set up; the public gallery there may also be checked by default.
- If identity fails, change method after the first failure when the end frame lacks identity anchors, and allow a maximum of two identity failures before switching to a fresh start. If an early chained clip is regenerated after the timeline listen, downstream clips may need re-chaining, with new take numbers.

### VideoExpress facts verified in Runs 1–4

- The public gallery must never be checked. Verify it is OFF before every **Create Video**.
- Verified Realistic settings: Vertical 9:16; Image Type **Photorealistic (Cinematic)**, set first; Creative mode OFF; enhance image/video OFF; Consistent Character ON; Lipsync/Narration OFF; Advanced ON; Video Only OFF; Manual Video Length set; gallery OFF. The existing 3D/2D style routing is preserved unless later evidence contradicts it.
- The right-click clip menu includes Play, Download, Add to Timeline, Details, Redesign, Fix Video → Fix Quality / Fix Physics / Fix Subtitles / Use v3 Model, Voice Changer, Save Last Frame, Save Audio, Organize, Delete, Create work copy, and Share.
- A completion toast may be unlabeled. Verify completion in **My AI Videos** by tag, ID, time, and thumbnail.
- The library tooltip duration may be inconsistent; use the player duration. A clip generated at 5 seconds may be about 4.7–5 seconds on the timeline.
- **Save current frame** exists on the timeline Editor toolbar.
- Export remains High / FullHD / MP4. The **My Videos** listing may show format, size, timestamp, and hosting removal information, but not dimensions, duration, or a download URL, so export metadata is only partly verified unless those details are checked separately. Exports are hosted for up to 50 days.

### Reporting, checkpoints, and pauses

- Report these statuses separately: pipeline complete, visually checked, caption-clean, audio-checked, and export metadata verified. Do not call a drama fully finished if any of them is unverified.
- A checkpoint includes the selected takes, source → new take repairs, the separated statuses above, the next step, and the information needed to resume.
- Pause only for sign-in, verification, Terms, payment, or the human timeline gate. Never ask for passwords or codes, and never accept terms or buy credits for the user.
- Keep browser work to the tabs that are needed; an extension or debugging banner is a privacy concern, not something to ignore.

### Routes, including Muse

- The Muse route is now supported alongside ChatGPT and Claude/Codex.
- New **`MUSE_PROMPT.md`** is the Muse paste prompt, with TEST and FULL modes, browser-tab privacy, usage saving, approvals, and checkpoint/resume instructions.
- The ChatGPT setup keeps its Full access guidance.
- No specific Muse usage or credit claims are made beyond this: limited or free Muse usage may apply, and VideoExpress credits are separate.
- `docs/test-runs.md` records the live Run 1–4 evidence behind these changes.

## 1.2.0 (2026-12-18): live-test corrections and today's ChatGPT

The app steps were checked in a small full run in the live app on 2026-12-18 (a 3D-style test, two shots, in 9:16 and 16:9, from character image to saved projects and exports). Not yet verified live with this playbook: a full-length drama and the Realistic style.

### Corrected from the live test
- **Top bar and ≡ menu:** at narrower widths the top bar shows only Save, Export Video and My Videos; **New** and **Open** are in the ≡ menu at the top right. The agent clicks only New and Open there.
- **Saving:** after **New**, the first **Save** opens a **Save project** dialog with a **Project name:** field, so it names the project (`[Title] – Mini Drama`). **Save Project As** is used only if its arrow is visible and a name must change.
- **Canvas:** it has no fixed default after New, so the agent always clicks **Vertical 9:16** before dragging clips.
- **Export dialog:** File name (prefilled), Quality, Resolution, Format; defaults were already High / FullHD / mp4 (still checked). The button is **Create**, not "Export". Toast: "number N in the queue".
- **Progress 1/1 box:** Export Video can open it for an earlier export. Click **Close**, never **Stop**, wait about 30 s, click Export Video again.
- **My Videos** opens as a dialog with Play, Download and Delete per row; never Delete.
- **Hosting:** VideoExpress hosts files for up to **50 days** (was "40 days").
- **Length slider:** runs 3 to 10 and starts at **5** (not 10) when first ticked; it keeps its value between shots, so it is set and read back every time.
- **Advanced Mode:** "Automatically enhance my video prompt" usually shows unticked: the step is "check it is unticked".
- **Image Prompt** is not shortened by the app after Create Image; the claim is removed. The agent still checks the box holds the shot's prompt.
- **Picker:** single-click a folder (a double-click closed it); the first click on Reference Photo may only scroll it into view; "Empty." → Back; images sort Newest and are captioned by their prompt's first words. Use from Library and Multi-Shot are left alone.
- **Create Image returns two images** at the top of the dialog; the agent clicks one (check mark) before Create Video. Save Image is the floppy icon on hover; the first toast may show an empty category.
- **Timings:** start images 30–55 s; four videos rendered in about 8–9 min; exports 2–3 min. Clips in My AI Videos are titled by their shot tag.
- **Timeline:** the first clip snaps to 00:00, later clips land where dropped, so **Auto Align Clips** always runs. Each Zoom in doubles the scale (about 20 px/s default, 160 px/s after three), so the old fixed "40 px/s" is gone: measure pixels per second as a clip's width ÷ its known length.
- **Blind trim arithmetic:** dialogue clips lose 0.3 s and 1.0 s (leaving 3.7 s), silent clips 0.5 s and 1.0 s (2.5 s); a 45 s drama lands near 50 s, accepted so no word is cut. Trims are reported as approximate.
- **Close-ups came out full-body** when the character line named trousers and boots. Character portraits and every close shot now use an upper-body line plus "framed from mid-chest up, legs and feet out of frame"; the full line only in medium and wide shots. A portrait that is not chest-up is regenerated once.
- **Burned-in captions:** a spoken clip came back with a garbled subtitle drawn in. A caption check now scrubs every spoken clip before assembly and regenerates an affected shot once, adding "The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame."
- **Completion toast** can cover the ≡ menu for about 10 s; the agent waits or closes it.

### ChatGPT compatibility
- Today's ChatGPT routes: the desktop app's built-in browser (recommended, **Work** where Chat and Work are separate), the cloud browser on the web, a Project with `PLAYBOOK.md` as a source, and Codex with browser control. Agent mode, Atlas and custom GPT routes are removed. Neither prompt goes in Custom Instructions.
- `PLAYBOOK.md` ends with an END OF PLAYBOOK marker; if it is cut off, the agent loads four part files (`playbook/part-1` to `part-4`).
- The agent may read supplied copies of the playbook, examples and checkpoints (chat, Project or repository); still no shell commands, scripts or installs.
- New PLAYBOOK subsection **2d**: production record, short progress ledger, checkpoints at least every five shots, clip matching by shot number, generation ID and creation time, and a resume block.
- Confirmations: routine creative and production steps need no approval; platform or VideoExpress confirmation and takeover requests are respected. Sign-in, verification and Terms are done by the user taking over the browser. Never passwords or codes in chat; never terms, credits, upgrades, billing or public sharing for the user.
- Retry caps (stop after four tries without progress; check My AI Videos before resubmitting), statuses (submission-complete, edit-ready, delivered) and a delivery message with the real status.
- Prompt sizes: `SYSTEM_PROMPT.md` below the line is about 5,900 characters; `PROMPT_COMPACT.md` is about 11,900. The Full access NOTE is unchanged.

## 1.1.1 (2026-10-23): Full access note first

- **Root cause confirmed:** on Mac and Windows, ChatGPT's browser automation can't start unless the chat is in **Full access** mode (Settings → General → Permissions, then selected in the chat). The earlier "process launcher failed" errors were this, not VideoExpress and not the long paste.
- The prompt's **first message now shows a Full access NOTE** with a 3-step guide (plus Mac Screen Recording/Accessibility) before asking for the topic. Claude and other assistants skip the note.
- Browser/process errors during a run now trigger the same note and a "reply done" wait, then a new browser session.
- `CHATGPT_SETUP.md`, README, troubleshooting, PROMPT_COMPACT and the community page updated to match.

## 1.1.0 (2026-10-23): load the playbook from GitHub

- **`SYSTEM_PROMPT.md` is now a short prompt (about 2,500 characters)** that tells the AI to open the full instructions from GitHub in its browser: `https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md`, falling back to the github.com page. It's public, so no login is needed. Short enough that ChatGPT keeps it as text instead of turning it into a file.
- **New `PLAYBOOK.md`:** the full instruction set, moved here from the old long SYSTEM_PROMPT. Updating it on GitHub updates every user at once.
- The prompt says which browser to use: the connected external browser if there is one, otherwise the built-in browser, both for reading GitHub and for working in VideoExpress.
- Built-in fallback essentials, so the AI can still produce if GitHub won't load.
- README, CHATGPT_SETUP, AGENTS/CLAUDE.md, the skill, the examples and the community page now point to PLAYBOOK.md.

## 1.0.1 (2026-10-23): ChatGPT paste fix

- **CHATGPT_SETUP.md:** ChatGPT turns long pastes into a file and then fails to open it ("file read is failing", "process launcher failed"). The instructions now go in Project or custom GPT Instructions, and you send a short first message.
- Both prompts now forbid opening "pasted text" attachments or starting local processes, and say how to recover when the browser-control session exits.
- README and troubleshooting point ChatGPT users to the new setup.

## 1.0.0 (2026-10-23): zero-preflight browser workflow

A rewrite that makes the workflow run out of the box in ChatGPT and Claude through browser automation alone.

### Removed
- The Python CLI (`mini-drama`, `src/mini_drama/`), unit tests (`tests/`) and JSON schemas (`schemas/`). In sandboxed agents like Codex, running these tripped the "process security error" that also took down the browser runtime.
- The capability audit, model-name verification, readiness report, approval gates (A/B/C/E), state machine and operation-count limits.
- Instructions to read other repo files before starting.
- Old example packs (`returned-key`, `farmer-zombie`, `-v2`, `-v3-3d`) and the observation docs (`browser-regression`, `capabilities`, `evidence-ledger`, `run-report`). They remain in git history.

### Added / changed
- **Self-contained prompt** (`SYSTEM_PROMPT.md`): paste it as text and it carries everything. Browser only: no code, no terminal, no file reading.
- **Compact prompt** (`PROMPT_COMPACT.md`) for platforms with instruction-length limits.
- **One intake question:** topic, style (Realistic / 3D / 2D / other), an optional reference video and an optional length (default 45 s).
- **Style routing:** Realistic → Image Type *Photorealistic (Cinematic)* with Creative mode **off**. 3D / 2D / other → matching Image Type with Creative mode **on**.
- **Consistent characters through VideoExpress** (+ Consistent Character, then Use Consistent Character on each shot), with a verbatim Character Bible as fallback.
- **Fast-paced generation:** clips are generated at 4 s (action) or 5 s (dialogue). Prompts start motion on frame 1 and end on the action. Lines are 8 words or fewer, with one speaker per shot. S01 is the hook.
- **Mandatory dead-air trim pass** in the VideoExpress timeline before export (2.5–3.5 s per clip, no gaps), with a fixed fallback trim when the agent can't play media.
- **9:16 vertical** is the default everywhere, exported at FullHD 1080×1920 mp4.
- **Never-stop error table:** retry another way, switch browser tool, and ask the user only for login, terms or credits.
- `AGENTS.md` (Codex) and `CLAUDE.md` (Claude Code) say run nothing and use the browser.
- New examples, `docs/troubleshooting.md`, an updated `docs/community-entry.md` and `GITHUB_UPLOAD.md`.

## 0.3.0 (2026-10-23)
- Browser-startup recovery branch, and live-default model policy (a hidden model name no longer blocked).
- Still required an audit phase, approval gates and operation limits, and pointed agents at the local CLI.

## 0.2.0 (2026-10-23)
- Live-tested per-shot recipe (three "Hold the Line" pilots), 5-parallel queue cap documented, thumbnail added.

## 0.1.0
- Initial candidate: four-shot dialogue pilot ("The Returned Key"), dry-run CLI only.
