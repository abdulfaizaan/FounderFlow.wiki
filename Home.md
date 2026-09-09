# 🚀 Welcome to FounderFlow

**FounderFlow** is a comprehensive operating system designed specifically for solo founders.

Most productivity tools are built for employees in a corporate hierarchy. Solo founders, however, face a unique challenge: they are the CEO, the Product Manager, and the Engineer all at once. FounderFlow bridges the gap between high-level strategic goal setting and the grit of daily execution.

## 🎯 The Mission
To provide a structured environment where solo founders can manage multiple startups, track evidence-based growth, and optimize their daily focus using AI—without the burnout.

## 🗺️ System Overview
FounderFlow is organized into two primary layers:

1. **Founder OS (Free):** A high-productivity toolset focused on the "solo" journey—daily stand-ups, hierarchical task management, and AI-optimized scheduling.
2. **Founder Community (Paid):** A monetization and networking layer providing access to a private network of founders, a RAG-grounded AI coach, and shared growth resources.

## 📖 Wiki Navigation
- **[Core Features](Features)** $\rightarrow$ Deep dive into the productivity tools.
- **[Roadmap](Roadmap)** $\rightarrow$ Future vision and upcoming "Community" features.
- **[Technical Architecture](Architecture)** $\rightarrow$ Tech stack and data model for developers.
- **[Developer Setup](Setup)** $\rightarrow$ How to get the project running locally.

---
*FounderFlow: From Vision to Execution.*

---

🛠️ Page 2: Core Features

Filename: Features.md

# 🛠️ Core Features (Founder OS)

The Founder OS is designed to remove the "decision fatigue" of starting the day. It moves you from *thinking* about what to do to *executing* the most important tasks.

## 📅 Daily Execution
- **Daily Stand-ups:** A streamlined check-in to record yesterday's wins, today's focus, and current blockers.
- **Blocker Lifecycle:** Blockers are automatically extracted from stand-ups and tracked in a dedicated management system until resolved or dismissed.
- **Visual Time-Blocking:** A chronological daily schedule grid (8 AM - 8 PM) to map out your deep-work blocks.

## 🏗️ Task Management
We use a strict hierarchy to ensure every daily task serves a larger purpose:
**Goal** $\rightarrow$ **Milestone** $\rightarrow$ **Task**

- **Priority Levels:** High/Medium/Low prioritization to protect your most critical paths.
- **Snooze Logic:** Ability to postpone tasks to tomorrow to prevent "to-do list guilt" and burnout.
- **Smart Filtering:** Filter by status and sort by priority or due date.

## 🤖 AI Intelligence
- **AI Schedule Assistant:** Powered by **Google Gemini 2.0 Flash**, the assistant analyzes your goals and blockers to autonomously propose an optimized daily schedule.
- **Approval Workflow:** A "propose-and-apply" system. You review the AI's suggestions and apply them to your calendar with one click.

## 💼 Portfolio & Growth
- **Startup Portfolio:** Manage multiple ventures from one dashboard. Switch contexts seamlessly and track the stage of each startup.
- **Revenue Evidence:** A data-driven logging system to record financial wins and growth metrics as "Evidence," providing a tangible record of progress.
- **Founder Profile:** Personalized working hours and timezone settings to power the scheduling engine.

---

🚀 Page 3: Roadmap

Filename: Roadmap.md

# 🚀 Roadmap & Vision

FounderFlow is evolving from a productivity tool into a founder's ecosystem.

## 👥 The Founder Community (Paid Layer)
*The goal is to solve the "loneliness" of the solo founder.*

- [ ] **Live Chat Rooms:** Real-time communication and "co-working" spaces for founders.
- [ ] **Discussion Forums:** Knowledge sharing, Q&A, and peer-review of landing pages/pitches.
- [ ] **Personal AI Coach:** A deeper AI assistant using RAG (Retrieval-Augmented Generation) that knows your specific metrics, past wins, and long-term goals.
- [ ] **Resource Library:** Curated guides, Notion templates, and legal/financial checklists for solo founders.
- [ ] **Jobs & Co-founder Boards:** A curated space to find early employees or complementary partners.

## 📈 Platform Enhancements
- [ ] **Automated Weekly Reviews:** AI-generated summaries of the week's progress vs. the stated goals.
- [ ] **Full Billing System:** Stripe integration for seamless membership subscriptions.
- [ ] **Mobile Application:** Native iOS/Android app for on-the-go stand-ups and push-notification focus reminders.

---

⚙️ Page 4: Technical Architecture

Filename: Architecture.md

# ⚙️ Technical Architecture

## 🛠️ Tech Stack
| Layer | Technology |
| :--- | :--- |
| **Framework** | [Next.js 14](https://nextjs.org/) (App Router) |
| **Language** | [TypeScript](https://www.typescriptlang.org/) |
| **Styling** | [Tailwind CSS](https://tailwindcss.com/) + [shadcn/ui](https://ui.shadcn.com/) |
| **Database** | [Neon](https://neon.tech/) (Serverless PostgreSQL) |
| **ORM** | [Prisma](https://www.prisma.io/) |
| **Auth** | [Clerk](https://clerk.com/) |
| **AI Model** | [Google Gemini 2.0 Flash](https://aistudio.google.com/) |
| **State Mgmt** | [Zustand](https://zustand-demo.pmnd.rs/) |
| **Validation** | [Zod](https://zod.dev/) |

## 🗄️ Data Model
The system is built around a relational hierarchy to ensure traceability:

**Founder** $\rightarrow$ **Startup** $\rightarrow$ **Goal** $\rightarrow$ **Milestone** $\rightarrow$ **Task**

### Key Entities
- **Founder:** Linked to Clerk via `clerkId`; stores profile, timezone, and subscription status.
- **Startup:** The primary container for all progress. Supports `isPrimary` for multi-startup management.
- **Standup:** Daily snapshots of progress and blockers.
- **Evidence:** Categorized financial/growth wins (Revenue, Conversion, Customer, etc.).
- **Recommendation:** AI-generated action items based on current blockers and goals.

---

💻 Page 5: Developer Setup

Filename: Setup.md

# 💻 Developer Setup

Follow these steps to get FounderFlow running on your local machine.

## 📋 Prerequisites
- **Node.js** (v18+ recommended)
- **Neon.tech Account** (for Serverless Postgres)
- **Clerk Account** (for Authentication)
- **Google AI Studio API Key** (for Gemini)

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd founderflow

2. Install dependencies
npm install
3. Environment Configuration
   Create a .env file in the root directory and add the following:
env
DATABASE_URL=your_neon_connection_string
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_...
CLERK_SECRET_KEY=sk_...
GEMINI_API_KEY=your_google_api_key
STRIPE_SECRET_KEY=sk_...
STRIPE_WEBHOOK_SECRET=your_webhook_secret
NEXT_PUBLIC_APP_URL=http://localhost:3000
4. Database Sync
   Push the Prisma schema to your Neon database:
npx prisma db push
5. Run the Development Server
npm run dev
   Visit http://localhost:3000 to start building.

🧪 Useful Commands

- npx prisma studio: Open the database GUI to inspect your data.
- npm run build: Run a production build to check for TypeScript errors.