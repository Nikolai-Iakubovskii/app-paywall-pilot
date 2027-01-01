# Pre-Ship Audit Checklist

Printable / standalone checklist version of the SKILL.md audit. Use when you don't have AI access or want a manual review pass before submitting an App Store update.

50+ items grouped into 8 sections. Each item references the SKILL.md / module section that explains why.

---

## 1. Apple Compliance (rejection-blockers)

These are Apple Rules. Failing any = likely rejection.

- [ ] Clear description of what user gets (Guideline 3.1.2(c))
- [ ] Subscription name and duration visible (3.1.2(c))
- [ ] **Full renewal price is the most prominent pricing element** (3.1.2(c)). One-time offer: see section 5b
- [ ] Trial duration AND post-trial price shown if trial offered (3.1.2(a))
- [ ] Restore Purchases accessible (in-app, not buried)
- [ ] Terms of Use link in-app (clickable, not just text)
- [ ] Privacy Policy link in-app (clickable, not just text)
- [ ] No misleading savings math (every "save X%" verifiable against real reference price)
- [ ] No fake urgency / countdown not tied to real expiry
- [ ] No fake reviews / ratings / user counts
- [ ] Existing paid users keep previously purchased access (no entitlement breakage)
- [ ] **No free-trial toggle paywall on iOS** (Guideline 3.1.2 enforcement; treat as banned)
- [ ] No deceptive plan pre-selection
- [ ] Auto-renewal terms disclosed clearly

References: SKILL.md iOS COMPLIANCE CHECKLIST + [decision-trees.md](../modules/decision-trees.md) Tree 8.

---

## 2. Field Reports (high rejection-correlation, not Apple-published)

Not formal rules, but observed rejection patterns.

- [ ] Pricing font ≥16pt (RevenueFlo field threshold)
- [ ] Close button visible immediately (NOT delayed >5s)
- [ ] No two full paywalls back-to-back (use a soft prompt — Superwall pattern — or a non-selling screen before a one-plan offer)
- [ ] Decline copy, where there is one, is neutral ("Maybe later" / "Not now"), not guilt-trip. With a visible cross it is not needed
- [ ] No hidden close button

References: [decision-trees.md](../modules/decision-trees.md) Tree 8.

---

## 3. Copy Quality

- [ ] Headline is outcome-led, not feature-led ("Sleep better in 7 nights" not "Premium Features")
- [ ] CTA uses action+benefit pattern ("Start my free week", not "Subscribe")
- [ ] 3-5 benefit bullets max
- [ ] Each bullet ≤8 words
- [ ] No weak standalone copy: "Premium", "Subscribe", "Unlock", "Pay" without clear outcome/terms
- [ ] Real social proof above the fold (rating + count, real testimonial, or authority)
- [ ] Trust line includes trial terms + billed amount + restore + terms + privacy
- [ ] Onboarding promise referenced in paywall headline (continuity check)

References: [copy-library.md](../modules/copy-library.md) + [onboarding-paywall-handoff.md](../modules/onboarding-paywall-handoff.md).

---

## 4. Pricing & Plan Architecture

- [ ] 1-3 plans visible (Adapty 2026: 2-plan paywalls 41-60% of apps; 3-plan via Superwall +44%)
- [ ] Selected plan is visually clear (border + badge + background)
- [ ] Annual default if annual LTV > 2x monthly
- [ ] Per-day / per-week breakdown is subordinate to billed amount
- [ ] Trial on annual only (or all plans, with clear reason)
- [ ] Savings math verifiable against reference price
- [ ] Pricing tier appropriate for category (compare to [category-deep-dives.md](../modules/category-deep-dives.md))
- [ ] Apple Small Business Program enrolled if eligible (<$1M annual revenue → +17.6% net ARPU)

References: [pricing-psychology.md](../modules/pricing-psychology.md) + [category-deep-dives.md](../modules/category-deep-dives.md).

---

## 5. Localization

