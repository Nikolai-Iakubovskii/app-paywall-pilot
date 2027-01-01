# Flow Builder Field Guide

How to make a remote paywall (Adapty Flow, or any provider builder) hold up on a real phone: small screens, large text, Arabic, slow networks, motion, and safe rollout. [screen-anatomy.md](screen-anatomy.md) says how to lay a paywall out; this says what breaks after it leaves the builder. What to put on a discount screen: [one-time-offer.md](one-time-offer.md).

**Evidence:** `Platform Capability` facts come from official docs, by source ID. `Field Observation` is an engineering fact seen in one subscription app:

- December 2026, live one-screen paywalls reworked: Adapty Android SDK 4.3.3 on an Android 15 emulator, plus Adapty's own iOS and Android renders, in English, Russian, German, Greek, Portuguese and Arabic;
- January 2027, one new wall with motion in 35 languages: Adapty iOS SDK 4.3.2 in a simulator, from the smallest iPhone to a tablet.

`Design Pattern` is a rule we build by. It has no measured effect on purchases yet. **Not covered:** Android older than 15, a physical phone, text scale above 1.3, motion on Android. JSON is Adapty's (config schema 13); the principles carry over to other builders.

---

## The Short Version

1. **The builder's preview is the best case.** Check the worst one: the smallest phone, three system buttons, large text, longest language, longest price, empty cache.
2. **Pin the button, the timer and the legal links. Everything else scrolls.**
3. **Take height from air first, then from the picture, never from price or button.**
4. **Shrink the side lines, protect the point.** Price, plan name and button stay readable; everything else may give way.
5. **Arabic and several South and Southeast Asian scripts are taller on new Android.** Cap the line, not the language.
6. **Words are live text.** A heading drawn as a picture has the same words as text beneath it.
7. **A wall that will not open is never a blank or a dead end.** The app carries its own screen that says the same.
8. **The picture is the argument.** Show the user's own state or the thing they just tapped.
9. **Look at it in the SDK version your app ships,** not only in previews and renders.
10. **Never edit a live winner.** Ship the new look as a copy, as arm B of a test.
11. **Zero purchases with many taps is a checkout bug** until proven otherwise.

---

## Fit: the Smallest Room First

### Why it breaks

- Apps targeting Android 15 draw edge to edge: content goes **behind** the system bars unless it applies insets, and with three-button navigation the bar has an 80% opaque background. Targeting Android 16 removes the opt-out. `Platform Capability` [`android-15-16-edge-to-edge-enforced`]
- Android 14+ scales system text up to 200%. `Platform Capability` [`android-14-font-scale-200`]
- `Field Observation` [`maintainer-2026-12-one-screen-wall-360x640`]: five of five one-screen paywalls that looked right on a usual phone lost something at 360x640 dp with three system buttons. Four lost the trust line or the legal links; one lost the **buy button** at normal text size. Fixing them took 51 to 131 pt of height each.

### Test matrix

| Axis | Check at least |
|------|----------------|
| Small screen | 320x568 pt, 375x667 pt, 360x640 dp and 360x592 dp (about what three system buttons leave of it) |
| Other screens | one usual phone (412x915), the largest phone you support, a tablet |
| Navigation | three system buttons, not only gestures |
| Text size | 1.0 and 1.3; above that the screen must at least scroll |
| Language | **every** language you ship, at the smallest size; on the other sizes English, the longest Latin one (de, el, pt), one Cyrillic, Arabic |
| Price | the longest real string of every currency, e.g. `14 990,00 ₽`, not `$9.99` |
| Numbers | the largest personal value a user can have, e.g. `1 248 250` |

### Pass criteria

- **Always on screen, at any size:** the whole buy button above the system bar, and Restore / Terms / Privacy.
- **In sight when the wall opens:** the billed amount and its terms. Google Play wants them read without any extra action, and a scroll may count as one. `Platform Capability` [`play-subscription-offer-terms`]
- **May scroll:** pictures, benefits, everything else.
- **Never:** a billed amount that is cut, shrunk or covered; a close button on the picture or the status bar.

### What is pinned and what scrolls

