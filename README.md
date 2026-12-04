# Ex07 Smiley Drawing using HTML5 Canvas
## Date:04/12/2026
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
~~~

<!DOCTYPE html>
<html>
<head>
    <title>Smiley Drawing - Yogesh</title>

    <style>
        body {
            background: linear-gradient(135deg, #89f7fe, #66a6ff);
            font-family: Arial, sans-serif;
            text-align: center;
            padding-top: 40px;
        }

        .container {
            background: white;
            width: 420px;
            margin: auto;
            padding: 25px;
            border-radius: 20px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.2);
        }

        canvas {
            background: #fff8e7;
            border: 3px solid #667eea;
            border-radius: 15px;
        }

        p {
            color: #555;
            font-size: 22px;
            font-weight: bold;
        }
    </style>
</head>

<body>

<div class="container">

    <canvas id="smiley" width="350" height="300"></canvas>

    <p>YOGESH</p>

</div>

<script>

    const canvas = document.getElementById("smiley");
    const ctx = canvas.getContext("2d");

    // Draw Face
    ctx.beginPath();
    ctx.arc(175, 145, 110, 0, Math.PI * 2);
    ctx.fillStyle = "yellow";
    ctx.fill();
    ctx.strokeStyle = "orange";
    ctx.lineWidth = 5;
    ctx.stroke();

    // Left Eye
    ctx.beginPath();
    ctx.arc(135, 115, 12, 0, Math.PI * 2);
    ctx.fillStyle = "black";
    ctx.fill();

    // Right Eye
    ctx.beginPath();
    ctx.arc(215, 115, 12, 0, Math.PI * 2);
    ctx.fill();

    // Nose
    ctx.beginPath();
    ctx.arc(175, 155, 8, 0, Math.PI * 2);
    ctx.fillStyle = "orange";
    ctx.fill();

    // Smiling Mouth
    ctx.beginPath();
    ctx.arc(175, 145, 65, 0.2, Math.PI - 0.2);
    ctx.strokeStyle = "red";
    ctx.lineWidth = 6;
    ctx.stroke();

</script>

</body>
</html>

~~~


## OUTPUT
![alt text](image.png)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
