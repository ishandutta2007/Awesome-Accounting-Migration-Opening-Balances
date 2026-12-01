# Awesome-Accounting-Migration-Opening-Balances

# Awesome Accounting Migration & Opening Balances [![Awesome](https://awesome.re)](https://awesome.re)

Top Accounting Migration Opening Balances (Opensource) 🌟 Star if you like it! 🌟

A curated list of the best open-source accounting migration & opening balances software, double-entry ERP & accounting suites with conversion balance wizards, plain-text accounting migration tools, ETL/ELT ledger transformation pipelines, bank statement & legacy file parsers, and commercial SaaS platforms.

## Contents

- [Open-Source Software](#open-source-software)
  - [Accounting & ERP Suites with Opening Balance & Migration Tools](#accounting--erp-suites-with-opening-balance--migration-tools)
  - [Plain-Text Accounting & Legacy Ledger Converters](#plain-text-accounting--legacy-ledger-converters)
  - [ETL/ELT Data Migration & Chart-of-Accounts Mapping Pipelines](#eltetl-data-migration--chart-of-accounts-mapping-pipelines)
  - [Bank Statement, OFX, QIF, IIF & CSV Conversion Utilities](#bank-statement-ofx-qif-iif--csv-conversion-utilities)
  - [Unified Accounting APIs & Data Sync Frameworks](#unified-accounting-apis--data-sync-frameworks)
- [SaaS / Hosted Platforms](#saas--hosted-platforms)
- [Contributing](#contributing)
- [License](#license)

---

## Open-Source Software

### Accounting & ERP Suites with Opening Balance & Migration Tools

* [ERPNext Accounting](https://erpnext.com) - Full-featured open-source ERP featuring a dedicated Opening Invoice Creation Tool, Chart of Accounts Importer, and bulk data migration templates for historical balances. ([Source Code](https://github.com))
* [Odoo Accounting](https://odoo.com) - Modular open-source ERP and accounting suite with guided fiscal year setup, opening journal entries, CSV/Excel master data import, and bank statement synchronization. ([Source Code](https://github.com))
* [GnuCash](https://gnucash.org) - Mature cross-platform double-entry accounting software supporting opening balance equity accounts, Quicken QIF/OFX migration wizards, and customizable CSV importers. ([Source Code](https://github.com))
* [Akaunting](https://akaunting.com) - Free, open-source online accounting software supporting initial account balances, double-entry chart of accounts, and Excel/CSV transaction imports. ([Source Code](https://github.com))
* [BigCapital](https://bigcapital.ly) - Modern open-source core accounting and financial reporting application supporting opening balances, journal entries, and historical ledger imports. ([Source Code](https://github.com))
* [LedgerSMB](https://ledgersmb.org) - Open-source PostgreSQL-backed double-entry accounting and ERP system with migration scripts, audit trails, and opening balance journal workflows. ([Source Code](https://github.com))
* [FrontAccounting](https://frontaccounting.com) - Web-based double-entry accounting and ERP system supporting fiscal year initialization, opening general ledger balances, and customer/supplier opening items. ([Source Code](https://github.com))
* [Dolibarr Accounting](https://dolibarr.org) - Open-source ERP & CRM suite featuring double-entry bookkeeping, initial balance setup, bank reconciliation, and mass CSV/Excel data import tools. ([Source Code](https://github.com))
* [Tryton Accounting](https://tryton.org) - Three-tier open-source business platform with structured fiscal year setup, opening balance moves, and multi-currency ledger migration support. ([Source Code](https://github.com))
* [Apache OFBiz Accounting](https://apache.org) - Enterprise open-source ERP framework with XML/CSV seed data loaders for migrating chart of accounts, trial balances, and open AR/AP invoices. ([Source Code](https://github.com))

### Plain-Text Accounting & Legacy Ledger Converters

* [Beancount](https://github.io) - Double-entry plain-text accounting language featuring explicit `pad` and `open` directives for cleanly declaring and verifying opening balances during migrations. ([Source Code](https://github.com))
* [hledger](https://hledger.org) - Fast, cross-platform plain-text accounting tool with assertion directives (`=`) to validate opening and closing balances across migrated CSV/OFX histories. ([Source Code](https://github.com))
* [Ledger](https://ledger-cli.org) - Command-line double-entry accounting system supporting `Equity:Opening Balances` initialization and balance assertions for auditing legacy exports. ([Source Code](https://github.com))
* [Fava](https://github.iofava/) - Web interface for Beancount providing interactive trial balance, balance sheet, and import verification views during ledger migrations. ([Source Code](https://github.com))
* [Actual Budget](https://actualbudget.org) - Local-first personal and small-business finance tool with dedicated YNAB4, nYNAB, QIF, OFX, and CSV migration importers. ([Source Code](https://github.com))
* [Firefly III Data Importer](https://firefly-iii.org) - Open-source web importer for migrating historical bank CSVs, CAMT.053 XML files, and opening account balances into Firefly III. ([Source Code](https://github.com))

### ETL/ELT Data Migration & Chart-of-Accounts Mapping Pipelines

* [Airbyte](https://airbyte.com) - Open-source ELT data integration platform with pre-built connectors for extracting historical general ledger, invoice, and customer records from QuickBooks, Xero, NetSuite, and Stripe. ([Source Code](https://github.com))
* [Meltano](https://meltano.com) - Open-source DataOps and ELT framework built on Singer taps/targets for extracting accounting histories from QuickBooks, Xero, and FreshBooks. ([Source Code](https://github.com))
* [Apache Hop](https://apache.org) - Visual open-source data integration and transformation tool for mapping legacy Charts of Accounts, cleansing trial balances, and loading ERP staging tables. ([Source Code](https://github.com))
* [Pentaho Data Integration (Kettle)](https://github.com) - Enterprise open-source ETL suite widely used by ERP consultants for complex GL migration, multi-currency conversion, and opening balance validation.
* [dlt (data load tool)](https://dlthub.com) - Open-source Python library for extracting and normalizing financial records from accounting REST APIs into relational databases for migration staging. ([Source Code](https://github.com))
* [dbt (data build tool)](https://getdbt.com) - Open-source SQL transformation framework ideal for writing automated debit/credit balance checks and trial balance reconciliation tests prior to cutover. ([Source Code](https://github.com))

### Bank Statement, OFX, QIF, IIF & CSV Conversion Utilities

* [csv2ofx](https://github.com) - Open-source Python CLI tool and library for converting legacy CSV bank and ledger exports into standard OFX and QIF formats.
* [ofxparse](https://github.com) - Open-source Python library for parsing Open Financial Exchange (OFX/QFX) bank statements and historical balances.
* [ofxtools](https://github.com) - Pure Python library for reading, validating, and generating OFX banking files during accounting system cutovers.
* [Tabula](https://tabula.technology) - Open-source tool for extracting historical trial balance and bank statement tables from PDF reports into CSV/Excel spreadsheets. ([Source Code](https://github.com))
* [Invoice2Data](https://github.com) - Open-source OCR and template-based parser for extracting open AR/AP invoice details from legacy PDF archives.

### Unified Accounting APIs & Data Sync Frameworks

* [Panora](https://panora.dev) - Open-source unified API platform providing normalized schemas for reading and writing accounts, journal entries, invoices, and contacts across accounting platforms. ([Source Code](https://github.com))
* [n8n](https://n8n.io) - Fair-code / open-source workflow automation tool for scripting multi-step migrations between QuickBooks, Xero, Google Sheets, and SQL databases. ([Source Code](https://github.com))

---

## SaaS / Hosted Platforms

* [Xero Conversion Balances](https://xero.com) - Built-in Xero migration workflow for entering trial balance figures, historical comparatives, and open AR/AP invoices at conversion date.
* [QuickBooks Online (Setup & Migration Tools)](https://intuit.com) - Cloud accounting suite offering guided opening balance equity setup, Excel/CSV list imports, and QuickBooks Desktop conversion wizards.
* [FreshBooks](https://freshbooks.com) - Cloud accounting and invoicing software featuring guided chart-of-accounts setup, opening balance entries, and CSV data import tools.
* [Sage Accounting](https://sage.com) - Cloud accounting platform providing structured opening balance wizards for bank accounts, customers, suppliers, and trial balance cutovers.
* [Wave Accounting](https://waveapps.com) - Cloud small-business accounting platform supporting starting account balances, CSV/OFX statement uploads, and bulk transaction imports.
* [Zoho Books](https://zoho.com) - Cloud accounting software offering dedicated Opening Balances setup across asset, liability, equity, AR, and AP accounts with CSV/TSV migration templates.
* [Oracle NetSuite](https://netsuite.com) - Enterprise cloud ERP featuring CSV Import Assistant and SuiteCloud tools for migrating historical trial balances, open transactions, and multi-subsidiary ledgers.
