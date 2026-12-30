# Changelog

All notable changes to this package are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## Unreleased

## 0.7.0 — 2026-12-30

- Requires laravel-rust 0.7 (`laravel-rust = "0.7"`) and, with the `pdf` feature, laravel-pdf 0.7 (`laravel-pdf = "0.7"`, the release for laravel-rust 0.7). No code changes. On MySQL and MariaDB, laravel-rust 0.6 makes an upsert fail with a unique violation when a row conflicts on a unique index other than the `unique_by()` columns, instead of updating that other row, so a `WithUpserts` import whose rows hit another unique index now fails there. Applications on laravel-rust 0.5 keep using 0.6.x. Applications follow the [laravel-rust upgrade guide](https://github.com/laravel/rust-framework/blob/v0.7.0/docs/upgrade.md) (sections 0.6.0 and 0.7.0).
- Dependencies: calamine 0.41 (#11), rust_xlsxwriter 0.107 (#14), quick-xml 0.43 (#10), inventory 0.3.29 (#13).

## 0.6.0 — 2026-12-24

- Requires laravel-rust 0.5 (`laravel-rust = "0.5"`) and, with the `pdf` feature, laravel-pdf 0.6 (`laravel-pdf = "0.6"`, the release for laravel-rust 0.5). A queued chain that laravel-rust 0.5 reports as not dispatched (its unique first job already queued) gives `Queued::Jobs(0)`; Excel's own jobs aren't unique, so exports and imports still give `Queued::Chain`. See the [laravel-rust upgrade guide](https://github.com/laravel/rust-framework/blob/v0.5.0/docs/upgrade.md) for the application side.
- Dependencies: zip 9.10 (#9), rust_xlsxwriter 0.106 (#8).

## 0.5.0 — 2026-12-17

- Requires laravel-rust 0.4 (`laravel-rust = "0.4"`) and, with the `pdf` feature, laravel-pdf 0.5 (`laravel-pdf = "0.5"`, the release for laravel-rust 0.4). No code changes: the crate uses none of the APIs 0.4 changed; see the [laravel-rust upgrade guide](https://github.com/laravel/rust-framework/blob/v0.4.0/docs/upgrade.md) for the application side. Thanks @MElkmeshi, #7.
- Dependencies: calamine 0.40 (#5); indexmap 2.15 in the lockfile (#6).

## 0.4.0 — 2026-12-09

- Requires laravel-rust 0.3 (`laravel-rust = "0.3"`; unified database API without sqlx, CSRF mismatches answered with 403). The library uses none of the changed APIs; the tests' migrations take `laravel::db::Transaction`. See the [laravel-rust upgrade guide](https://github.com/laravel/rust-framework/blob/v0.3.0/docs/upgrade.md) for the application side. Thanks @MElkmeshi, #2.
- The `pdf` feature requires laravel-pdf 0.4, its laravel-rust 0.3 release.
- Dependencies: base64 0.23 (#3).

## 0.3.0 — 2026-12-04

- Requires laravel-rust 0.2 (`laravel-rust = "0.2"`). The crate declares no migrations of its own (the tests now declare theirs with `migrations!` at module level), so nothing else changes for it; see the [laravel-rust upgrade guide](https://github.com/laravel/rust-framework/blob/v0.2.0/docs/upgrade.md) for the application side. Thanks @MElkmeshi, #1.
- The `pdf` feature requires laravel-pdf 0.3, its laravel-rust 0.2 release.

## 0.2.1 — 2026-12-02

- HTML writer: links with a scheme other than `http`, `https`, `file`, `ftp`, `mailto` or `s3` (such as `javascript:`) are written as text, font names are escaped as CSS, colors that aren't hex are left out, and style attributes are escaped, as PhpSpreadsheet's HTML writer does.

## 0.2.0 — 2026-12-02

- `WithColumns` and the typed columns of Laravel Excel 4: `Column`, `Text`, `Number`, `Decimal`, `Price`, `Percentage`, `Date`, `DateTime`, `Time`, `Boolean`, `Formula`, `Hyperlink`, `RichText`, `Image`, `Enum`, `EmptyCell` and `Column::multiple`, with styles, sizes, comments, filters, casts and heading matching.
- Concerns: `FromScout` (`scout` feature), `WithCharts`, `WithExportTemplate`, `WithFormatData`, `WithReadFilter`, `WithSkipDuplicates`, `WithProgressBar`, `WithConditionalSheets`, `HasReferencesToOtherSheets`, `WithStrictNullComparison` on imports, and `custom_validation_attributes` on `WithValidation`.
- `AdvancedValueBinder` (and `ValueBinderKind::Advanced`); value binders can set a number format.
- Writers: HTML, and PDF through laravel-pdf (`pdf` feature). Readers: SLK, SpreadsheetML 2003 (XML), Gnumeric and HTML.
- XLSX: links, comments, rich text, hidden and collapsed columns, column filters and charts are written; styles, number formats, rich text, links, images, widths, heights and merges are read when needed.
- Number formats are applied to values (`number_format::format_value`), as `NumberFormat::toFormattedString()` does.
- `SheetWriter::append` returns a `Result`.

## 0.1.1 — 2026-12-02

- Fix a broken link in the events documentation.

## 0.1.0 — 2026-12-02

First release.
