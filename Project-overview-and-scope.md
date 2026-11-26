# Project overview and scope

## Description

Company Brain is an internal application for support technicians at the fictional Ember Island IT Services company. It connects customer records, laptops, support agreements, previous tickets, and support guides.

## Objectives

- Help technicians quickly find related support information.
- Make current agreements and published guidance easy to identify.
- Deliver a working desktop client and backend deployed across three Proxmox LXC containers.

## MVP

- Search customers by organisation name or customer ID.
- Find laptops by device ID and identify their customer.
- View customer details, related laptops, agreements, and tickets.
- View laptop details and linked tickets.
- View agreement metadata and validity periods, and open agreement PDFs.
- Search support guides by keyword and display the current published version with formatted content and working links.

Records must retain their customer relationships. Tickets may exist without a linked laptop.

The supplied data includes CSV customer/device records, JSON tickets, PDF agreements, and Markdown guides.

## Optional features

- RAG question answering with links to supporting sources.
- A Markdown wiki for editing and publishing guides.
- An additional browser frontend using the same backend.

Optional features will be considered after the MVP works.

## Planned architecture

Based on the deployment example in the project specification:

```mermaid
flowchart LR
    Client["Electron desktop client"]
    Proxy["LXC 1<br/>Reverse proxy"]
    API["LXC 2<br/>FastAPI backend"]
    DB["LXC 3<br/>MariaDB"]

    Client -->|HTTP API requests| Proxy
    Proxy --> API
    API -->|SQL| DB
```

## First milestone

Customers list and search working end-to-end:

**Electron → FastAPI → MariaDB**

Development starts with seeded customer records. File importing will follow later.

## Project requirements

Use Git for collaboration and maintain a shared backlog with task owners and status. Keep architecture, API, setup, and deployment documentation current.

AI assistance is allowed. Every team member must understand the overall system and be able to explain the implementation and verification.