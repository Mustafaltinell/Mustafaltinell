# Hi, I'm Mustafa Altınel 👋

Software engineering student building backend services, AI integrations, and web and mobile apps.

## Tech stack

| Area | Technologies |
|---|---|
| Backend | Java 21, Spring Boot, Spring Security, Spring Data JPA, Python |
| AI | Model Context Protocol (MCP), RAG with pgvector, Spring AI, AWS Bedrock |
| Data | PostgreSQL, Flyway |
| Web and mobile | Vue 3, Pinia, React Native (Expo), TypeScript, JavaScript |
| DevOps | Git, GitHub, GitHub Actions, Docker, AWS Console, CodeCommit, CodeBuild, ECR, EKS |
| Testing | JUnit 5, Testcontainers, Playwright, Jest |

## Experience

### Nurol Teknoloji, Ankara
**Candidate Engineer Internship Program** · Defense industry · July 2026 – Present

Nurol Teknoloji is a defense industry company. I build backend, mobile and AI software for manufacturing and maintenance teams. The code is private, so here is what each project does and what I did.

#### TÜMAD Maintenance Backend
`Java 21` `Spring Boot 3.5` `PostgreSQL` `Flyway` `Docker`

**Problem:** a maintenance job passes through many steps and approvals, and web and mobile users need to see the same state.

**Solution:** one REST API that follows the whole job: equipment → maintenance form → notification → work order → work permit with manager approval → spare parts from stock → closing.

- Designed the data model and versioned dynamic forms, so form questions are data instead of code
- Kept related steps in one transaction: a form answer can open a notification, and a work order can move stock
- Added idempotency keys, so a phone that loses connection and retries does not create a duplicate record
- Used optimistic locking, so two people cannot silently overwrite each other's changes
- Built sign-in with JWT (RS256), rotating refresh tokens and role-based permissions
- Tested against a real PostgreSQL with Testcontainers
- **Learned:** I first split the system into microservices, then moved to a modular monolith because it fit one team and tightly connected data better

#### TÜMAD Mobile
`React Native` `Expo` `TypeScript` `Firebase Cloud Messaging`

**Problem:** field teams need sensor data, alarms and maintenance forms while standing next to the equipment.

**Solution:** an Android app that opens the right equipment from a QR code or NFC tag and connects to the same backend.

- Showed live Grafana sensor charts with filters, touch zoom and full screen
- Sent alarms as push notifications and kept a history, so an alarm is not lost when a phone is offline
- Built maintenance forms with photos, plus work order screens
- Wrote a custom Expo config plugin for NFC instead of adding a library
- Tested with Jest and with Maestro end-to-end flows
- **Learned:** Android permissions, deep links, release signing, and why mocked tests do not replace trying it on a device

#### Company MCP Server
`Java 21` `Spring Boot` `MCP Java SDK`

**Problem:** production and quality data sits in many different forms and reports, and finding an answer means knowing where to look.

**Solution:** an MCP server that lets an AI model find and report on that data from a plain-language question.

- Built 48 tools for listing, reading and reporting on forms, served over SSE
- Designed schemas with enums, pagination and multi-step chains (list → detail → criteria)
- Returned errors that list the valid values, so the model can correct its own call

#### MCP Client and LLM Evaluation
`Python` `MCP SDK` `AWS Bedrock` `Qwen`

**Problem:** with dozens of similar tools, a model can pick the wrong one and give a confident wrong answer.

**Solution:** my own client, test runners and scorers that measure whether the model picks the right tool.

- Tested with 5,600+ unique questions over 12,600+ model runs, on synthetic data
- Reached 100% tool-selection accuracy on five 509-question sets
- Cut tool descriptions by about half with no loss of accuracy
- **Learned:** concrete example calls beat abstract rules, and many "model errors" were really bad test data or unclear questions

#### LiveCalendar
`Java 17` `Spring Boot 4` `PostgreSQL` `Hibernate Envers`

**Problem:** weekly production plans lived in Excel, where earlier values disappear after an edit.

**Solution:** a planning API by date and shift that records when each cell changed, and from what to what. I owned the backend and database in a team of three.

- Built filtering, bulk updates, totals and change history, documented with OpenAPI

#### Jarvis Quality Platform
`Vue 3` `Spring Boot` `AWS CodeCommit` `EKS`

**Problem:** material specifications and inspection protocols need clear limits, versions and approvals.

**Solution:** specification and inspection screens in an existing company platform. I joined as a contributor.

- Worked on specification lists, versioning, role-based permissions and PDF protocols
- Reviewed pull requests, resolved merge conflicts and merged into the shared branch
- **Learned:** working safely in a large existing codebase, deployed through CodeBuild, ECR and EKS
