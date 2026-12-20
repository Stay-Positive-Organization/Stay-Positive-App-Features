# January 2027 · New Beginnings Bingo

**Status:** Approved UX direction and January content handoff for Android and iOS. Not an app release.  
**Design:** [V3 review](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3587-2165) · [Home card](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3585-2284) · [Win prototype](https://www.figma.com/proto/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3590-2170). Figma shows the motion; use the shoreline asset below instead of the original chime shown in the earlier video.

## Home and board

- Available to Free and Premium in the existing Bingo Home slot. Keep the surrounding V3 Home and navigation unchanged. Use a cream-and-sage card with a compact golden ocean sunrise sampled from the win screen’s art direction.
- Card copy: **A FRESH START / JANUARY 2027**, **New Beginnings Bingo**, “A new year starts with one small step.” Fresh: **Start Bingo**, with progress hidden. Started (including zero): **Continue Bingo**, with the saved count and progress bar.
- Keep the 5 × 5 layout and show **n of 24 activities completed**. Tap any square to open its detail; the sheet shows the activity and an optional reflection prompt, not an input. **Mark as complete** is explicit and reversible. No daily locks, streak penalties, purchases, or proof required. Bible references can optionally open the existing reader when supported.
- Center square: **FREE · Grace to begin again**. Always counts for line detection; never toggle it or include it in the saved completed IDs or the 24-activity total.
- The shared canonical data is [january-2027-bingo.json](january-2027-bingo.json). Consume it or generate platform resources from it; keep stable IDs, exact positions, labels, descriptions and prompts consistent.

| B | I | N | G | O |
|---|---|---|---|---|
| Choose a word | Pray for wisdom | Clear one spot | Keep a promise | Take a slow walk |
| Try a new habit | Name a strength | Make space for rest | Offer a fresh start | Read Isaiah 43 |
| Write a first-step note | Read Psalm 46 | **FREE · Grace to begin again** | Beat one distraction | Ask for help |
| Start a small creative task | Bless a new beginning | Finish one small task | Write a release list | Set a kind boundary |
| Make a January playlist | Revisit a postponed goal | Pray over your calendar | Plan one screen-free hour | Celebrate a small win |

## Win, motion, and shoreline sound

- Completing a new row, column, or corner-to-corner diagonal highlights the winning line and opens the full-screen celebration. If one tap creates multiple new lines, celebrate once. Do not replay acknowledged lines on reopening, sync, reload, or undo/redo of the same line.
- In about 950 ms, a glowing golden sun rises from the ocean horizon, the water catches the light, and **Bingo!** and the actions fade in. Copy: “Look what grew from small steps.” Use **First Bingo This Month** only on the first win of the board. Adapt the result text to row, column, diagonal or multiple lines. The result remains until dismissed; **Keep going** returns to the same board and **Share your Bingo** opens the existing preview.
- With the device’s Reduce Motion setting enabled, show the fully risen sun and actions immediately; avoid flashes and forced motion. Audio is not the sole signal for a win. Announce the result to assistive technology and place focus on the celebration.
- **Sound asset:** [january-shoreline-wave.m4a](assets/january-shoreline-wave.m4a), 2.50 seconds, mono 44.1 kHz AAC. A quiet original synthesized shoreline wash with two soft, distant bird calls, with no sampled recording or third-party audio. This replaces the chime. Start the wave once as the sun begins to rise; the two calls have room between them and the wash fades beneath the Bingo reveal. Let users continue or share immediately without waiting for the sound to finish. With Reduce Motion, use the same optional cue at reveal.
- Play only if **Celebration sounds** is enabled and the platform allows playback under the device’s sound settings. If there is no existing preference, keep celebration sounds off until the user opts in. Do not loop, interrupt other audio, request microphone permission, play on mere launch/restore, or delay the win if the asset is unavailable. Stop playback on dismissal or backgrounding.
- **Share** stays optional. Show a preview of the winning board pattern without activity labels, reflection text, or account details. First name remains hidden by default; if the existing preview supports an explicit name toggle, preserve it. Saving/sharing does not change progress.

## Monthly rollover and persistence

- January 1, 2027 inclusive to February 1, 2027 exclusive, by device-local date. Prefer the January board within its configured window. At the next month boundary, surface the next configured board, or fall back to existing Kindness Bingo if there isn’t one. Do not delete or overwrite January, Christmas, or evergreen progress.
- Keep the catalog separate from presentation; support swapping monthly content without redesigning or rebuilding existing views. Resolve board ID/version via the existing seasonal registry and use existing per-account local-first storage and sync. Keep started state, completed IDs and acknowledged winning lines isolated by board. Local changes made offline should survive relaunch and sync without replaying a celebration. Account deletion must remove saved January progress through the existing flow.
- No new archive UI is required for January: retain prior progress under its own key, preserve the active board identity when resuming an in-flight visit, and never mix records when Home switches months.
- Ship only when the content and asset are complete; if January is unavailable on a platform, preserve the existing board rather than opening an empty one.

## Release checks

- Verify the same activity IDs, exact square order and center behavior on both apps; all 24 marked gives 100%.
- Check Dec. 31 → Jan. 1 and Jan. 31 → Feb. 1, including missing next-month content, offline, sign-out/in, and relaunch; preserve existing December and evergreen records.
- Verify row, column, diagonals through the center, multiple new lines on one tap, undo and redo, first win, share preview/export, and 24/24. The win cannot replay after sync or dismissal.
- Test a physical device on each platform with sounds disabled/enabled, device muted, Reduce Motion on/off, background audio, dark appearance, large text and a screen reader. Verify the local media bundle and ensure missing audio cannot block the UI.
