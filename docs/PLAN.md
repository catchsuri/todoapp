# Implementation plan: Undo, Quick add, Recurring todos

All changes are in `index.html` (vanilla JS, no libraries, must work from `file://`). No test framework.

**Build order:** 1. Undo, 2. Recurring (it uses Undo), 3. Quick add. Each can be checked on its own. After building, update `README.md` (Add, Delete, Import sections and a Repeat entry) and the data model in `CLAUDE.md`.

**Shared helper** (needed by 2 and 3), working on `YYYY-MM-DD` strings in UTC so daylight saving cannot shift a day:

- `addDays(iso, n)` returns an ISO date.

---

## As built

Where `index.html` differs from the plan below:

- Cancel in the edit form calls `render()`, not `commit()`, so it keeps the import Undo.
- When a typed time or date loses to a form field, the `at` or `on` before it is stepped over and reading continues. Both words stay in the title.
- Undated todos sort last.
- Ctrl+Z (Cmd+Z) undoes while the Undo bar is shown, except in inputs other than checkboxes, and in text areas.
- The 8 second timer pauses on hover or keyboard focus and restarts in full on leaving. Focus left by a mouse click does not pause it.
- Screen reader announcements use a separate `#undo-announce` element, not `role="status"` on `#undo-text`.
- If focus would be lost after Undo or when the bar closes, it moves to the restored todo's checkbox or the new-todo box.
- `parseQuickAdd` also returns `escaped`.
- The placeholder is `Todo, tomorrow #tag !high`.

---

## 1. Undo

### Behaviour

| Action | Confirm box | Undo |
|---|---|---|
| Delete todo | removed | yes |
| Clear completed | removed | yes, restores all of them |
| Remove subtask | none today | yes |
| Import (replace) | **kept** | yes, until the next change |
| Import (merge) | none | no (it only adds) |
| Completing a recurring todo | none | yes (see section 3) |

- A bar fixed at the bottom of the window shows a message and an **Undo** button for **8 seconds**.
- Several actions in a row stack up. Undo reverses the newest, then the bar shows the one before it. Each new action or Undo restarts the 8 seconds. When they run out, the whole stack is dropped.
- Undo only puts back what that action removed. Other changes made in the meantime (adding, ticking, editing) are kept.
- Import (replace) keeps its confirm box because it swaps the whole list from a file. Its Undo restores the old list wholesale, so it is dropped as soon as anything else changes.
- Undo is held in memory. Reloading or closing the page makes the removal permanent, as does a change arriving from another tab.

### Data model

No change to stored data.

### Functions

New state: `let undoStack = []`, `let undoTimer`. An entry is `{ message, restore, untilNextChange }`.

| Function | Change |
|---|---|
| `pushUndo(message, restore, untilNextChange = false)` | new: push, restart timer, `renderUndo()` |
| `undo()` | new: pop, `restore()`, `commit()`, restart timer, `renderUndo()` |
| `clearUndo()` | new: empty the stack, clear the timer, `renderUndo()` |
| `renderUndo()` | new: show the newest message, or hide the bar |
| `restoreItems(list, removed, order, unknownPosition)` | new: returns `list` plus those `removed` items whose id is not already in it, sorted by index in `order` (the ids before removal). Ids not in `order` get `unknownPosition`: `-1` for todos (new ones are added at the top), `Infinity` for subtasks (added at the bottom) |
| `deleteTodo(todo)` | remove the `confirm`; remember `order`; `commit()`; `pushUndo` |
| `clearCompleted()` | same; also set `editing = null` if the todo being edited is removed |
| `subtaskRow` Remove handler | move into `removeSubtask(todo, sub)`. Restore looks the parent up by id and does nothing if it is gone |
| `replaceTodos(imported)` | keep `confirm`. After `finishImport()`: `clearUndo()`, then push an `untilNextChange` entry holding the old list. Skip if `canSave` was false before the import or the old list was empty |
| `commit()` | first drop entries with `untilNextChange`, then `renderUndo()` |
| `reloadFromStorage()` | `clearUndo()` |

`commit()` runs inside `finishImport()`, before the import entry is pushed, so the entry survives its own import.

### UI

