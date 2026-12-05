---
type: DeveloperReference
title: "Developer Documentation — Abilities"
description: "API reference for the 21 gregius-optimizer abilities: names, input/output schemas, permission gates (manage_options / edit_posts / edit_post), annotations (readonly / idempotent), category seo, and MCP exposure."
subsystem: abilities
standard: "ISO/IEC/IEEE 26514:2022"
tags: [abilities, developerreference]
timestamp: 2026-12-05T00:00:00Z
---

# Developer Documentation — Abilities

**Standard:** ISO/IEC/IEEE 26514:2022

---

## Overview

The abilities subsystem registers the plugin's deterministic read / write /
preview / reset surface as WordPress Abilities (WP 6.9+). Every ability lives
under the `gregius-optimizer/` namespace, category `seo`, and is exposed for
REST discovery (`show_in_rest`) and MCP-adapter tool translation (`mcp`).

Source: `includes/class-gg-optimizer-abilities.php` (`GG_Optimizer_Abilities`).

**SRS reference:** `docs/abilities/srs.md` (ABIL-FR-01 through ABIL-QR-04)

The 21 abilities group as:

| Group | Count | Permission gate | Annotation |
|---|---|---|---|
| Read | 5 | `manage_options` (1 × `edit_posts`) | readonly |
| Preview | 3 | `manage_options` / `edit_post` | readonly |
| Write | 5 | `manage_options` | idempotent |
| Reset | 5 | `manage_options` | idempotent |
| Post-SEO | 3 | `edit_post` | readonly / idempotent |

---

## API Reference

### 1. Read Abilities

Read abilities delegate to a `gg-optimizer/v1` GET route and are annotated
`readonly`.

#### 1.1 `gregius-optimizer/get-robots-txt`

Label: **Get robots.txt** · Permission: `manage_options`

Returns the current robots.txt content, whether it is a custom override, and its public URL.

| Aspect | Value |
|---|---|
| Delegates to | `GET /gg-optimizer/v1/robots-txt` |
| Output | `{ content: string, has_custom: bool, robots_txt_url: string }` |
| Annotation | `readonly` |

#### 1.2 `gregius-optimizer/get-llms-override`

Label: **Get llms.txt override** · Permission: `manage_options`

Returns the stored llms.txt context override and the effective context (override or auto-generated).

| Aspect | Value |
|---|---|
| Delegates to | `GET /gg-optimizer/v1/llms-override` |
| Output | `{ llms_override: string, llms_context: string }` |
| Annotation | `readonly` |

#### 1.3 `gregius-optimizer/get-sitemap-config`

Label: **Get sitemap configuration** · Permission: `manage_options`

Returns the stored sitemap settings plus the available post types, taxonomies, users, and sitemap URLs.

| Aspect | Value |
|---|---|
| Delegates to | `GET /gg-optimizer/v1/sitemap-settings` |
| Output | `{ settings: object, post_types: array, taxonomies: array, users: array, sitemap_urls: object }` |
| Annotation | `readonly` |

#### 1.4 `gregius-optimizer/get-schema-config`

Label: **Get schema configuration** · Permission: `manage_options`

Returns the schema.org post-type defaults, organization settings, and the full type map.

| Aspect | Value |
|---|---|
| Delegates to | `GET /gg-optimizer/v1/schema-global-settings` |
| Output | `{ post_type_defaults: object, schema_org_settings: object, type_map: array }` |
| Annotation | `readonly` |

#### 1.5 `gregius-optimizer/get-feature-toggles`

Label: **Get feature toggles** · Permission: `edit_posts`

Returns the five feature toggles as booleans.

| Aspect | Value |
|---|---|
| Delegates to | `GET /gg-optimizer/v1/feature-toggles` |
| Output | `{ sitemap: bool, robots: bool, schema: bool, social_cards: bool, llms: bool }` |
| Annotation | `readonly` |

---

### 2. Preview Abilities

Preview abilities render output without persisting any setting and are annotated
`readonly`.

#### 2.1 `gregius-optimizer/preview-llms`

Label: **Preview llms.txt** · Permission: `manage_options`

Renders the full llms.txt with an optional context override, without saving.

| Aspect | Value |
|---|---|
| Delegates to | `POST /gg-optimizer/v1/llms-preview` |
| Input | `llms_override` (string, optional), `unsaved_toggles` (object, optional), `unsaved_descriptions` (object, optional) |
| Output | `{ llms_txt: string }` |
| Annotation | `readonly` |

#### 2.2 `gregius-optimizer/preview-schema`

Label: **Preview schema JSON-LD** · Permission: `edit_post`

Returns the schema.org JSON-LD for a post, without saving.

| Aspect | Value |
|---|---|
| Delegates to | `GET /gg-optimizer/v1/schema-preview` |
| Input | `post_id` (integer, required) |
| Output | JSON-LD `@graph` array |
| Annotation | `readonly` |

