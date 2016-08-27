> Modal dialogs, or pop-up windows, are handy for prototyping and production.

## Basics

A modal is just an empty container, so you can put any kind of content inside it, from text to forms to video to an entire grid.

The default markup in order to generate a modal will look like the following:

```html
<modal label="Open my modal">
    You can put any Markup in here ...
</modal>
```

or you add your own way in order to open the modal:

```html
<button class="button success" data-open="custom-modal">Open Custom</button>
<modal id="custom-modal">Custom Modal</modal>
```
