# Introduction

**VerticalLayout** allows you to add element ones below the others. If you add them using the **top** `position` attribute (the default one), they will be added downward. However, if you add them using the **bottom** `position` attribute, they will be added upward.

# Examples

```javascript
let layout = new VRUI.layout.VerticalLayout({
    background: 0xFF0000
});

let button1 = new VRUI.view.ImageButton(0x00FF00, {
    height: 0.5,
    width: 0.5,
});
let button2 = button1.clone(0x0000FF);

layout.add(button1, button2);
```

You should obtain something like:
<p align="center">
  <img width="100" src="https://user-images.githubusercontent.com/8783766/30190766-b5815b4a-943c-11e7-962f-0211181ced58.png">
</p>

You can also play with the `align` property (which is **top** by default):
```javascript
let layout = new VRUI.layout.VerticalLayout({
    background: 0xFF0000,
});

let button1 = new VRUI.view.ImageButton(0x00FF00, {
    height: 0.33,
    width: 0.5,
});
let button2 = button1.clone(0x0000FF);
let button3 = button1.clone(0xFFFFFF);

layout.add(button1, button2, button3);
```

Which gives:

<p align="center">
  <img width="100" src="https://user-images.githubusercontent.com/8783766/30190821-1d43d8fc-943d-11e7-8614-13cceee064c7.png">
</p>

By changing the `align` property to **bottom**:
```javascript
let layout = new VRUI.layout.VerticalLayout({
    background: 0xFF0000,
});

let button1 = new VRUI.view.ImageButton(0x00FF00, {
    height: 0.33,
    width: 0.5,
    align: 'bottom'
});
let button2 = button1.clone(0x0000FF);
let button3 = button1.clone(0xFFFFFF);

layout.add(button1, button2, button3);
```

And now, we obtain:

<p align="center">
  <img width="100" src="https://user-images.githubusercontent.com/8783766/30190928-d7a085ce-943d-11e7-9c99-d98d354602e9.png">
</p>
