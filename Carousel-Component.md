> An image and content carousel with animation support and many customizable options.

## Basics

Here's a complete example—we'll break down the individual pieces farther down.

```html
<carousel label="Testing the dummy carousel">
    <carousel-previous></carousel-previous>
    <carousel-next></carousel-next>
    <slide>
        <img class="orbit-image" src="assets/img/orbit/01.jpg" alt="Space">
        <figcaption class="orbit-caption">Space, the final frontier.</figcaption>
    </slide>
</carousel>
```

## Wrapper

The wrapper houses the entire carousel. We use the `label=""` attribute to label what the carousel is, for assistive technology.

```html
<carousel label="Testing the dummy carousel">
...
</carousel>
```

## Slide

The slide houses the markup we would like to use within our slider. The first slide is marked with the `.is-active` class to indicate it's the default. You can place any HTML you want inside of the slide, but foundation offers some premade styles for image-based slides with a caption.

```html
...
<slide>
    <img class="orbit-image" src="http://foundation.zurb.com/sites/docs/assets/img/orbit/01.jpg" alt="Space">
    <figcaption class="orbit-caption">Space, the final frontier.</figcaption>
</slide>
...
```

## Next/Previous Arrows

Carousel controls use the `<carousel-previous>` and `<carousel-next>` tag. The below example has an important accessibility hook: since we're using ASCII arrows for the carousel controls, we add screen reader-only text (wrapped in the class .show-for-sr) that explain what the controls do.

```html
...
<carousel-previous></carousel-previous>
<carousel-next></carousel-next>
...
```
