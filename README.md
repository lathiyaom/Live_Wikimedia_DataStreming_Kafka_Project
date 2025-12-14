# Live Wikimedia DataStreaming Kafka Project

A Java-based project that demonstrates ingesting Wikimedia "recent changes" EventStreams and publishing them into Apache Kafka for downstream processing, analytics, or storage. This repository contains a simple, opinionated producer service (Java) that connects to the Wikimedia live event stream and publishes records to Kafka topics.

Language: Java (100%)

Table of contents
- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Configuration](#configuration)
- [Build & Run (local)](#build--run-local)
  - [Run with local Kafka (Docker Compose)](#run-with-local-kafka-docker-compose)
  - [Run the Java producer](#run-the-java-producer)
- [Kafka topics & message format](#kafka-topics--message-format)
- [Example consumers](#example-consumers)
- [Testing](#testing)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

Overview
--------
This project listens to Wikimedia's Server-Sent Events (SSE) stream (the "recent changes" stream) and forwards events to Kafka. It is useful as a learning reference for:
- Server-Sent Events in Java
- Integrating real-time public streams with Kafka
- Simple, resilient producer patterns in Java

Architecture
------------
- Wikimedia EventStream (SSE) -> Java Producer (this project) -> Apache Kafka topic(s) -> Consumers (analytics, storage, streaming apps)
- The Java component is intentionally small and focuses on robust connection handling, serialization, and delivery to Kafka.

Features
--------
- Connects to Wikimedia SSE for real-time updates
- Publishes JSON events into Kafka
- Configurable Kafka bootstrap servers and topic names
- Simple retry and reconnect logic (to avoid data loss on transient errors)
- Example Docker Compose for running Kafka locally during development

Prerequisites
-------------
- Java 11+ (or the version declared in the build file)
- Maven (if Maven build is used) or Gradle (if project uses Gradle) — check the project files
- Docker & Docker Compose (optional, recommended for local Kafka)
- Kafka 2.x or 3.x (if not using Docker Compose)

Configuration
-------------
Configuration is provided via environment variables or a properties file. Common values:

- KAFKA_BOOTSTRAP_SERVERS — comma-separated Kafka broker list (default: localhost:9092)
- KAFKA_TOPIC — topic name to publish Wikimedia events (default: wikimedia.recentchanges)
- WMFE_URL — Wikimedia SSE URL (default: https://stream.wikimedia.org/v2/stream/recentchange)
- PRODUCER_ACKS — Kafka producer acks (default: all)
- PRODUCER_RETRIES — retry count (default: 3)
- LOG_LEVEL — application log level (INFO/DEBUG)

If the repository includes an `.env.example` or `application.properties`, copy and edit it for your environment:
```
cp .env.example .env
```

Build & Run (local)
-------------------

1) Clone repository
```
git clone https://github.com/lathiyaom/Live_Wikimedia_DataStreming_Kafka_Project.git
cd Live_Wikimedia_DataStreming_Kafka_Project
```

2) Build
If the project uses Maven:
```
mvn clean package -DskipTests
```
If the project uses Gradle:
```
./gradlew clean build -x test
```

Run with local Kafka (Docker Compose)
------------------------------------
A minimal docker-compose for development (if provided or you can create one) should start Zookeeper and Kafka. Example snippet (save as docker-compose.yml):

```yaml
version: '3.8'
services:
  zookeeper:
    image: confluentinc/cp-zookeeper:7.0.1
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
  kafka:
    image: confluentinc/cp-kafka:7.0.1
    depends_on:
      - zookeeper
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: 'zookeeper:2181'
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
    ports:
      - "9092:9092"
```

Start Docker Compose:
```
docker-compose up -d
```

Create the topic (optional — the producer may auto-create depending on broker config):
```
docker exec -it <kafka-container-name> \
  kafka-topics --create --bootstrap-server localhost:9092 --replication-factor 1 --partitions 3 --topic wikimedia.recentchanges
```

Run the Java producer
---------------------
After building, run the produced JAR (adjust name and path if different):

```
java -jar target/live-wikimedia-kafka-producer.jar \
  --kafka.bootstrap.servers=localhost:9092 \
  --kafka.topic=wikimedia.recentchanges \
  --wmfe.url=https://stream.wikimedia.org/v2/stream/recentchange
```

Or, if the project uses a properties file or environment variables, set them accordingly and run:

```
export KAFKA_BOOTSTRAP_SERVERS=localhost:9092
export KAFKA_TOPIC=wikimedia.recentchanges
java -jar target/live-wikimedia-kafka-producer.jar
```

Kafka topics & message format
-----------------------------
- Default topic: wikimedia.recentchanges
- Message key: optional (can be the event id or page title)
- Message value: the raw JSON payload from Wikimedia (or a trimmed/enriched JSON depending on your implementation)

Example JSON payload (from Wikimedia stream):
```json
{
  "id": 1234567890,
  "type": "edit",
  "title": "Some Page",
  "user": "ExampleUser",
  "bot": false,
  "timestamp": 1610000000,
  "comment": "Fixed typo",
  "server_name": "en.wikipedia.org",
  ...
}
```

Example consumers
-----------------
- Use kafka-console-consumer for quick checks:
```
kafka-console-consumer --bootstrap-server localhost:9092 --topic wikimedia.recentchanges --from-beginning
```
- Write a simple consumer in Java, Python, or Node.js to consume and index events into ElasticSearch, persist to a DB, or perform streaming analytics.

Testing
-------
- Unit tests: run via the build tool:
  - Maven: `mvn test`
  - Gradle: `./gradlew test`
- Integration tests: can be added to spin up an embedded Kafka (Testcontainers) and the SSE stream (mocked) to verify end-to-end behavior.

Deployment
----------
- Containerize the producer (Dockerfile recommended) and deploy to your environment.
- Provide Kafka bootstrap servers via environment variables or a secret store.
- Monitor producer metrics and Kafka lag with Prometheus/JMX if needed.

Best practices for production
- Configure retries, idempotence, and appropriate acks in Kafka producer
- Use TLS/SASL if connecting to a secured Kafka cluster
- Add monitoring, logging, and restart policies
- Consider partitioning strategy for topic to achieve parallelism

Contributing
------------
Contributions are welcome. Suggested workflow:
1. Fork the repository
2. Create a branch: git checkout -b feature/your-feature
3. Implement your changes and add tests
4. Create a PR describing the change and why it's useful

Guidelines:
- Keep features small and focused
- Add or update README where appropriate
- Add tests for critical functionality

License
-------
This repository does not include a license by default. Add a LICENSE file (e.g., MIT, Apache-2.0) to indicate how the code can be used. If you are the repository owner, consider adding a permissive license if you intend others to reuse the code.

Contact
-------
Repository: https://github.com/lathiyaom/Live_Wikimedia_DataStreming_Kafka_Project  
Owner / Maintainer: lathiyaom

If you have questions, issues, or suggestions, please open an issue or submit a pull request.

Happy streaming!
