---
type: Architecture
title: "Architecture Description — Abilities"
description: "Architecture views, ADRs, constraints, and risks for the Abilities API registration surface: namespace, delegation-to-route vs direct post-meta, reset-clears-override, and permission normalization."
subsystem: abilities
standard: "ISO/IEC/IEEE 42010:2022"
tags: [abilities, architecture]
timestamp: 2026-12-05T00:00:00Z
---

# Architecture Description — Abilities

**Standard:** ISO/IEC/IEEE 42010:2022

---

## Document Information

| Field | Value |
|---|---|
| Project | Gregius Optimizer |
| Software Component | abilities |
| Version | 1.5.0 — Draft |
| Date | 2026-12-05 |
| Author | Gregius Engineering |
| SRS Reference | `docs/abilities/srs.md` |
| Status | Draft |

---

## 1. Scope and Boundary

### 1.1 System Scope

The abilities subsystem exposes the plugin's deterministic read / write /
preview / reset surface as WordPress Abilities (WP 6.9+). It is the bridge
between the agent harness (which holds judgment) and the plugin's existing REST
routes and post-meta storage.

### 1.2 Explicitly Excluded

- Judgment workflows (audit / diagnose / suggest) — harness-side, per #1632.
- Aggregate "get-seo-config" overview reads — harness-side.
- `set-data-retention` (deferred) and `measure` (no source).
- MCP transport — the plugin only publishes MCP metadata; adapters consume it.

### 1.3 Feature Slug

`abilities`

---

## 2. Architecture Views

### 2.1 Context View (AV-01)

| External System | Direction | Description |
|---|---|---|
| WordPress Abilities API (`wp_abilities_api_init`) | ← hooks | Category + 21 ability registrations |
| WordPress Abilities API (`wp_abilities_api_categories_init`) | ← hooks | `seo` category registration |
| `gg-optimizer/v1` REST routes | → delegates | 13 route-backed abilities via `rest_do_request()` |
| `GG_Optimizer_DB` | → writes ← reads | Stored settings overrides + reset `delete()` |
| Core post-meta (`_gg_optimizer_*`) | → writes ← reads | Post-seo trio (15 keys) via `get/update/delete_post_meta` |
| Abilities REST / MCP adapters | ← serves | Discovery and execution through `show_in_rest` + `mcp` metadata |

### 2.2 Component View (AV-02)

```
┌────────────────────────────────────────────────────────────────┐
│           includes/class-gg-optimizer-abilities.php            │
│                  GG_Optimizer_Abilities                        │
│                                                                │
│  ┌──────────────────────┐   ┌───────────────────────────────┐ │
│  │ Registration         │   │ Execution                    │ │
│  │ - register_category  │   │ - execute_get_* (5)          │ │
│  │ - register_abilities │   │ - execute_preview_* (3)      │ │
│  │   ├ read (5)         │   │ - execute_update_* (5)       │ │
│  │   ├ preview (3)      │   │ - execute_reset_* (5)        │ │
│  │   ├ write (5)        │   │ - execute_get_post_seo       │ │
│  │   ├ reset (5)        │   │ - execute_update_post_seo    │ │
│  │   └ post-seo (3)     │   │ - execute_reset_post_seo     │ │
│  └──────────────────────┘   └───────────────────────────────┘ │
│                                                                │
│  ┌──────────────────────┐   ┌───────────────────────────────┐ │
│  │ Permissions          │   │ Delegation / helpers          │ │
│  │ - can_manage_options │   │ - delegate_to_route()         │ │
│  │ - can_edit_posts     │   │ - extract_post_id()           │ │
│  │ - can_edit_post      │   │ - post_seo_update_schema()    │ │
│  └──────────────────────┘   │ - meta_readonly / idempotent  │ │
│                              └───────────────────────────────┘ │
└────────────────────────────────────────────────────────────────┘

  Delegates to:                              Reads/writes directly:
  - robots.php  /robots-txt                 - _gg_optimizer_* post meta (15 keys)
  - llms.php    /llms-override, /llms-preview
  - sitemap.php /sitemap-settings
  - schema-settings.php /schema-global-settings, /schema-preview
  - meta-tags.php /meta-preview
  - class-gg-optimizer-feature-toggle.php /feature-toggles
```

