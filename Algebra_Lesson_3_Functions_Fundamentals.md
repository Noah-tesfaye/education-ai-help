# Lesson 3: Functions - The Fundamentals

## What is a Function?

A **function** is like a machine that takes an input, does something to it, and gives you an output.

**Think of it like:**
- A vending machine: You put in money (input), press a button, get a snack (output)
- A recipe: You put in ingredients (input), follow steps, get a dish (output)
- Your phone: You type a number (input), it processes, makes a call (output)

**Math Definition:** A function takes an input value, applies a rule, and produces exactly ONE output value.

**Key Rule:** Each input can only give you ONE output (not two different answers!)

## Function Notation

Instead of writing y = 2x + 3, we often write: **f(x) = 2x + 3**

**Reading it:** "f of x equals 2x plus 3"

**What does it mean?**
- f is the name of the function (we can use any letter!)
- x is the input
- 2x + 3 is the rule
- The result is the output

**Example:** If f(x) = 2x + 3, find f(5)

```
f(5) = 2(5) + 3    (replace every x with 5)
f(5) = 10 + 3
f(5) = 13
```

**Translation:** "When the input is 5, the output is 13"

## Multiple Function Names

We can have different functions with different names:

**Examples:**
- f(x) = x + 7
- g(x) = 3x²
- h(t) = -5t + 2    (we can use different letters for input too!)
- C(n) = 12n + 50   (great for real-world contexts!)

## Domain and Range

**Domain:** All possible INPUT values (x-values)
**Range:** All possible OUTPUT values (y-values or f(x)-values)

**Example 1:** f(x) = x + 5

**Domain:** All real numbers (you can add 5 to any number!)
**Range:** All real numbers (you can get any output)

**Example 2:** g(x) = √x (square root of x)

**Domain:** x ≥ 0 (you can't take the square root of negative numbers in basic algebra!)
**Range:** y ≥ 0 (square roots are never negative)

**Example 3:** h(x) = 1/x

**Domain:** x ≠ 0 (you can't divide by zero!)
**Range:** y ≠ 0 (1 divided by any number never equals 0)

### Real-World Domain and Range

**Example:** A movie theater charges $10 per ticket. Let T(n) = 10n where n is the number of tickets.

**Realistic Domain:** Whole numbers ≥ 0 (you can't buy -3 tickets or 2.7 tickets!)
**Realistic Range:** Multiples of 10 (0, 10, 20, 30, ...)

## Evaluating Functions

**Example:** Given f(x) = 3x² - 2x + 1, find f(4)

```
f(4) = 3(4)² - 2(4) + 1
f(4) = 3(16) - 8 + 1
f(4) = 48 - 8 + 1
f(4) = 41
```

**Finding Inputs:** Sometimes they give you the OUTPUT and ask for the INPUT!

**Example:** If f(x) = 2x + 3 and f(x) = 11, find x

```
11 = 2x + 3    (set the function equal to 11)
8 = 2x
x = 4
```

Check: f(4) = 2(4) + 3 = 11 ✓

## The Vertical Line Test

**Question:** How do you know if a graph represents a function?

**Answer:** Use the Vertical Line Test!

**The Rule:** If you can draw a vertical line anywhere on the graph and it touches the graph at MORE than one point, it's NOT a function.

**Why?** Because that would mean one input (x-value) gives multiple outputs (y-values)!

**Examples:**
- **y = x + 2** → Function! ✓ (any vertical line touches once)
- **x² + y² = 25** → NOT a function! ✗ (a circle - some vertical lines touch twice)
- **y = x²** → Function! ✓ (a parabola opening up)

## Types of Functions

### Linear Functions
**Form:** f(x) = mx + b (straight line)
**Example:** f(x) = 2x + 3

### Quadratic Functions
**Form:** f(x) = ax² + bx + c (parabola)
**Example:** f(x) = x² - 4x + 3

### Absolute Value Functions
**Form:** f(x) = |x| (V-shape)
**Example:** f(x) = |x - 2| + 1

### Exponential Functions
**Form:** f(x) = a·bˣ (rapid growth/decay)
**Example:** f(x) = 2ˣ

## Key Features of Graphs

### Intercepts
**Y-intercept:** Where the graph crosses the y-axis (when x = 0)
- Find it: Set x = 0 and solve for y

**X-intercept:** Where the graph crosses the x-axis (when y = 0)
- Find it: Set f(x) = 0 and solve for x

**Example:** f(x) = 2x - 6

**Y-intercept:** f(0) = 2(0) - 6 = -6 → Point: (0, -6)
**X-intercept:** 0 = 2x - 6 → x = 3 → Point: (3, 0)

### Increasing and Decreasing

**Increasing:** As x gets bigger, f(x) gets bigger (graph goes up)
**Decreasing:** As x gets bigger, f(x) gets smaller (graph goes down)

### Maximum and Minimum

**Maximum:** The highest point on the graph
**Minimum:** The lowest point on the graph

**Example:** f(x) = -x² + 4 has a maximum at (0, 4) - the top of the upside-down parabola!

## Average Rate of Change

This tells you how fast the function is changing between two points.

**Formula:** 
```
Average Rate of Change = (f(b) - f(a)) / (b - a)
```

This is the same as finding the slope between two points!

**Example:** For f(x) = x², find the average rate of change from x = 1 to x = 4

```
f(1) = 1² = 1
f(4) = 4² = 16

Rate = (16 - 1) / (4 - 1) = 15/3 = 5
```

**Interpretation:** On average, the function increases by 5 units for each 1-unit increase in x.

## Real-World Function Examples

**Example 1: Phone Plan**

A phone plan costs $30 per month plus $0.10 per text message.

C(t) = 30 + 0.10t

- C(100) = 30 + 0.10(100) = 30 + 10 = $40

**Example 2: Temperature Conversion**

Convert Celsius to Fahrenheit:

F(C) = (9/5)C + 32

- F(0) = 32°F (freezing point!)
- F(100) = 212°F (boiling point!)

**Example 3: Area Function**

Area of a square with side length s:

A(s) = s²

- A(5) = 25 square units

## Key Takeaways

✓ A function assigns exactly one output to each input
✓ f(x) notation: f is the function name, x is the input
✓ Domain = all possible inputs, Range = all possible outputs
✓ Vertical Line Test: If any vertical line hits the graph twice, it's not a function
✓ Evaluate functions by substituting the input value for x
✓ Functions model real-world relationships
✓ Key features: intercepts, increasing/decreasing, max/min
✓ Average rate of change measures how fast a function changes

## Practice Problems

1. If f(x) = 5x - 3, find:
   - f(2)
   - f(-1)
   - f(0)

2. If g(x) = x² + 2x - 1, find g(3)

3. If h(x) = 3x + 7 and h(x) = 22, find x

4. What is the domain and range of f(x) = x² ?

5. Is this a function? {(1,2), (2,3), (3,4), (1,5)}

6. Find the y-intercept of f(x) = 4x - 12

7. For f(x) = 2x + 1, find the average rate of change from x = 0 to x = 3

8. **Word Problem:** A taxi charges $5 plus $2 per mile. Write a function C(m) for the cost based on miles m. Then find C(7).

**Functions are everywhere!** Once you understand them, you'll see them in everyday life. Keep practicing! 📊
