# Instanciation

You can create an ImageButton easily, by using (supposing `texture` is a **THREE.Texture** instance):
```javascript
let button = new VRUI.view.ImageButton(texture);
```
But you can aslo directly create color:
```javascript
let buttonColor = new VRUI.view.ImageButton(0xFF00FF); // Button with a uniclor icon
```
Or either with a material (suppose `myMaterial` is a **THREE.Material** instance):
```javascript
let buttonColor = new VRUI.view.ImageButton(myMaterial); // Button using a custom material
```
Obviously, and for simplicity, we did not give the button any style, and it will take the default one.