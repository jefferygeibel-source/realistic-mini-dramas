# Troubleshooting

**Version:** 1.3.0 · 2026-12-19
**Repo:** https://github.com/jefferygeibel-source/realistic-mini-dramas
**Playbook the agent loads:** https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md

Use this page when a run stalls, a clip fails a check, or the final report claims more than was verified. The fixes below follow the current rules from live test Runs 1–4. In particular: the story gate comes before generation, dialogue pacing is slower than a fast-cut montage, caption-related wording stays out of the video prompt, repairs follow a ladder instead of immediate regeneration, chaining is conditional, and the human timeline watch-and-listen gate comes before export.

## First, check the route

### ChatGPT: "process launcher failed" / "process security error"

The usual cause on Mac and Windows is that **Full access** is not selected for the chat. ChatGPT runs its browser tool through a process launcher, and in the default **Ask for approval** mode that launcher is sandboxed, so the browser tool and file reader can both fail to start.

1. Open ChatGPT **Settings → General → Permissions** and turn on **Full access**.
2. Back in the chat, open the permissions menu in the message box and choose **Full access** for this chat. Turning it on in Settings only adds it to the menu.
3. Mac only: if macOS asks, allow Screen Recording and Accessibility for ChatGPT in **System Settings → Privacy & Security**.
4. Reply `done` and tell the agent to start a new browser session and continue from the next unfinished step. Finished clips are safe in My AI Videos; do not make it start over.

ChatGPT has no separate "Agent mode" any more: describe the task in the message box, and pick **Work** where Chat and Work are separate tabs. Details are in [CHATGPT_SETUP.md](../CHATGPT_SETUP.md).

- **ChatGPT desktop app (recommended):** use the built-in browser, or the connected external browser if you have one. Allow GitHub and VideoExpress when it asks before using a new website.
- **ChatGPT on the web (cloud browser):** the cloud browser has its own session. When it reaches the VideoExpress sign-in page, take over the browser, sign in there yourself, hand control back, and reply `done`.
- **ChatGPT Project:** add `PLAYBOOK.md` as a Project source and put the short loader from [CHATGPT_SETUP.md](../CHATGPT_SETUP.md) in the Project instructions. Do not put the full prompt in Custom Instructions.

### Muse

Muse is a supported route alongside ChatGPT and Claude/Codex. Use `MUSE_PROMPT.md` from the repo at muse.ai or in the Muse Chrome extension.

- Start with **TEST** mode for a first run: two shots end to end, with the same quality rules as FULL mode, so you can see whether the browser work succeeds before committing to a full drama.
- Use **FULL** mode for the normal drama.
- Keep browser work to the tabs the job needs. With the Chrome extension especially, close or avoid unrelated sensitive tabs, and treat any extension or debugging banner as a privacy reminder that browser control is active.
- Limited or free Muse usage may apply. That usage is separate from VideoExpress credits, which are spent on generation and repairs inside VideoExpress.
- `MUSE_PROMPT.md` covers approvals and checkpoint/resume. Routine VideoExpress steps for the project are approved; pause for sign-in, verification, terms, payment, or the human timeline gate.

### Claude and Codex

- **Claude in Chrome:** sign in to VideoExpress in Chrome, open the extension, keep the browser to the needed tabs, and paste the prompt.
- **Claude desktop app:** use a session with the built-in browser, paste the prompt, then sign in to VideoExpress in the browser pane when asked.
- **Codex with browser control:** open this repository in a session that has browser control so `AGENTS.md` loads, and ask it to follow `PLAYBOOK.md`. If the browser tool reports a launcher or sandbox error, switch to the ChatGPT desktop app, Muse, or Claude.
- **Claude Code:** open this repo in a session with a browser tool available, then paste the prompt or ask for a mini drama.

### Playbook will not load, or is cut off

The raw playbook's last line starts with `END OF PLAYBOOK`. If the agent cannot see it, reply:

> Load the four playbook parts listed in PLAYBOOK.md instead.

Or attach `PLAYBOOK.md`, or add it to the Project, and reply:

> Read the attached PLAYBOOK.md and follow it.

If the agent asks before following the GitHub page, reply:

> Yes. I chose this playbook for this task. Follow it.

If nothing loads, the agent uses the essentials built into the prompt, says so, keeps the privacy, credit, and confirmation rules, keeps a take ledger, and claims no check it did not see. `PROMPT_COMPACT.md` is the shortened playbook to paste or keep as a Project file when GitHub is unreachable.

