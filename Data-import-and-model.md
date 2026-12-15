# Data import and model

## How data enters the system

<img width="1920" alt="image" src="https://github.com/user-attachments/assets/bfaa96b1-1ab2-47b0-ad3a-62b52b2dd9ec" />

---


- **Inputs:** CSV for customers, laptops, and agreement metadata; JSON for
  tickets; Markdown with YAML metadata for guide revisions.
- **Import:** an administrator runs the importer on cb-api. It validates fields
  and relationships, compares records by ID, and saves changes in one database
  transaction. A dry run previews changes without saving.
- **PDFs:** copied separately into document storage on cb-api. The importer
  checks the referenced files; MariaDB stores their metadata and relative paths.

## How the data is connected

<img width="1440" alt="image" src="https://github.com/user-attachments/assets/f4d2f76f-0223-46b9-be25-fa4340a778f7" />

---


- **Customers** are linked to laptops, agreements, and tickets through stable IDs.
- **Tickets** always belong to a customer and can optionally reference a laptop
  belonging to that same customer.
- **Agreements** store metadata and a relative path to the original PDF on cb-api.
- **Guide revisions** are identified by guide ID and version. Status and effective
  dates determine availability; drafts are excluded from normal retrieval.

Only selected fields are shown. `PK` means primary key, `FK` means foreign key,
and `0..*` means zero or more related records.


