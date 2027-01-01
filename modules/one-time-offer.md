# One-Time Offer Wall

A discount shown once, after the user closed the main paywall. This file says when to show it, what stands on it, how to sell a discount that lasts for the first year only, and how to keep the deadline honest. How the screen survives small phones, slow networks and 30+ languages is in [flow-builder-field-guide.md](flow-builder-field-guide.md).

**Evidence:** store rules come from official pages, by source ID. `Design Pattern` is a rule we build by: it has **not** been tested on people yet, so no lift is claimed anywhere in this file. `Field Observation` is an engineering fact seen while building one such wall in January 2027. Vendor numbers on post-close offers are in [decision-trees.md](decision-trees.md), Tree 5.

---

## The Short Version

1. **Only after a declined main wall, once,** and never as a second full paywall in a row.
2. **Its own rule of size.** On a regular paywall the sum charged is larger than any percent or breakdown price. On a one-time offer the **discount** is the largest thing: the price is one quiet, readable line, the exact terms stand right under it.
3. **No benefits list, no ratings, one way out:** the cross.
4. **A real deadline,** counting to the same end wherever the offer reopens.
5. **A first-year discount is its own store product.** The words and the percent follow the product this person will really get.
6. **Not eligible, no discount shown.** Older app builds that do not know the product never receive this wall.

---

## When to Show It

- **After a decline only.** A discount on the first wall teaches people to wait for one (Tree 5).
- **Not two full paywalls back to back.** Field reports name it as a rejection risk ([docs/audit-checklist.md](../docs/audit-checklist.md), section 2). Put one short screen that sells nothing between them, for example a gift the user opens, and make the offer a different screen: one plan, one price, one button. `Design Pattern`
- **Once.** Afterwards the app does not push it again. A small reminder that the **user** taps may reopen the same offer until the same deadline. `Design Pattern`
- **Only where the discount exists:** a cheaper product for this store and country, and a person who may still get it.

---

## What Stands on It

All `Design Pattern`. The user has just read the main wall, so this screen answers one question: what is different now?

![Wireframe of a one-time offer: a cross, minus 40% as the largest text, $35.99 today under it, the exact terms, a timer and one button with legal links](../docs/diagrams/one-time-offer.svg)

Everything below the dashed line is pinned, the rest scrolls. The review risk of this layout is right below.

**Do not carry the regular paywall's layout over.** They are two screens with two rules:

| | Regular paywall | One-time offer |
|---|-----------------|----------------|
| Question in the user's head | What do I get, and for how much? | What changed since I said no? |
| Largest among price, percent and saving | The sum that will be charged | The discount |
| Price | On the plan card, prominent | One quiet line, readable at a glance |
| Benefits, ratings, plans | Yes | No: they were on the wall before |

| Element | Rule |
|---------|------|
| Discount | The largest thing on the screen: `−40%` |
| Price | One quiet line right under it. Of all the **sums** on the screen, the one charged today is the largest |
| Terms | Small print right under the price, in full: "First year $35.99, then $59.99 a year. Cancel anytime." |
| Deadline | A timer with a label that says what ends |
| Button | One action, takes the offer |
| Way out | One cross, visible from the first second |
| Restore, Terms, Privacy | As on every paywall |

**Leave out:** the benefits list, ratings and reviews, a second plan, and a "No thanks" line under the button. A cross plus "No thanks" is the same exit twice. Where there is no cross, one neutral decline line does the job instead (see [copy-library.md](copy-library.md), "Secondary CTA").

**Watch the result with care.** A bare discount can draw curious taps that end at the store's sheet. Judge it by purchases and money, not by taps. `Hypothesis`

### The price of this rule: a review risk on iOS

- **Apple:** the amount that will be billed must be the most prominent pricing element; a saving compared with other plans belongs in a subordinate position and size. `Apple Rule` (3.1.2(c)) [`apple-billed-amount-most-prominent`]
- **Google Play:** terms, cost, billing cycle and automatic renewal are disclosed without any extra action by the user. Showing only the introductory price, or an after-price that is hard to read, is listed as a violation. `Platform Capability` [`play-subscription-offer-terms`]

Apple writes about savings against weekly and monthly plans and does not name one-time discounts, but a reviewer can apply the rule to this screen too. An approved app elsewhere proves nothing about yours. Keep the risk small:

- the sum charged today directly under the percent, larger than every other sum, in good contrast, at least 16 pt (field threshold, [docs/audit-checklist.md](../docs/audit-checklist.md), section 2);
- the next year's price in the same sentence, readable without zooming or scrolling;
- a second version ready in which the sum is larger than the percent, for the day review objects. With a remote wall the swap needs no release.

---

