# Architecture overview

Tikiyatna is a mobile-first academic ticketing platform using a service-oriented design. This page describes the architecture conceptually; it intentionally omits private implementation, credentials, network configuration and deployment details.

## Architectural layers

| Layer | Responsibility |
| --- | --- |
| Mobile client | Presents event listings, seat selection, queue status and digital tickets. |
| API gateway | Provides a consistent entry point to backend domain services. |
| Authentication | Manages sign-in and user identity. |
| Event management | Organizes sporting events and seating information. |
| Ticket management | Coordinates reservations, ticket lifecycle and validation. |
| Queue management | Handles virtual queue participation and status updates. |
| Supporting services | Python components explore complementary application capabilities. |
| Persistence and caching | PostgreSQL stores structured data; Redis supports caching and queue-related operations. |

## Communication model

The Flutter client communicates with the gateway through HTTP-based APIs. Backend domain services exchange requests when a workflow requires information from another service. WebSocket communication provides a mechanism for live notifications and queue status.

The separation of responsibilities is intended to make the application easier to evolve and reason about, especially when coordinating reservations and managing demand.

## Design themes

- Separation of business domains and service responsibilities.
- API-driven interaction between mobile and backend layers.
- Consistency considerations for ticket availability and reservations.
- Real-time feedback during a virtual queue.
- Authentication and role-based access concepts.
- Containerized development with Docker Compose.

This is a conceptual account of an academic project. It does not establish production readiness, scale, security guarantees or performance benchmarks.
