# Ex.06 Design of a Standard Calculator

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
HTML code:
~~~

<!DOCTYPE html>
<html>
<head>
    <title>Simple Calculator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
         <h1>Bala Ganesh S 26010216</h1>
    <div class="calculator">

        <h2>Calculator</h2>

        <input type="text" id="display"
               placeholder="0" readonly>

        <div class="buttons">

            <button onclick="clearDisplay()" class="clear">C</button>
            <button onclick="deleteNumber()" class="delete">DEL</button>
            <button onclick="appendValue('/')">÷</button>
            <button onclick="appendValue('*')">×</button>

            <button onclick="appendValue('7')">7</button>
            <button onclick="appendValue('8')">8</button>
            <button onclick="appendValue('9')">9</button>
            <button onclick="appendValue('-')">−</button>

            <button onclick="appendValue('4')">4</button>
            <button onclick="appendValue('5')">5</button>
            <button onclick="appendValue('6')">6</button>
            <button onclick="appendValue('+')">+</button>

            <button onclick="appendValue('1')">1</button>
            <button onclick="appendValue('2')">2</button>
            <button onclick="appendValue('3')">3</button>
            <button onclick="calculateResult()" class="equal">=</button>

            <button onclick="appendValue('0')">0</button>
            <button onclick="appendValue('.')">.</button>

        </div>

    </div>

    <script src="script.js"></script>

</body>
</html>

~~~
CSS code:
~~~

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background: linear-gradient(135deg, #667eea, #764ba2);
    font-family: Arial, sans-serif;
}

.calculator {
    background: #222;
    padding: 25px;
    border-radius: 15px;
    width: 320px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.4);
}

h2 {
    color: white;
    text-align: center;
    margin-bottom: 20px;
}

#display {
    width: 100%;
    height: 60px;
    margin-bottom: 15px;
    font-size: 28px;
    text-align: right;
    padding: 10px;
    border: none;
    border-radius: 8px;
    background: #eee;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
}

button {
    height: 55px;
    font-size: 20px;
    border: none;
    border-radius: 8px;
    background: #444;
    color: white;
    cursor: pointer;
}

button:hover {
    background: #666;
}

.clear {
    background: #e74c3c;
}

.delete {
    background: #e67e22;
}

.equal {
    background: #27ae60;
    grid-row: span 2;
    height: 120px;
}

button:active {
    transform: scale(0.95);
}

~~~
Javascript code:
~~~

let display = document.getElementById("display");

// Add numbers and operators
function appendValue(value) {
    display.value += value;
}

// Clear the display
function clearDisplay() {
    display.value = "";
}

// Delete the last character
function deleteNumber() {
    display.value = display.value.slice(0, -1);
}

// Calculate the result
function calculateResult() {
    try {
        if (display.value === "") {
            return;
        }

        let expression = display.value;

        // Check division by zero
        if (/\/0+(?:\.0*)?(?![\d.])/.test(expression)) {
            display.value = "Cannot divide by zero";
            return;
        }

        let result = Function(
            '"use strict"; return (' + expression + ')'
        )();

        if (!Number.isFinite(result)) {
            display.value = "Error";
        } else {
            display.value = result;
        }

    } catch (error) {
        display.value = "Invalid Input";
    }
}

~~~

## OUTPUT:

<img width="1443" height="732" alt="image" src="https://github.com/user-attachments/assets/23e256f8-1e05-4f9c-8d93-de2cf23ad994" />


## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
