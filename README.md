# AutoVault

**AutoVault** is a full-stack industrial Product Data Management (PDM) platform built to manage versioned CAD drawings, nested Bill of Materials (BOM) assemblies, and vendor-part relationships with enterprise-grade access control and audit logging.

**Live Application:** [auto-vault-eosin.vercel.app](https://auto-vault-eosin.vercel.app/)

---

## Overview

Manufacturing and engineering teams often struggle with scattered CAD revisions, flat spreadsheets for multi-level assemblies, and untracked part modifications. AutoVault centralizes engineering data into a single relational system with strict revision control, visual document inspection, and automated compliance tracking.

## Core Features

- **Versioned CAD & Document Vault:** Upload, store, and manage iterative revisions of engineering drawings and PDFs via Supabase Storage, complete with an integrated in-browser PDF viewer.
- **Nested BOM Assembly Management:** Model parent-child part hierarchies and multi-level assemblies to track component quantities and dependencies across products.
- **Vendor & Part Tracking:** Maintain a centralized catalog of internal parts and external vendor components, linked directly to active assemblies.
- **Role-Based Access Control (RBAC):** Granular permission enforcement separating engineering, review, and administrative workflows.
- **Automated Audit Logging:** Database-level triggers record creation, modification, and deletion events across critical tables for complete traceability.

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Next.js (App Router), React |
| **Language** | TypeScript |
| **Styling** | Tailwind CSS, PostCSS |
| **Database & Auth** | PostgreSQL, Supabase (Auth, Row-Level Security, Triggers) |
| **Storage & Rendering** | Supabase Storage, PDF.js / Custom PDF Worker |
| **Deployment** | Vercel |

## Project Structure

```text
AutoVault/
├── public/                 # Static assets and PDF worker files
├── src/                    # Application source code (App Router pages, components, lib)
├── next.config.ts          # Next.js configuration
├── pdf.d.ts                # TypeScript declarations for PDF rendering
├── pdf-worker.d.ts         # TypeScript declarations for PDF background worker
├── package.json            # Dependencies and scripts
└── tsconfig.json           # TypeScript compiler configuration

```

## Getting Started

### Prerequisites

* Node.js 18+ and npm
* A Supabase project (PostgreSQL database, Auth, and Storage bucket configured)

### Local Installation

1. **Clone the repository:**
```bash
git clone [https://github.com/ardrarai/AutoVault.git](https://github.com/ardrarai/AutoVault.git)
cd AutoVault

```


2. **Install dependencies:**
```bash
npm install

```


3. **Configure environment variables:**
Create a `.env.local` file in the root directory and add your Supabase project credentials:
```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

```


4. **Run the development server:**
```bash
npm run dev

```


Open [http://localhost:3000](http://localhost:3000) in your browser.
