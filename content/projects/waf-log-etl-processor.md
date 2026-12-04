---
title: AWS WAF Log ETL Processor
summary: An ETL pipeline that transforms raw Web Application Firewall (WAF) logs into structured datasets for querying
date: 2026-01-16T00:00:00+08:00
draft: false
tags: ["Apache Spark", "ETL", "Kubernetes", "AWS WAF", "Log Analytics"]
cover:
  image: "./../imgs/projects/cover-waf-log-etl-processor.png"
---

### Background

To meet compliance requirements and protect applications from malicious attacks, AWS WAF was enabled to secure CloudFront distributions and Application Load Balancers (ALBs). However, WAF may occasionally block legitimate traffic due to rule matching. When investigating such incidents, teams need to inspect WAF logs to identify the blocked requests and determine which rules triggered the actions. Since WAF logs are stored in compressed JSON format and contain extensive details about request metadata, HTTP requests, WAF actions, and rule evaluations, querying raw logs directly can be cumbersome.

To simplify log analysis and troubleshooting, a WAF ETL Processor was developed to extract relevant fields from raw WAF logs, transform them into structured data, and store the results in Parquet format. This enables teams to efficiently query and analyze WAF traffic through Trino.

### Design
- **Argo Workflows**: Orchestrates the pipeline, supporting both scheduled and on-demand executions.
- **Spark Job**: Run as a `SparkApplication`, a Kubernetes Custom Resource (CR) provided by the Spark Operator. Processes raw WAF logs stored in S3, transforming the JSON data into structured Parquet files.
- **AWS Glue Data Catalog**: Registers and manages metadata for the processed datasets stored in S3.
- **Trino**: Enables SQL-based queries against the processed data in S3 for WAF log analysis.
