# DES7 BikePoint Pipeline Project

An automated Python ETL pipeline built to ingest real-time cycle docking station availability from the **Transport for London (TfL) BikePoint API** and archive timestamped JSON snapshots to **AWS S3** on a recurring schedule.

## Pipeline Stages

### Extract (`utils/extract.py`)
- Calls the public [TfL BikePoint API](https://api-portal.tfl.gov.uk/api-details#api=BikePoint&operation=BikePoint_GetAll) (`https://api.tfl.gov.uk/BikePoint/`).
- Saves timestamped snapshots (`YYYY-MM-DD_HHMMSS.json`) locally under `data/` so historical usage hotspots can be analyzed over time.
- Includes retry logic (`max_retry = 5`, 10-second delay) for transient server errors (`5xx`), while aborting cleanly on client errors (`4xx`).

### Load (`utils/load.py`)
- Uploads saved JSON files to the configured **AWS S3** bucket via `boto3`.
- Removes local files after successful upload and logs outcomes through `utils/helpers.py`.

## Project Structure

```text
bikepoint/
├── .github/
│   └── workflows/
│       └── main.yml        # GitHub Actions cron schedule (every 15 minutes)
├── main.py                 # Orchestrator script (logging -> extract -> S3 load)
├── utils/
│   ├── extract.py          # TfL BikePoint API request, retries & JSON dump
│   ├── load.py             # Boto3 S3 upload & local cleanup
│   └── helpers.py          # Logging configuration and timestamp utilities
├── .env.example            # Environment variable template
├── requirements.txt        # Python dependencies
└── README.md
```

## Automated Scheduling (GitHub Actions)

`.github/workflows/main.yml` runs the pipeline automatically every **15 minutes** (`cron: '*/15 * * * *'`) and supports manual triggers via `workflow_dispatch`.

Configure these repository/environment **Secrets** (`Bike Point DES7` environment) before enabling the workflow:
- `AWS_ACCESS_KEY`
- `AWS_SECRET_KEY`
- `AWS_BUCKET_NAME`

## Prerequisites

- **Python 3.12+** (matching the workflow; Python 3.8+ works locally)
- An **AWS account** with programmatic access (`s3:PutObject` permission)
- A target **AWS S3 bucket**

## Setup & Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/JossJL/bikepoint.git
   cd bikepoint
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Copy `.env.example` to `.env` and fill in your AWS credentials:

   ```bash
   cp .env.example .env
   ```

   ```ini
   AWS_ACCESS_KEY=your_aws_access_key_here
   AWS_SECRET_KEY=your_aws_secret_key_here
   AWS_BUCKET_NAME=your_s3_bucket_name
   ```

## Usage

Once configured, trigger the pipeline manually with:

```bash
python main.py
```
