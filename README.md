# watch-config

Remote settings for a personal watch app. The watch downloads `config.json` every hour, and twice
(right away and 6 minutes later) when it receives a `sync` command. Changes are reported back.

## Rules

- Only the keys below are accepted. Any other key, or a value out of range, rejects the whole file;
  the watch keeps the last valid version.
- Keys starting with `_` are comments.
- A key removed from the file returns to the watch's built-in value.
- No URLs or secrets here: the repository is public.

## Keys and allowed ranges

Thresholds are in mmol/L and compared with the value rounded to 0.1, as shown on the display.

| Key | Range |
|---|---|
| `bg.staleMin` | 10–30 |
| `bg.missingMin` | 15–60, greater than `bg.staleMin` |
| `bg.histMin` | 20–60 |
| `bg.bgColors` | 1–8 rules `{ below \| upTo: 1–30, bg: "#rgb", fg: "#rgb" }`, evaluated top-down (`below` exclusive, `upTo` inclusive) |
| `alarms.low.upTo` | 3.5–6 (inclusive), greater than `alarms.urgent.upTo` |
| `alarms.low.buzzCount` | 1–10 |
| `alarms.low.onMs`, `alarms.low.offMs` | 100–2000 |
| `alarms.low.snoozeMin` | 5–120 |
| `alarms.low.remindS`, `alarms.fall.remindS` | 60–900 – repeat the buzz until acknowledged |
| `alarms.low.unackMin`, `alarms.fall.unackMin`, `alarms.urgent.unackMin` | 2–30 – report "not acknowledged" once after this time |
| `alarms.urgent.upTo` | 2.8–4 (inclusive) |
| `alarms.urgent.onMs` | 300–2000 |
| `alarms.urgent.offMs` | 300–5000 |
| `alarms.urgent.slowAfterMin` | 5–120 |
| `alarms.urgent.slowEveryS` | 30–300 |
| `alarms.urgent.snoozeMin` | 5–60 |
| `alarms.urgent.wearCheck` | true / false |
| `alarms.urgent.notWornS` | 5–120 |
| `alarms.urgent.recheckS` | 30–600 |
| `alarms.urgent.recheckOnS` | 5–60 |
| `alarms.predikce_hypo_low` | true / false – warn when the last 5-minute change, applied once more, reaches `alarms.low.upTo` |
| `alarms.fall.buzzCount` | 1–10 |
| `alarms.fall.onMs`, `alarms.fall.offMs` | 100–2000 |
| `alarms.fall.snoozeMin` | 5–120 |
| `alarms.nodata.afterMin` | 10–60 |
| `alarms.nodata.everyS` | 60–900 |
| `alarms.nodata.buzzCount` | 1–10 |
| `alarms.nodata.onMs`, `alarms.nodata.offMs` | 100–2000 |
| `alarms.nodata.snoozeMin` | 10–180 |
| `alarms.nodata.wearCheck` | true / false |
| `alarms.*.text`, `alarms.nodata.textBle` | 1–24 ASCII characters |
| `alarms.*.icon` | built-in icon name or an image file on the watch (`a-z0-9`, max 12) |
| `light.doubleTap` | true / false |
| `light.onS` | 2–15 |
| `wear.minMove` | 0–400 – heartbeat reports "worn" only with at least this movement in the last 10 minutes (0 = off) |
