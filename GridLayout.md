# Introduction

** GridLayout** is a bit different, as you have to give it some constraints. When creating it, it is mandatory to give a `columns` number and a `rows` number. You can also provide it some horizontal and vertical space.

# Class In Depth

Below are listed the attributes and methods of the **GridLayout** class. You can modify them as you want. However, it is not advised to modify any field beginning with an underscore (e.g: `_myField`). You **must** also use *setters* if they exist, as they may do some preprocessing.

## Object attributes

* `nbRows`: number of rows of the grid.
* `nbColumns: number of columns of the grid.
* `hSpace`: horizontal space (from **0.0** to **1.0**).
* `vSpace`: vertical space (from **0.0** to **1.0**).

Do not forget to call the `refresh()` method if you change one of these attributes.

# Examples

```javascript
// Be careful, the first object have the data for the layout
// the second one has the style data.
let layout = new VRUI.layout.GridLayout({
    columns : 3,
    rows: 3
}, { background: 0x2c3e50 }); 

let button1 = new VRUI.view.ImageButton(texture, {
    height: 0.5
});
let button2 = button1.clone();
let button3 = button1.clone();
let button4 = button1.clone();

layout.add(button1, button2, button3, button4);
```
Here, the buttons *1* to *3* will be on the same row, but the fourth one will be on the second raw.