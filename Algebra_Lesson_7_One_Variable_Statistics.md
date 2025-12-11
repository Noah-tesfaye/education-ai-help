# Lesson 7: One-Variable Statistics

## What is Statistics?

**Statistics** is the science of collecting, organizing, analyzing, and interpreting data to help us understand the world!

**Why do we care?**
- Make informed decisions
- Identify trends and patterns
- Predict future outcomes
- Compare groups
- Test hypotheses

**Real Examples:**
- 📊 Test scores in your class
- 🏀 Basketball player statistics
- 🌡️ Daily temperatures over a month
- 💰 Sales data for a business

## Statistical vs. Non-Statistical Questions

**Statistical Question:** Can be answered by collecting data that varies

**Non-Statistical Question:** Has a single, definitive answer

**Examples:**

| Statistical ✓ | Non-Statistical ✗ |
|--------------|------------------|
| How tall are students in our class? | How tall is John? |
| What's the typical temperature in July? | What's the temperature right now? |
| How many hours do teens sleep? | How many hours did you sleep last night? |
| What are ages of people at the mall? | How old are you? |

**Key difference:** Statistical questions expect VARIABILITY in answers!

## Types of Data

### Numerical (Quantitative) Data

Data that are **numbers** with mathematical meaning

**Two Types:**

**1. Discrete:** Counted values (whole numbers)
- Number of siblings: 0, 1, 2, 3...
- Number of cars in a parking lot
- Test score (if counting points)

**2. Continuous:** Measured values (any decimal)
- Height: 5.2 ft, 5.75 ft, 6.1 ft
- Weight: 145.3 lbs
- Time: 3.42 seconds

### Categorical (Qualitative) Data

Data that are **categories or labels**

**Examples:**
- Favorite color: red, blue, green
- Type of pet: dog, cat, bird, fish
- Shirt size: S, M, L, XL
- Grade level: 9th, 10th, 11th, 12th

**Key:** You can't do mathematical operations on categorical data (you can't "add" red + blue!)

## Measures of Center

These tell us the "typical" or "average" value.

### Mean (Average)

Add all values and divide by how many values.

**Formula:** Mean = (Sum of all values) / (Number of values)

**Example:** Test scores: 85, 90, 78, 92, 85

```
Mean = (85 + 90 + 78 + 92 + 85) / 5
Mean = 430 / 5 = 86
```

**Pros:** Uses all data values
**Cons:** Affected by outliers (extreme values)

### Median

The **middle value** when data is arranged in order.

**Steps:**
1. Put values in order from smallest to largest
2. Find the middle value
   - If odd number of values: middle one
   - If even number of values: average of the two middle ones

**Example 1:** 78, 85, 85, 90, 92

Middle value is **85** (3rd out of 5)

**Example 2:** 12, 15, 18, 20, 22, 30

Two middle values: 18 and 20
Median = (18 + 20) / 2 = **19**

**Pros:** Not affected by outliers
**Cons:** Doesn't use all data values

### Mode

The value that appears **most often**.

**Example 1:** 5, 7, 7, 8, 9, 7, 10
Mode = **7** (appears 3 times)

**Example 2:** 2, 4, 6, 8, 10
**No mode** (all appear once)

**Example 3:** 1, 2, 2, 3, 4, 4, 5
**Bimodal:** modes are **2 and 4** (both appear twice)

**Uses:** Good for categorical data (like "most common favorite color")

### Which Measure to Use?

**Use Mean when:**
- Data is symmetric (no outliers)
- You want to use all values
- Doing further calculations

**Use Median when:**
- Data has outliers
- Data is skewed
- Want the "typical" middle value

**Use Mode when:**
- Data is categorical
- Want to know the most common value
- Data has clear peaks

## Measures of Spread (Variability)

These tell us how "spread out" the data is.

### Range

**Range = Maximum - Minimum**

**Example:** Test scores: 65, 78, 82, 90, 95

```
Range = 95 - 65 = 30
```

**Meaning:** Scores vary by up to 30 points.

**Limitation:** Only uses two values (can be affected by one outlier)

### Interquartile Range (IQR)

The range of the **middle 50%** of data.

**Steps:**
1. Find the median (Q2)
2. Find the median of the lower half (Q1)
3. Find the median of the upper half (Q3)
4. IQR = Q3 - Q1

**Example:** 4, 7, 8, 11, 13, 15, 18, 21, 24

```
Q2 (median) = 13

Lower half: 4, 7, 8, 11
Q1 = (7 + 8) / 2 = 7.5

Upper half: 15, 18, 21, 24
Q3 = (18 + 21) / 2 = 19.5

IQR = 19.5 - 7.5 = 12
```

