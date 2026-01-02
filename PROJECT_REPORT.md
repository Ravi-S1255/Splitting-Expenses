# Splitter Project Report

## Overview

This project is an expense-sharing application designed to help groups and individuals manage shared costs and track financial settlements efficiently. Users can create groups, log expenses, define how costs are split among participants, and monitor who owes whom. The system automates balance calculations and provides insights into spending patterns.

## Objectives

The main goal of this project is to solve the common problem of splitting expenses among friends, roommates, or team members. Instead of everyone manually tracking who paid for what and calculating debts, Splitter handles the math automatically. 

The specific objectives are:

- **Eliminate manual calculations** – Remove the friction of figuring out who owes whom. The app computes splits instantly based on user preference (equal, percentage, or custom amounts).

- **Provide transparency** – Give everyone in a group clear visibility into expenses, balances, and what they owe or are owed. No surprises or disputes over numbers.

- **Streamline settlements** – Make it simple to record payments and close out debts. The system tracks which settlements correspond to which expenses for a complete audit trail.

- **Support multiple scenarios** – Handle one-on-one expense sharing between friends, as well as larger group scenarios like shared rent, trip costs, or team lunches.

- **Reduce friction through automation** – Send reminders about outstanding balances and generate spending insights so users stay aware of their financial obligations without having to check constantly.

- **Keep it fast and accessible** – Build a responsive interface that works on phones, tablets, and desktops so people can log expenses and check balances whenever needed.

## Technology Stack

## Scope

This project focuses on delivering a lightweight, trustworthy tool for splitting and tracking shared expenses among small groups and individuals. The scope is deliberately practical: provide clear, reliable features that solve the daily friction of shared payments without trying to be an all-purpose accounting system.

In-scope:

- Core expense workflows: creating expenses, selecting participants, choosing split methods (equal, percentage, exact), and recording settlements.
- Group management: creating groups, inviting members, assigning simple roles (admin/member), and preserving a clear history of group activity.
- Balance visibility: dashboard summaries, per-person balances, and clear links between settlements and the expenses they resolve.
- Background automation: non-blocking reminders and periodic spending summaries to help groups stay on top of debts.
- Secure authentication and session handling via a managed identity provider so users can safely sign in and access their data.
- Cross-device compatibility: responsive UI that works on mobile, tablet, and desktop browsers.

Out-of-scope (for the initial release):

- Complex accounting features such as multi-currency conversion, tax calculations, or double-entry bookkeeping.
- Enterprise integrations like external accounting software syncs or bank-level transaction imports.
- Large-scale financial compliance or audit-level guarantees — the app is aimed at informal or small-group use rather than regulated financial services.

Constraints and assumptions:

- The app assumes honest participation: users manually confirm payments and settlements; it does not perform bank transfers.
- Data is stored in a managed serverless database and accessed through Convex functions; operational responsibility for backups and scaling is handled by the platform.
- Performance targets focus on snappy UI responses for groups of typical social scale (dozens, not millions, of users per group).

This scope keeps the product focused and achievable while addressing the most common pain points people face when sharing expenses.

## Significance of the Project

Splitter addresses a real, persistent problem in everyday life. Shared expenses are a universal experience — roommates split rent, friends go out to eat, teams travel for projects — yet most people have no reliable tool to track who owes what. Instead, they rely on memory, text messages, or ad-hoc spreadsheets, which often lead to confusion, frustration, and damaged relationships.

The significance of this project lies in several dimensions:

**Social Impact**

Money is one of the leading causes of conflict in personal relationships. By automating expense tracking and making debts transparent, Splitter reduces misunderstandings and creates a shared source of truth that everyone can trust. Instead of someone feeling like a "bad bookkeeper" or another person worrying they will be forgotten, the app removes the emotional weight from tracking. People can focus on the friendship or working relationship, not the accounting.

**Practical Value**

Traditional expense management is either tedious (manual spreadsheets) or inflexible (rigid accounting software built for businesses, not social groups). Splitter fills the gap with a tool designed specifically for informal, recurring scenarios. It handles the common cases quickly while remaining honest about its limitations, which paradoxically makes it more useful than an overloaded alternative that tries to do everything.

**Technical Relevance**

