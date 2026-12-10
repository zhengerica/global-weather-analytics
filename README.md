# Global Weather Analytics

An end-to-end cloud-based data pipeline that collects, processes, analyzes, and visualizes weather observations across 20 cities in 18 countries using AWS, Python, and Plotly.

## Interactive Dashboard

[Explore Global Weather Analytics](https://zhengerica.github.io/global-weather-analytics/)

The dashboard includes three interactive visualizations:

- Global Weather Map
- Global City Temperature Rankings
- Hourly Average Temperature Variation

## Repository Structure

- `aws/` — AWS implementation scripts and SQL queries
- `data/` — Processed CSV datasets
- `notebook/` — Jupyter notebooks for data visualization
- `docs/` — Dashboard HTML and CSS files

## Prerequisites

- AWS Academy Learner Lab or AWS account
- OpenWeatherMap API key
- Python 3.11 or later
- Jupyter Notebook or Visual Studio Code
- Git and GitHub

## Deployment Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/zhengerica/global-weather-analytics.git
cd global-weather-analytics
pip install pandas numpy plotly notebook
```

### 2. Configure Amazon S3

Create an S3 bucket in `us-east-1` with the following prefixes:

- `raw/`
- `curated/`
- `query-results/`

Enable Block Public Access and SSE-S3 encryption. Update the bucket references in the implementation scripts accordingly.

### 3. Deploy AWS Lambda

Create a Lambda function with the following settings:

- Function name: `weather-data-ingestion`
- Runtime: Python 3.12
- Memory: 256 MB
- Execution role: LabRole

Upload the ingestion script and configure the following environment variables:

- `OPENWEATHER_API_KEY`
- `S3_BUCKET_NAME`

Manually test the function and verify that JSON files appear in the raw S3 prefix.

### 4. Configure Amazon EventBridge

Create a scheduled rule named `weather-ingestion-schedule` targeting the Lambda function.

Schedule expression:

```
rate(15 minutes)
```

This automatically collects weather observations every 15 minutes.

### 5. Configure AWS Glue

Create an ETL job using the transformation script with the following settings:

- Job name: `weather-data-transformation`
- Glue version: 4.0
- Language: PySpark
- Execution role: LabRole
- Worker type: G.1X
- Number of workers: 2
- Timeout: 10 minutes
- Maximum concurrency: 1
- Job bookmarks: Disabled

Configure a scheduled trigger:

```
cron(0 0/3 * * ? *)
```

The job cleans, standardizes, deduplicates, and transforms raw JSON records into date-partitioned, Snappy-compressed Parquet files.

### 6. Configure the Glue Data Catalog

Create a database named `weather_analytics` and a crawler named `weather-curated-crawler`.

Configure the crawler to target the curated S3 prefix using LabRole. Run the crawler to register the `curated` table.

Rerun the crawler when new partitions require registration.

### 7. Configure Amazon Athena

Set the query result location to:

```
s3://YOUR-BUCKET-NAME/query-results/
```

Execute the analytical SQL queries to retrieve:

- Latest weather observations by city
- Global city temperature rankings
- Hourly average weather observations

Download the results as CSV files and place them in the `data/` directory.

### 8. Generate the Visualizations

Open and execute the Jupyter notebooks in the `notebook/` directory:

- `interactivemap.ipynb`
- `globalcity.ipynb`
- `weathervariation.ipynb`

Ensure the CSV filenames match the notebook references and review the visualizations.

### 9. Deploy to GitHub Pages

Navigate to the GitHub repository and select:

**Settings > Pages > Build and deployment**

Configure the following:

- Source: Deploy from a branch
- Branch: `main`
- Folder: `/docs`

Save the configuration to publish the dashboard.

## Updating the Dashboard

To refresh the dashboard with newly collected data:

1. Verify successful Lambda and Glue executions.
2. Run the Glue Crawler if necessary.
3. Execute the Athena analytical queries.
4. Replace the CSV datasets.
5. Rerun the visualization notebooks.
6. Export the updated HTML files.
7. Update the displayed observation date.
8. Commit and push the changes to GitHub.

## Limitations

While data ingestion and transformation are scheduled, the dashboard currently relies on manually exported data snapshots. Future improvements could include incremental data processing, automated dashboard refreshes, and direct integration with Amazon QuickSight.

## Technologies Used

- Amazon EventBridge
- AWS Lambda
- Amazon S3
- AWS Glue and Apache Spark
- Amazon Athena
- Amazon CloudWatch
- Python, Pandas, and NumPy
- Plotly
- HTML and CSS
- GitHub Pages

## Data Source

[OpenWeatherMap Current Weather API](https://openweathermap.org/api/current)