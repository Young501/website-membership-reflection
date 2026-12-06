# Corporate Website & Membership Platform — Engineering Reflection

As a Full-Stack Engineer at Shanghai Fanci, I worked on the company’s bilingual website and member platform. The company keeps the commercial platform’s source code private. This reflection covers how I translated service pricing into four estimators and checked that members could download only the files assigned to them.

**Related system:** [Operations Management Portal](https://github.com/Young501/operations-portal-reflection) · [Engineering work log](TICKETS.md) — [MEMBER-02](TICKETS.md#member-02), [MEMBER-04](TICKETS.md#member-04), [MEMBER-05](TICKETS.md#member-05), [MEMBER-06](TICKETS.md#member-06), [MEMBER-07](TICKETS.md#member-07).

## My role

- Migrated bilingual service details into the Next.js site and built service navigation.
- Built four estimators for bookkeeping, corporate changes, tax services and permits, reflecting different workload and quoting conditions.
- Implemented the member session and resource delivery flow against PostgreSQL metadata and private storage.
- Checked owner, other-member and anonymous download requests, and verified member sign-in and actual downloading during deployment.

**Stack:** Next.js App Router, React, TypeScript, Prisma and PostgreSQL.

## Two audiences, one delivery system

```mermaid
flowchart TD
    V[Public visitor] --> P[Service pages and estimates]
    U[Member browser] --> A[Member application]
    A --> B{Request authorised?}
    B -->|No| E[Access or missing result]
    B -->|Yes| S[Serve assigned resource]
    S --> D[(Metadata)]
    S --> F[(Private files)]
    O[Separate staff application] --> D
    O --> F
```

## Design decisions

### Access is enforced at the request

The user interface can list only the documents assigned to the signed-in member, but the download request still needs its own authorisation. I scoped the server lookup to the requested resource and current member, with the eligible resource type as another condition. A generic missing-resource response reduces information disclosure for out-of-scope resources.

The recorded local checks covered a successful owner download, a request by a different member and an anonymous request. That is a stronger result than showing that a button disappears for another user; it does not constitute a complete security audit.

### Metadata and file contents have separate lifecycles

I used the database to describe ownership and resource metadata, while the files lived in private storage. This supports independent file delivery without putting the contents into the database. The cost is that backups and deployments must account for both layers. I checked sign-in, resource visibility and actual downloading after deployment rather than treating the public landing page as proof of success.

### Pricing is a business rule, not just a form

The four calculators have different inputs and fee conditions. I built visible line-item breakdowns so a visitor could understand why the estimated total changed. Separate flows made the service-specific requirements explicit. The long-term tension is that repeated interaction and calculation patterns may drift as service teams modify prices.

## Outcomes

The delivered website supported bilingual service information, four fee estimators and download of assigned member resources. Local access checks and deployment download checks are recorded. No support-cost or adoption figures are claimed.

## Reflection

For future rate changes I would evaluate a versioned, configuration-driven pricing model with clearly defined rule validation and service-specific extensions. I would keep representative worked examples agreed with the business team, because a perfectly functioning calculator can still quote the wrong amount if its commercial assumptions are wrong.

I would retain request-level authorisation and include the member download workflow in release and restore checks. A design that separates metadata and files needs a way to detect a missing object rather than leaving that discovery to a customer.
