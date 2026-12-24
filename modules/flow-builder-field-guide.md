# Flow Builder Field Guide

How to make a remote paywall (Adapty Flow, or any provider builder) hold up on a real phone: small screens, large text, Arabic, slow networks, and safe rollout. [screen-anatomy.md](screen-anatomy.md) says how to lay a paywall out; this says what breaks after it leaves the builder.

**Evidence:** `Platform Capability` facts come from official docs, by source ID. Everything marked `Field Observation` comes from reworking live one-screen paywalls of one subscription app in December 2026: Adapty Android SDK 4.3.3 on an Android 15 emulator, plus Adapty's own iOS and Android renders, looked at in English, Russian, German, Greek, Portuguese and Arabic. **Not covered:** Android older than 15, a physical phone, text scale above 1.3. JSON is Adapty's (config schema 13); the principles carry over to other builders.

---

## The Short Version

1. **The builder's preview is the best case.** Check the worst one: 360x640 dp, three system buttons, large text, longest language, longest price.
2. **Take height from air first, then from the picture, never from price or button.**
3. **Shrink the side lines, protect the point.** Price, plan name and button stay readable; everything else may give way.
4. **Arabic and several South and Southeast Asian scripts are taller on new Android.** Cap the line, not the language.
5. **The picture is the argument.** Show the user's own state or the thing they just tapped.
6. **Never edit a live winner.** Ship the new look as a copy, as arm B of a test.
7. **Zero purchases with many taps is a checkout bug** until proven otherwise.

---

## Fit: the Smallest Room First

### Why it breaks

- Apps targeting Android 15 draw edge to edge: content goes **behind** the system bars unless it applies insets, and with three-button navigation the bar has an 80% opaque background. Targeting Android 16 removes the opt-out. `Platform Capability` [`android-15-16-edge-to-edge-enforced`]
- Android 14+ scales system text up to 200%. `Platform Capability` [`android-14-font-scale-200`]
- `Field Observation` [`maintainer-2026-12-one-screen-wall-360x640`]: five of five one-screen paywalls that looked right on a usual phone lost something at 360x640 dp with three system buttons. Four lost the trust line or the legal links; one lost the **buy button** at normal text size. Fixing them took 51 to 131 pt of height each.

### Test matrix

| Axis | Check at least |
|------|----------------|
| Screen | 360x640 dp, one usual phone (412x915), 320 dp wide (largest display size) |
| Navigation | three system buttons, not only gestures |
| Text size | 1.0 and 1.3; above that the screen must at least scroll |
| Language | English, the longest Latin one you ship (de, el, pt), one Cyrillic, Arabic |
| Price | longest real string, e.g. `14 990,00 ₽`, not `$9.99` |
| Numbers | the largest personal value a user can have, e.g. `1 248 250` |

### Pass criteria

- **Normal text:** everything down to Restore / Terms / Privacy is visible without a scroll, or reachable by an obvious one.
- **Text 1.3:** the whole buy button is above the system bar.
- **Always:** the billed amount is never cut, shrunk or covered; the close button touches neither the picture nor the status bar.

### Where to take the height from, in order

1. Empty pixels baked into the top of the picture.
2. Gaps between blocks, for example 8 → 4 pt.
3. Padding inside plan cards and the button.
4. The picture itself, by 5-10%.
5. Secondary lines: one line instead of two.

Stop there. If it still does not fit, a block has to go. Do not shrink the price.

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

### Fallback text

- If the app passes no value for a custom tag, users see its **Initial value**, and that value cannot be localized. Pick a word that works in every language, or put the tag in a line you can hide. `Platform Capability` [`adapty-flow-custom-tag-fallback`]
- In a text that also holds a price variable, one missing tag sends **every** custom tag in that text back to its Initial value. Keep prices and personal values in separate text elements. Same source.
- `Field Observation`: a blank or a no-break space counts as "no translation" and falls back to English. A zero-width space does not.

---

## Close Button

- Give it a place of its own. If the picture has a free edge, start the picture 24-28 pt in and leave that column to the cross, so no text size can push them together. Otherwise leave room above the picture where all height is spent.
- `Field Observation`: the builder mirrors `left` / `right` in Arabic, for the cross and for the picture's margin alike. The picture itself is **not** mirrored, so check what ends up under the cross.
- A visible close is also the safer side of review: see the field reports in [docs/audit-checklist.md](../docs/audit-checklist.md).

---

## Builder Traps

All `Field Observation`, Adapty Flows, December 2026.

