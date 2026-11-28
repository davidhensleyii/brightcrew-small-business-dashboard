# BrightCrew Service-Business Dashboard

This dashboard is a private operations dashboard with a connected Codex background worker for service businesses (e.g., cleaning, repairs, consulting). It manages leads, jobs, invoices, and team scheduling via AI workflows while maintaining strict data integrity for financial records.

**Prerequisites:**
- Node.js 22.13 or higher.
- npm installed.
- Sites plugin access for managed private hosting. A separate Cloudflare account is only needed if you choose direct Cloudflare hosting.
- A Google account with Gmail and Google Calendar; both personal and Workspace accounts depend on actual granted tool permissions.
- **Codex** with the Sites plugin and provider apps connected.

## 1. Local Development Setup

Clone the repository and install dependencies using the lockfile to ensure version consistency.

```bash
# Install dependencies strictly from lockfile
npm ci

# Build the Worker and its database binding configuration
npm run build

# Run database migrations locally (uses Wrangler's migration ledger)
npm run db:local

# Start the development server
npm run dev
```

**Accessing the App:**
1. Open the printed `localhost` URL in your browser.
2. Navigate to `/signin-with-chatgpt?return_to=/`.
3. **Note:** This is a **development-only mock sign-in**. Do not copy this authentication logic into production.

### Running Tests
Before deploying, verify core logic (cents/discount/tax calculations, date overlaps with time zones, legal transitions).

```bash
# Run unit tests for financial and date logic
npm test

# Run type checking
npm run typecheck

# Run integration tests (uses local D1 DB with labeled fixtures; no real provider calls)
npm run test:integration
# If the development server printed a different port, use its exact loopback origin:
# TEST_BASE_URL=http://127.0.0.1:5187 npm run test:integration

# Run automation lifecycle tests (thread/reply, reschedule/cancel, invoice idempotency)
node tests/automation-lifecycle.mjs
```

## 2. Database & Configuration

The application uses Drizzle ORM for migrations. The local database is isolated from the hosted environment.

- **Migrations:** Located in `drizzle`. Do not edit applied migration files manually.
- **Fresh Start:** You can rerun migrations locally using `npm run db:local` if needed. A fresh isolated migration test has passed twice.
- **Live UI Configuration:** Upon first login, configure the following in the Settings panel:
  - Business Name & Email (Gmail).
  - IANA Timezone.
  - Currency & Default Tax Rate.
  - Service Area.
  - Allowed Customer Emails (one per line).
  - Reminder settings (minutes before appointment).
  - Payment Terms (days).
  - Exact Rate Card (enter currency amounts; source and stored totals use integer cents).
  - Auto-issue Invoices checkbox.

**Automation Defaults:** Automation is paused by default. Enabling it sets `inboxStartAt` to ignore historical emails, preventing duplicate processing of old data.

## 3. Data Management

The dashboard supports the following records:
- **Customers & Leads:** Create with explicit contact details.
- **Jobs & Estimates:** Jobs use explicit start/end times and service addresses; estimates use itemized prices and quantities.
- **Invoices:** Generated from jobs or estimates. Totals must be integer cents.
- **Expenses & Inventory:** Track costs and stock levels.
- **Tasks & Team:** Assign work to staff members.
- **Campaigns & Documents:** Save draft campaigns and text documents; documents can be printed to PDF.

**Payment Logic:**
- Manual payment recording requires an actual received-payment reference (e.g., bank transfer proof).
- The system **never** charges cards or transfers funds automatically.
- Invoices are generated as drafts or sent to a queue based on settings; no card processing occurs.

## 4. AI Workflows & Codex Integration

The "AI Workflows" section contains 6 cards. These are not embedded models; they are prompts designed to be executed in **Codex** with the Site plugin and provider apps connected.

**Workflow Steps:**
1. Open the step-by-step guide for a specific card.
2. Choose the relevant record (Customer, Job, etc.).
3. Copy the generated prompt.
4. Paste into Codex. Choose record inserts the exact ID before copying.
5. **No external OpenAI key is required** for this path; it uses the connected provider apps within Codex.

**Important:** The "Draft reactivation campaign" card does not send emails automatically; it prepares the draft for review.

## 5. Deployment via Codex

To deploy to production, use the Codex Sites plugin.

