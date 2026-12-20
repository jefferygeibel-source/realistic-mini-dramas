# Realistic Mini Dramas

**Version v1.4.0 — 2026-12-19**

A browser-agent workflow for making a complete vertical 9:16 mini drama in [VideoExpress](https://app.videoexpress.ai/): story gate, clarity test, script gate approval, consistent characters, shot images, dialogue video, timeline edit, conservative trim, save, and export.

Canonical repository: https://github.com/jefferygeibel-source/realistic-mini-dramas

Full playbook (raw, no login needed):
https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md

This is a prompt package, not software to install. You give a browser-capable AI assistant a topic and style; it reads `PLAYBOOK.md` and does the production work in VideoExpress in the browser. You stay in control of sign-in, verification, Terms, payment, the script gate approval, and the final timeline listen.

> **Credits are not assumed to be unlimited.** Generation and repairs use your VideoExpress credits. The workflow is designed to avoid wasteful re-renders, and the agent should record repair time and cost when VideoExpress shows them. Check your own balance and plan before a full run; a short TEST run is the safer first step on any route that offers one.

## Quick start — pick one route

### 1. Muse

1. Open Muse at muse.ai, or open the Muse Chrome extension in Chrome.
2. Sign in to VideoExpress yourself first. Never paste a password or verification code into chat.
3. Open [`MUSE_PROMPT.md`](MUSE_PROMPT.md), copy everything between its COPY markers into Muse, and fill in Topic, Style, and Mode at the end.
4. Start with **Mode: TEST** (a short end-to-end run) before **Mode: FULL**.

`MUSE_PROMPT.md` covers TEST/FULL modes, browser-tab privacy, usage saving, approvals, and checkpoint/resume. Limited or free Muse usage may apply depending on your Muse plan; that usage is separate from VideoExpress credits. This repo makes no claim about specific Muse usage allowances.

Keep browser work to the tabs the task needs. A browser extension or debugging banner can expose more of your browsing than the task requires, so close or avoid unrelated sensitive tabs while an agent is working.

### 2. ChatGPT

1. Read [`CHATGPT_SETUP.md`](CHATGPT_SETUP.md) first — on the desktop app, **Full access** must be enabled and selected for the chat or ChatGPT's browser automation may not start.
2. Pick **Work** where Chat and Work are separate tabs, open the built-in browser (desktop) or use the cloud browser (web), and sign in to VideoExpress yourself when asked to take over.
3. Paste the short prompt from [`SYSTEM_PROMPT.md`](SYSTEM_PROMPT.md) (everything between its COPY markers). It loads the full playbook from the canonical raw link above.
4. Answer the intake question: topic and style, plus an optional reference video, a length if you do not want the default 45-60 seconds, and a Series/episode if this is a series. "Surprise me" and "give me ideas" are both acceptable answers.

A ChatGPT Project can hold `PLAYBOOK.md` as a Project source for repeat productions; see `CHATGPT_SETUP.md` for the short Project loader.

### 3. Claude / Codex

- **Claude:** use Claude in Chrome or the Claude desktop app's built-in browser, paste the short prompt from `SYSTEM_PROMPT.md`, and sign in to VideoExpress yourself. If this repository is open in the session, [`CLAUDE.md`](CLAUDE.md) points Claude at the playbook and the browser-only rules.
- **Codex:** open this repository in a Codex session that has browser control and ask: `Follow PLAYBOOK.md and make my mini drama.` [`AGENTS.md`](AGENTS.md) loads on its own and tells Codex to read the instructions and do everything in the browser, never run commands.

Whichever route you use, the agent should pause only for sign-in, verification, a Terms screen, payment, your script gate approval, or your timeline listen before export. It must never ask for your password or codes, accept terms for you, buy credits, or turn on public sharing.

## How it works

| Stage | What happens | Gate before moving on |
|---|---|---|
| 1. Intake | Topic, style, Series/episode if this is a series, optional reference and length. Defaults: Realistic, 45-60 seconds using the shortest length in that range that fits the story, one 9:16 video. | — |
| 2. Story gate | The agent writes setup, a conflict/problem with stakes, a twist or decision, and a resolution/payoff before generating anything. It also runs the clarity test: a first-time viewer can tell who wants what, what blocks them, and what changed by the end. Then it shows you the Section 2a script gate card and waits for your approval or edits before generating, unless you waived it. A revelation or tease alone is not a complete mini drama. | All four beats present, clarity test passed, and script approved or waived. A short test may end on a realization line; a fuller drama should show a visible changed state or action plus a dialogue payoff. |
| 3. Script and pacing | Dialogue clips are generated at 5–9s and usually kept at about 5–7s after trim. A 45-60s dialogue drama is usually **7-10 shots**, using the shortest length in that range that fits the story. Lines are concise, one idea each, usually no more than about 12 words unless the duration math supports more. | Minimum kept duration floor = words ÷ 2.5 + 1.3s, rounded up. The floor is a floor, not a target — do not pad with frozen frames. |
| 4. Characters | A Character Bible records identity anchors and a voice bible for each character. Portraits are made on a clean, plain, neutral background with even, good lighting and clear face, hair, and wardrobe. | Skin tone, age, hair, and wardrobe are hard identity gates; you are the final identity judge. |
| 5. Props and camera plan | Important props get a prop bible (one prop, real-world scale and hand relationship, holder at start/end, progression, end-state visibility). Camera continuity is planned before generation: shot scale, angle, eyeline, screen direction, transition intent. | Prop scale checked at start/mid/end; matched continuity is the default. |
| 6. Shot generation | Fresh generated start image plus consistent portraits is the identity-safer default. Chaining from a saved last frame is conditional (see below). Video prompts end with only **"No music."** and do not mention captions, subtitles, or on-screen text. | Public gallery verified **OFF** before every Create Video. Every spoken clip is text-checked. |
| 7. Caption check and repair | Every spoken clip is scrubbed in full, or checked at start/mid/end plus the junction, including props, paper, and signs for readable writing. | Repair ladder per shot (below); a clip is not accepted on a thumbnail glance. |
| 8. Timeline and trim | Clips are assembled in order, then trimmed conservatively around speech — never cut dialogue just to hit an exact total runtime. | Handles: start 0.4–0.6s before first mouth movement/speech; end 0.8–1.2s after the mouth closes or last speech, up to 1.5s for a reaction. If audio is unverified, trim no more than 0.5s from the head or 0.5s from the tail unless that part is clearly frozen or inactive. If any dialogue gets clipped, restore that clip's handles and trim again more conservatively. |
| 9. Human timeline gate | You listen to the assembled timeline. Your ear is the final audio check for dialogue completeness, voice consistency, and lip sync. | If the story fails here, do not export it as finished. If you explicitly say to export without listening, the result is reported as audio pending. |
| 10. Save and export | Save (named on first save), then Export **High / FullHD / MP4**. | Status is reported in separate parts (below), not as one blanket "done." |

### Pacing in plain terms

Generate each dialogue clip about 1s longer than the duration you intend to keep; do not over-lengthen it into a reaction hold. Fifteen shots is a separate fast-cut mode that needs much shorter lines — it is not the shape of a normal 45-60s dialogue drama. If audio is unverified, trim conservatively, often tail-only: do not trim more than 0.5s from the head or 0.5s from the tail unless that part is clearly frozen or inactive, and if mouth movement is unclear keep the full clip or at least 90% of it. Use the waveform if one is visible. If any dialogue gets clipped, restore that clip's handles and trim again more conservatively. Clip-by-clip audio checks are reserved for first voice establishment, risky lines, repairs, and mouth concerns; there is no routine file-download audio analysis.

### Why the video prompt never mentions captions

Mentioning captions, subtitles, or on-screen text in the video prompt appeared to prime burned-in captions in live testing (see "Live-test status" below). So the default video prompt ends with only "No music." and says nothing about text at all. That reduces the problem; it is not a guarantee, which is why every spoken clip is still checked.

Caption repair ladder, per shot:

1. Right-click the clip → **Fix Video → Fix Subtitles**, once.
2. Review the result for captions/text, identity, exact dialogue, voice and lip sync, timing/motion, quality, and continuity. Accept it only if the captions are gone and the only alteration is minor softness or smoothing.
3. **Redesign** once, and only if captions remain or the artifact is localized, with a materially changed prompt.
4. If face, voice, dialogue, or story action is damaged, skip Redesign and regenerate.

Every render or repair gets the next take number and is never reused — for example `LK-S02-01`, `LK-C01-02` with a project prefix, or `S02-01` / `C01-01` without one. The agent records source take → new take, the selected takes, and the generation ID/time if available, plus repair time, cost if shown, duration change, and alteration type. Trimming creates a project/export version, not a new take, and the final export is not renamed to fake a take history.

### Fresh start vs. chaining

A fresh generated start image with consistent portraits is the default because it protects identity. Chaining — starting the next clip from the previous clip's saved last frame — is used only when that end frame passes identity, skin tone, age, hair, wardrobe, framing/faces, lighting, hands, and prop scale/visibility. The route is: right-click the clip in **My AI Videos → Save Last Frame** (it lands in **My AI Images**), then **Create Video From Prompt → Use from Library → My AI Images → select the frame → Choose**. Create Video can enable with an empty Image Prompt in that flow, and Consistent Character stays **ON** as identity insurance unless A/B evidence shows it causing harm. Do not use the First Frame / Last Frame tool for chaining: the future last frame is unknown when you would have to supply it, and the public gallery there may be checked by default. If identity fails, change method after the first failure when the end frame lacks anchors, and allow at most two failures before returning to a fresh start. Note that if an early chained clip is regenerated after the timeline listen, downstream clips may need re-chaining with new takes.

### Verified Realistic settings

Vertical 9:16; Image Type **Photorealistic (Cinematic)** set first; Creative mode **OFF**; enhance image/video **OFF**; Consistent Character **ON**; Lipsync/Narration **OFF**; Advanced **ON**; Video Only **OFF**; Manual Video Length set deliberately; public gallery **OFF** — verified before every Create Video, never assumed. Other styles (3D, 2D, and similar) keep their existing style routing in the playbook: matching Image Type with Creative mode on.

A few interface facts that save confusion: portrait Create Image may return 1 image while shot Create Image may return 2; selection is proven by the border/highlight plus Create Video becoming enabled — a checkmark may or may not appear. Identify picker portraits by how they look and verify slot order. The completion toast may be unlabeled, so verify finished clips in My AI Videos by tag, ID, time, and thumbnail. Library tooltip durations may be inconsistent; trust the player duration. A 5s generation may appear as about 4.7–5s on the timeline. The editor's **Save current frame** exists on the timeline toolbar. The right-click clip menu includes Play, Download, Add to Timeline, Details, Redesign, Fix Video (Fix Quality / Fix Physics / Fix Subtitles / Use v3 Model), Voice Changer, Save Last Frame, Save Audio, Organize, Delete, Create work copy, and Share.

### Honest status reporting

"Finished" is reported in separate parts: pipeline complete, visually checked, caption-clean, audio-checked, and export metadata verified. If any part is unverified, the video is not called fully finished. An agent may mark a clip visually accepted while audio is still pending until you listen. Checkpoints include story gate, script gate, Series/episode and the Series Bible and continuity log if this is a series, selected takes, source → new repair history, that status separation, the next step, and enough resume information to continue in a new session.

## Files in this repo

| File | What it is |
|---|---|
| [`PLAYBOOK.md`](PLAYBOOK.md) | The full instructions (Sections 0–9) the agent follows. Also available as four part files under `playbook/` if the full page loads cut off; check for the END OF PLAYBOOK marker. |
| [`SERIES.md`](SERIES.md) | Series productions: 5-10 episode planning, Series Bible, continuity log, and per-episode script gate. |
| [`MUSE_PROMPT.md`](MUSE_PROMPT.md) | The Muse paste prompt: TEST/FULL modes, browser-tab privacy, usage saving, approvals, checkpoint/resume. |
| [`SYSTEM_PROMPT.md`](SYSTEM_PROMPT.md) | The short paste prompt for ChatGPT, Claude, and Codex routes; it loads `PLAYBOOK.md` from GitHub. |
| [`PROMPT_COMPACT.md`](PROMPT_COMPACT.md) | A compact standalone version of the workflow, as a backup when GitHub is unreachable or as a Project file. |
| [`CHATGPT_SETUP.md`](CHATGPT_SETUP.md) | ChatGPT routes, the Full access setting, the Project loader, and troubleshooting. |
| [`AGENTS.md`](AGENTS.md) | Instructions for Codex and similar repo-aware agents: browser-only, do not run anything. |
| [`CLAUDE.md`](CLAUDE.md) | The same browser-only contract for Claude sessions with this repo open. |
| [skills/realistic-mini-dramas/SKILL.md](skills/realistic-mini-dramas/SKILL.md) | Skill wrapper that points back to `PLAYBOOK.md`, with UI-map and pacing/trim references alongside it. |
| [`examples/`](examples/) | Copy-ready reference storyboards: the Realistic pack models the dialogue default; the 2D and 3D packs are labeled fast-cut mode examples. |
| [`docs/test-runs.md`](docs/test-runs.md) | Live-test run notes behind the current rules (Runs 1–4, 2026-12-19). |
| [`CHANGELOG.md`](CHANGELOG.md) | Version history. Older entries describe older rules; they are history, not current instructions. |

## Live-test status (Runs 1–4, 2026-12-19)

The current rules come from four live test runs in VideoExpress on 2026-12-19, summarized in [`docs/test-runs.md`](docs/test-runs.md):

- **Run 1 — captions primed by wording.** When the video prompt mentioned captions/subtitles, burned-in captions appeared in 4 of 4 dialogue clips.
- **No-mention screening.** With no mention of captions, subtitles, or on-screen text in the prompt, screening clips passed: 2 lines at 5s and 1 line at 7s came back caption-clean.
- **Runs 2–4 — no-mention held up.** Twelve consecutive no-mention dialogue clips were caption-clean. That is evidence, not a guarantee, so the text-check and repair ladder stay mandatory.
- **Story and pacing corrections.** Testing also drove the story gate (a reveal alone is not a drama), the 7–9 shot shape for a 45s dialogue piece, the words-based duration floor, conservative trim handles, take numbering for every repair, and the human timeline listen as the final audio gate.
- **Identity and chaining.** Fresh start images with consistent portraits proved identity-safer than chaining; chaining is now conditional on the end frame passing the identity and prop gates, with a two-failure limit before returning to a fresh start.

What is still only partly verified: export metadata. A My Videos listing may show format, size, timestamp, and hosting removal information, but not necessarily dimensions, duration, or a download URL. Treat export metadata as partly verified unless it has been separately checked, and say so in the final report.

## Credits, hosting, and privacy notes

- **VideoExpress credits:** yours, and finite unless your plan says otherwise. Repairs (Fix Subtitles, Redesign, regeneration) each create a new take and may cost credits and time; the agent records both when shown. Prefer the repair ladder over reflexive regeneration, and prefer a TEST run before committing to a full drama.
- **Assistant usage is separate.** Muse, ChatGPT, Claude, or Codex usage/plan limits apply on top of VideoExpress credits. This repo does not promise any specific allowance on any platform.
- **Hosting:** exports are hosted in My Videos for up to 50 days. Download anything you want to keep before it expires.
- **Public gallery:** must never be checked. The agent verifies it is OFF before every Create Video, including in flows where it may be checked by default.
- **Your accounts stay yours:** sign-in, verification, Terms, and payment are always done by you, in the browser, never by pasting passwords or codes into chat.
- **Browser privacy:** keep agent browser work to the needed tabs. Extension or debugging banners are a privacy concern; do not leave unrelated sensitive tabs exposed to an agent session.

## If something goes wrong

- **Captions burned into a clip:** follow the repair ladder above; do not keep regenerating the identical prompt and hoping.
- **Identity drift** (skin tone, age, hair, wardrobe): if you were chaining, return to a fresh start image with the consistent portraits. You are the final identity judge.
- **A clip's duration looks wrong in the library:** check the player duration; tooltip durations may be inconsistent.
- **The session stopped partway:** paste the last checkpoint into a new session and ask it to resume. It should check My AI Videos, saved projects, and My Videos before generating anything again, so finished takes are not re-bought.
- **ChatGPT browser errors:** see the troubleshooting table in [`CHATGPT_SETUP.md`](CHATGPT_SETUP.md) — most are the Full access setting.

---

Realistic Mini Dramas v1.4.0 (2026-12-19) · https://github.com/jefferygeibel-source/realistic-mini-dramas
