# StockPilot

Local-first commercial inventory and business management application built with **Flutter** and **Dart** for **Android** and **Windows**.

## Overview

StockPilot is designed to operate offline-first with local persistence, structured inventory tracking, and reporting workflows tailored for small-to-medium commercial operations.

## Key Features

* **Executive Dashboard:** High-level KPIs, stock valuation snapshots, and low-stock / expiry alerts.
* **Product & Supplier Management:** Catalog management (SKU, barcode, categories, units, pricing, VAT, reorder thresholds) and supplier directory with purchase history.
* **Batch Inventory & Purchasing:** Purchase order receiving, batch-level stock tracking, manual stock adjustments, movement logs, and **FIFO / FEFO** costing support.
* **Expiry & Wastage Tracking:** Configurable expiry warning windows and structured wastage logging.
* **Replenishment Planning:** Low-stock review and reorder quantity calculations.
* **Sales & Reporting:** Sales recording with decimal-safe financial math and exports to **CSV**, **Excel (`.xlsx`)**, and **PDF**.
* **Security & Local Backups:** Optional PIN lock protection, local SQLite backup/restore workflows, and configurable runtime licensing/demo flags.

## Tech Stack

* **Framework:** Flutter (Dart)
* **State Management:** Riverpod (`flutter_riverpod`)
* **Local Database:** Drift (SQLite)
* **Financial & Export Utilities:** `decimal`, `pdf`, `printing`, `excel`, `csv`, `crypto`

## Running & Configuration

Configuration flags (such as demo mode, trial mode, or custom runtime keys) are supplied at build/run time via `--dart-define` rather than hardcoded in source control:

```bash
flutter pub get
flutter run