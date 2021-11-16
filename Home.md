# Data Pipeline for TLC
### Introduction
The first step towards solving this problem is to design a data pipeline or, more specifically, an ETL or ELT pipeline. There are a lot of options to choose tools for this situation but I decided to go with Google Cloud Platform (GCP) because it’s a secure, reliable, and scalable solution that helps them improve the speed and frequency of implementation of new products and features or process petabytes of data and also a free trial. I am using 3-Tier layer architecture for this solution in which each layer is responsible for one of the aspects of ELT.

### Components
Before diving deep into the architecture first let's look into the components of this pipeline. Here is the list of each component involved in the architecture with their official documentation.
* [Cloud Functions](https://cloud.google.com/functions/)
* [Cloud Scheduler](https://cloud.google.com/scheduler/)
* [Cloud Storage](https://cloud.google.com/storage)
* [Cloud Data Fusion](https://cloud.google.com/data-fusion)
* [BigQuery](https://cloud.google.com/bigquery)

### Architecture
If we look into architecture from a bird-eye view, a python script will set up the three-layer architecture and extract(E) the data (raw form) from the TLC source and dump it in the cloud storage in chunks(months), then BigQuery loads(L) that data and merged it into a single destination for further processing. After that data fusion runs its pipeline and cleans the data, apply some transformations, add the surrogate key, define and export schema using wrangler and transform(T) it into Bigquery where we can perform analysis and dump data into a bucket in excel form for downloading. Data fusion also has two other pipelines to export data in Parquet and Avro format which will be available for download. Cloud functions and the scheduler will help to automate the extraction part in the future.    



