> Modal dialogs, or pop-up windows, are handy for prototyping and production.

## Basics

A modal is just an empty container, so you can put any kind of content inside it, from text to forms to video to an entire grid.

The default markup in order to generate a modal will look like the following:

```html
<modal>
  Your content goes here.
</modal>
```

Now you'll also need a way to open the modal. This can been done in two (2) ways:

```html
<modal>
  <modal-button>Open Modal</modal-button>
  Your content goes here.
</modal>
```

or more manualy:

```html
<button data-open="myModal">Open Modal</button>
<modal id="myModal">
  Your content goes here.
</modal>
```