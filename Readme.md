# 🎟️ Ticket Booking System - High Level Design

## Overview

This repository contains the High-Level Design (HLD) of a scalable Ticket Booking System designed to handle:

* Event Discovery
* Event Search
* High-Concurrency Ticket Booking
* Seat Reservation
* Payment Processing
* Scalable Event Management

The architecture focuses on performance, scalability, and preventing ticket overselling during high-demand events.

---

## Architecture Diagram

![Ticket Booking System Architecture](./diagrams/architecture.png)

---

## System Components

### Client

Users interact with the platform through web or mobile applications.

Responsibilities:

* Browse Events
* Search Events
* View Event Details
* Book Tickets

---

### CDN

Used to serve static assets closer to users.

Benefits:

* Reduced Latency
* Faster Content Delivery
* Reduced Backend Load

---

### API Gateway

Acts as the entry point for all client requests.

Responsibilities:

* Authentication
* Rate Limiting
* Request Routing

Benefits:

* Centralized Request Management
* Improved Security
* Traffic Control

---

### Search Service

Handles event discovery and search functionality.

Responsibilities:

* Event Search
* Filtering
* Sorting

Search requests are executed through Elasticsearch instead of PostgreSQL.

Example:

```text
Search:
Coldplay Delhi

Search:
Comedy Shows Mumbai

Search:
Events This Weekend
```

---

### Event Service

Responsible for event-related operations.

Responsibilities:

* Event Details
* Event Availability
* Venue Information
* Performer Information

Frequently accessed events are cached using Redis.

Benefits:

* Faster Reads
* Reduced Database Load

---

### Booking Service

Responsible for ticket reservation and booking.

Responsibilities:

* Seat Reservation
* Booking Creation
* Booking Confirmation
* Payment Coordination

Key APIs:

```text
reserve(ticketId, userId)

confirm(ticketId, userId, paymentDetails)
```

---

### Virtual Waiting Queue

Protects the system during high-demand ticket sales.

Responsibilities:

* Queue Management
* Traffic Throttling
* Load Distribution

Benefits:

* Prevents System Overload
* Improves User Experience During Traffic Spikes

---

### Stripe

External payment gateway used for payment processing.

Responsibilities:

* Payment Authorization
* Payment Confirmation
* Refund Handling

---

## Data Layer

### PostgreSQL

Primary transactional database.

Stores:

#### Event

```text
id
venueId
performerId
tickets[]
name
description
```

#### Venue

```text
id
location
seatMap
```

#### Performer

```text
id
```

#### Ticket

```text
id
eventId
seat
price
status
userId
```

#### Booking

```text
id
userId
tickets
```

Acts as the source of truth for the entire system.

---

## Redis Usage

### Event Cache

Used by Event Service.

Purpose:

* Cache frequently accessed events
* Reduce database queries
* Improve response times

---

### Ticket Lock

Used by Booking Service.

Purpose:

* Prevent Double Booking
* Temporary Seat Reservation

Lock Format:

```text
{ticketId : userId}
TTL = 10 Minutes
```

Example:

```text
ticket:A12
user:123
expires:10min
```

If payment succeeds:

```text
Seat Sold
```

If payment fails:

```text
Lock Released
```

---

## Elasticsearch Usage

Elasticsearch is used for event discovery.

Why Elasticsearch?

* Full Text Search
* Fast Filtering
* Search Ranking
* Scalable Search

Examples:

```text
Coldplay Delhi
Comedy Show Mumbai
Events Under ₹2000
```

---

## Data Synchronization

PostgreSQL remains the source of truth.

Changes are synchronized to Elasticsearch using CDC (Change Data Capture).

Flow:

```text
PostgreSQL
      ↓
     CDC
      ↓
Elasticsearch
```

This ensures search indexes stay updated.

---

## Booking Flow

```text
User
 ↓
API Gateway
 ↓
Booking Service
 ↓
Ticket Lock (Redis)
 ↓
Stripe Payment
 ↓
Booking Confirmation
 ↓
PostgreSQL Update
```

---

## Search Flow

```text
User
 ↓
API Gateway
 ↓
Search Service
 ↓
Elasticsearch
 ↓
Search Results
```

---

## Scalability Considerations

### Redis Cache

Reduces load on PostgreSQL.

### Elasticsearch

Handles search traffic separately from transactional traffic.

### Virtual Waiting Queue

Protects the system during peak demand.

### Distributed Ticket Locking

Prevents seat overselling.

### API Gateway

Supports rate limiting and traffic management.

---

## Key Design Decisions

* PostgreSQL as Source of Truth
* Redis for Caching and Ticket Locking
* Elasticsearch for Search
* Stripe for Payments
* Virtual Waiting Queue for Traffic Spikes
* API Gateway for Routing and Rate Limiting

---

## Technologies

* PostgreSQL
* Redis
* Elasticsearch
* Stripe
* CDN
* API Gateway
* Microservices Architecture
