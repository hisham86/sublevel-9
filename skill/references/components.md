# Sublevel 9 components

## Screen

The page shell: ground colour, faint scanlines and padding. Wrap a whole page in `sl sl-screen` once. Put `data-theme="command"`, `"blueprint"` or `"red-alert"` on the root element. Never nest screens.

```html
<div class="sl-screen sl-stack"><div class="sl-hex"></div><h1 class="sl-title">Night shift</h1><p>Everything is quiet until the data says otherwise. <span class="sl-jp">制御室</span></p></div>
```


## HexField

The signature texture: a honeycomb of outline cells. Use one per screen, as a strip at the top edge or a tall field behind empty space. `--trace` and `--alert` change its colour. It is decoration, so add `aria-hidden="true"`; for cells that carry data use SectorMap.

```html
<div class="sl-stack"><div class="sl-hex"></div><div class="sl-hex sl-hex--trace sl-hex--tall"></div></div>
```


## HazardStrip

Diagonal warning stripes. Use only beside something that can cause loss, such as a delete action or an emergency. For ordinary decoration use the hex field.

```html
<div class="sl-stack"><div class="sl-hazard"></div><div class="sl-hazard sl-hazard--alert"></div></div>
```


## Panel

A titled container. The solid header strip carries the English title and an optional Japanese caption in `sl-jp`. Use `--quiet` for supporting panels, and `--alert` for the one panel that needs action. Do not nest panels.

```html
<div class="sl-grid"><section class="sl-panel"><header class="sl-panel__head">Water level <span class="sl-jp">水位</span></header><div class="sl-panel__body">Holding at 2.4 m. Next reading in 10 minutes.</div></section><section class="sl-panel sl-panel--quiet"><header class="sl-panel__head">Notes <span class="sl-jp">記録</span></header><div class="sl-panel__body">A quiet header for supporting information.</div></section><section class="sl-panel sl-panel--alert"><header class="sl-panel__head">Gate 3 stuck <span class="sl-jp">水門異常</span></header><div class="sl-panel__body">Send a crew before the 18:00 tide.</div></section></div>
```


## Button

Starts an action. One primary button per panel; use `--quiet` for the rest and `--alert` for destructive actions. Label it with a verb and object. Always 44px tall.

```html
<div class="sl-row"><button class="sl-button">Start run</button><button class="sl-button sl-button--quiet">View log</button><button class="sl-button sl-button--alert">Shut down</button><button class="sl-button" disabled>Locked</button></div>
```


## SegmentedControl

Switches one view between two to four options. The consumer updates `aria-pressed`. Use tabs when the content below is entirely different.

```html
<div class="sl-segment" role="group" aria-label="Range"><button aria-pressed="false">Day</button><button aria-pressed="true">Week</button><button aria-pressed="false">Month</button></div>
```


## Tabs

Moves between separate sections. The row scrolls sideways on phones. The consumer handles arrow keys, `aria-selected` and the matching tab panels.

```html
<div class="sl-tabs" role="tablist"><button role="tab" aria-selected="true">Overview</button><button role="tab" aria-selected="false">Signals</button><button role="tab" aria-selected="false">History</button></div>
```


## Field

A labelled input, select, textarea or slider. Errors use `--error` and say how to fix the value. Placeholder text never replaces the label.

```html
<div class="sl-grid"><div class="sl-field"><label for="a">Station name</label><input id="a" value="Pump house 2"><span class="sl-field__note">Shown on every screen.</span></div><div class="sl-field"><label for="b">Zone</label><select id="b"><option>North</option><option>South</option></select></div><div class="sl-field sl-field--error"><label for="d">Pressure limit</label><input id="d" value="980" aria-invalid="true" aria-describedby="dn"><span id="dn" class="sl-field__note">Enter a value from 0 to 600 kPa.</span></div><div class="sl-field"><label for="s">Threshold</label><input id="s" type="range" value="60"></div></div>
```


## Choice

Checkbox, radio and switch on native inputs. Radios are round, checkboxes are square. Use the switch only when the change applies at once.

```html
<div><label class="sl-choice"><input type="checkbox" checked> Record this session</label><label class="sl-choice"><input type="radio" name="r" checked> Manual control</label><label class="sl-choice"><input type="radio" name="r"> Automatic control</label><label class="sl-choice"><input type="checkbox" role="switch" checked> Night lighting</label></div>
```


## Status

A light with a word. Shape changes with state as well as colour: hexagon, triangle, square, ring. Always include the word.

```html
<div class="sl-row" style="gap:24px"><span class="sl-status">Ready</span><span class="sl-status sl-status--caution">Drifting</span><span class="sl-status sl-status--alert">Offline</span><span class="sl-status sl-status--off">Not in use</span></div>
```


