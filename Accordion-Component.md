> Accordions are elements that help you organize and navigate multiple documents in a single container. They can be used for switching between items in the container.

## Basics

The default markup in order to generate an accordion, will look like the following:

```html
<accordion>
  <pane>
    <pane-title>Accordion Title</pane-title>
    <pane-content>
      You content goes here ...
    </pane-content>
  </pane>
</accordion>
```

So lets take a look deeper into each segment of our accordion component:

### Accordion (`<accordion>`)

The accordion wrapper will generate a unordered list with the necessary css for the accordion. By default it looks like this:

```html
<ul class="accordion" data-accordion="">
  ...
</ul>
```

### Pane (`<pane>`)

Inside the accordion, we can place a series of panes, where we will put in our actual content. The pane segment will be rendered into the following markup by default:

```html
<li class="accordion-item is-active" data-accordion-item="">
  ...
</li>
```

### Pane-Title (`<pane-title>`)

Each pane must have one title, which will describe the content below. The rendered markup for our `<pane-title>Accordion Title</pane-title>`, will result in:

```html
<a href="#" class="accordion-title">Accordion Title</a>
```

### Pane-Content (`<pane-content>`)

The `<pane-content>` segment contain our content which should be displayed when the pane is active. Lets grab the content example above and preview how it will look after rendering:

```html
<div class="accordion-content" data-tab-content="">
  Your content goes here ...
</div>
```