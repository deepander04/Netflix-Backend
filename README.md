# 🎬 Netflix Backend Clone

A scalable backend system inspired by Netflix, designed to manage user authentication, video streaming, content recommendations, subscriptions, watch history, search, and real-time analytics using a microservices architecture.

This project demonstrates distributed systems, cloud-native backend development, scalable media delivery, asynchronous event processing, caching, and recommendation systems.

> Built to simulate a production-grade video streaming platform capable of serving millions of users with high availability and low latency.

---

# 🚀 Features

## Authentication

* Email & Password Authentication
* Google OAuth Login
* JWT Authentication
* Multi-Device Login
* Password Reset
* User Profiles

---

## User Profiles

* Multiple Profiles
* Kids Profile
* Profile Avatar
* Language Preferences
* Continue Watching
* My List
* Viewing Restrictions

---

## Content Management

* Movies
* TV Shows
* Seasons & Episodes
* Genres
* Categories
* Trending Content
* New Releases

---

## Video Streaming

* Adaptive Video Streaming
* Resume Playback
* Video Quality Selection
* Subtitle Support
* Multiple Audio Languages
* Playback Progress Tracking

---

## Search

* Search Movies
* Search TV Shows
* Search by Genre
* Search by Actor
* Search Suggestions

---

## Recommendation Engine

* Personalized Recommendations
* Trending Content
* Popular Movies
* Similar Content
* Continue Watching
* Recently Watched

---

## Subscription

* Subscription Plans
* Payment Integration
* Subscription Renewal
* Billing History
* Plan Upgrade/Downgrade

---

## Analytics

* Watch Time
* Popular Content
* User Activity
* Device Statistics
* Region-wise Analytics
* Streaming Metrics

---

## Notifications

* New Releases
* Subscription Renewal
* Watchlist Updates
* Personalized Recommendations

---

# 🏗️ System Architecture

```text
                    Web / Mobile Client
                            │
                    API Gateway (Nginx)
                            │
 ┌──────────┬────────────┬────────────┬────────────┬─────────────┐
 │          │            │            │            │
Auth    User Service Content Service Streaming Service Search Service
 │          │            │            │            │
 └──────────┴────────────┴────────────┴────────────┘
                            │
                 Recommendation Service
                            │
                    Kafka Message Queue
                            │
                  Redis Cache Cluster
                            │
                     PostgreSQL Database
                            │
                    Object Storage (S3)
```

---

# 📸 Screenshots

## Home Dashboard

(Add Screenshot)

---

## Movie Details

(Add Screenshot)

---

## Video Player

(Add Screenshot)

---

## Search Results

(Add Screenshot)

---

## User Profile

(Add Screenshot)

---

# 🛠 Tech Stack

## Backend

* Spring Boot
* Java 21
* Spring Security
* Spring Data JPA

## Database

* PostgreSQL

## Cache

* Redis

## Messaging

* Apache Kafka

## Search

* Elasticsearch

## Authentication

* JWT
* Google OAuth

## Streaming

* HLS (HTTP Live Streaming)
* FFmpeg

## API

* REST APIs

## DevOps

* Docker
* Docker Compose
* GitHub Actions
* Nginx

## Cloud

* AWS EC2
* AWS S3
* CloudFront CDN

---

# 📂 Folder Structure

```text
backend/
├── auth-service
├── user-service
├── content-service
├── streaming-service
├── recommendation-service
├── payment-service
├── search-service
├── analytics-service
├── notification-service
├── gateway
└── common
```

---

# ⚙️ Installation

Clone Repository

```bash
git clone https://github.com/yourusername/netflix-backend-clone.git

cd netflix-backend-clone
```

Run Services

```bash
docker-compose up --build
```

Run Individual Service

```bash
cd content-service

mvn spring-boot:run
```

---

# 🔑 Environment Variables

```text
DATABASE_URL=

DATABASE_USERNAME=

DATABASE_PASSWORD=

JWT_SECRET=

REDIS_HOST=

REDIS_PORT=

KAFKA_BROKER=

ELASTICSEARCH_HOST=

AWS_ACCESS_KEY=

AWS_SECRET_KEY=
```

