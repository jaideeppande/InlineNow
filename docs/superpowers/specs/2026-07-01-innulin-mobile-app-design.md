# innulin — Cross-Platform Mobile App (Design Spec)

**Date:** 2026-07-01
**Source design:** `Innulin.dc.html` (Claude Design project `3ca183af-aec8-4bcd-899a-02808e3e03d7`)
**Status:** Approved (brainstorming) → ready for implementation planning

## 1. Summary

innulin is a light-theme, iOS-first mobile app that combines **clinical-grade daily
diabetes management** with a **regulated cold-chain insulin e-pharmacy**. This spec
covers building the design as a single **React Native + Expo** codebase targeting
**iOS and Android**, as a **navigable prototype with realistic mock data** and a
**working bolus-dose calculation**. No backend.

### Approved decisions

| Decision | Choice |
|----------|--------|
| Framework | React Native + Expo (managed), TypeScript |
| Navigation | Expo Router (file-based): bottom tabs + stack/modal |
| Scope | All 11 screens from the design |
| Interactivity | Navigable prototype, in-memory mock data, real bolus math |
| Theme | Light only (matches design) |
| Backend | None (mock data + React Context state) |

## 2. Brand & design system

- **Typography:** `Plus Jakarta Sans` (UI / headings / body, weights 400–800),
  `DM Mono` (data, units, time). Loaded via `@expo-google-fonts/*`.
