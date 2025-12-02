<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Advanced Calculator</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f4f4f9;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
    }
    .calculator {
      background: #222;
      padding: 20px;
      border-radius: 10px;
      box-shadow: 0 5px 15px rgba(0,0,0,0.3);
      max-width: 400px;
      width: 100%;
    }
    .display {
      width: 100%;
      height: 60px;
      background: #000;
      color: #0f0;
      font-size: 2em;
      text-align: right;
      padding: 10px;
      border-radius: 5px;
      margin-bottom: 15px;
      box-sizing: border-box;
      overflow-x: auto;
    }
    .buttons {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      grid-gap: 10px;
    }
    button {
      height: 60px;
      font-size: 1.2em;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      background: #444;
      color: #fff;
      transition: background 0.2s;
    }
    button:hover {
      background: #666;
    }
    .operator { background: #ff9500; }
    .operator:hover { background: #ffa733; }
    .equal { background: #28a745; grid-column: span 2; }
    .equal:hover { background: #34d058; }
    .clear { background: #dc3545; }
    .clear:hover { background: #e4606d; }
    .history {
      margin-top: 15px;
      background: #111;
      color: #ccc;
      padding: 10px;
      border-radius: 5px;
      max-height: 120px;
      overflow-y: auto;
      font-size: 0.9em;
    }
    .history h3 {
      margin: 0 0 5px;
      font-size: 1em;
      color: #fff;
    }
  </style>
</head>
<body>
  <div class="calculator">
    <div class="display" id="display">0</div>
    <div class="buttons">
      <button class="clear" onclick="clearDisplay()">C</button>
      <button onclick="appendValue('(')">(</button>
      <button onclick="appendValue(')')">)</button>
      <button class="operator" onclick="appendValue('/')">÷</button>

      <button onclick="appendValue('7')">7</button>
      <button onclick="appendValue('8')">8</button>
      <button onclick="appendValue('9')">9</button>
      <button class="operator" onclick="appendValue('*')">×</button>

      <button onclick="appendValue('4')">4</button>
      <button onclick="appendValue('5')">5</button>
      <button onclick="appendValue('6')">6</button>
      <button class="operator" onclick="appendValue('-')">−</button>

      <button onclick="appendValue('1')">1</button>
      <button onclick="appendValue('2')">2</button>
      <button onclick="appendValue('3')">3</button>
      <button class="operator" onclick="appendValue('+')">+</button>

      <button onclick="appendValue('0')">0</button>
      <button onclick="appendValue('.')">.</button>
      <button class="equal" onclick="calculate()">=</button>
      <button onclick="appendValue('%')">%</button>

      <button onclick="appendValue('**')">xʸ</button>
      <button onclick="appendValue('Math.sqrt(')">√</button>
    </div>
    <div class="history" id="history">
      <h3>History</h3>
      <ul id="historyList"></ul>
    </div>
  </div>

  <script>
    let display = document.getElementById("display");
    let historyList = document.getElementById("historyList");

    function appendValue(val) {
      if (display.innerText === "0" || display.innerText === "Error") {
        display.innerText = val;
      } else {
        display.innerText += val;
      }
    }

    function clearDisplay() {
      display.innerText = "0";
    }

    function calculate() {
      try {
        let result = eval(display.innerText);
        addToHistory(display.innerText + " = " + result);
        display.innerText = result;
      } catch {
        display.innerText = "Error";
      }
    }

    function addToHistory(entry) {
      let li = document.createElement("li");
      li.textContent = entry;
      historyList.appendChild(li);
    }

    // Keyboard support
    document.addEventListener("keydown", function(event) {
      const key = event.key;
      if (!isNaN(key) || "+-*/().".includes(key)) {
        appendValue(key);
      } else if (key === "Enter") {
        calculate();
      } else if (key === "Backspace") {
        display.innerText = display.innerText.slice(0, -1) || "0";
      } else if (key.toLowerCase() === "c") {
        clearDisplay();
      }
    });
  </script>
</body>
</html>
