# Changelog

All notable changes to `qalainau/filament-warp-tree` are documented here.

## [Unreleased]

## [1.6.6] - 2026-12-28

### Fixed

- Searching a tree with words spread over the path found nothing when the longest word was in the name of a parent, such as `beverages water` for *Water* under *Beverages*. It now finds the item whichever word is in its own name.

## [1.6.5] - 2026-12-27

### Fixed

- On slower devices, the search box of a tree select did not get the focus when the list opened, so what you typed right away was lost. It now gets the focus as soon as the list is shown.

## [1.6.4] - 2026-12-26

### Security

- A signed-in user who could open the CSV import of a tree could get the address of another file on the same storage disk. The field now takes only a file you upload.
- Text that starts with a full-width `＝`, `＋`, `－` or `＠`, or with one of these signs after spaces, is now also written as text in the CSV export, so a spreadsheet does not run it as a formula.

## [1.6.3] - 2026-12-25

### Fixed

- `TreeBuilder` saved through a relationship: saving a form opened earlier no longer undoes a colleague's rename or move, and no longer deletes the items they added. Only what you changed is written.
- If you and a colleague changed the same thing, or you delete an item they renamed, moved or added something under, the save is now refused with a message and nothing is written.
- *Rename* in the tree: saving the dialog without changing the name no longer puts back the old name over a colleague's rename. If you both renamed the item, the save is refused with a message and your text stays in the dialog.

## [1.6.2] - 2026-12-22

### Fixed

- Deleting or merging an item in the tree is now refused, with nothing changed, when there are items under it that the page doesn't show (a `where()` in your query or a global scope of the model), so those items are no longer left without a parent or removed along with it. The same check covers `TreeBuilder` saved through a relationship, and undoing an added or copied item. Trashed items under a soft deleting model don't count.
- The open button of an item now links only to web pages (`http`, `https` and relative addresses), email addresses (`mailto:`) and phone numbers (`tel:`). When `getTreeNodeUrl()` returns any other kind of address, the button is not shown.

## [1.6.1] - 2026-12-11

### Fixed

- Pressing a record row on a page with the tree navigation (`HasTreeNavigation`) no longer shows the drag label before you start dragging, and no longer leaves a small empty box next to the pointer after you let go. The label now appears only once you move the row more than a few pixels.

## [1.6.0] - 2026-12-07

### Added

- `php artisan warp:doctor --database=<connection>` checks the migrations and the rows without a tenant on that database connection instead of the default one, for apps that keep the Warp tables on another connection.

### Fixed

- German, French and Italian: messages with a number no longer read wrongly when the number is 1 (for example “1 Personen” instead of one person). The number now comes after the word, as in “Personen: 1”.
- `php artisan warp:doctor` no longer repeats a table's "rows without a tenant" line once for every database on the same MySQL or PostgreSQL server that has a table with the same name (Laravel 12 and later). It now counts only the database the app uses, so the numbers are right too.

## [1.5.0] - 2026-12-05

### Added

- Grouped writes expose a hidden `warp_change` Laravel Context with a source and shared operation UUID for other audit packages (owen-it, spatie), without adding a dependency or changing default output.
- `php artisan warp:doctor` checks the installed Warp plugins in one go without changing anything: versions, the Filament and Livewire minimums, assets that were not published with `php artisan filament:assets`, migrations that have not run, saved rows without a tenant, and the queue. `php artisan about` shows a short "Warp" section. With several Warp plugins installed there is still one command and one section.
- Focus rings and selected states stay visible with Windows high contrast (forced colors) and the increase contrast setting: they are drawn with lines instead of colors and shadows only. Nothing changes for other users.

## [1.4.0] - 2026-12-04

### Added

- When Warp Audit is installed, moving tree nodes is recorded as one named operation (`warp-tree.move`) instead of many separate changes.

## [1.3.0] - 2026-12-03

### Added

Ten features. Every one is off until you turn it on: trees that don't use them render the same HTML and behave as before.

