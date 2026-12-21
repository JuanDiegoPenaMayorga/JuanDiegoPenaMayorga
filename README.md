# Hi, I'm Juan Diego 👋

**Support · AI Reliability · SRE ➜ on my way to Backend (Python & Go)**

I work on both sides of production: I keep ~15 production services healthy as a Senior Support Engineer, and I design and build AI solutions in **Python on AWS**.
On my own time I build backend services in **FastAPI** and **Go**, shipped with metrics, dashboards and tested alerts from day one.

- 🔭 Building **[trace-me-if-you-can](https://github.com/JuanDiegoPenaMayorga/trace-me-if-you-can)**: Go + FastAPI services talking over NATS, traced end to end with OpenTelemetry.
- 🌱 Learning Go, OpenTelemetry and MLOps.
- 💬 Ask me about LLM pipelines on AWS Bedrock, root cause analysis and Prometheus alerting.
- 🎓 M.Sc. Artificial Intelligence (Cum Laude) · M.Sc. Systems and Computing Engineering · Bioengineer.
- 📍 Bogotá, Colombia · Spanish (native) · English (professional).

## 💼 What I do today

**AI engineering**
- Built an AI pipeline that writes daily briefing reports for upcoming events: it pulls event data from internal APIs, researches companies on the web, matches legal entities against the GLEIF registry and delivers HTML/PDF reports to Slack and S3. *Python · AWS Bedrock (Claude) · Docker · Kubernetes (EKS) · Terraform*
- Moved its data source to a live events feed with service-to-service auth (Auth0 M2M).
- Shipped ~30 AI engineering tickets and ~110 commits in five months: stabilized a production Slack bot, cleaned up the shared monorepo, sped up slow tests, fixed CI and upgraded images to Python 3.12.

**Production support & reliability**
- Resolved ~90 production tickets in a year and cut the median resolution time by about half.
- Investigate incidents across ~15 services (web app, API gateway, SSO, email delivery, video conferencing) using log analytics, source code and the data warehouse, and write RCAs that separate verified evidence from hypotheses.
- Traced a logging-quota outage to an hourly background job plus tracing volume, and routed the fix to the owning team.

## 🚀 Featured projects

| Project | What it shows | Stack |
|---|---|---|
| **[fastapi-observability-stack](https://github.com/JuanDiegoPenaMayorga/fastapi-observability-stack)** `v1.0.0` | RED metrics, a pre-provisioned Grafana dashboard and a 5xx alert unit-tested with promtool in CI. One `docker compose up`. | Python · FastAPI · Prometheus · Grafana · Docker · GitHub Actions |
| **[trace-me-if-you-can](https://github.com/JuanDiegoPenaMayorga/trace-me-if-you-can)** 🚧 | Event-driven services with distributed tracing across Go and Python, released with Conventional Commits and SemVer. | Go · FastAPI · NATS · OpenTelemetry · Grafana LGTM |
| **[NET8AutomatedReports](https://github.com/JuanDiegoPenaMayorga/NET8AutomatedReports)** | Replaced broken internal PowerShell reports at a previous job: runs SQL queries, exports them to Excel and emails them on a schedule. | C# · .NET 8 · SQL |

## 🧭 How I work

- **Evidence first**: logs, metrics and traces before opinions, in incidents and in code reviews.
- **Observability ships with the code**: metrics, dashboards and tested alerts are part of the feature.
- **CI before merge, readable history**: tests and config validation on every push, Conventional Commits and SemVer tags.

## 🛠️ Tech stack

| | |
|---|---|
| **Languages** | Python · Go · C# · SQL |
| **Backend & AI** | FastAPI · .NET 8 · AWS Bedrock · MLflow |
| **Cloud & infra** | AWS (EKS, S3) · Terraform · Docker · Kubernetes · NATS |
| **Observability** | Prometheus · Grafana · OpenTelemetry · Coralogix |
| **CI** | GitHub Actions |

## 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-jdpm97-0A66C2?logo=linkedin)](https://www.linkedin.com/in/jdpm97/)
