# Table

Rows to compare. Numbers align right with `num`, and units go in the column header. The wrapper scrolls sideways on narrow screens.

```html
<div class="sl-table"><table><thead><tr><th>Station</th><th>Status</th><th class="num">Output, kW</th></tr></thead><tbody><tr><td>Pump house 1</td><td><span class="sl-status">Ready</span></td><td class="num">184</td></tr><tr><td>Pump house 2</td><td><span class="sl-status sl-status--caution">Drifting</span></td><td class="num">167</td></tr><tr><td>Tide gate 3</td><td><span class="sl-status sl-status--alert">Offline</span></td><td class="num">0</td></tr></tbody></table></div>
```
