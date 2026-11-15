# CSS Accordion Animation

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/css-accordion-animation-1/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A complete runnable reconstruction of the 14-second screen recording.

## What the video demonstrates

- Page title: **CSS Accordion Animation**
- Three accordion sections: Section 1, Section 2, Section 3.
- Dark gray section headers with white text.
- Down-arrow indicator rotates when a section is opened.
- Light gray content area expands smoothly using `max-height`.
- Each section can be opened independently (the video uses checkboxes).
- Clean white page background.

## HTML extracted from the visible screen

```html
<div class="accordion">
  <div>
    <input type="checkbox" id="acc1">
    <label for="acc1">Section 1</label>
    <div class="content">
      <p>This is the content of section 1. You can add more HTML elements here.</p>
    </div>
  </div>

  <div>
    <input type="checkbox" id="acc2">
    <label for="acc2">Section 2</label>
    <div class="content">
      <p>This is the content of section 2. Smooth animation with max-height!</p>
    </div>
  </div>

  <div>
    <input type="checkbox" id="acc3">
    <label for="acc3">Section 3</label>
    <div class="content">
      <p>Section 3 can contain images, links, or any HTML you like.</p>
    </div>
  </div>
</div>
```

## CSS extracted from the visible screen

### Hide checkbox

```css
.accordion input {
  display: none;
}
```

### Accordion header

```css
.accordion label {
  display: block;
  background: #444;
  color: #fff;
  padding: 15px 20px;
  cursor: pointer;
  position: relative;
  font-weight: bold;
  transition: background 0.3s;
}
```

### Rotate arrow when open

```css
.accordion input:checked + label::after {
  transform: rotate(180deg);
}
```

### Accordion content box

```css
.accordion .content {
  max-height: 0;
  overflow: hidden;
  background: #f0f0f0;
  padding: 0 20px;
  transition: max-height 0.5s ease, padding 0.5s ease;
}
```

### Show content on check

```css
.accordion input:checked ~ .content {
  max-height: 300px;
  padding: 15px 20px;
}
```

## Run locally

No npm install or build step is needed.

```bash
python -m http.server 8000
```

Open http://localhost:8000

## Project structure

```text
css-accordion-animation/
├── index.html
├── style.css
└── README.md
```

## Accuracy note

The three section labels, visible content, checkbox-based accordion structure, gray header colour, content background, max-height and transition values are transcribed from the recording where legible. The complete responsive page and accessibility refinements are a working reconstruction, not a claim to the original creator's full source repository.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