- [ ] Localized for top 5 revenue markets minimum
- [ ] Manual per-territory pricing for top markets (not just auto-tier)
- [ ] EU pricing 20-30% above NA (capture surplus)
- [ ] Geo-tier consideration for emerging markets >5% of installs (e.g., India, Indonesia)
- [ ] Number formatting localized (€/¥/$/₽ in correct positions)
- [ ] CTA text fits in button at longest locale (DE +30-40% vs EN)
- [ ] Tone matches market expectation (Sie/du in German, vous in French, formality in Japanese)
- [ ] RTL flip tested for Arabic/Hebrew if shipping in MENA

- [ ] Paywall, prices, plans and trials checked per market — not one US paywall shipped worldwide (Adapty State of Paywalls 2026)
- [ ] Each market judged against its own top 10% (US >10%, Europe 5.7%, MEA 3.3% paywall conversion), not the US average

References: [localization.md](../modules/localization.md). Adapty 2026: localization = 62.3% LTV win rate (highest).

---

## 5a. Trial and First Hour

- [ ] Two numbers read per market: paywall view → trial start (typical 4.7%, US ~7%) and trial → paid (typical ~20%, US ~26%); the lower one decides where the first test goes ([decision-trees.md](../modules/decision-trees.md) Tree 0)
- [ ] Trial explainer shown before the trial starts: what the user gets today, trial length, when billing starts (+12–36% revenue per user in winning tests)
- [ ] First hour of the trial reaches the aha moment (32% of trials cancel in the first hour, 44% within 24 h)
- [ ] Trial length matches the plan: 3 days on weekly, 7 days on monthly/annual

Source: Adapty State of Paywalls 2026, https://adapty.io/state-of-paywalls/report/ (source ids `adapty-sop-2026-*` in [sources.json](../sources.json)).

---

## 5b. One-Time Offer (if you show one)

- [ ] Shown once, only after a declined main paywall; one way out, visible at once
- [ ] Its own rule of size, not the regular paywall's: the discount is the largest thing, the sum charged today stands right under it, readable and larger than every other sum; next year's price is in the same sentence
- [ ] The review risk on iOS is known (`apple-billed-amount-most-prominent`), and a version with the larger sum is ready
- [ ] First-year discount: own product, eligibility checked, words and percent taken from that product
- [ ] The timer counts to one saved end, also after a restart; after it the offer cannot be bought
- [ ] App builds that do not know the product do not get the wall

References: [one-time-offer.md](../modules/one-time-offer.md).

---

## 6. Accessibility & Layout

- [ ] Above-fold contains: close X, headline, plan card, CTA
- [ ] Primary CTA in thumb zone (bottom third)
- [ ] WCAG AA contrast on CTA (4.5:1 minimum)
- [ ] Tap targets ≥44pt (Apple HIG)
- [ ] Dynamic Type tested up to AX5
- [ ] VoiceOver labels on all interactive elements
- [ ] Reduce Motion respected
- [ ] Dark mode tested
- [ ] Safe areas respected (status bar, dynamic island, home indicator)
- [ ] No information conveyed by color alone (colorblind users)

- [ ] Small phones (320x568, 375x667, Android 360x640 with three system buttons): whole buy button and legal links visible at text 1.0, buy button at 1.3
- [ ] Every shipped language looked at on the smallest phone, with its longest price: billed amount never cut
- [ ] Arabic checked on Android 15+ (taller lines, minus and percent in order), close button clear of the picture
- [ ] Remote paywall seen in the SDK version the app ships, with an empty and a full cache, not only in previews and renders

References: [screen-anatomy.md](../modules/screen-anatomy.md), [flow-builder-field-guide.md](../modules/flow-builder-field-guide.md) (full pre-publish list for provider builders).

---

## 7. Implementation & Lifecycle