The project showcases a modern, serverless-first architecture that is increasingly common in production applications. By using Convex for the backend and managed authentication, it demonstrates how teams today can build feature-complete products without maintaining database servers or complex DevOps infrastructure. For developers learning full-stack JavaScript, Splitter illustrates practical patterns: composing services (Next.js, Convex, Inngest), managing state across layers, and scaling without operational overhead.

**Market Opportunity**

While many expense-splitting apps exist, most are either overly complex, abandoned, or rely on invasive business models (ads, data selling). Splitter's focused, straightforward approach appeals to users who want a boring, reliable tool rather than a feature-bloated platform. This simplicity is a feature, not a limitation.

**Educational Value**

This project serves as a reference for how to structure a modern web application. The codebase demonstrates best practices in authentication, form handling, data modeling, and responsive design. Students and junior developers can learn from a real-world scenario without the added complexity of an enterprise system.

**Sustainability**

Because Splitter relies on managed services (Vercel, Convex, Inngest), there are minimal operational costs and no single point of failure tied to one developer's effort. The architecture is inherently scalable and maintainable, meaning the application can grow or remain stable with minimal intervention.

In essence, Splitter is significant because it solves a small but real problem with elegant simplicity. It respects the user's time, doesn't pretend to be something it's not, and demonstrates that modern web development can be both powerful and lean.

### Frontend Layer

The user interface is built using **React 19** with **Next.js 15**, a JavaScript framework that enables server-side rendering and static site generation. This combination allows for fast page loads and improved search engine optimization. The application uses the App Router pattern, which organizes pages hierarchically within the `app/` directory, making the codebase easier to navigate and maintain.

**UI Component Libraries:**
- **Radix UI** components provide accessible, unstyled building blocks for interactive elements (dialogs, dropdowns, radio buttons, sliders, tabs, and more)
- **Tailwind CSS** handles styling through utility-first CSS, allowing rapid UI development and consistent theming across the application
- **React Hook Form** manages form state and validation with minimal overhead
- **Recharts** displays visual representations of expense and spending data

**Additional Frontend Tools:**
- **Clerk** handles authentication and user identity management
- **Sonner** displays toast notifications for user feedback
- **next-themes** provides dark/light mode switching capabilities
- **date-fns** handles date manipulation and formatting
- **Zod** validates data schemas on the client side

### Backend Architecture

The backend operates as a serverless system without traditional always-running servers. Instead, it uses **Convex**, a serverless platform that manages functions, database operations, and API endpoints.

**Convex** serves as both the runtime environment and data persistence layer. Developers write backend logic as functions in the `convex/` folder, and these functions automatically handle authentication, authorization, and database operations. The platform scales automatically based on demand.

**Inngest** manages asynchronous, scheduled, and long-running tasks. Rather than blocking user requests, tasks like sending payment reminders and generating spending insights run in the background. This keeps the application responsive while complex operations complete independently.

**Authentication Flow:**
The application integrates **Clerk** for secure user authentication and session management. When users sign up or log in through the Clerk-provided UI, their identity tokens are verified and synced with the internal user database.

### Database System

**Convex Database** is a managed serverless database that replaces traditional databases like PostgreSQL or MongoDB. Instead of running database instances, the application defines tables through a schema file (`convex/schema.js`).

**Core Data Model:**

1. **Users Table** – Stores user profiles, email addresses, and authentication tokens for quick lookups during session validation.

2. **Expenses Table** – Records each transaction with the person who paid, the amount, category, date, and how the cost should be divided. A split mechanism tracks which individuals owe how much for each expense.

3. **Settlements Table** – Logs payments made to resolve debts, linking back to the expenses they cover. This creates an audit trail for financial transactions.

4. **Groups Table** – Organizes users into collaborative units with members having different permission levels (admin or regular member). Groups enable tracking of shared costs across teams or friend circles.

The schema uses indexing on frequently queried fields (like groupId, userId, and date) to ensure efficient retrieval even as data grows.

## Role of Node.js in the Project

Node.js is the runtime engine that powers the entire backend and development infrastructure of Splitter. It serves multiple critical roles:

**Development Environment**

When developers run `npm run dev`, Node.js starts a local Next.js development server that watches the `app/` directory for changes and hot-reloads pages without requiring manual restarts. This rapid feedback loop makes development efficient. Similarly, `npm run build` invokes Node.js to compile React components, JavaScript, and CSS into an optimized production bundle ready for deployment to Vercel.

