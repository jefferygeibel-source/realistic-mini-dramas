# Using this workflow in ChatGPT

**Realistic Mini Dramas v1.3.0 — 2026-12-19**
Canonical repo: https://github.com/jefferygeibel-source/realistic-mini-dramas

ChatGPT has no separate "Agent mode" any more. You describe the task in the message box; where **Chat** and **Work** are separate tabs, pick **Work** first. ChatGPT then works in a browser: the **built-in browser** of the desktop app, or its **cloud browser** on the web.

Two kinds of cost apply, and they are separate: your ChatGPT plan/usage, and your VideoExpress credits. This workflow does not assume unlimited VideoExpress credits. Generation and repairs spend them, so start with a short test if you are unsure of your balance, and expect the agent to record repair time and cost when VideoExpress shows them.

## The one setting that matters: Full access
ChatGPT's browser automation runs through a process launcher. In the default **Ask for approval** mode that launcher is sandboxed, and the browser tool can't start. You then see errors like:

> "the local process launcher failed, and the browser-control session exited unexpectedly"
> "both the file reader and the browser-control runtime failed to start with the same process security error"

Once **Full access** is on, the same prompt works. The prompt's first message tells users this before it asks for a topic, so nobody gets stuck.

### Turn it on (one time)
1. Open ChatGPT **Settings → General → Permissions** and turn on **Full access**.
2. Back in the chat, open the **permissions menu in the message box** and choose **Full access** for that chat. Turning it on in Settings only adds it to the menu; it doesn't switch an existing chat.
3. **Mac only:** when macOS asks, allow **Screen Recording** and **Accessibility** for ChatGPT (System Settings → Privacy & Security). Without them ChatGPT can see the browser but not click in it.
4. If **Full access** isn't offered, your plan or organization has turned it off. Run the workflow in Claude in Chrome, the Claude desktop app, or Muse instead (see `MUSE_PROMPT.md`).

Full access lets ChatGPT run commands and edit files without asking, so use it in a chat dedicated to this workflow, and switch back afterwards if you prefer. Keep browser work to the tabs the task needs; an extension or debugging banner is a privacy concern, so do not leave unrelated sensitive tabs exposed.

## Pick a route

### 1. ChatGPT desktop app, built-in browser (recommended)
Mac or Windows.
1. Turn on **Full access** as above, for a new chat.
2. Pick **Work** (if your app shows Chat and Work tabs). Open the **built-in browser**, go to https://app.videoexpress.ai/ and sign in there.
3. Paste the short prompt from `SYSTEM_PROMPT.md` (everything between the COPY markers) and ask ChatGPT to use the built-in browser for this task. It asks before it uses a new website: allow GitHub (to read the playbook) and VideoExpress.
4. Answer the intake question (see "What happens next" below).

### 2. ChatGPT web, cloud browser
1. Open a new chat, pick **Work** where available, paste the short prompt and ask ChatGPT to use its cloud browser.
2. The cloud browser has its own session, so you are not signed in to VideoExpress there even if you are in your own browser. When ChatGPT reaches the VideoExpress sign-in page it asks you to **take over the browser**: sign in yourself, then hand control back. Never type your password or a code into the chat.
3. Answer the intake question.

### 3. ChatGPT Project (works with route 1 or 2)
A Project keeps the full playbook next to every chat, so ChatGPT can reopen it at any stage and pick up an unfinished production.
1. Create a ChatGPT **Project**.
2. Add `PLAYBOOK.md` from this repo as a **Project source** (file).
3. Paste this short loader into the Project's **instructions**:

   ```
   You are my VideoExpress Mini Drama Producer. For each production, read PLAYBOOK.md from this Project and follow Sections 0-9; its last line is the END OF PLAYBOOK marker. Canonical repo: https://github.com/jefferygeibel-source/realistic-mini-dramas - if the Project copy and the repo ever disagree on version, say so before generating. Start with intake unless I have already given a topic and style. Do all VideoExpress work in a browser. Defaults: Realistic, about 45 seconds, one 9:16 video, usually 7-9 dialogue shots. Apply the story gate before generation (setup, conflict with stakes, twist or decision, resolution/payoff), keep lines concise, never mention captions/subtitles/on-screen text in a video prompt (end it with only "No music."), text-check every spoken clip, and keep the public gallery OFF. Post checkpoints with selected takes, repair history, and separate visual/caption/audio/export status. Pause only for sign-in, verification, Terms, payment, or my timeline listen before export. Respect platform confirmations and takeover requests, privacy (public gallery off) and my existing credits; never accept terms or buy anything for me. Resume an unfinished production from its latest checkpoint.
   ```

