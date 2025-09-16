## Amazon Bestsellers Analysis with PySpark

Analyze Amazon's Top 50 best-selling books (2009–2019) using PySpark. This notebook explores author trends, ratings, reviews, pricing, and the effect of free vs. paid titles.

---

### Table of Contents
- [About the Project](#about-the-project)
- [Features](#features)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

### About the Project
This repository contains a Jupyter notebook that performs exploratory analysis on Amazon bestseller lists from 2009 to 2019. The work is implemented with PySpark to practice distributed data processing patterns on a compact dataset.

The analysis focuses on:
- Which authors dominate the lists and how their books perform.
- How ratings, reviews, and prices vary by genre and year.
- How averages shift when looking at the Top 10, Top 25, and Top 50.
- Differences between free and priced books.

The core logic lives in the notebook `PySpark_Assignment_Feb25_9.ipynb` and operates on a CSV dataset in this repository.

---

### Features
- Author-level aggregates: unique titles, average rating, total reviews, best rank.
- Year and genre aggregates: average rating, average/total reviews, average price.
- Rank-segment analysis: average prices across Top 10, Top 25, Top 50 per year and genre.
- Free vs. priced comparison by year: ratings and total reviews.
- Uses idiomatic PySpark `DataFrame` operations and `pyspark.sql.functions`.

---

### Getting Started
You can run the analysis either in Google Colab or locally.

#### Option A: Google Colab (recommended for quick start)
1. Upload this repository (or open it via Git) in Colab.
2. Open `PySpark_Assignment_Feb25_9.ipynb`.
3. Ensure the CSV path points to the dataset (see Configuration). The notebook already includes Colab-friendly Spark setup.
4. Run cells in order.

#### Option B: Local (Python + PySpark)
Prerequisites:
- Python 3.9+
- Java 8 (for Spark)
- PySpark 3.3.x (or compatible)
- Jupyter Notebook/Lab

Install dependencies:
```bash
python -m venv .venv && .venv\Scripts\activate  # Windows PowerShell
pip install pyspark==3.3.0 findspark jupyter
```

Launch Jupyter and open the notebook:
```bash
jupyter notebook
```

Place the dataset CSV in the project root and update the path in the notebook before loading the DataFrame.

Minimal example for setting the CSV path in a local run:
```python
CsvPath = "./AmazonBooks-1.csv"  # adjust if you renamed or moved the file
BooksDF = spark.read.option("header", True).option("inferSchema", True).csv(CsvPath)
```

For Colab, you may prefer a path like:
```python
CsvPath = "/content/AmazonBooks.csv"  # or mount Drive and reference its path
```

---

### Configuration
- Dataset file: `AmazonBooks-1.csv` (rename as needed). Make sure the notebook variable `CsvPath` points to the correct file.
- Spark version: the notebook was authored against Spark 3.3.x. Other close versions may work, but matching versions reduce friction.
- Java: Spark requires a compatible Java runtime (Java 8 is commonly used). On Colab, the notebook installs and configures it for you.
- Environment variables (local, optional):
  - `JAVA_HOME` pointing to your Java 8 installation
  - `SPARK_HOME` if using a standalone Spark installation

If you install PySpark via pip, you typically do not need to set `SPARK_HOME`.

---

### Roadmap
- Package core transformations into reusable Python modules (beyond the notebook).
- Add visualizations for key metrics (ratings, reviews, price trends).
- Parameterize rank cutoffs and year ranges.
- Add Spark SQL equivalents for comparison.
- Provide a simple CLI to run the analyses and export CSV/Parquet outputs.
- Optional Docker setup for a fully reproducible environment.

---

### Contributing
Contributions are welcome.
- Open an issue to discuss a change or improvement.
- Fork the repo and create a feature branch.
- Keep changes focused and documented in the notebook or code comments where helpful.
- Submit a pull request with a clear description and rationale.

---

### License
This project is licensed under the MIT License. See the `LICENSE` file if present, or feel free to add one.

---

### Acknowledgements
- Dataset: Amazon Bestsellers (2009–2019).
- Technologies: PySpark, Jupyter/Colab.
- Inspiration: classroom exercises on distributed data processing and analytical pipelines.