#### 2.3 `gregius-optimizer/preview-meta`

Label: **Preview social/meta tags** · Permission: `edit_post`

Returns the rendered social/meta preview (title, description, image, `og:*` and `twitter:*` tags) for a post, without saving.

| Aspect | Value |
|---|---|
| Delegates to | `POST /gg-optimizer/v1/meta-preview` |
| Input | `post_id` (integer, required); optional `metaTitle`, `metaDescription`, `metaImageId` (integer), `featuredMediaId` (integer), `excerpt`, `content` |
| Output | Rendered social/meta tag preview |
| Annotation | `readonly` |

> The backing route reads `postId`; the ability normalizes `post_id` → `postId`
> before delegation (`execute_preview_meta()`).

---

### 3. Write Abilities

Write abilities delegate to a `gg-optimizer/v1` POST route and are annotated
`idempotent`.

#### 3.1 `gregius-optimizer/update-robots-txt`

Label: **Update robots.txt** · Permission: `manage_options`

Sets the custom robots.txt content.

| Aspect | Value |
|---|---|
| Delegates to | `POST /gg-optimizer/v1/robots-txt` |
| Input | `content` (string) |
| Output | `{ success: true }` |
| Annotation | `idempotent` |

#### 3.2 `gregius-optimizer/update-llms-override`

Label: **Update llms.txt override** · Permission: `manage_options`

Sets the llms.txt context override, truncated at the `## Key Documents` line.

| Aspect | Value |
|---|---|
| Delegates to | `POST /gg-optimizer/v1/llms-override` |
| Input | `llms_override` (string) |
| Output | `{ success: true }` |
| Annotation | `idempotent` |

#### 3.3 `gregius-optimizer/update-sitemap-config`

Label: **Update sitemap configuration** · Permission: `manage_options`

Sets the sitemap settings after post-type / taxonomy / URL validation.

| Aspect | Value |
|---|---|
| Delegates to | `POST /gg-optimizer/v1/sitemap-settings` |
| Input | `settings` (object, required) |
| Output | `{ success: true }` |
| Annotation | `idempotent` |

#### 3.4 `gregius-optimizer/update-schema-config`

Label: **Update schema configuration** · Permission: `manage_options`

Sets the schema.org post-type defaults and, when provided, the organization settings.

| Aspect | Value |
|---|---|
| Delegates to | `POST /gg-optimizer/v1/schema-global-settings` |
| Input | `post_type_defaults` (object, required), `schema_org_settings` (object, optional) |
| Output | `{ success: true }` |
| Annotation | `idempotent` |

#### 3.5 `gregius-optimizer/update-feature-toggles`

Label: **Update feature toggles** · Permission: `manage_options`

Sets the feature toggles; unknown keys are dropped and values coerced to boolean.

| Aspect | Value |
|---|---|
| Delegates to | `POST /gg-optimizer/v1/feature-toggles` |
| Input | `toggles` (object, required) |
| Output | `{ sitemap: bool, robots: bool, schema: bool, social_cards: bool, llms: bool }` |
| Annotation | `idempotent` |

