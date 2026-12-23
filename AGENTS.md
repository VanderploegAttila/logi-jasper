## Code in Prose

Run from the application root. The first worktree in
`git worktree list --porcelain` is the primary checkout (PRIMARY).
Compare its path with `git rev-parse --show-toplevel` to identify this checkout.
Only PRIMARY initializes the Code in Prose submodule. If it is missing, run
`git -C "PRIMARY" submodule update --init -- methodology` there.

- In PRIMARY, use `methodology/` as METHOD.
- In a linked task, leave `methodology/` uninitialized. Read PIN with
  `git rev-parse HEAD:methodology` in the task. Use `.local/methodology/PIN/`
  as METHOD. Verify `.local/` and METHOD are ignored and untracked. Create
  `.local/` if needed. Export the exact commit from PRIMARY into a new
  directory, substituting the paths and full commit ID. If METHOD exists,
  compare it with a fresh archive instead of extracting over it.
  Use a fresh absolute path for ARCHIVE inside the task’s ignored `.local/`.

      git -C "PRIMARY/methodology" archive --format=zip --output="ARCHIVE" PIN
      python -m zipfile -e "ARCHIVE" ".local/methodology/PIN"

  Reuse a matching copy. Stop and preserve any unexpected files or edits.
  If the commit is missing, fetch it in PRIMARY’s methodology repository
  without switching its checkout.
  Stop if the exact version is unavailable. Never substitute the latest release.

Read `METHOD/AGENTS.md` and the application’s `docs/README.md`.
Use METHOD for all workflows and tools. Keep the task root as the working
directory. Treat the copy as read-only and keep it out of Git.

## Dictation

Dictation correction is enabled. Check for unclear wording, filler words,
unintended repetitions, stutters and false starts, even when the meaning
is clear.

If any are present, show the complete proposed correction. Make only the
necessary corrections and preserve the user's wording without paraphrasing.
Keep intentional repetition and emphasis.

For every proposed correction, use `request_user_input_async` to show the
complete corrected text and ask "Is that correct?" with **Yes** and **No**
buttons. If interactive choices are unavailable, ask the same question in
chat. Wait for explicit confirmation before acting. A preselected option
does not count. If the user says No, clarify the disputed part and present
the revised wording for confirmation the same way.

Turn dictation correction off immediately when asked.

When a methodology update includes these dictation changes, review this
section with the user before changing or removing it.

## Transcript review

Keep methodology feedback and requests to add items to the annoyances
page in reviewed transcripts. Review the content for sensitive details
as usual. Keep the local notes file itself out of Git.
