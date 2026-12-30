# SQLMigration-sqlserver-to-adlsGen2

project implements an incremental ETL data pipeline using Azure Data Factory (ADF).

The objective is:
- Read data from 20 tables in your local SQL Server.
- Identify new or modified records using watermark values.
- Transfer only eligible records to Azure Data Lake Storage Gen2.
- Store the output in Parquet format.
- Update watermark information after successful processing.
- Automate the process using parent and child pipelines.
  
I'll show two separate diagrams:
1. High-level architecture: Understand all systems and how they communicate.
2. Low-level architecture: Understand the actual ADF activities, linked services, datasets and execution flow.
   
1. High-level architecture diagram
This diagram shows the complete journey of data from your local machine to Azure Cloud.

<img width="1008" height="912" alt="image" src="https://github.com/user-attachments/assets/b9e005f3-81d1-4771-9b95-8318c92d7096" />

<img width="1852" height="263" alt="image" src="https://github.com/user-attachments/assets/1c9365be-7c59-4bf1-ae9b-1260026f222e" />


How to read this diagram
Component	Responsibility
SQL Server	Original source data
Watermark table	Tracks the last successfully processed value for each table
UpdateWatermark	Updates the watermark after processing
Self-hosted IR	Connects Azure Data Factory to your local SQL Server
ADF	Orchestrates the complete migration
Key Vault	Securely stores SQL credentials
ADLS Gen2	Stores migrated data
Parquet	Final file format

Important connection concept:
- SHIR provides the bridge between Azure and your local SQL Server.
- ADF uses its linked services to access the source, Key Vault and destination.
- ADF writes files into ADLS Gen2; SHIR is not required for the cloud-side ADLS connection.
  
2. Low-level architecture diagram (actual ADF implementation)

This is the more important diagram if you want to understand how your pipeline works internally.

Your architecture has two pipelines:
- PL_Parent_Master – controls the overall execution and loops through tables.
- PL_Child_Incremental – processes an individual table.

<img width="1366" height="3476" alt="image" src="https://github.com/user-attachments/assets/ddce365d-8cda-459b-b439-6ba86dd2ba13" />


3. Understand the connection between ADF components
These are the actual names we configured.

Linked Services – Connections

Linked service	          Connects to
LS_SQLSERVER_LOCAL	      Local SQL Server through SHIR
LS_ADLS_GEN2	            Azure Data Lake Storage Gen2
LS_AZURE_KEYVAULT	        Azure Key Vault


Datasets – Data references
Dataset	                  Purpose
DS_SQL_SOURCE	            References SQL Server source tables
DS_ADLS_SINK	            References ADLS Gen2 destination files

Remember:
- Linked Service = How to connect.
- Dataset = What data or destination to access.
- Pipeline = What activities to execute.

4. Actual execution flow, step by step

Parent pipeline
1. Lookup: LKUP_SQLTABLE_WATRMRK_DW   
   Reads table processing information from dbo.ADF_Watermark_Table.
   
2. ForEach: FEACH_TABLES   
   Iterates through the returned table records.

3. Execute Pipeline: PL_Child_Incremental
    Passes four parameters for the current table to the child pipeline.

Child pipeline
1. Lookup: LKUP_MAX_VALUE   
   Gets the latest source value used to determine whether new data exists.
2. If Condition: IF_NEW_DATA_EXISTS   
   Checks whether the source has data beyond the saved watermark.
3. TRUE → Copy: COPY_SQL_TO_ADLS   
   Reads eligible records from SQL Server and writes them into ADLS Gen2 in Parquet format.
4. After successful Copy → Stored Procedure   
   Executes dbo.UpdateWatermark to update the saved processing watermark.
5. FALSE → Skip   
   No new data means the copy and watermark update are skipped.
   
5. Understand the data movement separately from control flow
   
There are two different flows in your architecture.

Control flow
ADF orchestrates
- Lookup
- ForEach
- Execute Pipeline
- If Condition
- Stored Procedure
  
Data flow
Actual data movement
- SQL Server source
- Self-hosted IR
- Copy Activity
- ADLS Gen2
- Parquet files
  
6. Quick reference: Complete architecture vocabulary
   
Azure / Data Engineering concept	                            Your implementation
Source system	                                                SQL Server 2025 Express
Source database	                                              Visionboardmigration
Source tables	                                                20 tables
ETL orchestration	                                            Azure Data Factory
Hybrid connectivity	                                          Self-hosted Integration Runtime
Credential management	                                        Azure Key Vault
Incremental processing	                                      Watermark mechanism
Metadata tracking	                                            ADF_Watermark_Table
Processing procedure	                                        UpdateWatermark
Orchestration pipeline	                                      PL_Parent_Master
Processing pipeline	                                          PL_Child_Incremental
Cloud storage	                                                ADLS Gen2
Storage format	                                              Parquet

8. The entire project in one sentence
   
Azure Data Factory uses Self-hosted Integration Runtime to connect to local SQL Server, reads watermark metadata, loops through tables using a parent pipeline, executes a child pipeline for incremental extraction, and stores the resulting Parquet files in ADLS Gen2, updating watermarks after successful copies.

This is a useful architecture to explain in a Data Engineering interview because it demonstrates SQL Server integration, hybrid connectivity, orchestration, incremental loading, secure credential management and cloud data lake storage.

You can use the Mermaid diagrams above as editable documentation and export them as images through a Mermaid-compatible editor.


