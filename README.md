# snowpark_concurrency

# Snowpark Concurrency Management in Data Engineering

## Project Overview

This project demonstrates how to manage concurrent Python jobs accessing the same source data in Snowflake using Snowpark for Python.

The main objective is to avoid repeatedly preparing the same data when multiple jobs request the same timestamp range.

The solution uses transaction-based mutex locking, timestamp tracking, shared intermediate data, retry handling, and concurrent contract processing.

Four contract jobs — A, B, C, and D — access a common prepared dataset and independently process their respective contract records.

## Project Objectives

- Manage concurrent access to shared-data preparation.
- Prevent multiple jobs from unnecessarily preparing the same timestamp range.
- Implement mutex locking using Snowflake transactions.
- Track data preparation status using a timestamp tracker table.
- Store common prepared data in a shared intermediate table.
- Implement retry logic for recognized lock-related errors.
- Execute multiple contract jobs concurrently.
- Handle preparation failures using exception handling and transaction rollback.

## Architecture

```text
                  SOURCE_TABLE_A
                  100,000 Records
                         |
                         |
                Four Contract Jobs
                  A / B / C / D
                         |
                         |
                  MUTEX_LOCK_TABLE
                  Transaction Lock
                         |
                         |
                 TIMESTAMP_TRACKER
                 Check Processing Status
                         |
                  +------+------+
                  |             |
                READY        NOT READY
                  |             |
             Reuse Data    Prepare Data
                  |             |
                  |       Read Source Table
                  |             |
                  |       Insert Prepared Data
                  |             |
                  |       Update Status READY
                  |             |
                  +------+------+
                         |
                         |
             SHARED_INTERMEDIATE_DATA
                  100,000 Records
                         |
              +----------+----------+
              |          |          |
           Job A       Job B      Job C       Job D
          25,000     25,000     25,000     25,000
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Implements project logic |
| Snowflake | Stores and processes data |
| Snowpark for Python | Connects Python applications to Snowflake |
| SQL | Creates tables, updates data, and executes queries |
| Tenacity | Implements retry handling |
| ThreadPoolExecutor | Executes contract jobs concurrently |
| OAuth | Authenticates Python sessions with Snowflake |
| Visual Studio Code | Python development environment |