**Backend API Processing**

Files like `app/api/inngest/route.js` are Node.js handlers that process HTTP requests. When Inngest triggers a background job or when the frontend calls an API endpoint, Node.js executes these handlers to validate requests, delegate to Inngest or Convex functions, and return responses to clients.

**Package Management**

Node.js includes npm, which manages all project dependencies (React, Next.js, Convex, Inngest, Clerk, and 20+ other libraries). Developers use npm to install, update, and remove packages; to run scripts like `lint`; and to keep the project's dependency tree consistent across environments.

**Convex and Inngest Integration**

The Convex CLI runs on Node.js and allows developers to sync local `convex/*.js` files to the Convex platform, test functions locally, and manage database schema changes. Similarly, the Inngest package (a Node.js library) lets developers register background job functions, schedule them, and orchestrate them across the Inngest infrastructure.

**Code Quality and Linting**

Running `npm run lint` invokes ESLint on Node.js, checking code for errors and style violations before deployment. This automation catches bugs early and maintains consistent code style across the team.

**Ecosystem Access**

Node.js enables the use of the entire npm ecosystem: UI libraries (Radix UI), form handling (React Hook Form), validation (Zod), date utilities (date-fns), authentication (Clerk), and dozens of other tools that would be unavailable in a front-end-only JavaScript setup.

**Deployment and Runtime**

When code is pushed to a repository, Vercel (which runs on Node.js) automatically pulls the code, runs `npm install` to fetch dependencies, executes `npm run build` to create the production bundle, and deploys the application. At runtime, Vercel's Node.js infrastructure serves the Next.js application to users.

**In Summary**

Without Node.js, Splitter could not exist. It transforms JavaScript from a browser-only language into a full-stack runtime, enabling developers to write the frontend UI, backend API routes, development tools, and deployment scripts all in one language. This unified ecosystem reduces cognitive overhead and accelerates development velocity.

## Existing System

The Splitter application operates as a fully integrated system that connects three primary layers: the user-facing frontend, the serverless backend, and the managed database, all orchestrated through third-party authentication and background job services.

**Frontend Request Flow**

When a user opens the Splitter app in their browser, Next.js serves an optimized page with minimal JavaScript (using server-side rendering where appropriate). If the user isn't authenticated, they are redirected to Clerk's hosted authentication page. After login, Clerk provides a session token that the frontend stores securely. This token is automatically attached to all subsequent API requests.

Once logged in, users interact with the dashboard, expense forms, and group management pages. Each page is built from reusable React components, with form state managed by React Hook Form and validated using Zod schemas. When a user submits a form—say, creating a new expense—the frontend collects the data (description, amount, split type, participants) and sends it to the backend.

**Backend Processing**

The request reaches a Convex function, which acts as the bridge between the frontend and the database. The function first checks the user's authentication status using the session token. If valid, the function proceeds; if not, it rejects the request immediately. This authentication check happens on every request, ensuring that no one can bypass access controls.

Once authenticated, the Convex function reads or writes to the database. For example, when creating an expense, the function:
1. Validates the incoming data against expected types
2. Calculates each participant's share based on the split type
3. Stores the expense record and creates corresponding debt entries in the splits array
4. Returns the created expense to the frontend so the UI can update

All of this happens synchronously—the user waits for the response, which typically completes in under a second because Convex functions run close to the data and are optimized for speed.

**Data Persistence**

Each Convex function call may read or write records in the database. The database stores everything in the tables defined in `convex/schema.js`. When a user creates an expense, the function inserts a new record in the expenses table. When fetching a dashboard summary, the function queries multiple tables (expenses, groups, users) using the indexed fields to locate relevant records quickly.

Because Convex is a managed service, backups, replication, and uptime are handled by the platform. Users don't need to worry about database maintenance—they just use the app.

**Background Tasks**

Not every operation needs to happen immediately. The app uses Inngest to schedule and execute long-running or periodic tasks. For example, when a user creates an expense, the system doesn't immediately send reminders—instead, it schedules a background job to run later.

Two main background jobs run regularly:
1. **Payment Reminders** – Once a day, a scheduled task scans for outstanding balances and sends notifications to users who owe money, reminding them politely that a settlement is due.
2. **Spending Insights** – On a weekly or monthly cadence, another task aggregates spending data, calculates trends (highest spender, most common expense category), and sends a summary to group members. This insight helps people reflect on their spending habits.