`Field Observation` [`maintainer-2027-01-pinned-card-small-phone`]: one wall kept its whole card in the pinned block at the bottom. At 320x568 and 360x592 the button was cut and the legal links were gone.

- **Pin only** the timer (if there is one), the button and the legal links. The card with the discount, price and picture is ordinary content above them.
- **The content does not know how tall the pinned part is.** Give the content a bottom padding equal to that height, or the last lines stay under the button for good. Change one, change the other.
- Put a dark or blurred edge behind the pinned part: on a short phone the content runs under it.

### Where to take the height from, in order

1. Empty pixels baked into the top of the picture.
2. Gaps between blocks, for example 8 → 4 pt.
3. Padding inside plan cards and the button.
4. The picture itself, by 5-10%.
5. Secondary lines: one line instead of two.

Stop there. What still does not fit scrolls above the pinned part. If that pushes the price or its terms out of the first view, a block has to go. Do not shrink the price.

### Emulating a small Android phone

```bash
adb shell wm size 720x1280 && adb shell wm density 320          # 360x640 dp
adb shell settings put system font_scale 1.3
adb shell cmd overlay enable-exclusive --category com.android.internal.systemui.navbar.threebutton
# back to normal
adb shell wm size reset && adb shell wm density reset
adb shell settings put system font_scale 1.0
adb shell cmd overlay enable-exclusive --category com.android.internal.systemui.navbar.gestural
```

**Trap:** an emulator of a phone with a camera cutout keeps its tall status bar at any size (45 dp on a Pixel 7 image, against 24 dp on a phone without a cutout). The close button then looks lower than it will be. Use an image without a cutout.

---

## Text That Must Fit

### Shrink guard

```json
{ "type": "text",
  "props": { "maxLines": 1, "autoShrink": true } }
```

`autoShrink` works only inside a bounded box: a `maxLines` above 0 or a fixed height.

| May shrink | Must not |
|------------|----------|
| Rating line, trust line, benefit tiles | Billed amount |
| "only $0.97 a week" | The user's own big number |
| Captions under the picture | Text a store rule requires to be prominent |

`Field Observation`: allowing a second line is **not** a reliable fallback inside a plan card. On one wall it worked; on another the card did not grow on Android and the second line was cut in half. Shrinking to one line held there.

### Tall scripts

Apps targeting Android 15 get `elegantTextHeight = true` by default, and apps targeting Android 16 cannot turn it off. It affects Arabic, Lao, Myanmar, Tamil, Gujarati, Kannada, Malayalam, Odia, Telugu and Thai. `Platform Capability` [`android-15-16-elegant-text-height`]

`Field Observation`: Arabic lines came out about half as tall again, the builder's line height did not hold them, and the buy button slid under the system bar although the same wall fit in German.

Cap the line at the height a Latin line needs at your largest supported text size:

```json
{ "type": "text",
  "props": {
    "font": { "size": 13 },
    "maxLines": 1, "autoShrink": true,
    "height": { "type": "hug", "max": 21 } } }
```

- One line: `max = size × 1.3 × 1.24`. Latin text is unchanged, only the tall script shrinks.
- Two lines: `max = size × 1.3 × 2.7`. **Tighter than that and the text falls into one line and leaves an empty second one.**
- Big headlines: set by eye. They have the most air to give.

**The trade-off:** a capped line also stops growing for people who use text above 1.3. Start with the side lines, keep price and terms readable, and let the screen scroll. `Field Observation`: for the button to fit in Arabic at 1.3, every text except the prices and the big number needed a cap, the button label included.

### Headings in your own lettering

Many builders have system fonts only, so a heading in the app's own lettering becomes a picture, one per language. Then:

- **The same words stand as live text beneath the picture,** in the same place. The picture lies over them with a solid background, so it hides the text once it has loaded. `Field Observation`: on a slow network the picture came later than the rest of the screen, and the wall stood there without a title.
- A screen reader and a search in the config find the words only in the text.
- Percent, prices and the timer are never part of a picture: they differ by country and change.

### Every language, not two

Two languages look fine and the thirtieth does not. What to look for:

