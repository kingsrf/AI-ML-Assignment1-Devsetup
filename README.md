# AI/ML Assignment 1: Dev Env Setup

**Author:** King Sambonge

The project involves setting up a Python development environment for machine learning and performing an Exploratory Data Analysis on the Iris flower dataset.

---

## Environment & Library Versions

The analysis was performed using the following environment:

* **Python:** 3.11.5
* **pandas:** 2.1.1
* **scikit-learn:** 1.3.1
* **seaborn:** 0.13.0
* **matplotlib:** 3.8.0

---

## Summary of Findings

The Exploratory Data Analysis of the Iris dataset revealed several key insights:

1.  **Clear Species Separation:** The features of the Iris flowers, particularly the petal dimensions (`petal length` and `petal width`), show strong potential for separating the three species.

2.  **Setosa is Highly Distinct:** The `Iris-setosa` species is easily distinguishable from the other two (`versicolor` and `virginica`). It has significantly smaller petal lengths and widths, forming a tight, separate cluster in the scatter plot.

3.  **Versicolor and Virginica Overlap:** While `Iris-versicolor` and `Iris-virginica` are also quite separable, there is a small region of overlap in their feature measurements. Virginica flowers generally have the largest petals.

4.  **Feature Correlation:** Petal length and petal width are highly correlated. As one increases, the other tends to increase as well. This strong relationship is a powerful feature for classification models.

The box plot clearly shows that petal length alone is a very effective feature for distinguishing setosa from the others. The scatter plot further confirms that combining petal length and width provides excellent visual separation for all three classes.