- **Where items may go: `canContain(?Model $parent, Model $child)`** on `TreePage`, `TreeWidget` and `TreeRelationManager`, `TreeGrid::canContain()` for table trees, and `SelectTree::canContain()` for forms. The server checks it for dragging, *Move to…*, *Merge into…*, *Add below*, copying, undoing a delete and every row of a CSV import, and the notice names both items. In `SelectTree` the parents a record may not go under are greyed out and refused.
- **Copy a branch: `$hasCopy`.** *Copy* on each row copies the item and everything under it (up to 500 items) to the end of the chosen parent. Records filed under the items are copied only for `TreeRecords` marked `->copyable()`, with a checkbox in the dialog.
- **Sort the items under an item: `$hasSortChildren`.** *Sort children* on each row and *Sort the top level* in the header, A → Z or Z → A by the title or a column from `getTreeSortColumns()`, in the order people read names (capitals and small letters together, *Room 9* before *Room 10*). The person must be allowed to change every item that moves.
- **Undo a change: `$hasUndo`.** *Undo* in the History dialog puts back a rename, move, add, copy, sort, delete or merge after a confirmation that says what will be undone. Deleted items come back with their keys, place, children and records; `SoftDeletes` models are restored. A change that something later depends on is not offered, and the reason is shown instead. No migration: what an undo needs is kept in `warp_tree_changes`.
- **Check a CSV import first: `$csvPreview`.** *Import CSV* gets a second step that shows what the import would add, rename and move, with names, before anything is written.
- **Open the branches that matter: `expandWhen(Builder $query): ?Builder`** on the tree pages, and `->expandWhen()` on the tree next to a table and the table tree. The branches leading to the matching items are opened when the page is shown.
- **Remember open branches: `$remembersOpen`** on the tree pages and `->rememberOpen()` on the tree next to a table (open branches and scroll, in the browser's local storage, per address, user and tenant), and `->rememberOpen()` on the table tree (per user, in the application cache rather than the session: a request ending later would write the old session back).
- **Columns, one level at a time: `SelectTree::cascader()`.** The tree as columns side by side, with the path highlighted, keyboard support, search, and one column at a time on narrow screens.
- **A read-only tree in an infolist: `TreeEntry`.** From an array or a relationship, with badges, descriptions, icons, `defaultOpenLevel()`, `expandWhen()` and *Expand all* / *Collapse all*. Drawn with `<details>`, so it needs no requests after the page.
- **Table trees and `->poll()`.** Checked and documented: a polled table tree keeps its opened rows, *Show more* counts and scroll position, and shows renames and moves made by others.

## [1.2.0] - 2026-12-01

### Added

- CSP nonce support: when the app gives responses a nonce with `Vite::useCspNonce()` (a Content Security Policy without `'unsafe-inline'`), the plugin adds it to the small inline script it adds to panel pages (early Alpine components). Without a nonce the HTML is unchanged.

## [1.1.11] - 2026-12-01

### Fixed

- **`TreePathColumn` ran queries for every distinct value on the page.** Each row read its own value, and the parents and child counts of it, so a list with 20 categories ran about 80 queries against the tree table and 50 categories about 200. The column now reads the values of all the rows on the page in one go the first time it shows a path (one query for the values and one per level of parents, however many rows or values there are), shares what it read between the copies Filament makes of the column for each row, and no longer counts children, which a path does not need. Paths are shown exactly as before, and changing the page, the sort or the filters reads the new page's values.

## [1.1.10] - 2026-11-30

### Security

- `TreePage::canAccess()` now also asks the resource policy's `viewAny`. Filament checks the page and the resource's `canAccess()` on every Livewire call, but when an app overrides the resource's `canAccess()` (owners only, for example) `viewAny` was checked only when the page was opened, so someone refused `viewAny` after opening the page could still mount actions by name and call the tree's Livewire methods.

### Fixed

- **The add dialog had no fields when the resource had no `form()`.** A resource that only has the tree page often keeps Filament's empty `form()`. `TreePage`, `TreeWidget` and `TreeRelationManager` used that empty form, so *New …* and *Add below* opened a dialog with nothing in it, and pressing *Create* inserted an item without a name and failed with a server error. When the form has no components, the dialog now has the name field, as on a page without a resource. A `form()` with fields is used as before.

## [1.1.9] - 2026-11-30

### Fixed

- When a move was refused because the tree would get too deep, the notice said only “can’t go there”. It now names the item it can’t go under (““Legal” can’t go under “Boston”: the tree may be at most 3 levels deep.”).
- The delete window said “No orders / orders to notify are filed under …” when nothing was filed under the item, which read as nonsense with more than one kind of record. It now says “Nothing is linked directly to “…” (orders / orders to notify).”, so it is clear that records of the items under it are not counted (all languages).
- Korean, Chinese, Italian and Portuguese: clearer wording in the merge window (the item to merge into, the count of items under it), the delete window and the depth notice.

## [1.1.8] - 2026-11-30

### Fixed

- Korean: after moving an item within the same level, the notice said it was moved “under the top level” (since 1.1.7). Move notices now say “moved (place: …)”. The history window uses one sentence form for every change, and the delete window says what is linked to the item instead of “what is here”.

## [1.1.7] - 2026-11-30

### Fixed

- When the server didn't answer twice in a row, the tree (tree page, tree navigation, checkbox tree, select tree) stayed empty with no way to reload it. It now says so and shows a “Try again” button. A search that got no answer no longer leaves the previous results on screen.
- Under heavy load, opening a row of a table tree could show an error in the browser console.
- While typing a new search in SelectTree, an older answer could briefly show “Nothing matches what you typed.”, even though the new search was still running.
- Korean: the delete and merge windows name what is moved (for example the orders) instead of a generic “data”, and the wording is consistent across the tree.

## [1.1.6] - 2026-11-30

### Fixed

- With Filament 5.12.1, "Add under" and the edit window (`$editsInModal`) did nothing when the tree page's resource (or a relation manager's related resource) has a create or edit page: Filament gave these actions the page's URL and no longer opens a window for them. They always open their window now.
- When the tree's form has the parent or order field (for example `parent_id` and `sort`), adding an item under another one failed with a server error, because the empty fields were saved as null. The new item now goes at the end of the chosen parent, as before, and those fields are left out (the edit window already did this).