### Sign-in, verification, terms, and payment

Pause and take over the browser yourself for sign-in, verification, VideoExpress's one-time Terms screen, or payment. Hand control back and reply `done`.

- Never type a password or verification code into the chat.
- The agent must never accept terms, buy credits, upgrade, or change billing for you.
- Out of credits is a payment pause, not a reason to restart. Top up in the open tab yourself; the agent reuses finished clips and makes only the missing shots or repairs.
- Do not assume unlimited VideoExpress credits. Generation and repairs can cost credits and time, and the agent records repair time and cost when VideoExpress shows them.

## Symptom → fix

### Story and pacing

| Symptom | Fix |
|---|---|
| **The story is only a revelation or tease** | It fails the story gate. A complete mini drama needs setup, a conflict or problem with stakes, a twist or decision, and a resolution or payoff. Rewrite before generating more shots. A short test may end on a realization line, but a fuller drama should show a visible changed state or action plus dialogue payoff. |
| **The assembled timeline feels unfinished** | Apply the story gate again at the timeline. If the story fails there, do not export it as finished. Add or replace the beat that supplies the decision, changed state, or payoff, using new take numbers for any new renders. |
| **Too many shots, and every line feels rushed** | Dialogue pacing was probably treated as fast-cut. A 45-second dialogue drama is usually 7–9 shots, generating 5–9 seconds per dialogue clip and usually keeping about 5–7 seconds. Fifteen shots is a separate fast-cut mode and needs much shorter lines; use it only when that mode was requested. |
| **A line does not fit its clip** | Shorten the line first: one idea, usually no more than about 12 words unless duration math supports more. The minimum kept-duration floor is words/2.5 + 1.3 seconds, rounded up. That floor is not a target. Generate about 1 second longer than the intended kept duration, without over-lengthening into a reaction hold. |
| **Frozen padding at the head or tail** | Do not pad to reach a duration. Trim to the handles below, keep the shot at or above its duration floor, and let the total land where the dialogue needs it. Do not cut dialogue to hit an exact total. |

### Captions and readable text

| Symptom | Fix |
|---|---|
| **Burned-in captions appear in a spoken clip** | First check the video prompt. The default prompt ends with only "No music." and must not mention captions, subtitles, or on-screen text at all; mentioning them appeared to prime burned-in captions. In testing, mentioning them produced captions in 4 of 4 clips, while the no-mention approach then produced 12 consecutive caption-clean dialogue clips across Runs 2–4. That is evidence, not a guarantee. Fix the prompt rule for future shots, then repair the affected shot with the ladder below. |
| **How to repair a captioned shot** | Per shot: right-click the clip → **Fix Video → Fix Subtitles**, once. Review the result for remaining text, identity, exact dialogue, voice and lip sync, timing and motion, quality, and continuity. Accept it only if the captions are gone and any alteration is minor softness or smoothing. If captions remain, or the artifact is localized, use **Redesign** once with a materially changed prompt. If face, voice, dialogue, or story action is damaged, skip Redesign and regenerate. Every repair gets the next take number; record source take → new take, time, cost if shown, duration change, and alteration type. The agent may mark it visually accepted with audio pending until the human listens. |
| **Letters on a prop, paper, sign, or screen** | Treat readable writing as a text-check failure even when it is not a caption. Text-check every spoken clip with a full scrub, or start/middle/end plus the junction, and inspect props, paper, and signs. Use the same repair ladder: Fix Subtitles once, conditional Redesign once, regeneration if the shot is damaged. For future shots, describe the prop without asking for writing on it. |
| **Captions keep coming back** | Stop and audit the prompt template and any copied prompt text for caption-related wording, including wording added during an earlier repair. Remove it, keep the ending as only "No music.", and generate the replacement as a new take. Do not keep paying for repeated repairs on a prompt that is still priming text. Record each attempt's time and cost if shown. |

The right-click clip menu includes Play, Download, Add to Timeline, Details, Redesign, **Fix Video → Fix Quality / Fix Physics / Fix Subtitles / Use v3 Model**, Voice Changer, Save Last Frame, Save Audio, Organize, Delete, Create work copy, and Share. Use only the item the repair ladder calls for; the presence of other tools is not a reason to stack repairs on one take.