- `<div id="undo-bar" hidden><span id="undo-text" role="status"></span><button type="button" id="undo">Undo</button></div>`, `position: fixed`, centred at the bottom, themed with the existing variables. Add bottom padding to `body` so it does not cover the footer.
- Messages: `Deleted "Pay bill"`, `Cleared 3 completed todos`, `Removed subtask "Call bank"`, `List replaced from file`. Truncate long titles with CSS.
- After Delete, Clear completed and Remove subtask, focus moves to the Undo button so keyboard users can reach it. Not after completing a recurring todo.

### Edge cases

- Delete while a search or filter hides other todos: order is still restored correctly.
- Delete a subtask, then its parent: Undo twice restores the parent, then the subtask.
- Delete the last todo with the active tag filter: the filter clears (existing behaviour) and Undo does not bring the filter back.
- Storage full or `canSave` false: Undo still works in memory; the existing warning applies.

### Acceptance criteria

1. Clicking Delete removes the todo at once, with no dialog, and shows the Undo bar.
2. Undo within 8 seconds brings the todo back in the same position with all fields and subtasks, and it is still there after a reload.
3. After 8 seconds the bar disappears and the todo stays deleted after a reload.
4. Clear completed shows no dialog; one Undo restores every cleared todo in its original order.
5. Delete A, then B. Undo restores B; a second Undo restores A.
6. Delete A, add a new todo, Undo: both are present and A is in its old place relative to the others.
7. Removing a subtask can be undone and it returns to the same position with the same ticked state.
8. Import (replace) still asks first. Undo straight afterwards restores the previous list.
9. Import (replace), then add a todo: the import Undo is no longer offered.
10. Focus is on the Undo button after Delete, and Enter restores the todo.

---

## 2. Quick add

### Behaviour

Words at the **end** of the new-todo box set date, time, tags and priority.

`Pay bill tomorrow 5pm #home !high` gives title `Pay bill`, due tomorrow 17:00, tag `home`, priority High.

Only the new-todo box is parsed. The edit form and subtasks are not.

### Grammar

Words are separated by spaces. Keywords ignore case.

| Kind | Accepted | Not accepted (stays as text) |
|---|---|---|
| Date | `today`, `tomorrow`, full weekday names `monday` to `sunday`, a valid `YYYY-MM-DD` | `mon`, `sat`, `sun`, `12 dec`, `12/05`, `in 3 days` |
| Time | `5pm`, `5:30pm`, `12am` (hour 1-12), `17:00`, `9:05` (24-hour) | `5`, `1700`, `5 pm`, `noon`, `25:00`, `13pm` |
| Tag | `#` then letters, digits, `_` or `-`, **with at least one letter** | `#42`, `C#`, `#` |
| Priority | `!high`, `!medium`, `!low` | `!`, `!!`, `!urgent` |

A weekday means its next occurrence **after** today (on a Thursday, `thursday` is in 7 days).

### Parsing rules (these prevent surprises)

1. Read words from **right to left** and stop at the first one that is not a keyword. `Call today about taxes` is left alone.
2. The **first word is never a keyword**, so the title cannot be empty.
3. At most one date, one time and one priority. A second of the same kind stops the reading, so it and everything before it stays text. Any number of tags.
4. A weekday right after `next`, `last`, `this` or `every` is not parsed and stops the reading.
5. `at` just before a parsed time, and `on` just before a parsed weekday or ISO date, are removed with it.
6. **Keeping a word literally:** put `\` in front: `Buy \today` gives title `Buy today`. The backslash is removed, and reading stops there (escaped words directly before it are unescaped too). A backslash before a word that is not a keyword is left as typed.
7. If nothing is parsed, the title is exactly the trimmed input.

### Interaction with the form fields

- A date, time or priority field **you set** always wins. A conflicting typed word is **kept in the title** and the preview says why. Reading continues past it.
- A typed value equal to the field value is simply removed from the title.
- The priority field counts as set only if you changed it (it defaults to Medium). Track `priorityTouched` from its `change` event; clear it after the form resets.
- Tags are combined: field tags plus typed tags, duplicates removed by `cleanTags`.
- A time with no date means today, as now, even if that time has passed.
- A typed date or time satisfies the reminder and repeat requirement for a due date.

### Data model

No change. Results go into the existing fields.

### Functions

| Function | Change |
|---|---|
| `parseTimeWord(word)` | new: returns `"HH:MM"` or `""` |
| `classifyWord(word, todayIso)` | new: returns `{ kind, value }` or `null` |
| `parseQuickAdd(input, explicit, todayIso)` | new, pure: `explicit = { date, time, priority }` (empty string if not set); returns `{ title, date, time, priority, tags, kept }`, where `kept` lists `{ word, kind }` conflicts |
| `readAddForm()` | new: calls `parseQuickAdd` and merges the fields; used by both the preview and `addTodo` so they cannot disagree |
| `renderQuickPreview()` | new |
| `addTodo` | use `readAddForm()`. The duplicate check and its message use the parsed title. After `reset()`, clear `priorityTouched` and the preview |

### UI

- A line under the add form, `<p id="quick-preview" class="status-line" aria-live="polite">`, updated on `input`/`change` of any add-form field. It is hidden unless something was parsed, kept or escaped.
- Example: `Adds "Pay bill": due 11 Dec 2026 17:00, #home, High priority. Put \ before a word to keep it as text.`
- Conflict example: `"tomorrow" stays in the title because the date field is set.`
- Placeholder: `What needs doing? e.g. Pay bill tomorrow 5pm #home !high`.

