# Feature 1: Browse the library

**Status:** Done — first version plus S01 (continuous grid), checked in the running app on Peter's Mac; not yet used by Lynn, no signed release yet (see F004)
**Depends on:** the `media` CLI's `index` and `previews` (LibraryLocal F006, F007)
**Folder:** `F001-browse-library`

Built before the features/stories process; this description was written afterwards for
completeness. The design it implements is in the [data contract](../../data-contract.md),
sections 4 (previews) and 7 (local state on a laptop).

## Goal

Peter or Lynn can open the app and browse the whole family library month by month on fast local
previews, look at one photo large, and get to the original when they need it.

## What exists

- **Rust core** (`src-tauri/src/lib.rs`, `db.rs`): opens `~/.config/media/index.sqlite` read-only
  and exposes the commands `status`, `months`, `items(month)`, `reveal(path)` and
  `open_original(path)`. Previews are served through a `preview://` protocol from
  `~/Pictures/Previews`; paths are checked so nothing outside the previews or library folder can be
  served or opened. Locations can be overridden with `MEDIA_CONFIG`, `MEDIA_PREVIEWS`,
  `MEDIA_LIBRARY`.
- **Month list** (`MonthList.tsx`): months grouped by year with photo, video and preview counts;
  folders without a month (for example `2012/scans Peter`) are shown by their name.
- **Grid** (`Grid.tsx`): a virtualized grid of thumbnails (`@tanstack/react-virtual`), sorted by
  capture time (within a month the newest first since S03), sidecars left out. The arrow keys move the selection (up and down by a row,
  `lib/grid.ts`), and space or Enter opens it. The number of columns follows the window width;
  rows are centred, and the grid never scrolls sideways. A slider in the header sets the tile size
  (96–320 px, remembered on this Mac). Thumbnails are 400 px, so above about 200 px they soften a
  little on a Retina screen.
- **Lightbox** (`Lightbox.tsx`): one photo large; arrow keys step, Escape or space closes.
- **Originals**: reveal in the Finder/Explorer, or open with the default application (via
  `tauri-plugin-opener`), when the original is on this laptop.
- Name, identifier `io.atomicbits.familylightbox`, public repo `atomicbits/family-lightbox`
  (2026-10-23).

## Acceptance criteria (as realized)

- Months count photos, videos and previews, and group month-less folders by folder name (cargo test).
- Items are sorted by capture time and skip sidecars (cargo test).
- A missing index gives a helpful error that says to run `./media index` (cargo test).
- Month labels are Dutch month names; a folder without a month shows its name (vitest).

## Still open

- Filter by source (camera, iPhone of Peter or Lynn): planned as F002.
- Originals that are not on this laptop (after `thin`) can't be opened yet; the app could fall back
  to the NAS mount.
- Code comments are still in Dutch; new code is commented in English.

## Stories

The first version was built before this process and has no stories. Changes since then:

| ID | Title | Status | Depends on |
|---|---|---|---|
| [S01](stories/S01-continuous-timeline.md) | One continuous grid across months and years | Done | — |
| [S02](stories/S02-window-size.md) | The window opens at the size and place it had, fitted to a smaller screen | Done | — |
| [S03](stories/S03-newest-first-within-a-month.md) | Within a month the newest photo first, as the months themselves; in a list too | Built, to check in the app | S01, F003/S04, F015/S02 |

## Small changes

- 2026-10-30: the lightbox's bar shows the video icon and "NAS" like the tiles (Peter: they were
  missing in the large view).

## [2026-11-02] An empty grid says why

At start the grid said "niets om te tonen" for a moment, before the months were loaded, which
looked as if the photos were gone (Peter). The grid now says why it is empty: *foto's laden…*
until the first months are in, *geen foto's die bij de filter passen* with a filter, *deze lijst
is nog leeg* in a list, and *niets om te tonen* only when there really is nothing
(`gridEmptyText`, tested).
