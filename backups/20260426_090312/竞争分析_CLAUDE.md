# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a cloud-based competitive intelligence system for automated parameter extraction from Hikvision and Dahua network camera product pages. The system discovers product hierarchies, extracts specifications, normalizes data, detects quality issues, and exports Excel reports for manual review.

**Key Characteristics:**
- **Phase 1 Scope**: Data collection and organization only (no cross-brand comparison or AI analysis)
- **Deployment**: Cloud-based execution via OpenClaw DAG scheduler
- **Storage**: SQLite + Parquet (designed for future PostgreSQL migration)
- **Approach**: Dynamic hierarchy discovery (not static series dictionaries)

## Architecture Principles

1. **Low Coupling, High Cohesion**: Modular design enables parallel development across independent modules
2. **Page-First Discovery**: Series/subseries discovered live from official websites each run
3. **Manual Override Priority**: Human corrections always take precedence over automated extraction
4. **Incremental Scalability**: Start with SQLite/Parquet, migrate to PostgreSQL when needed

## System Layers

1. **Orchestration Layer**: OpenClaw DAG with task scheduling and retry logic
2. **Collection Layer**: Brand adapters for hierarchy discovery, catalog scraping, detail fetching
3. **Extraction Layer**: Field extraction, normalization, rule engines
4. **Storage Layer**: SQLite persistence, Parquet batch snapshots
5. **Delivery Layer**: Excel export, run summaries, anomaly outputs

## Data Model Core

**Unified Hierarchy Path** (all products must have):
- `brand` → `series_l1` → `series_l2` → `product_model`

**Critical Data Objects** (`src/core/types.py`):
- `HierarchyNode`: `brand, series_l1, series_l2, source, status, discovered_at`
- `CatalogItem`: `brand, series_l1, series_l2, model, name, url, locale`
- `SpecRecord`: `run_id, brand, series_l1, series_l2, model, field_code, raw_value, normalized_value, unit, source_url, confidence`
- `QualityIssue`: `run_id, brand, series_l1, series_l2, model, issue_type, field_code, detail, severity`

## Target Websites

**Hikvision**:
- Entry: `https://www.hikvision.com/en/products/IP-Products/Network-Cameras/?category=Network+Products&subCategory=Network+Cameras&checkedSubSeries=null`
- Target series: Value, Pro, PT (and dynamically discovered subseries)

**Dahua**:
- Entry: `https://www.dahuasecurity.com/products/network-products/network-cameras`
- Target series: WizSense 2, WizSense 3 (and dynamically discovered subseries)

## Minimum Field Set (MVP)

12 required fields for extraction:
1. `image_sensor`
2. `max_resolution`
3. `lens_type`
4. `aperture`
5. `supplement_light_type`
6. `supplement_light_range`
7. `main_stream_max_fps_resolution` (e.g., "20fps (4608 x 2592)")
8. `stream_count` (e.g., 3 if Third Stream present)
9. `interface_items` (multi-value field)
10. `deep_learning_function_categories` (multi-value field)
11. `approval_protection`
12. `approval_anti_corrosion_protection`

## OpenClaw DAG Pipeline

**Sequential Tasks**:
1. `discover_hierarchy` → `hierarchy_snapshot`
2. `crawl_product_catalog` → `product_catalog`
3. `fetch_product_detail` → raw HTML snapshots
4. `extract_and_normalize_specs` → `product_specs_long`
5. `merge_manual_inputs` → overridden specs
6. `detect_data_quality_issues` → `data_quality_issues`
7. `export_excel_report` → `competitor_specs_<run_id>.xlsx`
8. `notify_run_summary` → execution summary

**Scheduling**: Biweekly (default) or monthly modes

## Code Structure (Planned)

```
src/
  core/           # Config, types, constants, logging
  storage/        # DB schema, repositories, Parquet store
  adapters/       # Brand-specific adapters (Hikvision, Dahua)
  crawler/        # HTTP client, page fetcher, hierarchy/catalog/detail collectors
  extractor/      # Field extraction, normalization, parsers
  quality/        # Issue detection rules and engine
  pipeline/       # OpenClaw task definitions and DAG orchestration
  export/         # Excel writer, run summary writer
  manual/         # Manual import and override service
```

## Adapter Interface Contract

All brand adapters must implement (`src/adapters/base_adapter.py`):
```python
class BrandAdapter(Protocol):
    def discover_series(self) -> list[str]: ...
    def discover_subseries(self, series_l1: str) -> list[str]: ...
    def list_products(self, series_l1: str, series_l2: str) -> list[CatalogItem]: ...
    def fetch_product_detail(self, url: str) -> str: ...
```

## Quality Issue Types

- `missing_field`: Required field absent
- `parse_failed`: Field extraction failed
- `unit_abnormal`: Unit or format anomaly
- `duplicate_model`: Duplicate model in same hierarchy
- `subseries_empty`: Subseries exists but has no products
- `hierarchy_changed`: Series/subseries added or disappeared

**Severity Levels**: P1 (parse_failed), P2 (missing_field, duplicate_model), P3 (unit_abnormal, hierarchy_changed)

## Excel Output Structure

Each run generates `competitor_specs_<run_id>.xlsx` with sheets:
1. `hikvision_catalog`
2. `hikvision_specs`
3. `dahua_catalog`
4. `dahua_specs`
5. `manual_append` (for human input)
6. `data_quality_issues`
7. `run_summary`

## Storage Strategy

**Default (Phase 1)**:
- Online structured: SQLite (single-file, low maintenance)
- Batch snapshots: Parquet (partitioned by `run_id`)
- Artifacts: Excel exports + raw HTML archives

**PostgreSQL Migration Triggers**:
- >100K daily records/updates
- Multi-concurrent write requirements
- Complex query performance degradation
- Need for enhanced permissions/HA

## Compliance & Risk Controls

1. Respect website terms and `robots.txt`
2. Rate limiting: 3-5 concurrent requests, 300-1200ms random jitter
3. Session management with UA rotation
4. Public product data only (no personal information)

## Failure Handling

1. **Request failures**: 3 retries with exponential backoff (2s/5s/10s)
2. **Single model parse failure**: Log and continue (don't block entire job)
3. **DAG failure**: Alert and preserve intermediate artifacts

## Parallel Development Strategy

Modules are organized by write-domain isolation to enable parallel agent development:
- Agent-A: Core/config
- Agent-B: Storage layer
- Agent-C: Hikvision adapter
- Agent-D: Dahua adapter
- Agent-E: Extractor/normalizer
- Agent-F: Quality rules
- Agent-G: Pipeline/DAG
- Agent-H: Export/manual
- Agent-I: Crawler infrastructure

**Frozen Integration Contracts** (must not change without coordination):
- Field code dictionary: `docs/field_dictionary_v1.md`
- SQLite schema: `src/storage/schema.py`
- Adapter return structures: `CatalogItem` / `SpecRecord`
- Excel column order: `export/excel_writer.py` constants

## Development Commands

*(To be filled in as project implementation progresses)*

## Testing Requirements

Per module Definition of Done:
1. Unit tests covering core logic (happy path + 1 exception path minimum)
2. No circular dependencies across modules
3. Pass `ruff + pytest` before commit
4. Document changes: file paths + interface modifications
