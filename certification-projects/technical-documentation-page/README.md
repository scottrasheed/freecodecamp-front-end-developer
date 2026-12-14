# 📚 Technical Documentation Page — CSS Grid Notes

A responsive technical documentation page built using HTML and CSS as part of the freeCodeCamp Responsive Web Design Certification.

This project provides an educational guide to CSS Grid Layout, featuring visual demonstrations, code examples, internal navigation, and responsive layouts.

## 🏆 Certification Project Information

- **Platform:** freeCodeCamp
- **Certification:** Responsive Web Design
- **Project:** Build a Technical Documentation Page
- **Topic:** CSS Grid Layout
- **User Stories:** 15
- **Technologies:** HTML5 and CSS3
- **Status:** Implementation Completed

## 🎯 Project Objective

The objective of this project was to build a functional and responsive technical documentation page that satisfies all required freeCodeCamp user stories while incorporating a personalized design.

The documentation introduces CSS Grid concepts through written explanations, practical code snippets, and visual examples.

## ✨ Features

- Fixed left-hand navigation sidebar
- Six technical documentation sections
- Five visual CSS Grid demonstrations
- Internal navigation using anchor links
- Responsive layouts for desktop, tablet, and mobile devices
- Custom CSS-generated logo
- Decorative CSS Grid illustration
- Dark-themed code blocks
- Automatic section numbering
- Interactive navigation hover effects
- Highlighted section headings
- Back-to-top navigation
- No JavaScript dependencies

## 🛠️ Technologies Used

- HTML5
- CSS3
- CSS Grid
- CSS Flexbox
- CSS Media Queries
- Visual Studio Code
- Git
- GitHub

## 📂 Project Structure

```text
Technical-Documentation-Page/
├── index.html
├── styles.css
└── README.md
```

| File | Description |
|------|-------------|
| `index.html` | Contains the documentation content and HTML structure. |
| `styles.css` | Contains the styling, layouts, and responsive design. |
| `README.md` | Contains project information and documentation. |

## 📖 Documentation Sections

| Section | Description |
|---------|-------------|
| Grid Basics | Introduces CSS Grid containers and grid items. |
| Column Sizes | Explains fractional units and column sizing. |
| Row and Column Gaps | Demonstrates spacing between grid items. |
| Item Placement | Explains how to position items across grid columns. |
| Responsive Grids | Demonstrates responsive layouts using `auto-fit` and `minmax()`. |
| Quick Reference | Provides a summary of commonly used CSS Grid properties. |

## ✅ User Stories Checklist

- [x] Create a `main` element with the ID `main-doc`.
- [x] Include at least five sections with the class `main-section`.
- [x] Include a header as the first element of each section.
- [x] Match section IDs with their corresponding header text.
- [x] Include at least ten paragraph elements.
- [x] Include at least five code elements.
- [x] Include at least five list items.
- [x] Create a navigation element with the ID `navbar`.
- [x] Include a descriptive header inside the navigation.
- [x] Create a navigation link for every main section.
- [x] Place the navigation header before all navigation links.
- [x] Match navigation link text with section headings.
- [x] Enable internal navigation between sections.
- [x] Keep the navigation sidebar visible on desktop screens.
- [x] Implement responsive design using media queries.

## 🎨 Color Palette

The project uses a combination of lavender, purple, dark navy, and neutral colors to create a consistent reading experience.

| Element | Hex Code |
|---------|----------|
| Main Background | `#FFFFFF` |
| Sidebar Background | `#F6F6FC` |
| Primary Text | `#41455D` |
| Heading Text | `#191A36` |
| Primary Purple | `#6549D9` |
| Navigation Hover | `#E8E4FF` |
| Code Block Background | `#1C1D38` |
| Code Block Text | `#E1DBFF` |
| Grid Items | `#DED7FF` |
| Accent Orange | `#FFC178` |

## 📱 Responsive Design

The documentation page adapts to different viewport sizes using CSS media queries.

### Desktop — Above 800px

- Fixed left-hand navigation sidebar
- Centered documentation content
- Decorative grid illustration
- Numbered navigation links
- Full-width code demonstrations within the article

### Tablet and Mobile — 800px and Below

- Navigation moves above the main content
- Two-column navigation layout
- Reduced padding and spacing
- Decorative illustration is hidden
- Documentation expands to use the available screen width

```css
@media (max-width: 800px) {
  #navbar {
    position: static;
    width: 100%;
    display: grid;
    grid-template-columns: 1fr 1fr;
  }

  #main-doc {
    margin: 0;
    padding: 32px 5%;
  }
}
```

## 💡 Key Concepts Learned

### 1. Semantic HTML

Semantic HTML organizes webpage content into meaningful sections and improves document structure and accessibility.

```html
<main id="main-doc">
  <section class="main-section" id="Grid_basics">
    <header>
      <h2>Grid basics</h2>
    </header>
    <p>Introduction to CSS Grid.</p>
  </section>
</main>
```

### 2. Internal Navigation

Anchor links allow users to navigate directly to specific sections of the documentation page.

```html
<a class="nav-link" href="#Grid_basics">
  Grid basics
</a>
```

