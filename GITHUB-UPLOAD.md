# Updating the repo to v1.3.0 on GitHub (no terminal needed)

Repo: https://github.com/jefferygeibel-source/realistic-mini-dramas

This page is for updating the existing repo from **v1.2.0 to v1.3.0** using the GitHub website. You do not need a terminal, and you do not need to delete anything first. Uploading a file with the same name and in the same place replaces the older version, and the older version stays in the repo's history if you ever need to roll back.

Before you start, you need:

- the unzipped v1.3.0 `realistic-mini-dramas/` folder on your computer, and
- to be signed in to GitHub with the account that owns the repo.

## (a) What the updated repo should contain

```text
realistic-mini-dramas/
├── README.md               ← start here (how to use in ChatGPT / Claude / Muse)
├── CHATGPT_SETUP.md        ← ChatGPT: Full access, routes, Project loader, where each prompt goes
├── MUSE_PROMPT.md          ← Muse: the copy-paste prompt, with TEST and FULL modes
├── SYSTEM_PROMPT.md        ← the short copy-paste prompt (loads PLAYBOOK.md from GitHub)
├── PLAYBOOK.md             ← the full instructions the AI reads from GitHub (ends with the END OF PLAYBOOK marker)
├── PROMPT_COMPACT.md       ← shortened playbook, a backup when GitHub is unreachable
├── AGENTS.md               ← tells Codex: run nothing, browser only
├── CLAUDE.md               ← tells Claude Code: run nothing, browser only
├── CHANGELOG.md            ← v1.3.0 entry at the top, older history below it
├── GITHUB_UPLOAD.md        ← this file
├── .gitignore              ← keep the one already in the repo (see below)
├── assets/                 ← keep this (see below)
│   └── thumbnail/
│       ├── thumbnail-1200x630.png
│       ├── thumbnail-animated.gif
│       ├── thumbnail-animated.mp4
│       └── thumbnail.html
├── docs/
│   ├── community-entry.md  ← paste into the DualUp community page
│   ├── test-runs.md        ← live Run 1–4 notes behind the v1.3.0 changes
│   └── troubleshooting.md  ← why the old version failed + fixes
├── examples/               ← example dramas (all files in the folder)
├── playbook/               ← PLAYBOOK.md split into four parts, for when the full file is cut off
│   ├── part-1-rules-intake-script.md
│   ├── part-2-style-and-character.md
│   ├── part-3-shots-and-prompts.md
│   └── part-4-edit-deliver-troubleshoot.md
└── skills/
    └── realistic-mini-dramas/
        ├── SKILL.md
        └── references/
            ├── videoexpress-ui-map.md   ← exact VideoExpress controls
            └── fast-pacing-and-trim.md  ← pacing + trimming
```

If this tree and the unzipped v1.3.0 folder ever differ, the unzipped folder is the source of truth.

## (b) What not to delete

For this update, **do not delete anything first** — not the repo, and not individual files. In particular:

- **Do not delete `assets/`.** It holds the thumbnail files. If the v1.3.0 folder you upload includes `assets/`, uploading it simply overwrites the same files. If your upload does not include `assets/`, leave the copy already on GitHub exactly as it is.
- **Do not delete `.gitignore`.** Its name starts with a dot, so it can be hidden on your computer and easy to miss when you drag files in. If it is not part of your upload, that is fine: leave the copy already on GitHub in place.
- If a file is in the repo but not in the v1.3.0 folder, leave it alone for this update rather than guessing that it should be removed.

`.gitignore` may be hidden in Finder on a Mac. Press **Cmd+Shift+.** to show hidden files if you want to check whether it is in the folder before dragging.

## (c) Upload and overwrite using the GitHub website

1. Open https://github.com/jefferygeibel-source/realistic-mini-dramas and make sure you are on the repo's home page, where you can see the list of files (`README.md`, `PLAYBOOK.md`, and so on).
2. Click **Add file → Upload files**.
3. Open the unzipped v1.3.0 `realistic-mini-dramas/` folder on your computer. Select **everything inside it** — the files such as `README.md`, `MUSE_PROMPT.md`, `PLAYBOOK.md`, and `CHANGELOG.md`, and the `docs`, `examples`, `playbook`, and `skills` folders (plus `assets` if it is in your folder) — and drag all of it into the GitHub upload area.
   - Drag the **contents** of the folder, not the outer `realistic-mini-dramas` folder itself. Dragging the outer folder would put a second `realistic-mini-dramas/` folder inside the repo, and the files would end up in the wrong place.
   - GitHub keeps the folder structure, so `docs/test-runs.md` stays in `docs/`, the four playbook parts stay in `playbook/`, and so on.
