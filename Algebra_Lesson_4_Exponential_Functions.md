# Lesson 4: Introduction to Exponential Functions

## What Makes Exponential Functions Special?

Remember linear functions like f(x) = 2x + 3? They grow by ADDING the same amount each time.

**Exponential functions** are different - they grow by MULTIPLYING by the same amount each time!

**Real-Life Examples:**
- 📱 Viral social media posts (shares double each hour)
- 🦠 Bacteria growth (population doubles every 20 minutes)
- 💰 Compound interest (money grows by a percentage)
- ☢️ Radioactive decay (amount halves over time)

## The Form of Exponential Functions

**Standard Form:** f(x) = a · bˣ

Where:
- **a** = initial value (starting amount when x = 0)
- **b** = growth/decay factor (the base)
- **x** = the exponent (usually represents time)

**Example:** f(x) = 3 · 2ˣ

- Initial value: 3
- Growth factor: 2 (doubles each time)

Let's see what happens:
```
f(0) = 3 · 2⁰ = 3 · 1 = 3
f(1) = 3 · 2¹ = 3 · 2 = 6
f(2) = 3 · 2² = 3 · 4 = 12
f(3) = 3 · 2³ = 3 · 8 = 24
f(4) = 3 · 2⁴ = 3 · 16 = 48
```

Notice: 3 → 6 → 12 → 24 → 48 (multiplying by 2 each time!)

## Growth vs. Decay

**Growth (b > 1):** The function gets bigger
**Decay (0 < b < 1):** The function gets smaller

**Example 1: Growth**
f(x) = 5 · 3ˣ

Growth factor is 3 → function triples each time

**Example 2: Decay**
g(x) = 100 · (0.5)ˣ

Decay factor is 0.5 → function halves each time
```
g(0) = 100
g(1) = 50
g(2) = 25
g(3) = 12.5
```

## Comparing Linear vs. Exponential Growth

**Linear Function:** y = 2x + 3
```
x: 0  1  2   3   4
y: 3  5  7   9  11
```
Difference: +2, +2, +2, +2 (constant addition)

**Exponential Function:** y = 3 · 2ˣ
```
x: 0  1   2   3   4
y: 3  6  12  24  48
```
Ratio: ×2, ×2, ×2, ×2 (constant multiplication)

**Key Difference:**
- Linear: Equal DIFFERENCES (constant rate)
- Exponential: Equal RATIOS (constant factor)

## Writing Exponential Functions from Situations

**Example 1: Bacteria Growth**

A bacteria population starts at 200 and doubles every hour.

**Identify the parts:**
- Initial value (a) = 200
- Growth factor (b) = 2
- x = hours

**Function:** P(x) = 200 · 2ˣ

**After 5 hours:** P(5) = 200 · 2⁵ = 200 · 32 = 6,400 bacteria

**Example 2: Depreciation**

A car worth $25,000 loses 15% of its value each year.

**Identify the parts:**
- Initial value (a) = 25,000
- Decay factor (b) = 0.85 (keeps 85% of value each year)
- x = years

**Function:** V(x) = 25,000 · (0.85)ˣ

**After 3 years:** V(3) = 25,000 · (0.85)³ ≈ 25,000 · 0.614 ≈ $15,350

## Finding the Growth/Decay Factor

**Given a percentage increase:**
Growth factor = 1 + (percentage as decimal)

**Examples:**
- 25% increase → factor = 1 + 0.25 = 1.25
- 8% increase → factor = 1 + 0.08 = 1.08
- 150% increase → factor = 1 + 1.50 = 2.50

**Given a percentage decrease:**
Decay factor = 1 - (percentage as decimal)

**Examples:**
- 20% decrease → factor = 1 - 0.20 = 0.80
- 5% decrease → factor = 1 - 0.05 = 0.95
- 50% decrease → factor = 1 - 0.50 = 0.50

## Graphing Exponential Functions

**Key Features of f(x) = a · bˣ:**

1. **Y-intercept:** Always at (0, a) because any number to the power of 0 is 1

2. **Horizontal Asymptote:** The graph gets closer and closer to y = 0 but never touches it

3. **Shape:**
   - If b > 1: Curves upward (growth) - shaped like ⟋
   - If 0 < b < 1: Curves downward (decay) - shaped like ⟍

