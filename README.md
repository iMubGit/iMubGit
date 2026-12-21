# M. L. Adebayo

**Backend Developer | FastAPI | AI & MCP Integrations | Security-minded Backend Design**

I build backend services, API integrations and AI-assisted workflows using FastAPI, PostgreSQL and modern AI integration tools.

My approach emphasizes clean architecture, practical automation, reliable API design and security-minded backend development.

**Core technologies:** Python · FastAPI · PostgreSQL · SQLAlchemy · SQLite · MCP · Anthropic API · pytest · GitHub Actions · Docker Compose

## Selected projects

### [Fintech Ops Agent](https://github.com/iMubGit/fintech-ops-agent)

An AI-assisted operations workflow over synthetic West African mobile-money data.

- FastAPI backend for merchant, KYC, transaction, and audit-history queries.
- MCP server exposing five read-oriented tools to an AI agent.
- Claude API tool-use loop through an interactive Python CLI.
- Repeatable synthetic data generation, SQLite-backed CI, and Docker Compose setup.

*Local portfolio demo, not production software. No API authentication yet.*

### [EV Platform API](https://github.com/iMubGit/ev-platform)

A FastAPI backend prototype for EV chargers, charging sessions, and telemetry.

- Clean Architecture: domain entities, use cases, and repository interfaces.
- JWT-authenticated charging-session operations with ownership checks.
- Unit tests and a GitHub Actions workflow.

*Prototype with in-memory storage. Charger-management and telemetry routes require JWT authentication. Telemetry still uses the administrator token, not per-device credentials.*

### [Postgres Audit Toolkit](https://github.com/iMubGit/pg-audit-toolkit)

A Python command-line utility that screens PostgreSQL role privileges and flags column names that may indicate sensitive data.

- Checks selected privileges, including SUPERUSER, CREATEROLE, and CREATEDB.
- Human-readable and JSON output.
- Mock-based tests and a GitHub Actions workflow.

*Early screening tool, not a full audit. Tests use mocked database responses.*

### [FinAPI Sentinel](https://github.com/iMubGit/finapi-sentinel)

A command-line tool that checks OpenAPI specifications for selected security patterns.

- Parses OpenAPI YAML and JSON.
- Flags missing authentication declarations, unauthenticated destructive operations, and HTTP server URLs.
- Checks POST, PUT, and PATCH operations for declared rate-limit response headers.
- Parser and selected rule tests.

*Static specification checks only. The rate-limit rule does not yet have tests.*

## Additional projects

- [WAEMU Aggregator](https://github.com/iMubGit/waemu-aggregator): an exploratory mobile-money project with domain entities, value objects, and a state machine (in progress).
- [Weather API Project](https://github.com/iMubGit/weather-api-project): an external weather API integration with response formatting.

More project notes and mentoring work are on my [LinkedIn projects](https://www.linkedin.com/in/mubarakadebayo/details/projects/).

## Teaching

- **Faculty Member, Aptech Osun** | 2026–Present
- **Python Tutor/Instructor, Obafemi Awolowo University** | 2021–April 2025

## Education

- B.Sc. Mathematics, Obafemi Awolowo University
- Baccalauréat Scientifique, Côte d'Ivoire

## Languages

English (fluent) · French (DELF B2, Institut Français Abuja)

## Contact

- [LinkedIn](https://www.linkedin.com/in/mubarakadebayo)
- Email: [lefilsadebayo@gmail.com](mailto:lefilsadebayo@gmail.com)

---

*Open to remote Backend, API integration, automation, and scoped AI/MCP integration*
