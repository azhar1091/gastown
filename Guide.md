Build a production-grade web application called “SysOps Hub”.

This is an AI-assisted troubleshooting and runbook platform for IT professionals, sysadmins, cloud engineers, and internal IT teams.

Do not build a generic forum clone. The product must feel operational, search-first, structured, and trustworthy.

Use a modern full-stack TypeScript architecture.

Preferred stack:
- Next.js latest with App Router
- TypeScript
- Tailwind CSS
- shadcn/ui for components
- PostgreSQL
- Prisma ORM
- NextAuth or auth.js for authentication
- Redis for caching / queues where useful
- OpenAI API abstraction layer for AI features
- Markdown rendering with syntax highlighting
- Background jobs support for async AI generation
- Clean modular architecture with reusable services
- API routes or server actions where appropriate

The codebase must be clean, strongly typed, scalable, and structured for future team development.

==================================================
PRODUCT GOAL
==================================================

SysOps Hub helps users:
1. search real IT problems
2. ask technical troubleshooting questions
3. receive structured AI answers instantly
4. validate or dispute AI answers with environment-specific feedback
5. turn solved threads into reusable runbooks
6. support team-private knowledge workspaces later

This product has 3 layers:
- Surface: user-facing pages and workflows
- Engine: AI answer generation, trust scoring, validation logic
- Business Layer: monetization features that do not damage trust

Prioritize trust, clarity, utility, and production readiness.

==================================================
CORE PRODUCT REQUIREMENTS
==================================================

Implement the following MVP and structure the app so it can grow into the full roadmap.

--------------------------------------------------
1. PUBLIC PAGES
--------------------------------------------------

A. Homepage
- Search-first homepage
- Large centered search bar
- Rotating placeholder examples with realistic IT pain points:
  - Azure AD sync failing
  - ESXi host not responding
  - GPO not applying to OU
- Below search:
  - Today’s Top Problems
  - Recently Solved
  - Trending by Technology
- Top thin stats banner:
  - Example: “14,200 problems solved this week”
- Minimal, no fluffy marketing style
- Fast loading and SEO-friendly

B. Question Page
This is the most important page.
Layout:
- Large monospace question title
- Technology tags
- AI Answer box at top
  - clearly labeled “AI Answer”
  - amber border if unvalidated
  - green border if community verified
  - red/orange border if disputed
  - structured sections:
    - one-line summary
    - numbered steps
    - code blocks
    - caveats
    - source links
    - warning block for risky commands
- Community Notes section below AI answer
  - human corrections
  - version-specific confirmations
  - “worked on Server 2022” type notes
- Threaded replies below
- Sidebar:
  - related questions
  - affected products
  - Generate Runbook button
  - share button

C. Search Results Page
- Results grouped by relevance
- Filters:
  - technology stack
  - answer type: AI verified / community verified / both
  - date
  - difficulty
- Result cards show:
  - question
  - one-line answer preview
  - trust score
  - community confirmation count

D. Technology Tag Pages
- Route like /tag/[slug]
- Show:
  - questions in that technology
  - top contributors for tag
  - trending problems this week
  - link to official vendor docs
- SEO-optimized

--------------------------------------------------
2. AUTH / ONBOARDING
--------------------------------------------------

A. Sign Up
- email
- password
- username
- optional primary stack checkboxes:
  - Windows
  - Linux
  - Azure
  - AWS
  - VMware
  - Networking
  - Security
- keep onboarding short

B. First Session Experience
- subtle tooltip hints
- how to ask a question
- how to validate AI answer
- where reputation lives
- no blocking modal tour

--------------------------------------------------
3. CORE USER FLOWS
--------------------------------------------------

A. Asking a Question
- Form fields:
  - title
  - body with markdown support
  - code block inserter
  - tag selector
- As title is typed:
  - live duplicate search suggestions
  - semantic and keyword match if possible
- On submit:
  - question is published immediately
  - AI answer generation is triggered automatically
  - answer appears after generation

B. Answering a Question
- Any logged-in user can post a reply

C. Validating AI Answer
Separate structured validation flow:
- Did the AI answer work?
  - Yes
  - Partially
  - No
- What environment did you test on?
- Corrections or additions?
- Validation should weigh more than regular replies

D. Runbook Generator
On solved question:
- Generate Runbook button
- AI transforms thread into structured runbook:
  - Problem Statement
  - Prerequisites
  - Step-by-Step Procedure
  - Expected Output
  - Rollback Steps
  - Notes