The `href` attribute matches the ID of the destination section.

### 3. Fixed Positioning

Fixed positioning keeps the navigation sidebar visible while users scroll through the documentation.

```css
#navbar {
  position: fixed;
  top: 0;
  bottom: 0;
  left: 0;
  width: 270px;
}
```

### 4. CSS Grid

CSS Grid creates two-dimensional layouts using rows and columns.

```css
.grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
}
```

### 5. Fractional Units

The `fr` unit distributes available space between grid columns.

```css
.wide {
  grid-template-columns: 2fr 1fr;
}
```

The first column receives two shares of available space, while the second receives one.

### 6. Responsive Grid Layouts

The `repeat()`, `auto-fit`, and `minmax()` functions allow grid layouts to adapt automatically to available space.

```css
.adaptive {
  grid-template-columns:
    repeat(auto-fit, minmax(150px, 1fr));
}
```

### 7. CSS Pseudo-Elements

Pseudo-elements can create decorative content without adding extra HTML elements.

```css
nav header::before {
  content: "";
  width: 13px;
  height: 13px;
  background-color: #6145db;
}
```

### 8. CSS Counters

CSS counters automatically generate numbered navigation links.

```css
#navbar {
  counter-reset: chapter;
}

.nav-link::before {
  counter-increment: chapter;
  content: counter(chapter, decimal-leading-zero);
}
```

### 9. The Target Pseudo-Class

The `:target` pseudo-class highlights the heading of the section selected through an internal navigation link.

```css
:target h2 {
  color: #5c40cc;
}
```

### 10. Responsive Typography

The `clamp()` function allows font sizes to scale between minimum and maximum values.

```css
h1 {
  font-size: clamp(36px, 5vw, 62px);
}
```

## 🧩 Design Challenges and Solutions

### Maintaining a Fixed Navigation Sidebar

A fixed sidebar can overlap the main documentation content.

**Solution**

The main content receives a left margin equal to the width of the navigation sidebar.

```css
#main-doc {
  margin-left: 270px;
}
```

### Preventing Code Block Overflow

Long code snippets can extend beyond smaller screens.

**Solution**

Horizontal overflow and text wrapping keep code examples accessible.

```css
pre {
  overflow-x: auto;
}

pre code {
  white-space: pre-wrap;
}
```

### Adapting Navigation for Mobile Devices

A fixed sidebar occupies too much space on smaller screens.

**Solution**

A media query changes the navigation positioning and places it above the documentation content.

```css
@media (max-width: 800px) {
  #navbar {
    position: static;
    width: 100%;
  }

  #main-doc {
    margin: 0;
  }
}
```

## 🧪 Testing

The implementation was checked locally against the 22 published freeCodeCamp project checks using Chromium.

Responsive layouts were also tested at the following viewport widths.

| Viewport Width | Result |
|----------------|--------|
| 320px | ✅ Passed |
| 390px | ✅ Passed |
| 768px | ✅ Passed |
| 801px | ✅ Passed |
| 1024px | ✅ Passed |
| 1366px | ✅ Passed |

Testing included:

- HTML element structure
- Section IDs and corresponding headings
- Navigation link functionality
- Required element counts
- Fixed sidebar positioning
- Responsive media queries
- Horizontal page overflow

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Locate the `index.html` file.
4. Open it in your preferred web browser.
5. Explore the documentation using the navigation links.
6. Resize the browser window to test the responsive design.

Alternatively, use the Live Server extension in VS Code.

No additional dependencies or installation are required.

## 🧠 What I Learned

This certification project helped me develop a better understanding of:

- Semantic HTML structure
- Technical documentation formatting
- Internal anchor navigation
- CSS Grid and Flexbox
- Fixed and relative positioning
- CSS selectors
- Pseudo-classes and pseudo-elements
- CSS counters
- Responsive typography
- Media queries
- Responsive web design
- Code organization and readability
- Accessibility considerations
- Debugging HTML and CSS

## 🔮 Future Improvements

- Add a dark mode toggle.
- Implement a documentation search bar.
- Add copy-to-clipboard buttons for code examples.
- Add syntax highlighting.
- Highlight the current navigation section while scrolling.
- Add interactive CSS Grid exercises.
- Expand the documentation with advanced CSS Grid concepts.
- Add a collapsible mobile navigation menu.

## 📚 References

- [freeCodeCamp](https://www.freecodecamp.org/)
- [MDN Web Docs — CSS Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
- [MDN Web Docs — Media Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries)
- [MDN Web Docs — HTML](https://developer.mozilla.org/en-US/docs/Web/HTML)
- [MDN Web Docs — CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)

## 🙏 Acknowledgements

This project was developed as part of the freeCodeCamp Responsive Web Design Certification curriculum.

The project demonstrates the application of HTML and CSS concepts through an original technical documentation design.

AI assistance was used during development, documentation, and local testing.

---

**Certification Project:** Technical Documentation Page

**Curriculum:** Responsive Web Design

**User Stories:** 15/15 Implemented ✅

**Local Project Checks:** 22/22 Passed ✅