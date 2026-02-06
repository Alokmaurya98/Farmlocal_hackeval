FarmLokal Backend Service
Project Summary

This repository contains a backend service developed for the FarmLokal backend assignment.
The goal of the project is to demonstrate backend engineering practices such as scalability, fault tolerance, and efficient API design in a hyperlocal marketplace context.

Technology Stack

Node.js with TypeScript

Express.js

MySQL

Redis

Axios

System Architecture

RESTful APIs built using Express

MySQL as the primary data store for product and transactional data

Redis used for:

OAuth access token storage

Distributed locks for concurrency control

API-level response caching

Idempotency support for webhook processing

Authentication (OAuth 2.0 – Client Credentials Flow)

Implements OAuth 2.0 client credentials grant

Access tokens are cached in Redis with an expiry time

A Redis-based locking mechanism prevents duplicate token refresh requests

Tokens are refreshed automatically before expiration

Third-Party API Integrations
External API A (Synchronous)

Configured request timeouts

Automatic retries with exponential backoff

Designed to gracefully handle intermittent failures

External API B (Webhook Driven)

Webhook callback endpoint implemented

Redis-backed idempotency key handling prevents duplicate processing

Supports safe retry logic from the provider

Product Catalog API
Endpoint
GET /api/products

Capabilities

Cursor-based pagination for large datasets

Server-side sorting and filtering

Optimized MySQL queries with indexes

Redis-based response caching for frequently accessed data

Performance Approach

Cache-first strategy using Redis

Reduced database access per request

Proper indexing on high-cardinality columns

Structured to handle datasets of 1M+ product records

Reliability & Scalability Considerations

Redis-backed caching and locking

Defensive handling of third-party API errors

Designed for horizontal scalability

Design Trade-offs

TTL-based cache invalidation chosen for simplicity

OAuth provider mocked to emphasize backend design

Large dataset behavior simulated instead of loading a full-scale production dataset

Running the Project Locally
npm install
npm run dev
