# Dialog

A native `dialog` for decisions that block the work. Open it with `showModal()`. The title is a question, and the buttons repeat its verb.

```html
<dialog open class="sl-dialog" style="position:static;margin:0" aria-labelledby="t"><header class="sl-panel__head" id="t">Shut down station 7?</header><div class="sl-dialog__body"><p>Its readings stop until someone restarts it on site.</p><div class="sl-row"><button class="sl-button sl-button--alert">Shut down</button><button class="sl-button sl-button--quiet">Keep running</button></div></div></dialog>
```