## Tag

A short code or category. Tags are not clickable and do not show status; use Status for that.

```html
<div class="sl-row"><span class="sl-tag">S9-04</span><span class="sl-tag">v2.1</span><span class="sl-tag sl-tag--signal">Live</span></div>
```


## Alert

A notice in four levels. Say what happened, then what to do. Only the alert level is filled, so it wins the screen. Add `role="alert"` to that one when it appears live. Works as a toast when positioned by the consumer.

```html
<div class="sl-stack"><div class="sl-alert"><strong>Shift change at 19:00</strong>Hand over open items before you leave.</div><div class="sl-alert sl-alert--nominal"><strong>Backup complete</strong>All 12 stations saved.</div><div class="sl-alert sl-alert--caution"><strong>Battery at 22%</strong>Plug in within two hours.</div><div class="sl-alert sl-alert--alert" role="alert"><strong>Signal lost</strong>Station 7 has not replied for 5 minutes. Call the crew.</div></div>
```


## Emergency

The full takeover: one word, one instruction. Pair it with `data-theme="red-alert"` on the root. Reserve it for something the reader must act on this minute. Never flash the whole block.

```html
<div class="sl-emergency" role="alert"><div class="sl-hazard"></div><div class="sl-emergency__body"><div class="sl-emergency__word">Stop</div><p>Pressure is above the safe limit. Close valve A now.</p><span style="font:900 26px/1.2 var(--font-jp)">緊急停止</span></div><div class="sl-hazard"></div></div>
```


## Dialog

A native `dialog` for decisions that block the work. Open it with `showModal()`. The title is a question, and the buttons repeat its verb.

```html
<dialog open class="sl-dialog" style="position:static;margin:0" aria-labelledby="t"><header class="sl-panel__head" id="t">Shut down station 7?</header><div class="sl-dialog__body"><p>Its readings stop until someone restarts it on site.</p><div class="sl-row"><button class="sl-button sl-button--alert">Shut down</button><button class="sl-button sl-button--quiet">Keep running</button></div></div></dialog>
```


## Stat

One important number with its unit. Limit a screen to four. Say what the number means in the label, and put units in `small`.

```html
<div class="sl-grid"><div class="sl-stat"><span>Output</span><span class="sl-stat__value">412<small>kW</small></span><span class="sl-jp">出力</span></div><div class="sl-stat"><span>Crew on site</span><span class="sl-stat__value">18</span><span class="sl-jp">乗員</span></div></div>
```


## Countdown

Time left to one event. The consumer calculates the values from a real date. Drop the seconds when the event is more than a week away.

```html
<div class="sl-countdown" role="timer" aria-label="Time to launch"><div><b>09</b><span>days</span></div><div><b>14</b><span>hours</span></div><div><b>27</b><span>min</span></div><div><b id="s">36</b><span>sec</span></div></div>
```


## Meter

A level or progress value from 0 to 100%. Set `--at` for the fill and `--tone` for a status colour. Always print the number.

```html
<div class="sl-stack"><div class="sl-meter"><div class="sl-meter__top"><span>Fuel</span><span class="sl-data">72%</span></div><div class="sl-meter__track" role="meter" aria-label="Fuel" aria-valuenow="72" aria-valuemin="0" aria-valuemax="100"><div class="sl-meter__fill" style="--at:72%"></div></div></div><div class="sl-meter"><div class="sl-meter__top"><span>Storage free</span><span class="sl-data">9%</span></div><div class="sl-meter__track" role="meter" aria-label="Storage free" aria-valuenow="9" aria-valuemin="0" aria-valuemax="100"><div class="sl-meter__fill" style="--at:9%;--tone:var(--alert)"></div></div></div></div>
```


## RangeTrack

Shows where a value sits across zones. Set each zone width with `--w` and the marker with `--at`. Name the zones under the track, because colour alone is not enough.

```html
<div><strong>Heart rate, 141 bpm</strong><div class="sl-range" role="img" aria-label="141 bpm, in the easy zone"><i style="--w:46;--tone:var(--nominal)"></i><i style="--w:24;--tone:var(--caution)"></i><i style="--w:30;--tone:var(--alert)"></i><b style="--at:41%"></b></div><div class="sl-range__scale"><span>100 easy</span><span>146 steady</span><span>170+ hard</span></div></div>
```


## LevelBars

A small bar chart for up to twelve values. Bars start at zero; print each value below. Highlight at most one bar.

