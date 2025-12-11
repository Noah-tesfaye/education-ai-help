# Lesson 5: Introduction to Quadratic Functions

## What is a Quadratic Function?

A **quadratic function** is a function where the highest power of the variable is 2 (squared).

**Standard Form:** f(x) = ax² + bx + c

Where a, b, and c are numbers (and a ≠ 0)

**Examples:**
- f(x) = x²
- f(x) = 2x² + 3x - 5
- f(x) = -x² + 4
- f(x) = 3x² - 6x + 2

**Why are they called "quadratic"?** The word comes from "quadratus" (Latin for square), because the variable is squared!

## The Graph: Parabolas

Quadratic functions make U-shaped (or upside-down U-shaped) curves called **parabolas**.

**Two Types:**

1. **Opens Upward (a > 0):** ∪ shape (like a smile 😊)
   - Example: f(x) = x²
   - Has a MINIMUM point (lowest point)

2. **Opens Downward (a < 0):** ∩ shape (like a frown ☹️)
   - Example: f(x) = -x²
   - Has a MAXIMUM point (highest point)

**Key Rule:** Look at the "a" value!
- If a is positive → parabola opens UP
- If a is negative → parabola opens DOWN

## Key Features of Parabolas

### 1. Vertex

The **vertex** is the turning point - the highest or lowest point on the parabola.

**Vertex Form:** f(x) = a(x - h)² + k

The vertex is at the point **(h, k)**

**Example:** f(x) = (x - 3)² + 2
- Vertex: (3, 2)
- Opens upward (a = 1 is positive)
- Minimum value: 2

**Example:** f(x) = -(x + 1)² + 5 or f(x) = -(x - (-1))² + 5
- Vertex: (-1, 5)
- Opens downward (a = -1 is negative)
- Maximum value: 5

### 2. Axis of Symmetry

The **axis of symmetry** is a vertical line that cuts the parabola perfectly in half.

**Formula:** x = h (the x-coordinate of the vertex)

The parabola is a mirror image on both sides of this line!

**Example:** If vertex is (3, 2), then axis of symmetry is x = 3

### 3. Y-Intercept

Where the graph crosses the y-axis (when x = 0)

**How to find it:** Set x = 0 and calculate

**Example:** f(x) = 2x² + 3x - 5
```
f(0) = 2(0)² + 3(0) - 5
f(0) = -5
```
Y-intercept: (0, -5)

### 4. X-Intercepts (Roots/Zeros)

Where the graph crosses the x-axis (when f(x) = 0)

