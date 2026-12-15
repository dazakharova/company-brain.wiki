# Company Brain

Company Brain is a desktop application that brings customer, laptop, support
ticket, agreement, and guide information together for IT support staff.
It helps a technician find connected information during a support call.

## What the application does

- Search customers and laptops, then open their details.
- Identify a laptop's customer and inspect support-ticket history.
- View customer agreements and open their original PDFs.
- Search and read support guides, with revisions selected by publication status
  and effective dates.

For example, when laptop **LT-1042** fails on a Friday evening, the technician
can identify its owner, read the agreement's loan-device terms, and find the
after-hours support procedure.

## Application layers

<img width="2000" alt="image" src="https://github.com/user-attachments/assets/68286b0e-c024-4493-a835-3504c423b5d3" />


--- 


The **Electron renderer** displays the interface. A limited **preload bridge**
connects it to the **main process** through IPC. The main process makes HTTPS
requests through **Nginx**, which terminates TLS and proxies internal HTTP to
**Uvicorn/FastAPI**.

FastAPI route handlers call data-access functions, which use **PyMySQL** to
query **MariaDB**. Agreement PDFs are served from files on the API container.
The arrows represent calls and results or requests and responses.

The deployed server uses three Proxmox LXC containers: **cb-proxy**, **cb-api**,
and **cb-db**. The public address `vamk.net:33001` is forwarded by the school
to Nginx. Local development uses Docker Compose.

## How data enters the system

An administrator imports customers, laptops, and agreement metadata from CSV,
tickets from JSON, and guides from Markdown with YAML metadata. The importer
validates inputs and relationships, compares records by ID, and saves changes
in one database transaction. A dry run previews changes.

PDFs are copied separately into document storage before importing their metadata.
MariaDB stores their relative paths, while guide content and revision metadata
are stored directly in the database.

## Further documentation

- [Installation and getting started](https://github.com/dazakharova/company-brain/blob/main/README.md)
- [Documentation index](https://github.com/dazakharova/company-brain/blob/main/docs/README.md)
- [Deployment, operation, and known limitations](https://github.com/dazakharova/company-brain/blob/main/docs/deployment.md)
- [Database schema](https://github.com/dazakharova/company-brain/blob/main/docs/mvp-database-schema.md)
- [Data import](https://github.com/dazakharova/company-brain/blob/main/docs/data-import.md)