4. Wait until every file has finished uploading. If GitHub says some files already exist and will be replaced, that is expected — replacing the v1.2.0 files is the point of this update. Quickly scan the list of files waiting to be committed and check that `MUSE_PROMPT.md` and `docs/test-runs.md` are in it.
5. In the commit message box, use this message:

   ```text
   v1.3.0: live Runs 1-4 story, pacing, caption and identity updates, Muse route
   ```

6. Click **Commit changes**.
7. When GitHub takes you back to the repo home page, compare what you see with the tree in section (a). In particular, check that `MUSE_PROMPT.md` is at the top level, that `docs/` contains `test-runs.md`, that `playbook/` contains all four part files, and that `assets/` and `.gitignore` are still there.

If something is missing, do not start over and do not delete anything. Just repeat steps 2–6 dragging in only the missing file or folder, using the same commit message. If you accidentally created a `realistic-mini-dramas/` folder inside the repo, upload the contents again in the right place first, check the checks in section (d) pass, and only then remove the stray inner folder.

**Optional tag:** after the checks below pass, you can mark the release with **Releases → Draft a new release → Choose a tag →** type `v1.3.0` → **Create new tag** → title `v1.3.0` → **Publish release**. This is optional; the update works without it.

**Terminal (optional, and only if you already use one):** the website steps above are the complete method. If you already have a local clone and already know your way around git, you may copy the v1.3.0 files over it and commit and push instead — but do not install or learn a terminal just for this update.

## (d) Check that the update really landed

Do these checks after committing, because the prompts load the playbook straight from GitHub:

1. **Raw playbook.** Open https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/PLAYBOOK.md and scroll to the very end. The last line should be the end marker for this version:

   ```text
   END OF PLAYBOOK — Realistic Mini Dramas — v1.3.0 — Sections 0–9 complete.
   ```

   If the marker still shows the previous version, the new `PLAYBOOK.md` has not landed at the top level of the repo yet — check that it is not sitting inside an extra folder, then upload it again as in section (c).
2. **The four playbook parts.** Open each of these and check that it loads as text rather than showing a “404: Not Found” page:
   - https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/playbook/part-1-rules-intake-script.md
   - https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/playbook/part-2-style-and-character.md
   - https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/playbook/part-3-shots-and-prompts.md
   - https://raw.githubusercontent.com/jefferygeibel-source/realistic-mini-dramas/main/playbook/part-4-edit-deliver-troubleshoot.md
3. **New files.** Back on the repo home page, open `MUSE_PROMPT.md` and `docs/test-runs.md` to confirm both are there, and open `CHANGELOG.md` to confirm the **1.3.0 (2026-12-19)** entry is at the top.
4. **Links.** Spot-check `README.md` and the prompt files: links to this repo should point to `jefferygeibel-source/realistic-mini-dramas`, matching the repo address at the top of this page.

If a raw page still shows the old version straight after committing, wait a moment and refresh the page before uploading anything again.

## (e) Update the DualUp community page

Page: https://community.dualup.com/@videoexpress/workflows/realistic-mini-dramas-workflow

1. Open the workflow's edit view.
2. Replace the page content with **`docs/community-entry.md`** from the updated repo, including the full system prompt in its code block.
3. Set **Version** to `1.3.0`.
4. Update the short description and tags from the top of `docs/community-entry.md`.
5. Keep the same thumbnail (`assets/thumbnail/thumbnail-1200x630.png`).
6. Save or publish, then open the public page once to check the version shown is 1.3.0.

## (f) Rolling back

The v1.2.0 version is still in the repo's history, so updating does not destroy it. On GitHub, open **Commits**, find the commit just before the v1.3.0 commit, and use **Browse files** to see or download the repo exactly as it was. If you ever need to go back, re-uploading those older files with the same **Add file → Upload files** steps puts the old version back in place as a new commit — nothing in the history is erased either way. Remember to set the DualUp community page version back to match if you do roll back.
