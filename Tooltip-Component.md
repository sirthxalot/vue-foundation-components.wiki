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