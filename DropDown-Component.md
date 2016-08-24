> Dropdown panes are little happy sprites which can be revealed on click or hover.

## Basics

A simple dropdown needs to have just a `text=""` attribute and your content:

```html
<dropdown text="DropDown">
Wow awesome I am droping like its hot!
</dropdown>
```

You can put into your dropdown what ever you want. Heres an example of a dropdown containing a form:

```html
<dropdown text="A dropdown - form example">
  Example form in a dropdown.
  <form>
    <div class="row">
      <div class="medium-6 columns">
        <label>Name
          <input type="text" placeholder="Kirk, James T.">
        </label>
      </div>
      <div class="medium-6 columns">
        <label>Rank
          <input type="text" placeholder="Captain">
        </label>
      </div>
    </div>
  </form>
</dropdown>
```