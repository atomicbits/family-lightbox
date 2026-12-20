# Story S03: Within a month, the newest photo first

**Feature:** `F001-browse-library`
**Status:** Built, to check in the app
**Depends on:** S01, F003/S04, F015/S02

## Goal

The months run from the newest to the oldest, but within a month the photos ran from the oldest to
the newest. So the top of the grid, the newest month, began with that month's oldest photos, and
the photos of today stood at the bottom of it. Peter looked at the top of December after an
import, saw nothing after the 2nd, and thought the import had stopped there.

After this story the whole grid reads one way: the newest photo first, month after month.

## Acceptance criteria

- **The library.** Within a month the tiles run from the newest photo to the oldest (by date
  taken, then by path, as before, only the other way round). With a filter and with a month's
  hidden photos shown, the same.
- **A list.** The same in a list's view: newest month first, and in it the newest photo first.
- **Stacks keep their meaning.** A stack's first photo is still the earliest taken (F015,
  decisions 3 to 5): a folded stack without stars or hearts shows the same photo as before, and a
  stack over two months stands in the same month as before. Only the direction changes: an
  unfolded stack shows its photos together from the newest to the oldest, where its photos are in
  the month.
- **The Lightbox and the arrow keys** follow the grid: right goes to an older photo.
- Nothing changes in what the core gives (`items`, `items_filtered`, `items_by_hash`, `list_items`
  still by date taken, oldest first), in an export, or in what the Lightroom plug-in gets.
- **Tests**: `pnpm test` for a month's tiles newest first, with a folded and an unfolded stack.

## How

- `src/lib/stacks.ts`: `arrange` builds a month's tiles as before, oldest first with each stack at
  the place of its first photo, and gives them back reversed. Everything that reads a month's
  tiles (the grid, the selection, the Lightbox, the keys) goes through it, so nothing else needs
  to know the direction.
- `src/App.tsx`: `toListView` reverses each month of a list, whose tiles don't go through
  `arrange`.
- Not done: a setting to choose the direction, and sorting in the core. The core's order stays
  the one the stacks, the export and the plug-in count on.

## Files affected

- `src/lib/stacks.ts`, `src/lib/stacks.test.ts`, `src/App.tsx`.
- `docs/features/F001-browse-library/plan.md`.

## Progress log

### [2026-12-20] Written

From Peter, after looking for today's photos at the top of December: the months are sorted from
recent to old but the photos within a month from old to new, which is confusing; within a month
newest first too.

### [2026-12-20] Built

- `stacks.ts`: `arrange` gives a month's tiles back reversed; the stacks' own order and first
  photo are untouched. `App.tsx`: `toListView` reverses each month of a list.
- `stacks.test.ts`: the expected tiles the other way round (folded, unfolded, over two months,
  with a hidden first photo, with a filter).
- `tsc` clean, `pnpm test` 175 passed. No change in the core, so `cargo test` wasn't run again.
- Not checked in the running app yet: the grid, a list, an unfolded stack, and the selection kept
  at the same photo after a rebuild of the index.
