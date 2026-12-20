# January 2027 · January Reflections

**Status:** Proposed UX and January prompt handoff; no app implementation.  
**Platforms:** Shared Android and iOS behavior.  
**Design:** [Figma V3](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3610-2256) · [Save animation prototype](https://www.figma.com/proto/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3610-2266).

## Journal flow

- In January, the existing seasonal slot on the **Journal** tab shows **January Reflections** beneath Explore prompts and Talk it through. Use the **January Reflections** headline with the **January 2027 / New Beginnings** eyebrow and “Begin again, one page at a time.” Do not replace the normal New entry editor or the separate Manifestation Journal, and do not change main Home.
- Fresh: **Start Day 1**. In progress: **Continue Day {n}**, where n is the lowest incomplete prompt (restore a matching draft). Complete: **Read my reflections**. All states show the count of distinct completed days and **See all 31 prompts**.
- The prompt list displays the prompt’s assigned January date, prompt, and Not started / Draft / Completed state with text and icon. A Today label is a pointer, not a lock. All 31 can be opened in any order; no streaks, submission deadline, required minimum length, or missed-day penalties. This is separate from the Bingo, Affirmations, and Bible Study campaigns.
- Reuse the existing private Journal editor with a prompt heading, optional mood/dictation under existing rules, draft autosave, and **Only you can see your entries**. The first save button is **Save Entry**; disable completion for empty/whitespace text. Existing saved entries use **Save changes**. Failed save preserves text and offers retry; it does not mark complete.

## January theme: One page at a time

- Use Stay Positive’s cream paper, soft sage and forest-green action on the Journal card. A small layered, unnumbered paper tab with subtle rules provides the seasonal cue. No decorative chapter numbers, blue background, dark cover, large illustration, or holiday decoration. Keep the standard warm Journal background in the list, editor, and saved states; use restrained sage accents. Keep real prompt dates, day labels, and progress counts. Keep the rest of the Journal tab unchanged. The page tab is decorative and should be hidden from assistive technology.

## Saved animation and month completion

- After the first confirmed durable save for a prompt, show **Reflection saved.** and “You made a little space for yourself today.” A simple paper edge sweeps left as the next page appears (~420 ms, one time); the small open book drifts and settles into place instead of a checkmark. With reduced motion the icon remains still. Use the existing Stay Positive open-book art and keep it decorative. The visible confirmation remains independent of the decorative page motion. Play only for a newly completed prompt, not draft autosave, re-edit, reopen, sync, duplicate taps, retries after an already committed write, or resaving a deleted-and-recreated prompt that was already celebrated. Keep the confirmation visible and navigable immediately, not gated on the animation.
- **Back to January Reflections** shows the updated prompt list. **Done** returns to the Journal tab with the entry in history. Reduce Motion shows the final check and line immediately. No sound by default; the win still makes sense without motion. Announce the existing saved confirmation once to TalkBack/VoiceOver.
- After completing the 31st distinct day, use the same short movement and a separate headline: **A month of reflections, written down.** Companion line: “Come back to these pages whenever you want to remember how you began.” **Read my reflections** opens the January entries in prompt order. Never present month completion as a requirement.

## Date, drafts, history, and privacy

- Seasonal card window: Jan 1, 2027 inclusive, through Feb 1 exclusive, device-local date. After January, use the next configured seasonal card or existing fallback; saved January entries and drafts remain available under the existing Journal behavior. No destructive rollover.
- Single entry per account/journey/day; reuse private Journal stores, sync and access controls. Capture stable prompt ID and prompt snapshot. Day date is the date associated with the prompt; the Journal list/calendar show the date the entry was actually written. History label: **JANUARY REFLECTIONS · DAY {n}**.
- Edit retains original date; delete uses the normal confirmation and returns the day to Not started. Restore does not trigger the animation. The event for the animation is not the progress counter; commit/idempotency state prevents repeated honors for the same first save. Offline behavior follows existing Journal durability; do not show a cloud-sync claim when only locally saved.
- Reflections never become Circle posts or shares automatically. Do not collect entry text in analytics, logs, or notifications. Keep entries private by default and verify cross-account access is denied.

## Prompt catalog

[Canonical January prompt JSON](january-2027-reflections.json). Both apps should use the same wording and IDs.

| Day | Prompt |
|---|---|
| Jan 1 | What’s one small beginning you want to make room for this month? |
| Jan 2 | What from last year do you want to carry with you on purpose? |
| Jan 3 | What would a good first step look like if it only had to take five minutes? |
| Jan 4 | When have you started over before, and what helped you find your footing? |
| Jan 5 | What word would you like to guide this season, and why? |
| Jan 6 | Where would you like to invite God into your plans this month? |
| Jan 7 | What can you leave unfinished today without letting it define the day? |
| Jan 8 | Which part of your morning would feel better with a little more room? |
| Jan 9 | Think of a promise you kept to yourself. What helped you follow through? |
| Jan 10 | What can you make easier to begin by getting one thing ready tonight? |
| Jan 11 | When do you feel most like yourself? What’s usually happening around you? |
| Jan 12 | What could you say no to this week so you have room for a yes that matters? |
| Jan 13 | What does an ordinary, sustainable day look like for you? |
| Jan 14 | What brought more energy than it took this week? |
| Jan 15 | What’s one decision you’d like to bring to God in prayer? |
| Jan 16 | Where have you mistaken moving quickly for moving in the right direction? |
| Jan 17 | If you gave yourself the same grace you offer a friend, what would change? |
| Jan 18 | What did you handle differently this month than you might have last year? |
| Jan 19 | Who makes it easier for you to be honest about how you’re doing? |
| Jan 20 | What’s one choice you can make without needing the rest of the plan? |
| Jan 21 | What small kindness could you offer without stretching yourself too thin? |
| Jan 22 | What were you doing the last time you lost track of time in a good way? |
| Jan 23 | What’s something good you almost missed because it felt ordinary? |
| Jan 24 | What would you like to ask God for help with this week? |
| Jan 25 | Which thing on your list is ready to let go of, and which one still matters? |
| Jan 26 | What part of January surprised you, and what did it show you? |
| Jan 27 | What’s one small win you could thank yourself or someone else for? |
| Jan 28 | What do you want to do a little less of next month? What would you do with that time? |
| Jan 29 | What has changed in the way you talk to yourself since the month began? |
| Jan 30 | Write a short thank-you to God for one moment you want to remember. |
| Jan 31 | What’s one thing you want to keep doing, even when January is over? |

## Release checks

- Exact prompts and IDs for all 31 days, one entry per day, independent history and progress, January rollover, and no changes to December or ordinary free-writing.
- Day 3 prototype: saved progress increments once and the new entry appears in Journal; test blank text, autosave, interrupted/failed save, retry, edit, delete, double tap, offline restore, and two accounts.
- Test completion at 31, reduced motion, screen-reader announcements, large text, light/dark appearance, and navigation from the saved state on physical devices.
