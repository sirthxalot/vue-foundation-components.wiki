The Vue Foundation Components are a collection of Vue components based on the Foundation for Sites 6 frontend framework. It allows you to use the Foundation Framework in a even handier way by using the foundation terms for syntax. Write your code in a more readable way by freshing up the default markup with a more descriptive syntax. And here is a very simple example:

```html
<slider start="50" end="200"></slider>
```

This will generate the following markup for you:

```html
<div class="slider" data-slider data-initial-start="50" data-end="200">
  <span class="slider-handle"  data-slider-handle role="slider" tabindex="1"></span>
  <span class="slider-fill" data-slider-fill></span>
  <input type="hidden">
</div>
```

## Structure

* dist/
* examples/
* src/
* .gitignore
* package.json
* gulpfile.js
* readme.md
* license.md
* changelog.md
* contributing.md


## Components

* [Accordion](Accordion Component)
* [Badge](Badge Component)
* [Callout](Callout Component)
* [Carousel](Carousel Component)
* [DropDown](DropDown Component)
* [Media-Object](Media-Object Component)
* [Menu](Menu Component)
* [Modal](Modal Component)
* [Progress Bar](Progress-Bar Component)
* [Slider](Slider Component)
* [Sticker](Sticker Component)
* [Tabs](Tabs Component)
* [Thumbnail](Thumbnail Component)
* [Tooltip](Tooltip Component)