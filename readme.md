---
# 🎨✨ Complete CSS Course Notes ✨🎨

This course will take you from beginner to advanced in CSS, covering all essential concepts and modern techniques. The notes are divided into 6 modules, each with 4 structured lessons. Every lesson includes explanations, examples, practice sets, and assignments.

---

## �️ Table of Contents


- [🌟 Module 1: CSS Fundamentals](#module-1-css-fundamentals)
  1. 🧑‍💻 Introduction to CSS
  2. 📝 Ways to Add CSS (Inline, Internal, External)
  3. 🏷️ CSS Syntax, Selectors & Comments
  4. 🎨 Colors, Units & Measurements


- [📝 Module 2: Text, Fonts & Box Model](#module-2-text-fonts--box-model)
  1. ✍️ Text & Font Styling
  2. 🔤 Google Fonts & Web Safe Fonts
  3. 📏 Line-height, Spacing & Alignment
  4. 📦 CSS Box Model (Margin, Border, Padding, Content)


- [🏗️ Module 3: Layout & Positioning](#module-3-layout--positioning)
  1. 🖼️ Display Property & Visibility
  2. 📐 Width, Height, Overflow & Sizing
  3. 📍 CSS Positioning (Static, Relative, Absolute, Fixed, Sticky) & Z-index
  4. 🌊 Float, Clear & Modern Layout Techniques


- [🧩 Module 4: Flexbox & Grid](#module-4-flexbox--grid)
  1. 📦 Introduction to Flexbox
  2. 🗃️ Flex Container Properties
  3. 🧱 Flex Item Properties
  4. 🏁 CSS Grid (Rows, Columns, Areas)


- [🚀 Module 5: Advanced CSS Concepts](#module-5-advanced-css-concepts)
  1. 🦸‍♂️ Pseudo-classes & Pseudo-elements
  2. 🧬 Attribute Selectors & Combinators
  3. 📱 Media Queries & Responsive Design
  4. 🧪 CSS Variables & Advanced Units


- [🎆 Module 6: CSS Effects, Best Practices & Final Project](#module-6-css-effects-best-practices--final-project)
  1. 🔄 Transitions & Transforms
  2. 🎬 Animations & Keyframes
  3. 📝 Styling Forms, Custom Scrollbars & Accessibility
  4. 🏆 Final Project – Responsive Portfolio Website

---


---
## 🌟 Module 1: CSS Fundamentals

### 🧑‍💻 Lesson 1: Introduction to CSS
CSS (Cascading Style Sheets) is used to style and design websites. It controls colors, fonts, spacing, layouts, animations, and responsiveness.

**Why CSS is important:**
- Separates design from content
- Saves time by reusing styles
- Makes websites responsive & user-friendly

**Example:**
```html
<p style="color:blue;">Hello CSS!</p>
```
This code changes the text color of the paragraph to blue using inline CSS.

**Practice Set:**
- What does CSS stand for?
- Why do we use CSS in web design?
- Write a short HTML snippet with:
  - A heading (`<h1>`) in red
  - A paragraph (`<p>`) in green
  - A link (`<a>`) in blue

**Assignment:**
- Create an HTML page.
- Write three sentences and apply different text colors to each using the `style` attribute.

---
### 📝 Lesson 2: Ways to Add CSS
There are three main ways to add CSS to an HTML document:

#### 1. Inline CSS
- CSS is written inside the HTML element using the `style` attribute.
- Useful for quick, one-off styling but not recommended for large projects.

**Example:**
```html
<p style="color: red;">This text is red</p>
```

#### 2. Internal CSS
- CSS is placed inside a `<style>` tag within the `<head>` section of the HTML file.
- Useful for styling a single page.

**Example:**
```html
<head>
  <style>
    p { color: green; }
  </style>
</head>
<body>
  <p>This text is green</p>
</body>
```

#### 3. External CSS
- CSS is written in a separate `.css` file and linked using `<link>` in the `<head>` section.
- Best for large projects and multiple pages.

**Example:**
```html
<head>
  <link rel="stylesheet" href="style.css">
</head>
```
**Content of `style.css`:**
```css
p {
  color: blue;
}
```

**Practice Set:**
- What are the three ways to add CSS?
- Which method is best for large websites and why?
- Write a short HTML snippet that uses internal CSS to make all paragraphs purple.

**Assignment:**
- Create an HTML page with a heading (`<h1>`).
- Style the heading using:
  - Inline CSS
  - Internal CSS
  - External CSS

---
### 🏷️ Lesson 3: CSS Syntax, Selectors & Comments

#### CSS Syntax
CSS is written in rule sets that define how elements should be styled:
```css
selector {
  property: value;
}
```
- **Selector:** Specifies which HTML element to style.
- **Property:** The style attribute you want to change (e.g., `color`, `font-size`).
- **Value:** The value assigned to the property.

#### CSS Selectors
Selectors are used to target specific elements for styling.

**Element Selector**
```css
p {
  color: blue;
}
```
Targets all `<p>` elements.

**Class Selector**
```css
.title {
  font-size: 20px;
}
```
Targets elements with `class="title"`.

**ID Selector**
```css
#header {
  background-color: yellow;
}
```
Targets an element with `id="header"`.

**Universal Selector**
```css
* {
  margin: 0;
  padding: 0;
}
```
Targets all elements.

#### CSS Comments
Comments are used to explain code and are ignored by the browser.
```css
/* This is a comment */
```

**Practice Set:**
- What are CSS selectors and why are they important?
- Write CSS to:
  - Change all headings `<h1>` to red.
  - Change all elements with class `box` to have a blue border.
  - Change the element with id `main` to have a light gray background.

**Assignment:**
- Create an HTML page with a heading, a paragraph, and a div.
- Style them using:
  - Element selector
  - Class selector
  - ID selector
- Add at least two CSS comments explaining your code.

---
### 🎨 Lesson 4: Colors, Units & Measurements

#### Colors
- Named colors: `red`, `blue`, `green`, etc.
- Hex codes: `#ff0000`, `#00ff00`, `#0000ff`
- RGB: `rgb(255, 0, 0)`
- RGBA: `rgba(255, 0, 0, 0.5)`
- HSL: `hsl(0, 100%, 50%)`

**Example:**
```css
h1 {
  color: #3498db;
}
h2 {
  color: rgb(34, 139, 34);
}
```

#### Units & Measurements
- px (pixels)
- em, rem (relative to font size)
- %, vw, vh (relative to viewport)
- fr (fractional unit for grid)

**Example:**
```css
div {
  width: 50vw;
  height: 200px;
  font-size: 2em;
}
```

**Practice Set:**
- List three ways to specify colors in CSS.
- What is the difference between px, em, and rem?
- Write CSS to make a div 50% wide and 100px tall.

**Assignment:**
- Create an HTML page with three colored boxes using different color formats.
- Use at least two different units for sizing.

---


---
## 📝 Module 2: Text, Fonts & Box Model

### ✍️ Lesson 1: Text & Font Styling
- `color`, `font-size`, `font-family`, `font-weight`, `font-style`, `text-align`, `text-transform`, `text-decoration`

**Example:**
```css
h1 {
  color: #e74c3c;
  font-size: 2.5rem;
  text-align: center;
  text-transform: uppercase;
}
p {
  font-family: 'Arial', sans-serif;
  font-style: italic;
}
```

**Practice Set:**
- What does `text-transform: uppercase` do?
- How do you make text bold in CSS?
- Write CSS to center a heading and italicize a paragraph.

**Assignment:**
- Create an HTML page with a heading and two paragraphs.
- Style each with different font properties.

---
### 🔤 Lesson 2: Google Fonts & Web Safe Fonts
- How to use Google Fonts
- Web safe fonts: Arial, Verdana, Times New Roman, etc.

**Example:**
```html
<link href="https://fonts.googleapis.com/css?family=Roboto:400,700&display=swap" rel="stylesheet">
```
```css
body {
  font-family: 'Roboto', Arial, sans-serif;
}
```

**Practice Set:**
- What is a web safe font?
- How do you import a Google Font?
- Write CSS to use a Google Font for all headings.

**Assignment:**
- Create an HTML page using a Google Font for headings and a web safe font for paragraphs.

---
### 📏 Lesson 3: Line-height, Spacing & Alignment
- `line-height`, `letter-spacing`, `word-spacing`, `text-align`, `vertical-align`, `white-space`

**Example:**
```css
p {
  line-height: 1.6;
  letter-spacing: 2px;
  word-spacing: 8px;
  text-align: justify;
}
```

**Practice Set:**
- What does `line-height` control?
- How do you justify text in CSS?
- Write CSS to increase letter spacing in a paragraph.

**Assignment:**
- Create an HTML page with a paragraph and adjust its spacing and alignment.

---
### 📦 Lesson 4: CSS Box Model (Margin, Border, Padding, Content)
- Box model: content, padding, border, margin
- `box-sizing: border-box`

**Example:**
```css
.box {
  width: 300px;
  padding: 20px;
  border: 2px solid #333;
  margin: 30px auto;
  box-sizing: border-box;
}
```

**Practice Set:**
- What is the default box-sizing in CSS?
- How do you add space outside a box?
- Write CSS to create a box with padding and a border.

**Assignment:**
- Create an HTML page with three boxes, each with different margin, padding, and border settings.

---


---
## 🏗️ Module 3: Layout & Positioning

### 🖼️ Lesson 1: Display Property & Visibility
- `display: block`, `inline`, `inline-block`, `none`, `flex`, `grid`
- `visibility: visible`, `hidden`

**Example:**
```css
span {
  display: inline-block;
  background: #f1c40f;
}
.hidden {
  visibility: hidden;
}
```

**Practice Set:**
- What is the difference between `display: none` and `visibility: hidden`?
- How do you make an element inline-block?
- Write CSS to hide an element.

**Assignment:**
- Create an HTML page with elements using different display properties.

---
### 📐 Lesson 2: Width, Height, Overflow & Sizing
- `width`, `height`, `min/max-width`, `min/max-height`, `overflow: visible`, `hidden`, `scroll`, `auto`

**Example:**
```css
.container {
  width: 80vw;
  min-height: 200px;
  overflow: auto;
}
```

**Practice Set:**
- What does `overflow: auto` do?
- How do you set a minimum width for a box?
- Write CSS to make a div scrollable.

**Assignment:**
- Create an HTML page with a container that scrolls when content overflows.

---
### 📍 Lesson 3: CSS Positioning (Static, Relative, Absolute, Fixed, Sticky) & Z-index
- `position: static`, `relative`, `absolute`, `fixed`, `sticky`
- `top`, `right`, `bottom`, `left`, `z-index`

**Example:**
```css
.fixed-header {
  position: fixed;
  top: 0;
  width: 100%;
  background: #2ecc71;
  z-index: 1000;
}
.sticky-box {
  position: sticky;
  top: 20px;
}
```

**Practice Set:**
- What is the difference between absolute and fixed positioning?
- How do you make an element sticky?
- Write CSS to layer two boxes using z-index.

**Assignment:**
- Create an HTML page with elements using different positioning techniques.

---
### 🌊 Lesson 4: Float, Clear & Modern Layout Techniques
- `float`, `clear`, clearfix
- Modern alternatives: Flexbox, Grid

**Example:**
```css
.left {
  float: left;
  width: 40%;
}
.right {
  float: right;
  width: 40%;
}
.clearfix::after {
  content: "";
  display: table;
  clear: both;
}
```

**Practice Set:**
- What does `clear: both` do?
- How do you clear floats?
- Write CSS to float two boxes left and right.

**Assignment:**
- Create an HTML page with floated elements and clear them using clearfix.

---


---
## 🧩 Module 4: Flexbox & Grid

### 📦 Lesson 1: Introduction to Flexbox
- Flexbox is a layout model for arranging items in rows or columns.
- Container: `display: flex`

**Example:**
```css
.flex-container {
  display: flex;
  gap: 20px;
}
.flex-item {
  background: #9b59b6;
  color: #fff;
  padding: 20px;
}
```

**Practice Set:**
- What does `display: flex` do?
- How do you add space between flex items?
- Write CSS to create a horizontal flex layout.

**Assignment:**
- Create an HTML page with a flex container and three items.

---
### 🗃️ Lesson 2: Flex Container Properties
- `flex-direction`, `flex-wrap`, `justify-content`, `align-items`, `align-content`, `gap`

**Example:**
```css
.container {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: flex-end;
  gap: 10px;
}
```

**Practice Set:**
- What does `flex-direction: column` do?
- How do you center items in a flex container?
- Write CSS to wrap flex items.

**Assignment:**
- Create an HTML page demonstrating different flex container properties.

---
### 🧱 Lesson 3: Flex Item Properties
- `flex-grow`, `flex-shrink`, `flex-basis`, `order`, `align-self`

**Example:**
```css
.item1 {
  flex-grow: 2;
}
.item2 {
  order: 3;
  align-self: center;
}
```

**Practice Set:**
- What does `flex-grow` do?
- How do you change the order of flex items?
- Write CSS to make one item grow twice as much as others.

**Assignment:**
- Create an HTML page with flex items using different item properties.

---
### 🏁 Lesson 4: CSS Grid (Rows, Columns, Areas)
- Grid is a two-dimensional layout system.
- Container: `display: grid`
- `grid-template-rows`, `grid-template-columns`, `grid-gap`, `grid-area`

**Example:**
```css
.grid-container {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
  grid-template-rows: 100px 200px;
  gap: 20px;
}
.grid-item {
  background: #34495e;
  color: #fff;
  padding: 20px;
}
```

**Practice Set:**
- What does `1fr` mean in grid?
- How do you create gaps between grid items?
- Write CSS to create a 2x2 grid.

**Assignment:**
- Create an HTML page with a grid container and four items.

---


---
## 🚀 Module 5: Advanced CSS Concepts

### 🦸‍♂️ Lesson 1: Pseudo-classes & Pseudo-elements
- Pseudo-classes: `:hover`, `:active`, `:focus`, `:nth-child`, etc.
- Pseudo-elements: `::before`, `::after`, `::first-line`, etc.

**Example:**
```css
a:hover {
  color: #e67e22;
}
.box::before {
  content: "★ ";
  color: gold;
}
```

**Practice Set:**
- What is a pseudo-class?
- How do you style the first line of a paragraph?
- Write CSS to add a star before every box.

**Assignment:**
- Create an HTML page using at least three pseudo-classes and two pseudo-elements.

---
### 🧬 Lesson 2: Attribute Selectors & Combinators
- Attribute selectors: `[type="text"]`, `[href^="https"]`, `[alt*="logo"]`
- Combinators: descendant (` `), child (`>`), adjacent sibling (`+`), general sibling (`~`)

**Example:**
```css
input[type="text"] {
  border: 2px solid #2980b9;
}
a[href^="https"] {
  color: #16a085;
}
ul > li {
  font-weight: bold;
}
```

**Practice Set:**
- What does `[href^="https"]` select?
- How do you select all direct children of a list?
- Write CSS to style all text inputs.

**Assignment:**
- Create an HTML page using attribute selectors and combinators.

---
### 📱 Lesson 3: Media Queries & Responsive Design
- Media queries: `@media`, breakpoints
- Responsive units: %, vw, vh, em, rem

**Example:**
```css
@media (max-width: 600px) {
  body {
    background: #f9e79f;
  }
  .container {
    width: 100%;
  }
}
```

**Practice Set:**
- What is a media query?
- How do you make a layout responsive?
- Write CSS for a mobile breakpoint at 480px.

**Assignment:**
- Create an HTML page that changes layout for mobile screens.

---
### 🧪 Lesson 4: CSS Variables & Advanced Units
- CSS variables: `--main-color`, `var(--main-color)`
- Advanced units: `vw`, `vh`, `fr`, `clamp()`

**Example:**
```css
:root {
  --main-color: #8e44ad;
}
.box {
  background: var(--main-color);
  width: clamp(200px, 50vw, 600px);
}
```

**Practice Set:**
- What is a CSS variable?
- How do you use `clamp()` for responsive sizing?
- Write CSS to use a variable for background color.

**Assignment:**
- Create an HTML page using CSS variables and advanced units.

---


---
## � Module 6: CSS Effects, Best Practices & Final Project

### 🔄 Lesson 1: Transitions & Transforms
- Transitions: `transition-property`, `transition-duration`, `transition-timing-function`
- Transforms: `scale`, `rotate`, `translate`, `skew`

**Example:**
```css
.btn {
  transition: background 0.3s ease, transform 0.2s;
}
.btn:hover {
  background: #e74c3c;
  transform: scale(1.1) rotate(-5deg);
}
```

**Practice Set:**
- What does `transition` do?
- How do you rotate an element?
- Write CSS to scale a box on hover.

**Assignment:**
- Create an HTML page with buttons using transitions and transforms.

---
### 🎬 Lesson 2: Animations & Keyframes
- Animations: `@keyframes`, `animation-name`, `animation-duration`, `animation-iteration-count`, etc.

**Example:**
```css
@keyframes bounce {
  0%   { transform: translateY(0); }
  50%  { transform: translateY(-30px); }
  100% { transform: translateY(0); }
}
.ball {
  animation: bounce 1s infinite;
}
```

**Practice Set:**
- What is a keyframe animation?
- How do you make an animation loop forever?
- Write CSS to animate a box left and right.

**Assignment:**
- Create an HTML page with an animated element using keyframes.

---
### 📝 Lesson 3: Styling Forms, Custom Scrollbars & Accessibility
- Styling forms: inputs, buttons, checkboxes, radio buttons
- Custom scrollbars: `::-webkit-scrollbar`, etc.
- Accessibility: focus styles, contrast, ARIA attributes

**Example:**
```css
input[type="text"] {
  padding: 10px;
  border-radius: 5px;
  border: 1px solid #ccc;
}
::-webkit-scrollbar {
  width: 8px;
  background: #eee;
}
::-webkit-scrollbar-thumb {
  background: #888;
  border-radius: 4px;
}
button:focus {
  outline: 2px solid #e67e22;
}
```

**Practice Set:**
- How do you style a text input?
- How do you make a scrollbar custom?
- Why is accessibility important in CSS?

**Assignment:**
- Create an HTML form and style all elements. Add focus styles and custom scrollbars.

---
### 🏆 Lesson 4: Final Project – Responsive Portfolio Website
- Combine all concepts learned
- Responsive layout using Flexbox/Grid
- Use colors, fonts, transitions, animations
- Accessibility best practices

**Assignment:**
- Build a responsive portfolio website with:
  - Header, About, Projects, Contact sections
  - Responsive navigation
  - Styled forms
  - Animations and transitions
  - Accessible design

---


---
## 🎓 Congratulations!

You have completed the CSS course notes. Practice, experiment, and build real projects to master CSS!

---

_All rights reserved © 2025 SkillsSikhao.com_