## A Discount for the First Year Only

"−40%, then the full price" and "−40% every year" are two different offers. The first keeps the full price from year two on. What it costs in buyers is unknown until you test it.

### Set it up as its own product

| | App Store | Google Play |
|---|-----------|-------------|
| What | A yearly subscription at the **full** price with an introductory offer of type **pay up front**, duration 1 year | A yearly base plan at the **full** price with an offer whose first phase is one year, one payment |
| Who gets it | New and returning subscribers who have not used an introductory offer **in this subscription group** | You choose: new customers (Play checks) or developer determined (your app checks) |
| Not eligible | Pays the full price at once | Can still buy the base plan at the full price |

`Platform Capability` [`apple-intro-offer-pay-up-front`, `apple-intro-offer-one-per-group`, `play-offer-phases-eligibility`]

- **Why a separate product:** an introductory offer belongs to its product. Attach it to the yearly plan of your main wall, and the main wall sells at a discount too.
- **A free trial uses it up.** On the App Store a trial is also an introductory offer, one per person and group. Someone who took your trial cannot get the discounted year.
- **It may not stay secret.** Apple's help says an introductory offer appears on the App Store product page for eligible users. Look at your page after approval. [`apple-intro-offer-pay-up-front`]

### Words follow the product

Never type a percent or a price into the design. Compute both from what the store returned for this person in this country:

```text
if product has a pay-up-front first year AND this person is eligible:
    percent = floor((1 - first_year_price / product_price) * 100)
    terms   = "First year {first_year_price}, then {product_price} a year. Cancel anytime."
else if product is a cheaper yearly plan:
    percent = floor((1 - product_price / full_yearly_price) * 100)
    terms   = "{product_price} a year, renews yearly at this price. Cancel anytime."
else:
    do not show the offer
```

- `floor`, never round up. Hide the offer if the percent comes out as zero.
- "Every year at this price" and "first year only" must never swap. One wall can serve both products if the line is chosen by the product, not by the designer.
- The same text goes everywhere the offer is mentioned: the gift screen before it, the reminder, the built-in copy of the wall.

### Old app builds

`Field Observation`: a build that does not know about introductory prices compares the product's **full** price with the main plan, gets 0%, and shows no offer at all. Another app might show a wrong percent. Send this wall only to builds that have the code: an app-version segment on the placement or on the test arm.

---

## The Deadline

- One moment in time, saved when the offer first opens. Every later opening counts to **that** moment. `Design Pattern`
- When it passes, the offer is gone in the code, not only on the screen: no reminder, no product.
- Keep it on the server if you can. A timer that restarts after a reinstall is a false deadline.
- Cannot make it true? Drop the timer. Fake urgency is a review risk and costs trust ([pricing-psychology.md](pricing-psychology.md), "Reactance Theory").

---

## Testing It

- **A first-year discount needs two readings.** Early on, the only question is whether it loses buyers against the discount you have today. The gain arrives with the first renewals, a year later.
- New wall = arm B of a test, old offer = arm A. Change either the look or the product, not both, or you will not know which one worked.
- Money per viewer over all walls the person saw, not the offer's own conversion: a good offer can take buyers from the full price.
- The rest (backup, test placement, rollback) is in [flow-builder-field-guide.md](flow-builder-field-guide.md), "Safe Rollout".

---

## Checklist: Before the Offer Goes Live

- [ ] Opens once, after a decline, with a non-selling screen in between
- [ ] Exactly one way out, visible at once
- [ ] The discount is the largest thing; the sum charged today stands right under it and is the largest sum; next year's price is in the same sentence
- [ ] The version with the larger sum is ready in case review objects
- [ ] Percent and prices come from the store, rounded down; checked in the cheapest and the most expensive country
- [ ] Words checked for both products: first year only, and every year
- [ ] A person who already used a trial or an introductory offer sees no discount
- [ ] Oldest supported build opened: no offer, or a correct one
- [ ] Timer: closed, reopened, app restarted, day changed: the same end
- [ ] After the end the offer cannot be opened or bought from any place in the app
- [ ] Built-in fallback screen says the same words, prices and deadline

---

## Source Pointers

- Apple, billed amount and savings: https://developer.apple.com/app-store/subscriptions/
- Apple, introductory offers, types and eligibility: https://developer.apple.com/help/app-store-connect/manage-subscriptions/set-up-introductory-offers-for-auto-renewable-subscriptions/
- Google Play, subscriptions policy: https://support.google.com/googleplay/android-developer/answer/9900533
- Google Play, base plans, offers and phases: https://support.google.com/googleplay/android-developer/answer/12154973
- Source IDs: look them up with `python3 tools/source_lookup.py --id <id> --json`
