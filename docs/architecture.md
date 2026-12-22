# Ilmora: proposed AWS architecture

Ilmora is designed on AWS so school records from across a state are processed reliably, each board's data stays isolated in its chosen region, and every flag is traceable to the records behind it.

## Request flow

1. School returns
2. Amazon S3
3. AWS Glue
4. AWS Lambda
5. SageMaker AI
6. DynamoDB
7. Planner review
8. Bedrock summary

## Services

### Amazon SageMaker AI

**Role:** Train and host the early-warning models

Trains school risk models on past attendance, staffing and results, and evaluates each new version for accuracy and fairness across LGEAs before it scores live data.

### Amazon S3

**Role:** Store school returns and exam files

Holds exam results, attendance returns and staffing lists with encryption at rest, versioning and per-board prefixes so source data is never altered or mixed.

### AWS Glue

**Role:** Clean and join school records

Standardises school names, codes and term dates across every source into one schema, with data-quality checks that flag missing returns.

### AWS Lambda

**Role:** Run the termly pipeline

Orchestrates each load: triggers cleaning, calls the scoring endpoint, stores flags and notifies planners, scaling with the number of schools.

### Amazon DynamoDB

**Role:** Keep flags, decisions and history

Stores school scores, flags, planner decisions and audit events with fast reads for the workspace and reports.

### Amazon Bedrock

**Role:** Draft termly summaries

Turns reviewed flags into plain-language summaries and answers questions about school data, grounded in the board's records and edited by a planner.

## Principles

- **Data stays with the board**. Records remain in the AWS region agreed with each board, isolated from every other customer.
- **Schools, not individuals**. Models work at school and subject level; Ilmora does not score individual teachers or pupils.
- **Scales with the state**. Serverless processing handles end-of-term peaks without idle infrastructure.

## Safeguards

- **Planners decide**. Ilmora flags schools and subjects. A planner reviews every flag before any posting or intervention.
- **Explainable flags**. Every flag shows the attendance, staffing and results signals behind it, so planners can question it.
- **No judgement of people**. Ilmora does not rate teachers or pupils. A flag describes a school's conditions, not anyone's performance.
- **Least-privilege access**. Role-based permissions, encrypted data and a full audit trail of who viewed and decided what.

## MVP scope

We start with the schools in a few LGEAs. Your team loads exam, attendance and staffing records; Ilmora flags at-risk schools and subjects; planners review each flag and the confirmed results form the first termly report.

- Exam, attendance and staffing file import
- School early-warning flags with evidence
- Teacher coverage by subject
- Planner review queue with notes
- Termly planning report
