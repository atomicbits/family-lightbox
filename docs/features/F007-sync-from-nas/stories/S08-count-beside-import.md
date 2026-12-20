# Story S08: The previews count doesn't stand in the way of an import

**Feature:** `F007-sync-from-nas`
**Status:** Done (2026-11-17)
**Depends on:** S05, S07, F018/S05

## Goal

Peter opens the app to import and can't: once a week the sync at start counts every year of the
previews (S07), about 249 000 files over SMB, and *Importeren* is off until it ends. The count
starts at the oldest year, where nothing changes, and a count that is interrupted (the app closed)
starts all over at the next start.

After this story an import can start while the previews are counted or copied, the count looks at
the newest years first, and an interrupted full count goes on where it stopped.

## Acceptance criteria

- **Import beside the previews pass.** While the sync counts or copies previews, *Importeren* (and
  continuing an interrupted import) works. Only the short manifests and lists passes still refuse
  it: the import writes the same manifests.
- **The sync waits for the import.** While an import runs, the previews pass stands still, so the
  import has the connection to itself, and goes on by itself when the import ends. The sync line
  says it waits. Cancelling the sync still works while it waits.
- **Newest first.** The previews pass counts the top-level folders from the newest year to the
  oldest, at start and by hand.
- **A full count goes on where it stopped.** A year counted with nothing to copy is kept in the
  app's state. A full count at start that follows an interrupted one skips those years. Years with
  something to copy are counted again, since nothing of them was copied yet. What was kept is
  dropped when the full count finishes, when it is older than 7 days, and when a full count is
  asked by hand (*Synchroniseren* counts every year, as before).
- **A NAS that goes away** during a full count fails the sync, as before; the year being counted
  is not kept as counted.
- Nothing else changes: the years a start counts (S07), the confirmation of a large first pass,
  the 20 GB reserve, renaming sources still waits for the whole sync.
- **Tests**: `cargo test` for the order, for a sync that waits while an import runs and goes on
  after it, for a full count that skips the years kept and drops them when it finishes, and for
  the years kept being dropped after 7 days and by hand. `pnpm test` for the line that says the
  sync waits and for which phases refuse an import.

## How

- `sync.rs`: `Plan::absorb` adds another plan to this one. The engine itself is unchanged.
- `runner.rs`:
  - The previews pass plans one top-level folder at a time (the job's `only` with one name),
    newest first, and adds the plans up. For a full count the folders are listed from the share;
    after each one the share's root is listed again, and a root that can't be read fails the sync
    before the year is kept.
  - `Scope::Full { resume }`: with `resume` (the full count at start) the years kept in the state
    are skipped; without it (by hand) they are dropped first.
  - `Jobs.hold`: a flag the sync waits on. The progress callback, which the engine calls for every
    file, sleeps while it is set and the sync isn't cancelled; `SyncState.waiting` says so.
- `config.rs`: `AppState.previews_counted`: when this full count began and the years counted with
  nothing to copy.
- `lib.rs`: `ImportRunner`'s flag is shared with the sync as its `hold`. `import_start` and
  `import_resume` refuse only during the manifests and lists passes (`SyncState::blocks_import`).
  `sync_start` passes `resume` for the sync at start and after a reconnect.
- `sync.ts`: `blocksImport`, and the line *wacht op de import* while the sync waits.
  `ImportView.tsx`: the button is off only while `blocksImport`.
- Not done: the previews pass per year (count a year, copy it, then the next). The confirmation
  and the space check are about the whole pass and stay that way.

## Files affected

- `src-tauri/src/sync.rs`, `src-tauri/src/runner.rs`, `src-tauri/src/config.rs`,
  `src-tauri/src/lib.rs`, and their tests.
- `src/lib/sync.ts`, `src/lib/sync.test.ts`, `src/components/ImportView.tsx`,
  `src/i18n/parts/settings.{en,nl}.ts`, `src/i18n/parts/imports.{en,nl}.ts`.

## Progress log

### [2026-11-17] Written

From Peter: after connecting the NAS the app counts previews for a long time, in old folders
where nothing changed, from old to new, and no import can start meanwhile. The last full count on
his Mac was 15 days old, so this start counted every year (S07's weekly count).

### [2026-11-17] Built

- `runner.rs`: the previews pass plans one top-level folder at a time, newest first
  (`top_level`, `newest_first`), and adds the plans up (`Plan::absorb`). A full count keeps each
  year with nothing to copy (`begin_full_count`, `record_counted_year`, `counted_years`) after
  listing the share's root once more; `Scope::Full { resume }` skips them at start and drops them
  by hand. `record_full_count` drops them when the count finishes.
- `runner.rs`: `Jobs.hold`; the progress callback stands still while it is set, with
  `SyncState.waiting`, and leaves when the sync is cancelled. `SyncState::blocks_import`.
- `lib.rs`: `ImportRunner`'s flag is an `Arc` shared as the sync's `hold`; `import_start` and
  `import_resume` refuse only while `blocks_import`. Renaming sources sets the same flag but still
  refuses while any sync runs, and a sync doesn't start during it.
- `sync.ts`, `ImportView.tsx`: `blocksImport`; *previews wachten op de import* in the sync line;
  the import view says the previews wait while you import.
- A copy that is waiting stands still in the middle of a file; if the NAS drops that file
  meanwhile it is tried again as any failed file (S06).
- `cargo test` 236 passed (4 new), `cargo clippy --all-targets` clean, `tsc` clean, `pnpm test`
  175 passed (1 new).

### [2026-11-17] Checked in the app, closed

Peter checked it in the app: once the manifests were in, an import could start. The previews pass
doesn't run at every start, so the line that says it waits, the newest year first and a full
count going on where it stopped were not seen yet; Peter closed the story as it is. Anything that
turns out wrong there comes back as a new story.
