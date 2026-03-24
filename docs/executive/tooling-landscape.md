**Purpose**

Define all tools used in Regulynx AI and their responsibilities to ensure clear separation of concerns and governance.

**Tooling Matrix**
| **Capability** | **Tool** | **Purpose** |
| :--- | :----: | ---: |
| Documentation |GitHub Docs (Confluence-style) | Product, architecture, engineering documentation|
|Agile Delivery | Trello |Backlog, sprint tracking, execution workflow |
| Source Control | GitHub | Code repository, versioning, pull requests |
| CI/CD | Jenkins | Build, test, packaging, deployment pipelines |
| Architecture Modelling | Draw.io | System diagrams and architecture visuals |
| UI/UX Design | Figma | Wireframes, mockups, prototypes |
| Backend | Java + Spring Boot | Core API and business logic |
| AI/Analytics | Python + FastAPI | Anomaly detection and analytics services |
| Web Frontend | Next.js | Analyst dashboard |
| Mobile Frontend | React Native (Expo) | Mobile access |
| Database | PostgreSQL | Transactional data store |
| Containerization | Docker / Docker Compose | Local and deployment environments |
| API Testing | Postman / Bruno | API validation and testing |

**Principles**
Each tool has a single responsibility
No duplication of responsibilities across tools
All work must be traceable across tools
Tool usage must be documented and standardized