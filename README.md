# Real-Time Insurance Premium Monitoring

## Problem

Insurance teams often analyze transaction data after reports are generated, making it difficult to identify customer activity trends in real time.

## Solution

A streaming pipeline built using Confluent Cloud, Kafka, and Flink SQL to process policy transactions as they arrive and generate real-time customer premium aggregates.

## Architecture

sales_stream Topic
    ↓
Flink SQL Processing
    ↓
customer_premium_summary Materialized Table

## Technology

- Confluent Cloud
- Apache Kafka
- Flink SQL
- Schema Registry
- Stream Lineage

## Flink Query

```sql
SELECT
    customer_id,
    COUNT(*) AS policy_count,
    SUM(premium) AS total_premium
FROM sales_stream
GROUP BY customer_id;

