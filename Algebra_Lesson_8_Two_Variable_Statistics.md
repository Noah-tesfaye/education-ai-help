# Lesson 8: Two-Variable Statistics

## Introduction to Two-Variable Data

**One-variable statistics:** Studies ONE characteristic (like heights of students)

**Two-variable statistics:** Studies the RELATIONSHIP between TWO characteristics

**Examples:**
- Height vs. Shoe Size
- Study Time vs. Test Score
- Age vs. Income
- Temperature vs. Ice Cream Sales

**Key Question:** Do these two variables have a relationship? If one changes, does the other tend to change too?

## Bivariate Data

**Bivariate data** = data with TWO variables for each observation

**Example:** Recording both height and weight for each student

| Student | Height (inches) | Weight (lbs) |
|---------|----------------|--------------|
| Alex    | 65             | 130          |
| Blake   | 68             | 145          |
| Casey   | 62             | 120          |
| Drew    | 70             | 160          |

Each row is an observation; each column is a variable.

## Scatter Plots

The best way to visualize bivariate data!

**How to make one:**
1. One variable on x-axis (usually the independent/explanatory variable)
2. Other variable on y-axis (usually the dependent/response variable)
3. Plot each observation as a point

**Example:** Study Time (hours) vs. Test Score

```
Test Score
   100 |              •
    90 |         • •
    80 |      •
    70 |   •
       |_________________
         0  1  2  3  4  5
              Study Time (hours)
```

**Pattern:** As study time increases, test scores tend to increase!

## Types of Associations

### Direction

**Positive Association:** As x increases, y tends to increase
- Example: Height and Weight
- Pattern: Points slope upward from left to right

**Negative Association:** As x increases, y tends to decrease
- Example: Car Age and Value
- Pattern: Points slope downward from left to right

**No Association:** No clear pattern
- Example: Shoe Size and Test Score
- Pattern: Points scattered randomly

### Form

**Linear:** Points roughly follow a straight line
**Nonlinear:** Points follow a curve
**No Form:** No clear pattern

### Strength

**Strong:** Points are close to the pattern line
**Moderate:** Points show the pattern but with some scatter
**Weak:** Pattern is barely visible
**None:** No pattern at all

## Describing Scatter Plots

Use **direction, form, and strength**!

**Example 1:** "There is a **strong, positive, linear** association between study time and test scores."

**Example 2:** "There is a **weak, negative, linear** association between outdoor temperature and hot chocolate sales."

**Example 3:** "There is **no association** between hair length and math ability."

## Outliers in Scatter Plots

An **outlier** is a point that doesn't fit the overall pattern.

**Example:** Most students who study 3 hours score around 85-90, but one student who studied 3 hours scored 45. That point is an outlier!

**Important:** Outliers can affect our analysis, so we need to identify them!

## Correlation

**Correlation** measures the strength and direction of a linear relationship.

**Correlation Coefficient (r):**
- Range: -1 ≤ r ≤ 1
- **r = 1:** Perfect positive correlation
- **r = -1:** Perfect negative correlation
- **r = 0:** No linear correlation
- **r close to 1 or -1:** Strong correlation
- **r close to 0:** Weak correlation

**Interpreting r:**
- **r > 0.7 or r < -0.7:** Strong
- **0.3 < r < 0.7 or -0.7 < r < -0.3:** Moderate
- **-0.3 < r < 0.3:** Weak

**Example:**
- Height vs. Weight: r ≈ 0.85 (strong positive)
- Car Age vs. Value: r ≈ -0.92 (strong negative)
- Shoe Size vs. GPA: r ≈ 0.05 (no correlation)

**Important:** Correlation only measures LINEAR relationships!

## Line of Best Fit (Trend Line)

A line that best represents the overall pattern in a scatter plot.

**Purpose:** Make predictions based on the data

**Properties:**
- Goes through the middle of the points
- Minimizes the total distance to all points
- Has about the same number of points above and below

**You'll typically use technology (calculator/computer) to find this!**

**Example:** For study time vs. test scores, the line might be:

**ŷ = 15x + 55**

Where:
- ŷ = predicted test score
- x = study hours
- 15 = slope (each additional hour adds 15 points)
- 55 = y-intercept (score with 0 hours of study)

**Making Predictions:**

How much would a student who studies 4 hours be expected to score?

```
ŷ = 15(4) + 55 = 60 + 55 = 115
```

Wait... 115 is impossible! This shows the limitation of extrapolation (predicting beyond the data range).

## Interpolation vs. Extrapolation

**Interpolation:** Predicting WITHIN the range of your data
- More reliable!
- Example: If data goes from 1-5 hours, predicting for 3 hours

**Extrapolation:** Predicting BEYOND the range of your data
- Less reliable!
- Example: If data goes from 1-5 hours, predicting for 10 hours

**Rule:** Be cautious with extrapolation - relationships may not continue!

## Residuals

A **residual** is the difference between the actual y-value and the predicted y-value.

**Formula:** Residual = Actual - Predicted = y - ŷ

**Example:**

A student studied 3 hours and scored 82.
The line predicts: ŷ = 15(3) + 55 = 100

Residual = 82 - 100 = -18

**Interpretation:** The actual score was 18 points BELOW the prediction.

