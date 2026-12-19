# Fast Pacing and Trim

**Realistic Mini Dramas v1.3.0 — 2026-12-19**

Canonical repository: https://github.com/jefferygeibel-source/realistic-mini-dramas

Raw playbook: https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md

Pacing is where mini dramas either move or sag. This reference covers how long dialogue shots should be, how to plan a 45-second drama, how to trim without cutting speech, and how the caption check, repair ladder, and human timeline gate fit the edit. It reflects live test Runs 1–4 on 2026-12-19.

Companion files: [SKILL.md](../SKILL.md) for the full workflow and [videoexpress-ui-map.md](videoexpress-ui-map.md) for controls and menus.

## The dialogue-default pace

- Dialogue clips **generate at 5–9 seconds** and usually **keep about 5–7 seconds** after trim.
- Generate about **1 second longer** than the intended kept duration, so the trim has material to work with. Do not over-lengthen into a reaction hold; extra seconds at generation become frozen or drifting seconds at the end of the clip.
- A **45-second dialogue drama is usually 7–9 shots**. That is the default planning shape.
- Lines stay concise and to one idea, usually **no more than about 12 words** unless the duration math below supports a longer line.

### Duration floor

The minimum kept duration for a spoken line is:

```text
floor = words / 2.5 + 1.3s, rounded up
```

The 1.3s covers the natural handles around the speech. The floor is a **minimum, not a target**: a beat with a visible action, a prop reveal, or a real reaction may keep more, but never pad frozen frames just to reach a number, and never plan a kept duration below the floor.

| Words in line | Floor calculation | Minimum kept |
| --- | --- | --- |
| 4 | 1.6 + 1.3 = 2.9 | 3s |
| 5 | 2.0 + 1.3 = 3.3 | 4s |
| 6 | 2.4 + 1.3 = 3.7 | 4s |
| 7 | 2.8 + 1.3 = 4.1 | 5s |
| 8 | 3.2 + 1.3 = 4.5 | 5s |
| 10 | 4.0 + 1.3 = 5.3 | 6s |
| 12 | 4.8 + 1.3 = 6.1 | 7s |

Worked check: a 12-word line needs at least 7s kept, so generate about 8s. A 7-word line needs at least 5s kept, so generate about 6s. If a line's floor pushes the generation past 9s, shorten the line or split the idea across two shots rather than stretching one clip.

## Worked example: 45 seconds, eight dialogue shots

Story gate first: setup — a sister confronts her brother over their grandmother's pocket watch; conflict — he pawned it, and it may be gone for good; twist and decision — the money went to the hospital bill and rent, so she offers her own ring to redeem it; resolution — the watch is back in her palm, a visible changed state, with the payoff line. A revelation alone would not be enough; the recovered watch is the payoff the audience can see.

The prop is in the Prop Bible as a palm-sized pocket watch held in one hand, with the holder tracked per shot and its scale checked at start, middle, and end.

| Shot | Line | Words | Floor | Generate | Keep | Beat |
| --- | --- | --- | --- | --- | --- | --- |
| S01 | "You sold Grandma's watch before the funeral?" | 7 | 5s | 6s | 5s | Setup: accusation, watch case empty in her hand |
| S02 | "I pawned it to pay her hospital bill." | 8 | 5s | 6s | 5s | Conflict: he admits it |
| S03 | "Her name is scratched inside the case." | 7 | 5s | 7s | 6s | She opens the empty case; reaction earns the extra second |
| S04 | "I know. She told me never to sell it." | 9 | 5s | 6s | 5s | Stakes: he broke a promise, not just a sale |
| S05 | "The pawnshop closes in twenty minutes. We can still go." | 10 | 6s | 7s | 6s | Clock starts; decision forms |
| S06 | "I already spent the money on rent." | 7 | 5s | 7s | 6s | Twist: redemption is not simple; beat lands |
| S07 | "Then take my ring. We are getting it back." | 9 | 5s | 7s | 6s | Decision: ring off her finger, into his hand |
| S08 | "She kept time for us. Now we keep it." | 9 | 5s | 7s | 6s | Resolution: watch back in her palm, payoff line |
| **Total** | | | | **53s generated** | **45s kept** | |

Notes on the example:

- Every kept duration is at or above its floor, and the two 6s keeps on 5s floors are bought with a visible action or reaction, not padding.
- Generation runs about 1s over the keep on every shot, inside the 5–9s dialogue range.
- The total lands on 45s because the lines were planned to it. In a real edit, if the performances run slightly long, the drama runs slightly long — see the trim rules. The total is a planning target, never a reason to cut speech.

### Optional fast-cut mode

