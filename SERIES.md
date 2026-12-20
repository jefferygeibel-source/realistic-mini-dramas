# Series Productions: Realistic Mini Dramas (v1.4.0, 2026-12-19)

This is the companion file to PLAYBOOK.md for a series of 5-10 episodes. Load it together with the playbook when the user asks for a series or gives a series title and episode number. Standalone productions do not need this file. All playbook rules still apply, including the story gate, clarity test, script gate, naming, checkpoint and human timeline gate.

**Where the bible and log live:** in the chat checkpoint. At the end of each episode, post the updated Series Bible and continuity log in the checkpoint so the user can paste them into the next episode session. Do not assume you can write to the repository.

## Starting or continuing a series

- New series: build the Series Bible below during Section 2 planning, show the cast and premise in the first script gate card, and record the bible in the production record before generating anything.
- Continuing series: use the Series Bible and continuity log the user pastes from the last checkpoint. If the user says this is a later episode but gives no bible or log, ask for the last checkpoint bible and log before the script gate. Do not invent continuity from memory.
- Record **Series/episode** in the ledger, checkpoint and resume block for every episode.

## Series Bible (fixed unless the user approves a change)

- Series title, premise, tone and target episode length. Default episode length is 45-60 seconds unless the user gives another length.
- Recurring cast: for each character, the exact full identity line and upper-body line from the playbook Character Bible, plus the exact fixed voice phrase. Paste those exact lines into prompts. Never paraphrase them between episodes.
- Signature wardrobe for each recurring character, and any approved wardrobe change with the episode where it changed.
- Recurring props: one prop description with real-world scale and hand relationship, who normally holds or keeps it, and where it lives between episodes.
- Recurring places: one fixed place description for each returning location, including layout, key furniture or objects, light and time-of-day default.
- Relationships at the start of the series, the running series thread, and anything that must never change.
- Permanent portraits: lock each recurring character's clean-background portrait once, before Episode 1 or before their first episode. Corrective portrait rounds for identity/framing failures happen before the lock. Record the portrait take name, image ID if shown, and how to find the tile in My AI Images. Reuse the same saved portraits as Consistent Character references in every episode. Never regenerate a locked series portrait mid-series to improve it; a replacement is a logged change I approve, with a new take number. If a portrait will not save, the playbook's existing fallback still applies.

## Continuity log (update after each episode)

After each episode, record: episode number and title, story outcome, relationship state at the end, prop holder and prop location at the end, any place or wardrobe change, the unresolved series thread carried forward, and the exact final state or payoff line. Only treat a change as series continuity after the user accepts the episode at the timeline gate. If an episode is incomplete or not accepted, mark its log entry pending.

## Episode rules

- Each episode is a complete mini drama on its own: setup, conflict or problem with stakes, twist or decision, and visible payoff. Advance the series thread by one small step. Do not end an episode on only a tease or cliffhanger.
- The clarity test applies to every episode, including later episodes: within the first two shots, a first-time viewer must be able to tell who these people are to each other, whose place this is, and what is changing or about to be lost.
- The script gate applies to every episode. Add a **Series:** line to the script gate card with the series title and episode number, then list every shot and exact dialogue line as the playbook requires.
- Reuse recurring cast, voice, prop and place lines exactly from the Series Bible. A new recurring character, prop or place is added to the bible before generation and shown in that episode script gate card.
- Track recurring prop holder and place state at the start and end of every shot, the same way the playbook tracks props inside one video.
- Wardrobe returns to the signature look at the start of the next episode unless the continuity log records an approved change.
- Naming: use the series prefix plus the episode number in take names, for example **MG-E03-S02-01**, meaning series MG, episode 3, shot 2, take 1. Never reuse take numbers inside an episode. If a portrait from an earlier episode is reused, record its exact earlier take name in the ledger.
- Checkpoints and resume blocks for a series episode include the Series Bible and continuity log, not only the current episode script.
- At the human timeline gate, the user is the final judge of identity, voice, story, prop and place consistency with earlier episodes, as well as audio.

END OF SERIES - Realistic Mini Dramas - v1.4.0
