# Goals & Actions — goal-centered to-do list

**Status:** Initial product / UX brainstorm approved by Evelise Guenda on December 27, 2026. No implementation or live entitlement changes yet.  
**Platforms:** Android and iOS. Design the UX once as a shared mobile design; the Android parent coordinates this design and iOS implementation tickets will reuse it after UX approval. Platform-specific adaptation is only for genuine technical or accessibility differences.  
**Plan model:** [Free, Ad-free and Premium tiers](../Premium/subscription-tiers.md).

## 1. Purpose

Help people turn meaningful goals into intentional daily actions. This is not just a productivity checklist: users should reconnect with why a goal matters, see their vision, and celebrate the small steps they can control. Allow ordinary standalone tasks too. The inspiration is Eve's personal [to-do board](https://evelisekguenda.com/todo), especially Today, Week, recurring tasks, subtasks, and historical progress; the new feature is goal-centered and mobile-first.

Example:
- **Goal:** Grow closer to God.
- **Purpose:** Make time for faith consistently.
- **Daily actions:** Read today's Bible Study, pray, journal.
- **Vision:** A user-selected vision board, affirmation and Bible verse.
- **Progress:** Track consistency separately from whether a personal goal has been achieved.

## 2. Entry points and views

- **Home:** A small "Today's Actions" card with actionable checkboxes for today's scheduled tasks (including standalone tasks). Show a gentle completion count and a clear path to the full feature. Decide the exact space and number of preview items in UX.
- **Explore More:** "Goals & Actions" entry accessible on all plans. Do not add a new bottom-navigation tab.
- **Today:** Tasks due today in one place, showing the associated goal (if any), priority, active/completed state and due time/reminder where applicable. Include standalone tasks. Support manual check-off and undo.
- **Week:** Day-by-day scheduled actions, using the user's local dates, completion status, and existing task rhythm; allow adding and opening/rescheduling tasks.
- **Goals:** Goal cards and goal details, associated tasks, purpose, inspiration and milestones. Allow creating, editing, completing and archiving goals.
- **Progress:** Today's actions, weekly consistency and actual goal milestone(s). Advanced views gated by plan.

## 3. Goal profile

A goal has:
- Title and category (suggested categories: Faith, Health, Career, Finances, Relationships, Personal Growth; or a user-created category).
- Purpose / "Why does this matter to me?"
- Optional target date.
- Optional personal affirmation and optional Bible verse.
- Optional vision board: choose an existing board or upload one, honoring the account's existing vision-board limits. No duplicate allowance or required AI.
- Its associated tasks and manually updated milestones.
- Proposed states: active, achieved/completed and archived. Preserve past history when a goal is completed/archived; confirm precise edit and archive/delete UX before implementation.

Goal categories and inspirational fields are available to Free, Ad-free and Premium. No AI is required to create or personalize a goal. All sensitive goal content stays private by default.

## 4. Task setup

Fields:
- Task name.
- Associated goal, optional. No goal required for a standalone task.
- Due date/schedule and recurrence; notes; estimated duration; optional reminder.
- Optional priority (High, Medium, Low).
- Optional link to an existing Stay Positive activity (for example, Bible Study, Meditation, Journaling).
- Completion status stored per occurrence/date; historical completion stays visible subject to the plan's progress view.
- Premium: subtasks, custom repeat schedule and optional AI-generated task suggestions.

Tasks can be created manually on every plan, without AI. UX should make adding a task quick; optional fields can remain collapsed until needed. Users choose whether to attach an activity or a goal.

### Scheduling

Free and Ad-free preset recurrence:
1. Once
2. Daily
3. Weekdays
4. Weekends
5. Weekly

Premium also supports custom days, intervals (e.g., every two weeks), and monthly rules (e.g., first Monday). Subtasks are Premium only; explore inherited/custom schedules as part of UX, with independently scheduled occurrences handled consistently. Do not promise more precise recurrence controls until reviewed.

Recurring completions start fresh on the next scheduled date; they are not extra new tasks against the active-task limits. A missed task does not silently roll over or stack up. Users choose whether to reschedule, skip, or leave the missed occurrence in history. Show this without guilt, with an undo where practical. The next scheduled recurring occurrence still appears normally.

### Integration with app activities

A task can link to a supported existing activity. On completion in Stay Positive, the associated due occurrence is checked automatically. Standalone/unlinked actions can be checked manually. Do not infer completion from merely viewing a screen unless that activity's approved completion definition says so. The UX and backend must define activity-specific completion events, the mapping for multiple linked tasks, date/time-zone behavior, manual overrides, and idempotency across both platforms and repeated events. Never read or send sensitive journal/prayer text to infer task completion; use a minimal completion signal. A user can also open the linked activity from the task where supported.

