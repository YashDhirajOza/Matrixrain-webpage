# Matrix digital rain in JavaScript

The falling green code from *The Matrix*, in your browser.

Each column has one drop. Every 30 milliseconds the canvas is covered with a black layer of only 5% strength, so old letters fade slowly. That faint layer makes the whole effect.

```js
context.fillStyle = 'rgba(0, 0, 0, 0.05)';   // the fading trail
context.fillStyle = '#0F0';                  // the new letter
```

Open `index.html` to run it. The letters are katakana, the Latin alphabet and digits, and you can change them in `js1.js`.

This was one of my first web pages, from 2023.

---

By [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
