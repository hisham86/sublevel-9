# SectorMap

A honeycomb for many small units, such as rooms, servers or training days. Put each row in its own `div`; even rows shift by half a cell. Set each `data-state`: `on`, `caution`, `alert`, or none for idle. Set `--cell` for the size (60px by default, 36px suits phones). Below 36px, drop the numbers and provide a table.

```html
<div class="sl-sectors" role="img" aria-label="27 sectors: 16 on, 1 caution, 1 alert, 9 idle"><div><span data-state="on">01</span><span data-state="on">02</span><span data-state="on">03</span><span data-state="on">04</span><span data-state="on">05</span><span data-state="on">06</span><span data-state="on">07</span><span data-state="on">08</span><span data-state="on">09</span></div><div><span data-state="caution">10</span><span data-state="on">11</span><span>12</span><span data-state="alert">13</span><span data-state="on">14</span><span data-state="on">15</span><span data-state="on">16</span><span data-state="on">17</span><span data-state="on">18</span></div><div><span data-state="on">19</span><span>20</span><span>21</span><span>22</span><span>23</span><span>24</span><span>25</span><span>26</span><span>27</span></div></div>
```
