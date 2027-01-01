# Stay Positive — Free, Ad-free and Premium tiers

**Status:** Product decisions approved by Evelise Guenda on December 27, 2026. UX designed and approved by Evelise Guenda on January 1, 2027. Not built yet.  
**Design:** [Subscription Tiers in Figma, Version 3](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3764-3165)  
**Platforms:** Android and iOS. The UX is designed once for both platforms under the shared [Android UX parent #761](https://github.com/Stay-Positive-Organization/Stay-Positive-Kotlin-App/issues/761); The duplicate [iOS #276](https://github.com/Stay-Positive-Organization/StayPositive-IOS/issues/276) is closed; create iOS development tickets after shared UX approval, using the same design and only platform-specific adaptation. This is the shared source of truth for the proposed entitlement changes. Existing feature specifications remain authoritative for interaction details not changed here.

## 1. Product principles

- Core spiritual and wellness practices are accessible for free. Limits are on extra customization, not on a person's ability to read the Bible, pray using available prewritten content, meditate from our library, check in, or write a normal journal entry.
- Premium must provide meaningful value even if someone never uses generative AI. Offer manual or rule-based paths wherever applicable. AI-only tools remain explicitly optional Premium benefits; no automatic AI processing of private content.
- Ad-free is a separate subscription for people who want the Free experience without ads.
- Refine and approve the UX before breaking the work into implementation tickets. No live subscription, billing, entitlement, or code changes are authorized by this specification alone.

## 2. Plans and approved U.S. target prices

| Plan | Monthly | Annual | Benefits |
|---|---:|---:|---|
| Free | $0 | $0 | Core experience with advertising and the limits below. |
| Ad-free (working name) | $2.99 | $19.99 | Same access and limits as Free; no ads. |
| Premium | $9.99 | $69.99 | Ad-free plus expanded customization, history, and optional AI features below. |

Annual discounts relative to twelve monthly payments: Ad-free 44%; Premium 41%. Prices are proposed targets in USD, not a live store update. Localized store price strings must remain authoritative. The 7-day free trial is for Premium only. The Ad-free tier never grants Premium feature entitlements.

For new buyers, Ad-free replaces the one-time Remove Ads purchase. People who already bought Remove Ads stay ad-free for good and don't need the Ad-free plan. Existing Premium and referral benefits are preserved.

## 3. Feature entitlement matrix

In every row, Ad-free has the same feature access and limits as Free, except advertising is disabled.

| Area | Free / Ad-free | Premium |
|---|---|---|
| **Reset Routine** | Set up, reorder, and complete routines; see activity-specific limits below. | Full customization; AI helpers optional. |
| **Virtual Library** | Add up to **3 new books per month from our catalog**; up to **7 notes per book**; manual text only. No photo uploads or Organize my notes. | Unlimited books and notes; own pictures; optional AI to organize. |
| **Affirmations** | Browse existing content; write up to **7 personal affirmations** across the account (not 7 extra ones in Reset). No AI generation. | Unlimited custom affirmations, favorites, guided affirmation sessions, optional AI generation. |
| **Advertising** | Free sees ads; Ad-free sees none. | No ads. |
| **Bible reader and Bible Study** | Read the Bible and access daily study plans; **unlimited personal Bible notes**. | Same, plus optional Discuss with Alex. |
| **Mood Tracking** | Daily check-ins and the most recent **7 days** of mood history. | Complete history, weekly/monthly trends and charts derived from recorded check-ins; no AI required. |
| **Talk with Alex** | Not included. | Optional AI companion, with explicit consent and clear labeling. |
| **Talk It Through** | Regular journaling is available; up to **3 saved Guided conversations per month**, typed. | Unlimited Guided conversations, Premium voice input, optional With Alex mode. |
| **Meditation** | Play all existing Stay Positive meditation content. | My Meditations: save favorites and add custom YouTube links. |
| **Guided Prayer** | Use existing prewritten non-AI prayers where offered. AI-generated Guided Prayer is not included. | Optional AI-generated Guided Prayer and additional prayer customization. |
| **For your heart today** | Today's Verse/general content. | Personalized daily recommendations, retaining a fully functional rules-based path using mood/preferences and existing content. No AI is needed to receive a recommendation. |
| **Manifestation Journal** | Up to **10 pages** (existing limit, separate from Reset vision boards). | Unlimited pages. |
| **Goals & Actions** | Up to **3 active goals** and **7 actions per goal**. See [Goals & Actions](../Goals/goals-and-actions-ux.md). | Unlimited goals and actions; subtasks. |
| **Voice dictation / photo transcription** | Manual text entry remains available; these add-ons not included. | Premium voice input and optional photo-to-text transcription where supported. No mandatory transcription. |

### PREMIUM badges

- Once someone has Premium, every **PREMIUM** badge disappears. Badges come back if Premium ends.
- On Free and Ad-free, a badge marks only what the plan doesn't include, such as Talk with Alex. Reset Routine and Virtual Library have no badge, because everyone can use them within the limits.

### Reset Routine details

- **Order:** Everyone can rearrange activities. Routine completion is unlimited for everyone; limits apply to content changes/creation, not doing the routine.
- **Prayer:** Free/Ad-free choose from the prewritten prayers, with at most **3 changes per 30 days**. The window is rolling: each change comes back 30 days after it was used. No limit on praying the chosen prayer. Premium can write their own or use optional AI, and change it anytime.
- **Chief Aim:** Free/Ad-free write their own, with up to **3 changes per month**. Several edits on the same day count as one. Premium can change it anytime, with optional AI help.
- **First setup:** choosing a prayer or writing a Chief Aim for the first time doesn't use a change.
- **Journaling:** Free/Ad-free can write freely or answer **prompts they type themselves**; no AI prompts, photos or voice. This is specific to the Reset activity, not the standalone Journal's existing free prompts. Premium adds AI prompts, photos and voice.
- **Affirmations:** Free/Ad-free can select existing affirmations and write their own, sharing the **7 custom affirmations** account-wide limit in the table. No AI generation.
- **Meditation:** Free/Ad-free choose only from the app's meditation library; Premium can add personal links.
- **Visualization:** Free/Ad-free can make up to **3 vision boards per month** from their own photos, without AI. They can't change the layout of a saved board or create custom visualization audio. Premium has no limit and can use optional AI to arrange photos; AI is never required for a board. This is separate from the Manifestation Journal's page limit.
- Apply the same entitlement decisions to Reset-related entry points rather than creating loopholes or duplicate allowances. The separate Daily Reset app-lock brainstorming ticket is not part of this implementation yet.

### Mood history details

A new screen, **Your check-ins**. The Android app already saves check-ins, but has no screen that shows them. [Design](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3773-3219).

- **Opens from Home**, with a **See your check-ins** link right under the mood check-in. Everyone sees the link, before and after checking in, with no Premium badge.
- **Free and Ad-free:** the last 7 days, today included. A note says older check-ins are kept, with **See Premium**.
- **Premium:** switch between **Week** and **Month**, and go back to earlier ones. Month shows a calendar and how many days each mood was chosen.
- Counts come only from saved check-ins. No AI.
- Days without a check-in say **No check-in**. Don't treat them as something missed.
- **No check-ins yet:** explain what will show here, with **Check in now**.

## 4. AI and privacy

Keep Talk with Alex, Discuss with Alex, AI Guided Prayer, AI note organization, AI affirmation generation, and photo-to-text transcription as explicitly chosen Premium experiences. Preserve existing separate consent interactions as applicable. A user must not be required to send their journal, notes, prayer text, or other sensitive content to an AI service to use their account or a manual feature. If an AI service is unavailable or declined, continue with manual text, prewritten prompts, prewritten prayers, or curated content wherever a non-AI path exists; communicate service failures without blocking unrelated activities.

### How people choose AI

- All AI helpers start **off**. After getting Premium, people choose **Choose AI helpers** or **Keep AI off**.
- In Settings, one switch shows or hides every AI button in the app. Below it, each helper has its own switch and says what it sends.
- Each helper asks once, before first use, and shows what it will and will never see. Talk it through, Organize my notes, photos and goal ideas keep their existing consent screens.
- With AI off, every Reset activity still works by hand.
- Turning photos into text counts as AI, so it's hidden when AI is off. Voice typing stays.
- If an AI service is unavailable, show a short message with **Try again** and the ways to continue without it.

What each helper sends:

| Helper | Sends |
|---|---|
| Talk with Alex | What the person writes, their first name and, when opened from the daily pick, their mood |
| Talk it through with Alex | That conversation |
| Discuss with Alex | The Bible chapter and their questions |
| Chief Aim drafts | Their answers and first name, plus the current draft when asking for a new version |
| Affirmation ideas | Their Chief Aim |
| Journal prompts | Their Chief Aim and current prompts |
| Organize my notes | The one note they choose |
| Pages from photos | The page they photograph, or its text |
| Goal ideas | That goal's title, category and purpose |
| Prayers | What they ask for (to confirm when built) |
| Vision board layouts | The photos on that board (to confirm when built) |

Build the consent screens before, or together with, the new plans.

No promise of unlimited AI use is made. Usage limits, operating costs, provider privacy terms, and safeguards for AI-only features are to be reviewed separately before implementation. Preserve the existing safety/privacy boundaries and crisis guidance for Alex. Mood charts and the standard daily recommendation selection should use recorded signals and deterministic logic, not generative AI.

## 5. How limits are counted

| Limit | Counts when | Comes back |
|---|---|---|
| New books, 3 a month | A book is first added. Moving it between lists doesn't count. Removing it doesn't give the addition back. | On the 1st |
| Talk It Through, 3 a month | A conversation is **saved**. Discarding is free, and a conversation is never cut off partway. | On the 1st |
| Vision boards, 3 a month | A new board is made | On the 1st |
| Chief Aim, 3 a month | The text is changed, at most once a day | On the 1st |
| Prayer, 3 per 30 days | Another prayer is chosen | 30 days after each change |
| Notes, 7 per book | Notes the book has now | When one is deleted |
| Own affirmations, 7 | Affirmations the account has now, across the app | When one is deleted |
| Manifestation pages, 10 | Pages the account has now | When one is deleted |

Limits belong to the account, not the phone. Show what's left before someone reaches a limit, when it comes back, and a way to continue for free. In Talk It Through, the crisis line link stays visible even when no conversations are left.

## 6. Plan changes, restore and offline

- **Your plan** opens from Profile, in its own row above Account that shows the plan's name. [Design](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3773-3589).
- **Your plan** shows the current plan, what happens next and when: renewing, free trial, canceled, payment problem, Remove Ads owner or referral Premium.
- **Restore purchase** ends in one of four ways: restored, nothing found, plan on another account, or couldn't check.
- **Moving to a lower plan** takes effect when the time already paid for ends.
- **Over a limit after Premium ends:** people keep, use and edit everything they made. They can't add more until they're under the limit. Nothing is deleted.
- **Mood history:** Free shows the last 7 days. Older check-ins are kept and hidden, and come back with Premium.
- **Manifestation Journal:** with more than 10 pages on Free, show the number of pages and that Free includes 10. Every page still opens and can be edited. **New page** is off until they have fewer than 10.
- **Their own prayer** stays in their list on Free, even if they switch to another one.
- **Offline:** the current plan keeps working from the last check. Plans, prices, restore and AI helpers need a connection. Other changes save on the phone, sync later and count toward the limit then.
- **Two phones offline:** if syncing puts someone over a limit, keep everything.
- iOS uses App Store wording where the designs say Google Play.

## 7. Design status

Designed and approved on January 1, 2027, in [Figma, Version 3](https://www.figma.com/design/IICrUhTo29kVu3ANnwPG9H/Stay-Positive-App?node-id=3764-3165):

- [x] Plans, comparison, monthly/yearly choice and what opens the plans screen
- [x] Reset Routine for Free, Ad-free and Premium, with limits reached
- [x] Virtual Library and Talk It Through limits
- [x] Optional AI: choosing, consent, settings, and Premium without it
- [x] Your plan, restore, moving to a lower plan, and offline
- [x] Mood history for every plan, and its link on Home
- [x] Manifestation Journal after Premium ends. The 10-page limit and this message are already built on Android.
- [x] Your plan in Profile

Still open before development:

- [ ] Time zone used for the 1st of the month, and how duplicated items count.
- [ ] What mood history shows when someone checks in more than once in a day. The designs show one mood per day.
- [ ] Whether people can export what they made when a plan ends.
- [ ] Store product setup, localized prices and account-level entitlements on Android and iOS, including current subscribers. No unapproved price changes.
- [ ] Server-side checks for limits and AI access, with no client-only bypass. Keep sensitive text out of analytics.
- [ ] Split into platform, backend/billing, migration and QA issues, with shared test cases for Free, Ad-free, Premium, ended plans and no AI consent.

## 8. Related product references

- [Home / Free and Premium](../Home/stay-positive-home-free-premium-spec.md)
- [Daily Content Module](../Home/Daily%20Content%20Module.md)
- [Home privacy and safety](../Home/Privacy%20and%20Safety.md)
- [Talk It Through](../Journaling/talk-it-through.md)
- [Virtual Library notes](../VirtualLibrary/book-notes.md)
- [Manifestation Journal](../Journal/android-manifestation-journal.md)

Existing older docs or live behavior may still describe a two-tier model. This specification describes the approved proposed changes; where they disagree about plans, limits or AI consent, this document wins. Update the live behavior only after further authorization.
