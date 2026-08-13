# Secure School Enrollment – HTL Leonding Diploma Thesis

A diploma thesis and reference implementation write-up for **"Digitale Schulanmeldung der HTL Leonding"** (Digital School Enrollment of HTL Leonding) — a web-based system that lets prospective students apply to the school online, and lets school administrators manage those applications through a secured backend.

This repository contains the **thesis documentation only**. The original application source code is not published here (see [Source Code Availability](#source-code-availability)).

📄 **[Read the full diploma thesis](./Secure_School_Enrollment_Diploma_Thesis.pdf)**

---

## Diploma Thesis / HTL Leonding Context

| Field | Value |
|---|---|
| **Title** | Digitale Schulanmeldung der HTL Leonding |
| **Institution** | Höhere Technische Bundeslehranstalt (HTL) Leonding, Abteilung für Informatik |
| **Authors** | Stefan Landvoigt, Fritz Schernhammer (class 5CHIF) |
| **Supervisor** | Prof. David Klewein |
| **Submitted** | 21 April 2024 |

The thesis was written jointly by both authors and covers two complementary areas: a theoretical deep dive into modern encryption, and the design, implementation, and deployment of a full-stack web application. The cryptography research, the backend system, and the deployment infrastructure — described in detail below — are Stefan Landvoigt's primary contribution to the thesis.

## My Contribution (Stefan Landvoigt)

Based on the chapter authorship indicated throughout the thesis document, my work covers **Chapters 1 through 6**:

**Cryptography research and write-up (Chapter 1 – Section 4.4.5):**
- **Ch. 1 — Grundlagen der Verschlüsselung:** encryption fundamentals — symmetric vs. asymmetric cryptography, hashing, the historical evolution of encryption (from the Scytale cipher to modern standards), and the HTTPS/TLS handshake.
- **Ch. 2 — Einleitung AES:** the AES cipher family and its block modes (ECB, CBC, CFB, OFB, CTR, GCM), including worked examples of each mode's construction.
- **Ch. 3 — AES GCM detailliert:** a full step-by-step derivation of AES‑GCM — IV/counter construction, GMAC computation, associated-data authentication — down to the underlying Galois field (finite field) arithmetic used for the GMAC multiplication (groups, rings, fields, the extended Euclidean algorithm, and polynomial multiplication modulo an irreducible polynomial).
- **Ch. 4, §4.1–§4.4.5 — Sicherheit und Maßnahmen:** attack classes against encryption (brute-force attacks, cryptanalysis), password-safe and master-key handling, and Hardware Security Modules (design, cyberattacks, physical attacks, and countermeasures) through §4.4.5 "Maßnahmen / Sicherer Modus".

**System design and implementation (Chapters 5–6):**
- **Ch. 5 — Digitale Schulanmeldung:** the overall system architecture; the Quarkus backend and its REST endpoints/service layer; the Keycloak realm/client/role setup and OIDC configuration for administrator authentication; the email + token authentication flow built for applicants; the PostgreSQL data layer; and the LeoCloud Kubernetes deployment (Dockerfile, YAML manifests for the database `StatefulSet`/`PersistentVolumeClaim` and the backend `Deployment`/`Service`/`Ingress`, and the `kubectl`/Maven deployment commands).
- **Ch. 6 — Umfeldanalyse:** the requirements analysis behind the platform (simplifying the application process, editable applications, secure login).

The remaining chapters — **Ch. 7 "Technologien"** (Angular/Bootstrap/Angular Material/Docker/NGINX/Kubernetes from a frontend perspective) and **Ch. 8 "Technische Realisierung"** (UI screens and frontend project structure) — were authored by **Fritz Schernhammer**, who was responsible for the frontend implementation. The application as a whole was developed jointly by both authors as a team diploma thesis.

## Motivation and Goals

The thesis was motivated by the wish to simplify the school's paper-based enrollment process. The stated goals (Umfeldanalyse, Ch. 6) were:

- **Simplify the application process** — give prospective students a web platform they can use to apply from anywhere, at any time, instead of a physical/paper process.
- **Editable applications** — allow applicants to review and edit their submitted data before final submission, e.g. to upload a missing transcript later.
- **Secure login without full account management** — protect applicant data with a lightweight but secure login mechanism, without requiring a traditional username/password account for every applicant.

## Main Functionality

From an applicant's perspective, the system works as follows:

1. The applicant opens the web application and enters their **email address** — no password or registration required.
2. The backend sends an email containing a **verification link with a unique token**.
3. Following the link authenticates the applicant and opens a **multi-step application form** (student data, mother's data, father's data, documents).
4. The form does not need to be completed in one session — data can be saved, revisited, and edited at any time before final submission (e.g. to add a document later).
5. Once complete, the applicant **submits** the application; the data is then made available to the school secretariat via the administration interface.

School staff access a separate, authenticated **administration interface** to manage incoming applications.

## System Architecture

The backend follows a layered architecture — designed and implemented as part of my contribution (Ch. 5) — with a clear separation between HTTP endpoints, business logic, and data access:

```mermaid
flowchart TB
    subgraph Frontend
        FE[Angular Web App]
    end

    subgraph Backend["Backend (Quarkus)"]
        subgraph Endpoints
            AE[Administration Endpoint]
            APE[Applicant Endpoint]
        end
        subgraph Services["Endpoint Services"]
            AS[Administration Service]
            APS[Applicant Service]
        end
        subgraph Shared["Shared Services"]
            CS[CryptoService]
            TS[TokenService]
            NS[NotifierService]
            AM[ApplicantMapper]
            AV[ApplicantValidator]
            ES[ExportService]
        end
        DB_SVC[Database Repository]
    end

    PG[(PostgreSQL)]
    KC[Keycloak]

    FE -->|REST / JSON| AE
    FE -->|REST / JSON| APE
    AE --> AS
    APE --> APS
    AS --> Shared
    APS --> Shared
    AS --> DB_SVC
    APS --> DB_SVC
    DB_SVC --> PG
    AE -.->|role check| KC
```

Two distinct endpoint groups exist: **Administration endpoints**, protected by Keycloak/role-based access, and **Applicant endpoints**, protected by the email/token mechanism described below. Cross-cutting concerns (encryption, token handling, notifications, data mapping/validation, export) are factored out into shared services used by both endpoint groups.

## Application Workflow

The thesis documents the following request lifecycle (Ch. 5.3):

1. The frontend sends a request to the backend.
2. The endpoint forwards the request to the corresponding service, which prepares the data for persistence and may call other shared services.
3. The service passes the processed data to the database service.
4. The database service issues the SQL query against PostgreSQL.
5. PostgreSQL returns the query result.
6. The database service relays the result back to the endpoint service.
7. The endpoint service transforms the data for frontend consumption and converts any errors into meaningful error responses.
8. The endpoint returns an HTTP response to the frontend — `200` with a JSON body on success, `400`/`500` on error.

## Backend

*(Chapter 5 — my contribution)*

- **Framework:** [Quarkus](https://quarkus.io/) (Java) — chosen for its fast startup time and low memory footprint, which the thesis highlights as beneficial for cloud-native deployment and cost efficiency.
- **Build tool:** Maven, for dependency and build management.
- **Endpoint design:** JAX-RS style REST endpoints (`@Path`, `@GET`/`@POST`/`@PUT`/`@DELETE`, JSON request/response bodies via `@Produces`/`@Consumes`).
- **Service layer:** `AdministrationService` and `ApplicantService` handle their respective endpoint groups' business logic, error handling, and data preparation.
- **Shared services:**
  - `CryptoService` — encryption/decryption of stored data (AES‑GCM, see [Security Concepts and Encryption](#security-concepts-and-encryption)).
  - `TokenService` — generation and validation of applicant login tokens.
  - `NotifierService` — sending emails (e.g. the token verification link).
  - `ApplicantMapper` / `ApplicantValidator` — data transformation and validation.
  - `ExportService` — data export.
- **Data access:** a dedicated database repository layer isolates all direct database interaction from the service layer.
- **Admin identity provider setup:** a dedicated Keycloak realm and client were created and configured (users, realm roles, client credentials, OIDC properties) to secure the administration endpoints — documented step by step in the thesis with the Keycloak admin console.

## Frontend

*(Chapter 7–8 — Fritz Schernhammer's contribution)*

- **Framework:** Angular 16 with TypeScript, component-based architecture, routing via Angular Router, HTTP communication via `HttpClient` (`async`/`await`, Promises).
- **UI libraries:** Bootstrap (styling/layout) and Angular Material (`MatProgressBar`, `MatStepper`, `MatCheckbox`, `MatMenu`).
- **Key views:** login (email entry), token verification, multi-step applicant form (student / mother / father / documents), application overview with a progress checklist, and an edit view for revisiting submitted data.

## Database

*(Chapter 5 — my contribution)*

- **PostgreSQL** — the system's object-relational database, chosen for its reliability, extensibility, and SQL standards compliance.
- Deployed as a Kubernetes `StatefulSet` with a `PersistentVolumeClaim`, so application data survives container restarts (an explicit fix I documented after data loss was observed with a non-persistent setup).

## Authentication and Authorization

*(Chapter 5 — my contribution)*

The system uses **two distinct authentication mechanisms** for its two user groups:

- **School administrators** authenticate via **Keycloak** (OpenID Connect). A dedicated Keycloak realm and client were created for the project, with realm roles (e.g. `Administrator`) assigned to users. Backend endpoints are protected with `@RolesAllowed`, and the Quarkus backend is configured to talk to the Keycloak server via `quarkus.oidc.*` properties.
- **Applicants** do not receive individual Keycloak accounts, since provisioning one per applicant was judged impractical. Instead, I designed an **email + token** flow: the applicant supplies their email, receives a link containing a generated token, and that token (mapped server-side to the applicant's email and expiring after a few hours) authorizes subsequent requests — without requiring password management.

## Security Concepts and Encryption

*(Chapters 1–4, §4.1–§4.4.5 — my contribution)*

This section of the thesis is my main research contribution: a from-first-principles explanation of encryption, building up to a full mathematical treatment of AES‑GCM. To keep the README accurate, what was actually built into the application is separated from what is explained as theoretical/conceptual background.

**Applied in the project:**
- **AES‑GCM (Galois/Counter Mode)** is named as the encryption method used for protecting stored data, via the backend's `CryptoService`. AES‑GCM combines encryption with authentication (GMAC), and additionally supports authenticating unencrypted associated data alongside the ciphertext.

**Theoretical / conceptual background I researched and wrote up (not claimed as deployed infrastructure):**
- Fundamentals of symmetric, asymmetric, and hash-based cryptography, and the historical evolution of encryption (from the Scytale cipher to modern standards).
- HTTPS/TLS handshake mechanics.
- The full AES block cipher family and its modes (ECB, CBC, CFB, OFB, CTR, GCM), each illustrated with diagrams and worked examples.
- A complete mathematical derivation of GCM/GMAC using Galois field (finite field) arithmetic — groups, rings, fields, the extended Euclidean algorithm, and polynomial multiplication modulo an irreducible reduction polynomial — down to computing an actual GMAC tag block by block.
- Attack classes against encryption: brute-force attacks (with key-space size calculations) and cryptanalysis.
- Password-safe tooling and master-key handling for protecting stored secrets.
- **Hardware Security Modules (HSMs)** — their internal design, cryptoprocessor chips, resistance to cyberattacks (timing/side-channel attacks) and physical attacks (tamper-evident enclosures, sensors, encrypted storage), and recommended operational measures (e.g. geographically redundant HSM placement). The thesis does not state that an HSM was deployed as part of the school enrollment system itself — it is presented as general-purpose guidance for protecting a master encryption key.

## Deployment and Infrastructure

*(Chapter 5 — my contribution, using technology introduced in Fritz Schernhammer's Ch. 7)*

- **Containerization:** the frontend is built and served via a multi-stage **Dockerfile** — an initial Node.js stage builds the Angular application, and the resulting static output is served by **NGINX** in the final image.
- **Orchestration:** **Kubernetes** manifests define the full deployment — a `Deployment` and `Service` for the backend, a `Deployment`/`Service`/`Ingress` for the frontend (via an NGINX ingress controller), and a `StatefulSet` with a `PersistentVolumeClaim` for the PostgreSQL database.
- **Hosting:** the application was deployed to **LeoCloud**, HTL Leonding's own Kubernetes cluster, using `kubectl` against the school's cluster and container registry (backend images built and pushed via Maven's Quarkus container-image support).

## Technology Stack

| Layer | Technology | Primary contributor |
|---|---|---|
| Backend framework | Quarkus (Java), Maven | Stefan Landvoigt |
| Database | PostgreSQL | Stefan Landvoigt |
| Admin authentication | Keycloak (OpenID Connect) | Stefan Landvoigt |
| Applicant authentication | Custom email + token verification | Stefan Landvoigt |
| Encryption | AES‑GCM | Stefan Landvoigt |
| Orchestration / hosting | Kubernetes, LeoCloud (HTL Leonding cluster) | Stefan Landvoigt |
| Containerization | Docker, NGINX | Stefan Landvoigt / Fritz Schernhammer |
| Frontend framework | Angular 16, TypeScript | Fritz Schernhammer |
| Frontend UI | Bootstrap, Angular Material | Fritz Schernhammer |

## Key Technical Concepts Demonstrated

- Authenticated encryption with AES‑GCM, including the underlying Galois field mathematics and GMAC computation.
- Attack modeling against cryptographic systems (brute-force key-space analysis, cryptanalysis) and key-management design (master keys, HSMs).
- REST API design with a layered backend architecture (endpoints → services → repository → database).
- Role-based access control (RBAC) via OpenID Connect / Keycloak.
- Stateless, token-based authentication as an alternative to full user account management.
- Containerized deployment and orchestration with Docker and Kubernetes, including persistent storage for a stateful database.
- Component-based, reactive frontend architecture with Angular.

## Authors

- **Stefan Landvoigt** — cryptography research (Ch. 1–4.4.5) and backend/system implementation (Ch. 5–6)
- **Fritz Schernhammer** — frontend technology and implementation (Ch. 7–8)

HTL Leonding, class 5CHIF, supervised by Prof. David Klewein.

## Diploma Thesis

📄 **[Read the full diploma thesis](./Secure_School_Enrollment_Diploma_Thesis.pdf)**

The thesis document contains the complete theoretical background on encryption, the full system design, code excerpts, Keycloak configuration walkthroughs, Kubernetes manifests, and UI screenshots referenced above.

## Source Code Availability

The source code of the "Digitale Schulanmeldung" application is **not included in this repository**. It was developed as a school project for HTL Leonding, and the authors do not have permission from the school to publish the source code publicly. This repository therefore contains the thesis document and this descriptive README only, intended for portfolio and reference purposes.

## Repository Contents

```
.
├── README.md                                    # This file
└── Secure_School_Enrollment_Diploma_Thesis.pdf  # Full diploma thesis (PDF)
```

## Copyright / License

© 2024 Stefan Landvoigt and Fritz Schernhammer. All rights reserved.

The thesis is provided for portfolio and educational reference purposes. No license is granted to reproduce, redistribute, or reuse the thesis content, code excerpts, or any third-party images/material contained within it, beyond viewing it in this repository.

## Contact

- Stefan Landvoigt — [stefan.landvoigt@gmail.com](mailto:stefan.landvoigt@gmail.com) · [LinkedIn](https://www.linkedin.com/in/stefan-landvoigt-22b9a41a9/)
- Fritz Schernhammer — [LinkedIn / email]