1. **Prepare Source:** Ensure `source archive .openai/hosting.json` contains **no** original `project_id`.
2. **Deploy Command:** Ask Codex to create and deploy a new owner-private Site using the Sites plugin.
3. **Process:**
   - Codex creates a new private Site.
   - It saves the returned Site ID.
   - It builds and pushes the exact source code.
4. **Security:** Do not expose the shared worker endpoint publicly. Configure strict access controls before sharing with staff or public visitors.

### MCP Tools & Automation
The published Site exposes specific MCP tools: `workspace_read`, `record_create/update/transition`, `business_settings`, `inquiry_ingest`, `automation_claim/settle`, `worker_heartbeat`, `booking_commit/update`, and `invoice_from_job`.

- **Provider Writes:** These occur via a scheduled Codex task using connected Gmail + Google Calendar, not via visitor click-only APIs.
- **Verified scheduling limit:** Sites cloud tasks currently reject intervals shorter than one hour. For the five-minute workflow, use a Codex desktop thread heartbeat and keep the Mac awake, connected, and Codex available. A saved schedule is not proof that it ran. Confirm a fresh worker heartbeat and real provider receipts before enabling customer use. An always-on cloud worker with direct provider OAuth is a different deployment and is not included here.
- **Calendar retry limitation:** The connected Calendar create tool does not accept a client-generated event ID. The worker searches a stable inquiry marker before creating and reconciles uncertain responses. This reduces duplicates but does not provide an atomic exactly-once guarantee across Google Calendar and the dashboard.
- **Outlook:** Use for independent owned test inbox receipts only.
- **Worker Access:** The app includes `agent-instructions.ts`. The worker reads this via `workspace_read`. Use the five-minute Codex desktop thread heartbeat below to verify access in an actual scheduled invocation. Sites cloud schedules support hourly cadence only.
- **Private API:** An alternative private `/api/worker` uses supported Site service access (`Sites get_site`, header `OAI-Sites-Authorization`). **Never** put this token in source code, prompts, or logs. It is not a Gmail credential or visitor consent.

## 6. Automation Logic & Safety

- **Claiming Jobs:** The system claims due jobs with a 5-minute lease.
- **Retry Strategy:** Exponential backoff with a maximum of 8 attempts.
- **State Reconciliation:** Always reconcile provider state before retrying.
- **Persistence:** Persist real event/message IDs. Only an actual provider receipt marks a job as completed.
- **Missing Details:** If details are missing, the system sends an email to the customer; it does not wait for owner confirmation.
- **Booking Authority:** Booking requires customer authority and fresh provider freebusy/readback. Confirmation and durable due reminders are separate from invitation RSVPs.
- **Cancellation/Reschedule:** Must update the provider first, then update the booking.
- **Invoicing:** Only generated for agreed prices or accepted estimates. Missing rates block invoice generation; the system never invents prices.
- **Auto-Issue:** The `autoIssueInvoices` setting chooses between draft vs. issued/send queue states.

## 7. Testing & Verification

Verify your own installation independently before enabling customer work.

1. **Account Setup:** Use only two owned accounts for end-to-end testing.
2. **Flow:** Complete an inquiry -> save real event -> receive actual confirmation -> wait for configured reminder time.
3. **Repetition:** Repeat the inquiry to ensure no duplicates are created.
4. **Edge Cases:** Test missing details, customer replies, busy slots, rescheduling, cancellation, restarting, and uncertain provider failures.
5. **Safety:** Keep automation paused if any test fails.
6. **Manual Connections:** Initial app connections and business configuration are necessary. Once configured, no owner clicks should be required for eligible inquiries.

**Limitations:**
- No payroll or tax filing services.
- No card payments or real purchases.
- No public portal or 24/7 SLA promised.
- Hosted records are durable. Have Codex verify the actual scheduled execution context and provider results independently.

---

## Deployment & Automation Prompt for Codex

Copy the following block into Codex to deploy and configure the automation workflow. Replace placeholders as indicated in the instructions below.

