# My Todos

A personal todo list in a single file. It needs no installation and no internet connection.

## Open the app

Double-click `index.html`. It opens in your default browser.

## Use it

- **Add:** type a todo and press Enter or click **Add**. Choose a category (Work, Family, Expenses or Others). Tags (separated by commas), a due date and time, a reminder, a repeat and a priority are optional. A time without a date means today. You can also type some of these into the todo itself (see Quick add).
- **Today:** shows what is overdue, due today and in progress.
- **Notes:** click **Edit** and type in the Notes box. Ctrl+Enter saves.
- **Subtasks:** click **Add subtasks** on a todo. Ticking all subtasks does not complete the todo.
- **Reminders:** choose one when adding or editing. A todo with a date but no time is treated as due at 09:00. Reminders appear at the top of the page, with a desktop notification if your browser allows it. **They only work while the app is open;** missed ones show the next time you open it.
- **Complete:** tick the checkbox, or set the status to Done. Untick to make it active again.
- **Edit:** click **Edit** to change the text, category, due date and time, reminder, repeat, notes or tags. Enter saves and Esc cancels (in Notes, Ctrl+Enter saves).
- **Delete:** click **Delete** on a todo, or **Clear completed** to remove every done todo. Neither asks first; use **Undo** if it was a mistake.
- **Filter:** All, Today, Active (not done), Done, To do or In progress.
- **Search:** type in the search box to match todo text, notes and subtasks.
- **Categories:** use the category selector beside search to show only Work, Family, Expenses or Others. Each todo also has a category selector for quick changes.
- **Tags:** click a tag to show only todos with it. Click it again to show all.
- **Sort:** Created order (newest first) or Due date (todos without a date last).

Completed todos are highlighted in green. Todos due today are highlighted in amber, and overdue todos in red.

Choose **Light** or **Dark** at the top right of the header. The app starts with your system's setting and remembers your choice.

## Quick add

Words at the **end** of a new todo can set its date, time, tags and priority. For example, `Pay bill tomorrow 5pm #home !high` adds "Pay bill", due tomorrow at 17:00, tagged `home`, High priority. A line under the form shows what will be added.

| To set | Type |
|---|---|
| Date | `today`, `tomorrow`, a full weekday name (`monday` to `sunday`) or a date like `2027-01-31` |
| Time | `5pm`, `5:30pm`, `17:00` or `9:05` |
| Tag | `#home` (letters, digits, `_` or `-`, with at least one letter) |
| Priority | `!high`, `!medium` or `!low` |

- Capitals do not matter.
- A weekday means the next one after today: on a Thursday, `thursday` is a week away.
- `at` before a time, and `on` before a weekday or date, are removed with it: `Meet Ana on friday at 9:30` adds "Meet Ana".
- Reading goes from the end and stops at the first other word, so `Call today about taxes` is left as it is. The first word is never read.
- Only one date, one time and one priority are read. Any number of tags.
- A weekday after `next`, `last`, `this` or `every` is not read, so `Review next friday` stays as typed.
- If you have set the date, time or priority box yourself, the box wins. A different typed value stays in the text.
- Other forms, such as `fri`, `12 dec` or `5 pm`, stay as text.

**To keep a word as text, put `\` in front of it.** `Buy \today` adds "Buy today" with no date. Words before it are not read either. This helps with things like `Read John \3:16`.

Quick add works only in the new-todo box, not when editing.

## Undo

After these actions a bar appears at the bottom with an **Undo** button:

- Delete a todo
- Clear completed (one Undo brings them all back)
- Remove a subtask
- Complete a repeating todo (Undo also removes the next one it added)
- Import (replace), only until you change something else. It is not offered if the old list was empty or could not be read.

Press **Undo**, or Ctrl+Z (Cmd+Z on a Mac) while the bar is showing. In text, search, date and time boxes, Ctrl+Z keeps its usual meaning.

The bar stays for 8 seconds. The countdown pauses while the mouse is over it or it has keyboard focus, and starts again when you leave. Several actions stack up, newest first. Once the bar goes, or you reload the page, or the list is changed in another tab, they can no longer be undone.

Adding, editing, ticking an ordinary todo and Import (merge) have no Undo. Import (replace) still asks you to confirm, and so does adding a todo that is already on your list.

## Repeat

Choose **Daily**, **Weekly** or **Monthly** when adding or editing a todo. It needs a due date or time.

When you complete it, it stays on the list as done and the next one is added at the top, with the same text, notes, tags, priority, time, reminder and subtasks (unticked).

The next date is the first one in the series that is after the old due date and not before today. Missed dates are skipped. For example, a daily todo five days late gets a next one due today. Monthly keeps its day of the month: after 31 January comes the last day of February, then 31 March.

Unticking a completed one leaves the next one in place, and ticking it again does not add another. (If you have deleted the next one, ticking again creates a new one.)

**To end a series**, set the open todo to **No repeat**, or delete it.

**Known limit with Import (merge):** if a backup was made after you completed a repeating todo, and that todo is still open on your list, merging adds the backup's next one. Completing yours then adds a second. Delete the extra.

## Where your todos are kept

They are saved in your browser's local storage, so they belong to that browser on that computer. Clearing the browser's site data erases them, and moving or renaming the file may hide them. Export a backup now and then.

## Export

Click **Export** to download your whole list as `todos-YYYY-MM-DD.json`.

## Import

- **Import (replace):** swaps your current list for the one in the file, after asking. See Undo.
- **Import (merge):** adds the todos from the file that are not already on your list. Todos you already have are left as they are.

A file that is not a valid backup is rejected and nothing changes.

## Phone and sync

There is no syncing between devices. It has been designed ([docs/SYNC-DESIGN.md](docs/SYNC-DESIGN.md)) but not built.
