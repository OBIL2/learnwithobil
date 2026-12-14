# Learn with Obil

Animated slide lessons for Cambridge **O Level** and **A Level** students in Physics, Maths and Computer Science.

**Live site:** https://learnwithobil.obil-alpha.workers.dev/

Each lesson explains the idea first and then shows it moving on screen. After that it works through real Cambridge past-paper questions step by step, using the words the mark scheme looks for.

---

## What's on the site

| Subject | O Level | A Level |
|---|---|---|
| Physics | 5054: Light, General Properties of Waves | 9702: Alternating Current |
| Maths | 4024: coming soon | 9709: coming soon |
| Computer Science | 2210: coming soon | 9618: coming soon |

Students choose a **subject**, then **O Level or A Level**, then **Interactive Slides** or **Topicals**.

## Using the slides

- **Next / previous:** arrow keys, Space, a click, or a swipe on a phone
- **Full screen:** press **F**
- Works offline once a deck has loaded, on a phone, a laptop or a classroom screen

## Folder layout

```
index.html                  the website (home page, subject pages, contact)
img/                        logo, icons and slide previews
fonts/                      Fredoka and Nunito, stored with the site
physics/o-level/            O Level Physics slide decks
physics/a-level/            A Level Physics slide decks
```

## Adding a new topic

1. Upload the new deck into the right folder, for example `physics/o-level/`.
2. Open `index.html` and find the `SITE` list near the top.
3. Copy an existing line under `slides` and change the title, code, description and file name:

```js
{ title: "Light", code: "Topic 3.2", text: "Reflection, refraction, lenses and the eye.", file: "physics/o-level/light-slides.html", thumb: "img/light-cover.jpg", count: 43 },
```

4. Commit. The site updates itself within about a minute.

`thumb` (a preview picture in `img/`) and `count` (number of slides) are optional.

## Hosting

The site is plain HTML with no build step. It is hosted on Cloudflare and redeploys automatically on every commit to this repository.

## Contact

Questions about a topic or a class: **obil.alpha@gmail.com**

---

© 2026 Learn with Obil. All rights reserved.