**Meaning:** The middle 50% of values span 12 units.

**Advantage:** Not affected by outliers!

### Standard Deviation

Measures the **average distance** from the mean.

**Large standard deviation:** Data is spread out
**Small standard deviation:** Data is clustered together

**You'll typically use a calculator for this!**

**Example:** 
- Set 1: {10, 10, 10, 10, 10} → Standard deviation ≈ 0 (no variation!)
- Set 2: {2, 6, 10, 14, 18} → Standard deviation ≈ 5.66 (spread out)

## Data Displays

### Dot Plot

Shows each data value as a dot above a number line.

**Example:** Quiz scores: 7, 8, 8, 9, 9, 9, 10, 10

```
        •
      • • •
    • • • • •
   • • • • • •
  ___________
  7 8 9 10
```

**Good for:** Small datasets, seeing individual values

### Histogram

Groups data into intervals (bins) and shows frequency with bars.

**Example:** Test scores

```
Frequency
  6 |     ▓▓▓
  4 |   ▓▓▓ ▓▓▓
  2 | ▓▓▓ ▓▓▓ ▓▓▓ ▓▓▓
  0 |_______________
     60-69 70-79 80-89 90-100
```

**Good for:** Large datasets, seeing overall shape

### Box Plot (Box-and-Whisker)

Shows the five-number summary: Min, Q1, Median, Q3, Max

**Example:**

```
    |-----[====|====]-----|
    20    35   50   65    85

Min=20  Q1=35  Med=50  Q3=65  Max=85
```

**Good for:** Comparing multiple datasets, identifying outliers

## Describing Distributions

### Shape

**Symmetric:** Mirror image on both sides
**Skewed Right:** Long tail on the right (mean > median)
**Skewed Left:** Long tail on the left (mean < median)

### Center

Use mean, median, or mode to describe the typical value.

### Spread

Use range, IQR, or standard deviation to describe variability.

### Outliers

Values that are unusually far from the rest of the data.

**Rule:** A value is an outlier if it's:
- Below Q1 - 1.5(IQR), OR
- Above Q3 + 1.5(IQR)

**Example:** Q1 = 10, Q3 = 20, IQR = 10

```
Lower boundary: 10 - 1.5(10) = -5
Upper boundary: 20 + 1.5(10) = 35
```

Any value below -5 or above 35 is an outlier.

## Real-World Applications

**Example 1: Class Test Analysis**

Scores: 65, 72, 78, 80, 82, 82, 85, 88, 90, 95

```
Mean = 817 / 10 = 81.7
Median = (82 + 82) / 2 = 82
Mode = 82
Range = 95 - 65 = 30
```

**Description:** "The class averaged 81.7, with a typical score around 82. Scores ranged from 65 to 95."

**Example 2: Employee Salaries**

Salaries: $30k, $32k, $35k, $38k, $40k, $150k

```
Mean = $54.2k (pulled up by $150k outlier!)
Median = $36.5k (more representative!)
```

**Best measure:** Median, because of the outlier!

**Example 3: Weather Data**

Daily highs in July: Analyzing temperature distribution
- Calculate mean temperature
- Identify hottest/coolest days (outliers)
- Compare to previous years

## Key Takeaways

✓ Statistical questions expect variable answers
✓ Numerical data: counts or measures (discrete or continuous)
✓ Categorical data: labels or categories
✓ Mean: average of all values (affected by outliers)
✓ Median: middle value (resistant to outliers)
✓ Mode: most common value
✓ Range: max - min (measure of spread)
✓ IQR: range of middle 50% (resistant to outliers)
✓ Use appropriate displays: dot plots, histograms, box plots
✓ Describe distributions by shape, center, spread, and outliers

## Practice Problems

1. Is this a statistical question? "What are the heights of players on the basketball team?"

2. Classify as numerical or categorical:
   - a) Number of pets: __________
   - b) Favorite sport: __________
   - c) Daily temperature: __________

3. Find mean, median, and mode: 12, 15, 15, 18, 20, 22, 28

4. Which measure of center is best for: 2, 3, 4, 4, 5, 5, 100?

5. Find the range and IQR: 10, 15, 18, 22, 25, 30, 35

6. **Dataset:** 5, 7, 8, 9, 12, 15, 18, 20, 35
   - Find Q1, Q2 (median), Q3
   - Calculate IQR
   - Is 35 an outlier?

7. Create a dot plot for: 3, 3, 4, 5, 5, 5, 6, 7

8. **Real-World:** A store records daily customers: 45, 52, 48, 50, 55, 51, 200 (sale day!). Should they use mean or median to report typical daily customers?

**Statistics helps us make sense of data and make informed decisions! Understanding variability is key!** 📊