```html
<div class="sl-bars" role="img" aria-label="Weekly distance: 18, 22, 27, 31, 20 km"><div><i style="--at:58%"></i>18</div><div><i style="--at:71%"></i>22</div><div><i style="--at:87%"></i>27</div><div><i style="--at:100%;--tone:var(--caution)"></i>31</div><div><i style="--at:64%"></i>20</div></div>
```


## Trace

A line chart or waveform on a grid. Provide the SVG path from real data. The second series is dashed so it reads without colour, and `is-limit` draws a threshold. Label the axes in the surrounding panel.

```html
<div class="sl-trace"><svg viewBox="0 0 800 160" role="img" aria-label="Two signals drifting out of phase, both under the limit"><line class="is-limit" x1="0" x2="800" y1="18" y2="18"/><path class="is-second" d="…"/><path d="…"/></svg></div>
```


## SectorMap

A honeycomb for many small units, such as rooms, servers or training days. Put each row in its own `div`; even rows shift by half a cell. Set each `data-state`: `on`, `caution`, `alert`, or none for idle. Set `--cell` for the size (60px by default, 36px suits phones). Below 36px, drop the numbers and provide a table.

```html
<div class="sl-sectors" role="img" aria-label="27 sectors: 16 on, 1 caution, 1 alert, 9 idle"><div><span data-state="on">01</span><span data-state="on">02</span><span data-state="on">03</span><span data-state="on">04</span><span data-state="on">05</span><span data-state="on">06</span><span data-state="on">07</span><span data-state="on">08</span><span data-state="on">09</span></div><div><span data-state="caution">10</span><span data-state="on">11</span><span>12</span><span data-state="alert">13</span><span data-state="on">14</span><span data-state="on">15</span><span data-state="on">16</span><span data-state="on">17</span><span data-state="on">18</span></div><div><span data-state="on">19</span><span>20</span><span>21</span><span>22</span><span>23</span><span>24</span><span>25</span><span>26</span><span>27</span></div></div>
```


## Council

Independent judges, one verdict. Each seat shows its vote, name and reason. Set `data-vote` to `yes`, `caution` or `no`. State the rule that turned votes into the verdict. Use three to five seats.

```html
<div class="sl-stack"><ul class="sl-council" style="padding:0"><li data-vote="yes"><div class="sl-council__mark"><span>Go</span></div><strong>Recovery</strong><span class="sl-muted">Slept 7 h 40 min</span></li><li data-vote="caution"><div class="sl-council__mark"><span>Easy</span></div><strong>Load</strong><span class="sl-muted">Volume up 14%</span></li><li data-vote="yes"><div class="sl-council__mark"><span>Go</span></div><strong>Weather</strong><span class="sl-muted">26 °C, dry</span></li></ul><div class="sl-verdict">Run easy <small>2 go, 1 easy. The most cautious vote sets the pace.</small></div></div>
```


## EventLog

Time-stamped events, newest first. The level word always appears. Keep each entry to one line where possible.

```html
<ul class="sl-log" style="padding:0" tabindex="0" aria-label="Event log"><li data-level="alert"><time>18:42</time><b>ALERT</b><span>Station 7 stopped replying</span></li><li data-level="caution"><time>18:39</time><b>WATCH</b><span>Station 7 response slow, 2.1 s</span></li><li><time>18:30</time><b>OK</b><span>Hourly backup complete</span></li><li><time>18:02</time><b>OK</b><span>Evening crew signed in</span></li></ul>
```


## Table

Rows to compare. Numbers align right with `num`, and units go in the column header. The wrapper scrolls sideways on narrow screens.

```html
<div class="sl-table"><table><thead><tr><th>Station</th><th>Status</th><th class="num">Output, kW</th></tr></thead><tbody><tr><td>Pump house 1</td><td><span class="sl-status">Ready</span></td><td class="num">184</td></tr><tr><td>Pump house 2</td><td><span class="sl-status sl-status--caution">Drifting</span></td><td class="num">167</td></tr><tr><td>Tide gate 3</td><td><span class="sl-status sl-status--alert">Offline</span></td><td class="num">0</td></tr></tbody></table></div>
```


## Steps

Progress through a fixed order of three to six steps. Mark finished steps `data-state="done"` and the present one `aria-current="step"`.

```html
<ol class="sl-steps" style="padding:0"><li data-state="done">Fuel loaded</li><li data-state="done">Crew aboard</li><li aria-current="step">Final check</li><li>Launch</li></ol>
```


## Details

Shows and hides supporting information using native `details`. Never hide a warning inside one.

```html
<div><details class="sl-details" open><summary>Why did the gate stop?</summary><div>The motor overheated at 17:55 and cut its own power.</div></details><details class="sl-details"><summary>Who is on call?</summary><div>The evening crew, until 07:00.</div></details></div>
```