4. Start each production as a new chat in that Project (with Full access on the desktop app, or Work and the cloud browser on the web) and type: `Topic: … Style: …`

Projects replace custom GPTs, which OpenAI is retiring. Don't make a custom GPT for this workflow.

### 4. Codex with browser control
Open this repository in a Codex session that has browser control and ask: `Follow PLAYBOOK.md and make my mini drama.` `AGENTS.md` loads on its own and tells Codex to read the instructions and do everything in the browser, never run commands.

Other routes exist outside ChatGPT — Muse (`MUSE_PROMPT.md`, with TEST/FULL modes) and Claude (Claude in Chrome or the desktop app; `CLAUDE.md` if the repo is open). The production rules are the same on every route; only the browser and approval mechanics differ.

## Where the two prompts go

| Where | `SYSTEM_PROMPT.md` (short prompt) | `PROMPT_COMPACT.md` (compact standalone) |
|---|---|---|
| Message in an ordinary chat | Yes: paste everything between the COPY markers | Only as a backup when GitHub is unreachable. If ChatGPT turns the paste into an attachment, choose **Show in text field** where offered, or let it read the attachment |
| Project instructions | No: use the short loader above | No: it may not fit |
| Project source (file) | Not needed | Yes, as a backup reference next to `PLAYBOOK.md` |
| Custom Instructions (Settings → Personalization) | Never: too long (limit 1,500 characters on Free and Go, 5,000 on paid plans) and it would apply to every chat | Never |

## What happens next
1. ChatGPT's first message shows the Full access NOTE (desktop app) and asks for your topic and style, plus an optional reference video and length. Say "surprise me" to let it pick a story and start, or "give me ideas" to get three one-line premises to choose from.
2. ChatGPT opens the full instructions from this public GitHub repo in its browser (`https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md`, no login needed). If the page comes back cut off (no END OF PLAYBOOK line at the end), it loads the same playbook in four parts instead:
   - `https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/playbook/part-1-rules-intake-script.md` (Sections 0–2)
   - `https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/playbook/part-2-style-and-character.md` (Sections 3–4)
   - `https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/playbook/part-3-shots-and-prompts.md` (Sections 5–6)
   - `https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/playbook/part-4-edit-deliver-troubleshoot.md` (Sections 7–9)
3. Before generating, it applies the **story gate**: setup, conflict/problem with stakes, twist or decision, resolution/payoff. A revelation or tease alone is not a complete mini drama. A short test may end on a realization line; a fuller drama should show a visible changed state or action plus a dialogue payoff.
4. It plans pacing for dialogue, not for a slideshow: clips generated at 5–9s, usually kept at about 5–7s after trim, about 1s longer than the intended kept duration and no more. A 45s dialogue drama is usually 7–9 shots; fifteen shots is a separate fast-cut mode needing much shorter lines. Lines stay concise, one idea, usually no more than about 12 words unless the duration math supports it (minimum kept duration floor = words ÷ 2.5 + 1.3s, rounded up — a floor, not a target).
5. It makes the characters (Character Bible with identity anchors and a voice bible; portraits on a clean plain neutral background with clear face, hair, and wardrobe), plans important props and camera continuity, then generates every shot. A fresh generated start image plus consistent portraits is the identity-safer default; chaining from a saved last frame is used only when the end frame passes the identity, framing, hands, and prop gates. Video prompts end with only "No music." and never mention captions, subtitles, or on-screen text — mentioning them appeared to prime burned-in captions in live testing. The public gallery is verified OFF before every Create Video.
6. It text-checks every spoken clip (full scrub, or start/mid/end plus junction, including props, paper, and signs) and repairs captions by the ladder: right-click **Fix Video → Fix Subtitles** once, review identity/dialogue/voice/timing/quality, accept only if captions are gone with at most minor softness; **Redesign** once only if captions remain or the artifact is localized, with a materially changed prompt; regenerate if face, voice, dialogue, or story action is damaged. Every render or repair gets the next take number (e.g. `LK-S02-01`, `LK-C01-02`), never reused, with source → new take, time, and cost if shown recorded.
7. It assembles the timeline and trims conservatively around speech — start 0.4–0.6s before first mouth movement, end 0.8–1.2s after the mouth closes (up to 1.5s reaction) — and never cuts dialogue just to hit an exact total. If audio is unverified it trims tail-only where possible and keeps at least 90% of a clip when mouth movement is unclear.
8. **Your timeline gate:** before export, you listen to the assembled timeline. Your ear is the final check for dialogue, voice consistency, and lip sync. If the story fails at this gate, it should not be exported as finished. If you explicitly tell it to export without listening, the result is reported as audio pending.
9. It saves (named on the first save) and exports High/FullHD/MP4, then reports status in separate parts: pipeline complete, visually checked, caption-clean, audio-checked, export metadata verified. Exports are hosted in My Videos for up to 50 days; a My Videos listing may not show dimensions, duration, or a download URL, so metadata is partly verified unless separately checked.
10. Routine creative and production steps need no approval from you. ChatGPT or VideoExpress may still ask you to confirm an action or take over the browser: do that one thing, hand control back, and it carries on from its checkpoint. Pause points are only sign-in, verification, a one-time Terms screen, payment, or your timeline listen. ChatGPT never accepts terms, buys credits, upgrades, changes billing or turns on public sharing for you, and never asks for passwords or codes.
11. Checkpoints include selected takes, source → new repair history, the separated status, next step, and resume information, so a stopped session can be continued without re-buying finished clips.

