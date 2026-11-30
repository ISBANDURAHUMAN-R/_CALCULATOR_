## About the Project

<p align="center">

<a href="https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_CALCULATOR/actions/workflows/ci.yml"><img src="https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_CALCULATOR/actions/workflows/ci.yml/badge.svg" alt="CI"></a>   <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT">   <img src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white" alt="HTML5">   <img src="https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white" alt="CSS3">   <img src="https://img.shields.io/badge/JavaScript-ES6-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript">

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
```text
CODSOFT_taskno_CALCULATOR/
├── .github/
│   └── workflows/
├── assets/
│   └── banner.png
├── .gitignore
├── index.html
├── LICENSE
├── README.md
├── script.js
└── style.css
```
```

❖ Key Features

- Execution of core arithmetic operations (addition, subtraction, multiplication, division).
- Decimal input handling and mathematical expression evaluation.
- Clear screen (`AC`) and single-character delete (`DEL`) functionality.
- Responsive CSS Grid keypad layout with active touch and click feedback.

➵ Quick Start

1. Clone the repository:
   ```bash
   git clone https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_CALCULATOR.git
   cd CODSOFT_taskno_CALCULATOR
   ```
2. Open `index.html` directly in a browser or start a local HTTP server:
   ```bash
   python -m http.server 8000
   ```

⬢ Technologies Used

- **Markup:** HTML5
- **Styling:** CSS3 (CSS Grid)
- **Logic:** JavaScript (ES6)

➴ System Architecture

```mermaid
graph TD
    subgraph View["CSS Grid UI"]
        Display["LCD Expression\n&<br/>Result Display"]
        Keypad["CSS Grid\nNumeric<br/>&\nOperator Keypad"]
    end

    subgraph Controller["JS Event Engine"]
        Keypad --> ClickEvent["Click &\nTouch<br/>Event\nHandlers"]
        ClickEvent --> ActionRouter{"Token Type?"}
        ActionRouter -- Digit / Dot --> TokenAppend["Append\nCharacter<br/>to\nExpression"]
        ActionRouter -- Operator --> OpAppend["Append\nBinary<br/>Operator"]
        ActionRouter -- AC --> ClearAll["Reset\nDisplay<br/>Buffer"]
        ActionRouter -- DEL --> DelChar["Pop\nTrailing<br/>Character\n"]
        ActionRouter -- Equals --> EvalEngine["Expression\nEval<br/>Engine"]
    end

    subgraph Evaluation["Eval & State"]
        TokenAppend --> Buffer["Current\nExpression<br/>String"]
        OpAppend --> Buffer
        DelChar --> Buffer
        ClearAll --> Buffer
        Buffer --> Display
        EvalEngine --> SafeParse["Safe Math Parser\n&<br/>DivZero Guard"]
        SafeParse --> OutputState["Format\nFloating<br/>Result"]
        OutputState --> Display
    end
```

```mermaid
flowchart TD
    Input["Tap Digit\nor<br/>Operator Key"] --> Route{"Action Type?"}
    Route -- Input --> Update["Update\nExpression<br/>Buffer"]
    Route -- AC / DEL --> Clear["Reset or\nPop<br/>Last\nCharacter"]
    Route -- Equals --> Evaluate["Evaluate\nSafe<br/>Math\nExpression"]
    Update --> Render["Update\nLCD<br/>Result\nDisplay"]
    Clear --> Render
    Evaluate --> Render
```

⟡ Requirements

*Specify requirements.*

▲ Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/ISBANDURAHUMAN-R/CODSOFT_taskno_CALCULATOR.git
   cd CODSOFT_taskno_CALCULATOR
   ```
2. Open `index.html` directly in a browser or start a local HTTP server:
   ```bash
   python -m http.server 8000
   ```

※ Developer

**Isbandu Rahuman R.**

## About The Project

Web Calculator is a responsive arithmetic calculator developed using HTML, CSS, and vanilla JavaScript. Created as part of the CodSoft Web Development Internship, it provides clean numerical computation across desktop and mobile screen sizes.

## System Architecture

```mermaid
graph TD
    subgraph View["CSS Grid UI"]
        Display["LCD Expression &<br/>Result Display"]
        Keypad["CSS Grid Numeric<br/>& Operator Keypad"]
    end

    subgraph Controller["JS Event Engine"]
        Keypad --> ClickEvent["Click & Touch<br/>Event Handlers"]
        ClickEvent --> ActionRouter{"Token Type?"}
        ActionRouter -- Digit / Dot --> TokenAppend["Append Character<br/>to Expression"]
        ActionRouter -- Operator --> OpAppend["Append Binary<br/>Operator"]
        ActionRouter -- AC --> ClearAll["Reset Display<br/>Buffer"]
        ActionRouter -- DEL --> DelChar["Pop Trailing<br/>Character"]
        ActionRouter -- Equals --> EvalEngine["Expression Eval<br/>Engine"]
    end

    subgraph Evaluation["Eval & State"]
        TokenAppend --> Buffer["Current Expression<br/>String"]
        OpAppend --> Buffer
        DelChar --> Buffer
        ClearAll --> Buffer
        Buffer --> Display
        EvalEngine --> SafeParse["Safe Math Parser &<br/>DivZero Guard"]
        SafeParse --> OutputState["Format Floating<br/>Result"]
        OutputState --> Display
    end
```

## Workflow / Execution Flow

```mermaid
flowchart TD
    Input["Tap Digit or<br/>Operator Key"] --> Route{"Action Type?"}
    Route -- Input --> Update["Update Expression<br/>Buffer"]
    Route -- AC / DEL --> Clear["Reset or Pop<br/>Last Character"]
    Route -- Equals --> Evaluate["Evaluate Safe<br/>Math Expression"]
    Update --> Render["Update LCD<br/>Result Display"]
    Clear --> Render
    Evaluate --> Render
```

## Usage

1. Navigate to `http://localhost:8000` in a modern web browser.
2. Use the numeric and operator keypad to enter an arithmetic expression.
3. Press `=` to evaluate, `DEL` to remove the last character, or `AC` to reset the display.

## Testing

No automated test suite is configured in this repository; validation is performed manually in the browser and via `.github/workflows/ci.yml`.

## Future Improvements

- Add full keyboard shortcut support for digits, operators, Enter, and Backspace.
- Add a calculation history drawer and scientific function toggles.
- Add unit tests for expression parsing and division-by-zero handling.

## Contribution

Contributions are welcome. Fork the repository, create a feature branch, and submit a pull request with your changes.

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: [https://github.com/ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

