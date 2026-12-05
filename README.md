# Ex.No:06 JavaScript Calculator
## Date:05/12/2026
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
calc.html
```
<html>
<head>
    <title>CALCULATOR</title>

    <style>
        .calc {
            height: 400px;
            width: 300px;
            border: 3px solid black;
            background-color: rgb(220, 176, 238);
            border-radius: 20px;
            text-align: center;
        }

        h1 {
            font-size: 20px;
        }

        .row {
            height: 40px;
            width: 250px;
            font-size: 25px;
            margin-bottom: 20px;
            text-align: right;
        }

        .calculate {
            display: flex;
            justify-content: center;
        }

        .calculate input {
            height: 50px;
            width: 50px;
            border: 3px solid rgb(82, 4, 105);
            font-size: 20px;
            margin: 5px;
        }

        input[value="C"] {
            background-color: red;
            color: white;
        }

        input[value="="] {
            background-color: green;
            color: white;
        }
        body{
            display: flex;
            justify-content: center;
            align-items: center;
            height: 700px;
        }
    </style>
</head>

<body>
    <div class="calc">

        <h1>SIMPLE CALCULATOR</h1>

        <input class="row" id="cal">

        <div class="calculate">
            <input type="button" value="1" onclick="cal.value+='1'">
            <input type="button" value="2" onclick="cal.value+='2'">
            <input type="button" value="3" onclick="cal.value+='3'">
            <input type="button" value="+" onclick="cal.value+='+'">
        </div>

        <div class="calculate">
            <input type="button" value="4" onclick="cal.value+='4'">
            <input type="button" value="5" onclick="cal.value+='5'">
            <input type="button" value="6" onclick="cal.value+='6'">
            <input type="button" value="-" onclick="cal.value+='-'">
        </div>

        <div class="calculate">
            <input type="button" value="7" onclick="cal.value+='7'">
            <input type="button" value="8" onclick="cal.value+='8'">
            <input type="button" value="9" onclick="cal.value+='9'">
            <input type="button" value="*" onclick="cal.value+='*'">
        </div>

        <div class="calculate">
            <input type="button" value="0" onclick="cal.value+='0'">
            <input type="button" value="=" onclick="cal.value=eval(cal.value)">
            <input type="button" value="C" onclick="cal.value=''">
            <input type="button" value="/" onclick="cal.value+='/'">
        </div>

    </div>
</body>
</html>

```

## OUTPUT
![alt text](<Screenshot 2026-12-05 234816.png>)

![alt text](<Screenshot 2026-12-05 234805.png>)

![alt text](<Screenshot 2026-12-05 234754.png>)
## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.


