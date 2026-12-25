# Alert

A notice in four levels. Say what happened, then what to do. Only the alert level is filled, so it wins the screen. Add `role="alert"` to that one when it appears live. Works as a toast when positioned by the consumer.

```html
<div class="sl-stack"><div class="sl-alert"><strong>Shift change at 19:00</strong>Hand over open items before you leave.</div><div class="sl-alert sl-alert--nominal"><strong>Backup complete</strong>All 12 stations saved.</div><div class="sl-alert sl-alert--caution"><strong>Battery at 22%</strong>Plug in within two hours.</div><div class="sl-alert sl-alert--alert" role="alert"><strong>Signal lost</strong>Station 7 has not replied for 5 minutes. Call the crew.</div></div>
```
