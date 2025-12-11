# Lesson 2: Systems of Linear Equations

## What is a System of Equations?

A **system of equations** is when you have TWO (or more) equations with TWO (or more) variables, and you need to find values that work for BOTH equations at the same time.

**Real-World Example:**
- You buy 2 apples and 3 oranges for $8
- Your friend buys 1 apple and 2 oranges for $5
- How much does each fruit cost?

This is a system! We have two equations:
```
2a + 3o = 8    (a = apple cost, o = orange cost)
1a + 2o = 5
```

## Method 1: Solving by Graphing

Every linear equation makes a line on a graph. The solution to a system is where the lines **intersect** (cross each other).

**Example:**
```
y = x + 1
y = -x + 5
```

If you graph these lines, they cross at the point (2, 3). So x = 2 and y = 3!

**Check:** 
- Does 3 = 2 + 1? Yes! ✓
- Does 3 = -2 + 5? Yes! ✓

**Three Possible Outcomes:**
1. **One solution:** Lines intersect at one point (most common)
2. **No solution:** Lines are parallel (never meet)
3. **Infinite solutions:** Lines are the same (overlap completely)

## Method 2: Solving by Substitution

This method works great when one equation is already solved for a variable!

**Steps:**
1. Solve one equation for one variable
2. Substitute that expression into the other equation
3. Solve for the remaining variable
4. Plug back to find the other variable

**Example:**
```
y = 2x + 1     ... equation 1
x + y = 7      ... equation 2
```

**Solution:**
```
Step 1: Equation 1 is already solved for y!

Step 2: Substitute y = 2x + 1 into equation 2
x + (2x + 1) = 7

Step 3: Solve for x
3x + 1 = 7
3x = 6
x = 2

Step 4: Find y by plugging x = 2 into equation 1
y = 2(2) + 1
y = 4 + 1
y = 5
```

**Answer:** x = 2, y = 5

**Check both equations:**
- y = 2x + 1 → 5 = 2(2) + 1 → 5 = 5 ✓
- x + y = 7 → 2 + 5 = 7 ✓

## Method 3: Solving by Elimination

This method is powerful when neither equation is easy to solve for a variable.

**The Goal:** Add or subtract the equations to eliminate one variable!

**Example:**
```
2x + 3y = 13    ... equation 1
x - 3y = -4     ... equation 2
```

**Solution:**

Notice the 3y and -3y? They'll cancel out if we add the equations!

```
  2x + 3y = 13
+ (x - 3y = -4)
_______________
  3x + 0y = 9
  3x = 9
  x = 3
```

Now find y using either original equation:
```
x - 3y = -4
3 - 3y = -4
-3y = -7
y = 7/3
```

**Answer:** x = 3, y = 7/3

### When Coefficients Don't Line Up

Sometimes we need to multiply one or both equations first!

**Example:**
```
2x + y = 10     ... equation 1
3x + 2y = 16    ... equation 2
```

**Solution:**

Let's eliminate y. Multiply equation 1 by -2:
```
-2(2x + y = 10)  →  -4x - 2y = -20
                     3x + 2y = 16
                    ________________
                     -x + 0y = -4
                     -x = -4
                     x = 4
```

Find y:
```
2(4) + y = 10
8 + y = 10
y = 2
```

**Answer:** x = 4, y = 2

## Systems of Inequalities

With inequalities, we're looking for regions on a graph, not just points!

**Example:**
```
y < 2x + 1
y ≥ -x + 4
```

**How to graph:**
1. Graph each inequality line (dotted for < or >, solid for ≤ or ≥)
2. Shade the region that satisfies each inequality
3. The **overlapping shaded region** is the solution!

**Testing a point:** Pick a point in the overlap (like (1, 3)) and check:
- Is 3 < 2(1) + 1? → Is 3 < 3? No, but points on the edge work for < boundaries
- Is 3 ≥ -1 + 4? → Is 3 ≥ 3? Yes! ✓

## Real-World Applications

**Example 1: Budget Problem**

You're organizing a party. Pizzas cost $15 and sandwiches cost $8. You need at least 10 items and can spend at most $100.

Let p = pizzas, s = sandwiches
```
p + s ≥ 10        (at least 10 items)
15p + 8s ≤ 100    (at most $100)
p ≥ 0, s ≥ 0      (can't have negative food!)
```

**Example 2: Distance Problem**

Two cars leave the same city going opposite directions. One goes 60 mph, the other goes 50 mph. When will they be 330 miles apart?

Let t = time in hours
- Car 1 distance: 60t
- Car 2 distance: 50t
- Total distance: 60t + 50t = 330

```
110t = 330
t = 3 hours
```

## Choosing the Best Method

**Use Substitution when:**
- One equation is already solved for a variable (like y = ...)
- One variable has a coefficient of 1

**Use Elimination when:**
- Variables line up with opposite or equal coefficients
- No equation is easily solved for a variable

**Use Graphing when:**
- You want to visualize the solution
- You're working with inequalities
- Approximate answers are okay

## Key Takeaways

✓ A system has multiple equations that must be true simultaneously
✓ The solution satisfies ALL equations at once
✓ Substitution: Replace a variable with an expression
✓ Elimination: Add/subtract equations to cancel a variable
✓ Always check your solution in BOTH original equations
✓ Systems can have one solution, no solution, or infinite solutions
✓ System of inequalities create shaded regions of solutions

## Practice Problems

Solve these systems using any method:

1. **Substitution:**
   ```
   y = 3x - 2
   x + y = 6
   ```

2. **Elimination:**
   ```
   2x + y = 8
   x - y = 1
   ```

3. **Your Choice:**
   ```
   3x + 2y = 12
   x - y = 1
   ```

4. **Challenge:**
   ```
   4x + 3y = 14
   2x - y = 6
   ```

5. **Word Problem:**
   Adult tickets cost $12, child tickets cost $7. A family buys 5 tickets for $49. How many of each type?

**Remember:** There's always more than one way to solve a system. Choose the method that makes the most sense to you! 🚀
