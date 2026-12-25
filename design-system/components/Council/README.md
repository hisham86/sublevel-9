# Council

Independent judges, one verdict. Each seat shows its vote, name and reason. Set `data-vote` to `yes`, `caution` or `no`. State the rule that turned votes into the verdict. Use three to five seats.

```html
<div class="sl-stack"><ul class="sl-council" style="padding:0"><li data-vote="yes"><div class="sl-council__mark"><span>Go</span></div><strong>Recovery</strong><span class="sl-muted">Slept 7 h 40 min</span></li><li data-vote="caution"><div class="sl-council__mark"><span>Easy</span></div><strong>Load</strong><span class="sl-muted">Volume up 14%</span></li><li data-vote="yes"><div class="sl-council__mark"><span>Go</span></div><strong>Weather</strong><span class="sl-muted">26 °C, dry</span></li></ul><div class="sl-verdict">Run easy <small>2 go, 1 easy. The most cautious vote sets the pace.</small></div></div>
```
