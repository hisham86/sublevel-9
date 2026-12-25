# Trace

A line chart or waveform on a grid. Provide the SVG path from real data. The second series is dashed so it reads without colour, and `is-limit` draws a threshold. Label the axes in the surrounding panel.

```html
<div class="sl-trace"><svg viewBox="0 0 800 160" role="img" aria-label="Two signals drifting out of phase, both under the limit"><line class="is-limit" x1="0" x2="800" y1="18" y2="18"/><path class="is-second" d="…"/><path d="…"/></svg></div>
```