These jobs run independently of user requests, so they never block the main app. If a reminder job runs while someone is updating an expense, both operations proceed without interfering with each other.

**User Workflows in Action**

A typical session might look like this:

1. User logs in via Clerk → session token stored
2. User views dashboard → frontend requests their groups and recent balances from Convex → Convex queries the database and returns summaries → dashboard renders charts and balance cards
3. User clicks "Create Expense" → form opens, user fills in details → user submits → frontend sends data to Convex → Convex validates, calculates splits, stores record → frontend receives confirmation and updates the UI to show the new expense
4. User views group detail page → Convex fetches all expenses for that group, calculates running balances for each member → frontend displays a balance table and expense list
5. User records a settlement (payment to another member) → similar flow: data sent to Convex, settlement record created, linked to relevant expenses → balance is updated

Throughout, the session token ensures every request is tied to the logged-in user, and Convex's permission rules ensure users only see and modify their own data and data from groups they're part of.

**Performance and Scaling**

Because the system is built on managed services, scaling is automatic. If 100 users are using Splitter simultaneously, the platform provisions enough resources to handle them. If usage drops to 10 users, resources scale down and costs decrease. There are no server instances to manage, no manual scaling decisions to make.

Indexes on frequently queried fields mean that even if a group has thousands of historical expenses, querying the latest 50 or finding a specific month's data remains fast.

**Error Handling and Resilience**

If a user's request fails—for example, due to a network hiccup or a validation error—the frontend displays a user-friendly error message via a toast notification. The user can retry or take corrective action. Convex functions have built-in retry logic, so transient failures are often resolved automatically without user intervention.

If the Convex service or database experiences an outage (rare), users are unable to access the app and see an appropriate error message rather than a broken or stale interface.

**Integration with External Services**

The system integrates with two key external services:
- **Clerk** – Provides centralized authentication, handles secure login, and manages user sessions
- **Inngest** – Manages background jobs, handles scheduling, and provides visibility into job execution

These integrations are called from the Next.js backend (via API routes) and from Convex functions. This separation of concerns means Splitter itself remains lean while delegating specialized tasks to best-in-class services.

In summary, the existing system is a tightly woven web of modern services that work together seamlessly. The frontend stays focused on UI/UX, the backend focuses on business logic and data integrity, the database handles persistence at scale, and background jobs keep the experience fresh without slowing down immediate user actions. The result is a responsive, reliable application that feels fast to users while remaining simple to operate and maintain.

## Proposed System

This section describes a practical, human-first plan for evolving Splitter into a fuller, more robust product while keeping the original goals—simplicity, transparency, and low operational overhead—intact.

1) What we want to add (user-facing features)

- Multi-currency support: let groups operate in different currencies with clear conversion at the time of expense creation. Show both converted and original amounts in the expense history so everyone understands the source of the numbers.
- Payment integrations (optional): add links to common payment methods (e.g., PayPal, Venmo, Stripe links) so users can propose or record payments more easily. This is a convenience layer; Splitter will still rely on users to confirm that transfers have occurred.
- Advanced reconciliation: allow users to suggest a settlement plan (netting off multiple debts into a single transfer) and let the group accept it in one click.
- Export and reporting: CSV/Excel exports of group activity, and printable summaries for periodic reconciliation.
- Role-based controls and invitations: richer group administration with invite links, pending invites, and different permission levels (owner, admin, member, observer).
- Push notifications and in-app reminders: use web push and mobile-friendly reminders for time-sensitive settlements.

2) Architectural improvements (backend & infra)

- Optional microservice separation: keep Convex as the primary business-logic layer but extract a small payments/notifications service (hosted on a serverless platform or lightweight container) if real payment processing is later required.
- Enhance caching for dashboard queries: add short-lived in-memory or edge caching for common dashboard queries to minimize repeated aggregation costs while keeping data freshness reasonable.
- Audit logs and immutable events: store a compact audit trail for critical actions (expense creation, edits, settlement recording) so groups can always inspect who changed what and when.
- Monitoring and observability: integrate basic telemetry (error tracking, request traces, job success/failure metrics) so maintainers can quickly spot regressions and background job issues.

3) Security, privacy, and compliance

