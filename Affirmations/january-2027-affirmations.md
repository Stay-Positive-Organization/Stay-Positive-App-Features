# January 2027 · New Beginnings affirmations

**Platforms:** Android and iOS.  
**Status:** Approved UX and copy handoff. This does not mean the card is live.  
**Design:** [January Affirmations · V3](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3606-2202) · [Card detail](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3606-2391).

## Today’s Affirmation card

- Place the January card at the top of the **existing Affirmations tab** on both apps. Keep the header, session card, reminders, categories, and navigation as they are. Do not add an extra card to the app’s main Home screen.
- Use the V3 amber-to-sage morning-light surface, italic Alegreya quote and **New Beginnings** theme chip. The label reads **Today’s Affirmation**; show the short, localized calendar date, e.g. **Jan 1**. A date is a label, not a streak, progress counter, or completion goal.
- Keep the existing **Favorite** and **Share** actions, semantics and placements. Share the displayed affirmation through the existing workflow; do not auto-share or change favorite behavior. Keep the free daily experience separate from any paid guided session.
- Let the card grow for longer text and large type, rather than shrinking, truncating or overlapping actions. January 1 is the primary example; January 17 demonstrates longer copy. Treat decoration as nonessential to assistive technology. No motion or audio is needed for this card.

## Date mapping and fallback

- Use the [canonical 31-entry catalog](january-2027-affirmations.json) on both platforms. It stores original, faith-centered lines without display quotation marks. Use existing card styling for any surrounding quotes; do not double-wrap the string.
- Select one entry by the device’s local calendar date, January 1–31, 2027 inclusive. Keep the same entry on reopen, process restart, and refresh on the same date. Jan 1 starts the campaign; Feb 1 exits. On resuming across midnight, update the card to the current date.
- If January content cannot load, a date is missing, or there is no active campaign, use the normal daily affirmation behavior rather than showing a blank card or picking a different January day. The implementation must not modify other monthly catalogs or personalized affirmations.
- The January card is independent of Bingo and Bible study. No enrollment, streak, or completion is required. Keep previously saved favorites under their original IDs and preserve them after January.

## January content

| Date | Affirmation |
|---|---|
| Jan 1 | God’s grace meets me as I begin again. |
| Jan 2 | I start where I am, with what I have. |
| Jan 3 | I welcome this new season with an open heart. |
| Jan 4 | God is with me in the quiet work of starting over. |
| Jan 5 | I give myself room to learn as I go. |
| Jan 6 | I can begin with one small, faithful step. |
| Jan 7 | I receive rest as a gift from God. |
| Jan 8 | I keep the promises I make to myself with care. |
| Jan 9 | I make time for what helps me feel grounded. |
| Jan 10 | I ask for help when I need it. |
| Jan 11 | I notice the good that’s already growing in my life. |
| Jan 12 | I give my attention to one thing at a time. |
| Jan 13 | I speak to myself with the kindness I offer others. |
| Jan 14 | God sees the effort no one else sees. |
| Jan 15 | I bring my uncertainty to God in prayer. |
| Jan 16 | I can feel nervous and still move forward. |
| Jan 17 | God gives me grace for the next step. I trust Him to guide me one day at a time. |
| Jan 18 | I make space for peace before I respond. |
| Jan 19 | I’m learning to tell the difference between what matters and what feels urgent. |
| Jan 20 | I honor my limits and let my yes be honest. |
| Jan 21 | I trust that God is near, even when I feel unsure. |
| Jan 22 | I make room for joy in ordinary moments. |
| Jan 23 | I share encouragement when someone needs it. |
| Jan 24 | I welcome support without feeling I have to earn it. |
| Jan 25 | I let my pace fit the season I’m in. |
| Jan 26 | I return to what matters after a hard day. |
| Jan 27 | I thank God for the progress I can see and the patience I’m learning. |
| Jan 28 | I let myself celebrate a small win today. |
| Jan 29 | I carry forward the habits that bring me peace. |
| Jan 30 | I meet what comes next with curiosity and faith. |
| Jan 31 | I end this month grateful for what grew and hopeful for what’s ahead. |

## Acceptance checks

- Load all 31 unique dates/IDs on both apps and verify exact display copy against the catalog. Confirm Jan 1 and Jan 17 match the V3 examples and longer text remains readable at large font sizes.
- Verify Dec 31 → Jan 1 and Jan 31 → Feb 1, app resume across midnight, an unavailable date/content fallback, and stable same-day text through refresh and relaunch.
- Verify Favorite, reopening saved content after January, existing Share/preview output, Free daily access, screen reader labels, and light/dark contrast. The app’s normal Home, Guided Session and reminders are unchanged.