**Residual Plot:**

Plot residuals vs. x-values to check if a linear model is appropriate!

**Good pattern:** Random scatter around zero (linear model is good!)
**Bad pattern:** Clear curve or pattern (linear model is NOT appropriate)

```
Residual
   20 |    •     •
    0 | • •   •   •  •
  -20 |   •       •
      |_______________
         x values
```

Random scatter = good!

## Assessing Model Fit

### Method 1: Correlation Coefficient (r)

Closer to ±1 means better fit!

### Method 2: Coefficient of Determination (r²)

**r² = percentage of variation in y explained by x**

**Example:** If r = 0.9, then r² = 0.81

**Interpretation:** "81% of the variation in test scores can be explained by study time."

### Method 3: Residual Plot

Random scatter means good fit!

### Method 4: Visual Inspection

Do the points cluster closely around the line?

## Correlation vs. Causation

**CRITICAL CONCEPT:**

**Correlation DOES NOT imply causation!**

Just because two variables are related doesn't mean one CAUSES the other!

**Example 1:** Ice cream sales and drowning deaths are correlated.
- Does ice cream cause drowning? NO!
- **Confounding variable:** Hot weather causes both!

**Example 2:** Number of firefighters and amount of fire damage are positively correlated.
- Do firefighters cause damage? NO!
- **Confounding variable:** Larger fires require more firefighters AND cause more damage!

**Example 3:** Students who eat breakfast tend to have better test scores.
- Does breakfast cause better scores? MAYBE!
- But it could be that well-organized students do both (eat breakfast AND study)

**Three Possible Explanations for Correlation:**

1. **X causes Y**
2. **Y causes X**
3. **A third variable (confounding variable) causes both**

**To prove causation, you need a controlled experiment, not just correlation!**

## Categorical Two-Variable Data: Two-Way Tables

When BOTH variables are categorical, use a **two-way table**!

**Example:** Survey of 100 students about gender and favorite subject

|            | Math | Science | English | Total |
|------------|------|---------|---------|-------|
| **Male**   | 18   | 22      | 10      | 50    |
| **Female** | 12   | 18      | 20      | 50    |
| **Total**  | 30   | 40      | 30      | 100   |

### Finding Associations

**Joint Frequency:** Count in a specific cell
- Example: 18 males prefer math

**Marginal Frequency:** Row or column total
- Example: 50 total males

**Relative Frequency:** Proportion or percentage
- Example: 18/100 = 18% of all students are males who prefer math

### Conditional Relative Frequency

**Key question:** Given one condition, what's the distribution of the other variable?

**Example:** Among males, what percentage prefer math?

```
P(Math | Male) = 18/50 = 36%
```

**Example:** Among females, what percentage prefer math?

```
P(Math | Female) = 12/50 = 24%
```

**Interpretation:** A higher percentage of males prefer math than females (36% vs. 24%), suggesting an association!

**If there's no association:** The conditional frequencies would be equal.

## Real-World Applications

**Example 1: Business Analysis**

A store tracks customer age vs. purchase amount to:
- Target marketing to age groups
- Predict sales based on demographics
- Optimize product placement

**Example 2: Medical Research**

Doctors study hours of exercise vs. blood pressure to:
- Recommend exercise amounts
- Understand health relationships
- Develop treatment plans

**Example 3: Education**

Schools analyze homework completion vs. test scores to:
- Adjust homework policies
- Identify at-risk students
- Demonstrate the importance of homework

## Key Takeaways

✓ Two-variable statistics studies relationships between two characteristics
✓ Scatter plots visualize bivariate data
✓ Describe associations by direction, form, and strength
✓ Correlation coefficient (r) measures linear relationship strength (-1 to 1)
✓ Line of best fit models the relationship: y = mx + b
✓ Interpolation (within data) is reliable; extrapolation (beyond data) is risky
✓ Residuals show prediction errors; residual plots assess model fit
✓ r² tells percentage of variation explained
✓ Correlation ≠ Causation (confounding variables!)
✓ Two-way tables organize categorical bivariate data
✓ Use conditional relative frequencies to find associations

## Practice Problems

1. Describe this association: As car speed increases, travel time decreases.

2. Which correlation is strongest: r = 0.3, r = -0.8, or r = 0.7?

3. If ŷ = 5x + 20 and a point has x = 3 and y = 40, what is the residual?

4. True or False: "Countries with more ice cream shops have higher crime rates, so ice cream shops cause crime."

5. **Two-Way Table:**
   |          | Cat | Dog | Total |
   |----------|-----|-----|-------|
   | **Kids** | 15  | 25  | 40    |
   | **Adults** | 30 | 30 | 60   |
   | **Total** | 45 | 55 | 100  |
   
   - What percentage of kids prefer cats?
   - What percentage of adults prefer cats?
   - Is there an association between age group and pet preference?

6. A line of best fit is ŷ = -3x + 100. What does the slope mean?

7. If r² = 0.64, what percentage of variation is explained?

8. **Challenge:** Create a scatter plot scenario where there's a strong correlation but no causation (explain the confounding variable).

**Understanding relationships between variables is one of the most powerful tools in statistics! Always think critically about what the data really shows!** 📈🔍
