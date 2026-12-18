# 🐢 Class 6 Python Turtle: Draw with Code

[← Home](?file=home.md) · [Open Python Studio](https://pythonstudio.technikh.com/)

**Be the director of a drawing turtle!** Give it instructions to move, turn, and draw. You will learn commands, angles, loops, and variables while making your own pictures.

## Load a Turtle Example from the IDE

1. Open **[Python Studio](https://pythonstudio.technikh.com/)** and click **Practice** above the code editor. Close the startup quiz first if it is covering the editor.
2. In **Topic**, choose **Turtle: Class 6 Math**.
3. Choose **Square: perimeter** from the example list. Leave the difficulty filters on **All** or **Beginner**.
4. Scroll down in the Practice dialog and click **Load into Editor**. The example code now appears in the editor.

## Select the Runtime in Phone Preview

1. Find the phone preview beside or below the editor. Use **Student view** if you want the phone layout.
2. Open the runtime menu at the top of the phone preview; its default is **Pyodide**.
3. Select **Skulpt (Turtle)**.
4. Press the green **Run** button in the phone preview. Look at the square in the turtle area and the printed perimeter in **App Output**.

Use **Run** for these lessons. Automated practice verification and line stepping require Pyodide and do not support Turtle drawing.

## Predict, Change, and Run Again

1. In the loaded square code, find `side_cm = 5`. Run it once to see the starting square.
2. Before changing it, predict: what will the perimeter be when the side is 4 cm? Will the square be bigger or smaller?
3. Change that line to `side_cm = 4`.
4. Press **Run** again in phone preview.
5. Compare the drawing and printed answer with your prediction: the square is smaller and the perimeter is **16 cm**.
6. Try another side length and repeat. Each Run starts a new drawing.

To try another built-in lesson, open **Practice**, select another example under **Turtle: Class 6 Math**, and click **Load into Editor**. Check that the phone runtime is still **Skulpt (Turtle)** before running.

Phone share links preserve the runtime choice. In a fullscreen phone preview, return to the full app to edit the code. Runtime assets need a connection on first load; execution happens in your browser.

## Read the Commands

| Command | Meaning |
| --- | --- |
| `import turtle` | Load the drawing tools. |
| `turtle.Screen()` | Set up the drawing area. |
| `turtle.Turtle()` | Create a drawing pen, initially facing right. |
| `pen.forward(100)` | Move 100 pixels in the current direction. |
| `pen.backward(50)` | Move backward without changing direction. |
| `pen.left(90)` / `pen.right(90)` | Turn by an angle in degrees. |
| `pen.penup()` / `pen.pendown()` | Move without drawing / start drawing again. |
| `pen.goto(x, y)` | Move to a position; the centre is `(0, 0)`, positive x is right, positive y is up. |
| `pen.color("blue")` | Choose a colour. |
| `pen.pensize(5)` | Set the line or border width to 5 pixels. |
| `pen.pencolor("blue")` | Set the line or border colour to blue. |
| `pen.fillcolor("red")` | Set the colour used to fill a shape to red. |
| `pen.begin_fill()` | Start recording the outline of a shape to fill. |
| `pen.end_fill()` | Finish the outline and fill the shape with the chosen fill colour. |
| `pen.dot(8, "red")` | Draw a dot. |
| `pen.write("0")` | Write a label at the pen position. |
| `pen.write("Welcome", font=("Arial", 28, "bold italic"))` | Write text in Arial, size 28, with bold and italic styling. |
| `pen.speed(0)` | Draw at the fastest turtle speed. |
| `print(...)` | Show a calculation in text output. |

Pixels are screen distances, not centimetres. We choose a scale to represent mathematical lengths. Smaller phone screens may clip large drawings; reduce the scale or side length. Each example starts a new drawing when Run is pressed. These scripts do not need `turtle.done()` in this IDE.

## More Examples to Copy and Explore

Copy **one complete example at a time** into the editor, replacing the previous code. Select **Skulpt (Turtle)** and press **Run** in phone preview. Lines beginning with `#` are comments for people to read.

## Activity 1: Draw the Letter L

**Predict:** Where will the turtle go after turning left?

```python
import turtle

pen = turtle.Turtle()
pen.color("blue")
pen.pensize(3)

pen.left(90)
pen.forward(100)
pen.backward(100)
pen.right(90)
pen.forward(70)
```

**What happens:** The turtle draws up, returns along the same line, and then draws right to make an L.

**Try it:** Make the upright line 150 units tall. Remember to change both `100` values so the turtle returns to the corner.

## Activity 2: Draw a Square with a Loop

A square has four equal sides and four quarter-turns. A **loop** repeats instructions so we do not have to type them four times.

```python
import turtle

pen = turtle.Turtle()
pen.color("purple")
pen.pensize(3)

for side in range(4):
    pen.forward(100)
    pen.right(90)
```

`range(4)` repeats the two indented instructions **four times**. `side` takes a new value each time through the loop.

**Try it:** Change `100` to `60`. Does the number of sides change? What happens if you repeat only three times?

## Activity 3: Draw a Rectangle

The repeating group has one long side, one short side, and two turns. Repeat it twice to complete the rectangle.

```python
import turtle

pen = turtle.Turtle()
pen.color("green")
pen.pensize(3)

for pair in range(2):
    pen.forward(150)
    pen.right(90)
    pen.forward(80)
    pen.right(90)
```

**Try it:** Make both side lengths equal. Which shape do you get? Calculate the rectangle's perimeter using `2 × (length + width)`.

## Activity 4: Choose Your Polygon

A **variable** is a name that stores a value. Change `sides` to choose a different regular polygon, a shape with equal sides and equal angles.

```python
import turtle

pen = turtle.Turtle()
pen.color("red")
pen.pensize(3)

sides = 3
length = 100
turn = 360 / sides

for side in range(sides):
    pen.forward(length)
    pen.left(turn)
```

| Set `sides` to | Shape | Turn at each corner |
| --- | --- | --- |
| 3 | Equilateral triangle | 120° |
| 4 | Square | 90° |
| 5 | Regular pentagon | 72° |
| 6 | Regular hexagon | 60° |

**Math connection:** The turtle turns through a full **360°** around the shape. Its turn is the outside turning angle, not the inside angle of the polygon.

**Try it:** Draw a hexagon with side length `60`. Keep `sides` a whole number of at least 3.

## Activity 5: Draw a Staircase

```python
import turtle

pen = turtle.Turtle()
pen.color("blue")
pen.pensize(3)

# Move to a starting point without drawing.
pen.penup()
pen.goto(-150, -100)
pen.pendown()

for step in range(5):
    pen.left(90)
    pen.forward(30)
    pen.right(90)
    pen.forward(30)
```

**Try it:** Make seven steps, or change both `30` values to `20`. Why does the turtle face right again after each step?

## Activity 6: Make a Colourful Spiral

Each line gets a little longer. A small change to the turn creates a twisting pattern.

```python
import turtle

pen = turtle.Turtle()
pen.speed(0)
pen.pensize(2)

colours = ["red", "blue", "green", "purple"]

for line in range(40):
    pen.color(colours[line % 4])
    pen.forward(5 + line * 3)
    pen.right(91)
```

`line` counts from 0 to 39. `% 4` gives remainders 0, 1, 2, 3 repeatedly, letting us cycle through the four colours. `speed(0)` draws at the fastest speed.

**Try it:** Compare turns of `90`, `91`, and `95` degrees. Which pattern do you like best?

## Your Own Drawing Challenge

Choose one idea and plan the moves on paper first:

- A house using a square and a triangular roof.
- Two separate shapes using `penup()` and `pendown()` to move between them.
- A robot face made from squares and rectangles.
- A pattern of your own using a loop and at least two colours.

Explain your drawing to a friend: **Which instructions repeat? What does each variable control?**

## Fix Common Problems

| Problem | What to check |
| --- | --- |
| `IndentationError` | Put four spaces before every instruction inside a loop. |
| `SyntaxError` near a loop | End the `for` line with a colon `:` and check brackets and quotes. |
| `NameError` | Check spelling and capital letters. Use `pen` consistently after creating it. |
| Shape goes off the drawing area | Reduce the forward distances, number of steps, or spiral repetitions. |
| Turtle or graphics are unavailable | Select **Skulpt (Turtle)** in the phone runtime menu, then press **Run**. Check your connection if runtime assets have not loaded. |
| Old drawing remains visible | Press **Run** in phone preview to start a new drawing with the current code. |

## Quick Check

1. Which command moves without drawing?
2. How many times does `range(4)` repeat a loop?
3. Why does a square use a 90° turn?
4. What turning angle would a regular octagon need? Try `360 / 8`.
5. Which number would you change to make your staircase taller?

[← Back to Home](?file=home.md) · [Start Drawing in Python Studio](https://pythonstudio.technikh.com/)
