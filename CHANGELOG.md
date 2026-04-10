# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

> **DISCLAIMER**: This is an independent, community-driven project and **not supported by Dynatrace**.

## [Unreleased]

## [1.1.0] - 2026-04-10

### Added
- Split into standalone repo (previously part of nrql-translator monorepo)
- Powered by `@timstewart-dynatrace/nrql-engine` (292 AST-compiled patterns)
- Confidence score (0-100) displayed alongside confidence level
- All 6 translation note sections: data source mapping, field extraction, key differences, performance considerations, data model requirements, testing recommendations
- Auto-corrections section when engine applies fixes
- Open in Notebook / Open with... integration via `sendIntent`
- Help dialog with feature documentation

### Changed
- Replaced 2,197-line duplicated regex translator with ~65-line engine adapter
