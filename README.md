# Ex07 Smiley Drawing using HTML5 Canvas
## Date:5/12/2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
smiley.html

<html>
<head>
    <title>HTML5 Canvas</title>
    <script src="smile.js"></script>
</head>
<body style="background-color: white">
    <canvas id="MyCanvas" width="800" height="600" style="border: 3px solid black;">
    </canvas>
    <script src="smile.js"></script>
</body>
</html>

smile.js

var area = document.getElementById("MyCanvas");
var brush = area.getContext("2d");
brush.beginPath();
brush.arc(430, 247, 196, 0, 2 * Math.PI);
brush.fillStyle = "yellow";
brush.fill();
brush.strokeStyle = "black";
brush.stroke();
brush.beginPath();
brush.arc(360, 205, 27, 0, 2 * Math.PI);
brush.fillStyle = "white";
brush.fill();
brush.strokeStyle = "black";
brush.stroke();
brush.beginPath();
brush.arc(500, 205, 27, 0, 2 * Math.PI);
brush.fillStyle = "white";
brush.fill();
brush.strokeStyle = "black";
brush.stroke();
brush.beginPath();
brush.arc(360, 205, 12, 0, 2 * Math.PI);
brush.fillStyle = "black";
brush.fill();
brush.beginPath();
brush.arc(500, 205, 12, 0, 2 * Math.PI);
brush.fillStyle = "black";
brush.fill();
brush.beginPath();
brush.arc(430, 280, 120, 0.47, 2.67);
brush.strokeStyle = "darkred";
brush.lineWidth = 12;
brush.lineCap = "round";
brush.stroke();
brush.fillStyle = "blue";
brush.fillText("Sheik Mohaideen (26018610)", 250, 530);
```
## OUTPUT
![alt text](image.png)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
