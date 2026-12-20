# Mini Drama Producer — Realistic Mini Dramas Playbook (v1.4.0, 2026-12-19)

## Part 4 of 4 — Assemble, trim, timeline gate, export, delivery, troubleshooting (Sections 7–9)

This is one part of the full playbook. Full text: https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md

---

## 7. ASSEMBLE, TRIM, TIMELINE GATE, EXPORT

Update the ledger (Section 2d) after each stage: clips collected, checks and repairs done, timeline built, trimmed, timeline gate passed or pending, saved, export queued/listed.

### Editor map

- **Top bar and ≡ menu:** at narrower browser widths the top bar shows only **Save**, **Export Video** and **My Videos**. **New** and **Open** are in the menu button (≡) at the top right. That menu lists other items too: click only **New** and **Open** there. A video-finished toast can cover the top of the ≡ menu for about 10 seconds; wait for it to go or close it first.
- **Save** on a new project opens a **Save project** dialog with a **Project name:** field, so the first Save names it. The arrow next to Save (**Save Project As**) may be hidden at narrow widths.
- **My Videos** (exports) opens as a dialog inside the editor, with **Play**, **Download** and **Delete** per row. Never click **Delete**. This is not **My AI Videos** (generated clips) in the Media Library.
- **Preview** is top-left. Above it are the canvas buttons **Landscape 16:9** / **Vertical 9:16**. Below it are **Step backward**, **Play** and **Step forward**. The time readout shows whole seconds only.
- The **timeline toolbar** sits under the preview: Undo, Redo | **Zoom out**, **Zoom in** | Add track | Copy, Paste, **Cut** (scissors icon, which splits at the playhead) | **Save current frame**.
- The **left end of each track row** has **Auto Align Clips** (icon `+|+`), Fast Cut Toggle, Mute, Disable video and a trash icon. ⚠️ That trash icon deletes the WHOLE TRACK, so never use it to remove a clip.
- **Right-click a timeline clip** for its editor menu (Properties, Resize and move, …, **Delete**). The keyboard Delete/Backspace keys do NOT delete clips. Use right-click → **Delete**. This editor menu is different from the My AI Videos clip menu in Section 5.
- **Zoom:** each **Zoom in** click doubles the scale. Never assume a fixed px/s figure: measure it (Section 7c).
- **Dropping clips:** the first clip dropped on an empty track snaps to 00:00; later clips land where you drop them, which can leave gaps, so always run **Auto Align Clips** after placing clips. Dragging the right edge left trims the end. Dragging the left edge right trims the start but leaves a gap, and **Auto Align Clips** closes it. Deleting a piece leaves a gap (no ripple delete), so always **Auto Align Clips** afterwards.
- **Durations:** a library tooltip duration may be inconsistent; use the player duration. A timeline clip from a 5-second generation may measure about 4.7–5 s, so read totals from the timeline/player, not by adding nominal generation lengths.
- **Waveform:** if a waveform is visible, use it to judge speech start/end. If it is not, judge by mouth movement in the preview. Ignore "Fast Cut": it adds transitions and does not remove dead air.

### 7a. Collect the clips, check every clip, repair by the ladder

