# Home Screen Widgets

**Last Updated:** December 8, 2026
**Status:** Planned
**Feature Area:** Home

## Overview

Four Android home-screen widgets bring Stay Positive content to the device home screen without opening the app: Affirmation of the Day, Your Streak, Today's Verse, and Quote of the Day. A new in-app "Add to Home Screen" screen lets users add any of them with one tap, since most users never discover widgets through the system's own long-press-to-add picker.

This closes the brainstorming in [#608](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/608). Initial UX concepts are in Figma under **Notifications and Widgets**:

- [Affirmation widget concepts](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3463-1673) — Compact, Default, Expanded, and an explored (not used) locked state
- [Streak · Verse · Quote concepts](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3468-1673)
- [Add to Home Screen picker](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3473-1673)

---

## Goal

Give users a reason to return to Stay Positive without opening the app, and make the app's existing daily content (affirmations, verse, streak, quote) visible throughout the day.

---

## Free vs Premium

All four widgets, and the Add to Home Screen picker, are **fully free**. No widget is Premium-gated and no widget has a per-instance configuration screen — each is zero-config.

---

## The four widgets

### 1. Affirmation of the Day

| | |
|---|---|
| Sizes | Compact 2×2, Default 4×2, Expanded 4×4 |
| Content | `DailyAffirmationCampaignRepository.getEntryForToday()` when a campaign is active, else `ScriptureAffirmationRepository` rotated by day-of-year |
| Refresh | A manual refresh icon re-rolls within the same day; a daily job refreshes the assigned affirmation at local midnight |
| Tap | Opens the app to that affirmation |

The Expanded size adds the reflection prompt line, matching the Scripture Affirmations card style (cream/white card, sage border, Alegreya/Montserrat, gold accents).

### 2. Your Streak

| | |
|---|---|
| Sizes | Compact 2×2, Default 4×2 |
| Content | The same streak count as the Your streak screen ([streaks.md](streaks.md)) |
| Refresh | No manual refresh — updates when a new activity is logged, or on a periodic background refresh |
| Tap | Opens Your streak screen |

Visual style matches the app's actual streak hero card (dark green, flame icon, large count) rather than the lighter affirmation-family styling.

### 3. Today's Verse

| | |
|---|---|
| Sizes | Compact 2×2, Default 4×2 |
| Content | The same verse shown on the Home Today's Verse card for the current slot ([todays-verse.md](todays-verse.md)) |
| Refresh | No manual refresh — label swaps Morning / Evening / Night automatically with the slot |
| Tap | Opens the in-app Bible reader at that passage |

**Open question:** the current `DailyVerseRepository` code uses a MORNING/EVENING/NIGHT three-slot rotation falling back to `ScriptureAffirmationRepository`, while `todays-verse.md` specifies a two-slot (morning/evening) mood-aware NIV catalog. These need to be reconciled by product/engineering before BE-25 is built, so the widget and the Home card never show different verses for the same moment.

### 4. Quote of the Day

| | |
|---|---|
| Sizes | Compact 2×2, Default 4×2 |
| Content | `QuotesRepository.getTodayQuote()` — the same "Words to carry" quote shown on Home, attributed to Seeds for Life |
| Refresh | No manual refresh — one quote per day, matching the Home card |
| Tap | Opens the Home "Words to carry" card / Seeds for Life Instagram, per [Quotes Home.md](Quotes%20Home.md) |

---

## Add to Home Screen picker

A new screen under **Settings → Notifications and Widgets** lists all four widgets with a small preview and an **Add to Home Screen** button on each.

- Tapping the button calls `AppWidgetManager.requestPinAppWidget()` (Android 8.0+), which triggers the system's own pin-confirmation — no custom permission screen is needed, since Android widgets have no OS-level consent prompt the way notifications do.
- Where `isRequestPinAppWidgetSupported()` is false (older OS versions, some launchers), the screen shows "long-press your home screen → Widgets → Stay Positive" instructions instead.
- Users can still always add any widget the standard Android way, independent of this screen.

---

## Streak activity logging

Opening the Today's Verse widget content, or the Quote of the Day widget's "See more" action, should log the same streak activity (`DAILY_VERSE`, `QUOTE`) as doing the same thing on Home — a widget tap is a real activity, not a separate code path. Merely seeing a widget update (no tap) does not count, consistent with how seeing the Quotes card on Home doesn't count today.

---

## Analytics

```text
widget_pinned          { widgetType }
widget_pin_failed      { widgetType }
widget_removed         { widgetType }
widget_tapped          { widgetType }
widget_refresh_tapped  { widgetType }   // affirmation widget only
```

`widgetType`: `affirmation`, `streak`, `verse`, `quote`. Never log affirmation, verse, or quote text — only which widget and what action, matching the no-private-content rule the rest of Home follows.

---

## Accessibility

- Widgets are read by the system launcher, not the app's own accessibility tree — keep text contrast and touch-target sizing consistent with Android's widget guidelines (minimum 1 grid cell ≈ 40dp touch targets for the refresh icon and the whole tappable card).
- The Add to Home Screen picker follows the same accessibility rules as the rest of Settings (descriptive content descriptions, 44×44dp touch targets, visible focus state).

---

## Implementation issues

| | Frontend | Backend |
|---|---|---|
| Affirmation of the Day | [FE-36 #609](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/609) | [BE-23 #610](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/610) |
| Your Streak | [FE-37 #611](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/611) | [BE-24 #612](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/612) |
| Today's Verse | [FE-38 #613](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/613) | [BE-25 #614](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/614) |
| Quote of the Day | [FE-39 #615](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/615) | [BE-26 #616](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/616) |
| Add to Home Screen picker | [FE-40 #617](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/617) | [BE-27 #618](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/618) |

Each frontend/backend pair can be picked up independently — the backend tickets mostly confirm/reuse existing repositories and data (no new RTDB schema), so a single developer could also take both halves of one row without blocking on the others.
