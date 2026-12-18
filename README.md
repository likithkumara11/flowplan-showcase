<div align="center">

# 📊 FlowPlan

**AI-enabled operations planning platform**

<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white"/>
<img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white"/>
<img src="https://img.shields.io/badge/RAG-Policy%20Library-555555?style=flat-square"/>
<img src="https://img.shields.io/badge/LLM-Agnostic-555555?style=flat-square"/>

</div>

## Overview

FlowPlan is a company-neutral operations planning platform that brings demand, inventory, capacity and production planning into one place. It includes **Ask Loki**, an embedded AI planning assistant that answers planning questions using live, validated data.

FlowPlan is deliberately focused on planning. It is not an accounting, purchasing or CRM system, which keeps the product simple and the data model clean.

## Modules

| Module | What it does |
|---|---|
| **Demand Baseline** | Imports projections and keeps every source row, with data-quality notes for missing values |
| **Customers and Sales Orders** | Compares actual orders against the demand baseline |
| **Scenario Builder** | Groups items and models planning scenarios |
| **Inventory** | Reconciles on-hand, available, committed and back-ordered stock |
| **Capacity Planning** | Backward scheduling against production lines, tables and shifts |
| **Production Tracking** | Daily execution tracking and exceptions |
| **NetSuite Integrations** | Administrator screen for ERP data connections |
| **Ask Loki** | AI planning assistant with tool calling and RAG |

## AI Architecture

```mermaid
flowchart LR
  U[Planner] --> UI[Ask Loki chat]
  UI --> GW[Authenticated AI gateway]
  GW --> N8N[n8n orchestration]
  N8N --> LLM[LLM provider<br/>Gemini, OpenAI, Claude or customer-hosted]
  N8N --> REG[Allowlisted tool registry]
  REG --> SVC[Planning services<br/>demand, inventory, capacity, workforce]
  SVC --> DB[(PostgreSQL)]
  N8N --> RAG[Approved policy library<br/>RAG]
```

- **LLM-agnostic design:** the model interprets the question and selects a tool. FlowPlan owns calculations, validation, authorization and database writes, so the provider can change without touching business logic
- **Tool calling with guardrails:** the model can only choose from an allowlisted tool registry, and FlowPlan validates every tool call and its inputs before running it
- **Retrieval-augmented generation (RAG):** answers draw on an approved policy library. Administrators upload, review, version, approve and retire documents, and only approved versions are retrievable
- **Deterministic fallback:** if the AI workflow does not complete, FlowPlan answers with an approved local query, so planners are never left without an answer
- **Transparency:** every answer shows whether it came from the model with validated data or from the fallback

## Security

- Invite-only authentication with role-based access (administrator and planner roles)
- Rate-limited login, recovery and invitation flows
- Planning APIs require a verified session

## Engineering Practices

- Automated test suite covering imports, planning logic, authentication, RAG and integrations
- Database migrations and a documented local setup on plain PostgreSQL
- Dated implementation log and architecture documents updated with every functional change

## Note

This repository is a portfolio write-up. The application source is kept in a private repository. Screenshots and examples use synthetic data.