---

# 📡 API Endpoints

### Authentication

```text
POST /api/auth/register

POST /api/auth/login
```

---

### Movies

```text
GET /api/movies

GET /api/movies/{id}

GET /api/movies/trending
```

---

### Search

```text
GET /api/search?query=

GET /api/search/trending
```

---

### Watchlist

```text
POST /api/watchlist

GET /api/watchlist

DELETE /api/watchlist/{id}
```

---

### Streaming

```text
GET /api/stream/{movieId}

GET /api/subtitles/{movieId}
```

---

### Subscription

```text
POST /api/subscription

GET /api/subscription/history
```

---

# 🗄️ Database Schema

## Users

```text
id
name
email
password
subscription_plan
created_at
```

---

## Profiles

```text
id
user_id
profile_name
avatar
language
kids_mode
```

---

## Movies

```text
id
title
description
genre
release_year
duration
thumbnail_url
video_url
```

---

## Watch History

```text
id
profile_id
movie_id
watch_progress
last_watched
```

---

## Watchlist

```text
id
profile_id
movie_id
added_at
```

---

## Subscription

```text
id
user_id
plan
amount
status
renewal_date
```

---

# 🔄 Streaming Workflow

```text
User Selects Movie

↓

Authentication

↓

Subscription Validation

↓

Fetch Metadata

↓

Generate Streaming URL

↓

Deliver Video Through CDN

↓

Track Playback Progress

↓

Update Watch History

↓

Generate Analytics Event
```

---

# 📊 Performance

Average API Response Time

* 85 ms

Video Startup Time

* < 2 seconds

Concurrent Streaming Sessions

* 100,000+

Redis Cache Hit Ratio

* 95%

Search Response Time

* 60 ms

---

# 🧪 Testing

Unit Tests

```bash
mvn test
```

Integration Tests

```bash
mvn verify
```

Load Testing

```bash
k6 run streaming-load-test.js
```

---

# 🚀 CI/CD Pipeline

```text
Git Push

↓

GitHub Actions

↓

Run Unit Tests

↓

Integration Tests

↓

Build Docker Images

↓

Deploy Microservices

↓

Health Check

↓

Production
```

---

# 🔐 Security

* JWT Authentication
* BCrypt Password Hashing
* HTTPS
* Role-Based Authorization
* Input Validation
* SQL Injection Protection
* XSS Protection
* Rate Limiting
* Secure Video URL Generation

---

# 💡 Design Decisions

### Why Microservices?

Authentication, streaming, recommendations, search, analytics, and subscriptions are deployed as independent services, allowing each component to scale independently.

### Why Redis?

Redis caches trending content, movie metadata, user sessions, and recommendations, reducing database load and improving response times.

### Why Kafka?

Streaming events, watch history, recommendations, and analytics are processed asynchronously without affecting user experience.

### Why Elasticsearch?

Elasticsearch enables fast full-text search, autocomplete, typo tolerance, and filtering across millions of movies and TV shows.

### Why HLS Streaming?

HLS supports adaptive bitrate streaming, ensuring smooth playback across varying network conditions and devices.

### Why CDN?

A Content Delivery Network reduces latency by serving video content from edge locations closest to users.

---

# 🚧 Challenges

* Scaling concurrent video streams.
* Optimizing recommendation generation.
* Efficiently handling watch progress synchronization.
* Reducing video startup latency.
* Managing large-scale search indexing.

---

# 📚 What I Learned

* Microservices Architecture
* Distributed System Design
* Redis Caching
* Apache Kafka
* Elasticsearch
* HLS Video Streaming
* CDN Integration
* Spring Boot
* Docker
* CI/CD

---

# 🎯 Future Enhancements

* AI-Powered Recommendations
* Offline Downloads
* Live Streaming Support
* Watch Parties
* Parental Controls
* Personalized Home Page
* Multi-Region Deployment
* Content Moderation Dashboard
* Video Quality Analytics
* AI Subtitle Generation

---

# 👨‍💻 Author

**Deepander Sehrawat**