## [1.1.5] - 2026-11-30

### Fixed

- When the connection dropped while you dragged table rows onto a branch of the tree navigation, the rows were moved but still showed in the table, still ticked, with no message. The table and the tree are now reloaded, the ticks are cleared, and a yellow notice says the move could not be confirmed. Moving items on a tree page, and the tree's own buttons, now show the same notice instead of reloading silently.
- With Filament 5.12.1, when someone else deleted an item while you had its window open (rename, move, merge, delete, add under, the edit form or your own row button), saving closed the window without saying why, and your own row buttons showed a 404 error. The window now closes with the “no longer exists” notice and the tree is read again, as with earlier Filament versions.

## [1.1.4] - 2026-11-28

### Fixed

- The chosen branch in the tree navigation (for example “All”) and the tree's text links were hard to read with light panel colors such as Amber, Yellow or Green (contrast 2.7–2.9). They now use the panel's primary-700 on a primary-50 background, which reads at 4.5:1 or more with every Filament color; dark mode is unchanged.

## [1.1.3] - 2026-11-28

### Fixed

- **Under heavy load, opening a branch or searching could leave it “Loading…” for good** (tree editor, tree navigation beside a table, SelectTree, CheckboxTree), with an error in the browser console. When the server's reply goes missing, reading branches and search results now asks once more; otherwise the branch closes so you can open it again. Moves (dragging, Alt + arrow keys, dropping table rows on a branch) and node actions are never sent twice: when their reply is missing, the tree reloads the branches instead of showing a success.
- **Korean texts no longer use the dual-form particles** (`을(를)`, `(으)로`, `은(는)`, `이(가)`): the change log, toasts and messages now quote the name and use a plain “action: ‘A’ → ‘B’” form.

