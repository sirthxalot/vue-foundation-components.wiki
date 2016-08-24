> An image and content carousel with animation support and many customizable options.

## Basics

Here's a complete example—we'll break down the individual pieces farther down.

```html
<carousel label="Testing the dummy carousel">
</carousel>
```

## Wrapper

The wrapper houses the entire carousel. We use the `label=""` attribute to label what the carousel is, for assistive technology.

```html
<carousel label="Testing the dummy carousel">
</carousel>
```

## Slide Container

The slide container houses each individual slide. In our above markup example, we also placed the buttons in here, so we can anchor them to the center edge of the slide container. However, they can be moved anywhere within the carousel wrapper.