# 🎹 Design a Piano

A responsive piano design built entirely with HTML and CSS as part of the freeCodeCamp Responsive Web Design curriculum.

This workshop focuses on CSS positioning, pseudo-elements, the box model, and responsive web design using media queries.

## 📚 Workshop Information

- **Platform:** freeCodeCamp
- **Workshop:** Design a Piano
- **Total Steps:** 31
- **Steps Completed:** 31/31
- **Status:** ✅ Completed
- **Technologies:** HTML5 and CSS3

## 🎯 Project Objectives

- Build a visually recognizable piano keyboard.
- Practice HTML element nesting.
- Understand the CSS box model.
- Create black piano keys using pseudo-elements.
- Practice relative and absolute positioning.
- Implement responsive layouts using media queries.
- Understand logical operators in CSS.

## 🛠️ Technologies Used

- HTML5
- CSS3
- Visual Studio Code
- Git and GitHub

## 📂 Project Structure

```text
Design-a-Piano/
├── index.html
├── styles.css
└── README.md
```

## ✨ Features

- 21 white piano keys
- 15 CSS-generated black piano keys
- Three octaves on large screens
- Rounded piano corners
- freeCodeCamp logo
- Responsive layouts
- CSS pseudo-elements
- No JavaScript required
- Step-by-step comments throughout the source code

## 📝 Workshop Notes — Steps 1–31

### HTML Structure

| Step | Description |
|------|-------------|
| 1 | Created the main piano container using `id="piano"`. |
| 2 | Nested a div with the class `keys`. |
| 3 | Created seven individual piano key elements. |
| 4 | Added the `black--key` class to selected keys. |
| 5 | Duplicated the seven-key pattern to create three octaves. |
| 6 | Linked the external CSS stylesheet. |

### CSS Box Model and Piano Layout

| Step | Description |
|------|-------------|
| 7 | Applied `box-sizing: border-box` to the HTML element. |
| 8 | Used the universal selector and pseudo-elements to inherit box sizing. |
| 9 | Set the piano's background color, width, and height. |
| 10 | Centered the piano using automatic horizontal margins. |
| 11 | Styled the keys container. |
| 12 | Added left padding to the keys container. |
| 13 | Added padding to position the keys inside the piano. |

### Styling the Piano Keys

| Step | Description |
|------|-------------|
| 14 | Styled the white keys using relative positioning. |
| 15 | Used margin and float to arrange the keys horizontally. |
| 16 | Created black keys using the `::after` pseudo-element. |
| 17 | Positioned black keys using absolute positioning. |
| 18 | Set the dimensions of the black keys. |

### Logo and Finishing Details

| Step | Description |
|------|-------------|
| 19 | Added the freeCodeCamp logo with alternative text. |
| 20 | Styled and positioned the logo. |
| 21 | Established the piano as the logo's positioning reference. |
| 22 | Rounded the piano's outer corners. |
| 23 | Rounded the bottom corners of the white keys. |
| 24 | Rounded the bottom corners of the black keys. |

### Responsive Web Design

| Step | Description |
|------|-------------|
| 25 | Created a media query for screens 768px wide and below. |
| 26 | Adjusted the piano width for smaller screens. |
| 27 | Adjusted the keys container width. |
| 28 | Reduced the logo width for smaller screens. |
| 29 | Applied `overflow: hidden` to prevent unwanted key overflow. |
| 30 | Combined minimum and maximum widths using the `and` operator. |
| 31 | Adjusted the piano and keys for medium-sized screens. |

## 💡 Key Concepts Learned

### 1. CSS Box Model

The `border-box` value includes padding and borders in
an element's specified width and height.

```css
html {
  box-sizing: border-box;
}

*, *::before, *::after {
  box-sizing: inherit;
}
```

### 2. Relative and Absolute Positioning

Relative positioning allows an element to serve as a
positioning reference for absolutely positioned children.

```css
#piano {
  position: relative;
}

.logo {
  position: absolute;
  top: 23px;
}
```

### 3. CSS Pseudo-Elements

The `::after` pseudo-element creates the black piano
keys without requiring additional HTML elements.

```css
.key.black--key::after {
  background-color: #1d1e22;
  content: "";
  position: absolute;
  left: -18px;
  width: 32px;
  height: 100px;
}
```

### 4. Border Radius

The `border-radius` property allows individual corners
of an element to be rounded.

```css
border-radius: 0 0 3px 3px;
```

The four values represent the following corners.

- Top-left
- Top-right
- Bottom-right
- Bottom-left

### 5. Overflow

The `overflow` property controls content that extends
outside an element's boundaries.

```css
overflow: hidden;
```

This prevents additional rows of piano keys from
appearing on smaller screens.

### 6. Media Queries

Media queries allow CSS styles to change depending
on the viewport dimensions.

```css
@media (max-width: 768px) {
  #piano {
    width: 358px;
  }
}
```

### 7. Logical Operators

The `and` operator combines multiple media conditions.
Both conditions must be true for the styles to apply.

```css
@media (min-width: 769px) and (max-width: 1199px) {
  #piano {
    width: 675px;
  }

  .keys {
    width: 633px;
  }
}
```

## 📱 Responsive Design

| Screen Size | Piano Width | Keys Width | Logo Width |
|-------------|-------------|------------|------------|
| Mobile (≤768px) | 358px | 318px | 150px |
| Tablet (769–1199px) | 675px | 633px | 200px |
| Desktop (≥1200px) | 992px | 949px | 200px |

## 🎨 Color Palette

| Element | Color |
|---------|-------|
| Piano Body | `#00471b` |
| Keys Background | `#040404` |
| White Keys | `#ffffff` |
| Black Keys | `#1d1e22` |

## 🧩 Challenges and Solutions

### Media Query Structure — Step 31

One challenge I encountered was correctly placing CSS
selectors inside the second media query.

The freeCodeCamp test returned the following error.

> Your second @media rule should have a #piano selector.

I resolved this by placing the `#piano` and `.keys`
selectors inside the existing second media query.

This helped me better understand CSS rule nesting,
media query structure, and the importance of correctly
closing curly brackets.

## 🚀 How to Run

1. Download or clone this repository.
2. Open the project folder in VS Code.
3. Open `index.html` in your browser.
4. Resize the browser window to explore the responsive layouts.

You can also use the Live Server extension in VS Code.

An internet connection is required to load the
externally hosted freeCodeCamp logo.

## 🧠 What I Learned

Throughout this workshop, I strengthened my understanding of:

- Semantic HTML structure
- HTML classes and IDs
- CSS selectors
- The universal selector
- CSS inheritance
- The CSS box model
- Margins and padding
- Relative and absolute positioning
- CSS pseudo-elements
- Floating elements
- Border radius
- Overflow management
- Media queries
- Logical operators
- Responsive web design
- Debugging CSS syntax

## 🔮 Future Improvements

- Add interactive piano keys using JavaScript.
- Implement realistic piano sounds.
- Add computer keyboard controls.
- Add key press animations.
- Include musical note labels.
- Improve support for very narrow screens.

## 🙏 Acknowledgements

This project was completed as part of the
[freeCodeCamp](https://www.freecodecamp.org/)
Responsive Web Design curriculum.

The piano is a visual design exercise built using
HTML and CSS. Audio functionality is planned as a
future improvement.

---

**Workshop Progress: 31/31 Steps Completed ✅**