# Android Community Circles

**Status:** Proposed first release, ready for UX exploration. Implementation starts after design review.  
**Feature area:** Community, Android (Kotlin)  
**Tracking:** [Android community planning issue #620](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/620)

## The retention bet

Give people a small group they want to come back to, not an empty feed or another place to scroll. Start with a **7-day gratitude challenge** in an invite-only Circle. A prompt gives members something to reflect on; a reply gives them a reason to come back. Validate that loop before adding a feed, friend graph, or more content formats.

## What a member does

1. **Set up a basic profile.** Reuse the existing photo and add a short bio. No public people directory in the pilot. The design must state which fields are visible to accepted co-members.
2. **Join a Circle.** Receive and accept an invitation into a small, private group. Pending invites do not grant access. The owner can invite or remove members, and members can leave. There is no need to add anyone as a friend first.
3. **Open today’s prompt.** Example: “What’s one small thing you’re grateful for today?” A prompt is a starting point for reflection, not a posting requirement. Show the current prompt and its thread, plus a way to revisit previous days agreed in UX.
4. **Choose what to share.** Select **Done privately** to record completion without publishing a response or completion to the group, or **Share to this circle** to preview exactly what will be visible and confirm. A member can also choose an existing Bible verse in the reader and **Share to Circle** with an optional note.
5. **Encourage each other.** Circle members can reply or react to shared items. Keep discussion under the prompt or share rather than adding a separate group chat. Allow members to delete their own shares/comments, report harmful content, and block a person.

An example: Eve and a friend accept a gratitude Circle invite. Eve taps **Done privately** and nothing about that check-in is posted. Her friend deliberately shares a reflection, and Eve can reply. Someone who knows either person but has not joined the Circle sees neither post nor reply.

## Two distinct kinds of connections

| Connection | What creates it | What it grants |
| --- | --- | --- |
| Circle membership (v1) | Each person accepts an invite into a Circle. | Active membership to see and participate in that Circle. It does not make all members friends. |
| Mutual friendship (later) | One person requests, the other accepts; one mutual relationship. | Each person can choose to share explicitly with friends. It does not grant access to a Circle, private notes, or activity by default. |

The current design direction is **Circle first, mutual friends later**, superseding earlier one-way following and follower-feed proposals for the first release. One accepted request would form the mutual connection; users would not have to follow each other separately. Model the two connections independently; the pilot does not require a graph database.

## Privacy and safety boundaries

- Circle content is visible only to active members of the chosen Circle. Preview the audience and the exact content before each share. A pending invitation, following someone, or having a link is not enough.
- Never publish from private journals, prayers, notes, listening/reading history, streaks, or Bingo by default. Nothing is silently posted when a challenge day is completed. Do not expose the original source note or a reference that would open it.
- Treat shared content as a deliberate, deletable copy. Agree in UX what happens to replies when a post is removed and how content is handled on account deletion; do not expose it to former members or outside the Circle.
- Enforce authorization on the backend for reads, writes, nested records and delivery; do not rely on the Android UI. Replicate the same access controls in notifications, opening links, authenticated cache and account switching.
- Before the pilot, define and verify block behavior between people in the same Circle, report confidentiality, who reviews reports, account and content removal, participation eligibility, and notification privacy. Keep the pilot invite-only and do not broaden access while any of these are unresolved. Route reports without making report details visible to Circle members.

## Figma: design first

- Reuse the existing profile photo and edit-profile patterns. Mock up bio editing, Circle discovery **via invite** rather than public search, pending/accepted/expired states, and a first-run empty state.
- Prototype `Invite → Accept → Open today’s prompt → Done privately or Share → Reply`, plus the Bible reader share-to-circle flow and a preview naming the specific Circle.
- Cover loading/offline, private vs shared status, no-members/no-replies, leave/remove/expired invite, report/block/delete, notifications and accessibility. Resolve which profile fields or older Circle posts new members can see, notification defaults, group size, time zone/day boundaries, participation rules, and owner handoff before implementation.
- Review clickable screens with Evelise. Then agree on the Firestore contract and split backend and Android implementation. The Figma file is a design-task deliverable; this document does not claim mockups exist yet.

## What can wait

- **More ways to do things together:** shared Bible studies with one passage and discussion prompt; invite someone to try a meditation; chapters and spoiler-safe replies in book circles.
- **Book progress and competition:** let members choose to show that they finished. Explore friendly races only as opt-in; no automatic progress or default public rankings.
- **Other shares:** member-written quotes and affirmations, chosen podcast or book recommendations, and deliberately selected streak/Bingo wins. Never automatically post activity.
- **Social expansion:** mutual friend requests and direct sharing after the pilot; no public feed, DMs, automatic activity feed, or public leaderboard in v1.

## How we’ll test retention

Compare the same seven prompts with Circles vs a solo challenge. Agree on cohorts and how to avoid overlapping invites before rollout. Measure the share of participants who are active at least once in days 8–14 after assignment, showing cohort sizes and treating small samples as directional. Use joins, completed prompt days, and people who share or reply to learn where the experience works or stalls. Look at report and notification feedback as safety signals. Keep event data minimal: never send user-written text, religious reflections, private content or identifiers for items to analytics.

## Linked work

- [UX: Figma prototype and design review (start here) (#628)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/628)
- [Backend: membership, prompts and sharing permissions (#629)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/629)
- [Android: profile, Circle and sharing screens (#630)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/630)
- [QA: privacy and moderation release gate (#631)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/631)
- [Pilot: week-two return compared with solo (#632)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/632)
- [Later: mutual friends and direct sharing (#633)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/633)
- [Later: Bible studies, meditations and book circles (#634)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/634)
