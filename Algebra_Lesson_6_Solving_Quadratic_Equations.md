# Lesson 6: Solving Quadratic Equations

## What Does It Mean to Solve a Quadratic Equation?

To **solve** a quadratic equation means to find the values of x that make the equation TRUE (equal to zero or some other value).

**Example:** Solve x² - 5x + 6 = 0

This means: "What x-values make this expression equal to zero?"

The solutions are also called **roots**, **zeros**, or **x-intercepts** (where the graph crosses the x-axis).

## Method 1: Solving by Factoring

This is the fastest method when the quadratic can be factored nicely!

**Steps:**
1. Set the equation equal to zero
2. Factor the quadratic expression
3. Use the Zero Product Property
4. Solve for x

### The Zero Product Property

**Key Idea:** If a × b = 0, then either a = 0 OR b = 0 (or both!)

**Example:** If (x - 3)(x + 2) = 0, then either:
- x - 3 = 0 → x = 3, OR
- x + 2 = 0 → x = -2

### Factoring Patterns to Remember

**Pattern 1: x² + bx + c**

Find two numbers that:
- MULTIPLY to give c
- ADD to give b

**Example:** x² + 7x + 12

What two numbers multiply to 12 and add to 7?
→ 3 and 4!

```
x² + 7x + 12 = (x + 3)(x + 4)
```

**Example:** Solve x² + 7x + 12 = 0

```
(x + 3)(x + 4) = 0

x + 3 = 0  OR  x + 4 = 0
x = -3    OR   x = -4
```

**Solutions:** x = -3 or x = -4

**Pattern 2: ax² + bx + c (when a ≠ 1)**

This is trickier! Look for patterns or use grouping.

**Example:** 2x² + 7x + 3

```
2x² + 7x + 3 = (2x + 1)(x + 3)
```

**Pattern 3: Difference of Squares**

**a² - b² = (a + b)(a - b)**

**Examples:**
- x² - 9 = (x + 3)(x - 3)
- x² - 25 = (x + 5)(x - 5)
- 4x² - 49 = (2x + 7)(2x - 7)

**Pattern 4: Perfect Square Trinomials**

**a² + 2ab + b² = (a + b)²**
**a² - 2ab + b² = (a - b)²**

**Examples:**
- x² + 6x + 9 = (x + 3)²
- x² - 10x + 25 = (x - 5)²

### Complete Factoring Example

**Solve:** 3x² - 12 = 0

```
3x² - 12 = 0
3(x² - 4) = 0         (factor out 3)
3(x + 2)(x - 2) = 0   (difference of squares)

x + 2 = 0  OR  x - 2 = 0
x = -2    OR   x = 2
```

**Check:**
- 3(-2)² - 12 = 3(4) - 12 = 0 ✓
- 3(2)² - 12 = 3(4) - 12 = 0 ✓

## Method 2: Completing the Square

This method ALWAYS works, even when factoring doesn't!

**Goal:** Rewrite the equation in the form (x - h)² = k, then take the square root.

**Steps:**
1. Move the constant to the right side
2. If a ≠ 1, divide everything by a
3. Take half of the b coefficient, square it, and add to both sides
4. Factor the left side as a perfect square
5. Take the square root of both sides
6. Solve for x

**Example:** x² + 6x - 7 = 0

```
Step 1: Move constant
x² + 6x = 7

Step 2: Complete the square
Half of 6 is 3, and 3² = 9
x² + 6x + 9 = 7 + 9

Step 3: Factor left side
(x + 3)² = 16

Step 4: Take square root
x + 3 = ±4

Step 5: Solve
x + 3 = 4   OR   x + 3 = -4
x = 1      OR   x = -7
```

**Important:** Remember the ± symbol! Square roots have two values (positive and negative).

**Another Example:** 2x² - 8x + 2 = 0

```
Step 1: Divide by 2
x² - 4x + 1 = 0

Step 2: Move constant
x² - 4x = -1

Step 3: Complete the square
Half of -4 is -2, and (-2)² = 4
x² - 4x + 4 = -1 + 4

Step 4: Factor
(x - 2)² = 3

Step 5: Square root
x - 2 = ±√3

Step 6: Solve
x = 2 + √3  OR  x = 2 - √3
```

## Method 3: The Quadratic Formula

This is the **ULTIMATE** method - it ALWAYS works for any quadratic equation!

**For ax² + bx + c = 0:**

**x = (-b ± √(b² - 4ac)) / (2a)**

**How to use it:**
1. Identify a, b, and c
2. Plug them into the formula
3. Simplify

**Example:** 2x² + 5x - 3 = 0