- **Minus and percent turn round in Arabic.** `Field Observation`: on Android the minus of `−40%` moved to the other side. Put a left-to-right mark (U+200E) before the minus and after the percent sign.
- **A short last word alone on a line.** Keep it with the word before it by a no-break space (U+00A0), in every language.
- **Prices have their own worst case,** and it is seldom in the longest language. Check the real strings of each currency; if the terms name two prices, both in one sentence.
- **Half a sentence does not translate.** "Ends in" before a timer fails where the language puts the time first. Use a label that stands on its own above the timer.

### Fallback text

- If the app passes no value for a custom tag, users see its **Initial value**, and that value cannot be localized. Pick a word that works in every language, or put the tag in a line you can hide. `Platform Capability` [`adapty-flow-custom-tag-fallback`]
- In a text that also holds a price variable, one missing tag sends **every** custom tag in that text back to its Initial value. Keep prices and personal values in separate text elements. Same source.
- `Field Observation`: a text that must stay empty in some language needs a zero-width space (U+200B). An empty string, a blank or a no-break space counts as "no translation" and shows the English words instead.

---

## Close Button

- Give it a place of its own. If the picture has a free edge, start the picture 24-28 pt in and leave that column to the cross, so no text size can push them together. Otherwise leave room above the picture where all height is spent.
- `Field Observation`: the builder mirrors `left` / `right` in Arabic, for the cross and for the picture's margin alike. The picture itself is **not** mirrored, so check what ends up under the cross.
- **One way out.** With a cross on the screen, a "No thanks" under the button is the same exit twice. `Design Pattern`
- A visible close is also the safer side of review: see the field reports in [docs/audit-checklist.md](../docs/audit-checklist.md).

---

## Builder Traps

All `Field Observation`, Adapty Flows, December 2026 and January 2027.

| Symptom on the phone | Cause | Do this |
|----------------------|-------|---------|
| A hole the preview never showed | A negative margin moves the drawing but keeps the space | Use `position: absolute`, or cut the picture's empty edge |
| Top of the hero cut off | Content hanging over the top of a `footer` is clipped | Keep it inside, add padding to the footer |
| Button cut, legal links gone on a short phone | The whole card sits in the `footer` | Only the timer, the button and the links belong there |
| Taps do nothing | A screen-wide `absolute` image lies over the controls | Put the scene in the screen's `fill` |
| Arabic row reads backwards | A right-to-left language turns rows round, whatever the row's own setting | Give Arabic its own row, or order the row so both directions work |
| Publish check says "valid", but the stored config differs from what you sent | Texts moved into the catalog while the old top-level language list stayed filled | Empty the top-level list after the move; always read the config back |
| Next rebuild loses a fix | The wall was patched live, the generator script was not | Patch the live config and write down that the generator is stale |

---

## Check It in the SDK You Ship

The builder's preview is a web page. The provider's native render is a still picture: it shows the layout and the longest strings well, but not motion, not what a slow network does, and seldom the smallest screens. Both are good for the first rounds. The last look happens in the real SDK.

1. **A tiny host app** with nothing but the provider's SDK, in exactly the version your app ships. One screen, one call, language and size from launch arguments. No login or onboarding stands in the way.
2. **A throwaway placement** that no build asks for. Attach the new wall, look, then **delete the placement**.
3. **Twice:** once with an empty cache (reinstall the host), once with a full one. Only the first shows which pictures arrive late.
4. **Every language at the smallest size,** then a few languages on a usual phone, the largest phone and a tablet. To get a small size without one more simulator, put the wall into a frame of 320x568 or 360x592 inside the host.
5. **Real prices if you can.** A host with your app's bundle ID gets real products from StoreKit in the simulator (`Field Observation`). An Android emulator without a store returns none: use stub prices there, the longest ones.
6. **Write down what you did not see:** a physical phone, motion on the other platform.

---

## Weight and Motion

Adapty's SDK waits 5 seconds by default before it falls back to the cache or a fallback copy. `Platform Capability` [`adapty-sdk-load-timeout-5s`] A heavy paywall loses first where networks are slow. Weigh the config before every publish, like an app bundle.

