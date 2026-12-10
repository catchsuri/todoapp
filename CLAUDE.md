# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

A personal todo app in a single file, `index.html` (HTML, CSS and plain JavaScript). It is meant for one person on one computer. Each todo has a priority, a status, an optional due date and tags. There is no syncing. `README.md` is the user guide. Do not add tests or a test framework. The folder is a Git repository (branch `main`) with two GitHub remotes: `origin` (`catchsuri/ToDo`, private) and `public` (`catchsuri/todoapp`, public, so keep personal data out of commits).

Development environment: Windows 11 with Windows PowerShell 5.1, so `&&` and `||` are not available in commands.

## Commands

There is no install, build, lint step or test suite. To run the app, open `index.html` in a browser.

The built-in browser pane shows local files with `localStorage` disabled, so serve the file over `http://localhost` to test it there.

## Architecture

- The list is stored in `localStorage` under `todo-app.items` as an array of `{ id, text, status, priority, dueDate, dueTime, reminder, repeat, repeatDay, nextId, dismissed, notes, subtasks, tags, createdAt }`, with status `todo`, `progress` or `done`, priority `high`, `medium` or `low`, `dueDate` as `YYYY-MM-DD` or `""`, `dueTime` as `HH:MM` or `""`, `reminder` as a key of `REMINDERS`, and subtasks as `{ id, text, done }`.
- `checkClock()` runs every 15 seconds for reminders and overdue changes; it redraws the list only when a due state changes, to keep focus.
- `repeat` is `""`, `daily`, `weekly` or `monthly`; `repeatDay` is the intended day for monthly (otherwise 0); `nextId` is the occurrence created by completing this one.
- `upgrade()` fills in fields missing from older data and backups on load and import (including the old `done` flag). New fields also need a check in `isValidTodo()`.
- The edit form keeps its draft in `editing`, so redrawing the list does not lose typed changes.
- Every saved change to the list goes through `commit()`, which saves and then redraws. It also drops undo entries marked `untilNextChange` (import replace), so view-only actions should call `render()`.
- Undo is an in-memory stack of `{ message, restore, untilNextChange }` (`pushUndo`, `undo`, `clearUndo`).
- Completion goes through `update()`, which calls `spawnNext()` for repeating todos.
- Quick add: `parseQuickAdd()` is pure; `readAddForm()` merges it with the form fields for both the preview and `addTodo()`.
- `docs/PLAN.md` is the design of Undo, Quick add and Repeat, with as-built notes. `docs/SYNC-DESIGN.md` is a sync design that is not built.
- If the stored data cannot be read, `canSave` is false so it is not overwritten, until a backup is imported.
- Todo text is inserted with `textContent`, never `innerHTML`.
- Colors are CSS variables on `:root`, overridden for `data-theme="dark"`. The theme is stored under `todo-app.theme` and applied by a small script in `<head>`.
