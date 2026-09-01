# AEIP Data Flow

## 1. Data Sources

What systems might produce data for our platform?

Website, mobile, APIs.

## 2. Events

What is an event?

An event represents something that happened, such as an appointment being created or cancelled.

Give 3 examples of events.

1. Customer registered
2. Appointment created
3. Appointment cancelled

## 3. Kafka

Why might we need Kafka in this platform?

It is for receiving, storing, and distributing streams of events.

## 4. Processing

Why might we need Spark?

To process large amounts of data.

Why might we need Flink?

It is for stream processing.

## 5. Storage

Where should processed data be stored?

S3/MinIO + Iceberg.

What is the purpose of Iceberg?

Iceberg helps us organize and manage the data stored in the data lakehouse.

## 6. Machine Learning

How could processed data eventually be used by ML models?

Processed data can be used to create features and train ML models.

The trained models can then make predictions from new data.

## 7. Event Flow Example

When a customer creates an appointment:

1. The appointment system creates an `appointment_created` event.
2. The event is represented as JSON.
3. A Kafka producer sends the event to a Kafka topic.
4. Kafka distributes the event to consumers.
5. Flink or Spark processes the event.
6. The processed data is stored in S3/MinIO and managed using Iceberg.
7. The processed data can later be used for feature engineering and ML.