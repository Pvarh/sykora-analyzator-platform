# Analyzator Platform

> Manufacturing analytics ecosystem — sales, payroll, parts, production · Employer: [Sykora](https://github.com/sykora) · Role: IT Manager / lead developer

## Problem

Sykora's operations span sales, payroll, procurement, and CNC production — all backed by a shared HELIOS ERP database but with no unified analytics layer. Each department relied on manual Excel exports or ad-hoc SQL queries. There was no way to compare employee performance, track procurement costs, or monitor machine output in real time.

## Approach

Built a platform of five purpose-built analytics modules, each focused on one operational domain but all reading from the same MS SQL backbone. Started with a Python/Streamlit prototype for sales analytics, then rewrote it as a proper FastAPI + Next.js application. As new departments requested visibility, spun up dedicated Next.js modules — each self-contained with its own Docker deployment but sharing the same database and UI conventions.

## Modules

| Module | Purpose | Stack | Port |
|---|---|---|---|
| **Analyzator** (v1) | Sales analytics — KPIs, commissions, employee benchmarking | Python · Streamlit · Pandas · Plotly | 8501 |
| **Analyzator-Next** (v2) | Sales analytics rewrite — proper client-server split | FastAPI · Next.js 14 · Zustand · JWT auth | 3000/8000 |
| **mzdy-analyzator** | Payroll analytics — salary dashboards, YoY comparison, wage-growth leaderboards | Next.js 14 · next-auth | 3000 |
| **diely-analyzator** | Parts/procurement — supplier analytics, stock movements, order proposals, Blum integration | Next.js 14 | 3003 |
| **vyroba-analizator** | Production floor — CNC machine stats, production runs, complaints | Next.js 16 · React 19 | 3001 |

## Architecture

```mermaid
graph TB
    subgraph "Shared Infrastructure"
        DB[(HELIOS ERP<br/>MS SQL Server)]
        NAS[/Brema CNC<br/>Network Share/]
    end

    subgraph "Analytics Modules"
        A1[Analyzator v1<br/>Streamlit :8501]
        A2[Analyzator-Next<br/>FastAPI + Next.js]
        M[mzdy - Payroll<br/>Next.js :3000]
        D[diely - Parts<br/>Next.js :3003]
        V[vyroba - Production<br/>Next.js :3001]
    end

    A1 -->|pymssql| DB
    A2 -->|pymssql| DB
    M -->|mssql npm| DB
    D -->|mssql npm| DB
    V -->|mssql npm| DB
    V -->|read-only mount| NAS

    subgraph "External"
        BL[Blum Hardware<br/>Procurement Data]
    end
    D --> BL
```

## Highlights

- **Platform evolution visible:** started as a single Python script, grew into 5 production modules across 3 years — demonstrates iterating with the business, not over-engineering upfront
- **Blum hardware integration:** the parts module ingests procurement data from Blum (Europe's largest furniture hardware supplier) to automate reorder proposals based on warehouse movement patterns
- **Live CNC machine data:** the production module mounts a network share from Brema panel saws and consumes machine statistics directly — no ETL, no batch jobs
- **Custom fiscal calendar:** Sykora's reporting month starts on the 7th, not the 1st — all date logic throughout the platform respects this non-standard boundary
- **5 modules, 1 developer** — designed, built, and maintained by a single IT manager while also running the rest of the company's IT

## What's not here

Source is proprietary to Sykora and not published. This repo documents architecture and outcomes only.
