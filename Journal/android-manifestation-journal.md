# Android Manifestation Journal

**Status:** V1 product decisions documented. Journal card, editor, and sync proposals are ready for UX review. Design in Figma before implementation.  
**Feature area:** Journal, Android (Kotlin)  
**Tracking:** [Android feature issue #604](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/604)  
**Design:** 17 screens in [Figma › Manifestation Journal V1 (proposal, #604)](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3535-1673), next to Journaling V3

## What we’re building

Manifestation Journal is a private scrapbook for what someone wants to experience, create, or work toward. Unlike the original **My Desires** proposal, it gives people a whole page to arrange freely rather than a collection of individual wish cards. It is also separate from regular journal entries and the existing Vision Board.

## V1 user flow

1. **Enter from Journal.** A dedicated **Manifestation Journal** card near the top of the existing Journal screen opens the feature. The card does not go on the app’s main Home screen, Reset Routine home, or Reset setup. Suggested card description: “Create a page with photos, handwriting, and text.”
2. **See saved pages first.** Tap an existing page to reopen it in the editor. **New page** opens a blank canvas, including from the first-run empty state. No prompt, photo, or template is required.
3. **Create freely.** Add photos through the Android photo picker, then reposition or resize them. Add editable text and place it anywhere. Switch to **Write** to handwrite with a finger or stylus without moving nearby photos or text. A page may contain any combination of these.
4. **Edit with confidence.** Offer undo for edits and handwriting strokes, deletion of individual elements, and confirmation before deleting an entire page. Provide an accessible alternative to gesture-only positioning and resizing. Reopening a page restores both its layout and handwriting.
5. **Save without waiting for a connection.** Save edits on the device first. For signed-in users, private account sync is on by default; queued changes sync when the device reconnects. Explain what syncs before the first upload and give users a switch to turn sync off. Clearly distinguish **Saved on device**, **Sync pending**, and **Synced**. A failed sync must preserve the local work and offer a retry.

**Example:** Someone adds a photo of a place they want to visit, drags it beside a typed paragraph, and handwrites a note underneath. They can leave the editor while offline, then reopen that page from their saved pages without losing their arrangement.

## Journal card: proposed UX for review

| Item | Proposal |
| --- | --- |
| Placement | Full-width card directly under **New entry**, above the **Explore prompts** and **Talk it through** cards. The seasonal journey card and the entry list do not move. |
| Content | Title **Manifestation Journal**, description “Create a page with photos, handwriting, and text.” and a small collage line icon. After the first save, the description changes to a page count, such as “3 pages”. |
| Style | `surface` card with a `line` outline, so it reads as a destination rather than a second **New entry** button. Free and Premium users see the same card; no 🔒 badge. |
| Separation | Manifestation pages never appear in the month-grouped entry list, and regular entries never appear in the journal. |

## Saved pages: proposed UX for review

This is the journal’s landing screen. The entry point, **New page** action, 10-page free allowance, and small previews on saved-page cards are confirmed. Page titles and ordering below are recommendations for review.

| State | What people see and can do |
| --- | --- |
| First visit | **Manifestation Journal** with an empty state: “Start with a photo, a thought, or a line in your own handwriting.” **New page** opens a blank canvas. |
| Returning visit | Keep **New page** easy to find. Show saved pages, most recently edited first. A page card shows a small preview of the saved canvas, its user-entered title (or “Untitled page”), and the last-edited date. Tapping the card opens the editor. |
| Free limit reached | Show “10 of 10 free pages” near **New page**, with a short explanation that deleting a page frees a slot. Below it, one quiet line: “Want more room? Premium has unlimited pages.” with a **See Premium** link. People can still open and edit all ten pages. Don’t redirect them to an upgrade when they tap an existing page. |
| Offline or sync pending | Show pages already saved on this device. Distinguish “Saved on device” from “Synced” and keep creation and editing available offline within the limit. If a page exists only in the account and is not downloaded, say so rather than showing it as missing. |
| Page options | The ⋯ button on a page card opens a sheet with the page preview, title, and save state, then **Open page**, **Rename**, and **Delete page** (in the danger color). |
| Delete a page | A dialog names the page: “Delete ‘Lisbon in the spring’? This removes its photos, text, and handwriting from this phone and from your account. You can’t undo this.” At the free limit it adds “You’ll have 9 of 10 free pages.” **Cancel** is the filled, default button; **Delete page** is outlined in the danger color. Cancel returns to the same view without changing anything. |
| Rename a page | Tapping the title in the editor, or **Rename** in page options, opens a sheet with the title field focused and the keyboard open. “Only you see this title. Leave it empty to keep ‘Untitled page’.” **Cancel** and **Save**. |
| Sync settings | A settings button at the top right of this screen opens **Sync & privacy**: the sync switch (on by default), how many pages are synced or waiting, what stays private, and a note that signing out will ask about pages first. |

**Confirmed: small page previews (Option A).** Keep each preview beside the title and date so people can recognize a collage at a glance. Generate previews from the saved page and show them only inside the owner’s journal. If a preview is unavailable, keep the title and date usable without it.

## Editor: proposed UX for review

### Layout

- **Page.** A fixed portrait page in a 3:4 ratio on `warmWhite`, fitted to the screen width. Positions are stored relative to the page, not to the screen, so a page looks the same on any phone and after a restart. Pinch with two fingers to zoom in either mode; two fingers also pan when zoomed.
- **Top bar.** Back, a small “MANIFESTATION JOURNAL” label over the page title (“Untitled page” until renamed; tap to rename), the save-state pill, and an overflow menu with **Redo**, **Page items**, **Delete page**, and **About sync**.
- **Save state.** A pill beside the title: **Saving…**, **Saved**, **Sync pending**, **Synced**, or **Not saved** (with a banner and **Retry**). Saving is automatic after every change; there is no Save button.
- **Bottom toolbar.** A forest pill, as in the scrapbook reference, whose buttons change with the mode (below). **Undo** is always in it, in the same place in both modes.
- **Look.** The page is warm dotted paper; photos sit in white print frames and can carry a strip of tape. Headings, cards, and buttons follow Journaling V3 in Figma (Alegreya, Montserrat, Cormorant Garamond pill buttons).

### Two modes: Arrange and Write

Handwriting and arranging use the same finger, so they are separate modes. **Write** in the toolbar enters Write mode; **Done** returns to Arrange. While writing, a chip above the page reads “Writing · photos and text stay put”, so the mode is always visible.

| | Arrange (default) | Write |
| --- | --- | --- |
| One finger on the canvas | Tap selects a photo or text block; drag moves it; corner handles resize it. Tapping empty space deselects. | Draws a stroke. Never selects or moves photos or text. |
| Stylus | Same as finger. | Draws. While a stylus is in use, finger touches are ignored for drawing (palm rejection), so a resting hand leaves no marks. |
| Bottom toolbar | **Add photo**, **Add text**, **Write**, **Undo**. | **Pen**, **Eraser**, **Undo**, **Done**, with a palette above it: 3 stroke sizes and 5 ink colors (`text`, `forest`, `goldText`, `danger`, and white for writing on photos). |
| What can change | Photos and text only. | Strokes only. |

- **New pages open in Arrange**, because adding a photo or text is the most common first step. The last mode used is not remembered between pages.
- **Eraser removes whole strokes** it touches, never photos or text. Erasing can be undone.
- **Strokes sit above photos** so people can write on a photo. Text blocks and photos can be layered with **Bring to front** and **Send to back**.
- **Option for review:** let a stylus always write, even in Arrange, while a finger arranges. This is faster for stylus users but harder to explain, so the V1 recommendation is explicit modes only.

### Photos and text

- **Add photo** opens the Android photo picker (multiple selection allowed). New photos land in the center, slightly offset from each other, and are selected. Remove location and other EXIF data from saved copies.
- **Add text** places an empty block in the center with the keyboard open. While typing, the block has a dashed outline and a format bar sits above the keyboard: 3 sizes (**Aa** small, medium, large), 4 colors (dark green, forest, gold, clay), and **Done**. Tapping outside also finishes. Empty text blocks are removed when deselected.
- **Selection bar.** Selecting a photo or text block shows a small bar above it: **Edit text** (text only), **Size & position**, **Bring to front**, **Send to back**, and **Delete**.
- **Deleting an element** needs no confirmation: it shows a snackbar, “Photo removed · Undo”. **Deleting the page** always asks first: “Delete ‘Untitled page’? This removes its photos, text, and handwriting.” with **Cancel** as the default.

### Undo

Undo covers every change made since the page was opened: adding, moving, resizing, layering, editing text, deleting, drawing a stroke, and erasing. Undoing a stroke removes only that stroke; nearby photos and text stay where they are. History clears when the user leaves the page.

### Accessible alternatives to drag and resize

- **Size & position** opens a bottom sheet with arrow buttons to nudge the selected element (small and large steps), **Bigger** and **Smaller** buttons, and the layer actions. Every action is a button, so it works with TalkBack, Switch Access, and without precise gestures.
- **Page items.** An entry in the overflow menu lists every photo and text block in order. Selecting one selects it on the canvas and opens **Size & position**, so people can reach elements without hunting for them.
- **TalkBack labels.** Photos: “Photo 2 of 4”. Text blocks read their text. Handwriting reads as “Handwriting” as a single item; it can’t be read aloud, which the team accepts for V1.
- All toolbar targets are at least 48 dp. Selection handles have a 48 dp touch area even though they are drawn smaller.

### Saving, sync, and failures

| Situation | What people see |
| --- | --- |
| First save while signed in, sync on | A one-time bottom sheet before anything uploads: “Your pages sync privately to your account, so they’re safe if you change phones. Photos, text, and handwriting are included. Only you can see them.” **Continue** keeps sync on; **Keep on this device** turns it off. Either way the page is already saved on the device. |
| Signed out, or sync off | Status reads **Saved on device**. No upload prompts. |
| Offline | Edits save on the device; status reads **Sync pending**. Changes upload when the device reconnects, without a prompt. |
| Sync fails (not offline) | Status reads **Sync pending · Retry**. The local page is unchanged and keeps saving. |
| Tapping **Sync pending** | A sheet, “Not synced yet”, confirms the page is saved on this phone, says why it hasn’t synced (offline, or the last error in plain words) and when it last synced, and offers **Try again now** and **Sync settings**. |
| Turning sync off | From **Sync & privacy**. A dialog says new changes will stay on this phone, then asks about pages already in the account: **Keep them in my account** (default) or **Delete them from my account**; pages on the phone aren’t affected. |
| Signing out | A dialog, “Keep your pages on this phone?”, says how many pages are safe in the account and lists any that haven’t synced, each with a preview and “ONLY ON THIS PHONE”. **Keep on this phone** (default), **Remove from this phone** (danger, with “Removing deletes the N unsynced pages for good”), or **Cancel sign-out**. |
| Save on device fails (for example, storage full) | A banner that stays until resolved: “Couldn’t save on this device. Your changes are still here; free up some space, then tap Retry.” The page stays open with all edits. If the user taps Back, a dialog offers **Keep editing** (default) or **Leave anyway**, and says which changes would be lost. |
| Free limit reached | **New page** on the saved-pages screen explains the limit. The editor never blocks editing an existing page. |

### Sync and account decisions: recommendations for review

These are still open. Each recommendation avoids losing anyone’s work silently.

- **Turning sync off:** stop uploads. Keep the copies already in the account and ask once: **Keep synced copies** (default) or **Delete synced copies**. Local pages are never touched.
- **Edits on two devices:** if the same page changed on both devices, keep both versions. The second one is saved as a new page called “[Title] (copy from [device])” and does not count toward the free limit until the user keeps it.
- **Sign-out:** ask whether to keep the pages on this device or remove them. Pages that haven’t synced yet are named in the prompt.
- **Account deletion:** delete every synced copy along with the account and remove local pages, as with other journal content.
- **Per-page limits:** up to 12 photos a page, each downscaled to 2048 px on its longest side. Premium pages are unlimited; this per-page limit applies to everyone.

## Free allowance

Free users can save **10 pages**. Photos, typed text, handwriting, offline editing, and private sync are available within that allowance. At the limit, explain why **New page** cannot create an 11th saved page; do not lock, hide, or remove existing pages. Users can still open, edit, and delete saved pages. **Confirmed: Premium users get unlimited pages.** Per-page photo and storage limits are not finalized.

## Privacy and release checks

- Journal content is private to its owner. Do not post it to Community, copy it to the Vision Board, include it in future-self audio, or send it to AI automatically. Keep photos, text, handwriting, and other entry content out of analytics and diagnostic logs.
- Turning sync off stops new uploads. Device-only edits will not appear on a replacement phone. Before implementation, specify what happens to previously synced copies, local copies at sign-out or account deletion, and simultaneous edits on two devices. Avoid silently discarding anyone’s work.
- Verify that regular journal entries remain unchanged; a page’s saved layout and handwriting survive app restart; editing or deleting one item does not affect other content; and reaching the free limit does not block access.
- Test offline creation and reopening, reconnecting, failed saves, interrupted sync, and the sync-off state. Check screen-reader access and the alternatives to drag and resize.

## Figma plan, in order

1. Start with the existing Journal screen and review the placement and wording of the new card.
2. Design saved pages and the first-run empty state. Decide how people recognize a page at a glance: titles, thumbnails, and ordering.
3. Design the editor: blank canvas, photo and text selection, Write mode, undo, and delete confirmation. Include save/sync feedback, retry states, accessibility, and the 10-page limit.
4. Review the flow before splitting Android and backend work. Keep automatic Vision Board integration and future-self audio out of V1. Any later integration should require explicit selection.

Related: [future-self audio #603](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/603), [Vision Board UX #245](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/245), [Vision Board storage #246](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/246).