### Edge cases

- `Read John 3:16` parses 03:16. The preview shows it; type `\3:16`.
- `Plan for tomorrow` parses as a date (title `Plan for`). Type `\tomorrow`.
- A form left open over midnight: compute "today" again on submit, not from the preview.
- A failed reminder check or a cancelled duplicate prompt leaves the typed text unchanged.

### Acceptance criteria

1. `Pay bill tomorrow 5pm #home !high` creates title `Pay bill`, due tomorrow 17:00, tag `home`, High.
2. `Call today about taxes` is saved unchanged with no date.
3. `Buy \today` is saved as `Buy today` with no date.
4. `tomorrow` on its own is saved as a todo titled `tomorrow`.
5. `Fix issue #42` and `Watch the sun` are saved unchanged.
6. `Gym thursday`, added on a Thursday, is due 7 days later.
7. `Meet Ana on friday at 9:30` gives title `Meet Ana`, due the coming Friday at 09:30.
8. `Review next friday` is saved unchanged with no date.
9. With the date field set to a date other than tomorrow, `Pay tomorrow 5pm` gives title `Pay tomorrow`, the field's date, time 17:00, and the preview explains it.
10. With priority changed to Low, `Tidy !high` stays Low and `!high` stays in the title. With priority untouched, it becomes High.
11. Tags field `work` plus `Report #Work #q4` gives tags `work`, `q4` and title `Report`.
12. The preview matches the saved result for criteria 1, 3 and 9, and disappears after adding.
13. Editing a todo's text to `x tomorrow` does not set a date.

---

## 3. Recurring todos

### Behaviour

