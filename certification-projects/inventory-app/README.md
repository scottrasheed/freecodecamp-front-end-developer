# 📚 Book Inventory App

A responsive Book Inventory App built using HTML and CSS as part of the freeCodeCamp Responsive Web Design curriculum.

The application displays a personal collection of books, their reading progress, categories, and ratings in a visually appealing table.

## 🚀 Features

- Organized book inventory table
- Color-coded reading status badges
- Three-dot rating system
- Interactive reading status filters
- Responsive design
- CSS linear gradients
- Custom book illustration
- No JavaScript required

## 🛠️ Technologies Used

- HTML5
- CSS3

## 📂 Project Structure

```text
book-inventory/
├── index.html
├── styles.css
└── README.md
```

## 📖 Book Inventory

The inventory contains five columns.

| Column | Description |
|--------|-------------|
| Title | Name of the book |
| Author | Name of the author |
| Category | Genre of the book |
| Status | Current reading progress |
| Rate | Personal book rating |

## 🎨 Reading Status

| Status | Description |
|--------|-------------|
| 🟢 Read | Books that have been completed |
| 🟠 In Progress | Books currently being read |
| 🟣 To Read | Books planned for future reading |

## ⭐ Rating System

| Rating | CSS Class |
|--------|-----------|
| ⚪⚪⚪ | `rate` |
| 🟡⚪⚪ | `rate one` |
| 🟡🟡⚪ | `rate two` |
| 🟡🟡🟡 | `rate three` |

## 💻 How to Run

1. Download or clone this repository.
2. Open the project folder.
3. Open `index.html` in your browser.
4. Explore the book inventory and reading filters.

No additional dependencies or installation are required.

## ✏️ Adding a Book

To add a new book, insert a table row inside the
`<tbody>` element in `index.html`.

```html
<tr class="read">
  <td>The Hobbit</td>
  <td>J.R.R. Tolkien</td>
  <td>Fantasy</td>
  <td>
    <span class="status">Read</span>
  </td>
  <td>
    <span class="rate two">
      <span></span>
      <span></span>
      <span></span>
    </span>
  </td>
</tr>
```

Update the filter counts manually whenever books are
added, removed, or moved between reading statuses.

## 🧠 What I Learned

This project provided practice with the following concepts.

- Creating semantic HTML tables
- Using CSS attribute selectors
- Working with linear gradients
- Styling elements with pseudo-classes
- Using `:first-child` and `:nth-child()`
- Using `:has()` and `:checked` for filtering
- Understanding child and descendant selectors
- Building responsive layouts with media queries

## 🎯 Project Objectives

- Build a structured book inventory table.
- Apply different styles based on reading status.
- Create a visual rating system using CSS.
- Practice advanced CSS attribute selectors.
- Fulfill the freeCodeCamp Book Inventory lab requirements.

## 🔮 Future Improvements

- Add functionality to create and delete books.
- Implement a book search feature.
- Add sorting by title, author, or rating.
- Save inventory data using localStorage.
- Implement dark mode.
- Update book counts automatically.

## 🙏 Acknowledgements

This project was created as part of the
[freeCodeCamp](https://www.freecodecamp.org/) curriculum.

## 👤 Author

**Your Name**

- GitHub: [scottrasheed](https://github.com/scottrasheed)

---

⭐ If you like this project, consider giving it a star!