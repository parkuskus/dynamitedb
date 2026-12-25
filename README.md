# DynamiteDB

![DynamiteDB Interactive CLI & Server](docs/images/dynamitedb-cli.png)

## Overview

A relational mini-DBMS built in Java for **IF3140 Database Systems**. DynamiteDB separates the system into five decoupled core components: Query Processor (QP), Query Optimizer (QO), Storage Manager (SM), Concurrency Control Manager (CCM), and Failure Recovery Manager (FRM), communicating exclusively through shared interfaces in `contracts`. This repository contains the multi-module Gradle project, shared contract definitions, component implementations, application composition (`app`), integration tests, and collaboration tooling.

## Features

- **Query Processor (`query-processor`)**: Client-facing session and SQL execution boundary, TCP server and CLI client, plan translation, expression evaluation, relational operators (`Scan`, `IndexScan`, `Filter`, `Project`, `BlockNestedLoopJoin`, `Sort`), DML writes (`INSERT`, `UPDATE`, `DELETE`), and transaction command execution (`BEGIN`, `COMMIT`, `ABORT`).
- **Query Optimizer (`query-optimizer`)**: SQL lexing, statement and expression parsing, catalog-based binding, cost estimation, selection/projection pushdown rewrites, join reordering, access-path selection (Hash / B+ Tree), best-plan selection, and plan visualization.
- **Storage Manager (`storage-manager`)**: Page-based heap storage with buffer pool and disk manager, canonical record serialization, catalog and statistics management (`StorageCatalogAdapter`), and index management supporting Hash and B+ Tree indexes.
- **Concurrency Control Manager (`concurrency-manager`)**: Transaction lifecycle management (`TransactionRegistry`, `ConcurrencyManagerImpl`), interchangeable protocols (Strict 2PL and strict no-wait Timestamp Ordering), lock management, deadlock detection with wait-for graphs, conflict serializability checking, and maintenance admission control.
- **Failure Recovery Manager (`recovery-manager`)**: Write-Ahead Logging (WAL) with framed log codecs and durable `fsync`, transaction rollback/undo with Compensation Log Records (CLRs), transaction-consistent checkpointing, crash recovery (analysis, redo, undo), and atomic generation-based historical recovery.
- **Shared Contracts (`contracts`)**: Single source of truth for cross-component APIs, data types, errors, and testing reports so components never depend directly on each other's implementation modules.
- **Application & Integration (`app`, `integration-tests`)**: Wires all five components together with CLI/server entry points and structural integration checks.

## Project Structure

```text
contracts/              Shared cross-component interfaces, models, errors, and test reports
query-processor/        Query Processor (QP): session, server/CLI, operators, writes
query-optimizer/        Query Optimizer (QO): lexer, parser, binder, rewrites, cost estimator
storage-manager/        Storage Manager (SM): buffer pool, disk, heap, serializer, catalog, indexes
concurrency-manager/    Concurrency Control Manager (CCM): transactions, Strict 2PL, timestamp, deadlock
recovery-manager/       Failure Recovery Manager (FRM): WAL, undo, checkpoint, crash & historical recovery
app/                    Application composition, CLI, and TCP server entry points
integration-tests/      Structural checks through shared contracts and app wiring
docs/                   Local architecture and contract workflow references
scripts/                Repository helper scripts
.githooks/              Versioned Git hooks (format, lint, build)
CONTRIBUTING.md         Branching, commit, and pull request guidelines
README.md               Repository summary
```

## Interface

DynamiteDB exposes a TCP server and an interactive SQL CLI client through the `app` module.

| Mode | Command | Description |
| --- | --- | --- |
| Stub server | `server --stub [--host 127.0.0.1] [--port 7777] [--data-dir data]` | Starts the TCP server with real module wiring across all five components. |
| Mock server | `server --mock [--host 127.0.0.1] [--port 7777]` | Starts the legacy mock demo server. |
| CLI client | `cli [--host 127.0.0.1] [--port 7777]` | Connects to a running server and opens the interactive `db>` SQL prompt. |
| Driver | `driver [--suite \| --file path]` | Runs the standalone mock driver suite or a SQL script file. |

In the interactive CLI (`db>`), end each SQL statement with `;`. Use `exit`, `quit`, or `:quit` to leave the session.

## Dependencies & Prerequisites

- **JDK 21** with `JAVA_HOME` configured and its `bin` directory on `PATH`.
- **Git** for version control and optional local pre-commit hooks.
- **Gradle 9.2.1** via the included wrapper (`gradlew` / `gradlew.bat`); no global Gradle installation is required. The first build requires internet access to download Gradle and dependencies.

## How to Run

### Build the project

Windows PowerShell:

```powershell
.\gradlew.bat projects
.\gradlew.bat clean build
```

macOS / Linux:

```sh
./gradlew projects
./gradlew clean build
```

### Run the server

```sh
./gradlew :app:run --args='server --stub --host 127.0.0.1 --port 7777'
```

On Windows PowerShell:

