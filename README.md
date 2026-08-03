# Choraeon

**Open-source, self-hostable infrastructure for preserving and extending online experiences for legacy Just Dance games.**

Choraeon is a modular platform that allows communities, preservation groups, developers, and independent operators to run their own compatible online services for legacy Just Dance clients.

The project is built around a simple principle: preserving a legacy online experience should not require depending on one central server. Anyone should be able to deploy Choraeon, choose the clients and features they want to support, adapt the platform to their community, and operate the resulting service on infrastructure they control.

## One platform, many independent servers

Choraeon is designed for more than a single official deployment. The same open-source foundation can power:

- a private server for a small group;
- a community-operated public server;
- a preservation or protocol-research environment;
- a customized server with its own catalog, policies, branding, and integrations;
- a geographically distributed service for a large player base;
- experimental experiences built as extensions instead of changes to the legacy core.

Operators remain in control of their deployment, data, content sources, access rules, and infrastructure. Choraeon does not require a permanent connection to a central Choraeon service.

## What Choraeon provides

Choraeon is designed as a complete foundation for legacy online-service preservation:

- **Compatibility Edge** — identifies each game client and exposes the discovery and service contracts it expects.
- **Compatibility Registry** — keeps game, SKU, platform, region, protocol version, and capabilities explicit for every supported client.
- **Identity and Profiles** — provides an independent foundation for accounts, player profiles, progression, and operator-defined authentication policies.
- **Canonical Catalog** — represents maps and related metadata independently from any one game version or legacy wire format.
- **Legacy Projections** — translates canonical data into the exact structures required by each compatible client.
- **Media Delivery** — stores and distributes packages and media through verifiable, content-addressed objects and cache-friendly delivery paths.
- **Community Services** — provides modular foundations for leaderboards, sessions, events, and other online features where a compatible client requires them.
- **Administration** — gives operators a unified way to manage compatibility, catalogs, users, content, policies, and deployment health.
- **Extension Interfaces** — allows custom modules, adapters, and integrations without coupling them permanently to the legacy compatibility core.

## Compatibility by exact client

Legacy games often differ by release, platform, region, SKU, and protocol generation. Choraeon treats those differences as first-class compatibility boundaries instead of assuming that one response will work everywhere.

Each supported Just Dance client receives the contracts and projections defined for its exact identity. Client-provided identifiers remain intact, unknown combinations fail safely, and platform-specific behavior stays isolated behind adapters. This approach makes the platform easier to verify, extend, and maintain as support grows.

## Built to scale with its community

Choraeon is designed to scale without forcing every operator into the same topology.

| Deployment | Intended topology | Typical use |
| --- | --- | --- |
| Personal | A single machine with local services and storage | Development, research, preservation, and private play |
| Community | One or more VPS instances with separated application, database, and media services | Clubs, regional communities, and public servers |
| Large-scale | Horizontally replicated services, distributed state, object storage, caching, and edge delivery | High-availability public infrastructure and large player populations |

The architecture separates latency-sensitive APIs, persistent state, event processing, and large immutable media. Stateless services can be replicated horizontally, while PostgreSQL, Redis, NATS JetStream, S3-compatible storage, and CDN layers can be introduced as demand grows. A deployment can therefore begin simply and expand without replacing its compatibility contracts or surrendering control of its data.

```mermaid
flowchart TB
    Clients["Legacy Just Dance clients"] --> Edge["Choraeon Edge"]
    Edge --> Services["Modular online services"]
    Services --> Data["Identity, catalog, and state"]
    Services --> Media["Content-addressed media"]
    Operators["Independent operators"] --> Services
```

## Open source by design

Choraeon is open source so that its behavior can be inspected, reproduced, audited, modified, and preserved by the community.

This model allows operators to:

- host the complete platform on infrastructure they choose;
- fork the project and change its behavior for their own goals;
- build new adapters, modules, administration tools, and deployment targets;
- review how compatibility decisions and protocol transformations work;
- preserve both the software and the knowledge required to operate it;
- contribute improvements without depending on a private implementation.

Public source code, versioned contracts, deployment definitions, technical documentation, and reproducible infrastructure are part of the platform—not optional extras.

## Choraeon Online

[choraeon.online](https://choraeon.online) is intended to be the project's public reference deployment. It will use the same open-source platform available to independent operators and provide a transparent environment for demonstrating compatibility, testing integrations, and documenting real-world operation.

Choraeon Online is a public implementation of the project, not a mandatory control plane. Self-hosted and independently modified deployments remain first-class uses of Choraeon.

## Project principles

1. **Open ownership** — communities must be able to operate and preserve their own servers.
2. **Exact compatibility** — every client is handled according to its observed game, platform, region, SKU, and protocol contracts.
3. **Modular architecture** — compatibility, identity, catalog, media, community services, and administration evolve independently behind stable interfaces.
4. **Portable deployments** — the platform can run locally, on a VPS, in containers, or across distributed infrastructure.
5. **Horizontal scalability** — services can be replicated and media can be delivered through object storage and edge caches.
6. **Verifiable behavior** — protocol knowledge, transformations, schemas, and operational definitions remain inspectable and reproducible.
7. **Extensibility without fragmentation** — custom features belong in modules and adapters wherever possible, preserving a stable legacy core.
8. **Operator control** — every deployment defines its own policies, integrations, content sources, and community model.

## Get involved

Choraeon welcomes protocol research, compatibility observations, documentation, infrastructure work, testing, security improvements, client adapters, administration tools, and new extensions.

Whether you want to operate a server, preserve a legacy client, develop a new module, or help document an old protocol, the goal is the same: keep these online experiences understandable, reproducible, and available to the communities that value them.

---

Choraeon is an independent community project. Just Dance and related names and trademarks belong to their respective owners.