```text
1. Read the configuration file located at [SOURCE_FOLDER]/.openai/hosting.json to check for an existing project_id. If a project_id is present, reuse it to reference the current Site; if absent, execute the Sites CREATE SITE operation exactly once to generate a new project_id and save this value back into the hosting.json file. Note that the get_site operation is strictly a lookup function and will not create a new Site.

2. Utilize the installed Sites skill to build the application, push the exact source code, and publish the deployment with OWNER-PRIVATE access settings. Ensure no staff or public access is granted, as the worker relies on this private boundary for trust.

3. Immediately after publication, invoke the get_site operation using the saved project_id with the include_mcp_connection parameter set to true. This call returns the necessary MCP connection settings. Connect through the supported user interface if required, acknowledging that the source already implements MCP tools and no new tool coding is needed. Remember that initial account connections require owner-authorized setup.

4. Establish connections for Gmail and Google Calendar, verifying that the profile matches [BUSINESS_EMAIL] and confirming availability, create, and readback tools are functional. Configure paused business settings using [TIME_ZONE], defining actual business hours and service areas alongside a verified rate card without inventing any rates or charges. Set the allowlist to include only [OWNED_TEST_CUSTOMER_EMAIL] for testing purposes. Note that inboxStartAt is automatically set by the server upon first enablement.

5. Create a Codex DESKTOP THREAD HEARTBEAT configured to run every five minutes, ensuring the Mac remains awake and online with Codex available. Since the Sites cloud minimum duration is one hour, it is unsuitable for this cadence. Each execution must read the full persisted agentInstructions and toolContracts, process the due leased queue, and settle real receipts. Perform reads via the Site MCP workspace_read or obtain a fresh service token from get_site to send an OAI-Sites-Authorization bearer header to the POST private /api/worker endpoint with op:read. Keep tokens out of source code, prompts, files, and logs; obtain them fresh from get_site and retain only in memory. This service token is distinct from Gmail OAuth.

6. While paused, allow actual scheduled runs to prove Site and provider access. Then enable the owned test allowlist and send a future exact-slot authorized inquiry from the test customer. The next scheduled invocation will handle booking and confirmation rather than owner clicks or ICS files. Maintain stable Calendar inquiry markers and provider reconciliation without relying on client event IDs or atomic exactly-once guarantees, as existing code leases five minutes with eight retries.

7. Independently verify actual event start times, end times, guest lists, recipient confirmations, and before-start reminders after the due time has passed. Replay the original inquiry and verify that exactly one lead, one job, one persisted reminder, and one real calendar event remain. Ensure reminderMinutes defines the due time and delivery occurs on the next successful run, selecting a buffer larger than the cadence and runtime. Test scenarios involving missing details, customer replies, busy states, rescheduling, cancellation, and provider retries before production deployment. Surface any blockers truthfully.
```

---

## Sample Inquiry Template

Use this template for testing the inquiry ingestion flow. Replace all placeholders with valid data before sending.

**Subject:** Service Request for [SERVICE_NAME] at [ADDRESS]

**Body:**

I am writing to request a service appointment for my business located at **[ADDRESS]**.

**Service Details:**
- **Service Type:** [SERVICE_NAME]
- **Requested Date:** [DATE] (Future date only)
- **Requested Time:** [TIME]
- **Time Zone:** [TIME_ZONE]
- **Duration:** [DURATION] hours

**Customer Information:**
- **Name:** [CUSTOMER_NAME]
- **Email:** [CUSTOMER_EMAIL]
- **Phone:** [PHONE_NUMBER] (Optional)

**Authority Statement:**
If the requested slot is free, I authorize booking that exact date and time without asking me again. This is a controlled test using accounts I own; no real work, contract, or payment is involved.

Please reply to this email to confirm availability or propose an alternative time if the requested slot is unavailable.

Thank you,
[CUSTOMER_NAME]

---

### Placeholder Explanation

| Placeholder | Description | Requirement |
| :--- | :--- | :--- |
| `BUSINESS_EMAIL` | The business's Gmail address configured in settings. | Must match the connected provider account. |
| `CUSTOMER_EMAIL` | The email address of the person requesting service. | Must be in the permitted customer email list. |
| `DATE` | The requested date for the service. | Must be a future date (YYYY-MM-DD). |
| `TIME` | The start time for the service. | Must be within business hours and timezone valid. |
| `TIME_ZONE` | The IANA timezone string (e.g., "America/New_York"). | Must match the business settings. |
| `DURATION` | Estimated duration in hours or minutes. | Used to check provider freebusy availability. |
| `SERVICE_NAME` | The specific service being requested. | Must exist in the Rate Card. |
| `ADDRESS` | The physical location of the service. | Used for service area validation. |

**Note:** This template is for testing and manual entry. Automated inquiries will be parsed from incoming emails matching the configured business email. Ensure all dates are future-dated to prevent scheduling conflicts during initial setup.
