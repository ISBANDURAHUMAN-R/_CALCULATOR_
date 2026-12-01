# ◈ WEB CALCULATOR — Responsive Arithmetic Calculator

<p align="center">
  <img src="assets/banner.png" alt="_CALCULATOR_ Banner" width="100%">
</p>

<p align="center">
  A clean and responsive web calculator built with HTML5, CSS3, and vanilla JavaScript.
</p>
<p align="center">
  <a href="https://isbandurahuman-r.github.io/_CALCULATOR_/">
    <img src="https://img.shields.io/badge/OPEN-LIVE_CALCULATOR-DC143C?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open Live Calculator">
  </a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Responsive-Design-2EA44F" alt="Responsive Design">
  <a href="https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_CALCULATOR/actions/workflows/ci.yml">
    <img src="https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_CALCULATOR/actions/workflows/ci.yml/badge.svg" alt="CI">
  </a>
</p>

---


## ✴︎ About

Web Calculator is a responsive arithmetic calculator developed using HTML, CSS, and vanilla JavaScript as part of the CodSoft Web Development Internship.

It provides a simple interface for performing numerical calculations across desktop and mobile devices. The project demonstrates JavaScript event handling, expression processing, DOM manipulation, and responsive CSS Grid layouts.

## ❖ Key Features

- **Arithmetic Operations:** Addition, subtraction, multiplication, and division.
- **Decimal Support:** Handles decimal number input and mathematical expressions.
- **Clear Function:** AC button resets the complete expression.
- **Delete Function:** DEL removes the last entered character.
- **Responsive Keypad:** CSS Grid-based calculator layout.
- **Interactive Feedback:** Click and touch interactions provide active button feedback.
- **Expression Evaluation:** Processes mathematical expressions and displays calculated results.

## ➴ System Architecture

```mermaid
flowchart TD
    A["User Interaction"] --> B["Calculator Keypad"]
    B --> C["JavaScript Event Handlers"]
    C --> D{"Input Type"}

    D -->|Digit / Decimal| E["Append to Expression"]
    D -->|Operator| F["Append Operator"]
    D -->|AC| G["Clear Expression"]
    D -->|DEL| H["Delete Last Character"]
    D -->|Equals| I["Expression Evaluation"]

    E --> J["Expression State"]
    F --> J
    G --> J
    H --> J

    J --> K["Calculator Display"]
    I --> L["Safe Math Parser"]
    L --> M["Division-by-Zero Check"]
    M --> N["Format Calculation Result"]
    N --> K

    K --> O["Rendered Calculator UI"]
```

## ➵ Quick Start

1. Clone the repository.
2. Open the project directory.
3. Start a local development server.
4. Open the calculator in your browser.

## ⬢ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Calculator structure |
| CSS3 | Styling and responsive layout |
| CSS Grid | Numeric and operator keypad |
| JavaScript ES6+ | Event handling and calculations |
| DOM API | Display and interface updates |

## ⟡ Requirements

- Modern web browser
- Python 3 (for the optional local development server)

## ▲ Installation

**1. Clone the repository**

```bash
git clone https://github.com/ISBANDURAHUMAN-R/_CALCULATOR_.git
cd _CALCULATOR_
```

**2. Start the local server**

```bash
python -m http.server 8000
```

**3. Open in your browser**

Visit:

```text
http://localhost:8000
```

Alternatively, open `index.html` directly in your browser.

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

Web Calculator is an independently developed project demonstrating interactive arithmetic calculations and responsive front-end development using core web technologies.