> Unlike the other writes, `update-feature-toggles` returns the stored toggles
> (the route's `get_all()` response), not `{ success: true }`.

---

### 4. Reset Abilities

Reset abilities clear the stored override so the feature's own fallback resolves
the default. They are net-new surface (no backing route) and annotated
`idempotent`.

| Ability | Clears | Output |
|---|---|---|
| `gregius-optimizer/reset-feature-toggles` | `feature_toggles` | `{ success: true }` |
| `gregius-optimizer/reset-robots-txt` | `robots_txt_content` | `{ success: true }` |
| `gregius-optimizer/reset-llms-override` | `llms_override` | `{ success: true }` |
| `gregius-optimizer/reset-sitemap-config` | `sitemap_settings` | `{ success: true }` |
| `gregius-optimizer/reset-schema-config` | `schema_post_type_defaults` + `schema_org_settings` | `{ success: true }` |

All five require `manage_options` and use `GG_Optimizer_DB::delete()` — they
never inline a default value.

---

### 5. Post-SEO Abilities

The post-seo trio operates on the plugin's own 15 `_gg_optimizer_*` post-meta
keys directly (no backing route), gated by `edit_post` on the target post.

The 15 fields: `meta_title`, `meta_description`, `meta_image`, `google_title`,
`google_description`, `og_title`, `og_description`, `og_image`, `twitter_title`,
`twitter_description`, `twitter_image`, `schema_subtype` (strings), plus
`include_in_llms`, `hide_from_search` (booleans), and `llms_description`
(string) — 13 strings and 2 booleans.

#### 5.1 `gregius-optimizer/get-post-seo`

Label: **Get post SEO overrides** · Permission: `edit_post`

Returns the stored (un-resolved) SEO overrides for a post across all 15 fields.

| Aspect | Value |
|---|---|
| Input | `post_id` (integer, required) |
| Output | 15 fields — strings carry stored value (`''` when unset), booleans as boolean (`false` when unset) |
| Annotation | `readonly` |

#### 5.2 `gregius-optimizer/update-post-seo`

Label: **Update post SEO overrides** · Permission: `edit_post`

Writes a partial set of overrides. Per provided field: `null` clears (deletes the
row), a non-null value writes (sanitized per registered type), an omitted field
is left untouched.

| Aspect | Value |
|---|---|
| Input | `post_id` (integer, required) + any subset of the 15 fields (string/boolean nullable) |
| Output | `{ success: true }` |
| Annotation | `idempotent` |

#### 5.3 `gregius-optimizer/reset-post-seo`

Label: **Reset post SEO overrides** · Permission: `edit_post`

Clears all 15 override fields so the resolver falls back to defaults.

| Aspect | Value |
|---|---|
| Input | `post_id` (integer, required) |
| Output | `{ success: true }` |
| Annotation | `idempotent` |

---

## Permission Matrix

| Capability | Abilities |
|---|---|
| `manage_options` | all reads except `get-feature-toggles`; `preview-llms`; all 5 writes; all 5 resets |
| `edit_posts` | `get-feature-toggles` |
| `edit_post` (target post) | `preview-schema`, `preview-meta`, `get-post-seo`, `update-post-seo`, `reset-post-seo` |

---

## Metadata Contract

Every ability publishes:

- `meta.show_in_rest = true`
- `meta.annotations`:
  - readonly abilities: `readonly = true`, `destructive = false`, `idempotent = true`
  - write/reset abilities: `readonly = false`, `destructive = false`, `idempotent = true`
- `meta.mcp`: `public = true`, `type = tool`

This enables REST discovery and MCP-adapter tool translation. The plugin does
not implement MCP transport directly.

---

## Integration Guide

### Discovery

```bash
curl -X GET https://example.com/wp-json/wp-abilities/v1/abilities
curl -X GET https://example.com/wp-json/wp-abilities/v1/gregius-optimizer/get-robots-txt
```

### Execution

```bash
curl -X POST https://example.com/wp-json/wp-abilities/v1/gregius-optimizer/update-robots-txt/run \
  -H 'Content-Type: application/json' \
  -d '{"input": {"content": "User-agent: *\nDisallow: /private/"}}'
```

### Post-SEO read / write

```bash
curl -X POST https://example.com/wp-json/wp-abilities/v1/gregius-optimizer/update-post-seo/run \
  -H 'Content-Type: application/json' \
  -d '{"input": {"post_id": 42, "og_title": "Shared title", "meta_description": null}}'
```

The example writes `og_title` and clears `meta_description`; every other field
is left untouched.

---

## Error Behavior

- Post-scoped abilities return a `WP_Error` for a missing `post_id`
  (`gg_optimizer_missing_post_id`, 400), a non-positive `post_id`
  (`gg_optimizer_invalid_post_id`, 400), or a non-existent post
  (`gg_optimizer_post_not_found`, 404) — see `extract_post_id()`.
- Route-backed abilities surface the delegated route's error as a `WP_Error`
  (mapped from the `WP_REST_Response` error data) — see `delegate_to_route()`.
- Registration no-ops when the Abilities API functions are unavailable.

---

## Troubleshooting

| Problem | Likely Cause | Solution |
|---|---|---|
| Ability missing from discovery | `wp_register_ability` unavailable (WP < 6.9), or `init()` not run | Confirm WP 6.9+ and that `GG_Optimizer_Abilities::init()` is hooked |
| Post-seo ability denied | User lacks `edit_post` on the target post | Grant edit capability on that post |
| Write returns the toggles, not `{ success }` | `update-feature-toggles` mirrors `get_all()` | Expected — it returns the stored toggles |
| Reset does not restore expected default | Feature fallback produces a different default | Check the feature's default-producing function |

---

## Traceability

| Ability / Contract | SRS Requirement |
|---|---|
| Read abilities | ABIL-FR-04, ABIL-DR-02 |
| Preview abilities | ABIL-FR-05, ABIL-DR-02 |
| Write abilities | ABIL-FR-06, ABIL-DR-05 |
| Reset abilities | ABIL-FR-07, ABIL-FR-10, ABIL-QR-04 |
| Post-SEO abilities | ABIL-FR-08, ABIL-FR-11, ABIL-DR-06, ABIL-DR-07 |
| Permission gates | ABIL-OR-02, ABIL-OR-03, ABIL-OR-04, ABIL-OR-05 |
| Metadata contract | ABIL-DR-01, ABIL-DR-02, ABIL-DR-03 |

# Related

- Upstream specification: [srs.md](srs.md) — software requirements specification
- Upstream architecture: [architecture.md](architecture.md) — architecture views and design decisions
