<div align="center">

<img src="docs/logo.png" width="190" alt="Power Flow">

# Power Flow

**Battery and charging diagnostics for Android — real numbers, not just a percentage.**

<img src="https://img.shields.io/badge/Android-7.0%2B-2DD4BF?style=flat-square" alt="Android 7.0+">
<img src="https://img.shields.io/badge/version-2.8-2DD4BF?style=flat-square" alt="version 2.8">
<img src="https://img.shields.io/badge/APK-79%20KB-2DD4BF?style=flat-square" alt="79 KB">
<img src="https://img.shields.io/badge/dependencies-none-2DD4BF?style=flat-square" alt="no dependencies">
<img src="https://img.shields.io/badge/network%20calls-none-2DD4BF?style=flat-square" alt="no network">

</div>

---

Your phone tells you "47%". That's it. It never tells you how fast power is actually entering the battery, how much of it is being lost to heat, how healthy the cell is, or how long the charge will really last.

**Power Flow** reads the device's own fuel gauge and shows you what is really happening — live watts, volts and amps, charging speed, time to full, and a battery health figure measured from your own charging behaviour rather than guessed from a cycle count.

The app installs as **PowerVitals** — package `com.powervitals.app`.

---

## Screenshots

<div align="center">

<img src="docs/home.jpg" width="300" alt="Dashboard">
<img src="docs/charts.jpg" width="300" alt="Charts">

**Dashboard** — needle meter, twelve live cards, min/max on every reading · **Charts** — every metric with a labelled axis

</div>

---

## What it does

### A real instrument, not a list of numbers

The centrepiece is an **analogue needle meter** scaled 0 to 50+ watts. The needle glides to each new reading instead of jumping, so a sudden jump in charging power reads as a sweep rather than a flicker. The scale runs past 30 W on purpose — fast chargers would otherwise peg it at the end.

### Twelve live readings, each with its own history

| Card | Shows |
|---|---|
| **Volts** | Battery voltage in volts, with min and max |
| **Amperes** | Current in amps, signed, with min and max |
| **Voltage** | The same reading in millivolts |
| **Current** | The same reading in milliamps |
| **Temperature** | Battery temperature in °C, with min and max |
| **Charge speed** | Gain per hour as a percentage |
| **Time to full** | Estimated time to 100%, plus time to 80% |
| **Discharge speed** | Drain per hour as a percentage |
| **Time to empty** | Estimated runtime on the current drain |
| **Health** | Measured capacity as a share of design capacity |
| **Charging state** | Slow / fast / full / discharging |
| **Power source** | AC, USB, wireless or battery |

Every card carries a **sparkline** of its own recent history, and tapping any one opens a full detail page.

### Colour tells you the direction

Charging is **green**, discharging is **red** — the needle, the values, the charts and the sparklines all follow. Flow figures are **signed**: `+1.9 A` while charging, `-1.9 A` on battery. Charts drop below a marked zero line when the phone is running on its own power, so the moment you unplug is visible at a glance.

### Charts you can actually read

Most battery apps draw an auto-scaled line with no scale on it. These charts carry:

- **Numbered gridlines** on the right, so you can read the value, not just the shape
- A **time axis** — "3m ago" to "now"
- A **noise guard**: if the data varies by less than 2% of its own value, the range is widened so sensor jitter reads as the flat line it really is
- A gradient fill under the curve and a dot on the live value

### Battery health measured from how you actually charge

This is the part that matters most, and it works differently from most apps.

Rather than demanding one long full charge, Power Flow records **every 1% step** while you charge:

