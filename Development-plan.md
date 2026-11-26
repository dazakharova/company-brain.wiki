## Proposed development setup

#### Technologies
- **Client**: Electron with plain HTML, CSS, and JavaScript.
- **Backend**: FastAPI.
- **Database**: MariaDB (reusing the database technology already installed in the provided server environment).

#### Local development
- Electron runs directly on each developer’s computer.
- FastAPI and MariaDB run in separate Docker containers, managed through Docker Compose.
- Each developer has an independent local database.
- Shared configuration and pinned versions keep development environments consistent.

#### Server deployment

The reverse proxy, backend API, and database run directly in three separate LXC containers. Docker is not required on the servers.

#### Development data and interface

Development starts with seeded customer records in MariaDB. Importing the supplied files will be implemented later.

Initial screens use a simple, functional interface. Visual design will be refined afterwards.

#### First milestone

Customers list and search working end-to-end:

**Electron → FastAPI → MariaDB**

Users can view customers and search by organisation name or customer ID.

#### Task organisation

Client, backend, database, and environment tasks are developed in parallel where possible. The client can temporarily use mock API responses until the real endpoints are available. Dependencies are recorded in the GitHub issues.