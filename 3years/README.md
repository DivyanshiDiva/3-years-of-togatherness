# 🥧❤️ Happy 3rd Anniversary Website — Customization Guide

## How To Open
Just double-click `index.html` — no server needed!

---

## 🔐 Changing the Password
At the top of the `<script>` section in `index.html`, find the CONFIG block:

```js
const CONFIG = {
  password: "30052023",   // ← Change to YOUR special date (DDMMYYYY)
  ...
};
```

---

## 🎵 Adding Your Song
1. Put your song file (e.g. `our-song.mp3`) in the `3years/` folder.
2. In CONFIG, set:
```js
songTitle: "Your Song Name 💕",
songSrc:   "our-song.mp3",
```

---

## 📷 Replacing Placeholder Photos
Find the `.polaroid` divs in the HTML and replace each `<div class="polaroid-placeholder">` with a real image:

```html
<img src="our-photo.jpg" class="polaroid-img" alt="Caption here" />
```

---

## 💌 Editing Love Notes
Find the `env-msg` divs and replace the text with your own romantic messages.

---

## 🥧 Easter Egg Messages
In CONFIG, edit the `easterEggMessages` array with your own surprise messages that appear when the floating Pie emojis are clicked!

---

## 🗓️ Timeline — Editing Dates & Stories
Find the `.tl-card` divs and edit the `.tl-label`, `.tl-heading`, and `.tl-body` content to match your real story.

---

*Made with ❤️ by Divyanshi for her Pie 🥧*
