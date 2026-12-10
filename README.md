# Ex.06 Design of a Standard Calculator
## Date:09-12-2026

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
```
cal.css

 <head>
        <title>CALCULATOR</title>
        <link rel="stylesheet" href="cal.css">
        <script src="cal.js"></script>
    </head>

    <body>
        <center>
        <h1>NITHISH V M -2601877</h1>
        <div class="calc">
            <input type="text" id="display">
            <div>
                <button onclick="enternumber('1')">1</button>
                <button onclick="enternumber('2')">2</button>
                <button onclick="enternumber('3')">3</button>
                <button onclick="entersign('+')">+</button>
            </div>
            <div>
                <button onclick="enternumber('4')">4</button>
                <button onclick="enternumber('5')">5</button>
                <button onclick="enternumber('6')">6</button>
                <button onclick="entersign('-')">-</button>
            </div>
            <div>
                <button onclick="enternumber('7')">7</button>
                <button onclick="enternumber('8')">8</button>
                <button onclick="enternumber('9')">9</button>
                <button onclick="entersign('*')">X</button>
            </div>
            <div>
                <button onclick="AC()">AC</button>
                <button onclick="enternumber('0')">0</button>
                <button onclick="calculate()">=</button>
                <button onclick="entersign('/')">/</button>
            </div>
        </div>
    </body>
    </center>
</html>

cal.css

body{
    background-color:chocolate;
    padding: 20px;
    margin: 30px;
}
.calc{
    background-color:maroon;
    width: 300px;
    height: 270px;
    padding:30px;
    margin:20px;
    border-radius: 7px;
}
input{
    width: 280px;
    height: 28px;
    border-radius: 5px;
}
button{
    background-color:brown;
    color:white;
    width: 50px;
    height: 50px;
    margin: 2px;
    border-radius: 6px;
}

cal.js

function enternumber(v1){
    document.getElementById('display').value+=v1;
}
function entersign(v2){
    document.getElementById('display').value+=v2;
}
function AC(){
    document.getElementById('display').value="";
}
function calculate(){
    var expr=document.getElementById('display').value;
    document.getElementById('display').value=eval(expr);
}

```
## OUTPUT:

![alt text](image.png)

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
