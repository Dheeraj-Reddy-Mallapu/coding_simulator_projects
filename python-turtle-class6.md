# 🐢 Class 6 Python Turtle: Draw with Code

[← Home](?file=home.md) · [Open Python Studio](https://pythonstudio.technikh.com/)

**Be the director of a drawing turtle!** Give it instructions to move, turn, and draw. You will learn commands, angles, loops, and variables while making your own pictures.

## Get Started

1. Open **[Python Studio](https://pythonstudio.technikh.com/)**.
2. Copy **one complete example at a time** into the code editor, replacing the previous example.
3. Run the code and look at the drawing output. If a Turtle mode or graphics view is offered, use it for these activities.
4. Predict what a change will do, change one number or colour, and run again.

These examples use Python's `turtle` module. If the site reports that Turtle or graphics are unavailable, ask your teacher to help open a Turtle-capable environment.

## Meet Your Drawing Commands

| Command | Meaning |
| --- | --- |
| `import turtle` | Makes Turtle drawing tools available. |
| `pen = turtle.Turtle()` | Creates a turtle named `pen`. |
| `pen.forward(100)` | Moves forward 100 drawing units, often called pixels. |
| `pen.right(90)` | Turns clockwise by 90 degrees, a quarter-turn. |
| `pen.left(90)` | Turns anticlockwise by 90 degrees. |
| `pen.color("blue")` | Changes the pen colour. |
| `pen.penup()` | Moves without drawing. |
| `pen.pendown()` | Starts drawing again. |
| `turtle.done()` | Finishes the setup and keeps the drawing window open in desktop Python. |

The turtle starts facing right. A turn changes its direction; it does not move it forward. Lines beginning with `#` are comments for people to read.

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

turtle.done()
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

turtle.done()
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

turtle.done()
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

turtle.done()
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

turtle.done()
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

turtle.done()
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
| `IndentationError` | Put four spaces before every instruction inside a loop. Keep `turtle.done()` outside the loop. |
| `SyntaxError` near a loop | End the `for` line with a colon `:` and check brackets and quotes. |
| `NameError` | Check spelling and capital letters. Use `pen` consistently after creating it. |
| Shape goes off the drawing area | Reduce the forward distances, number of steps, or spiral repetitions. |
| Turtle or graphics are unavailable | Ask your teacher to check the site's graphics support or help you use another Turtle-capable environment. |
| Old drawing remains visible | Clear or reset the drawing output before running the next complete example. |

## Quick Check

1. Which command moves without drawing?
2. How many times does `range(4)` repeat a loop?
3. Why does a square use a 90° turn?
4. What turning angle would a regular octagon need? Try `360 / 8`.
5. Which number would you change to make your staircase taller?

[← Back to Home](?file=home.md) · [Start Drawing in Python Studio](https://pythonstudio.technikh.com/)