| Symptom on the phone | Cause | Do this |
|----------------------|-------|---------|
| A hole the preview never showed | A negative margin moves the drawing but keeps the space | Use `position: absolute`, or cut the picture's empty edge |
| Top of the hero cut off | Content hanging over the top of a `footer` is clipped | Keep it inside, add padding to the footer |
| Taps do nothing | A screen-wide `absolute` image lies over the controls | Put the scene in the screen's `fill` |
| Arabic row reads backwards | A right-to-left language turns rows round, whatever the row's own setting | Give Arabic its own row, or order the row so both directions work |
| Publish check says "valid", but the stored config differs from what you sent | Texts moved into the catalog while the old top-level language list stayed filled | Empty the top-level list after the move; always read the config back |
| Next rebuild loses a fix | The wall was patched live, the generator script was not | Patch the live config and write down that the generator is stale |

**The preview is not the phone.** Look at every new wall in the provider's native render or on a device, on both platforms.

---

## Weight and Loading

Adapty's SDK waits 5 seconds by default before it falls back to the cache or a fallback copy. `Platform Capability` [`adapty-sdk-load-timeout-5s`] A heavy paywall loses first where networks are slow.

- **One copy of each picture.** `Field Observation`: a picture stored once per language carries its preview once per language too. Keeping one copy, on the default language, took one wall's config from 1.1 MB to 0.2 MB, and every language still showed it.
- **A short loop, not a long video.** `Field Observation`: a 12 s seamless loop of a night scene at 780x1688 came out at 0.4-0.6 MB. Use its **first frame** as the still, so a slow phone sees the finished picture first and motion later.
- Ship a fallback file in the app, and refresh it when the wall changes.
- Weigh the config before every publish, like an app bundle.

---

## What to Put on It

`Operator Insight`: these are design rules, not measured lifts. Test them in your own app.

1. **Continue the tap.** A user who tapped a locked item should land on *that item*, with a button that names it. A general wall throws away the intent they just showed.
2. **Use the user's own data as the picture.** Their last two weeks against the free limit says more than three benefit bullets. Three conditions:
   - the number is true and comes from the same place as the rest of the app;
   - when the data says too little, show the general wall instead;
   - the wall still works when the value never arrives.
3. **Headline = what changes for the user. Button = that benefit as an action.** "Count my steps", not "Go Premium". The billed amount stays on the plan card, where the store expects it.
4. **Help the choice on the card:** real saving in percent, price per week in a smaller line, how many people it covers.
5. **Say who has to pay.** If only the host of a group feature needs a subscription, say so. It removes the main objection and is rarely written anywhere.
6. **Put time on one line.** "With Premium" and "without" as two points on one road reads faster than two dates in two cards.

### Truth check before publishing

- [ ] Every promise exists in the code of the version people have.
- [ ] The rating is not typed into artwork. It goes stale on dozens of walls at once and differs by country.
- [ ] Saving is computed from two real prices in that country, rounded **down**.
- [ ] No discount wording on a wall that charges the full price.

---

## Safe Rollout

1. **Copy, do not edit.** The live wall stays as arm A. The copy is arm B with the same products, prices and offers, so the test reads the look alone. A factual error (wrong claim, broken layout) is the exception: fix it on the live wall, and in every arm that has it.
2. **Check that a test can run there.** `Field Observation`, Adapty: people held by a cross-placement test never reach a new test on the same placement. Give the new wall a placement of its own.
3. **Keep a way back.** Save the live config first. Before the write, compare live with that copy and stop if someone else changed it. After publishing, read it back and compare again.
4. **Rehearse on a test placement** no user ever asks for. Publish there, open it, then move the same config to the live wall.
5. **Open the live wall yourself.** Press the cross, each plan and the button up to the store sheet. Emulators without a store return no products, so use a bare host app with the same SDK version and stub prices.
6. **Mind who you are.** A fresh install is a new user and may land in a different test. `getFlowForDefaultAudience` opens the All Users wall. `Platform Capability` [`adapty-default-audience-no-targeting`] Write down how many views were yours.
7. **Re-sync scheduled tests.** A drafted test holds copies of the walls. If the live wall changed since, the test starts with the old one.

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

- [ ] 360x640 dp, three system buttons, text 1.0: everything down to the legal links is in reach
- [ ] Same at text 1.3: whole buy button visible
- [ ] Longest language, Arabic, longest price, largest personal number
- [ ] Billed amount and plan names never cut
- [ ] Close button clear of the picture and the status bar, left-to-right and right-to-left
- [ ] Side lines have `maxLines` + `autoShrink`; tall scripts have a height cap
- [ ] Every custom tag has an Initial value that reads well in every language
- [ ] One copy of each picture; config weighed; the loop's first frame is its still
- [ ] Looked at in the native iOS and Android render, not only in the builder
- [ ] Every claim true in the released version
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
- Source IDs: look them up with `python3 tools/source_lookup.py --id <id> --json`