```
a = 2, b = 5, c = -3

x = (-5 ± √(5² - 4(2)(-3))) / (2(2))
x = (-5 ± √(25 + 24)) / 4
x = (-5 ± √49) / 4
x = (-5 ± 7) / 4

Two solutions:
x = (-5 + 7) / 4 = 2/4 = 0.5
x = (-5 - 7) / 4 = -12/4 = -3
```

**Solutions:** x = 0.5 or x = -3

## The Discriminant

The part under the square root, **b² - 4ac**, is called the **discriminant**.

It tells you HOW MANY solutions you'll get!

**b² - 4ac > 0:** TWO different real solutions
**b² - 4ac = 0:** ONE real solution (repeated root)
**b² - 4ac < 0:** NO real solutions (complex numbers - beyond this course!)

**Example:** x² - 6x + 9 = 0

```
a = 1, b = -6, c = 9
Discriminant = (-6)² - 4(1)(9) = 36 - 36 = 0
```

**One solution!** Let's solve:
```
x = (6 ± √0) / 2 = 6/2 = 3
```

The graph touches the x-axis at exactly one point: x = 3

**Example:** x² + 2x + 5 = 0

```
a = 1, b = 2, c = 5
Discriminant = 2² - 4(1)(5) = 4 - 20 = -16
```

**No real solutions!** The parabola doesn't touch the x-axis.

## Which Method Should You Use?

**Use Factoring when:**
- The equation is easy to factor
- Numbers are small and nice

**Use Completing the Square when:**
- You need exact form with square roots
- Converting to vertex form

**Use Quadratic Formula when:**
- You can't factor easily
- Numbers are messy
- You want a guaranteed method

**General advice:** Try factoring first. If it doesn't work after 30 seconds, use the quadratic formula!

## Real-World Applications

**Example 1: Projectile Motion**

A rocket is launched with height h(t) = -16t² + 64t. When does it hit the ground?

```
-16t² + 64t = 0
-16t(t - 4) = 0

t = 0  OR  t = 4
```

**Answer:** At t = 0 (launch) and t = 4 seconds (landing)

**Example 2: Area Problem**

A rectangular garden has length 3 feet more than its width. The area is 40 square feet. Find the dimensions.

Let w = width, then length = w + 3

```
w(w + 3) = 40
w² + 3w = 40
w² + 3w - 40 = 0
(w + 8)(w - 5) = 0

w = -8  OR  w = 5
```

Width can't be negative, so **w = 5 feet** and **length = 8 feet**.

**Example 3: Profit Maximization**

A company's profit is P(x) = -2x² + 40x - 50. When does profit equal $150?

```
-2x² + 40x - 50 = 150
-2x² + 40x - 200 = 0
-2(x² - 20x + 100) = 0
-2(x - 10)² = 0
x = 10
```

Profit is $150 when selling **10,000 items** (x is in thousands).

## Irrational and Rational Solutions

**Rational Solutions:** Can be written as fractions (like 2, -3, 1/2)
- Usually come from factoring

**Irrational Solutions:** Cannot be written as simple fractions (like √2, 3 + √5)
- Usually come from the quadratic formula
- Involve square roots that don't simplify to whole numbers

**Example:** x² - 2x - 1 = 0

```
x = (2 ± √(4 + 4)) / 2
x = (2 ± √8) / 2
x = (2 ± 2√2) / 2
x = 1 ± √2
```

**Solutions:** x = 1 + √2 ≈ 2.414 or x = 1 - √2 ≈ -0.414

These are irrational!

## Solving by Graphing

You can also solve by finding where the parabola crosses the x-axis!

**For:** x² - 2x - 3 = 0

Graph y = x² - 2x - 3 and find the x-intercepts.

The graph crosses at x = -1 and x = 3!

**Note:** This gives approximate solutions if you're reading from a graph.

## Key Takeaways

✓ Solving means finding x-values that make the equation true
✓ Factoring is fastest when it works - use Zero Product Property
✓ Completing the square rewrites as (x - h)² = k
✓ Quadratic formula always works: x = (-b ± √(b² - 4ac)) / (2a)
✓ The discriminant (b² - 4ac) tells you how many solutions
✓ Solutions can be rational or irrational
✓ Real-world problems often require solving quadratics
✓ Always check your solutions in the original equation!

## Practice Problems

1. Solve by factoring: x² + 5x + 6 = 0

2. Solve by factoring: x² - 9 = 0

3. Solve by completing the square: x² + 8x + 7 = 0

4. Use the quadratic formula: 3x² - 7x + 2 = 0

5. Find the discriminant and predict the number of solutions: x² - 4x + 4 = 0

6. Solve: 2x² - 8 = 0

7. **Challenge:** A ball is thrown upward with h(t) = -16t² + 48t + 64. When is it at ground level (h = 0)?

8. **Word Problem:** The product of two consecutive integers is 72. Find the integers.

**You now have THREE powerful methods to solve any quadratic equation! Practice each one and you'll become a master!** 🎯