- Data minimization: store only what is necessary (user names, emails, balances, timestamps, and minimal meta). Avoid keeping sensitive payment details.
- Access control hardening: add server-side checks for every Convex function and sensible rate limits on APIs to prevent abuse.
- Encryption at rest/in transit: verify platform settings ensure data is encrypted and connections use TLS; document the choices in a security appendix.
- GDPR-friendly options: offer a way for users to export or delete their data to support privacy requirements if the app attracts EU users.

4) Operational roadmap and rollout plan

- Phase 1 (0–6 weeks): small UX improvements, CSV export, and role-based invites. These are largely frontend and Convex function changes with minimal infra risk.
- Phase 2 (6–14 weeks): add multi-currency display (client-side conversions + stored original amounts), audit logging, and improved monitoring. Requires careful DB migration planning and small Convex updates.
- Phase 3 (14+ weeks): payment-linking integrations and push notifications. These require third-party credentials and additional testing; treat them as opt-in features behind feature flags.

5) Backward compatibility and data migration

- When adding features like multi-currency or audit logs, preserve current records and add new fields rather than changing existing ones in place. Provide short migration scripts to populate derived fields where necessary.
- Maintain API compatibility for a transition window so older clients do not break immediately.

6) Developer experience and testing

- Add end-to-end tests for core flows (signup, create expense, settle, dashboard rendering) to catch regressions early.
- Document local dev setup for Convex and Inngest so contributors can run the full stack locally or in a reproducible cloud sandbox.

7) UX principles guiding the proposed system

- Transparency first: every change should make it clearer for users why numbers exist and who is responsible for them.
- Low friction: new features should reduce, not add, steps for common tasks (e.g., settle a small debt with two taps).
- Opt-in complexity: powerful features (payment links, multi-currency) should be opt-in so casual users see a simple app, advanced users can enable extras.

By following this proposed system, Splitter can grow from a solid, focused tool into a more capable platform while preserving the human-centered simplicity that makes it useful. The plan favors incremental, low-risk changes and emphasizes clarity for both users and maintainers.

## Key Features

- **Group Management** – Create and join groups, with role-based access control
- **Expense Logging** – Record purchases with multiple split types (equal division, percentage-based, or exact amounts)
- **Balance Tracking** – Automatically calculate who owes whom within groups
- **Settlements** – Track payments and resolve outstanding debts
- **Background Insights** – Automated tasks generate spending summaries and payment reminders
- **Responsive Design** – Works seamlessly across desktop, tablet, and mobile devices
- **Dark Mode Support** – Users can choose between light and dark themes

## Project Structure

```
app/                    # Next.js app directory
├── (auth)/             # Authentication routes (sign-in, sign-up)
├── (main)/             # Main application routes
│   ├── dashboard/      # Overview and summary page
│   ├── expenses/       # Expense creation and viewing
│   ├── groups/         # Group management interface
│   ├── person/         # Individual user profiles
│   ├── settlements/    # Settlement history and management
│   └── contacts/       # Contact/user directory
├── api/
│   └── inngest/        # Background job endpoints
└── globals.css         # Global styling

convex/                 # Serverless backend functions
├── schema.js           # Database table definitions
├── expenses.js         # Expense-related operations
├── groups.js           # Group management logic
├── settlements.js      # Settlement processing
├── users.js            # User-related functions
├── dashboard.js        # Dashboard data aggregation
└── inngest.js          # Inngest event configuration

components/            # Reusable React components
├── ui/                # Radix UI wrapper components
└── feature-specific/  # Domain-specific components

hooks/                 # Custom React hooks
lib/                   # Utility functions and configuration
```

## Deployment Approach

The application is designed for deployment on **Vercel**, which natively supports Next.js. Convex backend functions deploy independently to the Convex platform. Inngest background jobs run on the Inngest infrastructure. This separation of concerns means each service scales independently based on its specific workload.

## Development Workflow

Developers run `npm run dev` to start a local development environment with Next.js in turbo mode for faster builds. The Convex CLI syncs local function changes to a development database. Changes are immediately reflected without requiring manual server restarts.

## Software and Hardware Specifications

This section lists recommended software versions, runtime requirements, and hardware suggestions for development and production environments. These are practical defaults that work well for a small-to-medium sized project like Splitter.

Software (development)