- **One copy of each picture.** `Field Observation`: a picture stored once per language carries its preview once per language too. Keeping one copy, on the default language, took one wall's config from 1.1 MB to 0.2 MB, and every language still showed it.
- **One seamless loop behind the card, 10-12 s.** `Field Observation`: such loops of a drawn scene at phone size came out at 0.4-0.7 MB. Use the **first frame** as the still, so a slow phone sees the finished picture first and motion later.
- **Slow, and dimmer where text lies on it.** Look at the text over the brightest moment of the loop, not over the first frame. `Design Pattern`
- **One moving thing in front: the button,** growing about 4% every three seconds. Nothing else competes with it. `Design Pattern`
- **Never start an element hidden and rely on an animation to show it.** An SDK version that does not play that animation hides the offer. Every element stands in place from the first frame; motion only adds to it. `Design Pattern`

---

## When the Wall Cannot Open

Remote is for everything you want to change without a release: the look, the words, the product, the timer's length. The app still needs its own answer for the day the remote part fails.

| Level | What it covers |
|-------|----------------|
| 1. The remote wall | The usual case |
| 2. The SDK's cache, then a fallback file in the bundle | No network, provider down. Refresh the file whenever the wall changes |
| 3. A screen written in the app's own code | The file does not fit this SDK version, the config is broken, the placement came back empty |

- **Level 3 says the same as level 1:** the same offer, prices from the store, the same terms and the same deadline. It may look simpler. `Design Pattern`
- **Cover the quiet failure.** The provider answers without an error and without products. Treat it like an error and go to the next level.
- **No products at all** means nothing can be sold right now. Say so and let the person go on. A blank screen, an endless spinner or a wall without a way out is a broken app.
- Test it: airplane mode on a fresh install, an empty answer, a placement that does not exist. Send an event for each level, or you will not know that people live on the third one.

---

## What to Put on It

`Design Pattern`: none of this is a measured lift. Test it in your own app.

1. **Continue the tap.** A user who tapped a locked item should land on *that item*, with a button that names it. A general wall throws away the intent they just showed.
2. **Use the user's own data as the picture.** Their last two weeks against the free limit says more than three benefit bullets. Four conditions:
   - the number is true and comes from the same place as the rest of the app;
   - when the data says too little, show the general wall instead;
   - the wall still works when the value never arrives;
   - what else the plan includes stays readable. In one of our tests a wall built around the user's own number, with the other benefits pushed into one small line, earned less than the general wall: fewer people took the year. `Operator Insight`, one app.
3. **Headline = what changes for the user. Button = that benefit as an action.** "Count my steps", not "Go Premium". The billed amount stays on the plan card, where the store expects it.
4. **Help the choice on the card:** real saving in percent, price per week in a smaller line, how many people it covers.
5. **Say who has to pay.** If only the host of a group feature needs a subscription, say so. It removes the main objection and is rarely written anywhere.
6. **Put time on one line.** "With Premium" and "without" as two points on one road reads faster than two dates in two cards.

### Truth check before publishing

- [ ] Every promise exists in the code of the version people have.
- [ ] The rating is not typed into artwork. It goes stale on dozens of walls at once and differs by country.
- [ ] Saving is computed from two real prices in that country, rounded **down**.
- [ ] No discount wording on a wall that charges the full price, or to a person who cannot get the discount.
- [ ] A discount for the first year only says so, with the next year's price. See [one-time-offer.md](one-time-offer.md).

---

## Safe Rollout

1. **Pick from pictures first.** Show whoever decides two to four different looks as pictures, with real words and prices, next to the wall you have now. Build only the one that was picked. A picture is cheap to redraw, a wall built in every language is not. `Design Pattern`
2. **Copy, do not edit.** The live wall stays as arm A. The copy is arm B with the same products, prices and offers, so the test reads the look alone. A factual error (wrong claim, broken layout) is the exception: fix it on the live wall, and in every arm that has it.
3. **Check that a test can run there.** `Field Observation`, Adapty: people held by a cross-placement test never reach a new test on the same placement. Give the new wall a placement of its own.
4. **Keep a way back.** Save the live config first. Before the write, compare live with that copy and stop if someone else changed it. After publishing, read it back and compare again.
5. **Rehearse on a test placement** no user ever asks for, in the host app from "Check It in the SDK You Ship". Then move the same config to the live wall.
6. **Mind old builds.** A wall with a product, tag or timer that only the newest build understands goes to those builds alone: a version segment on the test.
7. **Open the live wall yourself.** Press the cross, each plan and the button up to the store sheet.
8. **Mind who you are.** A fresh install is a new user and may land in a different test. `getFlowForDefaultAudience` opens the All Users wall. `Platform Capability` [`adapty-default-audience-no-targeting`] Write down how many views were yours.
9. **Re-sync scheduled tests.** A drafted test holds copies of the walls. If the live wall changed since, the test starts with the old one.

