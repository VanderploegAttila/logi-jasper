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

When dictation is unclear, propose the complete intended wording and wait
for confirmation before acting. If rejected, clarify the disputed part.
Turn this check off immediately when asked.
