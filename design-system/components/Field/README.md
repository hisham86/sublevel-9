# Field

A labelled input, select, textarea or slider. Errors use `--error` and say how to fix the value. Placeholder text never replaces the label.

```html
<div class="sl-grid"><div class="sl-field"><label for="a">Station name</label><input id="a" value="Pump house 2"><span class="sl-field__note">Shown on every screen.</span></div><div class="sl-field"><label for="b">Zone</label><select id="b"><option>North</option><option>South</option></select></div><div class="sl-field sl-field--error"><label for="d">Pressure limit</label><input id="d" value="980" aria-invalid="true" aria-describedby="dn"><span id="dn" class="sl-field__note">Enter a value from 0 to 600 kPa.</span></div><div class="sl-field"><label for="s">Threshold</label><input id="s" type="range" value="60"></div></div>
```
