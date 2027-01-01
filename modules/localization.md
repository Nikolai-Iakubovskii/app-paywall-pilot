# Localization

Localization is the **#1 LTV win-rate test category** in Adapty's 2026 platform data — 62.3% of localization A/Bs win, vs 34.6% for visual/copy. Don't skip this.

---

## Pricing Across Markets

### Adapty 2026 H&F data (large_scale_report)

- **4.4x pricing variance** across markets
- **EU apps charge 29–39% more than NA**
- **IN/SEA RLTV is ~46% of NA** on annual

### Recommended pricing tiers (annual, USD-equivalent)

| Tier | Markets | Multiplier vs US |
|------|---------|------------------|
| Premium | DE, JP, CH, SE, NO | 1.3x |
| Standard | US, UK, FR, AU, CA, NL | 1.0x |
| Mid | BR, MX, PL, ZA | 0.6x |
| Low | IN, ID, TR, EG, PH | 0.3x |

**Source:** Adapty 2026 H&F regional pricing index. Real numbers will vary per category — H&F has highest willingness-to-pay; gaming/AI lower variance.

---

## Regional Conversion and Prices (Adapty State of Paywalls 2026)

Source: Adapty State of Paywalls 2026 report, https://adapty.io/state-of-paywalls/report/ (78,000 paywalls, 30,000+ apps; presented in the App Leaders by Adapty video of 2026-12-11). Source ids: `adapty-sop-2026-paywall-conversion-us-vs-europe`, `adapty-sop-2026-regional-categories-and-prices`, `adapty-sop-2026-top-decile-paywall-conversion`.

| Fact | Number |
|---|---|
| Paywall viewer → paying user, typical | US 2.75% · Europe 1.38% |
| Change over two years | Europe +18% · MEA +13% · LatAm +5% · US −14% (gap 2.7x → 2x) |
| Top 10% start at | US >10% · Europe 5.7% · MEA 3.3% |
| Typical annual price | $39.99 in the US, cheaper elsewhere (~$30 in LatAm) |
| Typical weekly price | ~$6.99 almost everywhere; Europe highest at $8.06 |
| Category rank shifts | Education #3 in the US, #7 in APAC/LatAm/MEA; Lifestyle grew in every non-US region (+55% Europe) |

**Rules:**

1. Do not copy the US paywall to every market. Localizing means language **plus** price, plan mix and trial per market.
2. Judge each market against the top 10% of that market, not the US average.
3. Annual and weekly move differently across regions: check both per market instead of one global price index.

---

## App Store Pricing Strategy

### Option 1: Auto-tier ("Store rules")

Apple auto-converts your USD price to local-currency-rounded charm prices. Easy, low-maintenance.

**Pros:**
- Zero setup
- Charm prices automatic ($9.99 → €9.99 → ¥1500 etc.)
- App Store handles FX shifts

**Cons:**
- Same price across all of EU = leaving money on table in DE/CH
- Same price across all of LatAm = pricing too high in BR vs CL
- No geo-tier differentiation possible

### Option 2: Manual per-territory

Set each territory's price individually in App Store Connect.

