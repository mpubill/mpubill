<div align="center">
<p><img alt="Español activo" src="https://img.shields.io/badge/Español-Activo-98486D?style=for-the-badge" /> <a href="./README.md"><img alt="Read in English" src="https://img.shields.io/badge/English-View%20profile-735488?style=for-the-badge" /></a></p><h1>🌷 Hola, soy Melanie Adriana Pubil Garcia</h1>
<h2>Desarrolladora Full Stack .NET</h2>
<p>Desarrollo APIs REST en C# y aplicaciones web con Angular y React.</p><p><img alt="C# / .NET" src="https://img.shields.io/badge/C%23%20%2F%20.NET-914771?style=for-the-badge&logo=dotnet&logoColor=white" /> <img alt="Angular" src="https://img.shields.io/badge/Angular-AC476D?style=for-the-badge&logo=angular&logoColor=white" /> <img alt="React" src="https://img.shields.io/badge/React-725294?style=for-the-badge&logo=react&logoColor=white" /> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-845385?style=for-the-badge&logo=typescript&logoColor=white" /></p>
<p><img alt="SQL Server" src="https://img.shields.io/badge/SQL%20Server-934861?style=for-the-badge" /> <img alt="Docker" src="https://img.shields.io/badge/Docker-875B90?style=for-the-badge&logo=docker&logoColor=white" /> <img alt="AZURE" src="https://img.shields.io/badge/AZURE-A04D73?style=for-the-badge&logo=&logoColor=white" /> <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-74538C?style=for-the-badge&logo=githubactions&logoColor=white" /></p>
</div><!-- Espacio para el correo y LinkedIn de Melanie. --><h2>🌸 Sobre mí</h2><p>Soy desarrolladora Full Stack .NET con más de tres años de experiencia en aplicaciones empresariales. Mi trayectoria incluye ASESUISA y Clearview, donde actualmente desarrollo microservicios con C# y .NET. Trabajo en todo el ciclo de una funcionalidad: diseño APIs REST, optimizo consultas en SQL Server e integro los servicios con la interfaz de usuario. También he participado en la configuración de entornos de producción y el despliegue de aplicaciones en Azure.</p><ul>
<li><strong>Backend.</strong> Diseño APIs REST e integro servicios con ASP.NET Core y Entity Framework Core.</li>
<li><strong>Frontend.</strong> Construyo interfaces con Angular, React, TypeScript y JavaScript.</li>
<li><strong>Bases de datos.</strong> Trabajo con SQL Server y PostgreSQL, escribo procedimientos almacenados y optimizo consultas.</li>
<li><strong>Cloud y DevOps.</strong> He participado en la configuración de entornos de producción en Azure y en el despliegue de aplicaciones en esos entornos. Uso Docker y AZURE, y trabajo con pipelines de CI/CD en GitHub Actions y Jenkins.</li>
<li><strong>Ingeniería.</strong> Aplico Clean Architecture y principios SOLID. También investigo incidentes en producción.</li>
</ul><h2>🪻 Agentes de IA y desarrollo guiado por especificaciones</h2><p>Conozco la metodología <strong>Spec-Driven Development (SDD)</strong> y sé coordinar agentes de IA a partir de una especificación común. Por ejemplo, cuando una funcionalidad requiere cambios en la API y en la interfaz, organizo el trabajo en tres pasos.</p><ol>
<li><strong>Especificar.</strong> Defino el contrato de la API, los casos de error y los criterios de aceptación.</li>
<li><strong>Coordinar.</strong> Asigno tareas de backend, frontend y pruebas. Identifico qué depende del contrato y qué pueden desarrollar los agentes en paralelo.</li>
<li><strong>Revisar.</strong> Compruebo que los cambios encajan entre sí, reviso el código y valido el comportamiento con pruebas antes de integrarlo.</li>
</ol><h1>✨ Proyecto destacado</h1>
<h2>💼 Consultoria</h2><p>Aplicación full stack con <strong>.NET 10, React 19 y TypeScript</strong> para gestionar consultores, áreas de especialización, paquetes de servicios y usuarios. El panel reúne los reportes administrativos en un solo lugar.</p><ul>
<li><strong>Arquitectura.</strong> Clean Architecture separa las reglas de negocio del acceso a datos con Entity Framework Core y SQL Server.</li>
<li><strong>Seguridad y concurrencia.</strong> JWT y los roles controlan el acceso. La concurrencia optimista permite detectar cambios simultáneos en un registro.</li>
<li><strong>Calidad y entrega.</strong> El proyecto incluye pruebas automatizadas, integración continua con GitHub Actions y contenedores con Docker y Nginx.</li>
</ul><p align="center"><a href="https://github.com/mpubill/SistemaConsultor"><img alt="Ver Consultoria en GitHub" src="https://img.shields.io/badge/Ver%20proyecto-Consultoria-914771?style=for-the-badge&logo=github&logoColor=white" /></a></p><h2>🎀 Consultoria · Frontend</h2><h3>🔐 Inicio de sesión</h3>
<p align="center"><img src="https://github.com/user-attachments/assets/6047562e-05d9-4b6e-99a7-963bccbe0418" width="65%" alt="Formulario de inicio de sesión de Consultoria" /></p><h3>📊 Panel y reportes</h3>
<p>La interfaz usa Material UI para los formularios, TanStack Query para consultar la API y Recharts para presentar los datos.</p>
<p align="center"><img src="https://github.com/user-attachments/assets/704e9d54-5423-4e62-b013-b32dda9e8ae1" width="49%" alt="Panel principal de Consultoria" /> <img src="https://github.com/user-attachments/assets/7dcf9971-4f52-4788-9ff2-ad2cd99f5ccf" width="49%" alt="Gráficos del panel de reportes" /></p><h2>⚙️ Consultoria · Backend</h2><p>La API de ASP.NET Core expone endpoints versionados bajo <code>/api/v1</code>. La capa de servicios aplica las reglas de negocio y los repositorios gestionan el acceso a los datos.</p><ul>
<li><strong>Acceso.</strong> Autenticación JWT Bearer y autorización con los roles <code>Admin</code> y <code>User</code>.</li>
<li><strong>Validación.</strong> FluentValidation comprueba las solicitudes y ProblemDetails devuelve errores en un formato uniforme.</li>
<li><strong>Persistencia.</strong> Entity Framework Core y SQL Server 2022 usan <code>rowversion</code> para detectar conflictos de edición.</li>
<li><strong>Operación.</strong> Health checks para consultar el estado del servicio y documentación OpenAPI disponible en Swagger UI.</li>
</ul><h3>🌷 Documentación de la API</h3>
<p align="center"><img src="https://github.com/user-attachments/assets/edb7b6d2-a668-46cf-81d9-f73a7246ce4f" width="95%" alt="Endpoints de Consultoria en Swagger UI" /></p><details>
<summary><strong>🧰 Ver el stack completo de Consultoria</strong></summary><h3>Backend</h3>
<p>C#, .NET 10, ASP.NET Core Web API, Entity Framework Core, SQL Server 2022, FluentValidation, ProblemDetails, comprobaciones de estado, OpenAPI y Swagger</p><h3>Frontend</h3>
<p>React 19, TypeScript, Vite, Material UI, TanStack Query, React Router, Recharts</p><h3>Seguridad</h3>
<p>Tokens JWT Bearer, autorización por roles, almacenamiento de contraseñas mediante hash</p><h3>Pruebas</h3>
<p>xUnit, Moq, WebApplicationFactory, Testcontainers, Vitest, React Testing Library</p><h3>Entrega de software</h3>
<p>Docker, Docker Compose, Nginx, GitHub Actions CI</p><h3>Arquitectura</h3>
<p>Clean Architecture, SOLID, patrón repositorio, capa de servicios, inyección de dependencias</p></details>
