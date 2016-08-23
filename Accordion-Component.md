> Accordions are elements that help you organize and navigate multiple documents in a single container. They can be used for switching between items in the container.

## Basics

The default markup in order to generate an accordion, will look like the following:

```html
<accordion>
  <pane is-active="">
    <pane-title>Accordion Title</pane-title>
    <pane-content>
      You content goes here ...
    </pane-content>
  </pane>
</accordion>
```

So lets take a look how the rendered markup will look like:

```html
<ul class="accordion" data-accordion="">
  <li class="accordion-item is-active" data-accordion-item="">
    <a href="#" class="accordion-title">Accordion Title</a>
    <div class="accordion-content" data-tab-content="">
      You content goes here ...
    </div>
  </li>
</ul>
```

## Pane `is-active=""` Attribut

To mark which pane should be open by default, add the attribute `is-active=""` to that pane:

```html
<pane is-active="">
  ...
</pane>
```

## Allow Multi Expand

By default, only one pane of an accordion can be open at a time. This can be changed by setting the `multi-expand=""` attribute to the accordion:

```html
<accordion multi-expand="">
  ...
</accordion>
```

## All Closable

By default, at least one pane in an accordion must be open. This can be changed by setting the `all-closable=""` attribute to the accordion:

```html
<accordion all-closable="">
  ...
</accordion>
```