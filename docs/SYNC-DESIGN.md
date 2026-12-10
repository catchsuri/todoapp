# Design: phone access and sync (not to be built yet)

Statements about prices, limits and third-party behaviour are from memory and **unverified**. Check them before choosing.

## What every option has to solve

- **The phone needs a web address.** Opening a local `.html` file with working storage is unreliable or impossible on phones (unverified, varies by platform). The page has to be hosted over `https`. A static host holds only the app code, not your todos.
- **The address has its own storage.** The hosted page does not see what the `file://` page saved. Move once with Export, then Import.
- **Reminders still only work while the app is open.** Sync does not change that. Background notifications would need a push server and are out of scope.

## Options

| | A. Hosted page, move files by hand | B. Sync file in your own cloud storage | C. Hosted database |
|---|---|---|---|
| How | Export on one device, import (merge) on the other | The app reads and writes one JSON file in, for example, Dropbox | The app reads and writes records in a service such as Supabase or Firebase |
| You set up | A static host (for example GitHub Pages) | Static host, a storage account, an app registration with that provider, sign-in on each device | Static host, a project, a login, database access rules |
| Who can read your todos | Only you, plus wherever you send the file | The storage provider | The database provider; **anyone, if access rules are wrong** |
| Cost (unverified) | Free | Free at this size | Free tier probably enough; limits and pricing can change, and idle free projects may be paused |
| Effort to build | Very small | Medium: sign-in (OAuth with PKCE, plain `fetch`) and merging | Medium to large: sign-in, schema, rules, merging |
| Sync | Manual, easy to forget | On open, after changes, on return to the tab | Near immediate |
| Main weakness | Edits and deletes do not carry over | Sign-in may expire and need repeating | Most to maintain; a service to depend on |

Free static hosting may require a public repository (unverified). That exposes the code, not the todos.

A fourth route, serving from your PC over a private network such as Tailscale, keeps data at home, but the PC must be on and you still need the same merging. It is not worth it here.

## Conflict handling (B and C)

The current merge keeps the local copy of any known id, so it cannot carry edits or deletes. Sync needs:

1. `updatedAt` on every todo, set on each change. Older data defaults to `createdAt`.
2. Deleted ids kept with the time of deletion ("tombstones"), so a deleted todo does not come back. Remove them after, say, 90 days.
3. Merge per todo: **the newest change wins**, including between an edit and a delete. Subtasks travel with their todo, so two devices editing different subtasks of one todo lose one edit. Acceptable for one person.
4. Upload only if the remote file is still the revision that was read; otherwise download, merge and retry. In C, do the same per record.
5. Keep the local copy working offline and sync when back online. Keep one backup of the list as it was before each merge.

Other effects:

- Device clocks that disagree can pick the wrong winner.
- Completing the same recurring todo on two offline devices would create two next occurrences. Before building sync, derive the next occurrence's id from the completed todo's id so the two merge into one.
- Undo must give restored todos a new `updatedAt` and remove their tombstones.

## Recommendation

**B, with Dropbox** (its support for browser-only sign-in and for revision-checked uploads is unverified). One person with two devices does not need a database or live updates. Your data stays in a single readable file that you own, there is no server to secure, and Export/Import keep working if the provider changes.

Before building: confirm the unverified points, then try sign-in and one file upload from the hosted page on your actual phone. If you only need to *look* at the list on the phone now and then, A is enough.
