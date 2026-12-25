# Meter

A level or progress value from 0 to 100%. Set `--at` for the fill and `--tone` for a status colour. Always print the number.

```html
<div class="sl-stack"><div class="sl-meter"><div class="sl-meter__top"><span>Fuel</span><span class="sl-data">72%</span></div><div class="sl-meter__track" role="meter" aria-label="Fuel" aria-valuenow="72" aria-valuemin="0" aria-valuemax="100"><div class="sl-meter__fill" style="--at:72%"></div></div></div><div class="sl-meter"><div class="sl-meter__top"><span>Storage free</span><span class="sl-data">9%</span></div><div class="sl-meter__track" role="meter" aria-label="Storage free" aria-valuenow="9" aria-valuemin="0" aria-valuemax="100"><div class="sl-meter__fill" style="--at:9%;--tone:var(--alert)"></div></div></div></div>
```