- **Operating System:** Windows 10/11, macOS 12+ (Monterey/Banff), or a modern Linux distribution (Ubuntu 22.04+). The project is cross-platform, but some developer tooling behaves slightly differently on Windows.
- **Node.js:** Recommend Node.js 18.x LTS or Node.js 20.x. Both are widely supported by Next.js and Convex tooling. Use the LTS channel for stability.
- **npm / pnpm / yarn:** Use `npm` (bundled with Node.js) or `pnpm` for faster installs. Ensure `npm` is v9+ when using Node.js 18/20.
- **Convex CLI:** Install via npm (`npm install -g convex`) to sync backend functions and run local development helpers.
- **Inngest CLI / SDK:** Available as an npm package; install locally per the repository's `package.json` dependencies.
- **Code editor:** Visual Studio Code is recommended with ESLint and Tailwind CSS IntelliSense extensions.
- **Browsers for testing:** Chrome (latest), Microsoft Edge (latest), Firefox (latest), Safari (latest). Test on iOS Safari and Android Chrome for mobile compatibility.

Software (production / runtime)

- **Hosting:** Vercel is recommended for the Next.js frontend. Vercel handles the Node.js build and runtime for server-side rendering and API routes.
- **Backend & DB:** Convex (managed) hosts serverless functions and the database; no separate DB servers are required.
- **Background jobs:** Inngest manages scheduled and long-running jobs.
- **Authentication provider:** Clerk (managed, SaaS) handles sign-in and session management.
- **Email / Notifications:** Resend (or other transactional email providers) for server-side email delivery.

Hardware (local development)

- **CPU:** Quad-core (4 logical cores) or better — e.g., Intel i5 / AMD Ryzen 5 or equivalent.
- **Memory (RAM):** Minimum 8 GB, recommended 16 GB for comfortable multitasking (browser, editor, dev server, and local tooling).
- **Disk:** SSD with at least 20 GB free for node_modules, build artifacts, and local caches. Faster SSDs reduce cold build times.
- **Network:** Broadband connection (for fetching dependencies and communicating with managed services). Use a stable, low-latency connection when developing against cloud services (Convex, Inngest, Clerk).

Hardware (recommended for heavier local testing)

- **CPU:** 6–8 cores for parallel builds and many local processes.
- **Memory:** 32 GB for running browsers, containers, and local emulators simultaneously.

Production considerations (managed services)

- **Vercel / Convex / Inngest:** These are managed platforms; you generally do not supply raw hardware. Instead, monitor usage and scale through plan upgrades:
	- Start on free or hobby plans while developing and testing.
	- Upgrade to paid plans when you need higher concurrency, longer job runtime, or lower latency.
- **Memory & CPU for serverless functions:** Typical Convex functions are short-lived and optimized; ensure any heavy computations are moved to background jobs (Inngest) or offloaded to a dedicated service.
- **Storage & limits:** Convex abstracts storage. If you anticipate large binary storage (images, receipts), use an object store (e.g., S3) and store references in Convex.

Networking & Security

- **TLS / HTTPS:** All traffic must use HTTPS in production. Use provider-managed TLS (Vercel, Convex) by default.
- **Outbound access:** The runtime must be able to reach Clerk, Inngest, Resend, and any payment providers you integrate.
- **Firewall rules:** For enterprise deployments, restrict management console access and API tokens to trusted networks where possible.

Monitoring & observability

- **Logging:** Capture server-side logs from Convex functions and Inngest job outputs. Use provider dashboards and a dedicated error-tracking service (Sentry, Logflare) if needed.
- **Metrics:** Track job success rates, function latency, and error rates to determine when to scale or investigate regressions.

Notes and practical tips

- Use the Node.js LTS version that works with your OS and CI/CD provider; lock the version in `.nvmrc` or CI settings.
- Prefer SSDs for development machines to speed up `npm install` and build processes.
- Rely on managed services (Convex, Inngest, Clerk) to avoid maintaining database or job servers; these services reduce operational burden but come with plan-based limits—monitor usage and upgrade when needed.


## Summary

The Splitter application represents a modern full-stack JavaScript setup optimized for rapid development and scalability. By combining Next.js for the frontend, Convex for the backend and database, and Inngest for background processing, the project minimizes infrastructure management overhead while delivering a responsive, feature-rich user experience for managing shared expenses.
