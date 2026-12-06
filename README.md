# Corporate Website & Membership Platform — Engineering Reflection

As a Full-Stack Engineer at Shanghai Fanci, I worked on the company’s bilingual website and member platform. The company keeps the commercial platform’s source code private. This reflection covers how I translated service pricing into four estimators and checked that members could download only the files assigned to them.

[Engineering tickets](TICKETS.md)

## My Contributions

- Migrated service details into the bilingual Next.js site and built enterprise service tabs for switching between categories.
- Built separate fee estimators for bookkeeping, corporate changes, tax services and permits. Their inputs capture different quoting conditions, including workload, region, optional work and training headcount.
- Connected the member session and resource metadata to PostgreSQL through Prisma. Implemented the download flow around the signed-in member and their assigned documents.
- Verified the flow with separate test accounts to cover a successful download, an unauthenticated request and a request from a different member.

## Overview

The website served two audiences. Prospective clients needed a clear way to browse the company’s services. Existing clients needed to sign in and access documents assigned to their account.

## Business Challenge

Public navigation and private file delivery had to coexist in one website. Staff published materials in the operations portal, and members retrieved them through the website. That made authorisation part of the file delivery path itself. A member’s ability to see a dashboard or a link could not determine which files the server would return.

## Tech Stack

Next.js App Router, React, TypeScript, Prisma, PostgreSQL, server-side sessions and private file storage.

## System Architecture

```mermaid
flowchart LR
    V[Public visitor] --> P[Public service pages]
    M[Member] --> W[Member site] --> A[Session and ownership check]
    A --> D[Prisma and PostgreSQL metadata]
    A --> F[Private file storage]
    O[Staff portal] --> D
    O --> F
```

## Engineering Decisions

I kept structured metadata in PostgreSQL and file contents in a private storage directory. The metadata could answer which member owned a file and what it was for. The application could then return the file through a server route after checking the session, member ownership and whether the file belonged in the download area. This made the request itself enforce the same business rule as the member view. The trade-off was that backups and restores had to cover both file storage and the database.

On the public site, the calculators show the selected items and their effect on the total. This lets visitors understand an estimate before contacting staff, with controls specific to each service.

## Technical Challenges

A successful sign-in only proves identity. Each file request still needs to prove ownership. I used a database lookup scoped to both the requested resource and the authenticated member. In local checks, an owner could download the assigned file, a different member received a generic missing-file response and anonymous requests were rejected. This kept the outside response consistent for missing and unauthorised records.

## Outcomes

**Delivered.** Visitors could use bilingual service pages and four estimators to review services and fee components. Members could download resources assigned to their accounts.

**Verified.** Local checks covered owner, other-member and anonymous download requests. Deployment checks covered sign-in and an actual download. Support time and member uptake were not measured.

## Reflection

- **Keep business examples alongside estimator rules.** I would agree on one input and expected fee breakdown for each calculator with the service team. Rate or option changes could then be checked against line items, totals and both language versions.
- **Include file delivery in release and restore checks.** I would test staff assignment, owner download, denial for a second account and session revocation. A restore check would also exercise a valid metadata record whose file is missing, so the two storage layers can be verified together.
