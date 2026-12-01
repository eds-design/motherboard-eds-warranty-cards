# Changelog

All notable changes to EDS Warranty Cards are documented in this file.

## 0.12.2 - 2026-12-01

- Require Motherboard `26.100` or newer using the current two-segment version
  scheme, addressing issue #1.
- Keep PHP `8.4` as the minimum; no database or warranty-card data changes.
- Older four-segment Motherboard releases must upgrade before installing this
  module version.

## 0.12.1 - 2026-09-25

- Added the standalone community-module release for Motherboard.
- Added revision-safe work-order drafts with inventory and manual parts.
- Added concurrency-safe formatted numbering that preserves leading zeroes.
- Added immutable and idempotent warranty-card issuance.
- Added customer preview, A4 printing, and a staff registry.
- Added Bulgarian and English translations.
- Added centralized server-side validation for drafts and issuance.
- Bundled Quill 2.0.3 locally under a Git-visible module path while preserving
  the existing public asset routes.