Fifteen shots in 45 seconds is a different mode, chosen explicitly rather than by default. At about 3s kept per shot, the floor math leaves room for roughly 4-word lines, so fast-cut means much shorter lines, more non-dialogue beats, and reactions carried by cuts instead of holds. If the story needs full spoken lines, it is not a fast-cut story; plan 7–9 shots instead. The caption check, identity gates, handles, and timeline gate apply unchanged in either mode.

## Trimming: handles, not amputation

Trimming removes dead air. It never removes dialogue, and it is never used to force an exact total runtime.

**Handles around speech:**

- Start the kept clip **0.4–0.6s before** the first mouth movement or speech.
- End it **0.8–1.2s after** the mouth closes or the last speech ends, extending to **1.5s** only when a reaction is actually playing.
- Cut frozen or inactive heads and tails, then close the gaps so the next shot starts on the beat.

**When audio is unverified, trim conservatively.** This is the normal state during assembly, because the human listen happens at the timeline gate:

- Prefer **tail-only** trims.
- Do not trim more than **0.5s from the head** or **1.0s from the tail** unless that material is clearly frozen or inactive.
- If mouth movement is unclear, keep the **full clip or at least 90%** of it.
- Use the **waveform if one is visible** in the editor to place cuts; do not download files for routine audio analysis.

**Measurement cautions:** timeline clips may measure about 4.7–5s for a 5-second generation, and the library tooltip duration may be inconsistent. Trust the player duration. Small differences between planned, generated, and timeline lengths are normal and are not a reason to re-trim speech.

Trimming creates a project/export version, not a new take. Record the version in the checkpoint; the selected take numbers do not change because an edit got tighter.

## Caption check

Every spoken clip is text-checked before it is called caption-clean: a full scrub, or start/middle/end plus the junctions with neighboring clips. Check props, paper, and signs for readable writing as well as burned-in captions.

Prevention comes first: the video prompt ends with only `No music.` and never mentions captions, subtitles, or on-screen text. The evidence from live tests: Run 1 produced captions in 4 of 4 clips when they were mentioned; a no-mention screening passed 2 lines at 5 seconds and 1 at 7 seconds; including that screening, Runs 2–4 then produced 12 consecutive caption-clean no-mention dialogue clips. Strong evidence, not a guarantee, which is why the check runs on every spoken clip regardless.

## Repair ladder

Repair a captioned or text-damaged shot per shot, in this order, and stop as soon as a step produces an acceptable take:

1. **Fix Subtitles once.** Right-click the clip in **My AI Videos** → **Fix Video → Fix Subtitles**. Review the result for captions/text, identity, exact dialogue, voice and lip sync, timing and motion, quality, and continuity. Accept only if the captions are gone and the alteration is minor softness or smoothing.
2. **Redesign once, only if** captions remain or the artifact is localized, and only with a materially changed prompt. A cosmetic rewording does not count as a new attempt worth credits.
3. **Regenerate** if the face, voice, dialogue, or story action is damaged. In that case skip Redesign entirely; repairing text on a broken performance wastes credits.

Bookkeeping for every repair:

- The result gets the **next take number**; take numbers are never reused, including for Fix Subtitles and Redesign results. Names follow the project pattern, for example `LK-S02-01` → `LK-S02-02`, or `S02-01` → `S02-02` without a prefix.
- Record **source take → new take**, the time, the **cost if shown**, any duration change, and the alteration type.
- Do not assume unlimited credits when deciding whether another repair attempt is worth it; the ladder's one-attempt limits exist partly to protect the user's credits.
- After repair, a clip may be marked **visually accepted, audio pending**. Audio is checked only when the human listens.
- Do not rename the final selected take; the log, not the name, carries the history.

## Audio checks and the human timeline gate

- The **human ear is the final audio check**, at the timeline gate before export. Voice consistency, exact dialogue, and lip sync are only confirmed there, because voice descriptors cannot guarantee the same voice across clips.
- Clip-by-clip audio attention before the gate is reserved for **first voice establishment, risky lines, repairs, and mouth concerns**. Everything else waits for the timeline listen.
- No routine file-download audio analysis.
- At the gate the human also judges identity and story. If the story fails there — no real conflict, no decision, no visible payoff — do not export as finished; report it and let the user choose the fix.
- If the user explicitly says to export without listening, export and report **audio pending**, not finished.

## Reporting the edit honestly

Keep these statuses separate in checkpoints and the final report: **pipeline complete**, **visually checked**, **caption-clean**, **audio-checked**, and **export metadata verified**. A tight trim and a clean caption check do not make a drama audio-checked, and an export listing that shows format and size but not dimensions, duration, or a download URL leaves export metadata partly verified unless separately checked. Exports are hosted for up to 50 days.

A checkpoint after assembly and trim includes the selected takes, source → new take repairs, the five statuses, the project/export version, the next step, and resume information, so another session can continue without re-deriving the edit.
