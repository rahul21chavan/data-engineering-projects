# Data Engineering Projects

Hands-on data engineering notebooks, designed to run in Google Colab.

## Projects

### 1. ETL pipeline using PySpark
[`ETL_Pipeline_using_PySpark.ipynb`](ETL_Pipeline_using_PySpark.ipynb)

Builds an extract-transform-load pipeline on a temperature CSV dataset: create a SparkSession, load the CSV into a DataFrame, clean and transform it, and write the results.

### 2. Document analysis using LLMs
[`Document_Analysis_using_LLMs.ipynb`](Document_Analysis_using_LLMs.ipynb)

Extracts text from a PDF (Google's Terms of Service, in `Dataset/`) with `pdfplumber`, previews it, then uses a language model to summarize and analyze the document.

## Run

Open a notebook in Google Colab or Jupyter, upload the dataset it references, and run the cells in order. Each notebook installs its own dependencies (`pyspark`, `pdfplumber`, and so on).

## Tech stack

Python · PySpark · pdfplumber · LLMs · Jupyter / Colab

## License

[MIT](LICENSE)