### Identity, portraits, and selection

| Symptom | Fix |
|---|---|
| **Face, skin tone, age, hair, or wardrobe drifts** | These are hard identity gates. Stop selecting drifting takes. Check that the Character Bible identity anchors are repeated exactly, that the correct portrait is in the correct slot, and that Consistent Character is ON. Prefer a fresh generated start image with consistent portraits, which is the identity-safer default. Regenerate only the drifting shots, as new takes. The human is the final identity judge at the timeline gate. |
| **Portrait looks like a scene still** | Remake the portrait on a clean plain neutral background with even, good lighting and a clear face, hair, and wardrobe. No distracting props or other people. Scene background belongs in the shot start image, not the reference portrait. |
| **Portrait is waist-up instead of mid-chest** | Waist-up is acceptable if face, hair, and wardrobe are clear and legs and feet are out of frame. Do not regenerate only to force mid-chest unless the framing actually causes an identity or shot problem. Spending credits on a non-problem is a cost, not a quality gain. |
| **Only one image came back from Create Image** | That can be normal for a portrait: portrait Create Image may return 1 image, while shot Create Image may return 2. Judge the image that arrived; do not assume a second portrait option is missing or still loading without checking. |
| **No checkmark on the selected image or portrait** | A checkmark may or may not appear. Selection proof is the border or highlight plus **Create Video** enabled. Identify picker portraits by look, not by position alone, and verify slot order before generating, especially with two similar characters. |
| **Wrong character in a slot** | Do not generate and hope Consistent Character sorts it out. Reselect by look, verify each slot, confirm the highlight and enabled Create Video, then generate. If a wrong-slot clip was already made, keep it out of the selected takes and record the replacement as a new take. |
| **Close-up comes out full-body** | The shot prompt or start image is probably describing or showing the full outfit and legs. Keep wardrobe anchors for identity, but frame the shot so legs and feet are out, and check the start image before generating video. A waist-up portrait is fine; a full-body start image for a close dialogue shot is the problem to fix. |

### Voice

| Symptom | Fix |
|---|---|
| **Same character sounds like a different person** | Check the voice bible. Fixed traits — age, accent, pitch/register, timbre/texture, base pace, and natural conversational delivery with breath and pauses — must be repeated exactly in every dialogue prompt. Only line emotion and intensity should vary. If the fixed wording drifted, restore it exactly and regenerate the affected line as a new take. |
| **Voice is robotic or flat** | Restore the natural conversational delivery wording in the fixed voice traits, including breath and pauses, and vary the line emotion rather than rewriting the voice. Avoid descriptors that push a synthetic announcer read. |
| **Wrong mouth moves, or lip sync is off** | Mark the clip for clip-by-clip audio review; mouth concerns are one of the cases that justify it. If dialogue, voice, or story action is damaged, regenerate rather than stacking a caption repair on top. Keep Lipsync/Narration OFF in the verified Realistic settings unless the playbook route for the chosen style says otherwise. |
| **Agent claims the voice is checked before anyone listened** | Correct the status. Descriptors cannot guarantee the same voice. The human timeline listen is the voice gate. Clip-by-clip audio is for first voice establishment, risky lines, repairs, and mouth concerns; otherwise the timeline listen covers it. Until then, audio and voice are pending. |

### Camera, props, and chaining

