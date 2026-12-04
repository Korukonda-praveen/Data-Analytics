# Census Income Dataset --- EDA & Data Cleaning

## Project Overview

This project explores and cleans the **Census Income (Adult) dataset**
using Python. The notebook covers exploratory data analysis (EDA),
filtering, descriptive statistics, missing-value handling, duplicate
detection, outlier analysis, and automated profiling reports.

## Objectives

-   Understand the dataset's structure, columns, and data types.
-   Explore records using filters and descriptive statistics.
-   Identify inconsistent entries and missing values.
-   Clean selected missing values and remove duplicate records.
-   Detect potential outliers in numerical data.
-   Generate automated EDA reports.

## Dataset

The notebook expects a CSV file named **`Adult Data.csv`**. It currently
reads the file from:

``` python
/content/Adult Data.csv
```

Place the dataset at that location when using Google Colab, or update
the file path in the notebook to match your environment.

The notebook assigns these 15 column names:

`age`, `workclass`, `final_weight`, `education`, `education_num`,
`marital_status`, `occupation`, `relationship`, `race`, `gender`,
`capital_gain`, `capital_loss`, `hours_per_week`, `native_country`,
`income`.

## Notebook Contents

### Phase 1 --- Understanding the Dataset (EDA-1)

-   Load and inspect the first and last records.
-   Check dataset dimensions, column names, and data types.
-   Separate categorical and numerical columns.
-   Inspect inconsistent values, unexpected entries, and formatting
    issues.

### Phase 2 --- Indexing, Filtering & Statistical Analysis (EDA-2 & EDA-3)

-   Filter individuals older than 50.
-   Select records with Bachelors or Masters education.
-   Filter people working more than 40 hours per week with income above
    50K.
-   Calculate averages and descriptive statistics for selected numerical
    columns.

### Phase 3 --- Missing Values & Data Cleaning (EDA-4)

-   Count missing values and calculate their percentages.
-   Review columns with substantial missing data.
-   Handle missing values in `workclass` and `occupation` using a
    constant.
-   Impute missing values in `age` and `hours_per_week` using a mean or
    median.
-   Apply forward filling, backward filling, or interpolation where
    appropriate.
-   Identify and remove duplicate records, then verify the result.

### Phase 4 --- Duplicate Detection & Outlier Analysis (EDA-5 & EDA-6)

-   Detect potential outliers in `age` using the Interquartile Range
    (IQR) method.
-   Generate automated exploratory reports using AutoViz, Sweetviz, and
    ydata-profiling.

> The notebook's outlier-detection example currently applies the IQR
> method to `age`. The automated profiling cells also use the `income`
> column as the dependent variable in AutoViz.

## Tools & Libraries

-   Python
-   Jupyter Notebook / Google Colab
-   Pandas
-   NumPy
-   AutoViz
-   Sweetviz
-   ydata-profiling

## Getting Started

1.  Open `EDA_Project_1.ipynb` in Jupyter Notebook or Google Colab.
2.  Upload or place `Adult Data.csv` at the path expected by the
    notebook, or edit the CSV paths in the cells.
3.  Run the notebook cells in order.
4.  If prompted, install the reporting libraries in the notebook. The
    notebook includes installation commands for AutoViz, Sweetviz, and
    ydata-profiling.

## Notes

-   The notebook includes Google Colab-style file paths and
    package-installation cells; adjust these if running locally.
-   Automated report generation may require additional package
    installation and a compatible runtime.
-   Review the notebook's outputs to see the results produced for the
    dataset.

## Project Files

-   `EDA_Project_1.ipynb` --- notebook containing the analysis and
    cleaning tasks.
-   `Adult Data.csv` --- input dataset required to run the notebook (not
    included here unless provided separately).
