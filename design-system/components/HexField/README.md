# HexField

The signature texture: a honeycomb of outline cells. Use one per screen, as a strip at the top edge or a tall field behind empty space. `--trace` and `--alert` change its colour. It is decoration, so add `aria-hidden="true"`; for cells that carry data use SectorMap.

```html
<div class="sl-stack"><div class="sl-hex"></div><div class="sl-hex sl-hex--trace sl-hex--tall"></div></div>
```