- **Color tokens** (from the design's "Visual system"):
  - Brand `#2F6FED`, Brand deep `#1E50C9`, Care/teal `#12B5A2`
  - In-range `#27B16E`, High `#F59E1B`, Low `#E5484D`, Cold-chain `#2BB8E8`
  - Surfaces: app bg `#E9EEF5` / screen bg `#F4F7FB`, card `#FFFFFF`
  - Text: primary `#16233B`, secondary `#42526B`, muted `#5A6B84`, faint `#93A1B7`
  - Tonal fills: blue `#EAF1FE`, teal `#E2F6F2`, amber `#FDF1DC`, red `#FCE9EA`
  - Border `#E6ECF4` / `#EEF3F9`
- **Shape:** cards radius 20–24, pills/chips 999, buttons 13–16. Soft shadow
  `0 8px 24px rgba(21,35,59,0.06)`.
- **Iconography:** inline stroke SVGs (1.8–2.4 width) → ported to `react-native-svg`.

These become `src/theme/tokens.ts` and `src/theme/typography.ts`, the single source of
truth every component reads from.

## 3. Device-frame adaptation

The design renders inside a web **iOS device frame** (`ios-frame.jsx`: bezel, dynamic
island, status bar, home indicator). On a real device the OS supplies all of that, so:

- **Drop** the bezel, dynamic island, and home indicator.
- **Replace** the faux status bar with `expo-status-bar` + `react-native-safe-area-context`
  (`SafeAreaView`) so headers respect the real notch/insets.
- The **screen content** (cards, charts, layout, spacing) stays pixel-faithful.
- iOS "liquid glass" translucent nav/tab bar → `expo-blur` `BlurView`; on Android it
  falls back to a semi-opaque white surface. Visual language is otherwise identical on
  both platforms (brand-driven, not OS-driven).

## 4. Navigation map

```
Root Stack (app/_layout.tsx) — loads fonts, theme, providers
├── (tabs)/_layout.tsx — Bottom tab bar + center gradient FAB
│   ├── index      → Home · Dashboard
│   ├── log        → Log (entry history; FAB/CTA → quick-log)
│   ├── shop/      → Shop stack
│   │   ├── index  → Catalog
│   │   └── [id]   → Product detail
│   ├── reports    → Reports (TIR / AGP / PDF export)
│   └── profile    → Profile & caregiver sharing
├── quick-log      → New entry (presented modally; segmented Glucose/Insulin/Meal/More)
├── bolus          → Bolus calculator (pushed)
├── cart           → Cart & checkout
├── rx-upload      → Prescription upload + verification
└── order/[id]     → Order tracking (cold-chain)
```

- **Bottom tab bar:** Home · Log · Shop · Reports · Profile. A center **gradient FAB**
  (overlaid, not a tab) opens **Quick Log** as a modal.
- **Active/inactive** tab colors per design: active `#2F6FED`, inactive `#93A1B7`.

## 5. The 11 screens (from design)

**Group A — Daily management**
1. **Home · Dashboard** — greeting header (bell w/ badge, avatar), CGM live hero
   (value, trend pill, sparkline), Time-in-Range bar + breakdown, 2×2 stat tiles
   (avg glucose, est. A1C, active insulin/IOB, supply-ships card), "Today" timeline,
   FAB, tab bar.
2. **Quick Log** — modal "New entry"; segmented control (Glucose/Insulin/Meal/More);
   glucose value with −/+ steppers and tag chips (Before meal/After meal/Fasting/Bedtime);
   inline insulin dose + injection-site rotation chips; note row; Save CTA.
3. **Bolus Calculator** — carbs + current BG inputs; "your ratios" (carb ratio,
   sensitivity, target, IOB); gradient result card with breakdown (food / correction /
   IOB); **amber safety disclaimer**; Edit + Confirm CTAs.

**Group B — Cold-chain e-pharmacy**
4. **Shop · Catalog** — title + cart badge, search, cold-chain trust strip, category
   chips, 2-col product grid (cold-chain ❄ + Rx badges).
5. **Product detail** — NovoRapid FlexPen: imagery placeholder, price, cold-chain/Rx
   trust, quantity stepper, add-to-cart.
6. **Cart & checkout** — line items w/ qty, cold-chain note, totals, checkout CTA.
7. **Rx upload + verification** — upload prescription, verification status states.
8. **Order tracking** — cold-chain shipment timeline/status.

**Group C — Trust, insight & care**
9. **Reports · PDF export** — Time-in-Range report, AGP graph, logbook, export/share.
10. **Profile & caregiver sharing** — medical info, devices, caregivers, telehealth,
    settings; caregiver sharing controls.

> (Quantity is a sub-state of Product detail; that's why the design lists 11 labels
> across 10 destination screens.)

## 6. Working logic (the "live" parts)

### Bolus calculation — `src/lib/bolus.ts` (pure, unit-tested)

```
food       = carbs / carbRatio
correction = (currentBG - target) / sensitivity
dose       = max(0, food + correction - iob)   // rounded to 0.1 u
```

Must reproduce the design's worked example exactly:
`45g ÷ 10 = 4.5`, `(118−110) ÷ 40 = 0.2`, `− 2.1 IOB` → **2.6 u**.
Edge cases: zero-floor when IOB exceeds need; rounding; missing/zero inputs.

### State (React Context)

- **Cart** (`state/cart.tsx`): items, add/remove, set qty, line + grand totals, badge
  count. Cart math unit-tested.
- **Log** (`state/log.tsx`): saving a Glucose/Insulin/Meal entry prepends it to the
  Home "Today" timeline, so the prototype feels live.

### Mock data — `src/data/mock.ts`

Glucose sparkline series + TIR percentages, stat values, today's timeline, product
catalog (insulin pens, CGM, pens, supplies with cold-chain/Rx flags), orders with
cold-chain status, profile + caregivers. Realistic, matching the design's sample values.

## 7. Component inventory

Reusable UI (`src/components/ui/`): `Card`, `Button` (primary/tonal/ghost/success),
`Chip`, `SegmentedControl`, `StatTile`, `Badge`, `ListRow`, `TrustStrip`, `Stepper`.
Charts (`src/components/charts/`): `Sparkline`, `TimeInRangeBar`, `AGPChart`, `MiniBars`
— all `react-native-svg`. Shell: `SafeScreen`, `AppHeader`, `TabBar`, `Fab`.

Each component reads tokens from the theme; no hard-coded hex inside screens.

## 8. Testing & verification

- **Unit (jest-expo, written first per TDD):** `bolus.ts` (food/correction/IOB,
  zero-floor, rounding, the canonical 2.6u case); cart totals & qty math.
- **Manual/visual:** run in Expo (iOS simulator + Android emulator / Expo Go); verify
  Home, Bolus, and Shop render faithfully and navigation works end-to-end (tab switch,
  FAB→Quick Log, Shop→Product→Cart→Rx→Order).
- App must build and launch clean on both platforms.

## 9. Out of scope (YAGNI)

Real authentication, real pharmacy/payment backend, real CGM/device integration,
push notifications, telehealth video, dark theme, localization. All deferred.

## 10. Build approach

1. **Foundation pass (sequential):** scaffold Expo+TS+Router project, install deps,
   theme tokens, typography/font loading, base UI components, chart primitives, mock
   data, contexts, nav shell (tabs + FAB + placeholder routes). Tests for `bolus.ts`
   and cart math.
2. **Screen pass (parallelizable):** with the foundation stable, the 10 destination
   screens are largely independent and can be built by parallel agents, each consuming
   the shared theme/components/mock data.
3. **Integration & verification:** wire navigation, run on both platforms, fix.