### One layout or several

Adapty can hold a separate layout per size category; Phone Small is a short side up to 375, and it needs SDK 4.1+. `Platform Capability` [`adapty-flow-layouts-size-categories`]

- **One shorter layout** is enough when the fix is gaps and shrink guards. Every later edit happens once.
- **A second layout** makes sense when a block has to disappear on small phones. It goes by width, so a narrow but tall phone (360x780) gets it too, and each new layout is one more design to keep up to date.

---

## Reading the Result

- **Money first:** net revenue per viewer, then average revenue per buyer, then conversion. A wall that sells to fewer people can earn more.
- **Do the arithmetic before the start.** 100 purchases a month split in two is 50 an arm. At that rate 200 an arm is four months away, so plan for direction, not a verdict, and set one date to look for a clear loss.
- **Check what "purchase" means.** Provider counts can include renewals. New buyers are what the wall sold.
- **A quiet day is not a broken wall.** Before rolling back, count how often a run that long without a purchase happened before the change.
- **Many taps, no purchases:** look at checkout first. `Field Observation`: a wrong product-type check rejected every plan on one Android wall for four weeks, and the wall just looked weak. Send every stopped checkout to your error tracker.

---

## Checklist: Before You Publish a Flow

- [ ] The look was picked from pictures by the person who decides
- [ ] 320x568, 360x592, 375x667, 360x640 with three system buttons: button and legal links on screen, price and terms in the first view
- [ ] Text 1.3: whole buy button visible. Largest phone and a tablet: nothing stretched or lost
- [ ] Only the timer, button and links are pinned; the content's bottom padding equals their height
- [ ] Every language looked at; Arabic percent and minus in the right order; no lonely last words
- [ ] Longest price of every currency, largest personal number; billed amount and plan names never cut
- [ ] Close button clear of the picture and the status bar, left-to-right and right-to-left; no second way out beside it
- [ ] Side lines have `maxLines` + `autoShrink`; tall scripts have a height cap
- [ ] Every custom tag has an Initial value that reads well in every language; texts meant to be empty hold a zero-width space
- [ ] Every heading picture has the same words as live text beneath
- [ ] One copy of each picture; config weighed; the loop's first frame is its still; nothing starts hidden
- [ ] Seen in the shipped SDK version, with an empty and with a full cache; throwaway placement deleted
- [ ] Airplane mode on a fresh install, and an answer without products: the built-in screen opens and says the same
- [ ] Every claim true in the released version; old builds do not get a wall they cannot show
- [ ] Backup saved; published config read back and compared
- [ ] Live placement opened: cross, each plan, button

---

## Source pointers

- Android 15 behavior changes (edge-to-edge, `elegantTextHeight`): https://developer.android.com/about/versions/15/behavior-changes-15
- Android 16 behavior changes (no opt-out for either): https://developer.android.com/about/versions/16/behavior-changes-16
- Android 14 features (font scaling to 200%): https://developer.android.com/about/versions/14/features
- Adapty flow layouts and size categories: https://adapty.io/docs/flow-layouts
- Adapty custom tags and Initial values: https://adapty.io/docs/flow-custom-tags
- Adapty flow fetching, `loadTimeout`, default audience: https://adapty.io/docs/get-pb-paywalls
- Google Play subscriptions policy, offer terms: https://support.google.com/googleplay/android-developer/answer/9900533
- Source IDs: look them up with `python3 tools/source_lookup.py --id <id> --json`