**Pros:**
- Capture EU surplus (29–39% premium opportunity)
- Right-size emerging markets (don't price out of reach)
- Match category benchmarks per region

**Cons:**
- Setup time per territory (180+ App Store territories)
- Must update with major FX shifts
- Reporting complexity

### Option 3: Geo-tier (separate SKU per region)

Like ChatGPT Go @ $8 for India. You create a separate App Store product for the region.

**Pros:**
- Massive emerging-market unlock
- Can have different feature sets per tier

**Cons:**
- Engineering complexity (which SKU to show, by user IP/locale)
- App Store SKU management
- Restore Purchase logic across SKUs

### Recommendation

**Top 5 revenue markets: manual per-territory**
**Other markets: auto-tier**
**Emerging markets >5% of installs: geo-tier**

Re-review pricing annually.

---

## Copy Localization

### App Store metadata languages added in 2026

**Platform Capability:** App Store Connect added 11 localized metadata languages in March 2026: Bangla, Gujarati, Kannada, Malayalam, Marathi, Odia, Punjabi, Slovenian, Tamil, Telugu, and Urdu. Total supported localizations increased to 50.

**Why it matters:** This lines up with AppsFlyer 2026 showing Indian Subcontinent as the largest Android paid-install growth driver. If India/South Asia is >5% of installs or a strategic expansion target, treat App Store metadata + paywall localization as a real growth lever, not a nice-to-have.

**Action:** Add these locales to the localization backlog before testing geo-tier SKUs for India/South Asia. Localize screenshots/paywall trust lines, not only app name/description.

### Length expansion factors (vs English)

| Locale | Expansion | Implication |
|--------|-----------|-------------|
| German | +30–40% | Headlines need short EN source |
| French | +20–30% | CTA buttons may wrap |
| Spanish | +15–25% | Manageable |
| Italian | +20–30% | Similar to French |
| Portuguese (BR) | +20–30% | Similar to Spanish |
| Russian | +10–20% chars; visually denser | Test on real device |
| Japanese | -20–30% | Often shorter |
| Korean | -10–20% | Compact |
| Chinese (Simplified) | -30–50% | Plenty of room |
| Arabic | +5–15% + RTL flip | Mirror entire layout; lines are also **taller** on new Android (see RTL below) |
| Turkish | +20–30% | Long compound words |
| Polish | +10–25% | Similar to RU |

### CTA length budgets

| Locale | Max characters |
|--------|---------------|
| EN | 25 |
| DE | 35 |
| FR | 30 |
| ES | 28 |
| RU | 22 |
| JA | 18 |
| ZH | 12 |

If your EN CTA is 25 chars, German translation may not fit a button. Either shorten EN OR make button width flexible.

### Tone & formality

| Locale | Default formality |
|--------|------------------|
| EN-US | Casual (you) |
| EN-UK | Slightly formal |
| DE | Formal "Sie" by default; casual "du" for younger audiences |
| FR | Formal "vous" almost always |
| ES (Spain) | "tú" for consumer apps |
| ES (LatAm) | "tú" except Argentina ("vos") |
| JA | Polite form (です/ます) baseline |
| KO | Polite form baseline |
| RU | "ты" for consumer apps; "вы" for B2B/finance |
| AR | Formal in business; informal among peers |

**Test both Sie/du for German.** Headspace and Duolingo use "du" successfully.

---

## Number Formatting

| Locale | Format example |
|--------|---------------|
| EN-US | $9.99 |
| EN-UK | £9.99 |
| DE/FR/ES (EU) | 9,99 € (comma decimal, space, suffix) |
| RU | 9,99 ₽ |
| JA | ¥1,000 (no decimals) |
| ZH | ¥99 (no decimals) |
| AR | ٩٫٩٩ ر.س. (Arabic numerals + RTL) |
| BR | R$ 9,99 |
| IN | ₹ 99 (no decimals on most app prices) |

### Per-period framing in non-EN

- **EN:** "$0.16/day"
- **DE:** "0,16 €/Tag" (NOT "/Day")
- **JA:** "¥20/日"
- **AR:** "ر.س. 0٫16 يوميًا" (RTL flip)

---

## RTL (Arabic, Hebrew)

**Required when shipping AR/HE:**
- Mirror entire layout horizontally
- Number stays LTR (Arabic numerals are visually mirrored but represent same digit)
- Currency symbol position flips
- Icons that imply direction (arrows, progress bars) flip
- Plan cards: read right-to-left

iOS handles much of this via UIKit/SwiftUI semanticContentAttribute, but custom layouts need manual handling.

**Height, not only direction.** Apps targeting Android 15+ draw Arabic, Thai, Tamil and seven more scripts with larger line metrics (source: `android-15-16-elegant-text-height`). A paywall that fits in German can still lose its button in Arabic. Fix: [flow-builder-field-guide.md](flow-builder-field-guide.md), "Tall scripts".

**Percent and minus.** `−40%` can turn round inside Arabic text. Put a left-to-right mark (U+200E) before the minus and after the percent sign, then look at it on a real Android render.

---

## Cultural Considerations

### Trust signals vary by market

| Market | Trust lever |
|--------|-------------|
| US | "Cancel anytime" + clear pricing |
| DE | GDPR compliance, formal tone, "Datenschutz" front and center |
| JP | Brand authority, third-party endorsements |
| KR | Social proof (KakaoTalk integration, peer recommendations) |
| CN | Local platform integration (WeChat Pay) — but App Store China is different ecosystem |
| FR | Government / academic endorsements |
| BR | Local payment methods (PIX, Boleto) — limited on iOS |

### Imagery

- Avoid US-centric stock photos
- Use locally-relevant scenarios (weather, food, fashion)
- Skin tone diversity in international markets
- Cultural sensitivity: Halal/Kosher mentions for relevant markets, gender norms

---

## Testing Localization

### Process

1. **Translate** professionally (not Google Translate). Native speakers, ideally with marketing copy experience.
2. **Review by native speaker** — translation accuracy ≠ marketing voice.
3. **A/B test** — 62.3% LTV win rate per Adapty justifies the effort.
4. **Look at every language on the smallest phone,** with the longest real price of its currency. What to look for: [flow-builder-field-guide.md](flow-builder-field-guide.md), "Every language, not two".
5. **Monitor refund rate by region** — high refunds may indicate copy mismatch (overpromise translated literally creates issues).

### Automation tools

- Adapty / RevenueCat / Apphud paywall builders: localization built-in
- Weblate / Lokalise / Phrase: industry-standard l10n platforms
- App Store Connect: localized metadata for each territory

### Common mistakes

- Translating CTA button without checking width
- Forgetting to localize price formats (still showing "$" in EU)
- Not localizing trust line ("Cancel anytime" reads weird in some cultures)
- Hardcoded English in error states
- Not testing RTL — even one un-flipped element looks broken

---

## Source pointers

- Adapty 2026 paywall experiments win rates: https://adapty.io/blog/paywall-experiments-playbook/
- Adapty H&F regional pricing: https://adapty.io/blog/health-fitness-app-subscription-benchmarks/
- Adapty State of Paywalls 2026 (regional conversion, prices, top-10% thresholds): https://adapty.io/state-of-paywalls/report/
- AppsFlyer 2026 (geo growth): https://www.appsflyer.com/resources/reports/subscription-marketing/
- Apple App Store new metadata languages: https://developer.apple.com/news/
- Apple App Store Connect pricing: https://developer.apple.com/help/app-store-connect/manage-subscriptions/
- iOS internationalization: https://developer.apple.com/design/human-interface-guidelines/inclusion
