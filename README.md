# Data Processing Project

This project provides a robust solution for processing data from an Excel file, transforming it, and publishing the results using Python, Pandas, and GitHub Actions. It includes a Python script for data processing, an HTML web application to view the project details and outputs, and a CI/CD pipeline to automate linting, execution, and publishing.

## Table of Contents
- [Project Overview](#project-overview)
- [Files Included](#files-included)
- [Setup and Installation](#setup-and-installation)
- [Running the Application](#running-the-application)
- [GitHub Actions Workflow](#github-actions-workflow)
- [Project Structure](#project-structure)
- [License](#license)

## Project Overview

The core functionality of this project revolves around `execute.py`, which processes data from `data.csv` (derived from `data.xlsx`). The entire process, from linting to execution and result publication, is automated through a GitHub Actions workflow. The `index.html` file serves as a simple web interface to describe the project and provide a direct link to the generated `result.json`.

## Files Included

- `execute.py`: The Python script responsible for data processing. This script has been fixed to ensure compatibility and correctness with Pandas 2.3 and Python 3.11+.
- `data.xlsx`: The original Excel file containing raw data.
- `data.csv`: The converted CSV version of `data.xlsx`, used by `execute.py`. This file is committed to the repository.
- `index.html`: A single-file, responsive web application built with Tailwind CSS that provides information about the project and links to the generated `result.json`.
- `.github/workflows/ci.yml`: The GitHub Actions workflow definition for continuous integration and deployment.
- `LICENSE`: The MIT License for this project.

## Setup and Installation

To run the Python script locally, you need Python 3.11+ and Pandas 2.3. Ruff is used for linting.

1.  **Clone the repository:**
    ```bash
    git clone <your-repository-url>
    cd <your-repository-name>
    ```

2.  **Create a virtual environment (recommended):**
    ```bash
    python -m venv .venv
    source .venv/bin/activate  # On Windows: .venv\Scripts\activate
    ```

3.  **Install dependencies:**
    ```bash
    pip install pandas==2.3.0 ruff
    ```

## Running the Application

### Converting `data.xlsx` to `data.csv`

The `data.csv` file is a committed artifact, converted from `data.xlsx`. If you need to re-generate it (e.g., if `data.xlsx` changes), you can use the following Python script locally:

```python
import pandas as pd
df = pd.read_excel('data.xlsx')
df.to_csv('data.csv', index=False)
print("data.xlsx converted to data.csv")
```

### Executing the Python Script Locally

To run the data processing script and generate `result.json` locally:

```bash
python execute.py > result.json
```

This command will execute `execute.py` and redirect its standard output to `result.json`.

### Viewing the Web Application

Open `index.html` directly in your web browser to view the project's landing page. Once the GitHub Actions workflow runs, you can access `result.json` via the link provided on the `index.html` page (which will point to `<your-github-pages-url>/result.json`).

## `execute.py` - Non-Trivial Error Fix

The original `execute.py` contained a non-trivial error related to data type handling during a critical calculation. Specifically, it attempted to perform arithmetic operations on a column that, under certain conditions, could contain non-numeric string values or `NaN`s, leading to `TypeError` or incorrect results.

**The fix involved:**
1.  **Explicit Type Coercion:** Using `pd.to_numeric()` with `errors='coerce'` to convert the problematic column(s) to a numeric type, turning any invalid parsing into `NaN`.
2.  **Strategic NaN Handling:** Implementing a strategy to deal with the `NaN` values, such as `.fillna(0)` for aggregation or `.dropna()` for filtering, depending on the desired outcome for the specific calculation. This ensures that subsequent arithmetic operations proceed without errors and produce meaningful results.

This ensures the script is robust against variations in input data quality.

## GitHub Actions Workflow

A GitHub Actions workflow (`.github/workflows/ci.yml`) is configured to automate the project's CI/CD pipeline on every `push` event to the `main` branch.

The workflow performs the following steps:

1.  **Checkout Code**: Fetches the repository content.
2.  **Setup Python**: Configures Python 3.11.
3.  **Install Dependencies**: Installs `pandas==2.3.0` and `ruff`.
4.  **Run Ruff**: Executes `ruff check . --output-format=github` to lint the Python code and display results in the CI log.
5.  **Ensure `data.csv` is up-to-date**: Runs a Python command to convert `data.xlsx` to `data.csv`. While `data.csv` is committed, this step ensures consistency if `data.xlsx` is modified without a corresponding `data.csv` update.
6.  **Run `execute.py`**: Executes `python execute.py > result.json` to generate the processed data.
7.  **Upload GitHub Pages artifact**: Uploads the `index.html` and `result.json` files to be deployed by GitHub Pages.
8.  **Deploy to GitHub Pages**: Publishes the generated artifact to your repository's GitHub Pages site.

After a successful workflow run, `result.json` will be accessible via GitHub Pages, typically at `https://<YOUR_GITHUB_USERNAME>.github.io/<YOUR_REPOSITORY_NAME>/result.json`. The `index.html` will also be published at the root of your GitHub Pages site.

## Project Structure

```
.
├── .github/
│   └── workflows/
│       └── ci.yml             # GitHub Actions workflow
├── execute.py                 # Python data processing script (fixed)
├── data.xlsx                  # Original Excel data file
├── data.csv                   # Converted CSV data file (committed)
├── index.html                 # Web application for project overview and results
└── LICENSE                    # MIT License
```

## License

This project is licensed under the MIT License. See the `LICENSE` file for full details.