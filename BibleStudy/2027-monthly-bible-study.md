# Stay Positive: Monthly Bible Study, 2027

## Plan

A reusable Bible study for Android and iOS, starting January 1. It follows **Matthew → Mark → Luke → John**, one section per calendar date. A new month continues the sequence instead of restarting a chapter or jumping to a new book. This is a full year of readings, not a cover-to-cover Bible plan.

The [2027 catalog](./2027-monthly-bible-study.json) is the shared source of truth. Each entry has a stable ID, local calendar date, book, chapter, inclusive verse range, and optional-reading reflection prompt. Every reading has a short editorial title. It describes the passage in our own words: it is not Scripture text or a translation's section heading. If a title is ever missing, use the Scripture reference as the section label. Later months reuse observation prompts on purpose so they guide reading rather than supply interpretations. The plan stores references and original prompts, not NIV text, edition headings, or illustrations.

| Month | Theme | Days | First reading | Last reading |
|---|---|---:|---|---|
| January | New Beginnings | 31 | Matthew 1:1–17 | Matthew 7:21–23 |
| February | Living the Kingdom | 28 | Matthew 7:24–29 | Matthew 13:47–52 |
| March | Faith in Practice | 31 | Matthew 13:53–58 | Matthew 21:23–27 |
| April | Faithfulness Under Pressure | 30 | Matthew 21:28–32 | Matthew 27:62–66 |
| May | Hope and Courage | 31 | Matthew 28:1–10 | Mark 6:45–56 |
| June | What Matters Most | 30 | Mark 7:1–23 | Mark 12:38–40 |
| July | Ready to Follow | 31 | Mark 12:41–44 | Luke 4:14–30 |
| August | Listening and Trust | 31 | Luke 4:31–37 | Luke 9:43–50 |
| September | Mercy in Action | 30 | Luke 9:51–56 | Luke 17:1–10 |
| October | Gratitude and Surrender | 31 | Luke 17:11–19 | Luke 23:50–56 |
| November | From the Empty Tomb to New Life | 30 | Luke 24:1–12 | John 8:1–11 |
| December | Light, Love, and Abiding | 31 | John 8:12–20 | John 17:20–26 |

January 31 is **Matthew 7:21–23**. February 1 picks up at **Matthew 7:24–29**. Day 365 is **John 17:20–26**. The next reading in sequence is **John 18:1–14**; do not auto-create or ship a 2028 plan from this pointer.

## Product handoff

- **Entry card:** Keep the existing **Prayer → Bible Study** location. January uses **New Beginnings** and the approved V3 styling, without Christmas graphics. Use one reusable entry card driven by month data; don't introduce new app navigation or require new visual assets for each later month.
- **Month overview:** Show the current month by device-local date and expose previous months for catch-up. List all readings for the selected available month, allow opening them out of order, and highlight today's date without forcing a streak. Start/Continue goes to the earliest incomplete reading in the selected month. A missed day does not remove the reading or reset progress.
- **Daily reading:** Open the existing Bible reader to the specified chapter and verse range and restore the study day on Back. Put the optional reflection after the passage entry point, not before it. Use the existing reader's translation/variants and display its note where supplied for readings flagged `showTranslationNote`. If the existing reader lacks a flagged passage or its note, show its reference and a graceful unavailable state; do not substitute unlabeled text or block the rest of the plan.
- **Private reflection and progress:** Use existing app-private storage/progress handling with a new namespace keyed by stable catalog ID. Notes must not auto-post, auto-share to Circles, or auto-create Journal entries. Save edits separately from completion, preserve state across restarts and month changes, and require no reflection to mark complete.
- **Completion and rollover:** Use the approved completion state; honor the platform's motion accessibility setting. Marking complete is idempotent. Offer the next section; when the next month is not yet surfaced, keep the completed month available and retain its progress. The next month's card must never discard unfinished items from the prior month. After the end of 2027, preserve 2027 as an archive; never repeat it silently.
- **Christmas regression:** Preserve existing Christmas content, navigation, progress and reflection records. The new monthly plan must not replace or reinterpret the legacy Christmas plan ID.
- **Design handoff:** Use the approved Monthly Bible Study V3 designs. Exact frame link to be added to the implementation tickets before visual sign-off; do not substitute the Christmas or January Reflections designs.
- **Not included:** No new service, automatic public sharing, new streak rules, or store release in this handoff. Use the existing reader and storage integration and document any platform limitations.

## Validation

- Validate 365 unique ISO dates and IDs, all 12 months, 28 February days, January parity, positive inclusive range bounds, and sequential reading across chapters/books and months.
- Test Dec 2026 → Jan 2027, Jan 31 → Feb 1, Feb 28 → Mar 1, and Dec 2027 → unavailable 2028/default archive. Test time-zone change, missed days, archived notes, process restart, offline catalog access, existing offline reader behavior, and app upgrade with Christmas data present.
- Check large text, screen-reader labels, reduced motion, and back navigation on both platforms.
- Section boundaries checked against [Matthew](https://www.biblegateway.com/passage/?search=Matthew+1-5&version=NIV), [Mark](https://www.biblegateway.com/passage/?search=Mark+16&version=NIV), [Luke](https://www.biblegateway.com/passage/?search=Luke+22-23&version=NIV), and [John](https://www.biblegateway.com/passage/?search=John+17-18&version=NIV) in the NIV edition. Headings that cross chapters are split at chapter boundaries to keep one chapter section per day. Longer-ending and manuscript-note passages are kept in sequence and flagged for the reader.
