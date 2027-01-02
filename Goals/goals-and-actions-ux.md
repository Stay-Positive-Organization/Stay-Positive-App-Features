# Goals & Actions: approved UX and developer handoff

**Status:** UX approved by Evelise Guenda on December 28, 2026. Built on iPhone, sub-goals included since December 30, 2026. Not built on Android yet.  
**Platforms:** Android and iOS, one shared design. Adapt only for real platform or accessibility differences.  
**Design:** [Figma › Goals & Actions · V3](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3732-3165)  
**Product decisions:** [goals-and-actions.md](goals-and-actions.md) and [subscription tiers](../Premium/subscription-tiers.md). Where this document and the product brainstorm differ on behavior, this document wins.

People write a goal, say why it matters, and do small actions toward it. Every action belongs to a goal or to **Random things**.

## 1. Screens

Figma is the source of truth for visuals.

| Area | Screens |
|---|---|
| Home | [Home with Today's Actions][home] · [every state of the card][homestates] |
| Main tabs | [Today][today] · [Today, nothing yet][todayempty] · [Week][week] · [Week, a past day][weekpast] · [Goals][goals] · [Progress][progress] |
| Goals | [Goal detail][goaldetail] · [Create or edit][goaleditor] · [Update a milestone][milestone] · [Finish or archive][finish] · [Delete][delete] · [Achieved][achieved] · [Achieved and archived][archive] |
| Sub-goals | [Goal detail with sub-goals][subdetail] · [New][subnew] · [Edit or remove][subedit] · [Today][subtoday] · [Add an action][subadd] · [All options][suboptions] · [Choose a sub-goal][subpick] · [Rules][subrules] |
| Actions | [Quick add][add] · [All options][options] · [Repeat][repeat] · [Premium schedule][custom] · [Link an app activity][picker] · [Action detail][detail] · [Move][move] · [Edit a repeating action][editrepeat] · [Reminders][reminders] |
| Plans and AI | [Goal limit][limitgoals] · [Action limit][limitactions] · [After Premium ends][overlimit] · [Month and year][premiumprogress] · [AI consent][aiconsent] · [AI review][aireview] · [AI unavailable][aioff] |
| First time | [Choose what matters][first1] · [One small action][first2] · [Practice][first3] · [Goal ready][first4] |
| Rules | [Rules board][rules] |

## 2. Where it lives

- **Home:** the **Today's Actions** card sits right below Today's Verse, or below **For your heart today** when that replaces the verse. It shows the next open action for up to 3 goals or groups.
- **Explore more:** a **Goals & Actions** row, available on every plan.
- No new bottom navigation tab.
- Inside the feature: **Today, Week, Goals, Progress**.

## 3. Rules

### Goals and Random things

- When adding an action, people choose a goal or **Random things**. Random things never count toward a goal.
- A goal card shows today's actions and the milestone. Goals with nothing today stay visible, below the active ones.
- A goal has no checkbox. Finishing actions fills its progress; only the person can mark it achieved.
- Order in Today: by goal, in the order people arrange them, with Random things last. Inside each: morning, afternoon, evening, any time. After that: High, Medium, Low, then no priority.

### Sub-goals

- A goal can be split into up to 20 sub-goals, on every plan. A sub-goal is only a name that groups actions: no milestone, date or checkbox.
- Every action in a sub-goal has its own schedule, time of day and reminder. An action can also sit directly under the goal.
- Actions in sub-goals count toward the goal's action limit.
- Moving an action to another goal clears its sub-goal. Removing a sub-goal keeps its actions in the goal.
- Today groups a goal's actions by sub-goal, with those directly under the goal first. Sub-goals with nothing due are left out.
- They are not the same as smaller steps (Premium), which follow their action's schedule.

### Repeating

| Plan | Schedules |
|---|---|
| Free and Ad-free | Once, every day, weekdays, weekends, every week |
| Premium | Also chosen days (such as Mon, Wed, Fri), every two weeks, monthly and any other schedule |

- Every week repeats on the weekday of the start date. Weekends means Saturday **and** Sunday, one each.
- Monthly on the 29th, 30th or 31st uses the last day of a shorter month.
- Editing a repeating action asks **Just this one** or **This and future ones**. The past never changes.
- Smaller steps (Premium subtasks) follow their action's schedule and start fresh each time. Finishing every step checks off the action.

### Missed, moved and skipped

- Nothing rolls over or piles up. Today asks once about yesterday's: **Do it today**, **Skip it** or **Leave it**. Anything older stays in history as "Not done".
- Moving moves only that one occurrence. Don't offer a day that already has the same action.
- Every check-off, skip and move shows a message with **Undo**. Check-offs from the last 7 days can also be changed in Week.
- Never use guilt language.

### Days and time zones

- A day ends at local midnight, the same as streaks. An action belongs to a date, not a moment.
- Upcoming actions follow the phone's current time zone. Past check-offs keep the date they were made on.
- The week runs Sunday to Saturday.

### Counting progress

- **Showing up** = done ÷ (done + not done). Leave out skipped, upcoming and still-open actions today. A moved action counts on its new day.
- **Milestones** are a number with a unit (6 of 21 chapters) or a yes/no step. Reaching one never marks the goal achieved.

### Streaks

- Checking off any action, Random things included, counts as activity for the day it is **checked off**.
- Checking off yesterday's action today counts for today. It doesn't repair a missed day.
- Skipping doesn't count. Undo takes the credit back, but the day still counts if the person did anything else that day.

### Reminders

- One reminder each for **morning, afternoon and evening**, covering everything due then. No exact times for single actions.
- Default times: 8:00 AM, 1:00 PM and 6:00 PM. People change them on the existing **Reminders** tab in Notifications, never between 10 PM and 7 AM.
- Up to three a day, separate from the two a day in [Notifications](../Home/Notifications.md).
- No reminder if everything in that part of the day is done, skipped or moved.
- Ask for notification permission only when someone adds their first reminder.
- People can hide action names on the lock screen. Then the reminder only says that actions are waiting.

### Automatic check-off

| Linked activity | Counts when | Android today | iPhone today |
|---|---|---|---|
| Guided Prayer | The prayer reaches its end | Ready: `GuidedPrayerActivity` | Ready: `GuidedPrayerViewModel.finish()` |
| Bible Study | The day is marked complete | Ready: `MonthlyStudyReadingViewModel.markComplete()` | Ready: `BibleStudyProgress.setComplete` |
| Meditation | It reaches the end, with at least half really played | Ready: `MeditationSessionTracker` | **Needs work:** the 90% check can be reached by jumping ahead |
| Journal | An entry is saved | Ready | Ready |
| Mood check-in | A mood is saved | Ready | Ready |
| Reset Routine | The whole routine is finished | Ready: `ResetCompletion` | Ready: `ResetCompletion` |
| Affirmations | **Not decided** | No guided session | Session exists, but only its start is recorded |

- Opening a screen never counts.
- One finish checks off every action due today that is linked to that activity. Repeats the same day do nothing.
- If someone unchecks it by hand, it stays unchecked for that day.
- Only a "finished" signal is used. Never read journal, prayer or mood content.

### Limits and plans

| | Free and Ad-free | Premium |
|---|---|---|
| Active goals | 3 | Unlimited |
| Active actions per goal | 7 | Unlimited |
| Random things | 7 | Unlimited |
| Milestones | 1 per goal | Multiple |
| Progress | Today and week | Also month and year, history and insights |
| Smaller steps, custom schedules, AI ideas | No | Yes |

- An action uses one slot however often it repeats. Finishing a one-time action, or archiving, frees the slot. Restoring or moving to another goal needs a free one.
- Limits belong to the account, not the phone. The server has the final count.
- If two phones, or one offline, go over the limit, keep everything and only pause new ones.
- Linked vision boards and personal affirmations use the allowance they already have.
- **After Premium ends:** everything stays viewable, editable and checkable. Custom schedules keep running. Creating and restoring pause until under the limit. Never delete anything.

### First time

- Four short steps the first time someone opens Goals & Actions: choose a goal, add one small action, practice checking off and skipping, see the goal.
- Practice items are never saved, and never count toward limits, progress or streaks.
- It can be skipped, and replayed from Settings.
- No rating request and no upgrade screen.

### AI ideas (Premium, optional)

- Ask for consent first. It sees only that goal's title, category and purpose; never journal, prayers, moods, notes or other goals.
- Nothing is saved until the person reviews and adds it.
- If AI is declined or unavailable, writing your own always works.

## 4. Sync, privacy and accessibility

- Works offline, then syncs. The latest change wins, and one occurrence can only be done once.
- Only the owner can read their goals and actions. Deleting the account deletes all of it.
- Analytics get counts and types only, never titles, purposes, notes or verses.
- Touch areas of at least 48dp on Android and 44pt on iPhone. Text grows to 200%. State is always shown by an icon or words as well as color.
- TalkBack and VoiceOver read the action, its goal and whether it is done, skipped or not done.

## 5. Shared data

Both apps read and write the same documents under `users/{uid}` in Firestore. This is the shape the iPhone app saves and the server checks ([rules](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/blob/main/firestore.rules)); Android uses the same one. Days are `yyyy-MM-dd` text without a time, moments are milliseconds. Leave out a field that has no value. When editing, keep the fields an app doesn't show or know yet, so one phone never erases what the other saved.

**`goals/{goalId}`**

| Field | Value |
|---|---|
| `title`, `category`, `purpose`, `affirmation`, `notes` | Text. The title is required. `notes` holds up to 4,000 characters |
| `state` | `active`, `achieved` or `archived` |
| `stateChangedOn`, `targetDate` | Day |
| `milestones` | List of `id`, `title`, `kind` (`number` or `step`), `current`, `target`, `unit`, `updatedAt`, `reachedOn` (day) |
| `verse` | `reference`, `text`, `version` |
| `usesVisionBoard` | Shows the one board from Reset, not a copy |
| `subgoals` | List of `id`, `title`, up to 20. Leave out when empty |
| `order`, `achievedCount` | Whole number |
| `createdAt`, `updatedAt` | Moment |

**`goalActions/{actionId}`**

| Field | Value |
|---|---|
| `name`, `notes` | Text. The name is required |
| `goalId` | Leave out for Random things |
| `subgoalId` | The `id` of one of the goal's `subgoals`. If missing, or no longer in the goal, the action sits directly under the goal |
| `partOfDay` | `morning`, `afternoon`, `evening` or `any` |
| `priority` | `none`, `high`, `medium` or `low` |
| `minutes` | Whole number |
| `activity` | `guided_prayer`, `bible_study`, `meditation`, `journal`, `mood_checkin` or `reset_routine` |
| `steps` | List of `id`, `title`, `notes` |
| `startDate` | Day |
| `schedule` | `kind` (`once`, `daily`, `weekdays`, `weekends`, `weekly`, `custom_weeks`, `custom_months`), `interval`, `weekdays` (1 is Sunday), `monthDay`, `ends` (day) |
| `hasReminder` | Yes or no. Never with `any` |
| `state`, `stoppedOn` | `active` or `archived`, and the first day it was no longer due |
| `pauses` | List of `from`, `to`: the days it was archived |
| `earlier` | Oldest first: the details, `schedule` and `startDate` that applied through `until`, so the past never changes |
| `createdAt`, `updatedAt` | Moment |

**`actionDays/{actionId}_{yyyy-MM-dd}`**, one occurrence

| Field | Value |
|---|---|
| `actionId`, `date` | The same as in the ID |
| `status` | `open`, `done`, `skipped` or `moved` |
| `by` | `hand` or `auto` |
| `checkedOn` | The day it was checked off, which the streak counts |
| `movedTo`, `movedFrom` | Day |
| `left` | "Leave it" was chosen for yesterday's question |
| `wasUnchecked` | Unchecked by hand: not checked off automatically again that day |
| `doneSteps` | IDs of finished smaller steps |
| `changes` | "Just this one": the action's details for this day |
| `updatedAt` | Moment |

- The fixed occurrence ID is what stops two phones, or a repeated finish signal, from counting the same action twice.
- Only store occurrences someone touched. Work out upcoming and "Not done" ones from the schedule.
- Both apps and the server run the same [schedule test cases](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/blob/main/functions/goals/goal-schedules.json), so they always agree on which days are due.

**What the server does**

- Only the owner can read or write these. The latest change wins: one made more than five minutes earlier than the saved one is refused.
- Without Premium it refuses a new or changed Premium schedule, a second milestone, and new smaller steps. What was there when Premium ended stays valid.
- It has the final count of active goals and actions. Over the limit, it archives the new one, with everything in it, and never deletes. A finished one-time action gives its place back.
- When a goal is closed or deleted, actions still active in it are archived.
- Reminder times and "hide names" are in the Realtime Database, at `notificationSettings/actionReminders`: `morning`, `afternoon`, `evening` (`HH:mm`) and `hideNames`. The notification type is `action_reminder`.

## 6. What else changes

- **Streaks:** new activity `GOAL_ACTION`. Undo needs a way to take back a day, which neither app has today. See [Streaks](../Home/Streaks.md).
- **Notifications:** three new reminder types that don't count toward the two a day. The footer on the Reminders tab changes in both apps. See [Notifications](../Home/Notifications.md).

## 7. Still to decide

| Question | Proposed |
|---|---|
| What counts as finishing Affirmations? | Leave Affirmations out of the activity picker at launch, on both phones, until this is decided. |

## 8. Build order

1. **Backend:** shared data, limits and privacy rules, then reminders.
2. **Each app:** data and schedules, then Goals, Actions, Today and Week.
3. **Each app:** Home, first time, Progress, streaks and automatic check-off, reminders, limits and Premium.
4. **QA** on both apps with the same account.
5. **Later:** AI ideas.

Release on both platforms together when possible, since the data is shared.

## 9. Implementation issues

**Server, for both apps:** [#772](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/772) shared data, limits and privacy · [#773](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/773) reminders

| Work | Android | iPhone |
|---|---|---|
| Data, sync and schedules | [#774](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/774) | [#290](https://github.com/Stay-Positive-Organization/StayPositive-IOS/issues/290) |
| Goals | [#775](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/775) | [#291](https://github.com/Stay-Positive-Organization/StayPositive-IOS/issues/291) |
| Add, repeat and edit actions | [#776](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/776) | [#292](https://github.com/Stay-Positive-Organization/StayPositive-IOS/issues/292) |
| Sub-goals | [#791](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/791) | [PR #312](https://github.com/Stay-Positive-Organization/StayPositive-IOS/pull/312) |
| Today and Week | [#777](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/777) | [#293](https://github.com/Stay-Positive-Organization/StayPositive-IOS/issues/293) |
| Home card and Explore more | [#778](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/778) | [#294](https://github.com/Stay-Positive-Organization/StayPositive-IOS/issues/294) |
| First-time steps | [#779](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/779) | [#295](https://github.com/Stay-Positive-Organization/StayPositive-IOS/issues/295) |
| Progress and streaks | [#780](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/780) | [#296](https://github.com/Stay-Positive-Organization/StayPositive-IOS/issues/296) |
| Automatic check-off | [#781](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/781) | [#297](https://github.com/Stay-Positive-Organization/StayPositive-IOS/issues/297) |
| Reminders | [#782](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/782) | [#298](https://github.com/Stay-Positive-Organization/StayPositive-IOS/issues/298) |
| Limits and Premium | [#783](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/783) | [#299](https://github.com/Stay-Positive-Organization/StayPositive-IOS/issues/299) |
| QA before release | [#784](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/784) | [#300](https://github.com/Stay-Positive-Organization/StayPositive-IOS/issues/300) |
| AI ideas (later) | [#785](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/785) | [#301](https://github.com/Stay-Positive-Organization/StayPositive-IOS/issues/301) |

[home]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-4425
[homestates]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-4627
[today]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-4810
[todayempty]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-5010
[week]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-5050
[weekpast]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-5274
[goals]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-5464
[progress]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-5574
[goaldetail]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-5759
[goaleditor]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-5874
[milestone]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-5985
[finish]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-6041
[delete]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-6081
[achieved]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-6118
[archive]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-6142
[subdetail]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3760-3360
[subnew]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3760-3553
[subedit]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3760-3590
[subtoday]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3761-3165
[subadd]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3761-3354
[suboptions]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3761-3419
[subpick]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3761-3552
[subrules]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3761-3632
[add]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-6185
[options]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-6244
[repeat]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-6372
[custom]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-3165
[picker]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-3236
[detail]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-3341
[move]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-3449
[editrepeat]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-3500
[reminders]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-3536
[limitgoals]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-3600
[limitactions]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-3629
[overlimit]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-3658
[premiumprogress]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-3747
[aiconsent]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-3868
[aireview]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-3907
[aioff]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-3969
[first1]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-3995
[first2]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-4045
[first3]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-4102
[first4]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-4146
[rules]: https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3733-4206
