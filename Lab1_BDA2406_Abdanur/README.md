# Lab 1: Querying Data at Scale

Big Data and Distributed Algorithms course, Astana IT University.

Explored Spark SQL on about 3 million NYC Yellow Taxi trips (January 2024): filtering, data quality checks, aggregations, joins, window functions, partitions, shuffle in the query plan and CSV vs Parquet comparison. Spark runs locally inside Docker.

## Key results

- **Dataset:** 2,964,624 trips, 19 columns, 48 MB as Parquet. Small enough for one laptop, so not really "big data".
- **Data quality:** 38,341 trips with fare <= 0, 171,627 with 0 or missing passengers, 18 with a pickup date outside January 2024.
- **Busiest hour:** 6 PM (212,788 trips). **Top pickup zone:** JFK Airport (145,240 trips).
- **Partitions:** the original 8 partitions were the fastest; repartition(2) and repartition(16) were slower because of the extra shuffle.
- **CSV vs Parquet:** Parquet was about 5 times smaller (59 MB vs 311 MB) and about 8 times faster for `avg(total_amount)` (0.49 s vs 3.72 s).
- 


## Tech

Apache Spark 3.5.0 (PySpark, Spark SQL), Docker (`jupyter/pyspark-notebook`), WSL Ubuntu, Jupyter.

## How to run

1. Download the data into a `data/` folder:
   ```bash
   mkdir -p data
   wget -P data https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-01.parquet
   wget -P data https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv
   ```
2. Start Jupyter with Spark in Docker:
   ```bash
   docker run -it --rm -p 8888:8888 -p 4040:4040 -v "$PWD":/home/jovyan/work jupyter/pyspark-notebook
   ```
3. Open the link from the terminal, go to `work/` and run `Lab1_BDA2406_Abdanur.ipynb` from top to bottom. The Spark UI is at http://localhost:4040.

## Files

- `Lab1_BDA2406_Abdanur.ipynb`: code, outputs and answers for all 7 tasks
- `Lab1_BDA2406_Abdanur.pdf`: PDF export of the notebook
- `screenshots/`: Spark UI screenshots (stages for Task 3, query plan for Task 4)

The `data/` and `out/` folders are not in the repo because of their size.