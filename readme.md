/sp.constitution
project_name: "Basic Calculator App (HTML/CSS/JS)"
owner: "Misbah Shakil"
purpose: "Create a responsive and functional basic calculator with clean UI."
values:
  - Accuracy
  - Clarity
  - Minimal UI
  - Responsive Design
decision_rights:
  owner: "Final decision maker"
  ai: "Provide execution, implementation & validation"
workflows:
  - plan
  - implement
  - test


/sp.specification
title: "Basic Calculator — Full Functional Requirement"

overview:
  The project delivers a working basic calculator using HTML, CSS, and JavaScript
  with arithmetic operations (+, -, ×, ÷), decimal support, clear button, and
  responsive layout.

requirements:
  functional:
    - The calculator must perform addition, subtraction, multiplication, and division.
    - Calculator must handle decimals.
    - Display should update in real time.
    - "C" button must reset display.
    - "=" must evaluate expression safely (no crashes).
    - Division by zero should show "Error".
    - Keyboard support included.
    - Responsive layout for mobile/desktop.

  non_functional:
    - Clean UI with intuitive buttons.
    - Mobile-friendly touch targets.
    - Quick load time with vanilla JS.

deliverables:
  - index.html
  - styles.css
  - script.js
success_criteria:
  - Correct operations verified.
  - Error handling works.
  - All buttons responsive.
  - Expression handling correct.
  - UI adapts <420px screen.


/sp.plan
phases:

  - name: "UI Structure & Layout"
    tasks:
      - "Create HTML structure: display + buttons grid"
      - "Define responsive layout grid (mobile-first)"

  - name: "UI Styling"
    tasks:
      - "Apply calculator theme using CSS"
      - "Add responsiveness for <420px screens"

  - name: "JS Logic"
    tasks:
      - "Implement button event logic"
      - "Implement safeEval (no eval direct)"
      - "Add decimal handling"
      - "Add division-by-zero error handling"
      - "Add keyboard support"

  - name: "Testing"
    tasks:
      - "Perform functional tests"
      - "Perform responsive tests"
      - "Fix any UI or logic bugs"

checkpoints:
  - "UI loads and buttons visible"
  - "All arithmetic operations work"
  - "Decimals behave correctly"
  - "Clear button resets display"
  - "Division by zero returns Error"
  - "Mobile layout stable"



/sp.test
tests:

  - id: T1
    description: "Addition works"
    steps:
      - Input: 2 + 3 =
      - Expected: 5

  - id: T2
    description: "Multiplication works"
    steps:
      - Input: 7 × 8 =
      - Expected: 56

  - id: T3
    description: "Decimal support"
    steps:
      - Input: 5.5 + 0.5 =
      - Expected: 6

  - id: T4
    description: "Division by zero"
    steps:
      - Input: 9 ÷ 0 =
      - Expected: Error

  - id: T5
    description: "Clear button"
    steps:
      - Input: press C
      - Expected: display = 0


/sp.implement
files:

  - path: "index.html"
    purpose: "Calculator UI structure"
    content: |
      <!doctype html>
      <html lang="en">
      <head>
        <meta charset="utf-8" />
        <meta name="viewport" content="width=device-width,initial-scale=1" />
        <title>Calculator</title>
        <link rel="stylesheet" href="styles.css" />
      </head>
      <body>
        <main class="calculator-app">
          <div id="display">0</div>

          <div class="buttons">
            <button data-action="clear">C</button>
            <button data-action="/">÷</button>
            <button data-action="*">×</button>
            <button data-action="-">−</button>

            <button data-number="7">7</button>
            <button data-number="8">8</button>
            <button data-number="9">9</button>
            <button data-action="+">+</button>

            <button data-number="4">4</button>
            <button data-number="5">5</button>
            <button data-number="6">6</button>
            <button data-action="=" class="equals">=</button>

            <button data-number="1">1</button>
            <button data-number="2">2</button>
            <button data-number="3">3</button>

            <button data-number="0" class="zero">0</button>
            <button data-number=".">.</button>
          </div>
        </main>

        <script src="script.js"></script>
      </body>
      </html>

  - path: "styles.css"
    purpose: "Styling & responsiveness"
    content: |
      body{
        margin:0;
        display:flex;
        justify-content:center;
        align-items:center;
        height:100vh;
        font-family:sans-serif;
        background:#eef2ff;
      }
      .calculator-app{
        background:white;
        padding:20px;
        border-radius:12px;
        width:340px;
        box-shadow:0 8px 20px rgba(0,0,0,0.1);
      }
      #display{
        background:#f8fafc;
        padding:18px;
        margin-bottom:12px;
        font-size:32px;
        text-align:right;
        border-radius:10px;
      }
      .buttons{
        display:grid;
        grid-template-columns: repeat(4, 1fr);
        gap:10px;
      }
      button{
        padding:14px;
        border:none;
        border-radius:10px;
        font-size:20px;
        background:#f1f5f9;
        cursor:pointer;
      }
      .equals{
        grid-row:3 / span 2;
        background:#3b82f6;
        color:white;
      }
      .zero{
        grid-column:1 / span 2;
      }

  - path: "script.js"
    purpose: "Calculator logic"
    content: |
      const display = document.getElementById("display");
      let current = "";

      function update(value){
        display.textContent = value || "0";
      }

      function calculate(){
        try{
          const result = Function("return " + current)();
          update(result);
          current = String(result);
        }catch{
          update("Error");
          current = "";
        }
      }

      document.querySelectorAll("button").forEach(btn=>{
        btn.onclick = ()=>{
          const num = btn.dataset.number;
          const act = btn.dataset.action;

          if(num !== undefined){
            current += num;
            update(current);
          }
          else if(act){
            if(act === "clear"){
              current = "";
              update("0");
            }
            else if(act === "="){
              calculate();
            }
            else{
              current += act;
              update(current);
            }
          }
        }
      });