- [ ] Restore Purchase implemented and tested
- [ ] Already-entitled user handled (don't show paywall to active subscriber)
- [ ] Paywall cannot load, or loads without products: a built-in screen says the same, never a blank or a dead end
- [ ] Network failure during purchase (specific copy: "Couldn't connect. Try again.")
- [ ] Purchase cancellation UX (silent return, no friction)
- [ ] Analytics events fired: paywall_impression, dismissed, plan_selected, purchase_started/completed/failed
- [ ] Server Notifications V2 wired (App Store) / RTDN (Play)
- [ ] Trial reminder push at Day -3 / Day -1 (Blinkist pattern)
- [ ] Renewal-risk push at Day -25 if auto-renew turned off
- [ ] Win-back offer configured (Apple Win-Back iOS 18+)
- [ ] Refund consumption API implemented for refund decline
- [ ] MMP integrated (AppsFlyer / Adjust / Singular) for channel-level CAC
- [ ] Cohort dashboards set up (RC / Adapty / Apphud)

References: [notifications-lifecycle.md](../modules/notifications-lifecycle.md), [refund-management.md](../modules/refund-management.md), [cohort-analysis.md](../modules/cohort-analysis.md), [cac-acquisition.md](../modules/cac-acquisition.md), [android-parity.md](../modules/android-parity.md).

---

## 8. 2026 Store Policy Watch

- [ ] If using Apple monthly subscriptions with a 12-month commitment, gate by supported storefront/OS and explain completed/remaining payments clearly
- [ ] If Health & Fitness / Medical or medical-treatment references, provide regulated medical device status in App Store Connect where required
- [ ] If raising Apple subscription prices in Austria, Germany, or Poland, account for customer consent requirements
- [ ] If marketing offers on Apple, use offer codes for IAP; don't plan new IAP promo codes after March 26, 2026
- [ ] If shipping Android in applicable US states, check Play Age Signals / in-app product age rating requirements
- [ ] If monetizing China mainland on iOS, use the 2026 commission rates in unit economics
- [ ] If using external purchase flows, gate them by storefront/OS (US, EU, Japan rules differ)
- [ ] Multiseat purchases decided per auto-renewable subscription in App Store Connect (on by default since 2026-09-16)
- [ ] Android: Play Billing Library 8+; `PendingRefundReviewNotification` handled (developer pays chargebacks since 2026-08-03)
- [ ] Android eligibility discounts (student etc.): criteria, verification, post-eligibility price on the paywall (from 2027-01-27)
- [ ] EU web subscriptions: visible withdrawal function for 14 days (Directive 2023/2673, since 2026-06-19)
- [ ] UK: renewal reminders + post-trial cooling-off copy ready for DMCCA (provisional 2027-01-01)
- [ ] Code scans R1-R6 run, hits triaged

References: Apple Developer News 2026 + [android-parity.md](../modules/android-parity.md) + [compliance-watchlist-2026.md](compliance-watchlist-2026.md).

---

## Quick Triage

If you can only check 10 items, check these:

1. ✅ Trial-toggle paywall removed or replaced with separate plan cards
2. ✅ Billed amount most prominent
3. ✅ Trial terms + post-trial price visible
4. ✅ Restore Purchase / Terms / Privacy links
5. ✅ Headline outcome-led
6. ✅ Trial reminder Day -3 push wired
7. ✅ Localized for top 5 markets
8. ✅ Apple SBP enrolled if eligible
9. ✅ Onboarding promise matches paywall headline
10. ✅ MMP integrated

---

## Use This Checklist

- **Before App Store submission** — full pass
- **After ANY paywall change** — Section 1, 2, 3 minimum
- **Quarterly** — re-check Section 5 (localization), Section 7 (lifecycle), Section 4 (pricing tier vs category)
- **After rejection** — focus on Sections 1 + 2 with [decision-trees.md](../modules/decision-trees.md) Tree 8

---

## Source

Full reasoning behind each item: SKILL.md + the module references inline. This checklist is a fast pass; the modules are the depth.