## 5. Progress and motivation

Keep two distinct concepts:
- **Action consistency:** completed planned actions / relevant scheduled actions (e.g., 5 of 7 this week).
- **Actual goal progress:** user-updated milestone(s), where appropriate (e.g., saved $3,000 of a $10,000 target). Finishing a list of tasks does not assert that an external outcome was achieved.

Free and Ad-free include basic Today completion, weekly progress and **one manually updated milestone per goal**. Premium adds multiple milestones, monthly/yearly progress, detailed charts, completion history and deterministic insights from actions. Show standalone task completion separately or in the all-tasks view; do not count it toward unrelated goals. Make missed/skipped/rescheduled action treatment explicit when defining denominator and display (exclude future actions); avoid misleading completion percentages or punishing users for unplanned rest. No generative AI is necessary for charts or progress.

## 6. Entitlements

Ad-free is the same as Free except no ads; see the shared tier specification. All plan counters are account-level, in sync between Android/iOS, not per device.

| Capability | Free / Ad-free | Premium |
|---|---|---|
| Active goals | **3** | Unlimited |
| Active tasks linked to each goal | **7 per goal** | Unlimited |
| Standalone active tasks | **7** | Unlimited |
| Recurring task completions | Unlimited | Unlimited |
| Goal categories, purpose, affirmation, Bible verse, linked vision board | Yes; existing board/affirmation plan limits apply | Yes, existing Premium benefits |
| Manual task creation, notes, priority, due date, duration, optional reminders, app activity links | Yes | Yes |
| Recurrence | Five presets above | Presets + advanced customization |
| Subtasks | Not included | Yes |
| AI-generated task suggestions | Not included | Optional only, with consent |
| Basic action consistency | Today + weekly | All Free views |
| Goal milestones | **1 per goal**, manual update | Multiple |
| Advanced progress | Not included | Monthly/yearly charts, history, deterministic insights |

Completed or archived goals/tasks are not active allowance slots; their history is retained. Prevent counter duplication via repeat schedules, goal reassignment, multiple devices, archive/restore or simultaneous writes; define precise counting, downgrade/over-limit handling, and restore behavior before implementation. Do not delete user content or block viewing existing data because a subscription expires. Show count remaining, a respectful explanation and an upgrade path when a user reaches a limit. AI suggestions must not be needed for setting up goals/tasks; user reviews and approves any proposed actions, dates or schedules before saving.

## 7. Shared UX parent checklist (design once before implementation)

The checklist belongs to the [shared UX parent (Android #762)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/762). The duplicate [iOS #277](https://github.com/Stay-Positive-Organization/StayPositive-IOS/issues/277) is closed; create iOS development tickets only after approval of the shared UX.

- [ ] Design empty, populated, partial and completed Today's Actions Home card and Explore More row.
- [ ] Design Today, Week, Goals, Progress navigation with responsive mobile layouts.
- [ ] Design create/edit/complete/archive goal and goal detail with optional purpose, affirmation, Bible verse, vision board and milestone.
- [ ] Design standalone or goal-linked manual task editor, basic presets, Premium custom schedules/subtasks, reminder/priority/notes/duration, linked activity selector.
- [ ] Design task completion, undo, completed history, missed/reschedule/skip and repeating task behavior (no automatic pileup).
- [ ] Design Free/Ad-free usage/limit visuals and Premium upgrade states; preserve previous content on downgrade.
- [ ] Design progress dashboards that separate effort and outcome; clear empty/partial/future/over-limit states.
- [ ] Design optional AI task suggestions consent, preview/edit/accept/reject, failure and manual alternative. Do not promise AI usage quotas or costs before review.
- [ ] Validate supported app activity completion mappings and deep links; define account use, offline edits, schedule/time zone, sync, deduplication and privacy. Use owner-only private storage and minimal completion event signals.
- [ ] Review accessibility (screen reader checklist, dynamic text, contrast, keyboard/focus, non-color-only states) and Android/iOS parity.
- [ ] Get Evelise's UX approval and then create FE, backend, entitlement, scheduling/reminder, integration and QA implementation issues. No app code changes in this parent task.

**Open design decisions:** exact recurrence/time-zone edge cases; date/overdue and rescheduling behavior; priority ordering and default sort; milestone types/units; app completion mapping; limit enforcement/over-limit access; reminder permission and notifications; whether any advanced non-AI progress features need further plan distinctions. Build manual paths first; do not force AI or impose unapproved limits.
