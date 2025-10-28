# 🏥 Patients Data Processing with Apache Spark & Kafka

## 🧩 Overview
This project implements both batch and streaming data processing for hospital patient data using **Apache Spark** and **Apache Kafka**.

---

## 🏗️ Architecture
![architecture](architecture.png)

---

## ⚙️ Components
| Component | Description |
|------------|--------------|
| **Spark Batch** | Cleans and analyzes historical patient data (patients.csv). |
| **Kafka Producer** | Simulates patient data arriving in real-time. |
| **Spark Streaming** | Consumes data from Kafka, aggregates by status and time window. |
| **Spark UI** | Provides live visualization of processing. |

---

## 🚀 How to Run

1. Start Zookeeper and Kafka:
   ```bash
   sudo /opt/Kafka/bin/zookeeper-server-start.sh -daemon /opt/Kafka/config/zookeeper.properties
   sudo /opt/Kafka/bin/kafka-server-start.sh -daemon /opt/Kafka/config/server.properties
