# AFrame-HTML

> [!NOTE]
> Versions 2.7.0 and above dropped support for A-Frame 1.4.2, please use the
> previous version 2.6.0 if you're still using A-Frame 1.4.2.

Include in `<head>`:

```html
<script src="https://cdn.jsdelivr.net/npm/aframe-htmlmesh@2.7.0/build/aframe-html.min.js"></script>
```

and in your `<a-scene>`:

```html
<a-sphere color="black" radius="0.01" id="cursor" material="shader:flat" visible="false"></a-sphere>
<a-entity html="html:#my-interface;cursor:#cursor;" position="0 1.5 -0.5"></a-entity>
```

Instead of the jsdelivr cdn, you can also add it to your npm dependencies:

```
npm install aframe-htmlmesh
```

and use

```js
import 'aframe-htmlmesh';
```

Examples:

- [Basic Example](https://ada.is/aframe-htmlmesh/)
- [More advanced example that uses aframe-htmlmesh on your wrist (aframe-xr-boilerplate)](https://github.com/AdaRoseCannon/aframe-xr-boilerplate)

You can find on the A-Frame wiki the [supported and not supported css features](https://aframe.wiki/en/#!pages/gui.md#htmlmesh).

![image](https://user-images.githubusercontent.com/4225330/167301172-50270499-ac85-4b14-a25e-f82454b19cb0.png)

### Hover style on buttons

The CSS `:hover` pseudo-class doesn't work with the cursor in the scene. Instead, the component adds a
`hover` class to the `<button>` the cursor is on, so add a `.hover` rule next to your `:hover` rule:

```css
button:hover,
button.hover {
  background: hotpink;
}
```

When the component adds or removes the hover class, it finishes the CSS transitions this starts on
the button, the style changes immediately. The element is drawn only once when the class changes, not
during the transition, and in VR the page is not rendered so a transition would never progress.

<!--DOCS-->
### html component

| Property | Type     | Description                                               | Default |
| :------- | :------- | :-------------------------------------------------------- | :------ |
| html     | selector | HTML element to use.                                      |         |
| cursor   | selector | Visual indicator for where the user is currently pointing |         |

<!--DOCS_END-->
