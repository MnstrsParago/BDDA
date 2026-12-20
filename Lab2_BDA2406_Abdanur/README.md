# Lab 2: Data Pipelines and Distributed Storage

Big Data and Distributed Algorithms course, Astana IT University.

Designed a batch and streaming pipeline for NYC Yellow Taxi data (January 2024), reviewed it against the AWS Well-Architected Framework, worked through HDFS blocks, replication and failures, and tested partitioned Parquet, partition pruning and idempotent writes in Spark.

## Key results

- **Cleaning:** 2,926,266 of 2,964,624 trips kept (fare > 0, pickup inside January 2024).
- **Partition pruning:** the query for 2024-01-15 took 0.52 s on data partitioned by `pickup_date` (31 folders, 56 files) vs 0.94 s on the flat copy; the plan shows `PartitionFilters` only for the partitioned data.
- **Idempotency:** `overwrite` twice gives 2,926,266 rows, `append` gives 5,852,532 (every trip twice).
- **Partition keys:** `PULocationID` makes 743 small files, `payment_type` makes skew (credit card is 79% of rows), `repartition("pickup_date")` gives exactly 31 files.
- **HDFS:** 10 TB stored as 1 MB files needs about 3 GB of NameNode memory vs about 23 MB as 128 MB files; a DataNode is declared dead after 10.5 minutes by default.
- **Cost:** HDFS with replication 3 costs $112.50 per usable TB-month vs $23 (standard) and $4 (archive) object storage.

## Tech

Apache Spark 3.5.0 (PySpark, Spark SQL), Docker (`jupyter/pyspark-notebook`), WSL Ubuntu, Jupyter.

## How to run

1. Download the data into a `data/` folder:
   ```bash
   mkdir -p data
   wget -P data https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-01.parquet
   ```
2. Start Jupyter with Spark in Docker:
   ```bash
   docker run -it --rm -p 8888:8888 -p 4040:4040 -v "$PWD":/home/jovyan/work jupyter/pyspark-notebook
   ```
3. Open the link from the terminal, go to `work/` and run `Lab2_BDA2406_Abdanur.ipynb` from top to bottom.

## Files

- `Lab2_BDA2406_Abdanur.ipynb`: code, outputs and answers for all 8 tasks
- `Lab2_BDA2406_Abdanur.pdf`: PDF export of the notebook

The `data/` and `out/` folders are not in the repo because of their size.
