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

## Professional work

The code is private, so here is what I worked on and what I learned.

**MCP server for enterprise forms and reports** (Java 21, Spring Boot 4, MCP Java SDK)
- Built a server that lets an LLM list, read and report on company form data through 50+ MCP tools, served over SSE
- Designed each tool as a description, a JSON schema and a handler that maps arguments to DTOs and calls the service layer
- Returned errors that list the valid enum values, so the model can correct its own call
- Learned that what the model reads matters most: enums in the schema and concrete example calls worked better than long abstract rules

**MCP client and tool-selection testing** (Python, MCP SDK, AWS Bedrock)
- Wrote the client that connects a Qwen model to the MCP server and runs the multi-step tool-calling loop
- Moved from a local Ollama model to AWS Bedrock for faster responses
- Added a tool router that can narrow the catalog to the tools relevant to a question
- Built a test setup with question sets, synthetic data, scoring and Excel reports, covering pagination and chained calls
- Reached 498 correct tool selections out of 499 scored questions in one five-tool run on synthetic data
- Learned to separate real model errors from bad test data, unclear questions and network failures

**Quality specification and inspection forms**
- Built features across a Vue 3 frontend and a Spring Boot backend: specification lists, versioning, role-based permissions and PDF output
- Learned how JWT and LDAP sign-in work together in a stateless service
- Worked with feature branches and pull requests on AWS CodeCommit, in a project deployed through CodeBuild, ECR and EKS

**Sensor monitoring platform**
- One Spring Boot backend shared by web and mobile, with PostgreSQL and Flyway migrations
- Mobile app with React Native, Expo and TypeScript

**Production planning calendar**
- Replaces weekly Excel plans and keeps the full history of every change