## [1.1.2] - 2026-11-27

### Fixed

- **Saving a window for an item someone else had just deleted did nothing**: with “Rename”, “Edit”, “Move to…”, “Merge into…”, “Delete” or “Add an item under” open (and your own row buttons from `getTreeNodeActions()`), if another person deleted that item — or it moved out of what you may see, or to another team — pressing the button left the window open and nothing happened (row buttons showed a 404). The window now closes with “That item no longer exists. The tree has been reloaded.”, and the branch is reloaded without the item.

## [1.1.1] - 2026-11-26

### Fixed

- **Nested set descendants with the same left value keep a fixed order**: `descendants()` on a nested set now orders by the left column, then the primary key, before its limit, so a table holding several trees (left values repeat) returns the same items every time.

## [1.1.0] - 2026-11-22

### Added

- **`$defaultOpenLevel` for the tree page**: `TreePage` (and `TreeWidget`, `TreeRelationManager`) can open the branches down to a level when it is shown, with the same name and meaning as `defaultOpenLevel()` of `SelectTree`, `TreeNavigation` and the tree grid. The default is `0` — only the roots, as before.

## [1.0.4] - 2026-11-19

### Fixed

- **Console error `warpTree… is not defined`**: on pages where Livewire re-renders a Tree field inside another Alpine component, the browser console could show `warpTreeSelectTree is not defined` (and the same for the other Tree components) before the component's script had arrived. Empty components are now registered up front, and the real ones replace them as soon as they load. No visible change.

## [1.0.3] - 2026-11-17

### Fixed

- **Tree grid**: with a row opened, the count below the table counted the rows opened under it as well (“Showing 1 to 5 of 3 results”, or “11 to 25 of 30” on the second page). It now counts the top level, as the total already did (“Showing 1 to 3 of 3 results”). Display only; on standard tables and on Warp Tables (`->warp()`).

## [1.0.2] - 2026-11-17

### Changed

- README: the tree grid on a Warp Table (`->warp()`) needs Warp Table 1.5.0 or later, which shows the first column with its indent and arrow. The note that PHPStan does not know `->warpTree()` was out of date since 1.0.1 (the plugin ships a PHPStan extension) and now links to “Static analysis”.

## [1.0.1] - 2026-11-16

### Fixed

- **Static analysis**: Larastan no longer reports “Call to an undefined method” for `->warpTree()`, `->warpTreeSum()`. The plugin ships `extension.neon`, a PHPStan extension that reads Filament's macros (loaded automatically with `phpstan/extension-installer`; otherwise add it to `includes`). See “Static analysis” in the README.
- **Static analysis**: the setting methods of the plugin class are declared as returning the plugin, so `$panel->plugin(…::make()->…())` no longer fails with “Panel::plugin() expects Filament\Contracts\Plugin”.

## [1.0.0] - 2026-11-15

### Added