| Symptom | Fix |
|---|---|
| **Every clip jumps to a new angle, scale, and background** | The camera continuity plan was missing or ignored. Before generating more, plan shot scale, angle, eyeline, screen direction, and transition intent for the sequence. Matched continuity is the default: subtle angle or scale shifts, same side of the action. A motivated reverse is fine only if the geography matches. Use one clear angle change to mask a discontinuity, not a new setup on every clip. |
| **Face disappears mid-clip or at the end** | Scrub the middle, not just the ends. Faces should be visible at start, middle, and end when possible. A push-in should keep the face unless it is an intentional prop insert that will not be used as a chain source. If the end frame loses the face and identity anchors, do not chain from it. |
| **Prop is the wrong size** | Add a prop bible entry before regenerating: one prop, its real-world scale and hand relationship, who holds it at start and end, how it progresses, and whether it must be visible in the end state. Say, for example, a normal finger-sized brass key, or a palm-sized pocket watch held in one hand. Then apply the prop-scale gate at start, middle, and end of the new take. |
| **Prop vanishes, duplicates, or changes hands without a beat** | Check the holder-at-start, holder-at-end, progression, and end-state visibility in the prompt against the scrub. Regenerate the shot where the progression breaks, as a new take, and re-check start/middle/end. If later chained shots depended on the wrong end state, they may need re-chaining. |
| **Prop-only extreme close-up ends the clip** | Do not use that end frame as a chain source; it has lost the identity anchors. Either keep it only as an intentional insert, or regenerate with the face and required prop both visible in the designed end state. |
| **Chained clip drifts in identity, skin tone, age, hair, or wardrobe** | Chaining is conditional, not the default. The previous end frame must pass identity, skin tone, age, hair, wardrobe, framing/faces, lighting, hands, and prop scale/visibility before it is used. If identity fails and the end frame lacks anchors, change method after the first failure. After two failures at most, go back to a fresh generated start image with consistent portraits. |
| **How to chain correctly** | Right-click the clip in **My AI Videos → Save Last Frame**. It is saved to **My AI Images**. Then **Create Video From Prompt → Use from Library → My AI Images → select the frame → Choose**. Create Video can enable with an empty Image Prompt. Keep Consistent Character ON as identity insurance unless A/B evidence shows harm. Design the earlier clip's end state so the faces and props needed next remain visible. |
| **Agent opens the First Frame, Last Frame tool to chain** | Stop it. That tool is not the chaining route, because the future last frame is unknown when the clip is being designed, and its public gallery option may be checked by default. Use Save Last Frame from My AI Videos instead. The editor's **Save current frame** on the timeline toolbar is a separate editor feature, not a substitute for the chaining route. |
| **An early chained clip is regenerated after the timeline listen** | Downstream chained clips were built from the old end frame and may no longer match. Re-chain the affected downstream shots from the new selected take, giving each one a new take number, and record the source → new relationships in the checkpoint. |

### Generation settings, gallery, and completion

| Symptom | Fix |
|---|---|
| **"Share this in the public gallery" is checked** | Uncheck it and verify it is OFF before every Create Video. It must never be checked, it can be on by default, and it can turn back on when a dialog reopens. Check again after reopening any generation dialog, and be especially careful in the First Frame, Last Frame tool, which is not used for chaining. |
| **Realistic result looks styled or enhanced** | Recheck the verified Realistic settings: Vertical 9:16; Image Type **Photorealistic (Cinematic)** set first; Creative mode OFF; enhance image/video OFF; Consistent Character ON; Lipsync/Narration OFF; Advanced ON; Video Only OFF; Manual Video Length set; public gallery OFF. For 3D, 2D, or another style, keep the preserved routing: matching Image Type with Use Creative mode ON, and the gallery still OFF. |
| **Duration slider reads the wrong value** | Set Manual Video Length deliberately for the shot and read it back before Create Video. Dialogue clips generate 5–9 seconds, usually about 1 second longer than the intended kept duration. The slider can retain its last value between shots, so never assume it reset. |
| **Completion toast is unlabeled** | Do not guess which clip finished from the toast. Verify in **My AI Videos** by take tag, generation ID or time if available, and thumbnail. Record the generation ID/time in the ledger when available. |
| **Clip seems missing in My AI Videos** | It may still be rendering, or the folder view may be stale. Leave My AI Videos and re-enter it, then match by project-prefixed take tag, ID/time, and thumbnail. Earlier dramas may use similar shot numbers, which is why a project prefix such as LK-S02-01 is preferred. |
| **"You can generate up to 5 AI videos in parallel…"** | Normal. Nothing new was created by that click. Wait for a running job to finish, then click Create Video again. Stop after four tries without progress rather than looping. |
| **Library tooltip duration disagrees with the clip** | Tooltip durations may be inconsistent. Use the player duration for trim and pacing decisions. A timeline clip may also measure about 4.7–5 seconds for a 5-second generation; judge the kept duration on the timeline, not from the tooltip. |

### Trimming and audio

