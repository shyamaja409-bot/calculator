# Ex.No:06 JavaScript Calculator
## Date: 08-12-2026
## Reg NO: 26004326
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
~~~
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>JavaScript Calculator</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      margin: 0;
      display: grid;
      place-items: center;
      background: #eef2f8;
      font-family: Arial, sans-serif;
    }

    .calculator {
      width: min(340px, 92vw);
      padding: 22px;
      border-radius: 18px;
      background: #202938;
      box-shadow: 0 18px 40px #15203333;
    }

    h1 {
      margin: 0 0 18px;
      color: white;
      text-align: center;
      font-size: 22px;
    }

    #display {
      width: 100%;
      height: 75px;
      margin-bottom: 16px;
      padding: 12px;
      border: none;
      border-radius: 10px;
      background: #f8fafc;
      color: #182233;
      text-align: right;
      font-size: 32px;
    }

    .buttons {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }

    button {
      min-height: 58px;
      border: none;
      border-radius: 10px;
      background: #364255;
      color: white;
      font-size: 21px;
      cursor: pointer;
    }

    button:hover {
      background: #46546a;
    }

    .operator {
      background: #e8953d;
    }

    .operator:hover {
      background: #f0a64e;
    }

    .clear {
      background: #d9535d;
    }

    .clear:hover {
      background: #e56972;
    }

    .equals {
      grid-row: span 2;
      background: #3da879;
    }

    .equals:hover {
      background: #49bd8a;
    }

    .zero {
      grid-column: span 2;
    }
  </style>
</head>

<body>
  <main class="calculator">
    <h1>Calculator</h1>

    <input id="display" type="text" value="0" aria-label="Calculator display" readonly>

    <div class="buttons">
      <button class="clear" data-action="clear">C</button>
      <button data-action="backspace">⌫</button>
      <button class="operator" data-operator="/">÷</button>
      <button class="operator" data-operator="*">×</button>

      <button data-number="7">7</button>
      <button data-number="8">8</button>
      <button data-number="9">9</button>
      <button class="operator" data-operator="-">−</button>

      <button data-number="4">4</button>
      <button data-number="5">5</button>
      <button data-number="6">6</button>
      <button class="operator" data-operator="+">+</button>

      <button data-number="1">1</button>
      <button data-number="2">2</button>
      <button data-number="3">3</button>
      <button class="equals" data-action="equals">=</button>

      <button class="zero" data-number="0">0</button>
      <button data-action="decimal">.</button>
    </div>
  </main>

  <script>
    const display = document.getElementById("display");
    const buttons = document.querySelector(".buttons");

    let currentValue = "0";
    let storedValue = null;
    let selectedOperator = null;
    let startNewNumber = false;

    function updateDisplay() {
      display.value = currentValue;
    }

    function enterNumber(number) {
      if (currentValue === "Error" || startNewNumber) {
        currentValue = number;
        startNewNumber = false;
      } else if (currentValue === "0") {
        currentValue = number;
      } else {
        currentValue += number;
      }

      updateDisplay();
    }

    function enterDecimal() {
      if (currentValue === "Error" || startNewNumber) {
        currentValue = "0.";
        startNewNumber = false;
      } else if (!currentValue.includes(".")) {
        currentValue += ".";
      }

      updateDisplay();
    }

    function calculate(firstNumber, secondNumber, operator) {
      switch (operator) {
        case "+":
          return firstNumber + secondNumber;
        case "-":
          return firstNumber - secondNumber;
        case "*":
          return firstNumber * secondNumber;
        case "/":
          return secondNumber === 0 ? null : firstNumber / secondNumber;
        default:
          return secondNumber;
      }
    }

    function formatResult(number) {
      return String(Number(number.toPrecision(12)));
    }

    function chooseOperator(operator) {
      if (currentValue === "Error") return;

      const inputValue = Number(currentValue);

      if (selectedOperator && !startNewNumber) {
        const result = calculate(storedValue, inputValue, selectedOperator);

        if (result === null) {
          currentValue = "Cannot divide by zero";
          storedValue = null;
          selectedOperator = null;
          startNewNumber = true;
          updateDisplay();
          return;
        }

        currentValue = formatResult(result);
        updateDisplay();
      }

      storedValue = Number(currentValue);
      selectedOperator = operator;
      startNewNumber = true;
    }

    function showResult() {
      if (selectedOperator === null || currentValue === "Error") return;

      const result = calculate(
        storedValue,
        Number(currentValue),
        selectedOperator
      );

      if (result === null) {
        currentValue = "Cannot divide by zero";
      } else {
        currentValue = formatResult(result);
      }

      storedValue = null;
      selectedOperator = null;
      startNewNumber = true;
      updateDisplay();
    }

    function clearCalculator() {
      currentValue = "0";
      storedValue = null;
      selectedOperator = null;
      startNewNumber = false;
      updateDisplay();
    }

    function removeLastDigit() {
      if (currentValue === "Cannot divide by zero" || startNewNumber) {
        currentValue = "0";
        startNewNumber = false;
      } else {
        currentValue = currentValue.length > 1
          ? currentValue.slice(0, -1)
          : "0";

        if (currentValue === "-") {
          currentValue = "0";
        }
      }

      updateDisplay();
    }

    buttons.addEventListener("click", function (event) {
      const button = event.target.closest("button");
      if (!button) return;

      if (button.dataset.number !== undefined) {
        enterNumber(button.dataset.number);
      } else if (button.dataset.operator) {
        chooseOperator(button.dataset.operator);
      } else if (button.dataset.action === "decimal") {
        enterDecimal();
      } else if (button.dataset.action === "equals") {
        showResult();
      } else if (button.dataset.action === "clear") {
        clearCalculator();
      } else if (button.dataset.action === "backspace") {
        removeLastDigit();
      }
    });

    document.addEventListener("keydown", function (event) {
      if (/^[0-9]$/.test(event.key)) {
        enterNumber(event.key);
      } else if (event.key === ".") {
        enterDecimal();
      } else if (["+", "-", "*", "/"].includes(event.key)) {
        chooseOperator(event.key);
      } else if (event.key === "Enter" || event.key === "=") {
        event.preventDefault();
        showResult();
      } else if (event.key === "Backspace") {
        removeLastDigit();
      } else if (event.key === "Escape") {
        clearCalculator();
      }
    });
  </script>
</body>
</html>
~~~
## OUTPUT
![alt text](<Screenshot 2026-12-09 130703.png>)

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.