- **Choosing:** `SelectTree` reads only the opened branches (fast on trees of 50,000 items), searches with the path (*inside bos* finds Sales › East › Boston › Inside sales), shows the chosen item as a path, and checks the value on the server. Lowest level only, a parent with everything under it, disabled and hidden items, extra items such as *No department*, child counts, levels opened at first, lists that stay open, adding an item from the field, nested sets, other key columns, soft-deleted items. Icons on items (`icon()`, `leafIcon()`, or an icon per record), each SVG sent once per request.
- **Switching:** `Compat\SelectTree` takes the methods and defaults of codewithdennis/filament-select-tree, so changing the import is enough.
- **Showing:** `TreePathColumn`, `TreePathEntry` and the `TreeNode` validation rule.
- **Filtering:** `TreeFilter` filters a table by a branch and everything under it, and shows the path again after the page is reloaded.
- **Tree grid:** `->warpTree()` on a table and `HasTreeGrid` on its page (list page, relation manager or table widget) show the rows of the table as a tree. The first column gets the indent and an arrow; the rows under a row are read when it is opened; pagination counts the top level and sorting sorts siblings. `->warpTreeSum()` shows on a parent the total of itself and everything under it. Search and filters show the matching rows with their parents (faded) and open the branches down to them. `TreeIndentAction` and `TreeOutdentAction` change a row's parent, checked on the server (the table's query, `canEdit()` or the policy's `update`, no loops, `maxDepth()`). Needs only a `parent_id` column.
- **Querying:** `HasTree`, `descendantKeys()`, `ancestorKeys()`, `withinSubtreeOf()` and `whereInSubtree()`.
- **Who sees what:** `visibleSubtree()` on the plugin, `ScopedToVisibleSubtree` on resources and `onlyVisibleSubtree()` on fields and filters.
- **Editing:** `TreePage` to drag (or use Alt + arrow keys), rename, add, move, merge and delete items, with the records filed under them (`TreeRecords`) counted and moved along, stale moves refused, a history of changes, and icons on items (`getTreeIcon()`).
- Works in reorderable repeaters, builders, tabs, wizards, modals and modals inside modals, relation managers, with `live()` and `$set`, and in SPA mode. Filament tenancy, ten languages.
- **A tree next to a table:** `HasTreeNavigation` puts the tree on the left of a resource's list page. Clicking a branch filters the table to that branch and everything under it (kept in the URL), each branch shows how many rows it holds, and rows are moved by dragging them onto a branch — several at once when they are ticked. `MoveToBranchBulkAction` does the same without dragging. Moves check `canEdit()` for every row and read rows and branches again through the resource, so tenancy and `visibleSubtree()` hold.
- **`TreeBuilder`:** a form field to edit a small tree inside the form of its record — add, edit and delete items in modals, drag or use Alt + arrow keys to reorder and nest. Saved as a nested array (a JSON column) or as rows of a `HasMany` relationship. The method names and the stored shape match saade/filament-adjacency-list.
- **Several items at once:** tick rows of the tree (Shift for a range) and drag one of them, or press *Move to…*, to move them together — all or nothing, with the same checks as a single move (`moveTreeNodes()`).
- **Open all / close all** buttons beside the search box. Opening stops after 500 branches on very large trees.
- **CSV:** `protected static bool $hasCsvActions` adds *Export CSV* and *Import CSV*. The import updates names, parents and order by id, or adds a tree from another system; every row is checked (visible items only, permissions, loops, depth limit) before anything is written.
- **`CheckboxTree`:** the tree inside the form with a checkbox on every item, for permissions and visibility. A parent has three states (checked, partly checked, empty); checking a parent checks everything under it, also in branches that were never opened. `cascade(false)` checks items one by one.
- **Rows of the tree:** your own buttons on each row (`getTreeNodeActions()`: Filament actions that get the row's item as `$record`), a badge (`getTreeBadge()`, `getTreeBadgeColor()`), a description under the name (`getTreeDescription()`), and the whole form of an item in a modal (`protected static bool $editsInModal`). Rows are read again after an action.
- **A depth limit:** `protected static ?int $maxDepth` on the tree page, widget and relation manager. Drops inside an item at the limit are not offered, and the server refuses every move, merge and new item that would go deeper — counting the levels under the moved item.
- **`TreeWidget`:** the tree page as a widget, with a resource (query, form, labels, permissions) or just a model (policy), editable or read-only.
- **`TreeRelationManager`:** edit the tree that belongs to a record (menu items, a bill of materials) on that record's edit page. Only the record's own items can be seen, moved or chosen as a target.
- `InteractsWithTree`: the trait behind the three, for a Livewire component of your own.
- **Restricting pages per role:** `canAccessUsing()` and `canWriteUsing()` on `FilamentWarpTreePlugin` decide, per page, who may open a `TreePage` and who may only look at it. Read-only people see no buttons that change the tree, can't drag rows, and get a 403 when calling `moveTreeNode()` or `moveTreeNodes()` directly; the hidden actions don't open. `TreePage::canWrite()` can be overridden to make a page read only.