- how much charge that single step took (from the fuel gauge's charge counter)
- how many watts were flowing through that step, averaged

Each of the 100 steps keeps its own running average. Because an ordinary day of charging covers most of the range, the picture fills in on its own — no button, no waiting for 100%. Full capacity is the **sum of the 100 per-step averages**, with any steps you haven't hit yet filled in from the mean.

Averaging the watts **inside each step** is what makes it hold up: a slow 5 W overnight charge and a fast 25 W top-up don't cancel each other out, and switching chargers doesn't skew the result.

The Health tab also shows **average charging power by level** — ten bands from 0-10% to 90-100%, each with the average watts your phone draws there. That is a genuine charger-comparison tool, built from data you already collected.

### Runs in the background

Tracking continues with the app closed, using a scheduled job that only runs while the phone is charging and survives a reboot. The app asks for a **battery-optimisation exemption** so Android and Samsung's battery manager don't kill that job — there is a one-tap prompt for it on the Health tab and a live status row in Settings.

---

## How the numbers are derived

Everything comes from the public Android battery APIs — no root, no private interfaces, no server.

| Value | Source |
|---|---|
| Level | `ACTION_BATTERY_CHANGED` → `EXTRA_LEVEL` / `EXTRA_SCALE` |
| Voltage | `EXTRA_VOLTAGE` (millivolts) |
| Temperature | `EXTRA_TEMPERATURE` (tenths of °C) |
| Charging state, source | `EXTRA_STATUS`, `EXTRA_PLUGGED` |
| Current | `BatteryManager.BATTERY_PROPERTY_CURRENT_NOW` |
| Charge | `BatteryManager.BATTERY_PROPERTY_CHARGE_COUNTER` (µAh) |

Derived:

```
power (W)        = voltage (V) × current (A)
speed (%/hr)     = current (µA) / capacity (µAh) × 100
time to full     = (100 − level) / speed
time to empty    = level / speed
health (%)       = measured capacity / design capacity × 100
```

### The milliamps trap

Android documents `BATTERY_PROPERTY_CURRENT_NOW` as returning **microamps**. Several manufacturers — Samsung among them — actually return **milliamps**. An app that trusts the documentation divides a real 1,893 mA by 1,000 and shows 0.002 A; one that trusts the raw number shows 1,893 A.

This is the single most common reason two battery apps disagree on the same phone. Power Flow detects the scale: a value small enough to be milliamps is multiplied up, and implausible results are discarded rather than displayed. This is also why the app works on a Galaxy F34 where a naive reading returns nothing.

### Design capacity

Read from `/sys/class/power_supply/battery/charge_full_design` where the device exposes it. Some phones — Samsung again — hide that node. When it is unavailable the app falls back to an estimate and marks it **(est.)** so the figure is never passed off as measured.

---

## Under the hood

- **One activity, four sections** — Home, Charts, Health, Settings, with a bottom bar
- **Custom-drawn views, no UI library** — `NeedleGauge`, `LineChart`, `Spark`, `GlowBackdrop`
- **No third-party dependencies at all** — no AndroidX, no ads SDK, no analytics
- **No network permission**, so the app physically cannot phone home
- **~79 KB APK**, signed, installs on Android 7.0 and up
- Storage is a single `SharedPreferences` file holding the 100 step buckets

| File | Role |
|---|---|
| `MainActivity` | Screens, cards, navigation, the 2-second live tick |
| `BatteryReader` | All battery reads, including the milliamp normalisation |
| `HealthTracker` | The 1% step model and capacity estimate |
| `TrackerJobService` | Background sampling, 15-minute periodic, charging only |
| `BatteryOpt` | Battery-optimisation exemption check and request |
| `NeedleGauge` | The analogue meter, with eased needle movement |
| `LineChart` | Axis labels, noise guard, gradient fill, zero line |
| `Spark` | The inline trend line inside each card |
| `GlowBackdrop` | The drifting teal ellipses behind the UI |

---

## Known limits

**Samsung hides some battery nodes.** One UI blocks access to parts of `/sys/class/power_supply`, so a few raw values simply aren't available to any third-party app. Power Flow reads what the public API offers and corrects the known unit quirks, rather than showing a confident-looking wrong number.

**Health needs a little patience.** The per-step model is usable after a handful of charge steps and tightens as coverage grows. The Health tab shows exactly how many of the 100 levels you have covered.

**Background tracking needs the exemption.** Android's battery optimisation will defer the sampling job otherwise. The app prompts for it once, and Settings shows the current status.

---

## Version history

| Version | Change |
|---|---|
| **2.8** | Battery-optimisation exemption request, with a live status row and a Health-tab prompt |
| **2.7** | Health rebuilt on per-1% steps with per-step wattage averaging; power-by-level breakdown |
| **2.6** | Health tracked automatically in the background — the manual calibration button is gone |
| **2.5** | Green/red state colouring, signed flow values, charts that go negative, sparkline in every card |
| **2.4** | Fixed charge speed showing the discharge rate; distinct background ellipses; readable chart axes |
| **2.3** | Volts and Amperes cards alongside the millivolt and milliamp readings |
| **2.2** | New adaptive icon — the needle meter |
| **2.1** | Breathing backdrop, card glow, eased needle, discharge speed and time-to-empty fixes |
| **2.0** | Complete rebuild: needle meter, card grid, bottom navigation, detail pages |

---

## Contact

Built by **TANG Software**.
Questions, bugs or charger data worth sharing: **tangydust@zohomail.in**

<div align="center">
<sub>Power Flow · battery and charging diagnostics for Android</sub>
</div>
