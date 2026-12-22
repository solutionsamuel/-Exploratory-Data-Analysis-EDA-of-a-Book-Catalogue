# Exploratory Data Analysis (EDA) of a Book Catalogue

## Project Overview

This project performs an Exploratory Data Analysis (EDA) of a web-scraped book catalogue using Python in a Jupyter Notebook. The analysis examines book prices, ratings, rating categories, and stock availability. It also applies an independent-samples Welch's t-test to investigate whether the average prices of highly rated books differ from those of lower-rated books.

The notebook is designed as a practical beginner-level data analytics project. It demonstrates how to load a dataset, inspect its structure, assess basic data quality, calculate descriptive statistics, answer business questions, conduct a statistical test, and identify potential price outliers.

## Project Objectives

The main objectives are to:

1. Load and inspect the scraped book catalogue.
2. Understand the dataset's dimensions, columns, and data types.
3. check for missing values and duplicate records.
4. Generate descriptive statistics for numerical columns.
5. Answer practical questions about book prices, ratings, and availability.
6. Test whether average prices differ between highly rated and lower-rated books.
7. Identify potential price outliers using the Interquartile Range (IQR) method.
8. Translate analytical results into meaningful business observations.

## Dataset

The notebook reads a CSV file named:

```text
CodeAlpha_Web_Scraping.csv
```

The dataset contains **1,000 records and 5 columns** in the version analysed in the notebook.

| Column | Description | 
|---|---|
| `Title` | Name or title of the book. |
| `Price` | Listed price of the book, stored as a numeric value. |
| `Rating` | Numerical customer rating, on a scale from 1 to 5. |
| `Rating_Category` | Text category corresponding to the rating (One, Two, Three, Four, or Five). |
| `Availability` | Availability status displayed for the book, such as `In stock`. |

### Dataset profile observed in the notebook

- Rows: 1,000
- Columns: 5
- Data types: 1 floating-point column, 1 integer column, and 3 text columns
- Missing values: 0 in each of the five columns
- Exact duplicate rows: 0
- Price range: 10.00 to 59.99

The figures above describe the dataset output saved in the notebook. If you replace the CSV with a different version, the results may change.

## Tools and Libraries

The project uses:

- **Python** – programming language used for the analysis.
- **Jupyter Notebook** – interactive environment for running code and documenting findings.
- **Pandas** – loading, inspecting, filtering, grouping, and summarising tabular data.
- **NumPy** – numerical computing support.
- **SciPy (`scipy.stats`)** – performing the independent-samples statistical test.
- **Beautiful Soup (`bs4`)** – imported in the notebook for HTML parsing; it is not used in the EDA calculations shown.

## Project Structure

Keep the notebook and its CSV input file in the same folder unless you update the file path in the notebook.

```text
Book-EDA-Project/
│
├── Exploratory_Data_Analysis.ipynb
├── CodeAlpha_Web_Scraping.csv
└── README.md
```

- `Exploratory_Data_Analysis.ipynb` – notebook containing the analysis and explanations.
- `CodeAlpha_Web_Scraping.csv` – input dataset required by the notebook.
- `README.md` – project documentation.

> **Important:** The CSV file is a separate input. It is not embedded in the notebook. Make sure it is available at the path used in the `pd.read_csv()` statement.

## Installation and Setup

### 1. Install Python

