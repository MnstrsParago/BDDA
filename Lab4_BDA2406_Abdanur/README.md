# Lab 4: Hive, Parquet, Redshift

Big Data and Distributed Algorithms course, Astana IT University.

NYC Yellow Taxi trips for December 2023 as an external CSV table and a Parquet table in Hive: file sizes, query times, Parquet internals, partitions by day and distribution keys in Redshift.

## Files

- `Lab4_Notebook_BDA2406_Abdanur.ipynb`: full work with code, outputs and answers for all 5 tasks
- `Lab4_Notebook_BDA2406_Abdanur.pdf`: PDF export of the notebook, the same content as the `.ipynb`
- `Lab4_Report_BDA2406_Abdanur.pdf`: short report (2 pages) with predictions, measurements and explanations, no code
- `task4.jpg`: Task 4 solved on paper (repetition levels)

## Key results

- **Rows:** 3,376,524 trips after keeping only December 2023 (3,376,567 before)
- **Size:** CSV 326.7 MB, Parquet 68.8 MB, 4.75 times smaller
- **Query time:** Parquet is 8.4 times faster on one column and 5.0 times faster on all columns
- **Partitions:** 31 folders by day, a query for one day reads only 1 of them

## How to run

1. Download the data into a `data/` folder:
   ```bash
   mkdir -p data
   wget -P data https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2023-12.parquet
   ```
2. Start Jupyter with Spark in Docker:
   ```bash
   docker run -it --rm -p 8888:8888 -v "$PWD":/home/jovyan/work jupyter/pyspark-notebook
   ```
3. Open the link from the terminal, go to `work/` and run `Lab4_Notebook_BDA2406_Abdanur.ipynb` from top to bottom.

The `data/` folder is not in the repo because of its size.
