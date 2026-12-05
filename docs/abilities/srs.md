---
type: Specification
title: "Software Requirements Specification (SRS) — Abilities"
description: "Reference requirements for the Abilities API surface: 21 gregius-optimizer abilities (read / preview / write / reset / post-seo) with permission gates, annotations, schemas, and MCP metadata."
subsystem: abilities
standard: "ISO/IEC/IEEE 29148:2018"
tags: [abilities, specification]
timestamp: 2026-12-05T00:00:00Z
---

# Software Requirements Specification (SRS) — Abilities

**Standard:** ISO/IEC/IEEE 29148:2018

---

## Document Information

| Field | Value |
|---|---|
| Project | Gregius Optimizer |
| Software Component | abilities |
| Version | 1.5.0 — reference |
| Date | 2026-12-05 |
| Author | Gregius Engineering |
| Source Specifications | Cordenar #1704 (18 abilities), #1710 (3 post-seo abilities) |
| Status | Reference — not a re-specification |

---

## 1. Introduction

### 1.1 System Purpose

This SRS is a **reference** to the already-shipped 1.5.0 Abilities API surface. It
records the requirements the 21 registered abilities satisfy; it does not
re-specify them. The authoritative specifications are Cordenar #1704 (the 18
read / preview / write / reset abilities) and #1710 (the 3 per-post SEO meta
abilities).

