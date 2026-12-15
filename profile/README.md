# NOCCCD Data Team

Data infrastructure and analytics for **North Orange County Community College District** — managed by [NOCCCD District](https://www.nocccd.edu/) and serving [Cypress College](https://www.cypresscollege.edu/), [Fullerton College](https://www.fullcoll.edu/), and [North Orange Continuing Education (NOCE)](https://noce.edu/).

## Repositories

🌐 Public. All other repos are private: visible only to members of the organization.

### Warehouse

| Repo | Description | Stack |
|------|-------------|-------|
| [**nocccd-edw**](https://github.com/nocccd-data/nocccd-edw) | Enterprise Data Warehouse built with dbt on Oracle — Banner staging, intermediate logic, and a star schema (11 dims + 2 facts) in `EDW_PROD` | ![dbt](https://img.shields.io/badge/dbt-FF694B?logo=dbt&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle-F80000?logo=oracle&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?logo=amazondocumentdb&logoColor=white) |
| [**nocccd-flexit-docker-deploy**](https://github.com/nocccd-data/nocccd-flexit-docker-deploy) | FlexIt on Docker (FlexIt app, PostgreSQL content database, Nginx proxy with TLS) — runs the nightly production dbt build of `nocccd-edw` | ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![dbt](https://img.shields.io/badge/dbt-FF694B?logo=dbt&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?logo=nginx&logoColor=white) |
| [**nocccd-sql**](https://github.com/nocccd-data/nocccd-sql) | Oracle SQL and PL/SQL for the district and each campus — `DWH` views, materialized views, functions, procedures and refresh jobs, MIS extract queries, Argos datablocks, and ad-hoc queries | ![SQL](https://img.shields.io/badge/SQL-4479A1?logo=amazondocumentdb&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle-F80000?logo=oracle&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) |

### Dashboards

| Repo | Description | Stack |
|------|-------------|-------|
| [**nocccd-streamlit**](https://github.com/nocccd-data/nocccd-streamlit) 🌐 | NOCCCD Data Hub — Streamlit dashboards (Board goals, KPIs, seat counts, equity analysis) plus the daily pipeline that extracts Oracle data into Hyper extracts on Tableau Cloud; PDF/Excel exports and report mailings | ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Tableau](https://img.shields.io/badge/Tableau-E97627?logo=tableau&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle-F80000?logo=oracle&logoColor=white) |
| [**nocccd-tableau**](https://github.com/nocccd-data/nocccd-tableau) | Tableau Cloud workbooks and their refresh scripts — Qualtrics and Oracle data built into Hyper extracts and published as data sources (Adjunct Office Hours, Personnel Dashboard), and the yearly SCFF Validation workbooks | ![Tableau](https://img.shields.io/badge/Tableau-E97627?logo=tableau&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle-F80000?logo=oracle&logoColor=white) ![Qualtrics](https://img.shields.io/badge/Qualtrics-00B4EF?logo=qualtrics&logoColor=white) |

### Reporting pipelines

| Repo | Description | Stack |
|------|-------------|-------|
| [**nocccd-scff**](https://github.com/nocccd-data/nocccd-scff) | Student Centered Funding Formula — loads the CCCCO SCFF and COCI release files and the non-term reference files (FirstsRef, StuIDRef, StuBasic) into `DWH`, where the SCFF Validation workbooks in `nocccd-tableau` read the SCFF files; the reference files are for nocccd-edw's SCFF models | ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle-F80000?logo=oracle&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) |
| [**nocccd-nsc**](https://github.com/nocccd-data/nocccd-nsc) | National Student Clearinghouse (NSC) StudentTracker — builds the submission file from Banner, exchanges files with NSC over SFTP, and loads the return into `DWH` | ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle-F80000?logo=oracle&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) |
| [**nocccd-ge**](https://github.com/nocccd-data/nocccd-ge) | Gainful Employment (FVT/GE) annual reporting — loads the campuses' NSC cohort files into `DWH`, fills in the financial amounts from Banner, and exports the files for upload back to NSC | ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle-F80000?logo=oracle&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) ![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white) |
| [**nocccd-k16**](https://github.com/nocccd-data/nocccd-k16) | K-16 grant reporting — queries Banner and builds a headless Excel pivot dashboard from scratch (no template, no Excel app) | ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle-F80000?logo=oracle&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white) ![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white) |
| [**nocccd-320**](https://github.com/nocccd-data/nocccd-320) | CCFS-320 attendance report (SAAM) — rebuilds Banner's 320 Standardized Form from the SVRCALD/SVRCALS exports, applies the CCCCO summer rule and the 2026-27 lab-hour adjustment, and writes an Excel workbook | ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle-F80000?logo=oracle&logoColor=white) ![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white) |

## Architecture

```mermaid
flowchart LR
    subgraph SRC["Sources"]
        Banner[("Banner SIS<br/>REPT")]
        CCCCO["CCCCO SCFF and<br/>reference files"]
        Qualtrics["Qualtrics<br/>survey exports"]
        NSCsvc["National Student<br/>Clearinghouse"]
    end

    subgraph DB["Oracle DWHDB"]
        EDW[("EDW_PROD<br/>dbt star schema")]
        DWH[("DWH schema<br/>views, MVs, loaded tables")]
    end

    FlexIt["FlexIt on Docker<br/>nightly dbt build"] --> EDW
    Banner -->|dblink| EDW
    Banner -.->|dblink| DWH
    SQL["nocccd-sql<br/>views, MVs, jobs"] --> DWH

    CCCCO --> SCFF["nocccd-scff<br/>loaders"] --> DWH
    Banner --> NSC["nocccd-nsc"]
    NSC <-->|SFTP| NSCsvc
    NSC --> DWH
    NSCsvc <-->|"FVT/GE files<br/>via campuses"| GE["nocccd-ge"]
    GE <--> DWH

    Banner --> Pipe["Streamlit pipeline<br/>daily"]
    EDW --> Pipe
    DWH --> Pipe
    Pipe -->|Hyper| TC["Tableau Cloud"]
    TC --> App["Streamlit app"]

    Qualtrics --> TabRefresh["nocccd-tableau<br/>refresh scripts"]
    Banner --> TabRefresh
    DWH --> TabRefresh
    TabRefresh -->|Hyper| TC
    TabRefresh --> SCFFWB["SCFF Validation<br/>packaged workbooks"]

    Banner --> K16["nocccd-k16"] --> XL["Excel workbooks"]
    Banner --> C320["nocccd-320"] --> XL

    style Banner fill:#F80000,color:#fff
    style EDW fill:#F80000,color:#fff
    style DWH fill:#F80000,color:#fff
    style FlexIt fill:#2496ED,color:#fff
    style TC fill:#E97627,color:#fff
    style TabRefresh fill:#E97627,color:#fff
    style SCFFWB fill:#E97627,color:#fff
    style Pipe fill:#FF4B4B,color:#fff
    style App fill:#FF4B4B,color:#fff
    style K16 fill:#217346,color:#fff
    style C320 fill:#217346,color:#fff
    style XL fill:#217346,color:#fff
    style NSC fill:#1F6FEB,color:#fff
    style GE fill:#1F6FEB,color:#fff
    style SCFF fill:#1F6FEB,color:#fff
```

- **Banner** is read from the REPT reporting database; DWHDB reaches it over a database link.
- **`EDW_PROD`** is rebuilt every night by dbt (`nocccd-edw`), run by FlexIt. `EDW_DEV` holds the same build for user testing before production.
- **`DWH`** is the shared warehouse schema: views, materialized views and refresh jobs from `nocccd-sql`, and the tables the SCFF, NSC and GE loaders write.
- **Tableau Cloud** cannot reach the on-premises database, so the Streamlit pipeline and the Tableau refresh scripts build Hyper extracts locally and publish them. The Streamlit app reads those extracts and never queries Oracle. The SCFF Validation workbooks are the exception: they are built as packaged Tableau workbooks and shared as files, not published.
- The daily Streamlit and Tableau refreshes run on an always-on district Windows workstation, after the nightly dbt build.

## Tech Stack

- **Source system**: Ellucian Banner (Student Information System) on Oracle
- **Data warehouse**: dbt (`dbt-core` + `dbt-oracle`) on Oracle — Banner staging, intermediate transformations, dimensional marts (dims & facts); shared DataCampus packages for Banner sources and CCC macros
- **Warehouse SQL**: Oracle SQL and PL/SQL — views, materialized views, functions, procedures, `DBMS_SCHEDULER` refresh jobs; Argos datablocks
- **Scheduling**: FlexIt on Docker for the nightly production dbt build; Windows Task Scheduler on a district workstation for the daily Hyper refreshes
- **Dashboards**: Streamlit on Streamlit Community Cloud, reading Hyper extracts from Tableau Cloud; Tableau Cloud workbooks on script-published data sources (pantab + Tableau Server Client)
- **Pipelines & analysis**: Python 3.13, pandas, python-oracledb (Instant Client), SQLAlchemy, Jupyter (ad-hoc notebooks)
- **Outputs**: Excel (openpyxl, XlsxWriter, excelize), PDF (pypdf, ReportLab), SFTP to NSC (paramiko), report mail through GitHub Actions
- **Quality**: ruff, pyright and pytest for Python; sqlfluff for dbt SQL