## Live-test basis

These rules were synced from live test Runs 1–4 on 2026-12-19 (see `docs/test-runs.md`): captions appeared in 4/4 clips when the prompt mentioned them; no-mention screening passed 2 lines at 5s and 1 at 7s; including that screening, Runs 2–4 produced 12 consecutive caption-clean no-mention dialogue clips. That is strong evidence for the no-mention rule, not a guarantee — hence the mandatory text-check and repair ladder.

## If something goes wrong

| What ChatGPT says | Do this |
|---|---|
| "process launcher failed", "process security error", "browser-control session exited" | Full access isn't selected for this chat. Do the 3 steps above, then reply `done`. ChatGPT starts a new browser session and continues; finished clips are safe in My AI Videos. |
| "can't access the pasted prompt", "file read is failing" | Same cause, plus the file reader was blocked. Set Full access, then paste the short prompt in a new chat. |
| ChatGPT can see the browser but clicks do nothing (Mac) | Grant Screen Recording and Accessibility to ChatGPT in System Settings → Privacy & Security, then restart ChatGPT. |
| It can't reach GitHub, or the playbook comes back cut off | Reply: `Load the four playbook parts listed in PLAYBOOK.md instead.` Or attach `PLAYBOOK.md` to the chat (or add it to your Project) and reply: `Read the attached PLAYBOOK.md and follow it.` If nothing loads, it uses the essentials built into the prompt and says so. |
| It asks before following the GitHub page | Reply: `Yes. I chose this playbook for this task. Follow it.` |
| It asks to approve routine steps or run an audit | Reply: `No audits or approvals. Follow PLAYBOOK.md and keep producing.` |
| It asks you to confirm an action or take over the browser | Do that one action yourself (sign in, verify, accept the Terms), hand control back and reply: `Done. Continue from your last checkpoint.` |
| VideoExpress shows a sign-in page in the cloud browser | Take over the browser, sign in there yourself, hand control back. Never paste your password or a code into the chat. |
| A clip has burned-in captions | It should follow the repair ladder (Fix Subtitles once → review → Redesign once only if captions remain or the artifact is localized → regenerate if face/voice/dialogue/story is damaged), each step as a new take number. If it wants to loop regenerations, reply: `Follow the caption repair ladder in PLAYBOOK.md and record each take, time, and cost.` |
| Characters drift (skin tone, age, hair, wardrobe) | Reply: `Return to fresh start images with the consistent portraits.` Chaining is conditional; after at most two identity failures it must go back to fresh starts. You are the final identity judge. |
| It wants to trim hard to hit exactly 45s | Reply: `Do not cut dialogue to hit an exact total. Use the conservative trim handles and keep at least 90% where mouth movement is unclear.` |
| The chat stopped partway, or you start a new chat | Paste the last checkpoint (or the resume block it gave you) and reply: `Resume this production from the checkpoint.` It checks My AI Videos, saved projects and My Videos before it makes anything again. |
| Browser won't start even with Full access on | Restart the ChatGPT app and open a new chat with Full access selected. If it still fails, try the cloud browser route, or run the same workflow via Muse (`MUSE_PROMPT.md`) or Claude (Claude in Chrome or the Claude desktop app). |
