# Serenity Soule Studio | Operations ERP

**Role:** Founder, sole creator and developer of Serenity Soule  
**Project type:** Independent full-stack business application for my own business venture  
**Status:** Application code and documented modules exist; live production operations and performance have not been represented as verified.

## Interactive demonstration

**[Launch the Serenity Soule Studio ERP demo](https://alexlangenderfer.github.io/professional-portfolio/)**

Explore dashboard, members, wig inventory, rotations, returns, refurbishment, vendors, materials inventory, QC testing, donations, example pricing parameters and audit logs. Search, view, edit and create fictional records and exercise selected lifecycle transitions. The demonstration uses isolated browser-session data and does not connect to any live backend or payment service. It is an interactive adaptation of the original application, not a deployment of its complete private React/Express system or a production-security demonstration.

## Problem

A membership-based product business needs coordinated inventory, member administration, lifecycle scheduling, quality controls, billing rules and management visibility. Disconnected spreadsheets can make it difficult to preserve context and control each handoff.

## Solution

I developed an integrated operations application around the business model I designed. Its documented modules include a management dashboard, member management, inventory, lifecycle tracking, rotations, returns, refurbishment, vendor records, quality testing, social impact records, configurable business rules and audit logs.

## Architecture

```mermaid
flowchart LR
    UI[React application] --> API[Express API]
    API --> B[Operational business logic]
    B --> D[Data layer]
    API --> I[External integrations]
    UI --> R[Operational reporting]
```

- React and Vite frontend; Tailwind CSS
- Node.js and Express backend, REST API structure
- Supabase integration, Stripe integration and Swagger tooling reflected in dependencies
- Operational data modeling, validation, reporting pages and audit-log functionality represented in repository structure
- Deployment and operational scripts documented in the private repository

## My contribution as founder and sole developer

Serenity Soule was my own venture. I conceived its business concept and model, authored its content, and developed its digital ecosystem myself; this was not a client engagement.

I originated the business concept, created its operating model and content, and independently developed the software. I translated business workflows into application modules, data relationships, interface designs and operational rules.

## Skills demonstrated

Requirements engineering, systems thinking, full-stack development, API design, data modeling, workflow design, inventory lifecycle management, financial operations, reporting, documentation and deployment planning.

The source is private. The architecture above is a deliberately simplified public illustration, not a production topology or security certification. No credentials, business-sensitive rules, database records or operational secrets are included.
