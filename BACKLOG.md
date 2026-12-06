# Backlog

## Firmware

| # | Item | Notes |
|---|---|---|
| 1 | **Weak Wi-Fi at the tank** | −86 dBm on 2026-11-05 in place; HA 10-day median −86 dBm with dips to −99 (2026-12-05), on the C6FH4's PCB antenna. It works (2.5 h uptime from power-on), but it sits at the edge. Options: move the board out from behind the cabinet or metal, a closer AP, or a board with an external antenna (u.FL). Watch `WiFi Signal` and HA unavailability in history. |
| 2 | **Lid switch + "Pausa Misura"** | Requested 2026-11-06. Lid off → the level entities hold their last value (no spike in HA statistics); resume ~2 min after the lid is back. Three layers: (a) **lid reed switch**, (b) a `Coperchio Aperto` problem entity if open > ~30 min (fault or lid left off), (c) a plausibility check: between refills salt only drops slowly, so a drop of several cm within a minute is held. Plus a manual "Pausa Misura" switch as override. See "Lid switch hardware" below. |
| 3 | **Frozen-value detector** | 2026-11-06 00:11: 1255 consecutive frames at exactly 410 mm (spread 0) with the tank full. **Cause: a broken cable**, not the sensor. A bad connection can therefore produce valid-looking frames at a constant value, which `Sensor` (frames arriving) does not catch. A real echo has mm jitter (81–94 mm the evening before). If N minutes of frames have zero spread, flag a `Sensor Bloccato` problem binary_sensor and stop publishing the level. |
| 4 | **Sensor power under firmware control** | Optional: power-cycle the sensor from the firmware when #3 trips. It draws ~8 mA but more during bursts, so use a small high-side switch (e.g. P-MOSFET), not a GPIO directly. One transistor, so slightly against "no PCB". |

## Lid switch hardware (chosen 2026-11-28)

- **Reed sensor in the lid**, on the vertical face of the lid's inner lip, facing the tank wall, on the side where the sensor cable exits. Its 2 wires run with the sensor cable. A straight reed is fine: over 25 mm on a ~250 mm radius the curve departs by ~0.3 mm.
- **Magnetic tape on the tank's inner wall**, all the way round, at the height of the lip → works at any lid rotation. Use tape **magnetised through the thickness**, not multipole: multipole strips (1.5–3 mm pitch, like fridge magnets) can cancel along a ~10 mm reed. Test with a fridge-magnet strip first; target gap 2–3 mm.
- **Wiring:** reed between **GPIO7** and **GND**, internal pull-up. NO contact closed with the lid on, so a broken wire reads as "lid open" (fail-safe).
- **Part:** Littelfuse 59140-010, 1 NO, flange 23×14×6 mm, 300 mm cable, 0.5 A / 10 W, €3.80. Reichelt: https://www.reichelt.com/it/it/shop/prodotto/sensore_reed_serie_59140_1_no_10_w-260413
  - Check before ordering: the sensitivity grade isn't stated (old "-010" code). Prefer the most sensitive (grade S, 15–20 AT) because the tape field is weak.
  - Check before ordering: the cable is only 300 mm. Extend it with a soldered, heatshrunk joint **outside** the tank, or find a longer-cable variant: joints near the salt are the weak point (see the broken cable, 2026-11-06).
- Alternatives considered: Standex-Meder MK04-1A66B-500W (class B 10–15 mT, 500 mm cable); Omron D2HW sealed long-lever microswitch (if the tape does not reach the reed); Tapeswitch ribbon switch (press-anywhere strip, needs enough lid weight).

## Done

- 2026-11-06 Frozen 41.0 cm reading: a broken cable. Fixed by rewiring; yellow moved to GND at the same time (real-time mode, no filtering inside the sensor).
- 2026-11-06 `Log Frame` switch: the decoded per-frame log, on demand from HA, off at boot. Replaces the VERBOSE-only log.
- 2026-11-05 Calibration mode removed: `publish_interval` and `frame_summary_interval` back to 60s.
