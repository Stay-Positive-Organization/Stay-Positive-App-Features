# Android Community Circles

**Status:** Product decisions updated December 18, 2026. Editable V3 screens are available for review. Click-through wiring and implementation are not complete.  
**Feature area:** Community, Android (Kotlin)  
**Tracking:** [Android community planning issue #620](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/620)

## Product direction

A Circle is a private, invite-only group, not an activity type. Members of the same Circle can share from any Stay Positive activity they choose, such as an affirmation, a journal excerpt, a Bible verse, or a challenge milestone. There are no Stories, public feeds, or automatic activity posts. Use seven daily gratitude prompts to test the retention loop, not to restrict what Circles can do.

## Entry, profile, and membership

- Add a **Community Circles** card on Home; leave the existing bottom navigation unchanged. The landing screen offers **Create a circle** and **Join with an invite**. Show existing Circles when present.
- The creator names the Circle and does not have to choose a template. Reuse the existing profile photo and add a short bio, with visible fields labeled in UX. No public member directory or friendship prerequisite.
- An invite must be accepted before access is granted. Only the creator can invite by default. The creator can grant or revoke **Can invite** for individual members without granting other admin powers. Handle pending, expired, and revoked invites, plus leaving and removing members.

## Sharing and discussion

1. A member can finish or save an activity privately, or deliberately select **Share to Circle**. Select the destination Circle, then choose an **Excerpt** or the **Whole entry**, where applicable, without changing the private original.
2. Preview the exact content and audience before **every** post. **Current members only** is the default: limit access to people who were members when the post was shared and are still active. The author can explicitly choose **Current and future members**. New invitations never broaden older current-members-only posts.
3. **This entry only** is the default sharing preference. **This month** and **Future entries for this activity** remember the Circle and offer the sharing flow for later entries in that activity, through the end of the month or until turned off. These settings never publish, carry over a prior excerpt, or share past entries. The member must preview and confirm each share and can always keep an entry private. Turning a preference off does not remove older posts.
4. A podcast episode is a shareable post: paste an episode link and optionally add a takeaway or discussion question. Members can open the episode externally and discuss it in comments. No connected podcast account, listening-history import, or automatic posting.
5. Active members who can see a post can comment or react. Authors can edit or delete their own posts. Edits affect only the shared copy. Deleting the post removes the discussion from the Circle without deleting the private original. Preserve the post’s audience when editing text.

### Two sharing actions

- **Share** uses existing outside-sharing behavior and exports. Keep any existing share targets. Where both actions appear together, show a filled **Share** and an outlined **Share to Circle**. A compact Circle icon is a future design option, not a requirement.
- **Share to Circle** opens the same private composer from each eligible activity. The entry point belongs on the selected item (for example a verse, affirmation, saved journal entry, session, book, or milestone), not the activity history. The composer handles Circle selection, content selection, audience, preview, and confirmation.
- **Optional Circle invitation:** an inviter with permission can preview and externally share an invitation separately from the standard export. The link landing page shows only an approved teaser, generic by default. It prompts the recipient to open or install Stay Positive and accept the invitation after signing in. The full post and comments stay private until both membership and the post audience grant access. An invitation never expands an existing current-members-only post. Expired or revoked links must not expose private information.

### Writing a comment

- **Add a comment** focuses the composer and opens the keyboard. Keep the post and discussion above it. Disable **Post** until there is non-whitespace text.
- On success, show the reply in the same discussion. On failure, keep the draft and offer **Retry**. Authors can edit or delete their own comments. The comment audience cannot be broader than its parent post.

## Privacy and release gates

- Treat posts as separate copies, never as a link to a private source. Apply membership and post audience checks to reads, writes, comments, reactions, links, notifications, and caches. Pending invites, booted members, and former members must not have access. Never expose content or comment previews to an ineligible audience.
- Design and verify report, block, account removal, participation eligibility, moderation permissions, notification privacy, and membership changes before release. Keep report details confidential. Resolve same-Circle blocking, rejoin access and owner handoff explicitly before implementation.
- Mutual friendship is a separate, later feature. One accepted request would form a mutual connection but would not expose Circle-only or private content. No DMs, public rankings, or auto-shared progress in v1.

## Figma: V3 handoff and review

Prototype **Home card → Create or join → Select activity to share → Excerpt or whole entry → Preview and choose audience → Share → Discuss**. Include a podcast-link example and show post edit/delete, creator invitation delegation, and the private path for an activity with a saved preference. Use the editable [V3 Community Circles section](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3548-1673) as the design source. It includes the unchanged V3 Home layout with a proposed Circles card on a copy, and examples from existing Bible and Journal screens.

- [Activity entry points and shared composer states](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3556-1753)
- [Outside sharing and invite-recipient flow](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3558-1788)
- [Comment composer and discussion states](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3562-1820)

Cover TalkBack and text scaling, invite errors, posting failure/offline, empty states, and audience changes. In the review, check that a new member sees a post marked for future members but not a current-members-only post, that an excerpt today does not expose the full next entry, and that a podcast discussion does not expose listening history. Review the clickable UX under [#628](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/628) before implementing backend and Android work.

## How we’ll test retention

Compare the same seven prompts with Circles vs a solo challenge. Agree on cohorts and how to avoid overlapping invites before rollout. Measure the share of participants who are active at least once in days 8–14 after assignment, showing cohort sizes and treating small samples as directional. Use joins, completed prompt days, and people who share or reply to learn where the experience works or stalls. Look at report and notification feedback as safety signals. Keep event data minimal: never send user-written text, religious reflections, private content or identifiers for items to analytics.

## Linked work

- [UX: Figma prototype and design review (start here) (#628)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/628)
- [Backend: membership, prompts and sharing permissions (#629)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/629)
- [Android: profile, Circle and sharing screens (#630)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/630)
- [QA: privacy and moderation release gate (#631)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/631)
- [Pilot: week-two return compared with solo (#632)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/632)
- [Later: mutual friends and direct sharing (#633)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/633)
- [Later: dedicated Bible study, meditation and book-circle experiences (#634)](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/634)
