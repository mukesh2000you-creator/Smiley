# Ex07 Smiley Drawing using HTML5 Canvas
## Date:3/12/26
## Register no:26019585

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
    <title>JavaScript Drawing Application</title>

    <style>
        body {
            text-align: center;
            font-family: Arial;
            background-color: #f5f5f5;
        }

        h1 {
            color: black;
        }

        canvas {
            background-color: white;
            border: 2px solid black;
            margin-top: 20px;
        }

        select, button {
            padding: 10px;
            margin: 10px;
        }
    </style>
</head>

<body>

    <h1>JavaScript Drawing Application</h1>

    <label>Select Shape:</label>

    <select id="shape">
        <option value="line">Line</option>
        <option value="circle">Circle</option>
    </select>

    <button onclick="clearCanvas()">Clear Canvas</button>

    <br>

    <canvas id="myCanvas" width="300" height="300"></canvas>

    <script>

        const canvas = document.getElementById("myCanvas");
        const ctx = canvas.getContext("2d");

        let startX, startY;
        let drawing = false;

        // Draw yellow smiley face
        function drawSmiley() {

            // Face
            ctx.beginPath();
            ctx.arc(150, 150, 100, 0, Math.PI * 2);
            ctx.fillStyle = "yellow";
            ctx.fill();
            ctx.strokeStyle = "black";
            ctx.lineWidth = 4;
            ctx.stroke();

            // Left eye
            ctx.beginPath();
            ctx.arc(115, 120, 8, 0, Math.PI * 2);
            ctx.fillStyle = "black";
            ctx.fill();

            // Right eye
            ctx.beginPath();
            ctx.arc(185, 120, 8, 0, Math.PI * 2);
            ctx.fill();

            // Smiling mouth
            ctx.beginPath();
            ctx.arc(150, 145, 55, 0, Math.PI);
            ctx.lineWidth = 5;
            ctx.stroke();

        }

        // Display smiley face
        drawSmiley();

        // Mouse down event
        canvas.addEventListener("mousedown", function(e) {

            startX = e.offsetX;
            startY = e.offsetY;

            drawing = true;

        });

        // Mouse up event
        canvas.addEventListener("mouseup", function(e) {

            if (!drawing) return;

            let endX = e.offsetX;
            let endY = e.offsetY;

            ctx.beginPath();
            ctx.strokeStyle = "black";
            ctx.lineWidth = 3;

            let selectedShape = document.getElementById("shape").value;

            // Draw Line
            if (selectedShape === "line") {

                ctx.moveTo(startX, startY);
                ctx.lineTo(endX, endY);
                ctx.stroke();

            }

            // Draw Circle
            else if (selectedShape === "circle") {

                let radius = Math.sqrt(
                    Math.pow(endX - startX, 2) +
                    Math.pow(endY - startY, 2)
                );

                ctx.arc(startX, startY, radius, 0, Math.PI * 2);
                ctx.stroke();

            }

            drawing = false;

        });

        // Clear Canvas
        function clearCanvas() {

            ctx.clearRect(0, 0, canvas.width, canvas.height);

        }

    </script>

</body>
</html>
~~~

## OUTPUT
~~~
<img width="1022" height="780" alt="Screenshot 2026-12-30 185842" src="https://github.com/user-attachments/assets/0a1bd877-2942-4204-a9a8-798e6282bf13" />
~~~

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
