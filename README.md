<h1 align="center">TIKIYATNA</h1>
<p align="center">Sports Event Ticketing Platform</p>

<p align="center">
  <strong>Academic team project · Public documentation · Private source code</strong>
</p>

---

## Overview

Tikiyatna is a mobile-first sports ticketing platform designed to support the complete event ticketing journey: discovering events, selecting seats, joining a virtual queue, reserving tickets and validating them at entry.

The project explores a distributed software architecture with separate domain services, a mobile client and real-time communication. This repository presents the engineering design and functionality at a high level.

## Main capabilities

| Capability | Description |
| --- | --- |
| Event discovery | Browse sports events, stadiums and seating sections. |
| Ticket reservations | Select available seats and manage ticket reservations. |
| Virtual queue | Coordinate access during periods of high demand. |
| Digital tickets | Generate QR-code tickets and support ticket validation. |
| Ticket resale | Explore a controlled ticket resale workflow. |
| Real-time updates | Deliver queue and ticket notifications to the app. |
| Administration | Manage events and support operational ticket validation. |

## Technology stack

| Layer | Technologies |
| --- | --- |
| Mobile application | Flutter, Dart, Riverpod, Dio |
| Backend | Java, Spring Boot, REST APIs, API Gateway |
| Supporting services | Python |
| Data storage and caching | PostgreSQL, Redis |
| Real-time communication | WebSocket |
| Service integration | Feign, Resilience4j |
| Authentication | JWT, role-based access concepts |
| Development infrastructure | Docker, Docker Compose, Maven, Git |

## Architecture

```mermaid
flowchart TD
    F["Flutter mobile application"] --> G["API gateway"]
    G --> A["Authentication service"]
    G --> E["Event service"]
    G --> T["Ticket service"]
    G --> Q["Queue service"]
    A --> P[("PostgreSQL")]
    E --> P
    T --> P
    Q --> R[("Redis")]
    Q -. "Live updates" .-> F
```

The diagram is a simplified conceptual overview, not a deployment or network topology.

- [Architecture overview](docs/architecture.md)
- [Application workflows](docs/features.md)

## Project access

This repository contains **documentation only**. The application source code remains in a separate private repository.

[View private source repository](https://github.com/oussamara-exe/Projet_Flutter_TIKIYATNA) — available only to authorized collaborators. GitHub may display a not-found or access-denied page to visitors without permission.

For questions about the project or requests for access, contact **[Oussama — project lead and repository owner](https://github.com/oussamara-exe)** through his GitHub profile. Access is subject to approval.

## Project status

Tikiyatna is an academic team project, not a publicly deployed ticketing service. This overview does not grant a license to the private application code or imply that the project has been independently security audited.

