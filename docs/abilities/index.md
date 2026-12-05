# Abilities Subsystem

- [srs.md](srs.md) — Reference requirements for the Abilities API surface (read / preview / write / reset / post-seo)
- [architecture.md](architecture.md) — Architecture views, ADRs, constraints, and risks for ability registration and delegation
- [developer-documentation.md](developer-documentation.md) — API reference for the 21 gregius-optimizer abilities, schemas, and permission gates

The abilities subsystem is cross-cutting: it exposes the deterministic surface of
the other subsystems (robots, llms, sitemap, schema, social cards, per-post SEO
meta) as WordPress Abilities. See also: [robots](../robots/), [llms](../llms/),
[sitemap](../sitemap/), [schema](../schema/), [social-cards](../social-cards/).
