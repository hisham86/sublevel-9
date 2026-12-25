# Sublevel 9

Sublevel 9 is a design system for screens that look like an underground command centre in 1995: true black, amber signage, terminal green, wireframe cyan and alarm red.

It is fan-inspired by the NERV interfaces in *Neon Genesis Evangelion*. The palette and mood follow that genre. The name, organisation, components, wording and code are its own, and it is not affiliated with or endorsed by the rights holders.

## Principles

1. **The screen is off until needed.** Most of it stays `ground`. Light something only when it carries information.
2. **Colour has a job.** `signal` is identity and action. `nominal`, `caution` and `alert` are status and nothing else. `trace` is live data.
3. **One alarm at a time.** If two things are red, the reader cannot tell which to fix first.
4. **Density is authority, legibility is law.** Pack in data, not ornament. No text below 14px.
5. **Two scripts, one message.** English leads. A short Japanese caption supports it, always a real translation.

## Voice

Write like an operations officer: clipped, factual, slightly too serious.

- Yes: "Station 7 has not replied for 5 minutes. Call the crew."
- No: "Oops! Something went wrong."
- Buttons are a verb and an object: "Start run", "Shut down".
- Mark sample data as sample data.

| English | Japanese caption |
|---|---|
| Warning | 警告 |
| Emergency | 緊急 |
| Emergency stop | 緊急停止 |
| Normal | 正常 |
| Fault | 異常 |
| Ready | 準備完了 |
| Control room | 制御室 |
| Operations HQ | 作戦本部 |
| Verdict | 判定 |
| Approved | 承認 |
| Log | 記録 |

## Look

**Themes.** Set `data-theme` on the root element. `command` (amber on black) is the default. `blueprint` is cyan wireframe, for maps, plans and technical views. `red-alert` turns the room red, for real emergencies only.

**Type.** `Noto Serif Display` at its heaviest and narrowest (weight 900, `font-stretch: extra-condensed`) is the title voice, in capitals. `Noto Serif JP` 900 sets the Japanese captions. `Saira Extra Condensed` handles buttons, panel headers and big numbers. `IBM Plex Sans Condensed` carries every sentence, and `IBM Plex Mono` the readouts and logs.

The bundled Japanese font holds only common interface words. For other characters, load Noto Serif JP from Google Fonts.

**Hex field.** Hexagons are the signature shape: outline cells as texture, filled cells as data, votes and status lights. Use one decorative hex field per screen.

**Shape.** Panels have two cut corners and a solid header. Everything else is square. The only glow is the faint phosphor one on titles and countdowns.

**Motion.** Only a status that needs attention may blink (`sl-blink`), slowly, and it stops under reduced motion. Never flash large areas.

**Icons.** There is no icon set. Use words, the status shapes and numbers.

## Using it

1. Load the tokens, then `components/bundle.css`.
2. Put `class="sl sl-screen"` on the page wrapper and `data-theme="command"` on the root.
3. Build from the classes below. They are plain HTML and CSS, so they work in any framework.
4. Use tokens for any new part. Never paste hex values.

| Group | Components |
|---|---|
| Structure | Screen, HexField, HazardStrip, Panel |
| Actions | Button, SegmentedControl, Tabs |
| Inputs | Field, Choice |
| Feedback | Status, Tag, Alert, Emergency, Dialog |
| Instruments | Stat, Countdown, Meter, RangeTrack, LevelBars, Trace, SectorMap |
| Decisions | Council |
| Data | EventLog, Table, Steps, Details |
| Example screen | ControlRoom |

Start from **ControlRoom**, the full example screen.

## Keep it fan-safe

- Do not add the NERV name or logo, or any emblem, character or exact screen from the series.
- Do not call a product built with this official or affiliated.

## Credits

All code here was written new. Four MIT-licensed fan projects were studied for palette and range of parts: [nerv-ui by mdrbx](https://github.com/mdrbx/nerv-ui), [nerv-ui by TheGreatGildo](https://github.com/TheGreatGildo/nerv-ui), [nerv-ui by Owito](https://github.com/Owito/nerv-ui) and [eva-ink by ITu-Dev](https://github.com/ITu-Dev/eva-ink). The fonts are under the SIL Open Font License 1.1.