4. **Domain:** All real numbers
   **Range:** y > 0 (if a > 0)

**Example:** f(x) = 2ˣ

Key points:
```
(-2, 0.25)
(-1, 0.5)
(0, 1)
(1, 2)
(2, 4)
(3, 8)
```

The graph shoots up FAST as x increases!

## Solving Simple Exponential Equations

**Type 1: When you can make the bases match**

**Example:** 2ˣ = 16

```
2ˣ = 16
2ˣ = 2⁴    (rewrite 16 as a power of 2)
x = 4      (if bases are equal, exponents are equal!)
```

**More Examples:**
- 3ˣ = 9 → 3ˣ = 3² → x = 2
- 5ˣ = 125 → 5ˣ = 5³ → x = 3
- 10ˣ = 1000 → 10ˣ = 10³ → x = 3

**Type 2: With coefficients**

**Example:** 3 · 2ˣ = 24

```
3 · 2ˣ = 24
2ˣ = 8       (divide both sides by 3)
2ˣ = 2³      (rewrite 8 as a power of 2)
x = 3
```

## Compound Interest Formula

This is one of the most important exponential functions!

**Formula:** A = P(1 + r)ᵗ

Where:
- **A** = final amount
- **P** = principal (starting amount)
- **r** = interest rate (as a decimal)
- **t** = time (usually in years)

**Example:**

You invest $1,000 at 5% annual interest for 10 years.

```
P = 1000
r = 0.05
t = 10

A = 1000(1 + 0.05)¹⁰
A = 1000(1.05)¹⁰
A = 1000(1.629...)
A ≈ $1,629
```

You earned $629 in interest!

## Real-World Applications

**Example 1: Social Media**

A video has 500 views and triples every day. How many views after 4 days?

V(d) = 500 · 3ᵈ
V(4) = 500 · 3⁴ = 500 · 81 = 40,500 views

**Example 2: Medicine**

A medication has a half-life of 4 hours. If you take 200mg, how much remains after 12 hours?

Since 12 ÷ 4 = 3 half-lives:
200 → 100 → 50 → 25 mg

Or use: M(t) = 200 · (0.5)^(t/4)
M(12) = 200 · (0.5)³ = 200 · 0.125 = 25 mg

**Example 3: Population Growth**

A town of 10,000 grows by 2% each year. Population after 5 years?

P(t) = 10,000 · (1.02)⁵
P(5) = 10,000 · 1.104 ≈ 11,040 people

## Identifying Exponential Patterns

**Given a table, check the ratio:**

```
x:  0    1    2    3    4
y: 100  150  225  337.5  506.25
```

Check ratios:
- 150 ÷ 100 = 1.5
- 225 ÷ 150 = 1.5
- 337.5 ÷ 225 = 1.5

**Constant ratio = Exponential!** → y = 100 · (1.5)ˣ

## Key Takeaways

✓ Exponential functions have the form f(x) = a · bˣ
✓ They grow/decay by multiplying by a constant factor
✓ b > 1 means growth, 0 < b < 1 means decay
✓ Linear functions have equal differences; exponential functions have equal ratios
✓ Exponential growth starts slow but increases VERY fast
✓ To find the factor: add 1 to growth % or subtract decay % from 1
✓ Graphs have a horizontal asymptote at y = 0
✓ Compound interest is a key application
✓ To solve, try to make the bases match

## Practice Problems

1. Evaluate: f(x) = 5 · 2ˣ when x = 4

2. A population of 800 grows by 10% each year. Write the function and find the population after 3 years.

3. Is this data linear or exponential? Why?
   ```
   x: 0  1   2   3
   y: 4  12  36  108
   ```

4. Solve: 3ˣ = 27

5. A car worth $20,000 depreciates 12% per year. What's it worth after 5 years?

6. Bacteria start at 50 and double every 30 minutes. How many after 2 hours?

7. Graph: f(x) = 3 · (0.5)ˣ (Is this growth or decay?)

8. You invest $500 at 6% annual interest for 8 years. How much do you have?

**Exponential functions show up everywhere in real life. Master them and you'll understand how things grow and shrink in the world around you!** 🚀📈
