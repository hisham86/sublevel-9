# Panel

A titled container. The solid header strip carries the English title and an optional Japanese caption in `sl-jp`. Use `--quiet` for supporting panels, and `--alert` for the one panel that needs action. Do not nest panels.

```html
<div class="sl-grid"><section class="sl-panel"><header class="sl-panel__head">Water level <span class="sl-jp">水位</span></header><div class="sl-panel__body">Holding at 2.4 m. Next reading in 10 minutes.</div></section><section class="sl-panel sl-panel--quiet"><header class="sl-panel__head">Notes <span class="sl-jp">記録</span></header><div class="sl-panel__body">A quiet header for supporting information.</div></section><section class="sl-panel sl-panel--alert"><header class="sl-panel__head">Gate 3 stuck <span class="sl-jp">水門異常</span></header><div class="sl-panel__body">Send a crew before the 18:00 tide.</div></section></div>
```
