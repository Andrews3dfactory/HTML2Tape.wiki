
# 🎨 Customization Guide

HTML2Tape is fully customizable.  
You can change the theme, colors, animations, and layout however you want.

---

# 🌌 Change the Starfield Density
Inside `index.html`, find:

```js
for (let i = 0; i < 200; i++) {
```
Change 200 to:

50 → light stars

200 → default

500 → dense galaxy

---
# 🎨 Change the Forge Street Colors
Main colors are defined in CSS:

```css
color: #E8602B;     /* Orange */
background: #1C1C1C; /* Charcoal */
```
Swap these with any colors you want.

---

#🔲 Change Button Style
Buttons are controlled here:

```css
button {
    background: #E8602B;
    border: 3px solid #ff9a6a;
}
```

Try neon, gradients, or glow effects.

---

#🖼 Add Your Logo
Inside <body> add:

```html
<img src="logo.png" class="logo">
```

Then style it:

```css
.logo {
    width: 180px;
    margin-bottom: 20px;
}
```
---

#🔊 Add Sound Effects
Add this to <head>:

```html
<audio id="clickSound" src="click.mp3"></audio>
```

Then trigger it:

```js
document.getElementById("sendBtn").onclick = () => {
    document.getElementById("clickSound").play();
};
```
---

#🧪 Add Custom Commands
You can add new serial commands like:

```js
writer.write(new TextEncoder().encode("RESET\n"));
```
Just make sure your Arduino code supports them.

---

Have fun customizing — this project is meant to be hacked.

