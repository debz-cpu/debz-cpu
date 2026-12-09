<!--
**debz-cpu/debz-cpu** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

--
# Hi, I'm Kingsley 👋

**Junior Software Engineer** · focused on  **Backend**, **DevOps**, **Security** and **Distributed Systems** · Vienna, Austria

I'm a Computer Science student at FH Technikum Wien (3rd semester, specialization IT Security) with an HTL background in Informatik.
I build backend systems in Java and PHP — including a REST server written from scratch without frameworks — and I care about what happens after the code: how it's deployed, how services talk to each other over the network, and how it's secured.

**Right now:** layered architecture and SOLID in Java, socket programming, hardening my own services, and secure CI/CD pipelines.

---

## 🚀 Featured Projects

### 🧠 LLM Gateway — team project (FH Technikum Wien) · *MVP done, in active development*
A gateway that sits between client apps and LLM providers and tracks usage and cost per model and provider. Built in **pure Java with no frameworks** by a team of four using Scrum and Human-Centered Design, with a real stakeholder.

**Status:** MVP working: a request comes in, the gateway returns a simulated LLM response and records usage and cost metrics per model and provider. Next up: routing, fallback, authentication and a web frontend.

**Status:** The MVP works end to end: a request comes in, the gateway returns a simulated LLM response and records usage and cost metrics in PostgreSQL. Next up: routing and fallback between providers, login, and a web frontend.

**Tech:** Java 21 · JDK HttpServer · JDBC · PostgreSQL · Docker Compose · JUnit · Bruno · GitLab

**My part:**
- Database connection layer and Docker Compose setup for PostgreSQL
- **Alias** entity end to end: table, repository (interface + JDBC implementation), service, DTO, controller, routes
- Owner of the **Provider** entity
- Strict layering (Presentation → Business → Data, no skipping layers) and a shared exception design that maps business errors to 400 / 401 / 404 / 409
- Unit tests (JUnit) and integration tests (Bruno collection)
- Rotating Scrum roles, including Product Owner

> Code lives in the private FH GitLab — happy to walk through it in an interview.

### ⚙️ Java REST Server from Scratch
My own HTTP/REST server on top of the JDK `HttpServer`, built step by step to understand what frameworks like Spring do under the hood: routing, request/response handling, JSON, and a layered Todo API.

**Tech:** Java · Maven · Docker · PostgreSQL
🔗 [java-rest-server-from-scratch](https://github.com/debz-cpu/java-rest-server-from-scratch)

### 🗂️ Task API — Spring Boot
A layered CRUD REST API. Same architecture as the server above, but on Spring Boot.

- DTOs separate the client contract from the domain model (clients can't set server-controlled fields)
- Centralized error handling with `@RestControllerAdvice`
- Correct REST semantics: `201 Created` + `Location`, `204 No Content`
- Multi-stage Dockerfile for a small production image

**Tech:** Java · Spring Boot · Maven · Docker
🔗 [task-api](https://github.com/debz-cpu/task-api)

### 🐾 Pet Adoption Platform — team project
Full-stack Symfony application built in a Scrum team with pull requests and code reviews.

- REST API, authentication and authorization
- Doctrine ORM + MySQL
- Dockerized environment, CI/CD with GitHub Actions, Traefik

**Tech:** PHP · Symfony · Doctrine · MySQL · Docker · GitHub Actions
🔗 [Live demo](https://petcenter.gastonlevy.com/)

### 🖥️ Raspberry Pi Homelab
My own small infrastructure for practicing Linux administration and deployment: apps go from local development → Git → Docker image → Docker Compose on the Pi → Nginx reverse proxy.

**Tech:** Raspberry Pi · Linux · SSH · Docker Compose · Nginx

---

## 🔨 Currently Building
- **TW-Mailer:** a socket-based mail server in C++ (Distributed Systems), connected to my Java REST server, hardened as part of IT Security
- **DevSecOps pipeline:** GitHub Actions with tests, SAST, dependency scanning and container scanning as a security gate before deployment

---

## 🧰 Tech Stack

| Area | Tools |
|---|---|
| **Backend** | Java, Spring Boot, PHP, Symfony, REST APIs, OOP, SOLID, layered architecture |
| **Data** | PostgreSQL, MySQL/MariaDB, JDBC, Doctrine ORM, SQL, ER modeling |
| **Testing** | JUnit, Bruno (API/integration tests) |
| **DevOps** | Docker, Docker Compose, GitHub Actions, GitLab, Nginx, Apache, Linux, Proxmox |
| **Networking & Distributed Systems** | TCP/IP, sockets, client–server protocols, routing, VLANs, NAT/PAT, ACLs, SSH, Wireshark |
| **Security** | Authentication & authorization, CSRF protection, secure CI/CD, dependency & container scanning |
| **Frontend** | HTML, CSS, JavaScript, Bootstrap, Vue |
| **Other** | C++, Git, Scrum, Kanban |

---

## 🎓 Education
- **FH Technikum Wien:** Bachelor Informatik (since 2026, currently 3rd semester; semesters 1–2 credited from HTL), specialization IT Security
- **CodeFactory Wien:** Backend Web Development (01/2026 – 05/2026): PHP, Symfony, MySQL, REST, Scrum
- **HTL Wien West:** Informatik (2020 – 2025)

<!--
## 📜 Certifications
- Oracle Cloud Infrastructure 2025 Foundations Associate
- Oracle Cloud Infrastructure 2025 AI Foundations Associate
- Oracle Data Platform 2025 Foundations Associate
-->

## 📫 Contact
Open to junior **Backend**, **DevOps** and **Systems** roles in Vienna.

[LinkedIn](https://www.linkedin.com/in/kingsley-debrah-8902822b9) · [Portfolio](https://debz-cpu.github.io/Portfolio/) · Kingsleydebrah98@gmail.com