### 2.3 Runtime Interaction View (AV-03)

**Flow A: Registration**

```
Plugin init -> GG_Optimizer_Abilities::init()
   -> add_action( wp_abilities_api_categories_init, register_category )
   -> add_action( wp_abilities_api_init, register_abilities )

categories hook fires
   -> if wp_register_ability_category exists -> register "seo"

abilities hook fires
   -> if wp_register_ability exists
   -> register read(5) + preview(3) + write(5) + reset(5) + post-seo(3)
```

**Flow B: Route-backed execution (e.g. `get-robots-txt`)**

```
Ability run { ... } -> execute_get_robots_txt()
   -> delegate_to_route( 'GET', '/gg-optimizer/v1/robots-txt', input )
       -> WP_REST_Request -> set_param(...)
       -> rest_do_request()
       -> map WP_REST_Response error -> WP_Error, else return data array
```

**Flow C: Post-seo execution (no route)**

```
Ability run { post_id, ... } -> execute_update_post_seo()
   -> extract_post_id()   (normalize object -> post_id int -> get_post check)
   -> foreach POST_SEO_META_KEYS:
        key absent      -> skip (untouched)
        value null      -> delete_post_meta() (clear)
        boolean field   -> (bool) value -> update_post_meta()
        string field    -> sanitize_text_field() -> update_post_meta()
```

---

## 3. Architecture Decision Records

### AD-01: Stable Namespace and Single Category

| Field | Value |
|---|---|
| ID | AD-01 |
| Linked Requirements | ABIL-FR-01, ABIL-FR-03, ABIL-DR-04 |
| Decision | Register every ability under the `gregius-optimizer/` namespace, category `seo`. |
| Alternatives | Per-feature categories; un-namespaced slugs |
| Rationale | Durable, namespaced IDs keep discovery and grouping predictable for external clients. |
| Consequences | Renames are a public-contract break; changes must be deliberate. |

### AD-02: Hook-Aligned Registration with Graceful Degradation

| Field | Value |
|---|---|
| ID | AD-02 |
| Linked Requirements | ABIL-FR-01, ABIL-FR-02, ABIL-OR-01 |
| Decision | Register categories on `wp_abilities_api_categories_init` and abilities on `wp_abilities_api_init`, each guarded by a `function_exists` check. |
| Alternatives | Eager registration at `init`; no guard |
| Rationale | Matches the Abilities API contract and keeps the plugin working on pre-6.9 WordPress. |
| Consequences | Ability discovery is absent when the API is unavailable. |

### AD-03: Delegation-to-Route for the 13 Route-Backed Abilities

| Field | Value |
|---|---|
| ID | AD-03 |
| Linked Requirements | ABIL-FR-09, ABIL-DR-05 |
| Decision | Reads, previews, and writes delegate to the existing `gg-optimizer/v1` route via `rest_do_request()`; no business logic is duplicated in the ability. |
| Alternatives | Extract a shared service layer; reimplement validation in the callback |
| Rationale | The routes are inline closures over `GG_Optimizer_DB`; delegating through the route runs its permission callback, arg validation, sanitization, and logic in one place. |
| Consequences | Ability output is exactly the route's response; route changes flow through automatically. |

### AD-04: Direct Post-Meta for the Post-SEO Trio

| Field | Value |
|---|---|
| ID | AD-04 |
| Linked Requirements | ABIL-FR-11, ABIL-DR-06, ABIL-DR-07 |
| Decision | `get-post-seo` / `update-post-seo` / `reset-post-seo` read and write the plugin's own 15 `_gg_optimizer_*` keys directly via the core post-meta API — no backing route exists. |
| Alternatives | A generic `get/update-post-meta(key)` primitive; per-field abilities |
| Rationale | No `gg-optimizer/v1` route reads or writes raw post meta; a fixed enumeration of the plugin's own 15 keys gives per-field typing and an agent-visible contract, and bypasses third-party underscore-key blocks. |
| Consequences | Adding a future key requires a schema edit; the surface stays first-party. |

### AD-05: Reset Clears the Override, Never Inlines a Default