**A parabola can have:**
- **Two** x-intercepts (crosses x-axis twice)
- **One** x-intercept (touches x-axis at vertex)
- **Zero** x-intercepts (doesn't touch x-axis)

We'll learn how to find these in the next lesson!

## Converting Between Forms

### Standard Form to Vertex Form

**Example:** f(x) = x² - 6x + 11

We'll use a process called "completing the square" (more details in Lesson 6!)

```
f(x) = x² - 6x + 11
f(x) = (x² - 6x + 9) + 11 - 9    (add and subtract 9)
f(x) = (x - 3)² + 2
```

**Vertex:** (3, 2)

### Vertex Form to Standard Form

**Example:** f(x) = 2(x - 4)² + 3

Expand the squared term:
```
f(x) = 2(x - 4)(x - 4) + 3
f(x) = 2(x² - 8x + 16) + 3
f(x) = 2x² - 16x + 32 + 3
f(x) = 2x² - 16x + 35
```

## Finding the Vertex from Standard Form

If you have f(x) = ax² + bx + c, you can find the vertex without converting!

**Vertex x-coordinate:** x = -b/(2a)

Then plug that x-value back in to find the y-coordinate.

**Example:** f(x) = 2x² + 8x + 3

```
a = 2, b = 8, c = 3

x = -8/(2·2) = -8/4 = -2

f(-2) = 2(-2)² + 8(-2) + 3
f(-2) = 2(4) - 16 + 3
f(-2) = 8 - 16 + 3
f(-2) = -5
```

**Vertex:** (-2, -5)

## Comparing Quadratic, Linear, and Exponential Growth

Let's see how they grow differently:

**Linear:** f(x) = 2x
```
x:  0  1  2   3   4   5
f:  0  2  4   6   8  10
```
Constant difference: +2 (steady growth)

**Quadratic:** f(x) = x²
```
x:  0  1  2   3   4    5
f:  0  1  4   9  16   25
```
Increasing differences: +1, +3, +5, +7, +9 (accelerating growth)

**Exponential:** f(x) = 2ˣ
```
x:  0  1  2   3   4    5
f:  1  2  4   8  16   32
```
Constant ratio: ×2 (explosive growth)

**Pattern Recognition:**
- **First differences constant** → Linear
- **Second differences constant** → Quadratic
- **Constant ratio** → Exponential

## Real-World Quadratic Applications

### Example 1: Projectile Motion

When you throw a ball, its height follows a quadratic path!

**Formula:** h(t) = -16t² + 40t + 5

Where:
- h = height in feet
- t = time in seconds
- -16 comes from gravity
- 40 is initial upward velocity
- 5 is initial height

**Find maximum height:**
```
t = -40/(2·(-16)) = -40/(-32) = 1.25 seconds

h(1.25) = -16(1.25)² + 40(1.25) + 5
h(1.25) = -25 + 50 + 5 = 30 feet
```

Maximum height is **30 feet** at **1.25 seconds**.

### Example 2: Area Problems

You have 100 feet of fence to make a rectangular garden. What dimensions give maximum area?

Let x = width, then length = 50 - x (since perimeter = 100)

**Area function:** A(x) = x(50 - x) = -x² + 50x

**Find maximum:**
```
x = -50/(2·(-1)) = 25 feet

Width: 25 feet
Length: 50 - 25 = 25 feet
```

It's a **square** with area = 625 square feet!

### Example 3: Profit Function

A company's profit is P(x) = -2x² + 80x - 300, where x is thousands of items sold.

**Find maximum profit:**
```
x = -80/(2·(-2)) = -80/(-4) = 20

P(20) = -2(20)² + 80(20) - 300
P(20) = -800 + 1600 - 300 = 500
```

Maximum profit is **$500,000** when selling **20,000 items**.

## Domain and Range of Quadratic Functions

**Domain:** Always all real numbers (any x-value works!)

**Range:** Depends on whether it opens up or down

**Opens UP (a > 0):**
- Minimum value at vertex
- Range: y ≥ k (where k is the y-coordinate of vertex)

**Example:** f(x) = (x - 2)² + 3
- Vertex: (2, 3)
- Range: y ≥ 3

**Opens DOWN (a < 0):**
- Maximum value at vertex
- Range: y ≤ k

**Example:** f(x) = -(x + 1)² + 7
- Vertex: (-1, 7)
- Range: y ≤ 7

## Transformations of f(x) = x²

Starting with the parent function f(x) = x², we can transform it:

**Vertical Shift:**
- f(x) = x² + 3 → shifts UP 3 units
- f(x) = x² - 2 → shifts DOWN 2 units

**Horizontal Shift:**
- f(x) = (x - 4)² → shifts RIGHT 4 units
- f(x) = (x + 3)² → shifts LEFT 3 units

**Vertical Stretch/Compression:**
- f(x) = 3x² → narrower (stretched vertically)
- f(x) = 0.5x² → wider (compressed vertically)

**Reflection:**
- f(x) = -x² → flips upside down (reflects over x-axis)

**Combined:**
- f(x) = -2(x - 3)² + 5
  - Reflects over x-axis
  - Stretches by factor of 2
  - Shifts right 3
  - Shifts up 5

## Key Takeaways

✓ Quadratic functions have form f(x) = ax² + bx + c
✓ Graphs are parabolas (U-shaped curves)
✓ If a > 0: opens up (has minimum); if a < 0: opens down (has maximum)
✓ Vertex is the turning point (highest or lowest)
✓ Axis of symmetry: x = h (parabola is symmetric)
✓ Vertex form: f(x) = a(x - h)² + k with vertex at (h, k)
✓ Find vertex from standard form: x = -b/(2a)
✓ Quadratic growth accelerates (second differences are constant)
✓ Real-world uses: projectiles, area optimization, profit models

## Practice Problems

1. For f(x) = x² - 4x + 7, find:
   - Does it open up or down?
   - The vertex
   - The axis of symmetry
   - The y-intercept

2. Write in vertex form: f(x) = (x - 5)² - 3
   - What is the vertex?
   - Does it have a max or min?

3. Find the vertex of f(x) = -3x² + 12x - 5

4. A ball is thrown with h(t) = -16t² + 64t + 3. Find the maximum height.

5. Convert to standard form: f(x) = 2(x + 3)² - 8

6. Does this pattern represent quadratic growth? 
   ```
   x: 0  1  2   3   4
   y: 2  3  6  11  18
   ```

7. Graph f(x) = -(x - 2)² + 4 and identify the vertex and range.

8. **Challenge:** A rectangle's perimeter is 60 cm. Write an area function and find the maximum area.

**Parabolas are beautiful and everywhere - from the path of a basketball to satellite dishes!** 🏀📡
