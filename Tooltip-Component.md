> Tooltips? More like Cooltips. But really though, tooltips are nifty for displaying extended information for a term or action on a page.

## Basics

```html
<tooltip tip="Tooltips are nifty for displaying extended information for a term or action on a page.">Tooltip</tooltip>
```

## Tooltip clicking

By default, clicking on a tooltip will leave it open until you click somewhere else. However, you can disable that by adding `click-open="false"` attribute.

```html
<tooltip tip="Term definition" click-open="false">Term</tooltip>
```

## Postioning

By default a tooltip will shown below the tooltip element, but you can change this behaviour using the `position=""` attribute:

```html
<tooltip tip="Term definition" position="top">Term (Top Position)</tooltip>
<tooltip tip="Term definition" position="left">Term (Left Position)</tooltip>
<tooltip tip="Term definition" position="Right">Term (Right Position)</tooltip>
```
