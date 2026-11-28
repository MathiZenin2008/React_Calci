# Ex04 Simple Calculator - React Project
## Date:14-03-2026
## Name : MATHIYAZHAGAN A
## Reg No : 212225230170


## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM
JS:
```
import React, { useState } from 'react';
import './Calculator.css';

function Calculator() {
  const [display, setDisplay] = useState('');

  const handleClick = (value) => {
    setDisplay(display + value);
  };

  const clearDisplay = () => {
    setDisplay('');
  };

  const calculate = () => {
    try {
      if (!/^[0-9+\-*/.() ]+$/.test(display)) {
        setDisplay('Error');
        return;
      }
      const result = Function('"use strict"; return (' + display + ')')();
      setDisplay(String(result));
    } catch {
      setDisplay('Error');
    }
  };

  return (
    <div className="calculator">
      <h2>Simple Calculator</h2>

      <input
        type="text"
        className="display"
        value={display}
        readOnly
      />

      <div className="buttons">
        <button onClick={clearDisplay} className="clear">C</button>
        <button onClick={() => handleClick('/')}>/</button>
        <button onClick={() => handleClick('*')}>*</button>
        <button onClick={() => handleClick('-')}>-</button>

        <button onClick={() => handleClick('7')}>7</button>
        <button onClick={() => handleClick('8')}>8</button>
        <button onClick={() => handleClick('9')}>9</button>
        <button onClick={() => handleClick('+')}>+</button>

        <button onClick={() => handleClick('4')}>4</button>
        <button onClick={() => handleClick('5')}>5</button>
        <button onClick={() => handleClick('6')}>6</button>
        <button onClick={() => handleClick('(')}>(</button>

        <button onClick={() => handleClick('1')}>1</button>
        <button onClick={() => handleClick('2')}>2</button>
        <button onClick={() => handleClick('3')}>3</button>
        <button onClick={() => handleClick(')')}>)</button>

        <button onClick={() => handleClick('0')}>0</button>
        <button onClick={() => handleClick('.')}>.</button>
        <button onClick={calculate} className="equal">=</button>
      </div>
    </div>
  );
}

export default Calculator;
```
CSS:
```
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: 'Segoe UI', Arial, sans-serif;
  background: linear-gradient(135deg, #141e30, #243b55);
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
}

.calculator {
  width: 340px;
  padding: 25px;
  background: #1e293b;
  border-radius: 25px;
  box-shadow: 0 15px 40px rgba(0, 0, 0, 0.5);
}

.calculator h2 {
  color: #ffffff;
  text-align: center;
  margin-bottom: 25px;
  font-size: 24px;
  letter-spacing: 1px;
}

.display {
  width: 100%;
  height: 75px;
  padding: 15px;
  margin-bottom: 20px;
  border: 2px solid #334155;
  border-radius: 12px;
  background: #0f172a;
  color: #38bdf8;
  font-size: 30px;
  text-align: right;
  outline: none;
}

.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}

.buttons button {
  height: 60px;
  border: none;
  border-radius: 14px;
  background: #334155;
  color: white;
  font-size: 22px;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.buttons button:hover {
  background: #475569;
  transform: translateY(-3px);
}

.buttons button:active {
  transform: scale(0.95);
}

.buttons .clear {
  background: #ef4444 !important;
  color: white;
}

.buttons .clear:hover {
  background: #dc2626 !important;
}

.buttons .equal {
  background: #06b6d4 !important;
  color: white;
  grid-column: span 2;
}

.buttons .equal:hover {
  background: #0891b2 !important;
}

@media (max-width: 400px) {
  .calculator {
    width: 90%;
    padding: 18px;
  }

  .buttons {
    gap: 8px;
  }

  .buttons button {
    height: 55px;
  }
}
```


## OUTPUT
![alt text](image-1.png)

## RESULT
The program for developing a simple calculator in React.js is executed successfully.