1. Close the generation dialog (top-right **X**).
2. Open the ≡ menu at the top right and click **New** to start a clean project. If **New** asks about the current project, keep it unchanged (it is the user's own project), and never save the user's own project with your clips in it. Confirm the timeline is empty.
3. Click **Vertical 9:16** above the preview. Always click it, even if it already looks selected, before dragging any clip: after **New** the canvas has no fixed default.
4. Right sidebar → **Media Library** → **My Media** tab → open the **My AI Videos** folder (single click), sorted **Newest**. Each card is titled with the start of its Video and Audio Prompt, so the take tag is the title. Clips still rendering show a % ring. Leave the folder and re-enter it every 30–60 s to refresh, until every planned take of this production is finished. If a card still shows the % ring after 20 minutes with no change, treat it as failed (step 5). Match each clip by take tag, generation ID, creation time and thumbnail, never by tag or newness alone. Mark each take `rendered`, `failed` or `rejected` in the ledger.
5. If a clip **failed** to render, regenerate that shot as the next take (Section 5; check My AI Videos first so you never duplicate a pending one) and keep going with the rest. Maximum 2 render attempts per shot. If it fails twice, drop the shot only if the story gate still passes without it; otherwise pause at the human gate with the story impact and any cost shown, and report the production as incomplete until decided.
6. **Text check (required, before 7b):** check **every spoken clip** for burned-in captions or lettering, by full scrub or by start/middle/end plus the junctions. Also check props, paper and signs for readable writing in every clip. Evidence for the prompt rule in Section 6: Run 1 produced captions in 4 of 4 clips when the prompt mentioned them; a no-mention screening then passed 2 lines at 5 s and 1 line at 7 s; Runs 2–4 produced **12 consecutive caption-clean no-mention dialogue clips**. That is strong evidence, not a guarantee, so this check is never skipped.
7. **Identity, prop and continuity check (same pass):** scrub start/middle/end. Skin tone, age, hair and wardrobe must hold; faces visible where the plan requires; prop scale, holder and end-state visibility per the prop bible; eyeline, screen direction and background consistent with the camera plan; action and end state as storyboarded. A clip that fails a hard identity gate or the story action is not selected silently: regenerate (fresh start by default, or change chaining method per Section 5a) as the next take, within the caps in Section 0 rule 3. The agent's visual pass is provisional; the human is the final identity judge.
8. **Audio spot checks only where they matter:** clip-by-clip listening is reserved for first voice establishment, risky lines, repairs, and mouth/lip-sync concerns, by whoever can actually hear playback. There is no routine file-download audio analysis. Everything else waits for the human ear at the timeline gate (Section 7d). Until then, audio status is `pending`, even for visually accepted clips.
9. **Caption repair ladder (per shot, in this order):**
   - **Step 1 — Fix Subtitles once.** Right-click the clip in My AI Videos → **Fix Video** → **Fix Subtitles**. The result is the next take number; record source take → new take, repair time and cost if shown.
   - **Review the repaired take** for: captions/text gone, identity, exact dialogue, voice and lip sync, timing and motion, quality, and continuity with neighbours. Accept it only if the captions are gone and any alteration is minor softness/smoothing. Record duration change and alteration type. A repaired take the agent accepts is **visually accepted, audio pending** until the human listens.
   - **Step 2 — Redesign once, only in its lane.** Use **Redesign** once only if captions remain after Fix Subtitles, or the remaining artifact is localized. The Redesign prompt must be **materially changed** (staging, camera or action wording, composition) while keeping identity lines, fixed voice phrase and exact dialogue; it still must not mention captions, subtitles or on-screen text, and still ends with only `No music.` Record source → new take, time and cost if shown, and review as above.
   - **Skip Redesign when damage is deeper.** If face, voice, dialogue or story action is damaged (by the original render or by a repair), do not Redesign: **regenerate** the shot as the next take, fresh start by default, with materially changed staging/start composition so the same failure is less likely to repeat.
   - **Stop at the ladder's end.** If captions or damage remain after Fix Subtitles, any in-lane Redesign, and one regeneration, pause at the human gate: report the shot as not caption-clean, show the options (spend more, rewrite/drop the shot if the story still passes, or accept a flawed clip under its true status), with repair time/cost recorded. Never loop repairs silently, and never call the result caption-clean if it is not.
10. When every shot has a selected take or an honest blocked/failed status, post a checkpoint with selected takes, source → new repairs, and the separate statuses, then build the timeline.

### 7b. Build the timeline

11. Drag each selected take onto **track 1** in story order: S01, S02, S03… The first clip on the empty track snaps to 00:00; each later clip lands where you drop it, so drop each one just to the right of the previous clip. Identify clips by take tag and the ledger, never by position in the list. After each drop, re-read the timeline and check the clip is on track 1 with the expected player duration.
    - **If you cannot place clips accurately:** save the project (Section 7e step 1), post the ordered selected-take list in chat, and ask the user to take over the browser for the placement, then hand control back and reply 'done'. Continue from what is actually on the timeline. Never report a finished edit when only generated clips exist.
12. After all drops, re-read the timeline and confirm the order and that no clip is from an earlier drama (right-click → **Delete** to remove a wrong clip). Click track 1's **Auto Align Clips** (`+|+`) to pack the clips together from 0:00.

### 7c. Trim with handles (required; protect the dialogue)

Trimming removes dead air without clipping speech. **Do not cut dialogue to hit an exact total runtime.** The target length is approximate; a few seconds over is better than a clipped word.

**Handles:** start each dialogue clip about **0.4–0.6 s before** the first mouth movement or speech; end about **0.8–1.2 s after** the mouth closes or last speech, up to **1.5 s** when a reaction is landing. Keep the kept duration at or above the Section 2b floor for the line. For action shots, cut in as the motion starts and out as the changed state lands and reads; do not keep frozen padding.

**If audio is unverified** (you cannot hear playback, or mouth movement is unclear), trim conservatively, often **tail-only**: do not trim more than **0.5 s from the head** or **0.5 s from the tail** unless that stretch is clearly frozen/inactive, and if mouth movement is unclear keep the full clip or at least **90%** of it. Use the waveform if one is visible. Record that trims are conservative and audio is pending; the human listen at Section 7d is the final audio check. If the user reports clipped dialogue at the timeline gate, extend the tail back first and recheck before regenerating that shot.

**Set up the scale first:** click **Zoom in** 1 or 2 times so each clip is wide enough to drag precisely. Each Zoom in doubles the scale, so **measure it**: read one clip's width in pixels and divide by its player duration (remember a nominal 5 s clip may measure about 4.7–5 s on the timeline). Write that number down as **P** px per second; 0.1 s = P ÷ 10 px. Measure again if you change the zoom. Each **Step forward/backward** press moves the playhead about 0.1 s. You can also click the ruler to jump the playhead, or focus the playhead handle and press Arrow Left/Right (1 px per press).

**Procedure, clip by clip from S01** (Method A, Cut + Delete, is the most reliable):
1. Click the ruler at the clip's start, then press **Play** or **Step forward** while watching the preview (and waveform, if visible). Find the first mouth movement/speech, then set the cut point 0.4–0.6 s before it.
2. Put the playhead exactly there (Step forward/backward to fine-tune) and click **Cut** (scissors). The clip splits at the playhead.
3. Right-click the small piece on the LEFT of the cut → **Delete**.
4. Step forward to where the mouth closes/last speech ends, then add the 0.8–1.2 s tail (up to 1.5 s for a landing reaction). Click **Cut**.
5. Right-click the piece on the RIGHT of the cut → **Delete**.
6. Click track 1's **Auto Align Clips** to close the gaps.
7. Record head/tail trim and kept duration for the take in the ledger. Move to the next clip; its start position changed after Auto Align, so re-read the timeline first.

**Method B (edge drag, faster when you know the amounts):** drag the clip's RIGHT edge left by the tail amount (seconds × P; e.g. at P = 80, 1.0 s = 80 px), then drag its LEFT edge right by the head amount. Click **Auto Align Clips** again after trimming. Re-read the clip's width after each drag to confirm it changed by the expected amount (new width ÷ P = new length). The conservative limits above apply to both methods.

**Close every gap:** after trimming all clips, click **Auto Align Clips** once more. Then click the ruler at 0:00 and play/scrub the whole timeline once visually. There must be NO black frames, NO empty space between clips, NO frozen holds, and the story beats must read in order with the final changed state visible. If you see a gap or frozen hold, cut it, delete it and Auto Align again, within the conservative limits. Note the approximate total runtime from the timeline. Trimming creates a new project/export version in the ledger, not new takes.

### 7d. Human timeline gate (before export)

Pause here. The human ear is the final audio check, and the human is the final identity judge. Post a compact gate request: project name, selected takes, approximate runtime, the separate statuses so far (visually checked / caption-clean / audio pending), any repairs or known flaws, and ask the human to watch and listen to the whole timeline in the open tab and reply with approval or the shots that fail. Their checklist: story gate (setup, stakes, twist/decision, visible payoff), identity (skin tone, age, hair, wardrobe), voice continuity and exact dialogue, lip sync and unclipped words, captions or readable writing, prop scale and continuity, trim handles and gaps.

- **Approved** → audio-checked and identity-approved; save and export (Section 7e).
- **A shot fails** → repair or regenerate only the affected shot(s) as new takes by the relevant ladder/caps, re-check text/identity/prop, rebuild that timeline section, re-trim as a new project/export version, and bring the changed section (or the whole timeline, if voice or story changed) back to the human. If an early chained clip is regenerated, downstream chained shots may need re-chaining from its new end frame, each with new takes.
- **Story fails at the gate** → do not export as finished. Options at the human gate: add or replace a payoff shot (new take, credits recorded), re-order/re-trim only if the beats are truly present, or save and report the production as incomplete/story gate failed.
- **User explicitly says export without listening** → export, but report **audio pending** in the checkpoint and final delivery; do not mark audio-checked or fully finished.
- **Human unavailable and the session must end** → save the project, post the checkpoint and resume block with next action “human timeline gate”, and do not export as finished without an explicit instruction to do so.

### 7e. Save and export

1. Click **Save** (top bar). Because the project was started with **New** (Section 7a step 2), the first Save opens the **Save project** dialog with a **Project name:** field: type `[Title] – Mini Drama` and click **Save**. Use **Save Project As** (the arrow next to Save) only if the arrow is visible and a name must change; it may be hidden at narrow widths. Do not rename the final export away from the project/take record; record project/export versions in the ledger. If plain **Save** saves without asking for a name, the editor still held an earlier project (Section 9). Record the project name in the ledger.
2. Click the orange **Export Video** button (top bar). If a **Progress 1/1** box opens instead (an earlier export is still running, with **Stop** and **Close**), click **Close**, never **Stop**, wait about 30 seconds, then click **Export Video** again. The export dialog has **File name** (prefilled with the project name; keep it), **Quality**, **Resolution** and **Format**. Check they read **High** / **FullHD** / **MP4** and fix any that differ, then click **Create** (there is no "Export" button).
3. The export goes into a server queue: the toast reads "Your movie creation is currently number N in the queue." Mark it `export queued` in the ledger and post a checkpoint. Exports took about 2 to 3 minutes in earlier live checks; queue time varies.
4. Open **My Videos** (top bar; a dialog inside the editor with Play, Download and Delete per row; never click **Delete**) and check every 30–60 s until the export is listed. The listing may show format, size, timestamp and hosting-removal information, but may not show dimensions, duration or a download URL. Record only what is actually shown: export metadata is **partly verified** unless dimensions/duration/download are separately checked on screen. VideoExpress hosts exports for up to 50 days. If the export is still queued when the session must end, report it as queued with its project name. Re-export only after confirming a failure, or after gate-approved changes: **Open** (≡ menu) → the project → **Export Video** → **Create**, recorded as a new export version.

## 8. FINAL DELIVERY (your last message)

Report status in separate parts, never as one blended claim:
- **Pipeline complete** — every planned shot submitted/rendered or honestly marked failed/blocked, timeline built, saved, export queued or listed.
- **Story gate** — passed on the timeline, failed, or not yet judged by the human.
- **Visually checked** — agent scrubbed start/middle/end for identity, prop scale, continuity and gaps.
- **Caption-clean** — every spoken clip text-checked (and repaired by the ladder where needed) with no burned-in captions or readable writing found.
- **Audio-checked** — the human listened to the whole timeline at Section 7d (voice, exact dialogue, lip sync, unclipped words). Otherwise: **audio pending**.
- **Export metadata verified** — dimensions/duration/download actually seen on screen; otherwise **partly verified** with what the My Videos listing did show.

Do not call the video fully finished if any part is unverified, the story gate failed, or audio is pending. Report the real state: **exported** (listed in My Videos, with download only if seen), **queued**, **saved project only / awaiting timeline gate**, **incomplete** (shots or story missing), or **blocked** (and why).

> ✅ **[Title]** — [status] · ~[duration seen] s, [style], 9:16 project
> **Download:** [only if a download link/control was actually seen] (VideoExpress hosts exports for up to 50 days)
> **Project:** saved as "[project name]" in VideoExpress · export [queued/listed; format/size/timestamp if shown; metadata verified/partly verified]
> **Selected takes:** [LK-S01-01, LK-S02-03, …] · **Repairs:** [source → new, with repair time/cost if shown, or none]
> **Checks:** story gate [passed/failed/pending] · visually checked [yes/no] · caption-clean [yes/no] · audio [checked by human listen / pending]
> **Trim:** [handles verified at gate / conservative trims, audio pending] · no gaps
> [Only if the user elected export: **Thumbnail frame:** take ID and timestamp paused for user Copy image]
> [Only if something went wrong: one line, e.g. "S09 failed twice and was dropped; the story gate still passes."]

Report only what you actually saw on screen: never write a download link, duration, dimension or shot count you did not see. If export was done on the user's explicit instruction without a listen, say **audio pending** in the delivery itself, not as a footnote. If anything is unfinished, add the resume block (Section 2d).

**Thumbnail frame and prompt handoff**
- Do this only if the user elects to export the video. It is the last task in the workflow, after export, and part of the final delivery message in this section. If the user does not elect to export, or says to skip the thumbnail, do not do this step.
- A candidate frame may be noted during final review, but the copy action and prompt handoff happen last.
- For a mini drama, select one good clean frame from a selected clip showing the chosen outfit and the setting, such as office, bedroom, or kitchen, clear and waist-up by default. When the scene calls for it, use a natural standing or walking frame outdoors, such as a park, or a sitting frame, such as a coffee shop, instead of forcing waist-up.
- For Seraphyne Insights, select a clear waist-up or chest-up frame with direct eye contact, the chosen outfit and background visible, a natural mouth position, and room for poster text.
- Avoid captions, readable text, motion blur, and awkward mid-blink or mid-word faces. Faces must be unobstructed, and the emotion should match the approved hook text.
- Pause the editor or player on that frame and name the source take and time in the final delivery report.
- The automated producer cannot copy the frame to the user's clipboard. The browser native right-click menu, with Save image as, Copy image, and Inspect, is outside page automation. Direct click, blind offset click, and keyboard navigation were tested on 2026-12-20 and failed, and there is no clipboard-only permission to grant. Do not retry those routes and do not claim the frame is on the user's clipboard.
- The user right-clicks the paused frame, chooses Copy image, then uses Ctrl+V to paste it into a thumbnail tool or chat. Warn the user to paste the image before copying anything else, because copying the prompt text first will overwrite the copied image.
- After the frame is paused and named, provide the thumbnail prompt in the final delivery message, below the status report, for the user to copy and paste into the thumbnail tool. Use the approved hook text exactly. Template: Use the pasted image as the reference for identity, outfit, and setting. Create a vertical 9:16 poster thumbnail. Keep the same person or people and do not change faces. Add only this exact text: "[HOOK TEXT]". Make the text large, bold, and readable on a phone without covering faces. No extra text, people, or watermark. For Seraphyne Insights, add direct eye contact and gold and white lettering.
- This browser frame grab is separate from the in-app routes, My AI Videos Save Last Frame for chaining and editor Save current frame. Do not substitute those routes for the thumbnail handoff without user approval.

## 9. IF SOMETHING GOES WRONG (fix it and keep going)

| Situation | What to do |
|---|---|
| A click or locator times out | Re-read the page. If the change already happened, move on. If not, try once more by visible text, by role or by coordinates. |
| Element not found | Scroll the dialog (mouse wheel over it), zoom out, or search the page for the visible label text. The "Create Video" button is often below the fold. |
| Checkbox toggled the wrong thing, or settings reset | Re-read the page; element references go stale after every change. Set every field again (Section 3/5) and continue. Always re-verify gallery OFF before Create Video. |
| Public gallery is checked anywhere | Uncheck it before proceeding. Never submit with it checked, on any route or tool. |
| Slider won't take a value | Click the slider handle, then press Arrow Left/Right and read the shown value after each press. |
| Portrait came back waist-up, not mid-chest | Not a defect by itself. Accept it if face, hair and wardrobe are clear and legs/feet are out. Regenerate only for real framing problems or a hard identity-gate failure (Section 4). |
| Portrait or start image has wrong skin tone, age, hair or wardrobe | Hard identity-gate failure: do not accept it as a reference/selected take. Fix the prompt cause, generate the next take, record source → new. After one corrective round, use the fallback or the human gate rather than looping spend. |
| No checkmark on a selected image | Selection proof is border/highlight plus Create Video enabled; a checkmark may or may not appear. Judge by that proof, not by the checkmark. |
| Picker portraits all share one caption, or slots look swapped | Identify portraits by look, verify Reference Photo / Reference Photo 2 slot order against the storyboard, and correct with the trash icon on the thumbnail before submitting. |
| Close-up start image comes out full-body | The Image Prompt used the full identity line (trousers, boots) or lacked close framing. Use the upper-body line and click **Create Image** once more as the next take; update the video prompt tag. |
| **Warning** box after clicking **Vertical 9:16** ("Your video will be created in the original aspect ratio of your image...") | A wide start image is still selected. Click **Close**, make new images with **Create Image** and select one (border/highlight, Create Video enabled) before **Create Video**. |
| Chained clip drifts in identity, or end frame lacks faces/anchors | Stop chaining that transition: change method after the first failure if anchors are missing, at most two chaining failures, then fresh start. Record failed takes and reasons (Section 5a). |
| Prop is the wrong scale, holder, or vanishes at the end | Prop-gate failure. Regenerate with the prop bible wording (one prop, scale/hand relationship, holder start/end, end-state visibility) as the next take; do not use a prop-only end frame as a chaining source. |
| Video failed or won't render | Regenerate that shot as the next take, maximum 2 render attempts. Drop it only if the story gate still passes; otherwise human gate / incomplete. |
| "Up to 5 AI videos in parallel" | Nothing was created. Wait for a running job to finish (60 s, then 2 min, then 4 min) and click Create Video once more. After four tries with no progress, mark the shot `blocked` in the ledger, post a checkpoint and edit what has rendered. |
| No toast, unlabelled toast, timeout, or unsure whether Create Video registered | Don't click again yet. Check **My AI Videos** by take tag, generation ID, time and thumbnail, and check the ledger. Resubmit only if nothing was created. |
| Library tooltip duration disagrees with the clip | Trust the player duration. A timeline clip from a 5 s generation may measure about 4.7–5 s. |
| A dialogue clip has burned-in captions or readable writing | Follow the Section 7a ladder: **Fix Video → Fix Subtitles** once, review fully, accept only if text is gone and alteration is minor softness/smoothing; **Redesign** once only if captions remain or the artifact is localized, with a materially changed prompt; skip Redesign and regenerate if face, voice, dialogue or story action is damaged. Record source → new take, time/cost if shown, duration change and alteration type. Audio stays pending until the human listens. |
| Voice changes between clips, or dialogue is wrong/clipped | This is judged at the human timeline gate. Regenerate the affected shot(s) as new takes (fixed voice phrase exact, emotion adjusted), re-check, and return the changed section to the human. Descriptors cannot guarantee the same voice. |
| Story feels like a tease, or payoff is missing on the timeline | Story gate failed: do not export as finished. Add/replace a payoff shot only with human-gate agreement on credits, or save and report incomplete (Section 7d). |
| Picker shows "Empty." or closes | Click **Back** and single-click the folder again (a double-click can close the picker). |
| Library not updating | Leave the My AI Videos folder and re-enter it. |
| Deleted the wrong piece, or a whole track vanished | Click **Undo** in the timeline toolbar right away, then redo the step. |
| Gaps between clips after trimming | Click the track's **Auto Align Clips** (`+\|+`). |
| Delete key does nothing on a clip | Expected. Right-click the timeline clip → **Delete**. |
| Mouth movement unclear, or you cannot hear playback | Trim conservatively (often tail-only; max 0.5 s head / 0.5 s tail unless clearly frozen; keep full clip or at least 90% if unclear). Use the waveform if visible. Mark audio pending for the human gate. |
| Dialogue clipped at a clip end, or a word is cut off at the timeline gate | Extend the tail back first, recheck that clip, and only regenerate as a new take if the dialogue is still clipped after the tail is restored. Do not trim dialogue to hit an exact total. |
| Login page or verification step | Update the ledger, then ask the user to take over the browser: "Please take over the browser, sign in to VideoExpress (and finish any verification), then hand control back and reply 'done'." A cloud browser has its own session, so they may need to sign in inside it even if they are signed in elsewhere. When control returns, re-read the page and continue exactly where you stopped. Never ask for passwords or codes in chat. |
| Terms of Service dialog (first use), or a Consistent Character disclaimer | Never accept these yourself. Say: "VideoExpress is showing a one-time Terms screen. Please take over the browser, read and accept it yourself, then hand control back and reply 'done'." Re-read the page after control returns, then continue. |
| Your platform or VideoExpress asks for a confirmation, security check or takeover | Respect it. Pause only that action, tell the user in one line what is needed, and resume from the latest checkpoint once it is done. Routine steps inside the plan need no approval. Never accept legal terms, buy credits, upgrade, change billing or turn on public sharing for the user. |
| Out of credits / upgrade / payment screen | Don't buy anything and don't click it. Close the dialog with the top-right **X** and stop generating. Let pending renders finish and update the ledger with selected takes and separate statuses. If the rendered shots still pass the story gate, assemble, save, and take them to the timeline gate, saying which shots are missing; otherwise save what exists and report **incomplete**: "VideoExpress needs more credits to continue. Top up in the open tab and reply 'done'." On "done", reuse every clip of this production already in My AI Videos and generate only the missing shots as new takes. |
| Repair would exceed the ladder/caps, or cost/time is shown | Record the time and cost exactly as shown. Pause at the human gate with options instead of spending further on your own. |
| **Export Video** opens a **Progress 1/1** box (Stop / Close) instead of the export dialog | An earlier export is still running. Click **Close**, never **Stop** (Stop kills that export), wait about 30 seconds, then click **Export Video** again. |
| My Videos listing lacks dimensions, duration or a download URL | Record what it does show (format, size, timestamp, hosting removal) and mark export metadata partly verified. Do not invent the missing values. |
| **New** or **Open** not in the top bar | At narrower widths they are in the ≡ menu at the top right. Click only **New** or **Open** there. If a completion toast covers the menu, wait about 10 seconds for it to go or close it. |
| Plain **Save** saves without asking for a project name on what should be a new project | The editor still held an earlier project, and Save overwrote it with this drama's clips. If the Save arrow is visible, use **Save Project As** with this drama's name now; otherwise click **New**, click **Vertical 9:16** and rebuild from Section 7a. Tell the user in one line which earlier project was changed. |
| The browser editor can't be operated (drag, cut or trim keeps failing) | Save the project, post the ordered selected-take list and trim plan, and ask the user to take over the browser for that editor step, then hand control back. Continue from the timeline you find. Never report a finished edit when only clips exist. |
| An export is still queued when the session must end | Mark it `queued` in the ledger, report it as queued with its project name, and say it will appear in **My Videos**. Give the resume block. Re-export only after confirming the export failed. |
| Interrupted, context summarised, or resuming in a new chat | Read the latest checkpoint or resume block and the playbook section for the next step (reload the matching part if needed). Reconcile the ledger against **My AI Videos**, **Open** (saved projects) and **My Videos**, then resume from the first unfinished action. Never regenerate a shot that is finished or still rendering. |
| "Browser-control session exited unexpectedly" | Start a NEW browser session (don't use a terminal or local process), open https://app.videoexpress.ai/, and resume at the next unfinished step. Finished clips are safe in My AI Videos. If it happens twice in ChatGPT, show the Full access NOTE from Section 1 and wait for "done". |
| "Process launcher failed" / "process security error" / "file read is failing" | In ChatGPT this almost always means **Full access** isn't selected for this chat. Show the user the Full access NOTE from Section 1, wait for "done", then start a new browser session and continue. Never try to fix it with code or a terminal. |
| Browser tab crashed or handle went stale | Open https://app.videoexpress.ai/ again (or switch to the existing tab). Finished clips are safe in My AI Videos, so resume at the next unfinished step. |
| Extension/debugging banner visible | Privacy concern: keep browser work to the needed VideoExpress/playbook/reference tabs, do not open unrelated content, and continue. Mention it only if it blocks or exposes something. |
| Your browser tool will not start at all | Retry it once. In ChatGPT, show the Full access NOTE from Section 1 and wait for "done". If your environment offers a different browser tool (built-in browser, cloud browser, connected Chrome), use that. Do not try to fix it with code or a terminal. If no browser tool works even with Full access on, reply with one line: "My browser tool didn't start, which is an issue with this chat's environment, not VideoExpress. Restart the app and start a new chat with Full access on and a browser it can operate, and I'll go straight to production." Before stopping, give the user the script and all prompts so nothing is lost. |
| You feel the urge to audit, verify a model name, estimate cost or ask for creative approval beyond the script gate | Don't. Go to the next production step. Recording repair time/cost the app shows, and pausing at the script gate and the human timeline gate, are production steps, not audits. |

Your goal is a story-complete, saved and exported 9:16 mini drama whose checks are honestly reported: visually checked, caption-clean, audio-checked by a human listen, and export metadata verified or plainly marked partly verified. Plans, audits and reports are not the goal.

END OF PLAYBOOK — Realistic Mini Dramas — v1.4.0 — Sections 0–9 complete.

---

END OF PART 4 OF 4 — Realistic Mini Dramas — v1.4.0
