# Stay Positive — Free, Ad-free and Premium tiers

**Status:** Product decisions approved by Evelise Guenda on December 27, 2026; UX and implementation planning only.  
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

Annual discounts relative to twelve monthly payments: Ad-free about 44%; Premium about 42%. Prices are proposed targets in USD, not a live store update. Localized store price strings must remain authoritative. Preserve existing one-time Remove Ads purchases and existing Premium/referral benefits; design migration/restore handling before implementation. The Ad-free tier never grants Premium feature entitlements.

## 3. Feature entitlement matrix

In every row, Ad-free has the same feature access and limits as Free, except advertising is disabled.

| Area | Free / Ad-free | Premium |
|---|---|---|
| **Reset Routine** | Set up, reorder, and complete routines; see activity-specific limits below. | Full customization; AI helpers optional. |
| **Virtual Library** | Add up to **3 new books per month**; up to **7 notes per book**; manual text only. No photo uploads or Organize My Notes/AI. | Unlimited books and notes; photo uploads where supported; optional AI note organization. |
| **Affirmations** | Browse existing content; write up to **7 personal affirmations** across the account (not 7 extra ones in Reset). No AI generation. | Unlimited custom affirmations, favorites, guided affirmation sessions, optional AI generation. |
| **Advertising** | Free sees ads; Ad-free sees none. | No ads. |
| **Bible reader and Bible Study** | Read the Bible and access daily study plans; create up to **7 personal Bible notes**. | Unlimited personal notes; optional Discuss with Alex. |
| **Mood Tracking** | Daily check-ins and the most recent **7 days** of mood history. | Complete history, weekly/monthly trends and charts derived from recorded check-ins; no AI required. |
| **Talk with Alex** | Not included. | Optional AI companion, with explicit consent and clear labeling. |
| **Talk It Through** | Regular journaling is available; up to **3 non-AI Guided sessions per month**. | Unlimited Guided sessions, Premium voice input, optional With Alex mode. |
| **Meditation** | Play all existing Stay Positive meditation content. | My Meditations: save favorites and add custom YouTube links. |
| **Guided Prayer** | Use existing prewritten non-AI prayers where offered. AI-generated Guided Prayer is not included. | Optional AI-generated Guided Prayer and additional prayer customization. |
| **For your heart today** | Today's Verse/general content. | Personalized daily recommendations, retaining a fully functional rules-based path using mood/preferences and existing content. No AI is needed to receive a recommendation. |
| **Manifestation Journal** | Up to **10 pages** (existing limit, separate from Reset vision boards). | Unlimited pages. |
| **Voice dictation / photo transcription** | Manual text entry remains available; these add-ons not included. | Premium voice input and optional photo-to-text transcription where supported. No mandatory transcription. |

### Reset Routine details

- **Order:** Everyone can rearrange activities. Routine completion is unlimited for everyone; limits apply to content changes/creation, not doing the routine.
- **Prayer:** Free/Ad-free select from the available prewritten prayers; at most **3 changes to the selected prayer per 30 days**. No restriction on practicing the selected prayer. Premium allows full customization plus optional AI tools where offered.
- **Journaling:** Free/Ad-free Reset journaling is **free writing only**; no prompts, photo upload, or voice. This restriction is specific to the Reset activity, not the standalone Journal's existing free prompts. Premium can use prompts, photo and voice tools where supported.
- **Affirmations:** Free/Ad-free can select existing affirmations and write their own, sharing the **7 custom affirmations** account-wide limit in the table. No AI generation.
- **Meditation:** Free/Ad-free choose only from the app's meditation library; Premium can add personal links.
- **Visualization:** Free/Ad-free can upload up to **3 vision boards per month**. They cannot recreate a vision board or create custom visualization audio. Premium can customize and use the advanced board/audio tools when available, with AI never required for using a manual board. This is separate from the Manifestation Journal's page limit.
- Apply the same entitlement decisions to Reset-related entry points rather than creating loopholes or duplicate allowances. The separate Daily Reset app-lock brainstorming ticket is not part of this implementation yet.

## 4. AI and privacy

Keep Talk with Alex, Discuss with Alex, AI Guided Prayer, AI note organization, AI affirmation generation, and photo-to-text transcription as explicitly chosen Premium experiences. Preserve existing separate consent interactions as applicable. A user must not be required to send their journal, notes, prayer text, or other sensitive content to an AI service to use their account or a manual feature. If an AI service is unavailable or declined, continue with manual text, prewritten prompts, prewritten prayers, or curated content wherever a non-AI path exists; communicate service failures without blocking unrelated activities.

No promise of unlimited AI use is made. Usage limits, operating costs, provider privacy terms, and safeguards for AI-only features are to be reviewed separately before implementation. Preserve the existing safety/privacy boundaries and crisis guidance for Alex. Mood charts and the standard daily recommendation selection should use recorded signals and deterministic logic, not generative AI.

## 5. Shared UX planning checklist (design once)

- [ ] Design three plan cards, clear feature comparison and monthly/yearly selector. Distinguish Ad-free-only from Premium; do not imply Ad-free includes expanded limits.
- [ ] Review each feature's entry point, badge, empty state and limit-reached screen. Show the relevant remaining amount, reset timing where applicable, and a helpful upgrade option. Keep the manual/Free route visibly available.
- [ ] Design the Free Reset setup and all six activity restrictions, including change counters, clearly distinguishing completing a routine from editing it.
- [ ] Design time- and count-limited Virtual Library, Affirmations, Bible Notes, Mood History, Talk It Through, Visualization and Manifestation Journal experiences on both platforms.
- [ ] Design AI consent and manual alternatives, including Guided vs With Alex, no AI calls from Free/Ad-free paths.
- [ ] Design non-destructive upgrade, downgrade, cancellation, renewal, restore, existing one-time Remove Ads and referral-Premium expiration states. Users must not lose or be silently locked out of viewing their existing personal data when a plan ends. Decide how they manage/export existing over-limit content before implementation.
- [ ] Decide exact accounting rules: calendar-month boundary/time zone for monthly allowances, what constitutes a new book/board/session and how deletion/duplication/downgrade affects counters; whether the prayer window is rolling or anchored. For static limits (7 notes, 7 affirmations, 10 pages), count across the account rather than device. Define these details in the UX/spec before development.
- [ ] Verify plan terminology, localized prices, store product setup, account-level entitlements and purchase/restore behavior across Android and iOS. Review existing active subscribers and one-time ad-removal entitlements; no unapproved price changes.
- [ ] Design access/limit states for offline mode and device sync; prevent inconsistent allowances or double-counting across the same account. Plan server-side validation for persisted quotas/AI entitlement; no client-only bypass; avoid collecting sensitive free text in analytics.
- [ ] Obtain product/UX approval, then split into platform frontend, backend/billing/entitlement, migration and QA issues. Include shared test cases for Free, Ad-free, Premium, expired plans and no-AI consent.

## 6. Related product references

- [Home / Free and Premium](../Home/stay-positive-home-free-premium-spec.md)
- [Daily Content Module](../Home/Daily%20Content%20Module.md)
- [Home privacy and safety](../Home/Privacy%20and%20Safety.md)
- [Talk It Through](../Journaling/talk-it-through.md)
- [Virtual Library notes](../VirtualLibrary/book-notes.md)
- [Manifestation Journal](../Journal/android-manifestation-journal.md)

Existing older docs or live behavior may still describe a two-tier model. This specification describes the approved proposed changes; update the affected docs and implementation only after UX planning and further authorization.
