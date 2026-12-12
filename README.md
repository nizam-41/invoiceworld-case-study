# InvoiceWorld technical case study

InvoiceWorld is a live commercial SaaS for GST billing and inventory management. This repository contains public technical documentation. The application source code is private.

## Project overview

I independently developed, deployed, and maintain InvoiceWorld for paying local retail vendors. A shared application serves multiple tenants and keeps each tenant’s data isolated.

## Business use case

Retail vendors use InvoiceWorld to manage billing and stock as part of the same workflow. They can record advance orders, process refunds, and generate PDF invoices.

## Application features

| Area | Capabilities |
| --- | --- |
| Billing | GST billing, advance orders, refund management, and PDF invoices |
| Inventory | Inventory and stock management |
| Tenancy | Multi-tenant functionality and tenant-level data isolation |
| Operations | Secure file storage and backup and recovery |

## Technology stack

| Technology | Role |
| --- | --- |
| AWS EC2 | Application hosting |
| Linux | Server operating system |
| PHP | Application runtime |
| SQLite | Application database |
| Cloudflare Tunnel | Connectivity between the public site and the application origin |

## High-level system architecture

```mermaid
flowchart TD
    V["Retail vendor browser"] --> T["Cloudflare Tunnel"]
    T --> A
    subgraph H["AWS EC2 running Linux"]
        A["InvoiceWorld PHP application"]
        D["SQLite database"]
    end
    A --> D
    A --> F["Secure file storage"]
```

The diagram shows the application’s main dependencies. The location and layout of file storage are omitted.

## AWS infrastructure and deployment

InvoiceWorld runs on Linux hosted on AWS EC2. I manage the EC2 infrastructure, application deployments, and production troubleshooting.

## Linux server administration

I administer the Linux host, support application deployments, and investigate application and infrastructure issues. These responsibilities cover the operating environment that runs the PHP application.

## Cloudflare Tunnel integration

Cloudflare Tunnel provides connectivity between the public application and its origin. I maintain the tunnel as part of operating the service.

## Multi-tenant data isolation

Retail vendors share the SaaS application while their data is isolated at the tenant level. The public documentation describes that boundary at a high level.

## Application security

My operational work includes application security testing, tenant isolation, and secure file handling. The case study describes the controls by purpose and leaves implementation and test details under review.

## Database management

InvoiceWorld uses SQLite. I manage database maintenance, backups, restoration workflows, and related troubleshooting.

## Secure file storage

The application includes secure file storage. I maintain file handling as part of operating InvoiceWorld. The storage backend and authorization design are pending review for public documentation.

## Backup and recovery

I maintain database backup and restoration workflows. Backup frequency, retention, restore verification, and recovery objectives are pending review for public documentation.

## Infrastructure maintenance

I maintain application deployments, the Linux and EC2 environment, and Cloudflare Tunnel connectivity. I troubleshoot issues across the application, database, and infrastructure.

## My responsibilities as independent developer and operator

- Develop and maintain billing, inventory, and tenant functionality.
- Deploy the application and administer its hosting and connectivity.
- Maintain database backups and restoration workflows.
- Perform application security testing and troubleshoot operational issues.

## Lessons learned

- Include tenant boundaries in the review of every feature that reads, writes, or exports data.
- Treat recovery as its own workflow. A backup artifact and a verified restore answer different operational questions.
- Use a high-level architecture diagram to communicate how requests reach the application while keeping operational configuration private.

### Details pending author review

The deployment and rollback process, tenant isolation mechanism, file storage design, and backup verification details need author confirmation before further public documentation.

## Live website

[Visit InvoiceWorld](https://invoiceworld.in)

## Author and LinkedIn profile

**Nizamuddin SK** · [LinkedIn](https://www.linkedin.com/in/nizam-2m/)