The subsystem registers the deterministic read / write / preview / reset surface
as WordPress Abilities (WP 6.9+). Judgment (audit / diagnose / suggest) and
aggregate reads remain the agent harness's concern — the plugin ships only
deterministic capabilities (Cordenar decision #1632).

### 1.2 System Scope

**Software identifier:** `gregius-optimizer/abilities`

**Repository path:** `includes/class-gg-optimizer-abilities.php`

The subsystem registers 21 abilities under the `gregius-optimizer/` namespace,
category `seo`:

- 5 read abilities
- 3 preview abilities
- 5 write abilities
- 5 reset abilities
- 3 per-post SEO meta abilities (read / write / reset)

`set-data-retention` is intentionally NOT registered (deferred: one-time
uninstall preference, write-only, no agent workflow). There is no `measure`
ability (no server-side measurement source exists).

### 1.3 System Functions Summary

- Register the `seo` category on `wp_abilities_api_categories_init`.
- Register 21 abilities on `wp_abilities_api_init`.
- Delegate the 13 route-backed abilities to `gg-optimizer/v1` REST routes via
  `rest_do_request()` (validation and sanitization live in the route). The 5
  reset abilities are net-new surface that clears the stored override directly.
- Read / write / reset the 15 `_gg_optimizer_*` post-meta keys directly for the
  post-seo trio (no backing route), gated by `edit_post`.
- Publish `show_in_rest`, `annotations` (readonly / idempotent), and MCP
  metadata (`public`, `type = tool`) on every ability.

---

## 2. Software Requirements

Requirement notation: MUST = mandatory, SHOULD = strongly recommended. The
**Source** column cites the originating Cordenar specification requirement.

### 2.1 Functional Requirements

| ID | Requirement | Source | Priority |
|---|---|---|---|
| ABIL-FR-01 | The software MUST register the `seo` category on `wp_abilities_api_categories_init` when `wp_register_ability_category` is available. | #1704 R11 | Must |
| ABIL-FR-02 | The software MUST register all abilities on `wp_abilities_api_init` when `wp_register_ability` is available. | #1704 R11 | Must |
| ABIL-FR-03 | Every ability MUST use a stable namespaced identifier prefixed `gregius-optimizer/`. | #1704 R11 | Must |
| ABIL-FR-04 | The software MUST register 5 read abilities: `get-robots-txt`, `get-llms-override`, `get-sitemap-config`, `get-schema-config`, `get-feature-toggles`. | #1704 R1 | Must |
| ABIL-FR-05 | The software MUST register 3 preview abilities: `preview-llms`, `preview-schema`, `preview-meta`. | #1704 R3 | Must |
| ABIL-FR-06 | The software MUST register 5 write abilities: `update-robots-txt`, `update-llms-override`, `update-sitemap-config`, `update-schema-config`, `update-feature-toggles`. | #1704 R2 | Must |
| ABIL-FR-07 | The software MUST register 5 reset abilities: `reset-feature-toggles`, `reset-robots-txt`, `reset-llms-override`, `reset-sitemap-config`, `reset-schema-config`. | #1704 R4 | Must |
| ABIL-FR-08 | The software MUST register 3 per-post SEO abilities: `get-post-seo`, `update-post-seo`, `reset-post-seo`. | #1710 R1–R3 | Must |
| ABIL-FR-09 | Route-backed abilities MUST delegate to the existing `gg-optimizer/v1` route via `rest_do_request()` so validation, sanitization, and business logic run in one place. | #1704 R11 | Must |
| ABIL-FR-10 | Each reset ability MUST clear the stored override via `GG_Optimizer_DB::delete()` and MUST NOT inline a default value. | #1704 R5 | Must |
| ABIL-FR-11 | The post-seo trio MUST read and write the plugin's own `_gg_optimizer_*` post-meta keys directly via the core post-meta API, with no backing route. | #1710 R8 | Must |

### 2.2 Data and Contract Requirements

| ID | Requirement | Source | Priority |
|---|---|---|---|
| ABIL-DR-01 | Every ability MUST declare `meta.show_in_rest = true`. | #1704 R11 | Must |
| ABIL-DR-02 | Read and preview abilities MUST be annotated `readonly`; write and reset abilities MUST be annotated `idempotent`. | #1704 R8 | Must |
| ABIL-DR-03 | Every ability MUST publish `meta.mcp` with `public = true` and `type = tool`. | #1704 R11 | Must |
| ABIL-DR-04 | Every ability MUST carry a non-empty label, a description, and category `seo`. | #1704 R11 | Must |
| ABIL-DR-05 | Write and preview abilities MUST declare an `input_schema` mirroring the backing route's declared arguments. | #1704 R2 | Must |
| ABIL-DR-06 | `get-post-seo` MUST return all 15 fields: 13 strings (stored value, `''` when unset) and 2 booleans (`false` when unset). | #1710 R1 | Must |
| ABIL-DR-07 | `update-post-seo` MUST type each of the 15 fields nullable (string/boolean plus null); `null` clears the row, an omitted field is left untouched. | #1710 R2, R6 | Must |

### 2.3 Operational and Security Requirements

| ID | Requirement | Source | Priority |
|---|---|---|---|
| ABIL-OR-01 | Registration MUST degrade gracefully — no-op when the Abilities API functions are unavailable. | #1704 R11 | Must |
| ABIL-OR-02 | Setting-scoped abilities MUST require `manage_options`. | #1704 R7 | Must |
| ABIL-OR-03 | `get-feature-toggles` MUST require `edit_posts` (matching GET `/feature-toggles`). | #1704 R7 | Must |
| ABIL-OR-04 | Post-scoped abilities (`preview-schema`, `preview-meta`, and the post-seo trio) MUST require `edit_post` on the target post. | #1704 R7, #1710 R4 | Must |
| ABIL-OR-05 | The `can_edit_post` permission callback MUST normalize object input via `get_object_vars()` before reading `post_id`. | #1710 (can_edit_post fix) | Must |

### 2.4 Quality and Non-Functional Requirements

| ID | Requirement | Verification Method |
|---|---|---|
| ABIL-QR-01 | Registration MUST be deterministic across requests when API availability is unchanged. | Registration inspection |
| ABIL-QR-02 | Read and preview abilities MUST perform no writes (readonly). | Adversarial readonly inspection |
| ABIL-QR-03 | Write and reset abilities MUST be idempotent — a twin invocation leaves stored state unchanged. | Twin-invocation check |
| ABIL-QR-04 | Reset MUST clear via delete (never write-empty), so boolean/`false` fields are unambiguous. | Static inspection |

---

## 3. Traceability

| SRS ID | Source Reference | Code Trace (`includes/class-gg-optimizer-abilities.php`) |
|---|---|---|
| ABIL-FR-01 | #1704 R11 | `register_category()` :106-118 |
| ABIL-FR-02 | #1704 R11 | `register_abilities()` :125-144 |
| ABIL-FR-03 | #1704 R11 | `NAMESPACE` const :40 |
| ABIL-FR-04 | #1704 R1 | `register_read_abilities()` :151-213 |
| ABIL-FR-05 | #1704 R3 | `register_preview_abilities()` :220-325 |
| ABIL-FR-06 | #1704 R2 | `register_write_abilities()` :332-460 |
| ABIL-FR-07 | #1704 R4 | `register_reset_abilities()` :470-532 |
| ABIL-FR-08 | #1710 R1–R3 | `register_post_seo_abilities()` :544-606 |
| ABIL-FR-09 | #1704 R11 | `delegate_to_route()` :1070-1106 |
| ABIL-FR-10 | #1704 R5 | `execute_reset_*()` :793-837 |
| ABIL-FR-11 | #1710 R8 | `execute_get/update/reset_post_seo()` :848-931 |
| ABIL-DR-01 | #1704 R11 | `meta_readonly()` :1113-1126, `meta_idempotent()` :1133-1146 |
| ABIL-DR-02 | #1704 R8 | `meta_readonly()` / `meta_idempotent()` annotations :1113-1146 |
| ABIL-DR-03 | #1704 R11 | `meta_readonly()` / `meta_idempotent()` `mcp` :1113-1146 |
| ABIL-DR-04 | #1704 R11 | `CATEGORY` const :47; each registration's `label`/`description` |
| ABIL-DR-05 | #1704 R2 | `input_schema` blocks in `register_write_abilities()` / `register_preview_abilities()` |
| ABIL-DR-06 | #1710 R1 | `execute_get_post_seo()` :848-867 |
| ABIL-DR-07 | #1710 R2, R6 | `post_seo_update_schema()` :984-1056 |
| ABIL-OR-01 | #1704 R11 | `register_category()` :107-109, `register_abilities()` :126-128 |
| ABIL-OR-02 | #1704 R7 | `can_manage_options()` :613-615 |
| ABIL-OR-03 | #1704 R7 | `can_edit_posts()` :622-624 |
| ABIL-OR-04 | #1704 R7, #1710 R4 | `can_edit_post()` :634-645 |
| ABIL-OR-05 | #1710 (fix) | `can_edit_post()` :635-637 |
| ABIL-QR-01 | — | `init()` :96-99 |
| ABIL-QR-02 | #1704 R8 | readonly annotations :1113-1126 |
| ABIL-QR-03 | #1704 R8, #1710 R5 | idempotent annotations :1133-1146 |
| ABIL-QR-04 | #1704 R5, #1710 R3 | `execute_reset_*()` :793-837, `execute_reset_post_seo()` :920-931 |

---

## 4. Assumptions

- This SRS is a reference in SRS-first mode; no separate BRS, StRS, OpsCon, or
  SyRS artifacts exist for the abilities subsystem.
- The ability surface depends on WordPress Abilities API availability (WP 6.9+).
- MCP exposure is mediated by Abilities metadata and an external MCP adapter
  layer — the plugin does not implement MCP transport directly.

# Related

- Upstream architecture: [architecture.md](architecture.md) — architecture views and design decisions
- Downstream developer reference: [developer-documentation.md](developer-documentation.md) — API reference and integration guide
