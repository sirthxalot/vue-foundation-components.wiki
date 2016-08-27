> Stickers are useful inline styles that can be dropped into body copy to call out certain sections or to attach metadata. For example, you can attach a label that notes when something was updated.

## Basics

The default sticker only needs the `<sticker>` tag and everything will work:

```html
<sticker>Default</sticker>
```

You can also add the `description=""` attribute, in order to describe your sticker:

```html
<sticker description="The Sticker Level">Default</sticker>
```

## Coloring

Stickers can be colored with the same classes used for buttons and other components:

```html
<sticker color="secondary">Secondary Sticker</sticker>
<sticker color="success">Success Sticker</sticker>
<sticker color="alert">Alert Sticker</sticker>
<sticker color="warning">Warning Sticker</sticker>
```