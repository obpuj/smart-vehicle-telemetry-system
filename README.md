# 🚗 Smart Vehicle Telemetry Monitoring System

## 📌 Overview

An AI-powered real-time vehicle telemetry monitoring platform built using distributed systems, machine learning, streaming pipelines, and retrieval-augmented AI.

The system simulates live vehicle sensor data, streams telemetry through Kafka, performs real-time anomaly detection using Isolation Forest, stores anomalies in PostgreSQL, and explains anomalies using a RAG-based AI assistant.

---

# 🏗️ System Architecture

```text
Vehicle Sensor Simulator
            ↓
     Kafka Producer
            ↓
      Kafka Broker
            ↓
      Kafka Consumer
            ↓
      FastAPI ML API
            ↓
   Isolation Forest Model
            ↓
   PostgreSQL Storage
            ↓
      ChromaDB Vector DB
            ↓
      Groq LLM Assistant
            ↓
     Streamlit Dashboard
```

---

# 🚀 Features

## ✅ Real-Time Telemetry Streaming

* Simulates vehicle telemetry every few seconds
* Streams data using Kafka
* Handles high-throughput telemetry pipelines

---

## ✅ Machine Learning Anomaly Detection

Uses:

* Isolation Forest
* Feature preprocessing
* Real-time inference pipeline

Detects:

* Engine overheating
* Abnormal brake pressure
* Suspicious driving patterns
* Low battery anomalies

---

## ✅ Severity Classification

Anomalies are categorized into:

* LOW
* MEDIUM
* HIGH

based on telemetry thresholds and anomaly behavior.

---

## ✅ Real-Time Dashboard

Built using Streamlit.

Dashboard includes:

* Live telemetry charts
* Real-time anomaly alerts
* Severity metrics
* Historical alert filtering
* Interactive analytics

---

## ✅ Persistent Storage

Stores:

* Telemetry history
* Anomaly history
* Severity records

using PostgreSQL.

---

## ✅ AI-Powered RAG Assistant

Uses:

* ChromaDB vector database
* Semantic retrieval
* Groq LLM integration

Allows users to ask:

* “Why are overheating anomalies happening?”
* “What caused the recent anomalies?”
* “Are there recurring patterns?”

The assistant retrieves similar anomaly records and generates professional explanations.

---

# 🧠 Technologies Used

| Category         | Technologies |
| ---------------- | ------------ |
| Backend          | FastAPI      |
| Streaming        | Kafka        |
| Database         | PostgreSQL   |
| Dashboard        | Streamlit    |
| Machine Learning | Scikit-learn |
| Vector Database  | ChromaDB     |
| LLM              | Groq         |
| Containerization | Docker       |
| Language         | Python       |

---

# 📂 Project Structure

```text
smart-vehicle/
│
├── telemetry-anomaly-detection/
│   ├── api/
│   ├── models/
│   ├── dashboard/
│   ├── vector_store/
│   └── Dockerfile
│
├── vehicle-telemetry-pipeline/
│   ├── data_simulator/
│   ├── database/
│   └── Dockerfile
│
├── docker-compose.yml
├── .env
└── README.md
```

---

# ⚙️ Setup Instructions

## 1️⃣ Clone Repository

```bash
git clone <repository-url>
cd smart-vehicle
```

---

## 2️⃣ Configure Environment Variables

Create `.env`

```env
DB_HOST=postgres
DB_PORT=5432
DB_USER=admin
DB_PASSWORD=admin
DB_NAME=telemetry
GROQ_API_KEY=your_key_here
```

---

## 3️⃣ Build Containers

```bash
docker compose build
```

---

## 4️⃣ Start Infrastructure

```bash
docker compose up postgres zookeeper kafka api
```

---

## 5️⃣ Create Kafka Topic

```bash
docker exec -it telemetry-kafka bash
```

```bash
kafka-topics --create \
--topic vehicle-telemetry \
--bootstrap-server kafka:9092 \
--partitions 1 \
--replication-factor 1
```

---

## 6️⃣ Create PostgreSQL Tables

```bash
docker exec -it telemetry-postgres psql -U admin -d telemetry
```

### Vehicle Telemetry Table

```sql
CREATE TABLE vehicle_telemetry (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMP,
    speed FLOAT,
    engine_temp FLOAT,
    fuel_level FLOAT,
    battery_voltage FLOAT,
    brake_pressure FLOAT,
    latitude FLOAT,
    longitude FLOAT
);
```

### Vehicle Alerts Table

```sql
CREATE TABLE vehicle_alerts (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMP,
    speed FLOAT,
    engine_temp FLOAT,
    fuel_level FLOAT,
    battery_voltage FLOAT,
    brake_pressure FLOAT,
    alert TEXT,
    severity TEXT
);
```

---

## 7️⃣ Start Producer + Consumer

```bash
docker compose up producer consumer
```

---

# 📊 Example Dashboard Features

* Live telemetry visualization
* Historical anomaly analytics
* Severity filtering
* Alert monitoring
* AI anomaly explanations

---

# 🤖 Example AI Queries

```text
Why are overheating anomalies happening?
```

```text
What caused the recent high severity alerts?
```

```text
Are there recurring brake pressure anomalies?
```

---

# 🔥 Advanced Concepts Demonstrated

* Distributed systems
* Event-driven architecture
* Real-time streaming pipelines
* ML inference APIs
* RAG systems
* Semantic search
* Vector databases
* Container orchestration
* AI system integration

---

# 📈 Future Improvements

## Planned Enhancements

* JWT authentication
* CI/CD pipelines
* Kubernetes deployment
* Redis conversation memory
* Async processing
* LSTM forecasting
* Predictive maintenance
* Cloud deployment

---

# 🎯 Learning Outcomes

This project demonstrates:

* Backend engineering
* Data engineering
* Applied machine learning
* Distributed systems
* AI application integration
* Production-style deployment
* Real-time analytics systems

---

# 🏆 Project Status

| Component               | Status      |
| ----------------------- | ----------- |
| Kafka Streaming         | ✅ Completed |
| ML Inference API        | ✅ Completed |
| PostgreSQL Storage      | ✅ Completed |
| Streamlit Dashboard     | ✅ Completed |
| Real-Time Alerts        | ✅ Completed |
| Severity Classification | ✅ Completed |
| Dockerization           | ✅ Completed |
| RAG Assistant           | ✅ Completed |
| Semantic Retrieval      | ✅ Completed |
| Conversation Memory     | ✅ Completed |

---

# 👨‍💻 Author

Built as an advanced distributed AI systems project integrating:

* machine learning
* streaming systems
* backend engineering
* retrieval-augmented generation
* containerized infrastructure