| Field | Value |
|---|---|
| ID | AD-05 |
| Linked Requirements | ABIL-FR-10, ABIL-QR-04 |
| Decision | Each reset ability clears the stored override via `GG_Optimizer_DB::delete()` (or `delete_post_meta` for the trio) and lets the feature's own fallback resolve the default. |
| Alternatives | Write a hardcoded default value into storage |
| Rationale | Keeps the default in one place (the fallback function); `delete` is unambiguous for boolean/enum fields where `false`/`''` are legal stored values. |
| Consequences | Reset depends on the feature's default-producing fallback being correct. |

### AD-06: Permission Callback Normalizes Object Input

| Field | Value |
|---|---|
| ID | AD-06 |
| Linked Requirements | ABIL-OR-04, ABIL-OR-05 |
| Decision | `can_edit_post()` normalizes object input via `get_object_vars()` before reading `post_id`, matching `extract_post_id()` and `delegate_to_route()`. |
| Alternatives | Read only `is_array()` input |
| Rationale | The post-seo and preview schemas declare `type: object`; an MCP layer may pass a `stdClass`. Normalizing keeps `edit_post` gating correct rather than failing closed. |
| Consequences | A `post_id` that does not resolve to an existing post is denied. |

### AD-07: Uniform Metadata Contract (show_in_rest + annotations + MCP)

| Field | Value |
|---|---|
| ID | AD-07 |
| Linked Requirements | ABIL-DR-01, ABIL-DR-02, ABIL-DR-03 |
| Decision | Every ability publishes `show_in_rest: true`, `annotations` (readonly/idempotent), and `mcp { public: true, type: tool }`. |
| Alternatives | Per-ability ad-hoc metadata |
| Rationale | Enables REST discovery and MCP-adapter tool translation from a single uniform shape. |
| Consequences | The metadata contract is itself a public surface. |

---

## 4. Architecture Coverage Mapping

| Architecture Item | Requirement ID |
|---|---|
| AV-01 Context View | ABIL-FR-01, ABIL-FR-09, ABIL-FR-11, ABIL-OR-01 |
| AV-02 Component View | ABIL-FR-04–ABIL-FR-08 |
| AV-03 Flow A | ABIL-FR-01, ABIL-FR-02, ABIL-OR-01 |
| AV-03 Flow B | ABIL-FR-09 |
| AV-03 Flow C | ABIL-FR-11, ABIL-DR-06, ABIL-DR-07 |
| AD-01 Namespace + Category | ABIL-FR-01, ABIL-FR-03, ABIL-DR-04 |
| AD-02 Hook Registration | ABIL-FR-01, ABIL-FR-02, ABIL-OR-01 |
| AD-03 Delegation-to-Route | ABIL-FR-09, ABIL-DR-05 |
| AD-04 Direct Post-Meta | ABIL-FR-11, ABIL-DR-06, ABIL-DR-07 |
| AD-05 Reset Clears | ABIL-FR-10, ABIL-QR-04 |
| AD-06 Permission Normalization | ABIL-OR-04, ABIL-OR-05 |
| AD-07 Metadata Contract | ABIL-DR-01, ABIL-DR-02, ABIL-DR-03 |

---

## 5. Constraints and Risks

| ID | Constraint | Rationale |
|---|---|---|
| C-01 | Registration depends on Abilities API function availability. | Cross-version resilience (WP 6.9+). |
| C-02 | Ability IDs, category, and metadata are public contracts. | External clients bind to these identifiers. |
| C-03 | Permission callbacks enforce capability boundaries per ability. | Security and operational control. |

| ID | Risk | Impact | Mitigation |
|---|---|---|---|
| R-01 | Contract drift between ability schemas and delegated route outputs. | Medium | Keep SRS/developer-doc parity; delegate rather than duplicate. |
| R-02 | Future key additions to the post-seo map require a schema edit. | Low | The 15-key enumeration is deliberate; version changes deliberately. |
| R-03 | Ability renames break clients. | High | Treat IDs as stable; never rename without a migration. |

# Related

- Upstream requirements: [srs.md](srs.md) — software requirements specification
- Downstream developer reference: [developer-documentation.md](developer-documentation.md) — API reference and integration guide