- Choices: **No repeat, Daily, Weekly, Monthly**. No custom intervals, weekdays-only, yearly or end date.
- A repeating todo needs a due date (a time alone means today).
- Completing it (checkbox, status select or the reminder's **Mark done**) keeps the completed one as history and adds the **next occurrence** at the top of the list.
- To end a series, set the open occurrence to No repeat, or delete it. Delete removes only that occurrence; there is no "delete series".

**Next due date:** the first date in the series that is **later than the old due date and not before today**.

| Due | Completed | Next |
|---|---|---|
| daily, today | today | tomorrow |
| daily, 5 days ago | today | today |
| weekly Mon, 3 weeks late on a Wednesday | | the coming Monday |
| weekly, next week (early) | today | one week after the due date |
| monthly on the 31st, 31 Jan 2027 | early | 28 Feb 2027, then 31 Mar 2027 |

Missed occurrences are skipped, not piled up. Monthly remembers the intended day (`repeatDay`) and uses the last day of shorter months.

**What the next occurrence copies:** text, notes, tags, priority, due time, reminder, repeat, `repeatDay`, and subtasks (new ids, all unticked). It gets a new `id` and `createdAt`, status `todo`, `dismissed ""`, `nextId ""`.

**Untick and re-tick:** unticking changes only that todo; the next occurrence stays. Ticking again adds nothing while the todo named by `nextId` still exists. If it no longer exists (deleted), ticking again creates a new one, so a series cannot be lost by accident.

**Undo:** completing shows `Next one added for 17 Dec. Undo`. Undo restores the previous status and `nextId` and removes the new occurrence. Use this for a mistaken tick; unticking later leaves both.

**Reminders:** the new occurrence has its own reminder. If it is already due (for example daily with "1 day before"), it appears immediately. That is intended.

**Import and merge:** the new fields are exported and imported with the todo. Merge still matches by id and keeps your copy. Known limit: merging a backup taken *after* completing a todo into a list where that same todo is still open adds the backup's next occurrence, and ticking your copy then creates a second one. Delete the extra.

### Data model

| Field | Type | Default for old data |
|---|---|---|
| `repeat` | `""`, `"daily"`, `"weekly"`, `"monthly"` | `""` |
| `repeatDay` | integer 0-31 (0 = not monthly) | `0` |
| `nextId` | string | `""` |

`isValidTodo` accepts each as optional with these types; `upgrade()` fills the defaults. Old saved data and backups load unchanged.

### Functions

| Function | Change |
|---|---|
| `REPEATS` | new constant `{ "": "No repeat", daily, weekly, monthly }` |
| `addMonths(iso, n, day)` | new: the date `n` months on, with `day` limited to the month's length |
| `nextDueDate(todo, todayIso)` | new, pure. For monthly, use `repeatDay`, or the due date's day if 0, and count from the old due month |
| `repeatDayFor(old, schedule)` | new: 0 unless monthly. Keep the old `repeatDay` if the todo was already monthly and the date did not change; otherwise the due date's day |
| `spawnNext(todo)` | new: if `repeat` and `dueDate` are set and no todo has id `nextId`, build the copy, add it to the top, set `todo.nextId`, return it; else `null` |
| `update(todo, changes)` | if `changes.status === "done"` and it was not done: call `spawnNext` before `commit()`, then `pushUndo`. Subtask updates have no `status`, so are unaffected |
| `readSchedule(date, time, reminder, repeat)` | also require a date for repeat; return `repeat` |
| `addTodo`, `startEdit`, `finishEdit` | carry `repeat`; set `repeatDay` with `repeatDayFor` |
| `repeatField()` | new, like `reminderField()` |
| `renderItem` | show `Repeats weekly` (etc.) as its own line under the due label, not inside `dueLabel` (the reminder row splits that string) |

All three ways of completing already go through `update()`.

### UI

A `<select id="new-repeat" aria-label="Repeat">` in the add form and the same choice in the edit form. `add-form.reset()` returns it to No repeat.

### Edge cases

- Ticking all subtasks does not complete the todo (unchanged), so creates nothing.
- Clearing the date of a repeating todo in Edit: the same alert as for reminders; choose No repeat first.
- In Edit, ticking Done before pressing Save uses the saved values, not the unsaved draft.
- A todo already done when Repeat is added creates nothing until it is unticked and ticked.
- In the Today view the next occurrence may be out of view; the Undo bar says its date.
- Search or tag filters are not reset by the new occurrence.

### Acceptance criteria

Criteria with fixed dates assume they are run before those dates.

1. Saved data and a backup made before this change load with no warning and no repeat.
2. Adding with Repeat set and no date or time shows an alert and adds nothing.
3. Completing a daily todo due today leaves it Done and adds one open copy due tomorrow.
4. The same happens via the status select and the reminder's Mark done.
5. A daily todo due 5 days ago, completed today, creates one copy due today.
6. A weekly todo due 3 days ago creates one copy due in 4 days.
7. Monthly due 2027-01-31 creates 2027-02-28; completing that creates 2027-03-31.
8. Untick and re-tick three times: there is still exactly one next occurrence.
9. Delete the next occurrence, let the Undo bar expire, untick and re-tick the original: one new occurrence appears.
10. Undo after completing restores the previous status (including In progress) and removes the copy.
11. The copy has the same notes, tags, priority, time and reminder, and its subtasks are all unticked. Ticking one does not affect the original's.
12. Dismissing the original's reminder does not dismiss the copy's.
13. Setting No repeat on the open occurrence and completing it creates nothing.
14. Export, then Import (replace), then untick and re-tick the original: no duplicate.
