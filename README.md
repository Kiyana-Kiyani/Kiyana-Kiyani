# Hi there! 👋 I'm Kiyana Kiyani

### 👨🏻‍💻 Backend Software Engineer (.NET) | Based in Berlin, Germany 🇩🇪

I am a Software Engineer with 3 years of experience building, maintaining, and optimizing enterprise backend applications. I specialize in the **C# / .NET ecosystem** and have a strong passion for understanding how systems behave in production, troubleshooting complex incidents, and improving software performance and reliability. I also build **React and TypeScript** frontends and deploy to **Azure**.

Outside of my professional work, I love exploring modern distributed systems, event-driven architecture, and clean coding practices.

**🌍 Currently open to Backend Engineer and .NET Developer opportunities in Germany (full work rights, no sponsorship needed).**

---

### 🚀 About Me
- 💻 Experienced in building REST APIs, managing authentication/authorization, and optimizing SQL Server databases.
- 🔍 Passionate about root cause analysis, logging, and finding performance bottlenecks in real-world environments.
- 🏗️ Deep interest in **Clean Architecture**, **CQRS**, **Domain-Driven Design (DDD)**, and **Event-Driven Architecture**.
- ☁️ Deploy containerized .NET services to **Azure** with GitHub Actions CI/CD and infrastructure as code (**Terraform**, **Bicep**).
- 🌱 Completed German A2 (B1 course planned) and continuously expanding my DevOps and testing toolkit.

---

### 🛠️ Tech Stack & Skills

**Backend**  
`C#` `SQL` `ASP.NET Core` `.NET` `Entity Framework Core` `Dapper` `SignalR` `WinForms` `FluentValidation`

**Frontend**  
`React` `TypeScript` `TanStack Query` `React Router` `Tailwind CSS` `Vite`

**Architecture & Patterns**  
`RESTful APIs` `OpenAPI/Swagger` `Clean Architecture` `CQRS` `MediatR` `DDD` `Event-Driven Architecture` `Outbox & Inbox Patterns`

**Databases & Messaging**  
`Microsoft SQL Server` `Stored Procedures` `Redis` `RabbitMQ` `MassTransit` `Query Optimization`

**Security & Networking**  
`OAuth2` `JWT` `Refresh Token Rotation` `Role-Based Access Control (RBAC)` `Rate Limiting` `TCP/Sockets`

**Testing**  
`xUnit` `Moq` `FluentAssertions` `Testcontainers` `Vitest` `React Testing Library`

**Cloud & DevOps**  
`Azure Container Apps` `Azure SQL` `Azure Static Web Apps` `Terraform` `Bicep` `Azure DevOps` `Docker` `Git` `GitHub Actions` `CI/CD` `Serilog` `Seq`

**AI-Assisted Development**  
`Claude Code` `OpenAI Codex`

---

### 💼 Experience Highlights

**Independent Software Developer** *(Apr 2026 - Present)*
* Designing and building OrderFlow, my own end-to-end .NET and React project, from architecture to Azure deployment (see Featured Projects below).

**Software Developer (Part-time) @ Rizan Felez** *(Mar 2024 - Apr 2025)*
* Built a .NET TCP socket server that collected real-time production data from over 100 factory devices at the same time, using a custom binary packet format with CRC.
* Implemented an asynchronous processing pipeline (packet parsing, DTO mapping, service and Dapper repository layers) that stored machine events in **SQL Server**, with **Serilog** logging and validation of incomplete packets.
* Built a separate WinForms reporting app for managers, with date-range queries, production charts, and Excel export of downtime per machine and operator, shift hours, and output.

**Software Engineer @ Chargoon** *(Jan 2022 - Nov 2024)*
* As part of the core platform team, developed and maintained the shared backend of Didgah, an enterprise suite for HR, office automation and internal communication used by 1,500+ organizations (modular monolith; ASP.NET Core, Dapper, SQL Server).
* Built and maintained public REST APIs for integrating Didgah with customers' third-party systems.
* Built OAuth2-based authentication features, account lockouts, and secure IP validation mechanisms.
* Improved application performance by optimizing SQL queries, stored procedures and search workflows (reducing search result sets for efficient loading).
* Investigated and resolved production issues, such as authentication failures and API timeouts, using application logs and database records.
* Wrote unit and integration tests and used Docker and Azure DevOps (Repos, Pipelines, Boards) for CI/CD.
* Mentored a junior developer through onboarding and code reviews.

---

### 🎓 Education

**B.Sc. Computer Engineering, Ferdowsi University of Mashhad** *(Oct 2018 - Feb 2024)*
* Recognized in Germany: Anabin university status H+, degree rating A4.

---

### 📂 Featured Personal Projects

📦 **[OrderFlow: Event-Driven Order & Logistics Platform (.NET & React)](https://github.com/Kiyana-Kiyani/OrderFlow)** · [Live demo](https://orderflow.kiyanakiyani.de) · *(Apr 2026 - Present)*
* Full-stack food delivery platform with live order tracking: an ASP.NET Core (.NET 10) REST API, two event-driven background workers, and a React + TypeScript single-page app, built with Clean Architecture, DDD, and CQRS/MediatR.
* Asynchronous communication using **RabbitMQ**, **MassTransit**, the **Transactional Outbox and Inbox patterns**, and idempotent consumers.
* Live updates with **SignalR** (Redis backplane) and courier matching with **Redis GeoSearch**.
* Secured with ASP.NET Core Identity, refresh token rotation, role- and resource-based authorization, and per-IP rate limiting.
* *177 automated tests (xUnit, Moq, Testcontainers, Vitest, React Testing Library); deployed to Azure Container Apps and Azure Static Web Apps via GitHub Actions, with infrastructure as code in Terraform and Bicep.*

---

### 📫 Let's Connect!

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kiyanakiyani)

*Feel free to reach out if you want to talk about .NET, distributed systems, or backend engineering opportunities!*
