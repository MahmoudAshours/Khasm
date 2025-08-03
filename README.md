# Khasm
![](khasm.png)
A high-throughput Kafka-Based Asynchronous Order Ingestion system built for flash sale events, capable of ingesting thousands of concurrent orders via Kafka and processing them asynchronously to avoid overloading the database.

## Project Goals
- Accept and ingest high-volume order requests in a flash sale scenario.

- Decouple write-heavy API from persistent storage using Kafka.

- Process orders asynchronously with durability, retry, and failure handling.

- Allow users to track their order status via a simple frontend dashboard.

- Showcase real-world architecture for asynchronous distributed systems.

## Tech Stack
- Frontend: Vue.js
- API: Go
- Queue: Kafka
- Consumer: NodeJS
- Database: PostgreSQL
- Infrastructure: Docker & Docker Compose

## To-Do List
### 1. Planning & Stack Finalization

 - Define scope: core feature is async order ingestion + tracking

 - Decide on partition strategy (e.g., by user email)

 - Define Kafka topics: orders.new, orders.processed, orders.failed

### 2. Architecture & Design
 - Diagram the data flow

 - Design Kafka topic structure and payload schemas

 - Decide on retry + DLQ strategy

 - Design the DB schema with indexing strategy

### 3. Environment Setup
 - Create Docker Compose for:

    - Kafka + Zookeeper (or Redpanda)

    - PostgreSQL

    - API Producer service

    - Kafka Consumer service

    - Frontend

    - Create .env and .env.example


### 4. Backend Producer (API)
 #### POST /orders

 - Validate input: email, product_id

 - Generate UUID for order

 - Publish to Kafka orders.new topic

 - Return 202 Accepted + tracking ID

 #### GET /orders/:id

 - Fetch order status from DB

 - Add request logging and basic IP rate limiting

 - Implement graceful shutdown

### 5. Kafka Consumer Service
 - Listen to orders.new

 - Deserialize and validate message

 - Simulate inventory check

 - Insert into DB with status=processed

 #### On failure:

 - Retry up to N times

 - Push to orders.failed if retries exceeded

 - Track processing time and logs


#### 6. Database
- Create orders table or collection

    - Fields: id, email, product_id, status, created_at, retry_count, etc.

 - Add index on status and email

 - Seed products table or enum in memory

### 7. Frontend UI (Optional but Valuable)
 Order Form

 - Email + Product Selector

 - Submit to POST /orders

 - Show "Order Received" + order ID

 - Order Status Page

 - Poll GET /orders/:id

 - Display order progress (pending, success, failed)


### 8. Testing
 #### Unit tests:

 - API validation

 - Consumer message parsing

 ##### Integration test:

 - Simulate 1000 concurrent order submissions

 - Validate Kafka + DB consistency

 #### Failure simulation:

 - Kafka offline

 - Invalid data formats

 - Delayed consumer

 ### 9. Deployment
 - Ensure full Docker Compose up works from one command

 - Add init scripts for Kafka topic creation

 - Create production-ready .env.example

### 10. Documentation
 Add to README.md:

 - Project overview

 - Architecture diagram (Mermaid or Excalidraw)

 - Setup guide

 - API docs

 - Kafka topic structure
 
 - Include sample curl/API requests and diagrams

## System Architecture 

Here is a simple diagram for system architecture

![](diagram.png)

## Use Case Summary:
You're building the backend system for a flash sale event, similar to what Amazon, Noon, or Jumia might run. During this sale, thousands of users try to place orders simultaneously the moment the sale starts. Your system must handle the surge of order requests, ensure no data loss, and maintain accurate, traceable order states.

You will accept incoming orders via HTTP, immediately push them into Kafka for buffering, and process them asynchronously via a consumer service that writes to a database. Users can then query the status of their order via the frontend.

The key challenge: handling sudden write spikes (thousands of order requests per second) without database overload or downtime.

## What This Simulates in Real Life:
- Black Friday Sale Systems

- Concert/Event Ticket Booking

- Restaurant Meal Prep Queues

- Ride-hailing App Requests (like Uber surge hours)

- Checkout Flow in Large eCommerce Sites

## New Architectural Concepts for Exploration:
- How Kafka decouples write-heavy frontend from slow-processing backend.

- How to handle ordering guarantees, retries, and dead-lettering.

- Kafka topic management: partitioning by product or user, consumer group scaling.

- Fire-and-forget API design with 202 Accepted + tracking UUID.

- Best practices for at-least-once processing vs exactly-once (why it matters).

- How to expose eventual consistency safely to users.