Install Python 3 if it is not already available. You can download it from [python.org](https://www.python.org/).

### 2. Install Jupyter Notebook

Open Command Prompt or a terminal and run:

```bash
pip install notebook
```

### 3. Install the required libraries

```bash
pip install pandas numpy scipy beautifulsoup4
```

### 4. Place the project files together

Place `Exploratory_Data_Analysis.ipynb` and `CodeAlpha_Web_Scraping.csv` in the same project folder.

### 5. Launch Jupyter Notebook

From the project folder, run:

```bash
jupyter notebook
```

Open `Exploratory_Data_Analysis.ipynb` in the browser.

### 6. Run the notebook

Run the cells from top to bottom using **Run All** or execute each cell individually with **Shift + Enter**.

If the CSV file is stored in another folder, update the path in this line:

```python
books_df = pd.read_csv("CodeAlpha_Web_Scraping.csv")
```

## Analysis Workflow

The notebook follows this sequence:

### 1. Import libraries

Imports Pandas, NumPy, Beautiful Soup, and SciPy's statistics module.

### 2. Load the dataset

Uses `pd.read_csv()` to read the CSV file into a Pandas DataFrame named `books_df`.

### 3. Preview the records

Uses `head()` and `head(10)` to inspect the first records and confirm that the data has loaded.

### 4. Check the dataset dimensions

Uses `shape` to determine the number of rows and columns.

### 5. Inspect the dataset structure

Uses `info()` to review column names, non-null counts, data types, and memory usage.

### 6. Check missing values

Uses:

```python
books_df.isnull().sum()
```

This returns the number of missing values in each column. The saved notebook output shows no missing values in the five columns.

### 7. Check duplicate records

Uses:

```python
books_df.duplicated().sum()
```

This checks for completely duplicated rows. The saved output reports zero exact duplicate rows.

**Data-quality note:** The notebook section titled “Check duplicate of Book Title” repeats the full-row duplicate check. It does not specifically test whether the `Title` column contains duplicate titles. To check titles alone, use:

```python
books_df["Title"].duplicated().sum()
```

### 8. Generate descriptive statistics

Uses:

```python
books_df.describe()
```

This summarises numerical columns, including count, mean, standard deviation, minimum, quartiles, and maximum.

### 9. Answer business questions

The notebook answers six questions:

1. What is the average book price?
2. What is the most expensive book?
3. What is the cheapest book?
4. Which rating category has the highest number of books?
5. How many books are available?
6. Which rating category has the highest average price?

### 10. Perform hypothesis testing

The notebook compares the prices of two groups:

- **Highly rated books:** books with a rating of 4 or 5.
- **Lower-rated books:** books with a rating below 4 (ratings 1, 2, or 3).

It uses Welch's independent-samples t-test:

```python
stats.ttest_ind(
    high_rated,
    lower_rated,
    equal_var=False
)
```

The test uses a 0.05 significance level.

Hypotheses:

- **Null hypothesis (H0):** The average prices of highly rated and lower-rated books are equal.
- **Alternative hypothesis (H1):** The average prices of the two groups are different.

Decision rule:

- If the p-value is below 0.05, reject H0.
- If the p-value is 0.05 or greater, fail to reject H0.

### 11. Identify potential price outliers

The notebook uses the Interquartile Range (IQR) method:

- IQR = Q3 − Q1
- Lower limit = Q1 − 1.5 × IQR
- Upper limit = Q3 + 1.5 × IQR

Prices below the lower limit or above the upper limit are flagged as potential outliers. An outlier is an observation that is unusual relative to the rest of the data; it is not automatically a data-entry error.

## Key Findings from the Saved Notebook Output

The following results are taken from the notebook's saved outputs:

| Analysis | Result |
|---|---:|
| Number of books | 1,000 |
| Average book price | 35.07 |
| Highest listed price | 59.99 |
| Lowest listed price | 10.00 |
| Books marked “In stock” | 1,000 |
| Exact duplicate rows | 0 |
| Missing values | 0 |
| Potential price outliers identified by IQR | 0 |

### Rating category distribution

| Rating category | Number of books |
|---|---:|
| One | 226 |
| Two | 196 |
| Three | 203 |
| Four | 179 |
| Five | 196 |

The **One** rating category has the largest number of books in the dataset.

### Average price by rating category

| Rating category | Average price |
|---|---:|
| Four | 36.09 |
| Five | 35.37 |
| Two | 34.81 |
| Three | 34.69 |
| One | 34.56 |

The Four rating category has the highest average price in the saved output. This descriptive comparison does not, by itself, show that ratings cause prices to be higher.

### Hypothesis test result

- Test statistic: approximately **1.0793**
- p-value: approximately **0.2808**
- Significance level: **0.05**
- Decision: **Fail to reject the null hypothesis.**

Because the p-value is greater than 0.05, the test does not provide sufficient statistical evidence of a difference in average prices between the highly rated and lower-rated groups.

This does not prove that the group averages are exactly equal. It means that the analysis did not find a statistically significant difference at the selected significance level.

## Business Interpretation

From a book retailer's perspective, the analysis can support an initial understanding of the catalogue:

- The average listed price provides a simple reference point for pricing reviews.
- The rating distribution shows how books are spread across the available rating categories.
- Comparing average prices by rating category can help the retailer explore whether price patterns vary with customer ratings.
- Availability information can help identify which catalogue items are currently marked as in stock.
- Outlier screening can help flag unusually priced books for further review.

The hypothesis test found insufficient evidence of a difference in average prices between the two rating groups. Therefore, the retailer should not assume that highly rated books are generally more expensive based on this test.

These findings are descriptive of the supplied dataset. They do not establish customer demand, sales performance, profitability, or a causal relationship between price and rating because those variables are not included in the analysed data.

## Recommendations and Possible Improvements

The current notebook provides a useful foundation. The following improvements could extend the analysis:

1. **Check duplicate titles separately:** Add a title-specific duplicate check rather than repeating the full-row duplicate check.
2. **Validate the data:** Confirm that prices are positive, ratings fall within the expected 1–5 range, and availability values use consistent labels.
3. **Explore price distributions:** Add histograms and box plots to make the spread and shape of book prices easier to understand.
4. **Visualise ratings:** Add a bar chart showing the number of books in each rating category.
5. **Compare groups visually:** Use a box plot to compare prices for highly rated and lower-rated books.
6. **Review availability categories:** Check all unique availability labels rather than only searching for the phrase `In stock`.
7. **Document currency:** Confirm and state the currency represented by `Price`; the notebook does not specify it.
8. **Improve statistical reporting:** Report the group sample sizes, group means, confidence interval, and an effect-size measure alongside the p-value.
9. **Extend the business analysis:** If sales, quantity sold, discount, or customer-review counts become available, investigate demand and commercial performance as well.

## Limitations

- The analysis uses only the five columns available in the supplied CSV.
- The notebook does not identify the currency for the `Price` column.
- All 1,000 records are marked “In stock” in the saved output, so the availability question does not distinguish between in-stock and out-of-stock books in this dataset version.
- The duplicate-title section currently checks duplicate rows, not duplicate values in `Title`.
- The t-test compares average prices between rating groups; it does not establish causation.
- The saved notebook does not include visualisations, sales data, or profitability measures.
- Results may change if the source website or CSV dataset is updated.

## Conclusion

This project demonstrates a practical Python EDA workflow using a web-scraped book catalogue. It covers data loading, structural inspection, missing-value and duplicate checks, descriptive statistics, business questions, hypothesis testing, and IQR-based outlier detection.

The saved analysis reports 1,000 books, an average price of 35.07, no missing values, no exact duplicate rows, and no potential price outliers under the IQR rule. The Welch's t-test returns a p-value of approximately 0.2808, so the analysis fails to reject the null hypothesis at the 5% significance level.

The notebook provides a foundation for further work in data cleaning, visual analytics, statistical analysis, and business reporting.

##  Project Information

- **Project:** Exploratory Data Analysis (EDA) of a Book Catalogue
- **Environment:** Jupyter Notebook
- **Language:** Python

## Author

**Emmanuel Samuel**  
Python | Data Analytics | Exploratory Data Analysis (EDA) of a Book Catalogue

- **GitHub:** [https://bit.ly/3Yq4kiR]
- **LinkedIn:** [www.linkedin.com/in/samsolutionanalyst]



