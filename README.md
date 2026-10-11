# CSS Interview Questions & Practical Examples 🎨

A collection of CSS interview questions with clear explanations and practical examples to strengthen CSS fundamentals and prepare for frontend developer interviews.

**Author:** Vivek Rana  
**Technologies:** HTML5, CSS3

---

## 📌 About This Repository

This repository contains six CSS interview questions presented with explanations and visual examples.

The project combines interview preparation with hands-on practice, making it easier to understand important CSS properties and observe how they affect webpage layouts.

## 🛠️ Technologies Used

- **HTML5** — Content structure
- **CSS3** — Styling and layout
- **Visual Studio Code** — Code editor
- **Git & GitHub** — Version control

## 📚 Questions Covered

### 1. Difference Between Flex Row and Column

Understand how `flex-direction: row` arranges items horizontally and `flex-direction: column` arranges them vertically.

### 2. Inline, Internal, and External Stylesheets

Learn the three ways of applying CSS:
- Inline CSS using the `style` attribute
- Internal CSS using the `<style>` element
- External CSS using a separate stylesheet

### 3. What Does `justify-content` Do?

Learn how `justify-content` aligns and distributes flex items along the main axis, including values such as `flex-start`, `center`, `space-between`, and `space-evenly`.

### 4. Absolute vs. Relative Positioning

Understand the difference between `position: absolute` and `position: relative`, including how elements are positioned and how they affect normal document flow.

### 5. What Is `z-index`?

Learn how `z-index` controls the stacking order of overlapping elements when the relevant stacking-context rules permit it.

### 6. Difference Between Padding and Margin

Understand:
- **Padding:** Space between content and the element's border.
- **Margin:** Space outside the element's border.

## 📁 Project Structure

```text
css-interview-questions-main/
└── Interview Questions/
    ├── CSS interview questions.html
    └── style.css
```

The HTML file contains the questions and demonstrations. The CSS file provides the page styling and examples.

## 🚀 How to Run the Project

No package installation or build tools are required.

1. Download or clone the repository.
2. Open the `Interview Questions` folder in Visual Studio Code.
3. Open `CSS interview questions.html` in your browser.
4. Alternatively, use the VS Code Live Server extension.
5. Review the questions and experiment with the CSS properties.

## 💡 Practical CSS Concepts

The project demonstrates the following properties and techniques:

```css
/* Flexbox direction */
.flex-row {
    display: flex;
    flex-direction: row;
}

.flex-column {
    display: flex;
    flex-direction: column;
}

/* Main-axis distribution */
.justify-container {
    display: flex;
    justify-content: space-between;
}

/* Positioning */
.relative-container {
    position: relative;
}

.absolute-item {
    position: absolute;
    top: 20px;
    left: 20px;
}

/* Layering */
.z-front {
    z-index: 2;
}

/* Spacing */
.padded-item {
    padding: 20px;
}

.margined-item {
    margin: 20px;
}
```

These snippets illustrate selected concepts from the project. The complete examples are available in the original files.

## 🎯 Learning Objectives

- Understand essential CSS layout properties.
- Compare different CSS positioning methods.
- Learn how stacking order works.
- Distinguish padding from margin.
- Practice stylesheet organization.
- Improve confidence in answering CSS interview questions.
- Strengthen practical frontend development skills.

## 🔮 Future Improvements

- Add more CSS interview questions.
- Include responsive design and CSS Grid topics.
- Add examples of pseudo-classes and pseudo-elements.
- Improve accessibility and mobile responsiveness.
- Add JavaScript interview questions in a separate project.

## 👨‍💻 About Me

I'm learning frontend development through hands-on practice, interview preparation, and independent projects.

**GitHub:** [@realvivekrana](https://github.com/realvivekrana)

---

*Understand the concept. Practice the code. Prepare with confidence.*