- User can edit inline
- Export:
  - PDF
  - Markdown
- Save to personal library
- Future-ready for Team Workspace

--------------------------------------------------
4. USER PROFILE / REPUTATION
--------------------------------------------------

A. Profile Page
Show:
- username
- join date
- primary stack tags
- reputation score
- answers given
- questions asked
- runbooks generated
- contribution heatmap

B. Reputation System
Points:
- answer gets community confirmations: +10 each
- AI correction accepted: +25
- runbook saved by others: +15
- question gets high traffic: +5

Unlocks:
- higher weighting on AI corrections
- verified badge
- version-specific tagging rights
- beta features

C. Specialization Badges
Auto-earned:
- Azure Specialist
- Security Hardening Expert
- Runbook Author
Use contribution patterns, not manual assignment

--------------------------------------------------
5. FEED / DISCOVERY
--------------------------------------------------

A. Personalized Feed
Based on:
- chosen stack
- inferred activity
Show:
- questions in their stack without validation
- recently solved problems
- trending threads
- top runbooks
Use pagination, not infinite scroll

B. Explore Page
Browse by technology category
Show:
- top questions this week
- active contributors
- quick stats

C. Notifications
Only useful ones:
- someone validates your answer
- someone corrects your validation
- your question gets answered
- someone saves your runbook
- weekly reputation digest

--------------------------------------------------
6. TEAM WORKSPACE (STRUCTURE NOW, FULL FEATURE FLAG IF NEEDED)
--------------------------------------------------

Add the data model and architecture for a paid team workspace even if partially hidden in MVP.

Capabilities:
- private team-only Q&A threads
- shared runbook library
- stack configuration
- member roles:
  - Admin
  - Contributor
  - Viewer
- future integration points:
  - Jira
  - ServiceNow

--------------------------------------------------
7. AI SYSTEM
--------------------------------------------------

A. AI Answer Generation
When question is submitted, AI gets:
- question title
- question body
- technology tags
- code/error messages
- relevant similar internal threads if available

AI answer output must follow a strict template:
- summary
- probable cause
- numbered steps
- commands/config/code
- caveats
- validation advice
- sources
- risk warning if commands are dangerous

B. Trust Score Logic
AI answer statuses:
- Unverified
- Community Verified
- Disputed
- Stale

Move to Community Verified when:
- at least 2 successful validations from users with relevant badges
- no active dispute
- sources are still valid

Move to Disputed when:
- high-reputation user flags issue
- multiple failed validations
- source inconsistency

Add time-based trust decay:
- answers lose freshness over time
- show “Last validated X days ago”
- stale answers need re-validation

C. AI Disclosure
Always show:
“Generated by AI — validate before running in production.”

D. Dangerous Command Handling
For destructive actions like:
- registry edits
- AD changes
- firewall rules
- deletion commands
- permission resets
- cluster/network changes

Automatically show prominent warning blocks.

--------------------------------------------------
8. IMPORTANT IMPROVEMENTS TO INCLUDE
--------------------------------------------------

Include these 10 improvements as first-class system features:

1. Environment Context Capture
- Structured fields:
  - OS
  - product
  - version
  - patch level
  - deployment type
  - cloud/on-prem
- attach to validations and answers

2. Failure Rate Signal
- Track successful / partial / failed validations
- show percentages on answer page

3. Time-Based Decay
- trust drops as validations age
- stale badge appears

4. Log / Error Parser
- user can paste logs
- extract probable products, versions, error codes, keywords
- suggest related questions

5. Safe vs Risky Fix Labels
- classify remediation steps
- show clear UI labels

6. Runbook Versioning + Diff
- version history
- compare changes
- fork runbook

7. Incident Mode for Team Workspace
- real-time incident thread
- convert incident into runbook after resolution
- architecture ready even if UI is behind feature flag

8. Monitoring / Log Integration Architecture
- create integration abstraction layer
- placeholders for Splunk / Datadog / Event Viewer / ServiceNow ingestion

9. Better Duplicate Detection
- combine keyword search + embeddings-ready architecture
- similarity score

10. Contributor Incentives
- weekly tag leaderboards
- featured expert card
- visible contributor status

--------------------------------------------------
9. MONETIZATION TOUCH POINTS
--------------------------------------------------

Design schema and UI foundations for:
- Job board
- Vendor spotlights on tag pages only
- Official vendor responses
- AI Pro tier
- Team Workspace subscription

