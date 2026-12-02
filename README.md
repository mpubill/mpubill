<div align="center">

<p>
  <a href="./README.es.md"><img alt="Read in Spanish" src="https://img.shields.io/badge/Español-Ver%20perfil-735488?style=for-the-badge" /></a>
  <img alt="English active" src="https://img.shields.io/badge/English-Active-98486D?style=for-the-badge" />
</p>

<h1>🌷 Hi, I'm Melanie Adriana Pubil Garcia</h1>
<h2>Full Stack .NET Developer</h2>

<p>I develop REST APIs with C# and web applications using Angular and React.</p>

<p>
  <img alt="C# / .NET" src="https://img.shields.io/badge/C%23%20%2F%20.NET-914771?style=for-the-badge&logo=dotnet&logoColor=white" />
  <img alt="Angular" src="https://img.shields.io/badge/Angular-AC476D?style=for-the-badge&logo=angular&logoColor=white" />
  <img alt="React" src="https://img.shields.io/badge/React-725294?style=for-the-badge&logo=react&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-845385?style=for-the-badge&logo=typescript&logoColor=white" />
</p>

<p>
  <img alt="SQL Server" src="https://img.shields.io/badge/SQL%20Server-934861?style=for-the-badge" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-875B90?style=for-the-badge&logo=docker&logoColor=white" />
  <img alt="Azure" src="https://img.shields.io/badge/AZURE-A04D73?style=for-the-badge&logo=&logoColor=white" />
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-74538C?style=for-the-badge&logo=githubactions&logoColor=white" />
</p>

</div>

<!-- Space for Melanie's email and LinkedIn profile. -->

<h2>🌸 About Me</h2>

<p>I am a Full Stack .NET Developer with over three years of experience developing and maintaining enterprise applications. My professional background includes ASESUISA and Clearview, where I currently develop microservices using C# and .NET. I work across the entire feature development lifecycle, from designing REST APIs and optimizing SQL Server queries to integrating backend services with user interfaces. I have also participated in configuring production environments and deploying applications to Azure.</p>

<ul>
  <li><strong>Backend.</strong> I design REST APIs and integrate services using ASP.NET Core and Entity Framework Core.</li>
  <li><strong>Frontend.</strong> I build user interfaces with Angular, React, TypeScript, and JavaScript.</li>
  <li><strong>Databases.</strong> I work with SQL Server and PostgreSQL, develop stored procedures, and optimize database queries.</li>
  <li><strong>Cloud and DevOps.</strong> I have participated in configuring Azure production environments and deploying applications to them. I work with Docker, Azure, and CI/CD pipelines using GitHub Actions and Jenkins.</li>
  <li><strong>Software Engineering.</strong> I apply Clean Architecture and SOLID principles. I also investigate and troubleshoot production incidents.</li>
</ul>

<h2>🪻 AI Agents and Spec-Driven Development</h2>

<p>I am familiar with the <strong>Spec-Driven Development (SDD)</strong> methodology and know how to coordinate AI agents based on a shared specification. For example, when a feature requires changes to both the API and the user interface, I organize the development process into three steps.</p>

<ol>
  <li><strong>Specify.</strong> I define the API contract, error scenarios, and acceptance criteria.</li>
  <li><strong>Coordinate.</strong> I assign backend, frontend, and testing tasks. I identify dependencies on the API contract and determine which tasks agents can complete in parallel.</li>
  <li><strong>Review.</strong> I ensure that the changes work together, review the generated code, and validate functionality through testing before integration.</li>
</ol>

<h1>✨ Featured Project</h1>

<h2>💼 Consultoria</h2>

<p>A full stack application built with <strong>.NET 10, React 19, and TypeScript</strong> to manage consultants, areas of expertise, service packages, and users. Its dashboard centralizes administrative reports in a single place.</p>

<ul>
  <li><strong>Architecture.</strong> Clean Architecture separates business rules from the data access layer, which uses Entity Framework Core and SQL Server.</li>
  <li><strong>Security and Concurrency.</strong> JWT authentication and role-based authorization control access. Optimistic concurrency helps detect simultaneous changes to the same record.</li>
  <li><strong>Quality and Delivery.</strong> The project includes automated testing, continuous integration with GitHub Actions, and containerization using Docker and Nginx.</li>
</ul>

<p align="center">
  <a href="https://github.com/mpubill/SistemaConsultor">
    <img alt="View Consultoria on GitHub" src="https://img.shields.io/badge/View%20project-Consultoria-914771?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

<h2>🎀 Consultoria · Frontend</h2>

<h3>🔐 Login</h3>

<p align="center">
  <img src="https://github.com/user-attachments/assets/6047562e-05d9-4b6e-99a7-963bccbe0418" width="65%" alt="Consultoria login form" />
</p>

<h3>📊 Dashboard and Reports</h3>

<p>The user interface uses Material UI for forms, TanStack Query for API data fetching, and Recharts for data visualization.</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/704e9d54-5423-4e62-b013-b32dda9e8ae1" width="49%" alt="Consultoria main dashboard" />
  <img src="https://github.com/user-attachments/assets/7dcf9971-4f52-4788-9ff2-ad2cd99f5ccf" width="49%" alt="Reporting dashboard charts" />
</p>

<h2>⚙️ Consultoria · Backend</h2>

<p>The ASP.NET Core API exposes versioned endpoints under <code>/api/v1</code>. The service layer implements business rules, while repositories manage data access.</p>

<ul>
  <li><strong>Access Control.</strong> JWT Bearer authentication and role-based authorization using the <code>Admin</code> and <code>User</code> roles.</li>
  <li><strong>Validation.</strong> FluentValidation validates incoming requests, while ProblemDetails provides standardized error responses.</li>
  <li><strong>Persistence.</strong> Entity Framework Core and SQL Server 2022 use <code>rowversion</code> to detect concurrent update conflicts.</li>
  <li><strong>Operations.</strong> Health checks monitor service availability, and OpenAPI documentation is available through Swagger UI.</li>
</ul>

<h3>🌷 API Documentation</h3>

<p align="center">
  <img src="https://github.com/user-attachments/assets/edb7b6d2-a668-46cf-81d9-f73a7246ce4f" width="95%" alt="Consultoria API endpoints in Swagger UI" />
</p>

<details>

<summary><strong>🧰 View the Complete Consultoria Tech Stack</strong></summary>

<h3>Backend</h3>

<p>C#, .NET 10, ASP.NET Core Web API, Entity Framework Core, SQL Server 2022, FluentValidation, ProblemDetails, Health Checks, OpenAPI, and Swagger</p>

<h3>Frontend</h3>

<p>React 19, TypeScript, Vite, Material UI, TanStack Query, React Router, Recharts</p>

<h3>Security</h3>

<p>JWT Bearer tokens, role-based authorization, secure password hashing</p>

<h3>Testing</h3>

<p>xUnit, Moq, WebApplicationFactory, Testcontainers, Vitest, React Testing Library</p>

<h3>Software Delivery</h3>

<p>Docker, Docker Compose, Nginx, GitHub Actions CI</p>

<h3>Architecture</h3>

<p>Clean Architecture, SOLID principles, Repository Pattern, Service Layer, Dependency Injection</p>

</details>
