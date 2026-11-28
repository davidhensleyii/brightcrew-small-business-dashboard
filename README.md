# BrightCrew Small Business Dashboard Tutorial Source

**Note:** This repository contains the **source code for a tutorial**, not a deployed application or live business data. It is designed to be extracted and run locally in Codex to demonstrate full-stack development, automation, and AI integration patterns.

## 📦 Installation & Setup

The root of this repository contains `brightcrew-source.zip`. This archive includes the complete source tree (131 entries).

**Verification:**
- **SHA256:** `c4e1ba267b38088961dc490093eb6aff8751addfc22fdc17c95e748ea7e6e8e6`
- **Download Link:** [brightcrew-source.zip](https://github.com/davidhensleyii/brightcrew-small-business-dashboard/raw/refs/heads/main/brightcrew-source.zip)

### Quick Start (Local Development)

1.  **Extract** the ZIP file to your local machine.
2.  Open the extracted project folder in **Codex**.
3.  Run the following commands in sequence:

```bash
npm ci
npm run build
npm run db:local
npm run dev
```

### Testing & Verification

Run the test suite to validate functionality:

```bash
npm test
npm run typecheck
npm run test:integration
node tests/automation-lifecycle.mjs
```

> **⚠️ API Test Requirement:** The automation lifecycle script (`tests/automation-lifecycle.mjs`) and integration tests require a running local server for the API. Ensure `npm run dev` is active before executing these commands.

## 🛠 Key Features & Architecture

### Currency Handling
- **Rate Card UI:** Displays amounts in standard currency format (e.g., $100.00).
- **Storage:** All monetary values are stored internally as **cents** to ensure precision.

### Authentication & Site Isolation
- **Mock Sign-In:** Local-only development environment; no real credentials required for testing.
- **Site Ownership:** The deployed site is owner-private.
  - **Initial Setup:** Upon first extraction, you must explicitly ask the Codex with Sites plugin to create a new OWNER-PRIVATE Site for this project and save the returned Project ID.
  - **Data Isolation:** Subsequent updates reuse this saved ID; the system strictly avoids using the creator's site ID to ensure data isolation between users.

### Automation & Workers
- **Recurring Worker:** A desktop worker runs every five minutes.
  - **Configuration Required:** The worker does not exist automatically. You must configure the five-minute Codex desktop task using the full prompt provided in the extracted project's `README.md`.
  - **Requirements:** Requires an awake, online Mac with Codex available to execute tasks.
- **AI Integration:**
  - **6 AI Cards:** Manual prompt invocation supported.
  - **Job Briefs:** One job brief saved and readback tested successfully.

### Booking & Reminders
- **Proven Workflows:** Real exact-slot inquiry booking confirmations and due reminders are functional using owned accounts without manual owner intervention after the initial inquiry.
- **Limitations:** Not every edge case has been live-proven in this tutorial context.

## ⚠️ Important Clarifications

- **No Embedded Secrets:** This repo contains no embedded API keys, credit card charges, payroll processing, tax filing logic, or cloud SLA configurations.
- **Initial Config:** Gmail and Calendar connections require manual configuration during the initial setup phase.
- **Scope:** This is a **tutorial source**. It demonstrates architecture and code patterns but does not contain live business data.
- **Documentation:** Full deployment instructions, automation prompts, and sample test inquiries are located inside the `README.md` file within the extracted project folder.

## ⚠️ Usage Disclaimer

This code is intended for educational and demonstration purposes. Before using this installation for any customer-facing operations, you must thoroughly test your own environment and verify edge cases to ensure stability and security.