```powershell
.\gradlew.bat :app:run --args="server --stub --host 127.0.0.1 --port 7777"
```

### Local quality checks

Enable the versioned Git hooks once per clone:

```sh
git config --local core.hooksPath .githooks
```

| Task | macOS / Linux / Git Bash | Windows PowerShell |
| --- | --- | --- |
| Format | `./gradlew format` | `.\gradlew.bat format` |
| Lint | `./gradlew lint` | `.\gradlew.bat lint` |
| Build | `./gradlew clean build` | `.\gradlew.bat clean build` |

Java code uses Google Java Format and treats compiler warnings as errors.

## Contributor

**Super Group: DynamiteDB** (IF3140 Database Systems)

Component and individual responsibilities below follow the *Final Architecture DynamiteDB* specification.

### Group 1 - Failure Recovery Manager (FRM)

| Student ID | Name | Role | Responsibility |
| ---: | --- | :---: | --- |
| 13524067 | Bryan Pratama Putra Hendra | FR2 | WAL, log file, codec, records, and events (FR-01–FR-03) |
| 13524094 | Ishaq Irfan Farizal | FR3 | Transaction rollback / undo (FR-04) |
| 13524070 | A. Fawwaz Azam Wicaksono | FR4 | Historical Recovery |
| 13524061 | Muhammad Aufar Rizqi Kusuma | FR5 | Checkpoint |
| 13524115 | Ega Luthfi Rais | FR1 | Recovery facade, initialization, and recovery driver (FR-08–FR-09) |
| 13521028 | M Zulfiansyah Bayu Pratama | FR6* | Crash Recovery (FR-07) |

*\*Legacy FR6 is retained as a supporting contributor role for crash recovery (FR-07).*

### Group 2 - Query Processor (QP)

| Student ID | Name | Role | Responsibility |
| ---: | --- | :---: | --- |
| 13524073 | Keisha Rizka Syofyani | QP3 | Scan, filter, project, and DELETE (QP-05, QP-06, QP-07) |
| 13524103 | Reynard Nathanael | QP4 | Join and sort operators (QP-08, QP-09) |
| 13524076 | Fayyaz Akmal Lauda | QP2 | Plan translation and expression evaluation (QP-03, QP-04) |
| 13524022 | Ishak Palentino Napitupulu | QP1 | Request/session boundary and server/CLI (QP-01, QP-02, QP-14) |
| 13524124 | Zahran Alvan Putra Winarko | QP5 | Writes, transaction coordination, and index operations (QP-10–QP-13) |

### Group 3 - Storage Manager (SM)

| Student ID | Name | Role | Responsibility |
| ---: | --- | :---: | --- |
| 13524034 | Jason Edward Salim | SM1 | Storage facade, heap, and CRUD entry points (SM-04–SM-07, SM-15) |
| 13524119 | Nathanael Shane Bennet | SM5 | Index manager and Hash / B+ Tree implementations (SM-10–SM-11) |
| 13524082 | Zeki Amani | SM3 | Record serialization and physical row/page format (SM-02–SM-03) |
| 13524052 | Raynard Fausta | SM2 | Buffer pool, disk manager, and page (SM-01, SM-12–SM-13) |
| 13524010 | Audric Y. M. Simatupang | SM4 | Catalog, statistics, initial database, and `StorageCatalogAdapter` (SM-08–SM-09, SM-14) |

### Group 4 - Query Optimizer (QO)

| Student ID | Name | Role | Responsibility |
| ---: | --- | :---: | --- |
| 13524064 | Stefani Angeline Oroh | QO1 | Lexer/parser/optimizer facade, plan building, and visualization (QO-01–QO-03, QO-15–QO-16) |
| 13524106 | Michael James Liman | QO2 | Statement and expression parsing (QO-04–QO-06) |
| 13524136 | Neswa Eka Anggara | QO3 | Binder and cost estimation (QO-07–QO-08) |
| 13524001 | Samuelson D. Tanuraharja | QO4 | Selection/projection pushdown rewrites (QO-09–QO-10) |
| 13524130 | Faris Wirakusuma Triawan | QO5 | Join rewrites, enumeration, and access-path selection (QO-11–QO-14) |

### Group 5 - Concurrency Control Manager (CCM)

| Student ID | Name | Role | Responsibility |
| ---: | --- | :---: | --- |
| 13524037 | Nicholas Wise Saragih Sumbayak | CC2 | Strict 2PL and lock management (CC-06) |
| 13524133 | Muhammad Daffa Arrizki Yanma | CC5 | Deadlock monitoring, schedule checks, and driver (CC-07, CC-10) |
| 13524046 | Farrell Limjaya | CC3 | Recovery bridge and maintenance/recovery initialization (CC-03–CC-05) |
| 13524142 | Rasyad Satyatama | CC4 | Timestamp protocol/registry and serializability checks (CC-08–CC-09) |
| 13524109 | Helena Kristela Sarhawa | CC1 | Transaction registry, manager facade, and protocol selection (CC-01–CC-02) |
