# Foto Event Platform Architecture Plan

## Overview
This document outlines a full-stack plan to deliver a photo discovery and commerce platform covering backend APIs, AI pipelines, PWA frontend, payments/compliance, and observability.

## Backend
- **API stack:** FastAPI with async SQLAlchemy, OAuth2 JWT auth, role-based access (user/photographer/admin).
- **Database models:**
  - Users (id, email, roles, consent flags, retention dates).
  - Events (metadata, schedule, location, upload windows).
  - Photos (S3 key, CDN URL, embeddings, watermark status, EXIF/ocr fields, owner, visibility flags).
  - Orders (cart items, price, currency, payment provider info, receipts, audit trail).
  - Jobs/Tasks (type, payload, status, timings) for pipeline observability.
- **Storage:** Media stored in S3-compatible bucket; signed URL upload/download, CDN fronted for delivery.
- **Queues:** Redis/Sidekiq or RabbitMQ with dedicated workers for ingest, AI inference, watermarking, and delivery to vector DB.

## AI Pipeline
- **Face embeddings:** Utilize face recognition model (e.g., ArcFace derivative) generating normalized vectors; store in vector DB (e.g., pgvector or Qdrant).
- **Bib OCR:** OCR on bib numbers using specialized OCR (PaddleOCR/Tesseract) with cropping heuristics; persist bib text and bounding boxes.
- **Fusion:** Combine face and bib scores via weighted sum; rerank with recency and photographer quality metadata.
- **Batch processing:** Worker consumes upload events, writes embeddings to vector DB, triggers re-index when model updates.

## Frontend PWA
- **Flows:**
  - Selfie search: capture/upload selfie, run face search, display ranked gallery with filters and watermark overlays.
  - Bib search: text input or OCR capture of bib number to query OCR-index.
  - Gallery: filtering by event, photographer, price tier; lazy loading; watermark overlay; share links.
  - Cart/checkout: add photos/sets, apply promo codes, checkout via Stripe/PayPal; download links gated on receipt.
- **Dashboard (photographers):** Upload photos, view processing status, re-run AI, manage pricing/visibility.

## Payments & Compliance
- **Payments:** Stripe + PayPal integrations (checkout sessions, webhooks). Generate receipts/PDF invoices; store payment intents and provider references on orders.
- **GDPR:** Consent capture per user/event, retention policies with scheduled deletion, right-to-be-forgotten workflow removing embeddings, photos, and logs; audit log of access and processing events.

## Observability
- **Logging:** Structured JSON logging (request id, user id, event id). Worker logs include job id, durations, retries.
- **Metrics:** Precision/recall of search (via labeled feedback), latency per pipeline stage, queue depths; exported via Prometheus.
- **Alerts:** Thresholds on queue latency, failed jobs, and payment webhook errors; daily sales and conversion reports.

## Next Steps
1. Scaffold FastAPI project with async DB migrations and pgvector integration.
2. Provision S3-compatible bucket and CDN; implement signed upload/download helpers.
3. Stand up Redis/RabbitMQ and worker service with separate dependency set.
4. Define PWA shell (React/Vite) with offline caching, camera permissions, and watermark rendering.
5. Integrate payments sandbox flows; add webhook handlers to update orders and receipts.
6. Implement GDPR workflows and admin dashboards for audit/retention.
7. Add Prometheus/Grafana stack and alerting rules based on metric thresholds.
