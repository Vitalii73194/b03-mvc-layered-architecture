# B03 – MVC and Layered Architecture

## Authors and contributions
- **Student ID: 73194** (GitHub: [Vitalii73194](https://github.com/Vitalii73194)) – slide deck design, MVC and Layered Architecture theory, architectural diagrams, Java CRUD request walkthrough examples, full speaker notes, video narration, and repository setup.

## Links
- **GitHub repository:** https://github.com/Vitalii73194/b03-mvc-layered-architecture
- **YouTube recording:** - https://youtu.be/YIL2tbOzPo8
- **PowerPoint presentation:** https://github.com/Vitalii73194/b03-mvc-layered-architecture/blob/main/presentation.pptx

## Learning objectives
After watching this presentation, the viewer will understand:
- Why software architecture matters and how the **Separation of Concerns (SoC)** principle improves maintainability and testability.
- The **Model-View-Controller (MVC)** pattern, the responsibilities of each component, and how classic server-side MVC compares with modern REST API backends.
- **Layered (N-tier) Architecture** in enterprise Java (Presentation / Controller, Business / Service, Persistence / Repository, and Database) and the **Closed Layer Principle**.
- The difference between **JPA Entities** and **Data Transfer Objects (DTOs)** at the API boundary.
- How an end-to-end **Java CRUD request** (`POST`, `GET`, `PUT`, `DELETE` `/api/tasks`) flows across all layers, along with common architectural mistakes to avoid.

## Contents
- Introduction, Agenda & Learning Objectives (Slides 1–2)
- Architectural Foundations & Separation of Concerns (Slides 3–4)
- Model-View-Controller (MVC) Pattern & Interaction Flow (Slides 5–8)
- Layered Architecture, Closed Layer Rule & Layer Responsibilities (Slides 9–13)
- Entities vs. DTOs, Combining MVC with Layers & Alternatives Comparison (Slides 14–16)
- Java CRUD Request Walkthrough: Domain, Flow, Entity/DTO, Repository, Service, Controller (Slides 17–22)
- Common Mistakes, Anti-Patterns, Summary & References (Slides 23–26)

## Presentation overview
This is a **Basic track (theoretical)** presentation for Topic **B03 – MVC and Layered Architecture**. No runnable application is required for this track; code snippets and request flow diagrams are included in the slides to illustrate a standard Spring-style Java CRUD architecture (`TaskController` → `TaskService` → `TaskRepository` → `Database`).

## References
1. Martin Fowler, *Patterns of Enterprise Application Architecture* (MVC, Service Layer, Repository).
2. Spring Framework Documentation – *Web on Servlet Stack (Spring MVC)*: https://docs.spring.io/spring-framework/reference/web/webmvc.html
3. Spring Data JPA Documentation – *Working with Spring Data Repositories*: https://docs.spring.io/spring-data/jpa/reference/repositories.html
4. Microsoft Architecture Guide – *Common Web Application Architectures*: https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures
5. Mark Richards & Neal Ford, *Fundamentals of Software Architecture* (Layered Architecture style and tradeoffs).
