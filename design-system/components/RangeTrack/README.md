# RangeTrack

Shows where a value sits across zones. Set each zone width with `--w` and the marker with `--at`. Name the zones under the track, because colour alone is not enough.

```html
<div><strong>Heart rate, 141 bpm</strong><div class="sl-range" role="img" aria-label="141 bpm, in the easy zone"><i style="--w:46;--tone:var(--nominal)"></i><i style="--w:24;--tone:var(--caution)"></i><i style="--w:30;--tone:var(--alert)"></i><b style="--at:41%"></b></div><div class="sl-range__scale"><span>100 easy</span><span>146 steady</span><span>170+ hard</span></div></div>
```
