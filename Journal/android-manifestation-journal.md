# Android Manifestation Journal

**Status:** V1 product decisions documented. Design in Figma before implementation.  
**Feature area:** Journal, Android (Kotlin)  
**Tracking:** [Android feature issue #604](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/604)

## What we’re building

Manifestation Journal is a private scrapbook for what someone wants to experience, create, or work toward. Unlike the original **My Desires** proposal, it gives people a whole page to arrange freely rather than a collection of individual wish cards. It is also separate from regular journal entries and the existing Vision Board.

## V1 user flow

1. **Enter from Journal.** A dedicated **Manifestation Journal** card near the top of the existing Journal screen opens the feature. The card does not go on the app’s main Home screen, Reset Routine home, or Reset setup. Suggested card description: “Create a page with photos, handwriting, and text.”
2. **See saved pages first.** Tap an existing page to reopen it in the editor. **New page** opens a blank canvas, including from the first-run empty state. No prompt, photo, or template is required.
3. **Create freely.** Add photos through the Android photo picker, then reposition or resize them. Add editable text and place it anywhere. Switch to **Write** to handwrite with a finger or stylus without moving nearby photos or text. A page may contain any combination of these.
4. **Edit with confidence.** Offer undo for edits and handwriting strokes, deletion of individual elements, and confirmation before deleting an entire page. Provide an accessible alternative to gesture-only positioning and resizing. Reopening a page restores both its layout and handwriting.
5. **Save without waiting for a connection.** Save edits on the device first. For signed-in users, private account sync is on by default; queued changes sync when the device reconnects. Explain what syncs before the first upload and give users a switch to turn sync off. Clearly distinguish **Saved on device**, **Sync pending**, and **Synced**. A failed sync must preserve the local work and offer a retry.

**Example:** Someone adds a photo of a place they want to visit, drags it beside a typed paragraph, and handwrites a note underneath. They can leave the editor while offline, then reopen that page from their saved pages without losing their arrangement.

## Saved pages: proposed UX for review

This is the journal’s landing screen. The entry point, **New page** action, 10-page free allowance, and small previews on saved-page cards are confirmed. Page titles and ordering below are recommendations for review.

| State | What people see and can do |
| --- | --- |
| First visit | **Manifestation Journal** with an empty state: “Start with a photo, a thought, or a line in your own handwriting.” **New page** opens a blank canvas. |
| Returning visit | Keep **New page** easy to find. Show saved pages, most recently edited first. A page card shows a small preview of the saved canvas, its user-entered title (or “Untitled page”), and the last-edited date. Tapping the card opens the editor. |
| Free limit reached | Show “10 of 10 free pages” near **New page**, with a short explanation that deleting a page frees a slot. People can still open and edit all ten pages. Don’t redirect them to an upgrade when they tap an existing page. |
| Offline or sync pending | Show pages already saved on this device. Distinguish “Saved on device” from “Synced” and keep creation and editing available offline within the limit. If a page exists only in the account and is not downloaded, say so rather than showing it as missing. |
| Delete a page | Open a confirmation from the page’s options. Name the page in the confirmation and explain the deletion scope once synced-copy behavior is finalized. Cancel returns to the same view without changing anything. |

**Confirmed: small page previews (Option A).** Keep each preview beside the title and date so people can recognize a collage at a glance. Generate previews from the saved page and show them only inside the owner’s journal. If a preview is unavailable, keep the title and date usable without it.

## Free allowance

Free users can save **10 pages**. Photos, typed text, handwriting, offline editing, and private sync are available within that allowance. At the limit, explain why **New page** cannot create an 11th saved page; do not lock, hide, or remove existing pages. Users can still open, edit, and delete saved pages. Premium allowance and any per-page photo or storage limits are not finalized.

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