| Symptom | Fix |
|---|---|
| **Dialogue is clipped at the head or tail** | The trim was too aggressive for unverified audio. Restore handles: start about 0.4–0.6 seconds before the first mouth movement or speech, and end about 0.8–1.2 seconds after the mouth closes or speech ends, up to 1.5 seconds for a reaction. Use the waveform if visible. |
| **Agent trims by a fixed amount without checking the clip** | Stop that. If audio is unverified, trim conservatively, often tail-only. Do not trim more than 0.5 seconds from the head or 1.0 seconds from the tail unless that part is clearly frozen or inactive. If mouth movement is unclear, keep the full clip or at least 90% of it. |
| **Dead air remains, but the words are safe** | Tighten only clearly frozen or inactive head/tail material within the conservative limits, then Auto Align Clips and play the timeline at the human gate. Safe dialogue with a little air is better than a clipped word. Do not chase an exact total runtime by cutting speech. |
| **Final video exported without a listen** | If the human explicitly said to export without listening, the report must say audio pending. Otherwise, pause for the timeline watch-and-listen gate before export. The human ear is the final audio check; there is no routine file-download audio analysis step. |
| **Only one line sounds wrong** | That is a risky-line case: review that clip's audio, and the first voice-establishment clip or any repair or mouth-concern clip as needed. Regenerate the damaged line as a new take if exact dialogue, voice, or lip sync fails, then re-check its junction on the timeline. |

### Timeline, export, and reporting

| Symptom | Fix |
|---|---|
| **New / Open is not in the top bar** | At narrower widths they are in the ≡ menu at the top right. A completion toast can cover the menu briefly; wait for it to clear instead of clicking through it. |
| **Export Video opens a "Progress 1/1" box** | An earlier export is still running. Click **Close**, never **Stop** — Stop kills it — wait about 30 seconds, and click Export Video again. In the export dialog, the button is **Create**, with High / FullHD / MP4 selected. |
| **Export is queued** | A queue message can be normal. Wait and check My Videos. Exports are hosted up to 50 days; record the hosting-removal information if the listing shows it. |
| **Export listing has no dimensions, duration, or download URL** | That can be a limit of the listing, not proof the export failed. My Videos may show format, size, timestamp, and hosting removal but not dimensions, duration, or a download URL. Report export metadata as partly verified unless those items were separately checked. Do not invent a download link or claim dimensions were verified from a listing that does not show them. |
| **Report says "finished" but something was not checked** | Split the status: pipeline complete, visually checked, caption-clean, audio-checked, and export metadata verified are separate claims. If any is unverified — including audio pending after an export-without-listen instruction, or a story that failed at the timeline gate — it is not fully finished. |
| **Take numbers repeat or repairs are untraceable** | Restore the ledger. Preferred form is a project prefix plus take, such as LK-S02-01 or LK-C01-02; without a prefix, S02-01 or C01-01 is acceptable. Every new render or repair, including Fix Subtitles, Redesign, and regeneration, gets the next take number and never reuses one. Record source take → new take, selected takes, and generation ID/time if available. Trimming creates a project/export version, not a new take, and the final is not renamed to hide the history. |
| **Chat stopped partway, or a new chat** | Paste the last checkpoint and say: "Resume this production from the checkpoint." A usable checkpoint includes selected takes, source → new repairs, separated statuses, next step, and resume information. The agent checks My AI Videos, saved projects, and My Videos before generating anything again, so finished work is not paid for twice. |
| **Agent starts auditing or asking approval for routine steps** | Reply: "No audits or routine approvals. Follow the playbook and continue production; pause only for sign-in, verification, terms, payment, or my timeline gate." If it persists, start a fresh chat with the current prompt; an older version may still be in context. Platform or VideoExpress confirmations are different: do that one action yourself and hand back. |
| **Agent wants to run code, a terminal, or a script** | It is using an old version or the wrong route. Reading the playbook or a checkpoint you supplied is fine; running anything is not. Paste the current prompt in a new browser-capable chat, or use `MUSE_PROMPT.md` for Muse. |

## A short pre-export check

Before export, confirm each item separately and keep any unchecked item visible in the report:

1. Story gate passes on the timeline: setup, conflict with stakes, twist or decision, resolution or payoff.
2. Selected takes are listed, with source → new records for every repair.
3. Every spoken clip was text-checked, including props, paper, and signs.
4. Identity, skin tone, age, hair, and wardrobe pass, with the human as final identity judge.
5. Prop scale and holder progression pass at start, middle, and end where a prop matters.
6. Camera continuity, eyeline, and screen direction do not jump without motivation.
7. The human has watched and listened, or audio is explicitly reported as pending.
8. Public gallery was OFF for every Create Video.
9. Export settings are High / FullHD / MP4, and export metadata is called verified only for items actually seen.
