<div align="center">

# Salesforce Data Migration CLI Tool

**Migrate Salesforce records between orgs while keeping parent-child relationships and referential integrity intact.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![TypeScript](https://img.shields.io/badge/Language-TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Salesforce](https://img.shields.io/badge/Platform-Salesforce-00A1E0?logo=salesforce&logoColor=white)](https://developer.salesforce.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-akohan-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/akohan)

[Quick Start](#quick-start) · [Configuration](#configuration) · [CLI Commands](#cli-commands) · [Report an Issue](https://github.com/akohan91/libak-salesforce-data-migration-cli-tool/issues)

</div>

---

## Table of Contents

- [Salesforce Data Migration CLI Tool](#salesforce-data-migration-cli-tool)
  - [Table of Contents](#table-of-contents)
  - [Overview](#overview)
  - [Features](#features)
  - [Quick Example](#quick-example)
  - [How It Works](#how-it-works)
  - [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Installation](#installation)
    - [Quick Start](#quick-start)
    - [Project Structure](#project-structure)
  - [Configuration](#configuration)
    - [Configuration Properties](#configuration-properties)
      - [Root Level Properties](#root-level-properties)
      - [Tree Config Properties](#tree-config-properties)
      - [Dependency Config To Sync Properties](#dependency-config-to-sync-properties)
  - [CLI Commands](#cli-commands)
    - [Options](#options)
    - [Standard Migration](#standard-migration)
    - [Reference Analyzer \& Dependency Config Generation](#reference-analyzer--dependency-config-generation)
  - [Contributing](#contributing)
  - [License](#license)
  - [Contact](#contact)

---

## Overview

The Salesforce Data Migration CLI Tool is for developers and administrators who need to replicate complex data structures between Salesforce orgs. Whether you're setting up sandboxes, migrating sample data, or creating test datasets, the tool handles the relationships between your records for you.

It is built on top of [JSforce](https://jsforce.github.io/) and uses a configuration-driven approach, so related records keep their connections through the export and import process.

---

## Features

| | Feature | Description |
|---|---|---|
| ✨ | **Relationship-aware migration** | Handles parent-child relationships between Salesforce objects without manual ID mapping. |
| 🎯 | **Configuration-driven** | Define the whole migration structure in a single JSON file. |
| 🔗 | **Hierarchical data** | Migrate nested object structures (e.g., Account → Contact → Case → CaseComment). |
| 🎛️ | **Field-level control** | Exclude specific fields from the migration. |
| 🎪 | **Selective record migration** | Migrate specific root records by ID together with their related record sets. |
| ⚡ | **Built on JSforce** | Uses JSforce database operations (insert, update, upsert, delete) for direct API control. |
| 🔄 | **Upsert support** | Configure external ID fields for idempotent migrations and incremental updates. |
| 🔍 | **Error reporting & rollback** | Unified error reporting for all DML operations, with status codes and affected fields for each failed record, and automatic rollback of inserted records on failure. |
| 🔬 | **Reference analyzer** | Discover field-level relationships and auto-generate dependency configs (insert and sync) before migrating. Skips configured SObjects and records that are already part of the main tree. |
| 🎭 | **Flexible reference mapping** | Map existing records between orgs by matching on a master field (RecordTypes, Products, custom objects, etc.), with optional condition filtering. |
| 💎 | **TypeScript** | Full TypeScript implementation with strict type-checking. |

---

## Quick Example

Migrate one Account and all of its Contacts from `MySandbox` to `MyDevOrg`:

```json
{
  "dependencies": {},
  "treeConfig": {
    "sObjectType": "Account",
    "recordIds": ["001XXXXXXXXXXXXXXX"],
    "children": [
      { "sObjectType": "Contact", "referenceField": "AccountId" }
    ]
  }
}
```

```bash
npm run dev -- --source-org MySandbox --target-org MyDevOrg --export-config migration-config.json
```

---

## How It Works

```mermaid
flowchart LR
    A[Connect to orgs<br/>via sf CLI] --> B[Sync references<br/>dependencyConfigsToSync]
    B --> C[Migrate dependencies<br/>dependencyConfigsToCreate]
    C --> D[Migrate main tree<br/>treeConfig]
    D --> E[Update references<br/>second pass]
    E --> F((Done))
    C -. on DML error .-> R[Rollback inserted<br/>records & exit]
    D -. on DML error .-> R
    E -. on DML error .-> R
```

1. **Connection** – Authenticates to the source and target orgs with the access tokens from the Salesforce CLI (`sf org display`).
2. **Reference syncing** – Processes `dependencyConfigsToSync` first, mapping existing records (RecordTypes, Products, etc.) between orgs by matching on a master field.
3. **Dependency migration** – Processes the `dependencyConfigsToCreate` array, migrating prerequisite objects in the order given.
4. **Query building** – Builds SOQL queries dynamically from object metadata and the configuration.
5. **Hierarchical processing** – Walks the tree configuration recursively from parents to children.
6. **Data export** – Retrieves the `Id`, all lookup/master-detail fields, and every field that is both createable and updateable, minus `excludedFields`. When `externalIdField` is set, only records with a value in that field are retrieved.
7. **Record insertion** – Inserts or upserts the records into the target org with JSforce.
8. **Reference tracking** – Maps source record IDs to target record IDs as records are created (including synced references such as RecordTypes).
9. **Reference resolution** – Updates lookup/master-detail fields in a second pass using the ID mapping.
10. **Error handling & rollback** – Reports detailed errors for each failed record, with status codes and field-level messages. On failure, it deletes the records inserted so far (newest first) and exits with code `1`.

> [!WARNING]
> Rollback only deletes records created by **insert** operations. Records created or changed by **upsert**, and field values changed during the reference-update pass, are not reverted.

---

## Getting Started

### Prerequisites

- **Node.js** >= 18.0.0
- **Salesforce CLI** (`sf`) – [install guide](https://developer.salesforce.com/tools/salesforcecli)
- **Salesforce orgs** – a source and a target org, both authenticated in the Salesforce CLI

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/akohan91/libak-salesforce-data-migration-cli-tool.git
   cd libak-salesforce-data-migration-cli-tool
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Authenticate your source and target orgs with the Salesforce CLI. The aliases you choose here are what you pass to `--source-org` and `--target-org`:

   ```bash
   sf org login web \
     --instance-url https://MyDomainName--SandboxName.sandbox.my.salesforce.com \
     --alias MySandbox

   sf org login web \
     --instance-url https://MyDomainName.develop.my.salesforce.com \
     --alias MyDevOrg
   ```

### Quick Start

1. Copy the example configuration:

   ```bash
   cp migration-config.example.json migration-config.json
   ```

2. Edit `migration-config.json` to define your migration structure:

   ```json
   {
     "dependencies": {
       "dependencyConfigsToCreate": [],
       "dependencyConfigsToSync": [
         {
           "sObjectType": "RecordType",
           "masterField": "DeveloperName",
           "conditionField": null,
           "conditionValues": null
         }
       ],
       "dependencySobjectsToSkip": ["User", "Group"]
     },
     "treeConfig": {
       "sObjectType": "Account",
       "externalIdField": "BackendId__c",
       "recordIds": ["001XXXXXXXXXXXXXXX"],
       "referenceField": null,
       "excludedFields": [],
       "requiredReferences": ["PersonContactId"],
       "children": [
         {
           "sObjectType": "Contact",
           "externalIdField": "BackendId__c",
           "referenceField": "AccountId"
         }
       ]
     }
   }
   ```

3. Run the migration:

   ```bash
   npm run dev -- \
     --source-org MySandbox \
     --target-org MyDevOrg \
     --export-config migration-config.json
   ```

   Add `--analyze-references` to analyze reference fields and generate dependency configs **without** migrating data (see [Reference Analyzer](#reference-analyzer--dependency-config-generation)).

   You can also run the TypeScript entry point directly:

   ```bash
   npx tsx src/index.ts --source-org MySandbox --target-org MyDevOrg --export-config migration-config.json
   ```

4. Monitor the migration. Because this example sets `externalIdField`, records are **upserted**; without it they are inserted:

   ```text
   🚀 Salesforce Data Migration Tool

   📡 Connecting to Salesforce orgs...
       ✅ Successfully connected to source and target orgs

   📄 Loading export configuration...
       ✅ Configuration loaded: migration-config.json

   📥 Syncing references from dependencyConfigsToSync...
   ✅ Syncing references from dependencyConfigsToSync completed successfully

   🔄 Migration dependencies...

   ✅ Migration dependencies completed...

   🔄 Migration main tree...
       ✅ upserted 1 Account record: 001xx000003DGbAAA1
       ✅ upserted 3 Contact records: 003xx000004DGbAAA1, 003xx000004DGbAAA2, 003xx000004DGbAAA3
   🔄 Updating record references...
       ✅ updated 1 Account record: 001xx000003DGbAAA1
       ✅ updated 3 Contact records: 003xx000004DGbAAA1, 003xx000004DGbAAA2, 003xx000004DGbAAA3
   ✅ Updating record references completed...

   ✅ Migration main tree completed...
   ```

   > [!TIP]
   > If `dependencyConfigsToCreate` is `null` or omitted (as in [migration-config.example.json](migration-config.example.json)), the dependencies step prints `⚠️  no dependencies configured.` instead.

### Project Structure

```text
├── src/
│   ├── index.ts                          # Entry point: parses args, connects, runs migration or analyzer
│   ├── services/
│   │   ├── cli.ts                        # CLI options and org connections (via sf CLI)
│   │   ├── database.ts                   # JSforce DML wrapper, describe cache, rollback
│   │   ├── migrate-service.ts            # Dependency + main tree migration
│   │   ├── reference-analyzer-service.ts # --analyze-references implementation
│   │   ├── salesforce-error-handler.ts   # DML result formatting and error output
│   │   ├── sobject-reference-service.ts  # Source → target ID mapping
│   │   └── soql-builder.ts               # Dynamic SOQL generation
│   └── types/
│       └── types.ts                      # Config types and enums
├── migration-config.example.json         # Example configuration
├── eslint.config.ts
├── tsconfig.json
└── package.json
```

---

## Configuration

The configuration file defines the structure of your migration. This example (also in [migration-config.example.json](migration-config.example.json)) migrates an Account with related Contacts, Cases, Opportunities (with line items), and Contracts:

```json
{
  "dependencies": {
    "dependencyConfigsToCreate": [],
    "dependencyConfigsToSync": [
      {
        "sObjectType": "RecordType",
        "masterField": "DeveloperName",
        "conditionField": null,
        "conditionValues": null
      }
    ],
    "dependencySobjectsToSkip": ["User", "Group"]
  },
  "treeConfig": {
    "sObjectType": "Account",
    "externalIdField": "",
    "recordIds": ["001XXXXXXXXXXXXXXX"],
    "referenceField": null,
    "excludedFields": [],
    "children": [
      {
        "sObjectType": "Contact",
        "externalIdField": "",
        "referenceField": "AccountId"
      },
      {
        "sObjectType": "Case",
        "externalIdField": "",
        "referenceField": "AccountId",
        "excludedFields": []
      },
      {
        "sObjectType": "Opportunity",
        "externalIdField": "",
        "referenceField": "AccountId",
        "excludedFields": [],
        "children": [
          {
            "sObjectType": "OpportunityLineItem",
            "externalIdField": "",
            "referenceField": "OpportunityId",
            "excludedFields": []
          }
        ]
      },
      {
        "sObjectType": "Contract",
        "externalIdField": "",
        "referenceField": "AccountId",
        "excludedFields": []
      }
    ]
  }
}
```

### Configuration Properties

#### Root Level Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `dependencies` | object | Yes | Reference mappings and prerequisite object migrations. Use `{}` if you need none. |
| `dependencies.dependencyConfigsToCreate` | array | No | Tree configurations for prerequisite objects that must be migrated before the main tree (e.g., Products for PricebookEntries). |
| `dependencies.dependencyConfigsToSync` | array | No | Reference mapping configurations that match existing records between orgs by a master field (e.g., RecordTypes by `DeveloperName`). |
| `dependencies.dependencySobjectsToSkip` | array | No | SObject API names to skip during reference analysis and dependency generation (e.g., `["User", "Group"]`). |
| `treeConfig` | object | Yes | Configuration for the main hierarchical (tree-based) migration. |

#### Tree Config Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `sObjectType` | string | Yes | API name of the Salesforce object (e.g., `"Account"`, `"Contact"`). |
| `externalIdField` | string | No | External ID field for upsert operations. Leave empty to insert. |
| `recordIds` | array | Root only | IDs of the root records to migrate. Not used for children. |
| `referenceField` | string | Children only | Lookup/master-detail field that references the parent (e.g., `"AccountId"`). `null` for root objects. |
| `excludedFields` | array | No | Field API names to exclude from the migration. Defaults to none. |
| `requiredReferences` | array | No | Reference fields to read back from the target org after insertion (e.g., `["PersonContactId"]` for Person Accounts). |
| `children` | array | No | Child object configurations with the same structure; supports nested hierarchies. |

> [!NOTE]
> For root objects (like Account), set `referenceField` to `null` and specify `recordIds`. For child objects, specify the field that references the parent (e.g., `"AccountId"` for Contact). Child records are queried automatically from the parent record IDs, so children don't need `recordIds`.

> [!NOTE]
> `excludedFields` applies to regular data fields. `Id` and lookup/master-detail fields are always queried so that references can be remapped; a lookup whose target record was not migrated or synced is dropped automatically.

> [!TIP]
> **Upsert mode:** when `externalIdField` names a valid external ID field, the tool upserts instead of inserting. This makes migrations idempotent: running the same migration again updates existing records instead of creating duplicates. Records with no value in the external ID field are excluded from the migration.

> [!TIP]
> **Required references:** use `requiredReferences` for reference fields that Salesforce generates and that child records need. For example, Person Accounts automatically get a `PersonContactId`. After insertion, the tool queries the target org for these fields and adds them to the ID mapping used for child records.

#### Dependency Config To Sync Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `sObjectType` | string | Yes | API name of the SObject to sync (e.g., `"RecordType"`, `"Product2"`). |
| `masterField` | string | Yes | Field used to match records between orgs (e.g., `"DeveloperName"` for RecordTypes). |
| `conditionField` | string | No | Field used to filter the records to sync. `null`/empty for no filtering. Ignored for RecordType. |
| `conditionValues` | array | No | Values for `conditionField`. `null`/empty for no filtering. Ignored for RecordType. |

`dependencyConfigsToSync` maps any reference records between orgs by matching on a master field. Common use cases:

| Object | Match by | Filter by |
|--------|----------|-----------|
| **RecordType** | `DeveloperName` | `SobjectType` (automatic) |
| **Product2** | `ProductCode` | — |
| **Custom objects** | Any unique / external ID field | Optional |

> [!NOTE]
> For `RecordType`, the tool always filters by `SobjectType` using every SObject type in `treeConfig` and `dependencyConfigsToCreate`; `conditionField` and `conditionValues` are ignored. If `dependencyConfigsToSync` is `null` or omitted, RecordType syncing is added by default. An empty array (`[]`) disables syncing.

> [!WARNING]
> `masterField` must be a field on the synced object itself. Relationship paths such as `Product2.ProductCode` (for PricebookEntry) are not resolved, so records won't match.

---

## CLI Commands

### Options

| Option | Alias | Description |
|--------|-------|-------------|
| `--source-org <name>` | `-s` | Alias or username of the org to read data from. |
| `--target-org <name>` | `-t` | Alias or username of the org to write data to. Also required with `--analyze-references`. |
| `--export-config <name>` | `-e` | Path to the migration configuration file. |
| `--analyze-references` | `-a` | Run the reference analyzer instead of migrating. |

> [!NOTE]
> `--source-org`, `--target-org`, and `--export-config` are needed on every run: the tool connects to both orgs before it reads the configuration.

### Standard Migration

Migrate data from the source org to the target org:

```bash
npm run dev -- \
  --source-org MySandbox \
  --target-org MyDevOrg \
  --export-config migration-config.json
```

### Reference Analyzer & Dependency Config Generation

Analyze the reference fields in your data structure and generate both dependency insert configs (`dependencyConfigsToCreate`) and sync configs (`dependencyConfigsToSync`) for objects that aren't part of the main `treeConfig`, without migrating anything:

```bash
npm run dev -- \
  --source-org MySandbox \
  --target-org MyDevOrg \
  --export-config migration-config.json \
  --analyze-references
```

The reference analyzer:

- Loads every record in the source org selected by your `treeConfig`
- Finds populated reference fields across all of those objects
- Resolves the target SObject type of each reference (including polymorphic lookups, by record ID prefix)
- Detects unique external ID fields on each referenced object
- Collects the referenced record IDs per object type
- **Generates ready-to-use dependency configurations** as JSON (both insert and sync configs)
- Skips the SObjects in `dependencySobjectsToSkip` and records that are already part of the main tree

**Output includes:**

1. **Dependencies Map** – each `SObject.Field` mapped to the referenced SObject type and record IDs (e.g., `Account.OwnerId` → `User`).
2. **Dependencies Configs to Insert** – complete insert configurations with:
   - SObject API names
   - Detected external ID fields
   - All referenced record IDs
3. **Dependencies Configs to Sync** – reference mapping configurations with:
   - SObject API names
   - Empty `masterField` placeholders (fill these in manually)
   - Empty condition fields and values

Use this to understand your data structure and to build the `dependencyConfigsToCreate` and `dependencyConfigsToSync` arrays for complex migrations.

> [!TIP]
> The configs are printed as single-line JSON. If an object has more than one unique external ID field, the generated `externalIdField` lists them comma-separated. Keep only one before using the config.

---

## Contributing

Contributions are welcome! Whether you're fixing bugs, improving documentation, or adding features, your help makes this tool better for everyone.

1. **Fork** the repository and clone your fork.
2. **Create** a branch from `develop` using the naming conventions below:

   ```bash
   git checkout develop
   git checkout -b feature/your-feature-name
   ```

3. **Commit** your changes: `git commit -m "Add some feature"`
4. **Push** the branch: `git push origin feature/your-feature-name`
5. **Open** a pull request against `develop`.

| Type | Branch name |
|------|-------------|
| ✨ Feature | `feature/short-description` |
| 🐛 Bug fix | `bugfix/short-description` |
| 📝 Documentation | `docs/short-description` |

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Contact

**Andrei Kakhanouski** – [LinkedIn](https://www.linkedin.com/in/akohan)

Have questions or want to collaborate? Reach out on LinkedIn or [open an issue](https://github.com/akohan91/libak-salesforce-data-migration-cli-tool/issues) on GitHub.

---

<p align="center">Made with ❤️ for the Salesforce Community</p>
