# Serenity Soule | Member Portal

**Role:** Sole product designer and developer  
**Project type:** Independent member-facing web application  
**Status:** Source and supporting infrastructure artifacts exist; production adoption has not been verified.

## Objective

Give members a dedicated interface to manage their membership and interact with the service, instead of relying exclusively on manual correspondence.

## Implemented application structure

- Member dashboard, login, onboarding, password reset and support page components
- React routing, Vite build tooling and responsive styling
- Supabase client integration, database migrations and row-level security policy migrations
- Stripe checkout, billing portal and webhook function artifacts
- Express server and deployment workflow

## Architecture

```mermaid
flowchart LR
    Member --> Portal[React member portal]
    Portal --> Auth[Authentication and data services]
    Portal --> Billing[Subscription integration]
    Billing --> Events[Payment event handling]
```

## My contribution

I independently defined the customer journey, application requirements and interface, and developed the member-facing solution as part of the broader Serenity Soule ecosystem.

## Skills demonstrated

Frontend application development, authentication-aware design, relational data and migrations, integration development, subscription workflows, responsive design and deployment configuration.

This case study contains no endpoints, keys, member data or proprietary source. Security controls and integrations are described as code artifacts, not as independently certified or production-tested results.