Important:
Do NOT make monetization intrusive.
Do NOT place ads on question pages in MVP.
Trust first.

--------------------------------------------------
10. MODERATION / SAFETY
--------------------------------------------------

Implement:
- dangerous command flags
- spam detection hooks
- outdated answer flags
- duplicate closure support
- transparent moderation logs
- role-based moderation permissions

--------------------------------------------------
11. GROWTH SYSTEMS
--------------------------------------------------

Design support for:
- SEO-first public pages
- runbook sharing
- weekly digest email data model
- invite-driven team expansion

==================================================
TECHNICAL REQUIREMENTS
==================================================

Build with these engineering standards:

1. Use a modular architecture:
- app/
- components/
- features/
- lib/
- server/
- db/
- types/
- hooks/

2. Create a normalized PostgreSQL schema using Prisma for:
- users
- accounts / sessions
- profiles
- tags
- questions
- question tags
- answers
- ai answers
- answer validations
- community notes
- replies / threaded discussions
- runbooks
- runbook versions
- runbook saves
- reputation events
- badges
- user badges
- notifications
- search events
- duplicate suggestions
- moderation actions
- workspaces
- workspace members
- private threads
- incident threads
- vendor profiles
- vendor responses
- jobs
- subscriptions / plans
- source links
- trust status history

3. Implement proper RBAC for:
- guest
- user
- moderator
- admin
- workspace admin
- workspace contributor
- workspace viewer

4. Use server-side rendering and metadata for SEO-sensitive pages

5. Add seed data for:
- sample tags
- sample questions
- sample AI answers
- sample validations
- sample runbooks
- sample contributors

6. Build reusable UI components for:
- search bar
- trust badge
- validation summary card
- AI answer panel
- runbook editor
- leaderboard card
- tag pills
- code blocks
- warning callouts
- environment badges

7. Add clean loading and empty states

8. Add auditability:
- trust status history
- moderation history
- runbook version history

9. Add analytics-ready events:
- search submitted
- question posted
- duplicate clicked
- AI answer generated
- validation submitted
- runbook generated
- runbook exported
- runbook saved
- workspace invited
- vendor response viewed

10. Add feature flag support for:
- Team Workspace
- Vendor features
- Incident Mode
- AI Pro
- Integrations

==================================================
AI IMPLEMENTATION DETAILS
==================================================

Create an AI service abstraction with methods like:
- generateAnswerForQuestion()
- summarizeThreadToRunbook()
- classifyRiskLevel()
- parseLogsAndErrors()
- detectDuplicateQuestions()
- suggestTags()

Do not hardcode directly to a single provider in business logic.
Wrap provider calls behind service interfaces.

For answer generation:
- enforce structured JSON output
- validate output with zod
- persist generation status
- handle retries and failures gracefully

Create queue-ready job functions for:
- AI answer generation
- runbook generation
- revalidation reminders
- stale answer checks

==================================================
SEARCH REQUIREMENTS
==================================================

Implement:
- full-text search for questions and runbooks
- tag filtering
- trust state filtering
- difficulty filtering
- recent/trending sorting
- architecture ready for vector search later

==================================================
UI / UX STYLE
==================================================

Design language:
- clean
- technical
- calm
- operational
- minimal
- trustworthy

Avoid:
- startup fluff
- oversized illustrations
- noisy gradients
- social media style clutter

Question titles can use a technical/monospace treatment.
Trust and risk should be visually obvious.
Pages should feel like tools, not marketing pages.

==================================================
WHAT TO BUILD FIRST
==================================================

Deliver in this order:

Phase 1:
- project setup
- auth
- database schema
- homepage
- ask question flow
- question page
- AI answer generation stub/service
- search
- tags

Phase 2:
- answer validation flow
- trust score system
- profile/reputation pages
- runbook generation MVP
- notifications

Phase 3:
- team workspace foundations
- incident mode foundations
- monetization schemas
- moderation tools
- feature flags

==================================================
OUTPUT EXPECTATION
==================================================

Produce:
1. complete project structure
2. Prisma schema
3. database seed script
4. core page implementations
5. reusable components
6. API/server actions/services
7. AI service abstraction
8. initial styling
9. sample environment variables
10. README with setup and architecture explanation

Start by:
1. planning the folder structure
2. defining Prisma schema
3. scaffolding the main pages and components
4. then implementing core flows

Work step by step and generate real code, not pseudocode.
Where full external integrations are not possible, create clean interfaces and mocks.
Prefer correctness and maintainability over shortcuts.
